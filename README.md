# Rear-Wing Panel Method: A Verified, AI-Assisted Potential-Flow Model

**Author**: Alexander Khan · ENG 103 (Fluid Mechanics) course project, Fall 2026  
A fast Python model of a Formula SAE–style rear wing: an AI-written 2-D vortex panel method (Hess–Smith) for section lift, combined with handbook finite-wing and endplate corrections for downforce and induced drag. The code was written with AI assistance and checked against independent references. This README records what was checked, what the AI got wrong, and where the model stops being trustworthy.  
**Question**: How much downforce and induced drag does a small race-car rear wing produce, how much do endplates change that, and at what angle of attack does a potential-flow model stop being trustworthy?

## Repository contents

| File | What it is |
| :---- | :---- |
| AI-Airfoil-Research-Project.ipynb | The notebook. Runs top to bottom and reproduces every number and figure. |
| AI\_Log.csv | One row per AI interaction: prompt, response, my check, outcome, fix. |
| FluidsProjectSummary.pdf | One-page summary: what I built, how I verified it, what the AI got wrong, limits. |
| README.md | This file. |

## How to run it

No installation is needed. It runs in Google Colab with a free Google account.

1. Open the notebook in Colab: File → Open notebook → GitHub, then paste this repository's URL (or click the notebook in GitHub and choose Open in Colab).  
2. Click Runtime → Run all.  
3. Wait about \[1–2\] minutes. Every figure and printed number in the report is regenerated.

Data: nothing to download by hand.

* Airfoil coordinates are downloaded automatically by the setup cell (wget) from the UIUC Airfoil Coordinates Database.  
* Wind-tunnel data were digitized from the published plots (WebPlotDigitizer) and are stored as text inside the notebook cells.

Requirements: Python 3 with NumPy and Matplotlib (both preinstalled in Colab).

## Notebook structure

| Section | What it does |
| ----- | ----- |
| Setup | Imports, settings (N\_MAIN \= 400 panels, lift from Kutta–Joukowski), data downloads |
| Solver | AI-written Hess–Smith panel method, airfoil loader and cosine repaneling |
| Check 1 | Circular cylinder vs exact potential-flow solution |
| Checks 2–3 (original) | NACA 0012 / 4412 checks on the UIUC file; shows the panel-count drift caused by the open trailing edge |
| Diagnostic \+ Test A | Panel-count diagnostic; NACA 4-digit geometry from the published formula, which traces the drift to the open trailing edge |
| Checks 2–3 (rerun) | Same checks with closed-trailing-edge geometry (reported values) |
| Check 4 | NACA 4412 vs Abbott & von Doenhoff wind-tunnel data |
| Stress test | Selig S1223 vs UIUC low-speed data at Re \= 2×10⁵ |
| Rear wing | Downforce and induced drag, with and without endplates  |

## Verification

| Check | Reference (independent of the AI) | Result | Status |
| ----- | ----- | ----- | ----- |
| 1\. Cylinder | Exact potential flow, Cp \= 1 − 4 sin²θ; d'Alembert (zero drag) | max \|ΔCp\| \= \[value\]; C\_d \= 3.7×10⁻¹⁶ | Pass |
| 2\. Convergence\* | Self-consistency: symmetry and panel refinement | NACA 0012: C\_l ≈ 4×10⁻¹⁶. NACA 4412: C\_l (K–J) changes \< 0.1 % per doubling beyond 100 panels | Pass |
| 3\. Thin-airfoil theory | Hand calculation: α\_L0 \= −4.15°, slope 2π | α\_L0 \= −4.29°; slope \+9.9 % vs 2π, consistent with the thickness effect | Pass |
| 4\. Wind tunnel | NACA Report 824, NACA 4412, Re \= 3×10⁶ | α\_L0 −4.31° vs −4.10°; slope 6.89 vs 5.86 /rad, \+17.6 % (tolerance 10 %) | Fail, explained |
| Stress test | UIUC low-speed data, S1223, Re \= 2×10⁵ | Lift overpredicted by 47–56 % from 0° to 15°, up to 92 % past stall. Linear range: α\_L0 −13.8° vs −13.1°; slope \+43 % | No trustworthy range |

\*Check 2 is a convergence check, not an independent reference.  
Why check 4 fails: the panel method is inviscid. Thickness raises its lift slope about 10 % above 2π. On the real airfoil, the boundary layer thickens toward the trailing edge and reduces the effective camber (viscous decambering), so the measured slope is about 7 % below 2π. The zero-lift angle, which camber sets, still agrees within 0.2°.

## What the AI got wrong (full detail in AI\_log.csv)

1. Open blunt trailing edge. The AI's airfoil loader left the 0.26 %-chord trailing-edge gap open. The code ran and passed the early checks, but lift drifted about 0.7 % with every doubling of the panel count and never converged. I caught it with the convergence check, traced it with a geometry test (formula airfoil with open vs closed trailing edge), and fixed it by closing the trailing edge. Lift then converged to C\_l \= 1.119 at 5°.  
2. Wrong stress-test criterion. Analysis code reported a "trust limit" of −3.8° for the S1223 when no angle met the 10 % criterion. I caught it by comparing the reported limit with the error table.  
3. Wrong assumption in a check cell. An AI-written example check expected the solver to return panel angles. I caught it by comparing the check with the solver's actual output.  
4. Wrong physical explanation. The AI attributed most of the S1223 error to a shift in the zero-lift angle. A linear fit showed that the zero-lift angles agree within 0.7° and that the error comes from the slope.  
   

## Results: rear wing at 4°, 20 m/s (span 1.0 m, chord 0.3 m, endplates 0.2 m)

| Section | Source of 2-D lift | Downforce, no / with endplates | Induced drag, no / with endplates |
| ----- | ----- | ----- | ----- |
| NACA 4412 | Hand estimate (thin-airfoil theory, C\_l \= 0.894) | 40.2 N / 44.9 N | 2.15 N / 1.93 N |
| NACA 4412 | Panel method (inviscid, C\_l \= 1.000) | 45.0 N / 50.2 N | 2.69 N / 2.42 N |
| NACA 4412 | Wind-tunnel data, Re \= 3×10⁶ (C\_l \= 0.854) | 38.4 N / 42.8 N | 1.96 N / 1.76 N |
| S1223 | Wind-tunnel data, Re \= 2×10⁵ (C\_l \= 1.381) | 62.1 N / 69.3 N | 5.12 N / 4.62 N  |

