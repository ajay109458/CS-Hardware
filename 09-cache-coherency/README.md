# 09 — Cache Coherency

> "In a multiprocessor system, the value returned by a read operation must be the value that was most recently written to that location — by any processor."
> — Paraphrased coherency invariant

---

## Table of Contents

1. [Why Cache Coherency Exists](#1-why-cache-coherency-exists)
2. [Snooping Protocols](#2-snooping-protocols)
3. [MSI Protocol](#3-msi-protocol)
4. [MESI Protocol](#4-mesi-protocol)
5. [MOESI Protocol](#5-moesi-protocol)
6. [Directory-Based Coherency](#6-directory-based-coherency)
7. [False Sharing](#7-false-sharing)
8. [Memory Consistency Models](#8-memory-consistency-models)
9. [Memory Barriers and Fences](#9-memory-barriers-and-fences)
10. [Lock-Free Programming Hazards](#10-lock-free-programming-hazards)
11. [NUMA Coherency](#11-numa-coherency)
12. [Exercises](#12-exercises)
13. [Key Takeaways](#13-key-takeaways)

---

## 1. Why Cache Coherency Exists

### The Stale Data Problem

Modern CPUs have private L1 and L2 caches. When two cores each cache the same memory address, they hold independent copies of that data. Without a coherency protocol, writes by one core are invisible to the other.

```
Initial state: Memory[X] = 5

Core 0 cache:  X = 5   (cached)
Core 1 cache:  X = 5   (cached)

Core 0 writes X = 99:
  Core 0 cache:  X = 99  (updated locally)
  Core 1 cache:  X = 5   (STALE — still the old value)
  Memory:        X = 5   (not yet written back)

Core 1 reads X → gets 5  ← WRONG
```

This is the fundamental problem. Every multiprocessor system must solve it or explicitly document that it does not (which makes programming nearly impossible).

### Why We Cannot Just Skip Caches

One naive solution: disable caches on multiprocessor systems. This is catastrophically slow. The memory wall means DRAM latency is 60–200 ns while L1 cache latency is ~4 cycles (~1.3 ns at 3 GHz). Removing caches would drop throughput by 10–100x on memory-intensive workloads.

The real solution is a coherency protocol: a set of rules governing which core may hold a writable copy of a cache line and what happens when another core reads or writes that line.

### Granularity: The Cache Line

Coherency is managed at **cache line** granularity, not byte granularity. A typical cache line is 64 bytes (x86) or 128 bytes (some ARM configurations). This is important for understanding false sharing later.

```
Cache line layout (64 bytes):
 ┌────────────────────────────────────────────────────────────────┐
 │ Tag bits │ State bits │         64 bytes of data               │
 └────────────────────────────────────────────────────────────────┘
            ↑
   Coherency state stored here per line
```

### Coherency vs. Consistency

These two terms are often confused:

| Term        | Scope                        | Question answered                                      |
|-------------|------------------------------|--------------------------------------------------------|
| Coherency   | Single memory location       | Do all cores see writes to address X in the same order?|
| Consistency | All memory locations         | In what order can writes to X and Y become visible?    |

Coherency is the per-address contract. Consistency is the system-wide ordering model. Both matter, and we cover consistency in Section 8.

---

## 2. Snooping Protocols

### The Bus as a Broadcast Medium

Early multiprocessor systems connected all caches to a shared bus. The key insight: **every transaction on the bus is visible to everyone**. Caches can "snoop" (listen to) what other caches are doing.

```
         ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
         │  Core 0  │   │  Core 1  │   │  Core 2  │   │  Core 3  │
         │  Cache   │   │  Cache   │   │  Cache   │   │  Cache   │
         └────┬─────┘   └────┬─────┘   └────┬─────┘   └────┬─────┘
              │              │              │              │
    ══════════╪══════════════╪══════════════╪══════════════╪══════════
                         Shared Snooping Bus
    ══════════════════════════════════════════════════════════════════
                                   │
                             ┌─────┴──────┐
                             │   Memory   │
                             └────────────┘
```

### How Snooping Works

1. Core 0 wants to write to address A.
2. Core 0 issues a `BusRdX` (bus read exclusive) transaction on the shared bus.
3. Every other cache controller sees this transaction.
4. Any cache holding address A knows it must **invalidate** its copy.
5. Core 0 gets exclusive ownership and can write.

### Scalability Limit

Snooping works well up to 8–16 cores. The bus becomes a bottleneck beyond that:
- Bus bandwidth is shared among all cores
- Every coherency transaction consumes bus cycles
- More cores = more traffic = more contention

Modern many-core systems use **directory-based** protocols instead (Section 6).

---

## 3. MSI Protocol

MSI is the simplest practical coherency protocol. Every cache line exists in one of three states:

| State    | Abbreviation | Meaning                                              |
|----------|--------------|------------------------------------------------------|
| Modified | M            | This cache has the only valid copy; it is dirty      |
| Shared   | S            | One or more caches have a clean read-only copy       |
| Invalid  | I            | This cache line is not valid (not present or stale)  |

### Transactions

**Processor-initiated (what the local core requests):**

| Transaction | Meaning                                      |
|-------------|----------------------------------------------|
| `PrRd`      | Processor read                               |
| `PrWr`      | Processor write                              |

**Bus transactions (what appears on the shared bus):**

| Transaction | Meaning                                                       |
|-------------|---------------------------------------------------------------|
| `BusRd`     | A cache wants to read; others may supply the line             |
| `BusRdX`    | A cache wants exclusive (write) access; all others invalidate |
| `BusUpgr`   | A cache in Shared wants to upgrade to Modified (no data xfer) |
| `Flush`     | A cache is writing a dirty line back to memory                |

### MSI State Transition Diagram

```
                        ┌─────────────────────────────────┐
                        │                                 │
              PrRd/BusRd│                                 │PrWr/BusRdX
              (fetch     │                                 │(fetch from
               from mem) │                                 │ mem, inval
                        ▼                                 │ others)
                  ┌───────────┐                           │
          ┌──────▶│           │◀──────────────────────────┘
          │       │  SHARED   │
          │  ┌───▶│    (S)    │──────────────────────────────────────┐
          │  │    └───────────┘                                       │
          │  │          │                                             │
          │  │          │ PrWr / BusUpgr                             │
          │  │          │ (upgrade, invalidate all other S copies)   │
          │  │          ▼                                             │
          │  │    ┌───────────┐                                       │
          │  │    │           │                                       │
          │  │    │ MODIFIED  │──── BusRd ────────────────────────────┤
          │  │    │    (M)    │     (flush to mem, transition to S)   │
          │  │    └───────────┘                                       │
          │  │          │                                             │
          │  │          │ BusRdX                                      │
          │  │          │ (flush to mem, transition to I)             │
          │  │          ▼                                             │
          │  │    ┌───────────┐ ◀───────────────────────────────────┘
          │  └────│           │   (BusRd/BusRdX seen while in S →
          │       │  INVALID  │    transition to I)
          └──────▶│    (I)    │
   (initial state)└───────────┘
                        │
                        │ PrRd → BusRd (go to S)
                        │ PrWr → BusRdX (go to M)
                        └──────────────────────
```

### Full MSI Transition Table

| Current State | Event     | Next State | Bus Action              | Effect on Others              |
|---------------|-----------|------------|-------------------------|-------------------------------|
| I             | PrRd      | S          | BusRd                   | M owner flushes; S owners keep|
| I             | PrWr      | M          | BusRdX                  | All others → I                |
| S             | PrRd      | S          | (none)                  | —                             |
| S             | PrWr      | M          | BusUpgr                 | All other S → I               |
| S             | BusRdX    | I          | —                       | (this IS the other; go I)     |
| S             | BusUpgr   | I          | —                       | (upgrade by another; go I)    |
| M             | PrRd      | M          | (none)                  | —                             |
| M             | PrWr      | M          | (none)                  | —                             |
| M             | BusRd     | S          | Flush (write to mem)    | Requester goes S              |
| M             | BusRdX    | I          | Flush (write to mem)    | Requester goes M              |

### MSI Example Walkthrough

```
Step 1: Core 0 reads address A (A is not cached anywhere)
  Core 0: I → S (BusRd issued, memory responds)
  Core 1: — (no action)

Step 2: Core 1 reads address A
  Core 1: I → S (BusRd issued, memory responds; Core 0 stays S)
  Core 0: S → S (saw BusRd, stays Shared)

Step 3: Core 0 writes to A
  Core 0: S → M (BusUpgr issued)
  Core 1: S → I (saw BusUpgr, invalidates)

Step 4: Core 1 reads A again
  Core 1: I → S (BusRd issued)
  Core 0: M → S (flushes dirty data to memory/Core 1)

Result: Both cores have the updated value — coherency maintained.
```

### MSI Inefficiency

When a line is read by exactly one cache and never shared, it must still go through Shared state. Any subsequent write requires a `BusUpgr` even though no other cache has the line. MESI fixes this.

---

## 4. MESI Protocol

MESI adds the **Exclusive** state. A line in Exclusive state is:
- Present in exactly one cache
- Clean (matches memory)
- Can be promoted to Modified without a bus transaction

| State     | Abbrev | Meaning                                                    |
|-----------|--------|------------------------------------------------------------|
| Modified  | M      | Dirty, exclusive, only valid copy                          |
| Exclusive | E      | Clean, exclusive (only this cache has it)                  |
| Shared    | S      | Clean, present in one or more caches (read-only)           |
| Invalid   | I      | Not valid                                                  |

### Why Exclusive Matters

Without E: read then write always costs a bus transaction (BusUpgr).  
With E: if you are the only reader, a subsequent write is **silent** — no bus traffic.

This dramatically reduces bus traffic for the common case of private data that happens to be loaded once and then written.

```
MSI (no E state):
  PrRd → BusRd → go to S
  PrWr → BusUpgr → go to M    ← bus transaction needed

MESI (with E state):
  PrRd → BusRd → go to E (if no other caches have it)
  PrWr → (silent, no bus) → go to M   ← NO bus transaction!
```

### MESI State Transition Diagram

```
                     PrWr (silent, no bus)
                    ┌──────────┐
                    │          ▼
              ┌─────────────────────────┐
    BusRd     │                         │ PrWr/BusRdX
    (others   │      EXCLUSIVE (E)      │ ──────────────▶ MODIFIED (M)
    present)  │                         │
              └─────────────────────────┘
                    │          ▲
                    │          │
         BusRd      │          │ PrRd (no other copies → E)
         (go to S)  │          │
                    ▼          │
              ┌─────────────────────────┐
              │       SHARED (S)        │◀─── BusRd (other caches present)
              └─────────────────────────┘
                    │          │
         PrWr/      │          │ BusRd/BusRdX
         BusUpgr    │          │ (seen while in S → go I)
         (→ M)      │          ▼
                    │    ┌─────────────────────────┐
                    └───▶│       INVALID (I)        │
                         └─────────────────────────┘
                                    │
              PrRd: BusRd           │
              (→ E if exclusive,    │
               → S if shared)       │
              PrWr: BusRdX (→ M)   │
                                    └──────────────────
```

### Full MESI Transition Table

| Current State | Event     | Next State | Bus Action              | Notes                             |
|---------------|-----------|------------|-------------------------|-----------------------------------|
| I             | PrRd      | E or S     | BusRd                   | E if no other copies; S otherwise |
| I             | PrWr      | M          | BusRdX                  | Invalidate all others             |
| E             | PrRd      | E          | (none)                  | Hit                               |
| E             | PrWr      | M          | (none, silent upgrade)  | No bus traffic!                   |
| E             | BusRd     | S          | —                       | Another cache read it             |
| E             | BusRdX    | I          | —                       | Another cache wants exclusive     |
| S             | PrRd      | S          | (none)                  | Hit                               |
| S             | PrWr      | M          | BusUpgr                 | Invalidate all other S            |
| S             | BusRdX    | I          | —                       | Another writer appeared           |
| S             | BusUpgr   | I          | —                       | Upgrade by another S holder       |
| M             | PrRd      | M          | (none)                  | Hit                               |
| M             | PrWr      | M          | (none)                  | Hit                               |
| M             | BusRd     | S          | Flush                   | Write back, supply data           |
| M             | BusRdX    | I          | Flush                   | Write back, requester gets M      |

### MESI in Practice

MESI is used in Intel processors (since the Pentium Pro) and AMD processors. Intel's implementation is sometimes called MESIF (adds Forward state for cache-to-cache transfers in large systems).

---

## 5. MOESI Protocol

### The Owned State

MESI requires that when a Modified line is requested by another cache (BusRd), the holder must:
1. Flush the line to memory
2. Transition to Shared

This writeback to memory costs time and bandwidth. MOESI adds the **Owned** state to avoid it.

| State   | Abbrev | Meaning                                                         |
|---------|--------|-----------------------------------------------------------------|
| Modified| M      | Dirty, exclusive, only valid copy                               |
| Owned   | O      | Dirty, but shared — this cache is responsible for future wb     |
| Exclusive| E     | Clean, exclusive                                                |
| Shared  | S      | Clean copies in one or more caches                              |
| Invalid | I      | Not valid                                                       |

### Owned State Semantics

When an O-state cache receives a BusRd from another cache:
- It supplies the data **directly** to the requester (cache-to-cache transfer)
- It does NOT write back to memory yet
- The requester goes to Shared; the owner stays in Owned
- Memory is still stale — the Owned cache is responsible for eventually writing back

```
Without MOESI (MESI):
  Core 0 has Modified line X
  Core 1 reads X:
    1. Core 0 flushes X to memory      ← bandwidth cost
    2. Memory supplies X to Core 1
    3. Core 0 transitions M → S
    4. Core 1 transitions I → S

With MOESI:
  Core 0 has Modified line X
  Core 1 reads X:
    1. Core 0 supplies X directly to Core 1  ← no memory writeback
    2. Core 0 transitions M → Owned (O)
    3. Core 1 transitions I → Shared (S)
    (Memory is still stale; Core 0 owns the authoritative copy)
```

### MOESI Transition Diagram (simplified)

```
        ┌────────────────────────────────────────────────────────┐
        │                   PrWr (silent)                        │
        │            ┌──────────────────────────┐                │
        ▼            │                          ▼                │
  ┌──────────┐  BusRd│  ┌──────────┐      ┌──────────┐          │
  │ MODIFIED │──────▶│  │  OWNED   │      │EXCLUSIVE │──────────┘
  │   (M)    │       │  │   (O)    │      │   (E)    │
  └──────────┘       │  └──────────┘      └──────────┘
       ▲             │       │                  │
       │ PrWr/BusRdX │       │ BusRdX           │ BusRd
       │             │       ▼                  ▼
       │          ┌──────────────────────────────────┐
       │          │           SHARED (S)              │
       │          └──────────────────────────────────┘
       │                       │
       │                       │ PrWr/BusUpgr
       │                       │ BusRdX
       │                       ▼
       │               ┌──────────────┐
       └───────────────│   INVALID    │
          PrWr/BusRdX  │     (I)      │
                       └──────────────┘
                            │
                    PrRd → E or S (BusRd)
                    PrWr → M (BusRdX)
```

### Intel vs AMD Implementations

**Intel (MESIF):**
- Uses MESI with a Forward (F) state
- F is a Shared-but-designated-responder state
- In large systems with QPI/UPI interconnects, one cache is designated to respond to snoops
- Avoids multiple caches all responding to the same BusRd

**AMD (MOESI via HyperTransport / Infinity Fabric):**
- Full MOESI with Owned state
- Dirty sharing is native — the Owned cache can supply data without involving memory
- Historically gave AMD an advantage in multi-socket bandwidth-heavy workloads
- With Zen architecture: Infinity Fabric links L3 caches across chiplets; MOESI semantics preserved across chiplet boundaries

**Practical impact:**

| Scenario                    | MESI cost          | MOESI cost              |
|-----------------------------|--------------------|-------------------------|
| M→S transition (another reader) | Flush to memory | Cache-to-cache (no writeback) |
| Multiple readers of dirty data | Always goes through memory | First reader gets it from owner directly |
| Memory bandwidth usage      | Higher             | Lower                   |

---

## 6. Directory-Based Coherency

### Why Snooping Does Not Scale

A snooping bus broadcasts every coherency event to every cache. With N caches:
- Each event costs O(N) checks
- Bus bandwidth is shared among all N cores
- Practical limit: ~16 cores on a single bus

Modern server CPUs have 32–128 cores. A different approach is needed.

### Directory Concept

Instead of broadcasting, maintain a **directory** that tracks which caches hold each memory block.

```
Memory Block A → Directory Entry:
  ┌─────────────────────────────────────────────┐
  │ State: Shared                               │
  │ Sharers: {Core 0, Core 4, Core 7}           │
  │ Owner: (none — clean shared)                │
  └─────────────────────────────────────────────┘

Memory Block B → Directory Entry:
  ┌─────────────────────────────────────────────┐
  │ State: Modified                             │
  │ Sharers: (none)                             │
  │ Owner: Core 12                              │
  └─────────────────────────────────────────────┘
```

### Directory Entry Formats

**Full-map bit vector (simplest):**
```
┌───────────┬──────────────────────────────┬─────────────────┐
│ 2-bit     │  N-bit sharer vector          │  ...data or ptr │
│ state     │  (1 bit per possible owner)   │                 │
└───────────┴──────────────────────────────┴─────────────────┘
```
Cost: N bits per entry per block. With 64 cores and 4 MB L3, this is 64 bits × (4MB / 64B) = 64 × 65,536 = ~512 KB of directory storage.

**Limited pointer schemes:**
Instead of a full bit vector, store K pointers to current sharers. When more than K sharers exist, fall back to broadcast. K=4 or K=8 is typical.

**Coarse vector:**
Group cores into G groups; store one bit per group. When a group bit is set, broadcast within that group. Reduces directory size at cost of spurious invalidations.

### Directory Protocol Operation

**Read request from Core C to block B:**

```
1. Core C sends ReadReq(B) to directory
2. Directory checks state:
   a. Invalid: fetch from memory, send data to C, mark C as sharer
   b. Shared: send data to C (or forward to C), add C to sharer set
   c. Modified (owner = Core O):
      - Directory sends Intervention(B) to Core O
      - Core O sends data to C (or to directory, which forwards)
      - Core O transitions M → S or I
      - Directory updates: state = Shared, sharers = {C, possibly O}
```

**Write request from Core C to block B:**

```
1. Core C sends WriteReq(B) to directory
2. Directory checks state:
   a. Invalid: fetch from memory, send data + exclusive grant to C
   b. Shared (sharers = {S1, S2, ...}):
      - Directory sends Invalidate to all sharers
      - Sharers respond with Ack
      - Directory sends data + exclusive grant to C after all Acks received
   c. Modified (owner = Core O):
      - Directory sends Intervention/Invalidate to Core O
      - Core O sends data to C (or directory)
      - Core O transitions M → I
      - Directory gives exclusive ownership to C
```

### NACK vs. Intervention

**NACK (Negative Acknowledgment):** Directory tells requesting core "not yet, retry." Simple to implement but can cause retry storms under contention.

**Intervention:** Directory coordinates transfer directly between caches, forwarding data. More complex but avoids unnecessary memory lookups.

### Real Systems

- **AMD EPYC (Rome/Milan):** Distributed directory across chiplets, Infinity Fabric carries coherency traffic
- **Intel Xeon:** Mesh fabric with distributed LLC; each slice has directory state
- **IBM POWER10:** Nest Memory Controller with directory; supports 4-socket coherency natively
- **ARM Neoverse N2:** CMN-700 interconnect acts as directory; supports up to 256 cores per coherency domain

---

## 7. False Sharing

### What False Sharing Is

Cache coherency operates at **cache line granularity** (64 bytes). If two cores write to **different variables that happen to share a cache line**, the coherency protocol treats them as if they are writing to the same data.

```
Cache line (64 bytes):
 ┌──────────────────────────────────────────────────────────────────┐
 │  counter_A (8 bytes)  │  counter_B (8 bytes)  │  padding...      │
 └──────────────────────────────────────────────────────────────────┘
  Core 0 writes here ↑        ↑ Core 1 writes here

Even though A and B are distinct variables, they share a cache line.
Every write by Core 0 invalidates Core 1's copy of the line and vice versa.
This is false sharing — the cores are not logically sharing data, but
physically sharing a cache line.
```

### Performance Impact

False sharing causes:
1. Constant cache line ping-pong between cores
2. Every write triggers an invalidation
3. Every subsequent read triggers a cache miss
4. Effective throughput drops to ~memory-bandwidth limited speeds

**Benchmark (Intel Core i7-12700K, 8 performance cores):**

```
Scenario: 8 threads each increment a counter 100 million times

Without false sharing (each counter on its own cache line):
  Time: ~0.12 seconds
  Throughput: ~800 million ops/sec

With false sharing (all counters packed in same cache line):
  Time: ~1.40 seconds
  Throughput: ~57 million ops/sec

Slowdown: ~12x
```

### Detection Tools

**Linux perf c2c (cache-to-cache):**

```bash
# Record cache-to-cache transfer events
perf c2c record -g -- ./your_program

# Generate report
perf c2c report --stdio

# Output shows:
# - Hottest cache lines involved in sharing
# - Load/store addresses that access the same line from different CPUs
# - HITM (Hit In Modified state) counts — the smoking gun for false sharing
```

**Intel VTune:**

```
1. Run with Memory Access analysis
2. Look for "Remote HITM" metric (Hit In Modified state from another core)
3. VTune shows source lines involved in false sharing
4. Filter by "True/False Sharing" in the Memory Access report
```

**Valgrind DRD / Helgrind:** These detect data races but do not directly detect false sharing. Use perf c2c first.

**PAPI counters (programmatic):**

```c
// Look for these hardware events:
// PAPI_L1_TCM - L1 total cache misses
// PAPI_L2_TCM - L2 total cache misses  
// MEM_LOAD_RETIRED.L3_MISS - L3 misses (perf event)
// MEM_LOAD_L3_HIT_RETIRED.XSNP_HITM - cross-core hits in modified state
```

### False Sharing Example — The Problem

```c
#include <pthread.h>
#include <stdio.h>
#include <stdint.h>

#define NUM_THREADS 8
#define ITERATIONS  100000000

// BAD: all counters in the same cache line
struct bad_counters {
    int64_t counter[NUM_THREADS];   // 8 * 8 = 64 bytes = 1 cache line
};

struct bad_counters g_bad;

void *worker_bad(void *arg) {
    int id = *(int *)arg;
    for (int64_t i = 0; i < ITERATIONS; i++) {
        g_bad.counter[id]++;   // false sharing with every other thread
    }
    return NULL;
}
```

### False Sharing Fix — Padding and Alignment

```c
#include <pthread.h>
#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>

#define NUM_THREADS   8
#define ITERATIONS    100000000
#define CACHE_LINE_SZ 64

// GOOD: each counter padded to its own cache line
struct padded_counter {
    int64_t value;
    char    pad[CACHE_LINE_SZ - sizeof(int64_t)];  // 56 bytes of padding
} __attribute__((aligned(CACHE_LINE_SZ)));

struct padded_counter g_good[NUM_THREADS];

void *worker_good(void *arg) {
    int id = *(int *)arg;
    for (int64_t i = 0; i < ITERATIONS; i++) {
        g_good[id].value++;   // no sharing — each thread has its own cache line
    }
    return NULL;
}

// Alternative: C11 alignas
#include <stdalign.h>
struct alignas(CACHE_LINE_SZ) aligned_counter {
    int64_t value;
};
```

### Fix Verification

```c
// Check that padding is correct
_Static_assert(sizeof(struct padded_counter) == CACHE_LINE_SZ,
               "padded_counter must be exactly one cache line");

// Check alignment
_Static_assert(alignof(struct padded_counter) == CACHE_LINE_SZ,
               "padded_counter must be cache-line aligned");
```

### False Sharing in Read-Heavy Workloads

False sharing also affects read-modify-write patterns even when different threads read different fields:

```c
// BAD: flags and data share a cache line
struct task {
    volatile int done;       // byte 0-3: set by worker thread
    int         result;      // byte 4-7: read by main thread
    char        data[56];    // bytes 8-63: padding
};
// Worker writes 'done'; main reads 'done'. Both touch the same cache line.
// If main also has other reads/writes to the same line, false sharing occurs.
```

---

## 8. Memory Consistency Models

Coherency guarantees that all cores eventually see the same value for a single address. Consistency defines the **ordering** of operations across multiple addresses.

### Sequential Consistency (SC)

The strongest model. Result of any execution must be as if:
1. All memory operations execute in program order within each processor
2. Interleaving of operations across processors is arbitrary but consistent with a single global order

```
// Under SC, this is guaranteed:
// Thread 0:  x = 1; r0 = y;
// Thread 1:  y = 1; r1 = x;
// Impossible outcome: r0 == 0 AND r1 == 0

// Why? If r0 == 0, then Thread 0's read of y happened before Thread 1's write.
// Then Thread 1's y=1 happened after Thread 0's x=1.
// So Thread 1's read of x must see x=1, meaning r1 == 1.
```

SC is intuitive but expensive to implement. It forbids most hardware optimizations (store buffers, out-of-order execution visible to other cores).

### Total Store Order (TSO) — x86

x86 uses TSO, which is slightly weaker than SC. The key relaxation: **stores can be delayed relative to subsequent loads** (due to the write/store buffer).

```
x86 memory model rules:
  - Loads are not reordered with other loads
  - Stores are not reordered with other stores
  - Loads MAY be reordered BEFORE earlier stores (store-load reordering)
  - Stores are eventually visible to all processors in the same order
```

**The problematic case (Dekker's algorithm / store-load reordering):**

```c
// Thread 0                    // Thread 1
x = 1;                         y = 1;
r0 = y;       // load y        r1 = x;       // load x

// Under TSO, this outcome IS possible: r0 == 0 AND r1 == 0
// The stores (x=1, y=1) can sit in each core's store buffer
// while the loads (r0=y, r1=x) execute and see the old values from L1

// Under SC, this outcome is impossible.
```

The x86 store buffer is the culprit: stores are buffered locally and not immediately visible to other cores. Loads bypass the store buffer (for addresses not matching a buffered store) and go to the cache, which may not have the other core's buffered store yet.

### Weak Ordering — ARM

ARM allows much more aggressive reordering. Almost any pair of independent memory operations can be reordered by the hardware.

```c
// On ARM, all four of these reorderings are possible:
// Load-Load:   r0 = x; r1 = y; → r1 = y; r0 = x;
// Load-Store:  r0 = x; y = 1;  → y = 1;  r0 = x;
// Store-Load:  x = 1;  r0 = y; → r0 = y; x = 1;
// Store-Store: x = 1;  y = 1;  → y = 1;  x = 1;

// ARM provides explicit barriers to enforce ordering when needed.
```

### Release Consistency (RC)

Used by many modern architectures in some form. Two operations define synchronization:

- **Release**: a store that makes all previous writes visible (like releasing a lock)
- **Acquire**: a load that prevents subsequent reads from observing values from before the acquire (like acquiring a lock)

```c
// Producer (release store):
data = compute_value();     // prepare data
flag.store(1, memory_order_release);  // release: all writes before this are visible

// Consumer (acquire load):
while (!flag.load(memory_order_acquire));  // spin until flag set
use(data);  // safe: acquire ensures data write is visible here
```

### Consistency Model Comparison

```
Strictest                                                      Weakest
    │                                                              │
    ▼                                                              ▼
   SC            TSO             PSO           WO/RC          Alpha/PowerPC
(sequential)  (x86, SPARC)   (SPARC PSO)   (ARM, POWER)   (very weak)

Forbids:       store-load    store-store    most reorders   all reorders
  all          reorder       reorder too   without fence   without fence
 reorders

Performance:   lower         higher        higher          highest
```

---

## 9. Memory Barriers and Fences

Barriers force the CPU to complete certain operations before proceeding, preventing reordering.

### x86 Barriers

On x86 (TSO), the only reordering that typically matters is store-load. Three fence instructions exist:

```c
#include <immintrin.h>  // or use inline assembly

// SFENCE: Store Fence
// Ensures all stores before SFENCE are visible before any store after it.
// (Mostly relevant for non-temporal / WC stores)
_mm_sfence();   // __builtin_ia32_sfence()

// LFENCE: Load Fence
// Ensures all loads before LFENCE complete before any load after it.
// Also serializes instruction fetch (important for Spectre mitigations)
_mm_lfence();   // __builtin_ia32_lfence()

// MFENCE: Memory Fence (full barrier)
// Ensures all loads and stores before MFENCE complete before any after it.
// This is the one you almost always want for cache coherency purposes.
_mm_mfence();   // __builtin_ia32_mfence()

// Practical example:
void producer(void) {
    data[0] = compute();   // store data
    _mm_mfence();          // ensure data is visible before flag
    flag = 1;              // signal consumer
}

void consumer(void) {
    while (!flag);         // spin-wait
    _mm_mfence();          // ensure flag read completes before data read
    use(data[0]);          // safe to read
}
```

**LOCK prefix as barrier:**
Any `LOCK`-prefixed instruction (like `LOCK XCHG`) is also a full memory barrier on x86. This is why `atomic_thread_fence` often compiles to a `LOCK OR [rsp], 0` on x86.

### ARM Barriers

ARM has a three-level hierarchy:

```asm
// DMB — Data Memory Barrier
// Ensures memory accesses before DMB are visible before those after it.
// Does NOT ensure instruction fetch or cache maintenance ordering.
dmb ish          // inner-shareable domain (between cores on the same chip)
dmb ishld        // loads only
dmb ishst        // stores only
dmb sy           // full system

// DSB — Data Synchronization Barrier
// Stricter than DMB: waits for all preceding memory accesses to COMPLETE
// before any subsequent instructions begin.
// Use before cache maintenance operations (DC CIVAC, IC IALLU, etc.)
dsb ish

// ISB — Instruction Synchronization Barrier
// Flushes the instruction pipeline. Ensures instructions after ISB
// are fetched from memory (not from prefetch buffer).
// Use after modifying code in memory, after changing system registers.
isb
```

**C code with ARM barriers:**

```c
// Using C11 atomics (portable, preferred):
#include <stdatomic.h>

atomic_int flag = 0;
int data[1024];

void producer(void) {
    data[0] = compute();
    atomic_store_explicit(&flag, 1, memory_order_release);
    // On ARM: compiles to STR + DMB ISH (or STLR — store-release instruction)
}

void consumer(void) {
    while (!atomic_load_explicit(&flag, memory_order_acquire));
    // On ARM: compiles to LDAR (load-acquire) + DMB ISH
    use(data[0]);
}

// Using GCC built-ins (also portable):
__atomic_store_n(&flag, 1, __ATOMIC_RELEASE);
int f = __atomic_load_n(&flag, __ATOMIC_ACQUIRE);
```

### When to Use Which Barrier

| Situation                              | x86              | ARM                          |
|----------------------------------------|------------------|------------------------------|
| Producer-consumer flag                 | `MFENCE` or `LOCK` prefix | `STLR` / `LDAR` or `DMB ISH` |
| Flush write buffer before DMA          | `SFENCE`          | `DSB ST`                     |
| Ensuring loads see fresh data          | `LFENCE`          | `DMB LD`                     |
| After code patching                    | `MFENCE` + `IRET` | `DSB ISH` + `ISB`            |
| Spinlock acquire                       | `LOCK CMPXCHG`    | `LDAXR` / `STXR` pair        |

---

## 10. Lock-Free Programming Hazards

### The ABA Problem

Compare-and-swap (CAS) checks if a value equals an expected value before swapping. The ABA problem occurs when a value changes from A to B and back to A — CAS cannot distinguish this from "no change."

```
Lock-free stack (naive):

Thread 0: wants to pop top (A → B)
  reads top = A
  --- context switch ---
Thread 1: pops A, pops B, pushes A back
  stack now looks like: top = A, next = C (B is freed)
  --- Thread 0 resumes ---
Thread 0: CAS(top, A, B) SUCCEEDS (top is still A)
  But now top = B, and B has been freed!
  MEMORY CORRUPTION.
```

**ABA problem in code:**

```c
#include <stdatomic.h>
#include <stdlib.h>

struct node {
    int   value;
    struct node *next;
};

atomic_uintptr_t top = 0;  // points to head of stack

// BUGGY pop — vulnerable to ABA
struct node *buggy_pop(void) {
    struct node *old_top;
    struct node *new_top;
    do {
        old_top = (struct node *)atomic_load(&top);
        if (!old_top) return NULL;
        new_top = old_top->next;
        // Between load and CAS, another thread could:
        // pop old_top, pop new_top, then push old_top back
        // CAS succeeds but new_top is now a dangling pointer
    } while (!atomic_compare_exchange_weak(&top,
                                           (uintptr_t *)&old_top,
                                           (uintptr_t)new_top));
    return old_top;
}
```

**Solutions to ABA:**

```c
// Solution 1: Tagged pointers (version counter in unused pointer bits)
// Pack a version number into the low bits of the pointer
// Each CAS also increments the version — A,v1 != A,v2

typedef struct {
    uintptr_t ptr;
    uintptr_t version;
} tagged_ptr;

_Alignas(16) atomic_tagged_ptr top;  // 128-bit CAS (CMPXCHG16B on x86)

// Solution 2: Hazard pointers
// Before accessing a pointer, publish it to a "hazard pointer" slot.
// Memory reclaimers check all hazard pointers before freeing.
// Prevents the B being freed and reused as A.

// Solution 3: Epoch-based reclamation (used in Linux RCU, jemalloc)
// Defer freeing memory until all threads have passed through a "quiescent state"
```

### Memory Ordering in Compare-and-Swap

```c
#include <stdatomic.h>

// CAS with explicit ordering
int val = 0;
atomic_int aval = 0;

// Strong CAS: only fails if the value doesn't match expected
// (never spuriously fails)
int expected = 0;
int desired  = 1;
bool success = atomic_compare_exchange_strong_explicit(
    &aval,
    &expected,       // in/out: updated to current value on failure
    desired,
    memory_order_acq_rel,   // success ordering: acquire + release
    memory_order_acquire    // failure ordering: acquire (we read the value)
);

// Weak CAS: may spuriously fail even if expected matches
// (use in loops — allows more efficient code on LL/SC architectures like ARM)
do {
    expected = 0;
} while (!atomic_compare_exchange_weak_explicit(
    &aval, &expected, desired,
    memory_order_acq_rel,
    memory_order_acquire));
```

**Why `acq_rel` on success?**
- `acquire`: reads from before the CAS are not reordered after it
- `release`: writes from before the CAS are visible to whoever reads the new value next

**Why `acquire` on failure?**
When CAS fails, you read the current value. You need `acquire` so any data pointed to by the current value is visible to your subsequent reads.

### Lock-Free vs. Wait-Free

| Property   | Definition                                                           |
|------------|----------------------------------------------------------------------|
| Lock-free  | At least one thread makes progress in finite steps (starvation possible) |
| Wait-free  | Every thread makes progress in finite steps (strongest guarantee)    |
| Obstruction-free | A single thread in isolation will complete in finite steps    |

Most "lock-free" production code is actually lock-free (not wait-free). Wait-free algorithms exist but are often impractical due to complexity and overhead.

---

## 11. NUMA Coherency

### Non-Uniform Memory Access Architecture

In multi-socket systems, each socket has its own memory controller and local DRAM. Accessing local memory is fast; accessing remote (cross-socket) memory is slow.

```
Socket 0                          Socket 1
┌─────────────────────┐           ┌─────────────────────┐
│  Core 0 ... Core 15 │           │  Core 16... Core 31 │
│       L3 Cache      │◀── QPI/───▶│       L3 Cache      │
│   Memory Controller │   UPI /   │   Memory Controller │
│      DRAM (local)   │  IF Link  │      DRAM (remote)  │
└─────────────────────┘           └─────────────────────┘
         ↑ local access                    ↑ local access
         ~70 ns                            ~70 ns
         
         Cross-socket access: ~140-180 ns (2-2.5x slower)
```

### Real NUMA Latency Numbers

**Measured on AMD EPYC 7763 (2-socket, 64 cores/socket):**

```
Access type                          Latency        Bandwidth
Local DRAM (same socket)             ~73 ns         ~200 GB/s
Remote DRAM (cross-socket via IF)    ~141 ns        ~110 GB/s
Local L3 hit                         ~40 ns         —
Remote L3 hit (cross-socket)         ~108 ns        —
```

**Intel Xeon Platinum 8380 (2-socket):**

```
Local DRAM                           ~79 ns         ~170 GB/s
Remote DRAM (cross-socket via UPI)   ~138 ns        ~95 GB/s
Remote L3 hit                        ~115 ns        —
```

### Cross-Socket Coherency Protocol

When Core 0 (socket 0) modifies a line, and Core 17 (socket 1) wants to read it:

```
1. Core 17 misses in its L3; sends ReadReq to home node (socket where memory lives)
2. Home node checks directory: line is Modified, owned by Core 0 (socket 0)
3. Home node sends intervention to socket 0
4. Socket 0 cache controller flushes line across QPI/UPI link
5. Socket 1 receives line (~140 ns total from Core 17's perspective)

Compare: local L3 miss → local DRAM → ~73 ns
Cross-socket coherency: ~2x the latency
```

### NUMA-Aware Programming

```c
#include <numaif.h>
#include <numa.h>

// Allocate memory local to the current socket
void *buf = numa_alloc_local(size);

// Bind memory to a specific node
numa_set_preferred(1);   // prefer node 1 for subsequent allocations

// Move pages to local node
move_pages(0, num_pages, pages, nodes, status, MPOL_MF_MOVE);

// Check NUMA topology
int num_nodes = numa_num_configured_nodes();
int num_cpus  = numa_num_configured_cpus();
```

**numactl command:**

```bash
# Run process on socket 0, using only socket 0's memory
numactl --cpunodebind=0 --membind=0 ./your_program

# Check memory policy
numactl --show

# Show NUMA topology
numactl --hardware
```

### NUMA Coherency Cost Breakdown

```
False sharing across NUMA nodes (worst case):
  - Each ping-pong: ~280 ns round-trip (2 × cross-socket latency)
  - At 1 ping-pong per iteration: ~3.5 million iterations/sec max
  - Local false sharing: ~8 ns per miss, ~125 million iterations/sec max
  - NUMA false sharing is 36x worse than local false sharing
```

---

## 12. Exercises

### Easy

1. **State transitions:** Draw the complete MSI state machine for this sequence: Core 0 reads X, Core 1 reads X, Core 0 writes X, Core 1 reads X. List every state each core is in after each step.

2. **False sharing identification:** Given this struct, which pairs of fields can cause false sharing if accessed by different threads?
   ```c
   struct shared_data {
       int   counter_a;   // updated by Thread 0
       int   counter_b;   // updated by Thread 1
       int   counter_c;   // updated by Thread 2
       int   counter_d;   // updated by Thread 3
       char  padding[48]; // explicit padding
   };
   ```

3. **Barrier choice:** You are on x86. You have a producer thread writing a result to a buffer and then setting a flag. What fence instruction do you need between the write and the flag set? Why?

4. **MESI vs MSI:** Explain in one paragraph why adding the Exclusive state to MSI reduces bus traffic. Give a specific example.

### Medium

5. **Protocol implementation:** Implement a simple MSI protocol simulator in C that takes a trace of (core_id, operation, address) tuples and prints the state of each cache line after each operation, plus all bus transactions generated.

6. **False sharing benchmark:** Write a C program that demonstrates false sharing. Measure the throughput with and without padding. Use `clock_gettime(CLOCK_MONOTONIC, ...)` for timing. Plot or print the speedup.

7. **ABA problem:** Write a lock-free stack in C using `_Atomic uintptr_t`. Deliberately trigger the ABA problem by using threads and `usleep`. Then fix it using tagged pointers (store version in low 16 bits of pointer).

8. **Memory ordering bug:** This code has a bug on ARM. Identify it and fix it with the appropriate barrier:
   ```c
   int data = 0;
   volatile int ready = 0;
   
   // Thread 0:
   data = expensive_compute();
   ready = 1;
   
   // Thread 1:
   while (!ready);
   process(data);  // Is data guaranteed to be the computed value?
   ```

### Hard

9. **Directory protocol:** Implement a directory-based coherency protocol simulator with MESI states and a full-map bit vector directory. Support N processors and M memory blocks. Generate statistics: total bus/interconnect transactions, memory bandwidth consumed, hit rates.

10. **NUMA performance:** On a NUMA machine (or simulated with `numactl`), write a matrix multiplication kernel that is NUMA-aware (local allocation + thread pinning) and one that is NUMA-oblivious. Measure the bandwidth difference using hardware counters (`perf stat -e LLC-load-misses,LLC-store-misses`).

11. **Consistency model litmus test:** Implement the Dekker mutual exclusion algorithm in C without any fences. Run it with thousands of threads and verify that it can fail on x86 (it can, because of the store-load reorder). Then add the correct fence and verify it works. Explain why SC would make it work without fences.

---

## 13. Key Takeaways

**Cache coherency is invisible until it breaks things:**
- Single-threaded programs never see coherency issues
- Multi-threaded programs with shared mutable data depend on coherency protocols to function correctly
- Without coherency, lock-based programming would be fundamentally broken

**Protocol hierarchy by complexity:**
- MSI: foundation (Modified, Shared, Invalid)
- MESI: adds Exclusive to eliminate unnecessary bus upgrades (~20–40% bus traffic reduction in workloads with private data)
- MOESI: adds Owned to enable dirty cache-to-cache transfers without writebacks to memory (AMD)
- Directory: replaces broadcast snooping for >16 core systems; O(1) interconnect traffic per transaction

**False sharing is a silent killer:**
- 10–40x performance degradation observed in production systems
- Always pad per-thread data structures to cache line boundaries
- Use `perf c2c` and VTune's memory analysis to detect it
- Cache line size is 64 bytes on x86; align with `__attribute__((aligned(64)))` or `alignas(64)`

**Memory consistency is not the same as coherency:**
- x86 TSO: only store-load reordering is allowed; most code works without explicit fences
- ARM/POWER: aggressive reordering; lock-free code must use explicit barriers or C11 atomics
- Always use C11 `<stdatomic.h>` or C++11 `<atomic>` for portable lock-free code
- Raw `volatile` is NOT sufficient for memory ordering on modern hardware

**NUMA coherency multiplies costs:**
- Cross-socket memory access is 2–2.5x slower than local access
- Cross-socket false sharing is ~36x worse than intra-socket false sharing
- Use `numactl`, `numa_alloc_local()`, and thread pinning for NUMA-sensitive workloads

**The ABA problem lurks in all pointer-based lock-free structures:**
- Always use tagged pointers, hazard pointers, or epoch-based reclamation
- Never free and reallocate at the same address while a lock-free structure might observe it

---

### Reference: Bus Transaction Quick Reference

| Transaction | Issued by          | Effect on all caches          |
|-------------|-------------------|-------------------------------|
| BusRd       | Cache wanting read | M→S (flush); E→S              |
| BusRdX      | Cache wanting write| M→I (flush); S→I; E→I        |
| BusUpgr     | S-state upgrading  | All other S→I (no data xfer)  |
| Flush       | M or O state cache | Writes dirty data to memory   |

### Reference: Memory Ordering Quick Reference

| Architecture | Allowed reorderings                    | Fence instructions               |
|--------------|----------------------------------------|----------------------------------|
| x86 (TSO)    | Store→Load only                        | MFENCE, SFENCE, LFENCE           |
| ARM v8       | All four types (LD-LD, LD-ST, ST-LD, ST-ST) | DMB, DSB, ISB; LDAR, STLR  |
| POWER        | All four types + dependent load reorder| sync, lwsync, isync              |
| RISC-V       | Configurable per-instruction (FENCE)   | FENCE iorw,iorw (full barrier)   |
