# MCA | Mid Sem | Quiz | 2024 Batch

- **Subject:** MCA - E (Modern Computer Architecture)
- **Type:** Quiz contest
- **Date:** 12 Oct 2026
- **Questions:** 25
- **Original link:** https://my.newtonschool.co/course/d0ktnrdrlntd/assessment/6rmleir3t3ii
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=d0ktnrdrlntd&contest-tab=quiz

---

## Questions

### Question 1/25

*XP: 6*

What does this synthesize to?  
verilog  
`assign y = a ? b : ~b;`

- **A.** an XNOR gate
- **B.** an XOR gate
- **C.** an AND gate
- **D.** always outputs 0

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** a=1→y=b; a=0→y=~b. Truth table: (0,0)→1, (0,1)→0, (1,0)→0, (1,1)→1 — exactly XNOR.

</details>

---

### Question 2/25

*XP: 4*

Convert (3A7)₁₆ to decimal

- **A.** 935
- **B.** 933
- **C.** 947
- **D.** 951

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** (3A7)₁₆ = 3×16² + A(=10)×16¹ + 7×16⁰ = 3×256 + 10×16 + 7 = 768 + 160 + 7 = 935.

</details>

---

### Question 3/25

*XP: 2*

The number of full adders and half adders required to build an 8-bit ripple-carry adder (LSB stage needs no carry-in) is

- **A.** 8 full adders
- **B.** 8 half adders
- **C.** 0 half adders, 7 full adder
- **D.** 8 full adders + 8 half adders

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** Every stage except the LSB needs to add a carry-in from the previous stage, requiring a full adder (3 inputs). Only the LSB stage has no incoming carry, so it can be built with a simpler half adder (2 inputs).

</details>

---

### Question 4/25

*XP: 4*

An ISA needs to support exactly 100 distinct opcodes. What is the minimum number of bits required for the opcode field?

*(Numerical answer type)*

<details><summary>Answer</summary>

**Correct answer:** 7.0

**Explanation:** 2⁶=64 is insufficient (< 100), but 2⁷=128 ≥ 100, so ⌈log₂100⌉ = 7 bits.

</details>

---

### Question 5/25

*XP: 4*

The 8-bit two's-complement representation of −100(represented in Decimal) is

- **A.** 10011100
- **B.** 10011011
- **C.** 01100100
- **D.** 11100100

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** 100 in 8-bit binary = 01100100.
Invert all bits: 10011011. Add 1: 10011100.
So −100 = 10011100 in 8-bit two's complement.

</details>

---

### Question 6/25

*XP: 4*

For F(A,B,C,D) = Σm(1,5,9,13), the minimal SOP is

- **A.** C'D
- **B.** CD'
- **C.** A'D
- **D.** C'D'

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** Write each minterm in binary (ABCD): m1=0001, m5=0101, m9=1001, m13=1101. In every one, C=0 and D=1, while A and B range over all four combinations freely - exactly the condition for the term C'D. This is a valid quad (4-cell group), giving the minimal single-term SOP F = C'D.

</details>

---

### Question 7/25

*XP: 4*

A 2:1 MUX with I0=B, I1=B', and select line S=A implements which function?

- **A.** A⊕B (XOR)
- **B.** A·B (AND)
- **C.** A+B (OR)
- **D.** A⊙B (XNOR)

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** MUX output = S'·I0 + S·I1 = A'B + AB' - exactly the XOR function. This "MUX-as-XOR" trick is a common building block in adder/comparator circuits.

</details>

---

### Question 8/25

*XP: 2*

In a gated D latch, when enable = 0 (disabled), the output

- **A.** holds its previous value regardless of D
- **B.** always becomes 0
- **C.** always follows D
- **D.** becomes undefined / high-impedance

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** A D latch is transparent only while enable = 1 - during that time Q follows D immediately.
When clock = 0, the latch is opaque: it retains (holds) whatever value Q had at the moment the clock fell to 0, completely ignoring further changes on D

</details>

---

### Question 9/25

*XP: 2*

In a DRAM cell, a read operation is described as "destructive" because

- **A.** reading discharges the storage capacitor, so the value must be rewritten immediately after every read
- **B.** reading physically damages the access transistor
- **C.** DRAM cells can only ever be read once in their lifetime
- **D.** reading a single cell erases the entire memory array

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** Reading a DRAM cell works by sharing (and thereby partially draining) the tiny storage capacitor's charge with the bit line's much larger capacitance to sense the value.
This process disturbs (destroys) the stored charge, so DRAM read circuitry must immediately rewrite (restore) the correct value back into the cell after every single read.

</details>

---

### Question 10/25

*XP: 6*

![image](images/3db3bfb52d854fbab19e228fb1b98b09.png)

*(original: https://d3dyfaf3iutrxo.cloudfront.net/ckeditor_uploads/2026/09/25/3db3bfb52d854fbab19e228fb1b98b09.png)*

The following circuit implements a two-input AND gate using two 2-to-1 multiplexers. Inputs a and b feed MUX1 (select line = a variable), whose output feeds into MUX2 along with a second select line and a fixed input X₂. What are the values of X₁, X₂, X₃?

- **A.** X₁ = b, X₂ = 0, X₃ = a
- **B.** X₁ = b, X₂ = 1, X₃ = b
- **C.** X₁ = a, X₂ = b, X₃ = 1
- **D.** X₁ = a, X₂ = 0, X₃ = b

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** MUX1 has inputs (1=a, 0=b) with select = X₁ = b: when b=1, output = a; when b=0, output = b(=0). So MUX1 output = a·b. MUX2 has inputs (1 = MUX1 output, 0 = X₂ = 0) with select = X₃ = a: when a=1, output passes through MUX1's output (=a·b); when a=0, output = 0 (=a·b, since a=0 makes the product 0 anyway). Final output = a·b in all cases — a valid AND implementation.

</details>

---

### Question 11/25

*XP: 4*

`reg [7:0] mem [0:63]`; is declared. How many total bits of storage does this represent?

*(Numerical answer type)*

<details><summary>Answer</summary>

**Correct answer:** 512.0

**Explanation:** 64 locations × 8 bits = 512.

</details>

---

### Question 12/25

*XP: 4*

Simplify using De Morgan's theorem: ((AB)' + C)'.

- **A.** ABC'
- **B.** A'B'C
- **C.** AB + C'
- **D.** (A + B)C'

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** Apply De Morgan to the outer complement: ((AB)' + C)' = ((AB)')' · C'.
((AB)')' = AB (double complement cancels).
So the expression becomes AB · C' = ABC'.

</details>

---

### Question 13/25

*XP: 4*

![image](images/5bd8b4d2985e41458ebe3a121d2f26ff.png)

*(original: https://d3dyfaf3iutrxo.cloudfront.net/ckeditor_uploads/2026/09/25/5bd8b4d2985e41458ebe3a121d2f26ff.png)*

The circuit given in the figure is a ring made of three inverters (NOT gates) connected in a feedback loop, with the output taken from the last stage.

- **A.** An oscillating circuit and its output is a square wave
- **B.** The one whose output remains stable in '1' state
- **C.** The one having output remains stable in '0' state
- **D.** Has a single pulse of three times propagation delay

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** An odd number of inverting stages in a closed feedback loop has no stable equilibrium — every possible state is immediately undone by the next inversion. The loop keeps flipping, producing continuous oscillation (a ring oscillator), with output toggling roughly every 3× the gate propagation delay, giving a square-wave-like output.

</details>

---

### Question 14/25

*XP: 4*

![image](images/e7597954a1774f11b8cba82d2988fd75.png)

*(original: https://d3dyfaf3iutrxo.cloudfront.net/ckeditor_uploads/2026/10/01/e7597954a1774f11b8cba82d2988fd75.png)*

The forbidden state of a basic SR latch (NOR-based) occurs when

- **A.** S=1, R=1 forces both Q and Q' to 0, breaking their complementary relationship
- **B.** S=0, R=0 holds the previous state
- **C.** S=1, R=0 sets Q=1
- **D.** S=0, R=1 resets Q=0

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** See the SR latch circuit below. With S=1 and R=1, both NOR gates are forced to output 0, so Q=Q'=0 - but a valid latch output must always have Q and Q' complementary. This S=R=1 combination is therefore forbidden.

</details>

---

### Question 15/25

*XP: 6*

Which shift-register configuration converts a serial bit stream into an 8-bit parallel word, as in a UART receiver?

- **A.** SIPO
- **B.** SISO
- **C.** PISO
- **D.** PIPO

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** SIPO = Serial-In, Parallel-Out: bits arrive one at a time on a single line and, after 8 clock pulses, all 8 bits are available together on parallel output lines — exactly the UART-receiver use case.

</details>

---

### Question 16/25

*XP: 6*

The minimum number of D flip-flops needed to design a mod-258 counter is

- **A.** 9
- **B.** 8
- **C.** 512
- **D.** 258

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** A counter needs n flip-flops such that 2ⁿ ≥ number of states. 2⁸ = 256 (insufficient for 258 states), 2⁹ = 512 (sufficient). So n = 9.

</details>

---

### Question 17/25

*XP: 2*

Topic: Number Systems  

You will be awarded full marks for this question, only if you are able to select all the choices correctly.

This is a **single-correct-answer Match the Column** question.

| # | Column A | Column B |
|---|---|---|
| 1 | Two's complement | Standard signed representation: negate by invert-then-add-1 |
| 2 | Sign extension | Replicating the sign bit to widen a value without changing it |
| 3 | Overflow | Result exceeds the representable range of the number system |
| 4 | Hexadecimal | An input combination that never occurs, used to simplify K-maps |
| 5 | Don't-care condition | Base-16 positional number system |

<details><summary>Answer</summary>

**Correct matching:**
- Two's complement → Standard signed representation: negate by invert-then-add-1
- Sign extension → Replicating the sign bit to widen a value without changing it
- Overflow → Result exceeds the representable range of the number system
- Hexadecimal → Base-16 positional number system
- Don't-care condition → An input combination that never occurs, used to simplify K-maps

</details>

---

### Question 18/25

*XP: 6*

For any n-bit two's-complement number N, computing N + (2's-complement of N), ignoring/discarding overflow beyond n bits, always gives

- **A.** 0
- **B.** the value doubled
- **C.** -1
- **D.** all bits set to 1

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** By definition, the two's complement of N represents −N. Adding N + (−N) = 0 always holds true arithmetically, and this remains exactly correct in modulo-2ⁿ two's-complement arithmetic (the one case where cancellation is guaranteed regardless of overflow rules, since the true mathematical sum 0 always fits within any range).

</details>

---

### Question 19/25

*XP: 6*

The number -6 can be represented as 1010 in 4-bit 2's complement representation. What is the correct 2's complement representation(s) of -6 in 8 bits?

*(Numerical answer type)*

<details><summary>Answer</summary>

**Correct answer:** 11111010.0

**Explanation:** Write the positive number 6 in 8-bit binary: 00000110
Flip all the bits (change 0 to 1, and 1 to 0): 11111001
Add 1 to that flipped binary number: 11111001 + 1 = 11111010

</details>

---

### Question 20/25

*XP: 6*

For:  

```
if (x == y)
z = x + 1;
```

which is the correct conceptual structure?

- **A.**

  ```
  beq $t0,$t1,L
  ...
  L:
  addi $t2,$t0,1
  ```
- **B.**

  ```
  bne $t0,$t1,L
  addi $t2,$t0,1
  L:
  ```
- **C.** Both A and B can represent the logic depending on placement of the label.
- **D.** Neither

<details><summary>Answer</summary>

**Correct answer:** C

**Explanation:** The condition can be encoded either by branching into the true block or branching over the true block.

</details>

---

### Question 21/25

*XP: 4*

Which is an R-format instruction?

- **A.** lw $t0, 4($t1)
- **B.** addi $t0, $t1, 5
- **C.** add $t0, $t1, $t2
- **D.** beq $t0, $t1, label

<details><summary>Answer</summary>

**Correct answer:** C

**Explanation:** R-format is used for register-register arithmetic/logic operations:
add rd, rs, rt

</details>

---

### Question 22/25

*XP: 6*

![image](images/60523af7555041549ba2d593d9992c05.png)

*(original: https://d3dyfaf3iutrxo.cloudfront.net/ckeditor_uploads/2026/09/25/60523af7555041549ba2d593d9992c05.png)*

The circuit shown implements a 2-input NOR gate using two 2-to-1 MUXes (control signal 1 selects the upper input). What are the values of signals x, y, and z?

- **A.** 1, 0, B
- **B.** 1, 0, A
- **C.** 0, 1, B
- **D.** 0, 1, A

<details><summary>Answer</summary>

**Correct answer:** D

**Explanation:** For NOR(A,B) = (A+B)': when A=0, output should be B'; when A=1, output should always be 0. Setting the inner MUX's inputs/select so that z = A drives the "B-controlled" branch, and the outer MUX's fixed inputs to 0 (top) and 1 (bottom) as its data lines (x=0, y=1) reproduces this truth table exactly.

</details>

---

### Question 23/25

*XP: 4*

Topic: MIPS Instructions & Their Format/Category  
You will be awarded full marks only if you are able select all correct options.  
This is a **single-correct-answer Match the Column** question.

| # | Column A | Column B |
|---|---|---|
| 1 | add $t0, $t1, $t2 | I-format, memory access |
| 2 | lw t0,4(t1) | J-format, unconditional control transfer |
| 3 | j Label | I-format, ALU with immediate |
| 4 | beq $t0, $t1, Label | I-format, branch/compare |
| 5 | addi $t0, $t1, 5 | R-format, register-register ALU |

<details><summary>Answer</summary>

**Correct matching:**
- add $t0, $t1, $t2 → R-format, register-register ALU
- lw t0,4(t1) → I-format, memory access
- j Label → J-format, unconditional control transfer
- beq $t0, $t1, Label → I-format, branch/compare
- addi $t0, $t1, 5 → I-format, ALU with immediate

</details>

---

### Question 24/25

*XP: 2*

A register file whose address lines are 4 bits wide (per port) contains how many total registers?

- **A.** 16
- **B.** 8
- **C.** 4
- **D.** 32

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** An address width of n bits can uniquely address 2ⁿ locations.
2⁴ = 16, so a 4-bit address selects among 16 registers.

</details>

---

### Question 25/25

*XP: 6*

How many 2:1 multiplexers are required to construct a 1024:1 multiplexer?

- **A.** 1023
- **B.** 31
- **C.** 10
- **D.** 127

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** Building an N-input MUX from 2-input MUXes in a tree structure always requires N−1 units, since each 2-input MUX merges two lines into one. Here, 2¹⁰ − 1 = 1024 − 1 = 1023.

</details>

---

## Topics covered

**Syllabus coverage:** Mid Sem syllabus (Boolean algebra → MIPS datapath)

- Verilog → hardware: the conditional operator synthesising to XNOR, Q1
- Number systems: hex → decimal, Q2
- Two's complement: representation, sign extension, N + (−N) = 0, Q5, Q18, Q19
- Number systems concepts (match-the-column: two's complement, sign extension, overflow, hex, don't-cares), Q17
- Adders: full/half adders in a ripple carry adder, Q3
- ISA design: opcode field width = ⌈log2(#opcodes)⌉, Q4
- K-map / minimal SOP, Q6
- DeMorgan's theorem simplification, Q12
- Multiplexers: MUX as XOR, MUX-based AND/NOR gates, MUX trees (N−1 2:1 MUXes), Q7, Q10, Q22, Q25
- Latches: gated D-latch hold behaviour, SR-latch forbidden state, Q8, Q14
- Ring oscillator (odd inverter loop), Q13
- SRAM vs DRAM: destructive DRAM read, Q9
- Verilog memory arrays (storage size), Q11
- Shift registers: SIPO for a UART receiver, Q15
- Counters: flip-flops needed for a mod-N counter, Q16
- C-to-MIPS translation: if-statement with beq/bne, Q20
- MIPS instruction formats: R/I/J classification, Q21, Q23
- Register files: address width → number of registers, Q24
