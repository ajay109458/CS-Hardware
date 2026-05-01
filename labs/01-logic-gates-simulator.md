# Lab 01: Logic Gates and Digital Circuits Simulator

**Estimated Time:** 3–4 hours  
**Difficulty:** Beginner to Intermediate  
**Prerequisites:** Basic Python, Boolean algebra fundamentals

---

## Learning Objectives

By the end of this lab, you will be able to:

1. Implement fundamental logic gates as software models and understand their truth tables
2. Compose gates into combinational circuits (half adder, full adder, ripple-carry adder)
3. Generate truth tables programmatically for any combinational function
4. Understand how binary addition is built from primitive AND/OR/XOR gates
5. Reason about propagation delay and fan-in/fan-out constraints
6. Extend the simulator to build a basic 4-bit ALU and a sequential SR latch

---

## Background Theory

### What Is a Logic Gate?

A logic gate is a physical device (transistor network) or abstract model that implements a Boolean function. Every gate accepts one or more binary inputs (0 or 1) and produces a single binary output. Modern CPUs contain billions of transistors organized into gate structures; understanding gates is the foundation of digital design.

### The Seven Fundamental Gates

| Gate | Symbol | Expression | Behavior |
|------|--------|------------|----------|
| AND  | A ∧ B  | A · B      | Output 1 only when ALL inputs are 1 |
| OR   | A ∨ B  | A + B      | Output 1 when ANY input is 1 |
| NOT  | ¬A     | A'         | Inverts the input |
| XOR  | A ⊕ B  | A ⊕ B      | Output 1 when inputs DIFFER |
| NAND | ¬(A·B) | (A·B)'     | AND followed by NOT |
| NOR  | ¬(A+B) | (A+B)'     | OR followed by NOT |
| XNOR | ¬(A⊕B) | (A⊕B)'     | Output 1 when inputs are EQUAL |

NAND and NOR are called **functionally complete** — any Boolean function can be expressed using only NAND gates (or only NOR gates). This is why real hardware often implements logic primarily in NAND cells.

### Boolean Algebra Laws (Quick Reference)

```
Identity:      A · 1 = A          A + 0 = A
Null:          A · 0 = 0          A + 1 = 1
Idempotent:    A · A = A          A + A = A
Complement:    A · A' = 0         A + A' = 1
Double neg:    (A')' = A
Commutative:   A · B = B · A      A + B = B + A
Associative:   (A·B)·C = A·(B·C)
Distributive:  A·(B+C) = A·B + A·C
De Morgan:     (A·B)' = A'+B'     (A+B)' = A'·B'
```

### Combinational vs Sequential Circuits

- **Combinational:** Output depends ONLY on current inputs. No memory. Examples: adders, multiplexers, decoders.
- **Sequential:** Output depends on current inputs AND past state. Contains feedback/latches/flip-flops. Examples: registers, counters, RAM cells.

### Binary Addition Fundamentals

A **half adder** adds two 1-bit numbers:
- Sum  = A XOR B
- Carry = A AND B

A **full adder** adds two bits plus an incoming carry:
- Sum   = A XOR B XOR Cin
- Cout  = (A AND B) OR (Cin AND (A XOR B))

A **4-bit ripple carry adder** chains four full adders, passing the carry-out of each stage as the carry-in of the next. The carry "ripples" through — hence the name and the propagation delay proportional to N.

### Propagation Delay

In real hardware, gates are not instantaneous. Each gate introduces a small delay (measured in nanoseconds or gate delays). In a ripple carry adder with N bits, the worst-case path traverses all N full adders in series, giving O(N) delay. A carry-lookahead adder reduces this to O(log N) using additional hardware.

---

## Part 1: Gate Classes Implementation

### Step 1 — Project Setup

Create a file named `logic_simulator.py`. We will build the simulator incrementally.

```python
# logic_simulator.py
# Logic Gates and Digital Circuits Simulator
# Demonstrates how combinational circuits are built from primitive gates.

from itertools import product
from typing import Callable, List, Tuple, Dict
```

### Step 2 — Base Gate Class

```python
class Gate:
    """Abstract base for all logic gates."""

    def __init__(self, name: str):
        self.name = name

    def evaluate(self, *inputs: int) -> int:
        raise NotImplementedError

    def __call__(self, *inputs: int) -> int:
        # Validate inputs are binary
        for i, v in enumerate(inputs):
            if v not in (0, 1):
                raise ValueError(f"{self.name}: input[{i}] must be 0 or 1, got {v}")
        return self.evaluate(*inputs)

    def __repr__(self):
        return f"<Gate: {self.name}>"
```

### Step 3 — Fundamental Gate Implementations

```python
class AND(Gate):
    def __init__(self):
        super().__init__("AND")

    def evaluate(self, a: int, b: int) -> int:
        return 1 if (a == 1 and b == 1) else 0


class OR(Gate):
    def __init__(self):
        super().__init__("OR")

    def evaluate(self, a: int, b: int) -> int:
        return 1 if (a == 1 or b == 1) else 0


class NOT(Gate):
    def __init__(self):
        super().__init__("NOT")

    def evaluate(self, a: int) -> int:
        return 1 if a == 0 else 0


class XOR(Gate):
    def __init__(self):
        super().__init__("XOR")

    def evaluate(self, a: int, b: int) -> int:
        return 1 if a != b else 0


class NAND(Gate):
    def __init__(self):
        super().__init__("NAND")
        self._and = AND()
        self._not = NOT()

    def evaluate(self, a: int, b: int) -> int:
        return self._not(self._and(a, b))


class NOR(Gate):
    def __init__(self):
        super().__init__("NOR")
        self._or = OR()
        self._not = NOT()

    def evaluate(self, a: int, b: int) -> int:
        return self._not(self._or(a, b))


class XNOR(Gate):
    def __init__(self):
        super().__init__("XNOR")
        self._xor = XOR()
        self._not = NOT()

    def evaluate(self, a: int, b: int) -> int:
        return self._not(self._xor(a, b))
```

### Step 4 — Truth Table Generator

```python
def generate_truth_table(func: Callable, input_names: List[str],
                          output_name: str = "OUT") -> None:
    """
    Print the truth table for any combinational function.

    Args:
        func: callable accepting len(input_names) integer arguments
        input_names: list of column header strings
        output_name: header for the output column
    """
    n = len(input_names)
    header = " | ".join(f"{name:>4}" for name in input_names)
    header += f" || {output_name:>6}"
    separator = "-" * len(header)

    print(separator)
    print(header)
    print(separator)

    for combo in product([0, 1], repeat=n):
        row = " | ".join(f"{v:>4}" for v in combo)
        result = func(*combo)
        print(f"{row} || {result:>6}")

    print(separator)
    print()
```

### Step 5 — Half Adder

```python
class HalfAdder:
    """
    Adds two 1-bit numbers.
    
    Inputs:  A, B
    Outputs: Sum (S), Carry (C)
    
    Gate implementation:
      S = A XOR B
      C = A AND B
    """

    def __init__(self):
        self._xor = XOR()
        self._and = AND()

    def evaluate(self, a: int, b: int) -> Tuple[int, int]:
        """Returns (sum, carry)."""
        s = self._xor(a, b)
        c = self._and(a, b)
        return s, c

    def __call__(self, a: int, b: int) -> Tuple[int, int]:
        return self.evaluate(a, b)
```

### Step 6 — Full Adder

```python
class FullAdder:
    """
    Adds two bits plus a carry-in.
    
    Inputs:  A, B, Cin
    Outputs: Sum (S), Carry-out (Cout)
    
    Gate-level implementation uses two half adders and one OR gate:
      HA1: (s1, c1) = HalfAdder(A, B)
      HA2: (S,  c2) = HalfAdder(s1, Cin)
      Cout = c1 OR c2
    """

    def __init__(self):
        self._ha1 = HalfAdder()
        self._ha2 = HalfAdder()
        self._or  = OR()

    def evaluate(self, a: int, b: int, cin: int) -> Tuple[int, int]:
        """Returns (sum, carry_out)."""
        s1, c1 = self._ha1(a, b)
        s,  c2 = self._ha2(s1, cin)
        cout = self._or(c1, c2)
        return s, cout

    def __call__(self, a: int, b: int, cin: int) -> Tuple[int, int]:
        return self.evaluate(a, b, cin)
```

### Step 7 — 4-bit Ripple Carry Adder

```python
class RippleCarryAdder4Bit:
    """
    4-bit ripple carry adder.
    
    Chains four FullAdders. The carry-out of bit N becomes
    the carry-in of bit N+1. Processes LSB first.
    
    Inputs:  A[3:0], B[3:0]  (Python integers 0-15)
    Outputs: Sum[3:0], Cout   (Python integers 0-15, overflow bit)
    """

    def __init__(self):
        self._adders = [FullAdder() for _ in range(4)]

    def evaluate(self, a: int, b: int) -> Tuple[int, int]:
        """
        Returns (sum_4bit, carry_out).
        Raises ValueError if inputs exceed 4 bits.
        """
        if not (0 <= a <= 15 and 0 <= b <= 15):
            raise ValueError("Inputs must be in range 0-15 for a 4-bit adder.")

        carry = 0
        result_bits = []

        for i in range(4):
            bit_a = (a >> i) & 1
            bit_b = (b >> i) & 1
            s, carry = self._adders[i](bit_a, bit_b, carry)
            result_bits.append(s)

        # Reconstruct integer from bits (LSB first)
        total = sum(bit << i for i, bit in enumerate(result_bits))
        return total, carry

    def __call__(self, a: int, b: int) -> Tuple[int, int]:
        return self.evaluate(a, b)

    def add_with_trace(self, a: int, b: int) -> None:
        """Print a detailed trace of each bit position."""
        print(f"\n4-bit Ripple Carry Adder: {a} ({a:04b}) + {b} ({b:04b})")
        print(f"{'Bit':>4} {'A':>4} {'B':>4} {'Cin':>5} {'Sum':>5} {'Cout':>6}")
        print("-" * 35)

        carry = 0
        result_bits = []
        for i in range(4):
            bit_a = (a >> i) & 1
            bit_b = (b >> i) & 1
            s, cout = self._adders[i](bit_a, bit_b, carry)
            print(f"{i:>4} {bit_a:>4} {bit_b:>4} {carry:>5} {s:>5} {cout:>6}")
            result_bits.append(s)
            carry = cout

        total = sum(bit << i for i, bit in enumerate(result_bits))
        print("-" * 35)
        print(f"Result: {total} ({total:04b}), Overflow carry: {carry}")
        print(f"Verify: {a} + {b} = {a + b} (Python), {total + (carry << 4)} (5-bit)\n")
```

---

## Part 2: Test Cases and Expected Output

### Step 8 — Full Test Suite

```python
def run_all_tests():
    print("=" * 60)
    print("LOGIC GATES AND CIRCUITS SIMULATOR TEST SUITE")
    print("=" * 60)

    # --- Individual Gate Tests ---
    print("\n### Individual Gate Truth Tables ###\n")

    gates_2input = [
        (AND(),  ["A", "B"], "AND"),
        (OR(),   ["A", "B"], "OR"),
        (XOR(),  ["A", "B"], "XOR"),
        (NAND(), ["A", "B"], "NAND"),
        (NOR(),  ["A", "B"], "NOR"),
        (XNOR(), ["A", "B"], "XNOR"),
    ]

    for gate, names, label in gates_2input:
        print(f"--- {label} Gate ---")
        generate_truth_table(gate, names, label)

    print("--- NOT Gate ---")
    generate_truth_table(NOT(), ["A"], "NOT")

    # --- Half Adder ---
    print("\n### Half Adder Truth Table ###\n")
    ha = HalfAdder()
    print(f"{'A':>4} | {'B':>4} || {'Sum':>5} | {'Carry':>7}")
    print("-" * 35)
    for a, b in product([0, 1], repeat=2):
        s, c = ha(a, b)
        print(f"{a:>4} | {b:>4} || {s:>5} | {c:>7}")
    print()

    # --- Full Adder ---
    print("### Full Adder Truth Table ###\n")
    fa = FullAdder()
    print(f"{'A':>4} | {'B':>4} | {'Cin':>5} || {'Sum':>5} | {'Cout':>6}")
    print("-" * 42)
    for a, b, cin in product([0, 1], repeat=3):
        s, c = fa(a, b, cin)
        print(f"{a:>4} | {b:>4} | {cin:>5} || {s:>5} | {c:>6}")
    print()

    # --- 4-bit Ripple Carry Adder ---
    print("### 4-bit Ripple Carry Adder Tests ###")
    rca = RippleCarryAdder4Bit()

    test_cases = [
        (0,  0),
        (5,  3),
        (7,  8),
        (15, 1),   # overflow: 15 + 1 = 16
        (15, 15),  # overflow: 15 + 15 = 30
        (9,  6),
    ]

    print(f"\n{'A':>5} {'B':>5} {'Sum':>6} {'Carry':>7} {'Verify':>8}")
    print("-" * 40)
    passed = 0
    for a, b in test_cases:
        s, c = rca(a, b)
        full_result = s + (c << 4)
        expected = a + b
        status = "PASS" if full_result == expected else "FAIL"
        if status == "PASS":
            passed += 1
        print(f"{a:>5} {b:>5} {s:>6} {c:>7}    {status} (expected {expected})")

    print(f"\nPassed: {passed}/{len(test_cases)}\n")

    # Detailed trace for one case
    rca.add_with_trace(9, 6)

    print("\n### NAND-only NOT gate verification ###")
    # NOT using NAND: NOT(A) = NAND(A, A)
    nand = NAND()
    print("NOT via NAND(A,A):")
    for a in [0, 1]:
        print(f"  A={a} -> NAND({a},{a}) = {nand(a,a)}")
    print()


if __name__ == "__main__":
    run_all_tests()
```

### Expected Output (excerpt)

```
============================================================
LOGIC GATES AND CIRCUITS SIMULATOR TEST SUITE
============================================================

### Individual Gate Truth Tables ###

--- AND Gate ---
-----------------------------
   A |    B ||    AND
-----------------------------
   0 |    0 ||      0
   0 |    1 ||      0
   1 |    0 ||      0
   1 |    1 ||      1
-----------------------------

--- XOR Gate ---
-----------------------------
   A |    B ||    XOR
-----------------------------
   0 |    0 ||      0
   0 |    1 ||      1
   1 |    0 ||      1
   1 |    1 ||      0
-----------------------------

### Half Adder Truth Table ###

   A |    B ||   Sum |   Carry
-----------------------------------
   0 |    0 ||     0 |       0
   0 |    1 ||     1 |       0
   1 |    0 ||     1 |       0
   1 |    1 ||     0 |       1

### 4-bit Ripple Carry Adder Tests ###

    A     B    Sum   Carry   Verify
----------------------------------------
    0     0      0       0    PASS (expected 0)
    5     3      8       0    PASS (expected 8)
    7     8     15       0    PASS (expected 15)
   15     1      0       1    PASS (expected 16)
   15    15     14       1    PASS (expected 30)
    9     6     15       0    PASS (expected 15)

Passed: 6/6

4-bit Ripple Carry Adder: 9 (1001) + 6 (0110)
 Bit    A    B   Cin   Sum   Cout
-----------------------------------
   0    1    0     0     1      0
   1    0    1     0     1      0
   2    0    1     0     1      0
   3    1    0     0     1      0
-----------------------------------
Result: 15 (1111), Overflow carry: 0
```

---

## Part 3: Extension Challenges

### Extension A — 4-bit ALU

```python
class ALU4Bit:
    """
    4-bit Arithmetic Logic Unit.

    Operation codes:
      0b000 (0) -> ADD   : result = A + B
      0b001 (1) -> SUB   : result = A - B  (two's complement: A + ~B + 1)
      0b010 (2) -> AND   : result = A AND B  (bitwise)
      0b011 (3) -> OR    : result = A OR B   (bitwise)
      0b100 (4) -> XOR   : result = A XOR B  (bitwise)
      0b101 (5) -> NOT_A : result = NOT A    (bitwise)
      0b110 (6) -> SHL   : result = A << 1
      0b111 (7) -> SHR   : result = A >> 1

    Returns (result: int, zero_flag: int, carry_flag: int, negative_flag: int)
    """

    OP_ADD  = 0b000
    OP_SUB  = 0b001
    OP_AND  = 0b010
    OP_OR   = 0b011
    OP_XOR  = 0b100
    OP_NOT  = 0b101
    OP_SHL  = 0b110
    OP_SHR  = 0b111

    def __init__(self):
        self._adder = RippleCarryAdder4Bit()
        self._and_gates = [AND() for _ in range(4)]
        self._or_gates  = [OR()  for _ in range(4)]
        self._xor_gates = [XOR() for _ in range(4)]
        self._not_gates = [NOT() for _ in range(4)]

    def _bitwise_op(self, a: int, b: int, gate_list) -> int:
        result = 0
        for i in range(4):
            bit_a = (a >> i) & 1
            bit_b = (b >> i) & 1
            result |= gate_list[i](bit_a, bit_b) << i
        return result

    def _bitwise_not(self, a: int) -> int:
        result = 0
        for i in range(4):
            bit_a = (a >> i) & 1
            result |= self._not_gates[i](bit_a) << i
        return result & 0xF

    def _twos_complement(self, a: int) -> int:
        """4-bit two's complement negation."""
        inverted = self._bitwise_not(a)
        result, _ = self._adder(inverted, 1)
        return result & 0xF

    def execute(self, op: int, a: int, b: int):
        """
        Execute an ALU operation.
        Returns (result, zero_flag, carry_flag, negative_flag).
        """
        if not (0 <= a <= 15 and 0 <= b <= 15):
            raise ValueError("Operands must be 4-bit (0-15)")

        carry = 0

        if op == self.OP_ADD:
            result, carry = self._adder(a, b)
        elif op == self.OP_SUB:
            b_neg = self._twos_complement(b)
            result, carry = self._adder(a, b_neg)
        elif op == self.OP_AND:
            result = self._bitwise_op(a, b, self._and_gates)
        elif op == self.OP_OR:
            result = self._bitwise_op(a, b, self._or_gates)
        elif op == self.OP_XOR:
            result = self._bitwise_op(a, b, self._xor_gates)
        elif op == self.OP_NOT:
            result = self._bitwise_not(a)
        elif op == self.OP_SHL:
            result = (a << 1) & 0xF
            carry = (a >> 3) & 1
        elif op == self.OP_SHR:
            carry = a & 1
            result = (a >> 1) & 0xF
        else:
            raise ValueError(f"Unknown ALU opcode: {op}")

        result = result & 0xF
        zero_flag     = 1 if result == 0 else 0
        negative_flag = (result >> 3) & 1  # MSB as sign bit

        return result, zero_flag, carry, negative_flag

    def run_demo(self):
        op_names = {
            self.OP_ADD: "ADD", self.OP_SUB: "SUB",
            self.OP_AND: "AND", self.OP_OR:  "OR",
            self.OP_XOR: "XOR", self.OP_NOT: "NOT",
            self.OP_SHL: "SHL", self.OP_SHR: "SHR",
        }
        print("\n### 4-bit ALU Demo ###")
        print(f"{'Op':>5} {'A':>5} {'B':>5} {'Result':>8} {'Z':>3} {'C':>3} {'N':>3}")
        print("-" * 42)
        tests = [
            (self.OP_ADD, 5,  3),
            (self.OP_ADD, 15, 1),
            (self.OP_SUB, 9,  4),
            (self.OP_SUB, 3,  5),   # negative result
            (self.OP_AND, 0b1010, 0b1100),
            (self.OP_OR,  0b1010, 0b0101),
            (self.OP_XOR, 0b1111, 0b1010),
            (self.OP_NOT, 0b0101, 0),
            (self.OP_SHL, 0b0011, 0),
            (self.OP_SHR, 0b1100, 0),
        ]
        for op, a, b in tests:
            r, z, c, n = self.execute(op, a, b)
            print(f"{op_names[op]:>5} {a:>5} {b:>5}  {r:>4}({r:04b}) {z:>3} {c:>3} {n:>3}")
```

### Extension B — SR Latch (Sequential Circuit)

```python
class SRLatch:
    """
    SR (Set-Reset) Latch using cross-coupled NOR gates.
    
    This is a SEQUENTIAL element — it has memory (state).
    
    Truth table:
      S=0, R=0 -> Hold (Q unchanged)
      S=1, R=0 -> Set  (Q=1)
      S=0, R=1 -> Reset(Q=0)
      S=1, R=1 -> FORBIDDEN (both NOR outputs would try to be 1)

    Internal structure:
      Q  = NOR(R, Q_bar)
      Q' = NOR(S, Q)
    """

    def __init__(self):
        self._nor1 = NOR()  # produces Q
        self._nor2 = NOR()  # produces Q_bar
        self._Q    = 0      # initial state: RESET
        self._Qbar = 1

    @property
    def Q(self) -> int:
        return self._Q

    @property
    def Qbar(self) -> int:
        return self._Qbar

    def apply(self, S: int, R: int) -> Tuple[int, int]:
        """
        Apply inputs S and R.
        Returns (Q, Q_bar). Warns on forbidden state.
        """
        if S == 1 and R == 1:
            print("WARNING: S=R=1 is the forbidden state for SR latch!")
            return (None, None)

        # Iterate until stable (models feedback loop settling)
        for _ in range(10):
            new_Q    = self._nor1(R, self._Qbar)
            new_Qbar = self._nor2(S, self._Q)
            if new_Q == self._Q and new_Qbar == self._Qbar:
                break
            self._Q    = new_Q
            self._Qbar = new_Qbar

        return self._Q, self._Qbar

    def demo(self):
        print("\n### SR Latch Simulation ###")
        print("Initial state: Q=0 (RESET)")
        print(f"\n{'S':>4} {'R':>4} {'Q':>6} {'Q_bar':>7} {'State':>10}")
        print("-" * 40)

        sequence = [(0,0), (1,0), (0,0), (0,1), (0,0), (1,1)]
        state_names = {(1,0): "SET", (0,1): "RESET",
                       (0,0): "HOLD", (1,1): "FORBIDDEN"}

        for S, R in sequence:
            Q, Qb = self.apply(S, R)
            state = state_names.get((S, R), "?")
            if Q is None:
                print(f"{S:>4} {R:>4} {'?':>6} {'?':>7} {state:>10}")
            else:
                print(f"{S:>4} {R:>4} {Q:>6} {Qb:>7} {state:>10}")
```

### Running the Extensions

```python
if __name__ == "__main__":
    run_all_tests()

    alu = ALU4Bit()
    alu.run_demo()

    latch = SRLatch()
    latch.demo()
```

---

## Summary Table: Gate Count for Each Circuit

| Circuit         | AND | OR | NOT | XOR | Total Gates |
|-----------------|-----|----|-----|-----|-------------|
| Half Adder      | 1   | 0  | 0   | 1   | 2           |
| Full Adder      | 2   | 1  | 0   | 2   | 5           |
| 4-bit RCA       | 8   | 4  | 0   | 8   | 20          |
| 4-bit ALU       | ~20 | ~8 | ~8  | ~8  | ~44         |

---

## Discussion Questions

1. Why is NAND called "functionally complete"? Implement AND, OR, and NOT using only NAND gates.
2. A 4-bit ripple carry adder has worst-case delay proportional to 4 gate delays per full adder. How many gate delays total? How does a carry-lookahead adder improve this?
3. Why is the S=R=1 state "forbidden" in an SR latch? What happens physically?
4. If you wanted to add two 8-bit numbers using only 4-bit adders, how would you connect them?
5. Trace the carry propagation for 0b1111 + 0b0001. Which bit positions see Cin=1?

---

## Grading Checklist

- [ ] All 7 gate classes implemented and pass truth table verification
- [ ] Half adder produces correct Sum and Carry for all 4 input combinations
- [ ] Full adder produces correct Sum and Carry for all 8 input combinations
- [ ] 4-bit RCA passes all 6 test cases including overflow cases
- [ ] Truth table generator works for arbitrary n-input functions
- [ ] ALU implements at least 4 operations correctly (Extension A)
- [ ] SR latch correctly holds, sets, and resets state (Extension B)
- [ ] Code is well-commented and structured
