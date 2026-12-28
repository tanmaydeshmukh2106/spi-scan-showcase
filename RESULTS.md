# Results

The numbers behind [SPI-Scan](README.md). The two conventional chips have the same CAN controller, memories, scan chains and patterns, so any difference comes from the way the test gets in.

## Coverage

The 1,791 scan patterns find 97.73% of the stuck-at faults and 95.72% of the transition faults in the core. The memories are switched off during scan, which hides the logic around them from the patterns. So the program has more parts, and each one was graded fault by fault on the gate-level chip.

| Stuck-at faults in the core | Found |
|---|---|
| Scan patterns | 97.73% |
| with the memory self-test, a register check and a message sent to itself | 99.06% |
| with the interface test | 99.17% |

This is where the 660 faults sit that scan misses.

![Faults missed by scan in each part of the core. Of 660, the other tests find 419 and 241 are left. CAN logic 254, memory pins 131, paths around the memories 123, wrapper cells 113, memory self-test 21, buffer control and clock gates 18.](images/coverage.png)

The memory self-test finds all 11,392 modelled faults in the two memories, from stuck bits and coupling between cells to broken address lines.

### Testing the test logic

The lock, the engine and the SPI port are outside the scan chains. Ordinary tests send correct frames nearly all the time, and they found only 71% of the faults there. A lock with a broken check can look perfectly healthy.

So I added an interface test with more wrong keys, cut-off frames, commands that do not exist and every setting of the engine. It raises the number to 86.9%, and 96.9% for the core and the test logic together. A good part of what remains sits on reset pins and on values that nothing reads.

## Test time

| At 50 MHz | Conventional chips | SPI-Scan |
|---|---|---|
| Scan patterns and memory self-test | 0.93 ms | 0.98 ms |
| with register checks | 1.03 ms | 1.08 ms |
| with the interface test | no lock or engine to test | 1.42 ms |

Taking the receive buffer out of the scan chains and into memories cut a pattern from 48 shifts to 23. The first version of the chip needed 1.86 ms.

The signature keeps the gap small. When every answer bit is sent back instead, the test takes almost twice as long. That mode is still there for finding the exact fault.

On a board, over four wires at 10 MHz, the same patterns take 17.9 ms.

## Sign-off

![Table comparing the three layouts. All are clean in design rules (DRC), layout against netlist (LVS) and equivalence, and all meet timing.](images/signoff.png)

Slack is setup slack at the slow corner after layout, with 10% variation from cell to cell and crosstalk included. The test clock drives shift, capture and the engine itself.

The pads are the wire-bond cells of the library, placed and wired around each block. From the bonding pads inwards, with 20 pF on every output, SPI-Scan has 1.03 ns to spare on its tightest path at 50 MHz.

As a last check, every pattern went through the pads of the routed chips with real delays at 50 MHz. There were no mismatches.

The library's own density check flags the area over the memories, because their cells are sparse. The limits in the design-rule manual are met on all three chips. Its pad cells also break some rules inside themselves, and nothing outside them does.

## Formal proof

These statements are proven for every possible order of edges on the pins.

Test mode opens only after one complete frame with the right key. After a failed attempt it stays shut until reset. It can change only when chip select rises or in reset. In normal use no scan enable, no test clock and no memory test ever reaches the core. In test mode the CAN transmitter stays quiet, and the memory test never overlaps with scan.

## Fault injection

The 60 faults in the logic and the 10 at the memories were drawn at random. The test over SPI caught all 70, and a check that reads registers back and sends a message to itself caught 24. No miss in 70 puts the true catch rate above 95%, at 95% confidence.

For the 42 faults in ordinary logic, the diagnosis tool always listed the injected fault among its suspects. The 18 faults on the scan path were matched against a dictionary. In 14 cases that left one place, in three cases two and in one case seven, and the injected fault was always among them.

A good chip passed from several random power-up states and with random traffic on the CAN bus. A wrong key, a damaged image and an unsigned image were all refused.

On the map in the README, 13 of the 60 logic faults sit on gates that layout merged or replaced. They are drawn at the nearest connected gate. The memory faults are spread inside their memory for clarity.

## Power

![Switching power per clock period. Normal use averages 0.59 mW in version 1 and 0.16 mW in version 2. Shifting averages 0.93 mW, the launch 1.03 mW and the capture 0.49 mW.](images/power.png)

The memories replaced 832 clocked flip-flops, and clock gates stop most of the others when they have nothing to do. That cut switching power in normal use to about a quarter of the first version.

A scan test switches far more of the chip at once. The whole program averages 0.84 mW, 5.3 times normal use, and the highest clock period, in the memory self-test, reaches 1.67 mW. In that period the supply drops by 0.99&nbsp;mV out of 1.05&nbsp;V, too little to disturb the test.

## Scope

Power is measured at the typical corner. The library gives no energy for the clock pin of the memories, so their share is approximate.

Test times per chip on a shared tester count test time only, without the time to load the chips.

The board test runs in gate-level simulation and covers stuck-at faults at 10 MHz, while delay faults are covered by the 50 MHz production run. The key travels unencrypted. After a test the chip wakes up with its default settings and the host sets it up again.
