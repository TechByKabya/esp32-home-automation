# Independent Hardware & PCB Verification Report

**Project:** `esp32-home-automation` (v1-Fixed 2-Layer Relay PCB & v2-Pro Modular 4-Layer ESP32-S3 Automation & Motion Platform)  
**Repository:** `/Users/kabya/Desktop/kabya/pcb_design/esp32_Home_automation`  
**Verification Authority:** Independent Hardware & PCB Verifier (`@verifier` — read-only QA, zero edits to any schematic, PCB, or simulation source file)  
**Toolchain Used:** KiCad CLI `10.0.9`, KiCad 10 native `pcbnew` Python API, Ngspice `47`  
**Overall Verdict:** **100% PASS — ALL 3 PCBs, B1↔B2 MATING CONTRACT, BOMs, PRODUCTION PACKAGES & 5 NGSPICE SIMULATIONS SIGNED OFF FOR FABRICATION**

---

## 1. Executive Summary Matrix

| Deliverable | Layers / Size | ERC (`--severity-all`) | DRC (`--schematic-parity --refill-zones`) | Unconnected / Parity | Safety & Key Engineering Checks | Production Package | Verdict |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- | :---: |
| **`v1-fixed/`**<br>2-CH ESP32 Relay (Re-route) | 2-Layer<br>`75.0 × 75.0 mm` | **0 errors**<br>0 warnings | **0 errors**<br>3 benign info warns¹ | **0 / 0** | AC↔LV pad `>= 3.511 mm`, track `>= 4.050 mm`, pour `>= 4.450 mm`; 4× `1.5 mm` L-slots; doubled `2.5 mm` AC traces; `NO/COM/NC` fixed & verified; ESP32 RF keepout; `C6=1 µF`, `C2=220 µF`, `U6=USBLC6-2SC6`, `D2/D3=M7`, `U4/U5=PC817C` | 13-file Gerber ZIP, BOM (25 lines / 46 parts), CPL (37 SMD), valid `3.37 MB` STEP, PDF, 3D renders | **PASS** |
| **`v2-pro/power-carrier/`**<br>Board 1: BMS, 4-CH AC & Motion | 4-Layer (`JLC04161H-7628`)<br>`136.0 × 96.0 mm` | **0 errors**<br>0 warnings | **0 errors**<br>5 benign info warns² | **0 / 0** | Zero LV copper pours/vias in AC zone (`X >= 98.0 mm`) on **all 4 layers** (pours stop at `X <= 97.40 mm`, `>= 5.600 mm` from AC); AC↔LV pad `>= 3.511 mm`, track `>= 4.200 mm`, via `>= 7.628 mm`; 16× `1.5 mm` milled slots; 72 doubled `2.5 mm` AC traces; `HY2120-CB`+`FS8205A`+`TP5100` 2S 8.4V; `AO3401A` anti-backfeed verified | 14-file Gerber ZIP, BOM (40 lines / 129 parts), CPL (96 SMD), valid `4.02 MB` STEP, PDF, 3D renders | **PASS** |
| **`v2-pro/control-ui/`**<br>Board 2: ESP32-S3 Front-Panel UI | 4-Layer (`JLC04161H-7628`)<br>`96.0 × 68.0 mm` | **0 errors**<br>0 warnings | **0 errors**<br>1 benign info warn³ | **0 / 0** | `ESP32-S3-N16R8` `GPIO35/36/37` (Octal PSRAM) & `GPIO3/45/46` strictly `NC`; `GPIO0`=`SW_BOOT` only; **0 interior RF keepout intrusions** across all 4 layers; `90.6 Ω` USB diff pair (`W=0.28 mm`, `S=0.18 mm`, `0.000 mm` skew ESD→MCU); `Q_OR_USB` (`AO3401A`) + `D_SYS` (`SS34`) anti-backfeed verified | 14-file Gerber ZIP, BOM (26 lines / 60 parts), CPL (52 SMD), valid `18.83 MB` STEP, PDF, 3D renders | **PASS** |
| **`B1 ↔ B2` Mezzanine Mating** | Stacked on `20 mm` M3 standoffs | — | — | **0 net mismatches** | **0.000000 mm** error across all `4× M3` holes (`MH1–MH4`, `GND`) and **all 40 pins** of `J_B2B_A` & `J_B2B_B` (`F.Cu rot=+90°` ↔ `B.Cu flipped rot=-90°`); `1.92 mm` air gap before Board 1 HV zone | Cross-verified via KiCad 10 `pcbnew` Python script | **PASS** |
| **Ngspice 47 Simulations** | 4× v2-Pro + 1× v1-fixed | — | — | — | Dual-power back-feed (`17.2 µA` / `10.0 nA`), cascaded `TPS563201` transient (`+244 mV` margin), relay flyback clamp (`5.33 V` vs `65.4 V`), `EN` reset (`14.37 ms`) + button debounce | 5 `.log` files + 4 `.cir` + 4 high-res `.png` plots | **PASS** |

*Benign `lib_footprint_mismatch` informational warnings (zero manufacturing defects):*
1. `v1-fixed`: `U3` EPAD thermal via drills upgraded `0.20 → 0.30 mm` for JLCPCB free standard drill; `K1/K2` internal relay coil silk moved to `F.Fab` off the milled slots.
2. `v2-pro/power-carrier`: `U_CHG` (`TP5100`) QFN thermal via drills upgraded `0.20 → 0.30 mm` for JLCPCB; `K1–K4` internal silk moved to `F.Fab` off the milled slots.
3. `v2-pro/control-ui`: `U_MCU` (`ESP32-S3-WROOM-1`) EPAD thermal via drills upgraded `0.20 → 0.30 mm` for JLCPCB.

---

## 2. Independent Verification Details by Subsystem

### 2.1 v2-Pro Architecture, Master BOM & Ngspice 47 Simulations (`v2-pro/docs/`, `v2-pro/simulations/`)
- **KiCad 10 Library Audit:** Programmatically verified all **69 BOM rows / 189 total components** (`129` on Board 1 + `60` on Board 2) in `v2-pro/docs/BOM_BD_JLCPCB.csv` against `/Applications/KiCad/KiCad.app/Contents/SharedSupport/{symbols,footprints}` — **0 missing symbols, 0 missing footprints**, exact 1:1 designator parity with both finished PCBs (`diff = set()`).
- **Datasheet Pinout Cross-Verification:** Confirmed exact pinouts and 2S operating modes against manufacturer datasheets:
  - `TP5100` (QFN-16 + EPAD): `CS (Pin 13)` tied to `VREG (Pin 10)` for 2S `8.4 V` mode; `TS (Pin 11)` tied to `GND` (NTC disabled); `RTRICK (Pin 12)` to `GND` (10% pre-charge); `R_S = 0.10 Ω` 2512 (`1.0 A` charge rate); `L_CHG = 10 µH / 3.4 A`; `D_CHG = SS34`.
  - `HY2120-CB` (SOT-23-6) + `FS8205A` (TSSOP-8): `OD→G1 (Pin 4)`, `OC→G2 (Pin 5)`, `CS→2 kΩ→GND (PACK-)`, `VC→100 Ω→BM`, `VDD→100 Ω→B+`, `VSS→B-` (`BATT_NEG` strictly isolated from system `GND` across `S1↔S2`).
  - `ESP32-S3-WROOM-1-N16R8`: All 41 pins audited; `GPIO35/36/37` (Octal PSRAM) and `GPIO3/45/46` strapping pins have explicit `No Connect` flags; `GPIO0` dedicated strictly to `SW_BOOT`; analog telemetry uses `ADC1` only (`IO1`, `IO2`, `IO10`).
- **Ngspice 47 Verification Logs & Waveforms (Visually Inspected):**
  - **Sim 1 (`sim1_dual_power_oring`):** Phase 1 (USB only) `V_LOGIC_IN = 4.931 V`, USB→Board 1 back-feed **`17.2 µA`** (`V_5V_SYS = 80.8 mV`); Phase 3 (2S Battery only) `V_LOGIC_IN = 4.776 V`, Board 1→USB back-feed **`10.0 nA`** (`V_USB = 0.15 mV`); Phase 4 hot carrier unplug `V_LOGIC_IN_min = 4.492 V` (zero brownout).
  - **Sim 2 (`sim2_tps563201_power_transient`):** Tested both 2S depleted (`6.6 V`) and full (`8.4 V`) corners under 4× relays ON (`+288 mA`) + `500 mA` Wi-Fi TX burst (`120→620 mA`): `5V_SYS = 5.069 V` (`min 5.042 V`, `16.3 mVpp`), `3V3 = 3.302 V` (`min 3.244 V`, `max 3.363 V` — **`+244 mV` margin** above ESP32-S3 `3.00 V` minimum).
  - **Sim 3 (`sim3_relay_driver_flyback`):** `PC817C` `I_F = 5.83 mA`, `SS8050` `I_B = 4.14 mA`, `V_CE(sat) = 0.113 V`, `I_coil = 70.7 mA`; `SS14` clamps turn-off flyback to **`5.33 V`** vs `65.40 V` unprotected (`4.7×` below `SS8050` `25 V` `V_CEO`).
  - **Sim 4 (`sim4_esp32_reset_and_debounce`):** `EN` (`10 kΩ + 1 µF`) crosses `V_IH (2.475 V)` at **`14.37 ms`** (`267×` above Espressif `50 µs` min); `10 kΩ + 1 kΩ + 100 nF` button debounce suppresses 5 ms chatter to `<= 1.38 V` (`<< 2.475 V` `V_IH`).

---

### 2.2 Board 0: `v1-fixed` 2-Layer ESP32 Dual-Channel Relay PCB (`v1-fixed/`)
- **Defect Caught & Resolved During Verification:** Initial QA detected a critical 220V AC silkscreen/net swap on `J4` and `J5` where KiCad's `SANYOU_SRD_Form_C` Pin 4 (`NC`) routed to Pin 1 (labeled `NO`) and Pin 3 (`NO`) routed to Pin 3 (labeled `NC`). `@v1-fixer` corrected the schematic and cleanly re-routed all 6 AC contact tracks straight down (`2.50 mm` doubled on `F.Cu` + `B.Cu`). Re-verification confirmed:
  - `K1.3 (NO) → J4.1 (NO)`, `K1.1 (COM) → J4.2 (COM)`, `K1.4 (NC) → J4.3 (NC)`
  - `K2.3 (NO) → J5.1 (NO)`, `K2.1 (COM) → J5.2 (COM)`, `K2.4 (NC) → J5.3 (NC)`
- **Independent ERC / DRC:** `0 errors, 0 warnings` (ERC); `0 errors, 0 unconnected, 0 parity issues` (DRC `--schematic-parity --refill-zones`).
- **220V AC Isolation & RF Keepout:**
  - AC pad ↔ LV pad: **`3.511 mm`** (relay package intrinsic `COM↔COIL`)
  - AC copper ↔ LV track: **`4.050 mm`**
  - AC copper ↔ `F.Cu` / `B.Cu` GND pour: **`4.450 mm`**
  - **4× `1.50 mm` CNC-milled rounded L-slots** on `Edge.Cuts` between coils and contacts; **28 doubled `F.Cu`+`B.Cu` `2.50 mm` AC segments**, zero AC vias.
  - Explicit `ESP32_Antenna_Keepout` over `U3` overhang; `C6 = 1 µF`, `C2 = 220 µF` bulk cap, `U6 = USBLC6-2SC6` ESD, `D2/D3 = M7`, `U4/U5 = PC817C`, `U2 = AMS1117-3.3`.
- **JLCPCB DFM & Visual Audit:** Global min track `0.200 mm`, min via `0.550 / 0.300 mm`, `VCC` trunks `0.80–1.00 mm`, `/dc_3.3v` `0.60–0.80 mm`. Top & bottom 3D renders inspected: zero overlaps, clean silkscreen (`J1`, `J3`, `J4`, `J5`, `J6`), crisp slots, valid `3.37 MB` ISO-10303-21 STEP (`17` manifold solids).
- **Ngspice Verification (`v1-fixed/production/ngspice_verification.log`):** `EN` delay improved `1.93 ms → 14.37 ms`; `5V VCC` surge droop margin improved `29.5 mV → 121.1 mV` (`4.1×`); `M7` flyback clamped to `5.75 V`.

---

### 2.3 Board 1: `v2-pro/power-carrier` 4-Layer Power, BMS, 4-CH AC & Motion Carrier (`v2-pro/power-carrier/`)
- **Independent ERC / DRC:** `0 errors, 0 warnings` (ERC); `0 errors, 0 unconnected, 0 parity issues` (DRC `--schematic-parity --refill-zones`).
- **4-Layer 220V AC Mains Safety Verification (`JLC04161H-7628`):**
  - `F.Cu` GND pour max X = **`97.40 mm`** (min AC clearance **`5.600 mm`**)
  - `In1.Cu` GND plane max X = **`97.40 mm`** (min AC clearance **`5.600 mm`**)
  - `In2.Cu` Power pours max X = **`97.40 mm`** (min AC clearance **`5.600 mm`**)
  - `B.Cu` GND pour max X = **`97.40 mm`** (min AC clearance **`5.600 mm`**)
  - Zero LV vias or non-coil tracks east of `X = 98.00 mm`.
  - AC pad ↔ LV pad = **`3.511 mm`**, AC copper ↔ LV track = **`4.200 mm`**, AC copper ↔ LV via = **`7.628 mm`**.
  - **16× `1.50 mm` CNC-milled stadium isolation slots** on `Edge.Cuts`; **72 doubled `F.Cu`+`B.Cu` `2.50 mm` AC contact tracks**; zero AC vias; all 4 channels verified `K.3(NO)→J_RLY.1`, `K.1(COM)→J_RLY.2`, `K.4(NC)→J_RLY.3`.
- **Circuit Polarity & DFM Audit:**
  - `Q_PWR_BAT` (`AO3401A`) verified anti-backfeed orientation: `Pin 1 (G) = /V_DC_PROT`, `Pin 2 (S) = /V_PWR_BUS`, `Pin 3 (D) = /V_BATT_PROT`.
  - `DRV1/2` StepStick sockets, `JP_DRV_VDD`/`MS` jumpers, `100 µF/35 V` bulk caps, and `J_BTS1/2` (8-pin IBT-2 headers with `100 Ω` series + `10 kΩ` boot-safe pull-downs) verified 100% against spec.
  - Global min track = `0.200 mm`, `184` vias (`min 0.500 / 0.300 mm`), 14-file Gerber ZIP + `4.02 MB` ISO-10303-21 STEP (`22` manifold solids) + 40-row BOM + 96-row CPL. Top & bottom 3D renders visually clean with zero collisions and clear silkscreen polarity markings (`B-/BM/B+`, `- +`, `1B 1A 2A 2B`, `DANGER 220V AC MAINS`, `HV ISOLATED 3.5mm+`).

---

### 2.4 Board 2: `v2-pro/control-ui` 4-Layer ESP32-S3 Front-Panel UI PCB (`v2-pro/control-ui/`)
- **Independent ERC / DRC:** `0 errors, 0 warnings` (ERC); `0 errors, 0 unconnected, 0 parity issues` (DRC `--schematic-parity --refill-zones`).
- **Dual-Power Back-Feed & MCU Audit:**
  - `Q_OR_USB` (`AO3401A`) verified anti-backfeed orientation: `Pin 1 (G) = 5V_SYS`, `Pin 2 (S) = V_LOGIC_IN`, `Pin 3 (D) = USB_VBUS_F` (post-`F_USB`); `D_SYS` (`SS34`) `Pin 1 (K) = V_LOGIC_IN`, `Pin 2 (A) = 5V_SYS`.
  - `U_MCU` (`ESP32-S3-WROOM-1-N16R8`): Pins `28/29/30` (`IO35/36/37`) and `15/16/26` (`IO3/46/45`) verified strictly `NC`; `Pin 27 (IO0) = BOOT_BTN`; `EN` = `10 kΩ + 1 µF + 100 Ω` (`SW_RST`); `4×` nav buttons (`SW_UP/DOWN/OK/BACK`) with RC debounce; `J_OLED` (`GND/3V3/SCL/SDA`) & `J_EXP` (`2×6` spare GPIO header) silkscreen labels verified 100% against pad coordinates & nets.
- **RF Keepout & Signal Integrity:**
  - Explicit 4-layer `ESP32_S3_ANTENNA_KEEPOUT` (`X ∈ [24.0, 72.0]`, `Y ∈ [0.0, 6.50]`): **0 tracks, 0 vias, 0 interior copper pour intrusions** on `F.Cu`, `In1.Cu`, `In2.Cu`, and `B.Cu`.
  - `USB_D+` / `USB_D-` routed at `W = 0.28 mm` / `S = 0.18 mm` (`90.6 Ω` diff on `JLC04161H-7628`) over uninterrupted `In1.Cu` GND plane with `0.000 mm` skew from `U_ESD` to `U_MCU` (`0.855 mm` total incl. USB-C A/B dual-row stub transition).
- **JLCPCB DFM & Visual Audit:** Global min track = `0.180 mm` (`>= 0.15 mm`), `167` vias (`min 0.500 / 0.300 mm`), 14-file Gerber ZIP + `18.83 MB` ISO-10303-21 STEP (`433` manifold solids) + 26-row BOM + 52-row CPL. Top & bottom 3D renders visually clean, crisp silkscreen (`RF ANTENNA KEEP CLEAR`, `0.96"/1.3" I2C OLED`, `UP/DOWN/BACK/OK`, `GPIO EXP`, `P1` markers on `B.Cu`).

---

### 2.5 Exact Millimeter & Electrical `Board 1 ↔ Board 2` Mezzanine Mating Proof
Verified programmatically by loading both `power_carrier.kicad_pcb` and `control_ui.kicad_pcb` into KiCad 10 `pcbnew` and applying the exact pure-translation stackup transform (`X1 = x2 + 0.00 mm`, `Y1 = y2 + 14.00 mm`, Board 2 right-side-up on `20 mm` M3 standoffs):

| Feature | Board 1 (`power-carrier`) Global (mm) | Board 2 (`control-ui`) Transformed (mm) | Position Error | Layer / Orientation | Electrical Net Match |
| :--- | :---: | :---: | :---: | :--- | :---: |
| **`MH1` (M3)** | `(6.000, 22.000)` | `(6.000, 22.000)` | **`0.000000 mm`** | Plated Thru-Hole | `GND ↔ GND` |
| **`MH2` (M3)** | `(90.000, 22.000)` | `(90.000, 22.000)` | **`0.000000 mm`** | Plated Thru-Hole | `GND ↔ GND` |
| **`MH3` (M3)** | `(6.000, 76.000)` | `(6.000, 76.000)` | **`0.000000 mm`** | Plated Thru-Hole | `GND ↔ GND` |
| **`MH4` (M3)** | `(90.000, 76.000)` | `(90.000, 76.000)` | **`0.000000 mm`** | Plated Thru-Hole | `GND ↔ GND` |
| **`J_B2B_A` (20 pins)** | `P1=(18.00, 74.00)` .. `P20=(40.86, 76.54)` | `P1=(18.00, 74.00)` .. `P20=(40.86, 76.54)` | **`0.000000 mm`** | B1 `F.Cu` (`+90°`) ↔ B2 `B.Cu` flipped (`-90°`) | **20 / 20 EXACT** |
| **`J_B2B_B` (20 pins)** | `P1=(55.14, 74.00)` .. `P20=(78.00, 76.54)` | `P1=(55.14, 74.00)` .. `P20=(78.00, 76.54)` | **`0.000000 mm`** | B1 `F.Cu` (`+90°`) ↔ B2 `B.Cu` flipped (`-90°`) | **20 / 20 EXACT** |
| **HV Clearance** | AC Zone starts `X1 = 98.00 mm` | Board 2 right edge `X1 = 96.08 mm` | **`1.92 mm` air gap** | Zero Board 2 overhang over 220V AC zone | **SAFE** |

---

## 3. Repository Integrity & Release Sign-Off
- Verified via `git status --short`: untouched original v1 root project remains clean (`c06cfdb` / `v1.0-original`); all new deliverables live cleanly inside `v1-fixed/`, `v2-pro/`, and `VERIFICATION_REPORT.md`.
- **Signed off by `@verifier`** — ready for `@git-ops` final `README.md` update, commit, and push to `TechByKabya/esp32-home-automation`.
