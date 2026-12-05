# Lab 5 - In Class

- **Subject:** MCA - Lab - E
- **Type:** Assignment (In Class)
- **Questions:** 4
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=8xkef4u9hcxv
- Each question below has its own original link.

---

## Questions

### Question 1/4: 2's Complement Negator

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Medium · **Portal topic tag:** Two's Complement

**Original link:** https://my.newtonschool.co/playground/code/6nug5joq8ctb

Design a Two's Complement Negator using Verilog HDL. Two's complement is the standard method used by all modern CPUs to represent signed integers. To negate a number in two's complement, follow two steps: first invert all bits (one's complement), then add 1 to the result. This module should take an 8-bit input `a` and produce its two's complement negation as an 8-bit output `y`.  

**The Recipe**  

|  Step |  Operation |  Example (a = 00000101) |
|---|---|---|  
|  1 |  Invert all bits (~a) |  11111010 |  
|  2 |  Add 1 |  11111011 |  
|  Result |  Two's complement of a |  11111011 (which is −5) |  

  
**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  a |  Input |  8-bit |  Input operand |  
|  y |  Output |  8-bit |  Two's complement negation of a |  

  
**Truth Table**

|  a (binary) |  a (decimal) |  y (binary) |  y (decimal) |
|---|---|---|---|  
|  00000000 |  0 |  00000000 |  0 |  
|  00000101 |  +5 |  11111011 |  −5 |  
|  00010010 |  +18 |  11101110 |  −18 |  
|  11111111 |  −1 |  00000001 |  +1 |  
|  10000000 |  −128 |  10000000 |  −128 (special case) |  

  
**Requirements**

- Module name must be `twos_complement`
- Port names must be exactly `a` and `y`
- Use a single `assign` statement for the logic
- Output `y` must be the two's complement negation of input `a`
- Special case: negation of `8'b00000000` must return `8'b00000000`
- Special case: negation of `8'b10000000` (−128) must return `8'b10000000` (overflow wraps back)

**Input:**

The input is provided via a testbench. The testbench applies a single 8-bit value `a` to the `twos_complement` module and observes the 8-bit output `y`.

**Output:**

For the given input, print the result in the following format:  

```
Time = <time> | a = <a> | y = <y>
```

Where all values are printed in binary format.

**Constraints:**

N/A

**Example:**

**Test Bench**

```
module twos_complement_tb;
    reg  [7:0] a;
    wire [7:0] y;
    twos_complement uut (
        .a(a),
        .y(y)
    );
    initial begin
        a = 8'b00000101;
        #10 a = 8'b00010010;
        #10 a = 8'b11111111;
        #10 a = 8'b00000000;
        #10 $finish;
    end
    initial begin
        $dumpfile("twos_complement_wave.vcd");
        $dumpvars(0, a, y);
        $monitor("Time = %0t | a = %b | y = %b",
                  $time, a, y);
    end
endmodule
```

**Output**

```
VCD info: dumpfile twos_complement_wave.vcd opened for output.
Time = 0  | a = 00000101 | y = 11111011
Time = 10 | a = 00010010 | y = 11101110
Time = 20 | a = 11111111 | y = 00000001
Time = 30 | a = 00000000 | y = 00000000
tb.v:17: $finish called at 40 (1s)
```

---

### Question 2/4: 4-bit Ripple Carry Adder

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Easy · **Portal topic tag:** Adders

**Original link:** https://my.newtonschool.co/playground/code/633afyc1yznj

Design a 4-bit Ripple Carry Adder using Verilog HDL. A Ripple Carry Adder is built by chaining four Full Adders together — the carry-out of each stage feeds directly into the carry-in of the next stage. This is why it is called “ripple” — the carry has to travel (ripple) through every stage before the final sum is correct.  

The module should take two 4-bit inputs `a` and `b`, a single-bit carry-in `cin`, and produce a 4-bit sum output `s` and a single-bit carry-out `cout`. You are provided with a `full_adder` boilerplate module — instantiate it four times to build the complete 4-bit adder.  

**Structure**  

|  Stage |  Inputs |  Carry-in |  Sum Output |  Carry-out |
|---|---|---|---|---|  
|  FA0 (bit 0) |  a[0], b[0] |  cin |  s[0] |  c[1] |  
|  FA1 (bit 1) |  a[1], b[1] |  c[1] |  s[1] |  c[2] |  
|  FA2 (bit 2) |  a[2], b[2] |  c[2] |  s[2] |  c[3] |  
|  FA3 (bit 3) |  a[3], b[3] |  c[3] |  s[3] |  cout |  

  
**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  a |  Input |  4-bit |  First operand |  
|  b |  Input |  4-bit |  Second operand |  
|  cin |  Input |  1-bit |  Initial carry-in (LSB stage) |  
|  s |  Output |  4-bit |  Sum result |  
|  cout |  Output |  1-bit |  Final carry-out (MSB stage) |  

  
**Requirements**

- Top module name must be `ripple_carry_adder`
- Port names must be exactly `a`, `b`, `cin`, `s`, and `cout`
- Must instantiate the provided `full_adder` module exactly four times
- The carry-out of each stage must connect to the carry-in of the next stage

**Input:**

The input is provided via a testbench. The testbench applies a single combination of 4-bit values `a`, `b`, and single-bit `cin` to the `ripple_carry_adder` module and observes the 4-bit sum `s` and carry-out `cout`.

**Output:**

For the given input combination, print the result in the following format:  

```
Time = <time> | a = <a>, b = <b>, cin = <cin> | s = <s>, cout = <cout>
```

Where all values are printed in binary format.

**Constraints:**

N/A

**Example:**

**Test Bench**

```
module ripple_carry_adder_tb;
    reg  [3:0] a;
    reg  [3:0] b;
    reg        cin;
    wire [3:0] s;
    wire       cout;
    ripple_carry_adder uut (
        .a(a),
        .b(b),
        .cin(cin),
        .s(s),
        .cout(cout)
    );
    initial begin
        a = 4'b0011; b = 4'b0101; cin = 0;
        #10 a = 4'b1111; b = 4'b0001; cin = 0;
        #10 a = 4'b1010; b = 4'b0101; cin = 1;
        #10 a = 4'b1111; b = 4'b1111; cin = 1;
        #10 $finish;
    end
    initial begin
        $dumpfile("ripple_carry_adder_wave.vcd");
        $dumpvars(1);
        $monitor("Time = %0t | a = %b, b = %b, cin = %b | s = %b, cout = %b",
                  $time, a, b, cin, s, cout);
    end
endmodule
```

**Output**

```
VCD info: dumpfile ripple_carry_adder_wave.vcd opened for output.
Time = 0  | a = 0011, b = 0101, cin = 0 | s = 1000, cout = 0
Time = 10 | a = 1111, b = 0001, cin = 0 | s = 0000, cout = 1
Time = 20 | a = 1010, b = 0101, cin = 1 | s = 0000, cout = 1
Time = 30 | a = 1111, b = 1111, cin = 1 | s = 1111, cout = 1
tb.v:21: $finish called at 40 (1s)
```

**Starter code (Verilog (Icarus 13.0)):**

```verilog
module full_adder (
    input  a,
    input  b,
    input  cin,
    output sum,
    output cout
);
    assign sum  = a ^ b ^ cin;
    assign cout = (a & b) | (b & cin) | (a & cin);
endmodule

//Your code here
```

---

### Question 3/4: Adder-Subtractor

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Medium · **Portal topic tag:** Number Systems & Two's Complement

**Original link:** https://my.newtonschool.co/playground/code/dc7fehcbn80t

Design a 4-bit Adder-Subtractor using Verilog HDL. An Adder-Subtractor is a combinational circuit that performs either addition or subtraction based on a single control bit `m`. This is possible because subtraction can be rewritten as addition of the two's complement negative:  

`A − B = A + (~B) + 1`  

When `m = 0`, the circuit adds (`A + B`). When `m = 1`, the circuit subtracts (`A − B`) by inverting all bits of `B` and forcing carry-in to 1. This means the same hardware — one adder — handles both operations. That is exactly how real CPUs work.  

**How It Works**  

|  m |  Operation |  Effective Inputs |  Result |
|---|---|---|---|  
|  0 |  Addition |  A + B + 0 |  A + B |  
|  1 |  Subtraction |  A + (~B) + 1 |  A − B |  

**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  a |  Input |  4-bit |  First operand |  
|  b |  Input |  4-bit |  Second operand |  
|  m |  Input |  1-bit |  Mode select (0 = Add, 1 = Subtract) |  
|  s |  Output |  4-bit |  Result (sum or difference) |  
|  cout |  Output |  1-bit |  Carry-out |  

  
**Truth Table**

|  m |  a |  b |  s |  cout |  Operation |
|---|---|---|---|---|---|  
|  0 |  0011 |  0101 |  1000 |  0 |  3 + 5 = 8 |  
|  0 |  1111 |  0001 |  0000 |  1 |  15 + 1 = 16 (overflow) |  
|  1 |  0101 |  0011 |  0010 |  0 |  5 − 3 = 2 |  
|  1 |  0011 |  0101 |  1110 |  1 |  3 − 5 = −2 |  

  
**Requirements**

- Module name must be `adder_subtractor`
- Port names must be exactly `a`, `b`, `m`, `s`, and `cout`
- When `m = 0`, output `s` must be `a + b`
- When `m = 1`, output `s` must be `a - b` using two's complement method
- Use XOR to conditionally invert `b` based on `m`
- Use `m` as the carry-in to complete the two's complement negation

**Input:**

The input is provided via a testbench. The testbench applies a single combination of 4-bit values `a`, `b`, and control bit `m` to the `adder_subtractor` module and observes the 4-bit result `s` and carry-out `cout`.

**Output:**

For the given input combination, print the result in the following format:  

```
Time = <time> | m = <m>, a = <a>, b = <b> | s = <s>, cout = <cout>
```

Where all values are printed in binary format.

**Constraints:**

N/A

**Example:**

**Test Bench**

```
module adder_subtractor_tb;
    reg  [3:0] a;
    reg  [3:0] b;
    reg        m;
    wire [3:0] s;
    wire       cout;
    adder_subtractor uut (
        .a(a),
        .b(b),
        .m(m),
        .s(s),
        .cout(cout)
    );
    initial begin
        m = 0; a = 4'b0011; b = 4'b0101;
        #10 m = 0; a = 4'b1111; b = 4'b0001;
        #10 m = 1; a = 4'b0101; b = 4'b0011;
        #10 m = 1; a = 4'b0011; b = 4'b0101;
        #10 $finish;
    end
    initial begin
        $dumpfile("adder_subtractor_wave.vcd");
        $dumpvars(0, adder_subtractor_tb);
        $monitor("Time = %0t | m = %b, a = %b, b = %b | s = %b, cout = %b",
                  $time, m, a, b, s, cout);
    end
endmodule
```

**Output**

```
VCD info: dumpfile adder_subtractor_wave.vcd opened for output.
Time = 0  | m = 0, a = 0011, b = 0101 | s = 1000, cout = 0
Time = 10 | m = 0, a = 1111, b = 0001 | s = 0000, cout = 1
Time = 20 | m = 1, a = 0101, b = 0011 | s = 0010, cout = 0
Time = 30 | m = 1, a = 0011, b = 0101 | s = 1110, cout = 1
tb.v:21: $finish called at 40 (1s)
```

---

### Question 4/4: Sign Extender

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Hard · **Portal topic tag:** Sign Extension

**Original link:** https://my.newtonschool.co/playground/code/cw3ns2wbqiul

Design an 8-bit Sign Extender using Verilog HDL. Sign extension is the process of increasing the number of bits of a binary number while preserving its sign and value. When loading a smaller signed value into a larger register, you must replicate the Most Significant Bit (MSB) into all the new upper bits — this is called sign extension. Simply padding with zeros (zero-extension) gives the wrong answer for negative numbers.  

This module takes a 4-bit signed input `a` and sign-extends it to an 8-bit signed output `y` by replicating the MSB (`a[3]`) into the upper 4 bits.  

**The Rule**  

|  MSB (a[3]) |  Sign |  Upper 4 bits of y |  Action |
|---|---|---|---|  
|  0 |  Positive |  0000 |  Fill upper bits with 0 |  
|  1 |  Negative |  1111 |  Fill upper bits with 1 |  

  
**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  a |  Input |  4-bit |  Signed input operand |  
|  y |  Output |  8-bit |  Sign-extended output |  

  
**Truth Table**

|  a (4-bit binary) |  a (decimal) |  y (8-bit binary) |  y (decimal) |
|---|---|---|---|  
|  0101 |  +5 |  00000101 |  +5 |  
|  0111 |  +7 |  00000111 |  +7 |  
|  1101 |  −3 |  11111101 |  −3 |  
|  1000 |  −8 |  11111000 |  −8 |  

  
**Requirements**

- Module name must be `sign_extender`
- Port names must be exactly `a` and `y`
- Use a single `assign` statement with Verilog replication operator
- Output `y` must be the 8-bit sign-extended version of 4-bit input `a`
- If `a[3] = 0` (positive), upper 4 bits of `y` must be `0000`
- If `a[3] = 1` (negative), upper 4 bits of `y` must be `1111`

**Input:**

The input is provided via a testbench. The testbench applies a single 4-bit value `a` to the `sign_extender` module and observes the 8-bit output `y`.

**Output:**

For the given input, print the result in the following format:  

```
Time = <time> | a = <a> | y = <y>
```

Where all values are printed in binary format.

**Constraints:**

N/A

**Example:**

**Test Bench**

```
module sign_extender_tb;
    reg  [3:0] a;
    wire [7:0] y;
    sign_extender uut (
        .a(a),
        .y(y)
    );
    initial begin
        a = 4'b0101;
        #10 a = 4'b0111;
        #10 a = 4'b1101;
        #10 a = 4'b1000;
        #10 $finish;
    end
    initial begin
        $dumpfile("sign_extender_wave.vcd");
        $dumpvars(0, sign_extender_tb);
        $monitor("Time = %0t | a = %b | y = %b",
                  $time, a, y);
    end
endmodule
```

**Output**

```
VCD info: dumpfile sign_extender_wave.vcd opened for output.
Time = 0  | a = 0101 | y = 00000101
Time = 10 | a = 0111 | y = 00000111
Time = 20 | a = 1101 | y = 11111101
Time = 30 | a = 1000 | y = 11111000
tb.v:17: $finish called at 40 (1s)
```

---

## Topics covered

**Syllabus units:** Number Systems & Two's Complement; Combinational Building Blocks (Verilog)

- Two's complement negation (invert and add 1), Q1
- 4-bit ripple carry adder from chained full adders, Q2
- Adder-subtractor (XOR-controlled B input, carry-in = 1 for subtract), Q3
- Sign extension (8-bit → wider, replicating the sign bit), Q4
