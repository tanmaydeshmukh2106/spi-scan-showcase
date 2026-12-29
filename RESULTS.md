# Results

Measurements behind the [README](README.md). The two conventional chips have the same CAN controller, memories, scan chains and patterns as SPI-Scan.

## Coverage

29,087 stuck-at faults in the core, 1,791 scan patterns.

| Program | Stuck-at, core |
|---|---|
| Scan patterns | 97.73% |
| + memory self-test, register checks, loopback frame | 99.06% |
| + interface test | 99.17% |
| Same scan patterns on the netlist after layout | 97.68% |

Transition coverage is 95.72% (95.61% after layout). 927 patterns launched by the last shift reach 93.4%, and 164 patterns with a separate launch pulse add the rest.

### Loss by cause

![Stuck-at faults missed by the scan patterns, by place. 419 of 660 are found by the other tests, 241 are not.](images/coverage.png)

The memories are switched off during scan, which hides their pins and the paths around them from the patterns.

### Access logic

The lock, engine, SPI slave and clock control are outside the scan chains and have 6,617 testable faults.

| Block | Production program | With the interface test |
|---|---|---|
| Lock | 73.0% | 92.0% |
| Test engine | 68.4% | 87.6% |
| SPI slave | 76.2% | 82.7% |
| Clock control, top level | 67.0% | 89.0% |
| All | 71.3% | 86.9% |

The production program sends correct frames and one wrong key, so a broken error check looks healthy to it. The interface test adds keys with single wrong bits, frames cut short, invalid commands and every engine setting, 0.34 ms at 50 MHz. Of the 865 faults that remain, 159 are reset pins stuck at the inactive level. Core and access logic together reach 96.9%.

### Memories

All 11,392 modelled faults are detected, one at a time in simulation: stuck cells, transition, coupling, address decoder, stuck-open, read faults, and faults between the two ports.

## Test time

| | Clock cycles | Time |
|---|---|---|
| Conventional chips, scan + memory self-test | 43,167 + 3,092 | 0.925 ms at 50 MHz |
| SPI-Scan, x4 signature | 49,058 | 0.981 ms at 50 MHz |
| + register checks and loopback | | 1.08 ms |
| + interface test | | 1.42 ms |
| SPI-Scan on a board, x1 | 179,070 | 17.9 ms at 10 MHz |

The register checks add the same 0.10 ms to the conventional chips. They have no lock or engine, so they need no interface test.

![Chips in parallel on a 64-channel tester: 29, 14, 12. Test time per chip: 34, 66 and 77 µs.](images/tester.png)

SPI-Scan shares its six inputs between chips and needs a separate MISO and CLKOUT for each, so N chips take 6 + 2N channels. Times per chip leave out loading and unloading.

## Layout and sign-off

| | Scan pins + JTAG | Shared scan pins | SPI-Scan |
|---|---|---|---|
| Routed block | 186.0 x 185.6 µm | 185.0 x 185.6 µm | 192.2 x 192.2 µm |
| Cells + memories | 4,205 + 2 | 4,135 + 2 | 4,744 + 2 |
| Cell area with memories | 25,859 µm² | 25,872 µm² | 27,671 µm² |
| Die area with pads | 0.774 mm² | 0.689 mm² | 0.697 mm² |
| Setup slack, functional clock | 16.42 ns | 16.35 ns | 14.65 ns |
| Setup slack, test clock | same clock | same clock | 6.98 ns |
| Hold, fast corner | met | met | met |
| Design rules, antenna | clean | clean | clean |
| Layout against netlist | match | match | match |
| Equivalence, before and after layout | equal | equal | equal |

Setup is at the slow corner (0.95 V, 125 °C) and hold at the fast corner (1.16 V, -40 °C), with crosstalk and 10% on-chip variation. Measured from the bonding pads with 20 pF on every output, the tightest SPI-Scan path is SCK to MISO with 1.03 ns left at 50 MHz.

Faults in the kit that affected the result:

| Fault | Effect | Handling |
|---|---|---|
| Memory pin loads 1,000 times too small in the timing library | wires to the memory undersized | corrected copy of the library |
| One write-address pin of the memory layout not connected | half of the memory cannot be written | found by LVS, pin repaired |
| Memory inputs with negative switching energy | memories counted as a power source | entries set to 0 |

## Fault injection

![Injection sites of 70 faults on the placement, and detection: 70 by the test over SPI, 24 by a software check.](images/faults.png)

Single stuck-at faults, drawn at random, one per run, in a gate-level simulation of the complete chip. The C host library runs the program over four wires at 10 MHz.

| | Test over SPI | Software check |
|---|---|---|
| 60 logic faults | 60 | 18 |
| 10 faults on memory pins | 10 | 6 |

The software check writes and reads registers and sends a CAN frame to itself. No miss in 70 trials puts the detection rate above 95% at 95% confidence.

**Diagnosis.** For the 42 faults in ordinary logic, TestMAX lists the injected fault among its candidates every time. The 18 faults in the scan path are matched against a dictionary: 14 are narrowed to one place, 3 to two and 1 to seven.

**Refusals.** A wrong key, a corrupted image and an unsigned image are all rejected. A good chip passes from random power-up states and with random traffic on RX.

In the figure, 13 logic faults sit on gates that layout merged and are drawn at the nearest connected gate. The memory faults are spread inside their memory.

## Power

![Histograms of switching power per clock period. Normal use 0.59 mW in version 1 and 0.16 mW in version 2. Shift 0.93, launch 1.03, capture 0.49 mW.](images/power.png)

PrimePower, typical corner, one value per 20 ns period. Version 1 kept the receive buffer in 832 flip-flops and had no clock gating.

The test program averages 0.84 mW, 5.3 times normal use. The highest period, in the memory self-test, is 1.67 mW and drops the supply by 0.99 mV of 1.05 V. The library gives no energy for the memory clock pin, so the share of the memories is approximate.
