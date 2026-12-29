# SPI-Scan

**A CAN controller chip that is tested completely through the SPI port it already has.**

Tanmay Deshmukh, Vellore Institute of Technology

![A chip on a green circuit board. Four gold SPI wires leave it and 13 dashed outlines mark test pins it does not need. 10 signal pins instead of 23, 99.17% stuck-at coverage, 95.72% transition coverage, 70 of 70 injected faults found.](images/hero.png)

Every chip is tested before it ships, and that test usually needs pins of its own. On a small chip those pins cost space, and once the chip sits on a board they lead nowhere.

SPI-Scan is a CAN controller chip that gets its full scan and memory test through the SPI port it already has. I built it three times around the same core, once with nine scan pins and JTAG, once with scan pins shared with normal ones, and once with SPI-Scan. All three went from RTL to a signed-off layout with pads in a 32&nbsp;nm educational library.

There is a five-page [picture story](docs/SPI-Scan_Story.pdf) without the jargon, a five-page [technical article](docs/SPI-Scan_Article.pdf) for engineers, and a page with [all the results](RESULTS.md).

## At a glance

| | Scan pins and JTAG | Shared scan pins | SPI-Scan |
|---|---|---|---|
| Signal pins | 23 | 12 | **10** |
| Die width with pads | 880 µm | 830 µm | **835 µm** |
| Scan and memory test, one chip | 0.93 ms | 0.93 ms | **0.98 ms** |
| Chips at once on a 64-channel tester | 12 | 14 | **29** |
| Same test on a finished board | rarely, the test pins usually lead nowhere | no, the shared pins are wired to other parts | **yes, over four wires** |

The core has 652 flip-flops and two memories. The tests reach 99.17% stuck-at and 95.72% transition coverage of it, and they found all 70 faults I injected at random.

**On this page:** [Break it yourself](#break-it-yourself) · [The chip](#the-chip) · [How it works](#how-it-works) · [How I built it](#how-i-built-it) · [What it saves and what it costs](#what-it-saves-and-what-it-costs) · [Does it find broken chips?](#does-it-find-broken-chips) · [What simulation missed](#what-simulation-missed) · [Would the tests notice?](#would-the-tests-notice) · [Terms](#terms) · [Scope](#scope)

## Break it yourself

![The demo page. A broken gate is marked on the layout, the wrong value spreads through the gates behind it, and a panel says that ordinary software would not notice but the test over SPI found it.](images/demo.png)

Download the [demo page](docs/demo.html) and open it in a browser. Click any of the 4,746 parts of the real layout, and it shows whether the test notices. The ringed ones were also tried on the complete chip in simulation.

## The chip

![Three views of the finished layout, zooming from the whole 0.2 mm core with its two memories into the test engine and down to single 56 nm wires.](images/layout.png)

These are the real wires of the finished layout ([full size](images/layout_full.jpg)). The two dark fields are memories. The gold area at the right edge is the test engine I added. With its lock it takes 7% of the core.

All three chips are clean in design rules (DRC), match their netlist (LVS) and pass equivalence checks. They meet timing at the slow and the fast corner with 10% on-chip variation and crosstalk.

## How it works

![Block diagram. The SPI pins feed an SPI slave, a test lock and a test engine. The engine drives the decompressor and 30 scan chains of the CAN controller, collects the answers in a 32-bit signature register and starts the self-test of two memories.](images/architecture.png)

In normal use the SPI slave reads and writes the registers of the CAN controller. One frame with the right 128-bit key opens the test lock (A), and a wrong key shuts it until the next reset. Once it is open, the engine (B) turns SPI frames into scan data, scan enable and a clock, so the core runs straight from the SPI clock.

The compression logic (D) spreads four inputs over 32 short chains, so a pattern loads in 23 clocks. The answers fold into a 32-bit signature (C), and the tester reads one number per block of patterns. Wrapper cells (E) reach the logic at the edge of the core. One more frame starts the memory self-test (F), which writes and reads every bit and names the columns that failed.

![The 30 scan chains drawn over the finished layout. Every dot is one of 652 flip-flops and each line joins 21 or 22 of them.](images/chains.png)

A slow gate only shows up when two clock edges come exactly one period apart. The last shift is the first edge and the capture is the second, so the SPI clock alone tests the chip at its full 50 MHz.

![Waveform of one launch and capture, 20 ns apart, with scan data on MOSI, RX, MISO and CLKOUT.](images/capture.png)

This is the gate-level simulation in production mode, with four data lanes. The grey stretch on CLKOUT means that nothing drives the pin.

## How I built it

![Flow from RTL through synthesis, scan insertion, place and route and sign-off to a timed replay, with a formal proof and a path that turns ATPG patterns into SPI frames.](images/flow.png)

| Step | What I did | Tools |
|---|---|---|
| Design | Wrote the test lock, test engine, SPI port and memory self-test in Verilog around an open-source CAN controller | VCS, Verdi |
| Synthesis | Turned the code into gates, with clock gating | Design Compiler |
| Scan | Linked 652 flip-flops into 30 short chains with compression, so a pattern loads in 23 clocks | DFTMAX |
| Patterns | Generated 1,791 patterns and packed them into SPI frames | TestMAX ATPG, my own Python |
| Proof | Proved the lock for every order of pin edges | VC Formal |
| Layout | Placed and routed three chips, with wire-bond pads around them | IC Compiler II |
| Sign-off | Checked design rules, netlist, equivalence, timing and power | IC Validator, Formality, PrimeTime, PrimePower |
| Fault grading | Measured what the tests catch in the core and in the test logic itself | Z01X |
| Replay | Ran every pattern on the finished layout with real wire delays at 50 MHz, without a mismatch | VCS |
| Board test | Wrote the C library that runs the patterns from a microcontroller, and ran it against the gate-level chip | C, VCS |

Everything is built in the SAED 32/28 nm educational library.

## What it saves and what it costs

![The three dies to scale. With scan pins and JTAG the chip has 23 signal pins and is 880 µm wide. With shared scan pins it has 12 and is 830 µm wide. SPI-Scan has 10 and is 835 µm wide.](images/dies.png)

Next to the chip with its own scan pins, SPI-Scan drops 13 pins and 10% of the die area. Sharing scan pins with normal pins makes a chip just as small. That test stops working once the chip is on a board, because the shared pins are then wired to other parts. SPI-Scan keeps working there.

The scan and memory test of one chip takes 0.98 ms instead of 0.93 ms, which is 6% longer. A factory tests many chips side by side, though, and there fewer pins count.

![A tester with 64 channels holds 12 chips with scan pins and JTAG, 14 with shared scan pins or 29 SPI-Scan chips. The test time per chip is 77, 66 and 34 microseconds.](images/tester.png)

I simulated the 29 chips together at gate level, with three of them broken. The 26 good ones passed and the three broken ones were rejected. The other two numbers are calculated from the pin counts.

## Does it find broken chips?

![Map of the 70 injected faults on the layout. The test over SPI found all 70. A software check found 24.](images/faults.png)

A microcontroller can run the same patterns on a finished board over plain four-wire SPI, in 17.9 ms with a 44 KB image. I compiled that C library into the gate-level simulation and broke the chip 70 times at random. The test caught every fault. For the 60 faults in the logic the log led back to the broken spot, and for the 10 at the memories the self-test named the failing columns.

## What simulation missed

A test lock has to hold for every order of clock, chip select and reset edges, and no simulation covers them all. So I proved it formally.

The proof also turned up two bugs in the logic around the lock. A pattern frame cut short could leave scan enable on in normal use, and a reset in the middle of a frame could let one extra test clock through. My simulations had missed both. They are fixed, and the proof now covers them.

The memory in the library had a surprise too. One of its address pins has no wire in the layout that comes with it, so half of the memory could never be written. The netlist check found it, and I repaired the pin before finishing the chips.

## Would the tests notice?

A test that cannot fail proves nothing. So one command runs all 74 checks of the project in about 10 minutes, and 15 of them must fail. Most of those run on a design with a bug planted on purpose. The first time, one bug got through. My bench for the memory self-test counted 64 missed faults out of 4,000 and still reported a pass. It judges the count now. The real design finds all of them.

Another check starts the finished chip, with its real wire delays, from 24 random power-up states. It sends and receives its CAN messages correctly from every one of them.

## Read more

<p>
  <a href="docs/SPI-Scan_Story.pdf"><img src="images/story.png" width="49%" alt="Cover of the picture story, How do you test a chip without test pins?"></a>
  <a href="docs/SPI-Scan_Article.pdf"><img src="images/article.png" width="49%" alt="First page of the article, Scan test without scan pins"></a>
</p>

## Terms

| Term | Meaning |
|---|---|
| Scan chain | The chip's flip-flops linked into a shift register, so a test can set and read them |
| Stuck-at fault | A wire that behaves as if it were tied to 0 or 1 |
| Transition fault | A gate that still switches, but too slowly |
| Coverage | The share of testable faults that the test catches |
| ATPG | Automatic test pattern generation, a tool that finds the bits that expose each fault |
| MISR | A register that folds many answers into one short signature |
| Sign-off | The final checks a layout has to pass before it could be manufactured |

## Scope

All results come from simulation, formal proof and post-layout sign-off. The chip was not fabricated. The CAN controller core is an open-source design by Igor Mohor.

The RTL, scripts and test patterns are kept in a private repository. This one holds the pictures, the results and the write-ups.

## Feedback

If you work in DFT or ASIC design, I would like to know what you would have done differently and where this would break in a real product. Students are welcome to ask about any step. Please [open an issue](https://github.com/tanmaydeshmukh2106/spi-scan-showcase/issues).

© 2026 Tanmay Deshmukh. Please ask before reusing the pictures or the text.
