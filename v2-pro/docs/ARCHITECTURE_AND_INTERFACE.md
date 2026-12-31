# v2-Pro Modular Multi-PCB ESP32-S3 Home Automation & Motion Controller
## Authoritative Engineering Architecture, Mechanical/Electrical Interface Contract & Simulation Verification

**Document Version:** `2.0.0`  
**Target Toolchain:** KiCad 10 (`10.0.9`), JLCPCB 4-Layer (`JLC04161H-7628`, 1.6 mm FR-4), Ngspice 47  
**Author Role:** `@v2-architect`  
**Consumers:** `@v2-power-pcb` (Board 1), `@v2-ui-pcb` (Board 2), `@verifier` (Independent QA)

---

## 1. Product System Architecture Overview

The **v2-Pro** platform splits high-voltage 220 V AC switching, 2S Li-ion BMS/charging, and high-current motion drivers onto a dedicated 4-layer carrier PCB (**Board 1: `power-carrier`**) while isolating the **ESP32-S3-WROOM-1-N16R8** MCU, native USB-C interface, OLED display, tactile navigation buttons, and open GPIO header onto a clean, standalone-programmable 4-layer front-panel mezzanine PCB (**Board 2: `control-ui`**).

### Architectural Highlights
- **Zero-Overhang Mains Safety:** Board 2 (`96.0 × 68.0 mm`) mounts strictly over the low-voltage left region of Board 1 (`X ∈ [0.0, 96.0] mm`, `Y ∈ [14.0, 82.0] mm`). The entire **220 V AC High-Voltage Relay Zone (`X ∈ [98.0, 136.0] mm`)** sits completely outside Board 2's footprint with **zero LV copper on all 4 layers**, `≥ 3.5 mm` AC-to-LV clearance (`5.0 mm` from `COM` to LV planes), `2.50 mm` contact tracks, and **`1.50 mm` milled `Edge.Cuts` isolation slots** between coils and contacts.
- **Zero-Backfeed Dual-Power Isolation:** Board 2 carries a local `TPS563201` (`3.30 V / 2 A`) synchronous buck fed by an `AO3401A` P-MOSFET + `SS34` Schottky dual-power mux. Plugging USB-C into Board 2 powers **only** the 3.3 V logic domain (standalone flashing works even detached from Board 1) with `< 18 µA` leakage into `5V_SYS`; running from Board 1's 2S battery / 12 V DC adapter exhibits **`10 nA`** back-feed into the host PC's USB-C VBUS (verified in Ngspice Sim 1).
- **True UPS Power-Path + 2S Li-ion BMS/Charger:** External `9–15 V DC` (nominal `12 V / 3 A`) simultaneously powers the system via `D_PWR_DC` (`SS34`) while `TP5100` (`1.0 A`, `8.4 V` 2S mode) charges the 2S 18650 pack protected by `HY2120-CB` + `FS8205A` (OV/UV/OC/SC). On mains loss, `Q_PWR_BAT` (`AO3401A`) switches cleanly to battery power (`~12.3 hr` runtime on 2S 2600 mAh cells) without false charge termination.
- **Plug-and-Play Bangladesh + JLCPCB Motion Ecosystem:** Dual 16-pin Pololu StepStick sockets (`A4988` / `DRV8825` / `TMC2209` with `JP_DRV1/2_VDD` fault protection for DRV8825 `~FLT`), dual standard 8-pin `BTS7960 (IBT-2)` 43 A H-bridge headers with `100 Ω` series protection + `10 kΩ` boot-safe pull-downs, and 4× opto-isolated (`PC817C + SS8050 + SS14`) `10 A / 250 VAC` relays.

---

## 2. Exact Mechanical & Board-to-Board Mating Contract

> **CRITICAL FOR `@v2-power-pcb`, `@v2-ui-pcb`, AND `@verifier`:**  
> All coordinates use KiCad's standard PCB coordinate convention: **`+X` = Right**, **`+Y` = Down** (top view looking at `F.Cu`).  
> When stacked, **Board 2 sits right-side-up (`F.Cu` facing up, `B.Cu` facing down)** directly above Board 1 on **`4× M3 × 20.0 mm` hex standoffs** (matching `20.0 mm` stackable `2×10` headers or `11.0 mm` + `8.5 mm` elevated sockets, giving `≥ 20.0 mm` Z-clearance over StepStick heatsinks and electrolytic caps).

### 2.1 Shared Coordinate Transformation
Any physical feature at Board 2 local coordinates `(x2, y2)` maps to Board 1 global coordinates `(X1, Y1)` by pure translation (zero rotation, zero board flip):

```
X1 = x2 + 0.00 mm
Y1 = y2 + 14.00 mm
```

- **Board 1 Bounding Box:** `136.00 mm (W) × 96.00 mm (H)` → `X1 ∈ [0.00, 136.00]`, `Y1 ∈ [0.00, 96.00]`
- **Board 2 Bounding Box:** `96.00 mm (W) × 68.00 mm (H)` → `x2 ∈ [0.00, 96.00]`, `y2 ∈ [0.00, 68.00]` (maps to `X1 ∈ [0.00, 96.00]`, `Y1 ∈ [14.00, 82.00]`)
- **Exposed Perimeter Strips on Board 1 (ZERO Board 2 Overhang):**
  - **Top Edge (`Y1 ∈ [0.0, 14.0] mm`):** `J_DC_IN` barrel jack, `J_BATT` (2S `B+/BM/B-`), `J_VMOT` (12–24 V motor power), `J_MOT1` & `J_MOT2` stepper connectors — 100% unobstructed screwdriver and cable access.
  - **Bottom Edge (`Y1 ∈ [82.0, 96.0] mm`):** `J_BTS1` & `J_BTS2` (8-pin IBT-2 headers) + `TP5100` `CHRG`/`STDBY` & `5V_SYS` status LEDs — 100% visible and accessible.
  - **Right Edge (`X1 ∈ [98.0, 136.0] mm`):** Dedicated **220 V AC High-Voltage Zone** (`K1–K4` + `J_RLY1–J_RLY4`) — 100% outside Board 2 (`2.0 mm` horizontal air gap to Board 2 right edge, `7.0 mm` to nearest `COM` pad!).

### 2.2 Stylized Industrial `Edge.Cuts` Board Contours (Exact Vertices in mm)

#### Board 1 (`power_carrier.kicad_pcb`) — `136.00 × 96.00 mm` Chamfered Silhouette with Left Grip/Cable Recess & AC Waist Notch
Closed 16-vertex polygon (all angles `45°` / `90°`, `4.0 mm` corner chamfers, `2.0 mm` recessed cable-routing waist notch on Left edge `Y1 ∈ [36, 60]`, and `2.0 mm` HV separation notch on Top & Bottom edges at `X1 = 98.0 mm` visually keying the AC/LV barrier!):

| Vertex | X1 (mm) | Y1 (mm) | Feature |
| :---: | :---: | :---: | :--- |
| V1 | `4.00` | `0.00` | Top-left chamfer start |
| V2 | `95.00` | `0.00` | Top edge before HV notch |
| V3 | `97.00` | `2.00` | HV barrier notch left bevel |
| V4 | `99.00` | `2.00` | HV barrier notch right bevel |
| V5 | `101.00` | `0.00` | Top edge HV zone start |
| V6 | `132.00` | `0.00` | Top-right chamfer start |
| V7 | `136.00` | `4.00` | Right edge top |
| V8 | `136.00` | `92.00` | Right edge bottom |
| V9 | `132.00` | `96.00` | Bottom-right chamfer end |
| V10 | `101.00` | `96.00` | Bottom edge HV zone end |
| V11 | `99.00` | `94.00` | Bottom HV barrier notch right bevel |
| V12 | `97.00` | `94.00` | Bottom HV barrier notch left bevel |
| V13 | `95.00` | `96.00` | Bottom edge after HV notch |
| V14 | `4.00` | `96.00` | Bottom-left chamfer end |
| V15 | `0.00` | `92.00` | Left edge lower |
| V16 | `0.00` | `62.00` | Left cable recess bottom start |
| V17 | `2.00` | `60.00` | Left cable recess bottom inner |
| V18 | `2.00` | `36.00` | Left cable recess top inner |
| V19 | `0.00` | `34.00` | Left cable recess top end |
| V20 | `0.00` | `4.00` | Left edge upper (connect back to V1) |

*(Note: Verify closed polyline `V1 → V2 → ... → V20 → V1` on `Edge.Cuts` with `0.15 mm` stroke width.)*

#### Board 2 (`control_ui.kicad_pcb`) — `96.00 × 68.00 mm` Matching Chamfered Front-Panel Silhouette with Top-Center RF Terrace
Closed 12-vertex polygon (`4.0 mm` corner chamfers + stepped `2.0 mm` shoulder bezels flanking the centered `ESP32-S3-WROOM-1` RF terrace at `x2 ∈ [28.0, 68.0]` so the antenna sits proudly at `y2 = 0.00 mm` with sleek industrial styling):

| Vertex | x2 (mm) | y2 (mm) | Feature |
| :---: | :---: | :---: | :--- |
| U1 | `4.00` | `2.00` | Top-left chamfer end (recessed shoulder) |
| U2 | `26.00` | `2.00` | Left shoulder before RF terrace |
| U3 | `28.00` | `0.00` | RF terrace left bevel |
| U4 | `68.00` | `0.00` | RF terrace right bevel (`ESP32-S3` antenna flush at `y2=0.00`!) |
| U5 | `70.00` | `2.00` | Right shoulder start |
| U6 | `92.00` | `2.00` | Top-right chamfer start |
| U7 | `96.00` | `6.00` | Right edge top |
| U8 | `96.00` | `64.00` | Right edge bottom |
| U9 | `92.00` | `68.00` | Bottom-right chamfer end |
| U10 | `4.00` | `68.00` | Bottom-left chamfer start |
| U11 | `0.00` | `64.00` | Left edge bottom |
| U12 | `0.00` | `6.00` | Left edge top (connect back to U1) |

### 2.3 Exact M3 Mounting Hole Coordinates (0.01 mm Tolerance)

#### Mezzanine Inter-Board Standoff Holes (`MH1–MH4`, 1:1 Aligned Between Board 1 & Board 2)
Footprint: `MountingHole:MountingHole_3.2mm_M3_Pad_TopBottom` (`3.2 mm` drill, `6.0 mm` annular pad tied to `GND`).

| Hole | Board 2 Local `(x2, y2)` mm | Board 1 Global `(X1, Y1)` mm | Net | Notes |
| :---: | :---: | :---: | :---: | :--- |
| **MH1** | `(6.00, 8.00)` | `(6.00, 22.00)` | `GND` | Clears Board 2 top-left chamfer `(4,2)-(0,6)` by `> 3.5 mm` & ESP32 keepout by `18 mm` |
| **MH2** | `(90.00, 8.00)` | `(90.00, 22.00)` | `GND` | Symmetric top-right standoff |
| **MH3** | `(6.00, 62.00)` | `(6.00, 76.00)` | `GND` | Clears `J_B2B_A` left pad (`18.0 mm`) by `8.15 mm` |
| **MH4** | `(90.00, 62.00)` | `(90.00, 76.00)` | `GND` | Clears `J_B2B_B` right pad (`78.0 mm`) by `8.15 mm` |

*(Standoff rectangle = exactly `84.00 × 54.00 mm` on BOTH boards!)*

#### Board 1 Outer Enclosure Chassis Holes (`H1–H4`, Electrically Isolated NPTH)
Footprint: `MountingHole:MountingHole_3.2mm_M3` (`3.2 mm` non-plated drill, NO copper pad — safe next to 220 V AC zone!).

| Hole | Board 1 Global `(X1, Y1)` mm | Net | Notes |
| :---: | :---: | :---: | :--- |
| **H1** | `(6.00, 6.00)` | Isolated (NPTH) | Outer chassis top-left |
| **H2** | `(130.00, 6.00)` | Isolated (NPTH) | Outer chassis top-right (`5.5 mm` from `J_RLY1` top pad) |
| **H3** | `(6.00, 90.00)` | Isolated (NPTH) | Outer chassis bottom-left |
| **H4** | `(130.00, 90.00)` | Isolated (NPTH) | Outer chassis bottom-right (`5.5 mm` from `J_RLY4` bottom pad) |

*(Chassis mounting rectangle = exactly `124.00 × 84.00 mm`!)*

### 2.4 Board-to-Board Connector Placement & Verified KiCad 10 Mating Rule (`J_B2B_A` & `J_B2B_B`)

> **VERIFIED IN KICAD 10 `pcbnew` TO `0.000 mm` ACROSS ALL 40 PINS:**  
> Because `PinSocket_2x10` and `PinHeader_2x10` have opposite X-row parity in KiCad's official footprint library, placing **`PinSocket_2x10_P2.54mm_Vertical` on Board 1 `F.Cu` at `rot = +90°`** mates **pin-for-pin with ZERO offset (`0.000 mm` on Pins 1–20)** against **`PinHeader_2x10_P2.54mm_Vertical` flipped onto Board 2 `B.Cu` at `rot = -90°`**!  
> Furthermore, placing both headers near the bottom edge (`y2 = 60.00 mm`, asymmetric in Y) provides automatic **Poka-Yoke mechanical keying** — Board 2 physically cannot be plugged in 180° backwards!

| Connector | Board 1 (`F.Cu`) Footprint, Pos & Rot | Board 2 (`B.Cu`, Flipped) Footprint, Pos & Rot | Verified Pin 1 / Pin 2 / Pin 19 / Pin 20 (Board 1 Frame) |
| :--- | :--- | :--- | :--- |
| **`J_B2B_A`** | `Connector_PinSocket_2.54mm:PinSocket_2x10_P2.54mm_Vertical` @ **`(18.00, 74.00)`**, **`rot = 90°`** | `Connector_PinHeader_2.54mm:PinHeader_2x10_P2.54mm_Vertical` @ **`(18.00, 60.00)`**, **`B.Cu`**, **`rot = -90°`** | P1=`(18.00,74.00)`, P2=`(18.00,76.54)`, P19=`(40.86,74.00)`, P20=`(40.86,76.54)` |
| **`J_B2B_B`** | `Connector_PinSocket_2.54mm:PinSocket_2x10_P2.54mm_Vertical` @ **`(55.14, 74.00)`**, **`rot = 90°`** | `Connector_PinHeader_2.54mm:PinHeader_2x10_P2.54mm_Vertical` @ **`(55.14, 60.00)`**, **`B.Cu`**, **`rot = -90°`** | P1=`(55.14,74.00)`, P2=`(55.14,76.54)`, P19=`(78.00,74.00)`, P20=`(78.00,76.54)` |

*(In KiCad 10 `pcbnew` Python for Board 2: call `fp.SetPosition(VECTOR2I(FromMM(x2), FromMM(y2)))`, then `fp.Flip(fp.GetPosition(), False)`, then `fp.SetOrientationDegrees(-90)` — verified 100% exact!)*

#### `J_B2B_A` Pin-by-Pin Mapping (`Connector_Generic:Conn_02x10_Odd_Even`) — Power, Relays & Telemetry
| Pin | Net Name | Dir | Function / Notes | Pin | Net Name | Dir | Function / Notes |
| :---: | :--- | :---: | :--- | :---: | :--- | :---: | :--- |
| **1** | `5V_SYS` | B1→B2 | 5.07 V Buck Rail (1/3) | **2** | `5V_SYS` | B1→B2 | 5.07 V Buck Rail (2/3) |
| **3** | `5V_SYS` | B1→B2 | 5.07 V Buck Rail (3/3) | **4** | `GND` | Shared | Power Ground |
| **5** | `GND` | Shared | Power Ground | **6** | `GND` | Shared | Power Ground |
| **7** | `3V3` | B2→B1 | 3.30 V Logic Rail (1/2) | **8** | `3V3` | B2→B1 | 3.30 V Logic Rail (2/2) |
| **9** | `GND` | Shared | Analog Return Ground | **10** | `VBAT_ADC` | B1→B2 | 2S Battery Sense (`100k/47k`, 0–2.69 V → `GPIO1`) |
| **11** | `RELAY1_CTRL` | B2→B1 | Relay K1 Opto (`GPIO14`, active-HIGH) | **12** | `GND` | Shared | Return Ground |
| **13** | `RELAY2_CTRL` | B2→B1 | Relay K2 Opto (`GPIO21`, active-HIGH) | **14** | `RELAY3_CTRL` | B2→B1 | Relay K3 Opto (`GPIO47`, active-HIGH) |
| **15** | `RELAY4_CTRL` | B2→B1 | Relay K4 Opto (`GPIO48`, active-HIGH) | **16** | `GND` | Shared | Return Ground |
| **17** | `NC` | — | Reserved (`No Connect` `X` on both!) | **18** | `NC` | — | Reserved (`No Connect` `X` on both!) |
| **19** | `GND` | Shared | Shield Ground | **20** | `GND` | Shared | Shield Ground |

#### `J_B2B_B` Pin-by-Pin Mapping (`Connector_Generic:Conn_02x10_Odd_Even`) — Stepper & BTS7960 Motion Bus
| Pin | Net Name | Dir | Function / Notes | Pin | Net Name | Dir | Function / Notes |
| :---: | :--- | :---: | :--- | :---: | :--- | :---: | :--- |
| **1** | `GND` | Shared | Shield Ground | **2** | `GND` | Shared | Shield Ground |
| **3** | `STEP1_STEP` | B2→B1 | StepStick 1 `STEP` (`GPIO38`) | **4** | `STEP1_DIR` | B2→B1 | StepStick 1 `DIR` (`GPIO39`) |
| **5** | `GND` | Shared | Clock Shield Ground | **6** | `STEP_EN` | B2→B1 | Shared StepStick `~EN` (`GPIO42`, `10k` PU on B1) |
| **7** | `STEP2_STEP` | B2→B1 | StepStick 2 `STEP` (`GPIO40`) | **8** | `STEP2_DIR` | B2→B1 | StepStick 2 `DIR` (`GPIO41`) |
| **9** | `GND` | Shared | Bus Isolation Ground | **10** | `GND` | Shared | Bus Isolation Ground |
| **11** | `BTS1_RPWM` | B2→B1 | BTS7960 #1 `RPWM` (`GPIO15`, `100Ω` ser) | **12** | `BTS1_LPWM` | B2→B1 | BTS7960 #1 `LPWM` (`GPIO16`, `100Ω` ser) |
| **13** | `GND` | Shared | PWM Shield Ground | **14** | `BTS_EN` | B2→B1 | Shared BTS `R_EN/L_EN` (`GPIO13`, `100Ω`+`10k` PD) |
| **15** | `BTS2_RPWM` | B2→B1 | BTS7960 #2 `RPWM` (`GPIO17`, `100Ω` ser) | **16** | `BTS2_LPWM` | B2→B1 | BTS7960 #2 `LPWM` (`GPIO18`, `100Ω` ser) |
| **17** | `NC` | — | Reserved (`No Connect` `X` on both!) | **18** | `NC` | — | Reserved (`No Connect` `X` on both!) |
| **19** | `GND` | Shared | Shield Ground | **20** | `GND` | Shared | Shield Ground |

---

## 3. ESP32-S3-WROOM-1-N16R8 Complete Pinout Matrix (41/41 Pins Verified)

Module: **`ESP32-S3-WROOM-1-N16R8`** (`16 MB` Quad Flash, `8 MB` **Octal PSRAM**)  
KiCad 10 Symbol & Footprint: **`RF_Module:ESP32-S3-WROOM-1`**

### Critical N16R8 Datasheet Compliance Checklist
- [x] **`GPIO35` (Pin 28), `GPIO36` (Pin 29), `GPIO37` (Pin 30):** **100% UNCONNECTED** (`No Connect` `X` flags!) — reserved internally for 8 MB Octal PSRAM.
- [x] **Strapping Pins (`GPIO0`, `GPIO3`, `GPIO45`, `GPIO46`):**
  - `GPIO0` (Pin 27): Dedicated exclusively to `SW_BOOT` (`10 kΩ` pull-up + `100 nF` debounce + tactile switch to `GND`). Never drives relays or motors.
  - `GPIO3` (Pin 15), `GPIO45` (Pin 26), `GPIO46` (Pin 16): Left **100% UNCONNECTED** (`No Connect` `X` flags) so internal default pulls cleanly enforce 3.3 V `VDD_SPI` and normal SPI/Download boot.
- [x] **Wi-Fi-Safe ADC1 Assignment:** `VBAT_ADC` (`GPIO1` = `ADC1_CH0`) and expansion analog pins (`GPIO2` = `ADC1_CH1`, `GPIO10` = `ADC1_CH9`) all reside on **ADC1** (never ADC2, which conflicts with Wi-Fi!).
- [x] **Boot-Safe Actuator Defaults:** All 4 relays (`PC817C` active-HIGH), both steppers (`~ENABLE` has `10 kΩ` pull-up to `3V3`), and both BTS7960s (`R_EN`/`L_EN` have `10 kΩ` pull-downs to `GND`) remain **100% OFF/DISABLED** during reset, boot, and USB flashing!

| Pin | ESP32-S3 Name | Assigned Net | Target Board / Peripheral | Strapping / Special Notes |
| :---: | :--- | :--- | :--- | :--- |
| **1** | `GND` | `GND` | Power Ground | Tie directly to `In1.Cu` GND plane |
| **2** | `3V3` | `3V3` | Local 3.30 V Buck | `10 µF + 100 nF` ceramic right at pin |
| **3** | `EN` | `ESP_EN` | Reset RC + `SW_RST` | `10 kΩ` PU + `1 µF` to GND + `100 Ω` → `SW_RST` (`t_boot = 14.37 ms`) |
| **4** | `IO4` | `BTN_UP` | Board 2 `SW_UP` | Active-LOW (`10 kΩ` PU + `1 kΩ` + `100 nF` RC debounce) |
| **5** | `IO5` | `BTN_DOWN` | Board 2 `SW_DOWN` | Active-LOW (`10 kΩ` PU + `1 kΩ` + `100 nF` RC debounce) |
| **6** | `IO6` | `BTN_OK` | Board 2 `SW_OK` | Active-LOW (`10 kΩ` PU + `1 kΩ` + `100 nF` RC debounce) |
| **7** | `IO7` | `BTN_BACK` | Board 2 `SW_BACK` | Active-LOW (`10 kΩ` PU + `1 kΩ` + `100 nF` RC debounce) |
| **8** | `IO15` | `BTS1_RPWM` | `J_B2B_B.11` → `BTS1` | Forward PWM, `100 Ω` series on B1 |
| **9** | `IO16` | `BTS1_LPWM` | `J_B2B_B.12` → `BTS1` | Reverse PWM, `100 Ω` series on B1 |
| **10** | `IO17` | `BTS2_RPWM` | `J_B2B_B.15` → `BTS2` | Forward PWM, `100 Ω` series on B1 |
| **11** | `IO18` | `BTS2_LPWM` | `J_B2B_B.16` → `BTS2` | Reverse PWM, `100 Ω` series on B1 |
| **12** | `IO8` | `OLED_SDA` | `J_OLED.4` + `J_EXP.9` | I2C Data (`4.7 kΩ` PU to `3V3`) |
| **13** | `IO19 / USB_D-` | `USB_D-` | `J_USB` via `USBLC6-2SC6` | `90 Ω` diff pair (`W=0.28 mm, S=0.18 mm`) |
| **14** | `IO20 / USB_D+` | `USB_D+` | `J_USB` via `USBLC6-2SC6` | `90 Ω` diff pair (`W=0.28 mm, S=0.18 mm`) |
| **15** | `IO3` | **`NC`** | — | **Strapping (JTAG)** — Explicit `No Connect` `X` |
| **16** | `IO46` | **`NC`** | — | **Strapping (ROM/Boot)** — Explicit `No Connect` `X` |
| **17** | `IO9` | `OLED_SCL` | `J_OLED.3` + `J_EXP.10` | I2C Clock (`4.7 kΩ` PU to `3V3`) |
| **18** | `IO10` | `EXP_IO10` | `J_EXP.4` (Spare GPIO #2) | **Unused Spare** — `ADC1_CH9` / `FSPI_CS0` |
| **19** | `IO11` | `EXP_IO11` | `J_EXP.5` (Spare GPIO #3) | **Unused Spare** — `FSPI_MOSI` / PWM |
| **20** | `IO12` | `EXP_IO12` | `J_EXP.6` (Spare GPIO #4) | **Unused Spare** — `FSPI_CLK` / PWM |
| **21** | `IO13` | `BTS_EN` | `J_B2B_B.14` → `BTS1/2` | Shared `R_EN/L_EN` (`100 Ω` ser + `10 kΩ` PD on B1) |
| **22** | `IO14` | `RELAY1_CTRL` | `J_B2B_A.11` → `K1` | Active-HIGH → `330 Ω` → `PC817C` |
| **23** | `IO21` | `RELAY2_CTRL` | `J_B2B_A.13` → `K2` | Active-HIGH → `330 Ω` → `PC817C` |
| **24** | `IO47` | `RELAY3_CTRL` | `J_B2B_A.14` → `K3` | Active-HIGH → `330 Ω` → `PC817C` |
| **25** | `IO48` | `RELAY4_CTRL` | `J_B2B_A.15` → `K4` | Active-HIGH → `330 Ω` → `PC817C` |
| **26** | `IO45` | **`NC`** | — | **Strapping (`VDD_SPI`)** — Explicit `No Connect` `X` |
| **27** | `IO0` | `BOOT_BTN` | Board 2 `SW_BOOT` | **Strapping (Boot Mode)** — `10 kΩ` PU + `100 nF` + `SW_BOOT` |
| **28** | `IO35` | **`NC`** | — | **FORBIDDEN (Octal PSRAM)** — Explicit `No Connect` `X` |
| **29** | `IO36` | **`NC`** | — | **FORBIDDEN (Octal PSRAM)** — Explicit `No Connect` `X` |
| **30** | `IO37` | **`NC`** | — | **FORBIDDEN (Octal PSRAM)** — Explicit `No Connect` `X` |
| **31** | `IO38` | `STEP1_STEP` | `J_B2B_B.3` → `DRV1` | Stepper 1 `STEP` |
| **32** | `IO39` | `STEP1_DIR` | `J_B2B_B.4` → `DRV1` | Stepper 1 `DIR` |
| **33** | `IO40` | `STEP2_STEP` | `J_B2B_B.7` → `DRV2` | Stepper 2 `STEP` |
| **34** | `IO41` | `STEP2_DIR` | `J_B2B_B.8` → `DRV2` | Stepper 2 `DIR` |
| **35** | `IO42` | `STEP_EN` | `J_B2B_B.6` → `DRV1/2` | Active-LOW shared `~ENABLE` (`10 kΩ` PU to `3V3` on B1) |
| **36** | `IO44 / RXD0` | `EXP_RXD0` | `J_EXP.8` (Spare GPIO #6) | **Unused Spare** — `UART0_RXD` / GPIO |
| **37** | `IO43 / TXD0` | `EXP_TXD0` | `J_EXP.7` (Spare GPIO #5) | **Unused Spare** — `UART0_TXD` / GPIO |
| **38** | `IO2` | `EXP_IO2` | `J_EXP.3` (Spare GPIO #1) | **Unused Spare** — `ADC1_CH1` / `FSPI_MISO` (via GPIO Matrix) |
| **39** | `IO1` | `VBAT_ADC` | `J_B2B_A.10` ← B1 | `ADC1_CH0` (2S pack telemetry, `0–2.69 V`) |
| **40** | `GND` | `GND` | Power Ground | Tie directly to `In1.Cu` GND plane |
| **41** | `GND` (EPAD) | `GND` | 9-pad Thermal Array | Stitch to `In1.Cu` GND with built-in thermal vias |

### Board 2 Peripheral Header Pinouts
- **`J_OLED` (`PinSocket_1x04_P2.54mm_Vertical`, matches standard 0.96"/1.3" SSD1306/SH1106 I2C OLED modules):**  
  `1: GND` | `2: 3V3` | `3: OLED_SCL (IO9)` | `4: OLED_SDA (IO8)` *(with `4.7 kΩ` pull-ups `R_SDA`, `R_SCL` to `3V3`)*
- **`J_EXP` (`PinHeader_2x06_P2.54mm_Vertical`, Spare Open GPIO + Expansion Bus — 6 Unused GPIOs + Shared I2C + Power):**  
  `1: 3V3` | `2: 5V_SYS` | `3: EXP_IO2 (ADC1)` | `4: EXP_IO10 (ADC1/CS)` | `5: EXP_IO11 (MOSI)` | `6: EXP_IO12 (SCK)` | `7: EXP_TXD0 (IO43)` | `8: EXP_RXD0 (IO44)` | `9: OLED_SDA (IO8)` | `10: OLED_SCL (IO9)` | `11: GND` | `12: GND`

---

## 4. Power Architecture, BMS, Charger & Actuator Subsystem Specifications

### 4.1 Complete Power Tree

```
[External 9–15V DC (12V/3A)] ──► F_DC (3A PTC) ──► D_DC_REV (SS34) ──► V_DC_PROT (~11.6V)
                                                                             │
                     ┌───────────────────────────────────────────────────────┴─────────────────────┐
                     ▼                                                                             ▼
             [U_CHG: TP5100]                                                                D_PWR_DC (SS34)
        (2S 8.4V / 1.0A Buck Chg)                                                                  │
         CS=VREG, Rs=0.1Ω, L=10µH                                                                  ├──► V_PWR_BUS (6.0–14.6V)
                     │                                                                             │         │
                     ▼                                                                             │         ▼
  [J_BATT: B+/BM/B-] ◄──► [2S BMS: HY2120-CB + FS8205A] ──► V_BATT_PROT (6.0–8.4V) ──► Q_PWR_BAT ──┘   [U_BUCK5: TPS563201]
   (2S 18650 Pack)         (B- isolated from GND via FS8205A!)                         (AO3401A)        5.07V / 3A (L=4.7µH)
                                                                                     Gate=V_DC_PROT          │
                                                                                                             ▼
                                                                                                       5V_SYS (Board 1)
                                                                                           ┌─────────────────┼──────────────────┐
                                                                                           ▼                 ▼                  ▼
                                                                                   4× Relay Coils     2× BTS7960 VCC    J_B2B_A (Pins 1–3)
                                                                                   (288 mA peak)        (5V logic)              │
                                                                                                                                ▼ (Board 2)
[USB-C VBUS 5.0V] ──► USBLC6-2SC6 ──► F_USB (500mA PTC) ──► Q_OR_USB (AO3401A, Gate=5V_SYS) ──┐                          D_SYS (SS34)
                                                                                              ├──► V_LOGIC_IN (4.74–4.93V) ◄────┘
                                                                                              ▼
                                                                                      [U_REG33: TPS563201]
                                                                                      3.30V / 2A (L=2.2µH)
                                                                                              │
                                                                                              ▼
                                                                                       3V3 (Board 2 + J_B2B_A)
                                                                               (ESP32-S3 + OLED + Buttons + DRV1/2 Logic)

[J_VMOT: 12–24V DC] ──► F_MOT (5A Fuse) ──► D_MOT_REV (SS54 5A/40V) ──► V_MOT ──► DRV1 & DRV2 VMOT (+ 2× 100µF/35V caps)
```

### 4.2 Power Budget & Battery Runtime (Analytical Verification)
| Operating Condition | `3V3` Load | `5V_SYS` Total Load | `I_batt` @ 7.4 V | `I_batt` @ 6.0 V | Component Margin |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Typical (Wi-Fi + OLED + 2 Relays ON)** | `160 mA` (`0.53 W`) | `0.28 A` (`1.41 W`) | `0.21 A` | `0.26 A` | **12.3 hrs** on 2S 2600 mAh |
| **Peak Burst (Wi-Fi 500 mA TX + 4 Relays ON)** | `550 mA` (`1.82 W`) | `0.73 A` (`3.73 W`) | `0.56 A` | `0.69 A` | `4.1×` below 3 A buck & `8.7×` below 6 A FS8205A |

### 4.3 Datasheet-Verified Pinouts for Custom Embedded Symbols (Board 1)

#### A. `TP5100` — 2A 1S/2S Switch-Mode Li-Ion Charger (`QFN-16 4×4 mm`, Pitch `0.65 mm`)
- **KiCad Footprint:** `Package_DFN_QFN:QFN-16-1EP_4x4mm_P0.65mm_EP2.7x2.7mm_ThermalVias` (Pins `1–16` + Pin `17 = EPAD`).
- **2S 8.4 V / 1.0 A Configuration:** Tie **`CS` (Pin 13) directly to `VREG` (Pin 10)**; `R_S = 0.10 Ω 1 W (2512)` between `VS` (Pin 8) and `BAT+` (Pin 9) (`I_CHG = 0.10 V / 0.10 Ω = 1.00 A`); `L_CHG = 10 µH / 3.4 A` (`SWPA6045S100MT`) from `LX` (Pins 2, 3) to `VS` (Pin 8); `D_CHG = SS34` Schottky catch diode (Anode=`GND`, Cathode=`LX`) for clean non-synchronous buck freewheeling; `C_VREG = 100 nF` to `GND`; `TS` (Pin 11) tied to `GND` (disables NTC when no external thermistor is attached); `RTRICK` (Pin 12) tied to `GND` (`10% = 100 mA` safe pre-charge); `PWR_ON#` (Pin 6) left `No Connect` `X`; `CHRG#` (Pin 15) → Red LED + `1 kΩ` to `V_DC_PROT`; `STDBY#` (Pin 14) → Green LED + `1 kΩ` to `V_DC_PROT`; `C_IN = 10 µF/25V + 100 nF` at `VIN`; `C_BAT = 10 µF/25V + 100 nF` at `BAT+`.

| Pin | Name | Connection | Pin | Name | Connection |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **1** | `VIN` | `V_DC_PROT` (9–15 V) | **9** | `BAT+` | `V_BATT_PROT` (`B+`) + `10 µF/100 nF` |
| **2** | `LX` | `L_CHG` (`10 µH`) + `D_CHG` K | **10** | `VREG` | Tied to Pin 13 (`CS`) + `100 nF` to `GND` |
| **3** | `LX` | Parallel with Pin 2 | **11** | `TS` | `GND` (NTC disabled) |
| **4** | `VIN` | `V_DC_PROT` | **12** | `RTRICK` | `GND` (10% trickle charge) |
| **5** | `VIN` | `V_DC_PROT` | **13** | `CS` | Tied to Pin 10 (`VREG`) → **2S 8.4 V Mode!** |
| **6** | `~PWR_ON` | `No Connect` `X` | **14** | `~STDBY` | Green LED (`D_CHG_FULL`) + `1 kΩ` to `V_DC_PROT` |
| **7** | `GND` | `GND` | **15** | `~CHRG` | Red LED (`D_CHG_ACT`) + `1 kΩ` to `V_DC_PROT` |
| **8** | `VS` | `L_CHG` out + `R_S` (`0.1 Ω`) to `BAT+` | **16** | `VIN` | `V_DC_PROT` |
| **17** | `EPAD` | `GND` (thermal vias) | — | — | — |

#### B. `HY2120-CB` — 2-Cell Li-Ion Battery Protection IC (`SOT-23-6`, HYCON Technology)
- **KiCad Footprint:** `Package_TO_SOT_SMD:SOT-23-6`
- **Trip Thresholds (`HY2120-CB`):** Overcharge `4.28 V ±25 mV/cell`, Over-discharge `2.90 V ±50 mV/cell`, Discharge Overcurrent `0.15 V` across `FS8205A` (`~3.0 A` trip).
- **CRITICAL GROUNDING RULE:** Raw cell negative **`B-`** (`J_BATT.3`) is **NOT** system `GND`! `B-` connects **ONLY** to `HY2120.6 (VSS)`, `C_BMS_VDD/C_BMS_VC` grounds, and `FS8205A` `S1` (Pins 2, 3). System **`GND` (`PACK-`)** connects to `FS8205A` `S2` (Pins 6, 7) and via `R_BMS_CS = 2.0 kΩ` to `HY2120.3 (CS)`.

| Pin | Name | Connection |
| :---: | :--- | :--- |
| **1** | `OD` | Over-Discharge gate control → `FS8205A` Pin 4 (`G1`) |
| **2** | `OC` | Over-Charge gate control → `FS8205A` Pin 5 (`G2`) |
| **3** | `CS` | Current sense → `R_BMS_CS` (`2.0 kΩ`) → System `GND` (`PACK-`) |
| **4** | `VC` | Midpoint sense → `R_BMS_VC` (`100 Ω`) → `BM` (`J_BATT.2`); `C_BMS_VC` (`100 nF`) to `B-` |
| **5** | `VDD` | Supply → `R_BMS_VDD` (`100 Ω`) → `B+` (`V_BATT_PROT`); `C_BMS_VDD` (`100 nF`) to `B-` |
| **6** | `VSS` | Raw battery negative **`B-`** (`J_BATT.3`) |

#### C. `FS8205A` — Dual N-Channel Common-Drain Power MOSFET (`TSSOP-8`, 20 V / 6 A / `25 mΩ`)
- **KiCad Footprint:** `Package_SO:TSSOP-8_4.4x3mm_P0.65mm`

| Pins | Name | Connection |
| :---: | :--- | :--- |
| **1, 8** | `D12` | Common internal drain — tie Pins 1 & 8 together on a small isolated copper island (NOT `GND`, NOT `B-`!) |
| **2, 3** | `S1` | Raw Battery Negative **`B-`** (`J_BATT.3`, `HY2120.6`) |
| **4** | `G1` | Discharge FET Gate ← `HY2120` Pin 1 (`OD`) |
| **5** | `G2` | Charge FET Gate ← `HY2120` Pin 2 (`OC`) |
| **6, 7** | `S2` | Protected Pack Negative = **System `GND`** |

#### D. `TPS563201` — 4.5–17 V Input, 3 A Synchronous Buck (`Regulator_Switching:TPS563201`, `SOT-23-6`)
- **Official KiCad 10 Pinout Verified:** `1: GND`, `2: SW`, `3: VIN`, `4: VFB` (`0.768 V` ref), `5: EN` (`100 kΩ` PU to `VIN`), `6: VBST` (`100 nF` to `SW`).
- **Board 1 (`U_BUCK5`, `5.07 V / 3 A`):** `R_FB1 = 56.0 kΩ` (1%), `R_FB2 = 10.0 kΩ` (1%) → `V_OUT = 5.069 V`; `L_BK5 = 4.7 µH` (`SWPA6045S4R7MT`, `4.9 A` `I_sat`); `C_IN = 2× 10 µF/25V + 100 nF`; `C_OUT = 2× 22 µF/16V X5R + 100 nF + 220 µF/16V Elec (CP_Elec_6.3x7.7)`.
- **Board 2 (`U_REG33`, `3.30 V / 2 A`):** `R_FB1 = 33.0 kΩ` (1%), `R_FB2 = 10.0 kΩ` (1%) → `V_OUT = 3.302 V`; `L_BK33 = 2.2 µH` (`SWPA5040S2R2NT`, `4.9 A` `I_sat`); `C_IN = 2× 22 µF/16V + 100 nF` (shared `V_LOGIC_IN` bulk); `C_OUT = 2× 22 µF/10V X5R + 100 nF` (+ `10 µF + 100 nF` at ESP32-S3 Pin 2).
- **CRITICAL `AO3401A` (`1:G, 2:S, 3:D`) Anti-Backfeed Orientation (Matches Sim 1 — DO NOT Swap D/S!):**
  - Board 1 `Q_PWR_BAT`: **`Pin 3 (D) = V_BATT_PROT`**, **`Pin 2 (S) = V_PWR_BUS`**, **`Pin 1 (G) = V_DC_PROT`** (`+ 100 kΩ` pull-down `R_PWR_G` to `GND`). Body diode points `D → S` (`V_BATT_PROT → V_PWR_BUS`), strictly blocking `12 V DC` back-feed into the 2S battery when `Q_PWR_BAT` is OFF!
  - Board 2 `Q_OR_USB`: **`Pin 3 (D) = USB_VBUS_F`** (post-`F_USB`), **`Pin 2 (S) = V_LOGIC_IN`**, **`Pin 1 (G) = 5V_SYS`** (`+ 100 kΩ` pull-down `R_OR_PD` to `GND`). Body diode points `D → S` (`USB_VBUS_F → V_LOGIC_IN`), strictly blocking `5V_SYS` back-feed into the host PC's USB-C VBUS when `Q_OR_USB` is OFF!

#### E. Actuator Subsystems on Board 1
1. **4× Optocoupled Relays (`K1–K4`, `SANYOU SRD-05VDC-SL-C`):**
   - `RELAYn_CTRL` (`3.3 V`) → `330 Ω` → `PC817C` LED (`1:A, 2:K→GND`, `I_F = 5.83 mA`).
   - `PC817C` Phototransistor (`4:C→5V_SYS`, `3:E`) → `1.0 kΩ` → `SS8050` Base (`1:B`, `10 kΩ` pull-down to `GND`; `2:E→GND`; `3:C→COIL2`).
   - Relay `COIL1` (Pin 2) → `5V_SYS`; `COIL2` (Pin 5) → `SS8050` Collector; `SS14` flyback (`1:K→5V_SYS`, `2:A→COIL2`); Green status LED + `1.0 kΩ` across coil (`5V_SYS` → `1 kΩ` → LED → `COIL2`, lights ONLY when energized!).
   - Relay contacts (`1:COM, 3:NO, 4:NC`) → 3-pin `5.08 mm` Phoenix terminal `J_RLYn` (`1:NO, 2:COM, 3:NC`, `2.50 mm` traces!).
2. **2× StepStick Sockets (`DRV1`, `DRV2` — `Driver_Motor:Pololu_Breakout_A4988` / `Module:Pololu_Breakout-16_15.2x20.3mm`):**
   - Pin 1 & 7 (`GND`) → `GND`; Pin 8 (`VMOT`) → `V_MOT` with dedicated `100 µF / 35 V` radial electrolytic cap (`CP_Radial_D8.0mm_P3.50mm`) + `100 nF/50V` right at Pins 7–8!
   - Pin 2 (`VDD / ~FLT`): Connected to `3V3` via **`10 kΩ` pull-up + 2-pin shunt jumper `JP_DRV1_VDD` / `JP_DRV2_VDD`** (jumper CLOSED = `A4988`/`TMC2209` `VDD = 3V3`; jumper OPEN = `DRV8825` `~FLT` safely pulled up without shorting `3V3`!).
   - Pins 3–6 (`1B, 1A, 2A, 2B`) → 4-pin `2.54 mm` motor output headers `J_MOT1` / `J_MOT2` (`1.0 mm` traces!).
   - Pin 9 (`~ENABLE`) → `STEP_EN` with `10 kΩ` pull-up to `3V3` (disabled at boot!).
   - Pins 10–12 (`MS1, MS2, MS3`) → `2×3` `2.54 mm` jumper header `JP_DRV1_MS` / `JP_DRV2_MS` (odd pins = `MS1/2/3`, even pins = `3V3`).
   - Pins 13 & 14 (`~RESET`, `~SLEEP`): Tied together and pulled up to `3V3` via `10 kΩ` (active by default, compatible with A4988, DRV8825, TMC2209!).
   - Pins 15 & 16 (`STEP`, `DIR`) → `STEPn_STEP`, `STEPn_DIR`.
3. **2× BTS7960 (IBT-2) Headers (`J_BTS1`, `J_BTS2` — `Conn_02x04_Odd_Even` / `PinHeader_2x04_P2.54mm_Vertical`):**
   - Exact premade IBT-2 pinout: `1:RPWM`, `2:LPWM`, `3:R_EN`, `4:L_EN`, `5:R_IS (NC)`, `6:L_IS (NC)`, `7:VCC (5V_SYS)`, `8:GND`.
   - Each PWM/EN input (`1–4`) has an individual **`100 Ω` series protection resistor** (`0805`).
   - Pins `3 (R_EN)` and `4 (L_EN)` each have a **`10 kΩ` pull-down resistor to `GND`** so high-current DC motors remain **100% OFF** during ESP32-S3 boot/flashing!
   - Pins `5 (R_IS)` and `6 (L_IS)` carry explicit `No Connect` `X` flags (zero ERC errors).

---

## 5. 220 V AC Mains Safety & Milled Slot Geometry (Board 1)

| Safety Requirement | Design Specification | Verification Check |
| :--- | :--- | :--- |
| **AC High-Voltage Zone Boundary** | `X1 ∈ [98.00, 136.00] mm`, `Y1 ∈ [0.00, 96.00] mm` | **ZERO LV copper** (no GND pour, no PWR pour, no LV tracks/vias) on **ALL 4 layers** for `X1 ≥ 98.00 mm` (except isolated `COIL1/COIL2` drive pads/traces strictly west of the vertical slots!) |
| **AC-to-LV Clearance** | `≥ 3.50 mm` (IPC-2221B / IEC 62368-1 for 250 VAC RMS) | `COM` left pad edge (`X1 = 103.00 mm`) to LV plane (`X1 = 98.00 mm`) = **`5.00 mm`**; internal `COM`-to-`COIL` clearance = **`3.51 / 3.61 mm`**; `COIL`-to-`NO/NC` = **`9.45 mm`** |
| **AC Contact Trace Width** | `2.50–3.00 mm` (`1 oz` outer copper `F.Cu` / `B.Cu`, doubled on both layers where convenient) | Supports `10 A` continuous (`ΔT < 25 °C` with F.Cu+B.Cu parallel `2.5 mm` traces!) |
| **Milled Isolation Slots** | **`1.50 mm` wide** stadium slots on `Edge.Cuts` (JLCPCB min slot `0.80 mm`), `≥ 0.85 mm` copper-to-edge clearance (`>> 0.50 mm` min!) | 4 slots per relay × 4 relays = **16 slots total** |

### Exact Relay, Terminal & Milled Slot Coordinates (`K1–K4`, `n = 1..4`)
Relay center Y positions: **`ry = [19.50, 38.50, 57.50, 76.50] mm`** (`19.00 mm` channel pitch; `2.70 mm` clearance between adjacent terminals; `> 5.5 mm` clearance to NPTH holes `H2/H4`):
- **Relay `Kn`:** `Relay_THT:Relay_SPDT_SANYOU_SRD_Series_Form_C` at **`(104.50, ry)`**, **`rot = 0°`**
  - `COM (1)` = `(104.50, ry)` | `COIL1 (2)` = `(106.45, ry + 6.05)` | `COIL2 (5)` = `(106.45, ry - 5.95)` | `NO (3)` = `(118.65, ry + 6.05)` | `NC (4)` = `(118.70, ry - 6.00)`
- **Terminal `J_RLYn`:** `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-3-5.08_1x03_P5.08mm_Horizontal` at **`(130.50, ry + 5.08)`**, **`rot = +90°`** (wire entry facing outward `+X` at `X1 = 136.0 mm`!)
  - `Pin 1 (NO)` = `(130.50, ry + 5.08)` | `Pin 2 (COM)` = `(130.50, ry)` | `Pin 3 (NC)` = `(130.50, ry - 5.08)`
- **AC Contact Traces (`2.50 mm` wide):**
  - `COM`: straight horizontal trace at `Y = ry + 0.05` from `(104.50, ry)` to `(130.50, ry)` (exact `3.50 mm` clearance to both `COIL1` and `COIL2` pads!).
  - `NO`: `(118.65, ry + 6.05)` → `(130.50, ry + 5.08)`.
  - `NC`: `(118.70, ry - 6.00)` → `(130.50, ry - 5.08)`.
- **4× Milled `1.50 mm` Isolation Slots per Relay (`Edge.Cuts` closed rectangles/stadiums):**
  1. **Upper Horizontal Slot (COM ↔ COIL2):** `X ∈ [103.00, 109.00]`, `Y ∈ [ry - 3.85, ry - 2.35]` (`6.0 × 1.5 mm`)
  2. **Lower Horizontal Slot (COM ↔ COIL1):** `X ∈ [103.00, 109.00]`, `Y ∈ [ry + 2.40, ry + 3.90]` (`6.0 × 1.5 mm`)
  3. **Upper Vertical Slot (COIL2 ↔ NC):** `X ∈ [111.75, 113.25]`, `Y ∈ [ry - 7.50, ry - 2.60]` (`1.5 × 4.9 mm`)
  4. **Lower Vertical Slot (COIL1 ↔ NO):** `X ∈ [111.75, 113.25]`, `Y ∈ [ry + 2.65, ry + 7.55]` (`1.5 × 4.9 mm`)

---

## 6. Component Placement Floorplans (Conflict-Free Reference Coordinates)

### 6.1 Board 1 (`power-carrier`: `136.0 × 96.0 mm`) Recommended Floorplan
| Functional Block | Zone `(X1, Y1)` mm | Key Components & Orientations |
| :--- | :--- | :--- |
| **DC Input + 2S Batt Input** | `X=[10..48], Y=[0..14]` | `J_DC_IN` (`PJ-102AH`, rot=`180°` @ `16, 14.3` — clears top silkscreen edge), `J_BATT` (`1x03 5.08mm`, rot=`180°` @ `42, 5.5`), `F_DC`, `D_DC_REV` |
| **Motor Power + Stepper Outputs** | `X=[54..92], Y=[0..14]` | `J_MOT1` (`1x04`, `58, 6.0`), `J_MOT2` (`1x04`, `72, 6.0`), `J_VMOT` (`1x02 5.08mm`, rot=`180°` @ `89, 5.5`), `F_MOT`, `D_MOT_REV` |
| **2S BMS + TP5100 Charger** | `X=[8..44], Y=[18..42]` | `U_BMS` (`HY2120`), `Q_BMS` (`FS8205A`), `U_CHG` (`TP5100` QFN-16), `L_CHG` (`10µH`), `D_CHG` (`SS34`), `R_S` (`0.1Ω` 2512) |
| **UPS Power-Path + 5V/3A Buck** | `X=[8..44], Y=[44..66]` | `D_PWR_DC`, `Q_PWR_BAT` (`AO3401A`), `U_BUCK5` (`TPS563201`), `L_BK5` (`4.7µH`), `C_BK5_BULK` (`220µF`), `VBAT_ADC` divider |
| **2× StepStick Sockets** | `X=[48..84], Y=[20..58]` | `DRV1` (`Pololu_Breakout-16` @ `50, 26`, rot=`0°`) + `100µF/35V` + `JP_DRV1_MS`/`VDD`; `DRV2` (`68, 26`, rot=`0°`) + `100µF/35V` + `JP_DRV2_MS`/`VDD` |
| **4× Optocouplers & Relay Drivers** | `X=[86..96], Y=[16..80]` | 4 identical channels (`U_OP1..4` `SOP-4`, `Q_RLY1..4` `SS8050`, `D_FLY1..4` `SS14`, `D_RLY1..4` LEDs) aligned to `ry = 19.5, 38.5, 57.5, 76.5`! |
| **B2B Mezzanine Sockets** | `X=[16..80], Y=[72..78]` | **`J_B2B_A` @ `(18.00, 74.00)` rot=`90°`**; **`J_B2B_B` @ `(55.14, 74.00)` rot=`90°`** (EXACT!) |
| **2× BTS7960 (IBT-2) Headers + LEDs** | `X=[16..82], Y=[84..93]` | `J_BTS1` (`2x04`, rot=`90°` @ `22, 86.5`), `J_BTS2` (`2x04`, rot=`90°` @ `54, 86.5`) + `100Ω`/`10kΩ` + `CHRG`/`STDBY`/`5V_PWR` LEDs |
| **220 V AC High-Voltage Zone** | `X=[98..136], Y=[0..96]` | `K1–K4` @ `(104.50, ry)`, `J_RLY1–4` @ `(130.50, ry+5.08)` rot=`90°`, 16× milled `1.5 mm` slots |

### 6.2 Board 2 (`control-ui`: `96.0 × 68.0 mm`) Recommended Floorplan
| Functional Block | Zone `(x2, y2)` mm | Key Components & Orientations |
| :--- | :--- | :--- |
| **ESP32-S3-WROOM-1-N16R8 + Antenna** | `x2=[39..57], y2=[0..26.1]` | **`U_MCU` @ `(48.00, 13.20)`**, **`rot = 0°`** (clears top silkscreen edge cleanly!). **ALL-LAYER KEEPOUT** across `x2 ∈ [24.0, 72.0]`, `y2 ∈ [0.0, 6.50]` (matches official footprint keepout polygon with zero DRC errors!). |
| **Native USB-C + ESD + Dual-Power Mux** | `x2=[0..22], y2=[22..46]` | `J_USB` (`HRO TYPE-C-31-M-12`, rot=`-90°` @ `4.10, 34.00` facing LEFT, clears silkscreen edge!), `U_ESD` (`USBLC6-2SC6`), `F_USB`, `Q_OR_USB` (`AO3401A`), `D_SYS` (`SS34`) |
| **Local 3.30 V / 2 A Buck** | `x2=[6..22], y2=[46..56]` | `U_REG33` (`TPS563201`), `L_BK33` (`2.2µH` `SWPA5040S`), `2× 22µF` input + `2× 22µF` output caps |
| **`RST`/`BOOT` Micro-Buttons + Power LEDs** | `x2=[12..24], y2=[8..20]` | `SW_RST`, `SW_BOOT` (`SW_SPST_B3U-1000P`), `D_PWR33` (Green), `D_PWR_SYS` (Amber) |
| **I2C OLED Display Window + Header** | `x2=[16..50], y2=[27..57]` | `J_OLED` (`PinSocket_1x04_P2.54mm_Vertical`, rot=`90°` @ `29.2, 29.0`) + silkscreen window frame `35.4 × 33.5 mm` centered at `(33.0, 43.0)` for `0.96"` & `1.3"` OLEDs |
| **4× Ergonomic Navigation Buttons** | `x2=[54..88], y2=[30..57]` | `SW_UP (71, 34)`, `SW_DOWN (71, 52)`, `SW_BACK (60, 43)`, `SW_OK (82, 43)` (`SW_SPST_PTS645Sx43SMTR92`) + `10k/1k/100nF` RC debounce |
| **Spare Open GPIO Header (`2×6`)** | `x2=[76..90], y2=[12..28]` | `J_EXP` (`PinHeader_2x06_P2.54mm_Vertical` @ `82.0, 14.0`, rot=`0°`) with full silkscreen pin legend |
| **B2B Mezzanine Headers (`B.Cu`!)** | `x2=[16..80], y2=[58..64]` | **`J_B2B_A` @ `(18.00, 60.00)` `B.Cu` rot=`-90°`**; **`J_B2B_B` @ `(55.14, 60.00)` `B.Cu` rot=`-90°`** (EXACT!) |

---

## 7. JLCPCB 4-Layer Stackup (`JLC04161H-7628`) & DFM Rules (Both Boards)

| Layer | Copper Weight / Material | Thickness | Assignment (Board 1) | Assignment (Board 2) |
| :--- | :--- | :---: | :--- | :--- |
| **`F.Cu`** | `1 oz` Cu | `0.035 mm` | Components, Signal/Power, AC Contacts | Components, `90 Ω` USB Diff Pair, Signals |
| Prepreg 1 | `7628 × 1` (`ε_r = 4.4`) | `0.2104 mm` | Dielectric | Dielectric (`h = 0.2104 mm` for `90 Ω` USB) |
| **`In1.Cu`** | `0.5 oz` Cu | `0.0175 mm` | **Solid `GND` Plane** (`X1 < 98.0 mm` ONLY!) | **Solid `GND` Plane** (outside RF keepout!) |
| Core | FR-4 (`ε_r = 4.6`) | `1.065 mm` | Mechanical Core | Mechanical Core |
| **`In2.Cu`** | `0.5 oz` Cu | `0.0175 mm` | `5V_SYS`, `V_PWR_BUS`, `V_MOT` Power Pours (`X1 < 98.0 mm` ONLY!) | `3V3` & `5V_SYS` Power Pours (outside RF keepout!) |
| Prepreg 2 | `7628 × 1` (`ε_r = 4.4`) | `0.2104 mm` | Dielectric | Dielectric |
| **`B.Cu`** | `1 oz` Cu | `0.035 mm` | Secondary Signals, Parallel AC Contact Traces, GND Pour (`X1 < 98.0 mm`) | `J_B2B_A` / `J_B2B_B` Headers, Secondary Routing, GND Pour |

### Net Classes & JLCPCB DFM Constraints
- **Minimum Track / Space (Global):** `0.15 mm / 0.15 mm` (JLCPCB 4-layer capability `0.09 mm` — generous `1.67×` yield margin).
- **Standard Via:** `0.50 mm` pad / `0.30 mm` drill (JLCPCB free standard via; stitch `GND` planes every `8–12 mm`).
- **Copper-to-Edge Clearance:** `≥ 0.50 mm` (for board perimeter AND all 16 milled slots).
- **Silkscreen:** Min line width `0.15 mm`, min text height `0.80 mm`, zero silkscreen over pads or board edges.
- **Net Classes:**
  - `Default / Signals`: `0.20 mm` width, `0.20 mm` clearance.
  - `USB_DIFF_90`: **`0.28 mm` trace width, `0.18 mm` pair gap** → **`Z_diff = 90.6 Ω`** on `F.Cu` over `In1.Cu` (`JLC04161H-7628`), length-matched `< 0.5 mm`, zero vias if possible.
  - `Power_LV` (`3V3`, `5V_SYS`, `V_LOGIC_IN`, `V_PWR_BUS`, `V_BATT_PROT`): `0.80–1.50 mm` traces + `In2.Cu` pours.
  - `Motor_VMOT` (`V_MOT`, `1B/1A/2A/2B`): `1.50–2.00 mm` for `V_MOT`, `1.00 mm` for stepper coil outputs.
  - `AC_MAINS` (`RLY1..4_NO/COM/NC`): **`2.50–3.00 mm` width**, **`3.50 mm` netclass clearance to all LV nets**!

---

## 8. Ngspice 47 Circuit Verification Summary

All 4 circuits were simulated in **Ngspice 47** (`v2-pro/simulations/*.cir`, `*.log`, `*.png`) with zero errors and visually verified waveforms:

| Sim | Circuit Under Test | Key Measured Metrics (`.meas` from Ngspice 47 `.log`) | Verdict |
| :---: | :--- | :--- | :---: |
| **Sim 1** | **Dual-Power USB-C vs. `5V_SYS` OR-ing** (`sim1_dual_power_oring.cir`) | • Phase 1 (USB only): `V_LOGIC_IN = 4.931 V`, **`I_backfeed_to_B1 = 17.2 µA`** (`V_5V_SYS = 80.8 mV`)<br>• Phase 2 (Both ON): `5V_SYS` takes priority seamlessly, `I_USB = 38.3 µA`<br>• Phase 3 (2S Battery only): `V_LOGIC_IN = 4.776 V`, **`I_backfeed_to_USB = 10.0 nA`** (`V_USB = 0.15 mV`)<br>• Phase 4 (Hot Carrier Unplug): `V_LOGIC_IN_min = 4.492 V` (`>> 3.6 V` UVLO, zero brownout!) | **PASS** |
| **Sim 2** | **Cascaded `TPS563201` (`5.07V/3A` + `3.30V/2A`) Transient** (`sim2_tps563201_power_transient.cir`) | • 2S Depleted (`6.6 V`): `5V_SYS` = `5.069 V` (min `5.043 V`, ripple `15.4 mVpp`); **`3V3` = `3.302 V` (min `3.246 V`, max `3.362 V`)** under 4× relays ON + `500 mA` Wi-Fi burst!<br>• 2S Full (`8.4 V`): `5V_SYS` = `5.069 V` (min `5.042 V`, ripple `16.3 mVpp`); **`3V3` = `3.302 V` (min `3.244 V`, max `3.363 V`)**<br>• Margin: **`+244 mV`** above ESP32-S3 `3.00 V` min, **`237 mV`** below `3.60 V` max! | **PASS** |
| **Sim 3** | **Relay Driver (`PC817C + SS8050 + SS14`) Flyback** (`sim3_relay_driver_flyback.cir`) | • ON state: `I_F = 5.83 mA`, `I_B = 4.14 mA`, `I_coil = 70.7 mA`, **`V_CE(sat) = 0.113 V`** (deep saturation)<br>• Turn-off (`120 mH` coil): **`V_CE_peak = 5.33 V` with `SS14`** vs **`65.40 V` unprotected** (`12.2×` reduction, `4.7×` below `SS8050` `25 V` `V_CEO`!), 10% decay = `3.45 ms` | **PASS** |
| **Sim 4** | **ESP32-S3 `EN` Reset RC & Button Debounce** (`sim4_esp32_reset_and_debounce.cir`) | • `EN` (`10 kΩ + 1 µF`): crosses `V_IH (2.475 V)` at **`t = 14.37 ms`** (`267×` above `50 µs` Espressif min); `SW_RST` drops `EN` to `32.7 mV` & recovers `13.84 ms` after release<br>• Button (`10 kΩ PU + 1 kΩ + 100 nF`): raw 5 ms chatter swings `0↔3.30 V`, filtered GPIO stays **`≤ 1.38 V`** (`1.10 V` below `V_IH`), producing **one clean press @ `20.11 ms`** and **one clean release @ `59.54 ms`**! | **PASS** |

---

## 9. Authoritative Datasheet & Standards References

1. **Espressif Systems — `ESP32-S3-WROOM-1` / `ESP32-S3-WROOM-1U` Datasheet (v1.5+)** & *ESP32-S3 Hardware Design Guidelines*: N16R8 Octal PSRAM (`GPIO35/36/37` reserved), strapping pins (`GPIO0/3/45/46`), `EN` RC (`10 kΩ + 1 µF`), antenna clearance keep-out.
2. **Texas Instruments — `TPS563201` (SLVSD93)**: 4.5–17 V input, 3 A synchronous D-CAP2™ buck, SOT-23-6 (`1:GND, 2:SW, 3:VIN, 4:VFB=0.768V, 5:EN, 6:VBST`), `580 kHz`, `L = 2.2–4.7 µH`.
3. **Top Power ASIC (NanJing Top Power) — `TP5100` Datasheet**: 5–18 V, 2 A switch-mode 1S/2S Li-ion charger, QFN-16 `4×4 mm`, `CS=VREG` for 8.4 V 2S mode, `I_CHG = 0.1 V / R_S`, `400 kHz`.
4. **HYCON Technology — `HY2120` Series (`DS-HY2120`)**: 2-cell Li-ion/Li-Po protection IC, SOT-23-6 (`1:OD, 2:OC, 3:CS, 4:VC, 5:VDD, 6:VSS`), `HY2120-CB` (`4.28 V` OV / `2.90 V` UV).
5. **Fortune Semiconductor — `FS8205A` Datasheet**: Dual N-channel common-drain power MOSFET, TSSOP-8, `20 V`, `6 A`, `R_DS(on) ≤ 25 mΩ @ 4.5 V`.
6. **Alpha & Omega Semiconductor — `AO3401A` Datasheet**: `-30 V`, `-4.2 A` P-channel MOSFET, SOT-23 (`1:G, 2:S, 3:D`), `R_DS(on) ≤ 50 mΩ @ -4.5 V`.
7. **STMicroelectronics — `USBLC6-2SC6` Datasheet**: Ultra-low capacitance USB 2.0 ESD protection array, SOT-23-6.
8. **Sharp / Everlight — `PC817B/C` (`EL817C`) Datasheet**: 5 kVrms isolation phototransistor optocoupler, `CTR = 200–400%` (Rank C) / `130–260%` (Rank B), SOP-4 `2.54 mm` pitch.
9. **SANYOU — `SRD-05VDC-SL-C` Datasheet**: SPDT Form-C miniature power relay, `5 VDC` / `70 Ω` (`0.36 W`) coil, `10 A / 250 VAC` contacts.
10. **Allegro `A4988` / TI `DRV8825` / Trinamic `TMC2209` (Pololu StepStick)** & **Infineon `BTS7960B` (IBT-2 43 A Module)** pinout and application notes; **IPC-2221B** & **JLCPCB `JLC04161H-7628`** manufacturing specifications.
