# AXI4 Master: Specification v2.0 (2-week edition)

Reduced from v1.3 for a team of 3 students with 2 weeks. Verilog-2001 RTL, SystemVerilog verification.

**Goal:** a correct, fully tested AXI4 master with one outstanding transaction per direction. Everything that is not needed for that goal is removed or moved to the stretch list (section 9).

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

## 2. Architecture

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

## 4. Module specifications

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

## 5. Parameters

| Parameter | Default | Used by |
| --- | --- | --- |
| ID_W | 4 | All |
| ADDR_W / DATA_W | 32 / 32 | All |
| CMD_DEPTH | 4 | Command queues |
| RESP_FIFO_DEPTH | 2 | `axi_m_b_ctrl` |
| RD_BUF_DEPTH | 16 | `axi_m_read_buffer` |

`MAX_OUTSTANDING` is fixed at 1 per direction in v2.0.

## 6. Rules and corner cases

1. At most 1 read and 1 write outstanding. A new command in a direction starts only after the previous one completes (last B or last R accepted).
2. Reads and writes are independent. There is no ordering between them. A read that depends on a write must wait for that write's response (testbench rule).
3. Reset is asynchronous assert, synchronous release: `always @(posedge clk or negedge rst_n)`. The testbench releases `rst_n` on a clock edge. All VALID outputs are low during reset. Every FIFO, flag, counter and FSM clears.
4. W for a burst follows that burst's AW handshake.
5. `m_awvalid`, `m_arvalid` and `m_wvalid` hold their payload until READY.
6. Status outputs are single-cycle pulses; the testbench latches them.
7. Commands that break the user rules in section 3 give undefined behaviour. The testbench must not generate them.
8. No latches and no multiple drivers. All widths and parameters explicit.
9. Verification keeps a 4 KB assertion on `m_awaddr` / `m_araddr` plus burst length, to catch testbench mistakes.

## 7. Master tests

| # | Test | Check |
| --- | --- | --- |
| 1 | Reset | All VALID outputs low in reset and after reset. |
| 2 | Single write | 1 beat; AW then W then B; `wr_resp` correct. |
| 3 | Burst write | Lengths 2, 4 and 16; `WLAST` only on the last beat; data and strobes unchanged. |
| 4 | Single and burst read | Data arrives in order; `rd_last` only on the last beat. |
| 5 | Back-pressure | Random `m_awready`, `m_wready`, `m_arready`, `wr_resp_ready`, `rd_ready`. No data lost, no response dropped. |
| 6 | Queue independence | A queued write waiting on the busy write path does not block a read. |
| 7 | Back-to-back | Several writes and several reads in a row; each is issued only after the previous one finishes. |
| 8 | Error responses | SLVERR and DECERR on B and R pass through to the user. |
| 9 | Wrong response | Unknown BID gives `err_id` and no `wr_resp`. |
| 10 | Reset mid-traffic | All VALID outputs go low; state clears; traffic resumes cleanly. |

Testbench pieces (minimum): a simple AXI slave model with a memory array and programmable ready delays, a user-side driver, a scoreboard that compares written and read data, and handshake-stability assertions.

## 8. Work split and 2-week plan

| Owner | Modules |
| --- | --- |
| A | `sync_fifo`, `axi_m_cmd_queue`, `axi_m_aw_ctrl`, `axi_m_ar_ctrl`, `axi_master_top` |
| B | `axi_m_w_ctrl`, `axi_m_b_ctrl`, `axi_m_tracker` |
| C | `axi_m_r_ctrl`, `axi_m_read_buffer`, AXI slave model, scoreboard and test sequences |

| Days | Goal |
| --- | --- |
| 1 to 2 | Everyone reads the AXI4 handshake rules. Agree on the port list. A finishes `sync_fifo` first (others depend on it). C starts the slave model. |
| 3 to 5 | Each owner writes and unit-tests their own modules with a small testbench. |
| 6 to 7 | Integrate in `axi_master_top`. Get tests 1, 2 and 4 (single write and read) passing. |
| 8 to 10 | Burst tests (3), back-pressure (5), back-to-back (7). Fix bugs. |
| 11 to 12 | Error responses, queue independence, wrong response, reset mid-traffic (6, 8, 9, 10). Cleanup, lint check for latches. |
| 13 to 14 | Buffer, final regression, report and waveforms. Stretch goals only if everything is green. |

Rule of thumb: **have single write and single read working end-to-end by day 7.** If you are behind, drop test 6 or 8 before dropping anything else.

## 9. Stretch goals (only after all tests pass)

In suggested order:

1. `err_protocol`: pulse on RID not busy, or `m_rlast != look_user_last` (small change in `r_ctrl`).
2. Timeout per direction: counter runs while busy, cleared on any handshake, pulses at `TIMEOUT_CYCLES`, reports the stalled ID (easy now that only one ID is outstanding).
3. Illegal command detection: pulse `cmd_illegal_*` for bad size, burst, length or alignment, and forward the command as is.
4. `MAX_OUTSTANDING = 2` or 4 with per-ID busy bits (the v1.3 tracker).
5. 4 KB splitter with merged write response (v1.3 sections 4.2 and 4.4).

## 10. Impact on other owners

| Owner | Change |
| --- | --- |
| Everyone | Reset is asynchronous assert, synchronous release. |
| Shared modules | `sync_fifo` must be first-word-fall-through. `axi_burst_check` is not used by the master in v2.0. |
| Verification | Generate only legal commands (section 3, rule 2). Do not issue a read that depends on a write until the write response arrives. |
| Integration | Status pins keep the same names. Only `err_id` is active; the others are tied to 0. |
| Interconnect and slaves | No port changes. |
