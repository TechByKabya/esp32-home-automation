# Independent Hardware & PCB Verification Report (`v2.1-Pro` + `v1-fixed`)

**Project:** `esp32-home-automation` (v1-Fixed 2-Layer Relay PCB & **v2.1-Pro** Modular 4-Layer ESP32-S3 Automation & Motion Platform)  
**Repository:** `/Users/kabya/Desktop/kabya/pcb_design/esp32_Home_automation`  
**Verification Authority:** Independent Hardware & PCB Verifier (`@verifier` — read-only QA; zero edits to any `.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, or `.cir` file)  
**Toolchain Used:** KiCad CLI `10.0.9`, KiCad 10 native `pcbnew` Python API, OpenCASCADE (`OCP`) / `build123d`, Ngspice `47`  
**Overall Verdict:** **100% PASS — ALL 3 PCBs, 100% 3D MODEL COVERAGE, §7.2 ZERO-DEFECT ROUTING GATE, EXACT `0.000000 mm` B1↔B2 MATING, OCP 3D STACKED COLLISION CHECK & ALL 6 NGSPICE SIMULATIONS SIGNED OFF FOR FABRICATION**

---

## 1. Executive Verification Matrix

| Deliverable | Stackup / Size | ERC (`--severity-all`) | DRC (`--schematic-parity --refill-zones`) | Unconn / Parity | 3D Model Coverage | §7.2 Routing & Safety Gate | Verdict |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| **`v1-fixed/`**<br>2-CH ESP32 Relay (Untouched Verified Baseline) | 2-Layer<br>`75.0 × 75.0 mm` | **0 err**<br>0 warn | **0 err**<br>3 benign info¹ | **0 / 0** | Verified STEP (`3.37 MB`) | AC↔LV `>= 3.511 mm` (pad) / `>= 4.050 mm` (track) / `>= 4.450 mm` (pour); 4× `1.5 mm` L-slots; doubled `2.5 mm` AC traces; `NO/COM/NC` fixed & verified; ESP32 RF keepout; `C6=1 µF`, `C2=220 µF`, `U6=USBLC6-2SC6`, `D2/D3=M7`, `U4/U5=PC817C` | **PASS** |
| **`v2-pro/power-carrier/` (v2.1.0)**<br>Board 1: 2S BMS, 12V UPS, 4-CH AC, Dual StepStick & **Built-In Dual BTS7960B** | 4-Layer `JLC04161H-7628`<br>`136.0 × 136.0 mm` | **0 err**<br>0 warn | **0 err**<br>5 benign info² | **0 / 0** | **`155 / 155`** electrical (`100%`, **0 broken**; 2 Build123d STEPs + 153 KiCad 10 native) | **`inner=0, oblique=0, acute=0, tiny=0, dup=0, dangling=0, smd_vip=0, silk_ov=0`**; zero LV copper in AC zone (`X >= 98.0 mm`) on **all 4 layers** (pours stop `X <= 97.40 mm`); 16× `1.5 mm` slots; 72 doubled `2.5 mm` AC traces; `4× BTS7960B` (`TO-263-7`) + `20 A` fuse + `AOD4185` + `SMBJ28A` + `SMBJ15A` + `JP_12V_VMOT` | **PASS** |
| **`v2-pro/control-ui/` (v2.1.0)**<br>Board 2: ESP32-S3-N16R8 Front-Panel UI + **Integrated Buzzer `BZ1`** | 4-Layer `JLC04161H-7628`<br>`96.0 × 68.0 mm` | **0 err**<br>0 warn | **0 err**<br>1 benign info³ | **0 / 0** | **`61 / 61`** electrical (`100%` KiCad 10 native, **0 broken**) | **`inner=0, oblique=0, acute=0, tiny=0, dup=0, dangling=0, smd_vip=0`**; `USB_D+/D-` `90.6 Ω` diff pair skew = **`0.262 mm`** (`< 0.30 mm`); **0 interior RF keepout intrusions** across all 4 layers; `GPIO35/36/37` & `GPIO3/45/46` strictly `NC`; `BZ1` (`GPIO12` + `SS8050` + `SS14`); `Q_OR_USB` anti-backfeed verified | **PASS** |
| **`B1 ↔ B2` Mezzanine Mating & OCP 3D Collision Check** | `25.0 mm` M3 Brass Hex Standoffs | — | — | **0 net mismatches** | `809` non-void STEP solids audited | **`0.000000 mm`** error on `MH1–MH4` & **all 40 pins** of `J_B2B_A`/`J_B2B_B` (`40/40` net match); **0 OCP Boolean solid intersections**; **`+12.72 mm`** Z-clearance over bare B1 sockets (`>= 4.5 mm` w/ StepStick heatsinks); **`+2.00 mm`** HV air gap (zero AC overhang) | **PASS** |
| **Ngspice 47 Simulations** | 5× v2.1-Pro + 1× v1-fixed | — | — | — | 5 high-res plots + 6 `.log`s | 12 V-only no-battery (`0.000 mV` ping ripple), `10.0 nA` USB / `17.6 µA` B1 back-feed, `3V3` burst (`+251 mV` margin), `BTS7960B` `10.03 A` PWM & `SMBJ28A` `36.08 V` clamp (`< 40 V`), `BZ1` boot `13.7 nA` & `5.11 V` clamp | **PASS** |

*Benign `lib_footprint_mismatch` informational DRC warnings (zero fabrication defects):*
1. `v1-fixed`: `U3` thermal via drills upgraded `0.20 → 0.30 mm` for JLCPCB free standard drill; `K1/K2` coil silk moved to `F.Fab` off milled slots.
2. `v2-pro/power-carrier`: `U_CHG` (`TP5100`) QFN thermal via drills upgraded `0.20 → 0.30 mm` for JLCPCB; `K1–K4` internal silk moved to `F.Fab` off milled slots.
3. `v2-pro/control-ui`: `U_MCU` (`ESP32-S3-WROOM-1`) EPAD thermal via drills upgraded `0.20 → 0.30 mm` for JLCPCB.

---

## 2. Independent Verification Breakdown

### 2.1 v2.1.0 Architecture, Master BOM & 5 Ngspice 47 Simulations (`v2-pro/docs/`, `v2-pro/simulations/`)
- **Consolidated BOM Parity (`v2-pro/docs/BOM_BD_JLCPCB.csv`):** Verified all **80 BOM rows / 228 total components** (`163` on Board 1 + `65` on Board 2) against local KiCad 10 libraries (`/Applications/KiCad/KiCad.app/Contents/SharedSupport/`) and both finished PCBs — **0 missing symbols, 0 missing footprints, 0 broken `KiCad10_Native` 3D models, and exact 1:1 designator parity (`diff = set()`) on both boards**.
- **Ngspice 47 Simulations (All 5 v2.1-Pro `.log`s & `.png`s Visually & Numerically Verified):**
  - **Sim 1 (`sim1_dual_power_oring`):** 5-mode verification including **12 V-only (no 2S battery) with `TP5100` `8.4 V` open-battery pings** → `V_PWR_BUS = 11.436 V`, `5V_SYS = 5.033 V`, `V_LOGIC_IN = 4.748 V`, **ping ripple = `9.15 × 10⁻¹⁴ V` (`0.000 mV`)**, `I_USB_backfeed = 10.0 nA`; USB-only `I_B1_backfeed = 17.6 µA` (`V_5V_SYS = 35.8 mV`); hot 12 V → 2S → USB failover `V_LOGIC_IN_min = 4.454 V` (zero brownout).
  - **Sim 2 (`sim2_tps563201_power_transient`):** 4× relays + `BZ1` buzzer + BTS logic + `500 mA` Wi-Fi burst at both `6.6 V` depleted 2S and `12 V` no-battery adapter → `5V_SYS = 5.069 V` (`min 5.030 V`), `3V3 = 3.302 V` (`min 3.251 V`, `max 3.387 V` — **`+251 mV` margin** above ESP32-S3 `3.00 V` min).
  - **Sim 3 (`sim3_relay_driver_flyback`):** `PC817C` `I_F = 5.83 mA`, `SS8050` `V_CE(sat) = 0.113 V`, `SS14` flyback clamp **`5.33 V`** vs `65.4 V` unprotected.
  - **Sim 4 (`sim4_esp32_reset_and_debounce`):** `EN` POR crosses `V_IH` at **`14.37 ms`**; `10k+1k+100nF` rejects 5 ms chatter (`max 1.38 V << 2.475 V`).
  - **Sim 5 (`sim5_bts7960_and_buzzer` — NEW v2.1):** Built-in `BTS7960B` 20 kHz PWM (`24 V` motor) delivers `10.03 A` peak / `9.21 A` avg, filtered `V_IS = 0.792 V`, coast peak `24.51 V`, and **45 A disconnected load-dump safely clamped by `SMBJ28A` @ `36.08 V`** (`3.92 V` below `40 V` abs max); integrated buzzer `BZ1` draws **`13.7 nA` during Hi-Z boot** (zero chirp!) and `SS14` clamps 2.5 kHz turn-off to **`5.11 V`** vs `65.20 V` unprotected.

---

### 2.2 Board 1: `v2-pro/power-carrier/` (v2.1.0 — 4-Layer `136.0 × 136.0 mm`)
- **Defects Caught & Verified Fixed During QA Round 1 → Round 2:**
  - Caught 1 acute `45.0°` hairpin bend on `/V_DC_RAW` (`F.Cu` @ `(24.36, 16.50)`) and 3 bottom-bay silkscreen overlaps + hidden `NO/COM/NC` relay labels (`#38`).
  - `@v2-power-pcb` resolved every item cleanly (`#39`): obtuse `135°` route (`acute = 0`), zero silkscreen collisions (`text-text = 0`, `text-body = 0`), crisp `RELAY CH1..4 (NC | COM | NO)` on `F.SilkS` plus `NC / COM / NO` pin labels beside every `J_RLY1–4` pad on `B.SilkS`.
- **Independent ERC / DRC & §7.2 Gate:**
  - ERC: **`0` errors, `0` warnings**.
  - DRC (`--schematic-parity --refill-zones --severity-all`): **`0` errors, `0` unconnected, `0` parity issues** (5 benign `lib_footprint_mismatch` warnings).
  - Routing geometry (`1,068` tracks, `375` vias `>= 0.50/0.30 mm`): **`0` `In1.Cu`/`In2.Cu` tracks, `0` oblique segments, `0` acute bends, `0` tiny stubs, `0` duplicate segments, `0` true dangling stubs, `0` unintended SMD via-in-pads** (only intentional thermal vias inside `TO-263-7` tabs and `QFN-16` EPAD).
- **100% 3D Model Completeness:** **`155 / 155`** electrical footprints resolve to valid `.step` files (`0` missing/broken; includes Build123d `Fuse_1812_4532Metric.step` & `Pololu_Breakout-16_15.2x20.3mm.step` + native KiCad 10 `TO-263-7_TabPin4`, `TO-252-2`, `Keystone_3568`, `MKDS-3-2-5.08`, `BarrelJack_Horizontal`, `Texas_RSA_VQFN-16`, `SMDIP-4_W9.53mm`, `D_SMB`, `D_SOD-123`). Verified mathematically in OCP that `J_DC_IN` barrel opening (`local X = -13.70`) faces outward North (`Y = 0.80 mm`) and `J_VMOT`/`J_DC_MOT1/2` face outward South (`Y = 136.0 mm`).
- **Built-In Dual BTS7960B, Hardened 12 V & 4-Layer 220 V AC Safety:**
  - Confirmed pin-for-pin nets on `U_BTS1_A/B`, `U_BTS2_A/B` (direct 3.3 V drive via `1 kΩ` + `10 kΩ` pull-downs, zero `5V_SYS` back-feed path), `Q_MOT_REV` (`AOD4185` `1:/MOT_REV_G, 2:/V_MOT_FUSED, 3:/V_MOT_DC` + `D_MOT_Z` `BZT52C12`), `Q_PWR_BAT` (`AO3401A` `1:/V_DC_PROT, 2:/V_PWR_BUS, 3:/V_BATT_PROT`), `JP_12V_VMOT` + `D_VMOT_12V` + `SMBJ15A`, `SMBJ28A`, `F_MOT_MAIN (20 A)` + `F_STEP (5 A)`, `J_DC_IN` + `J_12V_IN`, `TP_BMS_WAKE`, `J_BTS_IS`, `HY2120-CB` + `FS8205A` + `TP5100` (`CS=VREG`, `TS=GND`).
  - **4-Layer AC Isolation (`X >= 98.00 mm`):** All LV pours (`F.Cu`, `In1.Cu`, `In2.Cu`, `B.Cu`) stop strictly at `X <= 97.40 mm`; zero LV vias `X >= 98.0 mm`; zero LV tracks east of coils; `72` doubled `F.Cu + B.Cu` `2.50 mm` AC contact tracks; `0` AC vias; `16× 1.50 mm` milled slots; `K1–K4` @ `ry = [24, 52, 80, 108] mm` exact `K.3(NO)→J.1`, `K.1(COM)→J.2`, `K.4(NC)→J.3`.
  - Production package verified: 14-file Gerber ZIP (`647 KB`), 48-line BOM (`163` refs), 123-row CPL, valid `5.86 MB` ISO-10303-21 STEP (`84` manifold solids), visually verified `render_top.png`, `render_bottom.png`, `render_iso.png`.

---

### 2.3 Board 2: `v2-pro/control-ui/` (v2.1.0 — 4-Layer `96.0 × 68.0 mm`)
- **Independent ERC / DRC & §7.2 Gate:**
  - ERC: **`0` errors, `0` warnings**.
  - DRC (`--schematic-parity --refill-zones --severity-all`): **`0` errors, `0` unconnected, `0` parity issues** (1 benign `lib_footprint_mismatch` warning on `U_MCU` 0.30 mm thermal via upgrade).
  - Routing geometry (`963` tracks `>= 0.180 mm`, `186` vias `>= 0.50/0.30 mm`): **`0` `In1.Cu` tracks, `0` `In2.Cu` tracks, `0` oblique segments, `0` acute bends** (verified at exact nanometer precision: all 90.0000°/180.0000°), **`0` tiny stubs, `0` duplicate segments, `0` true dangling stubs, `0` unintended SMD via-in-pads** (all 8 v2.0 via-in-pads eliminated!).
- **100% Native KiCad 10 3D Models:** **`61 / 61`** electrical footprints resolve to native KiCad 10 `.step` files (`0` missing/broken; `J_USB` upgraded to `GCT USB4105`, `BZ1` uses `Buzzer_12x9.5RM7.6`).
- **RF, USB Diff Pair, Integrated Buzzer `BZ1` & Anti-Backfeed Audit:**
  - `USB_D+` (`40.537 mm`) / `USB_D-` (`40.799 mm`) routed at `W = 0.28 mm, S = 0.18 mm` (`90.6 Ω` over uninterrupted `In1.Cu` GND) — **total skew = `0.262 mm` (`< 0.30 mm` gate!)**.
  - Explicit 4-layer `ESP32_S3_ANTENNA_KEEPOUT` (`X ∈ [24.0, 72.0], Y ∈ [0.0, 6.50]`): **`0` tracks, `0` vias, `0` interior zone vertices across all 4 layers**.
  - `ESP32-S3-WROOM-1-N16R8`: `GPIO35/36/37` (Octal PSRAM) & `GPIO3/45/46` strictly `NC`; `GPIO0` = `SW_BOOT`; `GPIO12 (Pin 20)` = `BUZZER_CTRL` → `1 kΩ` → `Q_BZ (SS8050)` + `10 kΩ` PD + `D_BZ (SS14)` + `BZ1` on `V_LOGIC_IN`; `J_EXP` Pin 6 = `GND` (5 spare GPIOs `IO2, IO10, IO11, TXD0, RXD0` + shared I2C); `Q_OR_USB` (`AO3401A` `1:G=5V_SYS, 2:S=V_LOGIC_IN, 3:D=USB_VBUS_F`) + `D_SYS` (`SS34`) verified.
  - Production package verified: 14-file Gerber ZIP (`293 KB`), 29-line BOM (`65` refs), 56-row CPL, valid `23.37 MB` ISO-10303-21 STEP (`492` manifold solids), visually verified `render_top.png`, `render_bottom.png`, `render_iso.png` (crisp silkscreen, zero overlaps).

---

### 2.4 Exact `B1 ↔ B2` Mating & OCP/Build123d 3D Stacked Assembly Collision Proof (`25.0 mm` Standoffs)
Programmatically verified both in KiCad 10 `pcbnew` (transform `X1 = x2 + 0.00`, `Y1 = y2 + 14.00`) AND via **full 3D OpenCASCADE (`OCP`) Boolean solid intersection across all `272` Board 1 solids × `537` Board 2 solids** (`v2-pro/docs/stacked_assembly_v2.1.png`):

| Mechanical / Electrical Check | Measured Value | Target / Limit | Verdict |
| :--- | :---: | :---: | :---: |
| **`MH1–MH4` Standoff Alignment (`GND ↔ GND`)** | **`0.000000 mm`** max error | `<= 0.01 mm` | **PASS** |
| **`J_B2B_A` & `J_B2B_B` (All 40 Pins, B1 `F.Cu +90°` ↔ B2 `B.Cu -90°`)** | **`0.000000 mm`** max error, **40/40 net match** (Pins 17–18 = `NC`) | `<= 0.01 mm`, 0 mismatches | **PASS** |
| **OCP 3D Solid-to-Solid Collisions (`25.0 mm` Standoffs)** | **`0` BBox overlaps, `0` Boolean intersections** (`vol > 1e-4 mm³`) | `0` collisions | **PASS** |
| **Non-B2B Vertical Z-Clearance (B1 Shadow → B2 Underside)** | **`+12.72 mm`** bare (`B1 Z_max = 12.31 mm` vs `B2 Z_min = 25.03 mm`; **`>= 4.5 mm`** with tall StepStick heatsinks!) | `>= 3.0 mm` | **PASS** |
| **Horizontal Clearance to 220 V AC HV Zone** | **`+2.00 mm`** air gap (`B2 X_max = 96.00 mm` vs AC zone `X = 98.00 mm`) | `> 0.0 mm` (zero overhang) | **PASS** |
| **Combined Stacked 3D Assembly Render** | [`v2-pro/docs/stacked_assembly_v2.1.png`](v2-pro/docs/stacked_assembly_v2.1.png) (visually inspected, 3-angle composite) | Present & verified | **PASS** |

*(Assembly Note: With `25.0 mm` M3 brass hex standoffs, mate `J_B2B_A` and `J_B2B_B` using standard tall/stackable `2×10` `2.54 mm` elevated female headers covering the `25.0 mm` inter-board spacing, e.g., stacked PC/104 long-pin female headers or `11 mm` + `14 mm` riser sockets.)*

---

### 2.5 Board 0: `v1-fixed/` (Unchanged Verified Baseline)
- Confirmed via `git status --short`: zero modifications to root original v1 (`c06cfdb` / `v1.0-original`) or `v1-fixed/` (`be43f17` / `v2.0-verified`). All previous independent checks (`0` ERC, `0` DRC, `0` unconnected, `0` parity, fixed `NO/COM/NC` silkscreen, `>= 3.511 mm` AC clearance, 4× `1.5 mm` L-slots, Ngspice verification) remain 100% intact.

---

## 3. Release Sign-Off
**Signed off by `@verifier`** — ready for `@git-ops` final `README.md` update (adding v2.1-Pro upgrades, built-in Dual BTS7960B, integrated Buzzer `BZ1`, 12 V hardening, 100% 3D renders, and `stacked_assembly_v2.1.png`), clean git commit, annotated tag `v2.1-pro-verified`, and push to `https://github.com/TechByKabya/esp32-home-automation`.
