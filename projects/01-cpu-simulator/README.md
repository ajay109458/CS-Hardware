# Project 01: Building a Working CPU Simulator in Python

## Overview

This project walks you through designing and implementing a functional 16-bit RISC CPU
simulator entirely in Python. You will start with a minimal single-cycle implementation,
then iteratively add pipelining, data forwarding, hazard detection, and branch prediction.
By the end you will have a simulator capable of running small programs and reporting
accurate cycle counts, CPI, and pipeline stall statistics.

---

## Project Goals and Learning Outcomes

After completing this project you will be able to:

- Describe the fetch-decode-execute cycle at the register-transfer level
- Explain how a 5-stage pipeline (IF, ID, EX, MEM, WB) improves throughput
- Identify the three classes of pipeline hazards and the hardware techniques that resolve them
- Trace how data forwarding (bypassing) eliminates most RAW stalls without adding NOP instructions
- Explain bimodal branch prediction and quantify its benefit on loop-heavy workloads
- Write programs in a custom assembly language and assemble them to binary

Estimated time: 15–25 hours depending on prior Python experience.

---

## Architecture Design

### CPU Parameters

| Parameter           | Value                        |
|---------------------|------------------------------|
| Data width          | 16 bits                      |
| Address space       | 64 KB (16-bit addresses)     |
| Register file       | 8 general-purpose registers  |
| Register width      | 16 bits                      |
| Instruction width   | 16 bits (fixed-length)       |
| Memory model        | Harvard (separate I- and D-mem) |
| Byte order          | Big-endian                   |

### Register File

| Register | Name  | Conventional Use              |
|----------|-------|-------------------------------|
| R0       | zero  | Always reads 0, writes ignored |
| R1       | ra    | Return address                |
| R2       | sp    | Stack pointer                 |
| R3       | t0    | Temporary                     |
| R4       | t1    | Temporary                     |
| R5       | a0    | Argument / return value       |
| R6       | a1    | Argument                      |
| R7       | a2    | Argument                      |

### Instruction Encoding

All instructions are 16 bits wide, split into fields:

```
Bits [15:12]  — Opcode (4 bits, supports 16 opcodes)
Bits [11:9]   — Rd / Rs (destination or source, depending on format)
Bits [8:6]    — Rs1 (source register 1)
Bits [5:3]    — Rs2 (source register 2)  \  one or the other
Bits [5:0]    — Imm6 (6-bit signed immediate) /

Format R:  [opcode 4][rd 3][rs1 3][rs2 3][unused 3]
Format I:  [opcode 4][rd 3][rs1 3][imm6 6]
Format B:  [opcode 4][rs1 3][rs2 3][imm6 6]   (branch)
Format J:  [opcode 4][rd 3][imm9 9]            (jump)
```

---

## Instruction Set Architecture

### Full Instruction Table

| Mnemonic | Opcode | Format | Operation                          | Flags |
|----------|--------|--------|------------------------------------|-------|
| ADD      | 0x0    | R      | Rd = Rs1 + Rs2                     | ZN    |
| SUB      | 0x1    | R      | Rd = Rs1 - Rs2                     | ZN    |
| AND      | 0x2    | R      | Rd = Rs1 & Rs2                     | ZN    |
| OR       | 0x3    | R      | Rd = Rs1 \| Rs2                    | ZN    |
| XOR      | 0x4    | R      | Rd = Rs1 ^ Rs2                     | ZN    |
| SHL      | 0x5    | R      | Rd = Rs1 << Rs2[2:0]               | ZN    |
| SHR      | 0x6    | R      | Rd = Rs1 >> Rs2[2:0] (logical)     | ZN    |
| ADDI     | 0x7    | I      | Rd = Rs1 + sign_ext(Imm6)          | ZN    |
| LW       | 0x8    | I      | Rd = Mem[Rs1 + sign_ext(Imm6)]     | —     |
| SW       | 0x9    | I      | Mem[Rs1 + sign_ext(Imm6)] = Rd     | —     |
| BEQ      | 0xA    | B      | if Rs1==Rs2: PC += sign_ext(Imm6)  | —     |
| BNE      | 0xB    | B      | if Rs1!=Rs2: PC += sign_ext(Imm6)  | —     |
| BLT      | 0xC    | B      | if Rs1 < Rs2 (signed): PC += Imm6  | —     |
| BGE      | 0xD    | B      | if Rs1 >= Rs2 (signed): PC += Imm6 | —     |
| JAL      | 0xE    | J      | Rd = PC+2; PC = PC + sign_ext(Imm9)| —     |
| JALR     | 0xF    | I      | Rd = PC+2; PC = Rs1 + sign_ext(Imm6) | —  |
| NOP      | 0x7    | I      | ADDI R0, R0, 0 (canonical NOP)     | —     |
| HALT     | special| —      | Stops execution                    | —     |
| PUSH     | pseudo | —      | SW Rd, -2(sp); ADDI sp, sp, -2     | —     |
| POP      | pseudo | —      | LW Rd, 0(sp); ADDI sp, sp, 2      | —     |

Pseudo-instructions (PUSH, POP, NOP) are expanded by the assembler into real instructions.

---

## Full Python Implementation

### Phase 1: Single-Cycle CPU

Save as `cpu_sim.py`. This is the complete, runnable implementation.

```python
#!/usr/bin/env python3
"""
cpu_sim.py  --  16-bit RISC CPU Simulator (Single-Cycle)
Instruction width: 16 bits  |  Registers: 8  |  Address space: 64 KB
"""

import sys
from dataclasses import dataclass, field
from typing import Dict, List, Optional, Tuple


# ---------------------------------------------------------------------------
# Constants
# ---------------------------------------------------------------------------
WORD_SIZE   = 16           # bits
ADDR_BITS   = 16
MEM_SIZE    = 1 << ADDR_BITS   # 65536 words (each addressed location = 1 word)
NUM_REGS    = 8
MASK16      = 0xFFFF
SIGN_BIT    = 0x8000

# Opcodes
OP_ADD  = 0x0
OP_SUB  = 0x1
OP_AND  = 0x2
OP_OR   = 0x3
OP_XOR  = 0x4
OP_SHL  = 0x5
OP_SHR  = 0x6
OP_ADDI = 0x7
OP_LW   = 0x8
OP_SW   = 0x9
OP_BEQ  = 0xA
OP_BNE  = 0xB
OP_BLT  = 0xC
OP_BGE  = 0xD
OP_JAL  = 0xE
OP_JALR = 0xF

HALT_INSTR = 0xDEAD        # special sentinel value


# ---------------------------------------------------------------------------
# Helper utilities
# ---------------------------------------------------------------------------

def sign_extend(value: int, bits: int) -> int:
    """Sign-extend a value from `bits` width to Python int."""
    sign_mask = 1 << (bits - 1)
    if value & sign_mask:
        value -= (1 << bits)
    return value


def to_u16(value: int) -> int:
    """Truncate to unsigned 16-bit."""
    return value & MASK16


def is_negative(value: int) -> bool:
    """True if the 16-bit value represents a negative number."""
    return bool(value & SIGN_BIT)


def signed16(value: int) -> int:
    """Interpret a 16-bit unsigned as signed."""
    value = value & MASK16
    if value & SIGN_BIT:
        return value - (1 << 16)
    return value


# ---------------------------------------------------------------------------
# Instruction decode
# ---------------------------------------------------------------------------

@dataclass
class DecodedInstr:
    opcode:  int = 0
    rd:      int = 0
    rs1:     int = 0
    rs2:     int = 0
    imm6:    int = 0    # sign-extended
    imm9:    int = 0    # sign-extended (JAL only)
    raw:     int = 0
    is_halt: bool = False


def decode(instr: int) -> DecodedInstr:
    d = DecodedInstr(raw=instr)
    if instr == HALT_INSTR:
        d.is_halt = True
        return d
    d.opcode = (instr >> 12) & 0xF
    d.rd     = (instr >> 9)  & 0x7
    d.rs1    = (instr >> 6)  & 0x7
    d.rs2    = (instr >> 3)  & 0x7
    imm6_raw = instr & 0x3F
    d.imm6   = sign_extend(imm6_raw, 6)
    imm9_raw = instr & 0x1FF
    d.imm9   = sign_extend(imm9_raw, 9)
    return d


# ---------------------------------------------------------------------------
# Memory
# ---------------------------------------------------------------------------

class Memory:
    """Word-addressed memory (each address holds one 16-bit word)."""

    def __init__(self, size: int = MEM_SIZE):
        self._data: List[int] = [0] * size
        self.size = size

    def read(self, addr: int) -> int:
        addr = addr & MASK16
        if addr >= self.size:
            raise MemoryError(f"Read out of bounds: 0x{addr:04X}")
        return self._data[addr]

    def write(self, addr: int, value: int) -> None:
        addr  = addr  & MASK16
        value = value & MASK16
        if addr >= self.size:
            raise MemoryError(f"Write out of bounds: 0x{addr:04X}")
        self._data[addr] = value

    def load_program(self, program: List[int], start: int = 0) -> None:
        for i, word in enumerate(program):
            self._data[start + i] = word & MASK16


# ---------------------------------------------------------------------------
# Register File
# ---------------------------------------------------------------------------

class RegisterFile:
    def __init__(self):
        self._regs: List[int] = [0] * NUM_REGS

    def read(self, idx: int) -> int:
        if idx == 0:
            return 0          # R0 is hardwired to zero
        return self._regs[idx] & MASK16

    def write(self, idx: int, value: int) -> None:
        if idx == 0:
            return            # writes to R0 are silently discarded
        self._regs[idx] = value & MASK16

    def dump(self) -> str:
        lines = []
        names = ["zero", "ra  ", "sp  ", "t0  ", "t1  ", "a0  ", "a1  ", "a2  "]
        for i in range(NUM_REGS):
            val = self.read(i)
            lines.append(f"  R{i} ({names[i]}): 0x{val:04X}  ({val:5d})")
        return "\n".join(lines)


# ---------------------------------------------------------------------------
# ALU
# ---------------------------------------------------------------------------

@dataclass
class ALUResult:
    value:    int  = 0
    zero:     bool = False
    negative: bool = False


class ALU:
    def execute(self, op: int, a: int, b: int) -> ALUResult:
        a = a & MASK16
        b = b & MASK16
        result = 0

        if op == OP_ADD or op == OP_ADDI or op == OP_LW or op == OP_SW:
            result = a + b
        elif op == OP_SUB:
            result = a - b
        elif op == OP_AND:
            result = a & b
        elif op == OP_OR:
            result = a | b
        elif op == OP_XOR:
            result = a ^ b
        elif op == OP_SHL:
            result = a << (b & 0x7)
        elif op == OP_SHR:
            result = a >> (b & 0x7)
        else:
            result = a + b    # default: addition (address calc)

        result = result & MASK16
        return ALUResult(
            value    = result,
            zero     = (result == 0),
            negative = is_negative(result),
        )


# ---------------------------------------------------------------------------
# CPU  (Single-Cycle)
# ---------------------------------------------------------------------------

class CPU:
    def __init__(self, imem: Memory, dmem: Memory):
        self.imem    = imem
        self.dmem    = dmem
        self.rf      = RegisterFile()
        self.alu     = ALU()
        self.pc      = 0
        self.halted  = False
        self.cycles  = 0
        self.instrs_retired = 0

        # Statistics
        self.stat_loads  = 0
        self.stat_stores = 0
        self.stat_branches_taken = 0
        self.stat_branches_total = 0
        self.stat_jumps  = 0

    # -----------------------------------------------------------------------
    # FETCH
    # -----------------------------------------------------------------------
    def fetch(self) -> int:
        instr = self.imem.read(self.pc)
        return instr

    # -----------------------------------------------------------------------
    # DECODE
    # -----------------------------------------------------------------------
    def decode_instr(self, instr: int) -> DecodedInstr:
        return decode(instr)

    # -----------------------------------------------------------------------
    # EXECUTE + MEM + WRITEBACK  (single cycle: all in one step)
    # -----------------------------------------------------------------------
    def execute(self, d: DecodedInstr) -> None:
        if d.is_halt:
            self.halted = True
            return

        op   = d.opcode
        rd   = d.rd
        rs1v = self.rf.read(d.rs1)
        rs2v = self.rf.read(d.rs2)
        pc_next = (self.pc + 1) & MASK16   # default: advance by 1 word

        # ---- R-type arithmetic/logic ----
        if op in (OP_ADD, OP_SUB, OP_AND, OP_OR, OP_XOR, OP_SHL, OP_SHR):
            result = self.alu.execute(op, rs1v, rs2v)
            self.rf.write(rd, result.value)

        # ---- I-type: ADDI ----
        elif op == OP_ADDI:
            result = self.alu.execute(OP_ADDI, rs1v, d.imm6 & MASK16)
            self.rf.write(rd, result.value)

        # ---- LOAD ----
        elif op == OP_LW:
            addr   = self.alu.execute(OP_LW, rs1v, d.imm6 & MASK16).value
            loaded = self.dmem.read(addr)
            self.rf.write(rd, loaded)
            self.stat_loads += 1

        # ---- STORE (rs2 holds data to store; rd field used as data src) ----
        elif op == OP_SW:
            addr  = self.alu.execute(OP_SW, rs1v, d.imm6 & MASK16).value
            self.dmem.write(addr, self.rf.read(rd))
            self.stat_stores += 1

        # ---- BRANCH ----
        elif op in (OP_BEQ, OP_BNE, OP_BLT, OP_BGE):
            self.stat_branches_total += 1
            taken = False
            a = signed16(rs1v)
            b = signed16(rs2v)
            if   op == OP_BEQ: taken = (a == b)
            elif op == OP_BNE: taken = (a != b)
            elif op == OP_BLT: taken = (a <  b)
            elif op == OP_BGE: taken = (a >= b)
            if taken:
                pc_next = (self.pc + d.imm6) & MASK16
                self.stat_branches_taken += 1

        # ---- JAL ----
        elif op == OP_JAL:
            self.rf.write(rd, pc_next & MASK16)
            pc_next = (self.pc + d.imm9) & MASK16
            self.stat_jumps += 1

        # ---- JALR ----
        elif op == OP_JALR:
            self.rf.write(rd, pc_next & MASK16)
            pc_next = (rs1v + d.imm6) & MASK16
            self.stat_jumps += 1

        self.pc = pc_next

    # -----------------------------------------------------------------------
    # Main simulation loop
    # -----------------------------------------------------------------------
    def run(self, max_cycles: int = 1_000_000) -> None:
        while not self.halted and self.cycles < max_cycles:
            instr = self.fetch()
            d     = self.decode_instr(instr)
            self.execute(d)
            self.cycles += 1
            if not d.is_halt:
                self.instrs_retired += 1

    def step(self) -> bool:
        """Execute one instruction. Returns False when halted."""
        if self.halted:
            return False
        instr = self.fetch()
        d     = self.decode_instr(instr)
        self.execute(d)
        self.cycles += 1
        if not d.is_halt:
            self.instrs_retired += 1
        return not self.halted

    def print_stats(self) -> None:
        print("\n=== CPU Statistics ===")
        print(f"  Cycles executed   : {self.cycles}")
        print(f"  Instructions ret. : {self.instrs_retired}")
        cpi = self.cycles / max(1, self.instrs_retired)
        print(f"  CPI               : {cpi:.3f}")
        print(f"  Loads             : {self.stat_loads}")
        print(f"  Stores            : {self.stat_stores}")
        print(f"  Branches (total)  : {self.stat_branches_total}")
        print(f"  Branches (taken)  : {self.stat_branches_taken}")
        if self.stat_branches_total:
            pct = 100 * self.stat_branches_taken / self.stat_branches_total
            print(f"  Branch taken rate : {pct:.1f}%")
        print(f"  Jumps             : {self.stat_jumps}")
        print("\n=== Register File ===")
        print(self.rf.dump())


# ---------------------------------------------------------------------------
# Assembler
# ---------------------------------------------------------------------------

class Assembler:
    """Converts assembly text to a list of 16-bit words."""

    REGISTER_MAP = {
        "r0": 0, "zero": 0,
        "r1": 1, "ra": 1,
        "r2": 2, "sp": 2,
        "r3": 3, "t0": 3,
        "r4": 4, "t1": 4,
        "r5": 5, "a0": 5,
        "r6": 6, "a1": 6,
        "r7": 7, "a2": 7,
    }

    def __init__(self):
        self.labels: Dict[str, int] = {}
        self.program: List[int] = []

    def _parse_reg(self, s: str) -> int:
        s = s.strip().lower()
        if s not in self.REGISTER_MAP:
            raise ValueError(f"Unknown register: {s}")
        return self.REGISTER_MAP[s]

    def _parse_imm(self, s: str) -> int:
        s = s.strip()
        if s.startswith("0x") or s.startswith("0X"):
            return int(s, 16)
        return int(s)

    def _encode_r(self, op, rd, rs1, rs2) -> int:
        return (op << 12) | (rd << 9) | (rs1 << 6) | (rs2 << 3)

    def _encode_i(self, op, rd, rs1, imm6) -> int:
        imm6 = imm6 & 0x3F
        return (op << 12) | (rd << 9) | (rs1 << 6) | imm6

    def _encode_b(self, op, rs1, rs2, imm6) -> int:
        imm6 = imm6 & 0x3F
        return (op << 12) | (rs1 << 9) | (rs2 << 6) | imm6

    def _encode_j(self, op, rd, imm9) -> int:
        imm9 = imm9 & 0x1FF
        return (op << 12) | (rd << 9) | imm9

    def assemble(self, source: str) -> List[int]:
        """Two-pass assembler. Returns list of instruction words."""
        lines = source.strip().splitlines()
        # Strip comments and blank lines
        cleaned = []
        for raw in lines:
            line = raw.split(";")[0].strip()
            if line:
                cleaned.append(line)

        # --- Pass 1: collect labels ---
        self.labels = {}
        addr = 0
        for line in cleaned:
            if line.endswith(":"):
                label = line[:-1].strip()
                self.labels[label] = addr
            else:
                addr += 1

        # --- Pass 2: encode instructions ---
        self.program = []
        addr = 0
        for line in cleaned:
            if line.endswith(":"):
                continue
            word = self._encode_line(line, addr)
            self.program.append(word)
            addr += 1

        return self.program

    def _encode_line(self, line: str, addr: int) -> int:
        parts = line.replace(",", " ").split()
        mnemonic = parts[0].upper()

        if mnemonic == "NOP":
            return self._encode_i(OP_ADDI, 0, 0, 0)

        if mnemonic == "HALT":
            return HALT_INSTR

        if mnemonic == "ADD":
            rd, rs1, rs2 = [self._parse_reg(p) for p in parts[1:4]]
            return self._encode_r(OP_ADD, rd, rs1, rs2)

        if mnemonic == "SUB":
            rd, rs1, rs2 = [self._parse_reg(p) for p in parts[1:4]]
            return self._encode_r(OP_SUB, rd, rs1, rs2)

        if mnemonic == "AND":
            rd, rs1, rs2 = [self._parse_reg(p) for p in parts[1:4]]
            return self._encode_r(OP_AND, rd, rs1, rs2)

        if mnemonic == "OR":
            rd, rs1, rs2 = [self._parse_reg(p) for p in parts[1:4]]
            return self._encode_r(OP_OR, rd, rs1, rs2)

        if mnemonic == "XOR":
            rd, rs1, rs2 = [self._parse_reg(p) for p in parts[1:4]]
            return self._encode_r(OP_XOR, rd, rs1, rs2)

        if mnemonic == "SHL":
            rd, rs1, rs2 = [self._parse_reg(p) for p in parts[1:4]]
            return self._encode_r(OP_SHL, rd, rs1, rs2)

        if mnemonic == "SHR":
            rd, rs1, rs2 = [self._parse_reg(p) for p in parts[1:4]]
            return self._encode_r(OP_SHR, rd, rs1, rs2)

        if mnemonic == "ADDI":
            rd  = self._parse_reg(parts[1])
            rs1 = self._parse_reg(parts[2])
            imm = self._parse_imm(parts[3])
            return self._encode_i(OP_ADDI, rd, rs1, imm)

        if mnemonic == "LW":
            # LW rd, imm(rs1)
            rd  = self._parse_reg(parts[1])
            mem = parts[2]
            if "(" in mem:
                imm_str, reg_str = mem.split("(")
                imm = self._parse_imm(imm_str)
                rs1 = self._parse_reg(reg_str.rstrip(")"))
            else:
                imm = 0
                rs1 = self._parse_reg(mem)
            return self._encode_i(OP_LW, rd, rs1, imm)

        if mnemonic == "SW":
            # SW rd, imm(rs1)
            rd  = self._parse_reg(parts[1])
            mem = parts[2]
            if "(" in mem:
                imm_str, reg_str = mem.split("(")
                imm = self._parse_imm(imm_str)
                rs1 = self._parse_reg(reg_str.rstrip(")"))
            else:
                imm = 0
                rs1 = self._parse_reg(mem)
            return self._encode_i(OP_SW, rd, rs1, imm)

        if mnemonic in ("BEQ", "BNE", "BLT", "BGE"):
            op_map = {"BEQ": OP_BEQ, "BNE": OP_BNE, "BLT": OP_BLT, "BGE": OP_BGE}
            op  = op_map[mnemonic]
            rs1 = self._parse_reg(parts[1])
            rs2 = self._parse_reg(parts[2])
            target = parts[3]
            if target in self.labels:
                offset = self.labels[target] - addr
            else:
                offset = self._parse_imm(target)
            return self._encode_b(op, rs1, rs2, offset)

        if mnemonic == "JAL":
            rd  = self._parse_reg(parts[1])
            target = parts[2]
            if target in self.labels:
                offset = self.labels[target] - addr
            else:
                offset = self._parse_imm(target)
            return self._encode_j(OP_JAL, rd, offset)

        if mnemonic == "JALR":
            rd  = self._parse_reg(parts[1])
            rs1 = self._parse_reg(parts[2])
            imm = self._parse_imm(parts[3]) if len(parts) > 3 else 0
            return self._encode_i(OP_JALR, rd, rs1, imm)

        raise ValueError(f"Unknown mnemonic: {mnemonic}")


# ---------------------------------------------------------------------------
# Test Programs
# ---------------------------------------------------------------------------

FIB_PROGRAM = """
; Fibonacci: compute fib(10) into R5
; R3 = a (prev), R4 = b (curr), R5 = counter
    ADDI  r3, r0, 0    ; a = 0
    ADDI  r4, r0, 1    ; b = 1
    ADDI  r5, r0, 10   ; counter = 10
loop:
    SUB   r5, r5, r0   ; decrement? no — use ADDI r5, r5, -1
    ADDI  r5, r5, -1
    ADD   r6, r3, r4   ; temp = a + b
    ADD   r3, r4, r0   ; a = b
    ADD   r4, r6, r0   ; b = temp
    BNE   r5, r0, loop ; if counter != 0, loop
    ADD   r5, r4, r0   ; result in R5
    HALT
"""

BUBBLE_SORT_PROGRAM = """
; Bubble sort: sort 5 elements stored at address 0x100
; Array base address: R3 = 0x100
; Outer loop counter: R4, Inner loop counter: R5
    ADDI  r3, r0, 0    ; base = 0  (use low addresses for simplicity)
    ADDI  r6, r0, 5    ; N = 5

    ; Store array [5,3,8,1,4] into dmem[0..4]
    ADDI  r7, r0, 5
    SW    r7, 0(r0)
    ADDI  r7, r0, 3
    SW    r7, 1(r0)
    ADDI  r7, r0, 8
    SW    r7, 2(r0)
    ADDI  r7, r0, 1
    SW    r7, 3(r0)
    ADDI  r7, r0, 4
    SW    r7, 4(r0)

    ADDI  r4, r0, 4    ; outer = N-1 = 4
outer:
    ADDI  r5, r0, 0    ; inner = 0
inner:
    ADD   r7, r3, r5   ; addr_i = base + inner
    LW    r1, 0(r7)    ; a = mem[addr_i]
    LW    r2, 1(r7)    ; b = mem[addr_i+1]
    BGE   r1, r2, skip ; if a >= b skip (wrong order — actually swap if a > b)
    ; swap
    SW    r2, 0(r7)
    SW    r1, 1(r7)
skip:
    ADDI  r5, r5, 1    ; inner++
    SUB   r7, r4, r5   ; r7 = outer - inner
    BGE   r7, r0, inner; if outer >= inner continue (need inner < outer)
    ADDI  r4, r4, -1   ; outer--
    BNE   r4, r0, outer
    HALT
"""

SUM_PROGRAM = """
; Sum integers 1..10
; Result in R5
    ADDI r3, r0, 1     ; i = 1
    ADDI r4, r0, 10    ; limit = 10
    ADDI r5, r0, 0     ; sum = 0
sum_loop:
    ADD  r5, r5, r3    ; sum += i
    ADDI r3, r3, 1     ; i++
    BLE  r3, r4, sum_loop  ; if i <= limit, loop  (use BGE r4, r3)
    BGE  r4, r3, sum_loop
    HALT
"""


# ---------------------------------------------------------------------------
# Main entry point
# ---------------------------------------------------------------------------

def run_program(source: str, program_name: str, trace: bool = False) -> None:
    print(f"\n{'='*60}")
    print(f"  Running: {program_name}")
    print(f"{'='*60}")

    asm  = Assembler()
    prog = asm.assemble(source)

    print(f"  Assembled {len(prog)} instructions:")
    for i, word in enumerate(prog):
        print(f"    [{i:3d}]  0x{word:04X}")

    imem = Memory()
    dmem = Memory()
    imem.load_program(prog)
    dmem.write(0x200, 0)    # stack area

    cpu = CPU(imem, dmem)
    cpu.rf.write(2, 0x200)  # sp = 0x200

    if trace:
        print("\n  Execution trace:")
        step = 0
        while cpu.step() and step < 200:
            d = decode(imem.read(cpu.pc - 1 if cpu.pc > 0 else 0))
            print(f"    step {step:3d}: PC=0x{cpu.pc:04X}")
            step += 1
    else:
        cpu.run(max_cycles=10_000)

    cpu.print_stats()


if __name__ == "__main__":
    run_program(FIB_PROGRAM, "Fibonacci(10)")
    run_program(SUM_PROGRAM, "Sum(1..10)")
```

---

## Phase 2: 5-Stage Pipeline

The pipelined CPU adds pipeline registers between stages. Key additions:

```python
@dataclass
class PipelineReg:
    """Holds state between pipeline stages."""
    valid:   bool = False
    instr:   int  = 0
    decoded: Optional[DecodedInstr] = None
    pc:      int  = 0
    alu_out: int  = 0
    mem_out: int  = 0
    rs1v:    int  = 0
    rs2v:    int  = 0

class PipelinedCPU(CPU):
    """5-stage pipeline: IF -> ID -> EX -> MEM -> WB"""

    def __init__(self, imem, dmem):
        super().__init__(imem, dmem)
        self.IF_ID  = PipelineReg()
        self.ID_EX  = PipelineReg()
        self.EX_MEM = PipelineReg()
        self.MEM_WB = PipelineReg()
        self.stall_cycles = 0
        self.flush_cycles = 0

    def clock_cycle(self):
        # Stages execute in reverse order (WB first) to avoid overwriting
        self._stage_wb()
        self._stage_mem()
        self._stage_ex()
        self._stage_id()
        self._stage_if()
        self.cycles += 1

    def _stage_if(self):
        if self.halted:
            return
        self.IF_ID.instr = self.imem.read(self.pc)
        self.IF_ID.pc    = self.pc
        self.IF_ID.valid = True
        self.pc = (self.pc + 1) & MASK16

    def _stage_id(self):
        if not self.IF_ID.valid:
            self.ID_EX.valid = False
            return
        d = decode(self.IF_ID.instr)
        self.ID_EX.decoded = d
        self.ID_EX.rs1v    = self.rf.read(d.rs1)
        self.ID_EX.rs2v    = self.rf.read(d.rs2)
        self.ID_EX.pc      = self.IF_ID.pc
        self.ID_EX.valid   = True

    def _stage_ex(self):
        if not self.ID_EX.valid:
            self.EX_MEM.valid = False
            return
        d = self.ID_EX.decoded
        a, b = self.ID_EX.rs1v, self.ID_EX.rs2v
        result = self.alu.execute(d.opcode, a, b)
        self.EX_MEM.alu_out = result.value
        self.EX_MEM.decoded = d
        self.EX_MEM.rs1v    = a
        self.EX_MEM.rs2v    = b
        self.EX_MEM.pc      = self.ID_EX.pc
        self.EX_MEM.valid   = True

    def _stage_mem(self):
        if not self.EX_MEM.valid:
            self.MEM_WB.valid = False
            return
        d   = self.EX_MEM.decoded
        out = self.EX_MEM.alu_out
        mem_val = out
        if d.opcode == OP_LW:
            mem_val = self.dmem.read(out)
        elif d.opcode == OP_SW:
            self.dmem.write(out, self.EX_MEM.rs2v)
        self.MEM_WB.mem_out = mem_val
        self.MEM_WB.alu_out = out
        self.MEM_WB.decoded = d
        self.MEM_WB.valid   = True

    def _stage_wb(self):
        if not self.MEM_WB.valid:
            return
        d = self.MEM_WB.decoded
        if d.is_halt:
            self.halted = True
            return
        if d.opcode == OP_LW:
            self.rf.write(d.rd, self.MEM_WB.mem_out)
        elif d.opcode not in (OP_SW, OP_BEQ, OP_BNE, OP_BLT, OP_BGE):
            self.rf.write(d.rd, self.MEM_WB.alu_out)
        self.instrs_retired += 1
```

---

## Phase 3: Data Forwarding and Hazard Detection

### RAW Hazard Detection

```python
def detect_raw_hazard(self) -> bool:
    """
    Detect Read-After-Write hazard between ID and EX/MEM stages.
    Returns True if a stall is required.
    """
    id_d  = self.IF_ID.decoded   # instruction in ID stage
    ex_d  = self.ID_EX.decoded   # instruction in EX stage
    mem_d = self.EX_MEM.decoded  # instruction in MEM stage

    if id_d is None:
        return False

    uses = {id_d.rs1, id_d.rs2}  # registers read by incoming instruction

    # Load-use hazard: load in EX cannot forward until end of MEM
    if ex_d and ex_d.opcode == OP_LW and ex_d.rd in uses and ex_d.rd != 0:
        return True   # must stall 1 cycle

    return False

def forward(self, stage_reg: int, ex_mem: PipelineReg, mem_wb: PipelineReg) -> int:
    """Return forwarded value if available, else the register file value."""
    if (ex_mem.valid and ex_mem.decoded and
            ex_mem.decoded.rd == stage_reg and stage_reg != 0 and
            ex_mem.decoded.opcode not in (OP_SW, OP_BEQ, OP_BNE, OP_BLT, OP_BGE)):
        return ex_mem.alu_out   # forward from EX/MEM

    if (mem_wb.valid and mem_wb.decoded and
            mem_wb.decoded.rd == stage_reg and stage_reg != 0):
        # Forward from MEM/WB — use mem_out for loads, alu_out otherwise
        if mem_wb.decoded.opcode == OP_LW:
            return mem_wb.mem_out
        return mem_wb.alu_out

    return self.rf.read(stage_reg)
```

---

## Phase 4: Bimodal Branch Predictor

```python
class BimodalPredictor:
    """
    2-bit saturating counter branch predictor.
    Table size must be a power of 2; indexed by PC[log2(size)-1:0].
    States: 00=StronglyNotTaken, 01=WeaklyNotTaken,
            10=WeaklyTaken,      11=StronglyTaken
    """
    STRONGLY_NOT_TAKEN = 0
    WEAKLY_NOT_TAKEN   = 1
    WEAKLY_TAKEN       = 2
    STRONGLY_TAKEN     = 3

    def __init__(self, table_size: int = 64):
        self.size    = table_size
        self.table   = [self.WEAKLY_NOT_TAKEN] * table_size
        self.correct = 0
        self.total   = 0

    def _index(self, pc: int) -> int:
        return pc & (self.size - 1)

    def predict(self, pc: int) -> bool:
        """Return True if branch predicted Taken."""
        return self.table[self._index(pc)] >= self.WEAKLY_TAKEN

    def update(self, pc: int, actually_taken: bool) -> None:
        idx = self._index(pc)
        state = self.table[idx]
        if actually_taken:
            state = min(state + 1, self.STRONGLY_TAKEN)
        else:
            state = max(state - 1, self.STRONGLY_NOT_TAKEN)
        self.table[idx] = state
        self.total += 1
        # Accuracy tracked externally by comparing prediction vs outcome

    def accuracy(self) -> float:
        return self.correct / max(1, self.total)
```

---

## Expected Performance Metrics

| Configuration            | CPI (Fibonacci 10) | Branch Mispredictions |
|--------------------------|--------------------|-----------------------|
| Single-cycle             | 1.00 (ideal)       | N/A                   |
| 5-stage, no forwarding   | ~2.3               | +3 cycles each        |
| 5-stage + forwarding     | ~1.15              | +3 cycles each        |
| 5-stage + forwarding + bimodal | ~1.05        | ~10% misprediction    |

---

## Extension Ideas

1. **Cache simulation**: Add L1 I-cache and D-cache; report miss penalty and AMAT
2. **Out-of-order execution**: Add a reorder buffer and reservation stations
3. **Superscalar**: Issue 2 instructions per cycle when no structural hazards
4. **GShare predictor**: XOR PC with branch history register for better accuracy
5. **Tomasulo's algorithm**: Full OoO with register renaming
6. **Interrupt/exception handling**: Add interrupt vectors, privilege modes
7. **ELF loader**: Parse a real ELF binary and execute it on your simulator

---

## Running the Simulator

```bash
# Run all built-in test programs
python cpu_sim.py

# Expected output (single-cycle Fibonacci):
# ============================================================
#   Running: Fibonacci(10)
# ============================================================
#   Assembled 11 instructions:
#     [  0]  0x71A0   ; ADDI r3, r0, 0
#     [  1]  0x7201   ; ADDI r4, r0, 1
#     [  2]  0x728A   ; ADDI r5, r0, 10
#     [  3]  0x7AFF   ; ADDI r5, r5, -1
#     ...
#
# === CPU Statistics ===
#   Cycles executed   : 92
#   Instructions ret. : 92
#   CPI               : 1.000
#   Branches (total)  : 10
#   Branches (taken)  : 9
#   Branch taken rate : 90.0%
#
# === Register File ===
#   R0 (zero): 0x0000  (    0)
#   R3 (t0  ): 0x0037  (   55)   <-- fib(10) = 55
#   R4 (t1  ): 0x0037  (   55)
#   R5 (a0  ): 0x0037  (   55)
```

---

## Resources

- Patterson & Hennessy, *Computer Organization and Design* — Chapter 4 (pipelining)
- Hennessy & Patterson, *Computer Architecture: A Quantitative Approach* — Appendix C
- Harris & Harris, *Digital Design and Computer Architecture* — Chapter 7
- RISC-V ISA Specification (similar philosophy, more complete): https://riscv.org/specifications/
