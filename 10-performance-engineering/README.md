# 10 — Performance Engineering

> "Premature optimization is the root of all evil — but that doesn't mean you should ignore performance after the fact."
> — Adapted from Donald Knuth

---

## Table of Contents

1. [Performance Metrics](#1-performance-metrics)
2. [Amdahl's Law](#2-amdahls-law)
3. [Gustafson's Law](#3-gustafsons-law)
4. [The Roofline Model](#4-the-roofline-model)
5. [CPU Performance Counters](#5-cpu-performance-counters)
6. [Profiling Tools](#6-profiling-tools)
7. [Bottleneck Taxonomy](#7-bottleneck-taxonomy)
8. [Optimization Techniques](#8-optimization-techniques)
9. [Branch Elimination](#9-branch-elimination)
10. [Memory Access Optimization](#10-memory-access-optimization)
11. [Compiler Optimizations](#11-compiler-optimizations)
12. [Benchmark Methodology](#12-benchmark-methodology)
13. [Exercises](#13-exercises)
14. [Key Formulas](#14-key-formulas)

---

## 1. Performance Metrics

### IPC and CPI

**IPC (Instructions Per Cycle)** measures how efficiently the CPU executes code.

```
IPC = Instructions Retired / CPU Cycles

CPI = CPU Cycles / Instructions Retired = 1 / IPC
```

Modern out-of-order superscalar CPUs can issue up to 4–6 instructions per cycle (theoretical IPC of 4–6). Real workloads achieve much less due to data hazards, cache misses, and branch mispredictions.

```
Representative IPC values:
  Embarrassingly parallel integer work:    ~3.5–4.5
  Cache-resident floating-point kernels:  ~2.0–3.5
  Memory-bound streaming:                  ~0.5–1.0
  Branch-heavy interpreter loops:          ~0.5–1.5
  After cache miss stall (200 ns miss):   ~0.02 (during stall)
```

**Why CPI > 1 happens:**
- Memory stalls: the CPU runs out of independent work while waiting for a cache miss
- Branch mispredictions: pipeline must be flushed and re-fetched (15–20 cycle penalty on modern CPUs)
- Resource hazards: functional unit saturation (all SIMD units busy)
- Structural hazards: instruction queue or ROB (re-order buffer) full

### MIPS and FLOPS

```
MIPS = (Instructions / Elapsed Time) / 1,000,000
     = IPC × Clock_Frequency_MHz

FLOPS = Floating-point operations per second
GFLOPS = FLOPS / 10^9
TFLOPS = FLOPS / 10^12
```

**Theoretical peak FLOPS calculation:**

```
CPU: Intel Core i9-13900K
  - 24 cores (8P + 16E), use P-cores: 8 cores
  - Clock: 5.8 GHz (boost)
  - AVX-512: 512-bit SIMD, 8 doubles per vector
  - FMA: 2 flops per FMA (multiply + add)
  - 2 FMA units per core

Peak FP64 (double precision):
  8 cores × 5.8 GHz × 8 doubles × 2 (FMA) × 2 units = 1,484 GFLOPS ≈ 1.5 TFLOPS

Peak FP32 (single precision):
  8 cores × 5.8 GHz × 16 floats × 2 (FMA) × 2 units = 2,969 GFLOPS ≈ 3.0 TFLOPS

Typical achieved: 20–60% of peak, depending on memory pressure and code quality
```

### Throughput vs. Latency

These are often in tension and must be clearly distinguished:

| Metric     | Definition                                   | Example                        |
|------------|----------------------------------------------|--------------------------------|
| Latency    | Time for a single operation to complete      | 4 ns per L1 cache hit          |
| Throughput | Operations completed per unit time           | 32 L1 reads per cycle          |
| Bandwidth  | Data moved per unit time                     | 200 GB/s DRAM bandwidth        |

**The trade-off:**

```
High-throughput / high-latency design:
  Example: Out-of-order execution with deep pipelines
  - Single instruction may take 20 cycles (high latency)
  - But 20 instructions can be in-flight simultaneously
  - Effective throughput: 1 instruction per cycle

Low-latency / lower-throughput design:
  Example: In-order simple pipeline
  - Single instruction: 3 cycles (low latency)
  - Only 1 instruction at a time
  - Effective throughput: 1 instruction per 3 cycles

OOO wins on throughput for independent work;
simple pipeline wins on latency per individual instruction.
```

### Bandwidth vs. Latency Trade-off in Memory

```
Memory hierarchy latency vs. bandwidth (Intel Alder Lake approximation):

Level      Latency      Bandwidth
L1 cache    4 cycles     ~2,000 GB/s effective
L2 cache   12 cycles     ~1,000 GB/s
L3 cache   40 cycles     ~300 GB/s
DRAM       200 cycles    ~60 GB/s (per-channel, DDR5-4800)

Observation: as latency goes up 50x (L1→DRAM), bandwidth goes down 33x.
Codes that access memory with high latency AND low bandwidth are doubly penalized.
```

---

## 2. Amdahl's Law

### The Formula

Amdahl's Law gives the maximum speedup achievable by parallelizing a fraction of a program.

```
Let:
  S  = overall speedup
  p  = parallelizable fraction of the program (0 ≤ p ≤ 1)
  N  = number of processors
  s  = serial fraction = 1 - p

                   1
  S(N) = ────────────────────
           s + (p / N)

         1
       = ────────────────────
           (1 - p) + (p / N)
```

### Worked Examples

**Example 1: 90% parallelizable**

```
p = 0.90, s = 0.10

N =   1:  S = 1 / (0.10 + 0.90/1)   = 1.00x
N =   2:  S = 1 / (0.10 + 0.90/2)   = 1.82x
N =   4:  S = 1 / (0.10 + 0.90/4)   = 3.08x
N =   8:  S = 1 / (0.10 + 0.90/8)   = 4.71x
N =  16:  S = 1 / (0.10 + 0.90/16)  = 6.40x
N =  64:  S = 1 / (0.10 + 0.90/64)  = 8.74x
N = ∞:    S = 1 / 0.10               = 10.0x (hard ceiling!)

Even with infinite cores, speedup caps at 10x because 10% is serial.
```

**Example 2: 99% parallelizable**

```
p = 0.99, s = 0.01

N =    1:  S =  1.00x
N =    4:  S =  3.88x
N =   16:  S = 13.9x
N =  100:  S = 50.2x
N = 1000:  S = 90.9x
N =  ∞:    S = 100x (still capped at 1/0.01 = 100x)
```

**Amdahl's Law diagram:**

```
Speedup
  ↑
100│                                     ─────────────────── p=0.99 (100x cap)
   │                            ─────────
 50│                    ────────
   │            ────────                 ─────────────────── p=0.95 (20x cap)
 20│      ──────
   │   ───                              ─────────────────── p=0.90 (10x cap)
 10│ ───
   │──
  5│                                    ─────────────────── p=0.75 (4x cap)
   │
  1├─────────────────────────────────────────────────────────────→
   1     4     16    64   256  1024  4096                    N (processors)
```

### Practical Implications

1. **Identify and eliminate serial bottlenecks first.** Going from 5% serial to 1% serial increases the speedup cap from 20x to 100x.

2. **Synchronization is serial.** Every lock acquisition, barrier wait, and atomic operation is effectively serial time. Minimize them.

3. **Overhead matters.** Thread creation, work distribution, and result collection all add to the serial fraction.

4. **Measure, don't assume.** The serial fraction is often larger than expected due to:
   - OS scheduler jitter
   - Memory bandwidth contention
   - Cache coherency traffic between threads

---

## 3. Gustafson's Law

### Why Amdahl's Law is Pessimistic

Amdahl's Law holds problem size fixed as you add processors. In practice, users scale up the problem size when they get more compute — they want higher quality results in the same time, not the same quality faster.

### Gustafson's Formula

```
Let:
  a  = serial fraction of scaled workload (0 ≤ a ≤ 1)
  N  = number of processors

  Scaled Speedup = a + N × (1 - a)
                 = N - a(N - 1)
```

Note: Gustafson measures speedup relative to running the **scaled** problem on 1 processor, which takes N times longer.

### Worked Example

```
N = 64 processors
Serial fraction of parallel workload: a = 0.05

Amdahl speedup (fixed problem): 1 / (0.05 + 0.95/64) = 15.4x
Gustafson speedup (scaled problem): 64 - 0.05 × 63 = 64 - 3.15 = 60.9x

The difference: if we use all 64 processors to solve a 64x bigger problem,
we finish in the same wall-clock time — efficiency is 60.9/64 = 95%.
```

### HPC Context

Gustafson's Law is the right model for:
- Climate simulations (larger grid = more accurate)
- Protein folding (more atoms = more realistic)
- Finite element analysis (finer mesh = better results)
- Training large ML models (more parameters = better model)

Amdahl's Law is the right model for:
- Fixed-size database queries (you want the same answer, faster)
- Real-time systems (deadline fixed, problem size fixed)
- Latency-sensitive serving systems

---

## 4. The Roofline Model

### Concept

The Roofline Model predicts the performance ceiling for a computational kernel based on two factors:
1. **Peak compute throughput** (GFLOPS/s) — what the FPU can do
2. **Peak memory bandwidth** (GB/s) — what the memory subsystem can supply

### Arithmetic Intensity

```
Arithmetic Intensity (AI) = FLOPs performed / Bytes transferred from/to memory
                          = [GFLOPS] / [GB]
                          = [FLOPs/Byte]
```

If AI is low, the kernel moves lots of data relative to computation → **memory-bound**.  
If AI is high, the kernel does lots of computation relative to data movement → **compute-bound**.

### Ridge Point

The ridge point is the AI at which compute and memory ceilings intersect:

```
Ridge Point = Peak GFLOPS / Peak Bandwidth (GB/s)
            = FLOPs/Byte

Above ridge point: compute-bound (FLOPS ceiling is the limit)
Below ridge point: memory-bound (bandwidth ceiling is the limit)
```

### ASCII Roofline Diagram

```
GFLOPS/s
(log scale)
   │
512│────────────────────────────────────────── Compute ceiling (512 GFLOPS/s)
   │                                          (AVX-512 peak)
   │                                     ●  Vectorized kernel (close to peak)
256│                                 ●
   │                         ●
128│            ╱────────────────────────────  Bandwidth ceiling slope
   │          ╱               ●  Cache-resident, good vectorization
 64│        ╱           ●
   │      ╱       ●  (DRAM-bound, some vectorization)
 32│    ╱   ●
   │  ╱  (streaming, DRAM-bound, scalar)
 16│╱
   │
  8│
   │
  4│
   ├──────┬──────┬──────┬──────┬──────┬──────→
  0.125  0.25  0.5   1.0   2.0   4.0   8.0+
                                              Arithmetic Intensity (FLOPs/Byte)
   ↑                              ↑
Memory-bound region          Compute-bound region
                    ↑
               Ridge point
          (≈ 512 / 64 ≈ 8 FLOPs/Byte for this example)
```

### Placing Workloads on the Roofline

**Common kernels and their typical arithmetic intensities:**

| Kernel                        | Typical AI (FLOPs/Byte) | Usually bound by |
|-------------------------------|-------------------------|------------------|
| DAXPY (y = ax + y)           | 0.167                   | Memory           |
| Matrix-vector multiply        | 0.25–0.5                | Memory           |
| Stencil (5-point, FP64)      | 0.25–0.5                | Memory           |
| Dense matrix multiply (naive) | 0.5–1.0                 | Memory           |
| Dense DGEMM (blocked/BLAS)   | ~4–16 (from L2/L3)     | Compute          |
| SpMV (sparse matrix-vector)  | 0.083–0.25              | Memory           |
| FFT                           | 1.0–5.0                 | Varies           |
| N-body (naive)                | ~10+                    | Compute          |

### Roofline Worked Example

**Problem: DAXPY on Intel Core i9-13900K**

```
Hardware:
  Peak FP64 throughput (AVX-512, FMA): ~800 GFLOPS/s (practical estimate)
  DRAM bandwidth: ~80 GB/s (DDR5-5600, 2-channel)

DAXPY: y[i] = a * x[i] + y[i]
  FLOPs per element: 2 (1 multiply + 1 add)
  Bytes read per element: 8 (x[i], FP64) + 8 (y[i]) = 16 bytes
  Bytes written per element: 8 (y[i]) = 8 bytes
  Total bytes per element: 24 bytes
  
  Arithmetic Intensity = 2 FLOPs / 24 bytes = 0.083 FLOPs/Byte

Ridge point = 800 / 80 = 10 FLOPs/Byte

Since 0.083 << 10, DAXPY is DEEPLY memory-bound.

Performance ceiling:
  = min(Peak_GFLOPS, AI × Peak_BW)
  = min(800, 0.083 × 80)
  = min(800, 6.67)
  = 6.67 GFLOPS/s

Actual measured: ~5.5–6.0 GFLOPS/s → achieving ~82–90% of bandwidth ceiling
```

**Implication:** No amount of loop unrolling, vectorization, or compiler cleverness will make DAXPY faster. It is constrained by memory bandwidth. The only way to improve it is to reduce the working set (keep data in L2/L3 cache) or increase DRAM bandwidth (more channels, faster DRAM).

### Computing Arithmetic Intensity for a Kernel

```c
// Matrix multiplication C = A × B (naive, N×N matrices, FP64)
for (int i = 0; i < N; i++)
    for (int j = 0; j < N; j++)
        for (int k = 0; k < N; k++)
            C[i][j] += A[i][k] * B[k][j];  // 2 FLOPs per iteration

// Total FLOPs: 2 * N^3
// Total data (worst case, no reuse): N^2 * 8 bytes (A) + N^2 * 8 (B) + N^2 * 8 (C)
//                                  = 24 * N^2 bytes
// AI_naive = 2N^3 / (24N^2) = N/12 FLOPs/Byte

// For N=1024: AI = 1024/12 ≈ 85 FLOPs/Byte → COMPUTE-BOUND (in theory)
// But naive access to B[k][j] has terrible cache behavior (column-major)
// so effective AI drops dramatically due to cache misses.

// Blocked DGEMM (BLAS): achieves close to theoretical AI by keeping
// submatrices in L2/L3 cache, reusing each element ~B times (block size B).
// AI_blocked ≈ B/12 where B ≈ 64 (block size fitting in L2)
```

---

## 5. CPU Performance Counters

### What Are Performance Counters?

Performance counters are hardware registers built into the CPU's **Performance Monitoring Unit (PMU)**. They count micro-architectural events during program execution: cache misses, branch mispredictions, memory accesses, etc.

### How the PMU Works

```
CPU die:
  ┌─────────────────────────────────────────────────────────────┐
  │  Core 0                                                      │
  │  ┌────────────────┐    ┌─────────────────────────────────┐   │
  │  │  Instruction   │    │  PMU                            │   │
  │  │  Pipeline      │───▶│  ┌──────────┐  ┌──────────────┐│   │
  │  └────────────────┘    │  │ Counter 0│  │ Event Sel. 0 ││   │
  │                        │  │ Counter 1│  │ Event Sel. 1 ││   │
  │  Events:               │  │ Counter 2│  │ Event Sel. 2 ││   │
  │  - cache hit/miss      │  │ Counter 3│  │ Event Sel. 3 ││   │
  │  - branch taken/not    │  └──────────┘  └──────────────┘│   │
  │  - instruction retired │  │ Fixed counters: IPC, cycles  │   │
  │  - FP operation done   │  └─────────────────────────────┘   │
  └─────────────────────────────────────────────────────────────┘
  
Programmable counters: 4–8 per core (Intel), configurable to count any event
Fixed counters: always-on, e.g., INST_RETIRED, CPU_CLK_UNHALTED
```

### Reading Counters with rdpmc / RDTSC

```c
#include <stdint.h>

// Read Time Stamp Counter (cycles since reset)
static inline uint64_t rdtsc(void) {
    uint32_t lo, hi;
    __asm__ volatile ("rdtsc" : "=a"(lo), "=d"(hi));
    return ((uint64_t)hi << 32) | lo;
}

// Serializing version (prevents out-of-order execution across the fence)
static inline uint64_t rdtscp(void) {
    uint32_t lo, hi, aux;
    __asm__ volatile ("rdtscp" : "=a"(lo), "=d"(hi), "=c"(aux));
    return ((uint64_t)hi << 32) | lo;
}

// Usage:
uint64_t start = rdtsc();
// ... code to measure ...
uint64_t end = rdtscp();
uint64_t cycles = end - start;
```

### Key Hardware Events

**Intel Skylake/IceLake/Alder Lake PMU events:**

| Event Name                              | perf alias         | What it counts                              |
|-----------------------------------------|--------------------|---------------------------------------------|
| `INST_RETIRED.ANY`                      | `instructions`     | Instructions retired (completed)            |
| `CPU_CLK_UNHALTED.THREAD`              | `cycles`           | Core cycles (not counting idle halts)       |
| `MEM_LOAD_RETIRED.L1_HIT`             | —                  | Loads that hit L1 cache                     |
| `MEM_LOAD_RETIRED.L2_HIT`             | —                  | Loads that hit L2 cache                     |
| `MEM_LOAD_RETIRED.L3_HIT`             | `LLC-loads`        | Loads that hit L3 (LLC)                     |
| `MEM_LOAD_RETIRED.L3_MISS`            | `LLC-load-misses`  | Loads that missed L3 → went to DRAM        |
| `BR_MISP_RETIRED.ALL_BRANCHES`        | `branch-misses`    | Mispredicted branches retired               |
| `BR_INST_RETIRED.ALL_BRANCHES`        | `branches`         | All branches retired                        |
| `CYCLE_ACTIVITY.STALLS_MEM_ANY`       | —                  | Cycles with no execution due to memory stall|
| `UOPS_ISSUED.ANY`                      | —                  | Micro-ops issued to execution units         |
| `FP_ARITH_INST_RETIRED.SCALAR_DOUBLE` | —                  | Scalar FP64 instructions retired            |
| `FP_ARITH_INST_RETIRED.256B_PACKED_DOUBLE` | —             | AVX2 FP64 instructions retired              |

### Derived Metrics

```
IPC   = INST_RETIRED.ANY / CPU_CLK_UNHALTED.THREAD
CPI   = 1 / IPC

L1 miss rate  = MEM_LOAD_RETIRED.L1_MISS / MEM_LOAD_RETIRED.ALL_LOADS
L3 miss rate  = MEM_LOAD_RETIRED.L3_MISS / MEM_LOAD_RETIRED.ALL_LOADS

Branch miss rate = BR_MISP_RETIRED.ALL_BRANCHES / BR_INST_RETIRED.ALL_BRANCHES

Memory stall fraction = CYCLE_ACTIVITY.STALLS_MEM_ANY / CPU_CLK_UNHALTED.THREAD

MPKI (Misses Per Kilo-Instructions) = (L3_MISS / INST_RETIRED) * 1000
  < 1 MPKI: good
  1-10 MPKI: moderate pressure
  > 10 MPKI: severe memory pressure
```

---

## 6. Profiling Tools

### perf stat — Aggregate Counters

```bash
# Basic: IPC, cache misses, branch misses
perf stat -e cycles,instructions,cache-misses,branch-misses ./program

# Detailed memory hierarchy
perf stat -e \
  cycles,instructions,\
  L1-dcache-loads,L1-dcache-load-misses,\
  LLC-loads,LLC-load-misses,\
  branch-instructions,branch-misses \
  ./program

# Sample output:
#  Performance counter stats for './matrix_mult':
#
#      3,847,221,304      cycles                    #    3.612 GHz
#      4,123,847,192      instructions              #    1.07  insn per cycle
#        412,384,719      L1-dcache-loads
#         41,238,472      L1-dcache-load-misses     #   10.00% of all L1 loads
#         12,371,541      LLC-loads
#          6,185,770      LLC-load-misses           #   50.00% of all LLC loads
#          1,234,154      branch-instructions
#             61,707      branch-misses             #    5.00% of all branches
#
#         1.065 seconds time elapsed

# Compute MPKI manually:
# MPKI = (6,185,770 / 4,123,847,192) × 1000 = 1.5 MPKI
```

### perf record / report — Sample-Based Profiling

```bash
# Record with call graph (frame pointers or DWARF)
perf record -g --call-graph dwarf -F 1000 ./program

# Report — interactive TUI
perf report

# Report to stdout
perf report --stdio --no-children | head -50

# Annotate — show hot assembly
perf annotate --stdio function_name

# Top-down methodology (requires Intel PT or topdown events)
perf stat -M TopdownL1 ./program
# Shows:
#   Frontend_Bound:  xx%  (instruction fetch / decode bottleneck)
#   Backend_Bound:   xx%  (execution unit or memory bottleneck)
#   Bad_Speculation: xx%  (branch mispredictions, memory ordering)
#   Retiring:        xx%  (useful work — this is what you want high)
```

### Flame Graphs

Flame graphs visualize where time is spent in a call tree. Wide bars = hot code paths.

```bash
# 1. Record with perf
perf record -g -F 99 ./program

# 2. Convert to perf script format
perf script > out.perf

# 3. Use Brendan Gregg's FlameGraph tools
git clone https://github.com/brendangregg/FlameGraph
./FlameGraph/stackcollapse-perf.pl out.perf > out.folded
./FlameGraph/flamegraph.pl out.folded > flamegraph.svg

# Open flamegraph.svg in a browser — interactive, click to zoom
```

**Reading a flame graph:**
- X-axis: alphabetical sort (not time order) — width represents CPU time
- Y-axis: call stack depth (bottom = bottom of stack)
- Wide bar at the top = hot leaf function (where time is actually spent)
- Wide bar in the middle = hot call path

### Intel VTune Workflow

```
1. Hotspot Analysis
   → Find which functions consume the most CPU time
   → Compare microarchitecture events per function

2. Microarchitecture Exploration
   → Top-down breakdown: Retiring / Bad Speculation / Frontend / Backend
   → Memory bound? → drill into memory access analysis

3. Memory Access Analysis
   → DRAM bandwidth utilization
   → Cache hit rates per function
   → False sharing detection (Remote HITM)
   → NUMA cross-socket traffic

4. Threading Analysis
   → Lock contention, wait time, thread concurrency
   → Timeline view: see which threads are running/blocked at each moment

5. Platform Profiler
   → OS-level view: I/O waits, context switches, power throttling
```

### gprof Limitations

gprof is the classic profiler but has fundamental problems:

| Limitation                     | Impact                                           |
|--------------------------------|--------------------------------------------------|
| Sampling based on SIGPROF      | Misses fast functions, inaccurate for < 10 ms    |
| Does not profile system calls  | I/O time appears in the caller, not syscall      |
| Does not work with -O2+        | Inlining destroys call graph accuracy            |
| Wall-clock blind               | Counts CPU time; can't measure I/O wait          |
| Not NUMA-aware                 | No memory placement information                  |
| No cache miss info             | Can't diagnose memory-bound code                 |

**Use `perf` or VTune instead.** gprof is useful for learning but inadequate for production performance work.

---

## 7. Bottleneck Taxonomy

### CPU-Bound

**Symptoms:**
- High CPU utilization (near 100% on all cores)
- Low IPC (execution units maxed out, functional unit saturation)
- Low memory stall fraction
- Roofline: kernel sits near the compute ceiling

**Diagnosis:**
```bash
perf stat -e cycles,instructions,uops_issued.any,uops_retired.all ./program
# IPC close to peak (3-4 for modern OOO CPUs) → CPU-bound

# Check for vectorization opportunities:
perf stat -e fp_arith_inst_retired.scalar_double,\
             fp_arith_inst_retired.256b_packed_double ./program
# High scalar_double, low packed_double → not vectorized → big opportunity
```

**Fixes:** Vectorization (SIMD), loop unrolling, algorithmic reduction in FLOPs, better ILP.

### Memory-Bound

**Symptoms:**
- CPU utilization varies (cores stall waiting for data)
- High LLC miss rate (MPKI > 5)
- High memory stall cycles
- Low arithmetic intensity (Roofline: far left of ridge point)

**Diagnosis:**
```bash
perf stat -e cycles,instructions,LLC-load-misses,\
             cycle_activity.stalls_mem_any ./program

# If stalls_mem_any / cycles > 30%, likely memory-bound

# Measure bandwidth:
perf stat -e cpu/event=0xd1,umask=0x20,name=mem_load_l3_miss/ ./program
# or use Intel MLC / Stream benchmark to measure actual DRAM bandwidth
```

**Fixes:** Cache blocking/tiling, prefetching, data layout optimization (SoA), reducing working set size.

### I/O-Bound

**Symptoms:**
- Low CPU utilization even with "busy" application
- High iowait in `top`/`vmstat`
- Threads frequently in D (uninterruptible sleep) state

**Diagnosis:**
```bash
# Disk I/O
iostat -x 1        # utilization, await time, queue depth
perf record -e block:block_rq_complete ./program  # block I/O events

# Network I/O
ss -s              # socket statistics
netstat -s         # detailed network stats

# System call profiling (shows time in read/write/recv/send):
strace -c ./program  # aggregate syscall counts and times
perf trace ./program # lighter-weight version
```

**Fixes:** Async I/O (`io_uring`, `aio`), buffered reads (larger read sizes), memory-mapped files, I/O scheduling, SSD vs HDD upgrade.

### Lock-Contention-Bound

**Symptoms:**
- CPU utilization low despite many threads
- Threads spending time in futex/mutex wait
- Scaling stops or reverses after adding more threads

**Diagnosis:**
```bash
# Profile futex contention
perf record -e 'syscalls:sys_enter_futex' ./program
perf report

# Measure lock wait time with perf lock
perf lock record ./program
perf lock report

# VTune Threading Analysis: shows lock wait time per lock, per thread
```

**Fixes:** Lock-free data structures, reader-writer locks instead of mutexes, lock striping (multiple locks for different data ranges), reduce critical section size, Seqlock for read-heavy data.

---

## 8. Optimization Techniques

### Loop Unrolling

Reduces loop overhead (branch, counter update) and exposes more ILP to the CPU.

```c
// Original loop:
for (int i = 0; i < N; i++) {
    y[i] = a * x[i] + y[i];
}

// 4x unrolled:
int i = 0;
for (; i <= N - 4; i += 4) {
    y[i+0] = a * x[i+0] + y[i+0];
    y[i+1] = a * x[i+1] + y[i+1];
    y[i+2] = a * x[i+2] + y[i+2];
    y[i+3] = a * x[i+3] + y[i+3];
}
// Handle remainder:
for (; i < N; i++) {
    y[i] = a * x[i] + y[i];
}

// Compiler hint: GCC/Clang will unroll automatically at -O3
// or with: #pragma GCC unroll 4
```

**When unrolling helps:** CPU-bound code with independent iterations. Overhead reduction from N branches to N/4 branches.  
**When unrolling hurts:** Instruction cache pressure (larger code), register spilling if too many live variables.

### Vectorization

SIMD (Single Instruction, Multiple Data) applies one operation to a vector of data simultaneously.

```c
// Scalar: 1 FP64 addition per cycle
double scalar_sum = 0.0;
for (int i = 0; i < N; i++) scalar_sum += x[i];

// AVX2: 4 FP64 additions per cycle (256-bit / 64-bit = 4 doubles)
#include <immintrin.h>

double vectorized_sum(const double *x, int N) {
    __m256d acc = _mm256_setzero_pd();
    int i = 0;
    for (; i <= N - 4; i += 4) {
        __m256d v = _mm256_loadu_pd(&x[i]);
        acc = _mm256_add_pd(acc, v);
    }
    // Horizontal sum of 4 doubles:
    double result[4];
    _mm256_storeu_pd(result, acc);
    double sum = result[0] + result[1] + result[2] + result[3];
    for (; i < N; i++) sum += x[i];
    return sum;
}

// Better: let the compiler auto-vectorize with hints
// GCC/Clang flags: -O2 -march=native -ffast-math (for FP reductions)
// Or use OpenMP SIMD:
#pragma omp simd reduction(+:scalar_sum)
for (int i = 0; i < N; i++) scalar_sum += x[i];
```

**Auto-vectorization hints:**

```c
// Tell the compiler arrays don't alias:
void add_arrays(float * restrict a, const float * restrict b, int n) {
    for (int i = 0; i < n; i++) a[i] += b[i];
}

// Tell GCC to assume alignment:
float *a = __builtin_assume_aligned(raw_ptr, 32);  // 32-byte alignment for AVX2

// Check if compiler vectorized (GCC):
// gcc -O2 -march=native -fopt-info-vec-optimized program.c
```

### Cache Blocking (Tiling)

Restructure loops so the working set fits in a fast cache level.

```c
// Naive matrix multiply — poor cache behavior for B matrix (column access)
void matmul_naive(double *C, const double *A, const double *B, int N) {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            for (int k = 0; k < N; k++)
                C[i*N+j] += A[i*N+k] * B[k*N+j];  // B[k][j]: stride-N access!
}

// Blocked matrix multiply — tiles fit in L2 cache
#define BLOCK 64  // Tune this so 3 tiles of doubles fit in L2
                  // 3 * 64 * 64 * 8 bytes = 96 KB (typical L2 = 256 KB–1 MB)

void matmul_blocked(double *C, const double *A, const double *B, int N) {
    for (int ii = 0; ii < N; ii += BLOCK)
        for (int jj = 0; jj < N; jj += BLOCK)
            for (int kk = 0; kk < N; kk += BLOCK)
                // Inner loops: work on BLOCK × BLOCK tiles
                for (int i = ii; i < ii+BLOCK && i < N; i++)
                    for (int j = jj; j < jj+BLOCK && j < N; j++)
                        for (int k = kk; k < kk+BLOCK && k < N; k++)
                            C[i*N+j] += A[i*N+k] * B[k*N+j];
}

// Performance impact (N=1024, Intel i7-12700K):
// naive:   ~1.2 GFLOPS/s  (cache-thrashing on B)
// blocked: ~28  GFLOPS/s  (23x speedup, L2-resident tiles)
// OpenBLAS:~65  GFLOPS/s  (further: SIMD, multi-core, hand-tuned assembly)
```

### Software Prefetching

Hint to the CPU to prefetch data before it is needed, hiding memory latency.

```c
#include <immintrin.h>  // for _mm_prefetch

// Prefetch hint levels:
// _MM_HINT_T0: prefetch to all cache levels (L1, L2, L3)
// _MM_HINT_T1: prefetch to L2 and L3 only
// _MM_HINT_T2: prefetch to L3 only
// _MM_HINT_NTA: non-temporal (don't pollute cache, use for streaming)

void process_array(float *data, int N) {
    // Prefetch ~64 elements (256 bytes = 4 cache lines) ahead
    const int PREFETCH_DIST = 64;

    for (int i = 0; i < N; i++) {
        if (i + PREFETCH_DIST < N)
            _mm_prefetch((char *)&data[i + PREFETCH_DIST], _MM_HINT_T0);
        process(data[i]);
    }
}

// When to use: large arrays with sequential or predictable access patterns
// When NOT to use: if the HW prefetcher already handles it (sequential access)
//   or if the access pattern is irregular (prefetcher can't predict it anyway)
```

---

## 9. Branch Elimination

### Why Branches Are Expensive

Modern CPUs predict branches to keep the pipeline full. A mispredicted branch costs 15–20 cycles (the pipeline flush penalty). When branch prediction accuracy is low (e.g., data-dependent random branches), branch mispredictions dominate runtime.

```bash
# Measure branch miss rate:
perf stat -e branches,branch-misses ./program
# Branch miss rate > 2-5% is significant
```

### Branchless Programming with CMOV

The conditional move instruction (`CMOV`) evaluates a condition and selects a result without branching — no pipeline flush needed.

```c
// Branchy version (mispredicts ~50% with random data):
int max_branchy(int a, int b) {
    if (a > b) return a;
    return b;
}
// Compiles to: CMP + JLE (conditional branch)

// Branchless version:
int max_branchless(int a, int b) {
    return a > b ? a : b;
}
// Modern compilers will use CMOV:
//   CMP eax, edx
//   CMOVLE eax, edx   ← no branch, just conditional move
//   RET

// Force branchless with GCC built-in (rarely needed; trust the compiler):
int max_gcc(int a, int b) {
    return __builtin_expect(a > b, 1) ? a : b;  // hint: usually a > b
}
```

### Benchmarks: Branchy vs. Branchless

```c
// Benchmark: find max of N random integers

// Test 1: Sorted data (branch predictor works well)
//   Branchy:    ~0.8 ns/element
//   Branchless: ~0.8 ns/element  (similar — branch predictor wins)

// Test 2: Random data (branch predictor at ~50% accuracy)
//   Branchy:    ~4.5 ns/element  (each miss costs ~15 cycles)
//   Branchless: ~0.9 ns/element  (5x speedup!)

// Test 3: Alternating pattern (predictor learns it)
//   Branchy:    ~1.0 ns/element
//   Branchless: ~0.9 ns/element  (similar)
```

### Lookup Tables as Branch Elimination

```c
// Branchy: classify character
char classify_branchy(char c) {
    if (c >= 'a' && c <= 'z') return 'L';
    if (c >= 'A' && c <= 'Z') return 'U';
    if (c >= '0' && c <= '9') return 'D';
    return 'O';
}

// Branchless: precomputed lookup table (256 bytes — fits in L1)
static const char char_class[256] = {
    /* 0x00-0x2F: other */ 'O','O','O',...
    /* '0'-'9' */          'D','D','D','D','D','D','D','D','D','D',
    /* ... */
    /* 'A'-'Z' */          'U','U','U',...
    /* 'a'-'z' */          'L','L','L',...
};

char classify_lut(char c) {
    return char_class[(unsigned char)c];  // single memory access, no branch
}

// Performance: 3-5x faster for random input data
```

### Eliminating Branches with Bitwise Operations

```c
// Absolute value — branchy:
int abs_branchy(int x) { return x < 0 ? -x : x; }

// Absolute value — branchless using bit tricks:
int abs_branchless(int x) {
    int mask = x >> 31;        // arithmetic shift: -1 if negative, 0 if positive
    return (x + mask) ^ mask;  // equivalent to: if (x<0) ~x+1 else x
}

// Clamp to [0, 255] — branchy:
int clamp_branchy(int x) {
    if (x < 0) return 0;
    if (x > 255) return 255;
    return x;
}

// Clamp — branchless (compiler often generates this anyway):
int clamp_branchless(int x) {
    x = x < 0   ? 0   : x;  // CMOV
    x = x > 255 ? 255 : x;  // CMOV
    return x;
}
```

---

## 10. Memory Access Optimization

### Array of Structs (AoS) vs. Struct of Arrays (SoA)

This is one of the highest-impact data layout decisions for SIMD and cache efficiency.

```c
// Array of Structs (AoS) — common OOP style
struct Particle_AoS {
    float x, y, z;     // position
    float vx, vy, vz;  // velocity
    float mass;
    float charge;       // 8 floats = 32 bytes per particle
};
struct Particle_AoS particles[N];

// Problem: to update only x-positions, we access:
// particles[0].x, particles[1].x, particles[2].x, ...
// These are 32 bytes apart → poor vectorization (gather required)
// Cache line brings in y, z, vx, vy, vz, mass, charge — all wasted

// Struct of Arrays (SoA) — SIMD-friendly layout
struct Particles_SoA {
    float x[N];    // all x-positions contiguous
    float y[N];    // all y-positions contiguous
    float z[N];
    float vx[N];
    float vy[N];
    float vz[N];
    float mass[N];
    float charge[N];
};
struct Particles_SoA particles;

// Update x-positions: access particles.x[0..3] → 4 floats contiguous
// Perfect for AVX2: one 128-bit load gets 4 x-values
// Cache efficiency: every byte loaded is useful
```

**Performance comparison (N=1M particles, update positions):**

```
Operation: x[i] += vx[i] * dt  (for all i)

AoS (scalar):    ~2.1 GFLOPS/s   (stride access, poor vectorization)
AoS (AVX2):      ~3.2 GFLOPS/s   (gather required, still strided)
SoA (scalar):    ~3.8 GFLOPS/s   (sequential access, better prefetch)
SoA (AVX2):      ~14.5 GFLOPS/s  (4.5x over AoS scalar; perfect vectorization)
```

### AoSoA: The Hybrid for Cache+SIMD

```c
// AoSoA: groups of SIMD-width elements, SoA within each group
#define SIMD_WIDTH 8  // 8 floats per AVX2 register

struct ParticleBlock {
    float x[SIMD_WIDTH];
    float y[SIMD_WIDTH];
    float z[SIMD_WIDTH];
    float vx[SIMD_WIDTH];
    float vy[SIMD_WIDTH];
    float vz[SIMD_WIDTH];
};  // 192 bytes = 3 cache lines

struct ParticleBlock blocks[N / SIMD_WIDTH];

// Benefits:
// - SoA within block → vectorizable with one load per component
// - Block size fits in L1 cache → good temporal locality
// - Used by high-performance physics libraries (Bullet, XPBD)
```

### Alignment

Misaligned loads can be slower (or fault) on some architectures.

```c
#include <stdlib.h>
#include <stdalign.h>
#include <string.h>

// Allocate 32-byte aligned memory (required for AVX2 aligned loads):
void *buf = aligned_alloc(32, size);      // C11
void *buf = posix_memalign(&ptr, 32, size); // POSIX

// Declare aligned stack arrays:
alignas(32) float data[1024];

// Tell the compiler a pointer is aligned:
float *aligned = __builtin_assume_aligned(raw_ptr, 32);

// Use aligned load intrinsics when alignment is guaranteed:
__m256 v = _mm256_load_ps(aligned);    // segfaults if not 32-byte aligned
__m256 v = _mm256_loadu_ps(unaligned); // safe but potentially slower

// Modern x86 (Sandy Bridge+): unaligned loads same speed as aligned
// when the data IS actually aligned. Penalty only for crossing cache line boundary.
// Older hardware: 10-20 cycle penalty for misaligned access.
```

### Struct Padding and Packing

```c
// Padded struct (compiler default — aligned for fastest access):
struct Padded {
    char  a;   // 1 byte
               // 3 bytes padding (to align b to 4-byte boundary)
    int   b;   // 4 bytes
    char  c;   // 1 byte
               // 7 bytes padding (to align d to 8-byte boundary)
    double d;  // 8 bytes
};  // sizeof = 24 bytes

// Packed struct (no padding — compact but slower to access):
struct __attribute__((packed)) Packed {
    char   a;  // 1 byte
    int    b;  // 4 bytes (misaligned!)
    char   c;  // 1 byte
    double d;  // 8 bytes (misaligned!)
};  // sizeof = 14 bytes (but unaligned accesses may be slow or fault on ARM)

// Optimal reordering — largest to smallest:
struct Optimal {
    double d;  // 8 bytes (offset 0, aligned)
    int    b;  // 4 bytes (offset 8, aligned)
    char   a;  // 1 byte  (offset 12)
    char   c;  // 1 byte  (offset 13)
               // 2 bytes padding to align to 8
};  // sizeof = 16 bytes (smaller than Padded, no misalignment)
```

---

## 11. Compiler Optimizations

### -O0 vs -O1 vs -O2 vs -O3

```
-O0: No optimization. Each C statement maps to distinct assembly.
     Used for debugging. 2-5x slower than -O2.

-O1: Basic optimizations: dead code elimination, simple constant folding,
     basic inlining of trivial functions.
     Low compile time. ~1.5-2x faster than -O0.

-O2: Default for production. Enables:
     - Full inlining (within limits)
     - Loop optimizations (strength reduction, unrolling)
     - Instruction scheduling (reorder for pipeline)
     - CSE (Common Subexpression Elimination)
     - Alias analysis (allows more optimization)
     - Typically 30-50% faster than -O1

-O3: Aggressive optimizations, adds:
     - Vectorization (auto-SIMD)
     - Aggressive loop transformations (interchange, fusion)
     - Increased inlining limits
     - May increase code size (instruction cache pressure)
     - Sometimes slower than -O2 for cache-sensitive code!
     - Add -march=native for target-specific instructions

-Os: Optimize for size (similar to -O2 but avoids code-growing transforms)
-Oz: Even more aggressive size reduction (Clang only)

Recommended production flags:
  gcc -O2 -march=native -mtune=native -flto
  clang -O2 -march=native -flto
```

**Checking what the compiler did:**

```bash
# View generated assembly (AT&T syntax):
gcc -O2 -S -o prog.s prog.c

# View with source interleaved:
gcc -O2 -g -S -fverbose-asm prog.c

# Check if loop was vectorized:
gcc -O2 -march=native -fopt-info-vec prog.c
# Outputs: prog.c:42:5: optimized: loop vectorized using 32 byte vectors

# Check inlining decisions:
gcc -O2 -fopt-info-inline prog.c
```

### Profile-Guided Optimization (PGO)

PGO uses runtime profiling data to make better optimization decisions: which branches are taken, which functions are hot, which call sites to inline.

```bash
# Step 1: Compile with instrumentation
gcc -O2 -fprofile-generate -march=native -o prog_instrumented prog.c

# Step 2: Run on representative workload (generates *.gcda files)
./prog_instrumented < typical_input.dat

# Step 3: Recompile using profile data
gcc -O2 -fprofile-use -fprofile-correction -march=native -o prog_pgo prog.c

# Typical gains: 5-20% speedup for CPU-bound workloads
# Why: better inlining decisions, better branch prediction hints to CPU,
#       better code layout (hot paths in same cache lines)
```

**LLVM/Clang PGO (more powerful):**

```bash
# Also supports instrumentation PGO:
clang -O2 -fprofile-instr-generate prog.c -o prog_inst
./prog_inst
llvm-profdata merge -output=prog.profdata default.profraw
clang -O2 -fprofile-instr-use=prog.profdata prog.c -o prog_pgo

# LLVM also supports sampling-based PGO via AutoFDO:
perf record -b ./prog            # branch sampling
create_llvm_prof --out=prof.txt  # convert perf data
clang -O2 -fprofile-sample-use=prof.txt prog.c
```

### Link-Time Optimization (LTO)

LTO allows the compiler to optimize across translation unit boundaries — inline functions from other .c files, eliminate dead code across modules.

```bash
# GCC LTO:
gcc -O2 -flto -o prog file1.c file2.c file3.c

# Clang ThinLTO (parallel, scalable):
clang -O2 -flto=thin -o prog file1.c file2.c file3.c

# Typical gains: 2-10% for well-modularized codebases,
#                up to 20% for codebases with heavy cross-file calls

# Make sure to also pass -flto to the linker (usually automatic with clang/gcc driver)
```

### Before/After Performance Example

```c
// Original code (unoptimized patterns):
double compute_sum(const double *arr, int n) {
    double sum = 0.0;
    for (int i = 0; i < n; i++) {
        sum = sum + arr[i];  // sequential reduction — hard to vectorize
    }
    return sum;
}

// Optimized: enables vectorization + reduces dependency chain
double compute_sum_fast(const double *arr, int n) {
    double s0 = 0, s1 = 0, s2 = 0, s3 = 0;  // 4 independent accumulators
    int i = 0;
    for (; i <= n - 4; i += 4) {
        s0 += arr[i+0];
        s1 += arr[i+1];
        s2 += arr[i+2];
        s3 += arr[i+3];
    }
    double sum = s0 + s1 + s2 + s3;
    for (; i < n; i++) sum += arr[i];
    return sum;
}

// Results (N=100M doubles, Intel Core i7-12700K, -O2 -march=native):
// compute_sum:       ~0.35 seconds  (~2.3 GB/s — sequential dep chain limits IPC)
// compute_sum_fast:  ~0.13 seconds  (~6.2 GB/s — vectorized, 4 independent chains)
// numpy (Python):    ~0.12 seconds  (~6.7 GB/s — uses AVX2 internally)
```

---

## 12. Benchmark Methodology

### Common Measurement Errors

**1. Not warming up caches and branch predictors:**
```c
// Wrong: first run sees cold caches
clock_t start = clock();
result = run_kernel(data, N);
clock_t end = clock();

// Right: warm up, then measure
run_kernel(data, N);   // warm-up run (discard)
run_kernel(data, N);   // warm-up run (discard)
clock_t start = clock();
for (int r = 0; r < REPS; r++)
    result = run_kernel(data, N);
clock_t end = clock();
double time_per_rep = (double)(end - start) / CLOCKS_PER_SEC / REPS;
```

**2. Dead code elimination:**
```c
// Wrong: compiler may eliminate unused result
double result = compute(x, N);
// result is never used → compiler deletes the whole computation

// Fix: use the result in a way the compiler can't eliminate
volatile double sink = result;  // volatile prevents dead-code elimination
// Or: use DoNotOptimize() (Google Benchmark pattern):
static void DoNotOptimize(double val) {
    __asm__ volatile("" : "+r"(val) : : "memory");
}
DoNotOptimize(result);
```

**3. CPU frequency scaling:**
```bash
# Disable frequency scaling during benchmark (requires root):
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Or use perf stat which counts cycles (frequency-independent):
perf stat -e cycles,instructions ./benchmark
# Then compute time = cycles / actual_frequency
```

**4. NUMA effects:**
```bash
# Pin to a single socket for reproducibility:
numactl --cpunodebind=0 --membind=0 ./benchmark
```

**5. Insufficient repetitions / no statistical analysis:**
```c
// Collect multiple samples:
#define TRIALS 20
double times[TRIALS];
for (int t = 0; t < TRIALS; t++) {
    struct timespec ts, te;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    run_kernel();
    clock_gettime(CLOCK_MONOTONIC, &te);
    times[t] = (te.tv_sec - ts.tv_sec) + (te.tv_nsec - ts.tv_nsec) * 1e-9;
}
// Sort and report:
qsort(times, TRIALS, sizeof(double), cmp_double);
printf("Median: %.3f ms\n", times[TRIALS/2] * 1000);
printf("Min:    %.3f ms\n", times[0] * 1000);
printf("Max:    %.3f ms\n", times[TRIALS-1] * 1000);
// Never report just the mean — outliers dominate. Report median and min.
```

**6. Confounding factors:**
```bash
# Isolate CPU (prevent OS scheduler from migrating your process):
taskset -c 2 ./benchmark         # pin to core 2

# Disable address space layout randomization (affects branch predictor):
echo 0 | sudo tee /proc/sys/kernel/randomize_va_space

# Disable transparent huge pages (affects allocation behavior):
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
```

### Timing APIs

```c
#include <time.h>

// CLOCK_MONOTONIC: wall time, monotonically increasing, not affected by NTP
// Best for measuring elapsed time
struct timespec start, end;
clock_gettime(CLOCK_MONOTONIC, &start);
do_work();
clock_gettime(CLOCK_MONOTONIC, &end);

double elapsed_ns = (end.tv_sec - start.tv_sec) * 1e9 +
                    (end.tv_nsec - start.tv_nsec);

// CLOCK_PROCESS_CPUTIME_ID: CPU time only (excludes I/O wait, sleep)
// Use when you want to measure only CPU-bound work

// TSC (rdtsc): lowest-overhead, ~1 cycle to read
// But: may not account for frequency changes; use only if you know the frequency
uint64_t cycles_elapsed = rdtsc_end - rdtsc_start;
double time_ns = cycles_elapsed / cpu_freq_ghz;  // approximate
```

### Statistical Significance

```python
import numpy as np
from scipy import stats

# Samples from two implementations:
baseline_times = [1.23, 1.24, 1.22, 1.25, 1.23]  # seconds
optimized_times = [0.95, 0.94, 0.96, 0.95, 0.94]

# Speedup:
speedup = np.median(baseline_times) / np.median(optimized_times)
print(f"Speedup: {speedup:.2f}x")

# Is the difference statistically significant?
t_stat, p_value = stats.ttest_ind(baseline_times, optimized_times)
print(f"p-value: {p_value:.4f}")  # p < 0.05: statistically significant
# But p-value only tells you it's probably real, not that it matters.
# Also report effect size (e.g., speedup percentage).
```

---

## 13. Exercises

### Easy

1. **FLOPS calculation:** A GPU has 5,120 CUDA cores, each capable of 1 FMA per cycle at 1.8 GHz. What is its peak FP32 throughput in TFLOPS?

2. **Amdahl's Law:** A program spends 30% of its time in serial (non-parallelizable) code. What is the maximum speedup achievable with: 2 cores? 8 cores? 64 cores? Infinite cores?

3. **Roofline placement:** Given a CPU with 200 GFLOPS peak and 50 GB/s DRAM bandwidth, and a kernel with 1.5 FLOPs/Byte arithmetic intensity:
   - What is the ridge point?
   - Is this kernel memory-bound or compute-bound?
   - What is the performance ceiling?

4. **Struct layout:** Calculate the size of this struct as the compiler would lay it out, and the optimal size if you reorder fields:
   ```c
   struct Example { char a; double b; char c; int d; char e; };
   ```

5. **Barrier choice:** Explain why `SFENCE` alone is insufficient to ensure a consumer sees data written by a producer thread, but `MFENCE` works.

### Medium

6. **Cache blocking:** Write a cache-blocked matrix transpose for an N×N matrix of doubles. Choose a block size that fits in L2 cache (assume 256 KB L2). Benchmark against the naive version for N=1024 and N=4096.

7. **SoA conversion:** Given this AoS particle struct, convert it to SoA layout and rewrite the position update loop `pos[i] += vel[i] * dt`. Benchmark both with N=10M particles.
   ```c
   struct Particle { float px, py, pz, vx, vy, vz, mass; };
   struct Particle particles[N];
   ```

8. **Branch elimination:** Write a function that computes the absolute difference between two uint8_t values, saturating at 255. First write the branchy version, then rewrite using only bitwise and arithmetic operations (no branches). Verify correctness with all 256×256 input combinations.

9. **Profiling workflow:** Profile a program with `perf stat`. Given the output shows IPC=0.45 and LLC-miss-rate=35%, diagnose the bottleneck and propose two concrete fixes.

10. **PGO experiment:** Take a C program with a function that has multiple branches. Compile with and without PGO. Compare the generated assembly (using `objdump -d` or `gcc -S`) to see how branch layout changes.

### Hard

11. **Roofline analysis:** Implement a dense matrix-vector multiplication (y = Ax, A is N×N FP64). Measure:
    - Actual GFLOPS/s using hardware counters
    - Actual memory bandwidth using perf or PAPI
    - Place the result on a Roofline chart for your machine
    - Identify whether the bottleneck is compute or memory and explain the arithmetic intensity

12. **Auto-parallelism with OpenMP:** Take a workload that includes a serial preprocessing step (20% of time), a parallel computation phase (75% of time), and a serial reduction (5%). Implement it with OpenMP. Measure actual speedup with 2, 4, 8 threads. Compare to Amdahl's prediction. Explain any deviation.

13. **Full optimization pipeline:** Take this naive function and optimize it completely:
    ```c
    double dot_product(const float *a, const float *b, int n) {
        double sum = 0;
        for (int i = 0; i < n; i++) sum += (double)a[i] * b[i];
        return sum;
    }
    ```
    Apply: loop unrolling, SIMD intrinsics (AVX2), multiple accumulators, alignment. Measure GFLOPS/s at each stage for n=10M. What fraction of peak compute and peak bandwidth do you achieve?

14. **Top-down analysis:** Using Intel's Top-Down methodology (via `perf stat -M TopdownL1` or VTune), analyze a workload of your choice. Classify it as Frontend/Backend/Bad Speculation/Retiring, drill down to identify the specific bottleneck (e.g., "L3 miss dominated," "branch misprediction dominated"), and apply targeted fixes.

---

## 14. Key Formulas

### Performance Metrics

```
IPC = Instructions_Retired / CPU_Cycles
CPI = CPU_Cycles / Instructions_Retired = 1 / IPC
MIPS = IPC × Freq_MHz
Peak_GFLOPS = Cores × Freq_GHz × SIMD_width × FMA_factor × FP_units
Arithmetic_Intensity = FLOPs / Bytes_transferred
```

### Amdahl and Gustafson

```
Amdahl Speedup:   S(N) = 1 / ((1-p) + p/N)
Amdahl Max:       S(∞) = 1 / (1-p)  [where p = parallel fraction]

Gustafson Speedup: S(N) = N - a(N-1)  [where a = serial fraction of parallel work]
```

### Roofline

```
Ridge_Point = Peak_GFLOPS / Peak_Bandwidth_GBs   [FLOPs/Byte]

Attainable_Performance = min(Peak_GFLOPS, AI × Peak_Bandwidth_GBs)

Efficiency = Actual_GFLOPS / Attainable_Performance × 100%
```

### Memory Hierarchy Bandwidth (approximate, Intel Alder Lake)

```
L1: ~2,000 GB/s (per core)
L2:   ~700 GB/s (per core)
L3:   ~300 GB/s (shared)
DRAM:  ~60 GB/s (2× DDR5-4800 channels)
```

### Branch Prediction Cost

```
Misprediction_penalty ≈ 15-20 cycles (modern OOO CPU)
Perf_loss = Miss_rate × Branches_per_instruction × Penalty_cycles × Freq
```

### Cache Miss Cost (approximate cycles, Intel Alder Lake)

```
L1 hit:  4 cycles
L2 hit: 12 cycles
L3 hit: 40 cycles
DRAM:  200+ cycles (with address translation overhead)
```

### Lock-Free Performance Rules of Thumb

```
Uncontended spin: < 1 cycle (spin on local variable with backoff)
Contended atomic CAS (same socket): ~50-100 cycles
Contended atomic CAS (cross-socket NUMA): ~200-300 cycles
pthread_mutex lock/unlock (uncontended): ~20-40 ns
```

### Optimization Impact Summary

```
Optimization                    Typical Speedup     Notes
─────────────────────────────────────────────────────────────────
-O2 vs -O0                      2-5x               Always do this
-O3 + -march=native             1.3-2x over -O2    Workload-dependent
LTO                             1.05-1.2x          Cross-module inlining
PGO                             1.05-1.2x          Needs representative input
Auto-vectorization (SSE/AVX2)   2-8x               For FP-intensive loops
Cache blocking (tiling)         2-30x              For matrix ops, stencils
SoA vs AoS                      2-5x               SIMD-friendly access
False sharing removal           5-40x              Parallel counter updates
NUMA-aware allocation           1.3-2.5x           Cross-socket workloads
```

---

### Quick Reference: Profiling Decision Tree

```
Start: program is slow
       │
       ▼
  perf stat: check IPC
       │
       ├─ IPC < 1.0? ──────────────────────────────────┐
       │                                                 │
       │  Check LLC miss rate                           │
       │       │                                        │
       │       ├─ > 5% MPKI → MEMORY BOUND              │
       │       │    Fix: cache blocking, SoA, prefetch   │
       │       │                                        │
       │       └─ < 1% MPKI → check branch miss rate   │
       │                │                               │
       │                ├─ > 5% → BRANCH BOUND          │
       │                │    Fix: branchless, LUT, sort │
       │                │                               │
       │                └─ < 1% → check stall cycles   │
       │                         → STRUCTURAL HAZARD    │
       │                              Fix: ILP, unroll  │
       │                                                │
       └─ IPC > 3.0? ──────────────────────────────────┘
            │
            ├─ CPU usage < 100%? → LOCK CONTENTION or I/O BOUND
            │    Fix: async I/O, lock-free, reduce critical section
            │
            └─ CPU usage ~100%? → COMPUTE BOUND
                 Fix: SIMD, algorithmic reduction in FLOPs, parallelism
```
