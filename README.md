# Grid-Connected Two-Level VSC for HVDC: Hysteresis Current Control & Independent P-Q Current References

<p align="left">
  <img src="https://img.shields.io/badge/MATLAB-R2023b%2B-blue?style=for-the-badge&logo=mathworks&logoColor=white" alt="MATLAB" />
  <img src="https://img.shields.io/badge/Simulink-Simscape%20Electrical-orange?style=for-the-badge&logo=mathworks&logoColor=white" alt="Simulink" />
  <img src="https://img.shields.io/badge/Domain-HVDC%20%26%20Power%20Electronics-darkred?style=for-the-badge" alt="HVDC" />
  <img src="https://img.shields.io/badge/Control-Hysteresis%20Current%20Control-darkgreen?style=for-the-badge" alt="Hysteresis" />
  <img src="https://img.shields.io/badge/Architecture-Two--Level%20VSC-purple?style=for-the-badge" alt="Two-Level VSC" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
  <img src="https://img.shields.io/badge/Alexandria_University-Faculty_of_Engineering-003366?style=for-the-badge" alt="Alexandria University" />
</p>

**Evidence level:** Simulation Results only; no hardware measurements.

> **Author:** Abd El-Rhman Muhammad Saad  
> **Type:** Course Project — Electrical Engineering Department, Alexandria University  
> **Course:** HVDC Transmission Systems  
> **Report Date:** May 8, 2026

## Executive Summary

MATLAB/Simulink (Simscape Electrical — Specialized Power Systems) model of a **grid-connected Two-Level Voltage Source Converter (VSC)** connected to a stiff **90 kV peak phase voltage, 50 Hz** AC grid via a series R-L coupling reactor. The converter uses a **non-linear Hysteresis Current Controller (HCC)** in the stationary three-phase *abc* natural reference frame with **independent P and Q current references** (open-loop power reference generation, without outer power feedback). Simulated at $Q \ge 0$; $Q < 0$ is **Design Intent**. Five operating scenarios are simulated: pure active power injection (+405 MW), mixed P-Q delivery (200 MW + 200 MVAR), reactive-only operating point (+405 MVAR), rectifier mode (−405 MW), and a dynamic power reversal step (+405 MW → −405 MW at t = 0.05 s).

## System Specifications

All parameters below are extracted directly from the Simulink model (`Simulation/vsc_hvdc_hysteresis_control.slx`), `Docs/LaTeX_Source/generate_ref.m`, and the technical report (`Table 1`):

| Parameter | Symbol | Value | Notes |
| :--- | :---: | :---: | :--- |
| AC Grid Peak Phase Voltage | $V_m$ | **90 kV** | `generate_ref.m` (`Vm = 90000`) |
| AC Grid Phase Voltage (RMS) | $V_\text{ph,RMS}$ | **63.64 kV** | $90\text{ kV} / \sqrt{2}$ |
| AC Grid Line-to-Line Voltage (RMS) | $V_{LL,\text{RMS}}$ | **110.227 kV** | `90e3 * sqrt(1.5)` (`Yg`, `50 Hz`) |
| System Frequency | $f$ | **50 Hz** | Three-Phase Source block |
| Maximum Active Power | $P$ | **±405 MW** | Simulation operating range |
| Simulated Reactive Power Range | $Q$ | **0 to +405 MVAR** | Simulated at $Q \ge 0$; $Q < 0$ is Design Intent |
| Control Strategy | — | Hysteresis Current Control | Stationary *abc* frame |
| Hysteresis Band Width | $\pm\Delta i$ | **±50 A** | Relay A / B / C (`On=50`, `Off=-50`) |
| Coupling Branch ($R$-$L$) | $R, L$ | **0.5 Ω, 15.915 mH** | `BranchType = RL`; `L = 5/(2*pi*50)` ($X_L = 5\ \Omega$) |
| DC Voltage Source | $V_{\text{dc}}$ | **200 kV** | Ideal single DC source (`Amplitude = 200000`) |
| Universal Bridge (3-arm) | $R_{\text{on}}, R_s, C_s$ | **1 mΩ, 100 kΩ, ∞** | `Lon = 0` |
| Overall Simulink Solver | — | `VariableStepAuto` | `StopTime = 0.1 s`, `RelTol = 1e-3` |
| Electrical Network (`powergui`) | $T_s$ | **Discrete, 10 µs** | `SampleTime = 1e-5 s` |
| Power Reversal Step (Case 5) | $t_{\text{step}}$ | **0.05 s** | `Before = +405e6`, `After = -405e6` |

## Control Architecture

```text
               P* [MW] and Q* [MVAR] Reference Setpoints
                              |
                              v
        ┌─────────────────────────────────────────────────┐
        │  MATLAB Function: generate_ref(P, Q, wt)        │
        │  Vm = 90000                                     │
        │  S  = sqrt(P^2 + Q^2)                           │
        │  Im = (2/3) * (S / Vm)                          │
        │  phi = atan2(Q, P)                              │
        │  Ia* = Im * sin(wt - phi)                       │
        │  Ib* = Im * sin(wt - 2*pi/3 - phi)              │
        │  Ic* = Im * sin(wt + 2*pi/3 - phi)              │
        └──────────────────────┬──────────────────────────┘
                               │  I_abc* (3×1 reference)
              ┌────────────────┼────────────────┐
              v                v                v
         [Error ea]       [Error eb]       [Error ec]
              v                v                v
        [Relay A ±50 A] [Relay B ±50 A] [Relay C ±50 A]
              v                v                v
        Sa1 → NOT→Sa2   Sb1 → NOT→Sb2   Sc1 → NOT→Sc2
              v                v                v
        ┌─────────────────────────────────────────────────┐
        │  Two-Level 6-Pulse IGBT/Diode Bridge VSC        │
        │  (200 kV ideal DC source, R-L coupling)         │
        └─────────────────────────────────────────────────┘
              v
        90 kV peak / 50 Hz Stiff AC Grid
```

### 1. Reference Current Generation

Given apparent power $S = \sqrt{P^2 + Q^2}$ and peak phase voltage $V_m = 90\text{ kV}$:

$$S = \frac{3}{2} V_m I_m \implies I_m = \frac{2}{3} \frac{S}{V_m} = \frac{2}{3} \frac{\sqrt{P^2 + Q^2}}{V_m}$$

The phase displacement angle uses `atan2(Q, P)` (supports all four quadrants mathematically as Design Intent; simulated at $Q \ge 0$ only):

$$\phi = \operatorname{atan2}(Q,\, P)$$

Instantaneous three-phase reference currents:

$$I_a^*(t) = I_m \sin(\omega t - \phi), \quad I_b^*(t) = I_m \sin\!\left(\omega t - \frac{2\pi}{3} - \phi\right), \quad I_c^*(t) = I_m \sin\!\left(\omega t + \frac{2\pi}{3} - \phi\right)$$

### 2. Instantaneous Power Relations

For a balanced three-phase system (positive $P$ and $Q$ delivered to the AC grid):

$$P = \frac{3}{2} V_m I_m \cos(\phi), \qquad Q = \frac{3}{2} V_m I_m \sin(\phi)$$

### 3. Hysteresis Switching Logic

For each phase $k \in \{a,b,c\}$, with tracking error $e_k(t) = I_k^*(t) - I_k(t)$ and $\Delta i = 50\text{ A}$:

$$S_{k1}(t) = \begin{cases} 1 & \text{if } e_k(t) \ge +\Delta i \quad \text{(upper IGBT ON)} \\ 0 & \text{if } e_k(t) \le -\Delta i \quad \text{(lower IGBT ON)} \\ S_{k1}(t^-) & \text{if } {-\Delta i} < e_k(t) < {+\Delta i} \quad \text{(latch)} \end{cases}$$

Lower switch: $S_{k2} = \overline{S_{k1}}$ (complementary NOT gate).

### 4. `generate_ref.m` — Full Source

```matlab
function Iabc_ref = generate_ref(P, Q, wt)
    Vm = 90000; % Peak phase voltage from the sheet

    % Calculate peak current
    S = sqrt(P^2 + Q^2);
    Im = (2/3) * (S / Vm);

    % Calculate power factor angle
    phi = atan2(Q, P);

    % Generate 3-phase reference currents
    Ia = Im * sin(wt - phi);
    Ib = Im * sin(wt - 2*pi/3 - phi);
    Ic = Im * sin(wt + 2*pi/3 - phi);

    Iabc_ref = [Ia; Ib; Ic];
end
```

## Simulation Results

> All results are **Simulation Results** from MATLAB/Simulink only — no hardware measurements were performed. The overall model solver is `VariableStepAuto`, while the electrical network (`powergui`) runs in `Discrete` mode at $T_s = 10\ \mu\text{s}$.

### Five Operational Scenarios

| Case | Operating Mode | $P^*$ | $Q^*$ | Apparent Power $S$ | Angle $\phi$ | Peak Current $I_m$ |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | Pure Inverter | +405 MW | 0 MVAR | 405.0 MVA | 0° | 3000 A |
| 2 | Mixed Delivery | +200 MW | +200 MVAR | 282.84 MVA | +45° | 2095 A |
| 3 | Reactive-only operating point | 0 MW | +405 MVAR | 405.0 MVA | +90° (lagging) | 3000 A |
| 4 | Pure Rectifier | −405 MW | 0 MVAR | 405.0 MVA | 180° | 3000 A |
| 5 | Power Reversal | +405 → −405 MW | 0 MVAR | 405.0 MVA | 0° → 180° | 3000 A |

### Case 1: Pure Active Power Injection (+405 MW, Q = 0)

Grid currents are in phase with grid voltages. Active power tracks +405 MW and reactive power remains near 0 MVAR.

| Active & Reactive Power | Grid Voltages |
| :---: | :---: |
| ![Case 1 P and Q](images/Grid_active_and_reactive_powers_1.png) | ![Case 1 Voltages](images/Grid_Voltage_1.png) |

### Case 2: Mixed Delivery (+200 MW, +200 MVAR)

Phase currents lag voltages by 45° (2.5 ms at 50 Hz) under the model sign convention ($S = 282.84\text{ MVA}$, $I_m = 2095\text{ A}$).

| Active & Reactive Power | Grid Currents (lagging 45°) |
| :---: | :---: |
| ![Case 2 P and Q](images/Grid_active_and_reactive_powers_2.png) | ![Case 2 Currents](images/Grid_Currents_2.png) |

### Case 3: Reactive-Only Operating Point (P = 0, +405 MVAR)

Zero active power reference with currents lagging voltages by 90° (5.0 ms quarter-cycle phase shift at 50 Hz) to inject reactive power. *(Note: Required converter voltage is ~105 kV vs. $V_{\text{dc}}/2 = 100\text{ kV}$ (`Calculated`), close to the modulation limit.)* Full report figures are stored in `Docs/LaTeX_Source/images/`.

![Case 3 P and Q](images/Grid_active_and_reactive_powers_3.png)

### Case 4: Pure Rectifier Mode (−405 MW, Q = 0)

Currents operate in anti-phase (180°) with grid voltages to transfer active power from the AC grid to the DC side ($I_m = 3000\text{ A}$).

| Grid Currents (anti-phase 180°) | Relay Hysteresis Band — Phase A (Zoomed) |
| :---: | :---: |
| ![Case 4 Currents](images/Grid_Currents_4.png) | ![Relay Scope](images/Scope_1_Sub1_Relay_A_Zoomed.png) |

### Case 5: Dynamic Power Reversal (+405 MW → −405 MW at t = 0.05 s)

Step command applied at **t = 0.05 s**. Active power reverses within a fraction of a 20 ms cycle (Simulation Results, qualitative), with limited qualitative disturbance in reactive power.

| Active Power Reversal Step Response | Zoomed Dynamic Tracking |
| :---: | :---: |
| ![Case 5 Power](images/Grid_active_and_reactive_powers_5.png) | ![Zoomed](images/Scope_0_ActivePower_ReactivePower_Zoomed.png) |

### Supplementary Scope Captures

| Phase A Voltage | Phase A Current | Logical Operator (NOT Gate) |
| :---: | :---: | :---: |
| ![Phase A V](images/Scope_0_Phase_A_Voltage.png) | ![Phase A I](images/Scope_0_Phase_A_Current.png) | ![Logic NOT](images/Scope_2_Sub1_Logical_Operator.png) |

## Limitations

1. **Simulation only — no hardware measurements.** All results are from Simulink (Simscape Electrical); no physical prototype was tested.
2. **Solver configuration.** The overall model uses `VariableStepAuto`, while `powergui` solves the electrical network in `Discrete` mode at `SampleTime = 1e-5 s` (10 µs).
3. **Qualitative dynamic metrics & unmeasured quantities.** Active power reverses within a fraction of a 20 ms cycle (Simulation Results, qualitative); exact numeric THD, overshoot, settling time, and **switching frequency** were not measured/logged.
4. **Model scope boundaries.** Uses an ideal fixed DC source — no **DC-link dynamics** and no **second HVDC terminal** are modeled. Operating cases are simulated at $Q \ge 0$; $Q < 0$ is **Design Intent**.
5. **Root & source images.** Root `images/` now contains 14 selected scope captures (including Case 3 P-Q). Note on `Docs/LaTeX_Source/images/`: `I_ref_1.png`, `I_ref_3.png`, `I_ref_4.png`, and `I_ref_5.png` are byte-identical (`840,675 B`) and are not distinct captures.

## Repository Structure & How to Run

```text
vsc-hvdc-hysteresis-control/
├── README.md
├── LICENSE                                  # MIT License
├── .gitignore
├── Simulation/
│   └── vsc_hvdc_hysteresis_control.slx      # Simulink model (Simscape Electrical)
├── Docs/
│   ├── vsc-hvdc-hysteresis-control.pdf      # Full academic report (May 8, 2026)
│   └── LaTeX_Source/
│       ├── vsc-hvdc-hysteresis-control.tex  # LaTeX source
│       ├── generate_ref.m                   # Reference current generator (17 lines)
│       └── images/                          # Source figures for LaTeX report (30 files)
└── images/                                  # Selected README scope captures (14 files)
    ├── System_00_Root_vsc_hvdc_hysteresis_control_Full_Overview.png
    ├── Grid_Voltage_1.png
    ├── Grid_Currents_2.png
    ├── Grid_Currents_4.png
    ├── Grid_active_and_reactive_powers_1.png
    ├── Grid_active_and_reactive_powers_2.png
    ├── Grid_active_and_reactive_powers_3.png
    ├── Grid_active_and_reactive_powers_5.png
    ├── Scope_0_Phase_A_Voltage.png
    ├── Scope_0_Phase_A_Current.png
    ├── Scope_0_ActivePower_ReactivePower_Zoomed.png
    ├── Scope_1_Sub1_Relay_A_Zoomed.png
    ├── Scope_2_Sub1_Logical_Operator.png
    └── logo.png
```

### Steps to Run

1. **Prerequisites:**
   - MATLAB / Simulink **R2023b** (or R2024b).
   - **Simscape** and **Simscape Electrical** (Specialized Power Systems) toolboxes.
2. **Open the model:**
   ```matlab
   open('Simulation/vsc_hvdc_hysteresis_control.slx');
   ```
3. **Configure the operating scenario:** Set `Q_ref` (Constant) and `Step` (`Before = After = P` for steady-state Cases 1–4; e.g., `405e6` for Case 1).
4. **Case 5 (Dynamic Reversal):** Set `Q_ref = 0` and verify `Step` is set to `Time = 0.05`, `Before = 405e6`, `After = -405e6`.
5. **Run:** Click **Run** (`Ctrl+T`) and inspect powers, voltages, currents, and relay switching states in the scope blocks.

### Rebuild Technical Report PDF

From inside `Docs/LaTeX_Source/`:

```powershell
pdflatex -interaction=nonstopmode "-output-directory=.." vsc-hvdc-hysteresis-control.tex
pdflatex -interaction=nonstopmode "-output-directory=.." vsc-hvdc-hysteresis-control.tex
pdflatex -interaction=nonstopmode "-output-directory=.." vsc-hvdc-hysteresis-control.tex
```

Remove generated auxiliary files (`.aux`, `.log`, `.toc`, `.lof`, `.lot`, `.out`) after verifying the PDF builds cleanly.

## System Architecture

<p align="center">
  <img src="images/System_00_Root_vsc_hvdc_hysteresis_control_Full_Overview.png" width="95%" alt="Two-Level VSC System Full Overview" />
</p>

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

## Author & Contact

<p align="left">
  <a href="https://linkedin.com/in/Abd-El-Rhman-Saad">
    <img src="https://img.shields.io/badge/LinkedIn-Abd_El--Rhman_Saad-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/Abd-El-Rhman-Saad">
    <img src="https://img.shields.io/badge/GitHub-Abd--El--Rhman--Saad-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="mailto:abdelrhmanmsaad22@gmail.com">
    <img src="https://img.shields.io/badge/Email-abdelrhmanmsaad22@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

**Abd El-Rhman Muhammad Saad**  
*Faculty of Engineering, Alexandria University — Department of Electrical Engineering*
