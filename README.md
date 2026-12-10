<div align="center">

<img src="assets/project-mascot.svg" width="100%" alt="LASER GUARDIAN illustrated mascot"/>

</div>

---

# Arduino Laser Security System

Arduino-based laser security system with arm/disarm functionality, automatic baseline calibration, and audio-visual alarm feedback.

## Overview

![Section](https://img.shields.io/badge/SECTION_01-Overview-5eead4?style=flat-square&labelColor=172b32)

This project uses a photoresistor (light sensor) connected to an Arduino Uno to detect when a laser beam (or ambient light path) is interrupted. On startup, the system automatically calibrates itself to the room's baseline light level, then can be armed or disarmed with a physical push button. When armed and the light path is broken, the system triggers a siren-style tone sweep and flashing LEDs.

## How It Works

![Section](https://img.shields.io/badge/SECTION_02-How_It_Works-5eead4?style=flat-square&labelColor=172b32)

1. **Calibration** – On startup, the Arduino samples the light sensor repeatedly to establish a stable baseline reading and sets a detection threshold slightly below it.
2. **Arm / Disarm** – A push button toggles the system state. A green LED indicates disarmed, a red LED indicates armed, with a short tone as feedback.
3. **Detection** – While armed, if the sensor reading drops below the calibrated threshold (beam interrupted), the system is triggered.
4. **Alarm** – On trigger, the buzzer sweeps through a frequency range and two LEDs flash rapidly to simulate an alarm.

## Components Used

![Section](https://img.shields.io/badge/SECTION_03-Components_Used-5eead4?style=flat-square&labelColor=172b32)

- Arduino Uno
- Photoresistor (light sensor)
- 2x status LEDs (Red / Green)
- 2x alarm indicator LEDs
- Piezo buzzer/speaker
- Push button (arm/disarm)
- Breadboard + jumper wires

## Files

![Section](https://img.shields.io/badge/SECTION_04-Files-5eead4?style=flat-square&labelColor=172b32)

- `laser_security_system.ino` – Full Arduino sketch

## Author

![Section](https://img.shields.io/badge/SECTION_05-Author-5eead4?style=flat-square&labelColor=172b32)

Lubna Alamri
