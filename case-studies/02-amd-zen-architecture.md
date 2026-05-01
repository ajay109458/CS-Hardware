# Case Study: AMD Zen Architecture — The Comeback Story

**Category:** CPU Microarchitecture · Chiplet Design · Competitive Analysis  
**Hardware:** AMD Ryzen / EPYC (Zen, Zen 2, Zen 3, Zen 4)  
**Relevance:** Chiplet design, cache hierarchy, IPC competition, NUMA in consumer CPUs

---

## 1. Context: AMD Before Zen (2011–2016)

AMD's Bulldozer architecture (2011) was a disaster. The "module" design — two integer clusters sharing an FPU — was meant to deliver two cores cheaply, but:

- IPC was 20–40% below Intel's Sandy Bridge
- Power efficiency was poor (FX-9590 required 220W TDP)
- Floating-point performance was crippled by the shared FPU
- Bulldozer → Piledriver → Steamroller → Excavator: incremental improvements, still behind

By 2015, AMD was losing money. Their GPU business (Radeon) kept them alive.

**Lesson:** Sharing functional units between cores sounds clever in theory but creates bottlenecks and harms latency-sensitive workloads.

---

## 2. Zen Architecture (2017) — The Turning Point

### Design Philosophy

AMD hired Jim Keller (who designed the original AMD K8/Athlon 64 and later worked on Apple A-series chips) to lead Zen. The mandate: match Intel's IPC.

**Key decisions:**
- Abandon the module concept entirely — one full CPU core per Zen core
- Dedicated FPU per core (256-bit wide, capable of two 128-bit FP ops/cycle)
- Out-of-order execution with large ROB and issue window
- SMT2 (two hardware threads per core)
- New 14nm TSMC process (moving from GlobalFoundries 28nm)

### Zen Microarchitecture

```
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND                             │
│  Branch Predictor → Instruction Fetch (32B/cycle)       │
│  Instruction Cache (64KB, 4-way) → Decode (4-wide)      │
│  Op Cache (2048 ops) → Dispatch (6 uops/cycle)          │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│                    BACKEND                              │
│  Integer Scheduler (4 queues × 8 entries = 32 entries)  │
│  FP Scheduler (2 queues × 18 entries = 36 entries)      │
│  Reorder Buffer: 192 entries                            │
│  Physical Register File: 168 INT, 160 FP                │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│               EXECUTION UNITS                           │
│  INT: 4 ALU, 2 AGU, 1 Branch                           │
│  FP:  2 FMA (256-bit), 2 FADD, 2 Store                 │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│                 MEMORY SUBSYSTEM                        │
│  L1D: 32KB 8-way (4 cycles)                            │
│  L2:  512KB 8-way (12 cycles) — private                │
│  L3:  8MB per CCX, shared (40 cycles)                  │
└─────────────────────────────────────────────────────────┘
```

### The CCX (Core Complex)

Zen introduced the **CCX (Core CompleX)** — a die block containing 4 cores sharing an L3 cache. This became the fundamental building block of AMD's modular design philosophy.

```
CCX (Core CompleX):
┌───────────────────────────────────┐
│  Core 0 │ Core 1 │ Core 2 │ Core 3│
│  L1/L2  │ L1/L2  │ L1/L2  │ L1/L2 │
├───────────────────────────────────┤
│         Shared L3 Cache           │
│              8 MB                 │
└───────────────────────────────────┘
```

**Ryzen 7 1800X (8-core):** Two CCX blocks connected via Infinity Fabric

```
CCX 0 (cores 0-3, 8MB L3) ←→ Infinity Fabric ←→ CCX 1 (cores 4-7, 8MB L3)
```

**Critical NUMA-like behavior at consumer level:**  
Cross-CCX latency: ~30-40 ns (vs ~7 ns intra-CCX). This created a mini-NUMA situation inside a single consumer CPU! Process schedulers initially placed threads on wrong CCX, causing unexpected latency.

### Zen Performance vs Bulldozer

| Metric | Bulldozer FX-8350 | Zen Ryzen 7 1800X | Improvement |
|--------|------------------|-------------------|-------------|
| IPC | baseline | +52% | +52% |
| Single-thread | 1× | ~1.9× | |
| L3 bandwidth | ~80 GB/s | ~180 GB/s | 2.25× |
| L2 latency | 20 cycles | 12 cycles | 1.67× faster |
| TDP | 125W | 95W | 24% lower |

---

## 3. Zen 2 (2019) — The Chiplet Revolution

### The Chiplet Architecture

Zen 2 introduced **MCM (Multi-Chip Module)** design using chiplets:

```
Ryzen 9 3950X (16-core) die layout:
┌─────────────────────────────────────────────────────┐
│                PACKAGE                              │
│  ┌──────────────────────────────────────────────┐   │
│  │  IO Die (12nm GlobalFoundries)               │   │
│  │  PCIe 4.0 controller, USB, SATA             │   │
│  │  DDR4 memory controller (2 channels)         │   │
│  │  Infinity Fabric hub                         │   │
│  └──────────────────────────────────────────────┘   │
│                                                     │
│  ┌─────────────┐      ┌─────────────┐              │
│  │  CCD 0 (7nm)│      │  CCD 1 (7nm)│              │
│  │  2× CCX     │      │  2× CCX     │              │
│  │  8 cores    │      │  8 cores    │              │
│  │  32MB L3    │      │  32MB L3    │              │
│  └─────────────┘      └─────────────┘              │
└─────────────────────────────────────────────────────┘
```

**Why chiplets? Yield and cost:**

```
Monolithic 16-core die at 7nm:
  Die area = 400 mm² (hypothetical)
  Defect density = 0.1 defects/mm²
  Yield = exp(-0.1 × 400) ≈ e^(-40) ≈ 0.000000004 (essentially 0!)

Chiplet approach:
  CCD (8-core) = 74 mm² at 7nm
  Yield per CCD = exp(-0.1 × 74) ≈ e^(-7.4) ≈ 0.061 = 6.1% (much better!)
  IO die = 124 mm² at 12nm (cheaper process for analog/IO)
  Yield per IO die ≈ 30%

EPYC 7702 (64 cores) = 8 CCDs + 1 IO die
  All defective CCDs are discarded individually
  Bin: EPYC 7502 (32 core) = 4 good CCDs
  → Extreme product segmentation from a single die design
```

### Zen 2 Improvements

- **Core improvements:** ROB expanded to 224 entries (+16%), FP data paths doubled (512-bit AVX2 now native vs split on Zen 1)
- **L3 cache doubled:** 32MB per CCD (was 16MB on Zen 1 for 8 cores)
- **Infinity Fabric:** IO die to CCD bandwidth ~100 GB/s
- **Memory controller moved to IO die:** single memory controller for all CCDs (eliminates Zen 1's cross-CCX NUMA)

### Cross-CCD Latency (Persistent NUMA)

Even with Zen 2, accessing data in CCD1 from a thread running on CCD0 adds latency:

```
L3 cache hit (same CCD): ~40 cycles (~12 ns)
Cross-CCD via IO die: ~100-150 cycles (~30-45 ns)
DRAM: ~200 cycles (~65 ns)
```

**Impact:** Latency-sensitive applications (trading, gaming) prefer CCX/CCD-local scheduling.

---

## 4. Zen 3 (2020) — The IPC Crown

### Unified CCX → CCD Change

Zen 3 made a fundamental change: merged the two 4-core CCXes into one **8-core CCD with a unified 32MB L3**.

```
Zen 2 CCD:                    Zen 3 CCD:
┌──────────────────────┐      ┌─────────────────────────────────────┐
│ CCX 0 │    │ CCX 1  │      │              Single CCX              │
│ 4c, 16MB │ 4c, 16MB│      │         8 cores, 32MB L3 unified    │
│ Cross-CCX = 40ns    │      │   All cores access all L3 @ 12ns   │
└──────────────────────┘      └─────────────────────────────────────┘
```

**Impact of unified L3:**
- Game threads that ran on different CCXes previously accessed each other's L3 via the slow path
- Unified L3: all 8 cores share 32MB at same latency → gaming performance improved ~10-15%
- Multi-threaded workloads improved even more due to better cache sharing

### Frontend Improvements

- Branch predictor improved: TAGE-based, reduces mispredictions ~20%
- Micro-op cache enlarged: 4096 ops (was 2048)
- Fetch width: 512-bit (8 instructions) per cycle

### IPC Comparison: Zen 3 vs Intel 10th Gen

```
SPECint2017 (normalized to Intel Comet Lake i9-10900K):
  Intel i9-10900K (Comet Lake):  1.00×
  AMD Ryzen 9 5950X (Zen 3):    1.19× (+19% IPC)
  
Zen 3 claimed +19% IPC over Zen 2 in a single generation — historic for AMD
```

---

## 5. Zen 4 (2022) — DDR5, PCIe 5, and AVX-512

### Platform Leap

- **DDR5** memory (4800 MT/s base, up to 7200+ MT/s)
- **PCIe 5.0** (80 GB/s x16) 
- **AVX-512** support added — AMD is first mainstream desktop CPU with full AVX-512
- New socket: AM5 (LGA 1718)

### Microarchitecture

- Decode width: 4+1 (added a 5th simpler decoder)
- Op cache: 6912 ops (was 4096 in Zen 3)
- Load/store: 3 loads + 2 stores per cycle (was 2+2)
- L1D: 48KB (was 32KB)
- L2: 1MB per core (was 512KB)

### The 3D V-Cache Innovation

AMD's **3D V-Cache** (Zen 3+ in 5800X3D, continued in Zen 4 desktop variants) stacks an additional 64MB SRAM die vertically on top of the CCD:

```
3D V-Cache Stack:
┌────────────────────────────────┐  ← 64MB SRAM (additional L3)
│  64MB stacked SRAM cache      │     Connected via micro bumps
└────────────────────────────────┘     (~9 TB/s internal bandwidth)
│  via TSV (Through-Silicon Via) │
┌────────────────────────────────┐  ← CCD (7nm die)
│  8 cores + 32MB L3 native     │     
└────────────────────────────────┘

Total L3: 96MB per CCD
```

**Gaming impact:** In cache-sensitive games (CPU-limited scenarios), 3D V-Cache reduced cache misses by 30-50%, improving frame rates 15-25% with no frequency increase.

---

## 6. Infinity Fabric: The Interconnect

Infinity Fabric (IF) is AMD's proprietary on-package interconnect, derived from their Hypertransport predecessor.

**IF Properties:**
```
Generation | Use case          | Peak bandwidth
────────────────────────────────────────────────
IF (Zen 1) | CCX to CCX        | ~50 GB/s
IF (Zen 2) | CCD to IO die     | ~100 GB/s
IF (Zen 4) | CCD to IO die     | ~200 GB/s
GMI 3.0    | CPU to GPU (CDNA) | ~800 GB/s per die (MI300X)
```

**IF Clock = FCLK:** The Infinity Fabric frequency is programmable. For DDR4:
```
Ideal: FCLK = DRAM_frequency / 2
DDR4-3600 → FCLK = 1800 MHz (1:1 ratio, lowest latency)
DDR4-4000 → FCLK = 1800 MHz (1:2 ratio, decoupled — higher latency)
```

Overclocking FCLK to 2000 MHz on Zen 2/3 reduced memory latency by ~10 ns.

---

## 7. EPYC: Zen Scales to Servers

AMD's EPYC server CPUs demonstrate extreme chiplet scaling:

```
EPYC 9654 (Genoa, Zen 4) — 96 cores:
  12 CCDs × 8 cores = 96 cores
  12 CCDs × 32MB L3 = 384MB total L3
  1 IO die with 12 memory channels (DDR5-4800)
  → 384MB/s × 12 channels = 460 GB/s memory bandwidth
  
EPYC 9754 (Bergamo, Zen 4c — Cloud-native):
  16 CCDs × 8 Zen 4c cores = 128 cores
  Zen 4c = same ISA, physically smaller (more cores/mm²)
  Power-optimized for cloud workloads
```

---

## 8. Lessons for Architects

### Lesson 1: Die area budgeting matters
AMD's chiplet approach allowed them to use cutting-edge 7nm for cores (compute-critical) while using cheaper 12nm for IO (analog-tolerant). This cut cost by ~30% vs a monolithic design at the same process node.

### Lesson 2: Cache hierarchy is competitive differentiation
The unified 32MB L3 in Zen 3, and then 96MB 3D V-Cache, show that cache wins games. Memory latency hides behind large caches in consumer workloads. This is why AMD invested in physically stacking cache rather than just adding cores.

### Lesson 3: IPC improvements require frontend AND backend simultaneously
Zen 3's 19% IPC came from:
- Better branch predictor (frontend)
- Wider op cache (frontend)
- Unified L3 (memory access)
- Better load-store units (execution)
No single change gave 19%. Holistic improvement was required.

### Lesson 4: The NUMA problem scales down
Even at the consumer CPU level, cross-CCX and cross-CCD latencies created mini-NUMA effects. OS schedulers had to be updated to be "CCD-aware." Lesson: any time you partition a resource (cache, memory), you've created a non-uniform topology.

### Lesson 5: Process advantage compounds
Zen 2 at 7nm vs Intel's 14nm+++ (in 2019):
- More transistors per mm² → larger caches
- Lower power → higher turbo → more performance
- Process lead sustained through Zen 4 (5nm) vs Intel's 7 (10nm SuperFin)

---

## 9. Technical Exercises

**Easy:**
1. Calculate the yield advantage of AMD's chiplet approach vs a hypothetical monolithic 16-core die at 7nm. Assume die area: monolithic 400mm², CCD 74mm². Defect density: 0.05/mm². Use Poisson yield model.

2. A Zen 3 Ryzen 9 5950X has 2 CCDs × 32MB L3. Two threads on different CCDs are sharing a data structure. Estimate the L3 access latency for a cross-CCD cache hit vs a same-CCD hit.

**Medium:**
3. AMD's 3D V-Cache adds 64MB stacked SRAM at 9 TB/s internal bandwidth. A game has a working set of 64MB. Before V-Cache, 60% of accesses hit L3 (32MB) and 40% go to DRAM. After V-Cache (96MB L3), 95% hit L3. Calculate the AMAT improvement. (L3=40 cycles, DRAM=200 cycles)

4. An EPYC 9654 (96-core) has 12 memory channels at 4800 MT/s DDR5 (×8-bit bus). Calculate peak memory bandwidth and compare to L3 bandwidth (assume 200 GB/s per CCD × 12 CCDs).

**Hard:**
5. Explain why Zen's Infinity Fabric frequency (FCLK) matters for memory latency. A system runs DDR4-3600 with FCLK=1800 MHz (1:1 mode). If you enable DDR4-4200 but FCLK drops to 1800 MHz (1:2 decoupled mode), what is the latency tradeoff? Model memory access latency as: L_mem = L_controller + (bus_time) + (FCLK_penalty if decoupled).

---

## 10. Key Takeaways

```
✅ Chiplet design decouples process nodes by function (compute vs IO)
✅ Yield scales sub-linearly: 2× smaller die → much more than 2× better yield
✅ Unified cache (Zen 3) eliminated cross-CCX NUMA and boosted gaming ~15%
✅ 3D V-Cache demonstrated that vertical stacking is production-ready
✅ FCLK/UCLK coupling determines effective memory latency
✅ Even consumer CPUs exhibit NUMA effects — cache topology matters
✅ IPC improvements require frontend + backend + memory subsystem together
✅ Process node leadership is self-reinforcing: better yields → more revenue → better chips
```

---

## Further Reading

- AMD Zen 2 Microarchitecture White Paper (AMD official, 2019)  
- "Zen 3: A New Chapter" — AnandTech deep dive  
- Hot Chips 2019: "AMD Next Generation 'Zen 2' Core" presentation  
- ISSCC 2020: "A 7nm 8-Core 3.3GHz 64b x86-64 AMD Zen 2 CPU" paper  
- AMD EPYC 'Milan' (Zen 3) technical slides  
- Chips and Cheese: Zen 4 microarchitecture analysis  
