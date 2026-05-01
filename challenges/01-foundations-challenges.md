# Challenge Set 01: Digital Logic Foundations

**50 Problems — Binary, Number Systems, Boolean Algebra, Digital Logic**  
**Answers included at the end of each section**

---

## How to Use This Challenge Set

Work through problems in order. Attempt each problem independently before checking the answer. For design problems, sketch your circuit before writing equations. Time yourself — aim for:
- Easy: 2–3 minutes per problem
- Medium: 5–8 minutes per problem
- Hard: 10–20 minutes per problem

---

# SECTION 1: EASY (Problems 1–20)

## Binary Conversions and Number Systems

---

**Problem 1**  
Convert the binary number `1011 0110` to:  
(a) Decimal  
(b) Hexadecimal  
(c) Octal

**Answer 1**  
(a) `1011 0110` = 128+32+16+4+2 = **182**  
(b) Split into nibbles: `1011` = B, `0110` = 6 → **0xB6**  
(c) Group in 3s from right: `001 011 011 0` → wait, align: `010 110 110` → 2,6,6 → **0o266**

---

**Problem 2**  
Convert decimal `237` to:  
(a) Binary (show division method)  
(b) Hexadecimal  
(c) BCD (Binary Coded Decimal)

**Answer 2**  
(a) 237÷2=118r1, 118÷2=59r0, 59÷2=29r1, 29÷2=14r1, 14÷2=7r0, 7÷2=3r1, 3÷2=1r1, 1÷2=0r1 → read remainders up: **1110 1101**  
(b) 237 = 14×16 + 13 → E=14, D=13 → **0xED**  
(c) 2=0010, 3=0011, 7=0111 → **0010 0011 0111**

---

**Problem 3**  
Convert hexadecimal `0xABCD` to:  
(a) Binary  
(b) Decimal  
(c) Octal

**Answer 3**  
(a) A=1010, B=1011, C=1100, D=1101 → **1010 1011 1100 1101**  
(b) 10×4096 + 11×256 + 12×16 + 13 = 40960+2816+192+13 = **43981**  
(c) 1010 1011 1100 1101 → group in 3s from right: 001 010 101 111 001 101 → **125715** (octal)

---

**Problem 4**  
Represent decimal `+53` and `−53` in 8-bit:  
(a) Sign-magnitude  
(b) One's complement  
(c) Two's complement

**Answer 4**  
53 in binary: 0011 0101  
(a) +53 = **0011 0101**, −53 = **1011 0101** (set MSB=1)  
(b) +53 = **0011 0101**, −53 = **1100 1010** (flip all bits)  
(c) +53 = **0011 0101**, −53 = **1100 1011** (flip then add 1: 1100 1010 + 1)

---

**Problem 5**  
What decimal value does the 8-bit two's complement number `1010 0111` represent?

**Answer 5**  
MSB=1, so negative. Find magnitude: flip → `0101 1000`, add 1 → `0101 1001` = 64+16+8+1 = 89.  
Value = **−89**

---

**Problem 6**  
Add the following 4-bit two's complement numbers. Detect overflow.  
(a) `0110` + `0101`  
(b) `1010` + `1101`  
(c) `0011` + `0100`

**Answer 6**  
(a) 0110(+6) + 0101(+5) = 1011 → but 1011 in 4-bit signed = −5. **Overflow!** (pos+pos=neg)  
(b) 1010(−6) + 1101(−3) = 10111 → drop carry → 0111(+7). **Overflow!** (neg+neg=pos)  
(c) 0011(+3) + 0100(+4) = 0111(+7). **No overflow.** ✓

---

**Problem 7**  
Compute `0b10110100 - 0b01001101` using two's complement subtraction (8-bit).

**Answer 7**  
A = 1011 0100 (180)  
B = 0100 1101 (77)  
−B in two's complement: flip 0100 1101 → 1011 0010, +1 → **1011 0011**  
A + (−B) = 1011 0100 + 1011 0011 = 1 0110 0111 → drop carry → **0110 0111** = 103  
Verify: 180 − 77 = 103 ✓

---

**Problem 8**  
Write the truth table for the Boolean function `F(A,B,C) = A·B + B'·C`.  
How many minterms does F have?

**Answer 8**  
```
A  B  C | B' | A·B | B'·C | F
0  0  0 |  1 |  0  |  0   | 0
0  0  1 |  1 |  0  |  1   | 1   <- minterm 1
0  1  0 |  0 |  0  |  0   | 0
0  1  1 |  0 |  0  |  0   | 0
1  0  0 |  1 |  0  |  0   | 0
1  0  1 |  1 |  0  |  1   | 1   <- minterm 5
1  1  0 |  0 |  1  |  0   | 1   <- minterm 6
1  1  1 |  0 |  1  |  0   | 1   <- minterm 7
```
**4 minterms**: {1, 5, 6, 7}

---

**Problem 9**  
Express the function from Problem 8 as a sum of minterms Σm(...) and a product of maxterms ΠM(...).

**Answer 9**  
F = 1 at rows {1,5,6,7} → **Σm(1, 5, 6, 7)**  
F = 0 at rows {0,2,3,4} → maxterms M0, M2, M3, M4 → **ΠM(0, 2, 3, 4)**

---

**Problem 10**  
Apply De Morgan's theorem to simplify:  
(a) `(A + B)'`  
(b) `(A · B · C)'`  
(c) `((A + B') · C)'`

**Answer 10**  
(a) **A' · B'**  
(b) **A' + B' + C'**  
(c) `(A + B')'` + C' = (A' · B) + C' → **A'·B + C'**

---

**Problem 11**  
Simplify using Boolean algebra (show each step):  
`F = A·B + A·B' + A'·B`

**Answer 11**  
```
F = A·B + A·B' + A'·B
  = A·(B + B') + A'·B      (distributive)
  = A·1 + A'·B              (complement law: B+B'=1)
  = A + A'·B                (identity)
  = (A + A')·(A + B)        (distributive in reverse)
  = 1·(A + B)               (complement)
  = A + B
```
**F = A + B**

---

**Problem 12**  
Construct the truth table for a 2-input XNOR gate and verify that `XNOR(A,B) = NOT(XOR(A,B)) = A·B + A'·B'`.

**Answer 12**  
```
A  B | XOR | XNOR | A·B | A'·B' | A·B+A'·B'
0  0 |  0  |  1   |  0  |   1   |     1   ✓
0  1 |  1  |  0   |  0  |   0   |     0   ✓
1  0 |  1  |  0   |  0  |   0   |     0   ✓
1  1 |  0  |  1   |  1  |   0   |     1   ✓
```
XNOR is the **equality detector**: output 1 iff inputs are equal.

---

**Problem 13**  
How many distinct Boolean functions exist for 3 input variables? For n variables?

**Answer 13**  
A Boolean function of n variables has 2^n rows in its truth table. Each row can independently be 0 or 1, giving **2^(2^n)** distinct functions.  
- n=1: 2^2 = 4 functions
- n=2: 2^4 = 16 functions
- n=3: 2^8 = **256 functions**
- n=4: 2^16 = 65,536 functions

---

**Problem 14**  
Convert the following to IEEE 754 single-precision float (show all fields):  
Decimal value: **−6.75**

**Answer 14**  
Step 1: 6.75 = 110.11 in binary  
Step 2: Normalize: 1.1011 × 2^2  
Step 3: Sign = 1 (negative)  
Step 4: Exponent = 2 + 127 = 129 = **1000 0001**  
Step 5: Mantissa (drop leading 1): **1011 0000 0000 0000 0000 000** (23 bits)  
Result: `1 10000001 10110000000000000000000`  
Hex: **0xC0D80000**

---

**Problem 15**  
What are the advantages of two's complement over sign-magnitude representation for integer arithmetic?

**Answer 15**  
1. **Unique zero**: sign-magnitude has +0 and −0; two's complement has exactly one zero.
2. **Simple addition/subtraction**: The same hardware adder works for both add and subtract; no need to compare signs.
3. **No end-around carry**: Unlike one's complement, two's complement subtraction requires no special correction step.
4. **Range asymmetry**: 8-bit two's complement: −128 to +127 (one extra negative value).
5. **Overflow detection**: Easy — check if carry into MSB ≠ carry out of MSB.

---

**Problem 16**  
A logic circuit has the equation `F = A'BC + AB'C + ABC' + ABC`. Identify all minterms and determine if F can be simplified to a 2-input gate.

**Answer 16**  
Minterms: A'BC=m3, AB'C=m5, ABC'=m6, ABC=m7 → **Σm(3,5,6,7)**  
Use K-map (3 variables):
```
     BC
  AB  00  01  11  10
   0 | 0 | 0 | 1 | 0 |
   1 | 0 | 1 | 1 | 1 |
```
Group {6,7}: A·B  
Group {5,7}: A·C  
Group {3,7}: B·C  
F = A·B + A·C + B·C = **majority function** (output 1 if at least 2 of 3 inputs are 1).  
This cannot be reduced to a single 2-input gate.

---

**Problem 17**  
Implement a 2-to-1 multiplexer using only NAND gates. Draw the gate diagram symbolically and verify with a truth table.  
(Recall: MUX output = S'·A + S·B)

**Answer 17**  
Using the identity: `S'·A + S·B = NAND(NAND(A,S'), NAND(B,S))`  
Gate implementation:
```
NAND1: G1 = NAND(A, S')  where S' = NAND(S,S)
NAND2: G2 = NAND(B, S)
OUT  = NAND(G1, G2)
```
Truth table verification:
```
S  A  B | S' | G1=NAND(A,S') | G2=NAND(B,S) | OUT=NAND(G1,G2)
0  0  0 |  1 |       1       |      1        |       0  = A=0 ✓
0  0  1 |  1 |       1       |      1        |       0  = A=0 ✓
0  1  0 |  1 |       0       |      1        |       1  = A=1 ✓
0  1  1 |  1 |       0       |      0        |       1  = A=1 ✓
1  0  0 |  0 |       1       |      1        |       0  = B=0 ✓
1  0  1 |  0 |       1       |      0        |       1  = B=1 ✓
1  1  0 |  0 |       1       |      1        |       0  = B=0 ✓
1  1  1 |  0 |       1       |      0        |       1  = B=1 ✓
```
Total: 4 NAND gates (including the inverter for S').

---

**Problem 18**  
What is the decimal range of values representable in:  
(a) 8-bit unsigned  
(b) 8-bit two's complement  
(c) 16-bit unsigned  
(d) 32-bit two's complement

**Answer 18**  
(a) 0 to **255** (2^8 − 1)  
(b) **−128 to +127** (−2^7 to 2^7 − 1)  
(c) 0 to **65,535** (2^16 − 1)  
(d) **−2,147,483,648 to +2,147,483,647** (−2^31 to 2^31 − 1)

---

**Problem 19**  
Convert floating-point binary `0 01111110 10100000000000000000000` (IEEE 754 single) to decimal.

**Answer 19**  
Sign = 0 (positive)  
Exponent = 0111 1110 = 126; actual exponent = 126 − 127 = **−1**  
Mantissa = 1.101 (leading 1 implicit) = 1 + 0.5 + 0.125 = **1.625**  
Value = 1.625 × 2^(−1) = **0.8125**

---

**Problem 20**  
A half adder has the equations S = A⊕B, C = A·B. Show that two half adders and one OR gate construct a full adder. Verify all 8 input combinations.

**Answer 20**  
Full adder construction:  
HA1: S1 = A⊕B, C1 = A·B  
HA2: Sum = S1⊕Cin, C2 = S1·Cin  
Cout = C1 + C2  

Verification:
```
A  B  Cin | S1=A⊕B | C1=A·B | Sum=S1⊕Cin | C2=S1·Cin | Cout=C1+C2
0  0   0  |   0    |   0    |     0       |     0      |    0    ✓
0  0   1  |   0    |   0    |     1       |     0      |    0    ✓
0  1   0  |   1    |   0    |     1       |     0      |    0    ✓
0  1   1  |   1    |   0    |     0       |     1      |    1    ✓
1  0   0  |   1    |   0    |     1       |     0      |    0    ✓
1  0   1  |   1    |   0    |     0       |     1      |    1    ✓
1  1   0  |   0    |   1    |     0       |     0      |    1    ✓
1  1   1  |   0    |   1    |     1       |     0      |    1    ✓
```
All 8 rows match the expected full adder output. ✓

---

# SECTION 2: MEDIUM (Problems 21–40)

## K-Maps, Circuit Design, Two's Complement Arithmetic, Multiplexer Design

---

**Problem 21**  
Use a Karnaugh map to minimize: **F(A,B,C,D) = Σm(0,1,2,3,4,5,8,9,10,11)**

**Answer 21**  
4-variable K-map:
```
        CD
  AB   00  01  11  10
  00 |  1 | 1 | 1 | 1 |
  01 |  1 | 1 | 0 | 0 |
  11 |  0 | 0 | 0 | 0 |
  10 |  1 | 1 | 1 | 1 |
```
Group 1: top row {0,1,3,2} (A=0,B=0) → **A'·B'** (size-4 group)  
Group 2: bottom row {8,9,11,10} (A=1,B=0) → **A·B'** (size-4 group)  
Group 3: left column {0,4,8,12}? No — check col 00: {0,4,8,12} — m12 not in set.  
Revised: col 00 {0,4} + col 01 {1,5} → use the two row groups already.  
Actually rows AB=00 and AB=10 cover {0,1,2,3,8,9,10,11} → **B'** (A=0 or A=1, B=0 in all).  
Remaining: {4,5} — m4=0100, m5=0101 → AB=01, CD=00,01 → **A'·B·D'**  
Wait — {4,5}: A'=1(A=0),B'=0(B=1)... let's recheck using AB/CD notation.

Re-label: A=MSB. m4=0100: A=0,B=1,C=0,D=0; m5=0101: A=0,B=1,C=0,D=1.  
Group {4,5}: A'·B·C' (size-2).  
Main groups: B'(covers {0,1,2,3,8,9,10,11}) ✓  
Remaining: {4,5} = A'·B·C'  
**F = B' + A'·B·C' = B' + A'·C'** (using absorption: B'+A'·C' since A'·B·C' is covered by A'·C' when B=1)  
Wait: A'·C' includes m1(A=0,B=0,C=0,D=1) which is already in B'. Check: m4(A=0,B=1,C=0,D=0) and m5 are covered by A'·C'.  
**Minimal SOP: F = B' + A'·C'**

---

**Problem 22**  
Minimize **F(A,B,C,D) = Σm(1,3,5,7,9,11,13,15)** — what is the minimal form?

**Answer 22**  
K-map: every cell with D=1 is 1, every cell with D=0 is 0.
```
         CD
   AB   00  01  11  10
   00 |  0 | 1 | 1 | 0 |
   01 |  0 | 1 | 1 | 0 |
   11 |  0 | 1 | 1 | 0 |
   10 |  0 | 1 | 1 | 0 |
```
One group of 8: entire D=1 column → **F = D**  
This is the **identity function** on D. All other variables are irrelevant.

---

**Problem 23**  
Design a **4-to-1 multiplexer** using only 2-to-1 multiplexers. How many 2-to-1 MUX units do you need, and what are the select line connections?

**Answer 23**  
Need **3** two-to-one MUXes arranged in a tree:
```
MUX1: inputs={I0, I1}, select=S0, output=M1
MUX2: inputs={I2, I3}, select=S0, output=M2
MUX3: inputs={M1, M2}, select=S1, output=F
```
- When S1=0, S0=0: MUX3 selects M1; MUX1 selects I0 → F=I0
- When S1=0, S0=1: MUX3 selects M1; MUX1 selects I1 → F=I1
- When S1=1, S0=0: MUX3 selects M2; MUX2 selects I2 → F=I2
- When S1=1, S0=1: MUX3 selects M2; MUX2 selects I3 → F=I3

---

**Problem 24**  
Implement the Boolean function `F(A,B,C) = Σm(1,3,5,6)` using a single 8-to-1 multiplexer (3 select lines: S2=A, S1=B, S0=C).

**Answer 24**  
Connect data inputs of the MUX according to the truth table output value:  
I0(ABC=000)=0, I1(ABC=001)=1, I2(ABC=010)=0, I3(ABC=011)=1  
I4(ABC=100)=0, I5(ABC=101)=1, I6(ABC=110)=1, I7(ABC=111)=0  
Connect: I0=0, I1=1, I2=0, I3=1, I4=0, I5=1, I6=1, I7=0  
F = Σm(1,3,5,6) ✓

---

**Problem 25**  
Implement `F(A,B,C) = Σm(1,3,5,6)` using a 4-to-1 multiplexer (select lines S1=A, S0=B) with C as a possible data input.

**Answer 25**  
Group by (A,B):
```
AB=00 (I0): C=0→F=0, C=1→F=1 → I0 = C
AB=01 (I1): C=0→F=0, C=1→F=1 → I1 = C
AB=10 (I2): C=0→F=0, C=1→F=1 → I2 = C
AB=11 (I3): C=0→F=1, C=1→F=0 → I3 = C'
```
Connect: I0=C, I1=C, I2=C, I3=C', S1=A, S0=B

---

**Problem 26**  
Perform the following 8-bit two's complement operations and detect overflow:  
(a) `+75 + +84`  
(b) `−75 + −84`  
(c) `−100 + +37`

**Answer 26**  
+75 = 0100 1011, +84 = 0101 0100, −75 = 1011 0101, −84 = 1010 1100, −100 = 1001 1100, +37 = 0010 0101  

(a) 0100 1011 + 0101 0100 = **1001 1111** = −97 in signed → **OVERFLOW** (pos+pos=neg; carry-in to MSB=0, carry-out=0, but MSB flipped: use XOR(cin,cout) of MSB position)  
Actually: cin to bit7=0, cout from bit7=0, but result MSB=1 → OVERFLOW ✓ (+75+84=159 > 127)  

(b) 1011 0101 + 1010 1100 = 1 0110 0001; drop carry → 0110 0001 = +97 → **OVERFLOW** (neg+neg=pos)  

(c) 1001 1100 + 0010 0101 = **1100 0001** = −63 in signed. No overflow (−100+37=−63, within range). ✓

---

**Problem 27**  
Design a **1-bit comparator** circuit. Given two 1-bit inputs A and B, produce three outputs: A>B, A=B, A<B. Write the Boolean expressions and truth table.

**Answer 27**  
Truth table:
```
A  B | A>B | A=B | A<B
0  0 |  0  |  1  |  0
0  1 |  0  |  0  |  1
1  0 |  1  |  0  |  0
1  1 |  0  |  1  |  0
```
Expressions:  
**A>B  = A·B'**  
**A=B  = A'·B' + A·B = XNOR(A,B)**  
**A<B  = A'·B**  
Gates needed: 1 AND (A>B), 1 XNOR (A=B), 1 AND (A<B) + 2 NOT gates = **5 gates total**

---

**Problem 28**  
Minimize using K-map with don't-care conditions:  
**F(A,B,C,D) = Σm(2,3,7,9,11,13) + Σd(1,10,15)**  
(Σd = don't-care minterms)

**Answer 28**  
K-map (X = don't care):
```
        CD
  AB   00  01  11  10
  00 |  0 | X | 1 | 1 |
  01 |  0 | 0 | 1 | 0 |
  11 |  0 | 1 | X | 0 |
  10 |  0 | 1 | 1 | X |
```
Group 1: {3,7,15(X),11} → B·D (size-4: AB=00→11,CD=11)  
Group 2: {2,3,10(X),11} → B'·C (wait: m2=0010,m3=0011,m10=1010,m11=1011 → C=1,D=0 or D=1 for AB=00 and AB=10 → **C·B'** ? Let's check: m2:A=0,B=0,C=1,D=0; m10:A=1,B=0,C=1,D=0 → B'·C·D'? No... m3 also in this group → need {2,3}: A'·B'·C. And {10,11}: A·B'·C. Together: **B'·C** (4 cells with X=1 on m10)  
Group 3: {9,11,13,15(X)} → A·D (m9=1001,m11=1011,m13=1101,m15=1111 → A=1,D=1 → **A·D**)  
**F = B·D + B'·C + A·D** (can also write: **F = B'·C + D·(A+B)**)

---

**Problem 29**  
What is the **fan-out** of a gate, and why does it matter? A CMOS NAND gate can drive a maximum load of 10 standard loads. If each input of a gate represents 1 standard load, what is the maximum fan-out?

**Answer 29**  
**Fan-out** is the maximum number of gate inputs that a single gate output can drive while maintaining valid logic levels and switching speed.  
If the NAND output can source/sink current for 10 standard loads, and each input is 1 load: **fan-out = 10**.  
Exceeding fan-out causes:
- Output voltage may not reach full logic levels (logic failure)
- Increased propagation delay due to larger RC load
- In CMOS: increased power consumption from charging larger capacitances

---

**Problem 30**  
Convert the SOP expression `F = A'·B·C + A·B'·C + A·B·C'` to:  
(a) POS form  
(b) NAND-NAND form

**Answer 30**  
F = Σm(3,5,6) for A,B,C  
F' = Σm(0,1,2,4,7) = A'·B'·C' + A'·B'·C + A'·B·C' + A·B'·C' + A·B·C  

(a) **POS** = (F')' — take F' SOP and apply De Morgan:  
F' = A'·B' + A·B·C (simplified K-map of F')  
Wait — let me K-map F' (0s of F):
```
     BC
  A  00  01  11  10
  0 | 1 | 1 | 0 | 1 |
  1 | 1 | 0 | 0 | 1 |
```
F' groups: {0,1}=A'·B', {0,4}=B'·C', {4,6}? no — m6 is 1. {0,2,4,6}? m6 not in F'.  
{0,1}=A'·B', {4}=A·B'·C', but {0,4}=B'·C', {1}=A'·B'·C  
Minimal F' = B'·C' + B'·A' + A·B' = B'(A'+A+C') = B'... that's wrong.  
Re-examine: m0(000)=0,m1(001)=0,m2(010)=0,m4(100)=0,m7(111)=0 in F.  
F'=Σm(0,1,2,4,7). K-map of F':
```
     BC
  A  00  01  11  10
  0 | 1 | 1 | 0 | 1 |  (m0,m1,m3=0→not in,m2)
  1 | 1 | 0 | 1 | 0 |  (m4,m5=0,m7,m6=0)
```
Groups: {0,1}=A'·B', {0,2}=A'·C', {0,4}=B'·C', {7}=A·B·C alone.  
F' = A'·B' + A'·C' + A·B·C (careful grouping — check if {7} is essential: yes, m7 not covered by others)  
(b) **POS: F = (A+B)(A+C)(A'+B'+C')** (factors from maxterms for m0,m4/m2/m1: complicated. Better to write F'complement and De Morgan each term.)  
**NAND-NAND**: Apply double complementation: F = (F')' = ((A'B')·(A'C')·(ABC))' — apply NAND to each AND term, then NAND the results.  
NAND-NAND form: **F = NAND(NAND(A',B), NAND(A,B'), NAND(A,B,C'))**  
(inverters needed for A' and B')

---

**Problem 31**  
A **priority encoder** has 4 inputs (I3, I2, I1, I0) and produces a 2-bit output (Y1,Y0) indicating the highest-priority active input. I3 has highest priority. Design the truth table and Boolean expressions.

**Answer 31**  
Priority: I3 > I2 > I1 > I0. A "valid" output V=1 when any input is active.
```
I3 I2 I1 I0 | Y1 Y0 | V
 0  0  0  0 |  0  0 | 0   (no input)
 0  0  0  1 |  0  0 | 1   (I0 active)
 0  0  1  X |  0  1 | 1   (I1 highest)
 0  1  X  X |  1  0 | 1   (I2 highest)
 1  X  X  X |  1  1 | 1   (I3 highest)
```
Expressions:  
**Y1 = I3 + I2**  
**Y0 = I3 + I2'·I1**  
**V  = I3 + I2 + I1 + I0**

---

**Problem 32**  
Design a **3-to-8 decoder** using AND gates and NOT gates. Write the output equations for all 8 outputs.

**Answer 32**  
Inputs: A2 (MSB), A1, A0 (LSB). Outputs: Y0–Y7.  
```
Y0 = A2'·A1'·A0'   (000)
Y1 = A2'·A1'·A0    (001)
Y2 = A2'·A1·A0'    (010)
Y3 = A2'·A1·A0     (011)
Y4 = A2·A1'·A0'    (100)
Y5 = A2·A1'·A0     (101)
Y6 = A2·A1·A0'     (110)
Y7 = A2·A1·A0      (111)
```
Hardware: 3 NOT gates (for A2', A1', A0') + 8 three-input AND gates = **11 gates**.  
Exactly one output is high for each input combination.

---

**Problem 33**  
What is **glitch (hazard)** in combinational circuits? Classify the two types and give a circuit example of a static-1 hazard.

**Answer 33**  
A **glitch** (or **hazard**) is a momentary spurious output transition during switching, caused by different propagation delays along different logic paths.

**Types:**  
- **Static-1 hazard**: Output should remain at 1 but momentarily glitches to 0.
- **Static-0 hazard**: Output should remain at 0 but momentarily glitches to 1.
- **Dynamic hazard**: Output should transition once but transitions multiple times.

**Static-1 hazard example:**  
F = A·B' + A'·B (XOR gate). Consider A=1, B transitioning from 0→1.  
- At B=0: A·B'=1, so F=1.
- At B=1: A'·B=0 (since A=1), so F=0.  
During transition: both terms briefly 0 → glitch.  
**Fix:** Add a consensus term. F = A·B' + A'·B + (no static-1 hazard fix needed here — this actually transitions, which is correct behavior for XOR).  

Better example: F = A·B + A·C with B→C transition while A=1, B=C=1:  
If B goes 1→0 before C goes 0→1: briefly A·B=0 and A·C=0 → F glitches to 0.  
Fix: add consensus term **A·B·C** (if B=1 and C=1, output stays at 1 even during transition).

---

**Problem 34**  
Perform BCD addition: `47 + 35`. Show the binary addition and BCD correction step.

**Answer 34**  
BCD: 47 = 0100 0111, 35 = 0011 0101  
Step 1: Add each digit pair:  
Units: 0111 + 0101 = 1100 (=12, invalid BCD > 9)  
Tens: 0100 + 0011 = 0111 (=7, valid BCD)  
Step 2: Correct invalid digit: 1100 + 0110 = 1 0010 (carry=1, digit=2)  
Step 3: Propagate carry to tens: 0111 + 0001 = 1000 (=8)  
Result: **8 2** → 82  
Verify: 47 + 35 = 82 ✓  
BCD result: **1000 0010**

---

**Problem 35**  
Explain why **CMOS** uses complementary pull-up (PMOS) and pull-down (NMOS) networks, and why static CMOS has near-zero static power consumption.

**Answer 35**  
**Complementary structure:** A CMOS gate has two transistor networks:
- **Pull-up network (PUN):** PMOS transistors — conducts when input is LOW, connects output to VDD
- **Pull-down network (PDN):** NMOS transistors — conducts when input is HIGH, connects output to GND

The networks are dual of each other (De Morgan duality): when PUN is ON, PDN is OFF, and vice versa.

**Zero static power:** In steady state, there is never a direct path from VDD to GND simultaneously (unlike NMOS-only rationed logic). The only current flow is to/from the output capacitance during switching. Therefore:  
**P_static ≈ 0** (only leakage current, which is very small in long-channel devices)  
**P_dynamic = α × C × V² × f** (proportional to switching activity, load capacitance, supply voltage squared, and frequency)

---

**Problem 36**  
K-map minimization with 5 variables is possible but complex. Explain how you would approach a 5-variable K-map and give the structure of the map.

**Answer 36**  
A 5-variable K-map has 2^5 = 32 cells. It is drawn as two adjacent 4-variable K-maps (one for A=0, one for A=1), arranged so that cells that differ only in A are adjacent between maps.

```
Structure (for variables A, B, C, D, E):
         Map 1: A=0              Map 2: A=1
         DE                     DE
    BC  00 01 11 10         BC  00 01 11 10
    00 | . | . | . | . |    00 | . | . | . | . |
    01 | . | . | . | . |    01 | . | . | . | . |
    11 | . | . | . | . |    11 | . | . | . | . |
    10 | . | . | . | . |    10 | . | . | . | . |
```
Groups can span cells in the SAME position across both maps (adjacent in A dimension).  
Group sizes are still powers of 2: 1, 2, 4, 8, 16, 32 cells.  
A group of 16 cells spanning both maps (all positions) eliminates A and 3 other variables.

---

**Problem 37**  
A **ripple counter** uses 4 flip-flops to count from 0 to 15. What is the maximum clock frequency limitation caused by propagation delay? (Assume each FF has tpd=5ns)

**Answer 37**  
In a ripple counter, the clock of flip-flop N+1 comes from the output Q of flip-flop N. In the worst case (all FFs toggle, e.g., count 0111→1000), all 4 FFs must toggle in series:  
**Total delay = n × tpd = 4 × 5ns = 20ns**  
Maximum frequency = 1/20ns = **50 MHz**

For a **synchronous** (parallel) counter where all FFs share the same clock, total delay is just 1 FF delay + combinational logic ≈ 5–7ns, enabling frequencies > 100 MHz.

---

**Problem 38**  
Implement a **D flip-flop** using an SR latch and additional gates. Explain why the D-FF solves the forbidden state problem of the SR latch.

**Answer 38**  
D-FF construction:
```
D  ----+---[ AND ]--- S ---[SR Latch]--- Q
       |
       +--[NOT]--+---[ AND ]--- R ---         --- Q'
```
More precisely:
```
S = D · CLK
R = D'· CLK  (i.e., NOT(D) AND CLK)
```
When CLK=1: if D=1 → S=1,R=0 → Set. If D=0 → S=0,R=1 → Reset.  
**S=R=1 impossible** because S=D·CLK and R=D'·CLK — S and R require D and D' simultaneously, which can never both be 1.  
When CLK=0: S=R=0 → Hold state. The latch retains the last value of D sampled at CLK's rising edge.

---

**Problem 39**  
What is the difference between **Mealy** and **Moore** sequential machines? Given a sequence detector for "101", design a Moore FSM state diagram.

**Answer 39**  
**Moore machine:** Output depends ONLY on current state. Output is associated with states.  
**Mealy machine:** Output depends on current state AND current input. Output is associated with transitions.

**Moore FSM for "101" detection (overlapping):**  
States: S0(reset), S1(got 1), S2(got 10), S3(got 101, output=1)

```
Transitions:
S0 --[input=1]--> S1
S0 --[input=0]--> S0

S1 --[input=0]--> S2
S1 --[input=1]--> S1  (stay, already have '1')

S2 --[input=1]--> S3  (detected "101")
S2 --[input=0]--> S0  (reset: "100" no useful prefix)

S3 --[input=1]--> S1  (overlap: last '1' of "101" starts new seq)
S3 --[input=0]--> S2  (overlap: "1010" → "10" prefix)

Outputs: S3=1, all others=0
```

---

**Problem 40**  
Prove that the NOR gate is functionally complete by implementing AND, OR, and NOT using only NOR gates.

**Answer 40**  
**NOT(A):** `NOR(A, A)` = `(A+A)'` = `A'` ✓

**OR(A,B):** `NOR(NOR(A,B), NOR(A,B))` = `NOT(NOR(A,B))` = `(A+B)''` = `A+B` ✓  
(Apply NOT to NOR output)

**AND(A,B):** By De Morgan: `A·B = (A'+B')'`  
= `NOR(NOR(A,A), NOR(B,B))`  
= `NOR(A', B')` = `(A'+B')' = A·B` ✓  
(3 NOR gates: one for A', one for B', one final NOR)

Since NOT, AND, and OR can all be built from NOR gates, NOR is functionally complete. ∎

---

# SECTION 3: HARD (Problems 41–50)

## Complex K-Map Minimization, ALU Design, Timing Analysis

---

**Problem 41**  
Minimize the following 4-variable function using both K-map and Quine-McCluskey (list all prime implicants):  
**F(A,B,C,D) = Σm(0,2,4,6,8,10,12,14)**

**Answer 41**  
All even minterms (D=0): 0,2,4,6,8,10,12,14.  
K-map:
```
        CD
  AB   00  01  11  10
  00 |  1 | 0 | 0 | 1 |
  01 |  1 | 0 | 0 | 1 |
  11 |  1 | 0 | 0 | 1 |
  10 |  1 | 0 | 0 | 1 |
```
The entire D=0 column: **F = D'**  
This is a single essential prime implicant covering all 8 minterms.

**Quine-McCluskey:**  
Group by 0-count: m0(0000). 1-count: m2(0010),m4(0100),m8(1000). 2-count: m6(0110),m10(1010),m12(1100). 3-count: m14(1110).  
Combine pairs where exactly 1 bit differs and the differing bit is D (bit 0 is always 0 for all — so all pairs combine on any bit):  
{0,2}=00-0,{0,4}=0-00,{0,8}=-000,{2,6}=0-10,{2,10}=-010,{4,6}=01-0,{4,12}=-100,{8,10}=10-0,{8,12}=1-00,{6,14}=0-10... eventually all reduce to **---0 = D'**.

---

**Problem 42**  
A 4-bit ALU must implement the following operations based on a 3-bit function select F[2:0]:  
```
000: S = A + B
001: S = A - B  
010: S = A AND B
011: S = A OR B
100: S = A XOR B
101: S = NOT A
110: S = A + 1  (increment)
111: S = A - 1  (decrement)
```
Design the high-level architecture. Which operations share hardware? What control signals does the adder require?

**Answer 42**  
**Shared hardware analysis:**  
- All arithmetic (000,001,110,111) use the **4-bit adder**.  
- Bitwise operations (010,011,100,101) use the **bitwise ALU unit**.

**Adder inputs for each mode:**
```
Op  | A-input | B-input | Cin | Notes
000 |    A    |    B    |  0  | A + B
001 |    A    |   ~B    |  1  | A + (~B+1) = A - B (two's complement)
110 |    A    |  0000   |  1  | A + 0 + 1 = A + 1
111 |    A    |  1111   |  0  | A + (-1) in two's complement = A - 1
```

**Architecture:**
```
F[2]=0 → Arithmetic path:
  B_mux: F[2:0]=001 or 111 → invert B
  Cin_mux: F[2:0]=001 or 110 → Cin=1
  B_zero: F[2:0]=110 or 111 → B_input=0 before invert

F[2]=1 → Logic path:
  Bitwise unit computes AND/OR/XOR/NOT based on F[1:0]

Result mux: F[2] selects between adder output and logic output.
```
**Key control signals:**
- `invert_B` (active for SUB and DEC)  
- `Cin` (active for SUB and INC)  
- `zero_B` (force B=0 for INC/DEC)  
- `logic_sel[1:0]` (selects AND/OR/XOR/NOT in logic unit)  
- `alu_src` (selects arithmetic vs logic result)

---

**Problem 43**  
**Timing Analysis:** A combinational circuit has the following gate delays:
- NOT: 0.5ns
- AND2: 1.0ns  
- OR2:  1.0ns
- XOR2: 1.5ns

The circuit implements a full adder:
```
S    = A XOR B XOR Cin
Cout = (A AND B) OR (Cin AND (A XOR B))
```
Calculate the **critical path delay** from inputs to each output.

**Answer 43**  
**Path analysis for S (A→S):**
```
A → XOR1(A,B) → 1.5ns → XOR2(result,Cin) → 1.5ns → S
Total: 3.0ns
```

**Path analysis for S (Cin→S):**
```
Cin → XOR2(XOR1_out, Cin) → 1.5ns (after XOR1 settles) 
Critical: XOR1 (1.5ns) + XOR2 (1.5ns) = 3.0ns
```

**Path analysis for Cout (A→Cout):**
```
Path 1: A → AND1(A,B) → 1.0ns → OR(AND1,AND2) → 1.0ns = 2.0ns
Path 2: A → XOR1(A,B) → 1.5ns → AND2(XOR1,Cin) → 1.0ns → OR → 1.0ns = 3.5ns
```

**Critical paths:**
- S output: **3.0ns** (through two XOR gates)
- Cout output: **3.5ns** (through XOR + AND + OR)
- **Overall critical path: 3.5ns** (limited by Cout)
- **Maximum frequency: 1/3.5ns ≈ 285 MHz**

For a 4-bit ripple carry adder:  
Each FA Cout delay = 3.5ns; the chain: FA0.Cout→FA1→FA2→FA3.Cout  
But only Cout-to-Cout path matters: 1.0 (AND) + 1.0 (OR) = 2.0ns per stage (using Cin directly)  
Total for 4 stages: first stage 3.5ns + 3 × 2.0ns = **9.5ns**

---

**Problem 44**  
Prove that the following expression is a **tautology** (always true) using Boolean algebra:  
**F = A + A'·B + A'·B'·C + A'·B'·C'**

**Answer 44**  
```
F = A + A'·B + A'·B'·C + A'·B'·C'
  = A + A'·(B + B'·C + B'·C')          (factor A')
  = A + A'·(B + B'·(C + C'))            (factor B')
  = A + A'·(B + B'·1)                   (complement: C+C'=1)
  = A + A'·(B + B')                     (identity: B'·1=B')
  = A + A'·1                            (complement: B+B'=1)
  = A + A'                              (identity)
  = 1                                   (complement: A+A'=1)
```
**F = 1** — tautology. ∎

This expression represents a complete case analysis: either A is true, or (A' AND B), or (A' AND B' AND C), or (A' AND B' AND C') — one of these must always be true.

---

**Problem 45**  
Design a **modulo-6 counter** (counts 0→1→2→3→4→5→0) using D flip-flops and NAND gates. How many flip-flops are needed? Write the state transition table and derive the next-state equations.

**Answer 45**  
Need to represent states 0–5: **3 flip-flops** (Q2,Q1,Q0).  
States 6 and 7 are unused.

State transition table:
```
Current      Next
Q2 Q1 Q0 | D2 D1 D0
 0  0  0 |  0  0  1  (0→1)
 0  0  1 |  0  1  0  (1→2)
 0  1  0 |  0  1  1  (2→3)
 0  1  1 |  1  0  0  (3→4)
 1  0  0 |  1  0  1  (4→5)
 1  0  1 |  0  0  0  (5→0)
 1  1  0 |  X  X  X  (unused)
 1  1  1 |  X  X  X  (unused)
```

K-map for D2:
```
       Q1Q0
  Q2   00  01  11  10
   0 |  0 | 0 | 1 | 0 |
   1 |  1 | 0 | X | X |
```
D2 = Q2·Q0' + Q1·Q0 (groups: {3}=Q2'Q1Q0, {4}=Q2Q1'Q0' → D2 = Q2·Q1'·Q0' + Q2'·Q1·Q0)

K-map for D1:
```
       Q1Q0
  Q2   00  01  11  10
   0 |  0 | 1 | 0 | 1 |
   1 |  0 | 0 | X | X |
```
D1 = Q2'·Q0 (covers {1,3} for Q2=0, and note m2: Q2'Q1Q0'=D1=1 also)  
{1,2}? No — m1=001→D1=1, m2=010→D1=1. D1 = Q2'·Q0 + Q2'·Q1·Q0' = Q2'·(Q0+Q1) = Q2'·(Q0⊕Q1+Q0·Q1)... simplify: Q2'·Q0 + Q2'·Q1·Q0' = **Q2'·(Q0 + Q1·Q0') = Q2'·(Q0 + Q1)** by absorption.

K-map for D0:
```
       Q1Q0
  Q2   00  01  11  10
   0 |  1 | 0 | 0 | 1 |
   1 |  1 | 0 | X | X |
```
D0: m0,m2,m4 → {0,4}=Q1'Q0', {2}=Q2'Q1Q0'  
D0 = Q1'·Q0' + Q2'·Q1·Q0' = **Q0'·(Q1' + Q2'·Q1) = Q0'·(Q1'+Q2')** by De Morgan of (Q1·Q2)  

**Final equations:**
- D2 = Q2·Q1'·Q0' + Q2'·Q1·Q0
- D1 = Q2'·(Q0 + Q1)  
- D0 = Q0'·(Q2' + Q1')  
Add reset: if state reaches 6 (110) or 7 (111), the don't-cares must be verified to return to a valid state.

---

**Problem 46**  
A **carry-lookahead adder (CLA)** computes all carries simultaneously. Define propagate (P) and generate (G) signals and derive the carry equations for C1 through C4 in a 4-bit CLA.

**Answer 46**  
For bit i:  
**Generate:** Gi = Ai · Bi (bit i generates a carry regardless of Cin)  
**Propagate:** Pi = Ai ⊕ Bi (bit i propagates an incoming carry)

Carry equations (C0 = carry-in to bit 0):
```
C1 = G0 + P0·C0
C2 = G1 + P1·C1
   = G1 + P1·G0 + P1·P0·C0
C3 = G2 + P2·C2
   = G2 + P2·G1 + P2·P1·G0 + P2·P1·P0·C0
C4 = G3 + P3·C3
   = G3 + P3·G2 + P3·P2·G1 + P3·P2·P1·G0 + P3·P2·P1·P0·C0
```
All carries are computed from **original inputs only** — no dependency chain.  
**Delay:** Each carry needs 1 AND level (for Gi,Pi) + 1 OR level = 2 gate delays (plus the final sum XOR).  
Compare to ripple carry: 2N gate delays for N bits. CLA: O(1) carry delay regardless of N (with sufficient fanin gates).

---

**Problem 47**  
**Hazard analysis:** The following circuit has a potential hazard. Identify its type and fix it.
```
F = A'·C + A·B
When A transitions 1→0 with B=1, C=1:
At A=1: F = 0 + 1·1 = 1
At A=0: F = 1·1 + 0 = 1
During transition: both terms may momentarily be 0
```

**Answer 47**  
**Type: Static-1 hazard** — F should remain at 1 but may glitch to 0 during A's transition.

**Cause:** The two product terms A'·C and A·B do not share any variable to "bridge" the transition. As A changes, there is a window where A≈0.5V and neither term is fully evaluating to 1.

**Fix using consensus theorem:**  
Add the **consensus term** of A'·C and A·B:  
Consensus = C · B (the product of the uncomplemented literals from each term)  
**F = A'·C + A·B + B·C**

Verify: With B=1, C=1, A transitioning:  
- B·C = 1·1 = 1 always (independent of A)  
- F = A'·1 + A·1 + 1 = 1 always ✓  

The consensus term holds the output HIGH regardless of A's transition. This is the standard fix for static-1 hazards: identify the pair of adjacent minterms that cause the hazard and add the prime implicant that covers both.

---

**Problem 48**  
A ROM-based **Boolean function implementation**: You have a 32×8 ROM (5 address lines, 8 data lines). How many distinct 5-variable Boolean functions can you implement simultaneously? What is the formula for the maximum number of functions a ROM can implement?

**Answer 48**  
A 32×8 ROM has:  
- 5 address lines → 2^5 = 32 addressable locations  
- 8 data bits per location → implements 8 functions simultaneously  

Each address corresponds to one row of all 5-variable truth tables. The 8 data bits at each address define 8 output functions.

**Maximum functions simultaneously:** **8** (one per output bit)

**Maximum distinct functions each output can take:** 2^32 (any pattern of 0s and 1s across 32 rows)

**General formula:** An M×N ROM can implement **N distinct functions** of log2(M) variables simultaneously. The total number of possible implementations is 2^(M×N).

**Programmable logic advantages:** ROMs implement any function without redesign (just program the bits). Disadvantages: exponential size growth with input variables (2^n rows for n inputs).

---

**Problem 49**  
**Threshold logic:** A threshold gate outputs 1 if the weighted sum of inputs exceeds a threshold T. Given weights W1=2, W2=1, W3=1, T=2, implement this as a threshold element and determine which standard gate it best approximates.

**Answer 49**  
**Threshold function:** F = 1 if (2·I1 + 1·I2 + 1·I3) ≥ 2

Truth table:
```
I1 I2 I3 | Sum | F
 0  0  0 |  0  | 0
 0  0  1 |  1  | 0
 0  1  0 |  1  | 0
 0  1  1 |  2  | 1   ← Sum=T=2
 1  0  0 |  2  | 1   ← I1 alone meets threshold
 1  0  1 |  3  | 1
 1  1  0 |  3  | 1
 1  1  1 |  4  | 1
```
Minterms: {3,4,5,6,7} = I1 + I2·I3  

This implements: **F = I1 + I2·I3** (OR of I1 with AND of I2,I3).  
Equivalently: **majority-like** — F=1 if I1 is active OR both I2 and I3 are active. This is the majority function when W1 has double weight, making I1 equivalent to two votes.

---

**Problem 50**  
**System design challenge:** Design a **2-bit magnitude comparator** that compares two 2-bit numbers A=A1A0 and B=B1B0 and produces outputs: A>B, A=B, A<B.  
Derive minimal SOP expressions, compute gate count, and calculate the critical path delay (using NOT=0.5ns, AND2=1ns, OR2=1ns).

**Answer 50**  
**Truth table (partial — 16 rows):**  
A=A1A0, B=B1B0; let inputs be A1,A0,B1,B0  

**Expressions:**  
A > B: F_GT = A1·B1' + A0·B1'·B0' + A1·A0·B0'  
(A1>B1) OR (A1=B1 AND A0>B0)

Let E1 = A1⊕B1 (bits differ at position 1), E0 = A0⊕B0 (bits differ at position 0):

**A=B:** F_EQ = (A1·B1 + A1'·B1') · (A0·B0 + A0'·B0')  
= XNOR(A1,B1) · XNOR(A0,B0)  
Simplified: F_EQ = (A1⊕B1)'·(A0⊕B0)'  

**A>B:** F_GT = A1·B1' + (A1⊕B1)'·A0·B0'  
= A1·B1' + A1·A0·B0' + A1'·B1'? No:  
= A1·B1' + (XNOR(A1,B1))·A0·B0'  

**A<B:** F_LT = A1'·B1 + (A1⊕B1)'·A0'·B0  

**Gate count:**
- 4 XOR gates (or XNOR): 4 × ~3gates = 12 primitive gates  
- OR gates for combining: 4  
- AND gates: 6  
- NOT gates: 4  
**Approximate: 26 gates**

**Critical path:**
- NOT(A1): 0.5ns
- A1·B1': AND2 = 1ns (after NOT: 0.5+1=1.5ns)
- XNOR(A1,B1): ~XOR+NOT = 1.5+0.5 = 2ns
- AND(XNOR, A0·B0'): A0·B0'=1.5ns, then AND with XNOR: 2+1=3ns  
- OR(A1·B1', ...): 3+1 = **4ns critical path**

---

## Summary: Key Formulas Reference

| Concept | Formula |
|---------|---------|
| Binary to decimal | Σ(bit_i × 2^i) |
| Two's complement negation | Flip all bits + 1 |
| Overflow detection | Carry-in to MSB ≠ Carry-out of MSB |
| IEEE 754 exponent | Stored exponent = actual exponent + 127 |
| K-map group size | Must be 1, 2, 4, 8, ... (power of 2) |
| Each K-map group of 2^k cells | Eliminates k variables |
| AMAT | Hit_time + Miss_rate × Miss_penalty |
| CMOS dynamic power | P = α·C·V²·f |
| Max fan-out | Limited by drive current and capacitive load |
| Ripple adder delay | N × (2 gate delays per full adder stage) |
| CLA carry delay | O(1) — all carries in parallel |
