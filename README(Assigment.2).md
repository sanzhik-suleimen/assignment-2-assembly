# Register Analyzer — NASM Assignment 2

This project demonstrates how 64-bit x86-64 registers, memory addressing, processor flags, and bitwise operations work in NASM.

## Requirements

- SASM
- NASM assembler
- GDB debugger
- 64-bit build mode

## How to run

1. Open `register_analyzer.asm` in SASM.
2. Choose NASM and 64-bit mode.
3. Click **Build** to compile the program.
4. Click **Debug** to start GDB.
5. Use `F10` for step-by-step execution and view the **Registers** window.

## What the program demonstrates

### 1. Register sizes

The program loads `0x123456789ABCDEF0` into `RAX` and then changes its smaller parts:

| Instruction | Expected RAX value |
|---|---|
| `mov rax, 0x123456789ABCDEF0` | `0x123456789ABCDEF0` |
| `mov al, 0x55` | `0x123456789ABCDE55` |
| `mov ax, 0x1122` | `0x123456789ABC1122` |
| `mov eax, 0xAABBCCDD` | `0x00000000AABBCCDD` |

It also shows special registers: `RIP`, `RSP`, and `EFLAGS`.

### 2. Memory addressing

The `numbers` array is accessed using direct, indirect, indexed, and offset addressing.

| Result variable | Expected value |
|---|---:|
| `first_direct` | 10 |
| `first_indirect` | 10 |
| `indexed_value` | 30 |
| `second_value` | 20 |
| `third_value` | 30 |
| `fifth_value` | 50 |

### 3. Processor flags

| Operation | Expected result | Expected flag |
|---|---|---|
| `25 - 25` | `RAX = 0` | `ZF = 1` |
| `3 - 5` | `AX = 0xFFFE` | `CF = 1`, `SF = 1` |
| `127 + 1` | `AL = 0x80` | `OF = 1` |

### 4. Bitwise operations

The program performs `AND`, `OR`, `XOR`, and `NOT` with byte values.

| Variable | Expected hexadecimal result |
|---|---|
| `and_result` | `0x0C` |
| `or_result` | `0x3F` |
| `xor_result` | `0x33` |
| `not_result` | `0xC3` |

## Useful GDB commands

```gdb
info registers
p/x $rax
p/x $eax
p/x $ax
p/x $ah
p/x $al
x/gd &first_direct
x/bx &and_result
```

## Screenshots for submission

1. `register-initial.png`
2. `register-al.png`
3. `register-ax.png`
4. `register-eax.png`
5. `special-registers.png`
6. `memory-addressing.png`
7. `flag-zf.png`
8. `flag-cf-sf.png`
9. `flag-of.png`
10. `bitwise-and.png`
11. `bitwise-or.png`
12. `bitwise-xor.png`
13. `bitwise-not.png`
I added screenshots file.

I used SASM with NASM and GDB Debug mode. First, I checked how changes to AL, AX, and EAX affect the full RAX register. Then I tested direct, indirect, indexed, and offset addressing with an array. The expected values were successfully obtained: 10, 10, 30, 20, 30, and 50. I used GPT for helping to write me report README and asking about debug. 
