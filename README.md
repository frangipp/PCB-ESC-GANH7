# PCB-ESC-GANH7

Three-phase BLDC/PMSM motor controller (ESC) built on **EPC eGaN FETs** and an **STM32H743** MCU, designed for **sensorless FOC** at **50 V / 25 A**.

Designed with KiCad 10, 6-layer PCB.

## Key features

- **Power stage**: 3 half-bridges using 6× EPC2367 (100 V, 1.2 mΩ) driven by uP1966E half-bridge gate drivers, with RC snubbers on each switch node.
- **Current sensing**: per-phase 1 mΩ Kelvin shunts (HCSK1216) + INA241 bidirectional amplifiers, referenced to a 2.5 V 0.1 % shunt reference (LM4040). Mid-scale output = 1.25 V.
- **Bus voltage sensing**: resistor divider (50 V → 2.25 V) with RC low-pass filter.
- **MCU**: STM32H743VIH6 (Cortex-M7 @ 480 MHz, TFBGA-100), 25 MHz HSE crystal, 64 Mbit QSPI PSRAM (APS6404L).
- **Communication**: CAN FD (TCAN3414), UART, USB 2.0 Type-C.
- **Temperature sensing**: linear PTC thermistor (TFPT0603).
- **Power tree**:
  - V_IN → 5 V: LMR36015 synchronous buck (4.2–60 V, 2.1 MHz)
  - 5 V → 3.3 V: LDL212 LDO (adjustable version)
  - 3.3 V source selection (on-board / external) with a TPS2116 power mux
  - VDDA: LDLN025 low-noise LDO

## Connectors

| Ref | Function |
|---|---|
| J1 | V_IN power pad |
| J2 | GND power pad |
| J5, J6, J7 | Motor phases U, V, W |
| J3, J4 | CAN FD (CAN_H, CAN_L, V_CAN_FD, GND), JST GH 4-pin |
| J12 | UART + 5 V (JST GH 4-pin) |
| J8 | SWD programming (SWDIO, SWCLK, NRST, V_STLINK, GND) |
| J9 | USB 2.0 Type-C |
| J10, J11 | Test bench: high-side / low-side PWM signals + sync |
| JP1, JP2 | Jumpers: test-bench power selection (USB / ST-Link) |

## Schematic sheets

| File | Content |
|---|---|
| `PCB-ESC-GANH7.kicad_sch` | Top-level sheet |
| `power.kicad_sch` | Buck converter, LDOs, 3.3 V source selection |
| `phase.kicad_sch` | GaN half-bridge, gate driver, snubber (instantiated ×3) |
| `current_sense.kicad_sch` | Shunt + current-sense amplifier (instantiated ×3) |
| `stm32h7.kicad_sch` | MCU, clock, PSRAM, CAN, USB, SWD |
| `test_bench.kicad_sch` | Test-bench connectors, debug LEDs, USB config |

## Repository structure

```
├── PCB-ESC-GANH7.kicad_pro / .kicad_pcb / .kicad_sch   KiCad project
├── *.kicad_sch                                         Sub-sheets
├── libs/                                               Local symbols, footprints and 3D models
├── outjobs/                                            Manufacturing outputs (Gerbers, PDF)
└── outjobs.kicad_jobset                                KiCad jobset that generates the outputs
```

## Manufacturing

Gerbers and PDF exports are in `outjobs/`. They can be regenerated from KiCad with the `outjobs.kicad_jobset` jobset.

## Status

🚧 Work in progress: first revision, ready for ordering, not yet assembled or tested.

## License

[CC BY-NC 4.0](LICENSE.md): free to share and adapt for non-commercial use, with attribution.