# 🎓 **Complete Hardware Curriculum**

Comprehensive breakdown of all topics, learning objectives, and resources.

---

## **MODULE 0: FOUNDATIONS** ⏱️ 3-5 Days

### Learning Objectives
- ✅ Understand binary, decimal, hexadecimal number systems
- ✅ Convert between number systems
- ✅ Understand Boolean algebra & logic gates
- ✅ Design basic combinational circuits
- ✅ Know fixed-point vs floating-point representation

### Topics Covered

#### **0.1: Number Systems (1 day)**
- Binary representation & operations
- Hexadecimal & octal systems
- Two's complement for negative numbers
- Floating-point (IEEE 754)
- Number system conversions

**Key Concepts:**
- 0xFF = 255 in decimal = 11111111 in binary
- Two's complement: How to represent negative numbers
- Precision: Single (32-bit) vs Double (64-bit)
- Rounding & overflow errors

**Practice:** Convert 50+ numbers, compute floating-point edge cases

#### **0.2: Boolean Algebra (1 day)**
- AND, OR, NOT operations
- Truth tables
- De Morgan's Laws
- Boolean simplification
- Karnaugh maps (K-maps)

**Key Concepts:**
- A AND B = AB (conjunction)
- A OR B = A + B (disjunction)
- NOT A = A' (complement)
- (AB)' = A' + B' (De Morgan's Law)

**Practice:** Simplify 30+ Boolean expressions using K-maps

#### **0.3: Logic Gates & Circuits (2 days)**
- Gate families (TTL, CMOS)
- Gate delays & propagation
- Combinational logic design
- Fan-in & fan-out
- Power consumption

**Key Concepts:**
- All digital circuits built from gates
- Propagation delay affects clock speed
- Power = capacitance × frequency × voltage²
- Interconnect delays matter at modern scales

**Practice:** Design circuits from specifications

### Resources
- 📖 Reading: 00-foundations/01-binary-and-gates.md
- 🎥 Video: Binary representation (Khan Academy)
- 🧪 Lab: Number system converter (C program)
- 📝 Exercises: 50+ problems in challenges/

### Assessment
- Checkpoint: 40/50 problems correct
- Hands-on: Build working gate simulator
- Time: Should complete in 3-5 days

---

## **MODULE 1: DIGITAL LOGIC** ⏱️ 5-7 Days

### Learning Objectives
- ✅ Design combinational circuits (adders, multiplexers)
- ✅ Understand flip-flops & latches
- ✅ Build state machines (FSMs)
- ✅ Understand timing & clock signals
- ✅ Create synchronous circuits

### Topics Covered

#### **1.1: Combinational Logic (2 days)**
- Adders: Half-adder, Full-adder, Carry-lookahead
- Multiplexers & decoders
- Arithmetic Logic Unit (ALU) basics
- Comparators & selectors
- Circuit optimization

**Key Circuits:**
- Half-adder: Sum = A XOR B, Carry = A AND B
- Full-adder: Adds 3 bits (A, B, Cin)
- 4-bit adder: Cascading full-adders
- Carry-lookahead: Faster adder design

**Practice:** Design & simulate 10+ combinational circuits

#### **1.2: Sequential Logic (2 days)**
- SR (Set-Reset) latch
- D flip-flop
- JK flip-flop
- T flip-flop
- Master-slave architecture
- Edge-triggered vs level-triggered

**Key Concepts:**
- Latch = unclocked (asynchronous)
- Flip-flop = clocked (synchronous)
- Setup time & hold time
- Metastability in synchronizers

**Practice:** Design counters, shift registers, frequency dividers

#### **1.3: Finite State Machines (2 days)**
- FSM design methodology
- Mealy vs Moore machines
- State encoding
- FSM minimization
- State transition diagrams
- Examples: Traffic light, elevator controller

**Key Design Steps:**
1. Define states & transitions
2. Create state transition table
3. Assign binary codes
4. Design next-state logic
5. Verify & optimize

**Practice:** Design 5+ FSMs (traffic light, Fibonacci counter, pattern detector)

#### **1.4: Timing & Clocking (1 day)**
- Clock distribution
- Synchronization
- Clock skew & jitter
- Metastability
- Synchronizers & gray codes

**Key Concepts:**
- Clock skew: Delay between clock edges
- Metastability: Undefined output during transition
- Synchronizer: Prevent timing violations
- Gray code: Only 1 bit changes between consecutive values

**Practice:** Design synchronizer circuits, analyze timing constraints

### Resources
- 📖 Reading: 01-digital-logic/
- 🎥 Video: Digital Design course
- 🧪 Lab 1: Build 4-bit adder (Verilog/VHDL)
- 🧪 Lab 2: Design counter FSM
- 🧪 Lab 3: Traffic light controller
- 📝 Exercises: 50+ problems

### Assessment
- Checkpoint: 45/50 problems correct
- Hands-on: Design 3 working circuits
- Project: Complete FSM (traffic light + elevator)

---

## **MODULE 2: COMPUTER ORGANIZATION** ⏱️ 3-4 Days

### Learning Objectives
- ✅ Understand Von Neumann architecture
- ✅ Know CPU components & functions
- ✅ Understand fetch-decode-execute cycle
- ✅ Learn basic instruction sets
- ✅ Understand memory organization

### Topics Covered

#### **2.1: Von Neumann Architecture (1 day)**
- CPU, Memory, I/O, Bus
- Stored program concept
- Fetch-decode-execute cycle
- Control unit & datapath
- Instruction formats

**Key Concepts:**
- Fetch: Load instruction from memory
- Decode: Determine operation
- Execute: Perform computation
- Store: Write result to memory

**Practice:** Trace instruction execution (10+ examples)

#### **2.2: Instruction Sets (1 day)**
- ISA definition & types
- RISC vs CISC architectures
- Instruction formats & encoding
- Addressing modes
- Instruction types (R, I, J format in RISC)

**Key Concepts:**
- Opcode: Defines operation
- Registers: Fast storage (32 in MIPS, 16 in x86-64)
- Immediate values: Constants in instruction
- PC (program counter): Current instruction address

**Practice:** Decode 20+ instructions, write simple programs

#### **2.3: CPU Datapath (1 day)**
- ALU (Arithmetic Logic Unit)
- Registers & register file
- Multiplexers & selectors
- Control signals
- Data flow

**Key Concepts:**
- ALU performs: Add, Sub, AND, OR, XOR, SLL, SRL, etc.
- Register file: Fast read/write storage
- Control signals: Guide data flow
- 3-port register file: 2 read, 1 write

**Practice:** Design single-cycle CPU datapath

#### **2.4: Memory Organization (1 day)**
- Memory hierarchy (CPU regs → Cache → RAM → Disk)
- Byte addressability
- Endianness (big-endian vs little-endian)
- Memory access timing
- Basic cache concepts

**Key Concepts:**
- Each byte has unique address
- Word size: 32-bit or 64-bit
- Access time: CPU regs (1ns) → RAM (50ns) → Disk (10ms)
- Cache masks slow memory

**Practice:** Memory addressing exercises

### Resources
- 📖 Reading: 02-computer-organization/
- 🎥 Video: Computer Organization lectures
- 🧪 Lab: Design simple CPU
- 📝 Exercises: 40+ problems

### Assessment
- Checkpoint: 40/50 problems correct
- Hands-on: Implement fetch-decode-execute cycle
- Project: Simple MIPS simulator

---

## **MODULE 3: CPU ARCHITECTURE** ⏱️ 7-10 Days

### Learning Objectives
- ✅ Master instruction pipelining
- ✅ Understand all hazard types
- ✅ Learn branch prediction
- ✅ Know superscalar execution
- ✅ Understand out-of-order execution

### Topics Covered

#### **3.1: Instruction Pipelining (3 days)**

**5-Stage Pipeline:**
```
    Instruction Memory (I-Cache)
        ↓
    [1] FETCH: Load instruction
        ↓
    [2] DECODE: Interpret instruction
        ↓
    [3] EXECUTE: ALU operation
        ↓
    [4] MEMORY: Load/Store data
        ↓
    [5] WRITE-BACK: Save result to register
        ↓
    Register File
```

**Key Concepts:**
- Throughput: 1 instruction/cycle (ideal)
- Latency: 5 cycles to complete instruction
- Pipeline stages can work in parallel
- IPC (Instructions Per Cycle) = throughput metric

**Pipeline Performance:**
- Ideal: 1 instruction/cycle, 5 cycle latency
- Reality: Hazards reduce throughput

**Practice:** Trace 20+ pipelines, calculate CPI

#### **3.2: Hazards (2 days)**

**Data Hazards:**
```
Add R1, R2, R3    # R1 = R2 + R3
Sub R4, R1, R5    # R4 = R1 - R5  ← Read-After-Write
```
- Read-After-Write (RAW): Most common
- Write-After-Read (WAR)
- Write-After-Write (WAW)

**Solution: Forwarding (bypass)**
- Pass result directly to next instruction
- Reduce stalls from 3 cycles to 1

**Control Hazards:**
```
BEQ R1, R2, LABEL  # Branch if equal
Next instruction   # Unknown until branch resolves!
```
- Delayed by 2-3 cycles
- Solution: Branch prediction

**Resource Hazards:**
- Multiple instructions need same resource
- Solution: Duplicate resources (2 ALUs) or stall

**Practice:** Identify & solve 30+ hazards

#### **3.3: Branch Prediction (2 days)**

**Static Branch Prediction:**
- Always predict taken/not-taken
- Accuracy: ~40-60%

**Dynamic Branch Prediction:**
- 1-bit predictor: Last outcome (60-70%)
- 2-bit predictor: Strong/weak taken/not-taken (85-90%)
- Pattern history table (PHT): History of last outcomes (95%+)

**Advanced Prediction:**
- Correlated prediction: Account for other branches
- Tournament predictor: Choose best predictor
- Gselect & Gshare: Global vs local history

**Key Formula:**
- Misprediction penalty: 10-20 cycles (modern CPUs)
- Optimal: >99% accuracy

**Practice:** Implement different predictors, analyze accuracy

#### **3.4: Superscalar & Out-of-Order Execution (2 days)**

**Superscalar (Multiple Issue):**
- Issue 2+ instructions/cycle
- Example: Intel Core = 4-wide superscalar
- Enable: 4 instructions per cycle

**Out-of-Order Execution:**
```
Add R1, R2, R3
Mul R4, R5, R6   ← Can execute before Add completes
Load R7, [mem]   ← Can execute if no dependency
```
- Dependencies: A→B→C, but B can run before A completes

**Register Renaming:**
- Solve WAR & WAW with virtual registers
- Example: Add R1, R2, R3 → Add P1, P2, P3 (P = physical register)

**Reorder Buffer (ROB):**
- Track instruction order
- Ensure correct exception handling
- Flush on branch misprediction

**Key Concepts:**
- Issue Width: How many instructions/cycle
- Instruction Window: How far ahead to look
- ROB Size: Max in-flight instructions
- Modern: 8-10 window, 256-entry ROB

**Practice:** Trace out-of-order execution, compute speedup

### Resources
- 📖 Reading: 03-cpu-architecture/
- 🎥 Video: Computer Architecture lectures (UC Berkeley)
- 🧪 Lab 1: 5-stage pipeline simulator
- 🧪 Lab 2: Branch predictor (2-bit, PHT)
- 🧪 Lab 3: Out-of-order execution simulator
- 📝 Exercises: 50+ problems

### Assessment
- Checkpoint: 50/50 problems correct
- Hands-on: Build working pipeline simulator
- Project: CPU simulator with branch prediction

---

## **MODULE 4: MEMORY SYSTEMS** ⏱️ 8-10 Days

### Learning Objectives
- ✅ Understand cache hierarchy
- ✅ Master cache optimization
- ✅ Know virtual memory
- ✅ Understand TLB
- ✅ Optimize memory access patterns

### Topics Covered

#### **4.1: Cache Fundamentals (3 days)**

**Cache Basics:**
- CPU ← L1 Cache (32 KB, 4-cycle) ← L2 Cache (256 KB, 10-cycle) ← L3 Cache (8 MB, 40-cycle) ← RAM (50 ns / 200 cycles)

**Cache Parameters:**
- Line size: 64 bytes (typical)
- Associativity: Direct-mapped, 2-way, 8-way, fully-associative
- Replacement: LRU, Random, FIFO

**Cache Operation:**
```
CPU requests: address A
  Check L1 cache
    Hit (95%): Return in 4 cycles
    Miss (5%): Go to L2
  Check L2 cache
    Hit (90% of misses): Return in 10 cycles
    Miss (10% of misses): Go to L3 or RAM
```

**Performance Impact:**
- L1 hit: 4 cycles
- L1 miss, L2 hit: 4 + 10 = 14 cycles
- L1 miss, L2 miss, L3 hit: 4 + 10 + 40 = 54 cycles
- L1 miss, L2 miss, L3 miss: 4 + 10 + 40 + 200 = 254 cycles

**Cache Miss Types:**
1. **Compulsory miss:** First access to block (cold start)
2. **Capacity miss:** Working set > cache size
3. **Conflict miss:** Different addresses map to same block

**Practice:** Cache behavior analysis (20+ scenarios)

#### **4.2: Cache Optimization (2 days)**

**Increasing Hit Rate:**
- Larger caches (diminishing returns after L3)
- Higher associativity (8-way better than direct-mapped)
- Larger line size (64 bytes good for locality)

**Optimizing Code for Caches:**
- Spatial locality: Access nearby memory
- Temporal locality: Reuse data
- Cache-friendly algorithms: Tiling, blocking

**Example: Matrix Transpose (1000x1000)**
```c
// Bad: 1000 cache misses per row
for (int i = 0; i < 1000; i++)
  for (int j = 0; j < 1000; j++)
    C[j][i] = A[i][j];  // Bad locality!

// Good: Cache-blocked (32x32 tiles)
for (int ii = 0; ii < 1000; ii += 32)
  for (int jj = 0; jj < 1000; jj += 32)
    for (int i = ii; i < ii+32; i++)
      for (int j = jj; j < jj+32; j++)
        C[j][i] = A[i][j];  // Good locality!

// Performance: 1s → 200ms (5x faster!)
```

**Prefetching:**
- Hardware prefetcher: Predict & fetch next blocks
- Software prefetch: Compiler generates prefetch instructions

**Practice:** Optimize 10+ code samples for cache

#### **4.3: Virtual Memory (3 days)**

**Why Virtual Memory?**
- Isolation: Each process thinks it has full address space
- Security: Prevent access to other process memory
- Flexibility: Swap to disk when RAM full

**Virtual Address Translation:**
```
Virtual Address (48-bit)  →  [Page Walk]  →  Physical Address (40-bit)
                                    ↓
                          TLB (Translation Lookaside Buffer)
                          Page Tables (in RAM)
```

**Page Table:**
```
Virtual Page Number (VPN) → Page Table Entry (PTE)
  PTE contains: Physical Page Number (PPN) + flags
  Flags: Valid, Dirty, Used, Read/Write/Execute
```

**Translation Lookaside Buffer (TLB):**
- Cache of recent translations
- Hit rate: >99% (huge impact)
- TLB miss: 10+ cycle penalty
- Size: 64-512 entries typical

**Performance:**
- TLB hit: 1 cycle
- TLB miss: 10-100 cycles (page walk time)
- Page fault: 1-10 ms (disk access!)

**Practice:** Virtual address translation (20+ examples)

#### **4.4: Memory Access Patterns & Profiling (2 days)**

**Memory Profiling:**
- Cache hit rate: >90% good
- MPKI (Misses Per Kilo Instructions): <10 good
- Memory bandwidth utilization: >50% good

**Tools:**
- `perf`: Linux performance analysis
- Intel VTune: Detailed profiling
- Cachegrind: Valgrind tool

**Practice:** Profile real code, identify bottlenecks

### Resources
- 📖 Reading: 04-memory-systems/
- 🎥 Video: Memory hierarchy lectures
- 🧪 Lab 1: Cache simulator
- 🧪 Lab 2: Virtual memory simulator
- 🧪 Lab 3: Memory profiler
- 📝 Exercises: 50+ problems

### Assessment
- Checkpoint: 50/50 problems correct
- Hands-on: Cache simulator + code optimization
- Project: Memory profiler tool

---

## **MODULES 5-16: Continuing Coverage**

*(Abbreviated for space - each module follows similar detailed structure)*

### **MODULE 5: STORAGE SYSTEMS**
- HDD vs SSD vs NVMe
- RAID levels & trade-offs
- File systems
- Storage optimization

### **MODULE 6: GPU ARCHITECTURE**
- NVIDIA GPU design
- CUDA programming model
- Memory hierarchy
- Warp scheduling

### **MODULE 7: TPU & AI ACCELERATORS**
- Tensor processing
- Systolic arrays
- Comparison with GPUs

### **MODULE 8: SYSTEM ARCHITECTURE**
- Multi-core systems
- NUMA architectures
- Interconnects (QPI, Infinity Fabric)

### **MODULE 9: CACHE COHERENCY**
- MSI/MESI/MOESI protocols
- False sharing
- Memory consistency models

### **MODULE 10: PERFORMANCE ENGINEERING**
- Profiling tools
- Bottleneck analysis
- Roofline model
- Optimization techniques

### **MODULE 11: PARALLEL COMPUTING**
- Multi-threading
- Synchronization primitives
- Lock-free programming
- Parallel algorithms

### **MODULE 12-16: Specializations**
- Embedded Systems
- Assembly Language
- Hardware Security
- Internals (microarchitecture details)

---

## 📝 **Practice Problem Bank**

### **Tier 1: Easy (100+ problems)**
- Number system conversions
- Basic logic gates
- Simple cache calculations
- ISA instruction decoding

### **Tier 2: Medium (200+ problems)**
- Pipeline hazard resolution
- Cache optimization
- Virtual memory translation
- Performance analysis

### **Tier 3: Hard (150+ problems)**
- Complex cache scenarios
- Out-of-order execution
- System design trade-offs
- Real-world optimization

---

## 🧪 **Lab Projects**

| Lab | Difficulty | Skills | Time |
|-----|-----------|--------|------|
| Logic Gate Simulator | ⭐ | Digital design | 2h |
| ALU Design | ⭐ | Circuits | 2h |
| 5-Stage Pipeline | ⭐⭐ | Architecture | 4h |
| Cache Simulator | ⭐⭐ | Memory systems | 4h |
| CUDA Matrix Multiply | ⭐⭐ | GPU | 3h |
| Out-of-Order CPU | ⭐⭐⭐ | CPU design | 8h |
| NUMA Simulator | ⭐⭐⭐ | Systems | 6h |
| Performance Profiler | ⭐⭐⭐ | Perf eng | 6h |

---

## ✅ **Completion Criteria**

Upon completion of this curriculum, you should be able to:

- [ ] Explain any CPU architecture to someone in 10 minutes
- [ ] Optimize code to be 5-10x faster
- [ ] Design high-performance cache systems
- [ ] Understand GPU programming
- [ ] Debug hardware performance issues
- [ ] Make informed architecture decisions
- [ ] Master interview questions
- [ ] Pass GATE exam with 95+ score

