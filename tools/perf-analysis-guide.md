# Hardware Performance Analysis: A Practical Tool Guide

## Linux perf, VTune, Cachegrind, and LIKWID

This guide covers the major tools used by performance engineers to identify CPU
bottlenecks, cache inefficiencies, branch mispredictions, and false sharing in
real programs. Each section includes actual command syntax and representative output.

---

## 1. perf stat — Counting Hardware Events

`perf stat` attaches to a process and collects hardware performance counter values
for the duration of execution. It is the first tool to reach for when profiling.

### 1.1 Essential Event Set

Always start with this baseline:

```bash
perf stat -e cycles,instructions,cache-references,cache-misses,\
branch-instructions,branch-misses,context-switches,\
L1-dcache-loads,L1-dcache-load-misses,LLC-loads,LLC-load-misses \
./your_program arg1 arg2
```

### 1.2 Annotated Example Output

```
 Performance counter stats for './matmul 1024':

     12,847,392,113      cycles                    #    3.421 GHz
      8,231,048,907      instructions              #    0.64  insn per cycle
      1,203,847,293      cache-references
        842,938,122      cache-misses              #   70.02 % of all cache refs
      1,847,291,034      branch-instructions
          23,840,219      branch-misses             #    1.29 % of all branches
              2,847      context-switches
      3,201,847,293      L1-dcache-loads
        198,493,827      L1-dcache-load-misses      #    6.20 % of all L1 loads
         52,938,127      LLC-loads
         41,293,827      LLC-load-misses            #   78.01 % of all LLC loads

       3.754831293 seconds time elapsed
       3.748291000 seconds user
       0.006291000 seconds sys
```

**Interpreting this output:**

- `IPC = instructions / cycles = 8.23B / 12.85B = 0.64`
  This is very low. A modern superscalar CPU can retire 3-5 instructions/cycle.
  The low IPC here is caused by the 70% LLC miss rate — the CPU is stalled waiting for
  DRAM on most memory references. This is a memory-bound workload.

- `LLC-load-misses = 78%` means 78% of last-level cache accesses go to DRAM.
  Each DRAM access costs ~60-200 ns, explaining the stall.

- `branch-misses = 1.29%` is reasonable. Not a significant source of overhead here.

### 1.3 IPC as a Health Metric

```
IPC < 0.5   → severely memory or I/O bound
IPC 0.5–1.5 → memory bound or poor instruction mix
IPC 1.5–2.5 → moderate; typical for data-parallel code
IPC 2.5–4.0 → good; approaching hardware limits
IPC > 4.0   → excellent; SIMD vectorization is working

Theoretical max for typical superscalar: 4-6 IPC (4 execution ports, mixed ops)
```

### 1.4 Useful stat Flags

```bash
# Run for all CPU threads of a process tree
perf stat --all-threads -p <pid>

# Repeat measurement N times and report mean ± stddev
perf stat --repeat 5 ./program

# Measure specific CPU events by raw PMU code (see section 5)
perf stat -e r04c8,r0124 ./program

# Breakdown by CPU core (for NUMA/affinity analysis)
perf stat --per-core ./program

# Capture child processes too
perf stat --follow-forks ./program
```

---

## 2. perf record + perf report — Sample-Based Profiling

`perf record` samples the program counter at regular intervals (driven by a PMU
overflow interrupt) and writes samples to `perf.data`. `perf report` analyzes this.

### 2.1 Basic CPU Profiling

```bash
# Sample at 999 Hz (99 Hz avoids lock-step with OS timer at 100 Hz)
perf record -F 999 -g ./program

# View results interactively
perf report --stdio

# View with call graph
perf report --call-graph=graph --stdio
```

### 2.2 Example perf report Output

```
# Samples: 48K of event 'cycles'
# Event count (approx.): 49,283,847,291
#
# Overhead  Command   Shared Object       Symbol
# ........  ........  ..................  ...................................
#
    62.31%  matmul    matmul              [.] inner_loop
    14.82%  matmul    matmul              [.] matmul_naive
     8.43%  matmul    libc-2.31.so        [.] __memcpy_avx_unaligned
     5.91%  matmul    [kernel]            [k] copy_user_enhanced_fast_string
     4.12%  matmul    matmul              [.] init_matrices
     2.47%  matmul    [kernel]            [k] page_fault
     1.94%  matmul    matmul              [.] verify_result

# The inner_loop function consumes 62% of cycles — this is the hot function.
```

### 2.3 Annotating Hot Functions

```bash
# See which lines / instructions are hottest
perf annotate inner_loop --stdio

# Sample output:
         :      for (int k = 0; k < N; k++) {
         :          C[i*N+j] += A[i*N+k] * B[k*N+j];
   0.02  :   401234:   movsd  xmm0, [rdi+rax*8]      ; load A[i*N+k]
  48.31  :   401239:   movsd  xmm1, [rsi+rcx*8]      ; load B[k*N+j]  ← HOT (cache miss)
   0.14  :   40123e:   mulsd  xmm0, xmm1
   0.08  :   401242:   addsd  xmm2, xmm0
   0.01  :   401246:   inc    rax
   0.03  :   401249:   cmp    rax, rdx
   0.00  :   40124c:   jl     401234

# 48% of samples hit the B[k*N+j] load — this is the strided access causing cache misses.
# Fix: transpose B before the multiply.
```

### 2.4 Flame Graphs

Flame graphs aggregate call stacks into a visual hierarchy where width = time spent.
They are the most efficient way to spot hot call paths.

```bash
# Step 1: Record with call graph using DWARF unwinding (more accurate than frame pointers)
perf record -F 999 -g --call-graph=dwarf ./program

# Step 2: Convert to folded format
perf script | stackcollapse-perf.pl > out.folded

# Step 3: Generate SVG flame graph
flamegraph.pl out.folded > flamegraph.svg

# Open in browser:
firefox flamegraph.svg

# Install the scripts:
git clone https://github.com/brendangregg/FlameGraph.git
export PATH=$PATH:$(pwd)/FlameGraph
```

Flame graph interpretation:
- X-axis: time (or sample count) — wider = more time
- Y-axis: call stack depth — top frame is where CPU was when sampled
- Color: random (for visual differentiation) unless using custom palettes
- Look for: wide flat tops (hot functions), tall towers (deep call stacks)

---

## 3. perf top — Live Profiling

`perf top` shows a continuously updating view of the hottest functions system-wide
(or for a specific process), sorted by CPU usage. Useful for a quick diagnosis.

```bash
# System-wide top
sudo perf top

# Per-process
perf top -p <pid>

# Show annotated assembly for a function
# Press 'a' in interactive mode while hovering a function

# Example output:
   PerfTop:    4821 irqs/sec  kernel:1.3%  exact: 98.7% [4000Hz cycles]
------------------------------------------------------------
  13.34%  [kernel]               [k] clear_page_orig
  10.82%  postgres               [.] hash_search_with_hash_value
   9.14%  postgres               [.] ExecEvalExpr
   7.44%  libpq.so               [.] PQexec
   6.71%  [kernel]               [k] copy_user_enhanced_fast_string
```

---

## 4. perf c2c — Cache-to-Cache (False Sharing) Analysis

`perf c2c` (cache-to-cache) is specialized for detecting false sharing between threads.
It uses HITM (Hit-In-Modified) events: a cache miss that hits a Modified line in another
core's cache, which is the signature of false sharing or true sharing.

### 4.1 Recording and Reporting

```bash
# Record cache-to-cache events
perf c2c record -F 30000 --all-user -g -- ./multithreaded_program

# Analyze results
perf c2c report --call-graph --stdio

# Example output:
=================================================
            Shared Data Cache Line Table
=================================================
#
#                          Total   |    LLC   |   Remote  |    HITM
# Index           Pid       Hit    |   Load   |    HITM   |   total %
# .....  ...........  ..........  ..........  ..........  ..........
#
      0       12345       18,291      12,382       5,001       27.35%
      1       12345        9,847       7,291       1,832       10.02%
#
# Cacheline: 0xffff888104a28080  pid: 12345  tid: 12346
# Tot HITMs: 5,001   (27.35%)
# HITM in LLC: 1,832
# HITM Remote: 0
# Shared Cache Line accessed by multiple threads:
#
#        Sym   Offset  Pid      Tid  Code addr   hitm    cycles   Symbol
# ............ ....... ...... ...... .......... ....... -------- .......
#
      Thread 1   [0x0]  12346  12347  0x401a34    2,183   87.3    update_counter
      Thread 2   [0x4]  12346  12348  0x401b12    2,818   91.2    update_counter
#
# The two threads are hitting different bytes (offset 0 and offset 4)
# within the same 64-byte cache line — classic false sharing.
```

### 4.2 Interpreting c2c Output

- **HITM** (Hit In Modified): a cache load that found the line in Modified state
  in another cache. This requires: (1) the owning cache flushes the line, (2) the
  requesting core gets it, (3) the owning cache invalidates its copy.
  This is expensive: ~300-500 cycles per HITM on a 2-socket system.

- A high HITM percentage on a specific cache line points to either:
  - **True sharing**: multiple threads update the same variable (may be correct behavior)
  - **False sharing**: threads update different variables that happen to share a cache line

- **Fix for false sharing**: pad structs so hot variables occupy separate cache lines:
  ```c
  // Before (false sharing):
  struct Counter {
      int thread0_count;   // bytes 0-3
      int thread1_count;   // bytes 4-7    <-- same cache line!
  } counters;

  // After (padded):
  struct alignas(64) PaddedCounter {
      int count;
      char padding[60];    // fill to 64-byte cache line boundary
  };
  PaddedCounter counters[NUM_THREADS];
  ```

---

## 5. PMU Event Codes — Hardware-Specific Events

Generic events (cycles, instructions) are portable. For detailed microarchitecture
analysis, use raw PMU event codes.

### 5.1 Listing Available Events

```bash
# List all available events
perf list

# Output excerpt:
branch-instructions OR branches                [Hardware event]
branch-misses                                  [Hardware event]
cache-misses                                   [Hardware event]
cache-references                               [Hardware event]
cpu-cycles OR cycles                           [Hardware event]
instructions                                   [Hardware event]
L1-dcache-load-misses                          [Hardware event]
L1-dcache-loads                                [Hardware event]
L1-dcache-prefetch-misses                      [Hardware event]
L1-dcache-stores                               [Hardware event]
L1-icache-load-misses                          [Hardware event]
L2-dcache-load-misses                          [Hardware event]
...
# Hardware cache events:
  L1-dcache-loads                               [Hardware cache event]
  L1-dcache-load-misses                         [Hardware cache event]
  LLC-loads                                     [Hardware cache event]
  LLC-load-misses                               [Hardware cache event]
# Kernel PMU events (CPU-specific):
  cpu/event=0xd1,umask=0x01,name=MEM_LOAD_RETIRED.L1_HIT/  [Kernel PMU event]
  cpu/event=0xd1,umask=0x02,name=MEM_LOAD_RETIRED.L2_HIT/
  cpu/event=0xd1,umask=0x04,name=MEM_LOAD_RETIRED.L3_HIT/
  cpu/event=0xd1,umask=0x20,name=MEM_LOAD_RETIRED.L3_MISS/
```

### 5.2 Key Intel Skylake/Icelake Event Codes

| Event Name                        | Event Code | Umask | Description                          |
|-----------------------------------|------------|-------|--------------------------------------|
| MEM_LOAD_RETIRED.L1_HIT           | 0xD1       | 0x01  | Loads retired that hit L1            |
| MEM_LOAD_RETIRED.L2_HIT           | 0xD1       | 0x02  | Loads retired that hit L2            |
| MEM_LOAD_RETIRED.L3_HIT           | 0xD1       | 0x04  | Loads retired that hit L3            |
| MEM_LOAD_RETIRED.L3_MISS          | 0xD1       | 0x20  | Loads retired that miss all caches   |
| CYCLE_ACTIVITY.STALLS_L3_MISS     | 0xA3       | 0x06  | Cycles stalled waiting for L3 miss   |
| BR_MISP_RETIRED.ALL_BRANCHES      | 0xC5       | 0x00  | Mispredicted branch instructions     |
| UOPS_ISSUED.ANY                   | 0x0E       | 0x01  | Uops issued to execution units       |
| UOPS_RETIRED.RETIRE_SLOTS         | 0xC2       | 0x02  | Uops that retired                    |
| INT_MISC.RECOVERY_CYCLES          | 0x0D       | 0x01  | Pipeline recovery cycles             |
| IDQ_UOPS_NOT_DELIVERED.CORE       | 0x9C       | 0x01  | Uops not delivered (frontend stall)  |

```bash
# Using raw event codes (Intel Skylake):
perf stat -e cpu/event=0xd1,umask=0x20,name=LLC_MISS/,\
cpu/event=0xa3,umask=0x06,name=STALLS_L3_MISS/,\
cpu/event=0xc5,umask=0x00,name=BR_MISP/ \
./program

# Find events in Intel's PMU reference:
# https://perfmon-events.intel.com/
# Or use: ocperf.py (wrapper that handles symbolic names)
```

### 5.3 AMD Zen 3/4 Key Events

| Event                      | Event Code | Description                              |
|----------------------------|------------|------------------------------------------|
| RETIRED_INSTRUCTIONS       | 0xC0       | Retired instructions                     |
| RETIRED_BRANCH_INSTR       | 0xC2       | Retired branch instructions              |
| RETIRED_MISP_BRANCH        | 0xC3       | Mispredicted branches                    |
| L2_CACHE_MISS.ALL          | 0x64/0x07  | L2 cache misses (all demand accesses)    |
| L3_CACHE_MISS_LAT.ALL      | varies     | L3 cache miss latency                    |

---

## 6. Intel VTune — Top-Down Microarchitecture Analysis

Intel VTune Profiler (free for basic use) implements the Top-Down Microarchitecture
Analysis (TMA) methodology, which categorizes wasted CPU cycles into a hierarchy.

### 6.1 The TMA Hierarchy

```
All pipeline slots (4 per cycle on a 4-wide machine)
│
├── Retiring           (slots doing useful work — goal: maximize this)
│   └── Heavy Operations (expensive uops: FDIV, string ops)
│
├── Bad Speculation    (slots wasted on mispredicted or squashed uops)
│   ├── Branch Misprediction
│   └── Machine Clears (memory ordering violations, SMC, etc.)
│
├── Frontend Bound     (CPU can't fetch/decode fast enough)
│   ├── Fetch Latency  (I-cache misses, ITLB misses, branch misp. redirect)
│   └── Fetch Bandwidth (branch density, decode throughput limits)
│
└── Backend Bound      (instructions ready but execution units busy or waiting)
    ├── Memory Bound   (stalls waiting for loads/stores)
    │   ├── L1 Bound   (L1 cache contention, store forwarding)
    │   ├── L2 Bound
    │   ├── L3 Bound
    │   └── DRAM Bound (LLC misses going to DRAM — worst case)
    └── Core Bound     (execution unit or port contention)
        ├── Divider    (FP/INT division throughput)
        ├── Port Util. (imbalanced port usage)
        └── Serializing Operations (LFENCE, MFENCE, etc.)
```

### 6.2 Running VTune Command-Line Analysis

```bash
# Install VTune (free):
# https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler-download.html

# Run hotspots analysis:
vtune -collect hotspots -result-dir ./vtune_results -- ./program

# Run microarchitecture exploration (requires PMU access):
vtune -collect uarch-exploration -result-dir ./vtune_uarch -- ./program

# Run memory access analysis:
vtune -collect memory-access -result-dir ./vtune_mem -- ./program

# Generate text report:
vtune -report summary -result-dir ./vtune_results -format text

# Example TMA summary output:
# Metric Name                       | Value
# ----------------------------------|-------
# Clockticks                        | 12,847,392,113
# Instructions Retired              | 8,231,048,907
# IPC                               | 0.64
# Retiring                          | 16.2%    <- only 16% of slots doing useful work!
# Bad Speculation                   |  2.3%
# Frontend Bound                    |  4.1%
# Backend Bound                     | 77.4%    <- 77% of slots stalled in backend
#   Memory Bound                    | 74.1%
#     DRAM Bound                    | 68.3%    <- primary bottleneck: DRAM latency
#   Core Bound                      |  3.3%
```

### 6.3 Using perf stat for TMA on Linux

The open-source `pmu-tools` (by Andi Kleen) implements TMA for Linux:

```bash
git clone https://github.com/andikleen/pmu-tools.git
cd pmu-tools

# Run TMA analysis:
./toplev.py --level 4 -x , -o toplev.csv -- ./program

# Quick 2-level summary:
./toplev.py -l 2 ./program

# Example output:
# BE             Backend_Bound:                   77.43 % Slots
# BE/Mem         Backend_Bound.Memory_Bound:      74.12 % Slots
# BE/Mem/DRAM    Backend_Bound.DRAM_Bound:        68.29 % Slots  <==
# FE             Frontend_Bound:                   4.08 % Slots
# BAD            Bad_Speculation:                  2.29 % Slots
# RET            Retiring:                        16.20 % Slots
```

---

## 7. Valgrind Cachegrind / Callgrind

Valgrind tools use binary instrumentation — they simulate instruction execution and
can count events with perfect accuracy (no sampling). This comes at a significant
slowdown (10-100x slower than native). Best used for small, deterministic workloads.

### 7.1 Cachegrind: Cache Simulation

```bash
# Run with default cache sizes (L1=32KB/4-way, L2=512KB/8-way, LLC=8MB)
valgrind --tool=cachegrind ./program

# Specify cache geometry to match your actual CPU:
valgrind --tool=cachegrind \
  --I1=32768,8,64 \    # L1-I: 32KB, 8-way, 64B lines
  --D1=32768,8,64 \    # L1-D: 32KB, 8-way, 64B lines
  --LL=8388608,16,64 \ # LLC:  8MB, 16-way, 64B lines
  ./program

# Annotate source with cache miss data:
cg_annotate cachegrind.out.<pid>

# Example output:
# --------------------------------------------------------------------------------
# I refs:      4,832,948,293
# I1  misses:      2,847,129
# LLi misses:         38,129
# I1  miss rate:        0.06%
# LLi miss rate:        0.00%
# --------------------------------------------------------------------------------
# D refs:      2,193,847,293  (1,982,847,132 rd + 210,000,161 wr)
# D1  misses:    198,493,827  (  193,482,193 rd +   5,011,634 wr)
# LLd misses:    162,938,127  (  160,984,221 rd +   1,953,906 wr)
# D1  miss rate:        9.05% (          9.76%     +      2.39%  )
# LLd miss rate:        7.43% (          8.12%     +      0.93%  )
# --------------------------------------------------------------------------------
#
# File:Function                          Ir      I1mr ILmr          Dr       D1mr DLmr
# --------------------------------------------------------------------------
# matmul.c:inner_loop         4,198,374,293   2,847    23  1,982,847,132  193,482  162,938
```

### 7.2 Callgrind: Call Graph Profiling

Callgrind extends Cachegrind with call graph data and can be visualized with KCachegrind.

```bash
valgrind --tool=callgrind ./program

# Visualize interactively:
kcachegrind callgrind.out.<pid>

# Text report:
callgrind_annotate callgrind.out.<pid> --auto=yes

# Toggle cache simulation off for faster pure call-graph analysis:
valgrind --tool=callgrind --cache-sim=no --branch-sim=no ./program
```

---

## 8. LIKWID — HPC Performance Counter Tool

LIKWID (Like I Knew What I'm Doing) is designed for HPC environments. It provides
reliable hardware counter access without perf's event multiplexing artifacts.

### 8.1 Installation

```bash
# From package manager (Ubuntu):
sudo apt-get install likwid

# Or from source (for latest version):
git clone https://github.com/RRZE-HPC/likwid.git
cd likwid && make && sudo make install
```

### 8.2 likwid-perfctr

```bash
# List available performance groups:
likwid-perfctr -a

# Available groups (excerpt):
# BRANCH          - Branch prediction miss rate/ratio
# CACHE           - Data cache miss rate/ratio
# CYCLE_ACTIVITY  - Cycle activity ratios
# DATA            - Load to store ratio
# FLOPS_AVX       - FLOP counts for AVX/FMA instructions
# L2              - L2 cache bandwidth in MBytes/s
# L3              - L3 cache bandwidth in MBytes/s
# MEM             - Main memory bandwidth in MBytes/s
# TLB_DATA        - TLB miss rate/ratio for data

# Measure memory bandwidth:
likwid-perfctr -g MEM -C 0 ./program

# Example output:
# +----------------------------+------------+
# |           Metric           |   Core 0   |
# +----------------------------+------------+
# |    Runtime (RDTSC) [s]     |   3.7549   |
# |   Runtime unhalted [s]     |   3.7481   |
# |       Clock [MHz]          |   3421.0   |
# |           CPI              |   1.5614   |
# |  Memory read bandwidth     | 28749.23   |  <- MB/s
# |  Memory read data volume   |  107929.8  |  <- MB
# |  Memory write bandwidth    |   3847.12  |  <- MB/s
# |  Memory write data volume  |   14430.8  |  <- MB
# |  Memory bandwidth          |  32596.35  |  <- MB/s total
# +----------------------------+------------+

# Measure FLOPS:
likwid-perfctr -g FLOPS_AVX -C 0-3 ./program

# +------------------------------+-----------+-----------+-----------+-----------+
# |           Metric             |   Core 0  |   Core 1  |   Core 2  |   Core 3  |
# +------------------------------+-----------+-----------+-----------+-----------+
# | DP MFlops/s                  |   42193.2 |   42087.4 |   41994.8 |   42112.3 |
# | SP MFlops/s                  |       0.0 |       0.0 |       0.0 |       0.0 |
# +------------------------------+-----------+-----------+-----------+-----------+
```

### 8.3 likwid-topology

```bash
# Show CPU topology (NUMA, cache hierarchy):
likwid-topology -g

# Output excerpt:
# CPU name:          Intel(R) Core(TM) i9-9900K CPU @ 3.60GHz
# CPU clock:         3.60 GHz
# *************************************************************
# Hardware Thread Topology
# *************************************************************
# Sockets:     1
# Cores per socket:  8
# Threads per core:  2
# *************************************************************
# Cache Topology
# *************************************************************
# Level:     1
# Size:      32 kB
# Type:      Data cache
# Associativity: 8
# Line size:     64 Byte
# *****
# Level:     3
# Size:      16 MB
# Type:      Unified cache
# Associativity: 16
# Line size:     64 Byte
# Shared among: 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15
```

### 8.4 likwid-bench — Micro-Benchmark Suite

```bash
# Measure stream-like memory bandwidth:
likwid-bench -t copy -s 100MB -w S0:1GB:1

# Output:
# MBytes/s:  35847.23
# Iterations:  100
```

---

## 9. Practical Examples

### 9.1 Profiling a Naive Matrix Multiply

```bash
# Compile with debug info for annotation:
gcc -O2 -g -o matmul matmul.c

# Step 1: Quick health check
perf stat ./matmul 1024

# IPC = 0.64, LLC miss rate = 78% → memory bound. Proceed to detailed analysis.

# Step 2: Find hot functions
perf record -F 999 -g ./matmul 1024
perf report --stdio | head -30

# inner_loop = 62% of time. Annotate it:
perf annotate inner_loop --stdio | head -50

# Hottest line: load B[k*N+j] — strided column access.

# Step 3: Quantify the DRAM bottleneck
perf stat -e cpu/event=0xd1,umask=0x20,name=DRAM_MISS/,\
cpu/event=0xa3,umask=0x06,name=STALL_DRAM/ \
./matmul 1024

# STALL_DRAM / cycles = 68% → 68% of all cycles, CPU is stalled waiting for DRAM.

# Fix: transpose B before multiply, or use cache-blocked (tiled) algorithm.
gcc -O2 -g -DTILED -o matmul_tiled matmul.c
perf stat ./matmul_tiled 1024

# New IPC: 2.8 (vs 0.64). Speedup: ~4x.
```

### 9.2 Identifying False Sharing

```bash
# Multi-threaded counter increment (buggy version with false sharing):
gcc -O2 -g -pthread -o counter_bad counter_bad.c
gcc -O2 -g -pthread -DPADDED -o counter_good counter_good.c

# Step 1: Confirm performance difference
time ./counter_bad  &    # 4 threads, 100M increments each
time ./counter_good &    # padded version

# counter_bad:  ~3.2s  (cacheline ping-pong)
# counter_good: ~0.4s  (8x speedup from eliminating false sharing)

# Step 2: Use perf c2c to see the contended cacheline
perf c2c record -- ./counter_bad
perf c2c report --stdio 2>&1 | head -60

# Output will show high HITM count on the counters[] array line.

# Step 3: Confirm with perf stat (cross-core HITM events):
perf stat -e cpu/event=0xd0,umask=0x09,name=LOAD_HIT_L3_HITM/ ./counter_bad

# High LOAD_HIT_L3_HITM count confirms false sharing (loads hitting Modified line
# in a remote core's L3 cache).
```

### 9.3 Finding Branch Mispredictions

```bash
# Example: binary search vs. linear scan on a sorted array
gcc -O2 -g -o search search.c

perf stat -e branch-instructions,branch-misses,\
cpu/event=0xc5,umask=0x00,name=BR_MISP_RETIRED/ \
./search

# Output:
#   1,294,847,193   branch-instructions
#      94,827,293   branch-misses          #   7.32% of all branches
#      94,812,947   BR_MISP_RETIRED

# 7.32% misprediction rate is high. Identify which branch:
perf record -e branch-misses -F 99999 ./search
perf report --stdio

# Top mispredict source: binary_search at the mid-point comparison.
# Data-dependent branch on sorted but searched randomly → near-50% misprediction.

# Fix options:
# 1. Branchless binary search using cmov (conditional move)
# 2. Eytzinger layout (cache-friendly binary search)
# 3. SIMD linear scan for small N

gcc -O2 -g -DBRANCHLESS -o search_bf search.c
perf stat -e branch-misses ./search_bf
# branch-misses: 2,847,293  (0.22% — near zero)
```

---

## 10. Perf Command Cheat Sheet

```bash
# ─── Basic event counting ──────────────────────────────────────────────────
perf stat ./program                          # default events
perf stat -e cycles,instructions,cache-misses,branch-misses ./program
perf stat --repeat 5 ./program              # 5 runs, show mean±stddev
perf stat -a sleep 10                        # system-wide for 10 seconds

# ─── Sampling profiler ────────────────────────────────────────────────────
perf record ./program                        # default: cycles at 4000 Hz
perf record -F 999 ./program                 # custom frequency
perf record -e cache-misses ./program        # sample on cache misses
perf record -g ./program                     # with call graph (frame pointer)
perf record --call-graph=dwarf ./program     # DWARF unwinding (better for O2)

# ─── Report ───────────────────────────────────────────────────────────────
perf report                                  # interactive TUI
perf report --stdio                          # text output
perf report --sort=dso,symbol                # sort by DSO then symbol
perf report --call-graph=graph --stdio       # flat call graph
perf report --call-graph=fractal --stdio     # fractional call graph

# ─── Annotation ───────────────────────────────────────────────────────────
perf annotate function_name --stdio          # annotate a function
perf annotate -l function_name               # with source (needs -g compile)

# ─── Flame graphs ─────────────────────────────────────────────────────────
perf record -F 99 -g -p <pid> -- sleep 30
perf script | stackcollapse-perf.pl | flamegraph.pl > fg.svg

# ─── Cache-to-cache (false sharing) ───────────────────────────────────────
perf c2c record -- ./program
perf c2c report --stdio
perf c2c record -p <pid>                     # attach to running process

# ─── Live top view ────────────────────────────────────────────────────────
perf top                                     # system-wide, live
perf top -p <pid>                            # per-process
perf top -e cache-misses                     # sort by cache misses

# ─── List events ──────────────────────────────────────────────────────────
perf list                                    # all available events
perf list cache                              # filter to cache events
perf list --details                          # show PMU event codes

# ─── Attach to running process ────────────────────────────────────────────
perf stat -p <pid>                           # stat on existing process
perf record -p <pid> -- sleep 30             # sample for 30 seconds

# ─── Script / data processing ─────────────────────────────────────────────
perf script                                  # raw sample dump (for flamegraph.pl)
perf script -F comm,pid,tid,cpu,time,event,ip,sym,dso

# ─── Tracepoints ──────────────────────────────────────────────────────────
perf stat -e sched:sched_switch ./program    # count context switches (tracepoint)
perf trace ./program                         # strace-like syscall tracing via perf

# ─── Kernel profiling (requires root) ─────────────────────────────────────
sudo perf record -g -a ./program             # include kernel frames
sudo perf top --call-graph=graph             # kernel + user live

# ─── Useful one-liners ────────────────────────────────────────────────────
# IPC for a command:
perf stat -e cycles,instructions -- ./program 2>&1 | awk '/insn per cycle/{print $NF}'

# LLC miss rate:
perf stat -e LLC-loads,LLC-load-misses ./prog 2>&1 | \
  awk '/LLC-load-misses/{m=$1} /LLC-loads/{t=$1} END{printf "LLC miss rate: %.1f%%\n", m/t*100}'

# Branch misprediction rate:
perf stat -e branch-instructions,branch-misses ./prog 2>&1 | \
  awk '/branch-misses/{m=$1} /branch-instructions/{t=$1} \
       END{printf "Mispred rate: %.2f%%\n", m/t*100}'

# Memory bandwidth estimate (using perf + arithmetic):
# Memory bandwidth ≈ (LLC-load-misses * 64 bytes) / time
```

---

## 11. Interpreting Results: Decision Framework

```
                    START: Run perf stat with default events
                           ↓
                    IPC < 1.0?
                   /           \
                YES              NO
                 ↓               ↓
         Memory bound?      IPC 1.0–2.5?
         (LLC miss > 5%)   /          \
               /   \      YES          NO (IPC > 2.5)
             YES    NO     ↓            ↓
              ↓     ↓  Backend       Good, try
           Use     Bad  Core bound   SIMD/vectorize
           perf   Spec  (port util)  or declare done
           c2c    >5%?       ↓
           for     ↓    Use perf
           false  Branch  stat with
           share  misp.   port util
                  use     events or
                  perf    VTune
                  annot.
```

---

## 12. References and Further Reading

- Brendan Gregg, *Systems Performance* 2nd edition — Chapter 6 (CPUs)
- Brendan Gregg, perf examples: https://www.brendangregg.com/perf.html
- Flame graph repository: https://github.com/brendangregg/FlameGraph
- Intel PMU event list: https://perfmon-events.intel.com/
- Ahmad Yasin, "A Top-Down Method for Performance Analysis," IEEE ISPASS 2014
- Denis Bakhvalov, *Performance Analysis and Tuning on Modern CPUs* (free PDF)
- pmu-tools (TMA for Linux): https://github.com/andikleen/pmu-tools
- LIKWID documentation: https://github.com/RRZE-HPC/likwid/wiki
- Agner Fog's optimization manuals: https://agner.org/optimize/
- uops.info — instruction latency/throughput database: https://uops.info/
