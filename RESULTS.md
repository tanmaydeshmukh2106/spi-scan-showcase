# Results

The numbers behind [SPI-Scan](README.md). The conventional chip has the same core netlist, the same scan chains and the same patterns, so any difference comes from the way the test gets in.

## Coverage

![Stuck-at and transition coverage after each design step, ending at 99.03% and 95.77%.](images/coverage.png)

The final patterns reach 99.03% stuck-at coverage with 656 patterns and 95.77% transition coverage with 1,029.

With the core pins held the way the finished chip holds them, coverage fell by 15 to 18 points. Wrapper cells brought most of it back, and splitting the core's internal tri-state bus passed the 99% mark. The last two steps match the patterns to what the engine can really apply, which costs about two points of transition coverage.

I also tried an on-chip clock controller. It reached only 72.55% transition coverage on this core, so the launch stayed on the last shift.

## Test time

In production at 50 MHz the whole program takes 93,168 clocks, or 1.863 ms. The conventional chip needs 85,380 clocks, or 1.708 ms. The ratio is 1.09.

The signature makes that possible. When every answer bit is sent back instead, the test takes 2.04 times as long as on the conventional chip. That mode is still there for finding the exact fault.

On a board, over four wires at 10 MHz, the same patterns take 34.7 ms.

## Sign-off

![Table comparing both layouts. Both are clean in design rules (DRC), density, layout against netlist (LVS) and equivalence, and both meet timing.](images/signoff.png)

Setup slack is at the slow corner after layout, with 10% variation from cell to cell and crosstalk included. The test clock drives shift, capture and the engine itself.

The first layout had 1,248 design-rule errors, most of them from power vias wider than the metal 1 rail. All of them were fixed in the scripts, not by hand.

As a last check, all 1,685 patterns went through the pins of the routed chip with real delays at 50 MHz. There were no mismatches.

## Formal proof

These statements are proven for every possible order of edges on the pins.

Test mode opens only after one complete frame with the right key. After a failed attempt it stays shut until reset. It can change only when chip select rises or in reset. In normal use no scan enable and no test clock ever reaches the core, and in test mode the CAN transmitter stays quiet.

## Fault injection

The 60 faults were drawn at random from the 12,198 stuck-at faults on the cell outputs of the core. The scan test caught 60, and a check that reads registers back and sends a message to itself caught 20. No miss in 60 puts the true catch rate above 95%, at 95% confidence.

For the 41 faults in the logic, the diagnosis tool put the injected fault in first place every time, or one that the patterns cannot tell apart from it. The 19 faults on the scan path were matched against a dictionary, and the injected one was always in the best match.

A good chip passed from three random power-up states and with random traffic on the CAN bus. A wrong key, a damaged image and an unsigned image were all refused.

On the map in the README, 13 of the 60 gates were replaced or merged during layout. Those faults are drawn where the inputs of the gate come from.

## Test power

![Switching power per clock period. Normal use averages 0.59 mW. Shifting averages 1.32 mW, the launch 1.55 mW and the capture 0.81 mW.](images/power.png)

A scan test switches more of the chip at once than normal work does. Over the whole program the average is 2.0 times the busiest normal use, and the highest clock period is 2.6 times. In that period the supply drops by 1.44&nbsp;mV out of 1.05&nbsp;V, too little to disturb the test.

## Scope

Coverage counts the faults in the CAN controller, its wrapper and the compression logic. The SPI port, the lock and the test engine, about 10% of the chip by cell area, are outside that number.

Power is measured at the typical corner. Die sizes include a pad ring drawn from the pad sizes in the library, 200&nbsp;µm deep for flip-chip and 300&nbsp;µm for wire bonding. The smaller die comes from dropping the nine scan pins and the four-pin JTAG port together. With one test pin instead of JTAG, the conventional die would be about as small as this one. A chip can also lend its normal pins to the scan test, which saves the extra pins on the tester. On a finished board those pins are already wired to other parts.

The board test runs in gate-level simulation and covers stuck-at faults at 10 MHz, while delay faults are covered by the 50 MHz production run. The key travels unencrypted. After a test the chip wakes up with its default settings and the host sets it up again.
