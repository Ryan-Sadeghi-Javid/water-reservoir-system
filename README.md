# Water Reservoir Irrigation Controller (STM32 / Embedded Systems)

An embedded controller for an energy-efficient irrigation system with a central reservoir, **one pump**, and **three irrigation zones** at different elevations. The system fills the reservoir overnight from an inlet spring, then irrigates zones during the day using **different pump speeds (head/pressure requirements)** and a **servo-based distributor**.

---

## Project Highlights

- **End-to-end control loop:** scheduled operation → pipeline selection → sensing → actuation → telemetry  
- **Deterministic scheduling:** exactly **one active pipeline** at a time (Inlet *or* one Zone)  
- **Real-time measurement:** interrupt-based RPM capture + periodic reservoir depth sensing  
- **Clear operational modes:** SETUP for configuration, RUN for autonomous execution  
- **Built-in safety:** immediate shutdown + visible alerts when reservoir reaches 0%  

---

## Features

- **Two-mode firmware (SETUP / RUN):** configure schedule + speeds, then execute automatically  
- **Scaled-time clock:** demos a full 24-hour schedule in minutes  
- **MCU peripherals:** UART, ADC, PWM (timers), GPIO, interrupts  
- **Pump control:** DC motor PWM speed control with RPM feedback  
- **Pipeline routing:** servo-based distributor selects Inlet / Zone 1 / Zone 2 / Zone 3  
- **Live status outputs:**
  - UART telemetry log rows  
  - 7-segment display shows reservoir depth %  
- **Safety shutdown:** motor OFF + alerts when reservoir reaches 0%  

---

## System Overview

### Physical flow
- Reservoir fills via **INLET** pipe connected to an underground spring (typically overnight).  
- During the day, the controller irrigates **Zone 1 / Zone 2 / Zone 3** one at a time.  
- Zones are at different elevations, so they require different head pressure → **different PWM/RPM setpoints**.  

### Scheduling rule
At any moment, **only one pipeline connection** (Inlet or a single Zone) is active. No schedule overlap is allowed.

---

## Hardware

- **STM32 Nucleo** (main controller)  
- **Ultrasonic distance sensor** (reservoir water level)  
- **Brushed DC motor + motor controller** (pump drive via PWM)  
- **RPM sensor** (interrupt-driven speed measurement)  
- **Servo motor** (selects Inlet vs Zone outlet on distributor)  
- **RGB LED** (shows selected pipeline; **Inlet = Purple**)  
- **Dual 7-segment display (timer board)** (reservoir depth % 0–99)  
- **Potentiometer** (manual speed input option)  
- **User inputs:** Nucleo **B1** pushbutton + mode LED (LD2)  

---

## MCU Interfaces Used

- **UART:** terminal UI + runtime status logs  
- **ADC:** potentiometer sampling (manual motor control option)  
- **PWM (timers):**
  - motor speed control  
  - servo positioning  
- **External interrupt:** RPM tick capture / timing  
- **GPIO:** RGB LED, mode LED, 7-seg display signaling  

---

## Firmware Design

### Modes

#### 1) SETUP Mode (on reset)
- Motor **OFF** by default  
- User configures:
  - pipeline order (Inlet + zones)  
  - motor speed selection per pipeline (preset PWM options; inlet may allow manual pot control)  
  - wall-clock schedule (start/stop hours)  
- After setup, system waits for **B1** to start RUN mode.  

#### 2) RUN Mode
- Executes a **24-hour plan** using a **scaled-time clock**  
- Each scheduled “hour”:
  - position servo to select pipeline (Inlet / Zone 1 / Zone 2 / Zone 3)  
  - update RGB LED to pipeline color (Inlet = Purple)  
  - measure reservoir depth  
  - command motor PWM (or pot-driven speed if selected)  
  - compute RPM from sensor ticks (real-time RPM)  
  - print status via UART + update 7-seg display at least once per hour  

---

## Scaled-Time Clock

To simulate a full day quickly:
- **24 wall-clock hours → 4.8 minutes real time**  
- **1 wall-clock hour → 12 seconds real time**  
- Time runs **~300× faster than real time**  

---

## UART Telemetry

During RUN mode, logs print as a consistent row format.

### Columns
`Wall-Clock Hour (and optional minutes) | Zone/Inlet | Motor Speed %PWM | Motor RPM | Reservoir Depth %`

### Example (illustrative)
```text
08:00 | ZONE_1 | 85% | 3120 RPM | 74%
