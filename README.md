
🧮 2-Bit Arithmetic and Logic Unit (ALU)

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Digital_Electronics-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Design-Combinational_Logic-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Output-7_Segment_Display-green?style=for-the-badge" />
</p>📌 Project Overview

A 2-Bit Arithmetic and Logic Unit (ALU) is a digital circuit designed to perform arithmetic and logical operations on two binary inputs.

This project uses digital logic ICs and an 8×2 multiplexer to select the required operation. The output is decoded and displayed using a 7-segment display.

🎯 Objectives

- Design a 2-bit ALU using digital logic circuits.
- Perform binary arithmetic operations.
- Implement bitwise logical operations.
- Use a multiplexer for operation selection.
- Display the output using a 7-segment display.

🛠️ Components Required

Component| Purpose
Digital Logic ICs| Logic operations
8×2 Multiplexer| Operation selection
7-Segment Display| Output indication
Logic Gates| Arithmetic and logical functions
Breadboard| Circuit assembly
Power Supply| Circuit operation
Connecting Wires| Circuit connections

⚙️ Working Principle

1. Two binary inputs A and B are provided.
2. Selection lines determine the operation.
3. Arithmetic and logical circuits process the inputs.
4. The multiplexer selects the required output.
5. The result is sent to the display decoder.
6. The output is displayed on the 7-segment display.

🔢 Operations

The following is a proposed operation mapping.

Select| Operation
000| Addition
001| Subtraction
010| AND
011| OR
100| XOR
101| NOT A
110| NOT B
111| Pass A

💻 Pseudocode

START

Read input A
Read input B
Read selection lines S

SWITCH S:

    CASE 000:
        RESULT = A + B

    CASE 001:
        RESULT = A - B

    CASE 010:
        RESULT = A AND B

    CASE 011:
        RESULT = A OR B

    CASE 100:
        RESULT = A XOR B

    CASE 101:
        RESULT = NOT A

    CASE 110:
        RESULT = NOT B

    CASE 111:
        RESULT = A

END SWITCH

Send RESULT to display decoder
Display RESULT

STOP

✨ Key Features

- ➕ Binary addition
- ➖ Binary subtraction
- 🔗 Logical AND
- 🔀 Logical OR
- ⚡ XOR operation
- 🔢 7-segment output

📊 Expected Output

The ALU produces the selected arithmetic or logical result according to the input values and selection lines.

The display decoder converts the result into a readable 7-segment representation.

🌍 Applications

- Digital calculators
- Computer processors
- Digital electronics
- Arithmetic circuit design
- Educational digital systems

🚀 Future Enhancements

- Upgrade to a 4-bit ALU.
- Implement using Verilog HDL.
- Add more arithmetic operations.
- Improve display functionality.

🏁 Conclusion

This project demonstrates the fundamental operation of a 2-bit ALU using digital logic ICs and multiplexers. It provides practical knowledge of combinational logic, arithmetic circuits and digital output display.

---

<p align="center">
  ⭐ <b>Designed and Developed as a Digital Electronics Project</b> ⭐
</p>
