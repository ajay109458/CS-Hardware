# 🧪 **LABS: Hands-On Learning**

Collection of practical lab exercises to master hardware concepts.

---

## ⭐ **BEGINNER LABS (Week 1-2)**

### **Lab 1.1: Binary & Number Systems Converter**

**Objective:** Build a program that converts between number systems.

**Tasks:**
1. Decimal → Binary conversion
2. Binary → Decimal conversion
3. Decimal → Hex conversion
4. Two's complement negative numbers

**Sample Input/Output:**
```
$ python number_converter.py
Enter decimal (or q to quit): 42
Binary: 101010
Hex: 0x2a
Octal: 052

Enter binary: 11111111
Decimal: 255
Hex: 0xff

Enter decimal: -5
8-bit two's complement: 11111011
16-bit: 1111111111111011
```

**Grading:**
- ✓ Correct conversions for 10 test cases
- ✓ Handles edge cases (0, negative, large)
- ✓ Clean code & documentation

---

### **Lab 1.2: Logic Gate Simulator**

**Objective:** Simulate basic logic gates and create truth tables.

**Tasks:**
1. AND, OR, NOT, XOR gates
2. Create truth tables for any combination
3. Simplify Boolean expressions (K-maps)

**Sample Code:**
```python
class Gate:
    def AND(a, b):
        return a & b
    
    def OR(a, b):
        return a | b
    
    def truth_table(op_name, operation):
    inputs = [(0,0), (0,1), (1,0), (1,1)]
    print(f"Truth Table for {op_name}:")
    print("A  B | Out")
    for a, b in inputs:
        result = operation(a, b)
        print(f"{a}  {b} | {result}")

# Test
truth_table("AND", Gate.AND)
```

**Output:**
```
Truth Table for AND:
A  B | Out
0  0 | 0
0  1 | 0
1  0 | 0
1  1 | 1
```

---

### **Lab 1.3: 4-bit Adder**

**Objective:** Implement a 4-bit binary adder from scratch.

**Algorithm:**
1. Implement half-adder (1-bit without carry)
2. Implement full-adder (1-bit with carry)
3. Chain 4 full-adders
4. Test with examples

**Sample Code Structure:**
```cpp
class FullAdder {
    // A, B: inputs
    // Cin: carry in
    // Outputs: Sum, Cout
    
    bool sum = A XOR B XOR Cin;
    bool cout = (A AND B) OR (Cin AND (A XOR B));
};

class FourBitAdder {
    FourAdder adder[4];
    // Chain them: adder[i].Cout → adder[i+1].Cin
};
```

**Test Cases:**
```
Test 1: 0101 (5) + 0011 (3) = 1000 (8)
Test 2: 1111 (15) + 0001 (1) = overflow (10000)
Test 3: 1010 (10) + 0101 (5) = 1111 (15)
```

---

### **Lab 1.4: Traffic Light FSM**

**Objective:** Design a finite state machine for traffic light control.

**States:**
- Red: 30 seconds
- Green: 30 seconds
- Yellow: 10 seconds

**Inputs:** Timer (counts down)  
**Outputs:** LED color

**Pseudocode:**
```
State = RED, timer = 30

Each second:
    timer--
    if timer == 0:
        State = next_state()
        timer = duration[next_state]
    
    output = color[State]

State transitions:
    RED → GREEN → YELLOW → RED
```

**Challenge:** Make it respond to button presses (pedestrian crossing)

---

## 🌟 **INTERMEDIATE LABS (Week 3-4)**

### **Lab 2.1: 5-Stage Pipeline Simulator**

**Objective:** Simulate CPU pipeline with hazard detection.

**Stages:**
1. FETCH: Read instruction
2. DECODE: Interpret it
3. EXECUTE: ALU operation
4. MEMORY: Load/store
5. WRITEBACK: Save result

**Pseudocode:**
```cpp
class Pipeline {
    Instruction stage[5];  // One per stage
    
    void clock() {
        // Move down pipeline
        stage[4] = stage[3];  // WB ← MEM
        stage[3] = stage[2];  // MEM ← EX
        stage[2] = stage[1];  // EX ← DE
        stage[1] = stage[0];  // DE ← FE
        stage[0] = fetch();   // FE ← memory
    }
    
    int get_ipc() {  // Instructions per cycle
        return instructions_completed / cycles;
    }
};
```

**Test Cases:**
```
Test 1: 10 independent instructions
Expected: IPC ≈ 1.0 (one per cycle after fill)

Test 2: Data dependency
    Add R1, R2, R3
    Sub R4, R1, R5   ← Waits for R1
Expected: Stall detected, IPC < 1.0

Test 3: Branch
    BEQ R1, R2, LABEL
    Sub R4, R5, R6   ← Flush if mispredicted
Expected: Pipeline flush on misprediction
```

---

### **Lab 2.2: Cache Simulator**

**Objective:** Simulate L1 cache with different policies.

**Parameters:**
- Size: 4 KB
- Line size: 64 bytes
- Associativity: 1-way, 2-way, 4-way
- Replacement: LRU, Random

**Pseudocode:**
```cpp
class Cache {
    int size;  // 4KB
    int lineSize;  // 64B
    int associativity;  // ways
    
    CacheLine lines[num_sets][associativity];
    
    bool read(Address addr) {
        int set = (addr >> 6) % num_sets;
        
        for (int way = 0; way < associativity; way++) {
            if (lines[set][way].tag == addr >> log2(set)) {
                return HIT;  // Found!
            }
        }
        return MISS;  // Not found
    }
};
```

**Traces to Simulate:**
```
Address Sequence:
0x1000, 0x1040, 0x2000, 0x1000, 0x3000, ...

Calculate:
- Hit rate (%)
- Miss rate (%)
- MPKI (Misses Per Kilo Instructions)
```

---

### **Lab 2.3: CUDA Matrix Multiplication**

**Objective:** Write GPU kernel for matrix multiply.

**Host Code (C++):**
```cpp
// C = A * B
// A: M x K, B: K x N, C: M x N

cudaMalloc(&d_A, M*K*sizeof(float));
cudaMalloc(&d_B, K*N*sizeof(float));
cudaMalloc(&d_C, M*N*sizeof(float));

dim3 threads(16, 16);
dim3 blocks((N+15)/16, (M+15)/16);
matmul_kernel<<<blocks, threads>>>(d_A, d_B, d_C, M, K, N);

cudaMemcpy(h_C, d_C, M*N*sizeof(float), cudaMemcpyDeviceToHost);
```

**Kernel Code (CUDA):**
```cuda
__global__ void matmul_kernel(float *A, float *B, float *C, int M, int K, int N) {
    int row = blockIdx.y * blockDim.y + threadIdx.y;
    int col = blockIdx.x * blockDim.x + threadIdx.x;
    
    if (row < M && col < N) {
        float sum = 0;
        for (int i = 0; i < K; i++) {
            sum += A[row*K + i] * B[i*N + col];
        }
        C[row*N + col] = sum;
    }
}
```

**Optimization Challenge:**
- Baseline: ~10 GFLOPS
- With shared memory: ~100 GFLOPS
- Target: >300 GFLOPS

---

## 💎 **ADVANCED LABS (Week 5+)**

### **Lab 3.1: Out-of-Order CPU Simulator**

**Objective:** Simulate dynamic instruction scheduling.

**Features:**
1. Register renaming (physical registers)
2. Reorder Buffer (instruction order tracking)
3. Execution with data forwarding

**Pseudocode:**
```cpp
class OOO_CPU {
    ReorderBuffer rob[256];
    PhysicalRegFile phys_regs[512];
    
    void issue(Instruction instr) {
        // Allocate physical registers
        instr.phys_dest = allocate_phys_reg();
        instr.phys_src1 = rename(instr.logical_src1);
        instr.phys_src2 = rename(instr.logical_src2);
        
        // Add to ROB
        rob.push(instr);
        
        // Try to execute if operands ready
        if (phys_regs[instr.phys_src1].ready && 
            phys_regs[instr.phys_src2].ready) {
            execute(instr);
        }
    }
};
```

**Test:** Reorder instructions based on data dependencies

---

### **Lab 3.2: System Performance Profiler**

**Objective:** Build a tool to identify bottlenecks.

**Uses:** `perf` data to analyze:
1. CPU vs Memory bound
2. Cache miss rate
3. Branch misprediction rate
4. IPC (Instructions Per Cycle)

**Output:**
```
═══ Performance Report ═══
Instructions: 1B
Cycles: 2B
IPC: 0.5

CPU Bound: NO (IPC = 0.5 < 2.0 expected)
Memory Bound: YES
  L1 miss rate: 5%
  L2 miss rate: 15%
  L3 miss rate: 1%

Recommendation: Optimize memory access pattern
  - Use more cache-friendly algorithm
  - Increase spatial locality
```

---

## 📊 **Lab Grading Rubric**

| Aspect | Points | Criteria |
|--------|--------|----------|
| Correctness | 40 | Produces correct output for all tests |
| Efficiency | 30 | Reasonable algorithm complexity |
| Code Quality | 20 | Clean, documented, well-structured |
| Challenge | 10 | Bonus for advanced features |

**Total: 100 points**

---

## 🚀 **Lab Completion Checklist**

- [ ] Run all provided test cases
- [ ] Pass all correctness tests
- [ ] Document your implementation
- [ ] Analyze performance (if applicable)
- [ ] Complete challenge extension (bonus)
- [ ] Write 1-page lab report

---

## 📝 **Lab Report Template**

```markdown
# Lab Report: [Lab Name]

## Objective
[1 sentence]

## Implementation
- Approach: [Algorithm used]
- Language: [C++/Python/CUDA]
- Lines of code: [~]

## Results
- Test 1: PASS/FAIL
- Test 2: PASS/FAIL
- Performance: [time/throughput/IPC]

## Challenges
[What was hard?]

## Lessons Learned
[What did you learn?]

## Code
[Attached or linked]
```

---

## 🔗 **Ready to Start?**

1. Pick a lab from this page
2. Read the objective carefully
3. Implement step-by-step
4. Test thoroughly
5. Write report
6. Submit!

**Need help?** Check solutions/ or ask in Discussions!

