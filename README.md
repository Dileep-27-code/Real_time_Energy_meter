# Real-Time Smart Energy Meter (v1.0)

An ESP32-based real-time AC energy monitoring and load control system designed using KiCad. This project includes the complete schematic, 2-layer PCB layout, 3D mechanical models, Gerber files, and design verification reports.

## 📌 Project Overview

The **Real-Time Smart Energy Meter** is designed to monitor electrical parameters and control connected loads using an ESP32 microcontroller.

The system integrates current and voltage sensing modules, a relay module, and an I2C LCD display. The PCB is designed to provide connections between these components in a compact and organized layout.

This repository contains the hardware design files and manufacturing outputs required to understand, review, and fabricate the PCB.

## ✨ Features

- ESP32-based monitoring and control architecture.
- AC current sensing using ACS712 modules.
- AC voltage sensing using the ZMPT101B module.
- Two-channel relay interface for load control.
- 16×2 I2C LCD interface.
- Dedicated sensor and peripheral connectors.
- Two-layer PCB design with ground copper pours.
- Dedicated ESP32 antenna keepout region.
- 3D PCB visualization and mechanical models.
- ERC and DRC design verification reports.

## 📸 Project Gallery

### 1. 3D PCB Visualization

![3D PCB Design](./3D.png)

### 2. PCB Layout

![PCB Layout](./PCB.png)

## 🛠️ Hardware Components

| Component | Purpose |
|---|---|
| ESP32 DevKitC V4 (38-pin) | Main microcontroller |
| ACS712 Current Sensor | AC current measurement |
| ZMPT101B Voltage Sensor | AC voltage measurement |
| 2-Channel 5V Relay Module | Load switching and control |
| 16×2 I2C LCD | Display interface |
| LEDs | Status indication |
| Push Buttons | User input |
| 5V Power Supply | Board power |

## 🔌 GPIO Pin Mapping

| Peripheral | ESP32 GPIO | Function |
|---|---:|---|
| ACS712 Sensor 1 | GPIO 35 | Analog current input |
| ACS712 Sensor 2 | GPIO 32 | Analog current input |
| ZMPT101B | GPIO 34 | Analog voltage input |
| Relay Channel 1 | GPIO 27 | Relay control |
| Relay Channel 2 | GPIO 26 | Relay control |
| LCD SDA | GPIO 21 | I2C data |
| LCD SCL | GPIO 22 | I2C clock |
| LED 1 | GPIO 2 | Status indication |
| LED 2 | GPIO 4 | Status indication |
| Push Button 1 | GPIO 13 | User input |
| Push Button 2 | GPIO 14 | User input |

## 📐 PCB Design Specifications

| Parameter | Specification |
|---|---|
| PCB Design Tool | KiCad |
| PCB Layers | 2 Layers |
| Board Dimensions | 155.5 mm × 107.5 mm |
| PCB Thickness | 1.6 mm |
| PCB Material | FR-4 |
| Signal Track Width | 0.3 mm |
| +5V Power Track Width | 0.8 mm |
| Ground Planes | Dual-layer GND copper pours |
| Ground Connections | Stitching vias |
| Board Corners | 45° chamfered |
| Antenna Clearance | Dedicated ESP32 antenna keepout |

## 🧩 System Architecture

The system consists of the following major subsystems:

1. **Microcontroller:** ESP32 acts as the main controller.
2. **Current Measurement:** ACS712 sensors provide analog current signals.
3. **Voltage Measurement:** ZMPT101B provides an analog voltage signal.
4. **Load Control:** A two-channel relay module provides switching interfaces.
5. **Display:** A 16×2 I2C LCD provides a user display interface.
6. **User Interface:** LEDs and push buttons provide status indication and user input.

## 📂 Repository Structure

```text
Real-Time-Smart-Energy-Meter/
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
├── GERBER FILES.zip
├── Smart_Energy_Meter_Report.pdf
├── smart_energy_meter.kicad_pro
├── smart_energy_meter.kicad_sch
├── smart_energy_meter.kicad_pcb
├── smart_energy_meter.kicad_prl
├── SmartEnergyMeter.kicad_sym
├── sym-lib-table
├── LICENSE
└── README.md
```

## 🧪 Design Verification

The design was checked using KiCad command-line verification tools and a custom routing verification script.

| Verification | Result |
|---|---|
| Schematic ERC | PASS |
| ERC Errors | 0 |
| ERC Warnings | 0 |
| PCB DRC | PASS |
| DRC Violations | 0 |
| Unconnected Pads | 0 |
| Footprint Errors | 0 |
| 90° Routing Check | PASS |

### Routing Verification

The custom `check_no_90.py` script reported:

- Total track segments checked: 87
- Total vias: 38
- 90-degree routing joints: 0

**Note:** Passing ERC and DRC checks confirms that the design passed the configured design-rule checks. It does not certify electrical safety, validate the physical assembly, or prove functional operation.

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Open the Project

1. Install KiCad.
2. Open KiCad.
3. Open `smart_energy_meter.kicad_pro`.
4. Review the schematic and PCB layout.

### 3. Review the PCB

Open `smart_energy_meter.kicad_pcb` to inspect:

- Component placement.
- Copper tracks.
- Ground planes.
- Via connections.
- Antenna keepout region.
- Board dimensions.

### 4. View the 3D Model

Open the PCB editor in KiCad and select the 3D Viewer to inspect the board's three-dimensional arrangement.

## 🏭 PCB Fabrication

The repository includes a Gerber archive for PCB manufacturing.

The Gerber files can be uploaded to a PCB fabrication service for manufacturing.

Before ordering a PCB, verify the manufacturing outputs, board dimensions, layer stack-up, clearances, drill files, and component footprints.

## ⚠️ Safety Disclaimer

**Warning: This project involves AC voltage, which can cause serious injury or death.**

- Do not work on energized circuits.
- Use appropriate isolation and protection when working with mains voltage.
- Ensure that sensor modules and relay contacts are rated for the intended electrical conditions.
- Maintain adequate PCB creepage and clearance distances.
- Get the design independently reviewed by a qualified electrical professional before connecting it to mains electricity.
- ERC and DRC passing does not mean the PCB is safe for mains operation.

This repository is intended for educational and hardware-design purposes.

## 📄 Documentation

Refer to `Smart_Energy_Meter_Report.pdf` for additional project documentation.

## 📜 License

This project is licensed under the terms specified in the [LICENSE](./LICENSE) file.

## 👨‍💻 Author

**Dileep**

GitHub: [Dileep-27-code](https://github.com/)
