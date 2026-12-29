# SPI-Scan

Scan and memory test of an SPI-attached chip through its functional SPI port, without dedicated test pins. The test vehicle is a CAN controller taken from RTL to a signed-off layout in the SAED 32/28 nm educational library.

![Placement in IC Compiler II with the test engine, test lock, SPI slave and SRAMs marked, and a list of the main parameters.](images/hero.png)

*IC Compiler II, routed block. Blue: test engine, red: test lock, green: SPI slave. The names of the memory macros are covered.*

**Contents:** [Architecture](#1-architecture) · [Pins](#2-pins-and-lane-modes) · [Test sequence](#3-test-sequence) · [Scan and capture](#4-scan-and-capture) · [Memory self-test](#5-memory-self-test) · [Test lock](#6-test-lock) · [Implementation](#7-implementation) · [Results](#8-results) · [Verification](#9-verification) · [Fault viewer](#10-fault-viewer) · [Limits](#11-limits)

## 1. Architecture

![Block diagram: SPI slave, test lock, test engine, clock and reset control, and the CAN controller with decompressor, 32 chains, compactor and two memories.](images/architecture.png)

| | Block | Function |
|---|---|---|
| | SPI slave | Register access in normal use. Disconnected from the pins in test mode |
| A | Test lock | Compares a 128-bit key bit by bit as it arrives. 14 flip-flops, no storage of the key attempt |
| B | Test engine | Decodes test frames, distributes the data lanes, counts shifts, times scan enable and capture |
| C | MISR | 32-bit signature register, fed by the four compactor outputs on every shift |
| D | Codec | DFTMAX, 4 inputs to 32 chains to 4 outputs |
| E | Wrapper | 29 cells on the register bus, whose signals the tester cannot drive in test mode |
| F | Memory self-test | March controller for two dual-port SRAMs (64 x 8 and 64 x 5) |

In test mode the core runs from SCK through a clock gate in the engine, so there is no clock crossing during shift. The access logic itself (SPI slave, lock, engine) is not on the scan chains, because it is the access path. It is graded separately, see [Results](#8-results).

## 2. Pins and lane modes

The chip has 10 signal pins. None is reserved for test.

| Pin | Normal use | x1 | x2, stream | x4, signature |
|---|---|---|---|---|
| SCK | SPI clock | shift clock | shift clock | shift clock |
| CS_n | frame | frame | frame | frame |
| MOSI | data in | scan in | scan in 0 | scan in 0 |
| MISO | data out | scan out or signature | scan out 0 | scan in 2, then signature |
| RX | CAN receive | ignored | scan in 1 | scan in 1 |
| CLKOUT | divided clock | low | scan out 1 | scan in 3 |
| TX | CAN transmit | recessive | recessive | recessive |
| INT_n | interrupt | inactive | inactive | inactive |
| CLK, RST_n | clock, reset | clock, reset | clock, reset | clock, reset |

- **x4** is the production mode. All four lanes carry patterns in and the responses stay on the chip as a signature, so one SCK cycle is one shift.
- **x2** returns every response bit, for diagnosis on a tester.
- **x1** needs only the four SPI wires and works on a finished board.

TX is held recessive in all test modes, so a test on a board cannot disturb the CAN bus.

## 3. Test sequence

Everything is sent as SPI frames (mode 0, one frame per CS_n low phase).

| Frame | Purpose |
|---|---|
| UNLOCK | 128-bit key, one attempt per reset |
| CONFIG | shift length, lane mode, stream or signature, capture type and slot length |
| PATTERN | any number of patterns: load, capture slot, load, capture slot, ... |
| UNLOAD | shifts out the last response, no capture |
| SIGNATURE | returns the MISR and clears it |
| STATUS | returns the mode and error flags |
| MEMTEST | runs the memory self-test, one memory access per SCK cycle |
| EXIT | leaves test mode and resets the core |

A block is CONFIG, PATTERN, UNLOAD, SIGNATURE. Blocks do not depend on each other, so a failing block can be repeated on its own in stream mode to get every failing bit. A frame that ends in the middle of a slot sets an error flag.

The patterns come from TestMAX as STIL. A retargeter written in Python turns them into frames, computes the expected signatures with a bit-exact model of the MISR, and writes the vectors for simulation and the image for a microcontroller.

## 4. Scan and capture

![Left: one scan chain of 22 flip-flops drawn on the placement. Right: four lanes feed the decompressor, 30 core chains and 2 wrapper chains run to the compactor, whose outputs go to the MISR.](images/chains.png)

*(a) The flip-flops of one chain at their real positions, joined in shift order. The lines show the order, not the routed wires. (b) All 32 chains shift in parallel. While a pattern shifts in, the response to the previous one shifts out.*

The 652 flip-flops of the core form 30 chains of 21 or 22 cells, and the wrapper forms two short ones. One load takes 23 shifts.

| Capture type | Action after the last shift | Used for |
|---|---|---|
| Single | one clock pulse, one SCK period after the last shift | 700 stuck-at patterns, 927 transition patterns launched by the last shift |
| Launch and capture | two clock pulses, one SCK period apart | 164 transition patterns for faults that a shift cannot launch |
| Reset | pulse on the core reset | faults on the reset path |

![Waveform of SCK, four data lanes, scan enable and core clock around one launch and capture, 20 ns apart.](images/capture.png)

*Launch on shift in x4 mode, from the gate-level simulation. CLKOUT is not driven where the line is grey.*

At 50 MHz SCK the launch-to-capture time is one functional clock period, so the transition test runs at speed without an on-chip clock controller. The cost is a fast scan enable: it has to settle at every flip-flop within half a period, 10 ns. An on-chip clock controller was tried in the first version and reached 72.55% transition coverage, against 95.77% with launch on shift.

## 5. Memory self-test

March C- with an extra read, plus one element that uses both ports in the same clock. It runs for four data backgrounds (00, 55, 33, 0F).

| Element | Address order | Operations |
|---|---|---|
| M0 | up | w0 |
| M1 | up | r0, w1 |
| M2 | up | r1, w0, r0 |
| M3 | down | r0, w1 |
| M4 | down | r1, w0 |
| M5 | up | r0 |
| M6 | up | r0 on port 1 while port 2 writes 0 at the complementary address |

One run is 3,072 memory accesses at the SCK rate. Every failing comparison appears on MISO in the cycle it happens, and a good memory sends an exact number of zeros before the pass flag. A stuck output therefore cannot look like a pass. The host can also select a single data column, which locates the defect.

During scan the memories are switched off and their input signals are folded back through XOR gates, so no unknown value reaches the signature.

## 6. Test lock

- Test mode opens only after one frame of the exact length with the right key.
- Any wrong attempt locks the port until the next chip reset.
- Leaving test mode resets the core, so no test state remains in the registers.
- Scan enable, test clock and memory test are gated with test mode at the core boundary.

The lock prevents accidental and casual entry. The key travels unencrypted, so it does not protect against someone who can record the SPI bus.

## 7. Implementation

![Flow: RTL, synthesis and scan, place and route, sign-off, timed replay, with formal proof and the ATPG to SPI frame path.](images/flow.png)

| Step | Tool | Outcome |
|---|---|---|
| RTL simulation, debug | VCS, Verdi | |
| Synthesis, clock gating | Design Compiler | register banks of 4 flip-flops or more are gated |
| Scan insertion, compression | DFTMAX | 32 chains, 4 in, 4 out |
| Pattern generation | TestMAX ATPG | 1,791 patterns |
| Formal proof | VC Formal | 10 properties proven |
| Fault simulation | Z01X | core and access logic, fault by fault |
| Equivalence | Formality | RTL, scan netlist and routed netlist |
| Place and route | IC Compiler II | 192.2 x 192.2 µm, 4,744 cells and two memories |
| Timing, power | PrimeTime, PrimePower | two corners, crosstalk, 10% on-chip variation |
| DRC, LVS, density | IC Validator | block and pad ring |
| Pattern retargeting | own Python | STIL to SPI frames |
| Host library | own C | runs the program from a microcontroller |

![Screenshots from IC Compiler II: the routed block and a close-up of the test engine with cell instances, signal wires and supply straps.](images/layout.png)

*IC Compiler II. Library cell names are removed from (b), which leaves small gaps in some wires. A [rendering of all routed metal layers](images/layout_full.jpg) is in the images folder.*

Two conventional chips went through the same flow for comparison. They have the same core, memories and patterns, and differ only in how the scan ports reach the pins.

## 8. Results

| | Scan pins + JTAG | Shared scan pins | SPI-Scan |
|---|---|---|---|
| Signal pins | 23 | 12 | 10 |
| Die side with pads | 880 µm | 830 µm | 835 µm |
| Scan patterns and memory self-test at 50 MHz | 0.925 ms | 0.925 ms | 0.981 ms |
| Chips in parallel on 64 tester channels | 12 | 14 | 29 |
| Test time per chip in parallel | 77 µs | 66 µs | 34 µs |

| Coverage | Stuck-at | Transition |
|---|---|---|
| Core, scan patterns | 97.73% | 95.72% |
| Core, with memory self-test, register checks and loopback | 99.06% | |
| Core, with the interface test | 99.17% | |
| Access logic (lock, engine, SPI slave, clock control) | 86.9% | |

![The three dies to scale with their pads. 880, 830 and 835 µm.](images/dies.png)

The die is 10% smaller in area than the chip with dedicated scan pins and 1.2% larger than the one with shared pins. Shared scan pins are wired to other parts once the chip is on a board, so that test cannot be repeated there.

Test time, coverage loss by cause, timing, sign-off, power and fault injection are in **[RESULTS.md](RESULTS.md)**.

## 9. Verification

| Check | Result |
|---|---|
| Pattern replay on the routed netlist with extracted delays, 50 MHz, timing checks on, through the pad cells | 1,791 patterns, 0 mismatches, all three chips |
| Every response bit compared in stream mode | 167,584 bits, 0 mismatches |
| Reference: TestMAX's own testbench on the scan netlist | 0 mismatches |
| Same CAN traffic through the version with a flip-flop buffer and the version with SRAMs | 5,936 bytes read, all equal |
| Start from random power-up states, with delays | 24 of 24 |
| 29 chips on one tester, 3 of them defective | 26 accepted, 3 rejected |

**Formal properties.** The harness changes at most one pin per step, so every order of clock, chip select and reset edges is covered.

| Property | Result |
|---|---|
| Test mode opens only with the right frame, and that frame does open it | proven |
| After a failed attempt it stays closed until reset | proven |
| Test mode changes only at a rising CS_n or in reset | proven |
| Outside test mode the core sees no scan enable, test clock or memory test | proven |
| In test mode TX and INT_n stay inactive | proven |
| Scan and memory test never overlap | proven |

Proving the fourth property exposed two RTL bugs that simulation had not. A cut-off pattern frame could leave scan enable high in normal use, and a reset in the middle of a frame could let one test clock pulse through. Both signals are now gated with test mode.

**Regression.** One command repeats all simulations and proofs, 74 checks in about 10 minutes. 15 of them must fail, most on a design with a planted bug, to show that the checks can detect errors.

## 10. Fault viewer

[![The fault viewer: placement on the left with one fault, its propagation and the scan path, result panel on the right.](images/demo.png)](https://tanmaydeshmukh2106.github.io/spi-scan-showcase/docs/demo.html)

**[Open the viewer](https://tanmaydeshmukh2106.github.io/spi-scan-showcase/docs/demo.html)** (runs in the browser, no installation). It shows the fault simulation result for every cell output on the routed placement.

1. Click a cell. Scroll to zoom, drag to pan.
2. Choose stuck-at-0 or stuck-at-1 on the right.
3. The panel says whether the test program detects the fault, and by which part of the program.
4. Cells with a ring were also injected into a simulation of the complete chip. For these it shows the first failing pattern, how the error propagates (red), the scan path that shifts it out (white) and the diagnosis.
5. *Show undetected* colours the cells whose faults the program misses.

## 11. Limits

- No silicon. All results come from simulation, formal proof and post-layout sign-off in an educational library.
- The host library ran against the gate-level chip in simulation, not on a microcontroller.
- At 10 MHz on a board the program covers stuck-at faults only. Transition faults need the 50 MHz production run.
- Values for 12 and 14 parallel chips are calculated from pin counts. The value for 29 is simulated.
- The density deck of the kit flags the area over the memories. The limits of the design-rule manual are met.

## Files

| Path | Contents |
|---|---|
| [RESULTS.md](RESULTS.md) | Measurements in detail |
| [docs/SPI-Scan_Article.pdf](docs/SPI-Scan_Article.pdf) | Five-page technical article |
| [docs/SPI-Scan_Story.pdf](docs/SPI-Scan_Story.pdf) | Five-page introduction for readers outside the field |
| [docs/demo.html](docs/demo.html) | Fault viewer |
| `images/` | Figures |

RTL, scripts and test patterns are in a private repository. The CAN controller core is an open-source design by Igor Mohor.

Tanmay Deshmukh, Vellore Institute of Technology. Questions and corrections are welcome in the [issues](https://github.com/tanmaydeshmukh2106/spi-scan-showcase/issues). © 2026, please ask before reusing figures or text.
