# Lab 6 - In Class

- **Subject:** MCA - Lab - E
- **Type:** Assignment (In Class)
- **Questions:** 1
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=8xkef4u9hcxv
- Each question below has its own original link.

---

## Questions

### Question 1/1: D Latch

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Medium · **Portal topic tag:** D-Latch

**Original link:** https://my.newtonschool.co/playground/code/hkgmv7a9rhcn

Design a D Latch using Verilog HDL. A D Latch is an improvement over the SR Latch — it eliminates the forbidden state by using a single data input `d` and an inverter, ensuring that Set and Reset can never both be active at the same time. The D Latch is a **level-triggered** memory element controlled by an enable signal `en`.  

When `en = 1` (transparent mode), the output `q` follows the input `d` in real-time — any change on `d` immediately appears on `q`. When `en = 0` (latched mode), the output `q` holds its last value and ignores any changes on `d`.  

**Behaviour**  

|  en |  d |  q |  Action |
|---|---|---|---|  
|  0 |  X |  q_prev |  Hold — q retains last value |  
|  1 |  0 |  0 |  Transparent — q follows d = 0 |  
|  1 |  1 |  1 |  Transparent — q follows d = 1 |  

  
**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  d |  Input |  1-bit |  Data input |  
|  en |  Input |  1-bit |  Enable (1 = transparent, 0 = latched) |  
|  q |  Output |  1-bit |  Stored bit |  
|  q_n |  Output |  1-bit |  Complement of q |  

  
**Requirements**

- Module name must be `d_latch`
- Port names must be exactly `d`, `en`, `q`, and `q_n`
- Use an `always @(*)` block with an `if-else` statement
- When `en = 1`, output `q` must follow input `d` immediately
- When `en = 0`, output `q` must hold its last value
- Output `q_n` must always be the complement of `q`

**Input:**

The input is provided via a testbench. The testbench applies a single combination of `en` and `d` to the `d_latch` module and observes the outputs `q` and `q_n`.

**Output:**

For the given input combination, print the result in the following format:  

```
Time = <time> | en = <en>, d = <d> | q = <q>, q_n = <q_n>
```

Where all values are printed in binary format.

**Constraints:**

N/A

**Example:**

**Test Bench**

```
module d_latch_tb;
    reg d;
    reg en;
    wire q;
    wire q_n;

    d_latch uut (
        .d(d),
        .en(en),
        .q(q),
        .q_n(q_n)
    );

    initial begin
        en = 1; d = 1;
        #10 en = 1; d = 0;
        #10 en = 0; d = 1;
        #10 en = 1; d = 1;
        #10 $finish;
    end

    initial begin
        $dumpfile("d_latch_wave.vcd");

        $dumpvars(1, d);
        $dumpvars(1, en);
        $dumpvars(1, q);
        $dumpvars(1, q_n);

        $monitor("Time = %0t | en = %b, d = %b | q = %b, q_n = %b",
                 $time, en, d, q, q_n);
    end
endmodule
```

**Output**

```
VCD info: dumpfile d_latch_wave.vcd opened for output.
Time = 0  | en = 1, d = 1 | q = 1, q_n = 0
Time = 10 | en = 1, d = 0 | q = 0, q_n = 1
Time = 20 | en = 0, d = 1 | q = 0, q_n = 1
Time = 30 | en = 1, d = 1 | q = 1, q_n = 0
tb.v:21: $finish called at 40 (1s)
```

---

## Topics covered

**Syllabus unit:** Latches, Flip-Flops & Timing (Verilog)

- D latch: level-triggered storage that removes the SR latch's forbidden state, Q1
