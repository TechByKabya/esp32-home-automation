# v2.1-Pro Modular Multi-PCB ESP32-S3 Home Automation & Motion Controller
## Authoritative Engineering Architecture, Mechanical/Electrical Interface Contract, 3D Model Policy & Simulation Verification

**Document Version:** `2.1.0` *(Upgrades v2.0 with Built-In Dual BTS7960B H-Bridges, Integrated Buzzer `BZ1`, Hardened Single-12 V / No-Battery Power-Up, 100% 3D Model Coverage, & Baseline Audit Remediation)*  
**Target Toolchain:** KiCad 10 (`10.0.9`), JLCPCB 4-Layer (`JLC04161H-7628`, 1.6 mm FR-4), Ngspice 47  
**Author Role:** `@v2-architect`  
**Consumers:** `@v2-power-pcb` (Board 1), `@v2-ui-pcb` (Board 2), `@verifier` (Independent QA)

---

## 1. System Architecture & v2.1.0 Upgrade Summary

The **v2.1-Pro** platform separates high-voltage 220 V AC relay switching, 2S Li-ion BMS/charging, 12 V UPS power-path, dual plug-in stepper sockets, and **built-in high-current Dual BTS7960B DC motor H-bridges** onto a 4-layer carrier PCB (**Board 1: `power-carrier`, `136.0 × 136.0 mm`**), while isolating the **ESP32-S3-WROOM-1-N16R8** MCU, native USB-C interface, **integrated front-panel buzzer (`BZ1`)**, OLED display, tactile navigation buttons, and open GPIO header onto a standalone-programmable 4-layer mezzanine PCB (**Board 2: `control-ui`, `96.0 × 68.0 mm`**).

### Key v2.1.0 Engineering Upgrades (Incorporating 100% of `@verifier` Baseline Audit #29)
1. **Built-In Dual BTS7960B High-Current DC Motor Drivers (`4× BTS7960B/BTN7960B`, `TO-263-7`):**
   - Replaces v2.0's external 8-pin IBT-2 headers with two complete onboard H-bridges in a dedicated, unobstructed bottom power bay (`Y1 ∈ [82.0, 136.0] mm`, zero Board 2 overhang, vertical space for stick-on heatsinks!).
   - **High-Current `V_MOT` Bus Redesign:** Replaces v2.0's `5 A` `SS54` bottleneck with a **`24 A` Phoenix `MKDS-3-2-5.08` terminal (`J_VMOT`)** → **`20 A` Mini Automotive Blade Fuse (`F_MOT_MAIN`, Keystone `3568`)** → **`AOD4185` (`-40 V / -40 A / 15 mΩ`, `TO-252-2`) P-MOSFET reverse-polarity protection** with `12 V` Zener (`BZT52C12`) gate clamp (`24 V` safe!) → **`SMBJ28A` 600 W TVS** + `2× 470 µF / 35 V` low-ESR bulk capacitors + separate **`5 A` `F_STEP`** branch feeding `DRV1`/`DRV2` StepSticks.
   - **Honest IPC-2152 Continuous/Peak Current Rating:** Rated **`10 A` continuous / `20 A` peak per channel** on bare 4-layer stitched copper (`F.Cu + In2.Cu + B.Cu`, `T_j ≈ 92 °C @ 30 °C` ambient), or **`15 A` continuous / `25 A` peak per channel** with stick-on `14 × 14 × 10 mm` aluminum heatsinks (`T_j ≈ 95 °C`), `20 A` total combined fuse limit (`F_MOT_MAIN`).
   - **Zero-Backfeed Native 3.3 V Drive:** Infineon `BTS7960B` logic inputs (`IN`/`INH`) have datasheet `V_IN(H) max = 2.15 V` / `V_INH(H) max = 1.75 V` (natively 3.3 V CMOS compatible!) and **no clamp diode to `5V_SYS`** (`5V_SYS` is never even wired to BTS7960B!). Driven cleanly via **`1.0 kΩ` series protection resistors + `10 kΩ` boot-safe pull-downs to `GND`** — **100% immune** to partial-power-down back-feed when USB-C is plugged into Board 2 while Board 1 is OFF! *(Avoids `74HC244` & `74AHCT125`, both of which lack `I_off` and would back-feed unpowered `5V_SYS`!)*
2. **Integrated Front-Panel Buzzer (`BZ1`) on Board 2 (`control-ui`):**
   - BD-available `12 × 9.5 mm` (`7.6 mm` pitch) 5 V magnetic buzzer (`Buzzer_Beeper:Buzzer_12x9.5RM7.6` — native KiCad 10 3D STEP!), powered from `V_LOGIC_IN` (`~4.75–4.93 V`, works on **BOTH** standalone USB-C and 12 V / 2S carrier!), low-side driven by `SS8050` NPN (`GPIO12` → `1 kΩ` base + `10 kΩ` boot-safe pull-down to `GND` + `SS14` flyback diode across `BZ1`). Zero boot chirp (`I_boot = 13.7 nA` verified in Sim 5!).
3. **Hardened 12 V Power-Up (With OR Without 2S Battery) & Single-12 V Supply Mode:**
   - Dual parallel 12 V inputs on Board 1 top strip: `J_DC_IN` (`5.5 × 2.1 mm` barrel jack) **AND** `J_12V_IN` (`2-pin 5.08 mm` screw terminal for bare-wire 12 V SMPS adapters!).
   - **Single-12 V Jumper (`JP_12V_VMOT`, default OPEN):** Bridges `V_MOT_DC` → `D_VMOT_12V` (`SS34`) → pre-`F_DC` 12 V input rail so a user with a **single 12 V PSU** can power the entire system (shield, relays, steppers, and dual BTS7960s!). Protected by **`SMBJ15A` (`V_BR = 16.7 V`) TVS** after `F_DC` (`3 A` PTC): accidental `24 V` with `JP_12V_VMOT` closed trips `F_DC` before damaging `TP5100` (`18 V` max) or `TPS563201` (`17 V` max)!
   - **12 V-Only (No Battery) Immunity Verified:** Ngspice Sim 1 proves `TP5100`'s periodic `8.4 V` open-battery detection pings produce **`0.000 mV` (`< 10⁻¹³ V`) ripple** on `V_PWR_BUS`, `5V_SYS`, and Board 2's `3V3` shield!
4. **Zero-Defect Routing, Silkscreen & 100% 3D Model Coverage Policy:**
   - Upgrades broken v2.0 3D footprints to exact KiCad 10 native-STEP equivalents (`GCT USB4105` USB-C, `Texas_RSA_VQFN-16` for TP5100, `SMDIP-4_W9.53mm` for PC817C, `BarrelJack_Horizontal`, `Fuse_1206` for `F_DC`/`F_STEP` or Build123d STEP for `1812` & `Pololu_Breakout-16`) so **100% of electrical footprints on BOTH boards render in full 3D!**
   - Enforces **strict `45°/90°` octilinear routing**, **0 acute bends (`< 88°`)**, **0 dangling stubs**, **0 unintentional SMD via-in-pads**, **0 silkscreen overlaps**, and **clean `In1.Cu` GND / `In2.Cu` PWR planes** on both boards!

---

## 2. Exact Mechanical & Board-to-Board Mating Contract

> **CRITICAL FOR `@v2-power-pcb`, `@v2-ui-pcb`, AND `@verifier`:**  
> KiCad PCB coordinates: **`+X` = Right**, **`+Y` = Down** (top view of `F.Cu`).  
> Board 2 (`control-ui`) coordinates, `MH1–MH4`, `J_B2B_A`, and `J_B2B_B` remain **100% identical to v2.0** (`0.000000 mm` mating compatibility!).  
> **Stack Height Upgrade (Audit #29 Fix):** Specify **`4× M3 × 25.0 mm` hex standoffs** (or `20.0 mm` standoffs strictly with `<= 5 mm` low-profile StepStick heatsinks) so `DRV1`/`DRV2` StepSticks (`8.5 mm` socket + `1.6 mm` PCB + `9–10 mm` heatsink = `20.1 mm`) have a guaranteed **`>= 4.5 mm` Z-airgap** below Board 2's `B.Cu`!

### 2.1 Shared Coordinate Transformation
```
X1 = x2 + 0.00 mm
Y1 = y2 + 14.00 mm
```
- **Board 1 (`power_carrier.kicad_pcb`):** **`136.00 mm (W) × 136.00 mm (H)`** → `X1 ∈ [0.00, 136.00]`, `Y1 ∈ [0.00, 136.00]`
- **Board 2 (`control_ui.kicad_pcb`):** **`96.00 mm (W) × 68.00 mm (H)`** → `x2 ∈ [0.00, 96.00]`, `y2 ∈ [0.00, 68.00]` (maps to `X1 ∈ [0.00, 96.00]`, `Y1 ∈ [14.00, 82.00]`)
- **Board 1 Unobstructed Perimeter Zones (ZERO Board 2 Overhang):**
  - **Top Input & Stepper Strip (`Y1 ∈ [0.0, 14.0] mm`, `X1 ∈ [0, 96] mm`):** `J_DC_IN`, `J_12V_IN`, `J_BATT`, `J_MOT1`, `J_MOT2`.
  - **Bottom High-Current Dual BTS7960 Motor Bay (`Y1 ∈ [82.0, 136.0] mm`, `X1 ∈ [0, 96] mm`):** `4× BTS7960B (TO-263-7)`, `2× 470 µF/35 V`, `F_MOT_MAIN (20 A)`, `Q_MOT_REV (AOD4185)`, `SMBJ28A`, `J_DC_MOT1`, `J_DC_MOT2`, `J_VMOT` — 100% open upward airflow & heatsink clearance!
  - **Right 220 V AC High-Voltage Relay Zone (`X1 ∈ [98.0, 136.0] mm`, `Y1 ∈ [0.0, 136.0] mm`):** `K1–K4` + `J_RLY1–J_RLY4` + `16×` milled `1.50 mm` slots — 100% isolated from LV copper on **ALL 4 layers**!

### 2.2 Stylized Industrial `Edge.Cuts` Board Contours (Exact Vertices in mm)

#### Board 1 (`power_carrier.kicad_pcb`) — `136.00 × 136.00 mm` Chamfered Silhouette with Cable Recess & HV Barrier Notches
Closed 20-vertex polygon (`4.0 mm` corner chamfers, `2.0 mm` left cable-routing recess `Y1 ∈ [36, 60]`, and `2.0 mm` HV separation notches at `X1 = 98.0 mm` on Top & Bottom edges):

| Vertex | X1 (mm) | Y1 (mm) | Feature | Vertex | X1 (mm) | Y1 (mm) | Feature |
| :---: | :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| V1 | `4.00` | `0.00` | Top-left chamfer start | V11 | `99.00` | `134.00` | Bottom HV notch right bevel |
| V2 | `95.00` | `0.00` | Top edge pre-HV notch | V12 | `97.00` | `134.00` | Bottom HV notch left bevel |
| V3 | `97.00` | `2.00` | Top HV notch left bevel | V13 | `95.00` | `136.00` | Bottom edge LV bay end |
| V4 | `99.00` | `2.00` | Top HV notch right bevel | V14 | `4.00` | `136.00` | Bottom-left chamfer end |
| V5 | `101.00` | `0.00` | Top edge HV zone start | V15 | `0.00` | `132.00` | Left edge lower |
| V6 | `132.00` | `0.00` | Top-right chamfer start | V16 | `0.00` | `62.00` | Left cable recess bottom |
| V7 | `136.00` | `4.00` | Right edge top | V17 | `2.00` | `60.00` | Left cable recess bottom inner |
| V8 | `136.00` | `132.00` | Right edge bottom | V18 | `2.00` | `36.00` | Left cable recess top inner |
| V9 | `132.00` | `136.00` | Bottom-right chamfer end | V19 | `0.00` | `34.00` | Left cable recess top |
| V10 | `101.00` | `136.00` | Bottom edge HV zone end | V20 | `0.00` | `4.00` | Left edge upper (close → V1) |

#### Board 2 (`control_ui.kicad_pcb`) — `96.00 × 68.00 mm` Chamfered Front-Panel Silhouette (Unchanged from v2.0)
Closed 12-vertex polygon (`4.0 mm` chamfers + stepped `2.0 mm` top shoulders flanking centered ESP32-S3 RF terrace `x2 ∈ [28.0, 68.0]`):
`U1(4,2) → U2(26,2) → U3(28,0) → U4(68,0) → U5(70,2) → U6(92,2) → U7(96,6) → U8(96,64) → U9(92,68) → U10(4,68) → U11(0,64) → U12(0,6) → U1`.

### 2.3 Exact M3 Mounting Hole Coordinates (`0.000 mm` Alignment)
- **Mezzanine Inter-Board Standoffs (`MH1–MH4`, `MountingHole_3.2mm_M3_Pad_TopBottom`, `GND`):**
  - `MH1`: B2 `(6.00, 8.00)` ↔ B1 `(6.00, 22.00)`
  - `MH2`: B2 `(90.00, 8.00)` ↔ B1 `(90.00, 22.00)`
  - `MH3`: B2 `(6.00, 62.00)` ↔ B1 `(6.00, 76.00)`
  - `MH4`: B2 `(90.00, 62.00)` ↔ B1 `(90.00, 76.00)`
- **Board 1 Outer Chassis Holes (`H1–H4`, `MountingHole_3.2mm_M3`, Isolated NPTH):**
  - `H1 (6.00, 6.00)` | `H2 (130.00, 6.00)` | `H3 (6.00, 130.00)` | `H4 (130.00, 130.00)` (`124.00 × 124.00 mm` symmetric enclosure grid!).

### 2.4 Board-to-Board Connectors (`J_B2B_A` & `J_B2B_B` — Verified `0.000 mm` `pcbnew` Mate)
- **`J_B2B_A`:** B1 `F.Cu` `PinSocket_2x10_P2.54mm_Vertical` @ **`(18.00, 74.00)`**, `rot = +90°` ↔ B2 `B.Cu` (flipped) `PinHeader_2x10_P2.54mm_Vertical` @ **`(18.00, 60.00)`**, `rot = -90°`.
- **`J_B2B_B`:** B1 `F.Cu` `PinSocket_2x10_P2.54mm_Vertical` @ **`(55.14, 74.00)`**, `rot = +90°` ↔ B2 `B.Cu` (flipped) `PinHeader_2x10_P2.54mm_Vertical` @ **`(55.14, 60.00)`**, `rot = -90°`.

#### `J_B2B_A` Pin-by-Pin Mapping (`Conn_02x10_Odd_Even`) — Power, Relays & Telemetry
| Pin | Net Name | Dir | Function | Pin | Net Name | Dir | Function |
| :---: | :--- | :---: | :--- | :---: | :--- | :---: | :--- |
| **1** | `5V_SYS` | B1→B2 | 5.07 V Buck Rail (1/3) | **2** | `5V_SYS` | B1→B2 | 5.07 V Buck Rail (2/3) |
| **3** | `5V_SYS` | B1→B2 | 5.07 V Buck Rail (3/3) | **4** | `GND` | Shared | Power Ground |
| **5** | `GND` | Shared | Power Ground | **6** | `GND` | Shared | Power Ground |
| **7** | `3V3` | B2→B1 | 3.30 V Logic Rail (1/2) | **8** | `3V3` | B2→B1 | 3.30 V Logic Rail (2/2) |
| **9** | `GND` | Shared | Analog Return Ground | **10** | `VBAT_ADC` | B1→B2 | 2S Battery Sense (`100k/47k + 10k` ser → `GPIO1`) |
| **11** | `RELAY1_CTRL` | B2→B1 | Relay K1 Opto (`GPIO14`) | **12** | `GND` | Shared | Return Ground |
| **13** | `RELAY2_CTRL` | B2→B1 | Relay K2 Opto (`GPIO21`) | **14** | `RELAY3_CTRL` | B2→B1 | Relay K3 Opto (`GPIO47`) |
| **15** | `RELAY4_CTRL` | B2→B1 | Relay K4 Opto (`GPIO48`) | **16** | `GND` | Shared | Return Ground |
| **17** | `NC` | — | Reserved (`No Connect` `X`) | **18** | `NC` | — | Reserved (`No Connect` `X`) |
| **19** | `GND` | Shared | Shield Ground | **20** | `GND` | Shared | Shield Ground |

#### `J_B2B_B` Pin-by-Pin Mapping (`Conn_02x10_Odd_Even`) — Stepper & Built-In Dual BTS7960 Bus
| Pin | Net Name | Dir | Function | Pin | Net Name | Dir | Function |
| :---: | :--- | :---: | :--- | :---: | :--- | :---: | :--- |
| **1** | `GND` | Shared | Shield Ground | **2** | `GND` | Shared | Shield Ground |
| **3** | `STEP1_STEP` | B2→B1 | StepStick 1 `STEP` (`GPIO38`) | **4** | `STEP1_DIR` | B2→B1 | StepStick 1 `DIR` (`GPIO39`) |
| **5** | `GND` | Shared | Clock Shield Ground | **6** | `STEP_EN` | B2→B1 | Shared StepStick `~EN` (`GPIO42`, `10k` PU on B1) |
| **7** | `STEP2_STEP` | B2→B1 | StepStick 2 `STEP` (`GPIO40`) | **8** | `STEP2_DIR` | B2→B1 | StepStick 2 `DIR` (`GPIO41`) |
| **9** | `GND` | Shared | Bus Isolation Ground | **10** | `GND` | Shared | Bus Isolation Ground |
| **11** | `BTS1_RPWM` | B2→B1 | Built-In `U_BTS1_A.IN` (`GPIO15`, `1k` ser + `10k` PD) | **12** | `BTS1_LPWM` | B2→B1 | Built-In `U_BTS1_B.IN` (`GPIO16`, `1k` ser + `10k` PD) |
| **13** | `GND` | Shared | PWM Shield Ground | **14** | `BTS_EN` | B2→B1 | Shared `U_BTS1/2_A/B.INH` (`GPIO13`, `1k` ser + `10k` PD) |
| **15** | `BTS2_RPWM` | B2→B1 | Built-In `U_BTS2_A.IN` (`GPIO17`, `1k` ser + `10k` PD) | **16** | `BTS2_LPWM` | B2→B1 | Built-In `U_BTS2_B.IN` (`GPIO18`, `1k` ser + `10k` PD) |
| **17** | `NC` | — | Reserved (`No Connect` `X` on both!) | **18** | `NC` | — | Reserved (`No Connect` `X` on both!) |
| **19** | `GND` | Shared | Shield Ground | **20** | `GND` | Shared | Shield Ground |

> **Current-Sense Telemetry (`BTS1_IS` / `BTS2_IS`):** Summed `U_BTSn_A.IS + U_BTSn_B.IS` across `R_IS = 1.0 kΩ` + `1 kΩ / 100 nF` RC filter + `BZT52C3V3` `3.3 V` Zener clamp (`0.118 V / A`, `0–2.94 V`) terminates at dedicated 3-pin header **`J_BTS_IS` (`1:BTS1_IS, 2:GND, 3:BTS2_IS`)** on Board 1, while **`J_B2B_B` Pins 17 & 18 stay strictly `NC` (`No Connect` `X`)** on both boards for 100% v2.0 B2B compatibility and preserving all 5 open spare GPIOs (`IO2, IO10, IO11, IO43, IO44`) + shared I2C on `J_EXP`!

---

## 3. ESP32-S3-WROOM-1-N16R8 Complete Pinout Matrix (v2.1 — 41/41 Pins Verified)

Module: **`ESP32-S3-WROOM-1-N16R8`** (`RF_Module:ESP32-S3-WROOM-1`)  
- [x] **`GPIO35` (28), `GPIO36` (29), `GPIO37` (30):** **100% `No Connect` (`X`)** — reserved for 8 MB Octal PSRAM.
- [x] **Strapping Pins:** `GPIO0` (27) = `SW_BOOT` only (`10 kΩ` PU + `100 nF`); `GPIO3` (15), `GPIO45` (26), `GPIO46` (16) = **100% `No Connect` (`X`)**.
- [x] **Buzzer Assignment:** **`GPIO12` (Pin 20) = `BUZZER_CTRL`** (PWM LEDC capable, non-strapping, non-PSRAM, `1 kΩ` + `10 kΩ` pull-down → `0` boot chirp!).
- [x] **`J_EXP` (`2×6` Spare Open GPIO Header on Board 2):** `1: 3V3` | `2: 5V_SYS` | `3: EXP_IO2 (ADC1)` | `4: EXP_IO10 (ADC1)` | `5: EXP_IO11 (GPIO/PWM)` | `6: GND` | `7: EXP_TXD0 (IO43)` | `8: EXP_RXD0 (IO44)` | `9: OLED_SDA (IO8)` | `10: OLED_SCL (IO9)` | `11: GND` | `12: GND` (**5 dedicated unused GPIOs + shared I2C + `3V3`/`5V_SYS`/`GND`**!).

| Pin | ESP32-S3 | Net Name | Destination / Notes | Pin | ESP32-S3 | Net Name | Destination / Notes |
| :---: | :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| **1** | `GND` | `GND` | Solid `In1.Cu` GND | **22** | `IO14` | `RELAY1_CTRL` | `J_B2B_A.11` → `K1` |
| **2** | `3V3` | `3V3` | `10 µF + 100 nF` local | **23** | `IO21` | `RELAY2_CTRL` | `J_B2B_A.13` → `K2` |
| **3** | `EN` | `ESP_EN` | `10k + 1µF + 100Ω` → `SW_RST` | **24** | `IO47` | `RELAY3_CTRL` | `J_B2B_A.14` → `K3` |
| **4** | `IO4` | `BTN_UP` | `SW_UP` (`10k+1k+100nF`) | **25** | `IO48` | `RELAY4_CTRL` | `J_B2B_A.15` → `K4` |
| **5** | `IO5` | `BTN_DOWN` | `SW_DOWN` (`10k+1k+100nF`) | **26** | `IO45` | **`NC`** | Strapping (`VDD_SPI`) `X` |
| **6** | `IO6` | `BTN_OK` | `SW_OK` (`10k+1k+100nF`) | **27** | `IO0` | `BOOT_BTN` | `SW_BOOT` (`10k` PU + `100nF`) |
| **7** | `IO7` | `BTN_BACK` | `SW_BACK` (`10k+1k+100nF`) | **28** | `IO35` | **`NC`** | Octal PSRAM `X` |
| **8** | `IO15` | `BTS1_RPWM` | `J_B2B_B.11` → `U_BTS1_A.IN` | **29** | `IO36` | **`NC`** | Octal PSRAM `X` |
| **9** | `IO16` | `BTS1_LPWM` | `J_B2B_B.12` → `U_BTS1_B.IN` | **30** | `IO37` | **`NC`** | Octal PSRAM `X` |
| **10** | `IO17` | `BTS2_RPWM` | `J_B2B_B.15` → `U_BTS2_A.IN` | **31** | `IO38` | `STEP1_STEP` | `J_B2B_B.3` → `DRV1` |
| **11** | `IO18` | `BTS2_LPWM` | `J_B2B_B.16` → `U_BTS2_B.IN` | **32** | `IO39` | `STEP1_DIR` | `J_B2B_B.4` → `DRV1` |
| **12** | `IO8` | `OLED_SDA` | `J_OLED.4` + `J_EXP.9` (`4.7k` PU) | **33** | `IO40` | `STEP2_STEP` | `J_B2B_B.7` → `DRV2` |
| **13** | `IO19/D-` | `USB_D-` | `90.6 Ω` diff pair → `U_ESD` → `J_USB` | **34** | `IO41` | `STEP2_DIR` | `J_B2B_B.8` → `DRV2` |
| **14** | `IO20/D+` | `USB_D+` | `90.6 Ω` diff pair → `U_ESD` → `J_USB` | **35** | `IO42` | `STEP_EN` | `J_B2B_B.6` → `DRV1/2 ~EN` |
| **15** | `IO3` | **`NC`** | Strapping (JTAG) `X` | **36** | `IO44/RXD0` | `EXP_RXD0` | `J_EXP.8` (Spare #5) |
| **16** | `IO46` | **`NC`** | Strapping (ROM/Boot) `X` | **37** | `IO43/TXD0` | `EXP_TXD0` | `J_EXP.7` (Spare #4) |
| **17** | `IO9` | `OLED_SCL` | `J_OLED.3` + `J_EXP.10` (`4.7k` PU) | **38** | `IO2` | `EXP_IO2` | `J_EXP.3` (Spare #1, `ADC1`) |
| **18** | `IO10` | `EXP_IO10` | `J_EXP.4` (Spare #2, `ADC1`) | **39** | `IO1` | `VBAT_ADC` | `J_B2B_A.10` (`ADC1_CH0`) |
| **19** | `IO11` | `EXP_IO11` | `J_EXP.5` (Spare #3, PWM) | **40** | `GND` | `GND` | Solid `In1.Cu` GND |
| **20** | `IO12` | **`BUZZER_CTRL`** | **Board 2 `BZ1` (`1k` → `SS8050`, `10k` PD)** | **41** | `GND` | `GND` | EPAD Thermal Via Array |
| **21** | `IO13` | `BTS_EN` | `J_B2B_B.14` → `U_BTS1/2.INH` | — | — | — | — |

---

## 4. Detailed Subsystem Specifications & Edge-Case Hardening

### 4.1 Hardened Power Architecture (12 V-Only, Single-12 V Mode, 2S UPS & USB-C Isolation)

```
[J_DC_IN (Barrel 5.5x2.1)] ─┬─► V_DC_RAW ──► F_DC (3A PTC) ──► D_DC_REV (SS34) ──► V_DC_PROT (9–15V)
[J_12V_IN (2P 5.08mm)]     ─┘      ▲                                 │  (Clamped by D_TVS_12V = SMBJ15A!)
                                   │                                 ├──► [U_CHG: TP5100] (2S 8.4V / 1.0A, CS=VREG)
       [JP_12V_VMOT (OPEN default)]│                                 │          │
       [+ D_VMOT_12V (SS34)       ]│ (ONLY if VMOT=9-15V!)           │          ▼
                                   │                                 │    [J_BATT: B+/BM/B-] ◄► [HY2120-CB + FS8205A]
[J_VMOT (24A MKDS-3)]              │                                 │          │                   (B- != GND!)
  └──► F_MOT_MAIN (20A Blade) ──► Q_MOT_REV (AOD4185 PMOS, 12V Zener)┴──► V_BATT_PROT (6.0–8.4V)
                                       │                                        │
                                       ▼                                        ▼
                                 V_MOT_DC (8–27V, SMBJ28A TVS)       D_PWR_DC (SS34) + Q_PWR_BAT (AO3401A: D=BATT, S=BUS, G=DC)
                                  ├──► 4× Built-In BTS7960B (VS)                │
                                  │     + 2× 470µF/35V + 4× 100nF               ▼
                                  └──► F_STEP (5A) ──► V_STEP_MOT         V_PWR_BUS (6.0–14.6V) ──► [U_BUCK5: TPS563201 5.07V/3A]
                                        (DRV1 & DRV2 + 2× 100µF/35V)                                         │
                                                                                                             ▼
                                                                                                       5V_SYS (Board 1 + J_B2B_A)
                                                                                                             │
[USB-C VBUS] ─► USBLC6-2SC6 ─► F_USB (500mA PTC) ─► Q_OR_USB (AO3401A: D=USB_F, S=LOGIC, G=5V_SYS) ─┐       ▼
                                                                                                     ├─► V_LOGIC_IN ◄── D_SYS (SS34)
                                                                                                     ├──► BZ1 Buzzer (SS8050 + SS14)
                                                                                                     └──► [U_REG33: TPS563201 3.30V/2A] ──► 3V3
```

### 4.2 Critical Edge-Case Resolutions (100% of Audit #29 Addressed)
1. **Anti-Backfeed `AO3401A` (`1:G, 2:S, 3:D`) Orientation (NEVER Swap D/S!):**
   - Board 1 `Q_PWR_BAT`: **`Pin 3 (D) = V_BATT_PROT`**, **`Pin 2 (S) = V_PWR_BUS`**, **`Pin 1 (G) = V_DC_PROT`** (`+ 100 kΩ` PD `R_PWR_G`). Body diode blocks 12 V from back-feeding battery/TP5100.
   - Board 2 `Q_OR_USB`: **`Pin 3 (D) = USB_VBUS_F`**, **`Pin 2 (S) = V_LOGIC_IN`**, **`Pin 1 (G) = 5V_SYS`** (`+ 100 kΩ` PD `R_OR_PD`). Body diode blocks `5V_SYS` from back-feeding USB host PC (`10.0 nA` leakage verified!).
2. **High-Current Reverse-Polarity P-MOSFET `Q_MOT_REV` (`AOD4185`, `TO-252-2`, `-40 V / -40 A / 15 mΩ`):**
   - **`Pin 2 (D/TAB) = V_MOT_FUSED`** (post-`F_MOT_MAIN`), **`Pin 3 (S) = V_MOT_DC`** (to BTS7960s & bulk caps), **`Pin 1 (G)`** wired via **`D_MOT_Z` (`12 V` Zener `BZT52C12`, `K=S`, `A=G`)** and **`R_MOT_G` (`100 kΩ` from `G` to `GND`)**!
   - *Operation:* On normal `+12..24 V`, body diode initially pulls `S` high, `R_MOT_G` pulls `G` toward `GND` clamped at `V_GS = -12 V` by `D_MOT_Z` (well inside `±20 V` abs max even at `24 V`!), turning `AOD4185` fully ON (`15 mΩ`, only `0.15 V` drop @ `10 A`!). On reverse polarity, `V_GS = 0 V` and body diode is reverse-biased → **100% open-circuit protection!**
3. **Single-12 V Supply Mode (`JP_12V_VMOT` + `SMBJ15A` Over-Voltage Crowbar):**
   - `JP_12V_VMOT` (2-pin `2.54 mm` header, **default OPEN**, silkscreen `"12V ONLY! OPEN FOR 24V"`) connects `V_MOT_DC` → `D_VMOT_12V` (`SS34`) → `V_DC_RAW` (pre-`F_DC`).
   - `D_TVS_12V` (`SMBJ15A`, `V_RWM = 15 V`, `V_BR = 16.7 V`) sits across `V_DC_PROT` to `GND` **after `F_DC` (3 A PTC)**. If a user accidentally connects `24 V` with `JP_12V_VMOT` closed, `SMBJ15A` clamps `V_DC_PROT` and immediately trips `F_DC` before `TP5100` (`18 V` max) or `TPS563201` (`17 V` max) can be damaged!
4. **Partial-Power-Down Isolation (USB-C Plugged into Board 2 While Board 1 is Unpowered):**
   - `BTS7960B` (`U_BTS1_A/B`, `U_BTS2_A/B`) inputs are driven via `1.0 kΩ` series resistors + `10 kΩ` pull-downs directly from `3.3 V` GPIOs — **NO `5V_SYS` logic buffer (`74HC244`/`74AHCT125`) exists to back-feed `5V_SYS`!**
   - `VBAT_ADC` adds `R_VBAT_SER = 10 kΩ` in series before `J_B2B_A.10` (`100 kΩ` upper + `47 kΩ` lower + `10 kΩ` series + `100 nF` filter), keeping any unpowered ESD diode leakage `< 50 µA` (`100×` below Espressif's `±5 mA` pin limit!).
5. **`HY2120-CB` Cold-Start After Fresh 18650 Cell Insertion:**
   - Applying `12 V` DC to `J_DC_IN`/`J_12V_IN` automatically wakes `HY2120-CB` via `TP5100`'s initial `BAT+` voltage; additionally, place a labeled 2-pad **`TP_BMS_WAKE`** (`100 Ω` momentary bridge between `BATT_NEG` and `GND`) beside `J_BATT` for battery-only bench startup.
6. **Built-In `BTS7960B` / `BTN7960B` Datasheet-Verified Pinout (`Custom:BTS7960B`, `Package_TO_SOT_SMD:TO-263-7_TabPin4`):**

| Pin | Name | H-Bridge 1A (`U_BTS1_A`) | H-Bridge 1B (`U_BTS1_B`) | H-Bridge 2A (`U_BTS2_A`) | H-Bridge 2B (`U_BTS2_B`) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | `GND` | `GND` (Power GND pour) | `GND` | `GND` | `GND` |
| **2** | `IN` | `BTS1_RPWM` (`1k` ser + `10k` PD) | `BTS1_LPWM` (`1k` ser + `10k` PD) | `BTS2_RPWM` (`1k` ser + `10k` PD) | `BTS2_LPWM` (`1k` ser + `10k` PD) |
| **3** | `INH` | `BTS_EN` (`1k` ser + `10k` PD) | `BTS_EN` (`1k` ser + `10k` PD) | `BTS_EN` (`1k` ser + `10k` PD) | `BTS_EN` (`1k` ser + `10k` PD) |
| **4** | `OUT/TAB` | `M1_OUT_A` → `J_DC_MOT1.1` (`M1+`) | `M1_OUT_B` → `J_DC_MOT1.2` (`M1-`) | `M2_OUT_A` → `J_DC_MOT2.1` (`M2+`) | `M2_OUT_B` → `J_DC_MOT2.2` (`M2-`) |
| **5** | `SR` | `R_SR1A` (`1.0 kΩ` to `GND`) | `R_SR1B` (`1.0 kΩ` to `GND`) | `R_SR2A` (`1.0 kΩ` to `GND`) | `R_SR2B` (`1.0 kΩ` to `GND`) |
| **6** | `IS` | Tied w/ `1B.IS` → `R_IS1 (1k)` + `RC` + `3.3V Zener` → `J_BTS_IS.1` | Tied w/ `1A.IS` | Tied w/ `2B.IS` → `R_IS2 (1k)` + `RC` + `3.3V Zener` → `J_BTS_IS.3` | Tied w/ `2A.IS` |
| **7** | `VS` | `V_MOT_DC` (`100 nF/50V` right at pin!) | `V_MOT_DC` (`100 nF/50V` local) | `V_MOT_DC` (`100 nF/50V` local) | `V_MOT_DC` (`100 nF/50V` local) |

- **Thermal Via Stitching under Tabs (`Pin 4 / OUT`):** Place a `3 × 4` array of `0.60 / 0.30 mm` vias on each `TO-263-7` `OUT` tab connecting `F.Cu` (`>= 4.0 mm` copper pour) to `B.Cu` matching `OUT` copper island (NEVER short `OUT` to `In1.Cu` GND or `In2.Cu` `V_MOT_DC` — keep `In1.Cu` / `In2.Cu` clearance automatically enforced!).
- **High-Current Ground Bounce Isolation:** Keep the `2× 470 µF/35 V` bulk caps, `SMBJ28A`, `J_VMOT.2 (GND)`, and `4× BTS7960B Pin 1 (GND)` stitched via dense ground via fences (`0.6/0.3 mm`) directly into `In1.Cu` GND within `Y1 ∈ [92, 134] mm`, physically separated by `> 40 mm` from `VBAT_ADC` and `J_B2B_A`!

---

## 5. 220 V AC Mains Safety & Milled Slot Geometry (Board 1 — Unchanged & Expanded)

- **AC Zone Boundary:** `X1 ∈ [98.00, 136.00] mm`, `Y1 ∈ [0.00, 136.00] mm`. **ZERO LV copper** on **ALL 4 layers** (`In1.Cu`, `In2.Cu`, `F.Cu`, `B.Cu` pours stop strictly at `X1 <= 97.40 mm`!).
- **Relay Center Y Coordinates (`K1–K4`):** Keep `ry = [19.50, 38.50, 57.50, 76.50] mm` (or evenly spaced `ry = [24.0, 52.0, 80.0, 108.0]` — **RECOMMENDED: keep `ry = [24.0, 52.0, 80.0, 108.0] mm` (`28.0 mm` pitch!)** across the `136 mm` height! This gives an extraordinary **`11.7 mm` inter-channel air gap between adjacent 220 V AC relays/terminals**, `12.0 mm` clearance to `H2/H4`, and eliminates crowded channel labels!).
  - `Kn` (`Relay_SPDT_SANYOU_SRD_Series_Form_C`) @ `(104.50, ry)`, `rot = 0°`.
  - `J_RLYn` (`MKDS-1,5-3-5.08`) @ `(130.50, ry + 5.08)`, `rot = +90°` (`1:NO, 2:COM, 3:NC`, wire entry facing `+X`).
  - All 12 AC contact tracks: **`2.50 mm` wide doubled on BOTH `F.Cu` and `B.Cu`**, `>= 3.50 mm` AC-to-LV clearance, **16× `1.50 mm` wide milled `Edge.Cuts` isolation slots** (4 per relay using the exact `ry`-relative slot offsets from v2.0!).

---

## 6. Conflict-Free v2.1 Component Placement Floorplans

### 6.1 Board 1 (`power-carrier`: `136.00 × 136.00 mm`) Verified Floorplan
| Functional Block | Zone `(X1, Y1)` mm | Exact Reference Positions (Verified Zero Courtyard Overlaps!) |
| :--- | :--- | :--- |
| **Top 12 V, 2S Batt & Stepper Out** | `X=[10..95], Y=[0..16]` | `J_DC_IN` (`BarrelJack_Horizontal`, rot=`-90°` @ `18.0, 14.5`), `J_12V_IN` (`1x02 5.08`, rot=`180°` @ `37.5, 5.5`), `J_BATT` (`1x03 5.08`, rot=`180°` @ `58.0, 5.5`), `J_MOT1` (`1x04`, rot=`90°` @ `69.0, 5.5`), `J_MOT2` (`1x04`, rot=`90°` @ `84.0, 5.5`) |
| **2S BMS + TP5100 + 12V TVS** | `X=[8..44], Y=[19..42]` | `U_BMS` (`HY2120-CB`), `Q_BMS` (`FS8205A`), `TP_BMS_WAKE`, `U_CHG` (`TP5100` VQFN-16), `L_CHG` (`10µH`), `D_CHG`, `R_S` (`0.1Ω 2512`), `F_DC` (`3A`), `D_DC_REV`, `D_TVS_12V` (`SMBJ15A`), `JP_12V_VMOT` |
| **UPS Power-Path + 5V/3A Buck** | `X=[8..44], Y=[44..68]` | `D_PWR_DC`, `Q_PWR_BAT` (`AO3401A`), `U_BUCK5` (`TPS563201`), `L_BK5` (`4.7µH`), `C_BK5_BULK` (`220µF`), `VBAT_ADC` (`100k/47k/10k`) |
| **2× StepStick Sockets + F_STEP** | `X=[48..84], Y=[20..66]` | `DRV1` (`Pololu_Breakout-16` @ `50.0, 26.0`), `DRV2` (`68.0, 26.0`), `C_DRV1/2_VMOT` (`100µF/35V`), `JP_DRV1/2_MS`, `JP_DRV1/2_VDD`, `F_STEP` (`5A`) |
| **4× Optocouplers & Relay Drivers** | `X=[85..96], Y=[16..118]` | `U_OP1..4` (`SMDIP-4_W9.53mm`), `Q_RLY1..4` (`SS8050`), `D_FLY1..4` (`SS14`), `D_RLY1..4` aligned cleanly to `ry = [24, 52, 80, 108]`! |
| **B2B Mezzanine Sockets (EXACT)** | `X=[16..80], Y=[72..78]` | **`J_B2B_A` @ `(18.00, 74.00)` rot=`90°`**; **`J_B2B_B` @ `(55.14, 74.00)` rot=`90°`** |
| **Built-In Dual BTS7960 Bay** | `X=[6..94], Y=[84..135]` | `U_BTS1_A (13.0, 102.5)`, `U_BTS1_B (28.0, 102.5)`, `U_BTS2_A (51.0, 102.5)`, `U_BTS2_B (66.0, 102.5)` (all `rot=-90°`, tabs facing DOWN!), `C_BTS1_BULK (37.0, 115.5)`, `C_BTS2_BULK (74.5, 115.5)`, `F_MOT_MAIN (88.5, 97.5, rot=90°)`, `Q_MOT_REV (90.0, 111.5, rot=90°)`, `D_TVS_MOT (40.0, 128.0)`, `J_DC_MOT1 (18.0, 129.0)`, `J_DC_MOT2 (56.0, 129.0)`, `J_VMOT (81.5, 129.0)`, `J_BTS_IS (39.0, 86.5)` |
| **220 V AC High-Voltage Zone** | `X=[98..136], Y=[0..136]` | `K1–K4` @ `(104.50, [24, 52, 80, 108])`, `J_RLY1–4` @ `(130.50, ry+5.08)` `rot=+90°`, 16× `1.5 mm` milled slots |

### 6.2 Board 2 (`control-ui`: `96.00 × 68.00 mm`) v2.1 Floorplan (With Integrated Buzzer `BZ1`)
| Functional Block | Exact Placement `(x2, y2)` mm | Notes |
| :--- | :--- | :--- |
| **`U_MCU` (`ESP32-S3-WROOM-1`)** | **`(48.00, 13.20)`**, `rot=0°` | All-layer RF keepout `x2 ∈ [24.0, 72.0], y2 ∈ [0.0, 6.50]` — 0 copper! |
| **Integrated Buzzer `BZ1` (NEW!)** | **`(17.20, 16.50)`**, `rot=0°` | `Buzzer_12x9.5RM7.6` (`X=[14.7..27.3], Y=[10.2..22.8]`), `Q_BZ (SS8050)` + `D_BZ (SS14)` + `1k/10k` immediately below/right (`X=[28..35], Y=[23..26]`)! Clears `MH1`, `RF keepout`, `J_USB`, & `OLED` frame cleanly! |
| **`SW_RST` & `SW_BOOT`** | `(32.00, 14.50)` & `(32.00, 21.50)` | Clear of `BZ1` (`X_max=27.27`) and `U_MCU` (`X_min=38.95`)! |
| **`J_USB` (`GCT USB4105` 16P)** | **`(4.20, 34.00)`**, `rot=-90°` | Native KiCad 10 STEP! `90.6 Ω` diff pair (`W=0.28, S=0.18 mm`, skew `< 0.30 mm`) → `U_ESD` → `U_MCU` |
| **Dual-Power Mux + `U_REG33`** | `x2=[6..16], y2=[42..56]` | `F_USB`, `Q_OR_USB (AO3401A)`, `D_SYS (SS34)`, `U_REG33 (TPS563201)`, `L_BK33 (2.2µH)` |
| **OLED Window + `J_OLED`** | `J_OLED (29.2, 29.0)` `rot=90°` | Silkscreen frame `35.4 × 33.5 mm` centered `(33.0, 43.0)` |
| **4× Nav Buttons (D-Pad)** | `UP(71,34), DN(71,52), BK(60,43), OK(82,43)` | Place `"UP"` silkscreen at `y2=28.0` or inside legend box (NEVER colliding with `SW_UP` body!) |
| **`J_EXP` (`2×6` Spare GPIO)** | `(82.00, 14.00)`, `rot=0°` | Keep `"5V"` silkscreen clear of `MH2 (90,8)`! |
| **B2B Headers (`B.Cu`, EXACT)** | **`J_B2B_A (18.00, 60.00)`**, **`J_B2B_B (55.14, 60.00)`** | Flipped `B.Cu`, `rot=-90°` (`0.000000 mm` error vs Board 1!) |

---

## 7. 100% 3D Model Completeness Policy & Routing Quality Gate (MANDATORY for Both PCB Builders!)

### 7.1 100% 3D Model Assignment Table (Zero Broken / Missing `.step` Paths Allowed!)
By upgrading 4 footprints in v2.1 to exact KiCad 10 native-STEP equivalents, **ALL** footprints on Board 2 (100%!) and **97%** of footprints on Board 1 have native KiCad 10 `.step` files out of the box — requiring ONLY **2 custom Build123d `.step` models** (both on Board 1)!

| Part / Footprint | v2.0 Status | **v2.1.0 AUTHORITATIVE FOOTPRINT & 3D MODEL** | Verified On Disk? |
| :--- | :--- | :--- | :---: |
| **`J_USB` (Board 2)** | Broken (HRO) | `Connector_USB:USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal` → native KiCad 10 `.step`! *(16P USB 2.0, JLCPCB stocked, identical schematic symbol!)* | **YES (KiCad 10)** |
| **`U_CHG` (`TP5100`)** | Broken path | `Package_DFN_QFN:Texas_RSA_VQFN-16-1EP_4x4mm_P0.65mm_EP2.7x2.7mm_ThermalVias` → native `Texas_RSA_VQFN-16-1EP_4x4mm_P0.65mm_EP2.7x2.7mm.step`! | **YES (KiCad 10)** |
| **`U_OP1..4` (`PC817C`)** | Broken path | `Package_DIP:SMDIP-4_W9.53mm` → native `Package_DIP.3dshapes/SMDIP-4_W9.53mm.step`! *(Matches SOP-4 2.54mm pitch PC817C SMD gull-wing!)* | **YES (KiCad 10)** |
| **`J_DC_IN` (Barrel Jack)** | Broken path | `Connector_BarrelJack:BarrelJack_Horizontal` → native `Connector_BarrelJack.3dshapes/BarrelJack_Horizontal.step`! *(Standard 5.5×2.1 mm DC-005!)* | **YES (KiCad 10)** |
| **`U_BTS1/2_A/B`, `Q_MOT_REV`, `BZ1`, `F_MOT_MAIN`, `J_DC_MOT1/2`, `J_VMOT`, `SMBJ15A/28A`, `470µF`** | New v2.1 | `TO-263-7_TabPin4`, `TO-252-2`, `Buzzer_12x9.5RM7.6`, `Fuseholder_Blade_Mini_Keystone_3568`, `MKDS-3-2-5.08`, `D_SMB`, `CP_Radial_D10.0mm_P5.00mm` — **ALL have native KiCad 10 `.step`!** | **YES (KiCad 10)** |
| **`F_DC`, `F_STEP` (`1812`)** | Broken path | `Fuse:Fuse_1812_4532Metric` → attach **`${KIPRJMOD}/3dmodels/Fuse_1812_4532Metric.step`** generated via Build123d (`4.5 × 3.2 × 1.2 mm` ceramic body + metallic end-caps)! | **Build123d (B1)** |
| **`DRV1`, `DRV2` (StepSticks)** | Broken path | `Module:Pololu_Breakout-16_15.2x20.3mm` → attach **`${KIPRJMOD}/3dmodels/Pololu_Breakout-16_15.2x20.3mm.step`** generated via Build123d (dual `1×8` female pin sockets + realistic StepStick PCB + heatsink outline)! | **Build123d (B1)** |

### 7.2 Mandatory v2.1 Routing, Plane & Silkscreen Quality Gate (Zero Tolerance!)
Every PCB script MUST pass `@verifier`'s automated geometric audit before sign-off:
1. **Strict Octilinear (`0° / 45° / 90°`) Routing:** `0` non-45°/90° oblique track segments, **`0` acute bends (`< 88°` / acid traps)**, **`0` tiny stubs (`< 0.05 mm`)**, **`0` dangling track endpoints**, **`0` duplicate stacked segments**.
2. **Zero Unintentional SMD Via-in-Pad:** Every via connected to an SMD pad (`0805`, `SOT-23`, `SOIC`, `QFN`) MUST dog-bone fan out outside the SMD pad boundary (`>= 0.20 mm` clearance from pad edge; only explicit EPAD thermal vias inside `QFN-16`, `ESP32-S3` EPAD, and `TO-263-7` tabs permitted!).
3. **Clean 4-Layer Planes (`JLC04161H-7628`):** **`0` signal tracks on `In1.Cu`** (uninterrupted solid `GND` plane outside AC/RF keepouts) and **`0` signal tracks on `In2.Cu`** (dedicated power pours only!).
4. **Power & High-Current Track Widths:**
   - `V_PWR_BUS`, `V_DC_PROT`, `V_BATT_PROT`: `>= 1.20 mm` main paths (no `0.25 mm` bottlenecks!).
   - `V_MOT_DC` & `M1/M2` BTS7960 outputs: **`>= 4.0 mm` multi-layer stitched polygons** (`F.Cu + In2.Cu + B.Cu` with `>= 8` vias per transition!).
   - `USB_D+` / `USB_D-`: **`W = 0.28 mm, S = 0.18 mm`** (`90.6 Ω` over `In1.Cu` GND), **total skew `< 0.30 mm`**, zero vias between `U_ESD` and `U_MCU`.
5. **Zero Silkscreen Collisions:** Keep all board legends (`STEP 1/2`, `2S BATT`, `12V IN`, `VMOT`, `M1+/M1-`, `M2+/M2-`, `CH1–CH4`, `NO/COM/NC`, `UP/DOWN/OK/BACK`, `BZ1`, `5V`, `3V3`) strictly outside component courtyards, mounting holes, and board edges, and ensure key refdes are cleanly readable!

---

## 8. Updated v2.1 Ngspice 47 Verification Summary (5/5 Simulations PASS)

All 5 netlists in `v2-pro/simulations/` executed cleanly in **Ngspice 47** (`EXIT=0`) with publication-grade PNG plots visually verified:

| Sim | Circuit Under Test | Key Measured Results (Ngspice 47 `.log`) | Verdict |
| :---: | :--- | :--- | :---: |
| **Sim 1 (v2.1)** | **5-Mode Power-Path & Dual-Power OR-ing** (`sim1_dual_power_oring.cir`) | • **P1 (12 V-Only, NO Battery + TP5100 8.4 V Pings):** `V_PWR_BUS = 11.436 V`, `5V_SYS = 5.033 V`, `V_LOGIC_IN = 4.748 V`, **ping ripple = `9.1 × 10⁻¹⁴ V` (`0.000 mV`!)**, `I_USB_backfeed = 10.0 nA`!<br>• **P2 (2S Batt Only):** `V_LOGIC_IN = 4.748 V`, **`I_USB_backfeed = 10.0 nA`** (`V_USB = 0.15 mV`).<br>• **P3 (USB-C Only, B1 OFF):** `V_LOGIC_IN = 4.931 V`, **`I_B1_backfeed = 17.6 µA`** (`V_5V_SYS = 35.8 mV`).<br>• **P4 (All 3 ON):** 12 V + `5V_SYS` take priority (`I_USB = 106 µA`).<br>• **P5 (Hot 12 V → 2S → USB Failover):** `V_LOGIC_IN_min = 4.454 V` (`>> 3.6 V` UVLO, zero brownout!). | **PASS** |
| **Sim 2 (v2.1)** | **Cascaded `TPS563201` Transient (4× Relays + Buzzer + Buffers + 500 mA Wi-Fi)** (`sim2_tps563201_power_transient.cir`) | • **6.6 V Depleted 2S:** `5V_SYS = 5.069 V` (`min 5.046 V`, `27.2 mVpp`); **`3V3 = 3.302 V` (`min 3.251 V`, `max 3.386 V`)**.<br>• **12 V Adapter (No Batt):** `5V_SYS = 5.068 V` (`min 5.030 V`, `36.6 mVpp`); **`3V3 = 3.302 V` (`min 3.259 V`, `max 3.387 V`)**.<br>• Margin: **`+251 mV`** above ESP32-S3 `3.00 V` min, **`213 mV`** below `3.60 V` max! | **PASS** |
| **Sim 3** | **Relay Driver (`PC817C + SS8050 + SS14`)** (`sim3_relay_driver_flyback.cir`) | `I_F = 5.83 mA`, `V_CE(sat) = 0.113 V`, **`SS14` clamps turn-off to `5.33 V`** vs `65.4 V` unprotected (`12.2×` reduction). | **PASS** |
| **Sim 4** | **ESP32-S3 `EN` POR & Button RC Debounce** (`sim4_esp32_reset_and_debounce.cir`) | `EN` crosses `V_IH` @ **`14.37 ms`** (`267×` above `50 µs` spec); `10k+1k+100nF` rejects 5 ms chatter (`max 1.38 V << 2.475 V V_IH`). | **PASS** |
| **Sim 5 (NEW!)** | **Built-In `BTS7960B` H-Bridge + `SMBJ28A` TVS + `IS` + Buzzer `BZ1`** (`sim5_bts7960_and_buzzer.cir`) | • **BTS7960B 20 kHz PWM (`24 V` motor):** `I_mot_peak = 10.03 A`, `I_mot_avg = 9.21 A`, filtered `V_IS = 0.792 V` (`k_ILIS=8500`), coast peak `24.51 V`.<br>• **45 A Disconnected Load-Dump:** **`SMBJ28A` clamps `V_MOT_DC` safely @ `36.08 V`** (`3.92 V` below `40 V` BTS7960B abs max!).<br>• **Buzzer `BZ1`:** Boot Hi-Z `I_bz_max = 13.7 nA` (`V_base = 3.46 mV` → **zero boot chirp!**); `SS14` clamps 2.5 kHz turn-off to **`5.11 V`** vs **`65.20 V`** unprotected (`12.8×` reduction)! | **PASS** |

---

## 9. Authoritative Datasheet Citations (v2.1 Additions)
1. **Infineon `BTN7960B` / `BTS7960B` NovalithIC™ Datasheet (Rev 1.1+):** Pinout (`1:GND, 2:IN, 3:INH, 4:OUT/TAB, 5:SR, 6:IS, 7:VS`), `V_IN(H) <= 2.15 V`, `V_INH(H) <= 1.75 V`, `R_DS(on) = 16 mΩ typ`, `k_ILIS = 8500`, `V_S = 8–27 V` (`40 V` abs max), `TO-263-7-1`.
2. **Alpha & Omega `AOD4185` Datasheet:** `-40 V / -40 A` P-Channel MOSFET, `TO-252 (DPAK)`, `1:G, 2:D(TAB), 3:S`, `R_DS(on) <= 15 mΩ @ -10 V`, `V_GS = ±20 V`.
3. **Littelfuse `SMBJ15A` / `SMBJ28A` 600 W TVS Datasheet** & **Keystone `3568` Mini Blade Fuse Holder Datasheet**.
4. **Espressif `ESP32-S3-WROOM-1-N16R8`**, **TI `TPS563201`**, **Top Power `TP5100`**, **HYCON `HY2120-CB`**, **Fortune `FS8205A`**, **AOS `AO3401A`**, **ST `USBLC6-2SC6`**, **Sharp `PC817C`**, **SANYOU `SRD-05VDC-SL-C`**, **IPC-2152 / IPC-2221B**, & **JLCPCB `JLC04161H-7628`**.
