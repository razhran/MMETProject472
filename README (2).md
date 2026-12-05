# MMET 472 | Hydraulic Oil Viscosity & Performance Study

<p align="center">
  <strong>A Mechanical Engineering Graduation Project</strong><br>
  Jubail Industrial College (JIC) · Saudi Arabia
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Academic%20Grade-A%2B-success" alt="Academic Grade: A+">
  <img src="https://img.shields.io/badge/License-MIT-blue" alt="License: MIT">
  <img src="https://img.shields.io/badge/Interface-Arabic%20%7C%20English-informational" alt="Arabic and English">
  <img src="https://img.shields.io/badge/Platform-Web-orange" alt="Web application">
</p>

<p align="center">
  <a href="https://razhran.github.io/MMETProject472/">Live Application</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/razhran/MMETProject472">GitHub Repository</a>
</p>

---

## Overview

**MMET 472** is a mechanical engineering graduation project developed at **Jubail Industrial College (JIC), Saudi Arabia**. The engineering study investigates the relationship between hydraulic oil viscosity, temperature, and hydraulic system performance, with particular attention to lubrication behavior and volumetric losses.

The project received an **A+ academic grade**.

### Repository Scope

This repository also contains a lightweight web application developed to support the engineering work.

> **Important:** The web application is a supplementary utility, not the graduation project itself. It helps record experimental readings, perform selected calculations, and organize results. The engineering study, experimental work, and academic analysis remain the core of the project.

---

## Supporting Application

### 1. Experimental Measurement Logger

- Select an oil preset and enter the measured temperature.
- Use a digital stopwatch with start, stop, and reset controls.
- Count pump strokes manually.
- Save experimental readings to a field log.
- Calculate stroke frequency from the recorded strokes and elapsed time.
- Copy the measurement table or export it as a CSV file for spreadsheet analysis.

### 2. Hydraulic Analysis Tools

| Module | Description |
|---|---|
| Operating Pressure | Estimates hydraulic pressure from the applied load and piston diameter. |
| Volumetric Efficiency | Estimates volumetric efficiency using theoretical and actual piston lift. |
| Viscosity Analyzer | Estimates viscosity at the entered temperature using the application's simplified model. |
| Overall Efficiency | Combines the volumetric-efficiency result with an estimated mechanical-efficiency factor. |
| Results Logger | Collects calculated readings in a table for review and export. |

### 3. Interface

- Arabic and English language support.
- Right-to-left (RTL) and left-to-right (LTR) layouts.
- Responsive desktop and mobile layout.
- Browser-based operation without account registration.

---

## Engineering Calculations

The equations below document the calculation logic currently implemented in the supporting application. They describe the software's assumptions and should not be interpreted as a complete model of every hydraulic system.

### 1. Operating Pressure

The applied mass is converted into force:

$$
F = mg
$$

The piston cross-sectional area is:

$$
A = \\frac{\\pi D^2}{4}
$$

The resulting pressure is:

$$
P = \\frac{F}{A}
$$

The pressure is converted from pascals to bar:

$$
P_{bar} = \\frac{P_{Pa}}{100000}
$$

**Variables**

- $F$: Applied force (N)
- $m$: Applied mass (kg)
- $g$: Gravitational acceleration (9.81 m/s²)
- $D$: Piston diameter (m)
- $A$: Piston area (m²)

### 2. Volumetric Efficiency

The application assumes a nominal hand-pump displacement of **5 mL per stroke** (equivalent to 5,000 mm³).

The theoretical displaced volume is:

$$
V_{theoretical} = N \\times V_{stroke}
$$

The theoretical piston lift is:

$$
h_{theoretical} = \\frac{V_{theoretical}}{A_{piston}}
$$

Volumetric efficiency is estimated as:

$$
\\eta_v = \\frac{h_{actual}}{h_{theoretical}} \\times 100
$$

**Variables**

- $N$: Number of pump strokes
- $V_{stroke}$: Assumed displacement per stroke (5 mL)
- $h_{actual}$: Actual measured lift
- $h_{theoretical}$: Theoretical lift
- $A_{piston}$: Piston cross-sectional area

The software caps the displayed result at 100%.

### 3. Viscosity–Temperature Estimate

The current implementation uses a simplified exponential approximation:

$$
\\nu(T) = \\nu_{40} \\times e^{-0.03(T-40)}
$$

**Variables**

- $\\nu(T)$: Estimated kinematic viscosity at temperature $T$ (cSt)
- $\\nu_{40}$: Selected reference viscosity value
- $T$: Entered temperature (°C)

**Model limitation:** Although the source code comments refer to ASTM D341, this exponential expression is a project-specific approximation and is **not a direct implementation of ASTM D341**. ASTM D341 uses viscosity data at two temperatures to establish a viscosity–temperature relationship. For engineering analysis, use verified oil data and an appropriate validated method.

The application includes presets labelled ISO VG 32, ISO VG 37, and ISO VG 68. Confirm the actual oil grade and its viscosity data against the manufacturer's technical datasheet before using the estimates.

### 4. Overall Efficiency Estimate

The application estimates a mechanical-efficiency factor using:

$$
\\eta_m = \\operatorname{clamp}(95 - 0.1\\nu,\\ 60,\\ 98)
$$

The estimated overall efficiency is then:

$$
\\eta_{overall} = \\frac{\\eta_v \\times \\eta_m}{100}
$$

This is a simplified heuristic used by the supporting utility. It is not a universal hydraulic-system equation or an independently measured mechanical efficiency.

### 5. Stroke Frequency

The field logger calculates strokes per second:

$$
f_s = \\frac{N_{strokes}}{t_{elapsed}}
$$

This value represents stroke frequency, not a calibrated volumetric flow-rate measurement.

---

## Scientific References

The engineering study draws on scientific literature concerning hydraulic oil viscosity, temperature effects, viscosity index, and hydraulic performance.

1. **Hydraulic oil viscosity and volumetric losses**  
   [Research paper — DOI: 10.2478/v10012-011-0018-7](https://doi.org/10.2478/v10012-011-0018-7)

2. **Stanciu, I. (2023). _Some Methods for Determining the Viscosity Index of Hydraulic Oil._**  
   *Indian Journal of Science and Technology, 16*(4), 254–258.  
   [https://doi.org/10.17485/IJST/v16i4.1461](https://doi.org/10.17485/IJST/v16i4.1461)

3. **Sun, Y., & Wang, P. (2019). _Main Influencing Factors of Hydraulic Oil Performance for Construction Machinery._**  
   *IOP Conference Series: Materials Science and Engineering, 677*, 022129.  
   [https://doi.org/10.1088/1757-899X/677/2/022129](https://doi.org/10.1088/1757-899X/677/2/022129)

4. **ASME proceedings reference**  
   [Open the research reference](https://asmedigitalcollection.asme.org/IJTC/proceedings-abstract/IJTC2006/42592a/131/318517)

These publications provide scientific context for the engineering study. Their inclusion does not mean that every equation in the supporting application is directly reproduced from a cited paper. The software assumptions and calculation models are documented separately above.

---

## Technology Stack

The supporting application uses standard web technologies:

- **HTML5** — Page structure and content.
- **CSS3** — Styling and responsive layouts.
- **Vanilla JavaScript** — Calculations, interactive controls, and data handling.
- **Browser APIs** — Stopwatch timing, clipboard operations, and CSV downloads.

No backend or database is required.

---

## Getting Started

### Requirements

A modern web browser is sufficient to run the application.

### Run Locally

Clone the repository:

```bash
git clone https://github.com/razhran/MMETProject472.git
```

Move into the project directory:

```bash
cd MMETProject472
```

Open `index.html` in your browser.

You can also use a local development server, such as the Live Server extension in Visual Studio Code.

### Live Demo

[https://razhran.github.io/MMETProject472/](https://razhran.github.io/MMETProject472/)

---

## Data Handling

- Calculations run directly in the browser.
- No account registration is required.
- Measurement rows are held in the active page session.
- The application does not save readings to a remote database.
- Export important measurements before refreshing or closing the page.
- CSV exports can be opened in Microsoft Excel and other spreadsheet applications.

---

## Engineering Limitations

This application is an **academic support utility**, not certified engineering software.

Its outputs should not be used independently for equipment certification, hydraulic fluid selection, or operational safety decisions.

For reliable engineering analysis:

- Use calibrated measurement instruments.
- Verify the actual pump displacement and equipment dimensions.
- Refer to the oil manufacturer's technical datasheet.
- Validate calculation assumptions against experimental measurements.
- Apply appropriate engineering standards and validated models for formal calculations.

---

## Academic Credits

| Item | Details |
|---|---|
| Institution | Jubail Industrial College (JIC) |
| Course | MMET 472 |
| Engineering Project | Hydraulic Oil Viscosity & Performance Study |
| Academic Achievement | A+ |
| Supporting Application | Design and development by Raed AlZahrani |

This repository is shared to support technical learning, engineering education, and open-source collaboration.

---

## License

The original software source code in this repository is released under the **MIT License**.

**Copyright © 2026 Raed AlZahrani.**

See the [`LICENSE`](LICENSE) file for the complete license terms.

Scientific publications and third-party materials remain the property of their respective authors and publishers and are subject to their own copyright and licensing terms.

---

<p align="center">
  <strong>MMET 472</strong><br>
  Engineering Research · Experimental Analysis · Supporting Software
</p>
