# Control and power boards for a mine-detecting robot

**Two 2-layer boards designed in KiCad 8: a control board with 124 footprints and a power board with 58.**

They were designed for the Minesweeper ground robot of Aquila, the robotics team at Zewail City, Egypt.

<!-- IMAGE SLOT: 3D render of the control board (KiCad: View > 3D Viewer > Export). No board image is in the repo yet. -->
<!-- PHOTO SLOT: the assembled board, if one was built -->

## My role and the team

**Ziad Behairy** was Team Leader of the 2024 Aquila team and made the only commit in this repo. Who drew each board: **to confirm**.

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

Read from the component lists and net labels in the schematics. **To confirm** by the designer.

## Open it

Needs [KiCad 8](https://www.kicad.org/) or newer:

```bash
git clone https://github.com/Ziad-Behairy/Aquila_ZC_2025_Minesweeper_PCB.git
cd Aquila_ZC_2025_Minesweeper_PCB
kicad Control/Control_PCB/Control_PCB.kicad_pro
```

The power board is in `Power/Power_PCB/`. Manufacturing files for the control board are in `gerber/control/`.

## Board facts

| | Control board | Power board |
|---|---:|---:|
| Copper layers | 2 | 2 |
| Footprints | 124 | 58 |
| Track segments | 1,213 | 324 |
| Vias | 50 | 9 |
| Main parts | Arduino Mega, 5 V, 9 V and 3.3 V regulators, CMOS logic | 10 IRF9540N MOSFETs, 10 EL817 optocouplers |
| Gerber files in repo | Yes | No |

Counted from the `.kicad_pcb` and `.kicad_sch` files.

| Test | Result |
|---|---|
| Board manufactured and powered on | no evidence found |
| Current and temperature under load | no evidence found |
| Mine detection accuracy | no evidence found |

## What failed, or is missing

- No design rule check report, bill of materials or test record is in the repo.
- The power board has no manufacturing files.
- The history is a single upload, so design steps survive only as KiCad backup files from 25 November to 21 December 2024.

## Dates

Original work: November-December 2024, uploaded 28 December 2024. README refreshed: 23 December 2026.
