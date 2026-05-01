# 07 — TPU & AI Accelerators

> A production-grade deep-dive into the hardware that runs modern AI: systolic arrays, Tensor Cores, quantization, sparsity, and the roofline model. Covers Google TPU v1–v4, NVIDIA Tensor Core generations, Apple Neural Engine, Qualcomm Hexagon, and Intel Gaudi.

---

## Table of Contents

1. [Why Dedicated AI Accelerators?](#1-why-dedicated-ai-accelerators)
2. [The Dominant Operation: Matrix Multiply](#2-the-dominant-operation-matrix-multiply)
3. [Systolic Arrays](#3-systolic-arrays)
4. [Dataflow Models](#4-dataflow-models)
5. [Google TPU Architecture: v1 → v4](#5-google-tpu-architecture-v1--v4)
6. [NVIDIA Tensor Cores](#6-nvidia-tensor-cores)
7. [The Roofline Model for AI Accelerators](#7-the-roofline-model-for-ai-accelerators)
8. [Memory Bandwidth: The Real Wall](#8-memory-bandwidth-the-real-wall)
9. [SIMD, SIMT, and Systolic Execution](#9-simd-simt-and-systolic-execution)
10. [Quantization](#10-quantization)
11. [Sparsity Acceleration](#11-sparsity-acceleration)
12. [Other Accelerators](#12-other-accelerators)
13. [Reference Numbers Cheat Sheet](#13-reference-numbers-cheat-sheet)
14. [Exercises](#14-exercises)
15. [Key Takeaways](#15-key-takeaways)

---

## 1. Why Dedicated AI Accelerators?

A general-purpose CPU is built for **low-latency, branch-heavy, scalar serial code**. Its die area is dominated by out-of-order logic, branch predictors, large caches, and prefetch engines — infrastructure that helps a single thread run faster.

Deep neural networks (DNNs) exhibit almost none of those properties:

| Property | CPU preference | DNN workload |
|---|---|---|
| Control flow | Complex, irregular | Mostly regular, predictable |
| Data reuse | Cache-friendly random access | Large weight tensors, streamed once |
| Parallelism | ILP + thread-level | Massive data parallelism (SIMD++) |
| Dominant op | Scalar/vector ALU | Dense matrix multiply (GEMM) |
| Precision | FP64 / FP32 | FP16 / INT8 / FP8 sufficient |

A CPU achieves perhaps **50–100 GFLOP/s** (FP32) per socket. An A100 GPU delivers **312 TFLOP/s** (FP16 TF32), and a TPU v4 chip delivers **275 TFLOP/s** (BF16). The gap is 3–4 orders of magnitude for the same power envelope.

The key insight: **if you know the workload is matrix multiply, you can throw away most of the CPU's complexity and fill the die with multiply-accumulate units**.

---

## 2. The Dominant Operation: Matrix Multiply

The core compute kernel in every transformer, CNN, and RNN is:

```
C = A × B + C      (GEMM: General Matrix Multiply-Accumulate)
```

For matrices of size M×K and K×N:
- **FLOPs**: 2·M·K·N  (one multiply + one add per element pair)
- **Memory reads**: M·K + K·N  (weights + activations)
- **Memory writes**: M·N  (output)

For a transformer with hidden dimension 4096 and sequence length 2048:
- One attention layer GEMM: 2 × 2048 × 4096 × 4096 ≈ **68 GFLOP per layer**
- GPT-3 (96 layers): ~6.5 TFLOP per forward pass

Whoever wins at GEMM wins at AI training and inference.

---

## 3. Systolic Arrays

### Concept

A **systolic array** is a 2D grid of simple Processing Elements (PEs) where data flows through the array in a synchronized, rhythmic pulse — like blood through vessels (hence "systolic").

Each PE performs: `acc += A_in × B_in`, then passes inputs to neighbors.

### Structure

```
         Weights flow DOWN (columns)
         B[0] B[1] B[2] B[3]
          |    |    |    |
A[0] --> PE - PE - PE - PE --> (discard)
          |    |    |    |
A[1] --> PE - PE - PE - PE --> (discard)
          |    |    |    |
A[2] --> PE - PE - PE - PE --> (discard)
          |    |    |    |
A[3] --> PE - PE - PE - PE --> (discard)
          |    |    |    |
         C[0] C[1] C[2] C[3]   (outputs drain DOWN)
         
Activations (A) flow RIGHT across rows.
Weights (B) flow DOWN across columns.
Partial sums accumulate vertically.
```

### Why Systolic Wins

- **No global interconnect**: data moves only to nearest neighbor — O(1) wiring per PE.
- **High compute density**: PE area is just a multiplier + adder + register. No cache, no decode.
- **Data reuse**: each weight is loaded once, reused across all rows; each activation is reused across all columns.
- **Deterministic latency**: no cache misses, no branch mispredictions.

### Google TPU v1 Example

TPU v1's Matrix Multiply Unit (MXU) is a 256×256 systolic array of 8-bit multiply-accumulate units:
- 256 × 256 = **65,536 MACs**
- At 700 MHz: 65,536 × 700M × 2 = **~92 TOPS** (INT8)

---

## 4. Dataflow Models

The biggest architectural decision in an AI accelerator is: **which operand stays stationary**? This determines how data is loaded, reused, and drained.

### 4.1 Weight Stationary (WS)

Weights are pre-loaded into the PE registers and held there for many cycles. Activations stream through.

```
        [Weights pre-loaded into each PE — stay put]

Time 0:   A0 --> [W00] [W01] [W02]
Time 1:   A1 --> [W00] [W01] [W02]    A0 flowing right
Time 2:   A2 --> [W00] [W01] [W02]    A1 flowing right
                  |     |     |
                 C0    C1    C2    (accumulated in PEs)
```

**Best for**: inference where weights are fixed and reused across many input batches (e.g., transformer decoder with single token KV lookups).

**Data reuse**: weight reuse = batch size. Large batches amortize weight load cost.

**TPU v1 uses**: weight stationary.

---

### 4.2 Output Stationary (OS)

Each PE owns one output element and accumulates into it until it's complete. Both A and B stream through.

```
        [Each PE accumulates one C[i][j] — stays put]

      PE(0,0) accumulates C[0][0]:  A[0][0]*B[0][0] + A[0][1]*B[1][0] + ...
      PE(0,1) accumulates C[0][1]:  A[0][0]*B[0][1] + A[0][1]*B[1][1] + ...

      Inputs A and B stream in every cycle.
      Output C stays in the PE's accumulator register.
```

**Best for**: workloads where output matrix is small (e.g., batch=1 inference, small M).

**Advantage**: eliminates partial sum read-back to memory during computation.

---

### 4.3 Input Stationary (IS)

Input activations are held in the PEs. Weights and outputs stream through.

```
        [Activations pre-loaded — stay put]

       A[0] pinned to row 0 PEs.
       Weights flow through, outputs flow out.
```

**Best for**: convolutions where the same input patch is convolved with many filters.

---

### 4.4 Comparison Table

| Dataflow | What stays | Best reuse for | Memory traffic |
|---|---|---|---|
| Weight Stationary | Weights | Large batches | Activations dominate |
| Output Stationary | Partial sums | Small output matrices | Weights + inputs stream |
| Input Stationary | Activations | Many-filter convolutions | Weights dominate |
| Row Stationary (Eyeriss) | One row of filter | Energy efficiency | Minimizes total traffic |

---

## 5. Google TPU Architecture: v1 → v4

### TPU v1 (2016) — Inference only

**Goal**: 10× better inference performance/watt than GPU.

**Key specs**:
- 28nm TSMC process
- 700 MHz clock
- 256×256 systolic array (8-bit integer, INT8)
- 28 MB on-chip SRAM (unified buffer)
- 8 GB LPDDR3, 34 GB/s memory bandwidth
- ~92 TOPS (INT8), ~0.3 TFLOP/s (FP32 equiv)
- 75W TDP

**Architecture**:
```
        Host CPU
           |
     PCIe Gen3 x16
           |
   +-------+--------+
   | TPU v1 Chip    |
   |                |
   | Weight FIFO    |  <-- weights DMA'd from DRAM
   |    |           |
   | Matrix Multiply|  <-- 256x256 systolic array
   |   Unit (MXU)   |
   |    |           |
   | Activation     |  <-- ReLU, sigmoid, etc.
   | Pipeline       |
   |    |           |
   | Unified Buffer |  <-- 28 MB SRAM (acts like scratchpad)
   +-------+--------+
           |
       LPDDR3 DRAM (8 GB)
```

**Innovation**: Eliminated on-chip caches entirely. Software explicitly manages the 28 MB scratchpad. Deterministic execution, no cache miss latency.

**Limitation**: INT8 only, no training, no floating point.

---

### TPU v2 (2017) — Training capable

**Key specs**:
- 16 GB HBM, **600 GB/s** memory bandwidth (18× v1)
- Two MXUs per chip, 128×128 each, BF16 → FP32 accumulate
- 45 TFLOP/s (BF16)
- Inter-chip interconnect: **2D torus** at 600 GB/s aggregate
- 4 chips per board = 180 TFLOP/s; **TPU Pod**: 256 chips = 11.5 PFLOP/s

**Key innovation: BF16 (Brain Float 16)**:
```
FP32:   1 sign | 8 exponent | 23 mantissa  = 32 bits
BF16:   1 sign | 8 exponent |  7 mantissa  = 16 bits
FP16:   1 sign | 5 exponent | 10 mantissa  = 16 bits

BF16 has the same dynamic range as FP32 (same exponent width).
Truncating mantissa loses precision but not overflow range.
Critical for training stability.
```

**High-bandwidth 2D torus interconnect**:
```
[Chip]--[Chip]--[Chip]--[Chip]
  |       |       |       |
[Chip]--[Chip]--[Chip]--[Chip]
  |       |       |       |
[Chip]--[Chip]--[Chip]--[Chip]
  |       |       |       |
[Chip]--[Chip]--[Chip]--[Chip]

Each chip connects to 4 neighbors (left, right, up, down).
Edges wrap around (torus topology).
All-reduce across N chips: O(N) bandwidth with O(log N) latency.
```

---

### TPU v3 (2018)

**Specs**:
- Liquid cooling (higher TDP allowed)
- 420 TFLOP/s per chip (BF16) — ~9× v2
- 32 GB HBM2, **900 GB/s** bandwidth
- 1024-chip pod = 100+ PFLOP/s

**Innovation**: Water cooling freed TDP budget for higher clock and more MXUs. Same ISA as v2 — software portability preserved.

---

### TPU v4 (2021, commercially available 2023)

**Specs**:
- 275 TFLOP/s (BF16), INT8 support added back
- 32 GB HBM2, **1200 GB/s** bandwidth
- **3D torus interconnect** (4096-chip pod = 1.1 EFLOP/s)
- Optical interconnects within pod
- Sparse compute support

**Key innovations**:
- **3D torus** allows lower diameter (max hops) for large-scale all-reduce
- **SparseCore**: dedicated hardware for embedding lookups (recommendation models)
- **Megacore**: two physical chips operate as one logical chip for software

---

### TPU Progression Summary

| Version | Year | Peak FLOP/s | HBM BW | MXU | Notable |
|---|---|---|---|---|---|
| v1 | 2016 | 92 TOPS (INT8) | 34 GB/s | 256×256 INT8 | Inference-only |
| v2 | 2017 | 45 TF (BF16) | 600 GB/s | 2× 128×128 BF16 | Training, HBM, 2D torus |
| v3 | 2018 | 420 TF (BF16) | 900 GB/s | 2× 128×128 BF16 | Liquid cooling |
| v4 | 2021 | 275 TF (BF16) | 1200 GB/s | — | 3D torus, SparseCore |

---

## 6. NVIDIA Tensor Cores

### Concept

A **Tensor Core** is a hardware unit that performs a **4×4 matrix multiply-accumulate** (WMMA) in a single clock cycle:

```
D = A × B + C

A: 4×4 matrix (FP16 or BF16)
B: 4×4 matrix (FP16 or BF16)
C: 4×4 matrix (FP32 accumulator)
D: 4×4 matrix (FP32 result)

Each Tensor Core: 4×4×4 = 64 MACs per cycle
```

A warp (32 threads) collectively operates on a **16×16 tile** using 8 Tensor Cores in parallel.

---

### Tensor Core Generations

#### V100 (Volta, 2017) — First Tensor Core

- **Precision**: FP16 × FP16 + FP32
- **Per SM**: 8 Tensor Cores
- **Per chip**: 80 SMs × 8 TC = 640 Tensor Cores
- **Throughput**: 125 TFLOP/s (FP16), 15.7 TFLOP/s (FP32)
- **Ratio**: 8× FP16 vs FP32
- **HBM2**: 900 GB/s

```
V100 Tensor Core Data Path:
FP16 Input A (4×4) ──┐
                      ├──> 4×4 Matmul ──> FP32 Accumulator (4×4) ──> FP32 Output
FP16 Input B (4×4) ──┘         ↑
                                |
                        FP32 Accumulator in (4×4)
```

---

#### A100 (Ampere, 2020) — Structural Sparsity + TF32

- **New format: TF32** (19-bit): 1 sign + 8 exp + 10 mantissa. Same range as FP32, same precision as FP16.
- **FP64 Tensor Cores**: first time — 19.5 TFLOP/s FP64 (science/HPC)
- **BF16 Tensor Cores**: 312 TFLOP/s (dense), **624 TFLOP/s with 2:4 sparsity**
- **INT8**: 624 TOPS, INT4: 1248 TOPS
- **HBM2e**: 2 TB/s (80 GB version)

```
A100 Tensor Core Precisions:
┌──────────┬──────────────┬────────────────┬──────────────────────┐
│ Format   │ Dense TFLOPS │ Sparse TFLOPS  │ Notes                │
├──────────┼──────────────┼────────────────┼──────────────────────┤
│ FP64     │ 19.5         │ N/A            │ Science HPC          │
│ TF32     │ 156          │ 312            │ Training default      │
│ BF16     │ 312          │ 624            │ Training (Ampere+)    │
│ FP16     │ 312          │ 624            │ Training/inference    │
│ INT8     │ 624 TOPS     │ 1248 TOPS      │ Inference            │
│ INT4     │ 1248 TOPS    │ 2496 TOPS      │ Aggressive quantize  │
└──────────┴──────────────┴────────────────┴──────────────────────┘
```

---

#### H100 (Hopper, 2022) — Transformer Engine + FP8

- **FP8 Tensor Cores**: E4M3 and E5M2 formats, **3958 TFLOP/s** (FP8 sparse)
- **Transformer Engine**: hardware + software unit that dynamically selects FP8 vs BF16 per layer to maintain accuracy while maximizing throughput
- **NVLink 4.0**: 900 GB/s chip-to-chip bandwidth (8 GPUs via NVSwitch = 7.2 TB/s bisection)
- **HBM3**: 3.35 TB/s (80 GB, SXM5)
- **Confidential Computing**: hardware-level TEE for ML workloads

```
H100 Transformer Engine:
                     ┌─────────────────────────┐
                     │   Transformer Engine     │
Input (BF16/FP32) -->│                         │
                     │  Per-tensor scaling:     │
                     │  - Analyze distribution  │
                     │  - Choose E4M3 or E5M2   │
                     │  - Apply scaling factor  │
                     │         │               │
                     │         ▼               │
                     │   FP8 Tensor Cores      │
                     │   (3958 TFLOPS sparse)  │
                     │         │               │
                     │         ▼               │
                     │  FP32 accumulate +      │
                     │  rescale back to BF16   │
Output (BF16) <──────┤                         │
                     └─────────────────────────┘
```

**FP8 formats**:
```
E4M3: 1 sign | 4 exponent | 3 mantissa  -- higher precision, smaller range
E5M2: 1 sign | 5 exponent | 2 mantissa  -- larger range, less precision

E4M3 used for forward pass (activations, weights).
E5M2 used for backward pass (gradients — need larger dynamic range).
```

---

#### H200 (Hopper refresh, 2024)

- Same Hopper GPU die as H100
- **HBM3e**: 4.8 TB/s (141 GB capacity)
- Memory bandwidth up 76% over H100 — removes memory bottleneck for LLM inference

---

### Tensor Core vs Regular CUDA Core

| | CUDA Core | Tensor Core |
|---|---|---|
| Operation | Scalar FMA | 4×4×4 matrix MAC |
| MACs/cycle | 1 | 64 |
| Precision | FP32 / FP64 | FP16/BF16/FP8 → FP32 |
| Use case | General compute | Linear algebra (AI) |
| Activation in A100 | 6912 | 432 |

---

## 7. The Roofline Model for AI Accelerators

### Model Definition

The **Roofline Model** identifies whether a kernel is **compute-bound** or **memory-bandwidth-bound**:

```
Attainable Performance = min(Peak FLOP/s, Bandwidth × Arithmetic Intensity)

Arithmetic Intensity (AI) = FLOPs / Bytes accessed
```

### Visual Roofline

```
Performance
(FLOP/s)
    │
    │                        ┌─────────────────── Compute Roof
    │                   ____/
    │              ____/      (compute-bound region)
    │         ____/
    │    ____/  ← Memory bandwidth slope (BW × AI)
    │___/
    │
    └─────────────────────────────────────→
                     Arithmetic Intensity (FLOP/Byte)
         ↑                    ↑
    memory-bound          compute-bound
    (left of ridge)       (right of ridge)

    Ridge point = Peak FLOP/s / Memory BW
```

### A100 Roofline Numbers

```
A100 (BF16 dense):
  Peak compute:  312 TFLOP/s
  Memory BW:     2,000 GB/s (2 TB/s)

  Ridge point = 312e12 / 2000e9 = 156 FLOP/Byte

Interpretation:
  - A kernel with AI < 156 is MEMORY-BANDWIDTH BOUND
  - A kernel with AI > 156 is COMPUTE BOUND
```

### Arithmetic Intensity of Common AI Ops

| Operation | FLOPs | Bytes | AI | Bound on A100 |
|---|---|---|---|---|
| GEMM (large batch) | 2MNK | 2(MK+KN+MN) | ≈ M/2 for M>>1 | Compute (M>312) |
| GEMM (batch=1, K=4096, N=4096) | 32M | 32M | ~1 | **Memory** |
| LayerNorm (seq=2048, H=4096) | 12M | 32M | ~0.4 | **Memory** |
| Softmax (seq=2048, heads=32) | 6M | 16M | ~0.4 | **Memory** |
| Attention GEMM (QK^T) | 2·S²·H | varies | moderate | Depends on S |
| Conv2D (large spatial) | 2·C_in·K²·C_out·HW | moderate | High | Often Compute |

**Key insight**: Transformer attention at inference with batch=1 is almost always memory-bandwidth bound. This is why H200's higher HBM bandwidth directly translates to faster inference.

### Operational Intensity of Weight-Only Quantization

Reducing weight size from FP16 (2 bytes) to INT4 (0.5 bytes) reduces memory traffic by 4× and shifts the ridge point leftward, making formerly memory-bound operations compute-bound.

---

## 8. Memory Bandwidth: The Real Wall

### HBM Architecture

**High Bandwidth Memory (HBM)** stacks multiple DRAM dies vertically with a 1024-bit (or wider) interface through **Through-Silicon Vias (TSVs)**:

```
     GPU Die
     ┌──────────────┐
     │   Logic Die  │  ← GPU compute
     └──────┬───────┘
            │ TSVs (thousands of vertical connections)
     ┌──────┴───────┐
     │   HBM Die 8  │  ← DRAM layer 8
     │   HBM Die 7  │
     │   HBM Die 6  │
     │   HBM Die 5  │
     │   HBM Die 4  │
     │   HBM Die 3  │
     │   HBM Die 2  │
     │   HBM Die 1  │  ← DRAM layer 1
     └──────────────┘

     Stacked on silicon interposer (CoWoS or similar)
     alongside GPU die
```

### HBM Generations

| Generation | Interface Width | Per-Stack BW | Capacity/Stack | Used in |
|---|---|---|---|---|
| HBM | 1024-bit | 128 GB/s | 4 GB | Early AMD Fury X |
| HBM2 | 1024-bit | 256 GB/s | 8 GB | V100 (900 GB/s, 4 stacks) |
| HBM2e | 1024-bit | 460 GB/s | 16 GB | A100 (2 TB/s, ~5 stacks) |
| HBM3 | 1024-bit | 665 GB/s | 24 GB | H100 (3.35 TB/s, 5 stacks) |
| HBM3e | 1024-bit | 1.2 TB/s | 36 GB | H200 (4.8 TB/s, 6 stacks) |

### Bandwidth vs. Latency

HBM solves **bandwidth** (128-bit → 1024-bit bus = 8× width), not latency. DRAM latency stays ~100ns regardless.

For AI workloads this is fine: streaming access patterns with large tensors are bandwidth-limited, not latency-limited. Contrast with CPU workloads (random pointer chasing) which are latency-limited.

### The KV Cache Problem in LLM Inference

During autoregressive decoding, each new token requires loading the entire KV cache from memory:

```
KV cache size = 2 × num_layers × num_heads × head_dim × seq_len × bytes_per_element
              = 2 × 96 × 96 × 128 × 8192 × 2 bytes (GPT-4-ish, FP16)
              ≈ 38 GB for one sequence
```

At batch=1, arithmetic intensity ≈ 1 FLOP/Byte → completely memory-bandwidth-bound.

**Solutions**: KV cache quantization (INT8/INT4), GQA (Grouped Query Attention, reduces KV heads), paged attention (vLLM), speculative decoding.

---

## 9. SIMD, SIMT, and Systolic Execution

### CPU SIMD (AVX-512)

```
CPU Core — AVX-512 Register File:
┌─────────────────────────────────────────────────────────────┐
│  ZMM Register (512 bits)                                    │
│  [F32][F32][F32][F32][F32][F32][F32][F32][F32][F32][F32]   │
│  [F32][F32][F32][F32][F32]  ← 16 × FP32 = 512 bits         │
└─────────────────────────────────────────────────────────────┘

VFMADD231PS zmm0, zmm1, zmm2    ; 16 FP32 FMAs in one instruction
                                 ; = 32 FLOPs per instruction
```

- Skylake: 2 AVX-512 FMA units per core = **64 FP32 FLOP/cycle**
- 8-core at 3 GHz = 8 × 64 × 3G = **1.5 TFLOP/s** (theoretical, rarely achieved)
- Requires contiguous, aligned data. Branch divergence kills efficiency.
- Intel AMX (Advanced Matrix Extensions, Sapphire Rapids): 2D tile multiply (16×16 per tile) — bridging SIMD toward systolic.

### GPU SIMT (Single Instruction Multiple Threads)

```
GPU Warp — 32 threads execute the same instruction simultaneously:

Thread 0:  MAD R0, R1, R2      ─┐
Thread 1:  MAD R0, R1, R2       │
Thread 2:  MAD R0, R1, R2       │  32 threads, 1 instruction issue
...                              │  = 32 FP32 FMAs per cycle per warp
Thread 31: MAD R0, R1, R2      ─┘

A100: 108 SMs × 4 warp schedulers × 32 threads × 2 FMAs/cycle
     = 108 × 4 × 32 × 2 = 27,648 FP32 FLOPs/cycle
     @ 1410 MHz = ~39 TFLOP/s (FP32 CUDA cores)
     + Tensor Cores for 312 TFLOP/s (BF16)
```

**Branch divergence**: if threads in a warp take different branches, they serialize — half or more ALUs idle. AI kernels minimize this with regular data-parallel patterns.

### Systolic Array

```
Systolic (TPU):
Each clock cycle, every PE simultaneously:
  1. Receives data from neighbor
  2. Multiplies + accumulates
  3. Passes data to next neighbor

256×256 TPU MXU:
  65,536 PEs × 1 MAC/cycle × 700 MHz = 45.9 TOPS (INT8)
  
No instruction dispatch overhead.
No register file reads (data flows from neighbor).
No cache (scratchpad only — software-managed).
```

### Comparison

| Paradigm | Unit | Instruction granularity | Flexibility | Peak utilization |
|---|---|---|---|---|
| SIMD (AVX-512) | CPU core | 16–32 ops/instr | High | Moderate (~60%) |
| SIMT (GPU warp) | SM/CU | 32 ops/instr | High | ~80% peak |
| Systolic array | Entire MXU | Whole matrix | Low (GEMM only) | Near 100% |

---

## 10. Quantization

### Why Quantization Works

Neural network weights and activations are **not uniformly distributed** across FP32's dynamic range. In practice they cluster in a narrow band, and representing them with 8-bit or 4-bit integers loses little accuracy.

```
Weight distribution of a typical transformer layer:
                     ████████
                   ██████████████
                ███████████████████
              ██████████████████████
  ─────────────────────────┬──────────── value axis
                           0
         └──────── ~3σ ──────────┘
         
INT8 covers this range in 256 steps.
FP32 would cover -3.4×10³⁸ to +3.4×10³⁸ — complete overkill.
```

### INT8 Quantization

**Affine (asymmetric) quantization**:
```
x_quant = round(x / scale + zero_point)
x_dequant = (x_quant - zero_point) × scale

scale = (x_max - x_min) / 255
zero_point = round(-x_min / scale)
```

**Symmetric quantization** (simpler, preferred for weights):
```
x_quant = round(x / scale)    ; zero_point = 0
scale = max(|x|) / 127
```

### INT8 vs FP16 vs FP32

| Format | Bits | Dynamic range | Precision | Speedup vs FP32 (A100) |
|---|---|---|---|---|
| FP32 | 32 | 3.4×10³⁸ | 7 decimal digits | 1× |
| FP16 | 16 | 65,504 | 3.3 digits | 2× (CUDA), 8× (TC) |
| BF16 | 16 | 3.4×10³⁸ | 2.3 digits | 8× (Tensor Core) |
| INT8 | 8 | 256 steps | ~2.4 digits | 16× (Tensor Core) |
| INT4 | 4 | 16 steps | ~1.2 digits | 32× (Tensor Core) |
| FP8 E4M3 | 8 | 448 | ~2 digits | 16× (H100 TC) |

### Calibration

Before deployment, a calibration dataset is run through the model to determine optimal scale factors:

1. **Post-Training Quantization (PTQ)**: Calibrate on ~512 representative samples. Fast, no retraining.
2. **Quantization-Aware Training (QAT)**: Simulate quantization during training with **fake quantization** nodes (forward pass uses quantized values, backward pass uses straight-through estimator for gradients). Best accuracy.
3. **GPTQ** (for LLMs): Layer-wise quantization using second-order Hessian information. Achieves INT4 with <1% perplexity loss.

### Accuracy Trade-offs

```
Model: LLaMA-2-7B (perplexity on WikiText-2, lower=better)
FP16:   5.47  (baseline)
INT8:   5.49  (+0.04%)   -- negligible loss
INT4 (GPTQ): 5.68  (+3.8%)  -- acceptable for most use cases
INT4 (naive): 6.2+ (+13%)   -- unacceptable without calibration
INT3:   7.1+  (+30%)    -- significant degradation
```

### FP8 (H100 Transformer Engine)

FP8 offers better numerical properties than INT8 for training:
- INT8: uniform spacing between all values (linear)
- FP8 E4M3: logarithmic spacing, better for activation distributions with long tails
- Used per-tensor with a scaling factor, revised each forward pass

---

## 11. Sparsity Acceleration

### Unstructured Sparsity (Problem)

Pruning a network to 50% zeros (zeroing small weights) provides no hardware speedup unless the hardware can exploit the zeros. Unstructured sparsity requires:
- Sparse data formats (CSR, CSC) with index overhead
- Irregular memory accesses — kills cache efficiency
- Conditional execution — kills pipeline utilization

### 2:4 Structured Sparsity (A100/H100)

NVIDIA defined **2:4 sparsity**: in every contiguous group of 4 values, exactly 2 must be zero.

```
Dense weight vector:  [0.3, 0.1, 0.0, 0.7, 0.0, 0.5, 0.2, 0.0]
                               ↓ prune to 2:4
Sparse: values        [0.3,       0.7,      0.5, 0.2      ]
        indices        [ 0,        3,        5,   6        ]

Compression: store 2 values + 2-bit indices per group of 4
  → 50% reduction in weight memory
  → 2× throughput on Sparse Tensor Core
```

**Hardware support**:
```
Dense Tensor Core: A (16×16) × B (16×16) → C (16×16)
                   Loads full 16×16 = 256 values from A

Sparse Tensor Core: A_sparse (16×8 values + 16×8 2-bit indices)
                  × B (16×16)
                  → C (16×16)
                  Loads 128 values from A + compressed indices
                  → 2× throughput if weights achieve 2:4 sparsity
```

**Achieving 2:4 sparsity**:
1. Fine-tune dense model to convergence
2. Apply magnitude pruning with 2:4 constraint (keep top-2 of each group of 4)
3. Fine-tune sparse model for 1–2 epochs to recover accuracy
4. Deploy with sparse tensor cores

**Results**: <1% accuracy loss for most CV models; larger impact on NLP without careful QAT.

---

## 12. Other Accelerators

### Apple Neural Engine (ANE)

Found in A-series (A11+) and M-series chips, the ANE is optimized for on-device inference.

- **A17 Pro ANE**: 35 TOPS (INT8)
- **M2 ANE**: 15.8 TOPS
- **M3 ANE**: 18 TOPS
- Architecture: proprietary, likely matrix multiply array + SIMD, 16-bit ops
- **Integration**: shares memory with CPU/GPU via unified memory (no copy for inter-op tensors)
- **Scheduling**: Core ML framework transparently delegates layers to ANE, GPU, or CPU
- **Power**: ~1W for continuous inference (vs. 5–10W for GPU path)

### Qualcomm Hexagon DSP / HTP

Qualcomm's AI stack in Snapdragon chips:

```
Snapdragon 8 Gen 3 AI subsystem:
┌────────────────────────────────┐
│ Hexagon NPU (HTP - Tensor)     │  ← Matrix ops, INT4/INT8/FP16
│   Tensor Accelerator (HTA)     │
│   Vector eXtensions (HVX)      │  ← SIMD, 2048-bit vectors
│   Scalar (HMX)                 │  ← Control flow
├────────────────────────────────┤
│ Adreno GPU                     │  ← FP32 GPU fallback
├────────────────────────────────┤
│ Kryo CPU (ARM Cortex-X4 based) │  ← General compute
└────────────────────────────────┘
Total: 45 TOPS (Snapdragon 8 Gen 3)
```

**HVX (Hexagon Vector eXtensions)**: 2048-bit SIMD lanes, 64 × INT32 operations per cycle.

**Key advantage**: Qualcomm AI Engine SDK + QNN (Qualcomm Neural Network) abstracts across HTP/GPU/CPU with automatic layer placement.

### Intel Gaudi / Gaudi 2 / Gaudi 3

Intel's AI training accelerator (from Habana Labs acquisition):

- **Gaudi 2** (2022): 24 Tensor Processor Cores (TPC), 96 GB HBM2e, 2.45 TB/s BW, **432 TFLOP/s (BF16)**
- **Gaudi 3** (2024): 64 MMEs + 8 TPCs, 128 GB HBM2e, 3.7 TB/s, **1835 TFLOP/s (BF16)**
- **Networking**: on-chip 24× 200Gbps Ethernet ports (Gaudi 3) — no InfiniBand needed
- **Software**: SynapseAI (Gaudi SDK), PyTorch integration via `habana_frameworks`
- **Value prop**: lower cost than H100 with competitive training throughput for LLMs

```
Gaudi 3 Architecture:
┌─────────────────────────────────┐
│  64 Matrix Multiplication Engines│  ← Core tensor compute
│   (MMEs) for GEMM              │
├─────────────────────────────────┤
│  8 Tensor Processor Cores (TPC) │  ← Element-wise, activations
├─────────────────────────────────┤
│  DCCL (Distributed Collective   │  ← Allreduce / collective ops
│   Communication Library)        │
├─────────────────────────────────┤
│  24 × 200G Ethernet ports       │  ← Scale-out networking
├─────────────────────────────────┤
│  128 GB HBM2e, 3.7 TB/s         │
└─────────────────────────────────┘
```

### AMD MI300X (2024)

- **Compute**: 1307 TFLOP/s (FP16), 2614 TOPS (INT8)
- **Memory**: **192 GB HBM3**, 5.3 TB/s — largest GPU memory on market as of 2024
- **Architecture**: 3D chiplet stack (9 GPU dies + 4 HBM stacks on base die)
- **ROCm**: AMD's CUDA alternative (HIP programming model)
- **Strong for**: LLM inference with very large models (fits 70B in FP16 on single card)

---

## 13. Reference Numbers Cheat Sheet

### Compute (TFLOP/s)

| Accelerator | FP32 | FP16/BF16 | INT8 | INT4/FP8 |
|---|---|---|---|---|
| Intel Xeon Gold 6338 (32c) | 2.2 | 2.2 | 4.4 (VNNI) | — |
| NVIDIA A100 SXM | 19.5 | 312 | 624 | 1248 |
| NVIDIA H100 SXM | 67 | 989 | 1979 | 3958 (FP8) |
| NVIDIA H200 SXM | 67 | 989 | 1979 | 3958 (FP8) |
| AMD MI300X | 163 | 1307 | 2614 | — |
| Google TPU v4 | — | 275 | 275 | — |
| Apple M3 Max (GPU) | 14.2 | 14.2 | — | — |
| Apple M3 ANE | — | — | 18 TOPS | — |

### Memory Bandwidth

| Device | Technology | Bandwidth | Capacity |
|---|---|---|---|
| CPU DDR5-5600 (8ch) | DDR5 | ~358 GB/s | up to 4 TB |
| A100 SXM | HBM2e | 2,000 GB/s | 80 GB |
| H100 SXM | HBM3 | 3,350 GB/s | 80 GB |
| H200 SXM | HBM3e | 4,800 GB/s | 141 GB |
| AMD MI300X | HBM3 | 5,300 GB/s | 192 GB |
| Apple M3 Max | LPDDR5 | 400 GB/s | 128 GB |

### NVLink / Interconnect Bandwidth

| Interconnect | Bandwidth (bidirectional) |
|---|---|
| PCIe 4.0 x16 | 64 GB/s |
| PCIe 5.0 x16 | 128 GB/s |
| NVLink 3 (A100, per GPU pair) | 600 GB/s |
| NVLink 4 (H100, per GPU pair) | 900 GB/s |
| NVSwitch 3 (H100 8-GPU) | 7.2 TB/s all-to-all |
| TPU v4 ICI (chip-to-chip) | 1.2 TB/s per chip |

---

## 14. Exercises

### Easy

1. A 256×256 systolic array runs at 700 MHz performing INT8 MACs. Calculate the peak TOPS (INT8). Show your work.

2. A transformer layer GEMM has M=2048, N=4096, K=4096. Compute (a) the total FLOPs, (b) the bytes read assuming FP16 weights and activations, and (c) the arithmetic intensity.

3. Convert the weight value `0.375` to INT8 using symmetric quantization with `scale = 0.003`. What is the quantized value and the reconstruction error?

4. Why does BF16 retain training stability better than FP16, even though both use 16 bits?

5. An A100 has a compute roof of 312 TFLOP/s (BF16) and a memory bandwidth of 2 TB/s. At what arithmetic intensity is a workload at the ridge point?

### Medium

6. Compare the arithmetic intensity of:
   (a) GEMM with M=1 (single-token decode), K=4096, N=16384 (weight matrix, FP16)
   (b) GEMM with M=64 (batch=64 prefill), K=4096, N=16384
   For which is an A100 memory-bound vs. compute-bound? Show calculations.

7. You are deploying a 70B parameter LLaMA model in FP16 on H100 GPUs (80 GB HBM3). How many H100s are required? How does INT4 quantization (4-bit weights) change this? Assume activations remain FP16.

8. A TPU v2 pod has 256 chips connected in a 2D torus. An all-reduce over 1 GB of gradients (ring-allreduce) requires transferring 2×(N-1)/N ≈ 2 GB of data per chip. Given 600 GB/s per-chip interconnect bandwidth, estimate the all-reduce time. Compare to a V100 DGX-1 (8 GPUs, NVLink 2.0 at 300 GB/s total).

9. Explain the 2:4 sparsity scheme. Why does NVIDIA require structured sparsity rather than arbitrary unstructured sparsity? What hardware changes in the Sparse Tensor Core enable 2× throughput?

10. A model achieves 78.2% top-1 accuracy in FP32. After INT8 PTQ calibration, accuracy drops to 77.9%. After INT4 GPTQ, it drops to 77.5%. Is INT4 deployment acceptable? What factors would you consider? How would QAT affect these numbers?

### Hard

11. **Roofline analysis**: You have a custom attention kernel with the following profile on A100 (80 GB, SXM):
    - FLOPs: 42 TFLOP
    - Data read: 280 GB
    - Measured throughput: 180 TFLOP/s
    
    (a) Calculate the actual arithmetic intensity.
    (b) Predict the bound (compute vs. memory).
    (c) The kernel runs at 180 TFLOP/s. What is the actual memory bandwidth being achieved?
    (d) What optimizations would you apply to improve performance?

12. **Systolic array timing**: Trace a 4×4 systolic array (weight stationary) executing C = A×B where:
    ```
    A = [[1,2],[3,4]]  B = [[5,6],[7,8]]
    ```
    Draw the state of each PE for cycles 0–4. Verify the result matches hand-computed C.

13. **TPU vs GPU trade-offs**: A company is choosing between 32× A100s (PCIe, in a single server) and a TPU v4 pod (256 chips) for training a 10B parameter transformer. Write a structured comparison covering: total compute, memory capacity, interconnect bandwidth, framework support, software maturity, total cost of ownership considerations, and what workload characteristics favor each.

---

## 15. Key Takeaways

1. **Systolic arrays win at GEMM** because every PE is busy every cycle, data flows only to neighbors (no broadcast/interconnect overhead), and no cache misses are possible in a scratchpad-only design.

2. **Weight stationary dataflow** is dominant for inference because weights are fixed and reused across many activation batches — amortizing DRAM loads.

3. **Memory bandwidth is the primary bottleneck** for LLM inference at batch=1. The arithmetic intensity is ~1 FLOP/Byte, far below the ridge point of modern accelerators. HBM3e (H200) and HBM3 (MI300X) directly address this.

4. **The Roofline model** tells you whether to optimize compute efficiency or memory access patterns. Most inference kernels are memory-bound; most training kernels are compute-bound (with sufficient batch size).

5. **Quantization works** because neural network weight distributions are narrow and roughly Gaussian. INT8 covers typical distributions with <1% accuracy loss; INT4 requires careful calibration (GPTQ) to stay within ~2%.

6. **2:4 sparsity** is the only sparsity format with native hardware acceleration (A100+). It requires that exactly 2 of every 4 contiguous values are zero — enabling 2× Tensor Core throughput with minimal accuracy loss.

7. **BF16 beat FP16 for training** because it preserves the FP32 exponent range, preventing gradient overflow/underflow during backprop — the primary training instability source.

8. **FP8 (H100 Transformer Engine)** achieves ~2× speedup over FP16 by using dynamically scaled FP8 tensors per layer. E4M3 for forward pass, E5M2 for gradients.

9. **TPU generations**: v1 proved inference ASIC viability, v2 introduced HBM+BF16+torus for training, v3 scaled with liquid cooling, v4 added 3D torus and sparsity for exascale pods.

10. **On-device inference** (ANE, Hexagon) prioritizes power efficiency (TOPS/Watt) over raw throughput. At 1–2W for continuous inference, these exceed cloud accelerators in energy efficiency by orders of magnitude.

---

*Part of the CS-Hardware Learning Repository — Module 07*  
*Previous: [06 — GPU Architecture](../06-gpu-architecture/README.md) | Next: [08 — System Architecture](../08-system-architecture/README.md)*
