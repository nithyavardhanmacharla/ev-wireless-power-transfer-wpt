# High-Frequency Wireless Power Transfer (WPT) System for Electric Vehicles

Design, circuit simulation (**MATLAB/Simulink**), and 3D finite-element electromagnetic verification (**ANSYS Maxwell 3D**) of a **25 kHz Wireless Power Transfer (WPT)** system for Electric Vehicle (EV) charging.

> **B.E. Mini Project (EEE)** — Department of Electrical Engineering, University College of Engineering (A), Osmania University, Hyderabad  
> **Authors:** B. Sharath Chandra, M. Nithya Vardhan, A. Uday, M. Anvesh  
> **Guide:** Dr. E. Sreeshobha, Associate Professor, Department of Electrical Engineering

---

## Overview

Conductive plug-in EV chargers suffer from mechanical connector wear, moisture/dust exposure, and shock hazards. This project models an isolated inductive WPT power conversion chain in MATLAB/Simulink and cross-validates the magnetic coupling assumptions using 3D electromagnetic finite-element analysis in ANSYS Maxwell 3D.

### Power Conversion Topology

```text
AC Input (50 Hz) ──▶ Primary Bridge Rectifier (D1–D4) ──▶ DC-Link Filter (C1 = 4700 µF)
        │
        ▼
25 kHz Complementary MOSFET Half-Bridge (MOSFET 1 / MOSFET 2)
        │
        ▼
3-Winding HF Linear Transformer (1000 VA, 25 kHz, 15 V : 230 V : 230 V)
        │
        ▼
Mutual Inductance Coupled Coils (Lp, Ls, M; k ≈ 0.909)
        │
        ▼
Secondary Bridge Rectifier (D5–D8) ──▶ Output Filter (C2 = 1000 µF) ──▶ Battery-Equivalent Load (50 Ω)
```

---

## Verified Simulink Parameters

| Stage / Block | Component Type | Verified Parameters |
| --- | --- | --- |
| **AC Input** | AC Voltage Source | Amplitude = `230 V` (peak in Simscape Power Systems), `50 Hz` |
| **Primary Rectifier (`D1–D4`)** | Diode Bridge | `Ron = 0.001 Ω`, `Vf = 0.8 V`, snubber `500 Ω / 250 nF` |
| **DC-Link Filter (`C1`)** | Series RLC Branch (C) | `4700 µF` |
| **HF Gate Drive** | Discrete Pulse Generator + NOT | `25 kHz` (`Period = 1/25000 s`), `50%` duty cycle, complementary |
| **Inverter (`MOSFET 1 / 2`)** | MOSFET Half-Bridge | `Ron = 0.1 Ω`, `Rd = 0.01 Ω`, snubber `Rs = 1e5 Ω` |
| **HF Transformer** | 3-Winding Linear Transformer | `1000 VA`, `25 kHz`, `15 V : 230 V : 230 V` |
| **Coupled Link** | 2-Winding Mutual Inductance | `Self = [1.1 Ω, 1.1 mH]` each, `Mutual = [1.0 Ω, 1.0 mH]`, `k ≈ 0.909` |
| **Secondary Rectifier (`D5–D8`)** | Diode Bridge | `Ron = 0.001 Ω`, `Vf = 0.8 V` |
| **Output Filter (`C2`)** | Series RLC Branch (C) | `1000 µF` |
| **Solver (`powergui`)** | Discrete | `Ts = 1 µs` |

---

## ANSYS Maxwell 3D Electromagnetic Verification

To independently evaluate the lumped coupling assumption (`k ≈ 0.909`), a 3D AC Magnetic (Eddy Current) model (`10 kHz`, `1 mA` reference excitation) with copper windings, ferrite backing discs, and an aluminium structural plate was solved across an air-gap sweep (`dist_offset = 1 mm` to `5 mm`):

- **Inductance vs. Air Gap:** Self-inductance `L11` drops from `~41 nH` (at `1 mm`) to `~28 nH` (at `5 mm`); mutual inductance `M` drops from `~32 nH` to `~5 nH`, corresponding to `k ≈ 0.78` at `1 mm` down to `k ≈ 0.18` at `5 mm`.
- **Eddy-Current Loss:** Ohmic loss induced in the aluminium plate concentrates in a ring beneath the coil footprint and decreases from `~21 µW` (`1 mm`) to `~10 µW` (`5 mm`) at `1 mA` excitation.
- **Realistic EV Gap Redesign (`80–150 mm`):** Because the small (`15 mm` radius) test geometry loses coupling rapidly beyond a few millimeters, Section 4.6 of the report derives a scaled **300 mm diameter pad** with **Series-Series (SS) resonant compensation** (`Cp = Cs ≈ 320 nF` at `25 kHz`) to sustain power transfer across realistic `80–150 mm` EV ground clearances.

---

## Repository Contents

| File | Description |
| --- | --- |
| [`WPT_final.slx`](WPT_final.slx) | Primary verified MATLAB/Simulink (`R2024a`) WPT circuit model |
| [`WPT_final_2.slx`](WPT_final_2.slx) | Updated MATLAB/Simulink (`R2024a`) WPT model variant |
| [`javedfinal.slx`](javedfinal.slx) | Reference/baseline Simulink (`R2014a`) WPT model |
| [`minor_project_report.pdf`](minor_project_report.pdf) | Complete 22-page project report (PDF) covering math formulation, Simulink architecture, Maxwell 3D FEA, and hardware roadmap |
| [`WPT_Project_Report_FINAL.docx`](WPT_Project_Report_FINAL.docx) | Editable Word version of the final project report |

---

## How to Run

1. Open **MATLAB/Simulink** (`R2024a` or newer) with **Simscape Electrical** (Specialized Power Systems).
2. Open [`WPT_final.slx`](WPT_final.slx) or [`WPT_final_2.slx`](WPT_final_2.slx).
3. Ensure `powergui` is set to **Discrete** with sample time `1e-6 s` (`1 µs`).
4. Click **Run** and inspect the `Final Output`, `Final Output1`, and `HF Out` scopes.
