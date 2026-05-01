# COMPUTER ORGANIZATION

## Module Overview

**Duration:** 3-4 days
**Prerequisites:** 01-digital-logic/
**Outcomes:**
- Explain the stored-program model
- Trace instruction execution end to end
- Connect ISA concepts to CPU datapaths

## Core Topics

### Von Neumann Architecture

- CPU, memory, and I/O share a common system view
- Stored-program concept explains how instructions and data coexist
- Fetch-decode-execute timing drives processor behavior

### Instruction Sets and Addressing

- RISC vs CISC tradeoffs shape encoding and decode complexity
- Addressing modes control how operands are located
- Instruction fields define opcode, registers, immediates, and branches

### Datapaths and Control

- ALU, register file, multiplexers, and control signals form the core datapath
- Single-cycle and multi-cycle designs trade simplicity for throughput
- Microcode and hardwired control implement the same architectural intent

## Practice

- Trace 10 instruction sequences through fetch, decode, execute, memory, and write-back
- Decode instruction fields from sample MIPS- and x86-style encodings
- Compare four addressing modes and identify when each is useful
- Map a simple arithmetic program onto registers and memory

## Lab

- Build a paper or spreadsheet model of a single-cycle CPU and annotate every signal path.

## Assessment

- You should be able to explain how one instruction reaches completion and identify the main CPU blocks involved.

## Next Step

- Continue with 03-cpu-architecture/
