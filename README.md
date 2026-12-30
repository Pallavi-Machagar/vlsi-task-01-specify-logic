# VLSI Design Internship – Task 01

## Project Title
Digital Logic Controller using Verilog HDL

## Objective
To design and simulate a digital logic controller based on the supplied truth table.

## Inputs
- reset
- enable
- input_a
- input_b

## Output
- output_y

## Logic Expression
output_y = (~reset) & enable & input_a & input_b

## Tools Used
- Verilog HDL
- Xilinx Vivado
- Behavioral Simulation

## Files Included
- logic_controller.v – Verilog design code
- logic_controller_tb.v – Testbench code
- practice-data.csv – Supplied input and output data
- waveform.png – Simulation waveform screenshot

## Simulation Result
The output is HIGH (1) only when reset = 0, enable = 1, input_a = 1 and input_b = 1. For all other input combinations, the output is LOW (0).

## Assumption
This is a combinational logic design. No clock is required. Reset is active HIGH and forces the output LOW.

## Conclusion
The Verilog design was simulated successfully in Vivado and the output was verified against the supplied truth table.