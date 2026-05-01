# CPU Microarchitecture Internals: A Deep Dive

> A production-grade reference covering modern out-of-order superscalar processors —
> frontend fetch through retirement, vendor-specific implementations, and performance analysis.

---

## Table of Contents

1. [Frontend: Fetch, Decode, and Branch Prediction](#1-frontend-fetch-decode-and-branch-prediction)
2. [Decode Width and the uop Cache](#2-decode-width-and-the-uop-cache)
3. [Register Renaming](#3-register-renaming)
4. [Reorder Buffer (ROB)](#4-reorder-buffer-rob)
5. [Issue / Scheduler](#5-issue--scheduler)
6. [Execution Units](#6-execution-units)
7. [Out-of-Order Window and Latency Hiding](#7-out-of-order-window-and-latency-hiding)
8. [Load/Store Units and Memory Disambiguation](#8-loadstore-units-and-memory-disambiguation)
9. [Intel Microarchitecture Deep Dive](#9-intel-microarchitecture-deep-dive)
10. [AMD Zen Microarchitecture](#10-amd-zen-microarchitecture)
11. [Apple M-Series Microarchitecture](#11-apple-m-series-microarchitecture)
12. [Power Management at Microarchitectural Level](#12-power-management-at-microarchitectural-level)
13. [Performance Counter Events](#13-performance-counter-events)
14. [Reading CPU Vendor Optimization Manuals](#14-reading-cpu-vendor-optimization-manuals)
15. [Exercises](#15-exercises)
16. [Key ASCII Diagrams](#16-key-ascii-diagrams)
17. [References](#17-references)

---

## 1. Frontend: Fetch, Decode, and Branch Prediction

### 1.1 Instruction Fetch

The frontend's job is to supply a continuous stream of decoded micro-operations (uops) to the out-of-order (OoO) backend. The theoretical limit is determined by the fetch width.

```
Instruction Fetch Pipeline (Skylake example):

  Cycle 1:  PC → ICache lookup (L1I, 32KB, 8-way set associative)
  Cycle 2:  16 bytes (128 bits) fetched per cycle from ICache
  Cycle 3:  Pre-decode: identify instruction boundaries (variable-length x86)
  Cycle 4:  Decode queue → instruction decoders
```

**Key bottlenecks:**
- L1I miss: ~15 cycles penalty → must fetch from L2 (256KB, unified)
- Instruction alignment: fetches aligned 16-byte blocks; a 14-byte instruction crossing a block boundary spans two fetches
- Branch taken: fetch redirects to branch target; if BTB misses, bubble while target is computed

### 1.2 Branch Prediction

Branch prediction is the single most impactful frontend optimization. A modern out-of-order CPU has 15–20 cycle branch penalty on mispredict. At 4 GHz with 1 branch per 10 instructions and 1% misprediction rate: one stall per 1000 cycles → ~1% IPC loss. At 5% misprediction: ~5% IPC loss from prediction alone.

#### 1.2.1 Bimodal (2-bit Saturating Counter)

The simplest predictor that outperforms 1-bit predictors for loop patterns.

```
2-bit saturating counter states (per branch address):

    Strongly   Weakly   Weakly   Strongly
    Not Taken  Not Taken  Taken   Taken
      (00)      (01)     (10)     (11)

  Transitions:
    taken:     state = min(state+1, 11)
    not-taken: state = max(state-1, 00)

  Predict taken if state in {10, 11}

  Advantage: loop exit (NT after many T) requires 2 mispredictions to
             stabilize — not 1 as with 1-bit predictor.
```

**PHT (Pattern History Table):** A table of 2^n 2-bit counters, indexed by the lower n bits of the branch PC. Typical size: 4K entries (12-bit index). Aliasing occurs when different branches map to the same entry.

#### 1.2.2 Two-Level Adaptive Predictor (Yeh & Patt, 1992)

Two-level predictors use a **branch history register (BHR)** — a shift register of the last N branch outcomes (T=1, NT=0) — concatenated or XORed with the branch PC to index the PHT.

```
Two-level (global history) predictor:

  Branch PC ──┐
              ├─→ XOR ──→ PHT index ──→ PHT[i] (2-bit counter) ──→ prediction
  GHR (N bit)─┘

  GHR update: shift left, insert outcome bit

  Variants:
    GAg: Global history, single PHT, no PC (all branches share one GHR, one PHT)
    GAs: Global history, per-set PHT (GHR indexes into PHT set)
    PAg: Per-branch history, single PHT
    PAs: Per-branch history, per-set PHT (most accurate, most hardware)
    gshare: GHR XOR PC → PHT (Intel P6 family)
```

**gshare** (McFarling, 1993): XOR of GHR and PC provides good distribution, reducing aliasing without a separate per-branch table.

#### 1.2.3 TAGE Predictor (Tagged Geometric History Length)

TAGE (Seznec & Michaud, 2006) is the dominant predictor in modern CPUs (used in Intel Ice Lake+, AMD Zen 3+, Samsung Exynos). It achieves near-optimal prediction accuracy.

```
TAGE structure:

  Base predictor (bimodal, indexed by PC[n:0])
  +
  T1: Tagged table, history length H1=5,   entry = {tag, counter, u-bit}
  T2: Tagged table, history length H2=11
  T3: Tagged table, history length H3=23
  T4: Tagged table, history length H4=46
  ...
  Tk: Tagged table, history length Hk (geometric: H_i = H_1 * r^(i-1))

  Lookup:
    All tables looked up simultaneously
    Index = hash(PC, GHR[0:H_i]) for table T_i
    Tag   = hash2(PC, GHR[0:H_i])
    Provider = longest-history table with a tag match
    Alternate = next-longest-history table with a tag match

  Prediction: provider's 3-bit counter (weakly/strongly/very-strongly taken/not-taken)

  Update:
    Correct prediction: increment provider's confidence counter
    Wrong prediction:   decrement provider, try to allocate in longer table
    Allocation: u-bit (usefulness) tracks recently useful entries to avoid thrashing
```

**TAGE accuracy on SPEC CPU2006:** ~2–4% misprediction rate vs. ~8% for 2-level predictors. Misprediction rate below 1% for most integer benchmarks on competitive hardware.

#### 1.2.4 Branch Target Buffer (BTB)

The BTB stores the predicted target address for taken branches. It is indexed by branch PC and stores the predicted target. A BTB miss means the CPU cannot begin fetching from the correct target for another cycle or more — effectively a pipeline bubble even if the direction prediction is correct.

```
BTB organization (Skylake example):
  - L1 BTB: 256 entries, 4 cycles latency, direct-mapped or 2-way
  - L2 BTB: 8192 entries, 7 cycles latency
  - L3 BTB (MSROM): ~20,000+ targets
  - Indirect branch predictor: predicts targets for JMP RAX, CALL RBX

  BTB entry: {tag[PC], target_PC, branch_type, partial_history}
```

#### 1.2.5 Return Stack Buffer (RSB)

The RSB is a LIFO (Last-In, First-Out) stack of predicted return addresses, managed by the CPU alongside the call stack:

```
RSB operation:

  CALL instruction:  push (return_addr = PC+len) onto RSB
  RET instruction:   pop RSB top as predicted return address

  RSB depth: 16 (Core 2), 24 (Skylake), 32 (Ice Lake)

  RSB underflow: if RSB is empty (more RETs than CALLs), prediction
                 falls back to BTB or zero — high misprediction rate
                 (avoid deep recursion that exhausts RSB for performance)
```

RSB is the basis of the **Retpoline** mitigation (Section 4 of the security file).

### 1.3 Instruction Decode

x86 variable-length instruction encoding (1–15 bytes) requires pre-decode to find instruction boundaries. Pre-decode processes 16–32 bytes per cycle to identify start bytes.

Full decode converts x86 instructions into uops:
- **Simple instructions:** 1 x86 instruction → 1 uop (MOV, ADD, immediate loads)
- **Complex instructions:** 1 x86 instruction → 2–4+ uops (PUSH, POP, IDIV, string ops)
- **Microcode (MSROM):** instructions >4 uops go to microcode sequencer (CPUID, RDRAND, REP MOVS)

#### 1.3.1 Macro-fusion and Micro-fusion

**Macro-fusion:** the decoder fuses two consecutive x86 instructions into a single uop, saving bandwidth through all pipeline stages.

```
Fuseable pairs (Intel, Haswell+):
  CMP reg, reg/imm followed by Jcc  → fused compare-and-branch (1 uop instead of 2)
  TEST reg, reg/imm followed by Jcc → fused test-and-branch

  Example:
    Before fusion:  CMP RAX, 0  (1 uop)  +  JNZ .label  (1 uop) = 2 ROB slots
    After fusion:   CMP+JNZ                                       = 1 ROB slot
```

**Micro-fusion:** a single x86 instruction that would normally produce 2 uops (e.g., a memory operand with RMW) is kept as one fused uop through the ROB, occupying 1 ROB slot but dispatching as 2 uops to execution units:

```
  ADD [mem], reg  →  normally: LOAD + ADD + STORE = 3 uops
  With micro-fusion in ROB: LOAD+ADD fused (1 ROB slot) + STORE (1 ROB slot)

  Benefit: conserves scarce ROB entries for instruction-level parallelism
  Constraint (Sandybridge+): indexed addressing modes un-laminate (de-fuse) at RAT stage
    ADD [rax + rbx*4], rcx  ← this de-laminates; avoid for critical loops
```

---

## 2. Decode Width and the uop Cache

### 2.1 Decode Width

Decode width is the number of instructions (and thus approximately uops) that can be decoded per cycle:

| Microarchitecture | Decode Width | Complex Decoders | Simple Decoders |
|-------------------|-------------|-----------------|-----------------|
| Intel Pentium 4   | 3-wide      | 1               | 2               |
| Intel Core 2      | 4-wide      | 1               | 3               |
| Intel Haswell     | 4-wide      | 1               | 3               |
| Intel Skylake     | 4-wide      | 1               | 3               |
| Intel Sunny Cove  | 5-wide      | 1               | 4               |
| Intel Golden Cove | 6-wide      | 1               | 5               |
| AMD Zen 1/2/3     | 4-wide      | 4 (all capable) | —               |
| AMD Zen 4         | 4-wide + 4  | 4 decode clusters| —              |
| Apple Firestorm   | 8-wide      | (unified)       | —               |

**Complex decoder** handles up to 4 uops from one x86 instruction.
**Simple decoders** handle only 1-uop instructions.

Intel's decode bottleneck: if a code sequence has many >1-uop instructions, only the complex decoder can handle them, limiting throughput to 1 instruction/cycle from that decoder.

**AMD symmetric decoders:** all four Zen decoders can handle multi-uop instructions (up to 2 uops each). This avoids the complex-decoder bottleneck for instruction mixes with occasional 2-uop instructions.

### 2.2 Decoded Stream Buffer (DSB) — Intel uop Cache

The uop cache (Intel calls it the Decoded ICache or DSB — Decoded Stream Buffer) stores already-decoded uops from the legacy decode pipeline, avoiding re-decoding hot code:

```
Intel uop Cache (Skylake):

  Size: 1536 uops (32 sets × 8 ways × 6 uops/line)
  Bandwidth: 6 uops/cycle (vs. 4 uops/cycle from legacy decode)
  Access latency: 5 cycles (same as L1I)

  DSB hit rate on typical workloads: 85–95% of uops come from DSB
  DSB miss: fall back to legacy decode (fetch → pre-decode → decode)

  DSB limitations:
    - Each 32-byte x86 code block maps to one DSB set based on PC[9:5]
    - Branching within a 32-byte block can cause an entry to be split
    - MSROM instructions bypass the DSB
    - Loop buffer (LSD — Loop Stream Detector): handles loops fitting in 64 uops
      with zero decode overhead (removed in Skylake after Erratum SKL150)
```

**Loop Stream Detector (LSD):** detects small loops that fit in the IDQ (Instruction Decode Queue) and replays them from the queue without accessing the DSB or fetch. Removed from Skylake due to a speculative execution erratum (SKL150) but present in earlier architectures.

---

## 3. Register Renaming

### 3.1 Why Renaming Enables Out-of-Order Execution

x86 has 16 general-purpose registers (RAX–R15). Without renaming, instructions that write the same architectural register create **Write-After-Write (WAW)** and **Write-After-Read (WAR)** hazards that force serial execution. These hazards are not true data dependencies — they are caused by register reuse.

```
Name hazards (without renaming force serial execution):

  ADD RAX, RBX    ; writes RAX (version 1)
  MOV RCX, RAX    ; reads RAX v1  — true dependency on RAX v1
  ADD RAX, RDX    ; writes RAX (version 2) ← WAR: must wait for MOV to read v1
  MOV RDX, RAX    ; reads RAX v2  — true dependency on RAX v2

With renaming (map RAX to physical registers P10, P12):
  ADD P10, P5     ; P10 = RAX v1
  MOV P11, P10    ; P11 = RCX; reads P10 — must wait for ADD
  ADD P12, P6     ; P12 = RAX v2; NO dependency on P10 or P11 → executes in parallel!
  MOV P13, P12    ; P13 = RDX; reads P12 — must wait for second ADD
```

The **rename stage** (also called the Register Alias Table, or RAT stage) assigns a free physical register to every instruction that writes a register, and translates source operands to their current physical register mapping.

### 3.2 Physical Register File (PRF) vs. Reorder Buffer Renaming

**PRF-based renaming (used in modern Intel, AMD, ARM):**
- Physical registers are separate from the ROB
- PRF holds all architectural + speculative register values
- Each ROB entry holds pointers to PRF entries (source + destination)
- On retirement, the old destination PRF entry is freed

```
PRF renaming (Intel P6 family through modern):

  RAT (Register Alias Table): maps arch register → current physical register
                              16 entries (one per architectural register)

  Free List: list of available physical register numbers

  Rename step for "ADD RAX, RBX":
    1. Allocate new PRF entry for destination RAX: e.g., P47
    2. Record old mapping: arch RAX was P31 (will be freed at retirement)
    3. Lookup source RBX: currently P22
    4. ROB entry: {opcode=ADD, dest=P47, src1=P22, src2=none, old_dest=P31}
    5. Update RAT: RAX → P47

  Intel Skylake PRF: 180 integer physical registers, 168 FP/SIMD physical registers
  AMD Zen 3 PRF: 192 integer physical registers
```

**ROB-based renaming (Intel NetBurst/Pentium 4):**
- ROB entries directly hold register values (the ROB IS the PRF)
- Retired values written back to a separate architectural register file (ARF)
- Simpler but limits PRF size to ROB size; reading operands from the ROB adds complexity

### 3.3 Free List Management

```
Free list lifecycle:

  +----------+     Rename stage     +----------+     Retire     +----------+
  | Free     |  ─────────────────>  | In-flight|  ─────────>   | Freed    |
  | physical |  allocate new dest   | physical |  free old     | physical |
  | register |                      | register |  dest mapping | register |
  +----------+                      +----------+               +----------+
       ^                                                              |
       +──────────────────────── recycle ────────────────────────────+

  On branch mispredict:
    - All physical registers allocated since the mispredict checkpoint are freed
    - RAT is restored to the checkpoint state (snapshot taken at each branch)
    - ROB entries after the mispredict are flushed
    - Typically 1–3 cycles to restore checkpoint + flush

  Intel checkpointing: RAT snapshot per branch (up to ~96 branches in-flight)
```

---

## 4. Reorder Buffer (ROB)

### 4.1 ROB Structure

The ROB is a circular buffer that holds all in-flight instructions from oldest (head) to newest (tail). Instructions enter at the tail (dispatch) and leave at the head (retirement).

```
ROB as circular buffer:

  oldest                                    newest
  (retire) ◄─────────────────────────────── (dispatch)
     │                                           │
     │  HEAD                              TAIL   │
     ▼                                           ▼
  +─────+─────+─────+─────+─────+─────+─────+─────+
  │ ROB │ ROB │ ROB │ ROB │ ROB │ ROB │ ROB │ ROB │
  │  0  │  1  │  2  │  3  │  4  │  5  │  6  │  7  │ ...
  +─────+─────+─────+─────+─────+─────+─────+─────+
     ▲
  Will retire next
  (must be "done" = all uops completed)

  Each ROB entry contains:
    - PC of instruction
    - uop type and opcode
    - Destination physical register number
    - Old destination physical register number (for free list on retire)
    - Exception information (if any)
    - Done bit: set when the uop completes execution
    - Exception bit: set if a fault occurred
```

### 4.2 ROB Sizes (Real Hardware)

| Microarchitecture    | ROB Entries | Year |
|----------------------|-------------|------|
| Intel Pentium Pro    | 40          | 1995 |
| Intel Core 2         | 96          | 2006 |
| Intel Haswell        | 192         | 2013 |
| Intel Skylake        | 224         | 2015 |
| Intel Sunny Cove     | 352         | 2019 |
| Intel Golden Cove    | 512         | 2021 |
| AMD Zen 2            | 224         | 2019 |
| AMD Zen 3            | 256         | 2020 |
| AMD Zen 4            | 320         | 2022 |
| Apple Firestorm      | ~630        | 2020 |
| Apple Everest        | ~630+       | 2022 |

### 4.3 Retirement

Retirement occurs in program order from the ROB head. Up to 4–6 uops retire per cycle (retirement width ≥ dispatch width to avoid becoming a bottleneck).

**Conditions for retirement:**
- The uop is at the ROB head
- The done bit is set
- No exception has occurred (or the exception is the oldest unhandled exception)

**On retirement:**
- Architectural register file (or RAT's "committed" mapping) updated
- Old physical register freed to the free list
- Store buffer entries written to L1D cache (stores cannot write cache until retirement)
- Branch history updated for branch predictor
- Performance counters incremented (e.g., INST_RETIRED)

### 4.4 Precise Exceptions

The ROB enables precise exceptions: when an exception occurs (page fault, divide-by-zero), the CPU can:
1. Retire all instructions up to but not including the faulting instruction (precise state)
2. Squash all instructions after the faulting instruction
3. Take the exception handler with architectural state reflecting exactly the fault point

Without a ROB, out-of-order completion would make it impossible to identify the exact architectural state at the fault point.

---

## 5. Issue / Scheduler

### 5.1 Reservation Stations

After rename, uops are dispatched to the **Unified Scheduler** (also called the Instruction Queue or Reservation Stations). The scheduler holds uops waiting for their source operands and for a free execution port.

```
Scheduler operation:

  Dispatch: uop enters scheduler with:
    - Source physical register numbers (src1, src2)
    - Ready bits: set if source is already in PRF (not waiting for producer)
    - Destination physical register number
    - Execution port(s) this uop can use

  Each cycle (wakeup + select):
    1. WAKEUP: when a uop completes, broadcast its destination PRF number
       All waiting uops check: "is my source this PRF number?" → set ready bit
    2. SELECT: among all ready uops (both sources ready), pick the oldest
       (or use age-based priority) that can execute on an available port
    3. DISPATCH to execution unit

  Scheduler must handle:
    - Load-use dependency: load result not available until 4–5 cycles later
      (if scheduler optimistically dispatches dependent uop too early → replay)
    - Long-latency operations: FP divide (12–29 cycles), memory (variable)
```

### 5.2 Unified vs. Distributed Schedulers

| Design | Description | Example |
|--------|-------------|---------|
| **Unified** | Single scheduler for all execution types | Intel P6, Sandybridge+ |
| **Distributed** | Separate scheduler per execution cluster | AMD K8/K10, Alpha 21264 |

**Unified scheduler advantages:** any ready uop can be sent to any compatible port without cross-cluster transfer latency. **Disadvantages:** single large structure is power-hungry and has longer wakeup latency.

Intel Skylake scheduler: 97 entries (unified RS — Reservation Station).
AMD Zen 3 scheduler: 4 integer schedulers × 24 entries + 2 FP schedulers × 36 entries.

### 5.3 Intel Execution Ports (Skylake)

```
Skylake Execution Port Assignments:

  Port 0: ALU, branch, MUL/IMUL, DIV, FP/SIMD (multiply, FMA, shuffle), AES
  Port 1: ALU, IMUL (hi), FP/SIMD (add, compare, convert)
  Port 2: Load + AGU (Address Generation Unit)
  Port 3: Load + AGU
  Port 4: Store data
  Port 5: ALU, SIMD shuffle, branch
  Port 6: ALU, branch, slow LEA
  Port 7: Store AGU

  ALU throughput: 4 per cycle (ports 0, 1, 5, 6)
  Load throughput: 2 per cycle (ports 2, 3)
  Store throughput: 1 per cycle (port 4 data + port 7 AGU)

Golden Cove changes (Alder Lake P-core):
  Port 0: ALU, JMP, MUL, FP-mul/FMA/AES, shuffle
  Port 1: ALU, LEA, FP-add/compare
  Port 2: AGU (for loads)
  Port 3: AGU (for loads)
  Port 4: Store data
  Port 5: ALU, LEA, shuffle, SIMD
  Port 6: ALU, JMP
  Port 7: AGU (for stores)
  Port 8: Store data 2 (additional store port vs. Skylake)
  Port 9: Store AGU 2 (additional store AGU)
  → 6 ALU, 2 load AGU, 2 store AGU, 2 store data ports
```

---

## 6. Execution Units

### 6.1 ALU Ports

Integer ALU operations (ADD, SUB, AND, OR, XOR, shifts, rotates) have 1-cycle latency and 1-cycle throughput on most modern CPUs. x86-64 has 4–6 ports capable of integer ALU.

**LEA instruction:** LEA uses the AGU and has 1-cycle (simple) or 3-cycle (complex with scale and 3 components) latency. "Slow LEA" is a well-known optimization pitfall:

```
Fast LEA (1 cycle):   LEA RAX, [RBX + offset]      — 2 components max, no scale
Slow LEA (3 cycles):  LEA RAX, [RBX + RCX*4 + 16]  — 3 components + scale → Port 1 only
```

### 6.2 FP/SIMD Units

Floating-point and SIMD operations have longer latencies:

```
Skylake AVX2 latency / throughput (cycles):
  FP ADD (packed):   4L / 0.5T   (2 per cycle via ports 0,1)
  FP MUL (packed):   4L / 0.5T   (2 per cycle via ports 0,1)
  FP FMA (packed):   4L / 0.5T   (2 per cycle, replaces ADD+MUL)
  FP DIV (scalar):   13-14L / 4T (throughput-limited, non-pipelined)
  FP DIV (packed):   13-14L / 8T
  FP SQRT (scalar):  14L / 7T
  PERMUTE/SHUFFLE:   3L / 1T (port 5)
  AES-NI (AESENC):   4L / 1T (port 0)
```

### 6.3 Load/Store Execution Units

Load units incorporate AGU (Address Generation Unit) + TLB lookup + L1D cache access in the critical path:

```
Load pipeline (Skylake):
  Cycle 1: AGU — compute effective address (base + index*scale + offset)
  Cycle 1: TLB lookup — virtual → physical address (L1 DTLB, 64 entries fully associative)
  Cycle 2: L1D tag + data access (32KB, 8-way, 4-cycle hit)
  Cycle 4: Data available (4-cycle L1 load-to-use latency)

  L1 hit:  4 cycles load-to-use
  L2 hit:  12 cycles
  L3 hit:  40 cycles (Skylake)
  DRAM:    150-250 cycles
```

---

## 7. Out-of-Order Window and Latency Hiding

### 7.1 The OoO Window

The out-of-order window is defined by the ROB size: it's the maximum number of instructions the CPU can hold in flight simultaneously. A larger window means the CPU can see farther ahead and find independent work to execute while waiting for high-latency operations.

**Intuition:** if a load takes 200 cycles (DRAM miss), the CPU needs 200 cycles × (dispatch width × IPC potential) instructions in flight to keep execution units busy. At 4 wide and IPC=3, that's 600 instructions needed to hide 200 cycles of memory latency. Intel Golden Cove with 512-entry ROB can theoretically hide ~170 DRAM-latency cycles.

```
Latency hiding with a large ROB:

  Time →
  ──────────────────────────────────────────────────────────
  Load A issued (DRAM miss, 200 cycles)
  │
  │  <── 200 cycles of independent work proceeds here ──>
  │  Instructions B, C, D, E, F, G, H... execute OoO
  │  (as long as they don't depend on Load A's result)
  │
  Load A result arrives → dependent instructions resume
  ──────────────────────────────────────────────────────────

  If ROB is too small (e.g., 96 entries), ROB fills before 200 cycles elapse
  → frontend stalls → no more work found → execution units idle → throughput drops
```

### 7.2 Working-Set Sensitivity

The OoO window interacts with the instruction footprint:
- Small ROB + small working set: ROB wraps quickly, fine
- Large ROB + large working set: instruction cache pressure; branch mispredicts waste more ROB space

**Practical implication:** loop unrolling increases instruction footprint but reduces branch overhead. The optimal unroll factor depends on ROB size and branch misprediction rate.

---

## 8. Load/Store Units and Memory Disambiguation

### 8.1 Store Buffer

The store buffer holds stores that have been dispatched (address and data computed) but not yet retired. Stores cannot commit to the L1D cache until retirement (to support precise exceptions and branch misprediction recovery).

```
Store buffer (Skylake): 56 entries
Load buffer  (Skylake): 72 entries
(Sunny Cove): 128 store entries, 192 load entries

Store-to-Load Forwarding:
  When a load's address matches a prior store in the store buffer,
  the store data is forwarded to the load without going to cache:

  Cycle 1: Load issues, checks store buffer for matching address
  Cycle 4: If match found, load receives data from store buffer (same latency as L1 hit)
  Cycle 4: If no match, data from L1D cache

  Forwarding constraint: store address must be known before load issues
  Forwarding block: partial overlap (store 4B, load 8B overlapping) → cannot forward
    → load must wait for store to commit to cache → ~12 cycle penalty
```

### 8.2 Memory Disambiguation (Conservative vs. Aggressive)

The CPU must determine whether a load may alias a prior store whose address is not yet known. This is the memory disambiguation problem.

**Conservative (wait):** stall the load until all prior store addresses are known. Safe but serializes memory operations.

**Aggressive (speculate):** assume the load does not alias any prior store and proceed. If wrong, replay the load (and all dependent uops) after the collision is detected.

```
Memory Dependency Prediction (Intel ML predictor):

  Intel uses a learned predictor that tracks whether a specific load PC
  has historically had aliasing stores. If it has (load-store alias detected),
  the predictor inserts a stall next time. If not (clean history), speculates.

  Conservative path (predicted alias):
    Store  ──wait──► Load

  Aggressive path (predicted no alias):
    Store
    Load  ─── (speculative, concurrent with store) ───►
    If alias detected: reload replayed (12-20 cycle penalty)
    If no alias: correct, no penalty
```

### 8.3 Prefetching

Hardware prefetchers detect access patterns and prefetch data before it is needed:

```
Intel Skylake hardware prefetchers:
  L1D cache:
    - Adjacent Cache Line Prefetcher: prefetches the next cache line
    - IP-based Stride Prefetcher: learns per-instruction stride, prefetches ahead
  L2 cache:
    - Streamer: detects sequential streams, prefetches up to 20 lines ahead
    - Spatial Prefetcher (256B region): prefetches spatial neighbors

  Prefetch effectiveness:
    Regular stride: near-perfect (95%+ hit rate)
    Pointer chasing: ineffective (address not known until previous load completes)
    Irregular: partially effective (stride predictor has limited history)
```

---

## 9. Intel Microarchitecture Deep Dive

### 9.1 Skylake (2015) — Sky Lake

The Skylake architecture defined Intel's competitive direction for six generations (Skylake, Kaby Lake, Coffee Lake, Whiskey Lake, Comet Lake all reuse the same core).

Key Skylake parameters:
- **Decode:** 4-wide (1 complex + 3 simple)
- **uop Cache (DSB):** 1536 uops, 6 uop/cycle bandwidth
- **Rename:** 4 uops/cycle
- **Scheduler (RS):** 97 entries, unified
- **ROB:** 224 entries
- **PRF:** 180 integer, 168 FP/SIMD
- **Execution ports:** 8 ports (see Section 5.3)
- **Load/Store:** 2 load + 1 store per cycle
- **L1D:** 32KB, 8-way, 4-cycle latency
- **L2:** 256KB, 12-cycle latency
- **L3:** 1–2MB per core, ~40 cycle latency

```
Skylake Pipeline (19 stages):

  Stage 1-5:   Branch Prediction (BTB/TAGE/RSB lookup)
  Stage 1-5:   IFetch (L1I, 16B/cycle)
  Stage 6:     Pre-Decode (16B → instruction boundaries)
  Stage 7-8:   Instruction Queue + Micro-Decode
  Stage 9-10:  Decode (4-wide)
  Stage 11:    uop Queue (IDQ, 64 entries)
  Stage 12:    Allocate / Rename (4 uops/cycle)
  Stage 13:    Reorder Buffer allocation
  Stage 14:    Dispatch to Reservation Station
  Stage 15-N:  Execute (execution unit latency)
  Stage N+1:   Writeback → PRF
  Stage M:     Retire (4 uops/cycle)
```

### 9.2 Ice Lake (Sunny Cove, 2019)

Sunny Cove (microarchitecture for Ice Lake CPUs) was the first major architectural update since Skylake (2015):

**Key changes from Skylake:**
- **Decode:** 5-wide (from 4)
- **ROB:** 352 entries (from 224, +57%)
- **RS:** 160 entries (from 97, +65%)
- **Load buffers:** 128 (from 72)
- **Store buffers:** 72 (from 56)
- **L1D:** 48KB (from 32KB)
- **L2:** 512KB (from 256KB)
- **TAGE branch predictor** replaces the older gshare-based predictor → fewer mispredictions
- **AVX-512 support:** 512-bit SIMD execution via 256-bit wide units (2 cycles for AVX-512)

**Performance improvement over Skylake:** ~18% IPC improvement on SPECint, ~20% on SPECfp.

### 9.3 Alder Lake (Golden Cove P-core + Gracemont E-core, 2021)

Alder Lake introduced **hybrid architecture** — high-performance P-cores (Performance) and high-efficiency E-cores (Efficient) on the same die.

```
Alder Lake Hybrid Die:

  +─────────────────────────────────────────────────────────────────+
  │                        Alder Lake Die                           │
  │                                                                 │
  │  P-core Cluster                    E-core Cluster               │
  │  +-----------+  +-----------+      +─────+─────+─────+─────+    │
  │  │ P-core 0  │  │ P-core 1  │  ... │ E0  │ E1  │ E2  │ E3  │   │
  │  │(Golden    │  │(Golden    │      │(Gracemont Cores)      │   │
  │  │ Cove)     │  │ Cove)     │      +─────+─────+─────+─────+    │
  │  │ L2=1.25MB │  │ L2=1.25MB │      │  Shared L2: 2MB     │    │
  │  +-----------+  +-----------+      +─────────────────────+     │
  │                                                                 │
  │          Shared L3 Cache (3MB per "tile")                       │
  │                Intel Thread Director (ITD)                      │
  +─────────────────────────────────────────────────────────────────+

P-core (Golden Cove) specs:
  Decode: 6-wide
  ROB: 512 entries
  RS: 180 entries
  Execution ports: 10 (6 ALU, 2 load, 2 store AGU, 2 store data)
  L1D: 48KB

E-core (Gracemont) specs:
  Decode: 6-wide instruction fetch, 4-wide rename/dispatch
  In-order execution (modern in-order with some OoO for memory)
  Area: ~4 E-cores per 1 P-core area
  Power: ~4x lower than P-core
```

**Intel Thread Director (ITD):** Hardware mechanism that classifies threads by their microarchitectural behavior (compute-intensive vs. OS/memory-intensive) and signals the OS scheduler to place threads on the appropriate core type. The OS sees ITD recommendations via an architectural feedback interface.

---

## 10. AMD Zen Microarchitecture

### 10.1 Zen 1 (2017)

AMD's return to competitive desktop CPUs after the Bulldozer era. Key innovations:

- **Symmetric decode:** 4 decoders, all capable of 1–2 uop instructions (no Intel-style complex/simple split)
- **CCX (Core Complex):** 4 cores sharing 8MB L3 cache; two CCXs per die in consumer CPUs
- **Infinity Fabric:** high-speed interconnect between CCXs and between CPU and memory controller
- **Issue queues:** 4 integer schedulers + 2 FP schedulers (distributed)
- **ROB:** 192 entries

**Zen 1 weakness:** L3 access latency between CCXs (~33ns) penalized workloads with cross-CCX data sharing.

### 10.2 Zen 2 (2019)

Key improvements:
- **Die separation:** CPU chiplets (7nm) + I/O die (12nm). Reduces cost: only the compute dies use expensive 7nm.
- **CCX change:** doubled L3 to 16MB per CCX, reducing cross-CCX traffic
- **ROB:** 224 entries (from 192)
- **Wider data paths:** FP: 256-bit execution units (was 128-bit in Zen 1, required 2 cycles for 256-bit AVX2)
- **Larger load/store buffers:** 72 load queue entries (from 44)

**Zen 2 IPC improvement:** ~15% over Zen 1.

### 10.3 Zen 3 (2020)

Arguably the most significant Zen revision:

- **Unified CCX:** merged 2 CCXs (8 cores) into a single 32MB L3-sharing complex. All 8 cores share one L3 pool.
  - Before Zen 3: cross-CCX L3 latency ~33ns
  - After Zen 3: all cores share L3 → latency halved for previously cross-CCX accesses
- **TAGE branch predictor** upgrade → fewer mispredictions
- **ROB:** 256 entries (from 224)
- **Scheduler:** 4 × 24-entry integer + 2 × 36-entry FP schedulers (merged from 6+2 in Zen 2)
- **Dispatch width:** 6 uops/cycle (from 5)
- **Op cache:** 4096 entries (doubled from Zen 2)

**Zen 3 IPC improvement:** ~19% over Zen 2 — largest single-generation jump in AMD's roadmap.

### 10.4 Zen 4 (2022) — Raphael / Genoa

- **Node:** TSMC 5nm (from 7nm)
- **New ISA features:** AVX-512 (two 256-bit FP pipes fused = 512-bit throughput), VNNI (vector neural network instructions), BFloat16
- **ROB:** 320 entries (from 256)
- **L1D:** 48KB (from 32KB)
- **L2:** 1MB per core (from 512KB)
- **L3:** 32MB per 8-core CCD (same L3 per core as Zen 3)
- **Decode:** 4-wide (unchanged), but increased op cache to 8192 entries

```
Zen 4 CCD (Core Complex Die) layout:

  8 cores, each with: L1I 32KB, L1D 48KB, L2 1MB
  Shared L3: 32MB (4MB per core)

  +---------+---------+---------+---------+
  | Core 0  | Core 1  | Core 2  | Core 3  |
  | L2 1MB  | L2 1MB  | L2 1MB  | L2 1MB  |
  +---------+---------+---------+---------+
  |           Shared L3: 32MB             |
  +---------------------------------------+
  | Core 4  | Core 5  | Core 6  | Core 7  |
  | L2 1MB  | L2 1MB  | L2 1MB  | L2 1MB  |
  +---------+---------+---------+---------+
```

**Zen 4 vs Zen 3 IPC:** ~13% improvement on single-threaded workloads.

---

## 11. Apple M-Series Microarchitecture

### 11.1 Overview and Design Philosophy

Apple's in-house ARM-based CPUs (A-series for iPhone/iPad, M-series for Mac) prioritize single-thread performance and power efficiency above all else. Apple does not publish detailed microarchitecture specifications; these numbers come from third-party reverse-engineering.

### 11.2 Firestorm (M1 P-core, 2020)

Apple Firestorm is one of the widest out-of-order cores ever built for a consumer product:

```
Firestorm P-core approximate specs (from microarchitectural testing):

  Frontend:
    Decode width:    8 uops/cycle  (vs Intel's 4-6)
    Branch predictor: TAGE-based, very deep history
    BTB:             ~7000 entries (L0), large L1/L2 BTB
    uop cache:       Likely present (not confirmed)

  Backend:
    ROB:             ~630 entries  (vs Intel Sunny Cove: 352)
    Issue queues:    4 integer + 2 FP + 2 LD/ST schedulers (estimated)
    Integer execute: 6 ALU pipes
    FP/SIMD:         4 × 128-bit FP units (fused as 2 × 256-bit for ASIMD)
    Load/Store:       4 load pipes + 2 store pipes per cycle

  Cache:
    L1I: 192KB (vs Intel's 32-48KB)
    L1D: 128KB (vs Intel's 32-48KB)
    L2:  12MB shared (M1), 16–24MB (M2/M3)

  Memory:
    Unified memory (CPU+GPU share LPDDR4X/LPDDR5)
    Memory bandwidth: M1: 68 GB/s, M2: 100 GB/s, M3: 150 GB/s
    Memory latency: ~80 cycles L2 hit (due to large L2, slower absolute latency)
```

### 11.3 Why the Massive ROB Matters

With 630 ROB entries vs Intel's 224 (Skylake), Firestorm can hide 2.8× more memory latency. At 4 GHz and 4 IPC, the machine processes 16 uops/cycle × 200 cycles DRAM latency = 3200 uops of independent work needed to hide one DRAM miss. A 630-entry ROB provides ~39 additional cycles of window — meaningful but not complete.

The real advantage: Firestorm can hold more independent iterations of a loop in flight simultaneously. With 630 ROB entries, a loop with 10 instructions/iteration can have 63 iterations in flight at once — a key advantage for pointer-chasing workloads.

### 11.4 Icestorm (M1 E-core, 2020)

```
Icestorm E-core:
  Decode width:  4-wide
  ROB:           ~128 entries
  Issue:         4 execution units
  L1I: 64KB, L1D: 64KB
  Power: ~1/10th of Firestorm
  Performance: ~35% of Firestorm single-thread
  Efficient for:  background tasks, light apps, IO-bound work
```

Apple's asymmetric core configuration predates ARM's big.LITTLE by quality, not just quantity.

---

## 12. Power Management at Microarchitectural Level

### 12.1 Dynamic Voltage and Frequency Scaling (DVFS)

CPU power is dominated by dynamic power: P = C × V^2 × f, where C is the switching capacitance, V is supply voltage, and f is frequency.

The key insight: **voltage and frequency must be scaled together**, because minimum operating voltage (V_min) scales approximately linearly with frequency (higher frequencies require more timing margin, hence higher voltage):

```
Power scaling:
  Halve frequency → can halve voltage (approximately)
  P ∝ V^2 × f ∝ (f)^2 × f = f^3

  So halving frequency → 1/8 the power for the same work
  (but takes 2× longer, so performance-normalized: 1/4 the energy)

  Energy ∝ P × time = V^2 × f × (1/f) = V^2 (constant frequency terms cancel)
  → Energy is primarily voltage-determined
```

DVFS control loop:
```
  OS / Power Management Unit (PMU) monitors:
    - CPU utilization (% busy cycles via hardware counters)
    - Temperature (on-die thermal sensors)
    - Power consumption (voltage regulator current sensing)
    - Battery state (on mobile)

  Control loop (running every ~1ms):
    if (utilization > high_threshold AND temperature < T_max AND power < P_budget):
        raise frequency + voltage (P-state transition)
    elif (utilization < low_threshold):
        lower frequency + voltage
    elif (temperature > T_junction_max):
        lower frequency (throttle)
```

### 12.2 Turbo Boost / Precision Boost

Intel Turbo Boost 2.0 / AMD Precision Boost 2 allow a core to run above its rated TDP frequency when:
- Thermal headroom exists (die temperature below threshold)
- Power envelope allows (total package power below TDP)
- Fewer than all cores are active (multicore turbo limit vs. single-core turbo limit)

```
Example: Intel Core i9-12900K (Alder Lake) frequency table:

  Scenario             P-core freq  E-core freq  Power
  ─────────────────────────────────────────────────────
  Base (all cores)     3.2 GHz      2.4 GHz      125W
  All-core Turbo       5.1 GHz      3.9 GHz      241W (PL2 short-term)
  Single-core Turbo    5.2 GHz      —            —

  AMD Ryzen 9 7950X:
  Base:                4.5 GHz      all cores    170W
  Max Boost (1 core):  5.7 GHz      single core  (PBO: 230W)
```

### 12.3 Energy-Delay Product (EDP)

EDP = Energy × Delay = P × t × t = P × t^2. Minimizing EDP is a common optimization target for workloads with a deadline or batch-processing context.

```
EDP = Energy × Delay
    = (P × t) × t
    = C × V^2 × f × (N/f) × (N/f)     [N = instruction count]
    = C × V^2 × N^2 / f

  Minimizing EDP:
    dEDP/df = 0 → operate at the frequency where dV/df × 2CV × N^2/f - C×V^2×N^2/f^2 = 0
    → optimal frequency is where marginal voltage gain = marginal frequency gain
    → in practice, slightly below peak turbo frequency

  Rule of thumb: running at ~80% of peak frequency gives similar performance
  with ~50% lower power on a V^2 basis → better EDP than running at maximum turbo
```

### 12.4 Clock Gating and Power Gating

**Clock gating (fine-grained, cycle-by-cycle):** When an execution unit has no work, its clock is gated (disconnected) so the flip-flops in that unit do not toggle → zero dynamic power for that unit. Modern CPUs gate at the granularity of individual functional units, sub-pipelines, and even individual pipeline stages.

**Power gating (coarser, millisecond timescale):** When a core or cache is idle for an extended period, its power rails are shut off (VGOOD signal removed). The core state is saved to SRAM (which has its own retention supply), then power is removed from logic. Intel's C-states implement this:

```
Intel C-states (deeper = more power savings, longer wakeup latency):
  C0: Active
  C1: Halt (clock halted, ~1 μs wakeup)
  C1E: Enhanced halt (slight voltage drop)
  C3: Sleep (~100 μs wakeup, L2 flush to L3)
  C6: Deep sleep (~1 ms wakeup, core voltage off, context saved in on-die SRAM)
  C10: Package C10 (~10 ms wakeup, all clocks off, near-zero power)
```

---

## 13. Performance Counter Events

### 13.1 Core Performance Monitoring Unit (PMU)

The PMU provides hardware counters that count microarchitectural events. On x86, performance counters are accessed via Model-Specific Registers (MSRs):

- `IA32_PERFEVTSELx` (0x186–0x189): configure which event to count, privilege level
- `IA32_PMCx` (0x0C1–0x0C4): the counter register itself (read/write)
- Up to 8 programmable + 3 fixed counters (Skylake)

### 13.2 Key Events and Their Microarchitectural Meaning

```
Event name                  | Event code | What it measures
────────────────────────────────────────────────────────────────────────────
INST_RETIRED.ANY            | 0x00 C0    | Instructions that retired (not squashed)
                            |            | Use: IPC = INST_RETIRED / CPU_CLK_UNHALTED

CPU_CLK_UNHALTED.THREAD     | 0x00 3C    | Cycles the core was not halted
                            |            | Use: wall-clock cycles, effective frequency

BR_MISP_RETIRED.ALL_BRANCHES| 0x00 C5    | Mispredicted branches retired
                            |            | Misprediction rate = BR_MISP / BR_RETIRED
                            |            | Target: <0.5% for well-predicted code

L1D_PEND_MISS.PENDING       | 0x01 48    | L1D miss demand loads outstanding per cycle
                            |            | Use: average L1D miss latency = PENDING / MISS_COUNT

CYCLE_ACTIVITY.STALLS_L3_MISS| 0x06 A3  | Cycles stalled waiting for L3 miss (DRAM)
                            |            | High value → memory bandwidth/latency bottleneck

UOPS_DISPATCHED.THREAD      | 0x01 B1    | uops dispatched to execution
                            |            | vs UOPS_RETIRED to find squashed work

RS_EVENTS.EMPTY_CYCLES      | 0x01 5E    | Cycles where Reservation Station was empty
                            |            | = backend was fully idle, frontend starvation

IDQ_UOPS_NOT_DELIVERED.CORE | 0x01 9C    | uop slots not delivered by frontend
                            |            | High = frontend bottleneck (icache miss, BTB miss)

UOPS_EXECUTED.STALL_CYCLES  | 0x04 B1    | Cycles with no uops dispatched to any port
                            |            | = backend stall

OFFCORE_REQUESTS.DEMAND_DATA_RD| 0x01 B0 | Demand data reads that missed L2
                            |            | Use: L3 miss rate, DRAM traffic

MEM_LOAD_RETIRED.L3_MISS    | 0x20 D1    | Loads that missed the L3 cache
                            |            | Each = ~200 cycle stall

DTLB_LOAD_MISSES.MISS_CAUSES_A_WALK| 0x01 08 | TLB misses requiring page table walk
                            |            | Each = 10-50 cycles (vs 1 cycle TLB hit)
```

### 13.3 Top-down Microarchitecture Analysis (TMA)

Intel's TMA methodology categorizes cycles into four buckets:

```
TMA Hierarchy:

  Total Slots (4 × cycles on 4-wide machine)
  ├── Frontend Bound  (TOPDOWN.FRONTEND_BOUND)
  │   ├── Fetch Latency  (icache miss, iTLB miss, branch redirect)
  │   └── Fetch Bandwidth  (decoder throughput limit)
  │
  ├── Backend Bound  (TOPDOWN.BACKEND_BOUND)
  │   ├── Core Bound  (execution unit bottleneck, port saturation)
  │   └── Memory Bound  (L1/L2/L3/DRAM miss stalls)
  │
  ├── Bad Speculation  (TOPDOWN.BAD_SPECULATION)
  │   ├── Branch Misprediction
  │   └── Machine Clear (memory ordering, SMC, etc.)
  │
  └── Retiring  (TOPDOWN.RETIRING)
      └── Base  (useful work: this is what we want maximized)

  Tools: Intel VTune, Linux perf (perf stat -M TopdownL1), toplev.py
```

### 13.4 Using perf on Linux

```bash
# Count basic events for a process
perf stat -e instructions,cycles,branches,branch-misses,cache-misses ./myapp

# Topdown Level 1 metrics
perf stat -M TopdownL1 ./myapp

# Profile with sampling, record 1000 Hz
perf record -F 1000 -g ./myapp
perf report --stdio

# Count L3 misses during a specific phase
perf stat -e LLC-load-misses,LLC-store-misses ./myapp

# Annotate hot loops with assembly
perf annotate --stdio -l

# Typical output interpretation:
#   IPC > 3.0:  excellent (backend-efficient code)
#   IPC 1.5-3:  average
#   IPC < 1.0:  likely memory bound or severe misprediction
#   branch-miss-rate > 2%: significant prediction pressure
#   LLC-load-miss > 1/1000 instructions: memory-bound
```

---

## 14. Reading CPU Vendor Optimization Manuals

### 14.1 Intel 64 and IA-32 Architectures Optimization Reference Manual

Available free from intel.com (Document 248966). Structure:

```
Volume organization:
  Chapter 1:  Microarchitecture overview (high-level)
  Chapter 2:  Intel Core microarchitecture specifics
  Chapter 3:  Instruction latency/throughput tables (the most-used reference)
  Chapter 4:  Optimizing for SIMD
  Chapter 5:  Optimizing memory access
  Chapter 8:  Optimizing for multi-core (cache coherence, false sharing)
  Appendix B: Model-specific performance events (per CPU model)
  Appendix C: Instruction latency tables

How to read instruction latency tables:
  "Latency": cycles from when operands are ready to when result is ready
  "Throughput": minimum cycles between consecutive issues of same instruction
              (= 1 / maximum throughput)
  "Ports": which execution ports can execute this instruction

  Example entry for VFMADD132PS (AVX2 FMA):
    Latency:    4  (result ready 4 cycles after operands)
    Throughput: 0.5  (can issue one every 0.5 cycles = 2/cycle)
    Port:       0, 1
```

### 14.2 AMD Software Optimization Guide

Available from amd.com. Key sections:
- Chapter 1: Zen microarchitecture overview
- Chapter 2: Branch prediction hints
- Chapter 3: Integer optimization
- Chapter 4: Floating-point and SIMD
- Appendix: Instruction throughput and latency (per Zen generation)

### 14.3 AGNER FOG's Tables

Agner Fog (agner.org) maintains the most detailed and accurate instruction tables across Intel and AMD CPUs, updated for every generation. Often more accurate than vendor documentation:

```
agner.org/optimize:
  - instruction_tables.pdf: latency/throughput for every instruction on every CPU
  - microarchitecture.pdf: detailed pipeline descriptions
  - optimizing_assembly.pdf: practical optimization guide
  - calling_conventions.pdf: ABI references
```

### 14.4 Practical Optimization Workflow

```
1. Profile first (never optimize blindly)
   perf stat / VTune → identify bottleneck category (frontend/backend/memory)

2. If frontend-bound:
   - Check icache miss rate → reduce code size, improve locality
   - Check branch misprediction → improve predictor-friendliness
   - Profile DSB coverage (Intel VTune "DSB Coverage" metric)

3. If backend bound - core:
   - Identify saturated execution port → reduce pressure on that port
   - Look for dependency chains → break them with independent operations
   - Check for slow instructions (FP divide, IDIV) → use approximations/shifts

4. If backend bound - memory:
   - Check L1/L2/L3 miss rates → improve cache locality
   - Consider prefetching (_mm_prefetch) for predictable patterns
   - Check TLB miss rate → use huge pages (madvise MADV_HUGEPAGE)
   - Profile false sharing (PERF_COUNT_HW_CACHE_MISSES on shared data)

5. Measure after every change: perf stat before and after
```

---

## 15. Exercises

### Easy

1. **IPC Measurement:** Write three microbenchmarks: (a) pure integer ALU chain (dependent adds), (b) independent integer ALU (4 separate dependency chains in a loop), (c) pointer-chasing linked list traversal. Measure IPC with `perf stat`. Explain the difference.

2. **Branch Predictor Sensitivity:** Write a loop that iterates 10^8 times. Make the loop branch (a) always taken, (b) alternating T/NT, (c) random T/NT from a precomputed array. Measure branch misprediction rate and execution time.

3. **Cache Hierarchy Latency:** Write a pointer-chasing benchmark that follows a pointer chain. Make the chain fit in (a) L1, (b) L2, (c) L3, (d) DRAM by adjusting the number of nodes. Plot latency vs. working set size to reveal the cache hierarchy.

4. **Store-to-Load Forwarding:** Write a microbenchmark that does a store followed immediately by a load to the same address. Measure latency. Then add 100 instructions between the store and load and measure again. Explain the difference in terms of store buffer forwarding.

### Medium

5. **Dependency Chain Analysis:** Write a loop where the next iteration depends on the previous result (serial dependency). Compare to a version that uses 4-way unrolling to break the chain. Measure speedup. Calculate the theoretical limit from execution unit latency.

6. **False Sharing Demonstration:** Create two threads, each incrementing a counter. (a) Place both counters in the same 64-byte cache line. (b) Pad each counter to its own cache line. Measure the performance difference. Use `perf c2c` (cache-to-cache) to measure the sharing traffic.

7. **uop Cache Profiling:** Write a hot loop that (a) fits in the uop cache (< 1500 uops), (b) exceeds the uop cache. Use Intel VTune's "DSB Coverage" metric or `perf stat -e idq.dsb_uops,idq.mite_uops` to verify which path is used. Measure the throughput difference.

8. **TAGE Predictor Stress:** Design a branch pattern that defeats the bimodal predictor (2-bit counter) but is easily predicted by TAGE (history-based). This requires a pattern that repeats with a period > 2. Measure misprediction rates using `perf stat -e branch-misses`.

### Hard

9. **ROB Size Estimation:** Design a microbenchmark that reveals the ROB size. The technique: insert a chain of N dependent loads (each load chases a pointer). The throughput of a parallel workload drops when N exceeds the ROB size (loads can no longer hide latency of each other). By varying N, plot throughput vs. N to find the knee that corresponds to the ROB size.

10. **Execution Port Contention:** Using Intel intrinsics, write a kernel that saturates only Port 0 (MUL instructions). Then add SIMD shuffles (Port 5). Observe throughput with `perf stat -e uops_dispatched_port_port_0,uops_dispatched_port_port_5`. Then balance the work to achieve maximum throughput.

11. **Memory Bandwidth Saturation:** Write a streaming memory benchmark that maximizes DRAM bandwidth. Use non-temporal stores (`_mm256_stream_si256`) and prefetches. Measure achieved bandwidth. Then write a workload that minimizes cache reuse and compare the achieved bandwidth to the theoretical maximum from the memory controller's specifications.

12. **TMA Full Analysis:** Profile a real workload (e.g., SQLite query, zlib compression, FFT) with Intel VTune or `toplev.py`. Identify the primary bottleneck at TMA Level 3. Propose and implement one optimization. Measure the speedup and verify the bottleneck shifts to a different TMA category.

---

## 16. Key ASCII Diagrams

### Full Out-of-Order Pipeline

```
                    CPU MICROARCHITECTURE PIPELINE
═══════════════════════════════════════════════════════════════════════

 FRONTEND
 ┌─────────────────────────────────────────────────────────────────┐
 │                                                                 │
 │  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐    │
 │  │  Branch  │   │  L1I     │   │  Pre-    │   │  Decode  │    │
 │  │Predictor │──▶│  Cache   │──▶│  Decode  │──▶│  4-6     │    │
 │  │TAGE/BTB/ │   │  32KB    │   │(find instr│   │  wide    │    │
 │  │  RSB     │   │  8-way   │   │boundaries)│   │          │    │
 │  └──────────┘   └──────────┘   └──────────┘   └────┬─────┘    │
 │       ▲                                              │          │
 │       │ feedback                              Macro/  │          │
 │       │ (outcomes)                          Micro-fusion        │
 └───────┼──────────────────────────────────────────────┼─────────┘
         │                                              │
         │                                              ▼
 ┌───────┼──────────────────────────────────────────────────────────┐
 │       │         uop Cache (DSB) ──▶ IDQ (Instruction Decode Queue│
 │       │         1536 uops, 6/cyc    64 entries                   │
 │       │                                    │                     │
 │  ┌────┴────────────────────────────────────▼──────────────────┐  │
 │  │              RENAME / ALLOCATE  (4-6 uops/cycle)           │  │
 │  │                                                            │  │
 │  │  Register Alias Table (RAT):  arch_reg → phys_reg          │  │
 │  │  Physical Register File (PRF): 180 INT + 168 FP entries     │  │
 │  │  Free List: available physical registers                    │  │
 │  │  ROB Allocate: assign ROB entry to each uop                │  │
 │  └───────────────────────┬────────────────────────────────────┘  │
 │                          │                                        │
 │   ┌──────────────────────▼──────────────────────────────────┐    │
 │   │            REORDER BUFFER (ROB) — 224-512 entries        │    │
 │   │  [HEAD: retire] ←────────────────────────── [TAIL: alloc]│    │
 │   │  tracks: done?, exception?, dest phys reg, old phys reg  │    │
 │   └──────────────────────┬──────────────────────────────────┘    │
 │                          │  (dispatch to RS when ready)          │
 │   ┌──────────────────────▼──────────────────────────────────┐    │
 │   │         RESERVATION STATION (RS) — 97-180 entries        │    │
 │   │  Wakeup: broadcast completed phys reg tag                │    │
 │   │  Select: pick oldest ready uop per port                  │    │
 │   └──────┬──────┬──────┬──────┬──────┬──────┬──────┬───────┘    │
 │          │      │      │      │      │      │      │             │
 │         P0     P1     P2     P3     P4     P5     P6     P7      │
 │          │      │      │      │      │      │      │      │      │
 │   ┌──────▼──────▼──────▼──────▼──────▼──────▼──────▼──────▼──┐  │
 │   │              EXECUTION UNITS                               │  │
 │   │  ALU×4  FP×2  LOAD AGU×2  STORE DATA  STORE AGU  BRANCH  │  │
 │   └─────────────────────────┬──────────────────────────────────┘  │
 │                             │                                      │
 │   ┌─────────────────────────▼──────────────────────────────────┐  │
 │   │  LOAD/STORE BUFFERS                                        │  │
 │   │  Load Buffer: 72-192 entries (address + data when ready)   │  │
 │   │  Store Buffer: 56-128 entries (address + data + age)       │  │
 │   │  Store-to-Load Forwarding, Memory Disambiguation           │  │
 │   └─────────────────────────┬──────────────────────────────────┘  │
 │                             │                                      │
 │   ┌─────────────────────────▼──────────────────────────────────┐  │
 │   │  CACHE HIERARCHY                                           │  │
 │   │  L1D: 32-48KB,  4-cycle hit                                │  │
 │   │  L2:  256KB-1MB, 12-cycle hit                              │  │
 │   │  L3:  shared, 32-48 cycles                                 │  │
 │   │  DRAM: 150-250 cycles                                      │  │
 │   └────────────────────────────────────────────────────────────┘  │
 └───────────────────────────────────────────────────────────────────┘

                    RETIRE (4-6 uops/cycle, in program order)
                    ← ROB HEAD: write arch state, free phys regs
```

### Branch Predictor State Machine

```
  TAGE PREDICTOR LOOKUP (simplified)

  PC ──▶ Hash with GHR[0..H_max]
          │
          ├──▶ T4 (history=46)  tag match? ──▶ use T4 counter
          │         no match │
          ├──▶ T3 (history=23)  tag match? ──▶ use T3 counter
          │         no match │
          ├──▶ T2 (history=11)  tag match? ──▶ use T2 counter
          │         no match │
          ├──▶ T1 (history=5)   tag match? ──▶ use T1 counter
          │         no match │
          └──▶ Base (bimodal)               ──▶ use base counter
                                                      │
                                                      ▼
                                               Prediction: T/NT
                                               Confidence: weak/strong

  Update path (on resolution):
    Wrong prediction → decrement provider counter
                     → try to allocate new entry in longer-history table
    Correct          → increment provider counter (saturate at max)
    u-bit update     → provider is "useful" (set u-bit)
                     → alternate predictor less useful (clear u-bit after interval)
```

### Register Renaming State Machine

```
  PHYSICAL REGISTER LIFECYCLE

  ┌───────────────────────────────────────────────────────┐
  │                    FREE LIST                          │
  │  P100, P101, P102, P103, P104, P105 ...               │
  └────────────────┬──────────────────────────────────────┘
                   │ (rename: allocate for destination)
                   ▼
  ┌───────────────────────────────────────────────────────┐
  │              EXECUTING (in-flight)                    │
  │  P97 = ADD result (waiting for execution)             │
  │  P98 = MUL result (executing on port 0)               │
  │  P99 = LOAD result (waiting for L3 miss)              │
  └────────────────┬──────────────────────────────────────┘
                   │ (uop completes, writeback to PRF)
                   ▼
  ┌───────────────────────────────────────────────────────┐
  │              COMPLETED (done, waiting to retire)      │
  │  P97 = 0x42 (value in PRF, ROB entry done=1)          │
  └────────────────┬──────────────────────────────────────┘
                   │ (ROB retirement: arch state updated)
                   ▼
  ┌───────────────────────────────────────────────────────┐
  │              FREED (old mapping released)             │
  │  P97 → returned to Free List                          │
  │  (the previous mapping of RAX, say P85, is freed      │
  │   because P97 is now the committed RAX value)         │
  └───────────────────────────────────────────────────────┘

  On misprediction:
    ALL registers allocated after the checkpoint are
    immediately returned to the free list (snapshot restore).
```

---

## 17. References

**Academic Papers:**
- Hennessy & Patterson, "Computer Architecture: A Quantitative Approach," 6th ed. (Morgan Kaufmann, 2019) — Chapters 3 (ILP) and 5 (Memory)
- Yeh & Patt, "Two-Level Adaptive Training Branch Prediction," MICRO 1991
- Seznec & Michaud, "A Case for (Partially) TAgged GEometric History Length Branch Prediction," JILP 2006
- Kessler, "The Alpha 21264 Microprocessor," IEEE Micro 1999
- Boggs et al., "The Microarchitecture of the Intel Pentium 4," IEEE Micro 2004
- Kanter, "Intel's Sandy Bridge Microarchitecture," Real World Tech, 2010

**Intel Documentation:**
- Intel 64 and IA-32 Architectures Optimization Reference Manual (Document 248966) — free download
- Intel 64 and IA-32 Architectures Software Developer's Manual, Vol. 3B (System Programming Guide) — MSR reference
- Intel Architecture Instruction Set Extensions Programming Reference

**AMD Documentation:**
- AMD Software Optimization Guide for AMD EPYC 7002 Series Processors
- "The AMD "Zen" Core Architecture," Hot Chips 2017 (public slide deck)
- "AMD Zen 4 Architecture" ISSCC 2023 paper

**Apple:**
- Dougall Johnson (dougallj.wordpress.com): Firestorm/Icestorm microarchitectural measurements
- Travis Downs: various microarchitectural timing experiments

**Tools:**
- Agner Fog, "Instruction Tables" and "Microarchitecture" documents (agner.org/optimize)
- Intel VTune Profiler documentation (software.intel.com/vtune)
- Linux `perf` manual: `man perf-stat`, `man perf-record`, `man perf-annotate`
- `toplev.py` (pmu-tools): TMA analysis on Linux
- LLVM-MCA: static throughput analysis based on instruction scheduling models

**Online Resources:**
- microarch.club: community microarchitecture measurement database
- uops.info: instruction throughput/latency for all modern x86 CPUs (crowd-sourced + automated)
- WikiChip (en.wikichip.org): per-die die shots, block diagrams, spec tables

---

*Numbers in this document reflect publicly available data as of mid-2025. Microarchitectural parameters evolve with each CPU generation; always verify against the specific CPU model's official documentation and measured benchmarks.*
