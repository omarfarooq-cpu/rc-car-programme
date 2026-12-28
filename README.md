# Bluetooth RC Car — Arduino & L298N

> Embedded firmware for a Bluetooth-controlled RC car built with Arduino and an L298N dual H-bridge motor driver, operated via single-character serial commands from an Android app.

[![Platform](https://img.shields.io/badge/Platform-Arduino-00979D?logo=arduino&logoColor=white)](#hardware--pinout)
[![Motor Driver](https://img.shields.io/badge/Driver-L298N-blue)](#hardware--pinout)
[![Baud Rate](https://img.shields.io/badge/Serial-9600%20baud-informational)](#command-protocol)
[![Simulation](https://img.shields.io/badge/Tinkercad-Simulation-FF6F00?logo=autodesk&logoColor=white)](https://www.tinkercad.com/things/3PTP1UfIMQA-rc-car)

---

## Overview

This project implements wireless directional control for a two-channel DC motor chassis using an **Arduino**, an **L298N motor driver**, and a serial **Bluetooth module** paired with an Android controller app. The microcontroller listens on hardware `Serial` at **9600 baud** and drives the four L298N direction inputs (`IN1`–`IN4`) based on received command characters.

- **Tinkercad Simulation:** [tinkercad.com/things/3PTP1UfIMQA-rc-car](https://www.tinkercad.com/things/3PTP1UfIMQA-rc-car)

---

## Key Features

- Single-character Bluetooth/Serial command interface at `9600` baud
- Five motion states: **Forward**, **Backward**, **Left**, **Right**, and **Stop**
- Safe startup state — `stopCar()` is called immediately in `setup()`
- Verified virtual circuit available on **Tinkercad**

---

## Hardware & Pinout

| L298N Pin | Arduino Digital Pin | Macro in `rc car.c` |
|---|---|---|
| `IN1` | `D2` | `#define IN1 2` |
| `IN2` | `D3` | `#define IN2 3` |
| `IN3` | `D4` | `#define IN3 4` |
| `IN4` | `D5` | `#define IN4 5` |

Required components:
- Arduino board (e.g., Arduino Uno)
- L298N Dual H-Bridge Motor Driver
- Bluetooth serial module (e.g., HC-05 / HC-06) wired to Arduino `RX`/`TX`
- DC gear motors, chassis, and battery supply
- Android Bluetooth RC controller app sending ASCII characters `F`, `B`, `L`, `R`, `S`

---

## Command Protocol

| Character | Function | `IN1` (D2) | `IN2` (D3) | `IN3` (D4) | `IN4` (D5) |
|---|---|:---:|:---:|:---:|:---:|
| `F` | `forward()` | `HIGH` | `LOW` | `HIGH` | `LOW` |
| `B` | `backward()` | `LOW` | `HIGH` | `LOW` | `HIGH` |
| `L` | `left()` *(pivot)* | `LOW` | `LOW` | `HIGH` | `LOW` |
| `R` | `right()` *(pivot)* | `HIGH` | `LOW` | `LOW` | `LOW` |
| `S` | `stopCar()` | `LOW` | `LOW` | `LOW` | `LOW` |

---

## Repository Structure

```text
rc-car-programme/
├── rc car.c    # Arduino sketch controlling the L298N motor driver via Serial
└── README.md   # Project documentation
```

---

## Getting Started

1. **Try the simulation online:** Open the [Tinkercad RC Car simulation](https://www.tinkercad.com/things/3PTP1UfIMQA-rc-car).
2. **Flash to Arduino hardware:**
   - Clone this repository:
     ```bash
     git clone https://github.com/omarfarooq-cpu/rc-car-programme.git
     ```
   - Open `rc car.c` and copy its contents into a new sketch in the **Arduino IDE** (saved as a `.ino` file inside a matching folder, since the IDE requires `.ino` sketches rather than `.c` with spaces).
   - Select your board and COM port, **temporarily disconnect the Bluetooth module's `RX`/`TX` pins** if using hardware `Serial`, and click **Upload**.
   - Reconnect the Bluetooth module, pair with your Android controller app, and send `F`, `B`, `L`, `R`, or `S` at **9600 baud**.

---

## Author

**Mohamed Omar Farooq**  
B.Tech ECE, B.S. Abdur Rahman Crescent Institute of Science and Technology

- LinkedIn: [linkedin.com/in/mohamed-omar-farooq-693630300](https://www.linkedin.com/in/mohamed-omar-farooq-693630300/)
- Portfolio: [farooqengineertech.netlify.app](https://farooqengineertech.netlify.app)
- GitHub: [@omarfarooq-cpu](https://github.com/omarfarooq-cpu)
