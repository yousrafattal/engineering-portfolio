# FM Radio Receiver

A battery-powered FM stereo receiver kit that I assembled, tested, and investigated to understand how a modern radio works.

**Status:** Completed!

**Project type:** Educational kit assembly and functional analysis

**Main IC:** RDA5807FP FM receiver

**Skills:** Soldering, PCB assembly, testing, troubleshooting, datasheet research

<p align="center">
  <img src="photos/FM%20front.jpg" alt="Completed FM radio" width="400">
</p>

## Project Overview

The radio uses push buttons for power, volume, and automatic station seeking. Audio is played through connected headphones, while the headphone cable also acts as the FM antenna.

Although the PCB contains relatively few components, most of the receiver is integrated inside the RDA5807FP chip.

## Key Outcomes

* Successfully assembled and tested the receiver
* Received FM stations through headphones
* Investigated why reception improved outdoors and near a balcony AND when headphone wire was stretched
* Identified the main receiver IC and studied its internal architecture
* Learned the roles of the antenna, crystal reference, mixer, converters, and digital signal processor
* Documented an unresolved question about how the board implements direct button control

## System Overview

```mermaid
flowchart LR
    A["FM broadcast signals"] --> B["Headphone cable<br/>acts as antenna"]
    B --> C["RDA5807FP receiver IC"]
    C --> D["Station selection<br/>and FM demodulation"]
    D --> E["Left and right<br/>audio outputs"]
    E --> F["Headphones"]
```


The antenna receives several radio stations at the same time. The receiver selects one station, extracts its audio information, and produces left and right audio signals for the headphones.

## Main Components

<details>
<summary>Show component list</summary>

| Component          | Purpose                                               |
| ------------------ | ----------------------------------------------------- |
| RDA5807FP          | Receives, selects, and processes FM radio signals     |
| 32.768 kHz crystal | Provides a stable reference clock for accurate tuning |
| Headphone cable    | Carries audio and acts as the FM antenna              |
| Push buttons       | Control power, volume, and station seeking            |
| Capacitors         | Filter the power supply and couple signals            |
| Resistors          | Set and control electrical conditions                 |
| Battery holder     | Powers the circuit                                    |
| PCB                | Supports and connects all components                  |

</details>

## Circuit Schematic

<p align="center">
  <img src="schematics/FM%20circuit%20schematic.jpg" alt="FM radio circuit schematic" width="500">
</p>

This schematic closely matches the component values and five-button arrangement of the assembled PCB. However, its direct button connections differ from the I²C-only control method described in the datasheet (see the open question below).

## How the Radio Works

<details>
<summary>How the radio works, step by step (click to expand)</summary>

#### 1. Receiving the signal

FM broadcasts create electromagnetic waves in the air. These waves produce a very small changing electrical signal in the headphone cable.

The antenna receives many stations simultaneously rather than only the selected station.

#### 2. Amplifying and selecting a station

The signal enters the RDA5807FP through its FM input. An internal low-noise amplifier strengthens the weak signal.

A frequency synthesizer and mixer then help select one station and shift it to a lower intermediate frequency that is easier to process.

#### 3. Using the crystal reference

The external crystal does not receive the station or oscillate at the broadcast frequency.

Instead, it provides an accurate reference clock. The receiver uses this reference to generate the internal frequencies needed for tuning.

#### 4. Processing the signal digitally

The receiver converts the signal into digital values using analog-to-digital converters.

Its internal digital signal processor then performs functions such as:

* Channel selection
* FM demodulation
* Noise reduction
* Stereo decoding
* Volume processing
* Automatic stereo-to-mono switching

#### 5. Producing audio

Digital-to-analog converters change the processed audio back into left and right analog signals.

These signals leave the chip through its audio outputs and drive the headphones.

</details>

## Build and Testing

I soldered all the components, inspected the joints, and tested the controls. The radio powered on and found FM stations with the seek buttons.

## Reception Troubleshooting

Indoors, reception was weak and mostly noise. I tested different locations and moved the headphone cable around: reception improved a lot near the balcony and outdoors. So the circuit worked fine. The limitation was the antenna environment (position, walls, distance from the transmitter, interference), not an assembly fault.

## Technical Investigation

The marking on the main IC was identified as approximately `RDA5807FP`. Its datasheet showed that this one small chip contains almost a complete radio: amplifier, synthesizer, mixer, converters, a digital signal processor and a stereo decoder. That explained why the PCB around it could stay so simple.

## Open Question: Button Control

The available RDA5807FP datasheet describes the chip as being controlled through an I²C communication interface.

However, this board uses direct power, volume, and station buttons without an obvious separate microcontroller.

The exact control method used by this particular kit has not yet been confirmed. Possible explanations include a different chip revision, an undocumented operating mode, or a compatible derivative chip.

I have kept this as an open question rather than presenting an unsupported conclusion.

## What I Learned

This project began as a soldering exercise but became my first serious investigation into what exists inside an integrated circuit.

It introduced me to what I think of as the **"smaller universes" of electronics**:

```text
Completed FM radio
└── Printed circuit board
    ├── Resistors
    ├── Capacitors
    ├── Buttons
    ├── Crystal
    └── Integrated circuit package
        └── Silicon die
            └── Functional circuit blocks
                └── Transistors
                    └── Semiconductor structures
```

A PCB is already a system of components, connections, and signals. Inside one small IC is another system containing many circuit blocks and microscopic transistors fabricated on silicon.

The project helped me understand:

* How a wire can act as an antenna, and why it picks up many stations at once
* How a receiver selects one station and demodulates it
* How a crystal provides an accurate reference
* Why datasheets must be compared with the physical hardware
* Why uncertain findings should be documented honestly

## Project Scope

This was an educational kit, not my own circuit or PCB design. My work was the assembly, soldering, testing, troubleshooting and datasheet research, and learning by reverse engineering what was inside.

## Media

* [Completed radio (video)](photos/FM%20assembly%20vid.mp4)
* [PCB front](photos/FM%20front.jpg)
* [PCB back](photos/FM%20back.jpg)

## References

[RDA5807FP FM Receiver Datasheet](files/RDA5807FP-datasheet.pdf)
