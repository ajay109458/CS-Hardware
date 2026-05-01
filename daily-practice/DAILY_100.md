# 📅 **DAILY PRACTICE: 100 Days of Hardware**

30-minute daily exercises to master hardware concepts.

---

## **WEEK 1-4: Binary & Logic (Days 1-20)**

### **Day 1: Binary Representation**
**Problem (10 min):**
Convert these to binary:
- 73
- 255
- 1024
- -16 (8-bit two's complement)

**Concept (10 min):**
Why does binary work? Powers of 2 allow compact representation.

**Exercise (10 min):**
Write C function: `int to_binary_string(int n)`

---

### **Day 2: Boolean Operations**
**Problem (10 min):**
Create truth table for: (A OR B) AND (A XOR C)

**Concept (10 min):**
How XOR is different from OR (exclusive vs inclusive)

**Exercise (10 min):**
Implement: `int xor_gate(int a, int b)`

---

### **Day 3: Logic Gates**
**Problem (10 min):**
Design a circuit for majority(A, B, C): output 1 if 2+ inputs are 1

**Concept (10 min):**
De Morgan's Laws simplify circuits dramatically

**Exercise (10 min):**
Simplify: (A+B)'⋅(C'+D) using De Morgan's

---

### **Day 4: K-maps**
**Problem (10 min):**
Simplify 4-variable function using K-map

**Concept (10 min):**
Grouping in K-maps finds minimal solution

**Exercise (10 min):**
Write K-map solver

---

### **Day 5: Adder Design**
**Problem (10 min):**
Design 2-bit adder truth table

**Concept (10 min):**
Full adder: How carry propagates

**Exercise (10 min):**
Implement 4-bit adder

---

### **Days 6-20: Continue pattern**
Each day:
- One practice problem (10 min)
- One concept review (10 min)
- One coding/design exercise (10 min)

Topics: Multiplexers, decoders, FSMs, latches, flip-flops

---

## **WEEK 5-8: CPU Basics (Days 21-40)**

### **Day 21: ISA & Instructions**
**Problem (10 min):**
Decode MIPS instruction: `0x8C240004`
- Opcode?
- Address?
- Register?

**Concept (10 min):**
Instruction encoding: Opcode, registers, immediates

**Exercise (10 min):**
Implement instruction decoder

---

### **Day 22: Instruction Execution**
**Problem (10 min):**
Trace execution of:
```
Add R1, R2, R3
Sub R4, R1, R5
```

**Concept (10 min):**
Fetch-decode-execute cycle

**Exercise (10 min):**
Simulate CPU for 10 instructions

---

### **Day 23: Pipeline Basics**
**Problem (10 min):**
If pipeline has 5 stages, and memory takes 200 cycles to fetch:
- How many cycles for first instruction?
- How many cycles for 100 instructions?

**Concept (10 min):**
Throughput vs latency distinction

**Exercise (10 min):**
Calculate CPI (cycles per instruction)

---

### **Days 24-40: Continue pattern**
Topics: Hazards, branch prediction, superscalar, out-of-order

---

## **WEEK 9-12: Memory Systems (Days 41-60)**

### **Day 41: Cache Basics**
**Problem (10 min):**
Given 4 KB cache, 64B line size:
- How many cache lines?
- If address is 32-bit, how many bits for offset?

**Concept (10 min):**
Cache line: Minimum unit of data transfer

**Exercise (10 min):**
Design cache address decoder

---

### **Day 42: Cache Policies**
**Problem (10 min):**
Trace LRU replacement:
- Access: 1, 2, 3, 4, 1, 5, 2, 6 (4-entry cache)
- Calculate hit rate

**Concept (10 min):**
LRU keeps most recently used data

**Exercise (10 min):**
Implement LRU tracker

---

### **Days 43-60: Continue pattern**
Topics: Associativity, write policies, virtual memory, TLB, page faults

---

## **WEEK 13-16: Concurrency (Days 61-80)**

### **Day 61: False Sharing**
**Problem (10 min):**
Two threads updating different variables in same 64B cache line.
Estimate performance impact.

**Concept (10 min):**
Cache coherency causes synchronization overhead

**Exercise (10 min):**
Write code demonstrating false sharing

---

### **Days 62-80: Continue pattern**
Topics: Locks, atomics, memory barriers, lock-free structures

---

## **WEEK 17-20: Systems (Days 81-100)**

### **Day 81: NUMA**
**Problem (10 min):**
System has 2 sockets, each 8 cores + 64 GB.
If thread accesses local: 50 ns
If thread accesses remote: 200 ns
How much slower if accessing 30% remote?

**Concept (10 min):**
NUMA: Non-uniform access time

**Exercise (10 min):**
Calculate expected latency with locality

---

### **Days 82-100: Review & Synthesis**
Days 82-85: Weak areas review  
Days 86-90: Integration problems (multiple concepts)  
Days 91-95: Real system analysis  
Days 96-100: Final mock exam + celebration!

---

## 📊 **Progress Tracker**

Print this and check off each day:

```
Week 1  ☐☐☐☐☐☐☐ (Binary & Logic)
Week 2  ☐☐☐☐☐☐☐
Week 3  ☐☐☐☐☐☐☐
Week 4  ☐☐☐☐☐☐☐
Week 5  ☐☐☐☐☐☐☐ (CPU Basics)
Week 6  ☐☐☐☐☐☐☐
Week 7  ☐☐☐☐☐☐☐
Week 8  ☐☐☐☐☐☐☐
Week 9  ☐☐☐☐☐☐☐ (Memory)
Week 10 ☐☐☐☐☐☐☐
Week 11 ☐☐☐☐☐☐☐
Week 12 ☐☐☐☐☐☐☐
Week 13 ☐☐☐☐☐☐☐ (Concurrency)
Week 14 ☐☐☐☐☐☐☐
Week 15 ☐☐☐☐☐☐☐
Week 16 ☐☐☐☐☐☐☐
Week 17 ☐☐☐☐☐☐☐ (Systems)
Week 18 ☐☐☐☐☐☐☐
Week 19 ☐☐☐☐☐☐☐
Week 20 ☐☐☐☐☐☐☐ ← You did it! 🎉
```

---

## 🎯 **Sample Problems**

### **Quick Reference**

**Binary conversion:**
- 10₁₀ = 1010₂
- 256₁₀ = 100000000₂
- FF₁₆ = 11111111₂

**Memory latency:**
- L1: 4 cycles (hit)
- L2: 10 cycles (hit on L1 miss)
- L3: 40 cycles (hit on L2 miss)
- RAM: 200 cycles (L3 miss)

**Common Mistakes:**
- ❌ Forgetting carry in addition
- ❌ Confusing binary and hexadecimal
- ❌ Not accounting for sign bit
- ❌ Assuming uniform memory access time

---

## 💪 **Day 100: Celebration!**

**You've completed:**
- ✅ 100 daily problems
- ✅ 50 hours of focused learning
- ✅ Expert-level intuition
- ✅ Ready for GATE/interviews/career

**What's next?**
- Try the mock exams (mock-exams/)
- Do the capstone projects (projects/)
- Help others learn
- Start your hardware career!

