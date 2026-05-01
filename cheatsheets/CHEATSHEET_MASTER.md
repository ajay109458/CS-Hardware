# 📖 **CHEATSHEETS: Quick Reference**

---

## **CPU ARCHITECTURE CHEATSHEET**

### **Pipeline Stages**
```
IF (Instruction Fetch)     1-2 cycles
ID (Instruction Decode)    1 cycle
EX (Execute)              2-4 cycles
MEM (Memory)              2-200 cycles
WB (Write-Back)           1 cycle
```

### **Hazard Types**
```
Data Hazard (RAW):        Use forwarding or stall
Control Hazard:           Use prediction or flush
Resource Hazard:          Duplicate resource or stall
```

### **Performance Metrics**
```
CPI = Clock cycles / Instructions
IPC = Instructions / Clock cycles (inverse of CPI)
Speedup = (CPI_old × Clock_old) / (CPI_new × Clock_new)
```

---

## **MEMORY HIERARCHY CHEATSHEET**

### **Cache Parameters**
```
Line size: 64 bytes (typical)
Associativity: 1-way, 2-way, 4-way, 8-way, ...
Replacement: LRU (best), Random, FIFO
Write policy: Write-back (fast), Write-through (safe)
```

### **Address Format**
```
Virtual Address: [VPN | Offset]
                  ↓
Physical Address: [PPN | Offset]

VPN = Virtual Page Number
PPN = Physical Page Number
```

### **AMAT (Average Memory Access Time)**
```
AMAT = L1_hit_time + L1_miss_rate × (L2_time + L2_miss_rate × L3_time + ...)
```

### **Memory Latency Quick Ref**
```
L1 hit:        4 cycles
L2 hit:       10 cycles
L3 hit:       40 cycles
RAM hit:     200 cycles
SSD:      1,000,000 cycles
HDD:    10,000,000 cycles
```

---

## **BINARY & NUMBER SYSTEMS CHEATSHEET**

### **Quick Conversions**
```
2^0  = 1
2^4  = 16
2^8  = 256
2^10 = 1024 (1K)
2^20 = 1M
2^30 = 1B
2^40 = 1T

Hex: 0-9, A-F (15)
Each hex digit = 4 binary bits
0xFF = 255 = 11111111
```

### **Two's Complement**
```
1. Write positive number in binary
2. Flip all bits
3. Add 1

Example: -5 in 8-bit
+5: 00000101
Flip: 11111010
+1: 11111011 = -5

Range for n bits: -2^(n-1) to 2^(n-1)-1
```

---

## **BOOLEAN ALGEBRA CHEATSHEET**

### **Basic Operations**
```
AND (·):  A AND B = 1 only if both are 1
OR (+):   A OR B = 1 if any is 1
NOT ('): NOT A = opposite of A
XOR:     A XOR B = 1 if different
```

### **De Morgan's Laws**
```
(A · B)' = A' + B'
(A + B)' = A' · B'
```

### **Boolean Simplification**
```
A + AB = A
A(A+B) = A
A + A'B = A + B
AB + AB' = A
```

---

## **DIGITAL LOGIC CHEATSHEET**

### **Full Adder**
```
Inputs: A, B, Cin
Sum = A ⊕ B ⊕ Cin
Cout = AB + Cin(A ⊕ B)
```

### **Multiplexer (2-to-1)**
```
S | Y
0 | A
1 | B

Y = S'A + SB
```

### **Decoder (2-to-4)**
```
Input: S1 S0
Out0 = S1' · S0'
Out1 = S1' · S0
Out2 = S1 · S0'
Out3 = S1 · S0
```

---

## **FSM CHEATSHEET**

### **Design Steps**
```
1. Define states (circles)
2. Define transitions (arrows)
3. Assign binary codes
4. Derive logic equations
5. Implement with flip-flops
```

### **Mealy vs Moore**
```
Mealy:  Output depends on input + state
Moore:  Output depends only on state

Mealy: Fewer states, reacts faster
Moore: Simpler to design, synchronous
```

---

## **CACHE COHERENCY CHEATSHEET**

### **MESI States**
```
M (Modified):     In my cache, modified, not elsewhere
E (Exclusive):    In my cache, unmodified, not elsewhere
S (Shared):       In multiple caches, unmodified
I (Invalid):      Not in my cache

Transitions:
Read:  Invalid → Exclusive or Shared
Write: Any state → Modified (invalidate others)
```

### **False Sharing Fix**
```
BAD:
struct {
    long counter1;  // Thread 1
    long counter2;  // Thread 2
};  // Same cache line!

GOOD:
struct {
    long counter1;
    char pad[56];   // Pad to cache line boundary
    long counter2;
};
```

---

## **PERFORMANCE PROFILING CHEATSHEET**

### **Linux perf Commands**
```
perf stat ./program          # Get basic stats
perf record ./program        # Record events
perf report                  # View results
perf list                    # Show available events

Key metrics:
  - Cycles
  - Instructions
  - Cache references
  - Cache misses
  - Branch misses
```

### **Intel VTune Commands**
```
vtune -collect hotspots ./program
vtune -collect memory-access ./program
```

### **Roofline Model**
```
Performance (GFLOPS)
         ↑
         |     ┌─ Bandwidth ceiling
         |    /│  (memory-bound region)
         |   / │
         |  /  │
         | /   │ Compute-bound region
         |/    │
         └─────┴──────
           AI (FLOPs/Byte)

AI = Arithmetic Intensity
AI = OPS / Bytes
```

---

## **GPU CHEATSHEET**

### **CUDA Threading Model**
```
Grid
├─ Block (1D, 2D, or 3D)
│  ├─ Thread (blockDim.x × blockDim.y × blockDim.z)
│  └─ Shared memory: 96 KB / block
└─ Max threads/block: 1024

Blocks share L2 cache
Threads share L1 cache + shared memory
```

### **Memory Latency**
```
Register:  0 cycles
Shared:    ~5 cycles
L1 cache:  ~30 cycles
L2 cache:  ~200 cycles
Global:    ~400+ cycles
```

### **Occupancy**
```
Occupancy = (Active warps / Max warps per SM) × 100%

Good occupancy: >50%
Max throughput: 75-90%+

Warp = 32 threads
Max warps/SM: 32-64 (depends on GPU)
```

---

## **COMMON MISTAKES CHEATSHEET**

### **❌ Common Errors**
```
1. Assuming cache is always faster (might be same latency as RAM!)
2. Forgetting carry in binary addition
3. Confusing CPU frequency with performance
4. Assuming perfect scaling in parallel
5. Not accounting for memory bandwidth limits
6. Forgetting about data dependencies
7. Not measuring before optimizing
8. Assuming all cache misses are bad
```

### **✅ Best Practices**
```
1. Profile first, optimize second
2. Understand bottlenecks
3. Measure improvements (before/after)
4. Consider trade-offs
5. Think about real-world workloads
6. Document assumptions
7. Verify with tests
8. Consider power/energy too
```

---

## **QUICK REFERENCE: GATE COMMON FORMULAS**

### **Time Calculations**
```
Total time = (Cycles / Frequency)
CPI = Cycles per Instruction
Speedup = Old time / New time
Efficiency = Speedup / Num_Processors
```

### **Cache Hit Rate**
```
Miss rate = 1 - Hit rate
MPKI = (Misses × 1000) / Instructions
```

### **Power**
```
Power = Capacitance × Frequency × Voltage²

50% frequency reduction → 50% power reduction
50% voltage reduction → 75% power reduction
```

---

## **ACRONYMS GLOSSARY**

```
ALU:     Arithmetic Logic Unit
AMAT:    Average Memory Access Time
ASIC:    Application-Specific IC
BTB:     Branch Target Buffer
CAS:     Compare-And-Swap
CPI:     Cycles Per Instruction
DRAM:    Dynamic RAM
FSM:     Finite State Machine
GPU:     Graphics Processing Unit
IPC:     Instructions Per Cycle
ISA:     Instruction Set Architecture
MCU:     Microcontroller Unit
MESI:    Modified, Exclusive, Shared, Invalid
MPKI:    Misses Per Kilo Instructions
NUMA:    Non-Uniform Memory Access
OOO:     Out-of-Order
RISC:    Reduced Instruction Set Computer
ROB:     Reorder Buffer
SRAM:    Static RAM
TLB:     Translation Lookaside Buffer
TPU:     Tensor Processing Unit
VPN:     Virtual Page Number
```

---

## 📱 **Phone Wallpaper Size Sheets**

Ready to print or save:
- CPU Pipeline stages
- Memory hierarchy
- MESI protocol
- Boolean algebra
- Binary/Hex table

---

**Print this! Keep it handy for quick reference during studying! 📋**

