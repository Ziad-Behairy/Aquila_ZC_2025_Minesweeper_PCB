# Control and power boards for a mine-detecting robot

**Two 2-layer boards designed in KiCad 8. The control board (124 footprints, 198 x 87 mm) was manufactured, assembled and tested; the power board stayed a design.**

They were designed for the Minesweeper ground robot of Aquila, the robotics team at Zewail City, Egypt.

![Control board during assembly, with an Arduino Mega plugged in](images/control-board-assembled.jpg)

| Control board as delivered | Power board layout |
|---|---|
| ![Bare control board](images/control-board-bare.jpg) | ![Power board layout](images/power-board-layout.png) |

Schematics: [control board](docs/control-schematic.pdf) · [power board](docs/power-schematic.pdf)

## My role and the team

**Both boards were designed by Ziad Behairy**, who was also Team Leader of the 2024 Aquila team. The boards were made for the team's robot.

**2024 team:** Ziad Behairy, Nourhan Mohamed, Mohamed Morshedy, Ibrahim Radwan, Mohamed Khaled, Mohamed A. Ibrahim, Hamza Mohamed, Omar Mohamed, Mariam Tawfik, Matthew Nader.

## How it works

```mermaid
flowchart LR
    B[Battery input] --> R[Control board regulators]
    R --> M[Arduino Mega on control board]
    M --> O[Power board optocouplers]
    O --> F[P-channel MOSFET switches]
    F --> G[Magnet outputs]
    F --> A[Alarm]
    F --> X[Spare outputs]
```

Simplified from the component lists and net labels in the schematics.

## Open it

Needs [KiCad 8](https://www.kicad.org/) or newer:

```bash
git clone https://github.com/Ziad-Behairy/Aquila_ZC_2025_Minesweeper_PCB.git
cd Aquila_ZC_2025_Minesweeper_PCB
kicad Control/Control_PCB/Control_PCB.kicad_pro
```

The power board is in `Power/Power_PCB/`. Manufacturing files are in `gerber/control/` and `gerber/power/`.

## Board facts

| | Control board | Power board |
|---|---:|---:|
| Board size | 198 x 87 mm | 89 x 73 mm |
| Copper layers | 2 | 2 |
| Footprints | 124 | 58 |
| Track segments | 1,213 | 324 |
| Vias | 50 | 9 |
| Main parts | Arduino Mega, 5 V, 9 V and 3.3 V regulators, CMOS logic | 10 IRF9540N MOSFETs, 10 EL817 optocouplers |
| Gerber files in repo | Yes | Yes |
| KiCad 8.0.6 design rule check | 6 errors, 1 unconnected item | 0 errors |

Counted from the KiCad files; board sizes come from the Gerber job files. The design check was run on 23 December 2026.

| Test | Result |
|---|---|
| Control board manufactured | Yes: photos above, factory mark `241230` |
| Control board powered on and tested | Yes, reported by Ziad Behairy. No photo or test log was kept |
| Power board manufactured | No, design only |
| Current and temperature under load | no evidence found |
| Mine detection accuracy | no evidence found |

## What failed, or is missing

- **The control board does not pass its own design check.** Three of the six errors are in the board outline. The others are one clearance, one drill size and one via size. One item is also reported as unconnected. Fix these before ordering it again.
- **The control board test was not recorded.** There is no log, measurement or photo of it running, so this page gives no performance numbers.
- No bill of materials is in the repo.
- The history is a single upload, so design steps survive only as KiCad backup files from 25 November to 21 December 2024.

## Dates

Original work: November-December 2024, uploaded 28 December 2024. README refreshed: 23 December 2026.
