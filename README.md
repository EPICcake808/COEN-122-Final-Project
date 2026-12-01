# 32-bit pipelined CPU in Verilog

We designed and implemented a 32-bit processor with a custom instruction set for Santa Clara University’s COEN 122 computer architecture course in Winter 2022. The included program sums an array of signed integers, giving a concrete example of how the processor handles memory loads, arithmetic, and conditional branches.

## How the array sum works

The five initial values in data memory are `1, -4, 6, 0, 5`. The program clears register `x4` to hold the running total. Each iteration loads the next value into `x6`, adds it to `x4`, and advances the address in `x2`. After all five values, the expected sum in `x4` is **8**.

The instruction sequence also shows how timing matters in a pipeline. Two `NOP` instructions separate `LD x6, x2` from the `ADD` that reads `x6`, giving the load time to write its result back to the register file. [Program and initial memory contents](https://github.com/EPICcake808/COEN-122-Final-Project/blob/main/COEN-122-Final-Project-newstages/LogicBlock/logicblock.v)

## Processor design

| Pipeline stage | What it does |
|---|---|
| Instruction fetch | Selects the next program counter value and reads the instruction at that address. |
| Instruction decode | Decodes the opcode, reads operands from the 64-register file, and generates immediate values and control signals. |
| Execute and memory | Performs arithmetic in the 32-bit ALU and accesses data memory for loads and stores. |
| Write-back | Selects either the ALU result or a value loaded from memory and sends it to the destination register. |

The top-level `cpu.v` connects the four stages. The `Pipeline` directory contains the individual stage modules and their testbenches. [Top-level Verilog](https://github.com/EPICcake808/COEN-122-Final-Project/blob/main/COEN-122-Final-Project-newstages/cpu.v) · [Pipeline source and testbenches](https://github.com/EPICcake808/COEN-122-Final-Project/tree/main/COEN-122-Final-Project-newstages/Pipeline)

The array-sum loop illustrates how an instruction moves through the pipeline. When the CPU decodes `ADD x4, x4, x6`, it records `x4` as the destination and carries that register number through the execute/memory stage. By the time the sum reaches write-back, the decoder is already reading a later instruction. Carrying the destination forward lets the CPU write the sum to `x4`. [Pipeline registers](https://github.com/EPICcake808/COEN-122-Final-Project/blob/main/COEN-122-Final-Project-newstages/Buffer/buffer.v) · [Register-file wiring](https://github.com/EPICcake808/COEN-122-Final-Project/blob/main/COEN-122-Final-Project-newstages/Pipeline/id.v#L57)

## Team

Ian Ohari, Collin Paiz, and Samantha Yanovsky designed the processor together. [Project write-up](https://epiccake808.github.io/projects/cpu.html)
