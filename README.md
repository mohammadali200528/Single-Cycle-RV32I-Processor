# RV32I 32-bit Single-Cycle RISC-V Processor

A 32-bit RISC-V single-cycle processor implemented using **Logisim Evolution** and **Verilog/SystemVerilog** as part of a Computer Engineering project.

The project explores processor architecture, datapath design, instruction decoding, control logic, and hardware implementation through digital logic circuits and HDL.

<img width="1126" height="661" alt="rv 32i" src="https://github.com/user-attachments/assets/4a7b2202-0968-4e59-99b4-db146ffa3b00" />

---

## Project Overview

This project involves designing and implementing a simplified RV32I-based single-cycle processor.

The processor is designed to execute supported instructions through a single-cycle datapath. Its architecture consists of a program counter, instruction memory, register file, immediate generator, control unit, ALU, and data memory.

Two implementation approaches are included:

- **Logisim:** Digital logic circuit implementation.
- **Verilog/SystemVerilog:** HDL-based processor implementation.

## Features

- 32-bit processor architecture.
- Single-cycle datapath.
- 32 general-purpose registers.
- Instruction decoding and control signal generation.
- Arithmetic and logical operations.
- Load and store operations.
- Conditional branching.
- Jump and jump-register operations.
- Immediate generation for supported instruction formats.
- Modular hardware design.

## Supported Instructions

The current HDL implementation supports the following instruction groups:

| Instruction Type | Instructions |
|---|---|
| R-Type | ADD, SUB, AND, OR, XOR |
| I-Type | ADDI, ANDI, ORI |
| Load | LW |
| Store | SW |
| Branch | BEQ, BNE |
| Jump | JAL, JALR |
| Upper Immediate | LUI, AUIPC |

*This is the implemented instruction subset, not a claim of complete RV32I ISA compliance.*

## Processor Architecture

The processor consists of the following major hardware components:

### 1. Program Counter (PC)
Maintains the address of the current instruction and updates it based on the next instruction address.

### 2. Instruction Memory
Stores processor instructions and provides the instruction corresponding to the current PC.

### 3. Register File
Contains 32 registers, each 32 bits wide, with two read ports and one write port. Register x0 is maintained as zero.

### 4. Immediate Generator
Extracts and generates sign-extended or appropriately positioned immediate values for supported instruction formats.

### 5. Control Unit
Decodes instruction opcodes and generates the required control signals, including:

- RegWrite
- ALUSrc
- MemRead
- MemWrite
- MemToReg
- Branch
- Jump
- JALR
- AUIPC

### 6. ALU Control
Determines the operation to be performed by the ALU using the ALU operation signals and instruction function fields.

### 7. Arithmetic Logic Unit (ALU)
Performs the following operations:

- Addition
- Subtraction
- Bitwise AND
- Bitwise OR
- Bitwise XOR
- Pass B

### 8. Data Memory
Provides memory read and write functionality for load and store instructions.

### 9. Branch and Jump Logic
Calculates branch and jump targets and selects the next PC based on branch conditions and jump instructions.

---

## Repository Structure

```text
RV32I-Processor/
│
├── Logisim/
│   ├── rv32i.circ
│   ├── ALU.circ
│   ├── ALU Control.circ
│   ├── CU.circ
│   ├── Immediate Generation.circ
│   ├── JALR Target.circ
│   └── Register file.circ
│
├── Verilog/
│   └── design.sv
│
├── Testbench/
│   └── testbench.sv
│
│
└── README.md
```

## Simulation and Verification

A SystemVerilog testbench is provided to evaluate processor execution using two program-level test scenarios.

### Fibonacci Test

The testbench loads a Fibonacci instruction sequence into instruction memory.

- Executes the program for up to 60 clock cycles.
- Checks data memory location 0.
- Expected result: 55.

### Factorial Test

The testbench loads a factorial instruction sequence into instruction memory.

- Executes the program for up to 100 clock cycles.
- Checks data memory location 1.
- Expected result: 120.

The testbench displays the program counter, current instruction, and ALU result during execution.

**Note:** The expected values are testbench assertions. Actual PASS/FAIL results should be confirmed from simulator output.

## Running the Verilog Simulation

The project can be simulated using a SystemVerilog-compatible simulator.

### Using Icarus Verilog

1. Install Icarus Verilog.
2. Open a terminal in the directory containing `design.sv` and `testbench.sv`.
3. Compile the source files:

```bash
iverilog -g2012 -s testbench -o rv32i_sim design.sv testbench.sv
```

4. Run the simulation:

```bash
vvp rv32i_sim
```

5. Review the terminal output for the Fibonacci and Factorial test results.

### Using EDA Playground

1. Open https://www.edaplayground.com/
2. Select SystemVerilog as the language.
3. Paste the contents of `design.sv` into the Design pane.
4. Paste the contents of `testbench.sv` into the Testbench pane.
5. Select a compatible simulator.
6. Run the simulation.
7. Review the console output.

## Tools and Technologies

- Logisim Evolution
- Verilog
- SystemVerilog
- EDA Playground
- Icarus Verilog (optional local simulator)
- Digital Logic Design
- RISC-V ISA

## Learning Outcomes

Through this project, I explored:

- RISC-V instruction set architecture.
- Single-cycle processor organization.
- Datapath and control unit design.
- Instruction decoding and execution.
- Register file architecture.
- ALU design and operation selection.
- Hardware description using Verilog/SystemVerilog.
- Digital circuit implementation and modular design.
- Processor simulation and verification.

## Future Improvements

Potential future extensions include:

- Implementing additional RV32I instructions.
- Improving instruction and data memory interfaces.
- Expanding processor verification with more test cases.
- Implementing a pipelined RISC-V processor.
- FPGA implementation and hardware testing.

## Author

**Muhammad Ali**

Computer Engineering Student

Interested in Computer Architecture, Digital Design, RTL Development, FPGA and ASIC Design.

---

*This project is an educational implementation intended to develop practical understanding of processor architecture and hardware design.*
