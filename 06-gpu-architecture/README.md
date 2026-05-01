# GPU ARCHITECTURE

## Module Overview

**Duration:** 5-7 days
**Prerequisites:** 03-cpu-architecture/, 04-memory-systems/
**Outcomes:**
- Explain SIMT execution and warps
- Reason about memory coalescing and occupancy
- Map a kernel to GPU resources

## Core Topics

### SIMT Execution

- Threads are grouped into warps that execute in lockstep
- Divergence serializes paths and reduces effective throughput
- Schedulers hide latency by switching between active warps

### GPU Memory Model

- Global, shared, and local memory have very different latency and bandwidth
- Coalesced accesses and shared-memory tiling are essential for performance
- Register pressure and occupancy trade off against each other

### Kernel Performance

- Launch configuration determines parallelism and resource usage
- Synchronization, atomics, and reduction patterns shape scalability
- Tensor cores accelerate matrix operations when data layout matches hardware

## Practice

- Explain why warp divergence hurts performance in a branch-heavy kernel
- Compare coalesced and uncoalesced accesses on a simple matrix loop
- Estimate occupancy from registers, shared memory, and block size
- Sketch a tiled matrix multiply kernel and identify reuse opportunities

## Lab

- Write a tiny matrix multiply kernel and reason about thread/block mapping before benchmarking.

## Assessment

- You should be able to explain why a GPU is fast on regular data-parallel work and slow on divergent control flow.

## Next Step

- Continue with 07-tpu-ai-accelerators/
