# ⚡ Real-Time Smart Energy Meter (v1.0)

A hardware-based **Real-Time Smart Energy Meter and Load Control System** powered by ESP32. This project includes complete hardware design files, a 2-layer PCB layout designed using KiCad 10, 3D mechanical models, fabrication-ready Gerber files, and ERC/DRC verification reports.

The system is designed to monitor AC voltage and current, measure energy consumption, display readings, and control electrical loads using relay modules.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [Project Gallery](#-project-gallery)
- [Hardware Specifications](#️-hardware-specifications)
- [System Architecture](#-system-architecture)
- [Subsystem and GPIO Mapping](#-subsystem-and-gpio-mapping)
- [Repository Structure](#-repository-structure)
- [PCB Design Details](#-pcb-design-details)
- [3D Mechanical Models](#-3d-mechanical-models)
- [Design Verification and Audit](#-design-verification-and-audit)
- [Getting Started](#-getting-started)
- [PCB Fabrication](#-pcb-fabrication)
- [Safety Notice](#️-safety-notice)
- [License](#-license)

---

## 🔍 Project Overview

The Real-Time Smart Energy Meter is an ESP32-based hardware platform designed for monitoring AC electrical parameters and controlling connected electrical loads.

It integrates current and voltage sensing modules, a dual-channel relay module, and an I2C LCD display.

### Main Components

- ESP32-WROOM Development Board
- ACS712 AC Current Sensor Modules (2)
- ZMPT101B AC Voltage Sensor Module
- 2-Channel 5V Relay Module
- 16×2 I2C LCD Display
- Status LEDs and Push Buttons

---

## ✨ Key Features

- Real-time AC voltage and current monitoring.
- Dual-channel current sensing.
- AC voltage measurement using ZMPT101B.
- Load switching through a 2-channel relay module.
- LCD-based monitoring interface.
- ESP32-based GPIO control and interfacing.
- Dedicated ESP32 antenna keepout region.
- Dual-layer PCB with GND copper pours and stitching vias.
- 3D mechanical clearance verification.
- Fabrication-ready Gerber and drill files.
- Schematic ERC and PCB DRC verification.

---

## 📸 Project Gallery

### 1. 3D PCB Visualization

The 3D model illustrates the physical component placement, PCB arrangement, and overall mechanical design.

![3D PCB Design](3D.png)

### 2. PCB Layout

The PCB layout illustrates the 2-layer board design, component footprints, routing, and copper connections.

![PCB Layout](PCB.png)

---

## ⚙️ Hardware Specifications

| Parameter | Specification |
|---|---|
| Microcontroller | ESP32-WROOM (38-Pin DevKit) |
| PCB Dimensions | 155.5 mm × 107.5 mm |
| PCB Layers | 2 Layers |
| PCB Material | FR-4 |
| Board Thickness | 1.6 mm |
| Signal Track Width | 0.3 mm |
| +5V Power Track Width | 0.8 mm |
| Ground Planes | Top and Bottom GND Copper Pours |
| Via Configuration | Ground Stitching Vias |
| Corner Routing | 45° Chamfered Corners |
| Design Software | KiCad 10.0+ |

---

## 🔌 System Architecture

The system consists of the following functional blocks:

1. **Voltage Sensing:** ZMPT101B measures AC voltage.
2. **Current Sensing:** Two ACS712 modules measure current through separate sensing channels.
3. **Processing Unit:** ESP32 receives sensor signals through its ADC-capable GPIO pins.
4. **Load Control:** A 2-channel relay module controls connected electrical loads.
5. **Display Unit:** The 16×2 I2C LCD displays monitoring information.
6. **User Interface:** Push buttons and LEDs provide basic user interaction and status indication.

---

## 📍 Subsystem and GPIO Mapping

| Subsystem | Reference | Interface / GPIO Mapping | Module Dimensions |
|---|---|---|---|
| Microcontroller | J1, J2 | ESP32-WROOM via dual 1×19 sockets | 38-pin DevKit |
| Current Sensor 1 | SENSOR1 | GPIO35 | 13 × 31 mm |
| Current Sensor 2 | SENSOR2 | GPIO32 | 13 × 31 mm |
| Voltage Sensor | J5 | GPIO34 | 22 × 49 mm |
| Relay Module | RELAY1 | GPIO27 (IN1), GPIO26 (IN2) | 38.5 × 50.5 mm |
| LCD Display | J3 | GPIO21 (SDA), GPIO22 (SCL) | 80 × 36 mm |
| Status LED 1 | D1 | GPIO2 via 1 kΩ resistor | PCB-mounted |
| Status LED 2 | D2 | GPIO4 via 1 kΩ resistor | PCB-mounted |
| Push Button 1 | SW1 | GPIO13 to GND | PCB-mounted |
| Push Button 2 | SW2 | GPIO14 to GND | PCB-mounted |

### Connector Pin Configuration

**ACS712 Current Sensor (1×3)**

| Pin | Signal |
|---|---|
| 1 | +5V |
| 2 | OUT |
| 3 | GND |

**ZMPT101B Voltage Sensor (1×4)**

| Pin | Signal |
|---|---|
| 1 | NC |
| 2 | GND |
| 3 | OUT |
| 4 | +5V |

**2-Channel Relay Module (1×4)**

| Pin | Signal |
|---|---|
| 1 | GND |
| 2 | IN2 |
| 3 | IN1 |
| 4 | +5V |

**I2C LCD Display (1×4)**

| Pin | Signal |
|---|---|
| 1 | GND |
| 2 | +5V |
| 3 | SDA |
| 4 | SCL |

---

## 📁 Repository Structure

```text
Real_time_Energy_meter/
│
├── 3dmodels/
│   ├── ESP32_DevKitC_V4_38Pin.step
│   ├── ACS712_Module_13x31mm.step
│   ├── ZMPT101B_Module_22x49mm.step
│   ├── Relay_2Ch_38.5x50.5mm.step
│   └── LCD_1602_I2C_80x36mm.step
│
├── 3D.png
├── PCB.png
│
├── GERBER FILES.zip
├── Smart_Energy_Meter_Report.pdf
│
├── smart_energy_meter.kicad_pro
├── smart_energy_meter.kicad_sch
├── smart_energy_meter.kicad_pcb
├── smart_energy_meter.kicad_prl
│
├── SmartEnergyMeter.kicad_sym
├── sym-lib-table
│
├── LICENSE
└── README.md
```

---

## 🖥️ PCB Design Details

The PCB is designed as a **2-layer board using KiCad 10**.

### PCB Design Highlights

- Board size: 155.5 mm × 107.5 mm.
- Top and bottom copper layers with GND pours.
- Ground stitching vias for improved grounding.
- 0.3 mm signal tracks.
- 0.8 mm +5V power tracks.
- 45° chamfered track corners.
- Dedicated ESP32 antenna keepout region on both copper layers.
- Dedicated mounting holes for external modules.
- Component placement designed around mechanical clearance.

---

## 🧩 3D Mechanical Models

The repository includes STEP models for mechanical integration and clearance verification.

| Component | STEP Model |
|---|---|
| ESP32 DevKitC V4 | `ESP32_DevKitC_V4_38Pin.step` |
| ACS712 Module | `ACS712_Module_13x31mm.step` |
| ZMPT101B Module | `ZMPT101B_Module_22x49mm.step` |
| 2-Channel Relay | `Relay_2Ch_38.5x50.5mm.step` |
| 1602 I2C LCD | `LCD_1602_I2C_80x36mm.step` |

---

## ✅ Design Verification and Audit

The hardware design was checked using KiCad command-line verification tools and a custom track-bend audit script.

| Verification | Tool / Command | Result |
|---|---|---|
| Schematic ERC | `kicad-cli sch erc --severity-all` | PASS |
| PCB DRC & Schematic Parity | `kicad-cli pcb drc --schematic-parity --severity-all` | PASS |
| Track Bend Audit | `check_no_90.py` | PASS |

### Verification Results

| Parameter | Verified Result |
|---|---:|
| ERC Errors | 0 |
| ERC Warnings | 0 |
| DRC Violations | 0 |
| Unconnected Pads | 0 |
| Footprint Errors | 0 |
| Track Segments Audited | 87 |
| Vias Audited | 38 |
| 90° Track Joints | 0 |

**Overall Result:** All reported schematic and PCB verification checks passed.

---

## 🚀 Getting Started

### 1. Install KiCad

Download and install KiCad 10.0 or later.

[Download KiCad](https://www.kicad.org/download/)

### 2. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 3. Open the Project

1. Navigate to the cloned repository.
2. Open `smart_energy_meter.kicad_pro` in KiCad.
3. Ensure the `3dmodels/` directory remains in the repository root.
4. Open the schematic editor to inspect the circuit.
5. Open the PCB editor to inspect the 2-layer board layout.

### 4. View the Design Report

Open `Smart_Energy_Meter_Report.pdf` to explore:

- Complete schematic design.
- PCB front copper layer (F.Cu).
- PCB back copper layer (B.Cu).
- 2D PCB layout.
- 3D mechanical renders.
- Design verification and audit results.

---

## 🏭 PCB Fabrication

The repository includes fabrication-ready Gerber and drill files.

### Fabrication Steps

1. Download `GERBER FILES.zip`.
2. Extract the Gerber and drill files.
3. Upload the files to a PCB manufacturing service.
4. Configure the board as a 2-layer, 1.6 mm FR-4 PCB.
5. Review the manufacturer's fabrication preview before ordering.

Suggested PCB manufacturers:

- [JLCPCB](https://jlcpcb.com/)
- [PCBWay](https://www.pcbway.com/)

---

## ⚠️ Safety Notice

This project interfaces with AC electrical systems. Mains voltage can cause serious injury or death.

- Do not touch exposed AC terminals while powered.
- Use properly rated insulation, connectors, fuses, and enclosures.
- Maintain adequate isolation and clearance between mains and low-voltage circuitry.
- Verify relay ratings and sensor isolation before connecting actual loads.
- Have the design reviewed by a qualified electrical professional before mains operation.

**Important:** ERC/DRC passing confirms design-rule checks, not electrical safety certification or functional validation.

---

## 📄 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

---

**Designed using KiCad 10 | ESP32-Based Hardware Design Project**
