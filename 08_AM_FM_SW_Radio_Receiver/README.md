# AM/FM/SW Radio Receiver

A battery-powered multi-band radio built at LUT's JHC Prototype Lab, split across three PCBs: a power regulator, the receiver and an audio amplifier. JHC is planning a hands-on credit course where students build this radio from scratch; the wooden case is done, and I'm building the first electronics prototype so the course can later recreate it.

**Status:** In progress (breadboard prototyping)

**Project type:** Lab project. The circuit was designed by my supervisor; I prepare, assemble and test the boards.

**Main IC:** Silicon Labs Si4844 (analog-tuned AM/FM/SW receiver)

**Skills:** PCB preparation, hand soldering, reflow soldering with solder paste, short-circuit inspection, breadboard prototyping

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
    F --> G["Amplifier board"]
    G --> H["Speaker"]
```

## Main Components

| Component | Purpose |
| --------- | ------- |
| Si4844 | Receives and demodulates AM, FM and shortwave signals |
| TLV70033 | Low-dropout regulator providing 3.3 V for the receiver |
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

## Current Stage

Before the final assembly, I'm rebuilding the circuit on a breadboard to verify it works.

<p align="center">
  <img src="photos/breadboard_prototype.jpg" alt="Breadboard prototype with speaker, antenna and tuning potentiometer" width="400">
</p>

<!-- Update with results once the breadboard version plays -->

## What I Learned So Far

* A milled board is a long way from a finished one: drilling, cutting and cleaning all take care
* Reflow soldering and how much solder paste really matters
* How to work safely with fibreglass boards
* Reading a schematic closely enough to rebuild it by hand
