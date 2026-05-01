# 08 — System Architecture

> A production-grade deep-dive into how modern computer systems are built: multi-core scaling, NUMA, interconnects, PCIe topology, SoC design, chiplets, power delivery, thermal management, and server architecture. Real numbers throughout.

---

## Table of Contents

1. [Why Multiple Cores?](#1-why-multiple-cores)
2. [Limits of Single-Core Scaling](#2-limits-of-single-core-scaling)
3. [NUMA: Non-Uniform Memory Access](#3-numa-non-uniform-memory-access)
4. [CPU Interconnects](#4-cpu-interconnects)
5. [PCIe: Architecture, Generations, Topology](#5-pcie-architecture-generations-topology)
6. [SoC Design: Integrating Everything on One Die](#6-soc-design-integrating-everything-on-one-die)
7. [Chiplet Architecture](#7-chiplet-architecture)
8. [Memory Hierarchy in Multi-Socket Systems](#8-memory-hierarchy-in-multi-socket-systems)
9. [Power Delivery](#9-power-delivery)
10. [Thermal Management](#10-thermal-management)
11. [System Buses: I2C, SPI, UART, USB](#11-system-buses-i2c-spi-uart-usb)
12. [Server Architecture](#12-server-architecture)
13. [Reference Numbers Cheat Sheet](#13-reference-numbers-cheat-sheet)
14. [Exercises](#14-exercises)
15. [Key Takeaways](#15-key-takeaways)

---

## 1. Why Multiple Cores?

### The Frequency Wall (circa 2004)

For two decades (1971–2004), processor performance grew primarily by increasing clock frequency and IPC (Instructions Per Cycle). Clock speeds progressed:
- Intel 4004 (1971): 740 kHz
- Intel 486 (1989): 25–100 MHz
- Pentium 4 Prescott (2004): **3.8 GHz** — and then it stopped

**Why clock frequency plateaued**: Power consumption scales as:

```
P = α × C × V² × f

Where:
  α = activity factor (switching fraction)
  C = total capacitance
  V = supply voltage
  f = frequency

To double frequency, you must raise voltage (for timing margin).
Raising voltage increases P quadratically.
At ~3–4 GHz, CPU dies were approaching 100W → cooling became impractical.
```

The **Dennard Scaling** assumption (that transistor scaling reduces V proportionally to f, keeping power density constant) broke down around 90nm. Leakage current rose exponentially as gate oxides thinned below ~1.2nm.

### The Shift to Multi-Core

Instead of one core at 4 GHz (limited by thermal), architects switched to:
- **Two cores at 3 GHz** (each core slightly lower power, total performance higher)
- **Four cores at 2.5 GHz**
- **Many cores at moderate frequency**

**Amdahl's Law** sets the ceiling for multi-core speedup:

```
Speedup = 1 / (S + (1-S)/N)

S = serial fraction of the program
N = number of parallel processors

Example: S=0.1 (10% serial), N=64 cores:
Speedup = 1 / (0.1 + 0.9/64) = 1 / (0.1 + 0.014) = 8.8×

Even with infinite cores, max speedup = 1/S = 10×
```

**Gustafson's Law** (more optimistic): as N grows, problem size also grows, so serial fraction S decreases. For weak scaling (fixed work per processor), linear speedup is achievable.

### Modern Multi-Core Counts

| Processor | Cores | Year | Process |
|---|---|---|---|
| Intel Pentium D | 2 | 2005 | 90nm |
| Intel Core i7-920 | 4 | 2008 | 45nm |
| AMD Ryzen 9 5950X | 16 | 2020 | 7nm |
| AMD EPYC Genoa | 96 | 2022 | 5nm |
| Intel Xeon Max 9480 | 60 | 2023 | Intel 7 (10nm) |
| Apple M2 Ultra | 24 (8P+16E) | 2023 | TSMC N4P |
| AMD EPYC Turin | 192 | 2024 | TSMC N3P |

---

## 2. Limits of Single-Core Scaling

Even ignoring power, single-core performance hits multiple walls:

### ILP Wall

Out-of-order execution (OOO) extracts Instruction-Level Parallelism by finding independent instructions in a window. Increasing the window beyond ~200–400 instructions yields diminishing returns:

- Dependency chains limit parallelism regardless of window size
- Branch misprediction penalty grows with deeper pipelines
- Physical register file size and ports limit rename bandwidth

**Modern OOO width**: Fetch 4–6 instructions/cycle, execute on 8–12 functional units. Rarely sustains above 3–4 IPC on real code.

### Memory Latency Wall

DRAM latency has improved only ~2× since 1990 while clock speeds improved 1000×:

```
Memory access latency (approximate):
  L1 cache hit:   4 cycles  (~1.5 ns at 3 GHz)
  L2 cache hit:  12 cycles  (~4 ns)
  L3 cache hit:  40 cycles  (~13 ns)
  DRAM access:  200 cycles  (~65 ns)
  Remote NUMA:  400 cycles  (~130 ns)

A single cache miss to DRAM stalls the pipeline for 200 cycles.
A program with 10% cache miss rate on 100-cycle average ops:
  CPI ≈ 1 + 0.1 × 200 = 21 CPI → 20× slowdown
```

### Power Density Wall

```
Spatial power density:
  Core i9-13900K:     ~250 W / ~180 mm² die ≈ 1.4 W/mm²
  A100 GPU:           400 W / 826 mm² ≈ 0.48 W/mm²
  State-of-the-art:   ~2 W/mm² peak practical density

Above ~3 W/mm², standard air cooling fails.
Above ~1 W/mm², forced liquid cooling needed for sustained load.
```

---

## 3. NUMA: Non-Uniform Memory Access

### Problem: UMA Doesn't Scale

In a **Uniform Memory Access (UMA)** system, all processors share a single memory bus:

```
UMA (legacy SMP):
  CPU0 ──┐
  CPU1 ──┤
  CPU2 ──┤── [Shared Bus] ── [Memory Controller] ── DRAM
  CPU3 ──┘

Problem: memory bus is serialized. Adding more CPUs doesn't add bandwidth.
N CPUs share 1 bus: per-CPU bandwidth = Total_BW / N.
At 4+ sockets, bus contention makes scaling negative.
```

### NUMA Solution

Each processor socket has its **own memory controller** and local DRAM. Remote access goes through the CPU-to-CPU interconnect:

```
Dual-Socket NUMA System:

Socket 0                          Socket 1
┌─────────────────────┐           ┌─────────────────────┐
│  CPU0  │  CPU1      │           │  CPU2  │  CPU3      │
│  CPU4  │  CPU5      │           │  CPU6  │  CPU7      │
│         ...         │           │         ...         │
│  LLC (Last-Level)   │           │  LLC (Last-Level)   │
│      Cache          │           │      Cache          │
│  Memory Controller  │◄─────────►│  Memory Controller  │
│   (Local DRAM)      │  QPI/UPI  │   (Local DRAM)      │
│  DIMM0..DIMM7       │  ~80 GB/s │  DIMM0..DIMM7       │
└─────────────────────┘           └─────────────────────┘
        │                                   │
     Local DRAM                         Local DRAM
   ~150 GB/s BW                       ~150 GB/s BW
```

### NUMA Latency Numbers

For a typical dual-socket Intel Xeon server (Ice Lake):

| Access type | Latency | Bandwidth |
|---|---|---|
| L1 hit | 4 cycles (~1.4 ns) | ~3 TB/s (all cores) |
| L2 hit | 13 cycles (~4.5 ns) | ~1 TB/s |
| L3 hit | 40 cycles (~14 ns) | ~500 GB/s |
| Local DRAM | 70–90 ns | ~204 GB/s (8 ch × DDR4-3200) |
| Remote NUMA (1 hop) | 130–140 ns | ~80 GB/s (QPI limit) |
| Remote NUMA (2 hops, 4-socket) | 250+ ns | ~40 GB/s |

**NUMA penalty**: remote memory is ~2× slower latency and 2–3× less bandwidth than local.

### NUMA Topology: numactl

Linux `numactl` tool controls NUMA affinity:

```bash
# Show system NUMA topology
numactl --hardware

# Output on dual-socket system:
# available: 2 nodes (0-1)
# node 0 cpus: 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15
# node 0 size: 128139 MB
# node 0 free: 118742 MB
# node 1 cpus: 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31
# node 1 size: 128510 MB
# node 1 free: 121050 MB
# node distances:
#   node   0   1
#     0:  10  21
#     1:  21  10

# Pin a process to NUMA node 0 (local memory only):
numactl --cpunodebind=0 --membind=0 ./my_program

# Interleave memory across all nodes (better throughput for bandwidth-hungry apps):
numactl --interleave=all ./my_program
```

### NUMA-Aware Programming

```c
// Linux NUMA API
#include <numa.h>

// Allocate memory local to NUMA node 0
void *buf = numa_alloc_onnode(size, 0);

// Check which node a virtual address maps to
int node;
move_pages(0, 1, &addr, NULL, &node, 0);

// Set memory policy for current thread
struct bitmask *mask = numa_allocate_nodemask();
numa_bitmask_setbit(mask, 0);  // prefer node 0
set_mempolicy(MPOL_PREFERRED, mask->maskp, mask->size + 1);
```

**NUMA pitfalls**:
- Thread migrates to another socket → now accessing "local" memory that is actually remote
- `mmap()/malloc()` without affinity defaults to first-touch → whichever CPU faults the page first owns it
- **First-touch policy**: pre-fault pages from the thread that will use them (OpenMP `#pragma omp parallel for` + initialization loop)
- NUMA imbalance shows up as high `node_load` in `perf stat` or `numastat`

---

## 4. CPU Interconnects

### Front Side Bus (FSB) — Legacy

Intel's original CPU-to-chipset interconnect (1995–2008):

```
[CPU] ─── FSB (shared bus) ─── [North Bridge] ─── DRAM
                                      │
                                 [South Bridge] ─── PCIe, SATA, USB
```

- Shared bus: one transaction at a time, all CPUs and chipset on same electrical bus
- Max bandwidth: ~12.8 GB/s (FSB 1600)
- Fatal flaw for SMP: adding CPUs divides available bandwidth. 4-socket FSB systems were barely viable.

### HyperTransport (AMD, 2003–2017)

Point-to-point, not shared bus. Each CPU connects directly to each neighbor:

```
4-Socket HyperTransport:
[CPU0] ─── HT ─── [CPU1]
  │                  │
  HT                 HT
  │                  │
[CPU2] ─── HT ─── [CPU3]

Each link: 16-bit × 2 (DDR) × up to 3.2 GHz = ~25.6 GB/s unidirectional
```

- Eliminated chipset bottleneck for CPU-to-CPU traffic
- NUMA latency becomes topology-dependent (how many hops between CPUs)
- Replaced by Infinity Fabric in Zen architecture

### Intel QPI / UPI

**QuickPath Interconnect (QPI)** replaced FSB in Nehalem (2008). **UltraPath Interconnect (UPI)** is the current variant (Skylake-SP, 2017+):

```
Dual-socket Intel UPI topology:
[Socket 0] ══UPI══ [Socket 1]
  (2–3 UPI links per socket pair)

UPI 3.0 (Ice Lake SP): 16 GT/s per direction, 24-byte flit width
  Unidirectional: 16 GT/s × 24B / 8b = ~48 GB/s per link
  2 links: ~96 GB/s bidirectional between sockets
```

**QPI vs UPI**:

| Version | Generation | Speed | BW per link |
|---|---|---|---|
| QPI | Nehalem (2008) | 6.4 GT/s | ~25 GB/s |
| QPI 2.0 | Sandy Bridge (2011) | 8.0 GT/s | ~32 GB/s |
| UPI 1.0 | Skylake-SP (2017) | 10.4 GT/s | ~41 GB/s |
| UPI 2.0 | Ice Lake SP (2021) | 11.2 GT/s | ~45 GB/s |
| UPI 3.0 | Sapphire Rapids (2023) | 16 GT/s | ~64 GB/s |

### AMD Infinity Fabric

AMD's proprietary interconnect used in Zen architecture (2017+):

```
EPYC Multi-Socket (Rome, Milan, Genoa):
                 Inter-socket Infinity Fabric
[Socket 0] ══════════════ xGMI ══════════════ [Socket 1]

xGMI (Global Memory Interconnect):
  Milan: 3 links × 2 × 16 GT/s × 2B/16b = ~192 GB/s bidirectional total
  Genoa: 3 links × 2 × 32 GT/s × 2B/16b = ~384 GB/s bidirectional total
```

**Intra-socket Infinity Fabric** (within one socket, connecting chiplets):
```
EPYC Genoa (96-core, 12 CCD chiplets):
┌────────────────────────────────────────────┐
│  CCD0 ─── IF ──┐                           │
│  CCD1 ─── IF ──┤                           │
│  CCD2 ─── IF ──┤                           │
│  CCD3 ─── IF ──┤                           │
│  CCD4 ─── IF ──┼── Infinity Fabric ── IOD  │  (IOD = I/O Die)
│  CCD5 ─── IF ──┤     cross-bar             │
│  CCD6 ─── IF ──┤                           │
│  CCD7 ─── IF ──┤                           │
│  ...            │                           │
└────────────────────────────────────────────┘
  IOD contains: memory controllers, PCIe, UMC, xGMI logic
  CCD = Core Chiplet Die (8 cores + L3)
```

### CXL: Compute Express Link

**CXL** is an open standard (v1.0 in 2019, v3.0 in 2022) built on top of PCIe 5.0 electrical. It adds coherency protocols that PCIe lacks:

```
CXL Protocol Stack:
┌──────────────────────────────────────┐
│  CXL.mem   │  CXL.cache │  CXL.io   │  ← CXL logical protocols
├──────────────────────────────────────┤
│         PCIe 5.0 Physical Layer      │  ← 32 GT/s per lane
└──────────────────────────────────────┘
```

**Three sub-protocols**:
- **CXL.io**: Standard PCIe I/O (device enumeration, DMA, interrupt)
- **CXL.cache**: Device can cache host memory (GPU/accelerator coherent with CPU cache)
- **CXL.mem**: CPU can access device memory as regular byte-addressable memory (memory expanders)

**CXL use cases**:
```
CXL Memory Expander:
  CPU ──── CXL ──── 256 GB HBM module (or DRAM)
  CPU sees the 256 GB as regular physical address space (Type 3 device)
  Latency: ~170–250 ns (vs 70–90 ns local DDR)
  BW: ~64 GB/s (PCIe 5.0 x16 = 64 GB/s per direction)

CXL GPU (Type 2):
  CPU ──── CXL ──── GPU
  GPU's VRAM is directly accessible by CPU with cache coherency
  Eliminates need for explicit cudaMemcpy / explicit host-device sync
```

**CXL 3.0 additions**: multi-tier CXL switching (memory pools shared across multiple CPUs), back-invalidation from memory device, fabric attachment for memory disaggregation.

---

## 5. PCIe: Architecture, Generations, Topology

### Lane Architecture

PCIe is a **serial, point-to-point, full-duplex** interconnect. Each lane is two differential pairs (Tx and Rx):

```
One PCIe lane (physical):
  Host ─── Tx+ / Tx- ───────────────► Device
  Host ◄─── Rx+ / Rx- ─────────────── Device

  Differential pair: signal = V(+) - V(-)
  Noise immunity: common-mode noise cancels out
```

Slots use multiple lanes in parallel: x1, x4, x8, x16 (16 lanes = highest bandwidth).

### PCIe Generations

| Gen | Raw rate | Encoding | Effective BW (x16) | Year |
|---|---|---|---|---|
| PCIe 1.0 | 2.5 GT/s | 8b/10b (20% overhead) | 4 GB/s | 2003 |
| PCIe 2.0 | 5.0 GT/s | 8b/10b | 8 GB/s | 2007 |
| PCIe 3.0 | 8.0 GT/s | 128b/130b (~1.5% overhead) | 15.75 GB/s | 2010 |
| PCIe 4.0 | 16.0 GT/s | 128b/130b | 31.5 GB/s | 2017 |
| PCIe 5.0 | 32.0 GT/s | 128b/130b | 63 GB/s | 2022 |
| PCIe 6.0 | 64.0 GT/s | FLIT/PAM4 | 126 GB/s | 2022 spec |

**Encoding explained**:
```
8b/10b (PCIe 1/2): Every 8 bits of data sent as 10 bits on wire.
  Overhead: 20%.  Benefit: guaranteed transitions for clock recovery.

128b/130b (PCIe 3+): Every 128 bits of data sent as 130 bits.
  Overhead: 1.5%.  Much more efficient.
  
PAM4 (PCIe 6): 4-level signaling encodes 2 bits per symbol.
  Each PCIe 6.0 lane carries 2× the bit rate vs PCIe 5.0.
```

### PCIe Topology

```
Full PCIe Tree (Server motherboard):

                      ┌─────────────────┐
                      │   CPU (Root     │
                      │   Complex)      │
                      └────────┬────────┘
           ┌──────────┬────────┴────────┬──────────┐
           │          │                 │          │
        x16 GPU    x16 GPU          x8 NIC     PCIe Switch
                                                   │
                                         ┌─────────┴─────────┐
                                         │                   │
                                      x4 NVMe             x4 NVMe
                                      (SSD)               (SSD)

Root Complex: PCIe logic embedded in CPU die (or chipset/IOD).
Endpoint: leaf device (GPU, NIC, NVMe, FPGA).
Switch: PCIe fanout device (upstream one port, downstream many ports).
Bridge: PCIe-to-PCIe, different domains.
```

### PCIe Bifurcation

A physical x16 slot can be electrically split:

```
Physical x16 slot with bifurcation:
  ┌──────────────────────────────────────┐
  │  Lanes 0–15 (physical x16 slot)      │
  │                                      │
  │  Mode A (no bifurcation): x16        │  1 device at x16
  │  Mode B (x8+x8):    x8  │  x8        │  2 devices at x8
  │  Mode C (x8+x4+x4): x8  │x4│ x4      │  3 devices
  │  Mode D (x4×4):    x4│x4│x4│x4       │  4 devices (M.2 quad)
  └──────────────────────────────────────┘

Bifurcation set in BIOS/UEFI PCIe lane configuration.
Physical x16 connector can host a PLX/Broadcom PCIe switch or a quad-M.2 card.
```

### Transaction Layer Packets (TLPs)

```
PCIe TLP structure:
┌────────────────────────────────────────────────────┐
│ Header (3 or 4 DWORDs = 12 or 16 bytes)            │
│  - TLP Type: Memory Read, Memory Write, Completion │
│  - Address (32-bit or 64-bit)                      │
│  - Length (in DWORDs, max 1024 DWORDs = 4 KB)      │
├────────────────────────────────────────────────────┤
│ Data Payload (0 to 4096 bytes)                     │
├────────────────────────────────────────────────────┤
│ ECRC (optional end-to-end CRC)                     │
└────────────────────────────────────────────────────┘

Max payload size (MPS): negotiated during link training, typically 256B or 512B.
Max read request size (MRRS): how large a read the requester can issue.
```

### PCIe Power States

| State | Description | Exit latency |
|---|---|---|
| L0 | Active, full speed | 0 |
| L0s | Low-power standby (partial) | ~100 ns |
| L1 | Low-power idle | ~2–4 µs |
| L1.1 / L1.2 | ASPM sub-states (deeper sleep) | ~10–40 µs |
| L2 | Power-removed, Aux only | ~100 ms |
| L3 | Off | (reboot needed) |

---

## 6. SoC Design: Integrating Everything on One Die

### What is an SoC?

A **System-on-Chip (SoC)** integrates all major system components onto a single die (or tightly coupled chiplet package), sharing one fabrication process, one package, and often one unified memory pool.

**Traditional platform vs SoC**:
```
Traditional Desktop Platform:           Apple M3 SoC:
  [CPU Die] ─── PCIe ─── [GPU]          ┌────────────────────────────────┐
  [CPU Die] ─── DMI ─── [Chipset]       │  P-cores (4×) + E-cores (4×)  │
  [Chipset] ─── PCIe ─── [NVMe]         │  GPU (10 cores)                │
  [Chipset] ─── USB/SATA ─── [Storage]  │  Neural Engine (18 TOPS)       │
  [CPU] ─── DMI ─── Chipset ─── DRAM   │  ISP, Media Engine             │
  Each link: latency + bandwidth penalty │  Memory Controller             │
  PCIe GPU: ~2 µs latency, 64 GB/s      │  Unified Memory (LPDDR5)       │
                                         └────────────────────────────────┘
                                          All on one 3nm TSMC die
                                          Zero-copy between CPU/GPU/ANE
```

### Apple M-Series: SoC Case Study

Apple M-series chips represent the most commercially successful SoC integration in desktop/laptop history.

**M3 Die Layout (conceptual)**:
```
┌──────────────────────────────────────────────────────────────┐
│                     Apple M3 (3nm TSMC)                      │
│                                                              │
│  ┌───────────┐  ┌───────────┐  ┌────────────────────────┐  │
│  │ P-Core 0  │  │ P-Core 1  │  │                        │  │
│  │ P-Core 2  │  │ P-Core 3  │  │    GPU Cluster         │  │
│  │(Firestorm)│  │(Firestorm)│  │   (10 cores, FP32,     │  │
│  └───────────┘  └───────────┘  │    ray tracing,        │  │
│  ┌───────────┐  ┌───────────┐  │    mesh shading)       │  │
│  │ E-Core 0  │  │ E-Core 1  │  │                        │  │
│  │ E-Core 2  │  │ E-Core 3  │  └────────────────────────┘  │
│  │(Icestorm) │  │(Icestorm) │                               │
│  └───────────┘  └───────────┘  ┌────────────────────────┐  │
│                                 │    Neural Engine       │  │
│  ┌─────────────────────────┐   │    (18 TOPS)           │  │
│  │     Shared L2 Cache     │   └────────────────────────┘  │
│  │  (16 MB GPU + 8 MB CPU) │                               │
│  └─────────────────────────┘   ┌────────────────────────┐  │
│                                 │  ISP / Media Engine    │  │
│  ┌─────────────────────────┐   │  (H.264/H.265/AV1)    │  │
│  │   Memory Controller     │   └────────────────────────┘  │
│  │   (LPDDR5 interface)    │                               │
│  └─────────────────────────┘                               │
└──────────────────────────────────────────────────────────────┘
                    │
            LPDDR5X (on package)
         Up to 24 GB, 100 GB/s
```

**M3 Max** (two CPU dies connected via Apple Fabric):
- 14 P-cores + 2 E-cores
- 40-core GPU
- 18 TOPS ANE
- 400 GB/s unified memory bandwidth (LPDDR5X)
- Up to 128 GB unified memory

**Why unified memory matters**:
- GPU framebuffer is same DRAM as CPU heap — no `memcpy` for zero-copy operations
- ANE can consume GPU output without copy
- All agents see same cache coherency domain
- Bandwidth shared: GPU workload contends with CPU for DRAM bandwidth

### ISP (Image Signal Processor)

On-die ISP handles:
- RAW sensor data → debayer → demosaic → noise reduction → HDR tone mapping
- Hardware-accelerated at 4K/8K 60fps without CPU involvement
- A17 Pro ISP: 4K 60fps ProRes video capture with hardware encode simultaneously

---

## 7. Chiplet Architecture

### Why Chiplets?

**Monolithic die**: all functionality on one large silicon die.

**Problem**: yield drops exponentially with die area:
```
Yield = (1 + (Defect_Density × Die_Area) / α)^(-α)

Defect density (leading node): ~0.1 defects/cm²
α (process complexity): ~2–4

For a 400 mm² die at 0.1 defects/cm²:
  Yield ≈ (1 + 0.1 × 4 / 2)^(-2) = (1 + 0.2)^(-2) = 0.69 = 69%

For an 800 mm² die:
  Yield ≈ (1 + 0.1 × 8 / 2)^(-2) = (1 + 0.4)^(-2) = 0.51 = 51%

31% fewer working dies per wafer — massive cost increase.
```

**Solution**: split one large die into multiple smaller chiplets. Each small chiplet has higher yield. Combine via advanced packaging.

### AMD MCM (Multi-Chip Module) — EPYC

```
AMD EPYC Genoa (96-core, Zen 4):

Chiplets on package:
  12× CCD (Core Chiplet Die):   5nm TSMC, 8 cores + 32 MB L3 each
   1× IOD (I/O Die):            6nm TSMC, memory ctrl, PCIe, xGMI

┌──────────────────────────────────────────────────────────┐
│              EPYC Genoa Package (package substrate)      │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐                       │
│  │CCD 0│ │CCD 1│ │CCD 2│ │CCD 3│                       │
│  └──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘                       │
│     └───────┴───────┴───────┴──────── Infinity Fabric ──┐│
│                                                          ││
│            ┌──────────────────────┐                      ││
│            │         IOD          │◄─────────────────────┘│
│            │  12× DDR5 channels   │                       │
│            │  160 PCIe 5.0 lanes  │                       │
│            │  3× xGMI links       │                       │
│            └──────────────────────┘                       │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐                       │
│  │CCD 4│ │CCD 5│ │CCD 6│ │CCD 7│                       │
│  └─────┘ └─────┘ └─────┘ └─────┘                       │
└──────────────────────────────────────────────────────────┘
```

**Cost advantage**: CCDs use expensive 5nm only where needed (compute). IOD uses cheaper 6nm for I/O logic. Mix-and-match.

### Intel EMIB (Embedded Multi-Die Interconnect Bridge)

Intel's alternative to TSV-based interposers. EMIB is a small silicon bridge **embedded in the package substrate**, providing high-density interconnect only where two adjacent dies need to communicate:

```
Intel EMIB:

Package substrate (organic, cheap):
  ┌──────────────────────────────────┐
  │  [Die A]         [Die B]         │
  │     │     EMIB     │             │
  │     └──── ████ ────┘             │  ← EMIB (tiny silicon bridge)
  │                                  │     embedded in substrate
  │     (other die connections via   │     ~55 µm bump pitch
  │      standard C4 bumps on sub)   │     1 Tb/s+ bandwidth
  └──────────────────────────────────┘

vs TSV Interposer:
  [Die A] [Die B]
  └───────┴────── on full silicon interposer
                  Very high density everywhere (expensive)
                  EMIB: only bridge where needed (cheaper)
```

**Intel Ponte Vecchio (GPU, 2022)**: 47 tiles, EMIB + Foveros stacking. Die-to-die bandwidth: 8 TB/s using EMIB bridges.

### Intel Foveros (3D Stacking)

Foveros stacks logic dies vertically with Through-Silicon Vias (TSVs) at fine pitch:
- Top die: compute tiles
- Bottom die: base die (I/O, memory ctrl)
- TSV pitch: ~10 µm (vs 100+ µm for PCIe bumps)
- Bandwidth: ~100 GB/s per mm² of interface area

```
Foveros 3D stack cross-section:
  ┌────────────────────┐  ← Top die (CPU compute cores)
  │    Core Tile       │
  └────────┬───────────┘
           │ TSV (1–10 µm pitch)
  ┌────────┴───────────┐  ← Base die (cache, I/O, memory ctrl)
  │    Base Die        │
  └────────────────────┘
           │ C4 bumps (~100 µm pitch)
  [Package substrate]
```

**Intel Meteor Lake (2023)**: 4 tiles (Compute, SoC, GPU, I/O) joined by Foveros Direct (direct copper-copper bonding, no solder).

---

## 8. Memory Hierarchy in Multi-Socket Systems

### Four-Socket Topology

```
4-Socket NUMA topology (Intel Xeon Scalable, full mesh UPI):

  [Socket 0] ═══ UPI ═══ [Socket 1]
      ║                       ║
     UPI                     UPI
      ║                       ║
  [Socket 2] ═══ UPI ═══ [Socket 3]

  Also: Socket 0 ↔ Socket 3 (diagonal), Socket 1 ↔ Socket 2 (diagonal)
  = Full mesh: every socket connects to every other (6 total UPI pairs)
  
  4-socket UPI latency: 2 hops max (adjacent sockets), 1 hop (direct)
```

**NUMA distances** (Linux ACPI SLIT table values, 10 = local):

| | Socket 0 | Socket 1 | Socket 2 | Socket 3 |
|---|---|---|---|---|
| Socket 0 | 10 | 21 | 21 | 31 |
| Socket 1 | 21 | 10 | 31 | 21 |
| Socket 2 | 21 | 31 | 10 | 21 |
| Socket 3 | 31 | 21 | 21 | 10 |

Diagonal access (31) = 3 hops, ~3× DRAM latency penalty.

### Memory Interleaving

**Goal**: distribute memory requests evenly across multiple memory channels to maximize aggregate bandwidth.

```
Interleaved addressing (channel striping):

  Physical Address Space:
  0x000 → Channel 0, DIMM 0, Row 0
  0x040 → Channel 1, DIMM 0, Row 0
  0x080 → Channel 2, DIMM 0, Row 0
  0x0C0 → Channel 3, DIMM 0, Row 0
  0x100 → Channel 0, DIMM 0, Row 0  (wraps to channel 0)
  
  Cache line (64B) maps to one channel.
  Sequential accesses stripe across channels → all channels active.
  
Intel Ice Lake Xeon: 8 memory channels × DDR4-3200 × 8 B/transfer = 204 GB/s
AMD EPYC Genoa:     12 memory channels × DDR5-4800 × 8 B/transfer = 460 GB/s
```

### Sub-NUMA Clustering (SNC)

Modern Intel Xeons support **Sub-NUMA Clustering (SNC)**: divide one socket into 2 or 4 NUMA nodes, each with a subset of cores and memory channels:

```
Socket 0 with SNC-2:
  ┌─────────────────────────────────────┐
  │  NUMA Node 0         NUMA Node 1   │
  │  Cores 0–27         Cores 28–55   │
  │  Channels 0–3       Channels 4–7  │
  │  Local DRAM: 0–3    Local DRAM: 4–7│
  └─────────────────────────────────────┘

Benefit: local memory latency drops from 90 ns → 75 ns (fewer memory controller hops)
Drawback: programs must be NUMA-aware at sub-socket granularity
```

---

## 9. Power Delivery

### Voltage Regulator Modules (VRMs)

CPU cores require tight voltage regulation: ±1% tolerance on 1.0–1.2V supply. A VRM converts the motherboard's 12V or 48V rail to CPU Vcore using a **buck converter** (switching regulator):

```
VRM Buck Converter (one phase):
  12V in ──┤ High-side FET ├──── L (inductor) ──── Vcore out
            │              │         │
            │  Low-side FET│         │
            └──────────────┘         C (capacitor)
                 │
               GND

PWM signal switches FETs at ~300–600 kHz.
Duty cycle D = Vout / Vin.  For 1.0V from 12V: D = 8.3%.
Multiple phases interleaved to reduce ripple and share current.
```

**Multi-phase VRM**: Modern CPUs use 16–24 phases (e.g., Intel 13th Gen with 24-phase VRM). Each phase handles ~50A. Total: 1200A at 1V = 1200W capability.

**48V power delivery (server/data center)**: CPU receives 48V bus, on-package VRM (IMVP, SVID, or PMBus) converts to Vcore on the motherboard. Reduces copper losses: P_loss = I² × R, so 4× higher voltage = 1/4 the current = 1/16 the resistive loss in traces.

### Power Terminology

| Term | Definition | Example |
|---|---|---|
| TDP | Thermal Design Power — long-term sustained power the cooler must handle | i9-13900K: 253 W |
| PBP | Processor Base Power — power at base (guaranteed) frequency | i9-13900K: 125 W |
| MTP | Maximum Turbo Power — short-burst power budget (seconds) | i9-13900K: 253 W |
| PPT | Package Power Tracking (AMD) — instantaneous package power limit | EPYC: 400 W |
| cTDP | Configurable TDP — BIOS-adjustable lower limit for thermally constrained systems | 65 W mode |

### CPU Power States

**C-states** (idle states — core clock-gated or power-gated):

| State | Description | Exit latency | Power savings |
|---|---|---|---|
| C0 | Active execution | 0 | 0% |
| C1/C1E | Halt (HALT instruction), clock gating | ~1 µs | ~10% |
| C3 | Sleep, caches flushed to LLC | ~30 µs | ~40% |
| C6 | Power-gate core (save state to LLC) | ~100 µs | ~80% |
| C7 | Power-gate + LLC partially flushed | ~200 µs | ~90% |
| C10 | Deepest sleep, PLL off, voltage reduced | ~5 ms | ~99% |

**P-states** (performance states — frequency/voltage scaling while active):

```
DVFS (Dynamic Voltage and Frequency Scaling):

P0 (max turbo):  4.8 GHz @ 1.25V = 1.25³ × proportional_cap ≈ high power
P1 (base):       3.2 GHz @ 1.05V
P2 (efficiency): 2.0 GHz @ 0.85V
...

Power ∝ V² × f, so:
  Reducing f by 1/2 and V by ~1/√2: Power ≈ (1/√2)² × (1/2) = 1/4 of P0

Linux CPUfreq governors control P-state selection:
  performance: always P0
  powersave: lowest feasible P-state
  schedutil: P-state proportional to CPU utilization
```

---

## 10. Thermal Management

### Heat Path

```
Heat flow from junction to ambient:

[Silicon Junction] → [TIM1] → [IHS] → [TIM2] → [Heatsink] → [Air/Liquid]

Each interface has a thermal resistance R_θ (°C/W):
  R_θ junction-to-case (θJC):  ~0.1 °C/W (direct die contact)
  R_θ TIM1 (thermal paste):    ~0.05–0.2 °C/W (depends on quality)
  R_θ IHS-to-heatsink:         ~0.1–0.2 °C/W
  R_θ heatsink-to-air:         ~0.2–0.5 °C/W (air cooling)
  R_θ heatsink-to-water:       ~0.05–0.1 °C/W (liquid cooling)

T_junction = T_ambient + P × (R_θJC + R_θTIM + R_θHS)

Example (240W CPU, 25°C ambient, air cooling):
  T_j = 25 + 240 × (0.1 + 0.15 + 0.35) = 25 + 240 × 0.6 = 169°C  ← TOO HOT
  
  With better air cooler (R_θHS = 0.2 °C/W):
  T_j = 25 + 240 × 0.55 = 157°C  ← Still too hot
  
  High-end tower cooler (R_θHS = 0.1 °C/W):
  T_j = 25 + 240 × 0.35 = 109°C  ← Just under Tj_max (105–110°C typical)
```

### Thermal Interface Materials (TIM)

| TIM Type | Thermal conductivity | Application |
|---|---|---|
| Standard thermal paste (TIM2) | 6–12 W/m·K | Heatsink mounting |
| High-end paste (Conductonaut-like) | 13–15 W/m·K | Enthusiast air/liquid cooling |
| Liquid metal (Galinstan-based) | 30–80 W/m·K | Direct die, delidded CPUs |
| Indium foil | 80 W/m·K | Server CPUs, direct contact |
| Thermal pad | 3–10 W/m·K | M.2 SSDs, VRMs |

**IHS (Integrated Heat Spreader)**: copper lid soldered or TIM'd to the die. Redistributes heat from small die hotspot to larger contact area for the heatsink. Delidding removes IHS and applies liquid metal directly — reduces T_j by 15–30°C for i9/Ryzen parts.

### Cooling Technologies

```
Air Cooling (tower cooler):
  [Die] → TIM → IHS → TIM → Copper/Aluminum heatsink → Heatpipes → Fins → Fan
  
  Heatpipes: evaporative cooling. Fluid vaporizes at hot end, condenses at cool end.
  Best consumer air: 250–280 W TDP (Noctua NH-D15, 280 W rated)
  
Liquid Cooling (AIO):
  [Die] → TIM → IHS → Cold plate → Pump → Radiator → Fan → (back to pump)
  360mm radiator AIO: 350–450 W capable
  
Direct Liquid Cooling (server):
  Coolant flows through manifold directly on CPU package
  CDU (Coolant Distribution Unit) handles building integration
  1000+ W per node possible

Immersion Cooling:
  Servers submerged in dielectric fluid (mineral oil or 3M Novec)
  Extremely high heat capacity, no fans needed
  Used in HPC and hyperscale data centers for >1 kW per node
```

### Thermal Throttling

When T_junction exceeds `Tj_max` (typically 100–105°C for consumer, 95°C for server):

1. **PL2 timeout**: after `tau_RL` seconds at MTP/PL2, CPU reduces to PBP/PL1
2. **PROCHOT**: thermal protection signal, reduces frequency by ~50 MHz steps until temperature drops
3. **Emergency throttle**: if temperature exceeds hard limit (e.g., 110°C), drops to minimum frequency regardless
4. **Thermal shutdown**: silicon protection circuit (TJ Emergency) triggers at ~125°C — CPU powers off

```
Throttling timeline (Intel):
  0s:    Burst begins, P=MTP (253W), f=5.8 GHz
  28s:   PL2 tau_RL timeout, CPU clamps to PL1 (125W), f drops to ~4.5 GHz
  120s:  Sustained thermal: if T_j > 100°C, PROCHOT → f drops further
  
  Symptom: task manager shows 100% CPU but low MHz — "thermal throttle"
  Diagnosis: monitor with HWInfo64 (Windows), turbostat (Linux)
```

---

## 11. System Buses: I2C, SPI, UART, USB

### I2C (Inter-Integrated Circuit)

**Purpose**: short-distance, low-speed communication between chips on a PCB (sensors, EEPROMs, PMICs).

```
I2C Bus topology (multi-master, multi-slave):
  
  SDA (data)  ────┬────┬────┬────
  SCL (clock) ────┘    │    │
  VCC ─ 4.7kΩ ──────────    │
                           devices
  
  Two wires: SDA (bidirectional data), SCL (clock from master)
  Speeds: Standard (100 kb/s), Fast (400 kb/s), Fast+ (1 Mb/s), HS (3.4 Mb/s)
  Addressing: 7-bit (128 addresses) or 10-bit (1024 addresses)

Transaction (write 1 byte to register):
  [START] [7-bit addr][W=0] [ACK] [reg_addr] [ACK] [data] [ACK] [STOP]
  
Use cases on a motherboard: temperature sensors (TMP100), VRM (INA219 current monitor),
  fan controller, EEPROM (SPD on DIMMs), RTC (real-time clock)
```

### SPI (Serial Peripheral Interface)

**Purpose**: faster than I2C, full-duplex, used for flash memory, ADCs, display controllers.

```
SPI (4-wire):
  Master:  SCLK (clock) ────────────────────► Slave
  Master:  MOSI (data out) ─────────────────► Slave
  Slave:   MISO (data in) ◄───────────────── Slave
  Master:  CS̄  (chip select, active low) ───► Slave

  No addressing — separate CS line per device.
  Full duplex: MOSI and MISO simultaneously active.
  Speeds: 1 MHz to 100+ MHz (depends on device and trace length)
  
Modes (CPOL/CPHA define clock polarity/phase):
  Mode 0 (CPOL=0, CPHA=0): most common, sample on rising edge
  Mode 3 (CPOL=1, CPHA=1): sample on falling edge

Use cases: BIOS flash (SPI NOR flash), BMC (Baseboard Management Controller),
  touchscreen controller, high-speed ADC/DAC
```

### UART (Universal Asynchronous Receiver-Transmitter)

**Purpose**: simple two-wire serial, no clock, asynchronous — used for debug consoles, serial terminals.

```
UART:
  TX ──────────────────────────────────► RX (other device)
  RX ◄──────────────────────────────── TX (other device)
  GND ─────────────────────────────── GND

Frame (8N1 = most common):
  [START][D0][D1][D2][D3][D4][D5][D6][D7][STOP]
  
  START: 1 bit low, signals beginning of frame
  Data: 8 bits LSB first
  STOP: 1 bit high
  
  Baud rate: 9600, 115200, 921600, 4000000 (4 Mbaud)
  At 115200 baud: 115200/10 = 11,520 bytes/sec usable

Use cases: serial console (IPMI/BMC → host, U-Boot → terminal),
  GNSS modules, Bluetooth (HCI UART), embedded debug output
```

### USB Internals

USB is a tiered, host-controlled, differential serial bus with enumeration and plug-and-play:

```
USB topology:
  Host Controller (xHCI) → Root Hub → Hub → Device
                                     → Hub → Device → Device

USB speeds:
  USB 1.1:  12 Mb/s  (Full Speed) — differential, NRZI encoding
  USB 2.0: 480 Mb/s  (High Speed) — same 2 wires (D+/D-)
  USB 3.2 Gen1: 5 Gb/s   — adds SuperSpeed (3rd pair, 8b/10b)
  USB 3.2 Gen2: 10 Gb/s  — 128b/132b encoding
  USB 3.2 Gen2×2: 20 Gb/s — 2 SuperSpeed lanes
  USB4 Gen3×2: 40 Gb/s   — based on Thunderbolt 3 protocol
  USB4 v2 Gen4×2: 80 Gb/s — PCIe tunneling + DisplayPort 2.1

USB-C Physical Layer:
  CC1, CC2: configuration channel — detect orientation, negotiation
  D+, D-: USB 2.0 (legacy)
  TX1+/TX1-: SuperSpeed transmit pair 1
  RX1+/RX1-: SuperSpeed receive pair 1
  TX2+/TX2-: SuperSpeed transmit pair 2  (for Gen2×2)
  RX2+/RX2-: SuperSpeed receive pair 2
  VBUS: 5V–20V (USB-PD), up to 5A = 100W (EPR: 240W)
```

---

## 12. Server Architecture

### Dual-Socket Server

```
Dual-Socket 2U Server (Simplified):

  ┌────────────────────────────────────────────────────────────────┐
  │                    Server Motherboard (2U)                     │
  │                                                                │
  │  ┌─────────────────┐              ┌─────────────────┐         │
  │  │   Socket 0      │              │   Socket 1      │         │
  │  │  (32-core Xeon) │◄───UPI×3────►│  (32-core Xeon) │         │
  │  │  8ch DDR5       │              │  8ch DDR5       │         │
  │  └────────┬────────┘              └────────┬────────┘         │
  │           │                               │                   │
  │    ┌──────┴──────────────────────────┐    │                   │
  │    │     PCIe 5.0 x16               │    │PCIe x16           │
  │    │     [GPU / NIC / FPGA slot]    │    │[GPU slot]         │
  │    └─────────────────────────────────┘    │                   │
  │                                           │                   │
  │  ┌──────────────────────────────────┐     │                   │
  │  │   BMC (Baseboard Mgmt Controller)│     │                   │
  │  │   IPMI / Redfish / iDRAC        │     │                   │
  │  │   Dedicated 1GbE port           │     │                   │
  │  └──────────────────────────────────┘     │                   │
  │                                           │                   │
  │  DIMM Slots: 16× per socket, DDR5-4800                        │
  │  NVMe: PCIe 5.0 x4 per drive, up to 8 drives (front)         │
  │  OCP NIC 3.0: rear mezzanine (100GbE, 200GbE, InfiniBand)     │
  └────────────────────────────────────────────────────────────────┘
```

### Memory Channels and DIMMs

**Intel 4th Gen Xeon Scalable (Sapphire Rapids)**:
- 8 memory channels per socket
- 2 DIMM slots per channel = 16 DIMM slots per socket
- Max DIMM: DDR5-4800, 128 GB RDIMM or 256 GB MRDIMM
- Max memory per socket: 16 × 256 GB = 4 TB
- Memory bandwidth: 8 ch × 2 × 8 B × 4800 MHz = 307 GB/s per socket

**Population rules for max bandwidth**: fill all channels symmetrically. Unequal population degrades bandwidth to the lowest-populated-channel configuration.

```
8-channel population for max bandwidth:
  Ch0: [DIMM0] [DIMM1]
  Ch1: [DIMM0] [DIMM1]
  Ch2: [DIMM0] [DIMM1]
  Ch3: [DIMM0] [DIMM1]
  Ch4: [DIMM0] [DIMM1]
  Ch5: [DIMM0] [DIMM1]
  Ch6: [DIMM0] [DIMM1]
  Ch7: [DIMM0] [DIMM1]
  
  All channels populated = full bandwidth.
  If only 4 channels populated: 50% bandwidth reduction.
```

### PCIe Topology in Servers

```
Server PCIe topology (1-socket view):

  CPU Root Complex
       │
  ┌────┴────────────────────────────────────────────────────────┐
  │  PCIe 5.0 Root Ports (direct from CPU)                     │
  │   RP0: x16 → GPU/Accelerator slot                          │
  │   RP1: x16 → GPU/Accelerator slot                          │
  │   RP2: x16 → OCP NIC 3.0 (100G/200G Ethernet)             │
  │   RP3: x8  → PCIe Retimer → Front NVMe drives (×4 drives) │
  │   RP4: x8  → PLX PCIe Switch → [additional peripherals]   │
  └────────────────────────────────────────────────────────────┘

PLX PEX 8796 Switch:
  1 upstream x16 → 16 downstream x4
  Used to expand limited CPU root ports to many devices
  Adds ~200ns latency per hop
```

### Baseboard Management Controller (BMC)

The BMC is an independent embedded processor (typically ARM Cortex-A, e.g., ASPEED AST2600) that monitors and manages the server out-of-band:

```
BMC Architecture:
  ┌──────────────────────────────────────────────┐
  │  BMC (ASPEED AST2600 or similar)              │
  │  ARM Cortex-A7 @ 1.2 GHz                     │
  │  1 GB SDRAM (dedicated)                       │
  │                                              │
  │  Interfaces:                                 │
  │  - IPMI over LAN (dedicated 1GbE port)       │
  │  - Redfish REST API (modern replacement)     │
  │  - KVM-over-IP (virtual keyboard/video/mouse)│
  │  - Virtual media (mount ISO remotely)        │
  │  - PCIe to host (DMA for KVM framebuffer)    │
  │  - I2C/SMBus to all sensors (temp, power)    │
  │  - IPMB (IPMI Managed Bus) to daughter cards │
  │  - SPI to BIOS flash (can reflash BIOS)      │
  │  - GPIOs for power button, reset, UID LED    │
  └──────────────────────────────────────────────┘

Functions:
  - Power on/off/cycle server without OS
  - Read CPU/DRAM/PCIe temperatures continuously
  - Fan speed control (PID loop)
  - Serial-over-LAN (SOL): UART console over network
  - Hardware inventory (DMI/SMBIOS table)
  - SEL (System Event Log): hardware error records
```

### Memory Error Correction in Servers

**ECC DRAM**: each 64-bit cache line has 8 extra bits (SECDED — Single Error Correct, Double Error Detect). All server DIMMs are ECC.

**Chipkill / SDDC (Symbol Device Data Correction)**: corrects failure of an entire DRAM chip (×4 or ×8 device). The 72-bit DIMM interface (64 data + 8 ECC) is spread across 18 DRAM chips; losing one chip means only 4 or 8 bits of error, which Reed-Solomon–like codes can correct.

**ADDDC (Adaptive Double Device Data Correction)**: Intel Xeon feature. When one DRAM chip is failing, dynamically promotes a spare chip to replace it without rebooting. System continues running.

---

## 13. Reference Numbers Cheat Sheet

### Interconnect Bandwidths

| Interconnect | Bandwidth | Latency | Notes |
|---|---|---|---|
| PCIe 3.0 x16 | 16 GB/s | ~1 µs | Legacy GPUs |
| PCIe 4.0 x16 | 32 GB/s | ~1 µs | Current mainstream |
| PCIe 5.0 x16 | 64 GB/s | ~1 µs | 2022+ servers |
| PCIe 6.0 x16 | 128 GB/s | ~1 µs | Spec finalized 2022 |
| CXL 2.0 | 64 GB/s | ~170 ns | PCIe 5.0 based |
| Intel UPI 3.0 | 64 GB/s/link | ~100 ns | Socket-to-socket |
| AMD xGMI (Genoa) | 128 GB/s/link | ~80 ns | Socket-to-socket |
| NVLink 4 (H100) | 900 GB/s | ~1 µs | GPU-to-GPU |
| DDR5-5600 (8ch server) | 358 GB/s | 70 ns | Intel Xeon Gen 5 |
| HBM3 (H100) | 3,350 GB/s | ~100 ns | On-package |

### CPU Core Count and TDP

| CPU | Cores/Threads | TDP | Process | Year |
|---|---|---|---|---|
| Intel Core i9-14900K | 24 (8P+16E) / 32T | 125 W (PBP) / 253 W (MTP) | Intel 7 | 2023 |
| AMD Ryzen 9 7950X | 16 / 32 | 170 W | TSMC 5nm | 2022 |
| Intel Xeon Platinum 8592+ | 60 / 120 | 350 W | Intel 7 | 2024 |
| AMD EPYC Genoa 9654 | 96 / 192 | 360 W | TSMC 5nm | 2022 |
| AMD EPYC Turin 9965 | 192 / 384 | 500 W | TSMC 3nm | 2024 |
| Apple M3 Max | 16 / 16 | ~80 W (estimated) | TSMC 3nm | 2023 |

### Memory Specifications

| Type | Channels/Socket | Speed | BW/Socket | Capacity/DIMM |
|---|---|---|---|---|
| DDR4-3200 (Xeon Ice Lake) | 8 | 3200 MHz | 204 GB/s | 256 GB LRDIMM |
| DDR5-4800 (Xeon Sapphire Rapids) | 8 | 4800 MHz | 307 GB/s | 256 GB RDIMM |
| DDR5-5600 (Xeon Granite Rapids) | 8 | 5600 MHz | 358 GB/s | 128 GB RDIMM |
| DDR5-6400 (AMD EPYC Genoa) | 12 | 6400 MHz | 461 GB/s | 128 GB RDIMM |
| LPDDR5X (Apple M3 Max) | 8 (internal) | 8533 MHz | 400 GB/s | on-package |
| HBM3 (H100 GPU) | — | — | 3,350 GB/s | 80 GB total |

---

## 14. Exercises

### Easy

1. A program has a serial fraction of 5%. Using Amdahl's Law, calculate the maximum achievable speedup with (a) 8 cores, (b) 64 cores, (c) infinite cores.

2. A dual-socket server has 16 DDR4-3200 DIMMs per socket, 8 channels per socket. What is the theoretical peak memory bandwidth of the entire server (both sockets combined)?

3. Calculate the maximum throughput of a PCIe 5.0 x16 link, accounting for 128b/130b encoding overhead. Express in GB/s.

4. A CPU is running at 3.6 GHz at 1.15V. What happens to power consumption if frequency is increased to 4.2 GHz and voltage must rise to 1.25V? Express as a multiplier (P_new / P_old), assuming C and α are constant.

5. What is the difference between a C-state and a P-state? Give a concrete example of each and their approximate power/latency trade-offs.

### Medium

6. You have a NUMA system with 2 sockets. Socket 0 runs a matrix multiplication kernel that requires 180 GB/s of memory bandwidth. Socket 0's local DRAM provides 150 GB/s. If the remaining 30 GB/s comes over UPI (80 GB/s total capacity), what fraction of UPI bandwidth is consumed? What would happen to latency for the remote accesses?

7. A server administrator notices that application throughput drops 35% after expanding from 4 DIMMs to 8 DIMMs on a system with 4 memory channels. Hypothesize at least three root causes and explain how you would diagnose each.

8. An x16 PCIe 4.0 GPU is moved to a PCIe 4.0 x8 slot on a PCIe switch (adding one switch hop). Quantify the bandwidth impact and the latency impact. Under what workload conditions would this matter? Under what conditions would it be negligible?

9. Compare the memory access architecture of:
   (a) AMD EPYC Genoa (96-core, 12 CCDs, 1 IOD)
   (b) Apple M3 Max (on-package LPDDR5X, unified memory)
   (c) NVIDIA H100 (HBM3, discrete GPU)
   
   For each, state the bandwidth, capacity, latency characteristics, and the primary workload each is optimized for.

10. A 2-socket Intel Xeon server has SNC-2 enabled. How many NUMA nodes does the OS see? Draw the NUMA distance matrix. What numactl command would you use to run a latency-sensitive database core on NUMA node 1 with memory local to that node?

### Hard

11. **Chiplet yield analysis**: A monolithic 600 mm² die on TSMC 5nm has a defect density of 0.08 defects/cm² with α=3. Now split this into 6 × 100 mm² chiplets (same total area, same process). Calculate:
    (a) Yield of the monolithic die
    (b) Yield of each chiplet
    (c) Yield of a complete package (all 6 chiplets functional)
    (d) The cost crossover: at what package yield does monolithic become cheaper, assuming chiplet packaging adds 15% to assembly cost?

12. **Power delivery design**: A 300W CPU at 1.0V Vcore requires VRMs converting from a 12V rail. The board traces have 2 mΩ resistance from VRM to CPU package.
    (a) What is the current drawn at the CPU package?
    (b) What is the I²R power loss in the traces?
    (c) If switching to a 48V bus with an on-package VRM and the same 2 mΩ trace resistance, by what factor does the trace loss decrease?
    (d) Why might 48V bus not be directly comparable (hint: consider EMI, safety, on-package VRM losses)?

13. **Full system design**: You are architecting a 4-node HPC cluster for training a 70B LLM. Each node must have at least 8 GPUs. Specify:
    (a) CPU and GPU selection with justification (include TDP, memory, interconnect)
    (b) Network topology for inter-node communication (InfiniBand vs Ethernet, bandwidth requirements)
    (c) Storage architecture for 100 TB training dataset
    (d) Power delivery design (estimate per-node and total cluster power)
    (e) Cooling strategy
    (f) NUMA considerations for CPU-GPU data transfer
    
    Justify every choice with specific bandwidth/latency/cost reasoning.

---

## 15. Key Takeaways

1. **CPU frequency scaling ended ~2004** due to the Dennard scaling breakdown. Multi-core is the only viable path for continued performance scaling, constrained by Amdahl's Law (serial fractions set hard speedup limits).

2. **NUMA is not optional at scale**: once you cross 2 sockets, memory access is non-uniform. Remote NUMA access costs ~2× latency and 2–3× bandwidth penalty. All high-performance software must be NUMA-aware.

3. **PCIe bandwidth doubles every ~3 years** (3→4→5→6). At PCIe 5.0 x16 (64 GB/s), bandwidth is no longer the bottleneck for most single-GPU workloads — GPU memory bandwidth (3+ TB/s) is 50× higher, making GPU-to-GPU (NVLink, 900 GB/s) the real inter-GPU bottleneck.

4. **Chiplet yield economics win at large die areas**: splitting a 600 mm² die into 6 × 100 mm² chiplets improves per-chiplet yield dramatically. AMD EPYC's separation of CCDs (5nm) from IOD (6nm) is the textbook implementation: spend leading-node transistors only where they improve performance (compute), not on I/O.

5. **SoC unified memory (Apple M-series) eliminates PCIe copy costs** between CPU, GPU, and NPU. For memory-bandwidth-limited workloads, 400 GB/s LPDDR5X shared across all agents outperforms a discrete GPU at equivalent bandwidth if the workload is latency-sensitive with small data transfers.

6. **TDP vs MTP**: TDP (PBP) is the sustained thermal rating; MTP (PL2) is the short-burst ceiling. Modern CPUs routinely sustain 2× their TDP for 30–60 seconds in burst mode. Inadequate cooling reveals itself as MTP → TDP throttling rather than immediate failure.

7. **VRM phases matter**: more phases = lower output ripple = tighter voltage tolerance = higher stable Vcore = higher OC headroom. 24-phase VRMs on high-end desktop boards exist specifically to handle 300W+ instantaneous current demand from cores coming out of C-states.

8. **BMC is a parallel computer**: the baseboard management controller runs independently of the host CPU, accessible via dedicated network port even when the server is "off" (standby power). It can reflash BIOS, cycle power, and mount ISO images — essential for datacenter management.

9. **CXL will reshape memory hierarchy**: CXL 2.0/3.0 enables memory pooling across servers, disaggregated GPU memory access, and byte-addressable persistent memory — eliminating the rigid CPU-DRAM physical pairing that NUMA is built around.

10. **Thermal path is a chain of resistances**: every material boundary between silicon junction and ambient air adds thermal resistance. Liquid metal TIM reduces R_θTIM by 3–5×; direct liquid cooling reduces R_θHS by 5–10×. The junction temperature is: T_j = T_ambient + P × ΣR_θ, and you cannot exceed Tj_max (~105°C) without triggering hardware throttle.

---

*Part of the CS-Hardware Learning Repository — Module 08*  
*Previous: [07 — TPU & AI Accelerators](../07-tpu-ai-accelerators/README.md) | Next: [09 — Cache Coherency](../09-cache-coherency/README.md)*
