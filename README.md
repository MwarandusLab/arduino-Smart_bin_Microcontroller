# Smart Bin — Microcontroller (Arduino)

An Arduino sketch for a **smart bin** whose lid opens automatically: an IR sensor detects a user and a stepper motor drives the lid.

---

## What it does

Reads an IR proximity sensor and, on detection, drives a 4-wire stepper motor to open (and later close) the bin lid, with a serial link for status.

## Tech stack

| | |
|---|---|
| MCU | Arduino |
| Sensor | IR proximity |
| Actuation | 4-wire stepper (pins 7/4/3/2) |
| Comms | `SoftwareSerial` |

## Project structure

```
Smart_bin_Microcontroller.ino   IR detect → stepper-driven lid
```

## Getting started

1. Open in Arduino IDE; wire the IR sensor and stepper.
2. Upload.

---

© MwarandusLab. All rights reserved.
