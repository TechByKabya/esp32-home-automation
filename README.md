# ESP32 / ESP32-S3 Home Automation & Motion Controller PCB Suite

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Toolchain: KiCad 10](https://img.shields.io/badge/KiCad-10.0.9-314CB0.svg)](https://www.kicad.org/)
[![DFM: JLCPCB Ready](https://img.shields.io/badge/JLCPCB-2L%20%26%204L%20Ready-008060.svg)](VERIFICATION_REPORT.md)
[![QA Status: 100% Verified](https://img.shields.io/badge/Verification-0%20ERC%20%7C%200%20DRC%20%7C%205%20SPICE%20PASS-brightgreen.svg)](VERIFICATION_REPORT.md)

An open-source, manufacturing-verified KiCad 10 hardware suite for smart home automation and motion control — engineered for **JLCPCB fabrication/SMT assembly** and **local Bangladesh component sourcing** (TechShopBD / RoboticsBD / Patuatuli).

> **Independent Verification Verdict:** All three PCBs (`v1-fixed`, `v2-pro/power-carrier`, `v2-pro/control-ui`), the exact millimeter Board 1 ↔ Board 2 mezzanine mating contract (`0.000000 mm` error across 40 pins + 4 M3 standoffs), manufacturing Gerbers/BOM/CPL/STEP files, and all **5 Ngspice 47 simulations** have passed independent QA with **0 ERC errors, 0 DRC errors, 0 unconnected nets, and 0 schematic parity issues**. See [VERIFICATION_REPORT.md](VERIFICATION_REPORT.md) for full proof.

---

## Hardware Revisions at a Glance

| Revision / Board | Path | Stackup & Size | ERC / DRC | Key Capabilities | Production Package |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **v1 Original** *(Archived Baseline)* | [`/`](./) *(tag [`v1.0-original`](https://github.com/TechByKabya/esp32-home-automation/tree/v1.0-original))* | 2-Layer | Archived | Original untouched 2-channel `ESP32-WROOM-32E` + `CH340C` relay board kept for history & diffing | Original KiCad files + `.step` |
| **v1-Fixed** *(2-CH Relay Re-Route)* | [`v1-fixed/`](v1-fixed/) | 2-Layer<br>`75.0 × 75.0 mm` | **0 / 0**<br>0 unconn | Clean JLCPCB 2-layer re-route: 220V AC `>= 3.5 mm` clearance + 4× `1.5 mm` milled L-slots, doubled `2.5 mm` AC traces, `USBLC6-2SC6` ESD, `1 µF` EN reset, `220 µF` bulk cap, `M7` flyback, `PC817C`, RF keepout | [Gerbers ZIP](v1-fixed/production/JLCPCB_Gerbers_v1_fixed.zip) · [BOM](v1-fixed/production/BOM_JLCPCB_BD.csv) · [CPL](v1-fixed/production/CPL_JLCPCB.csv) · [STEP](v1-fixed/production/esp32_Home_automation_v1_fixed.step) · [Schematic PDF](v1-fixed/production/esp32_Home_automation_v1_fixed_schematic.pdf) |
| **v2-Pro Board 1** *(Power, BMS, 4-CH AC & Motion Carrier)* | [`v2-pro/power-carrier/`](v2-pro/power-carrier/) | 4-Layer `JLC04161H-7628`<br>`136.0 × 96.0 mm` | **0 / 0**<br>0 unconn | 4× opto-isolated `10 A / 250 VAC` relays (all-4-layer HV keepout + 16× `1.5 mm` milled slots), 2× Pololu StepStick sockets (`A4988`/`DRV8825`/`TMC2209`), 2× `BTS7960` (IBT-2) headers, 2S Li-ion BMS (`HY2120-CB` + `FS8205A`) + `TP5100` 2S charger + `TPS563201` `5 V / 3 A` UPS power-path | [Gerbers ZIP](v2-pro/power-carrier/production/JLCPCB_Gerbers_power_carrier.zip) · [BOM](v2-pro/power-carrier/production/BOM_JLCPCB.csv) · [CPL](v2-pro/power-carrier/production/CPL_JLCPCB.csv) · [STEP](v2-pro/power-carrier/production/power_carrier.step) · [Schematic PDF](v2-pro/power-carrier/production/power_carrier_schematic.pdf) |
| **v2-Pro Board 2** *(ESP32-S3 Front-Panel Control & UI)* | [`v2-pro/control-ui/`](v2-pro/control-ui/) | 4-Layer `JLC04161H-7628`<br>`96.0 × 68.0 mm` | **0 / 0**<br>0 unconn | `ESP32-S3-WROOM-1-N16R8` (0 PSRAM/strapping conflicts, 4-layer RF keepout), native USB-C (`90.6 Ω` diff pair, `USBLC6-2SC6`), zero-backfeed dual-power OR-ing (`AO3401A` + `SS34`) + `TPS563201` `3.3 V / 2 A`, I2C OLED header, 4× RC-debounced nav buttons, `2×6` spare GPIO expansion | [Gerbers ZIP](v2-pro/control-ui/production/JLCPCB_Gerbers_control_ui.zip) · [BOM](v2-pro/control-ui/production/BOM_JLCPCB.csv) · [CPL](v2-pro/control-ui/production/CPL_JLCPCB.csv) · [STEP](v2-pro/control-ui/production/control_ui.step) · [Schematic PDF](v2-pro/control-ui/production/control_ui_schematic.pdf) |

---

## 3D PCB Renders

### `v1-fixed/` — 2-Layer Dual-Channel ESP32 Relay Board (`75.0 × 75.0 mm`)

| Top 3D Render | Bottom 3D Render |
| :---: | :---: |
| ![v1-fixed Top 3D Render](v1-fixed/production/render_top.png) | ![v1-fixed Bottom 3D Render](v1-fixed/production/render_bottom.png) |

**Key Upgrades over `v1.0-original`:**
- **Schematic Cleanup:** Removed broken `BMS&power` hierarchical sheet, added `PWR_FLAG` & 18× `No Connect` markers, unified `U2` to official `AMS1117-3.3` symbol, fixed `NO`/`COM`/`NC` relay terminal wiring & silkscreen (`K.3→NO`, `K.1→COM`, `K.4→NC`).
- **220 V AC Mains Safety:** Pulled `F.Cu` / `B.Cu` GND pours out of the HV zone (`>= 4.45 mm` pour clearance, `>= 3.51 mm` pad clearance, `>= 4.05 mm` LV track clearance), routed doubled `2.50 mm` straight parallel AC traces on both layers, and added **4× `1.50 mm` CNC-milled `Edge.Cuts` L-slots** between relay coils and contacts.
- **Power, Reset, ESD & RF:** Upgraded `C6` `EN` reset cap `100 nF → 1 µF` (`14.37 ms` POR delay), added `220 µF / 16 V` `5 V` bulk capacitor (`4.1×` better surge droop margin), added `USBLC6-2SC6` USB-C ESD protection, upgraded flyback diodes `D2/D3` to `M7 (1N4007)` SMA, specified `PC817C` optocouplers, widened power trunks (`VCC` `0.80–1.00 mm`, `3V3` `0.60–0.80 mm`), and added an explicit all-layer `ESP32_Antenna_Keepout`.

---

### `v2-pro/power-carrier/` — Board 1: 4-Layer Power, BMS, 4-CH AC & Motion Carrier (`136.0 × 96.0 mm`)

| Top 3D Render | Bottom 3D Render |
| :---: | :---: |
| ![v2-Pro Power Carrier Top 3D Render](v2-pro/power-carrier/production/render_top.png) | ![v2-Pro Power Carrier Bottom 3D Render](v2-pro/power-carrier/production/render_bottom.png) |

**Highlights:**
- **4-Layer `JLC04161H-7628` Stackup (`F.Cu` / `In1.Cu` GND / `In2.Cu` PWR / `B.Cu`)** with Matte Black + ENIG finish, chamfered silhouette, left cable waist recess, and HV visual barrier notches at `X = 98.0 mm`.
- **4-Layer 220 V AC Isolation:** Zero low-voltage copper pours or vias east of `X = 98.0 mm` across **all 4 layers** (pours stop at `X <= 97.40 mm`, `>= 5.60 mm` from AC), **16× `1.50 mm` CNC-milled stadium isolation slots**, and doubled `F.Cu + B.Cu` `2.50 mm` contact tracks (`NO/COM/NC` verified on all 4 channels).
- **2S Li-ion UPS & Charging:** `HY2120-CB` + `FS8205A` 2S protection (OV/UV/OC/SC), `TP5100` `8.4 V / 1.0 A` synchronous buck charger (`CS=VREG`, `R_S=0.10 Ω`), automatic `AO3401A` + `SS34` DC/battery power-path switchover, and `TPS563201` `5.07 V / 3 A` buck rail.
- **Modular Motion Control:** Dual 16-pin Pololu StepStick sockets (`A4988` / `DRV8825` / `TMC2209`) with microstepping jumpers, `JP_DRV_VDD` fault protection, and `100 µF / 35 V` bulk caps; plus dual 8-pin `BTS7960 (IBT-2)` motor driver headers with `100 Ω` series protection and `10 kΩ` boot-safe `EN` pull-downs.

---

### `v2-pro/control-ui/` — Board 2: 4-Layer ESP32-S3 Front-Panel Control & UI (`96.0 × 68.0 mm`)

| Top 3D Render | Bottom 3D Render |
| :---: | :---: |
| ![v2-Pro Control UI Top 3D Render](v2-pro/control-ui/production/render_top.png) | ![v2-Pro Control UI Bottom 3D Render](v2-pro/control-ui/production/render_bottom.png) |

**Highlights:**
- **Zero-Overhang Mezzanine Mating:** Stacks right-side-up on `4× M3 × 20 mm` standoffs (`MH1–MH4`) and dual `2×10` `2.54 mm` headers (`J_B2B_A`, `J_B2B_B`) with **`0.000000 mm` mechanical error** and **40/40 net parity** against Board 1, stopping `1.92 mm` short of Board 1's 220 V AC zone.
- **`ESP32-S3-WROOM-1-N16R8` Clean Pinout:** Zero usage of Octal PSRAM pins (`GPIO35/36/37`) or sensitive strapping pins (`GPIO3/45/46`); `GPIO0` reserved strictly for `SW_BOOT`; top-center RF terrace with **0 copper/track/via intrusions** across all 4 layers.
- **Standalone USB-C Programming & Dual-Power Isolation:** Native USB-C (`GPIO19/20`, `90.6 Ω` controlled differential pair, `0.000 mm` skew ESD→MCU, `USBLC6-2SC6` ESD) with `AO3401A` + `SS34` anti-backfeed mux feeding a local `TPS563201` `3.3 V / 2 A` buck — USB flashing powers logic only and cannot back-feed the 2S battery or relays, and Board 1 cannot back-feed the host PC.
- **Front-Panel UI & Expansion:** Centered `0.96"` / `1.3"` I2C OLED header (`4.7 kΩ` pull-ups), 4× ergonomic tactile nav buttons (`UP`/`DOWN`/`OK`/`BACK`) with `10 kΩ + 1 kΩ + 100 nF` hardware RC debounce, and a `2×6` spare GPIO header (`IO2, IO10, IO11, IO12, TXD0, RXD0` + I2C + `3V3`/`5V_SYS`/`GND`).

---

## Ngspice 47 Circuit Simulations

All key power, isolation, flyback, and reset/debounce circuits were verified in **Ngspice 47** (`.cir` netlists, `.log` measurement outputs, and waveform plots live in [`v2-pro/simulations/`](v2-pro/simulations/) and [`v1-fixed/production/ngspice_verification.log`](v1-fixed/production/ngspice_verification.log)):

| Dual-Power USB vs. 2S Battery OR-ing ([`sim1`](v2-pro/simulations/sim1_dual_power_oring.cir)) | Cascaded `TPS563201` 5V + 3.3V Load Transient ([`sim2`](v2-pro/simulations/sim2_tps563201_power_transient.cir)) |
| :---: | :---: |
| ![Sim 1 Dual Power OR-ing](v2-pro/simulations/sim1_dual_power_oring.png) | ![Sim 2 TPS563201 Transient](v2-pro/simulations/sim2_tps563201_power_transient.png) |
| USB→B1 back-feed **`17.2 µA`** · B1→USB back-feed **`10.0 nA`** · Hot-swap min **`4.492 V`** | 2S `6.6 V` & `8.4 V` corners + 4× relays + `500 mA` Wi-Fi burst → `3V3` min **`3.244 V`** (`+244 mV` margin) |

| Opto Relay Driver & Flyback Clamp ([`sim3`](v2-pro/simulations/sim3_relay_driver_flyback.cir)) | `ESP32-S3 EN` Reset Delay & Button RC Debounce ([`sim4`](v2-pro/simulations/sim4_esp32_reset_and_debounce.cir)) |
| :---: | :---: |
| ![Sim 3 Relay Driver Flyback](v2-pro/simulations/sim3_relay_driver_flyback.png) | ![Sim 4 ESP32 Reset and Debounce](v2-pro/simulations/sim4_esp32_reset_and_debounce.png) |
| `PC817C` `I_F=5.83 mA` · `SS8050` `V_CE(sat)=0.113 V` · `SS14` clamps peak to **`5.33 V`** (vs `65.4 V`) | `EN` (`10 kΩ + 1 µF`) crosses `V_IH` @ **`14.37 ms`** · RC debounce suppresses 5 ms chatter (`<= 1.38 V`) |

---

## Documentation, BOMs & Manufacturing Files

- **Full QA Sign-Off Report:** [VERIFICATION_REPORT.md](VERIFICATION_REPORT.md)
- **v2-Pro Architecture, Pinout & Mating Spec:** [v2-pro/docs/ARCHITECTURE_AND_INTERFACE.md](v2-pro/docs/ARCHITECTURE_AND_INTERFACE.md)
- **v2-Pro Master Consolidated BOM (JLCPCB + Bangladesh Sourcing, 69 lines / 189 parts):** [v2-pro/docs/BOM_BD_JLCPCB.csv](v2-pro/docs/BOM_BD_JLCPCB.csv)
- **v1-Fixed Manufacturing Package:** [`v1-fixed/production/`](v1-fixed/production/) (`JLCPCB_Gerbers_v1_fixed.zip`, `BOM_JLCPCB_BD.csv`, `CPL_JLCPCB.csv`, `.step`, schematic PDF, ERC/DRC/Ngspice logs)
- **v2-Pro Board 1 Manufacturing Package:** [`v2-pro/power-carrier/production/`](v2-pro/power-carrier/production/) (`JLCPCB_Gerbers_power_carrier.zip`, `BOM_JLCPCB.csv`, `CPL_JLCPCB.csv`, `.step`, schematic PDF, ERC/DRC logs)
- **v2-Pro Board 2 Manufacturing Package:** [`v2-pro/control-ui/production/`](v2-pro/control-ui/production/) (`JLCPCB_Gerbers_control_ui.zip`, `BOM_JLCPCB.csv`, `CPL_JLCPCB.csv`, `.step`, schematic PDF, ERC/DRC logs)

### JLCPCB Fabrication Settings

| Board | Layers | Stackup | Finish | Min Track / Space | Min Via | Special Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `v1-fixed` | 2 | Standard `1.6 mm` FR-4 | HASL / ENIG | `>= 0.20 mm` | `0.55 / 0.30 mm` | 4× `1.5 mm` CNC-milled `Edge.Cuts` isolation slots |
| `v2-pro/power-carrier` | 4 | `JLC04161H-7628` (`1.6 mm`) | Matte Black + ENIG | `>= 0.20 mm` | `0.50 / 0.30 mm` | 16× `1.5 mm` CNC-milled `Edge.Cuts` isolation slots |
| `v2-pro/control-ui` | 4 | `JLC04161H-7628` (`1.6 mm`) | Green + ENIG | `>= 0.18 mm` | `0.50 / 0.30 mm` | Impedance-controlled `90 Ω` USB diff pair (`W=0.28 / S=0.18 mm` on `F.Cu` over `In1.Cu` GND) |

---

## Safety Disclaimer

> **WARNING — 220 V AC MAINS HAZARD:** Both `v1-fixed` and `v2-pro/power-carrier` switch lethal `220 V–250 V AC` mains voltages across their relay output terminals. Even though the PCBs incorporate `>= 3.5 mm` creepage/clearance, full-layer HV keepouts, and CNC-milled `Edge.Cuts` isolation slots, always mount the assembled boards inside an insulated enclosure, disconnect AC mains before servicing or probing, and verify isolation before energizing.

---

## License

This project is open-source hardware released under the [MIT License](LICENSE).  
Copyright (c) 2026 Kabya Ghosh.
