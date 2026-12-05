# MCA | Contest 1 | Quiz | Batch E

- **Subject:** MCA - E (Modern Computer Architecture)
- **Type:** Quiz contest
- **Date:** 18 Sep 2026
- **Questions:** 13
- **Original link:** https://my.newtonschool.co/course/d0ktnrdrlntd/assessment/lcmz3qgdya1g
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=d0ktnrdrlntd&contest-tab=quiz

---

## Questions

### Question 1/13

*XP: 3*

An 8-bit two’s complement register contains `01110110`. The following operation is performed: X = X + `00111100` What is the final bit pattern and the correct interpretation?

- **A.** `10110010`, representing -78, with signed overflow
- **B.** `10110010`, representing 178, with no overflow
- **C.** `10110010`, representing -78, with no overflow
- **D.** `00110010`, representing 50, with signed overflow

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** 01110110 = 118 and 00111100 = 60.  
118 + 60 = 178, which exceeds the 8-bit signed range -128 to 127.  
The stored 8-bit result is:  
10110010  

As a two’s complement number:  
10110010 = -78  
Two positive numbers produced a negative result, so signed overflow occurred.

</details>

---

### Question 2/13

*XP: 1*

If you cascade four full adders as a ripple carry adder to add two 4-bit numbers, and the inputs are `A=1010` and `B=0110`, what is the 4-bit result and carry-out?

- **A.** 0000, Cout=1
- **B.** 1100, Cout=0
- **C.** 0001, Cout=1
- **D.** 1000, Cout=0

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** `1010 (10) + 0110 (6) = 16 = 10000₂`. The 4-bit result is `0000` and the carry-out from the MSB is `1`, indicating an overflow in unsigned representation (the true sum exceeds the 4-bit capacity). This is not an error in the adder — it correctly signals the carry.

</details>

---

### Question 3/13

*XP: 2*

A 4-variable Boolean function is:  
`F(A, B, C, D) = Σm(0, 2, 5, 7, 8, 10, 13, 15) ` After optimal K-map minimisation, how many **product terms** remain in the minimum SOP expression?

*(Numerical answer type)*

<details><summary>Answer</summary>

**Correct answer:** 2.0

**Explanation:** Given the Boolean function:

**F(A, B, C, D) = Σm(0, 2, 5, 7, 8, 10, 13, 15)**

Using a 4-variable K-map, place the given minterms in Gray-code order **00, 01, 11, 10**.

|  AB \ CD |  00 |  01 |  11 |  10 |
|---|---|---|---|---|
|  00 |  1   m0 |  0   m1 |  0   m3 |  1   m2 |  
|  01 |  0   m4 |  1   m5 |  1   m7 |  0   m6 |  
|  11 |  0   m12 |  1   m13 |  1   m15 |  0   m14 |  
|  10 |  1   m8 |  0   m9 |  0   m11 |  1   m10 |  

The first group contains: **m(0, 2, 8, 10)**. In this group, **B = 0** and **D = 0** remain constant, while A and C change. Therefore, the first product term is:

**B'D'**

The second group contains: **m(5, 7, 13, 15)**. In this group, **B = 1** and **D = 1** remain constant, while A and C change. Therefore, the second product term is:

**BD**

Hence, the minimum SOP expression is:

**F = B'D' + BD**

This expression contains **2 product terms**.

**Final Answer: 2**

</details>

---

### Question 4/13

*XP: 3*

![image](images/fe166afa552e4305bdfa8b05d3ea9148.png)

*(original: https://d3dyfaf3iutrxo.cloudfront.net/ckeditor_uploads/2026/09/16/fe166afa552e4305bdfa8b05d3ea9148.png)*

What is the final value stored in the linear feedback shift register if the input is 101101?

- **A.** 0110
- **B.** 1011
- **C.** 1101
- **D.** 1111

<details><summary>Answer</summary>

**Correct answer:** A

**Explanation:** Each clock cycle, the incoming serial bit is XORed with the feedback bit taken from the **rightmost** register cell (before it shifts out). The result enters the **leftmost** cell, and all bits shift one position right.

Initial register: **0 1 1 0** → positions p1p2p3p4  
Input stream: **1, 0, 1, 1, 0, 1**

|  Cycle |  Input |  Feedback (p4) |  New bit |  New state (p1p2p3p4) |
|---|---|---|---|---|
|  Start |  — |  — |  — |  0 1 1 0 |  
|  1 |  1 |  0 |  1 |  1 0 1 1 |  
|  2 |  0 |  1 |  1 |  1 1 0 1 |  
|  3 |  1 |  1 |  0 |  0 1 1 0 |  
|  4 |  1 |  0 |  1 |  1 0 1 1 |  
|  5 |  0 |  1 |  1 |  1 1 0 1 |  
|  6 |  1 |  1 |  0 |  **0 1 1 0** |  

The register has a **period of 3**: it returns to state **0110** every 3 shifts. Since 6 input bits represent 2 complete periods, the register returns to its initial state **0110**.

</details>

---

### Question 5/13

*XP: 3*

![image](images/5fffb2b1932b46daad2100abc23836d6.png)

*(original: https://d3dyfaf3iutrxo.cloudfront.net/ckeditor_uploads/2026/09/16/5fffb2b1932b46daad2100abc23836d6.png)*

Consider the two cascaded 2-to-1 multiplexers as shown in the figure. The minimal sum-of-products form of the output X is

- **A.** P’Q’ + PQR
- **B.** P’Q + QR
- **C.** PQ + P’Q’R
- **D.** Q’R’ + PQR

<details><summary>Answer</summary>

**Correct answer:** D

**Explanation:** Step 1: First MUX  
Inputs: I₀ = 0, I₁ = R, Select = P  
Y=P′⋅0+P⋅R=PR  

Step 2: Second MUX  
Inputs: I₀ = R′ (fed from the top), I₁ = Y = PR (output of first MUX), Select = Q  
X=Q′⋅R′+Q⋅(PR)=Q′R′+PQR

</details>

---

### Question 6/13

*XP: 2*

How many NAND gates does the OR(A, B) construction use?

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 4

<details><summary>Answer</summary>

**Correct answer:** C

**Explanation:** Count the distinct gates: NAND(A,A) is Gate 1, NAND(B,B) is Gate 2, NAND(Gate1_output, Gate2_output) is Gate 3. Total = 3 NAND gates. This implements OR via DeMorgan: NAND(~A, ~B) = ~(~A · ~B) = A + B.

</details>

---

### Question 7/13

*XP: 1*

Match the following options with correct choice/choices  
**You will be awarded full marks only if all the options marked are correct**

| # | Column A | Column B |
|---|---|---|
| 1 | A processor must choose one of eight register outputs based on a 3-bit control signal. | Full Adder |
| 2 | A 3-bit binary code must activate exactly one of eight control lines. | 8:1 Multiplexer |
| 3 | A single serial data line must be forwarded to one of four peripherals. | 1-to-4 Demultiplexer |
| 4 | Two 4-bit numbers must be added, but the carry from one stage affects the next stage. | Ripple Carry Adder |
| 5 | Two single-bit values and a carry from a previous stage must be processed. | 3-to-8 Decoder |

<details><summary>Answer</summary>

**Correct matching:**
- A processor must choose one of eight register outputs based on a 3-bit control signal. → 8:1 Multiplexer
- A 3-bit binary code must activate exactly one of eight control lines. → 3-to-8 Decoder
- A single serial data line must be forwarded to one of four peripherals. → 1-to-4 Demultiplexer
- Two 4-bit numbers must be added, but the carry from one stage affects the next stage. → Ripple Carry Adder
- Two single-bit values and a carry from a previous stage must be processed. → Full Adder

</details>

---

### Question 8/13

*XP: 1*

A register file in a CPU has 32 registers of 32 bits each. How many D flip-flops are used to store all register values?

- **A.** 32
- **B.** 64
- **C.** 1024
- **D.** 4096

<details><summary>Answer</summary>

**Correct answer:** C

**Explanation:** Each register is 32 bits wide → 32 flip-flops per register. There are 32 such registers. Total = 32 × 32 = 1024 D flip-flops.

</details>

---

### Question 9/13

*XP: 1*

An 8:1 MUX has inputs:  
`I0 = 0, I1 = 1, I2 = 1, I3 = 0, I4 = 1, I5 = 0, I6 = 1, I7 = 1 `  
The select lines are  
`S2 S1 S0`  
The select value initially is:  
`101`  

It is then incremented by binary: `010` Ignoring overflow, what is the final output of the MUX?

*(Numerical answer type)*

<details><summary>Answer</summary>

**Correct answer:** 1.0

</details>

---

### Question 10/13

*XP: 2*

A register file has **16 registers, each 8 bits wide**. How many flip-flops does it contain in total, and how many bits wide must each read address be?

- **A.** 64 flip-flops, 3-bit address
- **B.** 128 flip-flops, 4-bit address
- **C.** 128 flip-flops, 3-bit address
- **D.** 256 flip-flops, 4-bit address

<details><summary>Answer</summary>

**Correct answer:** B

**Explanation:** Total flip-flops = `16 registers × 8 bits = 128 flip-flops`. To address 16 registers, we need `⌈log₂(16)⌉ = 4 bits` (since `2⁴ = 16` exactly). A 3-bit address would only cover 8 registers, insufficient for 16.

</details>

---

### Question 11/13

*XP: 3*

A designer wants to build an 8-to-1 MUX using only 2-to-1 MUXes. What is the **minimum** number of 2:1 MUXes required?

- **A.** 4
- **B.** 6
- **C.** 7
- **D.** 8

<details><summary>Answer</summary>

**Correct answer:** C

**Explanation:** **Level 1:** 4 MUXes reduce 8 inputs → 4 outputs

**Level 2:** 2 MUXes reduce 4 → 2 outputs

**Level 3:** 1 MUX reduces 2 → 1 output (final)

Total = `4 + 2 + 1 = 7` MUXes. This pattern generalizes: for an *n*-to-1 MUX using 2-to-1 MUXes, you need `(n − 1)` total 2-to-1 MUXes.

</details>

---

### Question 12/13

*XP: 1*

Simplify: `(A'BC)' + (AB'C)'`

- **A.** A + B + C
- **B.** 0
- **C.** 1
- **D.** A'B + AC

<details><summary>Answer</summary>

**Correct answer:** C

**Explanation:** **Step 1:** De Morgan's on first term: `(A'BC)' = A + B' + C'`

**Step 2:** De Morgan's on second term: `(AB'C)' = A' + B + C'`

**Step 3:** OR both: `(A + A') + (B' + B) + C' = 1 + 1 + C' = `**`1`**

</details>

---

### Question 13/13

*XP: 2*

A designer must build a Mod-6 counter (counts 0 through 5, then wraps to 0). What is the minimum number of flip-flops needed, and what value is loaded after the counter reaches 5?

- **A.** 2 flip-flops, load value = 00
- **B.** 3 flip-flops, load value = 000
- **C.** 4 flip-flops, load value = 0110
- **D.** 3 flip-flops, load value = 110

<details><summary>Answer</summary>

**Correct answer:** B

**Explanation:** To count 6 states (0–5), you need ⌈log₂(6)⌉ = 3 flip-flops (3 bits can represent 0–7). With Parallel Load: when the counter reaches 5 (101), assert LD on the next cycle to load 000. This gives the clean sequence: 000→001→010→011→100→101→(load)→000. No glitch state at 6 or 7 is ever reached.

</details>

---

## Topics covered

**Syllabus coverage:** Contest 1 syllabus (Boolean algebra → Von Neumann/Harvard)

- Two's complement addition and signed overflow, Q1
- Ripple carry adder (cascaded full adders, result and carry-out), Q2
- 4-variable K-map minimisation (counting product terms), Q3
- Shift registers / LFSR operation, Q4
- Cascaded 2:1 multiplexers → minimal SOP, Q5
- Universal gates: OR from NAND gates, Q6
- Choosing the right combinational block for a scenario (MUX, decoder, DEMUX, full adder, ripple carry adder), Q7
- Register file sizing (D flip-flops, read-address width), Q8, Q10
- 8:1 multiplexer operation with changing select lines, Q9
- Building larger MUXes from 2:1 MUXes, Q11
- Boolean simplification with DeMorgan's theorems, Q12
- Mod-N counter design (flip-flop count, load value), Q13
