# Day 1 - Introduction to RISC-V ISA and GNU Compiler Toolchain

Day 1 focuses on understanding the RISC-V instruction set and how a C program is compiled, disassembled and simulated.

In this session, I worked with a C program that adds the numbers from 1 to N, the RISC-V GCC compiler, and the Spike simulator.

## Index
1. [Objective](#1-objective)
2. [C Program Compilation](#2-c-program-compilation)
3. [RISC-V Compilation and Disassembly](#3-risc-v-compilation-and-disassembly)
4. [Spike Simulation and Debugging](#4-spike-simulation-and-debugging)
5. [Signed and Unsigned Integers](#5-signed-and-unsigned-integers)
6. [Overall Learning](#6-overall-learning)
7. [Conclusion](#7-conclusion)

## 1. Objective
The main objective of Day 1 was to understand how a C program is converted into RISC-V instructions and executed.

The main concepts covered were:

- RISC-V Instruction Set Architecture
- GNU compiler toolchain
- Disassembly using objdump
- Spike simulation and debugging
- Signed and unsigned number representation

## 2. C Program Compilation
### What I did
I wrote a C program to find the sum of numbers from 1 to N and verified it using the native GCC compiler.

```bash
gcc sum1ton.c -o sum1ton
./sum1ton
```

### Result
![C Program Output](ADD_IMAGE_NAME.png)

## 3. RISC-V Compilation and Disassembly
### What I did
I compiled the same program for RISC-V and examined the generated assembly instructions.

```bash
riscv-none-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
riscv-none-elf-objdump -d sum1ton.o | less
```

I compared the output of the `-O1` and `-Ofast` optimization options.

### O1 Result
![O1 Disassembly](ADD_IMAGE_NAME.png)

### Ofast Result
![Ofast Disassembly](ADD_IMAGE_NAME.png)

## 4. Spike Simulation and Debugging
### What I did
I ran the compiled program on Spike and used debug mode to step through instructions and check register values.

```bash
spike /usr/local/bin/pk sum1ton.o
spike -d /usr/local/bin/pk sum1ton.o
```

### Result
![Spike Output](ADD_IMAGE_NAME.png)

## 5. Signed and Unsigned Integers
### What I did
I studied the range of 64-bit numbers and how negative numbers are stored using two's complement.

- Unsigned range: 0 to 2^64 - 1
- Signed range: -2^63 to 2^63 - 1

### Result
![Signed and Unsigned Output](ADD_IMAGE_NAME.png)

## 6. Overall Learning
Through the Day 1 experiments, I understood the following:

- How a C program is compiled for RISC-V.
- How objdump shows the assembly instructions.
- How optimization options can change the generated instructions.
- How Spike simulates and debugs a RISC-V program.
- How signed and unsigned integers are represented.

## 7. Conclusion
Day 1 provided a basic understanding of the RISC-V software flow, from writing a C program to running it on a simulator.
