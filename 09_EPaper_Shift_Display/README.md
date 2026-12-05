# E-Paper Shift Display

A wall display for LUT's JHC Prototype Lab that shows which lab assistants are on shift and the day's tasks, pulled from the lab's shared schedule.

**Status:** In progress

**Project type:** Own project for the lab (idea, hardware and code)

**Main parts:** ESP32 (NodeMCU) and a Waveshare 7.5" three-colour (black/white/red) e-paper display

**Skills:** ESP32 programming, SPI displays, Wi-Fi, working with Google Sheets data

<!-- PHOTO: The display on the wall / on the bench -->

## Why I Built It

At JHC, the assistants keep the shift schedule in a shared Google Sheet, and each shift has daily tasks to hand over to the next. In practice, people didn't always check, and the daily tasks weren't getting done properly.

So: put the information where nobody can miss it, on the wall.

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
* <!-- update: reading the schedule from the Google Sheet -->
* <!-- update: shift + daily task layout -->
* ⬜ Check-off for completed daily tasks
* ⬜ Enclosure, cut on the lab's wood CNC

<!-- PHOTO: First test image on the display -->
