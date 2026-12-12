# DIgSILENT PowerFactory Sequence Matrices (Zbus/Ybus)

This repository contains Python scripts to calculate the **Positive, Negative, and Zero-Sequence** bus impedance (\(Z_{bus}\)) and admittance (\(Y_{bus}\)) matrices directly from DIgSILENT PowerFactory.

## 📂 Scripts Included

1. **`literature_method.py`** 
   - Builds the \(Y_{bus}\) matrix mathematically from component attributes.
   - Calculates \(Z_{bus}\) using direct graph reduction (Star-Mesh transformation).
   - Strictly follows textbook zero-sequence path tracing (including \(3\times Z_n\) neutral grounding).

2. **`industry_method.py`** 
   - Uses the PowerFactory `ComShc` short-circuit solver.
   - Injects 1 pu current (fault) at each bus, measures the voltage, and mathematically builds the \(Z_{bus}\) matrix.
   - Exports all matrices to an Excel file (`.xlsx`) using native `=COMPLEX()` formulas.

## 🚀 How to Run
1. Open DIgSILENT PowerFactory and load your project.
2. Go to **Scripts** > **Python** > **Run Script**.
3. Select either `Passive Method - Matrix Calculation` or `Active Method - Matrix Calculation`.
4. The matrices will be printed in the output window and exported to your Desktop as xlsx files.

## The Examples were taken from Stevenson book power system analysis

## 🤝 Acknowledgements
Developed with the assistance of **DeepSeek AI** for advanced Python logic, matrix reduction, and PowerFactory API attribute mapping.
