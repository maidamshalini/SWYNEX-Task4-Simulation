# SWYNEX VLSI Design Internship

## Task 4 – Simulation and Validation

**Student Name:** Maidam Shalini  
**Project Title:** Digital Controller Simulation and Verification  
**Internship Organization:** SWYNEX Technologies

---

## 1. Project Overview

This project focuses on the simulation and validation of a digital controller using Verilog HDL. The design was simulated to verify the expected output for different input combinations.

## 2. Objective

- To understand digital controller functionality.
- To write and simulate Verilog code.
- To verify the output using a testbench.
- To analyze simulation results.
- To validate the design against expected results.

## 3. Design Logic

The Boolean expression used in this project is:

**Y = NOT(Reset) AND Enable AND Input_A AND Input_B**

The output becomes HIGH only when Reset is LOW and all other inputs are HIGH.

## 4. Project Files

The project contains the following files:

| File Name | Description |
|---|---|
| Controller.v | Verilog design module |
| Controller-tb.v | Verilog testbench |
| simulation-results.txt | Simulation output |
| waveform.png | Simulation waveform |
| data-dictionary.csv | Input and output descriptions |
| practice-data.csv | Practice input dataset |
| validation-template.csv | Validation template |
| validation-results.csv | Validation results |
| Task4-Report.txt | Detailed project report |

## 5. Tools Used

- Visual Studio Code
- EDA Playground
- Icarus Verilog Simulator

## 6. Simulation and Verification

The Verilog design was simulated using a testbench.

Different input combinations were applied to verify the controller output.

The simulation results were recorded in `simulation-results.txt`.

The waveform was captured and saved as `waveform.png`.

## 7. Validation

The validation results were recorded in `validation-results.csv`.

The expected and observed outputs were checked to verify the digital controller functionality.

## 8. Results

The simulation was performed successfully, and the output behavior was checked against the Boolean logic.

The waveform and simulation output are included as project evidence.

## 9. Conclusion

This project helped in understanding Verilog HDL simulation, testbench development, waveform analysis, and functional validation of a digital controller.

## 10. Internship Details

**Organization:** SWYNEX Technologies  
**Program:** VLSI Design Internship  
**Task:** Task 4 – Simulation and Validation
