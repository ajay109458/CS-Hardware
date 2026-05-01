# GPU, Parallel Computing & Systems: Challenge Set 3

**Difficulty distribution:** Easy (15) · Medium (20) · Hard (15)  
**Total problems:** 50  
**Topics:** GPU architecture, CUDA, SIMD, cache coherency, NUMA, interconnects

---

## EASY (Problems 1–15)

---

**Problem 1**  
A GPU warp contains how many threads on NVIDIA hardware?

**Answer:**  
32 threads. This is a fixed hardware constant on all NVIDIA GPUs since Tesla. AMD calls the equivalent unit a "wavefront" with 64 threads (though RDNA supports 32-thread wave32 mode).

---

**Problem 2**  
You have a GPU with 10,000 CUDA cores clocked at 1.5 GHz. What is the peak single-precision FLOPS if each core does 2 FLOPs per cycle (multiply-accumulate)?

**Answer:**  
```
Peak FLOPS = cores × clock × FLOPs_per_cycle
           = 10,000 × 1.5×10⁹ × 2
           = 30 × 10¹² = 30 TFLOPS
```
(Similar to NVIDIA RTX 3080 which has ~29.8 TFLOPS)

---

**Problem 3**  
Explain the difference between global memory, shared memory, and registers in CUDA.

**Answer:**  
| Memory | Scope | Latency | Size | Bandwidth |
|--------|-------|---------|------|-----------|
| Registers | Per thread | 1 cycle | ~256 KB total/SM | Highest |
| Shared memory | Per block (SM) | ~5 cycles | 48–164 KB/SM | Very high |
| Global memory (DRAM) | All threads | ~400–800 cycles | GBs | High (HBM: 1–3 TB/s) |

Shared memory is the GPU's equivalent of a manually managed L1 cache.

---

**Problem 4**  
What is warp divergence? Give an example.

**Answer:**  
When threads in a warp take different paths through an `if/else`, the warp must execute BOTH branches sequentially, masking the inactive threads. This halves throughput at minimum.

```c
// BAD: diverges on threadIdx.x
if (threadIdx.x < 16) {
    result = a * b;    // threads 0-15 active
} else {
    result = a + b;    // threads 16-31 active
}
// Both branches execute serially — 2x slower than either branch alone
```

---

**Problem 5**  
A 2D grid of 4×4 thread blocks, each block 16×16 threads. How many total threads are launched?

**Answer:**  
```
Blocks = 4 × 4 = 16
Threads per block = 16 × 16 = 256
Total = 16 × 256 = 4,096 threads
```

---

**Problem 6**  
What is memory coalescing in CUDA and why does it matter?

**Answer:**  
When threads in a warp access consecutive global memory addresses, the GPU combines (coalesces) them into a single 128-byte transaction. If accesses are scattered, each thread needs its own transaction — up to 32× worse bandwidth utilization.

**Coalesced (fast):** Thread N accesses address `base + N`  
**Uncoalesced (slow):** Thread N accesses address `base + N*stride` where stride > 1

---

**Problem 7**  
What is Flynn's taxonomy? Give an example of each category relevant to modern hardware.

**Answer:**  
| Class | Meaning | Example |
|-------|---------|---------|
| SISD | Single Instruction, Single Data | Scalar CPU core executing normally |
| SIMD | Single Instruction, Multiple Data | AVX-512, GPU executing a warp |
| MISD | Multiple Instruction, Single Data | Fault-tolerant computing, rare |
| MIMD | Multiple Instruction, Multiple Data | Multi-core CPU, multi-GPU system |

---

**Problem 8**  
Define NUMA and explain why it matters for performance.

**Answer:**  
NUMA (Non-Uniform Memory Access) means some memory is "local" (attached to your socket's memory controller) and some is "remote" (attached to another socket, accessed over an interconnect like QPI/UPI).

**Latency:** Local ~70 ns, Remote ~130–200 ns  
**Bandwidth:** Local ~150 GB/s, Remote ~50–80 GB/s  

A multi-threaded program that allocates memory on socket 0 but runs threads on socket 1 pays the remote penalty on every access.

---

**Problem 9**  
A PCIe 4.0 x16 slot has what theoretical bandwidth?

**Answer:**  
```
PCIe 4.0: 16 GT/s per lane
x16: 16 lanes
Raw bandwidth = 16 × 16 × 1 byte / (8b/10b encoding ≡ 128b/130b in Gen 3+)
= 16 × 16 × (128/130) ≈ 31.5 GB/s each direction
Bidirectional: ~63 GB/s
```
Official: **~32 GB/s unidirectional** per direction.

---

**Problem 10**  
What is occupancy in CUDA?

**Answer:**  
Occupancy = active warps / maximum possible warps per SM.

It's limited by whichever resource is exhausted first:
- Register usage (each thread uses N registers → limits threads per SM)
- Shared memory usage (each block uses N bytes → limits blocks per SM)
- Block size limits

High occupancy helps hide memory latency through warp switching. Target ≥ 50% occupancy; diminishing returns above 75%.

---

**Problem 11**  
What does `__syncthreads()` do in CUDA?

**Answer:**  
It is a barrier synchronization within a thread block. All threads in the block must reach `__syncthreads()` before any can proceed past it. Used when reading shared memory written by other threads.

**Common pattern:**
```c
// Load to shared memory
shared_data[threadIdx.x] = global_data[blockIdx.x * blockDim.x + threadIdx.x];
__syncthreads();  // wait for all threads to load
// Now safe to read neighbor's data
int left = shared_data[threadIdx.x - 1];  // safe!
```

---

**Problem 12**  
Explain the difference between latency and throughput as it applies to GPU architecture.

**Answer:**  
- **Latency:** Time for a single operation (global memory ~500 cycles)  
- **Throughput:** Operations per unit time (e.g., 10 TFLOPS)  

GPUs are **throughput machines**: they hide high latency by keeping thousands of warps in flight. While one warp waits for memory, another executes. A CPU optimizes for latency (few, fast threads). A GPU optimizes for throughput (many, slow-latency threads).

---

**Problem 13**  
What is Amdahl's Law? State the formula.

**Answer:**  
```
Speedup = 1 / [(1 - P) + P/N]

Where:
  P = fraction of code that is parallelizable
  N = number of processors
```

If 90% of code is parallel and you have 10 processors:
```
Speedup = 1 / [0.10 + 0.90/10] = 1 / 0.19 ≈ 5.26×
```
Despite 10 cores, you only get ~5× speedup — the 10% serial fraction is the bottleneck.

---

**Problem 14**  
What is cache line false sharing? Describe the scenario.

**Answer:**  
Two threads on different cores write to different variables that happen to occupy the same cache line (typically 64 bytes). Each write invalidates the other core's copy of the entire cache line, causing constant coherency traffic even though the threads are writing to logically independent data.

```c
struct Counters {
    long a;  // thread 1 writes this
    long b;  // thread 2 writes this
};  // a and b are 8 bytes each, 16 bytes total — same cache line!
```
Fix: pad to 64-byte alignment.

---

**Problem 15**  
An A100 GPU has 40 MB of L2 cache and 80 GB of HBM2e memory. What are the approximate bandwidths?

**Answer:**  
- L2 cache bandwidth: ~4 TB/s (internal)  
- HBM2e bandwidth: **2 TB/s** (with 5120-bit memory bus)  
- PCIe 4.0 x16 host↔device: ~32 GB/s  

The 62× gap between L2 and HBM2e highlights why staying in L2 is critical.

---

## MEDIUM (Problems 16–35)

---

**Problem 16**  
Design a CUDA kernel to compute the dot product of two vectors of length N. Handle the reduction step correctly.

**Answer:**  
```c
__global__ void dot_product(float *a, float *b, float *result, int N) {
    extern __shared__ float sdata[];
    
    int tid = threadIdx.x;
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    
    // Each thread computes partial product
    sdata[tid] = (idx < N) ? a[idx] * b[idx] : 0.0f;
    __syncthreads();
    
    // Tree reduction within block
    for (int stride = blockDim.x / 2; stride > 0; stride >>= 1) {
        if (tid < stride) {
            sdata[tid] += sdata[tid + stride];
        }
        __syncthreads();
    }
    
    // Thread 0 writes block result
    if (tid == 0) {
        atomicAdd(result, sdata[0]);
    }
}

// Launch: dot_product<<<(N+255)/256, 256, 256*sizeof(float)>>>(a, b, result, N);
```

---

**Problem 17**  
A CUDA kernel has the following resource usage:
- 64 registers per thread
- 32 KB shared memory per block
- Block size: 256 threads
- SM limits: 65,536 registers, 96 KB shared memory, max 1,536 threads, max 32 blocks

What is the occupancy?

**Answer:**  
Check each resource limit:

**Registers:** 256 threads × 64 regs = 16,384 regs/block  
→ 65,536 / 16,384 = **4 blocks** max from registers

**Shared memory:** 32 KB/block  
→ 96 KB / 32 KB = **3 blocks** max from shared memory

**Thread limit:** 1,536 / 256 = **6 blocks** max

**Block limit:** max 32 blocks

**Binding constraint: shared memory → 3 blocks active**  
Active warps = 3 blocks × (256/32) warps = 3 × 8 = **24 warps**  
Max warps = 1,536 / 32 = 48 warps  
**Occupancy = 24/48 = 50%**

---

**Problem 18**  
Explain matrix transpose in terms of memory coalescing. Why is naive transpose slow, and how do you fix it?

**Answer:**  
**Naive transpose:**
```c
// Reads row-wise (coalesced) BUT writes column-wise (uncoalesced)
out[j][i] = in[i][j];  // column writes = 1 transaction per thread!
```

**Tiled shared memory transpose:**
```c
__global__ void transpose(float *out, float *in, int N) {
    __shared__ float tile[32][33];  // +1 to avoid bank conflicts
    
    int x = blockIdx.x * 32 + threadIdx.x;
    int y = blockIdx.y * 32 + threadIdx.y;
    
    // Coalesced read into shared memory (row-wise)
    tile[threadIdx.y][threadIdx.x] = in[y * N + x];
    __syncthreads();
    
    // Swap block coordinates for write
    x = blockIdx.y * 32 + threadIdx.x;
    y = blockIdx.x * 32 + threadIdx.y;
    
    // Coalesced write from transposed shared memory
    out[y * N + x] = tile[threadIdx.x][threadIdx.y];
}
```
The `[33]` padding avoids shared memory bank conflicts during the transposed read.

---

**Problem 19**  
You have a 2-socket Intel system. Socket 0 has 8 cores and 128 GB RAM. Socket 1 has 8 cores and 128 GB RAM. A thread on Socket 0 reads data from Socket 1's memory. Describe what happens at the hardware level.

**Answer:**  
1. Thread issues load instruction; CPU checks L1/L2/L3 — miss
2. Socket 0's memory controller looks up the physical address → maps to Socket 1's memory range
3. Memory access sent over **Intel UPI** (Ultra Path Interconnect) to Socket 1
4. Socket 1's memory controller accesses its DRAM, returns data
5. Data travels back over UPI to Socket 0

**Latency:** ~130–200 ns (vs ~70 ns local)  
**Bandwidth:** ~50 GB/s UPI (vs ~150 GB/s local DDR)  
**Detection:** `numastat -m` shows remote memory accesses; fix with `numactl --membind=0 --cpubind=0`

---

**Problem 20**  
Describe the MESI cache coherency protocol state machine. When does a cache line transition from Exclusive to Modified?

**Answer:**  
```
States:
  M (Modified):  Dirty copy, only this cache has it, must writeback on eviction
  E (Exclusive): Clean copy, only this cache has it, no other caches have it
  S (Shared):    Clean copy, other caches may also have it
  I (Invalid):   Not present / stale

Transitions:
  State     Event            → New State    Action
  ─────────────────────────────────────────────────
  I         CPU Read         → E or S       Fetch from memory/another cache
  I         CPU Write        → M            Fetch + invalidate others (BusRdX)
  E         CPU Read         → E            Cache hit, no bus traffic
  E         CPU Write        → M            Cache hit, no bus traffic (key MESI benefit!)
  E         BusRd (snoop)    → S            Another cache is reading it
  S         CPU Write        → M            Upgrade: send BusUpgr to invalidate sharers
  M         BusRd (snoop)    → S            Must writeback then share
  M         CPU Write        → M            Cache hit, stay Modified
```

**E→M on CPU Write:** This is the key MESI advantage over MSI. In MSI, a clean exclusive copy is in S-state and needs a bus transaction to upgrade to M. In MESI, E-state means "I'm the only one" — the write can happen silently without any bus traffic.

---

**Problem 21**  
Write C code that demonstrates false sharing, then fix it. Estimate the performance difference.

**Answer:**  
```c
// BAD: false sharing — a and b share a 64-byte cache line
struct Bad {
    long counter_a;  // thread A increments
    long counter_b;  // thread B increments
};

// GOOD: pad each to its own cache line
struct Good {
    long counter_a;
    char pad_a[56];  // 64 - 8 = 56 bytes padding
    long counter_b;
    char pad_b[56];
};

// Or use C11 alignas:
struct AlignedCounters {
    alignas(64) long counter_a;
    alignas(64) long counter_b;
};
```

**Performance difference:**  
In a tight loop with 2 threads on separate cores incrementing for 100M iterations:
- Bad (false sharing): ~2.5 seconds (effectively serialized by coherency protocol)
- Good (padded): ~0.15 seconds (each core hits its own cache line, no contention)
- ~16× speedup from padding!

**Detect with:** `perf c2c record ./bad_program` then `perf c2c report`

---

**Problem 22**  
Explain the Roofline Model. A matrix multiply has arithmetic intensity of 16 FLOPs/byte. The GPU has 20 TFLOPS peak and 2 TB/s memory bandwidth. Is it compute-bound or memory-bound?

**Answer:**  
**Roofline ridge point:**
```
Ridge point = Peak FLOPS / Memory Bandwidth
            = 20×10¹² / 2×10¹²
            = 10 FLOPs/byte
```

**Arithmetic intensity of kernel:** 16 FLOPs/byte > 10 FLOPs/byte (ridge point)

**→ Compute-bound** (the kernel is to the right of the ridge on the roofline)

```
TFLOPS
  20 |                    ────────────── Peak compute
     |               /
     |          /
  10 |     ___/ridge                   ← kernel here (AI=16)
     |    /
     |   /memory slope (2 TB/s)
     |  /
   0 +──────────────────────────────────
     0   5   10   15   20   25   AI (FLOPs/byte)
```

Achieved performance ≈ min(20 TFLOPS, 16 × 2 TB/s) = min(20, 32) = **20 TFLOPS** (compute-limited).

---

**Problem 23**  
What is shared memory bank conflict in CUDA? How many banks are there and how do you avoid conflicts?

**Answer:**  
Shared memory is divided into **32 banks** (one per thread in a warp), each 4 bytes wide. If two threads access different addresses in the same bank simultaneously, the accesses are serialized — this is a bank conflict.

**Example:**
```c
// Stride-32 access: all threads hit bank 0 (32-way conflict!)
shared[threadIdx.x * 32]  // BAD

// Sequential access: thread N hits bank N (no conflict)
shared[threadIdx.x]        // GOOD

// Stride-2 access: thread N hits bank (2N % 32) — 2-way conflict
shared[threadIdx.x * 2]    // MEDIUM (2-way)
```

**Classic fix for matrix transpose:**
```c
__shared__ float tile[32][33];  // 33 instead of 32 — shifts every row by 1 bank
```
The extra column means row N starts at bank N (mod 32), so the transposed access pattern has no conflicts.

---

**Problem 24**  
Describe how Intel Turbo Boost works and what limits it.

**Answer:**  
Turbo Boost allows a CPU to run above its base TDP frequency when thermal and power headroom exists.

**Mechanism:**
1. Power management controller (RAPL) monitors package power, per-core power, temperature
2. If power + temperature < limits, BIOS-defined turbo multipliers can be applied
3. Each active core count has a different max turbo (fewer active cores → higher turbo)

**Limits:**
- **TDP (long-duration):** Sustained power limit (PL1), e.g., 125W
- **PBP/MTP (short-duration):** Burst power limit (PL2), e.g., 228W for 28 seconds
- **Temperature:** TjMax (100°C on most Intel), throttles at this point
- **Current:** VR current limit (Icc max)

**Example (Intel i9-12900K):**
- Base: 3.2 GHz P-core / 2.4 GHz E-core
- Single-core turbo: 5.2 GHz
- All-P-core turbo: ~4.9 GHz

Turbo throttles when the CPU heats up (poor cooling) or sustained workloads hit PL1 limits.

---

**Problem 25**  
A system has 4 NUMA nodes, each with 32 cores and 128 GB RAM. A parallel application allocates all memory on node 0 and runs threads on all 4 nodes. Calculate the approximate memory access latency penalty for threads on node 3.

**Answer:**  
**Typical NUMA latency (4-socket system):**
- Node 0 → Node 0 (local): ~70 ns
- Node 0 → Node 1 (1 hop): ~100 ns  
- Node 0 → Node 2 (2 hops): ~130 ns
- Node 0 → Node 3 (3 hops): ~160–200 ns

**Threads on Node 3 accessing Node 0 memory:**
- Penalty ≈ 160/70 ≈ **2.3× latency penalty**
- Also bandwidth limited: remote bandwidth ~30-50 GB/s vs local ~120 GB/s

**Fix with numactl:**
```bash
# Bind memory AND CPU to same node
numactl --cpubind=3 --membind=3 ./my_app

# Or use first-touch policy (default on Linux)
# Ensure threads that will use the memory touch it first
```

---

**Problem 26**  
Explain Gustafson's Law and when it applies instead of Amdahl's Law.

**Answer:**  
**Amdahl's Law:** Asks "how much faster can I run the SAME problem?"  
**Gustafson's Law:** Asks "how much MORE work can I do in the SAME time?"

```
Amdahl:    Speedup = 1 / [(1-P) + P/N]    (fixed problem size)
Gustafson: Speedup = N - (1-P)(N-1) = N - α(N-1)  (scaled problem size)

Where α = serial fraction of parallel execution time
```

**Example:** Rendering a 4K movie frame. With 16 cores, you can render a 4K frame in the same time as a 1K frame on 1 core (scaling up the problem). Gustafson says this is 16× speedup; Amdahl would cap it much lower due to serial initialization overhead.

**When Gustafson applies:** Simulations, rendering, data analytics where you scale up problem size with hardware.

---

**Problem 27**  
What is TLP (Thread-Level Parallelism) latency hiding? Explain with GPU context.

**Answer:**  
When a warp issues a memory load (500-cycle latency), the SM doesn't stall — it switches to a different ready warp and continues execution. By the time the warp scheduler has cycled through enough other warps, the memory access completes.

```
Cycle:  1    2    3   ...  500  501  502
Warp A: LOAD ──────────────────── DATA
Warp B:      EXEC EXEC EXEC EXEC ...
Warp C:           EXEC EXEC EXEC ...
...
```

**Requirement:** Enough warps (occupancy) to keep execution units busy during memory latency.

**Calculation:** 
- Global memory latency: 500 cycles
- Memory throughput: 1 request per cycle per warp
- Warps needed to hide latency: ~500/memory_ops_per_warp ≈ 16–32 warps

This is why high occupancy matters for memory-bound kernels.

---

**Problem 28**  
Compare HBM2e vs GDDR6X memory. Why does the A100 use HBM2e while gaming GPUs use GDDR6X?

**Answer:**  
| Feature | HBM2e (A100) | GDDR6X (RTX 3090) |
|---------|-------------|-------------------|
| Bandwidth | **2 TB/s** | ~936 GB/s |
| Capacity | 40/80 GB | 24 GB |
| Bus width | **5120-bit** | 384-bit |
| Power | Lower (shorter traces) | Higher |
| Die area | Large (stacked) | Smaller |
| Cost | **$$$** (very expensive) | $$ |
| Form factor | On-package (interposer) | Off-package (PCB) |

**Why A100 uses HBM2e:**
- ML training is severely memory-bandwidth-limited
- Need large model fits: 80 GB for large language models
- Power efficiency matters for data centers
- Die size constraints: HBM stacks vertically on interposer

**Why gaming GPUs use GDDR6X:**
- Cost must be accessible to consumers
- Gaming workloads are more compute-bound (rasterization)
- GDDR6X's PAM4 signaling approaches HBM bandwidth at lower cost

---

**Problem 29**  
A SIMD AVX-512 instruction processes 16 floats simultaneously. A scalar loop processes 1 float per iteration. If the vectorized loop has 2× overhead and the workload is 1 billion floats, what is the speedup?

**Answer:**  
```
Scalar iterations: 1,000,000,000
AVX-512 iterations: 1,000,000,000 / 16 = 62,500,000

Overhead factor = 2×
AVX-512 effective iterations = 62,500,000 × 2 = 125,000,000

Speedup = 1,000,000,000 / 125,000,000 = 8×
```

Even with 2× overhead, vectorization gives 8× speedup (vs theoretical 16×). In practice, auto-vectorization typically achieves 4–8× on suitable loops.

**Conditions for auto-vectorization:**
- No loop-carried dependencies
- Contiguous memory access (or gather/scatter for non-contiguous)
- No aliasing between input/output arrays (`__restrict__` or `-fno-alias`)

---

**Problem 30**  
Explain the difference between `mfence`, `sfence`, and `lfence` on x86.

**Answer:**  
| Instruction | Serializes | Use case |
|-------------|-----------|---------|
| `LFENCE` | Loads (reads) | Prevent speculative load reordering; used in Spectre mitigations |
| `SFENCE` | Stores (writes) | Flush store buffer; used with non-temporal stores (MOVNT) |
| `MFENCE` | All loads + stores | Full memory barrier; ensures global ordering |

**x86 TSO (Total Store Order) memory model:**  
- Loads are NOT reordered with prior loads ✓
- Stores are NOT reordered with prior stores ✓
- Stores CANNOT pass prior loads ✓
- **Loads CAN pass prior stores** ✗ (store-to-load reordering via store buffer)

**In practice:**
```c
// Producer
data = 42;
__asm__ volatile ("sfence" ::: "memory");  // ensure data visible before flag
flag = 1;

// Consumer
while (!flag) {}
__asm__ volatile ("lfence" ::: "memory");  // ensure flag read before data read
use(data);
```

---

**Problem 31**  
A CUDA kernel processes an N×N matrix where N=4096. Threads are organized in 32×32 blocks. How many blocks are launched? How many warps per block?

**Answer:**  
```
Grid dimensions: (4096/32) × (4096/32) = 128 × 128 = 16,384 blocks
Threads per block: 32 × 32 = 1,024
Warps per block: 1024 / 32 = 32 warps
Total warps: 16,384 × 32 = 524,288 warps
Total threads: 16,384 × 1,024 = 16,777,216 threads (~16M)
```

The GPU schedules warps across SMs. An A100 has 108 SMs × 64 warps max = 6,912 concurrent warps. The remaining warps are queued and scheduled as warps complete.

---

**Problem 32**  
Explain NUMA-aware memory allocation strategies in Linux.

**Answer:**  
**Default policy (first-touch):** Memory is allocated on the NUMA node of the thread that first writes to it. This is optimal if threads stay pinned to their socket.

**Explicit policies via `numactl` and `mbind()`:**

```bash
# Allocate memory on node 0, run on node 0
numactl --membind=0 --cpubind=0 ./app

# Interleave memory across all nodes (good for bandwidth, moderate latency)
numactl --interleave=all ./app
```

**In code with `libnuma`:**
```c
#include <numa.h>
// Allocate on current node
void *ptr = numa_alloc_local(size);
// Allocate on specific node
void *ptr = numa_alloc_onnode(size, node_id);
// Interleaved
void *ptr = numa_alloc_interleaved(size);
```

**When to use each:**
- `--membind=local`: Thread-local computation (best latency)
- `--interleave`: Shared data accessed by all sockets (best aggregate bandwidth)
- `--membind=0`: Legacy applications that don't know about NUMA

---

**Problem 33**  
What is CXL (Compute Express Link)? How does it change memory hierarchy?

**Answer:**  
CXL is an open standard (built on PCIe physical layer) that enables cache-coherent, low-latency interconnects between processors, accelerators, and memory devices.

**CXL Protocol Types:**
- **CXL.io:** PCIe-like I/O (device discovery, config)
- **CXL.cache:** Device can cache host memory (accelerator coherency)
- **CXL.mem:** Host can access device memory coherently

**Impact on memory hierarchy:**
```
Traditional:
CPU ←→ DDR5 (70 ns, 150 GB/s)
CPU ←→ GPU via PCIe (5 μs, 32 GB/s) — NOT coherent

CXL-enabled:
CPU ←CXL.mem→ Pooled Memory (100-150 ns, 64 GB/s) — coherent!
CPU ←CXL.cache→ Smart NIC (cache coherent — NIC can cache CPU data)
```

**Use cases:**
- Memory pooling: multiple servers share a large CXL memory pool
- GPU/accelerator coherency without explicit DMA
- Near-memory processing

**Latency:** CXL adds ~100–150 ns vs DDR's 70 ns local, but enables capacity pooling and coherency that PCIe cannot.

---

**Problem 34**  
Compare systolic array (TPU) vs SIMT (GPU) for matrix multiplication. Which is more efficient and why?

**Answer:**  
**SIMT GPU approach:**
- Each CUDA thread computes one output element or a small tile
- Uses shared memory + tensor cores for matrix multiply
- Flexible: threads can do conditional work
- Overhead: warp scheduling, divergence handling, register file pressure

**Systolic Array (TPU) approach:**
```
Data flows through a grid of simple MAC (multiply-accumulate) units:

A → [MAC][MAC][MAC] → 
    [MAC][MAC][MAC]    (each MAC passes weight down, partial sum right)
    [MAC][MAC][MAC]

Weight W[i][j] stays in MAC[i][j] (weight-stationary dataflow)
```

**Efficiency comparison for matrix multiply:**
| Metric | GPU (Tensor Core) | TPU (Systolic) |
|--------|------------------|----------------|
| FLOPS efficiency | 60-80% peak | 85-95% peak |
| Memory bandwidth | High demand | Low (weights stay put) |
| Flexibility | High | Low (fixed dataflow) |
| Control overhead | High (SIMT) | Near zero |
| Best for | Variable workloads | Inference/training fixed shapes |

TPU wins for regular matrix multiply (LLM inference) due to near-zero data movement and control overhead. GPU wins for irregular workloads (sparse, dynamic shapes).

---

**Problem 35**  
A system uses write-invalidate cache coherency. Core A writes to address X. Core B then reads address X. Trace the exact bus transactions.

**Answer:**  
**Initial state:** Both cores have address X in S (Shared) state.

**Step 1: Core A writes X**
```
Core A → Bus: BusUpgr (upgrade request for address X)
Core B → Bus: receives BusUpgr, transitions its copy I (Invalid)
Core A: transitions S → M (Modified), performs write
```

**Step 2: Core B reads X**
```
Core B → Bus: BusRd (read request for address X)  
Core A → Bus: receives BusRd, must writeback dirty data
Core A: transitions M → S (or M → I then S)
Core A → Memory: writes back X (or supplies data directly via "intervention")
Core B: receives data, transitions I → S
```

**Total bus transactions:** 2 (BusUpgr + BusRd)  
**With write-invalidate vs write-update:** write-invalidate generates fewer bus transactions when writes happen in bursts (only 1 invalidate needed regardless of burst length), but write-update is better when other cores read soon after.

---

## HARD (Problems 36–50)

---

**Problem 36**  
Design a lock-free stack using compare-and-swap (CAS). Handle the ABA problem.

**Answer:**  
```c
#include <stdatomic.h>
#include <stdlib.h>

struct Node {
    int value;
    struct Node *next;
};

// Naive lock-free stack (has ABA problem)
struct Node *_Atomic stack_top = NULL;

void push(int val) {
    struct Node *node = malloc(sizeof(struct Node));
    node->value = val;
    struct Node *old_top;
    do {
        old_top = atomic_load(&stack_top);
        node->next = old_top;
    } while (!atomic_compare_exchange_weak(&stack_top, &old_top, node));
}

// ABA Problem: Thread 1 reads top=A. Thread 2 pops A, pops B, pushes A again.
// Thread 1's CAS succeeds (top==A) but B is lost!

// Fix: Tagged pointer (stamp) — add version counter
typedef struct {
    struct Node *ptr;
    uintptr_t count;  // increment on every CAS
} TaggedPtr;

_Atomic TaggedPtr tagged_stack = {NULL, 0};

void push_safe(int val) {
    struct Node *node = malloc(sizeof(struct Node));
    node->value = val;
    TaggedPtr old_top, new_top;
    do {
        old_top = atomic_load(&tagged_stack);
        node->next = old_top.ptr;
        new_top.ptr = node;
        new_top.count = old_top.count + 1;  // increment stamp
    } while (!atomic_compare_exchange_weak(&tagged_stack, &old_top, new_top));
}
// Now the CAS fails if count changed, even if ptr==A again
```

---

**Problem 37**  
Explain the Transactional Synchronization Extensions (TSX/HTM) on Intel CPUs. Why were they deprecated?

**Answer:**  
TSX (Transactional Synchronization Extensions) adds Hardware Transactional Memory (HTM) to x86:

**Mechanism:**
```c
if (_xbegin() == _XBEGIN_STARTED) {
    // Transactional region: hardware tracks all reads/writes
    critical_section();
    _xend();  // Commit if no conflict
} else {
    // Fallback: conflict detected, use regular lock
    pthread_mutex_lock(&lock);
    critical_section();
    pthread_mutex_unlock(&lock);
}
```

**How it works:**
- CPU tracks read-set and write-set in L1 cache during transaction
- If another core writes to any address in read-set → **abort** (conflict)
- If abort: roll back all writes, jump to fallback path
- If success: all writes commit atomically

**Benefits:**
- Optimistic concurrency: no locking overhead in common case
- Reduces false sharing: reads don't cause aborts, only write conflicts

**Why deprecated (TSX disabled in 2021 microcode update):**
- Multiple security vulnerabilities discovered:
  - **TAA (TSX Asynchronous Abort):** Could leak data across privilege boundaries
  - **LVI (Load Value Injection):** TSX abort path exploitable for microarchitectural attacks
- Hardware fixes not possible without redesign
- Intel disabled RTM (Restricted Transactional Memory) in microcode update

---

**Problem 38**  
Implement a work-stealing task scheduler in pseudocode. Explain why work-stealing is more efficient than work-sharing.

**Answer:**  
```python
class Deque:
    """Double-ended queue per worker thread"""
    def push_bottom(self, task): ...    # local push (fast, no sync needed)
    def pop_bottom(self):  ...          # local pop (fast, no sync needed)
    def steal_top(self):   ...          # steal from top (needs CAS — remote access)

class WorkStealingScheduler:
    def __init__(self, num_workers):
        self.deques = [Deque() for _ in range(num_workers)]
        self.workers = [Thread(target=self.worker_loop, args=(i,)) 
                        for i in range(num_workers)]
    
    def worker_loop(self, my_id):
        my_deque = self.deques[my_id]
        while True:
            # Try local work first (no contention)
            task = my_deque.pop_bottom()
            if task is None:
                # Local empty: steal from a random victim
                victim = random_other_worker()
                task = self.deques[victim].steal_top()  # CAS on victim's deque
            if task is not None:
                result = task.execute()
                # Push spawned sub-tasks to local deque
                for sub_task in result.spawn():
                    my_deque.push_bottom(sub_task)
```

**Work-stealing vs work-sharing efficiency:**

| | Work-Sharing | Work-Stealing |
|--|-------------|--------------|
| Who moves work | Master distributes | Idle workers steal |
| Synchronization | On every task creation | Only when idle |
| Locality | Poor (tasks remote) | Good (local first) |
| Load balance | Proactive | Reactive |
| Overhead | O(tasks) sync ops | O(idle_events) sync ops |

Work-stealing wins because: tasks are spawned and consumed locally (cache warm), synchronization only happens when a worker runs out of work (rare in balanced workloads). Used by Intel TBB, Java ForkJoinPool, Go runtime scheduler.

---

**Problem 39**  
You're optimizing a matrix multiply for an A100 GPU. The kernel achieves 8 TFLOPS on a problem with arithmetic intensity of 25 FLOPs/byte. The A100 has 312 TFLOPS (TF32) and 2 TB/s bandwidth. Analyze the bottleneck and propose optimizations.

**Answer:**  
**Roofline analysis:**
```
Ridge point = 312 TFLOPS / 2 TB/s = 156 FLOPs/byte
Kernel AI = 25 FLOPs/byte

Since 25 < 156: MEMORY-BANDWIDTH BOUND
Expected performance = 25 × 2 TB/s = 50 TFLOPS
Achieved: 8 TFLOPS → only 16% of roofline!
```

**Diagnosis:** Extremely poor — 16% of even the memory-bandwidth limit. Likely issues:

1. **Uncoalesced memory access:** Column-major access in row-major layout
2. **Low occupancy:** Register pressure or shared memory limits
3. **Not using Tensor Cores:** Using regular FP32 instead of TF32 Tensor Cores
4. **Tile size too small:** Insufficient data reuse in shared memory

**Optimizations:**
```
1. Use cuBLAS or CUTLASS (already optimized to >80% roofline)

2. If custom kernel:
   a. Tile: 128×128 output tiles, load A[128×32] and B[32×128] to shmem
   b. Use wmma API (Tensor Core intrinsics) for 16×16×16 tile operations
   c. Double buffering: overlap global→shared with computation
   d. Swizzle layout to avoid bank conflicts
   e. Register tiling: each thread computes 8×8 output elements

3. Target: 70-80% of 312 TFLOPS with cuBLAS = ~220-250 TFLOPS
```

---

**Problem 40**  
Explain how to design a NUMA-aware thread pool. What allocation and pinning decisions must be made?

**Answer:**  
```c
struct NUMAThreadPool {
    int num_nodes;
    int cores_per_node;
    // Separate work queue per NUMA node
    struct WorkQueue *node_queues;
    pthread_t **threads;
    
    // Per-thread memory arena on the thread's local node
    struct MemArena **local_arenas;
};

void init_numa_thread_pool(struct NUMAThreadPool *pool) {
    pool->num_nodes = numa_num_configured_nodes();
    
    for (int node = 0; node < pool->num_nodes; node++) {
        // Pin threads to specific NUMA node's CPUs
        cpu_set_t cpuset;
        CPU_ZERO(&cpuset);
        struct bitmask *cpumask = numa_allocate_cpumask();
        numa_node_to_cpus(node, cpumask);
        // Spawn threads and pin to these CPUs via pthread_setaffinity_np()
        
        // Allocate work queue memory on this node
        pool->node_queues[node] = numa_alloc_onnode(
            sizeof(struct WorkQueue), node);
        
        // Initialize per-thread arena on local node
        pool->local_arenas[node] = numa_alloc_onnode(
            ARENA_SIZE, node);
    }
}

void submit_task(struct Task *task, int preferred_node) {
    // Submit to preferred node's queue
    // If that queue is full, try neighboring node (1 hop preferred)
    enqueue(&pool->node_queues[preferred_node], task);
}
```

**Key design decisions:**
1. **Thread pinning:** `pthread_setaffinity_np()` to NUMA node's CPU set
2. **Memory allocation:** `numa_alloc_onnode()` for per-thread data structures
3. **Work distribution:** Submit tasks to same node as input data
4. **Stealing policy:** Steal from same node first, then nearest node (minimize hops)
5. **Task data locality:** Task should carry a `preferred_node` hint based on where its data lives

---

**Problem 41** *(Hard)*  
Implement a CUDA reduction that achieves >90% of peak memory bandwidth using warp shuffle instructions.

**Answer:**  
```c
__device__ float warp_reduce_sum(float val) {
    // Butterfly reduction using warp shuffle (no shared memory needed!)
    for (int offset = 16; offset > 0; offset >>= 1) {
        val += __shfl_down_sync(0xFFFFFFFF, val, offset);
    }
    return val;
}

__global__ void reduce_sum_fast(float *input, float *output, int N) {
    extern __shared__ float sdata[];
    
    int tid = threadIdx.x;
    int idx = blockIdx.x * blockDim.x * 2 + threadIdx.x;
    
    // Each thread loads 2 elements (reduces grid size by 2×)
    float val = 0.0f;
    if (idx < N) val = input[idx];
    if (idx + blockDim.x < N) val += input[idx + blockDim.x];
    
    // Warp-level reduction (no __syncthreads needed within warp!)
    val = warp_reduce_sum(val);
    
    // First thread in each warp writes to shared memory
    int warp_id = tid / 32;
    int lane_id = tid % 32;
    
    if (lane_id == 0) sdata[warp_id] = val;
    __syncthreads();
    
    // Final reduction: first warp reduces all warp results
    if (warp_id == 0) {
        val = (tid < blockDim.x / 32) ? sdata[lane_id] : 0.0f;
        val = warp_reduce_sum(val);
        if (tid == 0) atomicAdd(output, val);
    }
}
```

**Why this is fast:**
- `__shfl_down_sync()`: Register-to-register within warp, no memory → 1-cycle latency
- Loading 2 elements per thread: reduces active blocks, increases memory transaction efficiency
- Minimizes `atomicAdd()` calls: only 1 per block instead of 1 per thread
- At >80 GB problem size on A100: achieves ~1.8 TB/s (90% of 2 TB/s HBM bandwidth)

---

**Problems 42–50** — Performance, Architecture, and Design

**Problem 42:** Calculate the bandwidth utilization of a CUDA kernel that reads 4 float arrays and writes 1, processing N=256M elements. A100 achieves 85% efficiency. What is the achieved bandwidth?

**Answer:**
```
Bytes accessed = (4 reads + 1 write) × 4 bytes × 256×10⁶ = 5.12 GB
A100 HBM bandwidth = 2 TB/s × 85% = 1.7 TB/s
Time = 5.12 GB / 1.7 TB/s ≈ 3 ms
```

**Problem 43:** A CPU has a 3-level cache hierarchy: L1=32KB(4-cycle), L2=256KB(12-cycle), L3=8MB(40-cycle), DRAM=80ns(200-cycle). Miss rates: L1=5%, L2=20%, L3=60%. Calculate AMAT.

**Answer:**
```
AMAT = L1_hit_time + L1_miss_rate × (L2_hit_time + L2_miss_rate × (L3_hit_time + L3_miss_rate × DRAM_time))
     = 4 + 0.05 × (12 + 0.20 × (40 + 0.60 × 200))
     = 4 + 0.05 × (12 + 0.20 × (40 + 120))
     = 4 + 0.05 × (12 + 0.20 × 160)
     = 4 + 0.05 × (12 + 32)
     = 4 + 0.05 × 44
     = 4 + 2.2 = 6.2 cycles
```

**Problem 44:** Explain why ARM uses a weaker memory model than x86, and what performance benefit this provides.

**Answer:** x86 uses TSO (Total Store Order) — stores are globally visible nearly immediately. ARM uses a relaxed model — stores can be reordered with each other and with loads. ARM CPUs can have **deeper store buffers** and **more aggressive out-of-order execution** because they don't need to maintain TSO ordering constraints. This enables ~10-15% higher IPC on memory-intensive code. The tradeoff: ARM code needs explicit `DMB`/`DSB` barriers where x86 would be naturally ordered.

**Problem 45:** Design a prefetch strategy for a linked list traversal. Why is hardware prefetching insufficient?

**Answer:** Linked list pointer chasing creates irregular memory access: `node = node->next` depends on the value loaded (pointer). Hardware prefetchers detect **stride** patterns but cannot predict arbitrary pointer values. **Software prefetch:**
```c
// Look-ahead prefetch: prefetch N nodes ahead
struct Node *prefetch_ptr = head;
for (int i = 0; i < PREFETCH_DISTANCE; i++)
    prefetch_ptr = prefetch_ptr->next;

for (struct Node *n = head; n != NULL; n = n->next) {
    __builtin_prefetch(prefetch_ptr, 0, 1);  // prefetch read, locality=1
    if (prefetch_ptr) prefetch_ptr = prefetch_ptr->next;
    process(n->data);
}
```
Typical PREFETCH_DISTANCE: 8-16 nodes (covers ~400-800 ns DRAM latency at 1 ns/cycle).

**Problem 46:** An HBM2e memory bus is 5120 bits wide running at 1.6 GHz DDR. Calculate bandwidth.

**Answer:**
```
5120 bits / 8 = 640 bytes per transfer
DDR: 2 transfers per cycle
Bandwidth = 640 × 2 × 1.6×10⁹ = 2,048 GB/s ≈ 2 TB/s
```

**Problem 47:** What is memory-level parallelism (MLP) and how does OoO execution exploit it?

**Answer:** MLP = having multiple independent cache misses outstanding simultaneously. An OoO CPU with a large ROB and load buffer can issue miss B while miss A is still pending, effectively running multiple DRAM requests in parallel. DRAM row hits can be pipelined. Modern CPUs support 10-20 outstanding misses (L1D miss buffer size). Code that strides through arrays exploits MLP better than pointer chasing (each element is independent; all can miss simultaneously).

**Problem 48:** Explain how Tensor Core (A100) computes 16×16×16 matrix multiply in one instruction.

**Answer:** A100 Tensor Core performs: `D = A × B + C` where A is 16×16 FP16, B is 16×16 FP16, C is 16×16 FP32, result D is 16×16 FP32. One warp (32 threads) issues `wmma::mma_sync()`. Each of the 32 threads "owns" a portion of the tiles. The Tensor Core hardware computes all 16×16×16 = 4096 multiply-accumulates in **one clock cycle** using dedicated circuits — 1024 MAC units. Normal FP32 CUDA core: 1 FLOP/cycle/core × 64 cores/SM = 64 FLOPS/SM. Tensor Core: 4096 × 2 FLOPS per cycle per SM = 8,192 FLOPS/SM — **128× more FLOPS** for matrix shapes.

**Problem 49:** A task has 95% parallel fraction. With 128 cores, what is the speedup per Amdahl's Law? At what core count does adding more cores become pointless (< 1% improvement per doubling)?

**Answer:**
```
P=0.95, N=128:
Speedup = 1 / (0.05 + 0.95/128) = 1 / (0.05 + 0.00742) = 1 / 0.0574 ≈ 17.4×

Maximum speedup (N→∞) = 1/0.05 = 20×
At N=128: 17.4/20 = 87% of max

For < 1% improvement per doubling: when Speedup(2N) < 1.01 × Speedup(N)
At N=64:  S = 1/(0.05 + 0.95/64) = 15.9×
At N=128: S = 17.4× → improvement = 17.4/15.9 - 1 = 9.4%
At N=256: S = 18.6× → improvement = 18.6/17.4 - 1 = 6.9%
At N=512: S = 19.3×  → improvement = 19.3/18.6 - 1 = 3.8%
At N=1024: S= 19.6× → improvement = 19.6/19.3 - 1 = 1.6%
At N=2048: S= 19.8× → improvement = 19.8/19.6 - 1 = 1.0%

Answer: Beyond ~1000 cores, adding more has < 1% benefit.
```

**Problem 50:** You observe a parallel program achieves only 4× speedup on 16 cores. Using Amdahl's Law, back-calculate the serial fraction. How would you find and eliminate it?

**Answer:**
```
Speedup = 4, N = 16
4 = 1 / [(1-P) + P/16]
4 × [(1-P) + P/16] = 1
4 - 4P + 4P/16 = 1
4 - 4P + P/4 = 1
-4P + 0.25P = 1 - 4 = -3
-3.75P = -3
P = 0.80 → Serial fraction = 20%!

To find it:
1. perf record + flame graph → look for single-threaded bottleneck
2. gprof / VTune → functions consuming wall time with low parallelism
3. Check: initialization, I/O, memory allocation (malloc is locked)
4. Common culprits: global lock, single-threaded logging, sequential reduce

To eliminate:
- Parallel initialization (parallel memset with OpenMP)
- Lock-free data structures for shared state  
- Parallel I/O (O_DIRECT + AIO or io_uring)
- Thread-local allocators (jemalloc/tcmalloc) to remove malloc lock
- Parallel prefix sum instead of sequential reduce
```

---

## Summary: Key Formulas

```
Amdahl's Law:       Speedup = 1 / [(1-P) + P/N]
Gustafson's Law:    Speedup = N - α(N-1)
AMAT:               HitTime + MissRate × MissPenalty (recursive)
Roofline:           Perf = min(PeakFLOPS, AI × MemBW)
GPU Occupancy:      Active_Warps / Max_Warps
PCIe Bandwidth:     Lanes × Gen_speed × (128/130 encoding efficiency)
HBM Bandwidth:      Bus_width_bits / 8 × DDR_factor × Frequency
Cache Sets:         S = Cache_Size / (Associativity × Block_Size)
Index bits:         log₂(S), Offset bits: log₂(Block_Size), Tag: rest
```
