# Lab 4 - In Class

- **Subject:** MCA - Lab - E
- **Type:** Assignment (In Class)
- **Questions:** 2
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=8xkef4u9hcxv
- Each question below has its own original link.

---

## Questions

### Question 1/2: Half Adder

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Medium · **Portal topic tag:** Half Adder

**Original link:** https://my.newtonschool.co/playground/code/5u4wato57to1

Design a Half Adder using Verilog HDL. A Half Adder is a combinational arithmetic circuit that adds two single-bit binary numbers and produces a Sum and a Carry-out. It is called “half” because it cannot accept a carry from a previous stage — it only handles two inputs with no carry-in. The Sum output is HIGH when the inputs differ, and the Carry-out is HIGH only when both inputs are HIGH.  

**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  a |  Input |  1-bit |  First operand |  
|  b |  Input |  1-bit |  Second operand |  
|  sum |  Output |  1-bit |  XOR result (a ^ b) |  
|  cout |  Output |  1-bit |  AND result (a & b) |  

  
**Truth Table**

|  a |  b |  sum |  cout |
|---|---|---|---|  
|  0 |  0 |  0 |  0 |  
|  0 |  1 |  1 |  0 |  
|  1 |  0 |  1 |  0 |  
|  1 |  1 |  0 |  1 |  

  
**Requirements**

- Module name must be `half_adder`
- Port names must be exactly `a`, `b`, `sum`, and `cout`

**Input:**

The input is provided via a testbench. The testbench applies a single combination of `a` and `b` to the `half_adder` module and observes the outputs `sum` and `cout`.

**Output:**

For the given input combination, print the result in the following format:  

```
Time = <time> | a = <a>, b = <b> | sum = <sum>, cout = <cout>
```

Where all values are printed in binary format.

**Constraints:**

N/A

**Example:**

**Test Bench**

```
module half_adder_tb;
    reg a;
    reg b;
    wire sum;
    wire cout;
    half_adder uut (
        .a(a),
        .b(b),
        .sum(sum),
        .cout(cout)
    );
    initial begin
        a = 0; b = 0;
        #10 a = 0; b = 1;
        #10 a = 1; b = 0;
        #10 a = 1; b = 1;
        #10 $finish;
    end
    initial begin
        $dumpfile("half_adder_wave.vcd");
        $dumpvars(0, a, b, sum, cout);
        $monitor("Time = %0t | a = %b, b = %b | sum = %b, cout = %b",
                  $time, a, b, sum, cout);
    end
endmodule
```

**Output**

```
VCD info: dumpfile half_adder_wave.vcd opened for output.
Time = 0  | a = 0, b = 0 | sum = 0, cout = 0
Time = 10 | a = 0, b = 1 | sum = 1, cout = 0
Time = 20 | a = 1, b = 0 | sum = 1, cout = 0
Time = 30 | a = 1, b = 1 | sum = 0, cout = 1
tb.v:19: $finish called at 40 (1s)
```

---

### Question 2/2: Full Adder

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Easy · **Portal topic tag:** Full Adder

**Original link:** https://my.newtonschool.co/playground/code/kowchamc8sd9

Design a Full Adder using Verilog HDL. A Full Adder is a combinational arithmetic circuit that adds three single-bit binary numbers — two data inputs and one carry-in from a previous stage — and produces a Sum and a Carry-out. Unlike the Half Adder, a Full Adder accepts a carry-in, which makes it suitable for chaining multiple stages together to add multi-bit binary numbers.  

**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  a |  Input |  1-bit |  First operand |  
|  b |  Input |  1-bit |  Second operand |  
|  cin |  Input |  1-bit |  Carry-in from previous stage |  
|  sum |  Output |  1-bit |  XOR result (a ^ b ^ cin) |  
|  cout |  Output |  1-bit |  Carry-out to next stage |  

  
**Truth Table**

|  a |  b |  cin |  sum |  cout |
|---|---|---|---|---|  
|  0 |  0 |  0 |  0 |  0 |  
|  0 |  0 |  1 |  1 |  0 |  
|  0 |  1 |  0 |  1 |  0 |  
|  0 |  1 |  1 |  0 |  1 |  
|  1 |  0 |  0 |  1 |  0 |  
|  1 |  0 |  1 |  0 |  1 |  
|  1 |  1 |  0 |  0 |  1 |  
|  1 |  1 |  1 |  1 |  1 |  

  
**Requirements**

- Module name must be `full_adder`
- Port names must be exactly `a`, `b`, `cin`, `sum`, and `cout`

**Input:**

The input is provided via a testbench. The testbench applies a single combination of `a`, `b`, and `cin` to the `full_adder` module and observes the outputs `sum` and `cout`.

**Output:**

For the given input combination, print the result in the following format:  

```
Time = <time> | a = <a>, b = <b>, cin = <cin> | sum = <sum>, cout = <cout>
```

Where all values are printed in binary format.

**Constraints:**

N/A

**Example:**

**Test Bench**

```
module full_adder_tb;
    reg a;
    reg b;
    reg cin;
    wire sum;
    wire cout;
    full_adder uut (
        .a(a),
        .b(b),
        .cin(cin),
        .sum(sum),
        .cout(cout)
    );
    initial begin
        a = 0; b = 0; cin = 0;
        #10 a = 0; b = 0; cin = 1;
        #10 a = 0; b = 1; cin = 0;
        #10 a = 0; b = 1; cin = 1;
        #10 a = 1; b = 0; cin = 0;
        #10 a = 1; b = 0; cin = 1;
        #10 a = 1; b = 1; cin = 0;
        #10 a = 1; b = 1; cin = 1;
        #10 $finish;
    end
    initial begin
        $dumpfile("full_adder_wave.vcd");
        $dumpvars(0, a, b, cin, sum , cout);
        $monitor("Time = %0t | a = %b, b = %b, cin = %b | sum = %b, cout = %b",
                  $time, a, b, cin, sum, cout);
    end
endmodule
```

**Output**

```
VCD info: dumpfile full_adder_wave.vcd opened for output.
Time = 0  | a = 0, b = 0, cin = 0 | sum = 0, cout = 0
Time = 10 | a = 0, b = 0, cin = 1 | sum = 1, cout = 0
Time = 20 | a = 0, b = 1, cin = 0 | sum = 1, cout = 0
Time = 30 | a = 0, b = 1, cin = 1 | sum = 0, cout = 1
Time = 40 | a = 1, b = 0, cin = 0 | sum = 1, cout = 0
Time = 50 | a = 1, b = 0, cin = 1 | sum = 0, cout = 1
Time = 60 | a = 1, b = 1, cin = 0 | sum = 0, cout = 1
Time = 70 | a = 1, b = 1, cin = 1 | sum = 1, cout = 1
tb.v:27: $finish called at 80 (1s)
```

---

## Topics covered

**Syllabus unit:** Combinational Building Blocks (Verilog)

- Half adder design (sum = A ⊕ B, carry = A·B), Q1
- Full adder design (three inputs, sum and carry-out), Q2
