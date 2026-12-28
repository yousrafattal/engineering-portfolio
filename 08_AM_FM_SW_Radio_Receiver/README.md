# AM/FM/SW Radio Receiver

A battery-powered multi-band radio built at LUT's JHC Prototype Lab, split across three PCBs: a power regulator, the receiver and an audio amplifier. JHC is planning a hands-on credit course where students build this radio from scratch; the wooden case is done, and I'm building the first electronics prototype so the course can later recreate it.

**Status:** In progress. The breadboard prototype played its first FM station, 104.1 MHz, in December 2026.

**Project type:** Lab project. The circuit was designed by my supervisor; I prepare, assemble, test and debug the boards.

**Main IC:** Silicon Labs Si4844 (analog-tuned AM/FM/SW receiver)

**Skills:** PCB preparation, hand soldering, reflow soldering with solder paste, short-circuit inspection, breadboard prototyping, I²C, debugging with a multimeter and datasheets

<p align="center">
  <img src="photos/boards_after_reflow.jpg" alt="The three boards after reflow: amplifier, receiver and regulator" width="400">
</p>

## Project Overview

This is the bigger sibling of my first [FM radio kit](../01_FM_Radio/). Instead of assembling a finished kit, this time I'm building from a schematic, starting with bare copper boards.

The Si4844 covers AM, FM and shortwave. A potentiometer sets the tuning voltage, so stations are tuned with a knob as on an old-style radio, while the chip does the receiving and demodulation digitally inside.

## System Overview

```mermaid
flowchart LR
    A["Battery"] --> B["Regulator board<br/>TLV70033 · 3.3 V"]
    B --> C["Receiver board<br/>Si4844"]
    D["Antenna"] --> C
    E["Tuning knob<br/>(potentiometer)"] --> C
    C --> F["Volume control"]
    X["XIAO ESP32-S3<br/>clock · reset · I²C"] --> C
    F --> G["Amplifier board"]
    G --> H["Speaker"]
```

## Main Components

| Component | Purpose |
| --------- | ------- |
| Si4844 | Receives and demodulates AM, FM and shortwave signals |
| TLV70033 | Low-dropout regulator providing 3.3 V for the receiver |
| XIAO ESP32-S3 | Starts up the receiver chip over I²C and supplies its 32.768 kHz clock |
| Tuning potentiometer | Sets the tuning voltage, i.e. which station is received |
| Volume potentiometer | Sets the audio level going to the amplifier |
| Audio amplifier IC | Drives the speaker (bridge-tied output) |
| Three PCBs | Separate power, receiver and amplifier stages |

<!-- SCHEMATIC: add the schematic image here -->

## From Copper to Circuit

The boards were milled at JHC on the LPKF ProtoMat S104. I followed the whole milling process; then the boards were mine:

* **Drilling** the holes one by one (and breaking a drill bit, which taught me not to rush)
* **Cutting** the boards to size with a rotary tool. Lesson: fibreglass dust gets *everywhere*, so use extraction and protection
* **Inspecting** under the microscope and clearing copper slivers that would cause short circuits
* **Soldering:** by hand for the headers, and with **solder paste and a reflow oven** for the rest

Reflow soldering was new to me. Too much paste causes bridges between pins, too little leaves weak joints. Getting the amount right is most of the skill.

<table><tr><td width="50%"><img src="photos/panel_drill_stand.jpg" alt="Milled panel on the drill stand"><br><sub>Milled panel on the drill stand</sub></td><td width="50%"><img src="photos/boards_in_hand.jpg" alt="Cut out and ready for parts"><br><sub>Cut out and ready for parts</sub></td></tr></table>

<table><tr><td width="50%"><img src="photos/boards_before_reflow.jpg" alt="Before reflow: bare pads, headers soldered by hand"><br><sub>Before reflow: bare pads, headers soldered by hand</sub></td><td width="50%"><img src="photos/boards_after_reflow.jpg" alt="After reflow: Si4844, regulator and amplifier in place"><br><sub>After reflow: Si4844, regulator and amplifier in place</sub></td></tr></table>

## The Breadboard Prototype

Before the final assembly, I rebuilt the whole circuit on a breadboard, with the three boards plugged in, to check that it works.

<p align="center">
  <img src="photos/breadboard_prototype.jpg" alt="Breadboard prototype with speaker, antenna and tuning potentiometer" width="400">
</p>

The boards have no pin labels, so I worked out which pin was which from the pin-1 marks, the traces and the schematic. Some parts weren't in the lab, so I found substitutes:

| Schematic | What I used | Why it works |
| --- | --- | --- |
| 433 kΩ | 390 k + 39 k + 3.9 k in series | Adds up to 432.9 kΩ, and measured right before I connected it |
| 67 kΩ | 39 k + 27 k + 1 k in series | Adds up to 67 kΩ |
| 0.22 µF (three audio capacitors) | 0.47 µF | A larger value is the safe direction here |

I checked every connection with a multimeter before putting the batteries in.

## From Silence to 104.1 MHz

I first built the circuit as drawn, without a microcontroller. The batteries went in and nothing played.

* **Measure:** the 3.3 V supply was fine, but the receiver's reset pin sat at 0 V. The chip was powered but never started.
* **Read:** Silicon Labs' programming guide (AN610) describes the Si4844 as a chip that a host controller starts up over I²C. It also needs a 32.768 kHz clock.
* **Add what was missing:** I connected a XIAO ESP32-S3 to release the reset, send the start-up command and generate the clock, because the lab had no crystal. The code uses the [PU2CLR SI4844 library](https://github.com/pu2clr/SI4844).

Then it worked: **a real station at 104.1 MHz**, at low volume, from a breadboard I had wired by hand. Turning the tuning knob moved the frequency across the FM band. My supervisor had raised the amplifier's gain, since the chip's audio output is very small.

## What Still Needs Fixing

* **Start-up:** the ESP32 sometimes misses the chip's ready signal and needs a reset.
* **Unstable readings:** while I was trying to fix that, the frequency readings turned to nonsense. The likely cause is a wire that moved, so I'm checking the I²C connections one by one.
* **AM and shortwave** haven't been tested yet. Only FM has played.

**Next:** get it stable again, then run a test my supervisor suggested: take the controller away and see whether the chip can run without it. The result decides how the final board is designed.

<!-- Add a video of the radio playing -->

## What I Learned So Far

* A milled board is a long way from a finished one: drilling, cutting and cleaning all take care
* Reflow soldering and how much solder paste really matters
* How to work safely with fibreglass boards
* Reading a schematic closely enough to rebuild it by hand
* A silent circuit isn't always a wiring mistake. Check what the chip needs: power, reset, clock and commands
* How to replace a missing part without breaking the circuit
* Change one thing at a time, and write down what the board looked like when it worked
