# AXI4 Project Specification

Simple version • architecture • module duties • ports • **v1.2 (reorganized: one topic per section, tables first)**

## How to read this document

Start with sections 1–3 for the big picture. Then jump to the part you own.

| Section | What you will find | Read it if you are |
| --- | --- | --- |
| 1. At a glance | Key facts, limits, how the system works | Everyone |
| 2. How data moves | Step-by-step write and read flow | New to the project |
| 3. AXI basics | Rules and a glossary | New to AXI |
| 4. Address map and responses | Who owns which address, error codes | Everyone |
| 5. Master | Master modules and user interface | Master owner |
| 6. Interconnect | Routing modules and rules | Interconnect owner |
| 7. Slaves | RAM, register and error slave | RAM / register owner |
| 8. Shared modules and parameters | Common blocks and settings | Everyone |
| 9. Signals and ports | Every channel signal and module port | RTL designers |
| 10. Verification | Tests, assertions, coverage | Verification owner |
| 11. Team, rules, done | Ownership, coding rules, checklist | Everyone |
| 12. Open items | Choices to confirm | Project lead |

## 1. At a glance

### Project facts

| Item | Specification |
| --- | --- |
| RTL language | Verilog-2001 |
| Verification language | SystemVerilog |
| Masters | 1 |
| Slaves | RAM, Register, Error |
| Address / Data width | 32-bit / 32-bit |
| ID width | 4-bit |
| Outstanding transactions | 4 reads + 4 writes |
| RAM size | 4 KB |
| Clock / Reset | Single clock, active-low reset (`rst_n`) |

### Supported features and limits

| Feature | Support |
| --- | --- |
| Burst types | INCR, FIXED, WRAP (BURST 2'b11 is reserved, so illegal) |
| Transfer size (AxSIZE) | Up to 4 bytes (AxSIZE ≤ 2). Narrow transfers use WSTRB. |
| INCR length | 1–256 beats (AxLEN 0–255). Master splits at 4 KB boundaries. |
| FIXED length | 1–16 beats |
| WRAP length | 2, 4, 8 or 16 beats (AxLEN 1, 3, 7, 15); start address aligned to size |
| Ordering | In-order per ID. One master, so no reordering is needed. |
| Not supported | Locked/exclusive access, cache, QoS, region, user signals, AXI4-Lite |

### System connections

The testbench sends commands to the Master. The Master creates AXI transactions. The Interconnect selects the destination. Responses return to the Master.

| From | To | Carries |
| --- | --- | --- |
| Traffic generator (testbench) | AXI Master | User commands and data |
| AXI Master | AXI Interconnect | AW, W, B, AR, R channels |
| AXI Interconnect | RAM Slave | Addresses 0x00000000–0x00000FFF |
| AXI Interconnect | Register Slave | Addresses 0x10000000–0x100000FF |
| AXI Interconnect | Error Slave | All other addresses (DECERR) |

## 2. How data moves

### Write flow

| Step | What happens | Module |
| --- | --- | --- |
| 1 | Testbench sends a write command and data | axi\_m\_cmd\_queue |
| 2 | Command is split in two if it would cross a 4 KB boundary | axi\_m\_splitter |
| 3 | ID is recorded as active; write address (AW) is sent | axi\_m\_tracker, axi\_m\_aw\_ctrl |
| 4 | Address is decoded; target is saved in the AW route queue | axi\_ic\_decoder, axi\_ic\_aw\_router |
| 5 | Write data (W) is sent; WLAST marks the final beat | axi\_m\_w\_ctrl |
| 6 | W beats go to the target of the oldest AW | axi\_ic\_w\_router |
| 7 | Slave writes enabled bytes and returns one B response | RAM / register / error slave |
| 8 | B response returns; split responses are merged; user gets one result | axi\_ic\_b\_mux, axi\_m\_b\_ctrl, axi\_m\_resp\_merge |

### Read flow

| Step | What happens | Module |
| --- | --- | --- |
| 1 | Testbench sends a read command | axi\_m\_cmd\_queue |
| 2 | Command is split if it would cross 4 KB | axi\_m\_splitter |
| 3 | ID is recorded as active; read address (AR) is sent | axi\_m\_tracker, axi\_m\_ar\_ctrl |
| 4 | Address is decoded and routed to a slave | axi\_ic\_decoder, axi\_ic\_ar\_router |
| 5 | Slave returns LEN+1 beats; RLAST on the last | RAM / register / error slave |
| 6 | R mux keeps the burst together on its way back | axi\_ic\_r\_mux |
| 7 | Beats are buffered and handed to the user | axi\_m\_r\_ctrl, axi\_m\_read\_buffer |

## 3. AXI basics

### Rules (quick reference)

| Rule | What it means |
| --- | --- |
| Handshake | A transfer happens when VALID and READY are both 1 at a clock edge |
| Stable while waiting | VALID and payload must not change until READY |
| No waiting on READY | A source must not wait for READY before raising VALID. A destination may wait for VALID before raising READY. |
| Separate channels | AW and W may arrive independently |
| Write data order | W data follows AW acceptance order; W bursts do not interleave |
| Burst size | A read returns LEN+1 beats. A write gets one B response. |
| LAST | High on the final beat only |
| IDs | Response ID must match the request ID |
| ID reuse | An ID cannot be reused in the same direction while outstanding (`wr_id_busy` / `rd_id_busy`) |
| 4 KB rule | No burst may cross a 4 KB boundary |
| Reset | All VALID outputs go low; FIFOs, trackers and FSMs clear |

### Glossary

| Term | Meaning |
| --- | --- |
| AW / W / B | Write address / write data / write response channels |
| AR / R | Read address / read data channels |
| VALID / READY | Sender says "data is here" / receiver says "I can take it" |
| Burst | Several data beats sent for one address |
| INCR / FIXED / WRAP | Address goes up / stays the same / wraps around inside a block |
| WSTRB | One bit per byte lane: 1 = write this byte |
| Outstanding | Sent but not yet answered |
| OKAY / SLVERR / DECERR | Success / slave rejected request / no slave at that address |

## 4. Address map and responses

### Address map

| Region | Address range | Behavior |
| --- | --- | --- |
| RAM | 0x00000000–0x00000FFF | Read/write byte memory |
| Registers | 0x10000000–0x100000FF | Control/status registers |
| Other | All other addresses | DECERR response |

### Response codes

| Response | Code | Used when |
| --- | --- | --- |
| OKAY | 2'b00 | Normal success |
| SLVERR | 2'b10 | Illegal RAM request, write to read-only register, invalid register offset, unsupported register burst |
| DECERR | 2'b11 | Address is outside the RAM and register regions (Error Slave) |

### Error handling rules

| Situation | Result |
| --- | --- |
| Any error | Protocol still completes: reads return LEN+1 beats with RLAST; writes consume all W beats and return one B |
| Illegal write | Memory and registers are not changed |
| Split burst | Merged response is the worst of the two parts (DECERR > SLVERR > OKAY) |

## 5. Master

### Master modules

| Module | Simple responsibility |
| --- | --- |
| axi\_master\_top | Connects master blocks and user interface |
| axi\_m\_cmd\_queue | Stores commands waiting to run |
| axi\_m\_splitter | Splits INCR bursts at 4 KB boundaries |
| axi\_m\_tracker | Tracks active IDs and transaction progress |
| axi\_m\_aw\_ctrl / ar\_ctrl | Sends write/read addresses |
| axi\_m\_w\_ctrl | Sends write data and WLAST |
| axi\_m\_b\_ctrl / r\_ctrl | Receives write/read responses |
| axi\_m\_resp\_merge | Combines split-burst responses |
| axi\_m\_timeout | Detects transactions that take too long |
| axi\_m\_read\_buffer | Buffers read beats for the user |

### User interface (proposed)

| Group | Signals |
| --- | --- |
| Command | cmd\_valid, cmd\_ready, cmd\_write, cmd\_id\[3:0\], cmd\_addr\[31:0\], cmd\_len\[7:0\], cmd\_size\[2:0\], cmd\_burst\[1:0\], cmd\_prot\[2:0\] |
| Write data | wd\_valid, wd\_ready, wd\_data\[31:0\], wd\_strb\[3:0\] |
| Read data | rd\_valid, rd\_ready, rd\_id\[3:0\], rd\_data\[31:0\], rd\_resp\[1:0\], rd\_last |
| Write response | wr\_resp\_valid, wr\_resp\_ready, wr\_resp\_id\[3:0\], wr\_resp\[1:0\] |
| Status | err\_id, err\_protocol, timeout, timeout\_id\[3:0\] |

The user gives write data for the original command length. The Master handles any split internally, including WLAST on each sub-burst.

## 6. Interconnect

### Interconnect modules

| Module | Simple responsibility |
| --- | --- |
| axi\_ic\_decoder | Selects RAM, register, or error target |
| axi\_ic\_aw\_router | Routes AW and records destination |
| axi\_ic\_w\_router | Routes W to destination of oldest AW |
| axi\_ic\_ar\_router | Routes AR |
| axi\_ic\_b\_mux | Selects a B response |
| axi\_ic\_r\_mux | Selects R response and keeps burst together |
| axi\_ic\_err\_slave | Returns DECERR for unmapped addresses |

### Decoder select values

| `select` | Target | Address range |
| --- | --- | --- |
| 2'b00 | RAM | 0x00000000–0x00000FFF |
| 2'b01 | Register | 0x10000000–0x100000FF |
| 2'b10 | Error | Everything else |

### Key behavior

| Behavior | Detail |
| --- | --- |
| AW route queue | Stores the target of each accepted AW; W router pops it after the WLAST handshake |
| W before AW | W data that arrives early waits (WREADY low) until a route is available |
| R burst integrity | R mux never switches slave in the middle of a burst |

## 7. Slaves

### RAM slave modules

| Module | Simple responsibility |
| --- | --- |
| axi\_ram\_slave\_top | AXI interface to 4 KB RAM |
| ram\_mem | Stores bytes |
| ram\_aw\_capture | Stores write address/command |
| ram\_wr\_fsm | Receives write beats and generates B |
| ram\_rd\_fsm | Reads and sends R beats |
| ram\_wstrb\_apply | Writes only enabled byte lanes |
| ram\_err\_check | Checks illegal RAM transactions |
| ram\_ready\_gen | Makes READY from capacity plus optional random delay |

### Register slave modules

| Module | Simple responsibility |
| --- | --- |
| axi\_reg\_slave\_top | AXI interface to register bank |
| reg\_aw\_w\_capture | Captures AW and W independently |
| reg\_decode | Selects a register |
| reg\_file | Stores CTRL and SCRATCH; reads STATUS/VERSION |
| reg\_wr\_resp / reg\_rd\_path | Creates B/R responses |
| reg\_burst\_guard | Rejects unsupported register bursts without hanging |

### Slave behavior

| Slave | Behavior |
| --- | --- |
| RAM | Little-endian byte memory. Beat addresses come from `axi_burst_addr_gen`. Only WSTRB-enabled lanes are written. Illegal request (`ram_err_check`) gives SLVERR and no memory change. Read latency and READY delay are parameters. |
| Register | Single-beat access only. Captures AW and W in any order, then writes. A burst (LEN > 0) is drained and answered with SLVERR. |
| Error | Accepts any AW/W/AR. Returns DECERR with matching ID. Reads return LEN+1 beats (RDATA = 0), RLAST on the last. |

### Register map

| Offset | Name | Access | Reset | Purpose |
| --- | --- | --- | --- | --- |
| 0x00 | CTRL | RW | 0x00000000 | Output control (drives `ctrl_out`) |
| 0x04 | STATUS | RO | n/a | Reads `status_in` |
| 0x08 | SCRATCH | RW | 0x00000000 | Software read/write storage |
| 0x0C | VERSION | RO | 0x00010000 | Constant |

### Register access rules

| Case | Result |
| --- | --- |
| Write to CTRL or SCRATCH | Only byte lanes with WSTRB = 1 change |
| Write to STATUS or VERSION | SLVERR; nothing changes |
| Offset 0x10–0xFF or unaligned word offset | SLVERR on read and write |
| Burst (LEN > 0) | All beats drained; SLVERR |

## 8. Shared modules and parameters

### Shared modules

| Module | Purpose | Typical use |
| --- | --- | --- |
| sync\_fifo | Stores queued data/metadata | Command queue, AW route queue, read buffer |
| skid\_buf | One-entry buffer for stalls | Channel registering |
| lfsr16 | Pseudo-random READY delays | ram\_ready\_gen |
| axi\_burst\_addr\_gen | Calculates beat addresses | RAM read/write FSMs |
| axi\_burst\_check | Checks burst legality | ram\_err\_check, splitter |

### Parameters (suggested defaults)

| Parameter | Default | Used by |
| --- | --- | --- |
| ID\_W | 4 | All |
| ADDR\_W / DATA\_W | 32 / 32 | All |
| MAX\_OUTSTANDING | 4 | Master tracker |
| CMD\_DEPTH | 8 | axi\_m\_cmd\_queue |
| TIMEOUT\_CYCLES | 1024 | axi\_m\_timeout (any progress event restarts the timer) |
| RD\_LATENCY | 1 | RAM slave |
| RANDOM\_READY | 0 | RAM slave (1 = random READY on) |
| READY\_PROB | 8'd128 | RAM slave (threshold out of 256) |
| LFSR\_SEED | 16'hACE1 | lfsr16 |

## 9. Signals and ports

### Channel signals

Direction is shown from the Master's side. Each channel has a VALID/READY pair.

**AW (write address), 8 ports, 54 bits**

| Signal | Width | Direction | Meaning |
| --- | --- | --- | --- |
| AWID | 4 | Master to slave | Transaction ID |
| AWADDR | 32 | Master to slave | Start address |
| AWLEN | 8 | Master to slave | Beats minus 1 |
| AWSIZE | 3 | Master to slave | Bytes per beat (2^n) |
| AWBURST | 2 | Master to slave | 00 FIXED, 01 INCR, 10 WRAP |
| AWPROT | 3 | Master to slave | Protection (passed through) |
| AWVALID | 1 | Master to slave | Address valid |
| AWREADY | 1 | Slave to master | Slave can accept |

**W (write data), 5 ports, 39 bits**

| Signal | Width | Direction | Meaning |
| --- | --- | --- | --- |
| WDATA | 32 | Master to slave | Write data |
| WSTRB | 4 | Master to slave | Byte enables |
| WLAST | 1 | Master to slave | Final beat |
| WVALID | 1 | Master to slave | Data valid |
| WREADY | 1 | Slave to master | Slave can accept |

**B (write response), 4 ports, 8 bits**

| Signal | Width | Direction | Meaning |
| --- | --- | --- | --- |
| BID | 4 | Slave to master | ID of the write |
| BRESP | 2 | Slave to master | OKAY / SLVERR / DECERR |
| BVALID | 1 | Slave to master | Response valid |
| BREADY | 1 | Master to slave | Master can accept |

**AR (read address), 8 ports, 54 bits**

| Signal | Width | Direction | Meaning |
| --- | --- | --- | --- |
| ARID | 4 | Master to slave | Transaction ID |
| ARADDR | 32 | Master to slave | Start address |
| ARLEN | 8 | Master to slave | Beats minus 1 |
| ARSIZE | 3 | Master to slave | Bytes per beat (2^n) |
| ARBURST | 2 | Master to slave | 00 FIXED, 01 INCR, 10 WRAP |
| ARPROT | 3 | Master to slave | Protection (passed through) |
| ARVALID | 1 | Master to slave | Address valid |
| ARREADY | 1 | Slave to master | Slave can accept |

**R (read data), 6 ports, 41 bits**

| Signal | Width | Direction | Meaning |
| --- | --- | --- | --- |
| RID | 4 | Slave to master | ID of the read |
| RDATA | 32 | Slave to master | Read data |
| RRESP | 2 | Slave to master | OKAY / SLVERR / DECERR |
| RLAST | 1 | Slave to master | Final beat |
| RVALID | 1 | Slave to master | Data valid |
| RREADY | 1 | Master to slave | Master can accept |

**Totals**

| Channel | Ports | Bits |
| --- | --- | --- |
| AW | 8 | 54 |
| W | 5 | 39 |
| B | 4 | 8 |
| AR | 8 | 54 |
| R | 6 | 41 |
| **Total** | **31** | **196** |

### Top-level interfaces

| Top | Ports / connection |
| --- | --- |
| axi\_master\_top | User command/data/response interface + full AXI master bundle |
| axi\_interconnect\_top | One incoming AXI bundle; RAM, register, error outgoing bundles |
| axi\_ram\_slave\_top | Clock/reset + full AXI slave bundle; parameters for latency/READY |
| axi\_reg\_slave\_top | Clock/reset + full AXI slave bundle + status\_in(32) + ctrl\_out(32) |
| axi\_system\_top | Clock/reset, user interface, status/control pins; mainly wiring |

### Module ports

Width in brackets; 1-bit signals have none. Sequential blocks also have `clk` and `rst_n`, not repeated below unless noted.

**Shared modules**

| Module | Inputs | Outputs |
| --- | --- | --- |
| sync\_fifo | wr\_en, wr\_data\[WIDTH\], rd\_en | full, rd\_data\[WIDTH\], empty |
| skid\_buf | in\_valid, in\_data\[WIDTH\], out\_ready | in\_ready, out\_valid, out\_data\[WIDTH\] |
| lfsr16 | seed\[16\], load\_seed, en | rnd\[16\] |
| axi\_burst\_addr\_gen | addr\_in\[32\], size\[3\], len\[8\], burst\[2\], beat\_idx\[8\] | addr\_out\[32\], next\_addr\[32\], word\_addr\[32\], lane\_lo\[2\], lane\_cnt\[3\] |
| axi\_burst\_check (no clock) | addr\[32\], size\[3\], len\[8\], burst\[2\] | illegal, bad\_size, bad\_burst, bad\_len, bad\_align, cross\_4k |

**Master modules**

| Module | Inputs | Outputs |
| --- | --- | --- |
| axi\_m\_splitter | in\_valid, addr\[32\], len\[8\], size\[3\], burst\[2\], id\[4\], part0\_ready, part1\_ready | in\_ready, split, part0\_valid, part0\_addr\[32\], part0\_len\[8\], part1\_valid, part1\_addr\[32\], part1\_len\[8\] |
| axi\_m\_tracker | alloc\_wr, alloc\_rd, alloc\_id\[4\], alloc\_len\[8\], alloc\_split, b\_event, b\_id\[4\], b\_resp\[2\], r\_event, r\_id\[4\], r\_resp\[2\], r\_last | wr\_id\_busy, rd\_id\_busy, wr\_full, rd\_full, err\_id |
| axi\_m\_aw\_ctrl | cmd\_valid, cmd\_id\[4\], cmd\_addr\[32\], cmd\_len\[8\], cmd\_size\[3\], cmd\_burst\[2\], cmd\_prot\[3\], m\_awready | cmd\_ready, m\_awid\[4\], m\_awaddr\[32\], m\_awlen\[8\], m\_awsize\[3\], m\_awburst\[2\], m\_awprot\[3\], m\_awvalid |
| axi\_m\_ar\_ctrl | Same as aw\_ctrl, with ar names | Same as aw\_ctrl, with ar names |
| axi\_m\_w\_ctrl | aw\_accepted, aw\_id\[4\], aw\_len\[8\], wd\_valid, wd\_data\[32\], wd\_strb\[4\], m\_wready | wd\_ready, m\_wdata\[32\], m\_wstrb\[4\], m\_wlast, m\_wvalid |
| axi\_m\_b\_ctrl | m\_bid\[4\], m\_bresp\[2\], m\_bvalid, b\_ready | m\_bready, b\_valid, b\_id\[4\], b\_resp\[2\], err\_id |
| axi\_m\_r\_ctrl | m\_rid\[4\], m\_rdata\[32\], m\_rresp\[2\], m\_rlast, m\_rvalid, rd\_ready | m\_rready, rd\_valid, rd\_id\[4\], rd\_data\[32\], rd\_resp\[2\], rd\_last, err\_protocol |
| axi\_m\_timeout | start, progress, stop, id\[4\] | timeout, timeout\_id\[4\] |
| axi\_m\_resp\_merge | split\_cmd, part0\_done, part0\_resp\[2\], part1\_done, part1\_resp\[2\], single\_done, single\_resp\[2\], out\_ready | out\_valid, out\_resp\[2\] |

**Interconnect modules** (m0 = RAM, m1 = register, err = error slave)

| Module | Inputs | Outputs |
| --- | --- | --- |
| axi\_ic\_decoder (no clock) | addr\[32\] | select\[2\] |
| axi\_ic\_aw\_router | s\_awaddr\[32\], s\_awvalid, sel\[2\], m0/m1/err \_awready | s\_awready, m0/m1/err \_awvalid, push\_route |
| axi\_ic\_w\_router | s\_wdata\[32\], s\_wstrb\[4\], s\_wlast, s\_wvalid, route\[2\], m0/m1 \_wready, err\_wready | s\_wready, m0/m1 \_wdata\[32\], \_wstrb\[4\], \_wlast, \_wvalid, err\_wvalid, pop\_route |
| axi\_ic\_ar\_router | s\_araddr\[32\], s\_arvalid, sel\[2\], m0/m1/err \_arready | s\_arready, m0/m1/err \_arvalid, push\_route |
| axi\_ic\_b\_mux | m0/m1/err \_bid\[4\], \_bresp\[2\], \_bvalid, s\_bready | s\_bid\[4\], s\_bresp\[2\], s\_bvalid, m0/m1/err \_bready |
| axi\_ic\_r\_mux | m0/m1/err \_rid\[4\], \_rdata\[32\], \_rresp\[2\], \_rlast, \_rvalid, s\_rready | s\_rid\[4\], s\_rdata\[32\], s\_rresp\[2\], s\_rlast, s\_rvalid, m0/m1/err \_rready |
| axi\_ic\_err\_slave | awid\[4\], awlen\[8\], awvalid, wvalid, wlast, bready, arid\[4\], arlen\[8\], arvalid, rready | awready, wready, bid\[4\], bresp\[2\], bvalid, arready, rid\[4\], rdata\[32\], rresp\[2\], rlast, rvalid |

**RAM slave modules**

| Module | Inputs | Outputs |
| --- | --- | --- |
| ram\_mem | wr\_en, wr\_addr\[12\], wr\_data\[8\], rd\_addr\[12\] | rd\_data\[8\] |
| ram\_aw\_capture | awvalid, awready, awid\[4\], awaddr\[32\], awlen\[8\], awsize\[3\], awburst\[2\] | ctx\_valid, ctx\_id\[4\], ctx\_addr\[32\], ctx\_len\[8\], ctx\_size\[3\], ctx\_burst\[2\] |
| ram\_wstrb\_apply (no clock) | beat\_addr\[32\], wdata\[32\], wstrb\[4\], wr\_valid | mem\_wr\_en\[4\], mem\_wr\_addr\[12\], mem\_wr\_data\[32\] |
| ram\_err\_check (no clock) | addr\[32\], len\[8\], size\[3\], burst\[2\] | illegal, resp\[2\] |
| ram\_ready\_gen | random\_enable, probability\[8\], rnd\[8\] (low 8 bits of lfsr16), ready\_in | ready\_out |
| ram\_rd\_fsm | arvalid, arid\[4\], araddr\[32\], arlen\[8\], arsize\[3\], arburst\[2\], rready | arready, rvalid, rid\[4\], rdata\[32\], rresp\[2\], rlast |
| ram\_wr\_fsm | awvalid, awid\[4\], awaddr\[32\], awlen\[8\], awsize\[3\], awburst\[2\], wvalid, wdata\[32\], wstrb\[4\], wlast, bready | awready, wready, bvalid, bid\[4\], bresp\[2\] |

**Register slave modules**

| Module | Inputs | Outputs |
| --- | --- | --- |
| reg\_aw\_w\_capture | awvalid, awid\[4\], awaddr\[32\], awlen\[8\], awsize\[3\], awburst\[2\], wvalid, wdata\[32\], wstrb\[4\], wlast | awready, wready, wr\_ctx\_valid, wr\_id\[4\], wr\_addr\[32\], wr\_data\[32\], wr\_strb\[4\], wr\_len\[8\] |
| reg\_decode (no clock) | addr\[32\] | reg\_sel\[2\] (0 CTRL, 1 STATUS, 2 SCRATCH, 3 VERSION), offset\[8\], mapped |
| reg\_file | wr\_en, reg\_sel\[2\], wr\_data\[32\], wr\_strb\[4\], status\_in\[32\] | ctrl\_out\[32\], rd\_data\[32\] |
| reg\_wr\_resp | wr\_done, wr\_id\[4\], wr\_error, bready | bvalid, bid\[4\], bresp\[2\] |
| reg\_rd\_path | arvalid, arid\[4\], araddr\[32\], rd\_data\_in\[32\], rready | arready, rvalid, rid\[4\], rdata\[32\], rresp\[2\], rlast |
| reg\_burst\_guard | awlen\[8\], wvalid, wlast, arlen\[8\] | wready (drain), bad\_write, bad\_read |

## 10. Verification

### Tests

| Test | What to check | Pass when |
| --- | --- | --- |
| Basic read/write | Single and burst read/write works | Read data equals written data |
| Byte strobes | Only enabled bytes change | Disabled lanes keep old value |
| Burst types | INCR, FIXED, legal WRAP | Addresses and data match the reference model |
| Boundary | Split INCR at 4 KB boundary | Two sub-bursts, none crosses 4 KB, one merged response |
| Address decode | RAM/register/unmapped routing | Each access reaches the right slave |
| Errors | Bad request, unmapped, RO write | Correct SLVERR/DECERR, no state change, no hang |
| Backpressure | VALID stays stable; no data lost | Assertions pass; scoreboard has no mismatch |
| Outstanding | Four concurrent reads and writes | Four IDs in flight; every response matches its ID |
| Reset | All state clears | Registers at reset values; no VALID after reset |
| Random | Random READY and read latency | Many seeds run with no failures |
| Timeout | Stalled slave | `timeout` pulses with the right ID |

### Required assertions

| Assertion | Applies to |
| --- | --- |
| VALID stays high and payload stays stable until READY | All five channels |
| LAST is high only on the final beat | WLAST and RLAST |
| Response ID matches an outstanding request | B and R channels |
| No burst crosses a 4 KB boundary | AW and AR |
| No VALID output is high during reset | All VALID outputs |

### Coverage targets

| Type | Target | Note |
| --- | --- | --- |
| Functional | 98% or more | Report exclusions and justify any uncovered bins |
| Code | 96% or more | Same |

## 11. Team, rules and done

### Team deliverables

| Person / role | Work |
| --- | --- |
| Master / integration owner | Master RTL, integration, flow reports |
| RAM owner | RAM slave and module tests |
| Register / interconnect owner | Register slave, interconnect and tests |
| Verification owner | SV interface, generator, monitor, checker, scoreboard, coverage |

### Coding rules

| Rule | Applies to |
| --- | --- |
| Verilog-2001 for DUT RTL; SystemVerilog for testbench | All code |
| Top modules only connect blocks; no hidden logic | All \*\_top modules |
| Explicit bit widths and parameters | All RTL |
| No latches; no multiple drivers | All RTL |
| Self-checking module testbench for every RTL block | Every module |
| Handshakes and payload stability checked with assertions | All channels |

### Definition of done

| Item | Done when | Owner |
| --- | --- | --- |
| Tests | Every test in section 10 passes with no assertion failures | Verification owner |
| Coverage | Targets met or exclusions justified | Verification owner |
| Lint | No latches, no multiple drivers | Each RTL owner |
| Module tests | Every module has a passing self-checking testbench | Each RTL owner |

## 12. Open items

| Item | Default used here | Decision |
| --- | --- | --- |
| `reg_sel` is 2 bits but the original lists 5 outcomes | Keep 2 bits plus the separate `mapped` flag | To confirm |
| Response for invalid register offsets | SLVERR (DECERR only for addresses outside both regions) | To confirm |
| Register read bursts | LEN+1 beats of SLVERR data, RLAST on the last | To confirm |
| Timeout length | 1024 cycles, restarted by any progress event | To confirm |
| Master user interface | Proposed in section 5; match it to the testbench | To confirm |
| Port tables for axi\_m\_cmd\_queue and axi\_m\_read\_buffer | Not defined yet; build on sync\_fifo | To define |
