# E-Paper Shift Display

A removable e-paper checklist for LUT's JHC Prototype Lab, so the day's tasks carry over from one shift to the next. It also shows which lab assistants are on shift, pulled from the lab's shared schedule.

**Status:** In progress

**Project type:** Own project for the lab (idea, hardware and code)

**Main parts:** ESP32 (NodeMCU) and a Waveshare 7.5" three-colour (black/white/red) e-paper display

**Skills:** ESP32 programming, SPI displays, Wi-Fi, working with Google Sheets data

<p align="center">
  <img src="photos/first_layout.jpg" alt="First layout on the e-paper display: who is on shift and the daily checklist" width="400">
</p>

<!-- PHOTO: finished display, once mounted -->

## Why I Built It

At JHC, every day of the week has its own checklist of tasks. But if I work the morning shift and someone comes after me, they can't see what I've finished and what I haven't, so the daily tasks weren't getting done.

So I proposed a display that holds the checklist: you can take it off the wall, carry it around, and press to check a task off. While we were at it, it also shows who's on shift, so our supervisor can see that at a glance instead of scanning the QR code on the wall.

My supervisor liked the idea and asked me to find what we'd need, so I compared displays and parts across suppliers like Reichelt and DigiKey, looking for one big enough to read that wasn't too expensive. Along the way I learned that e-paper panels need a driver board.

## How It Works

```mermaid
flowchart LR
    A["Shared Google Sheet<br/>(shift schedule + daily tasks)"] --> B["ESP32<br/>over lab Wi-Fi"]
    B --> C["7.5 inch e-paper display<br/>(black / white / red)"]
```

The ESP32 connects to the lab Wi-Fi, reads the schedule, and draws who's on shift and the day's checklist on the e-paper screen.

**Why e-paper?** It only uses power when the image changes, it's readable from across the room, and a schedule doesn't need to refresh every second.

## Progress

* ✅ Display wired to the ESP32 and the first test image rendered
* ✅ Reading the live schedule from the Google Sheet
* ✅ First layout drawn: lab header, who's on shift with times, and a daily checklist (test item), all pulled live from the Sheet
* ⬜ Check-off for completed daily tasks
* ⬜ Enclosure, cut on the lab's wood CNC

<!-- PHOTO: next progress shot -->
