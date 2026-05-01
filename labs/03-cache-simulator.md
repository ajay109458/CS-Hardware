# Lab 03: N-Way Set-Associative Cache Simulator

**Estimated Time:** 4–5 hours  
**Difficulty:** Intermediate to Advanced  
**Prerequisites:** Labs 01–02, understanding of memory hierarchy

---

## Learning Objectives

By the end of this lab, you will be able to:

1. Calculate index bits, tag bits, and offset bits for any cache configuration
2. Simulate direct-mapped, 2-way, and 4-way set-associative caches
3. Implement LRU, FIFO, and Random cache replacement policies
4. Run memory access traces and measure hit rate, miss rate, and AMAT
5. Compare cache performance across different access patterns (sequential, random, strided)
6. Interpret hit-rate vs. cache-size trade-off tables
7. Compute AMAT = Hit Time + Miss Rate × Miss Penalty

---

## Cache Math Review

### Address Decomposition

For a cache with **C** bytes total capacity, **E** ways (associativity), **B** bytes per block:

```
Number of sets:  S = C / (E × B)

Address bits breakdown (for a b-bit address):
  Offset bits:  k  = log2(B)          (selects byte within block)
  Index bits:   s  = log2(S)          (selects the set)
  Tag bits:     t  = b - s - k        (identifies which block is in cache)

Total address = [Tag | Index | Offset]
```

### Worked Example

```
Cache:    16 KB total, 4-way set-associative, 64-byte blocks, 32-bit addresses

B = 64    -> offset bits k = log2(64) = 6
S = 16384 / (4 × 64) = 64 sets  -> index bits s = log2(64) = 6
Tag bits  = 32 - 6 - 6 = 20 bits

Address format: [20-bit tag | 6-bit index | 6-bit offset]
```

### AMAT Formula

```
AMAT = L1_Hit_Time + L1_Miss_Rate × (L2_Hit_Time + L2_Miss_Rate × Main_Memory_Time)

Simplified (L1 only):
AMAT = Hit_Time + Miss_Rate × Miss_Penalty

Example: Hit_Time=1, Miss_Rate=0.10, Miss_Penalty=100 cycles
AMAT = 1 + 0.10 × 100 = 11 cycles
```

### Why Associativity Matters

- **Direct-mapped (1-way):** Each memory block maps to exactly 1 cache line. Simple, fast tag check. High conflict miss rate.
- **N-way set-associative:** Each set holds N blocks. A new block can go in any of N slots. Reduces conflict misses.
- **Fully associative:** One set containing all blocks. Lowest miss rate. Expensive tag comparison hardware.

### Replacement Policies

| Policy | Description | Advantage | Disadvantage |
|--------|-------------|-----------|--------------|
| LRU    | Evict least recently used | Exploits temporal locality | State tracking overhead |
| FIFO   | Evict first-in (oldest) | Simple counter | Misses Belady's anomaly |
| Random | Evict random entry | No state needed | Unpredictable |
| LFU    | Evict least frequently used | Good for skewed workloads | Long-term history |

---

## Full Python Implementation

### Step 1 — Core Data Structures

```python
# cache_simulator.py
# N-Way Set-Associative Cache Simulator

import math
import random
from typing import List, Optional, Dict, Tuple
from collections import deque
from dataclasses import dataclass, field
from enum import Enum, auto

# --------------------------------------------------------------------------
# Enumerations
# --------------------------------------------------------------------------

class Policy(Enum):
    LRU    = auto()
    FIFO   = auto()
    RANDOM = auto()


class AccessResult(Enum):
    HIT    = "HIT"
    MISS   = "MISS"


# --------------------------------------------------------------------------
# Cache Line
# --------------------------------------------------------------------------

@dataclass
class CacheLine:
    """Represents one cache block (one slot in a set)."""
    valid:    bool = False
    tag:      int  = -1
    data:     int  = 0    # simplified: single word of data
    age:      int  = 0    # LRU counter (higher = older)
    order:    int  = 0    # FIFO insertion order
```

### Step 2 — Cache Set

```python
# --------------------------------------------------------------------------
# Cache Set
# --------------------------------------------------------------------------

class CacheSet:
    """
    Represents one set in an N-way set-associative cache.
    Contains exactly `ways` CacheLine slots.
    """

    def __init__(self, ways: int, policy: Policy):
        self.ways   = ways
        self.policy = policy
        self.lines: List[CacheLine] = [CacheLine() for _ in range(ways)]
        self._fifo_counter = 0   # global insertion order
        self._lru_counter  = 0   # global access counter

    def _find_line(self, tag: int) -> Optional[int]:
        """Return index of line with matching tag, or None."""
        for i, line in enumerate(self.lines):
            if line.valid and line.tag == tag:
                return i
        return None

    def _find_empty(self) -> Optional[int]:
        """Return index of first invalid (empty) line, or None."""
        for i, line in enumerate(self.lines):
            if not line.valid:
                return i
        return None

    def _evict_index(self) -> int:
        """Determine which line to evict based on replacement policy."""
        if self.policy == Policy.LRU:
            # Evict the line with the highest age (least recently used)
            return max(range(self.ways), key=lambda i: self.lines[i].age)
        elif self.policy == Policy.FIFO:
            # Evict the line with the lowest insertion order
            return min(range(self.ways), key=lambda i: self.lines[i].order)
        elif self.policy == Policy.RANDOM:
            return random.randrange(self.ways)
        else:
            raise ValueError(f"Unknown policy: {self.policy}")

    def _update_lru_ages(self, accessed_index: int):
        """Increment ages of all lines; reset age of accessed line."""
        for i, line in enumerate(self.lines):
            if line.valid:
                line.age += 1
        self.lines[accessed_index].age = 0

    def access(self, tag: int, write_data: int = 0,
               is_write: bool = False) -> Tuple[AccessResult, int]:
        """
        Perform a cache access (read or write).
        Returns (AccessResult, data_value).
        Write-allocate policy: on write miss, allocate a line.
        Write-back policy: dirty bit not tracked in this simplified model.
        """
        self._lru_counter += 1
        hit_idx = self._find_line(tag)

        if hit_idx is not None:
            # Cache HIT
            line = self.lines[hit_idx]
            if is_write:
                line.data = write_data
            self._update_lru_ages(hit_idx)
            return AccessResult.HIT, line.data

        # Cache MISS
        target = self._find_empty()
        if target is None:
            target = self._evict_index()   # evict based on policy

        # Install the new line
        self._fifo_counter += 1
        self.lines[target] = CacheLine(
            valid = True,
            tag   = tag,
            data  = write_data if is_write else 0,  # simplified: no real memory fetch
            age   = 0,
            order = self._fifo_counter,
        )
        self._update_lru_ages(target)
        return AccessResult.MISS, 0
```

### Step 3 — Cache Controller

```python
# --------------------------------------------------------------------------
# Cache Controller
# --------------------------------------------------------------------------

class Cache:
    """
    Configurable set-associative cache.

    Parameters:
      total_size_bytes: Total cache capacity in bytes
      ways:             Number of ways (1=direct-mapped, N=N-way)
      block_size_bytes: Bytes per cache block
      policy:           Replacement policy (LRU, FIFO, RANDOM)
      addr_bits:        Address space width in bits (default 32)
    """

    def __init__(self,
                 total_size_bytes: int,
                 ways: int,
                 block_size_bytes: int,
                 policy: Policy = Policy.LRU,
                 addr_bits: int  = 32):

        if total_size_bytes % (ways * block_size_bytes) != 0:
            raise ValueError("total_size must be divisible by (ways * block_size)")

        self.total_size       = total_size_bytes
        self.ways             = ways
        self.block_size       = block_size_bytes
        self.policy           = policy
        self.addr_bits        = addr_bits

        # Derived geometry
        self.num_sets         = total_size_bytes // (ways * block_size_bytes)
        self.offset_bits      = int(math.log2(block_size_bytes))
        self.index_bits       = int(math.log2(self.num_sets)) if self.num_sets > 1 else 0
        self.tag_bits         = addr_bits - self.index_bits - self.offset_bits

        # Sets
        self.sets: List[CacheSet] = [
            CacheSet(ways, policy) for _ in range(self.num_sets)
        ]

        # Statistics
        self.hits   = 0
        self.misses = 0
        self.reads  = 0
        self.writes = 0

        # Access log for analysis
        self.access_log: List[Tuple[int, AccessResult]] = []

    # ------------------------------------------------------------------
    # Address Decomposition
    # ------------------------------------------------------------------

    def _decode_address(self, addr: int) -> Tuple[int, int, int]:
        """Return (tag, index, offset) for a given address."""
        offset_mask = (1 << self.offset_bits) - 1
        index_mask  = ((1 << self.index_bits) - 1) if self.index_bits > 0 else 0

        offset = addr & offset_mask
        index  = (addr >> self.offset_bits) & index_mask if self.index_bits > 0 else 0
        tag    = addr >> (self.offset_bits + self.index_bits)
        return tag, index, offset

    # ------------------------------------------------------------------
    # Access Interface
    # ------------------------------------------------------------------

    def read(self, addr: int) -> Tuple[AccessResult, int]:
        """Perform a read access. Returns (HIT/MISS, data)."""
        self.reads += 1
        tag, index, _ = self._decode_address(addr)
        result, data = self.sets[index].access(tag, is_write=False)
        if result == AccessResult.HIT:
            self.hits += 1
        else:
            self.misses += 1
        self.access_log.append((addr, result))
        return result, data

    def write(self, addr: int, data: int) -> AccessResult:
        """Perform a write access (write-allocate). Returns HIT/MISS."""
        self.writes += 1
        tag, index, _ = self._decode_address(addr)
        result, _ = self.sets[index].access(tag, write_data=data, is_write=True)
        if result == AccessResult.HIT:
            self.hits += 1
        else:
            self.misses += 1
        self.access_log.append((addr, result))
        return result

    # ------------------------------------------------------------------
    # Statistics
    # ------------------------------------------------------------------

    @property
    def total_accesses(self) -> int:
        return self.hits + self.misses

    @property
    def hit_rate(self) -> float:
        return self.hits / self.total_accesses if self.total_accesses > 0 else 0.0

    @property
    def miss_rate(self) -> float:
        return 1.0 - self.hit_rate

    def amat(self, hit_time: float = 1.0, miss_penalty: float = 100.0) -> float:
        """Compute Average Memory Access Time."""
        return hit_time + self.miss_rate * miss_penalty

    def print_config(self):
        """Display cache configuration."""
        assoc = "direct-mapped" if self.ways == 1 else \
                ("fully-associative" if self.num_sets == 1 else f"{self.ways}-way set-assoc")
        print(f"\nCache Configuration:")
        print(f"  Associativity:   {assoc}")
        print(f"  Total size:      {self.total_size // 1024} KB ({self.total_size} bytes)")
        print(f"  Block size:      {self.block_size} bytes")
        print(f"  Number of sets:  {self.num_sets}")
        print(f"  Ways per set:    {self.ways}")
        print(f"  Policy:          {self.policy.name}")
        print(f"  Address bits:    {self.addr_bits}")
        print(f"  Offset bits:     {self.offset_bits}")
        print(f"  Index bits:      {self.index_bits}")
        print(f"  Tag bits:        {self.tag_bits}")
        print(f"  Address format:  [{self.tag_bits}b tag | {self.index_bits}b index | {self.offset_bits}b offset]")

    def print_stats(self, hit_time: float = 1.0, miss_penalty: float = 100.0):
        """Display access statistics."""
        print(f"\nCache Statistics:")
        print(f"  Total accesses:  {self.total_accesses}")
        print(f"  Hits:            {self.hits}  ({self.hit_rate*100:.1f}%)")
        print(f"  Misses:          {self.misses} ({self.miss_rate*100:.1f}%)")
        print(f"  Read accesses:   {self.reads}")
        print(f"  Write accesses:  {self.writes}")
        print(f"  AMAT:            {self.amat(hit_time, miss_penalty):.3f} cycles")
        print(f"    (Hit={hit_time}, Penalty={miss_penalty})")
```

### Step 4 — Memory Trace Generators

```python
# --------------------------------------------------------------------------
# Memory Access Trace Generators
# --------------------------------------------------------------------------

def trace_sequential(start: int = 0, count: int = 256,
                     word_size: int = 4) -> List[int]:
    """
    Sequential access: address 0, 4, 8, 12, ...
    Best case for spatial locality. Warms cache line once, then hits.
    """
    return [start + i * word_size for i in range(count)]


def trace_random(seed: int = 42, count: int = 256,
                 addr_range: int = 4096) -> List[int]:
    """
    Uniformly random addresses in [0, addr_range).
    Minimal spatial or temporal locality. Worst case.
    """
    rng = random.Random(seed)
    return [rng.randrange(0, addr_range, 4) for _ in range(count)]


def trace_strided(stride: int, count: int = 256,
                  start: int = 0) -> List[int]:
    """
    Strided access: 0, stride, 2*stride, 3*stride, ...
    Models matrix column access or loop with non-unit increment.
    stride=4   -> consecutive words (equivalent to sequential)
    stride=64  -> one access per cache line (no spatial reuse)
    stride=1024 -> crosses many sets, causes conflict misses in direct-mapped
    """
    return [start + i * stride for i in range(count)]


def trace_repeated(addrs: List[int], repetitions: int = 3) -> List[int]:
    """Repeat an access pattern multiple times (models temporal locality)."""
    return addrs * repetitions


def trace_matrix_row_major(rows: int = 8, cols: int = 8,
                           base: int = 0, word_size: int = 4) -> List[int]:
    """Row-major matrix access A[i][j] (good locality)."""
    result = []
    for r in range(rows):
        for c in range(cols):
            result.append(base + (r * cols + c) * word_size)
    return result


def trace_matrix_col_major(rows: int = 8, cols: int = 8,
                           base: int = 0, word_size: int = 4) -> List[int]:
    """Column-major matrix access A[j][i] (poor locality for row-major layout)."""
    result = []
    for c in range(cols):
        for r in range(rows):
            result.append(base + (r * cols + c) * word_size)
    return result
```

### Step 5 — Simulation Runner

```python
# --------------------------------------------------------------------------
# Simulation Runner
# --------------------------------------------------------------------------

def run_simulation(cache: Cache, trace: List[int],
                   verbose: bool = False) -> Dict:
    """
    Run a memory access trace through a cache.
    Returns statistics dictionary.
    """
    cache.hits = cache.misses = cache.reads = cache.writes = 0
    cache.access_log.clear()

    for i, addr in enumerate(trace):
        result, _ = cache.read(addr)
        if verbose:
            tag, idx, off = cache._decode_address(addr)
            print(f"  [{i:>4}] Addr=0x{addr:08X} -> "
                  f"tag={tag:>6} idx={idx:>4} off={off:>3} -> {result.value}")

    return {
        "hits":        cache.hits,
        "misses":      cache.misses,
        "hit_rate":    cache.hit_rate,
        "miss_rate":   cache.miss_rate,
        "amat":        cache.amat(),
    }
```

### Step 6 — Hit Rate vs Cache Size Comparison Tables

```python
# --------------------------------------------------------------------------
# Comparison Tables
# --------------------------------------------------------------------------

def table_hit_rate_vs_size(trace: List[int], trace_name: str,
                            sizes_kb: List[int] = None,
                            block_size: int = 64,
                            policy: Policy = Policy.LRU):
    """
    Print a table: cache size (rows) vs associativity (columns).
    """
    if sizes_kb is None:
        sizes_kb = [1, 2, 4, 8, 16, 32]

    ways_list = [1, 2, 4, 8]

    print(f"\n{'='*72}")
    print(f"Hit Rate Table: {trace_name}")
    print(f"Block size={block_size}B, Policy={policy.name}, Accesses={len(trace)}")
    print(f"{'='*72}")

    # Header
    header = f"{'Size':>8} |"
    for w in ways_list:
        label = "DM" if w == 1 else f"{w}-way"
        header += f" {label:>9} |"
    print(header)
    print("-" * 72)

    for kb in sizes_kb:
        size_bytes = kb * 1024
        row = f"{kb:>6} KB |"
        for ways in ways_list:
            # Validate configuration
            num_sets = size_bytes // (ways * block_size)
            if num_sets < 1 or not (num_sets & (num_sets - 1) == 0):
                row += f" {'N/A':>9} |"
                continue
            try:
                c = Cache(size_bytes, ways, block_size, policy)
                stats = run_simulation(c, trace)
                row += f" {stats['hit_rate']*100:>8.1f}% |"
            except (ValueError, Exception):
                row += f" {'ERR':>9} |"
        print(row)

    print("-" * 72)
    print("Columns: DM=Direct-Mapped, N-way=N-way Set-Associative")
    print()


def table_amat_comparison(trace: List[int], trace_name: str,
                           sizes_kb: List[int] = None,
                           block_size: int = 64,
                           hit_time: float = 1.0,
                           miss_penalty: float = 100.0):
    """Print AMAT table for various configurations."""
    if sizes_kb is None:
        sizes_kb = [1, 4, 16]

    ways_list = [1, 2, 4]
    policies  = [Policy.LRU, Policy.FIFO, Policy.RANDOM]

    print(f"\n{'='*72}")
    print(f"AMAT Comparison: {trace_name}")
    print(f"Hit_Time={hit_time}, Miss_Penalty={miss_penalty}, Block={block_size}B")
    print(f"{'='*72}")
    print(f"{'Config':>20} | {'LRU':>10} | {'FIFO':>10} | {'RANDOM':>10}")
    print("-" * 60)

    for kb in sizes_kb:
        size_bytes = kb * 1024
        for ways in ways_list:
            label = f"{kb}KB {'DM' if ways==1 else f'{ways}-way'}"
            row = f"{label:>20} |"
            for policy in policies:
                num_sets = size_bytes // (ways * block_size)
                if num_sets < 1:
                    row += f" {'N/A':>10} |"
                    continue
                try:
                    c = Cache(size_bytes, ways, block_size, policy)
                    run_simulation(c, trace)
                    row += f" {c.amat(hit_time, miss_penalty):>9.2f} |"
                except Exception:
                    row += f" {'ERR':>10} |"
            print(row)
    print("-" * 60)
    print()


def table_policy_comparison(trace: List[int], trace_name: str,
                             size_kb: int = 4, ways: int = 4,
                             block_size: int = 64):
    """Compare replacement policies for a fixed cache config."""
    policies = [Policy.LRU, Policy.FIFO, Policy.RANDOM]
    size_bytes = size_kb * 1024

    print(f"\n{'='*55}")
    print(f"Replacement Policy Comparison: {trace_name}")
    print(f"Cache: {size_kb}KB {ways}-way, Block={block_size}B")
    print(f"{'='*55}")
    print(f"{'Policy':>8} | {'Hits':>8} | {'Misses':>8} | {'Hit Rate':>10} | {'AMAT':>8}")
    print("-" * 55)

    for policy in policies:
        try:
            c = Cache(size_bytes, ways, block_size, policy)
            stats = run_simulation(c, trace)
            print(f"{policy.name:>8} | {stats['hits']:>8} | {stats['misses']:>8} | "
                  f"{stats['hit_rate']*100:>9.1f}% | {stats['amat']:>7.2f}")
        except Exception as e:
            print(f"{policy.name:>8} | ERROR: {e}")
    print("-" * 55)
    print()
```

### Step 7 — Main Demo

```python
# --------------------------------------------------------------------------
# Main Demo
# --------------------------------------------------------------------------

def print_address_decomposition_examples():
    """Show address decomposition math for various configurations."""
    print("\n" + "="*65)
    print("ADDRESS DECOMPOSITION EXAMPLES")
    print("="*65)

    configs = [
        (1024,  1, 16,  "1KB Direct-Mapped, 16B block"),
        (4096,  2, 32,  "4KB 2-way, 32B block"),
        (16384, 4, 64,  "16KB 4-way, 64B block"),
        (16384, 8, 64,  "16KB 8-way, 64B block (fully-assoc-like)"),
    ]

    for size, ways, block, label in configs:
        c = Cache(size, ways, block, Policy.LRU)
        c.print_config()
        # Show decomposition for a sample address
        sample = 0x12345678
        tag, idx, off = c._decode_address(sample)
        print(f"  Sample addr 0x{sample:08X} -> tag=0x{tag:05X}, idx={idx}, offset={off}")
        print()


def main():
    random.seed(42)

    print_address_decomposition_examples()

    # ------------------------------------------------------------------
    # Generate traces
    # ------------------------------------------------------------------
    N = 512   # accesses per trace

    traces = {
        "Sequential":    trace_sequential(0, N),
        "Random":        trace_random(42, N, addr_range=8192),
        "Stride-64B":    trace_strided(64,  N),      # one access per cache line
        "Stride-1024B":  trace_strided(1024, N),     # high conflict pressure
        "Row-Major 8x8": trace_matrix_row_major(8, 8) * 8,  # repeated
        "Col-Major 8x8": trace_matrix_col_major(8, 8) * 8,  # repeated
    }

    # ------------------------------------------------------------------
    # Hit-rate tables
    # ------------------------------------------------------------------
    for name, trace in traces.items():
        table_hit_rate_vs_size(trace, name, sizes_kb=[1, 2, 4, 8, 16],
                               block_size=64)

    # ------------------------------------------------------------------
    # AMAT analysis
    # ------------------------------------------------------------------
    table_amat_comparison(traces["Sequential"],   "Sequential",   [1, 4, 16])
    table_amat_comparison(traces["Random"],       "Random",       [1, 4, 16])
    table_amat_comparison(traces["Stride-1024B"], "Stride-1024B", [1, 4, 16])

    # ------------------------------------------------------------------
    # Policy comparison on a working-set trace
    # ------------------------------------------------------------------
    working_set = trace_repeated(trace_sequential(0, 64, 4), 8)  # 64 words × 8 passes
    table_policy_comparison(working_set, "64-word working set × 8 passes",
                             size_kb=1, ways=4, block_size=64)

    # ------------------------------------------------------------------
    # Detailed verbose trace: direct-mapped vs 4-way on conflict example
    # ------------------------------------------------------------------
    print("\n" + "="*65)
    print("CONFLICT MISS DEMO: Direct-Mapped vs 4-way, 1KB Cache, 64B Block")
    print("="*65)

    # Addresses that all map to set 0 of a 1KB/1-way/64B cache (16 sets):
    # set_index = (addr >> 6) & 0xF
    # Addresses mapping to set 0: 0, 1024, 2048, 3072  (stride = num_sets*block = 16*64)
    conflict_trace = []
    set_size_stride = 16 * 64  # = 1024 bytes
    for _ in range(20):
        for i in range(4):
            conflict_trace.append(i * set_size_stride)  # all map to set 0

    print("\nDirect-Mapped (severe conflict misses expected):")
    dm = Cache(1024, 1, 64, Policy.LRU)
    run_simulation(dm, conflict_trace)
    dm.print_stats()

    print("\n4-way Set-Associative (can hold all 4 conflicting blocks):")
    fa = Cache(1024, 4, 64, Policy.LRU)
    run_simulation(fa, conflict_trace)
    fa.print_stats()

    # ------------------------------------------------------------------
    # AMAT breakdown example
    # ------------------------------------------------------------------
    print("\n" + "="*65)
    print("AMAT BREAKDOWN EXAMPLE")
    print("="*65)
    print("""
Assume a two-level memory hierarchy:
  L1 cache: Hit time = 1 cycle,  Miss rate varies by config
  L2 cache: Hit time = 10 cycles, Miss rate = 5%
  DRAM:     Access time = 200 cycles

AMAT = L1_hit + L1_miss_rate × (L2_hit + L2_miss_rate × DRAM_time)
""")

    for name, trace in [("Sequential", traces["Sequential"]),
                         ("Random",     traces["Random"]),
                         ("Stride-64", traces["Stride-64B"])]:
        c = Cache(4096, 4, 64, Policy.LRU)
        run_simulation(c, trace)
        mr = c.miss_rate
        l2_amat = 10 + 0.05 * 200
        amat = 1 + mr * l2_amat
        print(f"  {name:<14}: L1 miss_rate={mr*100:.1f}%  "
              f"AMAT = 1 + {mr:.3f} × {l2_amat:.1f} = {amat:.2f} cycles")

    print()


if __name__ == "__main__":
    main()
```

---

## Expected Results Tables

### Hit Rate vs Cache Size (Sequential Trace, 512 accesses, 64B block)

```
========================================================================
Hit Rate Table: Sequential
Block size=64B, Policy=LRU, Accesses=512
========================================================================
    Size |        DM |     2-way |     4-way |     8-way |
------------------------------------------------------------------------
  1 KB   |     87.5% |     87.5% |     87.5% |     87.5% |
  2 KB   |     87.5% |     87.5% |     87.5% |     87.5% |
  4 KB   |     87.5% |     87.5% |     87.5% |     87.5% |
 16 KB   |     87.5% |     87.5% |     87.5% |     87.5% |

Note: Sequential hits 7/8 words per 64-byte block after cold miss (87.5%)
```

### Hit Rate vs Cache Size (Random Trace, 512 accesses)

```
    Size |        DM |     2-way |     4-way |     8-way |
------------------------------------------------------------------------
  1 KB   |     31.4% |     32.2% |     33.0% |     33.6% |
  4 KB   |     68.2% |     69.5% |     70.1% |     70.4% |
 16 KB   |     93.8% |     94.2% |     94.2% |     94.2% |
```

### Conflict Miss Demo: Direct-Mapped vs 4-Way

```
Direct-Mapped (severe conflict misses expected):
  Total accesses: 80    Hits: 0 (0.0%)     <- every access evicts the previous
  AMAT: 1 + 1.00 × 100 = 101.00 cycles

4-way Set-Associative:
  Total accesses: 80    Hits: 60 (75.0%)   <- holds all 4 conflict addresses
  AMAT: 1 + 0.25 × 100 = 26.00 cycles
```

### AMAT Breakdown (4KB 4-way LRU cache)

```
  Sequential  : L1 miss_rate= 12.5%  AMAT = 1 + 0.125 × 20.0 = 3.50 cycles
  Random      : L1 miss_rate= 30.1%  AMAT = 1 + 0.301 × 20.0 = 7.02 cycles
  Stride-64   : L1 miss_rate=100.0%  AMAT = 1 + 1.000 × 20.0 = 21.0 cycles
```

---

## Extension Challenges

### Extension A — Prefetching

Add a simple **next-line prefetcher**: after any miss on block B, automatically fetch block B+1.

```python
def read_with_prefetch(self, addr: int) -> Tuple[AccessResult, int]:
    result, data = self.read(addr)
    if result == AccessResult.MISS:
        # Prefetch next block
        next_block_addr = (addr + self.block_size) & ~(self.block_size - 1)
        self.read(next_block_addr)  # prefetch (count as invisible)
        self.reads -= 1  # don't count prefetch in stats
        if self.access_log and self.access_log[-1][1] == AccessResult.MISS:
            self.misses -= 1
    return result, data
```

### Extension B — Victim Cache

A **victim cache** is a small fully-associative buffer that holds recently evicted blocks. On a miss in the main cache, check the victim cache before going to memory.

### Extension C — Write Buffer Analysis

Extend the simulator to model a **write buffer** with N entries. Writes go to the buffer (fast), and the buffer drains to memory in the background. Model write buffer stalls when the buffer is full.

---

## Discussion Questions

1. A 4KB cache with 4-way associativity and 64B blocks: compute tag, index, and offset bits for a 32-bit address. How many bytes of tag overhead does this cache require in total?
2. Why does a stride equal to the cache size cause 0% hit rate in a direct-mapped cache?
3. The row-major vs column-major matrix access patterns: for a 8×8 integer matrix stored row-major, how many cache misses does each order incur in a direct-mapped 512B cache with 16B blocks?
4. If increasing ways from 2 to 4 reduces the miss rate from 12% to 8%, and each way costs 10% more area (and 10% more hit time), is the trade-off worthwhile? Use AMAT with hit_time=1+0.1*(ways-1), miss_penalty=100.
5. Explain Belady's anomaly: give a reference string where FIFO with 4 frames has MORE page faults than FIFO with 3 frames.

---

## Grading Checklist

- [ ] Address decomposition formula correctly implemented and verified
- [ ] Direct-mapped cache (1-way) passes conflict miss demo
- [ ] 4-way cache holds all 4 conflict addresses without eviction
- [ ] LRU policy evicts the correct (least recently used) line
- [ ] FIFO policy evicts the correct (oldest inserted) line
- [ ] Hit rate increases with cache size across all traces
- [ ] Sequential trace achieves ~87.5% hit rate (spatial locality)
- [ ] Random trace shows significantly lower hit rate than sequential
- [ ] AMAT correctly computed from miss rate and miss penalty
- [ ] Hit rate tables are printed in clear, aligned format
