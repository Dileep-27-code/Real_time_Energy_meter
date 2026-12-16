```markdown
# Real-Time Smart Energy Meter (v1.0)

Hardware design files, 2-layer KiCad 10 PCB layout, 3D mechanical renders, and ERC/DRC verification reports for an ESP32-powered real-time AC energy monitoring and load control system.

---

## 📁 Repository Structure

```text
Real_time_Energy_meter/
├── 3dmodels/                                  # 3D STEP models for mechanical clearance verification
│   ├── ESP32_DevKitC_V4_38Pin.step            # 38-pin ESP32 WROOM DevKit model
│   ├── ACS712_Module_13x31mm.step             # ACS712 AC current sensor module
│   ├── ZMPT101B_Module_22x49mm.step           # ZMPT101B AC voltage sensor module
│   ├── Relay_2Ch_38.5x50.5mm.step             # 2-channel 5V relay module
│   └── LCD_1602_I2C_80x36mm.step              # 1602 character LCD with I2C backpack
├── GERBER FILES.zip                           # Fabrication-ready Gerber & drill files
├── Smart_Energy_Meter_Report.pdf              # Complete hardware design, 2D/3D layout & audit report
├── smart_energy_meter.kicad_pro               # KiCad 10 project file
├── smart_energy_meter.kicad_sch               # KiCad 10 schematic design
├── smart_energy_meter.kicad_pcb               # KiCad 10 2-layer PCB layout
├── smart_energy_meter.kicad_prl               # KiCad project local settings
├── SmartEnergyMeter.kicad_sym                 # Custom schematic symbol library
├── sym-lib-table                              # Symbol library lookup table
├── LICENSE                                    # MIT License
└── README.md                                  # Project documentation

```

---

## ⚙️ Hardware Architecture & Specifications

* **Board Dimensions:** `155.5 mm × 107.5 mm`
* **Copper Stackup:** 2-Layer (`1.6 mm` FR-4) with dual-layer GND pours and stitching vias
* **Track Geometry:** `0.3 mm` signal width, `0.8 mm` `+5V` power bus, `45°` chamfered corners everywhere
* **RF Keepout:** Dedicated `ESP32_ANTENNA_KEEPOUT` zone on both `F.Cu` and `B.Cu`

### Subsystem & Pinout Mapping

| Subsystem | Reference(s) | Interface & GPIO Mapping | Module Footprint & Mounting |
| --- | --- | --- | --- |
| **Microcontroller** | `J1`, `J2` | ESP32-WROOM (38-Pin) via dual `1×19` sockets (`25.4 mm` pitch); `+5V` on `J1.1`, `GND` on `J2.19` | `ESP32_ANTENNA_KEEPOUT` on `F.Cu` & `B.Cu` |
| **AC Current Sensors (×2)** | `SENSOR1`, `SENSOR2` | `1×3` headers (`+5V`, `OUT`, `GND`) routed to `GPIO35` & `GPIO32` | `13.0 × 31.0 mm` with M2 holes (`H9–H12`) |
| **AC Voltage Sensor** | `J5` | ZMPT101B `1×4` header (`NC`, `GND`, `OUT`, `+5V`) routed to `GPIO34` | `22.0 × 49.0 mm` with mounting holes (`H5–H8`) |
| **Load Control Relay** | `RELAY1` | 2-Channel 5V Relay `1×4` header (`GND`, `IN2`, `IN1`, `+5V`) controlled via `GPIO27` & `GPIO26` | `38.5 × 50.5 mm` with M3 holes (`H1–H4`) |
| **Character Display** | `J3` | 1602 I2C LCD `1×4` socket (`GND`, `+5V`, `SDA`, `SCL`) on `GPIO21` / `GPIO22` | `80.0 × 36.0 mm` LCD + `41.0 × 19.0 mm` backpack (`H13–H16`) |
| **UI & Mechanical** | `D1`, `D2`, `SW1`, `SW2` | Status LEDs (`GPIO2`, `GPIO4` via `1 kΩ` resistors); Push buttons (`GPIO13`, `GPIO14` to `GND`) | 4 corner M3.5 mounting pads (`H17–H20`) |

---

## ✅ Design Verification & Audit Summary

| Verification Check | Tool / Command | Result |
| --- | --- | --- |
| **Schematic ERC** | `kicad-cli sch erc --severity-all` | **PASS** — `0` errors, `0` warnings |
| **PCB DRC & Parity** | `kicad-cli pcb drc --schematic-parity --severity-all` | **PASS** — `0` violations, `0` unconnected pads, `0` footprint errors |
| **Track Bend Audit** | `check_no_90.py` | **PASS** — `87` segments, `38` vias, `0` ninety-degree joints |

---

## 🚀 Getting Started

1. **View Documentation:** Open `Smart_Energy_Meter_Report.pdf` for full schematics, 2D copper layer renders (`F.Cu` / `B.Cu`), and 3D mechanical views.
2. **Edit Hardware Design:** Open `smart_energy_meter.kicad_pro` in **KiCad 10.0+** (ensure the `3dmodels/` folder remains in the root directory for 3D viewer integration).
3. **PCB Fabrication:** Upload `GERBER FILES.zip` directly to your preferred PCB manufacturer (e.g., JLCPCB, PCBWay).

---

## 📄 License

This project is licensed under the **MIT License** — see the LICENSE file for details.

```[cite: 1, 3, 4, 5, 6, 7]

```
