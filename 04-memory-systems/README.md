# MEMORY SYSTEMS

## Module Overview

**Duration:** 4-6 days
**Prerequisites:** 02-computer-organization/
**Outcomes:**
- Explain cache hierarchy behavior
- Reason about virtual memory and TLBs
- Analyze locality and memory performance

## Core Topics

### Cache Hierarchy

- L1, L2, L3, and main memory form a latency hierarchy
- Spatial and temporal locality determine hit rates
- Replacement and write policies strongly affect performance

### Virtual Memory

- Page tables map virtual addresses to physical frames
- TLBs cache recent translations and reduce address-translation overhead
- Page faults and working-set size shape system responsiveness

### Memory Optimization

- Prefetching and blocking improve reuse and bandwidth efficiency
- NUMA placement changes access latency across sockets
- False sharing and poor access patterns can dominate runtime

## Practice

- Calculate hit rate and average memory access time for sample traces
- Translate virtual addresses through a page table walk
- Identify causes of thrashing in a memory trace
- Compare write-through, write-back, and write-allocate policies

## Lab

- Build a small cache simulator and test hit rates on sequential versus random access patterns.

## Assessment

- You should be able to explain why locality, TLBs, and page tables matter to real programs.

## Next Step

- Continue with 05-storage-systems/
