# 📚 FOUNDATIONS: Binary, Logic & Digital Design

## Module Overview

**Duration:** 3-5 days  
**Prerequisites:** Basic math  
**Outcomes:** Understand digital systems fundamentals

---

## 🔹 0.1: Binary & Number Systems

### **Binary Representation**

Everything in computers is binary: 0 or 1

**Examples:**
```
Decimal → Binary
0       → 0
1       → 1
2       → 10
3       → 11
4       → 100
255     → 11111111
1000    → 1111101000
```

**Key Insight:** Each position represents a power of 2

```
Binary: 1  0  1  0  1
Weight: 16 8  4  2  1  = 21 decimal
        2⁴ 2³ 2² 2¹ 2⁰
```

### **Converting Binary to Decimal**

**Method:** Sum the weights where bit is 1

```
11010₂ = 1×2⁴ + 1×2³ + 0×2² + 1×2¹ + 0×2⁰
       = 16 + 8 + 0 + 2 + 0
       = 26₁₀
```

### **Converting Decimal to Binary**

**Method:** Repeatedly divide by 2, track remainders

```
25 ÷ 2 = 12 remainder 1  ↓ Read upwards
12 ÷ 2 = 6  remainder 0
6  ÷ 2 = 3  remainder 0
3  ÷ 2 = 1  remainder 1
1  ÷ 2 = 0  remainder 1

25₁₀ = 11001₂
```

### **Hexadecimal (Base 16)**

Used because it's compact and maps to binary nicely.

```
0-9: Same as decimal
A: 10
B: 11
C: 12
D: 13
E: 14
F: 15
```

**Binary ↔ Hex is easy (4 binary = 1 hex digit):**

```
1111 0101 1100 1010
  F     5     C     A
= 0xF5CA
```

### **Two's Complement (Negative Numbers)**

How do we represent -5 in 8 bits?

```
Method:
1. Write positive: 0000 0101 (+5)
2. Flip all bits:  1111 1010
3. Add 1:          1111 1011 (-5)

To verify: Add 5 + (-5)
0000 0101
1111 1011
---------
1 0000 0000  (overflow into 9th bit, ignored)
= 0000 0000 = 0 ✓
```

**Range:**
- 8-bit: -128 to +127
- 16-bit: -32,768 to +32,767
- 32-bit: -2.1B to +2.1B
- 64-bit: huge!

### **Exercises**

**Easy:**
1. Convert 42 to binary
2. Convert 10101011 to decimal
3. What's 0xFF in decimal?

**Medium:**
4. Convert -7 to 8-bit two's complement
5. What range can 6 bits represent (signed)?
6. Add 5 + (-3) in binary using two's complement

**Hard:**
7. Why does two's complement work?
8. What's 1 + (-1) in 3-bit two's complement?

---

## 🔹 0.2: Boolean Algebra & Logic Gates

### **Basic Operations**

**AND (⋀ or ⋅):**
```
Truth Table:
A  B  |  A AND B
0  0  |  0
0  1  |  0
1  0  |  0
1  1  |  1

Rule: Output is 1 only if BOTH inputs are 1
```

**OR (⋁ or +):**
```
A  B  |  A OR B
0  0  |  0
0  1  |  1
1  0  |  1
1  1  |  1

Rule: Output is 1 if ANY input is 1
```

**NOT (¬ or '):**
```
A  |  NOT A
0  |  1
1  |  0

Rule: Output is opposite of input
```

**XOR (⊕):**
```
A  B  |  A XOR B
0  0  |  0
0  1  |  1
1  0  |  1
1  1  |  0

Rule: Output is 1 if inputs are DIFFERENT
```

### **De Morgan's Laws**

Super important! They tell us how to simplify circuits.

```
(A ⋅ B)' = A' + B'     (NOT AND = OR NOT)
(A + B)' = A' ⋅ B'     (NOT OR = AND NOT)
```

**Example:**
```
NOT (A AND B) is the same as (NOT A) OR (NOT B)

In hardware:
One NOT AND gate = Three gates (NOT NOT OR)
Saves transistors!
```

### **Karnaugh Maps (K-maps)**

Simplify Boolean expressions visually.

**2-variable K-map:**
```
     B'  B
A'  0   1
A   2   3

Fill in your truth table values, then group 1's
```

**Example: Simplify A⋅B + A⋅B'**
```
  B'  B
A' 0  0
A  1  1

Group of 2 → Output: A
(You can drop B because it doesn't matter)
```

### **Exercises**

**Easy:**
1. Create truth table for A OR B
2. Simplify: A ⋅ A ⋅ B
3. What is NOT (A AND B)?

**Medium:**
4. Use K-map to simplify: A⋅B⋅C + A⋅B⋅C' + A'⋅B⋅C
5. Draw truth table for XOR
6. Apply De Morgan's: (A+B+C)'

**Hard:**
7. Design a circuit for majority function (3 inputs, output 1 if 2+ are 1)
8. Simplify: (A+B)⋅(A'+C)⋅(B+C)

---

## 🔹 0.3: Digital Circuits

### **Combinational Logic**

Output depends ONLY on current inputs (no memory).

**Example: 2-to-1 Multiplexer**
```
Inputs: A, B, Select (S)
Output: Y

Truth Table:
S  |  Y
0  |  A
1  |  B

Formula: Y = (S' ⋅ A) + (S ⋅ B)
```

**Example: 1-bit Full Adder**
```
Inputs: A, B, Cin (carry in)
Outputs: Sum, Cout

Sum = A ⊕ B ⊕ Cin
Cout = A⋅B + Cin⋅(A⊕B)
```

### **Sequential Logic**

Output depends on current inputs AND past state (has memory).

**SR (Set-Reset) Latch:**
```
Inputs: S (Set), R (Reset)
Output: Q (current state)

If S=1, R=0 → Q becomes 1
If S=0, R=1 → Q becomes 0
If S=1, R=1 → INVALID (avoid!)
```

### **Clock Signals**

**Frequency:** How many cycles per second (Hz)
- 1 GHz = 1 billion cycles per second
- Cycle time = 1/frequency

**Period:** Time for one complete cycle
- 1 GHz = 1 ns period (one operation per nanosecond!)

**Propagation Delay:** Time for signal to travel through gates
- Modern: 0.1-1 ns per gate
- Limits how fast we can clock

### **Exercises**

**Easy:**
1. Design 4-to-1 multiplexer truth table
2. What's the output of full adder when A=1, B=1, Cin=0?
3. Draw clock signal with 1 ns period

**Medium:**
4. Design a D flip-flop using gates
5. Create a 2-bit counter state diagram
6. Calculate max clock frequency given gate delays

---

## 🧪 **Lab: Binary & Logic Simulator**

Build a program that:
1. Converts numbers (decimal ↔ binary ↔ hex)
2. Performs binary arithmetic
3. Creates truth tables
4. Simplifies Boolean expressions

**Sample Output:**
```
$ ./simulator
Enter decimal: 42
Binary: 101010
Hex: 0x2A

Enter binary: 1111
Decimal: 15
Hex: 0xF

Enter Boolean expression: (A+B)*(A'+C)
Truth table:
A B C | Output
0 0 0 | 0
0 0 1 | 1
... (continue for all 8 combinations)
```

---

## 📝 **Key Takeaways**

✅ Everything is binary (0 and 1)  
✅ Two's complement for negative numbers  
✅ Boolean algebra simplifies circuits  
✅ K-maps find minimal expressions  
✅ Combinational circuits have no memory  
✅ Sequential circuits have state  
✅ Clock speed limited by gate delays  

---

## 📚 **Resources**

- **Read:** "Digital Design" Ch. 1-2 - Morris Mano
- **Watch:** Crash Course CS Ep. 3-4
- **Practice:** 50+ problems in challenges/foundations/
- **Next:** Move to 01-digital-logic/

