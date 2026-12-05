# MMET 472 — Hydraulic Oil Viscosity & Performance Study

A mechanical engineering graduation project developed at **Jubail Industrial College (JIC), Saudi Arabia**, investigating the relationship between hydraulic oil viscosity, temperature, and hydraulic system performance.

**Academic Achievement: A+**

> **Project Scope:** This repository contains a supporting web-based utility developed to assist with the engineering project. The software is not the engineering project itself. It provides tools for recording experimental measurements, performing selected calculations, and organizing results.

\<p align="center">   \<a href="[https://razhran.github.io/MMETProject472/](https://razhran.github.io/MMETProject472/)">Live Application\</a> ·   \<a href="[https://github.com/razhran/MMETProject472](https://github.com/razhran/MMETProject472)">Source Code\</a> \</p>

---

## Overview

The engineering study explores how hydraulic oil viscosity changes with temperature and how these changes can influence hydraulic system performance, particularly volumetric losses and lubrication behavior.

To support the experimental work, a lightweight browser-based application was developed to simplify measurement recording and selected engineering calculations.

The application serves as a complementary tool for the project, while the experimental work, engineering analysis, and academic report remain its foundation.

## Features

### 1. Experimental Measurement Logger

- Oil type selection.
- Temperature input.
- Digital stopwatch with start, stop, and reset controls.
- Manual pump stroke counter.
- Experimental reading management.
- Automatic stroke-frequency calculation.
- CSV export for spreadsheet analysis.
- Copy measurements for use in Excel.

### 2. Hydraulic Analysis Tools

| Tool                  | Description                                                                              |
| --------------------- | ---------------------------------------------------------------------------------------- |
| Operating Pressure    | Calculates estimated hydraulic pressure from applied load and piston diameter.           |
| Volumetric Efficiency | Estimates volumetric efficiency using theoretical and actual piston lift.                |
| Viscosity Analyzer    | Estimates oil viscosity at different temperatures using a simplified mathematical model. |
| Overall Efficiency    | Combines volumetric efficiency with an estimated mechanical-efficiency factor.           |
| Results Logger        | Collects calculated results for comparison and export.                                   |

### 3. User Interface

- Arabic and English support.
- RTL and LTR layouts.
- Responsive design.
- Simple browser-based operation.

---

## Engineering Equations

The following equations document the calculation methods currently implemented in the supporting application.

### Operating Pressure

[
F=mg
]

[
A=\frac{\pi D^2}{4}
]

[
P=\frac{F}{A}
]

Where:

- F: Applied force (N)
- m: Applied mass (kg)
- g: Gravitational acceleration (9.81 m/s²)
- A: Piston area (m²)
- D: Piston diameter (m)

Pressure is converted into bar:

[
P\_{bar}=\frac{P\_{Pa}}{100000}
]

### Volumetric Efficiency

The application assumes a nominal pump displacement of 5 mL per stroke.

[
V\_{theoretical}=N\times V\_{stroke}
]

[
h\_{theoretical}=\frac{V\_{theoretical}}{A}
]

[
\eta_v=\frac{h\_{actual}}{h\_{theoretical}}\times100
]

Where:

- N: Number of strokes
- Vstroke: Assumed displacement per stroke
- hactual: Actual measured lift
- htheoretical: Theoretical lift

### Viscosity–Temperature Relationship

The current software uses a simplified exponential approximation:

[
\nu(T)=\nu\_{40}\times e^{-0.03(T-40)}
]

Where:

- ν(T): Estimated kinematic viscosity (cSt)
- ν40: Reference viscosity value
- T: Measured temperature (°C)

**Note:** This is a project-specific approximation, not a direct implementation of ASTM D341. Accurate viscosity-temperature calculations require appropriate reference data and validated models.

### Overall Efficiency Estimate

The application estimates mechanical efficiency using:

[
\eta_m=\operatorname{clamp}(95-0.1\nu,60,98)
]

Overall efficiency is then calculated as:

[
\eta\_{overall}=\frac{\eta_v\times\eta_m}{100}
]

This is a simplified estimation method used by the supporting utility, not a universal engineering equation.

---

## Scientific References

The engineering study was informed by scientific literature concerning:

1. Hydraulic oil viscosity and volumetric losses.
2. Methods for determining viscosity index.
3. Hydraulic oil performance and influencing factors.
4. Viscosity-temperature relationships in hydraulic fluids.

The original project interface includes the following research sources:

- [Volumetric Loss Study — DOI: 10.2478/v10012-011-0018-7](https://doi.org/10.2478/v10012-011-0018-7)
- [Viscosity Index Research — IJST](https://d1wqtxts1xzle7.cloudfront.net/102659932/IJST-2022-1461-libre.pdf)
- [Hydraulic Oil Performance Factors — IOP](https://doi.org/10.1088/1757-899X/677/2/022129)
- [Viscosity-Temperature Correlation — ASME](https://asmedigitalcollection.asme.org/IJTC/proceedings-abstract/IJTC2006/42592a/131/318517)

These references provide the scientific background for the engineering study. Not every software equation is directly reproduced from these publications.

---

## Technology Stack

The supporting application is built using:

- HTML5
- CSS3
- Vanilla JavaScript
- Browser APIs

No backend, database, or account registration is required.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/razhran/MMETProject472.git
```

Open the project directory and launch:

```text
index.html
```

You can also access the published application:

[**https://razhran.github.io/MMETProject472/**](https://razhran.github.io/MMETProject472/)

## Data Handling

- Runs directly in the browser.
- No account registration is required.
- Measurement logs are maintained in the active page session.
- Important results should be exported before refreshing or closing the page.
- CSV files can be opened in Excel and other spreadsheet applications.

## Engineering Limitations

This application is an academic support utility, not certified engineering software.

Its outputs should not independently be used for equipment certification, hydraulic fluid selection, or operational safety decisions.

For reliable engineering analysis:

- Use calibrated measurement instruments.
- Verify actual pump displacement and equipment dimensions.
- Refer to the manufacturer's oil datasheet.
- Validate calculation assumptions against experimental results.
- Use established engineering standards for formal calculations.

## Academic Credits

**Institution:** Jubail Industrial College (JIC)
**Course:** MMET 472
**Project:** Hydraulic Oil Viscosity & Performance Study
**Academic Result:** A+

**Supporting Software Design & Development:** Raed AlZahrani

This repository is shared to encourage technical learning, engineering experimentation, and open-source collaboration.

## License

The original software source code is intended to be released under the **MIT License**.

Scientific publications and third-party materials remain subject to their respective copyrights and licensing terms.

See the `LICENSE` file for the software license.
