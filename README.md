# 🚆 Smart Railway Platform Safety Monitor

An FPGA-based railway platform safety monitoring prototype that uses an IR obstacle avoidance sensor and an HC-SR04 ultrasonic sensor to detect potential hazards, with LED and buzzer alerts implemented in **Verilog HDL** on the **PYNQ-Z2**.

![Status](https://img.shields.io/badge/Project%20Status-Completed-brightgreen)
![HDL](https://img.shields.io/badge/HDL-Verilog-blue)
![Board](https://img.shields.io/badge/Board-PYNQ--Z2-orange)
![Tool](https://img.shields.io/badge/Vivado-2017.4-red)
![Simulation](https://img.shields.io/badge/RTL%20Simulation-Passed-brightgreen)
![Hardware](https://img.shields.io/badge/Hardware%20Validation-Completed-brightgreen)

> **Project Status: Completed.** RTL design, simulation, PYNQ-Z2 FPGA implementation, sensor interfacing and physical hardware validation are complete.

> ⚠️ This is an **educational prototype**. It is not certified railway safety equipment.

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [System Architecture](#️-system-architecture)
- [Block Diagram](#-block-diagram)
- [Hardware Requirements](#-hardware-requirements)
- [Software Requirements](#-software-requirements)
- [RTL Module Description](#-rtl-module-description)
- [Working Principle](#️-working-principle)
- [Hazard Classification and Alert Logic](#-hazard-classification-and-alert-logic)
- [Simulation and Verification](#-simulation-and-verification)
- [Test Results](#-test-results)
- [Repository Structure](#-repository-structure)
- [Future Improvements](#-future-improvements)
- [Hardware Implementation Status](#-hardware-implementation-status)
- [Safety and Limitations](#️-safety-and-limitations)
- [Author and Contributors](#-author-and-contributors)

---

## 📖 Project Overview

Objects or people close to a platform edge can create a hazardous situation. This project uses an FPGA to monitor such a zone with two sensing methods:

- An **IR obstacle avoidance sensor**, which provides a digital obstacle indication.
- An **HC-SR04 ultrasonic sensor**, which provides an Echo pulse proportional to distance.

The design processes both inputs, classifies the condition into one of four states and drives the LEDs and buzzer.

| Parameter | Value |
|---|---|
| Target board | PYNQ-Z2 (Zynq-7020) |
| Target FPGA part | `xc7z020clg400-1` |
| Target PL clock | 125 MHz |
| Ultrasonic distance threshold | 30 cm |
| Design language | Verilog HDL |

---

## 🎯 Objectives

- Detect potential hazards using IR and ultrasonic sensors.
- Generate the trigger signal and measure the Echo pulse width in hardware.
- Calculate object distance in centimetres.
- Classify conditions as Normal, Warning, Critical or Sensor Fault.
- Provide visual and audible alerts.
- Verify the modular RTL design in simulation and on hardware.

---

## 🏗️ System Architecture

The design has three stages, integrated by `top_module.v`:

1. **Sensing:** `ir_sensor.v` and `ultrasonic_sensor.v` interface with the sensors.
2. **Decision:** `hazard_detection.v` produces a 2-bit hazard status.
3. **Actuation:** `alert_controller.v` drives the LEDs and buzzer.

---

## 🧩 Block Diagram

```mermaid
flowchart TD
    A[IR Obstacle Sensor] --> B[IR Sensor Module]
    C[HC-SR04 Ultrasonic Sensor] --> D[Ultrasonic Sensor Module]

    B --> E[Hazard Detection Module]
    D --> E

    E --> F{Hazard Classification}

    F --> G[Alert Controller]

    G --> H[Green LED]
    G --> I[Yellow LED]
    G --> J[Red LED]
    G --> K[Buzzer]

    L[125 MHz Clock] --> B
    L --> D
    L --> G

    M[Top Module] -. Integrates RTL Modules .-> E
```

---

## 🔧 Hardware Requirements

| Component | Purpose |
|---|---|
| PYNQ-Z2 (Zynq-7020) | FPGA development board |
| IR obstacle avoidance sensor | Digital obstacle detection |
| HC-SR04 ultrasonic sensor | Distance measurement |
| Green, Yellow and Red LED indications | Visual status |
| Buzzer | Audible alert |
| Level shifter or resistor divider | Reduces the 5 V Echo signal to 3.3 V |
| Buzzer driver circuit (if required) | Supplies current beyond FPGA pin limits |
| Resistors, breadboard, jumper wires | External interfacing |

> ⚠️ **Voltage warning:** The HC-SR04 Echo output is typically 5 V, while PYNQ-Z2 I/O pins are 3.3 V. **Never connect Echo directly to the FPGA.** Also confirm that the IR sensor output does not exceed 3.3 V.

---

## 💻 Software Requirements

| Software | Purpose |
|---|---|
| Xilinx Vivado 2017.4 | RTL design, simulation, synthesis and implementation |
| Vivado Simulator (XSim) | Behavioral simulation |
| Git | Version control |

---

## 🧠 RTL Module Description

All five RTL modules have been developed in Verilog HDL.

| Module | Responsibility |
|---|---|
| `ir_sensor.v` | Processes the IR sensor input and detects obstacles. |
| `ultrasonic_sensor.v` | Generates the trigger signal, measures the Echo pulse duration and calculates distance in centimetres. |
| `hazard_detection.v` | Combines sensor information and classifies the hazard condition. |
| `alert_controller.v` | Controls the LEDs and buzzer according to the hazard status. |
| `top_module.v` | Integrates all modules into one complete system. |

---

## ⚙️ Working Principle

### IR obstacle detection

The IR module emits infrared light and senses the reflection from a nearby object. `ir_sensor.v` processes its digital output to indicate whether an obstacle is present.

### Ultrasonic distance measurement

1. The FPGA sends a trigger pulse of at least 10 µs to the HC-SR04.
2. The sensor emits an ultrasonic burst.
3. The Echo signal stays HIGH for the round-trip travel time of the sound.
4. The FPGA measures this time and calculates the distance:

```text
Distance (cm) ≈ Echo pulse width (µs) / 58
```

The factor of 58 accounts for the speed of sound and the round trip to the object and back. With a 125 MHz clock (8 ns period), the 30 cm threshold corresponds to an Echo pulse of about 1,740 µs, or 217,500 clock cycles.

---

## 🚦 Hazard Classification and Alert Logic

| Status | State | Condition | Output |
|:---:|---|---|---|
| `00` | 🟢 NORMAL | No obstacle detected | Green LED ON |
| `01` | 🟡 WARNING | Obstacle detected by either sensor | Yellow LED ON |
| `10` | 🔴 CRITICAL | Both sensors detect an obstacle within the configured 30 cm threshold | Red LED and buzzer ON |
| `11` | ⚠️ SENSOR FAULT | Invalid ultrasonic measurement | Red LED and buzzer blink |

---

## 🧪 Simulation and Verification

| Testbench | Verification target |
|---|---|
| `tb_hazard_detection.v` | Hazard classification logic |
| `tb_alert_controller.v` | LED and buzzer control |
| `tb_top_module.v` | Complete integrated system |

The complete system testbench was executed successfully in Vivado 2017.4.

To run it:

1. Create an RTL project for part `xc7z020clg400-1`.
2. Add the RTL files as design sources and the testbenches as simulation sources.
3. Set `tb_top_module` as the simulation top.
4. Select **Run Simulation → Run Behavioral Simulation**, then **Run All**.

---

## ✅ Test Results

RTL simulation results:

| Test | Condition | Distance | Expected Status | Result |
|---|---|---:|---|---|
| 1 | Normal condition | 49 cm | 00 | PASS |
| 2 | IR obstacle detected | 49 cm | 01 | PASS |
| 3 | Ultrasonic obstacle detected | 19 cm | 01 | PASS |
| 4 | Both sensors detect obstacle | 19 cm | 10 | PASS |
| 5 | Sensor fault / timeout | 19 cm | 11 | PASS |

**All five RTL simulation test cases passed.**

---
---

## 📸 Simulation and Implementation Results

### 1. RTL Behavioral Simulation

The complete system was verified using the Vivado behavioral simulator. The waveform shows the sensor inputs, ultrasonic distance measurement, hazard status and corresponding LED and buzzer outputs.

![RTL Simulation](Simulation.jpg)

### 2. FPGA Synthesis Result

The synthesized design view shows the mapped FPGA resources and the implementation of the RTL design for the Zynq-7020 device.

![Synthesis Result](Sysnthesis.jpg)

### 3. FPGA Implementation and Power Analysis

The implementation results include the FPGA design view and the estimated on-chip power analysis generated using Vivado.

![Implementation Result](Implementation.jpg)

---
## 📁 Repository Structure

```text
Smart-Railway-Platform-Safety-Monitor/
├── rtl/
│   ├── ir_sensor.v
│   ├── ultrasonic_sensor.v
│   ├── hazard_detection.v
│   ├── alert_controller.v
│   └── top_module.v
├── tb/
│   ├── tb_hazard_detection.v
│   ├── tb_alert_controller.v
│   └── tb_top_module.v
└── README.md
```

---

## 🚀 Future Improvements

- **Sensor calibration:** Compare readings with known distances and tune the IR sensitivity.
- **Improved fault handling:** Filter occasional invalid readings, require consecutive failures before declaring a fault and verify recovery.
- **Extended coverage:** Add more sensor nodes along the platform.

---

## 🔌 Hardware Implementation Status

| Stage | Status |
|---|---|
| RTL design using Verilog HDL | ✅ Completed |
| Development of all five RTL modules | ✅ Completed |
| Testbench development | ✅ Completed |
| RTL simulation (5 of 5 test cases passed) | ✅ Completed |
| FPGA implementation on PYNQ-Z2 | ✅ Completed |
| Physical sensor interfacing | ✅ Completed |
| Physical hardware validation | ✅ Completed |

---

## ⚠️ Safety and Limitations

- This is an **educational prototype**, **not certified railway safety equipment**. Do not use it to protect passengers or control railway operations.
- Two sensors cover only a limited area.
- IR performance is affected by sunlight and surface reflectivity.
- HC-SR04 readings are affected by temperature, angled or soft surfaces and acoustic interference.
- The system does not distinguish between people, luggage or other objects.
- Real deployment would require redundancy, fail-safe design and compliance with railway standards.

---

## 👤 Author and Contributors

| Name | Role | Institution |
|---|---|---|
| Poornaesshwar T | Project Developer | R.M.K. College of Engineering and Technology |
