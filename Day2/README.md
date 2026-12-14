# Day 2 - ABI Function Calls and RISC-V Verification Flow

Day 2 focuses on the Application Binary Interface (ABI) and on running a RISC-V program on a processor core.

In this session, I called an assembly function from a C program, simulated it using Spike and ran the program on the PicoRV32 core using Icarus Verilog.

## Index
1. [Objective](#1-objective)
2. [C Program](#2-c-program)
3. [Assembly Function](#3-assembly-function)
4. [Spike Simulation](#4-spike-simulation)
5. [Disassembly](#5-disassembly)
6. [Running on PicoRV32](#6-running-on-picorv32)
7. [Overall Learning](#7-overall-learning)
8. [Conclusion](#8-conclusion)
   

## 1. Objective
The main objective of Day 2 was to understand how a C program passes values to an assembly function through registers.

The main concepts covered were:

- Application Binary Interface (ABI)
- Argument and return registers
- Assembly function calls from C
- Spike simulation and disassembly
- PicoRV32 RTL simulation

## 2. C Program
### What I did
I wrote `1to9_custom.c`, which calls an external `load` function to find the sum of numbers from 1 to 9.

### Code
![C program in editor](1t09%20customs.c.png)

![C program in terminal](1to9%20customs.png)

## 3. Assembly Function
### What I did
I wrote `load.S`, which adds the numbers in a loop. The arguments arrive in registers `a0` and `a1`, and the result is returned in `a0`.

![Assembly code](loads.png)

## 4. Spike Simulation
### What I did
I compiled both files together and ran the program on Spike.

```bash
riscv-none-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
spike /usr/local/bin/pk 1to9_custom.o
```

### Result
The output was `Sum of number from 1 to 9 is 45`.

![Spike output](output%201t09customss.png)

## 5. Disassembly
### What I did
I used objdump to check how `main` calls the `load` function.

```bash
riscv-none-elf-objdump -d 1to9_custom.o | less
```

### Result
![Disassembly](output%201to9%20codes.png)

## 6. Running on PicoRV32
### What I did
I ran the program on PicoRV32, a small RISC-V processor core written in Verilog. The script compiles the program for `rv32im`, converts it into a hex file and simulates it using Icarus Verilog.

### PicoRV32 Core
![PicoRV32](picorv32.png)

### Testbench
![Testbench](testbenchs.v.png)

### Script
![rv32im script](rv32im.png)

The compiler on my system is named `riscv-none-elf-gcc`, so I made a copy of the script with this name.

```bash
sed 's/riscv64-unknown-elf-/riscv-none-elf-/g' rv32im.sh > rv32im_fixed.sh
bash rv32im_fixed.sh
```

### Result
The simulation printed `Sum of number from 1 to 2 is 3`, followed by `TRAP`.

![PicoRV32 output](rv32ims.png)

## 7. Overall Learning
Through the Day 2 experiments, I understood the following:

- How arguments are passed through ABI registers.
- How a C program calls an assembly function.
- How objdump shows the function call.
- How a program is converted into a hex file.
- How a RISC-V core runs the program in simulation.

## 8. Conclusion
Day 2 provided a better understanding of the connection between C code, assembly code and processor hardware.
