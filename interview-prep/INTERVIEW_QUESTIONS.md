# 🎯 **INTERVIEW PREP: 50+ Real Questions**

---

## 🔴 **EASY (15 Questions)**

### **1. What is a CPU pipeline? Explain with an example.**

**Expected Answer:**
A pipeline divides instruction execution into stages that work in parallel.

```
Traditional (5 cycles/instruction):
1-2-3-4-5 | 1-2-3-4-5

Pipelined (1 instruction/cycle after fill):
1 2 3 4 5
  1 2 3 4 5
    1 2 3 4 5
```

**Key Points:**
- Throughput increases from 0.2 to 1.0 instructions/cycle
- Latency still ~5 cycles
- Hazards reduce effective throughput

---

### **2. What are the three types of pipeline hazards?**

**Answer:**

| Type | Example | Impact | Solution |
|------|---------|--------|----------|
| **Data** | `Add R1, R2, R3; Sub R4, R1, R5` | R1 not ready | Forwarding/Stalling |
| **Control** | `Branch; Next instruction?` | Direction unknown | Prediction/Flushing |
| **Resource** | Two instructions need ALU | Conflict | Duplicate/Stall |

---

### **3. Why do CPUs have multiple cache levels (L1, L2, L3)?**

**Answer:** Trade-off between speed and size:
- **L1 (32 KB):** Fast (4 cycles) but tiny
- **L2 (256 KB):** Medium speed (10 cycles), medium size
- **L3 (8 MB):** Slow (40 cycles) but huge

Allows hitting most requests quickly while keeping overall cost/power low.

---

### **4. What's the difference between SRAM and DRAM?**

**Answer:**
```
SRAM: Fast (1-3 ns), expensive, no refresh → L1-L3 caches
DRAM: Slow (50-100 ns), cheap, needs refresh → Main memory
```

---

### **5. What is virtual memory and why do we need it?**

**Answer:**
- **Isolation:** Each process has own address space
- **Protection:** Prevent accessing other process memory
- **Flexibility:** Can use disk as extension
- **Transparency:** Application doesn't know it's using disk

---

### **6. Explain branch prediction. Why is it important?**

**Answer:**
- **Purpose:** Guess branch direction before knowing result
- **Impact:** Misprediction flushes pipeline (10-20 cycle penalty)
- **Accuracy needed:** >95% to avoid slowdown
- **Modern:** Uses history tables, correlated prediction

---

### **7. What's the TLB and why do we need it?**

**Answer:**
- **TLB:** Translation Lookaside Buffer (cache of page table entries)
- **Purpose:** Fast virtual→physical address translation
- **Hit rate:** >99% (huge impact)
- **Miss:** 10-100 cycle penalty + page walk

---

### **8. What is false sharing in multi-core systems?**

**Answer:**
When two threads update different variables in the same cache line:
```
Cache line: [counter1_T1 | counter2_T2]
             ↓            ↓
         Both in same 64B line!
         
Thread 1 updates counter1 → Invalidates whole line
Thread 2 updates counter2 → Invalidates whole line
Result: Severe cache thrashing, 100x slower!
```

**Solution:** Pad to separate cache lines

---

### **9. What is IPC and what's a good value?**

**Answer:**
- **IPC:** Instructions Per Cycle (throughput metric)
- **Single-core:** 1-2 typical, 4 with superscalar
- **Good:** >1.5 for modern CPUs
- **Bad:** <0.5 (bottleneck!)

---

### **10. What's the relationship between clock speed and performance?**

**Answer:**
NOT direct!
```
Performance ≠ Clock Speed

Performance = IPC × Clock Speed

Two 3 GHz CPUs:
CPU A: 2.0 IPC → 6.0 GIPS
CPU B: 1.0 IPC → 3.0 GIPS (CPU A is 2x faster!)
```

---

### **11. How would you optimize code for better cache performance?**

**Answer:**
1. **Improve spatial locality:** Access nearby memory
2. **Improve temporal locality:** Reuse data
3. **Reduce working set:** Fit in cache
4. **Align data:** 64-byte boundaries
5. **Prefetch strategically:** Tell CPU to fetch ahead

---

### **12. What's a CPU microarchitecture and why does it matter?**

**Answer:**
- **Microarchitecture:** Internal CPU organization (pipeline, cache, execution units)
- **ISA:** Instruction set (x86, ARM, RISC-V) - visible to programmer
- **Same ISA, different microarchitectures:** Different performance
- **Example:** Intel Core i7 vs i9 (both x86-64, different μarch)

---

### **13. Explain NUMA and how it affects performance.**

**Answer:**
- **NUMA:** Non-Uniform Memory Access
- **Setup:** Multiple CPU sockets, each with local RAM
- **Access time:** 
  - Local: ~50 ns
  - Remote: ~200 ns (4x slower!)
- **Optimization:** Keep data local to thread's socket

---

### **14. What is speculative execution and why is it dangerous?**

**Answer:**
- **Idea:** Execute instructions before knowing if needed
- **Example:** Branch prediction wrong → executed instructions wasted
- **Danger:** Spectre/Meltdown attacks exploit speculative state
- **Mitigation:** Hardware fences, IBRS, IBPB

---

### **15. What metric would you use to identify performance bottlenecks?**

**Answer:**
- **CPU bound:** Low cache miss rate, high IPC → increase clock/IPC
- **Memory bound:** High cache miss rate, low IPC → optimize memory access
- **I/O bound:** Waiting on disk/network → parallelize or prefetch

---

## 🟡 **MEDIUM (20 Questions)**

### **16. Design a high-performance L1 cache for a modern CPU.**

**Answer Structure:**
```
Requirements:
- 32 KB size (sweet spot for L1)
- 64-byte line size (matches memory bandwidth)
- 8-way associativity (good hit rate vs latency)
- LRU replacement
- Write-back policy

Performance:
- Access time: 4 cycles
- Hit rate: 95%+
- Energy: ~10 pJ per access
```

**Design:**
```
32 KB / 64 bytes/line / 8 ways = 64 sets

Address = [Tag (52b) | Index (6b) | Offset (6b)]
                           ↑
                      64 sets
```

---

### **17. You have a multi-threaded application that's slower with 4 cores than 2 cores. Why?**

**Answer:**
Likely causes:
1. **Lock contention:** All threads waiting for same lock
2. **Cache conflicts:** Threads thrashing each other's cache
3. **False sharing:** Sharing same cache line
4. **Poor load balancing:** Uneven work distribution
5. **Memory bandwidth saturation:** All threads competing

**Diagnosis:**
- Profile with `perf`
- Check cache miss rate
- Check lock wait time
- Look for false sharing patterns

---

### **18. Compare performance of direct-mapped vs 8-way associative cache.**

**Answer:**

| Aspect | Direct | 8-way |
|--------|--------|-------|
| Hit rate | 85% | 95% |
| Latency | 3 cycles | 4 cycles |
| Area | Small | Larger |
| Power | Low | Higher |
| Conflict misses | High | Low |

**Conclusion:** 8-way is better despite slightly higher latency (bigger impact from hits)

---

### **19. Your program has IPC=1.5 at 3 GHz but only achieves 60% of theoretical peak performance (6 GiPS). Explain.**

**Answer:**
Theoretical peak: 3 GHz × 1.5 IPC = 4.5 GiPS (not 6!)

Wait, that's already 100%. Let me reconsider:
- If peak is 6 GiPS (2 IPC at 3 GHz), then 60% = 3.6 GiPS
- **Why only 60%?**
  1. Memory stalls (waiting for cache)
  2. Branch mispredictions
  3. Instruction dependencies
  4. Pipeline inefficiency

**Fix:** Optimize memory access + reduce dependencies

---

### **20. Design a branch predictor that achieves 95%+ accuracy.**

**Answer:**

**2-bit Predictor with History:**
```
State machine:
- Strong Taken
- Weak Taken  
- Weak Not Taken
- Strong Not Taken

Transitions based on last outcome
```

**Pattern History Table (PHT):**
```
Index: Last 2 branch outcomes (4 entries)
Value: Current prediction

Example:
00 → Not Taken (both recent branches weren't taken)
11 → Taken (both recent branches were taken)
```

**Accuracy:** 95-98% (good enough for modern CPUs!)

---

### **21. Your GPU kernel has 90% occupancy but only 30% peak throughput. What's wrong?**

**Answer:**
- **Occupancy:** Threads actively running (90% good!)
- **Throughput:** Actual computation rate (30% bad!)
- **Disconnect:** Likely **memory-bound**
  - All threads waiting for memory
  - GPU can schedule more threads but they're blocked
  
**Fix:** 
- Optimize memory access (coalescing, caching)
- Reduce data transfer
- Use shared memory efficiently

---

### **22. Explain latency hiding in GPUs.**

**Answer:**
- **Latency:** Memory access takes 400+ cycles
- **Hiding:** While waiting, switch to other warp
- **Occupancy:** Need enough warps to hide latency
  
**Example:**
```
Memory latency: 400 cycles
Warp switches: 32 warps × 12 cycles each = 384 cycles
→ By the time we cycle through warps, memory is ready!
```

**Requirement:** High occupancy to hide latency

---

### **23. What's the Roofline Model and how do you use it?**

**Answer:**
```
Performance (GiPS)
     ↑
     |     ┌─ Memory-bound ceiling
     |    /│
     |   / │  Compute-bound region
     |  /  │
     | /   │
     |/____|________________
       Arithmetic Intensity (OPS/Byte)
```

**Use:**
1. Calculate program's arithmetic intensity
2. Check if compute-bound or memory-bound
3. Optimize accordingly

---

### **24. Design a lock-free queue for multi-threading.**

**Answer:** Using Compare-And-Swap (CAS):

```cpp
struct Queue {
    Node* head;
    Node* tail;
    
    void enqueue(int value) {
        Node* node = new Node(value);
        while (true) {
            Node* t = tail;
            if (CAS(&tail, t, node)) {
                t->next = node;
                break;
            }
        }
    }
};
```

**Advantages:**
- No locks (no deadlock!)
- Better scalability
- Higher throughput

---

### **25. Explain why modern CPUs consume so much power despite being more efficient.**

**Answer:**
```
Power = Capacitance × Frequency × Voltage²

Modern CPUs:
- 7 nm process → capacitance still high
- 3+ GHz → frequency high
- Only voltage down to 0.8V

Result: Still ~100+ watts despite improvements!

Most power goes to:
1. Branch prediction (30%)
2. Caches (40%)
3. Execution (20%)
4. Other (10%)
```

---

## 🔴 **HARD (15 Questions)**

### **26. Design a real-time system that must respond within 100 microseconds.**

**Answer:**
Requirements:
1. **Predictable latency:** Can't be >100 μs
2. **Real-time OS:** Deterministic scheduling
3. **No page faults:** Pre-allocate memory
4. **Interrupts:** Handle asynchronously
5. **CPU affinity:** Pin critical threads to cores

Design:
```
- RTOS kernel (QNX, VxWorks)
- Interrupt handlers with priority
- Fixed memory allocation
- Cache-friendly code
- Worst-case analysis
```

---

### **27. Optimize a 3D graphics rendering pipeline.**

**Answer:**
Current bottleneck: Pixel processing (30% GPU utilization)

**Optimization strategy:**
1. **Culling:** Don't render off-screen objects
2. **LOD:** Use lower detail far away
3. **Deferred rendering:** Reduce overdraw
4. **Batching:** Fewer state changes
5. **Memory:** Optimize texture bandwidth

**Expected improvement:** 3x-5x GPU utilization

---

### **28. Explain Intel Spectre attack and hardware/software mitigations.**

**Answer:**
**Attack:**
1. Mispredicted branch executes speculatively
2. Memory access loads data into cache
3. Timing side-channel reveals cached data
4. Attacker deduces secret information

**Mitigations:**

Hardware:
- IBRS/IBPB: Flush BTB on context switch
- Retpolines: Avoid indirect branches

Software:
- Load fences: Wait for speculation to finish
- Code isolation: Separate sensitive code
- Constant-time algorithms: Prevent timing leaks

---

### **29. Design a distributed system's CPU/GPU scheduling.**

**Answer:** Multi-cluster system:
- 100 CPUs + 10 GPUs
- Different workloads (CPU-intensive, GPU-intensive, I/O-bound)

**Scheduler:**
```
Job queue → Classifier:
  - CPU-intensive → CPU cluster
  - GPU-intensive → GPU cluster
  - I/O → Separate nodes

Load balancer:
  - Check utilization
  - Balance load
  - Minimize latency
```

---

### **30. Your ML model trains 10x slower on GPU than expected. Diagnose and fix.**

**Answer:**
Check in order:
1. **GPU utilization:** `nvidia-smi` shows 20% → BOTTLENECK!
2. **Memory transfer:** Is data transfer slow? → Batch larger
3. **Kernel efficiency:** Is kernel compute-bound? → Optimize
4. **Software bottleneck:** Host code slow? → Profile host

**Most likely:** Data transfer (model too small for GPU)

**Fix:**
- Batch larger samples
- Use mixed precision
- Pre-load data
- Optimize transfer patterns

---

### **31. Compare ARM vs x86-64 architectures.**

**Answer:**

| Feature | ARM | x86-64 |
|---------|-----|--------|
| ISA | Simpler | Complex |
| Registers | 16 GPR | 16 GPR |
| Power | Low | Higher |
| Performance | Mobile-optimized | Server-optimized |
| Market | Mobile, embedded | Desktop, server |

**ARM advantages:** Power efficiency, mobile dominance  
**x86 advantages:** Performance, software ecosystem

---

### **32. Design memory system for 1 TFLOPS GPU.**

**Answer:**
```
1 TFLOPS = 10^12 FLOPs/sec

Memory bandwidth needed:
- Assume 2 bytes/FLOP (optimistic)
- Bandwidth = 1T × 2 = 2 TB/s (!!)

Modern GPUs:
- 1TB/s typical
- Use caches + local memory to reduce demands
```

**Design:**
- L1 cache: 128 KB/SM, 4-cycle latency
- L2 cache: 4 MB, 30-cycle latency
- HBM memory: 1 TB/s bandwidth, 200-cycle latency

---

### **33. Implement cache coherency protocol (MESI).**

**Answer:**
States: Modified, Exclusive, Shared, Invalid

```
Transitions:
READ miss:
  - If other has data: Shared
  - If no other has it: Exclusive

WRITE hit:
  - Exclusive → Modified (silent upgrade)
  - Shared → Invalidate others, go Modified

Read from others:
  - If Modified elsewhere: Fetch from there
  - If Shared: Can read from anyone
```

---

### **34. Design a CPU with 10x better branch prediction.**

**Answer:**
Current: 95% accuracy, 10-cycle misprediction

**Improvements:**
1. **Larger PHT:** 64K entries (vs 4K) → Better history
2. **Correlated prediction:** Account for other branches
3. **Return stack:** Predict function returns exactly
4. **Indirect jump table:** Pre-compute indirect jumps
5. **Speculative path:** Execute both paths briefly

**Expected:** 98%+ accuracy → Reduce misprediction penalty

---

### **35. Optimize Python data science code 100x.**

**Answer:**
Typical bottlenecks:
1. **Python overhead:** 10-100x (use numba/Cython)
2. **Memory bandwidth:** Limited (use vectorization)
3. **Cache misses:** Bad memory layout
4. **I/O:** Disk too slow

**Step-by-step optimization:**
```
Stage 1: Profile (identify actual bottleneck)
Stage 2: Vectorize with NumPy (10-100x)
Stage 3: Use Numba JIT (10-100x)
Stage 4: GPU acceleration (10-100x)
Total: Up to 100x if combined!
```

---

### **36. Design processor for AI training.**

**Answer:**
Requirements:
- Matrix multiply throughput (FLOPs)
- Memory bandwidth
- Power efficiency
- Ease of programming

**Design: Systolic Array**
```
     ┌─────────────┐
     │ Multiplier  │
     └──────┬──────┘
      ┌─────┴─────┐
      │           │
   Register   Register
      │           │
      └─ PE ─ PE ─ PE ─
      ↓  ↓  ↓  ↓
    Regular PE matrix
```

**Result:** NVIDIA A100, Google TPU model

---

### **37. Analyze Spectre/Meltdown impact on your system.**

**Answer:**
Spectre:
- Exploits speculative execution
- Affects all modern CPUs
- Mitigation: IBRS, Retpolines (~5-10% slowdown)

Meltdown:
- Out-of-order + privilege escalation
- Mainly Intel
- Mitigation: KPTI (kernel/user split, ~10-20% slowdown)

**Impact on your system:**
- VM: High (nested virtualization)
- Desktop: Low-moderate
- Server: Moderate (many threads)
- Real-time: Critical (unpredictable latency)

---

### **38. Design ultra-low-power embedded system.**

**Answer:**
Goal: 10 years on single battery

**Strategies:**
1. **Sleep states:** Wake only for events
2. **Voltage scaling:** Lower voltage = cubic power reduction
3. **Frequency scaling:** Lower frequency = linear power reduction
4. **Specialized accelerators:** Avoid general CPU
5. **Minimal memory:** Less data = less transfer

**Example:** IoT sensor
```
- ARM Cortex-M0 @ 8 MHz
- 64 KB RAM
- Events wake up
- Fast process → Sleep
- Result: μW average power
```

---

### **39. Reverse engineer Intel's microarchitecture using timing attacks.**

**Answer:**
Techniques:
1. **Memory latency:** Time access to different locations
2. **Cache miss patterns:** Identify cache structure
3. **Branch predictor:** Timing reveals prediction logic
4. **TLB:** Latency differences show TLB size
5. **Speculation:** Timing side-channels show speculative state

**Tools:**
- perf
- Custom timing harnesses
- Statistical analysis

---

### **40. Design system that scales to 10,000 cores.**

**Answer:**
Challenges:
- Coherency traffic → Scalability ceiling
- Distributed algorithms → Complexity
- Power delivery → Thermal limits
- Memory bandwidth → Bottleneck

**Solutions:**
- **Distributed coherency:** Directory-based (not snooping)
- **Hierarchical:** Clusters of clusters
- **Specialized:** Heterogeneous cores
- **Interconnect:** High-radix switches (not bus)
- **Power:** Advanced power delivery

---

## 🏆 **Interview Tips**

✅ **Clarify requirements** before answering  
✅ **Draw diagrams** to explain complex concepts  
✅ **Give concrete examples** (numbers, workloads)  
✅ **Discuss trade-offs** (speed vs power, etc.)  
✅ **Show you've thought deeply** about implications  
✅ **Ask follow-up questions** if answer unclear  

---

## 🚀 **Ready to Interview?**

1. Study these 40 questions thoroughly
2. Understand the reasoning, not just answers
3. Do mock interviews with friends
4. Present answers clearly
5. Go crush that interview! 🎉

