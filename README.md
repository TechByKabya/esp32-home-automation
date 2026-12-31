# ESP32 / ESP32-S3 Home Automation & Motion Controller PCB Suite

An open-source KiCad 10 hardware suite for smart home automation and motion control, designed for JLCPCB fabrication/assembly and local component availability in Bangladesh.

## Repository Structure

| Path | Revision | Status | Description |
| --- | --- | --- | --- |
| `/` (root) | `v1.0-original` | Baseline archived | Original 2-channel ESP32-WROOM-32E dual-relay home automation PCB (kept untouched for historical reference and diffing). |
| `v1-fixed/` | `v1-fixed` | In development | Clean 2-layer JLCPCB-ready re-route of the v1 dual-channel ESP32 relay board with 0 ERC/DRC errors, 220V AC isolation slots & creepage clearances, ESP32 antenna keep-out, USB-C ESD protection, bulk decoupling, and updated reset/flyback components. |
| `v2-pro/` | `v2-pro` | In development | Modular 2-PCB ESP32-S3 home automation & motion controller platform (4-layer Power/BMS/Relay/Motion Carrier + Front-Panel Control & UI board). |

## Hardware Roadmap

### 1. v1 Original Baseline (`/` — tag `v1.0-original`)
- Dual-channel 5V relay control driven by an `ESP32-WROOM-32E` with onboard USB-to-UART (`CH340C`) and `AMS1117-3.3` regulation.
- Preserved unmodified in the repository root as the initial release baseline.

### 2. v1 Fixed (`v1-fixed/`)
- Full schematic and 2-layer PCB cleanup targeting **0 ERC errors**, **0 DRC errors**, and **0 unconnected nets** in KiCad 10.
- 220V AC mains safety: >= 3.5 mm clearance from low-voltage copper, wide contact traces (>= 2.5 mm), and 1.5 mm milled `Edge.Cuts` isolation slots between relay coils and contacts.
- Reliability upgrades: `USBLC6-2SC6` USB-C ESD protection, `1 uF` ESP32 `EN` reset capacitance, `220 uF` 5V bulk capacitor, upgraded flyback diodes, explicit antenna keep-out zone, and JLCPCB-ready Gerbers/BOM/CPL.

### 3. v2-Pro Modular Platform (`v2-pro/`)
- **Power, BMS, Relay & Motion Carrier (`v2-pro/power-carrier/`)**:
  - 4-layer JLCPCB (`JLC04161H-7628`) carrier board.
  - 4-channel opto-isolated 220V AC relays (`SRD-05VDC-SL-C` + `PC817B/C`) with full 4-layer AC keep-out and milled isolation slots.
  - 2× StepStick sockets (`A4988` / `DRV8825` / `TMC2209`) and 2× `BTS7960` (IBT-2) motor driver headers.
  - 2S Li-ion BMS protection (`HY2120` + `FS8205A`), `TP5100` 2S charger, and high-efficiency `TPS563201` buck regulation with USB/battery dual-power back-feed isolation.
- **Control & UI Front-Panel (`v2-pro/control-ui/`)**:
  - `ESP32-S3-WROOM-1-N16R8` with native USB-C programming, isolated dual-power OR-ing, I2C OLED display header, 4× hardware-debounced navigation buttons, and open GPIO expansion header.
- **Docs & Simulations (`v2-pro/docs/`, `v2-pro/simulations/`)**:
  - Architecture specification, board-to-board mating coordinates, JLCPCB/Bangladesh BOM, and Ngspice circuit verifications.

## Toolchain

- **ECAD**: KiCad 10
- **Simulation**: Ngspice
- **Manufacturing**: JLCPCB 2-layer & 4-layer (`JLC04161H-7628`) DFM compliant

## License

This project is open-source hardware released under the [MIT License](LICENSE).  
Copyright (c) 2026 Kabya Ghosh.
