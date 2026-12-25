# SPI-Scan

Tanmay Deshmukh, Vellore Institute of Technology

![A chip on a green circuit board. Four gold SPI wires leave it and 13 dashed outlines mark test pins it does not need. 10 signal pins instead of 23, 99.03% stuck-at coverage, 95.77% transition coverage, 60 of 60 injected faults found.](images/hero.png)

Every chip is tested before it ships, and that test usually needs pins of its own. On a small chip those pins cost space, and once the chip sits on a board they lead nowhere.

SPI-Scan is a CAN controller chip that gets its full scan test through the SPI port it already has. I built the chip twice, once with normal scan pins and once with SPI-Scan, and took both from RTL to a signed-off layout in a 32&nbsp;nm educational library.

There is a five-page [picture story](docs/SPI-Scan_Story.pdf) without the jargon, a five-page [technical article](docs/SPI-Scan_Article.pdf) for engineers, and a page with [all the results](RESULTS.md).

## The chip

![Three views of the finished layout, zooming from the whole 0.2 mm core into the test engine and down to single 56 nm wires.](images/layout.png)

These are the real wires of the finished layout ([full size](images/layout_full.jpg)). The block in the corner is the test engine I added. With its lock it takes 7% of the core.

Both chips are clean in design rules (DRC), match their netlist (LVS) and pass equivalence checks. Both meet timing at the slow and the fast corner with 10% on-chip variation and crosstalk.

## How it works

![Block diagram. The SPI pins feed an SPI slave, a test lock and a test engine. The engine drives the decompressor and 31 scan chains of the CAN controller and collects the answers in a 32-bit signature register.](images/architecture.png)

In normal use the SPI slave reads and writes the registers of the CAN controller. One frame with the right 128-bit key opens the test lock (A), and a wrong key shuts it until the next reset. Once it is open, the engine (B) turns SPI frames into scan data, scan enable and a clock.

The compression logic (D) spreads four inputs over 32 short chains, so a pattern loads in 48 clocks. The answers fold into a 32-bit signature (C), and the tester reads one number per block of patterns. Wrapper cells (E) reach the logic at the edge of the core, and the clock control (F) runs the core straight from the SPI clock.

![The 31 scan chains drawn over the finished layout. Every dot is one of 1,457 flip-flops and each line joins 47 of them.](images/chains.png)

A slow gate only shows up when two clock edges come exactly one period apart. The last shift is the first edge and the capture is the second, so the SPI clock alone tests the chip at its full 50 MHz.

![Waveform of one launch and capture, 20 ns apart, with scan data on MOSI, RX, MISO and CLKOUT.](images/capture.png)

This is the gate-level simulation in production mode, with four data lanes. The grey stretch on CLKOUT means that nothing drives the pin.

## What it saves and what it costs

![Both dies to scale. The conventional chip has 23 signal pins and is 680 µm wide. The SPI-Scan chip has 10 signal pins and is 643 µm wide.](images/dies.png)

SPI-Scan needs 13 fewer pins. By my estimate the die is about 11% smaller with flip-chip pads, or 8% with wire-bond pads. Coverage is the same on both chips, because they share the core netlist and all 1,685 patterns. The production test takes 1.86 ms instead of 1.71 ms, about 9% longer, and borrows the RX and CLKOUT pins as extra data lanes.

## Does it find broken chips?

![Map of the 60 injected faults on the layout. The scan test found all 60. A software check found 20.](images/faults.png)

A microcontroller can run the same patterns on a finished board over plain four-wire SPI, in 34.7 ms with an 82 KB image. I compiled that C library into the gate-level simulation and broke the chip 60 times at random. The scan test caught every fault, and its log led back to each one.

## What simulation missed

A test lock has to hold for every order of clock, chip select and reset edges, and no simulation covers them all. So I proved it formally.

The proof also turned up two bugs in the logic around the lock. A pattern frame cut short could leave scan enable on in normal use, and a reset in the middle of a frame could let one extra test clock through. My simulations had missed both. They are fixed, and the proof now covers them.

## The flow

![Flow from RTL through synthesis, scan insertion, place and route and sign-off to a timed replay, with a formal proof and a path that turns ATPG patterns into SPI frames.](images/flow.png)

Built with Design Compiler, DFTMAX, TestMAX ATPG, VC Formal, VCS, Formality, IC Compiler II, PrimeTime, PrimePower and IC Validator in the SAED 32/28 nm educational library. The retargeter that turns ATPG patterns into SPI frames is my own Python, and the library for the board is C.

## Read more

<p>
  <a href="docs/SPI-Scan_Story.pdf"><img src="images/story.png" width="49%" alt="Cover of the picture story, How do you test a chip without test pins?"></a>
  <a href="docs/SPI-Scan_Article.pdf"><img src="images/article.png" width="49%" alt="First page of the article, Scan test without scan pins"></a>
</p>

## Scope

All results come from simulation, formal proof and post-layout sign-off. The chip was not fabricated. The pad ring is drawn from the pad sizes in the library, so the die sizes are estimates. The conventional chip has nine scan pins and a four-pin JTAG port. With one test pin instead of JTAG, its die would be about as small as mine. The CAN controller core is an open-source design by Igor Mohor.

The RTL, scripts and test patterns are kept in a private repository.

© 2026 Tanmay Deshmukh. Please ask before reusing the pictures or the text.
