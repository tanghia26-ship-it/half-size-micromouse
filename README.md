# Half-Size Micromouse Hardware Design (39 × 55 mm)

Custom bare-IC schematic design for a compact Half-Size Micromouse (no commercial breakout modules), designed in **Altium Designer**.

## Key Hardware Specifications

| Subsystem | Component | Interface / Notes |
| :--- | :--- | :--- |
| **MCU** | STM32F411CEU6 (UFQFPN-48) | 8 MHz HSE, SWD debug, 6 status LEDs + 1 power LED, 2 tactile buttons |
| **Power** | 1S LiPo (3.7–4.2V) + AP2112K-3.3TRG1 | Direct `VBAT` to motor driver; Ferrite Bead Pi-filter + multi-stage decoupling for 3.3V |
| **IMU** | LSM6DSV16XTR (LGA-14) | 4-Wire SPI1 (`PA4–PA7`) + `INT1` (`PB2`) |
| **Motor Driver** | DRV8836DSSR (WSON-12) | PH/EN mode (`PA8–PA12`), powered directly from `VBAT` |
| **Encoders** | 2× MT6701CT-AKD-R (SOP-8) | 90° vertical daughterboards, ABZ quadrature → `TIM3` (`PB4–PB5`) & `TIM4` (`PB6–PB7`) |
| **IR Wall Sensors** | 4× SFH4545 + 4× TEFT4300 | Dual `SI2302DS` N-MOSFET emitter control (`PB1`, `PA15`), 4× ADC channels (`PA0–PA3`) |

## Repository Structure

- `mainboard/` — Mainboard Altium project (`MCU`, `POWER`, `IMU`, `SENSOR`)
- `encoder-board/` — Magnetic encoder daughterboard (`MT6701CT-AKD-R`)
- `pdf/` — Exported Smart PDF schematics for quick browser viewing

## Quick Preview (PDF)

- [Mainboard Schematic (Rev 1.0)](./pdf/Mainboard_Schematic_v1.0.pdf)
- [Encoder Daughterboard Schematic (Rev 1.0)](./pdf/Encoder_Schematic_v1.0.pdf)

## Project Progress

- [x] Component selection & bare-IC architecture design (39 × 55 mm target)
- [x] Full Schematic capture & ERC/pinout verification
- [ ] 4-Layer PCB Layout & DRC
- [ ] Fabrication, assembly & hardware bring-up
