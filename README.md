# Assignment 1: Numeric Data Inspector

## A. Project Overview

This assignment focuses on assembly programming, data representation, and NASM syntax.

The main purpose is to understand how the CPU works with registers, memory, and different integer sizes.

The project includes data declaration, data transfer, arithmetic operations, and result verification using the SASM debugger.

## B. Environment and Program Structure

The development environment is SASM IDE with the NASM assembler, x86-64 architecture, and Intel syntax.

**SASM environment configuration**
![SASM settings](docs/screenshots/1_settings_sasm.png)

The .data section stores initialized variables, the .bss section reserves memory for results, and the .text section contains instructions.

The global main directive makes the main label available to the linker. The main label marks where our program code starts.

Registers temporarily hold values inside the CPU, while memory stores variables and calculation results.

## C. Data Representation

The db directive defines 1 byte (8 bits), dw defines 2 bytes (16 bits), dd defines 4 bytes (32 bits), and dq defines 8 bytes (64 bits). The first_number, second_number, and signed_number variables each occupy 8 bytes.

The value 42 is represented as 00101010 in binary and 0x2A in hexadecimal. The value 4660 is represented as 0001001000110100 in binary and 0x1234 in hexadecimal.

Signed integers can represent positive and negative numbers. Negative integers use two's complement. For example, -29 is represented as 0xFFFFFFFFFFFFFFE3 in 64-bit hexadecimal.

The x86-64 architecture uses little-endian byte ordering. Therefore, qword_value (0x1122334455667788) is stored in memory as 88 77 66 55 44 33 22 11.

**Little-endian representation**
![Little-endian](docs/screenshots/9_little-endian.png)

## D. Implementation and Results

MOV copies values between registers and memory. MOVZX loads smaller unsigned values into larger registers by filling the remaining upper bits with zeros.

ADD performs addition, SUB performs subtraction, IMUL performs multiplication, and DIV performs unsigned division.

All actual results match the expected results. Register and memory values were checked using the SASM debugger.
![Arithmetic and memory results](docs/screenshots/8_arithmetic_and_memory_results.png)

**Byte zero extension**
![Byte zero extension](docs/screenshots/3_byte_zero_extension.png)

**Word zero extension**
![Word zero extension](docs/screenshots/4_word_zero_extension.png)

**Doubleword data transfer**
![Doubleword data transfer](docs/screenshots/5_dword_mov.png)

**Quadword data transfer**
![Quadword data transfer](docs/screenshots/6_qword_mov.png)

**Division: quotient and remainder**
![Division](docs/screenshots/7_division.png)

**Arithmetic operations and memory results**
![Arithmetic and memory results](docs/screenshots/8_arithmetic_and_memory_results.png)


## E. Instructions to Assemble and Run

Open the src/numeric_inspector.asm file in SASM.

Go to Settings and select NASM as the assembler and x64 as the architecture.

Press Ctrl + F9 to assemble the program or F9 to assemble and run it.

**Successful program execution**
![Successful execution](docs/screenshots/2_successful_execution.png)

Press F5 to start debugging, Ctrl + R to view registers, and F10 to execute instructions step by step.

## F. Reflection

During this assignment, I learned that Assembly is a low-level programming language and understood how it works with the CPU and memory. I learned how to declare variables in the .data section, reserve memory in the .bss section, and write instructions in the .text section. I also understood the purpose of global main and how registers such as RAX, RCX, and RDX are used to transfer data and perform calculations. I learned how to perform addition, subtraction, multiplication, and division and store their results in memory.

Since this was my first experience with Assembly, I did not know how to start writing code or how to work with SASM. I used AI tools such as ChatGPT and Claude to help me understand Assembly syntax, program structure, and the purpose of different instructions. At first, it was difficult for me to understand register sizes and the difference between MOV and MOVZX. I also did not understand why we used EAX to load the doubleword value and then RAX to store it. Later, I learned that writing a value to EAX automatically fills the upper 32 bits of RAX with zeros. These AI tools also helped me understand binary and hexadecimal representation, two's complement, little-endian byte ordering, and how to use the SASM debugger. With their help, I was able to write a complete program and understand how its instructions work by checking the results step by step. Compared to C++, which I studied before, Assembly requires more attention to registers, memory, and data sizes. Overall, this assignment helped me understand how a program works at a lower level.

## G. Theory Questions

1. Binary uses 0 and 1. Decimal uses digits from 0 to 9. Hexadecimal uses digits from 0 to 9 and letters from A to F.

2. Decimal: 42, Binary: 00101010, Hexadecimal: 0x2A.

3. A byte contains 8 bits, a word contains 16 bits, a doubleword contains 32 bits, and a quadword contains 64 bits.

4. Signed integers can represent negative and positive numbers and zero. Unsigned integers can represent only positive numbers and zero.

5. To represent a negative number, we invert all bits of its positive binary value and add 1.

6. x86-64 uses little-endian, which stores the least significant byte at the lowest memory address. This makes it possible to access the lower part of a number from the same starting address. In my program, 0x1122334455667788 is stored as 88 77 66 55 44 33 22 11.

7. Registers are small and fast storage locations inside the CPU. Memory stores variables and results at specific addresses.

8. MOVZX loads a smaller value into a larger register and fills the upper bits with zeros.

9. MOV copies data, while MOVZX copies smaller data into a larger register and fills the upper bits with zeros.

10. The instruction pointer stores the address of the next instruction. General-purpose registers hold values and are used for calculations and data transfer.
