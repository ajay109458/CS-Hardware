# 🚀 **CAPSTONE PROJECTS**

Build production-quality systems to master hardware concepts.

---

## **Project 1: CPU Simulator (Beginner→Intermediate)**

**Duration:** 2 weeks  
**Difficulty:** ⭐⭐  
**Skills:** Architecture, algorithms, C/C++  

### **Objective**

Build a working CPU simulator that executes MIPS or x86 programs with:
- Fetch-decode-execute cycle
- 5-stage pipeline
- Basic branch prediction
- Cache simulation

### **Requirements**

```
MUST HAVE:
✓ Parse and execute 10+ instructions (ADD, SUB, LW, SW, BEQ, etc.)
✓ Register file (32 registers, 32-bit values)
✓ Memory (4 GB simulated)
✓ Program counter & instruction pointer
✓ Accurate cycle counting

SHOULD HAVE:
✓ 5-stage pipeline
✓ Hazard detection
✓ Branch predictor (2-bit)
✓ L1 cache (simple)

NICE TO HAVE:
✓ Out-of-order execution
✓ Register renaming
✓ Advanced branch prediction
✓ Multi-core support
```

### **Deliverables**

1. **Source code** (GitHub repo)
2. **5 test programs** (print factorial, sum array, etc.)
3. **Performance metrics** (CPI, IPC, miss rate)
4. **Documentation** (architecture.md, usage.md)
5. **Video demo** (5 minutes showing simulation)

### **Grading Rubric**

| Component | Points | Criteria |
|-----------|--------|----------|
| Correctness | 30 | Accurate execution, all tests pass |
| Pipeline | 30 | Hazard detection works |
| Performance | 20 | Reasonable cycle time |
| Code Quality | 15 | Clean, documented |
| Presentation | 5 | Clear demo & documentation |

**Total: 100 points**

---

## **Project 2: Cache Optimization (Intermediate)**

**Duration:** 2 weeks  
**Difficulty:** ⭐⭐⭐  
**Skills:** Memory systems, profiling, optimization  

### **Objective**

Given a memory-intensive application, optimize cache performance to achieve 5-10x speedup.

### **Starting Code**

Provided: Naive matrix multiply, sorting, or similar.

```cpp
// Naive (20% cache utilization)
for (int i = 0; i < N; i++)
    for (int j = 0; j < N; j++)
        for (int k = 0; k < N; k++)
            C[i][j] += A[i][k] * B[k][j];  // Bad locality!
```

### **Optimization Targets**

1. **Blocking/Tiling** - Fit working set in cache
2. **Vectorization** - Use SIMD (SSE/AVX)
3. **Prefetching** - Bring data ahead of time
4. **Memory layout** - Better access patterns

### **Deliverables**

1. **Optimized code** with 5-10x speedup
2. **Before/after profiling** (perf data)
3. **Explanation of each optimization** (why it works)
4. **Benchmark results** (compare with competitors)
5. **Technical report** (2-3 pages)

---

## **Project 3: GPU Kernel Optimization (Intermediate→Advanced)**

**Duration:** 3 weeks  
**Difficulty:** ⭐⭐⭐⭐  
**Skills:** CUDA, GPU architecture, optimization  

### **Objective**

Write GPU kernel that achieves >80% of theoretical peak performance.

### **Challenge Problem: Matrix Multiply**

```cuda
// Input: A(M×K), B(K×N)
// Output: C(M×N)
// Constraint: Use shared memory efficiently
```

### **Performance Targets**

- Naive kernel: 10 GFLOPS
- Shared memory: 100+ GFLOPS
- With tiling: 300+ GFLOPS
- Theoretical peak: 400 GFLOPS (80% = 320 GFLOPS)

### **Deliverables**

1. **CUDA kernel** achieving target
2. **Performance analysis**
   - GFLOPS achieved
   - Occupancy %
   - Memory bandwidth utilization
3. **Optimization report**
   - What worked
   - What didn't
   - Trade-offs
4. **Comparison** with cuBLAS library

---

## **Project 4: System Performance Profiler (Advanced)**

**Duration:** 4 weeks  
**Difficulty:** ⭐⭐⭐⭐  
**Skills:** Performance analysis, tools, deep systems knowledge  

### **Objective**

Build a production-grade profiler that identifies performance bottlenecks automatically.

### **Features Required**

```
MUST:
✓ Collect perf events (cycles, cache, branches)
✓ Identify bottleneck (CPU vs Memory vs I/O bound)
✓ Suggest optimizations
✓ Generate report

SHOULD:
✓ Per-function profiling
✓ Flame graph visualization
✓ Roofline model analysis
✓ Automated recommendations

NICE:
✓ ML-based prediction
✓ Comparative profiling (before/after)
✓ Multi-threaded support
```

### **Deliverables**

1. **Profiler tool** (Python/C++)
2. **GUI or web interface** for visualization
3. **5 test programs** with known bottlenecks
4. **Automated recommendations** (validated)
5. **Performance** - Profiler overhead <5%

---

## **Project 5: Multi-threaded Synchronization Library (Advanced)**

**Duration:** 4 weeks  
**Difficulty:** ⭐⭐⭐⭐⭐  
**Skills:** Concurrency, lock-free, systems  

### **Objective**

Implement efficient lock-free data structures (queue, stack) that scale to 64 cores.

### **Data Structures to Build**

1. **Lock-free queue** (with CAS)
2. **Lock-free stack** (with CAS)
3. **Thread-safe hashmap** (RCU or CAS)
4. **Concurrent counter** (atomic with minimal contention)

### **Requirements**

```
✓ Correct (passes stress tests)
✓ Fast (outperforms mutex-based by 10x+)
✓ Scalable (near-linear scaling to 64 cores)
✓ Low-latency (bounded tail latency)
```

### **Testing**

- Correctness: Verify data integrity under stress
- Performance: Throughput test at 1, 4, 8, 16, 32, 64 threads
- Scaling: Plot throughput vs # threads (should be linear)

---

## **Project 6: Hardware Security Analyzer (Advanced)**

**Duration:** 3 weeks  
**Difficulty:** ⭐⭐⭐⭐⭐  
**Skills:** Security, hardware, exploitation  

### **Objective**

Demonstrate Spectre or similar vulnerability and build mitigation.

### **Deliverables**

1. **Working Spectre PoC**
   - Show timing side-channel
   - Extract secret data
   
2. **Mitigation implementation**
   - Software fence
   - Compiler barrier
   - IBRS implementation (if applicable)

3. **Performance analysis**
   - Mitigation overhead
   - Real-world impact

4. **Report** explaining:
   - How vulnerability works
   - Why mitigation helps
   - Trade-offs

---

## **Project 7: Real-world Optimization Case Study (Expert)**

**Duration:** 4-6 weeks  
**Difficulty:** ⭐⭐⭐⭐⭐  
**Skills:** Everything + real systems  

### **Objective**

Pick a real open-source project and optimize it 5-10x.

### **Examples**
- Linux kernel subsystem (scheduler, memory manager)
- Database query optimizer
- ML training kernel
- Graphics rendering engine

### **Process**

1. **Profile** existing code
2. **Identify bottleneck** (memory, CPU, etc.)
3. **Propose optimizations** (algorithm, implementation)
4. **Implement** changes
5. **Benchmark** (before/after)
6. **Submit PR** to project (optional)

### **Deliverables**

1. **Working optimization** (>5x speedup)
2. **Detailed analysis** (what was slow, why)
3. **Performance benchmarks** (with graphs)
4. **Code review** (by peers)
5. **PR to upstream** (if accepted)

---

## **🏆 Capstone Showcase**

### **Grading Criteria (All Projects)**

| Component | Weight | Criteria |
|-----------|--------|----------|
| Correctness | 30% | Works as specified |
| Performance | 25% | Meets speedup/efficiency target |
| Code Quality | 20% | Clean, documented, tested |
| Analysis | 15% | Deep understanding shown |
| Presentation | 10% | Clear communication |

---

## **🎯 Portfolio Value**

Completing these projects demonstrates:

✅ **Deep systems knowledge** - Not just theory  
✅ **Practical skills** - Real problem-solving  
✅ **Code quality** - Production-ready code  
✅ **Communication** - Explain technical decisions  
✅ **Leadership** - Ready for senior roles  

**These projects impress interviewers at:**
- Google, Meta, Microsoft, Amazon
- Nvidia, Intel, AMD
- Any systems/infrastructure team

---

## **📋 Project Submission Checklist**

- [ ] Code compiles without warnings
- [ ] All tests pass
- [ ] Documented (README, architecture)
- [ ] Benchmarks included
- [ ] Analysis/report written
- [ ] Video demo (optional but recommended)
- [ ] GitHub repo clean & organized
- [ ] Peer reviewed
- [ ] Ready to show in interviews

---

## **💡 Tips for Success**

1. **Start simple** - Get basic version working first
2. **Profile early** - Know where time is spent
3. **Test thoroughly** - Edge cases matter
4. **Document as you go** - Future-you will thank you
5. **Seek feedback** - Code review is invaluable
6. **Iterate** - First version won't be optimal
7. **Aim for 10x** - Think big!

---

## **🚀 Ready to Build?**

Pick a project that excites you and start today!

**Questions?** Open an issue or ask in Discussions.

