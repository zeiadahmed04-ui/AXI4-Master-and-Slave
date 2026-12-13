# AXI4 Master + Slave: Specification v2.1 (2-week edition)

Reduced from v1.3 for a team of 3 students with 2 weeks, with an RTL AXI4 slave added in v2.1 so the project is a complete master-to-slave system. Verilog-2001 RTL, SystemVerilog / UVM verification.

**New in v2.1:** section 7 (AXI4 slave), section 8 (system top), section 9 (tests for system, slave and master), section 10 (UVM verification plan). Sections 1 to 6 describe the master and are unchanged from v2.0.

**Goal:** a correct, fully tested AXI4 master with one outstanding transaction per direction. Everything that is not needed for that goal is removed or moved to the stretch list (section 12).

## 1. What changed from v1.3

| Area | v1.3 | v2.0 | Why |
| --- | --- | --- | --- |
| 4 KB splitter (`axi_m_splitter`) | Yes, 2 instances | **Removed** | Hardest block; the cause of most tracker complexity. |
| Illegal command passthrough | Yes | **Removed.** Legal commands are a user rule (section 3). | Needs `axi_burst_check` and the splitter. |
| `axi_m_resp_merge` | Yes | **Removed** | Only needed for split writes. |
| Outstanding transactions | 4 per direction | **1 per direction** | Removes ID tables, oldest-ID list, ordering logic. |
| Timeout (`axi_m_timeout`) | 2 instances | **Removed** (pins tied to 0) | Stretch goal. |
| `err_protocol` (RLAST/RID checks) | Yes | **Removed** (pin tied to 0) | Stretch goal. |
| Command queue | 2 FIFOs, depth 8, ID-busy gating | 2 FIFOs, depth 4, single busy flag per direction | Simpler gating. |
| `w_ctrl` length FIFO | Yes | **Single length register** | Only one sub-burst in flight. |
| Tracker | Per-ID tables | **One busy flag, one ID register, one beat counter per direction** | Same ports to the outside world, tiny logic. |
| Port list at top level | Full | **Unchanged.** Removed features keep their pins, tied to 0. | Other owners (interconnect, integration) need no changes. |

Kept from v1.3: user interface, two independent paths (write and read), W only after its AW handshake, registered AXI outputs, response back-pressure, `err_id`, asynchronous-assert / synchronous-release reset.

## 2. Master architecture

| Path | Blocks |
| --- | --- |
| Write command | `axi_m_cmd_queue` → `axi_m_aw_ctrl` |
| Read command | `axi_m_cmd_queue` → `axi_m_ar_ctrl` |
| Write data | `axi_m_w_ctrl` |
| Write response | `axi_m_b_ctrl` ↔ `axi_m_tracker`, response FIFO → user |
| Read response | `axi_m_r_ctrl` ↔ `axi_m_tracker`, then `axi_m_read_buffer` → user |

Plus `axi_master_top` (wiring only) and the shared `sync_fifo`.

| Block | Count |
| --- | --- |
| `axi_m_cmd_queue`, `axi_m_tracker`, `axi_m_w_ctrl`, `axi_m_b_ctrl`, `axi_m_r_ctrl`, `axi_m_read_buffer` | 1 each |
| `axi_m_aw_ctrl`, `axi_m_ar_ctrl` | 1 each |

That is 8 modules plus `sync_fifo` and the top (was 11 plus the shared blocks).

## 3. User interface

Unchanged from v1.3.

| Group | Signals |
| --- | --- |
| Command | `cmd_valid`, `cmd_ready`, `cmd_write`, `cmd_id[3:0]`, `cmd_addr[31:0]`, `cmd_len[7:0]`, `cmd_size[2:0]`, `cmd_burst[1:0]`, `cmd_prot[2:0]` |
| Write data | `wd_valid`, `wd_ready`, `wd_data[31:0]`, `wd_strb[3:0]` |
| Read data | `rd_valid`, `rd_ready`, `rd_id[3:0]`, `rd_data[31:0]`, `rd_resp[1:0]`, `rd_last` |
| Write response | `wr_resp_valid`, `wr_resp_ready`, `wr_resp_id[3:0]`, `wr_resp[1:0]` |
| Status (1-cycle pulses) | `err_id`, `err_protocol` (tied 0), `cmd_illegal_wr` (tied 0), `cmd_illegal_rd` (tied 0), `wr_timeout` (tied 0), `wr_timeout_id[3:0]` (tied 0), `rd_timeout` (tied 0), `rd_timeout_id[3:0]` (tied 0) |

**User rules (the user and testbench must follow these; the master does not check them):**

1. Every user VALID holds its payload until the matching READY.
2. Every command is legal: `cmd_burst = INCR (2'b01)`, `cmd_size = 3'b010` (4 bytes), `cmd_addr` is 4-byte aligned, `cmd_len <= 15` (1 to 16 beats), and the burst **does not cross a 4 KB boundary**.
3. For each accepted write command the user supplies exactly `cmd_len + 1` data beats, in write-command order. The user may offer data early; `wd_ready` stays low until the master is ready.
4. The user places data on the correct byte lanes and sets `wd_strb`. The master passes both through unchanged.
5. Read data beats arrive per command in order, and `rd_last` marks the final beat.
6. Each write command gets exactly one `wr_resp`.
7. A command is not issued with an ID that is still outstanding in the same direction. (With one outstanding transaction per direction, the queue head simply waits; see 4.1.)

## 4. Master module specifications

Format: ports as `name[width]`; 1-bit signals have no width. Every sequential block also has `clk` and `rst_n`. Packed command word: `cmd[51:0] = {id[3:0], addr[31:0], len[7:0], size[2:0], burst[1:0], prot[2:0]}`.

### 4.1 axi_m_cmd_queue

Two `sync_fifo` queues (write and read). A command is released only when its direction is idle.

| Dir | Ports |
| --- | --- |
| In | `cmd_valid`, `cmd_write`, `cmd_id[4]`, `cmd_addr[32]`, `cmd_len[8]`, `cmd_size[3]`, `cmd_burst[2]`, `cmd_prot[3]`, `wr_out_ready`, `rd_out_ready`, `wr_busy`, `rd_busy` |
| Out | `cmd_ready`, `wr_out_valid`, `wr_out_cmd[52]`, `rd_out_valid`, `rd_out_cmd[52]`, `wr_alloc`, `rd_alloc` |

Rules:

- `cmd_write` selects the queue. `cmd_ready` is the not-full flag of the selected queue.
- `sync_fifo` is first-word-fall-through.
- `wr_out_valid = !wr_empty & !wr_busy`. The read side is the same with the read signals.
- A queue entry is popped on `out_valid & out_ready`.
- `wr_alloc = wr_out_valid & wr_out_ready` (combinational, one cycle). `rd_alloc` likewise. The tracker registers `busy` at the end of that cycle, so the next entry cannot be released until the current transaction completes.
- Strict order within a queue. A blocked write queue never blocks reads and vice versa.
- Depth is `CMD_DEPTH`.

### 4.2 axi_m_aw_ctrl and axi_m_ar_ctrl

| Dir | Ports |
| --- | --- |
| In | `cmd_valid`, `cmd_id[4]`, `cmd_addr[32]`, `cmd_len[8]`, `cmd_size[3]`, `cmd_burst[2]`, `cmd_prot[3]`, `m_awready` (or `m_arready`) |
| Out | `cmd_ready`, `m_awid[4]`, `m_awaddr[32]`, `m_awlen[8]`, `m_awsize[3]`, `m_awburst[2]`, `m_awprot[3]`, `m_awvalid`, `aw_accepted` (AW only) |

`ar_ctrl` has the same ports with `ar` names and no `aw_accepted`.

- All AXI outputs are registered. VALID and payload stay stable until READY. VALID never waits for READY.
- `cmd_ready = !m_awvalid | m_awready`.
- `aw_accepted = m_awvalid & m_awready`.
- The `cmd_*` inputs connect to the queue's `wr_out_*` (or `rd_out_*`) outputs. `wr_out_ready` is this block's `cmd_ready`.

### 4.3 axi_m_w_ctrl

| Dir | Ports |
| --- | --- |
| In | `aw_accepted`, `aw_len[8]`, `wd_valid`, `wd_data[32]`, `wd_strb[4]`, `m_wready` |
| Out | `wd_ready`, `m_wdata[32]`, `m_wstrb[4]`, `m_wlast`, `m_wvalid` |

- On `aw_accepted`, store `aw_len` in one register and start a burst. (Only one write is outstanding, so a single register is enough.)
- FSM: `IDLE` → `BURST` → `IDLE`. In `BURST`, count accepted beats. `m_wlast` is high exactly on the beat where the count equals `aw_len`.
- `wd_ready` is high only in `BURST` and only when the output register can take a beat.
- `m_wdata`, `m_wstrb`, `m_wlast` hold their value while `m_wvalid` is high and `m_wready` is low.
- W for a burst starts only after its AW handshake.

### 4.4 axi_m_b_ctrl

| Dir | Ports |
| --- | --- |
| In | `m_bid[4]`, `m_bresp[2]`, `m_bvalid`, `wr_done`, `wr_done_id[4]`, `wr_done_resp[2]`, `wr_resp_ready` |
| Out | `m_bready`, `b_event`, `b_id[4]`, `b_resp[2]`, `wr_resp_valid`, `wr_resp_id[4]`, `wr_resp[2]` |

- Contains a response FIFO of depth `RESP_FIFO_DEPTH` (default 2) and width 6.
- `m_bready = !fifo_full`. `b_event = m_bvalid & m_bready`, with `b_id = m_bid` and `b_resp = m_bresp`.
- `wr_done` (from the tracker) pushes `{wr_done_id, wr_done_resp}`. The FIFO output is `wr_resp_*`, held until `wr_resp_ready`.

### 4.5 axi_m_tracker

One busy flag per direction. The write side and the read side are independent and may act in the same cycle.

| Dir | Ports |
| --- | --- |
| In (write) | `wr_alloc`, `wr_alloc_id[4]`, `b_event`, `b_id[4]`, `b_resp[2]` |
| In (read) | `rd_alloc`, `rd_alloc_id[4]`, `rd_alloc_len[8]`, `r_event`, `r_id[4]`, `look_id[4]` |
| Out (gating) | `wr_busy`, `rd_busy` |
| Out (write done) | `wr_done`, `wr_done_id[4]`, `wr_done_resp[2]` |
| Out (read lookup) | `look_busy`, `look_user_last` |
| Out (status) | `err_id` |

Write side:

- On `wr_alloc`: `wr_busy <= 1`, store `wr_alloc_id`.
- On `b_event` with `wr_busy` high and `b_id == stored id`: pulse `wr_done` with the stored ID and `b_resp`, and clear `wr_busy`.
- On `b_event` otherwise (not busy, or wrong ID): pulse `err_id` and ignore the response.

Read side:

- On `rd_alloc`: `rd_busy <= 1`, store `rd_alloc_id`, set `beats_left = rd_alloc_len + 1`.
- `look_busy = rd_busy & (look_id == stored id)`. `look_user_last = (beats_left == 1)`. Both are combinational.
- On `r_event`: `beats_left` decreases. When the last beat is accepted, clear `rd_busy`.

Rules:

- Busy bits come from registered state. A finished direction can accept a new command one cycle later.
- `*_oldest_id`, `*_any` and `*_full` from v1.3 are not needed.

### 4.6 axi_m_r_ctrl

| Dir | Ports |
| --- | --- |
| In | `m_rid[4]`, `m_rdata[32]`, `m_rresp[2]`, `m_rlast`, `m_rvalid`, `buf_in_ready`, `look_busy`, `look_user_last` |
| Out | `m_rready`, `look_id[4]`, `buf_in_valid`, `buf_in_id[4]`, `buf_in_data[32]`, `buf_in_resp[2]`, `buf_in_last`, `r_event`, `r_id[4]` |

- `m_rready = buf_in_ready`. `look_id = m_rid`. A beat is accepted on `m_rvalid & m_rready`.
- Accepted beat for a busy ID: push `{rid, rdata, rresp, look_user_last}` into the read buffer and pulse `r_event`.
- A beat for an ID that is not busy is dropped, with no `r_event`.
- `rd_resp` passes through per beat. No merging.
- `err_protocol` is tied to 0 in v2.0.

### 4.7 axi_m_read_buffer

| Dir | Ports |
| --- | --- |
| In | `in_valid`, `in_id[4]`, `in_data[32]`, `in_resp[2]`, `in_last`, `rd_ready` |
| Out | `in_ready`, `rd_valid`, `rd_id[4]`, `rd_data[32]`, `rd_resp[2]`, `rd_last` |

A `sync_fifo` wrapper, width 39, depth `RD_BUF_DEPTH`. `in_ready = !full`, `rd_valid = !empty`. The buffer need not hold a whole burst; it stalls the R channel when full.

### 4.8 axi_master_top

Wiring only. `err_id` comes from the tracker. All other status pins are tied to 0 (section 3). Any logic beyond bit slices and constants goes in a named module.

### 4.9 sync_fifo (shared)

Synchronous FIFO, parameters `WIDTH`, `DEPTH`. Ports: `wr_en`, `wr_data`, `full`, `rd_en`, `rd_data`, `empty`. First-word-fall-through: `rd_data` shows the oldest entry while `empty` is low. Same reset style as everything else.

## 5. Master parameters

| Parameter | Default | Used by |
| --- | --- | --- |
| ID_W | 4 | All |
| ADDR_W / DATA_W | 32 / 32 | All |
| CMD_DEPTH | 4 | Command queues |
| RESP_FIFO_DEPTH | 2 | `axi_m_b_ctrl` |
| RD_BUF_DEPTH | 16 | `axi_m_read_buffer` |

`MAX_OUTSTANDING` is fixed at 1 per direction in v2.0.

## 6. Master rules and corner cases

1. At most 1 read and 1 write outstanding. A new command in a direction starts only after the previous one completes (last B or last R accepted).
2. Reads and writes are independent. There is no ordering between them. A read that depends on a write must wait for that write's response (testbench rule).
3. Reset is asynchronous assert, synchronous release: `always @(posedge clk or negedge rst_n)`. The testbench releases `rst_n` on a clock edge. All VALID outputs are low during reset. Every FIFO, flag, counter and FSM clears.
4. W for a burst follows that burst's AW handshake.
5. `m_awvalid`, `m_arvalid` and `m_wvalid` hold their payload until READY.
6. Status outputs are single-cycle pulses; the testbench latches them.
7. Commands that break the user rules in section 3 give undefined behaviour. The testbench must not generate them.
8. No latches and no multiple drivers. All widths and parameters explicit.
9. Verification keeps a 4 KB assertion on `m_awaddr` / `m_araddr` plus burst length, to catch testbench mistakes.

## 7. AXI4 slave

A simple memory-mapped RAM slave in RTL, so the master is tested against real hardware and not only a testbench model. Same coding rules as the master: Verilog-2001, asynchronous-assert / synchronous-release reset, no latches, widths explicit. Slave ports use the `s_` prefix.

### 7.1 Behaviour summary

| Item | v2.1 |
| --- | --- |
| Memory | `MEM_AW = 10` gives 1024 words x 32 bits = 4 KB, starting at `SLAVE_BASE` |
| Supported commands | INCR, size 4 bytes, `len <= 15`, 4-byte aligned address, whole burst inside memory |
| Byte strobes | Yes, on writes |
| Outstanding | 1 write and 1 read at the same time (independent paths) |
| IDs | `s_bid = s_awid`, `s_rid = s_arid` |
| Responses | OKAY or SLVERR only (never EXOKAY, never DECERR) |
| Wait states | Pseudo-random, set by `cfg_stall_level` |
| Memory read latency | 1 clock |

**Good and bad commands.** A command is *good* when all of these hold, otherwise it is *bad*:

- `burst == INCR (2'b01)`
- `size == 3'b010`
- `len <= 15`
- the address is 4-byte aligned
- the first and last byte of the burst are inside `[SLAVE_BASE, SLAVE_BASE + 4096)`

| Command | Slave behaviour |
| --- | --- |
| Good write | Every beat is written with its byte strobes. B returns OKAY. |
| Good read | Returns `len + 1` beats from memory. Every R is OKAY. RLAST on the last beat. |
| Bad write | Accepts exactly `len + 1` W beats, writes nothing. B returns SLVERR. Pulses `s_wr_err` once. |
| Bad read | Returns `len + 1` beats with `RDATA = 0` and `RRESP = SLVERR`. RLAST on the last beat. Pulses `s_rd_err` once. |

The master never sends bad commands (user rule 2), except that an out-of-range address is a legal master command and gives a good SLVERR test.

### 7.2 Instances in axi_slave

| Block | Count |
| --- | --- |
| `axi_s_chk` | 2 (write, read) |
| `axi_s_wr_ctrl`, `axi_s_rd_ctrl`, `axi_s_mem`, `axi_s_stall_gen` | 1 each |

`axi_slave` is wiring only, like `axi_master_top`.

### 7.3 axi_s_chk

Combinational, no clock.

| Dir | Ports |
| --- | --- |
| In | `addr[32]`, `len[8]`, `size[3]`, `burst[2]` |
| Out | `ok` |

`ok` is high for a good command (section 7.1). Use arithmetic wide enough that nothing wraps (35 bits is safe): `offset = addr - SLAVE_BASE`, `end_off = offset + (len + 1) * 4`, and require `addr >= SLAVE_BASE` and `end_off <= MEM_BYTES`. It is wired to the AW (or AR) pins directly; the controller samples `ok` on the address handshake.

### 7.4 axi_s_wr_ctrl

| Dir | Ports |
| --- | --- |
| In | `s_awid[4]`, `s_awaddr[32]`, `s_awlen[8]`, `s_awvalid`, `aw_ok`, `s_wdata[32]`, `s_wstrb[4]`, `s_wlast`, `s_wvalid`, `s_bready`, `stall` |
| Out | `s_awready`, `s_wready`, `s_bid[4]`, `s_bresp[2]`, `s_bvalid`, `mem_we`, `mem_waddr[10]`, `mem_wdata[32]`, `mem_wstrb[4]`, `wr_err` |

FSM `IDLE` -> `DATA` -> `RESP` -> `IDLE`:

- `IDLE`: `s_awready = !stall`. On the AW handshake, latch `id`, `addr`, `len` and `aw_ok`, then go to `DATA`.
- `DATA`: `s_wready = !stall`. On each W handshake: if the command is good, write the word at index `((addr - SLAVE_BASE) >> 2) + beat` with `s_wstrb`. Count beats. After beat number `len` go to `RESP`.
- `RESP`: raise `s_bvalid` with `s_bid` and `s_bresp` (OKAY if good, else SLVERR). Pulse `wr_err` when raising a SLVERR. On `s_bvalid & s_bready` go to `IDLE`.

The write ignores `s_wlast`; it ends the burst by counting (checking WLAST is a stretch goal).

### 7.5 axi_s_rd_ctrl

| Dir | Ports |
| --- | --- |
| In | `s_arid[4]`, `s_araddr[32]`, `s_arlen[8]`, `s_arvalid`, `ar_ok`, `s_rready`, `stall`, `mem_rdata[32]` |
| Out | `s_arready`, `s_rid[4]`, `s_rdata[32]`, `s_rresp[2]`, `s_rlast`, `s_rvalid`, `mem_re`, `mem_raddr[10]`, `rd_err` |

FSM `IDLE` -> `DATA` -> `IDLE`:

- `IDLE`: `s_arready = !stall`. On the AR handshake, latch `id`, `addr`, `len`, `ar_ok`. Pulse `rd_err` if the command is bad. Go to `DATA`.
- `DATA`: for each beat, read memory (1-clock latency), then present R with `s_rlast` high on beat number `len`. A bad command returns `RDATA = 0` and SLVERR without needing the memory. After the last R handshake go to `IDLE`.
- An R beat is never lost: the payload is held while `s_rvalid` is high and `s_rready` is low.

### 7.6 axi_s_mem

| Dir | Ports |
| --- | --- |
| In | `we`, `waddr[10]`, `wdata[32]`, `wstrb[4]`, `re`, `raddr[10]` |
| Out | `rdata[32]` |

Synchronous RAM, one write port and one read port. Writes honour `wstrb` per byte. Reads give `rdata` one clock after `re`. Contents are zero at the start of simulation (an `initial` loop) and are **not** cleared by `rst_n`.

### 7.7 axi_s_stall_gen

| Dir | Ports |
| --- | --- |
| In | `cfg_stall_level[3]` |
| Out | `wr_stall`, `rd_stall` |

A 16-bit LFSR (non-zero seed on reset). `wr_stall = (lfsr[2:0] < cfg_stall_level)` and `rd_stall = (lfsr[6:4] < cfg_stall_level)`. Level 0 never stalls; level 7 stalls about 7 cycles in 8.

**Stall rule.** READY outputs may be gated by `stall` at any time. VALID outputs (`s_bvalid`, `s_rvalid`) are gated only **before** they are first raised; once VALID is high it stays high, with a stable payload, until READY (AXI rule).

### 7.8 axi_slave (top)

Wiring only. Ports: the standard AXI slave pins (`s_aw*`, `s_w*`, `s_b*`, `s_ar*`, `s_r*`, same widths as the master's `m_*` pins), plus `cfg_stall_level[3]`, `s_wr_err`, `s_rd_err` (1-cycle pulses).

### 7.9 Slave parameters and rules

| Parameter | Default |
| --- | --- |
| ID_W | 4 |
| MEM_AW | 10 |
| SLAVE_BASE | 32'h0000_0000 |

1. `s_wready` stays low until an AW has been accepted (no W before AW).
2. `s_awready` and `s_arready` are low while that direction is busy.
3. A read and a write to the same word in the same cycle give undefined read data; tests avoid it.
4. After reset all VALID outputs are low and both FSMs are idle.
5. Status pulses are 1 cycle; the testbench latches them.

## 8. System top: axi_system_top

Wiring only. The master `m_*` pins connect directly to the slave `s_*` pins (no interconnect in v2.1).

| Group | Exposed pins |
| --- | --- |
| User interface | Everything in section 3 |
| Master status | `err_id`, plus the pins tied to 0 |
| Slave | `cfg_stall_level[3]`, `s_wr_err`, `s_rd_err` |
| AXI bus | All `m_*` nets, brought out to a SystemVerilog `interface` (or `bind`) for the monitor and assertions |

Three testbench configurations:

| Config | DUT | Driven by | Used for |
| --- | --- | --- | --- |
| System | `axi_system_top` | user agent | Main tests (9.1) |
| Slave only | `axi_slave` | active AXI bus agent | Slave tests (9.2) |
| Master only (optional) | `axi_master_top` | user agent + behavioural slave | Tests the RTL slave cannot produce (9.3) |

## 9. Tests

### 9.1 System tests (master + slave)

| # | Test | Check |
| --- | --- | --- |
| S1 | Reset | All VALID outputs low in reset and after reset. |
| S2 | Single write, read back | Data and `rd_last` correct. |
| S3 | Burst write, read back | Lengths 2, 4, 16, random data. Partial strobes: untouched bytes keep their old value. `WLAST` only on the last beat. |
| S4 | Back-pressure | Random `wr_resp_ready` and `rd_ready`, with `cfg_stall_level` 0 to 7. No data lost, no response dropped. |
| S5 | Queue independence | A queued write waiting on the busy write path does not block a read. |
| S6 | Back-to-back random traffic | 500 mixed legal commands. Scoreboard memory model matches every read. Each command in a direction starts only after the previous one completes. |
| S7 | SLVERR | Out-of-range addresses, including a burst that starts inside memory and ends outside. Memory unchanged; SLVERR reaches the user on `wr_resp` or on every `rd_resp` beat. |
| S8 | Read after write | Same address, read issued after the write response. |
| S9 | Reset mid-traffic | All VALID outputs go low, state clears, traffic resumes cleanly. |

### 9.2 Slave-only tests (active AXI bus agent)

| # | Test | Check |
| --- | --- | --- |
| L1 | Good write and read | Data and strobes correct, RLAST position, OKAY. |
| L2 | Bad command types | Wrong size, FIXED and WRAP bursts, `len = 16` and `len = 255`, unaligned address. Each returns SLVERR with the correct number of beats and RLAST. Memory unchanged. |
| L3 | Out of range | Start before base, start inside and end outside, start outside. |
| L4 | ID echo | Random IDs come back on B and R. |
| L5 | Stall levels 0 to 7 | Handshake assertions never fire. |
| L6 | Concurrent read and write | Different addresses, both complete correctly. |

### 9.3 Master-only tests (optional, needs a behavioural slave in the testbench)

| # | Test | Check |
| --- | --- | --- |
| M1 | DECERR | DECERR on B and R passes through to the user. |
| M2 | Unknown BID | Gives `err_id` and no `wr_resp`. |

## 10. Verification plan (UVM)

| Component | Role |
| --- | --- |
| `user_agent` | Active. Drives `cmd_*`, `wd_*`, `rd_ready`, `wr_resp_ready` and monitors the user pins. |
| `axi_bus_agent` | One agent with `is_active` set. Passive monitor in system mode; active AXI master in slave-only mode. |
| Scoreboard | 4 KB byte-array model. Updates it on each OKAY write, compares every read, expects unchanged memory and SLVERR for bad or out-of-range commands, and checks response counts, `rd_last` position and ID order. |
| Coverage | Burst length bins (1, 2, 3 to 4, 5 to 8, 9 to 16), address region (inside, edge, outside), strobe patterns, response type, stall level, back-pressure, read and write at the same time, queue full. |
| Assertions (SVA) | VALID and payload stable until READY on AW, W, AR, B and R. `WLAST` and `RLAST` positions. No VALID in reset. The 4 KB check on legal commands. |
| Sequences | Directed (single, burst), constrained-random legal, error (SLVERR), stall sweep, reset. |
| Tests | One UVM test class per test in section 9. |

RAL is not used in v2.1: the design has no register block (see section 12).

## 11. Work split and 2-week plan

| Owner | Modules |
| --- | --- |
| 1 (design) | `sync_fifo`, `axi_m_cmd_queue`, `axi_m_aw_ctrl`, `axi_m_ar_ctrl`, `axi_m_w_ctrl`, `axi_m_b_ctrl`, `axi_s_wr_ctrl`, `axi_s_chk` |
| 2 (design) | `axi_m_tracker`, `axi_m_r_ctrl`, `axi_m_read_buffer`, `axi_master_top`, `axi_s_rd_ctrl`, `axi_s_mem`, `axi_s_stall_gen`, `axi_slave`, `axi_system_top` |
| 3 (verification) | The whole UVM environment, assertions, coverage, all tests |

| Days | Goal |
| --- | --- |
| 1 to 2 | Everyone reads the AXI4 handshake rules. Freeze the master and slave port lists. Owner 1 finishes `sync_fifo` first. Owner 3 builds the interface, `user_agent` and the passive monitor. |
| 3 to 5 | Designers write and unit-test their modules. Owner 3 builds the scoreboard, memory model and assertions, using a simple behavioural slave until the RTL slave is ready. |
| 6 to 7 | Integrate master, slave and `axi_system_top`. **Checkpoint: S2 (single write, read back) passes by day 7.** |
| 8 to 10 | S3 to S6 and slave tests L1, L4, L5. Fix bugs. |
| 11 to 12 | S7 to S9, L2, L3, L6. Random regression, lint for latches. |
| 13 to 14 | Coverage closure, cleanup, report, waveforms, repo. Stretch goals only if everything is green. |

If you miss the day-7 checkpoint, cut in this order:

1. Tie `cfg_stall_level` to 0 and drop `axi_s_stall_gen` (and test S4's stall sweep and L5).
2. Reduce L2 to the size and burst cases only.
3. Drop S5 (queue independence).
4. Lower the coverage closure goal.

If you can get a third week, take it before cutting scope. Two weeks for a master, a slave and a UVM environment is tight.

## 12. Stretch goals (only after all tests pass)

Master:

1. `err_protocol`: pulse on RID not busy, or `m_rlast != look_user_last`.
2. Timeout per direction, reporting the stalled ID.
3. Illegal command detection with `cmd_illegal_*` pulses.
4. `MAX_OUTSTANDING = 2` or 4 with per-ID busy bits (the v1.3 tracker).
5. 4 KB splitter with merged write response (v1.3 sections 4.2 and 4.4).

Slave:

6. Check `WLAST` against the burst length and return SLVERR on a mismatch.
7. FIXED and WRAP burst support.
8. A small register block (control and status registers) behind an APB or AXI-Lite port. This is the natural place to use RAL, with a register model, a predictor and the built-in register sequences.

## 13. Impact on other owners

| Owner | Change |
| --- | --- |
| Everyone | Reset is asynchronous assert, synchronous release. |
| Shared modules | `sync_fifo` is first-word-fall-through (used by the master only). `axi_burst_check` is not used in v2.1. |
| Verification | Generate only legal master commands (section 3, rule 2). Use the slave-only configuration for bad commands. Do not issue a read that depends on a write until the write response arrives. |
| Integration | The status pins keep their names. Only `err_id` is active on the master; `s_wr_err`, `s_rd_err` and `cfg_stall_level` are new at `axi_system_top`. |
| Interconnect | Not part of v2.1. The master connects directly to the slave. |
