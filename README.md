
VLSI Design Internship – Task 2 Project: Digital Controller using Verilog

Project Description This project implements a small synthesizable digital controller using Verilog HDL as part of the Swynex VLSI Design Internship.

Tools Used

GitHub – Source code management
Verilog HDL – Hardware description
EDA Playground – Planned simulation and testing
Project Files
digital_controller.v – Verilog design module
testbench.v – Testbench for verification
practice-data.csv – Original practice input
data-dictionary.csv – Input field descriptions
validation-template.csv – Validation results template
Logic Implementation The controller uses the following inputs:
reset
enable
input_a
input_b
The output is generated using the Boolean expression:

output_y = ~reset & enable & input_a & input_b

Assumptions
Reset is active high.
Output becomes 0 when reset is active.
Output becomes 1 when reset is inactive and enable, input_a and input_b are all 1.
Validation Three preliminary test cases are included in the testbench.
Actual simulation results and validation evidence will be added after running the testbench.

Limitations
This is a simulated practice project.
No real client data is used.
Hardware implementation is not included.
Conclusion This project demonstrates basic digital logic design using Verilog HDL and provides a foundation for digital controller verification.
