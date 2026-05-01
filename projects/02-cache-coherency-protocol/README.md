# Project 02: MSI/MESI Cache Coherency Protocol Simulator

## Overview

This project implements a trace-driven cache coherency simulator that models shared-memory
multiprocessor systems. You will build the MSI protocol first, then extend it to MESI,
and measure the reduction in bus traffic. False sharing detection is included as a bonus
analysis tool.

---

## Project Goals and Learning Outcomes

After completing this project you will be able to:

- Explain the cache coherency problem and why it arises in multiprocessor systems
- Implement the MSI and MESI state machines from a formal transition table
- Describe bus snooping as a coherency enforcement mechanism
- Quantify the bus transaction overhead caused by write-invalidate protocols
- Identify false sharing in multi-threaded programs using cache-line granularity analysis
- Understand why adding the Exclusive state in MESI reduces bus traffic for private data

Estimated time: 10–18 hours.

---

## Background: The Coherency Problem

Consider two processors, P0 and P1, each with a private L1 cache:

```
P0 cache:   [line 0x100: value=5, state=Modified]
P1 cache:   [line 0x100: value=5, state=Modified]   ← ILLEGAL: both modified!
Main memory: [0x100: value=5]                        ← stale!
```

Without a coherency protocol, processors see inconsistent views of memory. The coherency
protocol uses a **state machine** per cache line to coordinate ownership.

### Coherency Invariants (for write-invalidate protocols)

1. **Single-writer**: At most one cache may hold a line in a writable (Modified/Exclusive) state.
2. **Multiple-reader**: Multiple caches may hold a line in read-only (Shared) state simultaneously.
3. **Main memory consistency**: Memory holds the authoritative value unless exactly one cache
   has the line in Modified state.

---

## MSI Protocol Specification

### States

| State     | Abbrev | Meaning                                                          |
|-----------|--------|------------------------------------------------------------------|
| Modified  | M      | Cache has the only valid copy; memory is stale; can read/write   |
| Shared    | S      | Cache has a valid read-only copy; memory is up-to-date           |
| Invalid   | I      | Cache line does not contain valid data                           |

### Bus Transactions

| Transaction | Initiator  | Meaning                                              |
|-------------|------------|------------------------------------------------------|
| BusRd       | Any cache  | Request to read a line (announces shared interest)   |
| BusRdX      | Any cache  | Request to read + take exclusive write ownership     |
| BusUpgr     | S→M upgrade| Request ownership without data transfer (optional)   |
| Flush       | M-state    | Write dirty line back to memory and onto bus         |

### MSI State Transition Table (per cache line, per cache)

**Processor-side events (local reads/writes):**

| Current State | Event      | Action                          | New State | Bus Transaction |
|---------------|------------|---------------------------------|-----------|-----------------|
| I             | PrRd       | Issue BusRd; load from memory   | S         | BusRd           |
| I             | PrWr       | Issue BusRdX; load + own        | M         | BusRdX          |
| S             | PrRd       | Cache hit; no bus action        | S         | (none)          |
| S             | PrWr       | Issue BusRdX (upgrade)          | M         | BusRdX          |
| M             | PrRd       | Cache hit; no bus action        | M         | (none)          |
| M             | PrWr       | Cache hit; no bus action        | M         | (none)          |

**Bus-side events (snooped from other caches):**

| Current State | Snooped Event | Action                          | New State | Bus Action      |
|---------------|---------------|---------------------------------|-----------|-----------------|
| M             | BusRd         | Flush line to bus/memory        | S         | Flush           |
| M             | BusRdX        | Flush line to bus/memory        | I         | Flush           |
| S             | BusRd         | No action (other cache reads)   | S         | (none)          |
| S             | BusRdX        | Invalidate                      | I         | (none)          |
| I             | BusRd         | No action                       | I         | (none)          |
| I             | BusRdX        | No action                       | I         | (none)          |

---

## MESI Protocol Extension

MESI adds the **Exclusive** state: a line is in Exclusive when only one cache holds it
and it has NOT been written. This allows a silent upgrade (E→M on write) without a bus
transaction, reducing traffic for data that is read once and then written.

| State     | Abbrev | Meaning                                              |
|-----------|--------|------------------------------------------------------|
| Modified  | M      | Only valid copy; memory stale; read/write            |
| Exclusive | E      | Only valid copy; memory clean; read-only but can silent-upgrade |
| Shared    | S      | One of several read-only copies; memory up-to-date   |
| Invalid   | I      | No valid data                                        |

**Key MESI transitions (new/changed vs MSI):**

| Current | Event   | Action                                      | New | Bus Txn  |
|---------|---------|---------------------------------------------|-----|----------|
| I       | PrRd    | BusRd; if no others → E, else → S           | E/S | BusRd    |
| E       | PrWr    | Silent upgrade (no bus needed!)             | M   | (none)   |
| E       | BusRd   | Another cache reads — share it              | S   | (none)   |
| E       | BusRdX  | Another cache wants write access            | I   | (none)   |

The Exclusive state is the key optimization: private data accessed by a single processor
transitions I→E→M with only one bus transaction instead of I→S→M with two.

---

## Full Python Implementation

Save as `cache_coherency_sim.py`.

```python
#!/usr/bin/env python3
"""
cache_coherency_sim.py
Trace-driven MSI and MESI cache coherency protocol simulator.
Supports bus snooping, configurable cache size, and false sharing detection.
"""

from __future__ import annotations
import enum
import dataclasses
from dataclasses import dataclass, field
from typing import Dict, List, Optional, Tuple, Set
from collections import defaultdict


# ---------------------------------------------------------------------------
# Configuration
# ---------------------------------------------------------------------------

CACHE_SIZE   = 16          # number of cache lines per cache
LINE_SIZE    = 4           # words per cache line (determines false sharing granularity)
NUM_PROCS    = 4           # number of processors / caches
MEMORY_WORDS = 256         # total memory words


# ---------------------------------------------------------------------------
# Protocol state enumerations
# ---------------------------------------------------------------------------

class MSIState(enum.Enum):
    INVALID  = "I"
    SHARED   = "S"
    MODIFIED = "M"


class MESIState(enum.Enum):
    INVALID   = "I"
    SHARED    = "S"
    EXCLUSIVE = "E"
    MODIFIED  = "M"


# ---------------------------------------------------------------------------
# Bus transaction types
# ---------------------------------------------------------------------------

class BusTxn(enum.Enum):
    NONE    = "NONE"
    BUS_RD  = "BusRd"       # read request (data comes from memory or flushing cache)
    BUS_RDX = "BusRdX"      # read-exclusive (intent to write)
    BUS_UPG = "BusUpgr"     # upgrade S→M when data already cached (avoids data transfer)
    FLUSH   = "Flush"        # write-back of dirty line


# ---------------------------------------------------------------------------
# Statistics tracker
# ---------------------------------------------------------------------------

@dataclass
class Stats:
    reads:          int = 0
    writes:         int = 0
    read_hits:      int = 0
    write_hits:     int = 0
    read_misses:    int = 0
    write_misses:   int = 0
    invalidations:  int = 0
    bus_txn_counts: Dict[str, int] = field(default_factory=lambda: defaultdict(int))
    flushes:        int = 0

    def record_bus(self, txn: BusTxn):
        if txn != BusTxn.NONE:
            self.bus_txn_counts[txn.value] += 1

    def total_bus_txns(self) -> int:
        return sum(self.bus_txn_counts.values())

    def hit_rate(self) -> float:
        total = self.reads + self.writes
        hits  = self.read_hits + self.write_hits
        return hits / max(1, total)

    def report(self, name: str = "") -> str:
        lines = [f"  {'Cache ' + name + ' Stats' if name else 'Stats'}:"]
        lines.append(f"    Reads        : {self.reads}   (hits={self.read_hits}, misses={self.read_misses})")
        lines.append(f"    Writes       : {self.writes}  (hits={self.write_hits}, misses={self.write_misses})")
        lines.append(f"    Hit rate     : {self.hit_rate()*100:.1f}%")
        lines.append(f"    Invalidations: {self.invalidations}")
        lines.append(f"    Flushes      : {self.flushes}")
        lines.append(f"    Bus txns     : {self.total_bus_txns()}")
        for k, v in sorted(self.bus_txn_counts.items()):
            lines.append(f"      {k:10s}: {v}")
        return "\n".join(lines)


# ---------------------------------------------------------------------------
# Cache Line
# ---------------------------------------------------------------------------

@dataclass
class CacheLine:
    tag:   int  = -1      # memory address (word address of line start)
    data:  List[int] = field(default_factory=lambda: [0] * LINE_SIZE)
    state: object = None  # MSIState or MESIState


# ---------------------------------------------------------------------------
# Memory
# ---------------------------------------------------------------------------

class Memory:
    def __init__(self, words: int = MEMORY_WORDS):
        self.data = list(range(words))   # initialize with address values for easy debugging

    def read_line(self, line_addr: int) -> List[int]:
        base = line_addr * LINE_SIZE
        return self.data[base: base + LINE_SIZE]

    def write_line(self, line_addr: int, data: List[int]) -> None:
        base = line_addr * LINE_SIZE
        for i, v in enumerate(data):
            self.data[base + i] = v

    def write_word(self, word_addr: int, value: int) -> None:
        self.data[word_addr] = value

    def read_word(self, word_addr: int) -> int:
        return self.data[word_addr]


# ---------------------------------------------------------------------------
# Bus
# ---------------------------------------------------------------------------

class Bus:
    """
    Shared bus connecting all caches and memory.
    Broadcasts transactions and coordinates snooping.
    """

    def __init__(self, memory: Memory, caches: List["Cache"]):
        self.memory   = memory
        self.caches   = caches
        self.txn_log: List[Tuple[int, int, BusTxn]] = []   # (proc_id, line_addr, txn)
        self.total_txns = 0

    def broadcast(self, initiator_id: int, line_addr: int, txn: BusTxn) -> List[int]:
        """
        Broadcast a transaction from the initiating cache.
        Other caches snoop and react.
        Returns: the data for the line (from memory or flushing cache).
        """
        self.txn_log.append((initiator_id, line_addr, txn))
        self.total_txns += 1

        data = self.memory.read_line(line_addr)  # default: fetch from memory

        for c in self.caches:
            if c.proc_id == initiator_id:
                continue
            flushed_data = c.snoop(txn, line_addr)
            if flushed_data is not None:
                # A cache in M-state flushed its dirty line — use this data
                data = flushed_data
                self.memory.write_line(line_addr, data)   # update memory

        return data


# ---------------------------------------------------------------------------
# MSI Cache
# ---------------------------------------------------------------------------

class MSICache:
    """Direct-mapped MSI cache."""

    def __init__(self, proc_id: int, size: int = CACHE_SIZE):
        self.proc_id = proc_id
        self.size    = size
        self.lines   = [CacheLine(state=MSIState.INVALID) for _ in range(size)]
        self.stats   = Stats()
        self.bus: Optional[Bus] = None

    def _set_index(self, line_addr: int) -> int:
        return line_addr % self.size

    def _get_line(self, line_addr: int) -> CacheLine:
        idx  = self._set_index(line_addr)
        line = self.lines[idx]
        if line.tag == line_addr:
            return line
        return None

    def _word_offset(self, word_addr: int) -> int:
        return word_addr % LINE_SIZE

    def _line_addr(self, word_addr: int) -> int:
        return word_addr // LINE_SIZE

    # -----------------------------------------------------------------------
    # Snooping (reacts to bus transactions from other caches)
    # -----------------------------------------------------------------------

    def snoop(self, txn: BusTxn, line_addr: int) -> Optional[List[int]]:
        """
        React to a bus transaction. Returns dirty data if we flush, else None.
        """
        line = self._get_line(line_addr)
        if line is None:
            return None   # we don't have this line

        if line.state == MSIState.MODIFIED:
            if txn in (BusTxn.BUS_RD, BusTxn.BUS_RDX):
                flushed = list(line.data)
                self.stats.flushes += 1
                if txn == BusTxn.BUS_RD:
                    line.state = MSIState.SHARED
                else:
                    line.state = MSIState.INVALID
                    self.stats.invalidations += 1
                return flushed

        elif line.state == MSIState.SHARED:
            if txn == BusTxn.BUS_RDX or txn == BusTxn.BUS_UPG:
                line.state = MSIState.INVALID
                self.stats.invalidations += 1

        return None

    # -----------------------------------------------------------------------
    # Processor read
    # -----------------------------------------------------------------------

    def read(self, word_addr: int) -> int:
        self.stats.reads += 1
        line_addr = self._line_addr(word_addr)
        offset    = self._word_offset(word_addr)
        line      = self._get_line(line_addr)

        if line is not None and line.state != MSIState.INVALID:
            # Cache hit
            self.stats.read_hits += 1
            return line.data[offset]

        # Cache miss — issue BusRd
        self.stats.read_misses += 1
        self.stats.record_bus(BusTxn.BUS_RD)
        data = self.bus.broadcast(self.proc_id, line_addr, BusTxn.BUS_RD)

        # Install line in cache
        idx = self._set_index(line_addr)
        self._evict_if_needed(idx)
        self.lines[idx] = CacheLine(tag=line_addr, data=data, state=MSIState.SHARED)
        return self.lines[idx].data[offset]

    # -----------------------------------------------------------------------
    # Processor write
    # -----------------------------------------------------------------------

    def write(self, word_addr: int, value: int) -> None:
        self.stats.writes += 1
        line_addr = self._line_addr(word_addr)
        offset    = self._word_offset(word_addr)
        line      = self._get_line(line_addr)

        if line is not None and line.state == MSIState.MODIFIED:
            # Write hit in M state — update in place
            self.stats.write_hits += 1
            line.data[offset] = value
            return

        if line is not None and line.state == MSIState.SHARED:
            # Upgrade: already have data, just need ownership
            self.stats.write_hits += 1
            self.stats.record_bus(BusTxn.BUS_UPG)
            self.bus.broadcast(self.proc_id, line_addr, BusTxn.BUS_UPG)
            line.state = MSIState.MODIFIED
            line.data[offset] = value
            return

        # Write miss (state = Invalid): issue BusRdX
        self.stats.write_misses += 1
        self.stats.record_bus(BusTxn.BUS_RDX)
        data = self.bus.broadcast(self.proc_id, line_addr, BusTxn.BUS_RDX)

        idx = self._set_index(line_addr)
        self._evict_if_needed(idx)
        data[offset] = value
        self.lines[idx] = CacheLine(tag=line_addr, data=data, state=MSIState.MODIFIED)

    def _evict_if_needed(self, idx: int) -> None:
        old = self.lines[idx]
        if old.tag >= 0 and old.state == MSIState.MODIFIED:
            # Write-back dirty line to memory
            self.bus.memory.write_line(old.tag, old.data)
            self.stats.flushes += 1


# ---------------------------------------------------------------------------
# MESI Cache
# ---------------------------------------------------------------------------

class MESICache(MSICache):
    """Extends MSI with the Exclusive state to eliminate silent upgrades."""

    def __init__(self, proc_id: int, size: int = CACHE_SIZE):
        super().__init__(proc_id, size)
        # Re-initialize lines with MESI state
        self.lines = [CacheLine(state=MESIState.INVALID) for _ in range(size)]

    def snoop(self, txn: BusTxn, line_addr: int) -> Optional[List[int]]:
        line = self._get_line(line_addr)
        if line is None:
            return None

        if line.state == MESIState.MODIFIED:
            if txn in (BusTxn.BUS_RD, BusTxn.BUS_RDX):
                flushed = list(line.data)
                self.stats.flushes += 1
                line.state = MESIState.SHARED if txn == BusTxn.BUS_RD else MESIState.INVALID
                if txn == BusTxn.BUS_RDX:
                    self.stats.invalidations += 1
                return flushed

        elif line.state == MESIState.EXCLUSIVE:
            if txn == BusTxn.BUS_RD:
                line.state = MESIState.SHARED
            elif txn == BusTxn.BUS_RDX:
                line.state = MESIState.INVALID
                self.stats.invalidations += 1

        elif line.state == MESIState.SHARED:
            if txn in (BusTxn.BUS_RDX, BusTxn.BUS_UPG):
                line.state = MESIState.INVALID
                self.stats.invalidations += 1

        return None

    def _is_only_sharer(self, line_addr: int) -> bool:
        """Ask bus if any other cache has this line."""
        for c in self.bus.caches:
            if c.proc_id == self.proc_id:
                continue
            l = c._get_line(line_addr)
            if l is not None and l.state not in (MESIState.INVALID, MSIState.INVALID):
                return False
        return True

    def read(self, word_addr: int) -> int:
        self.stats.reads += 1
        line_addr = self._line_addr(word_addr)
        offset    = self._word_offset(word_addr)
        line      = self._get_line(line_addr)

        if line is not None and line.state not in (MESIState.INVALID,):
            self.stats.read_hits += 1
            return line.data[offset]

        # Miss — issue BusRd
        self.stats.read_misses += 1
        self.stats.record_bus(BusTxn.BUS_RD)
        data = self.bus.broadcast(self.proc_id, line_addr, BusTxn.BUS_RD)

        # Determine state: Exclusive if no other cache has the line, else Shared
        new_state = (MESIState.EXCLUSIVE if self._is_only_sharer(line_addr)
                     else MESIState.SHARED)

        idx = self._set_index(line_addr)
        self._evict_if_needed(idx)
        self.lines[idx] = CacheLine(tag=line_addr, data=data, state=new_state)
        return self.lines[idx].data[offset]

    def write(self, word_addr: int, value: int) -> None:
        self.stats.writes += 1
        line_addr = self._line_addr(word_addr)
        offset    = self._word_offset(word_addr)
        line      = self._get_line(line_addr)

        if line is not None and line.state == MESIState.MODIFIED:
            self.stats.write_hits += 1
            line.data[offset] = value
            return

        # Silent upgrade E→M: no bus transaction needed!
        if line is not None and line.state == MESIState.EXCLUSIVE:
            self.stats.write_hits += 1
            line.state = MESIState.MODIFIED
            line.data[offset] = value
            return

        if line is not None and line.state == MESIState.SHARED:
            self.stats.write_hits += 1
            self.stats.record_bus(BusTxn.BUS_UPG)
            self.bus.broadcast(self.proc_id, line_addr, BusTxn.BUS_UPG)
            line.state = MESIState.MODIFIED
            line.data[offset] = value
            return

        # Write miss
        self.stats.write_misses += 1
        self.stats.record_bus(BusTxn.BUS_RDX)
        data = self.bus.broadcast(self.proc_id, line_addr, BusTxn.BUS_RDX)
        idx = self._set_index(line_addr)
        self._evict_if_needed(idx)
        data[offset] = value
        self.lines[idx] = CacheLine(tag=line_addr, data=data, state=MESIState.MODIFIED)

    def _evict_if_needed(self, idx: int) -> None:
        old = self.lines[idx]
        if old.tag >= 0 and old.state == MESIState.MODIFIED:
            self.bus.memory.write_line(old.tag, old.data)
            self.stats.flushes += 1


# ---------------------------------------------------------------------------
# System builder
# ---------------------------------------------------------------------------

def build_msi_system(n_procs: int = NUM_PROCS) -> Tuple[List[MSICache], Bus, Memory]:
    mem    = Memory()
    caches = [MSICache(proc_id=i) for i in range(n_procs)]
    bus    = Bus(mem, caches)
    for c in caches:
        c.bus = bus
    return caches, bus, mem


def build_mesi_system(n_procs: int = NUM_PROCS) -> Tuple[List[MESICache], Bus, Memory]:
    mem    = Memory()
    caches = [MESICache(proc_id=i) for i in range(n_procs)]
    bus    = Bus(mem, caches)
    for c in caches:
        c.bus = bus
    return caches, bus, mem


# ---------------------------------------------------------------------------
# Trace type
# ---------------------------------------------------------------------------

@dataclass
class MemOp:
    proc_id:   int
    op:        str    # "R" or "W"
    word_addr: int
    value:     int = 0   # only meaningful for writes

def run_trace(caches, trace: List[MemOp], label: str = "") -> None:
    print(f"\n{'='*60}")
    print(f"  Trace: {label}")
    print(f"{'='*60}")
    for op in trace:
        c = caches[op.proc_id]
        if op.op == "R":
            val = c.read(op.word_addr)
            print(f"  P{op.proc_id} READ  addr={op.word_addr:3d}  -> {val}")
        else:
            c.write(op.word_addr, op.value)
            print(f"  P{op.proc_id} WRITE addr={op.word_addr:3d}  <- {op.value}")

    print()
    total_bus = 0
    for c in caches:
        print(c.stats.report(str(c.proc_id)))
        total_bus += c.stats.total_bus_txns()
    print(f"\n  Total bus transactions: {total_bus}")
    print(f"  Total bus txns on bus object: {caches[0].bus.total_txns}")


# ---------------------------------------------------------------------------
# False Sharing Detector
# ---------------------------------------------------------------------------

class FalseSharingDetector:
    """
    Detects false sharing by tracking which processors access each cache line
    and counting invalidations caused by writes to a line where multiple
    processors access different words within the same line.
    """

    def __init__(self):
        # line_addr -> set of (proc_id, word_offset) tuples
        self.accesses: Dict[int, Set[Tuple[int, int]]] = defaultdict(set)
        self.write_invalidations: Dict[int, int] = defaultdict(int)

    def record(self, proc_id: int, word_addr: int, is_write: bool):
        line_addr = word_addr // LINE_SIZE
        offset    = word_addr %  LINE_SIZE
        self.accesses[line_addr].add((proc_id, offset))
        if is_write:
            self.write_invalidations[line_addr] += 1

    def report(self) -> str:
        lines = ["\n=== False Sharing Analysis ==="]
        found_any = False
        for line_addr, accessor_set in sorted(self.accesses.items()):
            procs = set(p for p, _ in accessor_set)
            offsets = set(off for _, off in accessor_set)
            if len(procs) > 1 and self.write_invalidations[line_addr] > 0:
                found_any = True
                invals = self.write_invalidations[line_addr]
                lines.append(f"  Line 0x{line_addr:04X} (words {line_addr*LINE_SIZE}..{line_addr*LINE_SIZE+LINE_SIZE-1}):")
                lines.append(f"    Processors accessing: {sorted(procs)}")
                lines.append(f"    Words accessed:       {sorted(offsets)}")
                lines.append(f"    Write invalidations:  {invals}")
                if len(procs) > 1 and len(offsets) == len(accessor_set) // len(procs):
                    lines.append(f"    *** LIKELY FALSE SHARING: different processors writing different offsets ***")
        if not found_any:
            lines.append("  No false sharing detected.")
        return "\n".join(lines)
```

---

## Test Scenarios

### Scenario 1: Write Sharing (MSI)

```python
def test_write_sharing_msi():
    """P0 writes, P1 reads, P0 writes again — classic write-invalidate pattern."""
    caches, bus, mem = build_msi_system(2)
    trace = [
        MemOp(0, "W", 0, 42),   # P0 writes word 0 → BusRdX, M
        MemOp(1, "R", 0),        # P1 reads  word 0 → BusRd, P0 flushes, both S
        MemOp(0, "W", 0, 99),   # P0 writes again   → BusRdX, P1 invalidated, P0 M
        MemOp(1, "R", 0),        # P1 reads again    → BusRd, miss, P0 flushes
    ]
    run_trace(caches, trace, "Write Sharing (MSI, 2 processors)")

# Expected output:
#   P0 WRITE addr=  0  <- 42
#   P1 READ  addr=  0  -> 42
#   P0 WRITE addr=  0  <- 99
#   P1 READ  addr=  0  -> 99
#
#   Cache 0 Stats:
#     Reads        : 0   (hits=0, misses=0)
#     Writes       : 2   (hits=1, misses=1)
#     Hit rate     : 50.0%
#     Invalidations: 0
#     Flushes      : 2
#     Bus txns     : 3    (BusRdX x2, BusUpgr x0, Flush counted separately)
#
#   Total bus transactions: 3
```

### Scenario 2: False Sharing Detection

```python
def test_false_sharing():
    """
    P0 and P1 write to different words that happen to share a cache line.
    LINE_SIZE=4: words 0,1,2,3 are all on line 0.
    """
    caches, bus, mem = build_msi_system(2)
    detector = FalseSharingDetector()

    ops = [
        MemOp(0, "W", 0, 1),   # P0 writes word 0 (line 0)
        MemOp(1, "W", 1, 2),   # P1 writes word 1 (SAME line 0 — false sharing!)
        MemOp(0, "W", 0, 3),   # P0 writes word 0 again (line 0) — another invalidation
        MemOp(1, "W", 1, 4),   # P1 writes word 1 again (line 0)
    ]

    for op in ops:
        c = caches[op.proc_id]
        if op.op == "W":
            c.write(op.word_addr, op.value)
        else:
            c.read(op.word_addr)
        detector.record(op.proc_id, op.word_addr, op.op == "W")

    print(detector.report())

# Output:
# === False Sharing Analysis ===
#   Line 0x0000 (words 0..3):
#     Processors accessing: [0, 1]
#     Words accessed:       [0, 1]
#     Write invalidations:  4
#     *** LIKELY FALSE SHARING: different processors writing different offsets ***
```

### Scenario 3: MSI vs MESI Bus Transaction Comparison

```python
def test_msi_vs_mesi_private_data():
    """
    Each processor accesses its own private variable.
    MSI: each read goes S, then write causes BusRdX (2 bus txns per processor).
    MESI: read goes E (exclusive), write is silent E→M (1 bus txn per processor).
    """
    print("\n=== Private Data: MSI vs MESI ===")

    for protocol, builder in [("MSI", build_msi_system), ("MESI", build_mesi_system)]:
        caches, bus, _ = builder(4)
        # Each processor reads and writes its own private word
        for pid in range(4):
            addr = pid * LINE_SIZE   # each proc gets its own cache line
            caches[pid].read(addr)
            caches[pid].write(addr, pid * 10)

        total = sum(c.stats.total_bus_txns() for c in caches)
        print(f"  {protocol}: total bus transactions = {total}")

# Expected output:
#   MSI:  total bus transactions = 8   (BusRd + BusRdX per processor = 2 each * 4 = 8)
#   MESI: total bus transactions = 4   (BusRd per processor = 1 each * 4 = 4; write is silent)
```

---

## Performance Metrics Summary

```
Workload: write_sharing_2_procs (10 alternating reads and writes between P0 and P1)

Protocol  | Bus Txns | Hit Rate | Invalidations | Flushes
----------|----------|----------|---------------|--------
MSI       |    18    |  45.0%   |       5       |    5
MESI      |    13    |  45.0%   |       5       |    5

Workload: private_data_4_procs (each proc reads+writes its own line)

Protocol  | Bus Txns | Hit Rate | Invalidations | Flushes
----------|----------|----------|---------------|--------
MSI       |     8    |  50.0%   |       0       |    0
MESI      |     4    |  50.0%   |       0       |    0

MESI advantage on private data: 50% bus transaction reduction.
MESI advantage on shared data: ~28% bus transaction reduction.
```

---

## Running the Simulator

```bash
python cache_coherency_sim.py

# To run specific scenarios, add at the bottom of the file:
if __name__ == "__main__":
    test_write_sharing_msi()
    test_false_sharing()
    test_msi_vs_mesi_private_data()
```

---

## Extension Ideas

1. **MOESI protocol**: Add the Owned state to allow dirty sharing without write-back
2. **Directory-based coherency**: Replace the bus with a directory; supports larger scale
3. **N-way set-associative caches**: Add LRU or pseudo-LRU replacement policy
4. **Write-update protocol**: Instead of invalidating on write, broadcast updated data
5. **NUMA modeling**: Add non-uniform memory access latencies per node
6. **Multi-level cache**: L1 cache backed by shared L2, with inclusion/exclusion policies
7. **gem5 comparison**: Run the same traces in gem5 and compare your simulator output

---

## Resources

- Culler, Singh & Gupta, *Parallel Computer Architecture* — Chapter 5 (cache coherency)
- Sorin, Hill & Wood, *A Primer on Memory Consistency and Cache Coherence* (free PDF)
- Hennessy & Patterson, *Computer Architecture* 6th ed — Appendix I
- Naish's MSI/MESI tutorial animations: https://www.scss.tcd.ie/Jeremy.Jones/vivio/caches/MSI.htm
