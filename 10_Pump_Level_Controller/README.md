# Drain Tank Pump Controller

A microcontroller-based controller that switches a pump on and off between a high and a low water level, built for the drain tank of the waterjet cutter at LUT's JHC Prototype Lab.

**Status:** Board completed

**Project type:** Lab project. The circuit and PCB were designed by my supervisor; I populated, soldered and wired the board.

**Skills:** PCB assembly, soldering, wire splicing, heat-shrink insulation, reading a schematic

<p align="center">
  <img src="photos/board_top.jpg" alt="Assembled pump controller board" width="400">
</p>

## How It Works

Two level sensors tell the controller when the tank is full (high limit) and when it's empty (low limit). The pump turns on at the high mark and off at the low mark, so it doesn't rapidly switch on and off around a single level.

```mermaid
flowchart LR
    A["12 V input"] --> B["L7805<br/>5 V regulator"]
    B --> C["Microcontroller"]
    D["High-limit sensor"] --> C
    E["Low-limit sensor"] --> C
    C --> F["IRLB8721 MOSFET<br/>(low-side switch)"]
    F --> G["Pump"]
    H["1N4007<br/>flyback diode"] --- G
```

## Main Components

| Component | Purpose |
| --------- | ------- |
| L7805 + capacitors | Steps the 12 V supply down to 5 V for the logic |
| 28-pin microcontroller (socketed) | Reads the level sensors and controls the pump |
| IRLB8721 | Logic-level MOSFET that switches the pump |
| 100 Ω and 10 kΩ resistors | Gate resistor, and a pull-down that keeps the pump off at power-up |
| 1N4007 | Protects the circuit from the voltage spike when the pump motor turns off |
| Screw terminals | Power input, pump output and the two level sensors |

## Build

<p align="center">
  <img src="photos/board_bottom.jpg" alt="Solder side of the board" width="400">
</p>

I populated and soldered the board, then wired the level sensors out to the tank. That meant splicing wires: twisting and soldering the conductors, insulating each one with heat shrink, then shrinking another layer over the whole cable.

<p align="center">
  <img src="photos/splice.jpg" alt="Wire splice before insulation" width="400">
</p>

## What I Learned

* **Experienced engineers make mistakes too.** My supervisor found an error in his own schematic and fixed it on the board with external wires. Seeing that calmly handled was a lesson in itself.
* **Check the whole system, not just the board.** After the electronics were done, we found the pump was a circulation type, not one that pumps water out. The circuit was fine, but the system needed a different part.
* Why a motor needs a flyback diode, and why a MOSFET gate needs a pull-down
* Splicing and insulating wires properly is harder (and more painful on the fingers) than it looks
