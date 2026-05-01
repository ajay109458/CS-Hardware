# Case Study: NVIDIA H100 — The AI Accelerator Architecture

**Category:** GPU Microarchitecture · AI/HPC · Memory Hierarchy  
**Hardware:** NVIDIA H100 SXM5 / PCIe, Hopper Architecture (GH100 die)  
**Relevance:** Tensor Cores, HBM3, NVLink, MIG, Transformer Engine

---

## 1. H100 at a Glance

| Specification | H100 SXM5 | A100 SXM4 | Improvement |
|---------------|-----------|-----------|-------------|
| Process | TSMC 4N (4nm-class) | TSMC 7N | Smaller |
| Transistors | 80 billion | 54 billion | 1.48× |
| Die size | 814 mm² | 826 mm² | Similar |
| FP32 CUDA cores | 16,896 | 6,912 | 2.44× |
| FP16 Tensor (sparse) | **3,958 TFLOPS** | 624 TFLOPS | 6.3× |
| FP8 Tensor (sparse) | **7,916 TFLOPS** | N/A | New |
| HBM3 bandwidth | **3.35 TB/s** | 2.0 TB/s | 1.68× |
| HBM3 capacity | 80 GB | 80 GB | Same |
| L2 cache | 50 MB | 40 MB | 1.25× |
| NVLink 4.0 | 900 GB/s | 600 GB/s | 1.5× |
| TDP | 700W | 400W | 1.75× more power |

---

## 2. GH100 Die: Physical Architecture

```
GH100 Die (simplified):

┌─────────────────────────────────────────────────────────────────────┐
│                           GH100 Die                                │
│                                                                    │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐  │
│  │ GPC 0│ │ GPC 1│ │ GPC 2│ │ GPC 3│ │ GPC 4│ │ GPC 5│ │ GPC 6│  │
│  │  SM  │ │  SM  │ │  SM  │ │  SM  │ │  SM  │ │  SM  │ │  SM  │  │
│  │  SM  │ │  SM  │ │  SM  │ │  SM  │ │  SM  │ │  SM  │ │  SM  │  │
│  │  SM  │ │  SM  │ │  SM  │ │  SM  │ │  SM  │ │  SM  │ │  SM  │  │
│  │  SM  │ │  SM  │ │  SM  │ │  SM  │ │  SM  │ │  SM  │ │  SM  │  │
│  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘  │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                   L2 Cache (50 MB)                          │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  [HBM3]  [HBM3]  [HBM3]  [HBM3]  [HBM3]  [HBM3]                 │
│   Stack   Stack   Stack   Stack   Stack   Stack                    │
│                     (6 stacks × 16-Hi)                            │
│                                                                    │
│  [NVLink] [PCIe Gen5 x16] [NVSwitch ports]                        │
└─────────────────────────────────────────────────────────────────────┘

Total: 132 SMs (H100 SXM5) arranged in 7 GPCs
HBM3: 6 stacks × 16 DRAM die each, 5120-bit bus
```

---

## 3. H100 Streaming Multiprocessor (SM)

Each SM in H100 is significantly more capable than A100:

```
H100 SM Architecture:
┌────────────────────────────────────────────────────────────────┐
│                         H100 SM                                │
│                                                                │
│  ┌──────────────────────┐  ┌──────────────────────────────┐   │
│  │     WARP SCHEDULER   │  │       WARP SCHEDULER         │   │
│  │    (dispatch 2 warps)│  │      (dispatch 2 warps)      │   │
│  └──────────────────────┘  └──────────────────────────────┘   │
│                                                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │              REGISTER FILE (65,536 × 32-bit)           │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                │
│  ┌──────────────────┐  ┌──────────────────┐                  │
│  │  INT32/FP32 ALUs │  │  INT32/FP32 ALUs │   (2 partitions) │
│  │  (64 FP32 cores) │  │  (64 FP32 cores) │   128 FP32 total│
│  └──────────────────┘  └──────────────────┘                  │
│                                                                │
│  ┌────────────────────────────────────────────────────────┐   │
│  │              4× TENSOR CORE UNITS (4th gen)            │   │
│  │  Each: 1 FP16×FP16+FP32 wgmma per clock               │   │
│  │  New: FP8 support, asynchronous execution              │   │
│  └────────────────────────────────────────────────────────┘   │
│                                                                │
│  ┌────────────────────┐  ┌────────────────────────────────┐   │
│  │  LD/ST Units (4)   │  │   SFU (Special Function, 16)  │   │
│  └────────────────────┘  └────────────────────────────────┘   │
│                                                                │
│  ┌────────────────────────────────────────────────────────┐   │
│  │         L1 Cache / Shared Memory (256 KB)              │   │
│  │   Configurable: 0/8/16/32/64/100/132 KB shared mem    │   │
│  └────────────────────────────────────────────────────────┘   │
│                                                                │
│  ┌────────────────────────────────────────────────────────┐   │
│  │              DISTRIBUTED SHARED MEMORY                  │   │
│  │     New in Hopper: async SMEM operations               │   │
│  └────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────┘

Per SM throughput:
  FP32: 128 TFLOPS (at 1.98 GHz boost)
  FP16 Tensor: ~30 TFLOPS
  FP8 Tensor:  ~60 TFLOPS
```

---

## 4. 4th Generation Tensor Cores & FP8

### Tensor Core Evolution

| Generation | GPU | Precision | Shape | FLOPS/cycle/SM |
|-----------|-----|-----------|-------|----------------|
| 1st gen | V100 | FP16 acc FP32 | 4×4×4 | 128 |
| 2nd gen | A100 | FP16/BF16/TF32/INT8 | 8×4×8 | 256 |
| 3rd gen | A100 | FP64 | 4×4×4 | 64 (FP64) |
| 4th gen | H100 | **FP8**, BF16, FP16, TF32 | 16×8×16 | **512** |

### FP8: The Transformer Engine

The key H100 innovation for LLM training is FP8 (8-bit floating point):

```
FP32:  1 sign + 8 exponent + 23 mantissa = 32 bits
FP16:  1 sign + 5 exponent + 10 mantissa = 16 bits
BF16:  1 sign + 8 exponent + 7 mantissa  = 16 bits
FP8-E4M3: 1 sign + 4 exponent + 3 mantissa = 8 bits (for weights/activations)
FP8-E5M2: 1 sign + 5 exponent + 2 mantissa = 8 bits (for gradients)
```

**Why FP8 works for transformers:**
- Neural network weights are inherently low-precision-tolerant
- Each FP8 = 2× compression vs FP16 → 2× more parameters fit in memory
- 2× more parameters/DRAM load → 2× effective bandwidth for weight-bound inference
- H100 Transformer Engine automatically: measures per-tensor scale factors, rescales to FP8 range, performs FP8 GEMM, rescales output back to FP16

**Transformer Engine pseudo-workflow:**
```python
# Automatic FP8 management (via Nvidia TransformerEngine library)
with te.fp8_autocast(enabled=True, fp8_recipe=recipe):
    # Forward pass: weights auto-quantized to FP8
    output = model(input)
    # Backward pass: gradients in FP8-E5M2, accumulation in BF16
```

**Accuracy:** On BERT/GPT pretraining, FP8 matches BF16 accuracy within 0.1% with auto-scaling.

---

## 5. HBM3: Memory Architecture

### HBM3 vs HBM2e

```
HBM2e (A100):
  Bandwidth per stack: 460 GB/s
  Stacks: 5
  Bus width: 1024 bits/stack
  Total: 2.0 TB/s

HBM3 (H100 SXM5):
  Bandwidth per stack: 560 GB/s  
  Stacks: 6
  Bus width: 1024 bits/stack
  Data rate: 6.4 Gbps/pin (vs 3.2 on HBM2e) — DOUBLED!
  Total: 3.35 TB/s
```

**HBM3 stack cross-section:**
```
┌──────────────────────────────────────┐  Die 15 (DRAM)
├──────────────────────────────────────┤  Die 14 (DRAM)
│           ...16 DRAM dies            │
├──────────────────────────────────────┤  Die 1  (DRAM)
├──────────────────────────────────────┤  Die 0  (DRAM)
├══════════════════════════════════════╡  Base Logic Die
│  Memory controller, PHY, ECC logic  │
└──────────────────────────────────────┘
     ↕ micro-bumps (1024 per stack)
     ↕ silicon interposer (CoWoS)
     ↕ micro-bumps
┌──────────────────────────────────────┐
│           GH100 Die                  │
└──────────────────────────────────────┘

TSMC CoWoS (Chip-on-Wafer-on-Substrate) interposer
provides high-density connections without long PCB traces
```

**ECC in HBM3:** H100 implements SECDED (Single Error Correct, Double Error Detect) ECC on all HBM3 paths. This is critical for datacenter reliability — bit errors in training corrupt the model.

---

## 6. NVLink 4.0 & NVSwitch 3.0

### Multi-GPU Scaling

NVLink is NVIDIA's proprietary GPU-to-GPU interconnect, essential for distributed training:

```
Evolution:
NVLink 1.0 (Pascal P100): 160 GB/s
NVLink 2.0 (Volta V100):  300 GB/s  
NVLink 3.0 (Ampere A100): 600 GB/s
NVLink 4.0 (Hopper H100): 900 GB/s

H100 NVLink 4.0:
  18 NVLink 4.0 ports per GPU
  Each port: 50 GB/s bidirectional
  Total: 18 × 50 GB/s = 900 GB/s bidirectional
```

**DGX H100 (8 GPU node):**
```
8× H100 connected via NVSwitch 3.0:
  NVSwitch 3.0: all-to-all switching fabric
  Each H100 ↔ every other H100: 450 GB/s (full NVLink bandwidth)
  Total bisection bandwidth: ~3.6 TB/s

Compare: InfiniBand NDR 400: 400 Gb/s = 50 GB/s per port
H100 NVLink is 9× faster than InfiniBand for GPU-to-GPU
```

**Why NVLink matters for training:**
```
AllReduce in gradient synchronization:
  Ring AllReduce latency ≈ 2(N-1)/N × Data_size / Bandwidth
  
  8 GPUs, 1 GB gradient tensor:
  InfiniBand: 2 × 7/8 × 1 GB / 50 GB/s = 35 ms
  NVLink 4.0: 2 × 7/8 × 1 GB / 450 GB/s = 3.9 ms
  → 9× faster gradient synchronization
```

---

## 7. Multi-Instance GPU (MIG)

### The Problem: GPU Underutilization

A single H100 is powerful enough for inference at ~10× higher throughput than needed for many queries. Without partitioning, the GPU is idle most of the time.

### MIG Architecture

H100 can be partitioned into up to **7 independent GPU instances** (GI):

```
H100 full GPU (132 SMs, 80 GB HBM3):
├── MIG 1g.10gb  (10% compute, 10 GB HBM3) × 7 = 7 instances
├── MIG 2g.20gb  (20% compute, 20 GB HBM3) × 3 instances
├── MIG 3g.40gb  (43% compute, 40 GB HBM3) × 2 instances
└── MIG 7g.80gb  (100% = full GPU, no MIG)

Profile naming: Ng.Mgb = N GPU slices, M GB memory
```

**MIG isolation properties:**
- Separate L2 cache slice per MIG instance (no cross-instance cache pollution)
- Dedicated HBM3 memory (no DRAM bandwidth sharing)
- QoS isolation: one tenant's memory-heavy workload doesn't steal bandwidth from another
- Fault isolation: crash in one MIG instance doesn't affect others

**MIG use case — cloud inference:**
```
GPT-3 175B inference: needs ~350 GB (FP16) — 4× H100s needed
GPT-3 1B inference: fits in 1g.10gb MIG instance → 7 queries simultaneously on 1 H100

Cloud provider can offer:
  7 virtual GPU instances per H100
  Each at $0.50/hr vs $3.50/hr for full H100
  QoS-guaranteed isolation between customers
```

---

## 8. Hopper Architecture Innovations

### Asynchronous Execution Model

H100 introduces **Thread Block Clusters** and **Distributed Shared Memory**:

```
CUDA compute hierarchy:
  Before H100: Grid → Block (SM) → Warp → Thread
  H100 Hopper: Grid → Cluster (≤8 SMs) → Block → Warp → Thread

Thread Block Cluster: group of blocks that cooperate with:
  - Direct SM-to-SM data exchange (without going to L2/L1)
  - Distributed Shared Memory: one SM can access another SM's shared mem
  - Cluster-wide barriers (new primitives)
```

**Benefit for attention mechanism:**
```
Flash Attention 2 on H100:
  Q, K, V tiles loaded to shared memory of neighboring SMs
  SMs can share partial attention scores directly via cluster memory
  Reduces L2 cache pressure by ~30% for attention kernels
  → GPT-4 training ~2× faster than A100 for same step count
```

### Asynchronous Memory Copy (cp.async)

H100 adds a dedicated **Tensor Memory Accelerator (TMA)**:
```c
// Traditional CUDA: memory copy uses compute threads
for (int i = threadIdx.x; i < tile_size; i += blockDim.x)
    shared_data[i] = global_data[base + i];  // threads doing copy, wasted compute

// H100 TMA: dedicated copy engine, compute threads do computation in parallel
__pipeline_memcpy_async(shared_data, global_data + base, tile_bytes);
__pipeline_wait_prior(0);  // wait for async copy
// compute threads execute other work while copy happens
```

**Impact:** For kernels with A × B compute + C × B memory copy, TMA overlaps compute and copy, improving utilization by up to 40%.

---

## 9. LLM Training Performance Analysis

### Transformer Model Compute Requirements

For a GPT-3 sized model (175B parameters) training step:

```
Forward pass FLOPs per token:
  Each layer: 2 × 12 × d_model² = 2 × 12 × 12288² ≈ 3.6 × 10⁹ FLOPs
  96 layers: 96 × 3.6×10⁹ = 346 × 10⁹ ≈ 350 GFLOPs/token
  
Backward pass: ~2× forward = 700 GFLOPs/token
Total per token: 1050 GFLOPs = 1.05 TFLOPS per token

H100 at 3.958 TFLOPS/s FP16 sparse:
  Tokens/second = 3958 / 1050 ≈ 3.77 tokens/s per H100 (theoretical max)
  
In practice (60% MFU — Model FLOP Utilization):
  3.77 × 0.60 ≈ 2.26 tokens/s per H100
  
GPT-3 training target: 300B tokens
Time = 300×10⁹ / 2.26 ≈ 133 billion H100-seconds
With 1024 H100s: ~130 million seconds / 1024 ≈ 127,000 seconds ≈ 35 hours
```

### Memory Bandwidth Bound: Inference

For inference (generating one token at a time):

```
Batch size 1 inference = weight-streaming:
  Load 175B params × 2 bytes = 350 GB of weights per token
  H100 HBM3 bandwidth: 3.35 TB/s
  Min time per token: 350 GB / 3350 GB/s ≈ 104 ms/token
  Max tokens/sec: ~10 tokens/s (memory bandwidth limited!)

Batch size 64:
  Load weights once, run 64 forward passes
  Compute: 64 × 1050 GFLOPs = 67 TFLOPs → ~17 ms at 3958 TFLOPS
  Memory: still 350 GB → 104 ms
  Still memory bound!
  
Batch size 1024 (online serving unlikely):  
  Compute: 1024 × 1050 GFLOPs = 1075 TFLOPs → 272 ms
  Memory: 350 GB → 104 ms
  NOW compute bound → batch sizes > ~300 flip from memory to compute bound
```

This explains why production LLM inference uses continuous batching — to keep the GPU compute-bound.

---

## 10. Cooling & Power at Scale

The H100 SXM5 consumes up to **700W** per card. At scale:

```
DGX H100 node:
  8 H100 GPUs × 700W = 5,600W GPU power
  Dual Intel Xeon CPUs: ~400W
  Memory/storage/networking: ~600W
  Total: ~6,600W per node
  
DGX SuperPOD (32 nodes):
  32 × 6,600W = 211,200W ≈ 211 kW
  This requires ~700 tons of cooling capacity
  
At $1/kWh (DC power): 211 kW × $1/kWh × 24h × 365 = $1.85M/year just for electricity!
```

**Cooling approaches for H100 at scale:**
1. **Air cooling:** Up to ~600W per GPU, requires large heatsink + fans
2. **Direct liquid cooling (DLC):** Cold plates on GPU/CPU, 700W+ per GPU achievable
3. **Immersion cooling:** Servers submerged in dielectric fluid, highest density

---

## 11. H100 vs A100 vs Consumer GPU (RTX 4090)

```
Use case: FP16 matrix multiply (e.g., attention in transformer)

           | H100 SXM | A100 SXM | RTX 4090 |
-----------|----------|----------|----------|
Tensor FP16| 1,979 T  |  312 T   |  330 T   |
HBM/GDDR BW| 3.35 TB/s| 2.0 TB/s | 1.0 TB/s |
NVLink     | 900 GB/s | 600 GB/s |   None   |
MIG support|    Yes   |    Yes   |    No    |
ECC        |   Full   |   Full   |  None    |
Price      | ~$30,000 | ~$15,000 | ~$1,600  |
Price/TFLOP| $15.1    | $48.1    | $4.85    |

Notes:
  - RTX 4090 best raw TFLOP/$, but lacks NVLink, ECC, MIG, large capacity
  - For training: H100 required (NVLink for gradient sync, ECC for reliability)
  - For inference: RTX 4090 or L40S may offer better $/throughput for small models
```

---

## 12. Engineering Lessons

1. **FP8 requires calibration infrastructure:** The Transformer Engine works because NVIDIA added per-tensor scaling in hardware. Raw FP8 without scaling causes overflow/underflow. Lesson: numerical precision is a first-class hardware design concern.

2. **Memory bandwidth scales non-linearly with benefit:** HBM3's 3.35 TB/s enables inference throughput that scales nearly linearly for memory-bound workloads. Each 2× bandwidth increase gives ~2× inference throughput at batch size 1.

3. **Interconnect bandwidth determines training cluster size:** NVLink 4.0's 900 GB/s means gradient sync over 8 GPUs takes <5 ms. Beyond 8 GPUs requires InfiniBand (50 GB/s), creating a multi-tier hierarchy. Lesson: the interconnect determines the "unit of scaling."

4. **MIG shows hardware partitioning is a product strategy:** By offering 7 MIG instances, NVIDIA increased H100 revenue by enabling multi-tenant datacenter pricing. Hardware isolation features have direct business model implications.

5. **TDP is the new constraint:** At 700W per GPU, the bottleneck shifts from silicon to power delivery and cooling. Future GPU generations face diminishing returns unless 3D packaging (stacked dies) reduces wire lengths and power.

---

## 13. Exercises

**Easy:**
1. H100 SXM5 has 132 SMs, each with 128 FP32 CUDA cores. Calculate total FP32 cores and theoretical FP32 TFLOPS at 1.98 GHz boost.

2. Why does H100 use two FP8 formats (E4M3 and E5M2) for different uses (weights vs gradients)?

**Medium:**
3. Calculate time to load GPT-3 (175B) weights for one inference step on a single H100 (HBM3 = 3.35 TB/s). At what batch size does computation time (at 3,958 TFLOPS FP16) exceed memory load time?

4. DGX H100 has 8 GPUs with NVLink 4.0 at 900 GB/s each. For a 1 GB AllReduce gradient tensor, calculate the time using ring algorithm. Compare to InfiniBand NDR 400 (50 GB/s effective).

**Hard:**
5. H100 Transformer Engine uses FP8 GEMMs with per-tensor scaling. Design the forward pass quantization scheme: given a weight matrix W in FP32, how do you compute the FP8 scale factor, quantize W, perform GEMM in FP8, and dequantize the output? What is the maximum representable range of FP8 E4M3 and how does per-tensor scaling fix the dynamic range problem?

---

## Key Takeaways

```
✅ H100 Hopper = 4th gen Tensor Cores + FP8 + HBM3 + NVLink 4.0 + TMA
✅ FP8 gives 2× memory efficiency over FP16, 2× TFLOPS over BF16
✅ HBM3 at 3.35 TB/s makes inference throughput 68% higher than A100
✅ NVLink 4.0 at 900 GB/s enables <5 ms gradient sync across 8 GPUs
✅ MIG partitions one H100 into 7 isolated GPU instances for multi-tenancy
✅ At 700W TDP, cooling and power delivery are as critical as silicon
✅ Thread Block Clusters enable SM-to-SM memory sharing (Distributed SMEM)
✅ LLM inference is memory-bandwidth-limited at small batches; compute-limited at batch >300
```

---

## Further Reading

- NVIDIA H100 Architecture White Paper (2022)
- "Hopper Architecture In-Depth" — NVIDIA Technical Blog
- "FP8 Formats for Deep Learning" — NVIDIA arxiv paper (2209.05433)
- "Flash Attention 2" paper — Dao et al. (faster attention exploiting H100)
- NVIDIA DGX H100 System Architecture Guide
- Anandtech: "The NVIDIA H100 SXM5 Review"
