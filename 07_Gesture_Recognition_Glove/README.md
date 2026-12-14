# Sign Language Glove (static ASL handshapes)

A glove that measures finger bending and hand orientation to recognise a small set of static ASL handshapes. Built as a team project for LUT's Engineering Project Work course, and the basis of my bachelor's thesis.

**Status:** In progress (Prototype 2)

**Project type:** Team project (3 people) and bachelor's thesis. I was responsible for the electronics design and integration.

**Main parts:** 5 × Adafruit flex sensors, MPU6050 IMU, Seeed XIAO ESP32-S3, Arduino Nano RP2040 Connect

**Skills:** Circuit design, KiCad, simulation, soldering, perfboard construction, microcontroller testing, I²C, debugging

<table><tr><td width="50%"><img src="photos/p2-glove-v2.jpg" alt="Prototype 2: sensors in fabric pockets, Nano RP2040 Connect on a soldered perfboard"><br><sub>Prototype 2: sensors in fabric pockets, Nano RP2040 Connect on a soldered perfboard</sub></td><td width="50%"><img src="photos/p1-glove-v2.jpg" alt="Prototype 1: stitched sensors, XIAO ESP32-S3 and breadboard wiring"><br><sub>Prototype 1: stitched sensors, XIAO ESP32-S3 and breadboard wiring</sub></td></tr></table>

## Project Overview

Each finger has a flex sensor whose resistance rises as the finger bends. An IMU on the back of the hand measures its tilt. A microcontroller reads all six sensors, and the goal is to calibrate those readings so that the same gesture gives the same "sensor fingerprint" every time.

**What this project is not:** a sign-language translator. Sign languages are full languages that use motion, facial expression and much more than static hand shapes. This glove recognises a few predefined static gestures, and I want to be honest about that limit.

## Key Outcomes

* Designed and simulated a five-channel flex-sensor circuit in KiCad
* Got the flex sensors and the IMU running together on a microcontroller
* Diagnosed why Prototype 1 gave unreliable readings, and proved the sensors themselves were healthy
* Rebuilt the circuit on soldered perfboard for Prototype 2: four channels became stable to within a few ADC counts
* Measured readings matched the values predicted by the circuit calculation
* Compared two controller architectures and documented the trade-offs

## System Overview

```mermaid
flowchart LR
    A["5 × flex sensors<br/>(one per finger)"] --> B["Voltage dividers"]
    B --> C["Microcontroller ADC"]
    D["IMU<br/>(hand orientation)"] --> C
    C --> E["Calibration and<br/>normalisation"]
    E --> F["Static gesture<br/>recognition"]
    F -. later .-> G["Wireless output:<br/>text or speech"]
```

## The Sensing Circuit

A flex sensor is a variable resistor, so each finger uses a simple voltage divider: the sensor and a fixed 10 kΩ resistor, with the microcontroller reading the voltage between them.

I designed all five channels in KiCad and simulated one channel before building anything. In Prototype 1 the sensor sat on the supply side: with a nominal 25 kΩ sensor and a 3.3 V supply, that gives about **0.94 V** at the ADC input, falling as the finger bends. For Prototype 2 I flipped it (more below), which gives about **2.36 V**, rising with bending. In both cases the KiCad simulation matched my hand calculation.

<!-- PHOTO / SCREENSHOT: KiCad schematic of the five-channel divider -->

## Prototype 1: When the Wiring Is the Problem

Prototype 1 proved the concept: the XIAO ESP32-S3 read the flex sensors and the MPU6050 (found on I²C at address `0x68`) at the same time.

But once more fingers were connected, readings became unstable. Channels jumped to `0` or `4095`, or drifted by hundreds of counts while the glove sat completely still.

<table><tr><td width="33%"><img src="photos/p1-mpu6050-v2.jpg" alt="MPU6050 IMU wired over I²C"><br><sub>MPU6050 IMU wired over I²C</sub></td><td width="33%"><img src="photos/p1-mpu6050_serial-v2.jpg" alt="First IMU readings on the XIAO ESP32-S3"><br><sub>First IMU readings on the XIAO ESP32-S3</sub></td><td width="33%"><img src="photos/p1-unstable_readings-v2.jpg" alt="The problem: thumb, ring and pinky stuck at 4095, index at 0"><br><sub>The problem: thumb, ring and pinky stuck at 4095, index at 0</sub></td></tr></table>

Instead of blaming the sensors, I disconnected each one and measured it directly with a multimeter:

| Finger | Straight resistance |
| ------ | ------------------- |
| Thumb  | ~29 kΩ |
| Index  | ~32 kΩ |
| Middle | ~33 kΩ |
| Ring   | ~30 kΩ |
| Pinky  | ~27.7 kΩ |

All five were healthy, and their resistance rose when bent. The problem had two parts. Electrically, it was the chain of temporary connections: solid-core wire, Dupont adapters, breadboard rows and jumpers, all being pulled around by a moving hand. At one point a wire had simply slipped into the wrong breadboard row. Mechanically, the sensors were held on by three stitched thread loops per finger, so they could shift and bend on their own between the loops instead of following the finger.

This changed the question from *"why don't the sensors work?"* to *"how do you build a wearable sensing system that stays reliable?"*

## Prototype 2: Building It to Last

For the second glove, my teammate made fabric pockets to hold the sensors (first held on with double-sided tape, then fabric glue), and I rebuilt the electronics:

* New sensors with **stranded wire** and **heat-shrink strain relief** at each joint
* The breadboard replaced by a **soldered perfboard** with its own 3.3 V and ground rails
* Fewer detachable connections between the glove and the electronics
* The voltage divider **flipped**, with the sensor now on the ground side, so the voltage rises as the finger bends

<table><tr><td width="50%"><img src="photos/p2-sensor_heatshrink-v2.jpg" alt="Stranded leads with heat-shrink strain relief"><br><sub>Stranded leads with heat-shrink strain relief</sub></td><td width="50%"><img src="photos/p2-first_pocket-v2.jpg" alt="Early Prototype 2: the first pocket, held on with double-sided tape"><br><sub>Early Prototype 2: the first pocket, held on with double-sided tape before we switched to fabric glue</sub></td></tr></table>

A perfboard lesson: on a breadboard, holes in a row are already connected. On perfboard, **nothing is connected unless you connect it**. A stray jumper once tied all five divider resistors together; measuring 2 kΩ to ground (five 10 kΩ resistors in parallel) gave it away.

**Result:** with the Arduino Nano RP2040 Connect mounted on the perfboard, four channels held steady within a few ADC counts. The readings (~3080) matched the prediction for a ~30 kΩ sensor in the flipped divider: about 2.48 V, or ~3070 on a 12-bit ADC. The Nano's built-in IMU also checked out: lying still, it measured about 1 g in total, which is just gravity, as it should be.

<table><tr><td width="33%"><img src="photos/p2-perfboard_rails-v2.jpg" alt="Perfboard with its own 3.3 V and ground rails"><br><sub>Perfboard with its own 3.3 V and ground rails</sub></td><td width="33%"><img src="photos/p2-perfboard_resistors-v2.jpg" alt="The five 10 kΩ divider resistors going in"><br><sub>The five 10 kΩ divider resistors going in</sub></td><td width="33%"><img src="photos/p2-sensors_out-v2.jpg" alt="Prototype 2 with the sensors pulled out of their pockets"><br><sub>Prototype 2 with the sensors pulled out of their pockets</sub></td></tr></table>

## Two Controller Architectures

<p align="center">
  <img src="photos/p1-nano_breadboard-v2.jpg" alt="Prototype 1 glove with the Nano RP2040 Connect, still wired through a breadboard" width="400"><br>
  <sub>Trying the Nano RP2040 Connect on the Prototype 1 glove, still wired through a breadboard</sub>
</p>

| | XIAO ESP32-S3 + MPU6050 | Nano RP2040 Connect |
| --- | --- | --- |
| IMU | External board (4 extra wires) | Built in (LSM6DSOX) |
| Size | Very compact | Larger |
| Analog inputs | Five straightforward channels | Four standard (A0–A3); the fifth (A6) behaves differently |
| Wireless | Wi-Fi and Bluetooth | Wi-Fi and Bluetooth |

The Nano removes the external IMU wiring, but its fifth analog channel currently saturates at `4095`. My leading hypothesis is a lower input range on A6, not a broken sensor. Resolving this is the next hardware step.

## Next Steps

1. Solve the fifth-channel (A6) issue
2. Bend-test each finger and check it returns to baseline
3. Wear the glove and check that movement doesn't cause electrical noise
4. Record straight and bent ranges and build the calibration procedure
5. Record repeated gestures and check whether they produce consistent sensor vectors

## Bachelor's Thesis

My bachelor's thesis grows out of this project (supervisor: Niko Nevaranta, LUT). Its focus is **calibration across different hands**: everyone's hand and way of signing is different, so calibration brings each user's sensor readings onto a common scale, letting the glove match a set of finger values to a sign.

Calibration only makes sense once the readings are reliable, so I'm currently working on that first. The final title will be set once the scope is settled.

## What I Learned

* A circuit that works on paper can still fail because of its **connections**
* Measure each part on its own before blaming it
* Wearables need mechanical design (strain relief, wire routing) as much as electrical design
* A prototype that "fails" is doing its job if it tells you what to fix
* When predicted and measured values agree, you can start trusting your data

## Project Scope

This is a three-person team course project. My teammate designed the glove's mechanical side and made the sensor pockets. I led the sensing-circuit design, did all the soldering, wiring and microcontroller programming, tested the controllers, and am leading the calibration work for my thesis.
