# ESP32 / ESP32-S3 Home Automation & Motion Controller PCB Suite

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Toolchain: KiCad 10](https://img.shields.io/badge/KiCad-10.0.9-314CB0.svg)](https://www.kicad.org/)
[![DFM: JLCPCB Ready](https://img.shields.io/badge/JLCPCB-2L%20%26%204L%20Ready-008060.svg)](VERIFICATION_REPORT.md)
[![QA Status: v2.1-Pro Verified](https://img.shields.io/badge/v2.1--Pro-0%20ERC%20%7C%200%20DRC%20%7C%20100%25%203D%20%7C%206%20SPICE%20PASS-brightgreen.svg)](VERIFICATION_REPORT.md)

An open-source, manufacturing-verified KiCad 10 hardware suite for smart home automation and high-current motion control — engineered for **JLCPCB fabrication/SMT assembly** and **local Bangladesh component sourcing** (TechShopBD / RoboticsBD / Patuatuli).

> **Independent Verification Verdict (`v2.1-Pro` + `v1-fixed`):** All three PCBs (`v1-fixed`, `v2-pro/power-carrier`, `v2-pro/control-ui`), **100% 3D model coverage (`155/155` + `61/61`)**, the strict §7.2 zero-defect routing gate, the exact millimeter `B1 ↔ B2` mezzanine mating contract (`0.000000 mm` error across 40 pins + 4 M3 standoffs), OpenCASCADE (`OCP`) 3D stacked collision check (`0` intersections across `809` STEP solids on `25.0 mm` M3 standoffs), manufacturing Gerbers/BOM/CPL/STEP files, and all **6 Ngspice 47 simulations** have passed independent QA with **0 ERC errors, 0 DRC errors, 0 unconnected nets, and 0 schematic parity issues**. See [VERIFICATION_REPORT.md](VERIFICATION_REPORT.md) for the complete audit proof.

---

## v2.1-Pro Stacked 3D Assembly (`25.0 mm` M3 Standoffs — 0 OCP Collisions)

![v2.1-Pro Verified Stacked 3D STEP Assembly](v2-pro/docs/stacked_assembly_v2.1.png)

*Three-angle OpenCASCADE (`OCP`) composite of Board 1 (`136.0 × 136.0 mm`) and Board 2 (`96.0 × 68.0 mm`) stacked on `25.0 mm` M3 brass hex standoffs: **`0.000000 mm`** alignment across `MH1–MH4` & all 40 `J_B2B_A/B` pins, **`+12.72 mm`** bare vertical clearance (`>= 4.5 mm` with tall StepStick heatsinks), **`+2.00 mm`** air gap clear of the 220 V AC HV zone, and unobstructed vertical airflow over the bottom Dual `BTS7960B` motor bay.*

---

## Hardware Revisions at a Glance

| Revision / Board | Path | Stackup & Size | ERC / DRC / 3D | Key Capabilities | Production Package |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **v1 Original** *(Archived Baseline)* | [`/`](./) *(tag [`v1.0-original`](https://github.com/TechByKabya/esp32-home-automation/tree/v1.0-original))* | 2-Layer | Archived | Original untouched 2-channel `ESP32-WROOM-32E` + `CH340C` relay board kept for history & diffing | Original KiCad files + `.step` |
| **v1-Fixed** *(2-CH Relay Re-Route)* | [`v1-fixed/`](v1-fixed/) | 2-Layer<br>`75.0 × 75.0 mm` | **0 / 0**<br>0 unconn | Clean JLCPCB 2-layer re-route: 220 V AC `>= 3.51 mm` clearance + 4× `1.5 mm` milled L-slots, doubled `2.5 mm` `NO/COM/NC` traces, `USBLC6-2SC6` ESD, `1 µF` EN reset, `220 µF` bulk cap, `M7` flyback, `PC817C`, RF keepout | [Gerbers ZIP](v1-fixed/production/JLCPCB_Gerbers_v1_fixed.zip) · [BOM](v1-fixed/production/BOM_JLCPCB_BD.csv) · [CPL](v1-fixed/production/CPL_JLCPCB.csv) · [STEP](v1-fixed/production/esp32_Home_automation_v1_fixed.step) · [Schematic PDF](v1-fixed/production/esp32_Home_automation_v1_fixed_schematic.pdf) |
| **v2.1-Pro Board 1** *(Power, BMS, 4-CH AC, StepSticks & Built-In Dual BTS7960B)* | [`v2-pro/power-carrier/`](v2-pro/power-carrier/) | 4-Layer `JLC04161H-7628`<br>`136.0 × 136.0 mm` | **0 / 0**<br>**`155/155` 3D** | **Built-in Dual `BTS7960B` (`4× TO-263-7`)** + `20 A` blade fuse + `AOD4185` rev-pol + `SMBJ28A` + `24 A` terminals; 2× StepStick sockets (`5 A` fused); 4× opto-isolated `10 A / 250 VAC` relays (all-4-layer HV keepout + 16× `1.5 mm` slots); 2S `HY2120-CB`+`FS8205A` BMS + `TP5100` charger + hardened `12 V` / no-battery UPS + `JP_12V_VMOT` (`SMBJ15A`) | [Gerbers ZIP](v2-pro/power-carrier/production/JLCPCB_Gerbers_power_carrier.zip) · [BOM](v2-pro/power-carrier/production/BOM_JLCPCB.csv) · [CPL](v2-pro/power-carrier/production/CPL_JLCPCB.csv) · [STEP](v2-pro/power-carrier/production/power_carrier.step) · [Schematic PDF](v2-pro/power-carrier/production/power_carrier_schematic.pdf) |
| **v2.1-Pro Board 2** *(ESP32-S3 Front-Panel UI + Integrated Buzzer)* | [`v2-pro/control-ui/`](v2-pro/control-ui/) | 4-Layer `JLC04161H-7628`<br>`96.0 × 68.0 mm` | **0 / 0**<br>**`61/61` 3D** | `ESP32-S3-WROOM-1-N16R8` (0 PSRAM/strapping conflicts, 4-layer RF keepout); **Integrated 5 V Buzzer (`BZ1`)** on `GPIO12` (`SS8050` + `SS14`, zero boot chirp); native `GCT USB4105` USB-C (`90.6 Ω` diff, `0.262 mm` skew); zero-backfeed dual-power OR-ing (`AO3401A` + `SS34`) + `TPS563201` `3.3 V / 2 A`; OLED, 4× debounced buttons, `2×6` spare GPIO header | [Gerbers ZIP](v2-pro/control-ui/production/JLCPCB_Gerbers_control_ui.zip) · [BOM](v2-pro/control-ui/production/BOM_JLCPCB.csv) · [CPL](v2-pro/control-ui/production/CPL_JLCPCB.csv) · [STEP](v2-pro/control-ui/production/control_ui.step) · [Schematic PDF](v2-pro/control-ui/production/control_ui_schematic.pdf) |

*Release Tags:* [`v1.0-original`](https://github.com/TechByKabya/esp32-home-automation/releases/tag/v1.0-original) (untouched v1 baseline) · [`v2.0-verified`](https://github.com/TechByKabya/esp32-home-automation/releases/tag/v2.0-verified) (initial v1-fixed + v2.0 external-IBT2 release) · [`v2.1-pro-verified`](https://github.com/TechByKabya/esp32-home-automation/releases/tag/v2.1-pro-verified) (current release with built-in Dual BTS7960B, integrated buzzer, hardened 12 V power, 100% 3D models & §7.2 zero-defect routing).

---

## What's New in `v2.1-Pro`

1. **Built-In Dual `BTS7960B` High-Current DC Motor Drivers (`4× TO-263-7_TabPin4`) on Board 1:**
   - Replaced external IBT-2 headers with two full onboard H-bridges in an unobstructed bottom power bay (`136.0 × 136.0 mm`, `Y1 ∈ [82, 136] mm`, zero Board 2 overhang) with `F.Cu + B.Cu` stitched output copper pours, `3×4` tab thermal via arrays, and an `In2.Cu` `/V_MOT_DC` busbar plane.
   - High-current `V_MOT` bus (`12–24 V DC`): `24 A` `MKDS-3-2-5.08` outward-facing screw terminals (`J_VMOT`, `J_DC_MOT1`, `J_DC_MOT2`), `20 A` Keystone `3568` mini automotive blade fuse (`F_MOT_MAIN`), `AOD4185` (`-40 V / -40 A / 15 mΩ` `TO-252-2`) reverse-polarity P-MOSFET with `BZT52C12` `12 V` Zener gate clamp, `SMBJ28A` 600 W TVS, `2× 470 µF / 35 V` low-ESR bulk caps, and a separate `5 A` `F_STEP` fuse protecting the two premade StepStick sockets (`DRV1`/`DRV2`).
   - Honest IPC-2152 thermal rating: **`10 A` continuous / `20 A` peak per channel** on bare 4-layer stitched copper (`15 A` cont / `25 A` peak with stick-on heatsinks; `20 A` fused bus limit). Direct 3.3 V MCU drive (`1 kΩ` series + `10 kΩ` boot-safe pull-downs, zero `5V_SYS` back-feed path) plus filtered `IS` current-sense telemetry on `J_BTS_IS`.
2. **Integrated Front-Panel Buzzer (`BZ1`) on Board 2:**
   - Added a `12 × 9.5 mm` (`7.6 mm` pitch) 5 V buzzer (`BZ1`) powered from `V_LOGIC_IN` (works standalone on USB-C AND from the 12 V / 2S carrier), driven by `GPIO12` → `1 kΩ` → `SS8050` NPN + `10 kΩ` boot pull-down (`13.7 nA` Hi-Z leakage = zero boot chirp) + `SS14` flyback diode (`5.11 V` clamp), while preserving **5 open spare GPIOs** (`IO2, IO10, IO11, TXD0, RXD0`) + shared I2C + `3V3`/`5V_SYS`/`GND` on `J_EXP`.
3. **Hardened 12 V Power-Up, No-Battery Operation & Edge-Case Protection:**
   - Parallel `J_DC_IN` barrel jack (`5.5 × 2.1 mm`) + `J_12V_IN` 2-pin `5.08 mm` screw terminal for effortless 12 V SMPS wiring.
   - Verified rock-solid **12 V-only (no 2S battery attached)** boot & shield operation (`0.000 mV` / `9.15 × 10⁻¹⁴ V` `TP5100` open-battery ping ripple on `V_LOGIC_IN`).
   - Optional **Single-12 V Supply Mode** via `JP_12V_VMOT` shunt jumper (default OPEN, silkscreen `"CLOSE ONLY IF VMOT=9-15V"`) with `D_VMOT_12V` (`SS34`) + `SMBJ15A` OVP TVS after the `3 A` `F_DC` PTC fuse (trips `F_DC` if `24 V` is accidentally connected, protecting `TP5100` & `TPS563201`).
   - Added `TP_BMS_WAKE` (`100 Ω`) pad for fresh-cell `HY2120-CB` wake without a charger, and `R_VBAT_SER = 10 kΩ` limiting unpowered `VBAT_ADC` leakage to `< 50 µA`.
4. **100% 3D Model Completeness & Strict §7.2 Zero-Defect Routing Gate:**
   - **`155 / 155`** electrical footprints on Board 1 (`153` KiCad 10 native `.step` + 2 custom Build123d `.step` models in [`v2-pro/power-carrier/3dmodels/`](v2-pro/power-carrier/3dmodels/)) and **`61 / 61`** native KiCad 10 `.step` models on Board 2 (upgraded to `GCT USB4105` USB-C + `Buzzer_12x9.5RM7.6`).
   - Independently audited across every copper segment & silkscreen element on both boards: **`0` inner-layer (`In1.Cu`/`In2.Cu`) signal tracks, `0` non-45°/90° oblique segments, `0` acute bends (`< 88°`), `0` tiny/dangling stubs, `0` duplicate segments, `0` unintended SMD via-in-pads, `0` silkscreen collisions**, and `USB_D+/D-` `90.6 Ω` differential skew = **`0.262 mm`** (`< 0.30 mm`).

---

## 3D PCB Renders

### `v2-pro/power-carrier/` — Board 1 (`v2.1.0`): 4-Layer Power, BMS, 4-CH AC, StepSticks & Dual `BTS7960B` (`136.0 × 136.0 mm`)

| Top 3D Render | Bottom 3D Render | Isometric 3D Render |
| :---: | :---: | :---: |
| ![v2.1-Pro Power Carrier Top 3D Render](v2-pro/power-carrier/production/render_top.png) | ![v2.1-Pro Power Carrier Bottom 3D Render](v2-pro/power-carrier/production/render_bottom.png) | ![v2.1-Pro Power Carrier Iso 3D Render](v2-pro/power-carrier/production/render_iso.png) |

**Highlights:**
- **4-Layer `JLC04161H-7628` Stackup (`F.Cu` / `In1.Cu` GND / `In2.Cu` PWR / `B.Cu`)** in Matte Black + ENIG with chamfered edges, left cable recess, and visual HV barrier notches at `X = 98.0 mm`.
- **4-Layer 220 V AC Isolation:** Zero low-voltage copper pours or vias east of `X = 98.0 mm` across **all 4 layers** (pours stop at `X <= 97.40 mm`, `>= 5.60 mm` from AC), **16× `1.50 mm` CNC-milled stadium isolation slots**, `72` doubled `F.Cu + B.Cu` `2.50 mm` contact tracks, and crisp `NC | COM | NO` legends on both `F.Silkscreen` and `B.Silkscreen` (`K1–K4` at `28 mm` pitch).
- **2S Li-ion UPS & Charging:** `HY2120-CB` + `FS8205A` 2S protection (OV/UV/OC/SC) + `TP_BMS_WAKE`, `TP5100` `8.4 V / 1.0 A` synchronous buck charger (`CS=VREG`, `R_S=0.10 Ω`), automatic `AO3401A` + `SS34` DC/battery switchover, and `TPS563201` `5.07 V / 3 A` buck rail.
- **Complete Motion Power Stage:** Built-in Dual `BTS7960B` (`4× TO-263-7`) H-bridges (`20 A` fused `V_MOT` bus) + 2× 16-pin Pololu StepStick sockets (`A4988` / `DRV8825` / `TMC2209` with microstepping jumpers, `JP_DRV_VDD` fault protection, `5 A` fuse, and `100 µF / 35 V` bulk caps).

---

### `v2-pro/control-ui/` — Board 2 (`v2.1.0`): 4-Layer ESP32-S3 Front-Panel UI & Buzzer (`96.0 × 68.0 mm`)

| Top 3D Render | Bottom 3D Render | Isometric 3D Render |
| :---: | :---: | :---: |
| ![v2.1-Pro Control UI Top 3D Render](v2-pro/control-ui/production/render_top.png) | ![v2.1-Pro Control UI Bottom 3D Render](v2-pro/control-ui/production/render_bottom.png) | ![v2.1-Pro Control UI Iso 3D Render](v2-pro/control-ui/production/render_iso.png) |

**Highlights:**
- **Zero-Overhang Mezzanine Mating:** Stacks right-side-up on `4× M3 × 25.0 mm` brass hex standoffs (`MH1–MH4`) and dual `2×10` `2.54 mm` headers (`J_B2B_A`, `J_B2B_B`) with **`0.000000 mm` mechanical error** and **40/40 net parity** against Board 1, stopping `2.00 mm` short of Board 1's 220 V AC zone.
- **`ESP32-S3-WROOM-1-N16R8` Clean Pinout:** Zero usage of Octal PSRAM pins (`GPIO35/36/37`) or sensitive strapping pins (`GPIO3/45/46`); `GPIO0` reserved strictly for `SW_BOOT`; top-center RF terrace with **0 copper/track/via intrusions** across all 4 layers.
- **Standalone USB-C Programming & Dual-Power Isolation:** Native `GCT USB4105` USB-C (`GPIO19/20`, `90.6 Ω` diff pair, `0.262 mm` skew, `USBLC6-2SC6` ESD) with `AO3401A` + `SS34` anti-backfeed mux feeding a local `TPS563201` `3.3 V / 2 A` buck — USB flashing powers logic + buzzer only (`17.6 µA` leakage to B1) and Board 1 cannot back-feed the host PC (`10.0 nA`).
- **Front-Panel UI, Audio & Expansion:** Integrated `BZ1` 5 V buzzer (`GPIO12`), centered `0.96"` / `1.3"` I2C OLED header (`4.7 kΩ` pull-ups), 4× ergonomic tactile nav buttons (`UP`/`DOWN`/`OK`/`BACK`) with `10 kΩ + 1 kΩ + 100 nF` hardware RC debounce, and a `2×6` spare GPIO header (`IO2, IO10, IO11, TXD0, RXD0` + I2C + `3V3`/`5V_SYS`/`GND`).

---

### `v1-fixed/` — 2-Layer Dual-Channel ESP32 Relay Board (`75.0 × 75.0 mm`, Untouched Verified Baseline)

| Top 3D Render | Bottom 3D Render |
| :---: | :---: |
| ![v1-fixed Top 3D Render](v1-fixed/production/render_top.png) | ![v1-fixed Bottom 3D Render](v1-fixed/production/render_bottom.png) |

**Key Upgrades over `v1.0-original`:**
- **Schematic Cleanup:** Removed broken `BMS&power` hierarchical sheet, added `PWR_FLAG` & 18× `No Connect` markers, unified `U2` to official `AMS1117-3.3`, and fixed `NO`/`COM`/`NC` relay terminal wiring & silkscreen (`K.3→NO`, `K.1→COM`, `K.4→NC`).
- **220 V AC Mains Safety:** Pulled `F.Cu` / `B.Cu` GND pours out of the HV zone (`>= 4.45 mm` pour clearance, `>= 3.51 mm` pad clearance, `>= 4.05 mm` LV track clearance), routed doubled `2.50 mm` straight parallel AC traces on both layers, and added **4× `1.50 mm` CNC-milled `Edge.Cuts` L-slots**.
- **Power, Reset, ESD & RF:** Upgraded `C6` `EN` reset cap `100 nF → 1 µF` (`14.37 ms` POR delay), added `220 µF / 16 V` `5 V` bulk capacitor (`4.1×` surge droop margin), added `USBLC6-2SC6` ESD, upgraded `D2/D3` to `M7 (1N4007)` SMA, specified `PC817C`, widened power trunks (`VCC` `0.80–1.00 mm`, `3V3` `0.60–0.80 mm`), and added an explicit all-layer `ESP32_Antenna_Keepout`.

---

## Ngspice 47 Circuit Simulations (6 / 6 PASS)

All power-path, dual-power isolation, transient load, relay flyback, built-in `BTS7960B` inductive PWM/load-dump, buzzer, and reset/debounce circuits were verified in **Ngspice 47** (`.cir` netlists, `.log` measurement files, and waveform plots in [`v2-pro/simulations/`](v2-pro/simulations/) plus [`v1-fixed/production/ngspice_verification.log`](v1-fixed/production/ngspice_verification.log)):

| 1. Dual-Power OR-ing & 12 V No-Battery Proof ([`sim1`](v2-pro/simulations/sim1_dual_power_oring.cir)) | 2. Cascaded `TPS563201` 5V + 3.3V Transient ([`sim2`](v2-pro/simulations/sim2_tps563201_power_transient.cir)) |
| :---: | :---: |
| ![Sim 1 Dual Power OR-ing](v2-pro/simulations/sim1_dual_power_oring.png) | ![Sim 2 TPS563201 Transient](v2-pro/simulations/sim2_tps563201_power_transient.png) |
| 12 V-only no-battery `TP5100` ping ripple **`0.000 mV`** · B1→USB **`10.0 nA`** · USB→B1 **`17.6 µA`** · Hot failover **`4.454 V`** | 4× relays + `BZ1` + BTS logic + `500 mA` Wi-Fi burst (`6.6 V` 2S & `12 V`) → `3V3` min **`3.251 V`** (`+251 mV` margin) |

| 3. Opto Relay Driver & Flyback Clamp ([`sim3`](v2-pro/simulations/sim3_relay_driver_flyback.cir)) | 4. `ESP32-S3 EN` POR & Button RC Debounce ([`sim4`](v2-pro/simulations/sim4_esp32_reset_and_debounce.cir)) |
| :---: | :---: |
| ![Sim 3 Relay Driver Flyback](v2-pro/simulations/sim3_relay_driver_flyback.png) | ![Sim 4 ESP32 Reset and Debounce](v2-pro/simulations/sim4_esp32_reset_and_debounce.png) |
| `PC817C` `I_F=5.83 mA` · `SS8050` `V_CE(sat)=0.113 V` · `SS14` clamps turn-off to **`5.33 V`** (vs `65.4 V`) | `EN` (`10 kΩ + 1 µF`) crosses `V_IH` @ **`14.37 ms`** · `10k+1k+100nF` rejects 5 ms chatter (`<= 1.38 V`) |

### 5. Built-In `BTS7960B` 20 kHz PWM / 45 A Load-Dump TVS & Integrated Buzzer `BZ1` ([`sim5`](v2-pro/simulations/sim5_bts7960_and_buzzer.cir))

![Sim 5 BTS7960B and Buzzer](v2-pro/simulations/sim5_bts7960_and_buzzer.png)

*`BTS7960B` `24 V` inductive PWM delivers `10.03 A` peak (`V_IS = 0.792 V`) and `SMBJ28A` safely clamps a `45 A` disconnected load-dump at **`36.08 V`** (`< 40 V` max); `BZ1` draws **`13.7 nA`** during Hi-Z boot (zero chirp) and `SS14` clamps turn-off flyback to **`5.11 V`** (vs `65.20 V` unprotected).*

---

## Documentation, BOMs, 3D Models & Manufacturing Files

- **Full Independent QA Report:** [VERIFICATION_REPORT.md](VERIFICATION_REPORT.md)
- **v2.1-Pro Engineering Architecture, Pinout & Mating Spec:** [v2-pro/docs/ARCHITECTURE_AND_INTERFACE.md](v2-pro/docs/ARCHITECTURE_AND_INTERFACE.md)
- **v2.1-Pro Master Consolidated BOM (80 lines / 228 parts, JLCPCB + Bangladesh Sourcing):** [v2-pro/docs/BOM_BD_JLCPCB.csv](v2-pro/docs/BOM_BD_JLCPCB.csv)
- **v2.1-Pro Custom Build123d 3D Models (`Board 1`):** [`v2-pro/power-carrier/3dmodels/`](v2-pro/power-carrier/3dmodels/) ([`Fuse_1812_4532Metric.step`](v2-pro/power-carrier/3dmodels/Fuse_1812_4532Metric.step), [`Pololu_Breakout-16_15.2x20.3mm.step`](v2-pro/power-carrier/3dmodels/Pololu_Breakout-16_15.2x20.3mm.step))
- **v1-Fixed Manufacturing Package:** [`v1-fixed/production/`](v1-fixed/production/) (`JLCPCB_Gerbers_v1_fixed.zip`, `BOM_JLCPCB_BD.csv`, `CPL_JLCPCB.csv`, `.step`, schematic PDF, ERC/DRC/Ngspice logs)
- **v2.1-Pro Board 1 Manufacturing Package:** [`v2-pro/power-carrier/production/`](v2-pro/power-carrier/production/) (`JLCPCB_Gerbers_power_carrier.zip`, `BOM_JLCPCB.csv`, `CPL_JLCPCB.csv`, `.step`, schematic PDF, ERC/DRC logs)
- **v2.1-Pro Board 2 Manufacturing Package:** [`v2-pro/control-ui/production/`](v2-pro/control-ui/production/) (`JLCPCB_Gerbers_control_ui.zip`, `BOM_JLCPCB.csv`, `CPL_JLCPCB.csv`, `.step`, schematic PDF, ERC/DRC logs)

### JLCPCB Fabrication & Assembly Settings

| Board | Layers | Stackup | Size | Finish | Min Track / Via | Special Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `v1-fixed` | 2 | Standard `1.6 mm` FR-4 | `75.0 × 75.0 mm` | HASL / ENIG | `>= 0.20 mm` / `0.55/0.30 mm` | 4× `1.5 mm` CNC-milled `Edge.Cuts` isolation slots |
| `v2-pro/power-carrier` | 4 | `JLC04161H-7628` (`1.6 mm`) | `136.0 × 136.0 mm` | Matte Black + ENIG | `>= 0.20 mm` / `0.50/0.30 mm` | 16× `1.5 mm` milled slots; `2 oz` outer Cu optional for higher BTS7960 thermal headroom (`1 oz` rated `10 A` cont / ch bare) |
| `v2-pro/control-ui` | 4 | `JLC04161H-7628` (`1.6 mm`) | `96.0 × 68.0 mm` | Green + ENIG | `>= 0.18 mm` / `0.50/0.30 mm` | Impedance-controlled `90 Ω` USB diff pair (`W=0.28 / S=0.18 mm` over `In1.Cu` GND); stack on `25.0 mm` M3 standoffs w/ elevated `2×10` headers |

---

## Safety Disclaimer

> **WARNING — 220 V AC MAINS & HIGH-CURRENT BATTERY/MOTOR HAZARDS:** Both `v1-fixed` and `v2-pro/power-carrier` switch lethal `220 V–250 V AC` mains voltages across their relay output terminals, and `v2-pro/power-carrier` also handles high-current `2S Li-ion` batteries and `12–24 V / 20 A` DC motor buses. Even though the PCBs incorporate `>= 3.5 mm` creepage/clearance, all-layer HV keepouts, CNC-milled `Edge.Cuts` isolation slots, and input fusing/TVS protection, always mount assembled boards inside an insulated enclosure, disconnect AC mains and battery packs before servicing or probing, never close `JP_12V_VMOT` when `V_MOT > 15 V`, and verify isolation before energizing.

---

## License

This project is open-source hardware released under the [MIT License](LICENSE).  
Copyright (c) 2026 Kabya Ghosh.
