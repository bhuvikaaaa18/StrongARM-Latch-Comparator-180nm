# StrongARM Latch Comparator – 180nm CMOS

## Overview

Design and implementation of a StrongARM latch-based dynamic comparator using Cadence Virtuoso and the gpdk180 (180 nm) CMOS technology.

The project covers transistor-level circuit design, functional and performance analysis, physical layout, design rule checking, layout-versus-schematic verification, and parasitic extraction.

## Design Specifications

| Parameter | Value |
|---|---|
| Comparator Architecture | StrongARM Latch |
| Technology | gpdk180 CMOS |
| Technology Node | 180 nm |
| Supply Voltage | 1.8 V |
| Channel Length | 180 nm |
| Transistor Width | 2 µm |
| Simulator | Cadence Spectre |

## Design

### Block Diagram

![StrongARM Comparator Block Diagram](Design/model.png)

### Transistor-Level Schematic

![StrongARM Comparator Schematic](Design/schematic.png)

### Physical Layout

![StrongARM Comparator Layout](Design/layout.png)

## Simulation Analysis

The following analyses were performed to evaluate comparator operation and performance.

| Analysis | Purpose |
|---|---|
| Transient Analysis | Verify comparator switching behaviour |
| Propagation Delay | Evaluate response time |
| Regeneration Time | Measure latch regeneration behaviour |
| Power Analysis | Evaluate power consumption |
| PVT Analysis | Study performance across process, voltage and temperature variations |
| Monte Carlo Analysis | Evaluate process variation and mismatch over 200 samples |

## Physical Verification

| Verification | Result |
|---|---|
| DRC | Passed – 0 errors |
| LVS | Passed |
| PEX | Completed |
| Extracted View | `av_extracted` generated |

Parasitic extraction was completed. Post-layout simulation was not completed.

## Tools and Technologies

- Cadence Virtuoso 6.1.5
- Cadence Spectre
- gpdk180 CMOS PDK
- Assura DRC and LVS
- Parasitic Extraction (PEX)

## Repository Structure

```text
StrongARM-Latch-Comparator-180nm/
│
├── README.md
│
├── Design/
│   ├── block_diagram.png
│   ├── schematic.png
│   ├── symbol.png
│   ├── layout.png
│   └── schematic.scs
│
├── Simulation/
│   ├── testbench.scs
│   ├── transient.png
│   ├── delay.png
│   ├── regeneration.png
│   ├── power.png
│   ├── PVT.png
│   └── Monte_Carlo.png
│
└── Physical_Verification/
    ├── DRC.png
    ├── LVS.png
    ├── PEX.png
    └── strongarm_pex.cdl
```

## Note

The gpdk180 PDK and proprietary Cadence technology files are not included in this repository. The layout GDS is also not included; it is available on request. Running the design requires access to the corresponding PDK and model files.