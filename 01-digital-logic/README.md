# 🔧 **DIGITAL LOGIC: Gates, Circuits & FSMs**

## Module Overview

**Duration:** 5-7 days  
**Prerequisites:** 00-foundations/  
**Outcomes:** Design combinational & sequential circuits

---

## 🔹 1.1: Combinational Circuits (Adders, Multiplexers, ALU)

### **Half Adder (1-bit addition without carry in)**

Adding two bits:

```
A  B  | Sum  Carry
0  0  | 0    0
0  1  | 1    0
1  0  | 1    0
1  1  | 0    1
```

**Circuit:**
```
Sum = A XOR B
Carry = A AND B
```

### **Full Adder (1-bit addition with carry in)**

Adding three bits (A, B, Cin):

```
A  B  Cin | Sum  Cout
0  0  0   | 0    0
0  0  1   | 1    0
0  1  0   | 1    0
0  1  1   | 0    1
1  0  0   | 1    0
1  0  1   | 0    1
1  1  0   | 0    1
1  1  1   | 1    1
```

**Circuit:**
```
Sum = A XOR B XOR Cin
Cout = (A AND B) OR (Cin AND (A XOR B))
```

### **4-bit Adder (Ripple Carry)**

Chain four full adders:

```
   A3 B3     A2 B2     A1 B1     A0 B0
   |  |      |  |      |  |      |  |
   FA       FA       FA       FA
   |        |        |        |
   Cout3 —> Cin2     Cin1 —> Cin0
    |                            |
   S3      S2       S1       S0
```

**Example: 5 + 3 = 8**
```
  0101 (5)
+ 0011 (3)
-------
  1000 (8)
```

### **Multiplexer (Data Selector)**

Choose one of several inputs based on selector.

**2-to-1 Mux:**
```
Select  | Output
0       | A
1       | B

Y = (S' ⋅ A) + (S ⋅ B)
```

**4-to-1 Mux:**
```
S1 S0  | Output
0  0   | A
0  1   | B
1  0   | C
1  1   | D

Y = (S1'⋅S0'⋅A) + (S1'⋅S0⋅B) + (S1⋅S0'⋅C) + (S1⋅S0⋅D)
```

### **Decoder**

Converts binary code to one-hot output.

**2-to-4 Decoder:**
```
S1 S0  | Out3 Out2 Out1 Out0
0  0   | 0    0    0    1
0  1   | 0    0    1    0
1  0   | 0    1    0    0
1  1   | 1    0    0    0

Out0 = S1' ⋅ S0'
Out1 = S1' ⋅ S0
Out2 = S1 ⋅ S0'
Out3 = S1 ⋅ S0
```

### **ALU (Arithmetic Logic Unit)**

Performs arithmetic & logic operations.

**Simple 1-bit ALU:**
```
OP  | Function
00  | A AND B
01  | A OR B
10  | A XOR B
11  | A + B (addition)
```

---

## 🔹 1.2: Sequential Logic (Flip-Flops & Latches)

### **SR Latch (Set-Reset, No Clock)**

Has memory! Remembers last state.

```
S R | Q  Q'
0 0 | Q  Q'  (no change)
0 1 | 0  1   (reset)
1 0 | 1  0   (set)
1 1 | ?  ?   (invalid, avoid!)
```

**How it works:** Built from two cross-coupled NOR gates

**Key:** If S=1 briefly, Q becomes 1 and stays 1 (memory!)

### **D Flip-Flop (Clocked, Best for Practice)**

```
Edge triggered (samples on rising clock edge)

Input D before clock: D → Q after clock rises
(ignores D while clock is low)
```

**Timing Constraints:**
- **Setup time:** D must be stable for Tsu before clock
- **Hold time:** D must stay stable for Th after clock

**Application:**
```cpp
// Pseudocode: Storage register
On rising clock edge:
    Q = D;
```

### **Edge Triggered vs Level Triggered**

**Level Triggered:** Responds while clock is high
```
Clock ├─────────┐
      │         │
  ┌──────────────────┐
  │ D propagates to Q │
  └──────────────────┘
```

**Edge Triggered:** Responds only on transition
```
Clock ├─┐
      │ │
      └─┴──────
  (Only samples on this edge)
```

**Better:** Edge triggered (prevents timing issues)

---

## 🔹 1.3: Finite State Machines (FSMs)

### **Traffic Light Controller**

States: Red → Green → Yellow → Red

```
State diagram:
     START
       |
    RED (S0)
    /  \
   /    \ 30 sec
  |      ↓
YELLOW (S2) ← GREEN (S1)
  |          30 sec
  |←─────────↑
    40 sec
```

**State transition table:**
```
Current | Input  | Next | Output
S0 (R)  | time   | S1   | Red light
S1 (G)  | time   | S2   | Green light
S2 (Y)  | time   | S0   | Yellow light
```

**State encoding (2 bits):**
```
S0 (Red)    = 00
S1 (Green)  = 01
S2 (Yellow) = 10
```

### **Fibonacci Counter (Generates Sequence 1,1,2,3,5,8...)**

```
States: Each Fibonacci number

FSM Logic:
- Store current and previous Fibonacci number
- On each clock: next = current + previous
- Output current number
```

---

## 🔹 1.4: Timing & Clocking

### **Propagation Delay**

Time for signal to travel through gates.

```
Input ──[Gate A]──[Gate B]──[Gate C]─→ Output
      Td_A    Td_B    Td_C
      
Total delay = Td_A + Td_B + Td_C
```

**Modern CPUs:**
- 0.1-0.5 ns per gate (7-10 nm technology)
- Multi-gigahertz designs have 10-30 gate delays per cycle

### **Clock Frequency Limit**

```
Max Frequency = 1 / (longest path + setup time)

Example:
Longest path = 2 ns
Setup time = 0.1 ns
Max clock = 1 / 2.1 ns = 476 MHz
```

### **Metastability**

When input changes during setup/hold window → undefined behavior!

```
D ─────┐
       │ D Flip-flop ─→ Q (undefined!)
Clock ─┴───────┘

Danger zone: Signal changes near clock edge
```

**Solution: Synchronizer**
```
Async Input → FF1 → FF2 → Safe Output
            (stage 1)  (stage 2)

Two stages reduce metastability to seconds
```

---

## 🧪 **Lab 1: Build ALU**

Implement a 4-bit ALU with operations: ADD, AND, OR, XOR

**Input:** 
- A (4-bit), B (4-bit), OP (2-bit selector)

**Output:**
- Result (4-bit)

**Evaluation:**
```
Test 1: A=5, B=3, OP=00 (AND) → Expected: 1 (0101 AND 0011)
Test 2: A=5, B=3, OP=01 (OR)  → Expected: 7 (0101 OR 0011)
Test 3: A=5, B=3, OP=10 (XOR) → Expected: 6 (0101 XOR 0011)
Test 4: A=5, B=3, OP=11 (ADD) → Expected: 8 (5+3)
```

---

## 🧪 **Lab 2: FSM - Traffic Light**

Design a traffic light that changes every 30 seconds.

**States:** Red (30s) → Green (30s) → Yellow (10s) → Red

**Hands-on:** 
1. Create state diagram
2. Write state transition table
3. Design logic for next state
4. Build simulation
5. Verify timing

---

## 📝 **Key Takeaways**

✅ Full adders chain for multi-bit addition  
✅ Multiplexers select data  
✅ Flip-flops store state  
✅ FSMs model sequential behavior  
✅ Timing constraints limit frequency  
✅ Metastability requires synchronizers  

---

## 📚 **Next Steps**

→ [02-computer-organization/](../02-computer-organization/) for ISA & instruction execution

