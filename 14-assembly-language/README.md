# 14 — Assembly Language

A production-grade reference for x86-64 and ARM64 assembly: register files, instruction encoding, calling conventions, SIMD, and how to read compiler output.

---

## Table of Contents

1. [Why Learn Assembly](#1-why-learn-assembly)
2. [x86-64 Registers](#2-x86-64-registers)
3. [x86-64 Instruction Encoding](#3-x86-64-instruction-encoding)
4. [Core Instructions](#4-core-instructions)
5. [Control Flow](#5-control-flow)
6. [Stack Operations and Function Calls](#6-stack-operations-and-function-calls)
7. [String Operations](#7-string-operations)
8. [SIMD: SSE and AVX](#8-simd-sse-and-avx)
9. [ARM64 (AArch64)](#9-arm64-aarch64)
10. [Reading Compiler Output](#10-reading-compiler-output)
11. [Complete Annotated Examples](#11-complete-annotated-examples)
12. [NASM: Writing and Assembling Programs](#12-nasm-writing-and-assembling-programs)
13. [GDB Assembly Debugging](#13-gdb-assembly-debugging)
14. [Performance-Critical Idioms](#14-performance-critical-idioms)
15. [Exercises](#15-exercises)

---

## 1. Why Learn Assembly

Assembly is not just for embedded systems or game-console ports. Every working systems programmer benefits from it.

### 1.1 Concrete Reasons

**Performance analysis:** You cannot truly optimize C or C++ without being able to read what the compiler produced. Is the hot loop vectorized? Did the branch get predicted correctly? Does the struct layout cause cache-line splits? The answers live in the disassembly.

**Debugging:** Compiler optimizations (inlining, register allocation, tail-call elimination) make source-level debugging unreliable. When a core dump shows a corrupted stack or an optimized-out variable, you read the assembly.

**Security and reverse engineering:** Malware analysts, CTF players, and vulnerability researchers work with disassembly daily. Understanding how C constructs map to machine code lets you recognize common patterns (stack cookies, PLT stubs, VTABLE dispatch).

**Understanding the hardware contract:** The processor's memory model, cache behavior, branch predictor heuristics, and instruction latencies are invisible at the source level. Assembly makes them tangible.

**Writing hand-optimized routines:** Critical inner loops in codecs, cryptography, and linear algebra libraries are still written in assembly (or intrinsics, which are near-assembly). The fastest `memcpy`, `strlen`, and AES implementations on any platform use SIMD instructions that no compiler generates reliably.

### 1.2 What You Will Learn

The goal is not to write entire programs in assembly, but to:
- Read and understand compiler output fluently.
- Write isolated, performance-critical functions in assembly and call them from C.
- Use a debugger at the assembly level.
- Reason about instruction latency, throughput, and pipeline stalls.

---

## 2. x86-64 Registers

The x86-64 architecture provides 16 general-purpose 64-bit registers, 16 (or 32) SIMD registers, a flags register, and an instruction pointer.

### 2.1 General-Purpose Registers

Each 64-bit register has 32-bit, 16-bit, and 8-bit sub-registers:

```
64-bit    32-bit    16-bit    8-bit high    8-bit low
RAX       EAX       AX        AH            AL
RBX       EBX       BX        BH            BL
RCX       ECX       CX        CH            CL
RDX       EDX       DX        DH            DL
RSI       ESI       SI        —             SIL
RDI       EDI       DI        —             DIL
RSP       ESP       SP        —             SPL
RBP       EBP       BP        —             BPL
R8        R8D       R8W       —             R8B
R9        R9D       R9W       —             R9B
R10       R10D      R10W      —             R10B
R11       R11D      R11W      —             R11B
R12       R12D      R12W      —             R12B
R13       R13D      R13W      —             R13B
R14       R14D      R14W      —             R14B
R15       R15D      R15W      —             R15B
```

**Important:** Writing to a 32-bit sub-register (e.g., `EAX`) **zero-extends** into the 64-bit register (RAX). Writing to a 16-bit or 8-bit sub-register does NOT zero-extend — the upper bits are preserved. This is a common source of subtle bugs.

```asm
mov  rax, 0xDEADBEEFCAFEBABE
mov  eax, 0x12345678          ; RAX is now 0x0000000012345678 (zero-extended)
mov  ax,  0xABCD              ; RAX is now 0x000000001234ABCD (NOT zero-extended)
mov  al,  0xFF                ; RAX is now 0x000000001234ABFF
```

### 2.2 Register Usage Table (System V AMD64 ABI)

| Register | Alternative Name | Role                               | Preserved? |
|----------|------------------|------------------------------------|------------|
| RAX      | —                | Return value; syscall number       | No (caller)|
| RBX      | —                | Callee-saved general purpose       | Yes        |
| RCX      | —                | 4th arg; loop counter (implicit)   | No         |
| RDX      | —                | 3rd arg; upper half of mul/div     | No         |
| RSI      | —                | 2nd arg; string source index       | No         |
| RDI      | —                | 1st arg; string dest index         | No         |
| RSP      | —                | Stack pointer                      | Yes        |
| RBP      | —                | Frame pointer (optional)           | Yes        |
| R8       | —                | 5th arg                            | No         |
| R9       | —                | 6th arg                            | No         |
| R10      | —                | Temporary; syscall arg on Linux    | No         |
| R11      | —                | Temporary; RFLAGS during syscall   | No         |
| R12–R15  | —                | Callee-saved general purpose       | Yes        |

### 2.3 Special-Purpose Registers

| Register | Description                                                          |
|----------|----------------------------------------------------------------------|
| RSP      | Stack pointer — always points to the top (lowest address) of stack   |
| RBP      | Frame pointer — base of current stack frame (optional with -O2)      |
| RIP      | Instruction pointer — address of the next instruction to execute     |
| RFLAGS   | Flags register: CF, ZF, SF, OF, PF, AF, DF, IF, and more            |

### 2.4 RFLAGS Bit Positions

| Bit | Name | Meaning                                               |
|-----|------|-------------------------------------------------------|
| 0   | CF   | Carry flag — unsigned overflow / borrow               |
| 2   | PF   | Parity flag — low byte has even number of set bits    |
| 4   | AF   | Auxiliary carry — carry from bit 3 (BCD arithmetic)  |
| 6   | ZF   | Zero flag — result was zero                           |
| 7   | SF   | Sign flag — result was negative                       |
| 8   | TF   | Trap flag — single-step mode (for debuggers)          |
| 9   | IF   | Interrupt enable flag                                 |
| 10  | DF   | Direction flag — controls string operation direction  |
| 11  | OF   | Overflow flag — signed overflow                       |

---

## 3. x86-64 Instruction Encoding

Understanding encoding helps you read raw disassembly and understand why some instructions are longer than others.

### 3.1 Instruction Format

```
[Legacy Prefixes] [REX Prefix] [Opcode] [ModRM] [SIB] [Displacement] [Immediate]
    0–4 bytes       0–1 byte   1–3 bytes  0–1B   0–1B    0/1/2/4 B      0/1/2/4 B
```

### 3.2 REX Prefix

The REX prefix (0x40–0x4F) extends the register file and operand width for 64-bit operations.

```
REX byte: 0100 W R X B
              │ │ │ └── Extends ModRM r/m field or SIB base to R8-R15
              │ │ └──── Extends SIB index field to R8-R15
              │ └────── Extends ModRM reg field to R8-R15
              └──────── W=1: 64-bit operand size (REX.W)
```

Examples:
- `REX.W = 0x48` — 64-bit operand (most `mov rax, ...` instructions start with `48`)
- `REX.B = 0x41` — extends ModRM r/m to access R8-R15
- `REX.R = 0x44` — extends ModRM reg to access R8-R15

### 3.3 ModRM Byte

ModRM encodes the addressing mode and which registers are used:

```
ModRM: MM RRR MMM
       │  │   └── r/m: base register or register operand
       │  └────── reg: second register operand (or opcode extension)
       └───────── mod: addressing mode
                  00 = [r/m] (register indirect, no disp; or SIB/RIP-rel)
                  01 = [r/m + disp8]  (1-byte signed displacement)
                  10 = [r/m + disp32] (4-byte signed displacement)
                  11 = r/m is a register (not a memory reference)
```

### 3.4 SIB Byte (Scale-Index-Base)

Used when ModRM r/m = 100 (RSP) with mod != 11, or when encoding `[base + index*scale + disp]`:

```
SIB: SS III BBB
     │  │   └── base register
     │  └────── index register (RSP means "no index")
     └───────── scale: 00=1, 01=2, 10=4, 11=8
```

### 3.5 Encoding Example: `mov rax, [rbx + rcx*4 + 8]`

```
Instruction: mov rax, [rbx + rcx*4 + 8]

Prefix:   48              (REX.W — 64-bit operand)
Opcode:   8B              (MOV r64, r/m64)
ModRM:    44              (mod=01, reg=000=RAX, r/m=100=SIB follows)
          ┌──────────────────────────────────────────────────────────────┐
          │ mod=01 (disp8 follows), reg=000 (RAX destination), r/m=100  │
          └──────────────────────────────────────────────────────────────┘
SIB:      8B              (ss=10=*4, index=001=RCX, base=011=RBX)
          ┌──────────────────────────────────────────────────────────────┐
          │ scale=10 (*4), index=001 (RCX), base=011 (RBX)              │
          └──────────────────────────────────────────────────────────────┘
Disp8:    08              (+8)

Full encoding: 48 8B 44 8B 08
```

### 3.6 Instruction Length Limits

x86-64 instructions can be 1 to 15 bytes long. The decoder fetches up to 16 bytes per cycle. Very long instructions (e.g., VEX-encoded AVX with long immediates) can limit decode bandwidth.

---

## 4. Core Instructions

### 4.1 Data Movement

```asm
; MOV — copy a value
mov  rax, rbx           ; rax = rbx (register to register)
mov  rax, 42            ; rax = 42 (immediate)
mov  rax, [rbx]         ; rax = *(int64_t*)rbx (memory load)
mov  [rcx], rax         ; *(int64_t*)rcx = rax (memory store)
mov  rax, [rbx + 8]     ; rax = rbx[1] (with 8-byte stride)
mov  rax, [rbx + rcx*8] ; rax = rbx[rcx] (indexed)

; MOVZX — move with zero extension
movzx rax, byte [rbx]   ; load byte, zero-extend to 64 bits
movzx eax, word [rcx]   ; load word, zero-extend to 32 bits (also clears high 32 of RAX)

; MOVSX — move with sign extension
movsx rax, dword [rbx]  ; load 32-bit int, sign-extend to 64 bits
movsx rax, byte  [rbx]  ; load 8-bit int, sign-extend to 64 bits

; XCHG — atomic exchange (implicit LOCK on memory operand)
xchg rax, rbx           ; swap rax and rbx (3 XORs or tmp-register internally)
xchg [mem], rax         ; atomic swap with memory

; CMOV — conditional move (no branch)
cmp  rax, rbx
cmovl rax, rbx          ; if rax < rbx (signed), rax = rbx

; LEA — load effective address (computes address, does NOT access memory)
lea  rax, [rbx + rcx*4 + 8]  ; rax = rbx + rcx*4 + 8  (used for arithmetic)
```

### 4.2 Arithmetic

```asm
; ADD / SUB
add  rax, rbx       ; rax += rbx; sets CF, ZF, SF, OF, PF
add  rax, 100       ; rax += 100 (immediate)
sub  rsp, 32        ; allocate 32 bytes on stack

; INC / DEC (do NOT modify CF — important for loop counters inside ADDC chains)
inc  rax            ; rax++
dec  rbx            ; rbx--

; IMUL — signed multiply
imul rax, rbx       ; rdx:rax = rax * rbx (128-bit result)
imul rax, rbx, 7    ; rax = rbx * 7 (three-operand form, result must fit 64 bits)
imul eax, [mem]     ; eax *= mem (two-operand, 32-bit)

; IDIV — signed divide
; Before: rdx:rax = dividend, rbx = divisor
cqo                 ; sign-extend rax into rdx:rax (Convert Quadword to Octword)
idiv rbx            ; rax = rdx:rax / rbx (quotient); rdx = remainder
; Unsigned: use DIV, CDQ (32-bit), CQO (64-bit)

; NEG — two's complement negate
neg  rax            ; rax = -rax; sets CF if rax != 0

; ADC / SBB — add/subtract with carry (for multi-precision arithmetic)
add  rax, rbx       ; add low 64 bits, CF = carry
adc  rdx, rcx       ; add high 64 bits + carry from previous
```

### 4.3 Bitwise and Shift

```asm
; AND / OR / XOR / NOT
and  rax, rbx       ; rax &= rbx
or   rax, rbx       ; rax |= rbx
xor  rax, rax       ; rax = 0 (fastest way to zero a register; 2 bytes vs 7 for mov rax,0)
not  rax            ; rax = ~rax (bitwise complement)

; TEST — AND without storing result (sets ZF, SF, PF; use before Jcc)
test rax, rax       ; ZF=1 if rax==0 (check for zero)
test rax, 1         ; ZF=1 if rax is even (check bit 0)

; SHL / SHR — logical shift (zero fill)
shl  rax, 3         ; rax <<= 3 (multiply by 8)
shr  rax, 1         ; rax >>= 1 (divide by 2, unsigned)

; SAR — arithmetic shift right (sign fill)
sar  rax, 1         ; rax >>= 1 (divide by 2, signed, preserves sign)

; ROL / ROR — rotate (bits wrap around)
rol  eax, 8         ; rotate left by 8 bits
ror  rax, 16        ; rotate right by 16 bits

; BSWAP — byte swap (endianness conversion)
bswap eax           ; reverse byte order of EAX (32-bit)
bswap rax           ; reverse byte order of RAX (64-bit)

; BSF / BSR — bit scan forward/reverse (index of lowest/highest set bit)
bsf  rax, rbx       ; rax = index of lowest set bit in rbx (ZF=1 if rbx==0)
bsr  rax, rbx       ; rax = index of highest set bit in rbx

; POPCNT — population count (number of set bits)
popcnt rax, rbx     ; rax = popcount(rbx)  (requires SSE4.2)
```

---

## 5. Control Flow

### 5.1 CMP and TEST

`CMP dest, src` computes `dest - src` and discards the result, setting flags.
`TEST dest, src` computes `dest & src` and discards the result, setting flags.

```asm
cmp  rax, 0         ; sets ZF=1 if rax==0, SF=1 if rax<0, OF=0 (no overflow for sub-zero)
test rax, rax       ; equivalent but 1 byte shorter (no sign extension needed)
```

### 5.2 Unconditional Jump

```asm
jmp  label          ; near jump, 32-bit offset (typical)
jmp  rax            ; indirect jump through register
jmp  [rax]          ; indirect jump through memory (jump table)
```

### 5.3 Conditional Jumps (Jcc)

| Mnemonic | Meaning             | Flags tested          | Signed? |
|----------|---------------------|-----------------------|---------|
| `JE`/`JZ`  | Jump if equal/zero  | ZF=1                | —       |
| `JNE`/`JNZ`| Jump if not equal   | ZF=0                | —       |
| `JL`/`JNGE`| Jump if less        | SF≠OF               | Yes     |
| `JGE`/`JNL`| Jump if ≥           | SF=OF               | Yes     |
| `JG`/`JNLE`| Jump if greater     | ZF=0 and SF=OF      | Yes     |
| `JLE`/`JNG`| Jump if ≤           | ZF=1 or SF≠OF       | Yes     |
| `JB`/`JNAE`| Jump if below       | CF=1                | No      |
| `JAE`/`JNB`| Jump if above/equal | CF=0                | No      |
| `JA`/`JNBE`| Jump if above       | CF=0 and ZF=0       | No      |
| `JBE`/`JNA`| Jump if below/equal | CF=1 or ZF=1        | No      |
| `JS`       | Jump if sign (neg)  | SF=1                | —       |
| `JNS`      | Jump if not sign    | SF=0                | —       |
| `JO`       | Jump if overflow    | OF=1                | —       |
| `JP`/`JPE` | Jump if parity even | PF=1                | —       |

### 5.4 If-Else in Assembly

```c
// C source
if (a > b) {
    return a;
} else {
    return b;
}
```

```asm
; Compiled (naive, branching)
cmp   rdi, rsi        ; compare a (RDI) with b (RSI)
jle   .else_branch    ; if a <= b, jump to else
mov   rax, rdi        ; return a
ret
.else_branch:
mov   rax, rsi        ; return b
ret

; Compiled (optimized, branchless using CMOV)
cmp   rdi, rsi
mov   rax, rdi        ; rax = a
cmovle rax, rsi       ; if a <= b, rax = b
ret
```

### 5.5 Loop in Assembly

```c
// C source: sum array of n longs
long sum(long *arr, int n) {
    long s = 0;
    for (int i = 0; i < n; i++) s += arr[i];
    return s;
}
```

```asm
; arr in RDI, n in ESI
sum:
    xor   eax, eax           ; s = 0 (also clears RAX)
    test  esi, esi           ; n == 0?
    jle   .done              ; if n <= 0, skip loop
    xor   ecx, ecx           ; i = 0
.loop:
    add   rax, [rdi + rcx*8] ; s += arr[i]
    inc   ecx                ; i++
    cmp   ecx, esi           ; i < n?
    jl    .loop
.done:
    ret
```

### 5.6 LOOP Instruction

`LOOP label` decrements ECX and jumps if ECX != 0. Rarely used in modern code (slower than DEC + JNZ on out-of-order CPUs):

```asm
    mov   ecx, 10
.loop:
    ; body
    loop  .loop         ; ECX--; jump if ECX != 0
```

---

## 6. Stack Operations and Function Calls

### 6.1 PUSH and POP

```asm
push  rax          ; RSP -= 8; [RSP] = RAX
pop   rbx          ; RBX = [RSP]; RSP += 8
push  QWORD 42     ; push immediate (64-bit)
```

Stack grows downward — PUSH decrements RSP then stores, POP loads then increments RSP.

### 6.2 CALL and RET

```asm
call  foo          ; PUSH RIP (next instruction address); JMP foo
; Inside foo:
ret                ; POP RIP (restores saved return address)
```

The return address pushed by CALL is the address of the instruction immediately following the CALL.

### 6.3 Complete Function Call Sequence

```
Caller action                          Stack state
─────────────────────────────────────────────────────────────────────
                                       [... caller's frame ...]
Load args into RDI, RSI, RDX, ...
Align RSP to 16 bytes if needed
CALL foo           ──────────────────► [return address]  <── RSP
                                       (RSP was 16-byte aligned before call)
                                       (RSP is now 8-byte aligned on entry)

Inside foo:
PUSH RBP           ──────────────────► [return address]
                                       [saved RBP]       <── RSP (16-byte aligned)
MOV RBP, RSP
SUB RSP, N         ──────────────────► [return address]
                                       [saved RBP]       <── RBP
                                       [local var 1]
                                       [local var 2]
                                       ...               <── RSP (16-byte aligned)
                                       [red zone: 128B, leaf funcs only]
```

### 6.4 Calling a Six-Argument Function

```asm
; long result = syscall6(n, a1, a2, a3, a4, a5);
; Using Linux syscall convention (different from function call convention):
;   syscall number in RAX
;   args in RDI, RSI, RDX, R10, R8, R9  (note R10 not RCX for syscalls)

mov   rax, 1        ; sys_write
mov   rdi, 1        ; fd = stdout
lea   rsi, [msg]    ; buf = &msg
mov   rdx, 13       ; count = 13
syscall             ; invoke kernel

; For a C function call with 7+ args (7th on stack):
push  arg7          ; 7th argument on stack (right-to-left for extra args)
mov   r9,  arg6
mov   r8,  arg5
mov   rcx, arg4
mov   rdx, arg3
mov   rsi, arg2
mov   rdi, arg1
call  my_function
add   rsp, 8        ; clean up the pushed arg7
```

---

## 7. String Operations

x86-64 has built-in string instructions that operate on memory ranges. The direction flag (DF) controls whether RSI/RDI increment (DF=0, forward) or decrement (DF=1, backward). Use `CLD` to clear DF, `STD` to set it.

### 7.1 Key String Instructions

| Instruction | Operation                                   | Uses          |
|-------------|---------------------------------------------|---------------|
| `MOVSB/W/D/Q` | Copy [RSI] to [RDI]; adjust RSI, RDI     | memcpy        |
| `CMPSB/W/D/Q` | Compare [RSI] with [RDI]; adjust both    | memcmp        |
| `SCASB/W/D/Q` | Compare AL/AX/EAX/RAX with [RDI]; adjust | memchr/strlen |
| `STOSB/W/D/Q` | Store AL/AX/EAX/RAX to [RDI]; adjust RDI | memset        |
| `LODSB/W/D/Q` | Load [RSI] into AL/AX/EAX/RAX; adjust RSI| load and process |

### 7.2 REP Prefix

`REP` repeats the string instruction RCX times:

```asm
; memset(dst, 0, n) — zero n bytes
cld                    ; DF=0, forward direction
xor   al, al           ; byte value = 0
mov   rdi, [dst]       ; destination
mov   rcx, [n]         ; count
rep   stosb            ; store AL to [RDI], RDI++, RCX-- while RCX != 0

; memcpy(dst, src, n) — copy n bytes
cld
mov   rdi, [dst]
mov   rsi, [src]
mov   rcx, [n]
rep   movsb            ; [RDI++] = [RSI++], RCX-- while RCX != 0

; REPE/REPZ — repeat while equal (ZF=1)
; REPNE/REPNZ — repeat while not equal (ZF=0)

; strlen: scan for null byte
cld
xor   al, al           ; scan for 0
mov   rdi, [str]
mov   rcx, -1          ; scan up to 2^64-1 bytes
repne scasb            ; RDI++, RCX-- while [RDI] != AL
not   rcx              ; length = ~RCX - 1 = original_RCX - remaining_RCX - 1
dec   rcx              ; (the -1 offset)
```

### 7.3 When to Use

- `REP STOSD/STOSQ` is fast for zeroing large aligned buffers (often compiles to ERMSB fast short rep on modern CPUs).
- `REP MOVSB` with ERMSB (Enhanced REP MOVSB) is competitive with SSE `movaps` loops on Intel Ivy Bridge and later.
- For small fixed sizes (< 64 bytes), manual unrolled `MOV` chains are often faster than REP.

---

## 8. SIMD: SSE and AVX

SIMD (Single Instruction Multiple Data) executes the same operation on multiple data elements in parallel. SSE operates on 128-bit registers; AVX on 256-bit; AVX-512 on 512-bit.

### 8.1 Register File

```
XMM0–XMM15   128-bit SSE registers (16 regs on x86-64, 8 on 32-bit)
YMM0–YMM15   256-bit AVX registers (YMM0 = ZMM0[255:0] = XMM0 + high 128 bits)
ZMM0–ZMM31   512-bit AVX-512 registers (ZMM0[127:0] = XMM0)

Relationship:
ZMM0  [511:256 | 255:128 | 127:64 | 63:0 ]
YMM0  [        | 255:128 | 127:64 | 63:0 ]  (lower 256 bits of ZMM0)
XMM0  [                 | 127:64 | 63:0 ]  (lower 128 bits of YMM0)
```

Writing to XMM zeroes the upper 128 bits of YMM/ZMM (if VEX-encoded).
Writing to YMM zeroes the upper 256 bits of ZMM (if VEX-encoded).

### 8.2 Packed Data Interpretation

The same register bits are interpreted differently by different instructions:

```
128-bit XMM register can hold:
  16 × int8_t   (packed byte)
   8 × int16_t  (packed word)
   4 × int32_t  (packed dword)
   2 × int64_t  (packed qword)
   4 × float    (packed single, PS)
   2 × double   (packed double, PD)
```

### 8.3 Key SSE/AVX Instructions

```asm
; --- Data movement ---
movaps  xmm0, [mem]        ; aligned load: 16-byte aligned address required
movups  xmm0, [mem]        ; unaligned load: any address
movaps  [mem], xmm0        ; aligned store
vmovaps ymm0, [mem]        ; AVX 256-bit aligned load
vmovups ymm1, [mem]        ; AVX 256-bit unaligned load

; --- Arithmetic (PS = packed single-precision floats) ---
addps   xmm0, xmm1         ; xmm0[i] += xmm1[i] for i in 0..3
subps   xmm0, xmm1         ; xmm0[i] -= xmm1[i]
mulps   xmm0, xmm1         ; xmm0[i] *= xmm1[i]
divps   xmm0, xmm1         ; xmm0[i] /= xmm1[i]

vaddps  ymm0, ymm1, ymm2   ; ymm0[i] = ymm1[i] + ymm2[i] for i in 0..7 (AVX, 3-operand)
vmulps  ymm0, ymm1, ymm2

; --- Fused Multiply-Add (FMA, requires FMA extension) ---
vfmadd231ps ymm0, ymm1, ymm2  ; ymm0 += ymm1 * ymm2 (element-wise)
; "231" means dest = src1*src2 + dest (213 and 132 are other orderings)

; --- Integer SIMD (SSE2 and later) ---
paddd   xmm0, xmm1         ; packed add dword (4 × int32)
pmuld   xmm0, xmm1         ; packed multiply dword (SSE4.1)
pcmpeqd xmm0, xmm1         ; packed compare dword (sets lanes to 0xFFFFFFFF or 0)
pmovmskb eax, xmm0         ; move MSB of each byte lane to EAX bits

; --- Shuffle / permute ---
shufps  xmm0, xmm1, 0b00011011  ; select 4 floats from two registers
vpermps ymm0, ymm1, ymm2        ; permute 8 floats according to ymm2 indices

; --- Horizontal operations ---
haddps  xmm0, xmm1         ; xmm0[0]+=xmm0[1], xmm0[2]+=xmm0[3], then xmm1 lanes
```

### 8.4 AVX-512 Highlights

```asm
; 512-bit registers, 32 regs (ZMM0-ZMM31), plus 8 mask registers (K0-K7)
vmovaps zmm0, [mem]        ; 64-byte aligned load
vaddps  zmm0, zmm1, zmm2   ; 16 × float add
vaddps  zmm0 {k1}, zmm1, zmm2  ; masked add — only update lanes where k1 bit is 1
vaddps  zmm0 {k1}{z}, zmm1, zmm2  ; masked with zeroing — zero-out masked lanes
```

### 8.5 C Intrinsics Mapping

C compilers expose SIMD through intrinsics — inline functions that map 1:1 to instructions:

```c
#include <immintrin.h>

// Dot product of two 8-float vectors (AVX)
float dot8(const float *a, const float *b) {
    __m256 va = _mm256_loadu_ps(a);         // vmovups ymm0, [a]
    __m256 vb = _mm256_loadu_ps(b);         // vmovups ymm1, [b]
    __m256 prod = _mm256_mul_ps(va, vb);    // vmulps  ymm2, ymm0, ymm1

    // Horizontal sum of 8 elements
    __m128 lo = _mm256_castps256_ps128(prod);     // extract lower 128 bits
    __m128 hi = _mm256_extractf128_ps(prod, 1);   // extract upper 128 bits
    __m128 sum4 = _mm_add_ps(lo, hi);             // pairwise sum -> 4 elements
    __m128 sum2 = _mm_hadd_ps(sum4, sum4);        // -> 2 elements
    __m128 sum1 = _mm_hadd_ps(sum2, sum2);        // -> 1 element
    return _mm_cvtss_f32(sum1);
}
```

---

## 9. ARM64 (AArch64)

ARM64 is the dominant architecture for mobile (iOS, Android), Apple Silicon Macs, and increasingly servers (AWS Graviton, Ampere). It has a cleaner, more orthogonal ISA than x86-64.

### 9.1 Register File

```
X0–X30     64-bit general-purpose registers
W0–W30     32-bit views of X0–X30 (zero-extend on write, like x86-64 32-bit regs)
XZR / WZR  Zero register — reads as 0, writes are discarded
SP         Stack pointer (not a general-purpose register; dedicated)
PC         Program counter (not directly accessible as a register)
LR (X30)   Link register — holds return address after BL
FP (X29)   Frame pointer by convention

V0–V31     128-bit SIMD/FP registers
  B0–B31   8-bit views
  H0–H31   16-bit views
  S0–S31   32-bit (single float)
  D0–D31   64-bit (double float)
  Q0–Q31   128-bit (NEON vectors)
```

### 9.2 AArch64 Procedure Call Standard (AAPCS64)

| Registers  | Role                                              | Preserved? |
|------------|---------------------------------------------------|------------|
| X0–X7      | Arguments and return values                       | No         |
| X8         | Indirect result location / scratch                | No         |
| X9–X15     | Temporary (caller-saved)                          | No         |
| X16–X17    | Intra-procedure-call scratch (PLT use)            | No         |
| X18        | Platform register (OS / thread pointer)           | Yes        |
| X19–X28    | Callee-saved                                      | Yes        |
| X29 (FP)   | Frame pointer                                     | Yes        |
| X30 (LR)   | Link register (return address)                    | Yes        |
| SP         | Stack pointer (must be 16-byte aligned)           | Yes        |

### 9.3 Common Instructions

```asm
// Data movement
MOV  X0, X1            // X0 = X1
MOV  X0, #42           // X0 = 42 (immediate)
MOVK X0, #0x1234, LSL#16  // keep bits, move 0x1234 into bits [31:16]
MOVZ X0, #0x5678, LSL#32  // zero and move to bits [47:32]

// Memory access
LDR  X0, [X1]          // X0 = *X1 (64-bit load)
LDR  W0, [X1]          // W0 = *(uint32_t*)X1 (32-bit, zero-extend)
LDRB W0, [X1]          // W0 = *(uint8_t*)X1  (8-bit, zero-extend)
LDRSB X0, [X1]         // X0 = *(int8_t*)X1   (8-bit, sign-extend to 64)
STR  X0, [X1]          // *X1 = X0
STRB W0, [X1]          // *(uint8_t*)X1 = W0

// Addressing modes
LDR  X0, [X1, #8]      // load from X1 + 8 (offset)
LDR  X0, [X1, X2, LSL #3]  // load from X1 + X2*8 (register offset with shift)
LDR  X0, [X1], #8      // post-index: load, then X1 += 8
LDR  X0, [X1, #8]!     // pre-index: X1 += 8, then load

// Load pair / store pair (efficient for prologue/epilogue)
STP  X29, X30, [SP, #-16]!  // push FP and LR (common prologue)
LDP  X29, X30, [SP], #16    // pop FP and LR (common epilogue)

// Arithmetic
ADD  X0, X1, X2        // X0 = X1 + X2
ADD  X0, X1, #10       // X0 = X1 + 10
ADDS X0, X1, X2        // X0 = X1 + X2, sets flags (S suffix)
SUB  X0, X1, X2        // X0 = X1 - X2
MUL  X0, X1, X2        // X0 = X1 * X2 (lower 64 bits)
MADD X0, X1, X2, X3   // X0 = X1 * X2 + X3 (multiply-accumulate)
SDIV X0, X1, X2        // X0 = X1 / X2 (signed divide, no remainder instruction)

// Bitwise
AND  X0, X1, X2
ORR  X0, X1, X2        // OR (ARM uses ORR, not OR)
EOR  X0, X1, X2        // XOR (ARM uses EOR, not XOR)
LSL  X0, X1, #3        // logical shift left by 3
LSR  X0, X1, #3        // logical shift right (unsigned)
ASR  X0, X1, #3        // arithmetic shift right (signed)
```

### 9.4 Branches

```asm
B    label             // unconditional branch (like JMP)
BL   func              // branch with link: X30 = next instruction, then jump
BLR  X0               // branch with link to register (indirect call)
BR   X0               // branch to register (indirect jump)
RET                    // return: PC = X30 (LR)
RET  X20              // return to address in X20 (explicit)

// Conditional branches
B.EQ label             // branch if ZF=1 (equal)
B.NE label             // branch if ZF=0 (not equal)
B.LT label             // branch if signed less than
B.GE label             // branch if signed greater or equal
B.GT label             // branch if signed greater
B.LE label             // branch if signed less or equal
B.LO label             // branch if unsigned lower (carry clear)
B.HS label             // branch if unsigned higher or same (carry set)
B.MI label             // branch if minus (negative)
B.PL label             // branch if plus (non-negative)

// Compare and branch (no flags register needed)
CBZ  X0, label         // branch if X0 == 0 (compare and branch if zero)
CBNZ X0, label         // branch if X0 != 0
TBZ  X0, #5, label     // branch if bit 5 of X0 is zero
TBNZ X0, #5, label     // branch if bit 5 of X0 is non-zero
```

### 9.5 ARM64 Function Prologue/Epilogue

```asm
my_func:
    // Prologue
    STP  X29, X30, [SP, #-32]!   // allocate 32 bytes, save FP and LR
    MOV  X29, SP                 // set up frame pointer
    STR  X19, [SP, #16]          // save callee-saved register if used

    // Function body
    // ...

    // Epilogue
    LDR  X19, [SP, #16]          // restore callee-saved register
    LDP  X29, X30, [SP], #32     // restore FP and LR, deallocate frame
    RET                          // return via LR
```

---

## 10. Reading Compiler Output

### 10.1 Godbolt Compiler Explorer

[godbolt.org](https://godbolt.org) is the fastest way to see what a compiler produces. Type C/C++ on the left, see annotated assembly on the right. Color highlighting matches source lines to assembly.

Tips:
- Select `x86-64 gcc 13.2` or `x86-64 clang 17.0` as the compiler.
- Use `-O2` for realistic output; `-O0` to see naive code.
- Add `-march=native` or `-mavx2` to enable SIMD.
- Add `-fno-omit-frame-pointer` to keep RBP.
- Use the "Binary" view for actual instruction bytes.

### 10.2 Reading Function Prologues

```asm
; Optimized function (GCC -O2, leaf, no frame pointer)
foo:
    ; No push rbp — omitted with -O2
    ; Body directly:
    imul  edi, esi
    mov   eax, edi
    ret

; Non-optimized function (GCC -O0, with frame pointer)
foo:
    push  rbp
    mov   rbp, rsp
    sub   rsp, 16
    mov   DWORD PTR [rbp-4], edi   ; spill arg to stack
    mov   DWORD PTR [rbp-8], esi
    ; ...body...
    leave                           ; mov rsp,rbp; pop rbp
    ret
```

### 10.3 Recognizing Loop Patterns

```asm
; Compiler output for: for (int i = 0; i < n; i++) sum += arr[i];
; (GCC -O2, no vectorization)

    xor   eax, eax        ; sum = 0
    test  esi, esi        ; n == 0?
    jle   .done
    xor   ecx, ecx        ; i = 0
.loop:
    movsx rdx, ecx        ; sign-extend i to 64 bits (for addressing)
    add   eax, [rdi + rdx*4]  ; sum += arr[i]
    inc   ecx
    cmp   ecx, esi
    jl    .loop
.done:
    ret
```

### 10.4 Recognizing Vectorization

```asm
; Same loop with -O3 -mavx2 — auto-vectorized
    ; Check if n >= 8
    cmp   esi, 7
    jle   .scalar_fallback

    ; Main vectorized loop (8 ints per iteration)
    vxorps ymm0, ymm0, ymm0    ; ymm0 = {0, 0, 0, 0, 0, 0, 0, 0}
.vec_loop:
    vmovdqu ymm1, [rdi + rax*4]  ; load 8 ints
    vpaddd  ymm0, ymm0, ymm1    ; add 8 ints in parallel
    add     rax, 8              ; i += 8
    ; (loop condition, bounds check)
    jne    .vec_loop

    ; Horizontal sum of ymm0 (reduce 8 lanes to 1)
    vextracti128 xmm1, ymm0, 1  ; extract upper 128 bits
    vpaddd  xmm0, xmm0, xmm1   ; 4-wide add
    vphaddd xmm0, xmm0, xmm0   ; 2-wide horizontal add
    vphaddd xmm0, xmm0, xmm0   ; 1-wide horizontal add
    vmovd   eax, xmm0           ; extract scalar
    ; fall through to handle remaining elements
```

### 10.5 Tail Call Optimization

```c
// Tail-recursive factorial
long fact(long n, long acc) {
    if (n <= 1) return acc;
    return fact(n - 1, n * acc);    // tail call
}
```

```asm
; GCC -O2 converts to a loop (no CALL instruction):
fact:
    cmp   rdi, 1
    jle   .base
.loop:
    imul  rsi, rdi        ; acc *= n
    dec   rdi             ; n--
    cmp   rdi, 1
    jg    .loop
.base:
    mov   rax, rsi
    ret
```

---

## 11. Complete Annotated Examples

### 11.1 strlen in Assembly

```asm
; size_t strlen(const char *s)
; Argument: RDI = pointer to string
; Returns:  RAX = length (not counting null terminator)

strlen_impl:
    mov   rax, rdi          ; rax = start pointer

.loop:
    cmp   BYTE [rax], 0     ; is *rax == '\0'?
    je    .found            ; yes, we found the end
    inc   rax               ; advance pointer
    jmp   .loop

.found:
    sub   rax, rdi          ; length = end_ptr - start_ptr
    ret

; Optimized version (8 bytes at a time, no SIMD):
strlen_fast:
    mov   rcx, rdi
    mov   rax, rdi
    and   rcx, 7            ; rcx = rdi & 7 (byte offset within qword)
    jz    .aligned          ; already aligned

    ; Handle unaligned prefix byte by byte
    neg   rcx               ; rcx = -(rdi & 7)
    add   rcx, 8            ; bytes until next 8-byte alignment
.prefix:
    cmp   BYTE [rax], 0
    je    .found
    inc   rax
    dec   rcx
    jnz   .prefix

.aligned:
    ; Load 8 bytes at a time, check for zero byte using bit tricks
    ; (Production versions use SSE2 PCMPEQB for 16 bytes at a time)
    mov   rcx, [rax]
    mov   rdx, rcx
    sub   rcx, 0x0101010101010101  ; (x-0x01) — underflows if any byte is 0
    not   rdx
    and   rcx, rdx
    and   rcx, 0x8080808080808080  ; isolate "found zero" bits
    jnz   .found_in_qword
    add   rax, 8
    jmp   .aligned

.found_in_qword:
    bsf   rcx, rcx          ; find position of first zero byte
    shr   rcx, 3            ; bit position / 8 = byte offset
    add   rax, rcx

.found:
    sub   rax, rdi
    ret
```

### 11.2 memcpy (Annotated)

```asm
; void *memcpy(void *dst, const void *src, size_t n)
; dst in RDI, src in RSI, n in RDX
; Returns: RAX = dst

memcpy_impl:
    mov   rax, rdi          ; save dst for return value
    cmp   rdx, 16
    jb    .small            ; n < 16: byte-by-byte

.large:
    ; Copy 16 bytes at a time using XMM registers
    movups xmm0, [rsi]      ; unaligned load 16 bytes from src
    movups [rdi], xmm0      ; unaligned store 16 bytes to dst
    add   rdi, 16
    add   rsi, 16
    sub   rdx, 16
    cmp   rdx, 16
    jge   .large

.small:
    test  rdx, rdx
    jz    .done
.byte_loop:
    mov   cl, [rsi]         ; load byte
    mov   [rdi], cl         ; store byte
    inc   rsi
    inc   rdi
    dec   rdx
    jnz   .byte_loop
.done:
    ret
```

### 11.3 Binary Search in Assembly

```asm
; int binary_search(const int *arr, int n, int target)
; arr   in RDI
; n     in ESI
; target in EDX
; Returns: RAX = index if found, -1 if not found

binary_search:
    xor   eax, eax           ; lo = 0
    mov   ecx, esi           ; hi = n
    dec   ecx                ; hi = n - 1
    js    .not_found         ; n == 0: return -1

.loop:
    cmp   eax, ecx
    jg    .not_found         ; lo > hi: not found

    ; mid = lo + (hi - lo) / 2
    mov   r8d, ecx
    sub   r8d, eax           ; r8d = hi - lo
    sar   r8d, 1             ; r8d = (hi - lo) / 2
    add   r8d, eax           ; r8d = lo + (hi - lo) / 2 = mid

    ; cmp arr[mid] with target
    movsx r9, DWORD [rdi + r8*4]   ; r9 = arr[mid] (sign-extended)
    cmp   r9d, edx
    je    .found             ; arr[mid] == target
    jl    .go_right          ; arr[mid] < target: search right half

.go_left:
    lea   ecx, [r8d - 1]     ; hi = mid - 1
    jmp   .loop

.go_right:
    lea   eax, [r8d + 1]     ; lo = mid + 1
    jmp   .loop

.found:
    mov   eax, r8d           ; return mid
    ret

.not_found:
    mov   eax, -1
    ret
```

---

## 12. NASM: Writing and Assembling Programs

### 12.1 NASM Syntax Basics

NASM (Netwide Assembler) is the most popular x86/x86-64 assembler. Intel syntax: `op dest, src` (operand order).

```nasm
; nasm_hello.asm
; Assemble: nasm -f elf64 nasm_hello.asm -o nasm_hello.o
; Link:     ld nasm_hello.o -o nasm_hello
; Run:      ./nasm_hello

section .data
    msg     db  "Hello, World!", 10   ; string + newline (10 = '\n')
    msg_len equ $ - msg               ; length = current position - msg label

section .bss
    ; (uninitialized data)

section .text
    global _start                     ; entry point for ld

_start:
    ; sys_write(1, msg, msg_len)
    mov     rax, 1          ; syscall number: sys_write
    mov     rdi, 1          ; fd: stdout
    lea     rsi, [rel msg]  ; pointer to string (RIP-relative for PIC)
    mov     rdx, msg_len    ; length
    syscall

    ; sys_exit(0)
    mov     rax, 60         ; syscall number: sys_exit
    xor     rdi, rdi        ; exit code: 0
    syscall
```

### 12.2 NASM Calling a C Function

```nasm
; call_c.asm — call printf from assembly
; Assemble: nasm -f elf64 call_c.asm -o call_c.o
; Link:     gcc call_c.o -o call_c   (gcc links libc automatically)

extern printf       ; declare external C function
global main         ; must be named main for gcc/glibc startup

section .data
    fmt     db  "The answer is: %d", 10, 0   ; format string, null-terminated

section .text
main:
    ; System V AMD64 ABI function prologue
    push    rbp
    mov     rbp, rsp
    and     rsp, -16            ; align RSP to 16-byte boundary

    ; printf(fmt, 42)
    lea     rdi, [rel fmt]      ; 1st arg: format string
    mov     esi, 42             ; 2nd arg: integer (use 32-bit to zero-extend)
    xor     eax, eax            ; AL = 0: no SSE args in variadic call
    call    printf

    ; Return 0 from main
    xor     eax, eax
    leave                       ; mov rsp, rbp; pop rbp
    ret
```

### 12.3 Assembler Directives

```nasm
; Data definition
db  0x41, 0x42     ; define bytes (ASCII "AB")
dw  1234           ; define word (2 bytes)
dd  3.14           ; define dword (4 bytes; float if followed by 'f')
dq  0xDEADBEEF     ; define qword (8 bytes)

; Repeat
times 16 db 0      ; 16 zero bytes

; Constants
MY_CONST    equ 42
BUFFER_SIZE equ 1024

; Sections
section .text        ; code
section .data        ; initialized data (read-write)
section .rodata      ; read-only data
section .bss         ; uninitialized data (use resb/resw/resd/resq)

bss_buf:    resb 1024   ; reserve 1024 bytes in .bss
bss_int:    resd 1      ; reserve 1 dword in .bss

; Alignment
align 16            ; align next item to 16-byte boundary
```

### 12.4 Build Pipeline

```bash
# Assemble to ELF object
nasm -f elf64 -g -F dwarf hello.asm -o hello.o

# Link with ld (bare, no libc)
ld hello.o -o hello

# Link with gcc (includes libc startup, allows calling C functions)
gcc hello.o -o hello -no-pie

# Inspect the result
objdump -d -M intel hello       # disassemble
readelf -a hello                 # full ELF info
strace ./hello                   # trace syscalls
```

---

## 13. GDB Assembly Debugging

### 13.1 Essential GDB Commands for Assembly

```bash
# Start GDB
gdb ./program
gdb -q ./program                # quiet mode (suppress banner)

# Set Intel syntax (default is AT&T)
(gdb) set disassembly-flavor intel

# Disassemble
(gdb) disassemble main          # disassemble function by name
(gdb) disassemble 0x401136      # disassemble from address
(gdb) disassemble /r main       # show raw bytes too
(gdb) disassemble /s main       # interleave source and asm (needs -g)
(gdb) x/20i $rip                # show 20 instructions from current RIP
```

### 13.2 Stepping

```bash
(gdb) stepi                     # (si) step one instruction (into calls)
(gdb) nexti                     # (ni) step one instruction (over calls)
(gdb) continue                  # (c) run until breakpoint
(gdb) finish                    # run until current function returns
```

### 13.3 Registers

```bash
(gdb) info registers            # (i r) show all registers
(gdb) info registers rax rbx    # show specific registers
(gdb) p/x $rax                  # print RAX in hex
(gdb) p/d $rsi                  # print RSI as signed decimal
(gdb) set $rax = 42             # modify a register
(gdb) p $rflags                 # show RFLAGS value
```

### 13.4 Memory Examination (x command)

```bash
; x/[count][format][size] address
; format: x=hex, d=decimal, u=unsigned, o=octal, t=binary, c=char, s=string, i=instruction
; size:   b=byte, h=halfword(2), w=word(4), g=giant(8)

(gdb) x/16xb $rsp               # show 16 bytes of stack in hex (byte units)
(gdb) x/8xg $rsp                # show 8 qwords of stack
(gdb) x/4xw 0x403000            # show 4 dwords at address
(gdb) x/s 0x402004              # show null-terminated string at address
(gdb) x/20i 0x401000            # show 20 instructions
(gdb) x/g $rbp+8                # show return address (8 bytes above saved RBP)
```

### 13.5 Breakpoints and Watchpoints

```bash
(gdb) break *0x401136           # breakpoint at raw address
(gdb) break main                # breakpoint at function
(gdb) break *main+10            # breakpoint 10 bytes into main
(gdb) watch *0x403000           # watchpoint: break when memory changes
(gdb) rwatch *0x403000          # break when memory is read
(gdb) awatch *0x403000          # break on read or write
(gdb) info breakpoints
(gdb) delete 1                  # delete breakpoint 1
```

### 13.6 GDB Python Scripting (for automation)

```python
# Load in GDB: source script.py
import gdb

class PrintStack(gdb.Command):
    def __init__(self):
        super().__init__("pstack", gdb.COMMAND_USER)

    def invoke(self, arg, from_tty):
        rsp = int(gdb.parse_and_eval("$rsp"))
        for i in range(8):
            addr = rsp + i * 8
            val = int(gdb.parse_and_eval(f"*(long long*){addr}"))
            print(f"[rsp+{i*8:2d}] = 0x{val:016x}")

PrintStack()
```

---

## 14. Performance-Critical Idioms

### 14.1 Zeroing Registers

```asm
; Slowest: 7-byte encoding
mov  rax, 0

; Faster: 5-byte encoding (but still loads immediate)
mov  eax, 0                ; zero-extends to RAX (4 bytes, saves 1)

; Fastest: 2-byte encoding, breaks dependency chain, no immediate
xor  eax, eax              ; RAX = 0 (zero-extends automatically)
; Modern CPUs: xor eax,eax is recognized as a "zero idiom" — no actual execution needed
```

### 14.2 LEA for Arithmetic

```asm
; Multiply by constants without IMUL (LEA is a single-cycle instruction)
lea  eax, [edi + edi*2]     ; eax = edi * 3
lea  eax, [edi*4]           ; eax = edi * 4
lea  eax, [edi + edi*4]     ; eax = edi * 5
lea  eax, [edi + edi*8]     ; eax = edi * 9

; Two-step for other multipliers
lea  eax, [edi*2]
lea  eax, [rax + edi*4]     ; eax = edi*2 + edi*4 = edi*6

; LEA for multi-operand addition (does not set flags)
lea  rax, [rdi + rsi + 4]   ; rax = rdi + rsi + 4 (no flags modified)
```

### 14.3 CMOV for Branchless Code

Branches that are hard to predict cause pipeline flushes (15–20 cycle penalty). Replace with conditional moves:

```asm
; Branchless absolute value of EAX (signed):
mov   edx, eax
sar   edx, 31           ; edx = 0 if eax >= 0, 0xFFFFFFFF if eax < 0 (arithmetic shift)
xor   eax, edx          ; flip bits if negative
sub   eax, edx          ; add 1 if negative (two's complement)

; Branchless min(rax, rbx):
cmp   rax, rbx
cmovg rax, rbx          ; if rax > rbx, rax = rbx

; Branchless clamp(val, lo, hi):
cmp   eax, ecx          ; val vs lo
cmovl eax, ecx          ; if val < lo, val = lo
cmp   eax, edx          ; val vs hi
cmovg eax, edx          ; if val > hi, val = hi
```

### 14.4 Avoid Memory Dependencies

Out-of-order CPUs handle register renaming automatically. Memory dependencies (store-then-load to the same address) create pipeline stalls:

```asm
; BAD: store-load forwarding penalty (potentially 5–15 cycles)
mov  [rsp-8], rax
mov  rbx, [rsp-8]      ; must wait for store to complete

; GOOD: keep value in register
mov  rbx, rax          ; no memory involved, 0 cycles (register rename)
```

### 14.5 Loop Structure Optimization

```asm
; Prefer counting DOWN to zero (saves a CMP instruction — TEST is free after DEC)
    mov   ecx, n
.loop:
    ; body
    dec   ecx
    jnz   .loop

; Unroll to reduce loop overhead (process 4 elements per iteration)
.loop:
    add   eax, [rdi]
    add   eax, [rdi+4]
    add   eax, [rdi+8]
    add   eax, [rdi+12]
    add   rdi, 16
    sub   ecx, 4
    jg    .loop
```

### 14.6 Instruction Latency Reference (Intel Skylake)

| Instruction             | Latency | Throughput (per cycle) |
|-------------------------|---------|------------------------|
| `MOV r, r`              | 0†      | 4                      |
| `ADD / SUB r, r`        | 1       | 4                      |
| `IMUL r, r`             | 3       | 1                      |
| `IDIV r`                | 35–90   | —                      |
| `LEA r, [base+idx*s+d]` | 3       | 1 (complex form)       |
| `LEA r, [base+offset]`  | 1       | 2 (simple form)        |
| `MOV r, [mem]`          | 4–12    | depends on cache       |
| `IMULPS xmm,xmm`        | 4       | 0.5                    |
| `VFMADD231PS ymm`       | 4       | 0.5                    |

† `MOV r, r` is eliminated at rename stage on modern Intel CPUs — zero execution latency.

---

## 15. Exercises

### Easy

1. **Register sub-register quiz:** Predict the value of RAX after each sequence. Verify in GDB.
   ```asm
   mov  rax, 0xDEADBEEFCAFEBABE
   mov  eax, 0x12345678
   ; RAX = ?
   mov  ax,  0xABCD
   ; RAX = ?
   mov  al,  0x00
   ; RAX = ?
   ```

2. **Flag observer:** After `cmp rax, rbx` where `rax = 5` and `rbx = 10`, what are the values of ZF, SF, CF, and OF? Write a small assembly program and verify with `info registers` in GDB.

3. **Branchless max:** Write an x86-64 function `int max(int a, int b)` using only `CMP` and `CMOV` — no conditional jumps. Verify it handles negative numbers.

4. **NASM hello:** Write, assemble, and link a complete "Hello, World!" using NASM and raw Linux syscalls (no libc). Add a second message that prints your name.

5. **Stack reading:** In GDB, break at the first instruction of a function. Use `x/16xg $rsp` to dump the stack. Identify: the return address, the saved frame pointer (if any), and any spilled arguments.

### Medium

6. **strlen assembly:** Implement `strlen` in NASM. Verify against the libc version with a test harness. Then optimize: process 8 bytes at a time using the bitmask trick shown in section 11.1.

7. **SIMD dot product:** Write a function in NASM (or C with AVX intrinsics) that computes the dot product of two 256-element float arrays using AVX `vmulps` and `vaddps`. Measure cycles with `RDTSC`. Compare to a scalar version.

8. **Binary search disassembly:** Write a binary search in C. Compile with `-O2` and `-O3`. In GDB or godbolt, find: where is the mid-point calculated? Does the compiler avoid division? Does `-O3` vectorize anything?

9. **Calling convention violator:** Write a C function that the compiler calls correctly. Then write an assembly wrapper that intentionally corrupts a callee-saved register (e.g., RBX). Call the wrapper from a C main that uses a local variable. Observe the crash or corruption.

10. **ARM64 translation:** Take this x86-64 function:
    ```asm
    strlen_scalar:
        xor  eax, eax
    .loop:
        cmp  BYTE [rdi + rax], 0
        je   .done
        inc  rax
        jmp  .loop
    .done:
        ret
    ```
    Translate it to ARM64 assembly manually. Verify the register mapping (X0 for arg, X0 for return on AArch64).

### Hard

11. **ELF loader:** Write a C program that reads a NASM-assembled ELF binary, maps its `.text` segment into memory with `mmap(PROT_READ|PROT_EXEC)`, and calls the entry function. Handle `PT_LOAD` segments. Test with a hand-written assembly function that returns a constant.

12. **SIMD memcpy:** Implement `memcpy` using AVX-512 (or AVX2 + unrolled loop). Handle alignment, remainder bytes, and the case where src and dst overlap. Benchmark against `glibc memcpy` using `perf stat`.

13. **JIT compiler:** Write a C program that generates x86-64 machine code at runtime (a simple expression evaluator — add, sub, mul of constants). Allocate an executable page with `mmap(PROT_READ|PROT_WRITE|PROT_EXEC)`, write opcodes into it, then call the page as a function pointer.

14. **Reverse engineering exercise:** Download a small CTF binary (e.g., from picoCTF). Use `objdump -d` and GDB to find the password-checking function. Identify the comparison logic in assembly. Patch the binary (using `dd` or Python) to always return "correct" — no source code allowed.

15. **Performance microbenchmark:** Implement three versions of a function that counts set bits in a 64-bit integer:
    - Naive: shift and count loop (64 iterations)
    - Kernighan: `n &= n-1` loop
    - Hardware: `POPCNT` instruction via `__builtin_popcountll`
    
    Use `RDTSC` before and after to count cycles. Run 1 billion calls each. Explain why the naive loop may perform similarly to Kernighan for random inputs.

### Solutions Sketch (Selected)

**Exercise 3 — Branchless max:**
```asm
; int max(int a, int b) — a in EDI, b in ESI
max:
    cmp   edi, esi
    mov   eax, edi      ; tentatively return a
    cmovl eax, esi      ; if a < b (signed less), return b
    ret
```

**Exercise 10 — ARM64 strlen:**
```asm
strlen_scalar:
    mov  x1, #0                 // i = 0
.loop:
    ldrb w2, [x0, x1]           // w2 = str[i]
    cbz  w2, .done              // if w2 == 0, done
    add  x1, x1, #1             // i++
    b    .loop
.done:
    mov  x0, x1                 // return i
    ret
```

**Exercise 13 — JIT skeleton:**
```c
#include <sys/mman.h>
#include <string.h>

typedef long (*fn_t)(void);

fn_t jit_compile_return42(void) {
    // machine code for: mov rax, 42; ret
    uint8_t code[] = { 0x48, 0xC7, 0xC0, 0x2A, 0x00, 0x00, 0x00,  // mov rax, 42
                        0xC3 };                                       // ret
    void *page = mmap(NULL, 4096,
                      PROT_READ | PROT_WRITE | PROT_EXEC,
                      MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    memcpy(page, code, sizeof(code));
    return (fn_t)page;
}

int main(void) {
    fn_t f = jit_compile_return42();
    printf("JIT result: %ld\n", f());   // prints 42
    munmap(f, 4096);
}
```

---

## Quick Reference Cards

### x86-64 Register Quick Map

```
Syscall args (Linux):   RAX(num), RDI, RSI, RDX, R10, R8, R9
Function args (SysV):   RDI, RSI, RDX, RCX, R8, R9
Function args (Win64):  RCX, RDX, R8, R9
Return value:           RAX (integer), XMM0 (float)
Callee-saved (SysV):    RBX, RBP, R12, R13, R14, R15
Callee-saved (Win64):   RBX, RBP, RDI, RSI, R12-R15, XMM6-XMM15
```

### Common Instruction Encodings (Intel Syntax)

```
48 89 C8          mov rax, rcx
48 31 C0          xor rax, rax
FF D0             call rax
C3                ret
90                nop
CC                int3  (debugger breakpoint)
0F 0B             ud2   (undefined instruction — intentional abort)
```

### Addressing Mode Summary

```
[reg]                      base only
[reg + disp8]              base + 8-bit signed offset
[reg + disp32]             base + 32-bit signed offset
[base + index*scale]       scale = 1, 2, 4, or 8
[base + index*scale + disp]
[RIP + disp32]             RIP-relative (PIC code, 64-bit only)
```

### Useful objdump / readelf Commands

```bash
objdump -d -M intel binary         # disassemble (Intel syntax)
objdump -d -M intel -j .text binary  # only .text section
readelf -h binary                  # ELF header
readelf -S binary                  # section headers
readelf -s binary                  # symbol table
readelf -r binary                  # relocations
nm -n binary                       # symbols sorted by address
addr2line -e binary 0x401136       # address to source line
```

---

*Previous:* [13 — Low-Level Programming](../13-low-level-programming/README.md)
