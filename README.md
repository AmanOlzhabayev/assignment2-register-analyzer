# Assignment 2 – Register and Memory Operations Analyzer

## A. Project Overview

This project demonstrates how registers, memory addressing, processor flags, and bitwise operations work in x86-64 Assembly.

The program was developed using NASM and SASM. The main purpose is to understand how the processor stores data, accesses memory, and performs arithmetic and logical operations.

The program includes:

- General-purpose register operations
- Register size relationships
- Memory addressing modes
- Processor flag experiments
- AND, OR, XOR, and NOT operations
- Register and memory verification using the debugger

## B. Register Organization

### General-Purpose Registers

General-purpose registers are used to store data, perform calculations, and work with memory addresses.

| Register | Purpose |
|---|---|
| RAX | Arithmetic operations and results |
| RBX | Data storage and base addresses |
| RCX | Counters and array indexes |
| RDX | Additional data storage |

### Initial Register Assignment

The following values are declared in the data section and loaded into registers.

| Variable | Value | Register |
|---|---|---|
| value_a | 100 | RAX |
| value_b | 250 | RBX |
| value_c | 500 | RCX |
| byte_data | 0x3A | AL |
| word_data | 0x1234 | DX |

### Register Sizes and Relationships

| 64-bit | 32-bit | 16-bit | High 8-bit | Low 8-bit |
|---|---|---|---|---|
| RAX | EAX | AX | AH | AL |
| RBX | EBX | BX | BH | BL |
| RCX | ECX | CX | CH | CL |
| RDX | EDX | DX | DH | DL |

Smaller registers are parts of larger registers. Changing AL modifies only the lowest 8 bits of RAX. Changing AX modifies the lowest 16 bits.

Writing to EAX automatically clears the upper 32 bits of RAX because of the x86-64 architecture.

### Register Experiment

| Instruction | RAX Value |
|---|---|
| mov rax, 0x123456789ABCDEF0 | 0x123456789ABCDEF0 |
| mov al, 0x55 | 0x123456789ABCDE55 |
| mov ax, 0x1122 | 0x123456789ABC1122 |
| mov eax, 0xAABBCCDD | 0x00000000AABBCCDD |

Initial RAX value:

![Initial RAX](docs/screenshots/register_initial.png)

AL modification:

![AL modification](docs/screenshots/register_al.png)

AX modification:

![AX modification](docs/screenshots/register_ax.png)

EAX modification:

![EAX modification](docs/screenshots/register_eax.png)

### Special-Purpose and Segment Registers

| Register | Description |
|---|---|
| RIP | Points to the next instruction |
| RFLAGS | Stores processor flags |
| RSP | Points to the top of the stack |
| RBP | Provides a reference for the stack frame |
| CS | Code segment register |
| DS | Data segment register |
| SS | Stack segment register |
| ES | Extra segment register |

RIP changes as the processor executes instructions. RSP is used to manage the stack. RFLAGS provides information about arithmetic and logical operations.

Segment registers were studied but were not modified in the program.

![Special registers](docs/screenshots/special_registers.png)

## C. Addressing Modes

Addressing modes define how the processor accesses data.

### Register Addressing

    mov rax, rbx

This instruction copies the value from RBX to RAX. RBX is the source and RAX is the destination.

### Immediate Addressing

    mov rcx, 100
    mov rdx, 0x1234

Immediate addressing uses a constant value directly in the instruction. The constants are the source operands, and RCX and RDX are the destination operands.

### Direct Memory Addressing

    mov rax, [numbers]

The processor accesses the first array element using its memory label.

Result: 10.

![Direct addressing](docs/screenshots/direct_addressing.png)

### Register Indirect Addressing

    lea rbx, [numbers]
    mov rax, [rbx]

LEA loads the address of the array into RBX. MOV reads the value stored at that address.

Result: 10.

![Indirect addressing](docs/screenshots/indirect_addressing.png)

### Based-Indexed Addressing

    mov rcx, 2
    mov rax, [rbx + rcx*8]

RBX contains the base address, RCX contains the index, and 8 is the scale.

Each array element occupies 8 bytes because it is a 64-bit integer.

Result: 30.

![Indexed addressing](docs/screenshots/indexed_addressing.png)

### Displacement Addressing

    mov rax, [rbx + 8]

The displacement is added to the base address to access the second array element.

Result: 20.

![Displacement addressing](docs/screenshots/displacement_addressing.png)

### Effective Address Calculation

Effective address = Base + Index * Scale + Displacement

- Base: starting memory address
- Index: position of an element
- Scale: multiplier used for the index
- Displacement: additional byte offset

The array contains five elements:

    numbers dq 10, 20, 30, 40, 50

| Memory Variable | Expected Result |
|---|---|
| direct_result | 10 |
| indirect_result | 10 |
| indexed_result | 30 |
| second_result | 20 |
| third_result | 30 |
| fifth_result | 50 |

The fifth element is accessed using a base address, a scaled index, and an additional displacement.

## D. Processor Flags

Processor flags provide information about the result of an operation.

| Flag | Name | Description |
|---|---|---|
| ZF | Zero Flag | Set when the result is zero |
| CF | Carry Flag | Indicates unsigned carry or borrow |
| SF | Sign Flag | Shows the highest bit of the result |
| OF | Overflow Flag | Indicates signed arithmetic overflow |

### Zero Flag Experiment

    mov rax, 25
    sub rax, 25

The result is zero, so ZF becomes 1.

![Zero Flag](docs/screenshots/zero_flag.png)

### Carry Flag and Sign Flag Experiment

    mov ax, 3
    sub ax, 5

The result is 0xFFFE, which represents -2 as a signed 16-bit integer.

CF becomes 1 because unsigned subtraction requires a borrow. SF becomes 1 because the highest bit is set.

![Carry and Sign Flags](docs/screenshots/carry_sign_flags.png)

### Overflow Flag Experiment

    mov al, 127
    add al, 1

The maximum signed 8-bit value is 127. Adding 1 produces 0x80, which represents -128 in signed 8-bit format.

OF and SF become 1.

![Overflow Flag](docs/screenshots/overflow_flag.png)

### Flag Analysis

| Operation | Result | ZF | CF | SF | OF |
|---|---|---|---|---|---|
| 25 - 25 | 0 | 1 | 0 | 0 | 0 |
| 3 - 5 (16-bit) | 0xFFFE | 0 | 1 | 1 | 0 |
| 127 + 1 (8-bit) | 0x80 | 0 | 0 | 1 | 1 |

CF is related to unsigned arithmetic, while OF is related to signed arithmetic.

MOV does not change arithmetic flags, so the flags can be inspected before the next arithmetic or logical operation.

## E. Bitwise Operations

Bitwise operations work with individual bits.

The program uses two 8-bit values:

- bit_a = 0x3C = 00111100
- bit_b = 0x0F = 00001111

### AND Operation

AND returns 1 when both corresponding bits are 1.

    00111100
    00001111
    --------
    00001100

Result: 0x0C.

Bits 2 and 3 remain set, counting from bit 0.

![AND operation](docs/screenshots/and_operation.png)

### OR Operation

OR returns 1 when at least one corresponding bit is 1.

    00111100
    00001111
    --------
    00111111

Result: 0x3F.

Bits 0 through 5 are set.

![OR operation](docs/screenshots/or_operation.png)

### XOR Operation

XOR returns 1 when the corresponding bits are different.

    00111100
    00001111
    --------
    00110011

Result: 0x33.

Bits 0, 1, 4, and 5 are different.

![XOR operation](docs/screenshots/xor_operation.png)

### NOT Operation

NOT changes every 0 to 1 and every 1 to 0.

    00111100
    --------
    11000011

Result: 0xC3.

NOT does not modify processor flags because the instruction is defined to leave them unchanged.

![NOT operation](docs/screenshots/not_operation.png)

### Bitwise Operations Results

| Operation | Operand A | Operand B | Hex Result | Binary Result |
|---|---|---|---|---|
| AND | 0x3C | 0x0F | 0x0C | 00001100 |
| OR | 0x3C | 0x0F | 0x3F | 00111111 |
| XOR | 0x3C | 0x0F | 0x33 | 00110011 |
| NOT | 0x3C | - | 0xC3 | 11000011 |

AND, OR, and XOR update ZF, SF, and PF and clear CF and OF. NOT leaves the flags unchanged.

### Memory Verification

The calculated results are stored in separate memory variables.

| Variable | Expected Value |
|---|---|
| direct_result | 10 |
| indirect_result | 10 |
| indexed_result | 30 |
| second_result | 20 |
| third_result | 30 |
| fifth_result | 50 |
| zero_result | 0 |
| carry_result | 0xFFFE |
| overflow_result | 0x80 |
| and_result | 0x0C |
| or_result | 0x3F |
| xor_result | 0x33 |
| not_result | 0xC3 |

The SASM memory window is used to inspect the stored values.

The correct memory size is important:

- b: 1 byte
- w: 2 bytes
- d: 4 bytes
- q: 8 bytes

![Memory verification](docs/screenshots/memory_results.png)

## F. Instructions to Compile and Run

### Environment

- Operating system: Windows
- Architecture: x86-64
- Assembler: NASM
- IDE: SASM
- Debugger: GDB

### Source File

    src/register_analyzer.asm

### Running the Program

1. Open SASM.
2. Open Settings.
3. Select NASM as the assembler.
4. Select x64 mode.
5. Open register_analyzer.asm.
6. Build and run the program.
7. Set breakpoints on important instructions.
8. Start the debugger.
9. Use Step Over to execute instructions.
10. Inspect registers, flags, and memory.

The program does not print text to the console because its main purpose is to demonstrate processor and memory operations using the debugger.

## G. Reflection
In this assignment, I learned how registers, addressing modes, and processor flags work. I also understood how AND, OR, XOR, and NOT change individual bits.

The hardest part for me was working with the SASM debugger. At first, I got incorrect values in the memory window because I used the wrong data size. After changing the settings, I was able to see the correct results.
