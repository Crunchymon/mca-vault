# MCA | Contest 1 | Coding + Subjective | Batch E

- **Subject:** MCA - E (Modern Computer Architecture)
- **Type:** Assignment contest (coding / subjective)
- **Questions:** 3
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=d0ktnrdrlntd
- Each question below has its own original link.

---

## Questions

### Question 1/3: 4 bit synchronous UP counter

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Hard · **Portal topic tag:** 4-bit Synchronous Up-Counter Design

**Original link:** https://my.newtonschool.co/playground/code/eza4gjcvs2lw

Design and implement a **4-bit synchronous up counter** using Verilog.

The counter must also have an **active-high synchronous reset**.

When `reset = 1`, the counter must become `0000` on the **next positive edge of the clock**.

#### Requirements

- Module name must be `sync_up_counter_4bit`.
- Inputs:

   - `clk` - clock signal.
   - `reset` - active-high synchronous reset.

- Output:

   - `count` - 4-bit counter output.

- The counter must increment by `1` on every positive edge of `clk`.
- The counter must count from `0000` to `1111.`
- Reset must be **synchronous**.
- When `reset = 1`, `count` must become `0000` only on the next positive edge of `clk`.
- While `reset = 0`, normal counting must continue.

**Input:**

**Test Bench**

```
module sync_up_counter_4bit_tb;

reg clk;
reg reset;

wire [3:0] count;

sync_up_counter_4bit uut (
    .clk(clk),
    .reset(reset),
    .count(count)
);

always #5 clk = ~clk;

initial begin
    clk = 0;
    reset = 1;

    #10;
    reset = 0;

    #170;

    $finish;
end

initial begin
    $dumpfile("sync_up_counter_4bit_wave.vcd");
    $dumpvars(0, clk, reset, count);

    #10;
    forever begin
        $display("Time=%0t | reset=%b | count=%b",
                 $time, reset, count);
        #10;
    end
end

endmodule
```

**Output:**

```
VCD info: dumpfile sync_up_counter_4bit_wave.vcd opened for output.
Time=10 | reset=0 | count=0000
Time=20 | reset=0 | count=0001
Time=30 | reset=0 | count=0010
Time=40 | reset=0 | count=0011
Time=50 | reset=0 | count=0100
Time=60 | reset=0 | count=0101
Time=70 | reset=0 | count=0110
Time=80 | reset=0 | count=0111
Time=90 | reset=0 | count=1000
Time=100 | reset=0 | count=1001
Time=110 | reset=0 | count=1010
Time=120 | reset=0 | count=1011
Time=130 | reset=0 | count=1100
Time=140 | reset=0 | count=1101
Time=150 | reset=0 | count=1110
Time=160 | reset=0 | count=1111
Time=170 | reset=0 | count=0000
tb.v:25: $finish called at 180 (1s)
Time=180 | reset=0 | count=0001
```

**Constraints:**

N/A

**Example:**

**Input**

```
count = 0101
reset = 0
```

After the next positive edge of the clock:

```
count = 0110
```

---

### Question 2/3: 4:16 Decoder

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Medium · **Portal topic tag:** n-to-2^n Decoders

**Original link:** https://my.newtonschool.co/playground/code/jm95ldtmrpx7

Design and implement a **4-to-16 decoder** using Verilog.

#### Block Diagram

![image](images/3b8e3ba5c7d74ef9a1d14326bc254fe5.png)

*(original: https://d3dyfaf3iutrxo.cloudfront.net/ckeditor_uploads/2026/09/14/3b8e3ba5c7d74ef9a1d14326bc254fe5.png)*

####  
Requirements

- Module name must be `decoder4x16`.
- Inputs:

   - `in` - 4-bit input.
   - `en` - active-high enable signal.

- Output:

   - `out` - 16-bit output.

- When `en = 1`, exactly one bit of `out` must be `1`.
- When `en = 0`, all bits of `out` must be `0`.
- The position of the HIGH bit must correspond to the value of `in`.
- All other output bits must remain `0`.
- The circuit must be purely **combinational**.
- Do not use a clock or reset signal.
- The design must not infer any latch.

**Input:**

**Test Bench**

```
module decoder4x16_tb;

reg [3:0] in;
reg en;

wire [15:0] out;

decoder4x16 uut (
    .in(in),
    .en(en),
    .out(out)
);

initial begin
    en = 1;
    in = 4'b0000;

    #10;
    in = 4'b0001;

    #10;
    in = 4'b0011;

    #10;
    in = 4'b0101;

    #10;
    in = 4'b1000;

    #10;
    in = 4'b1010;

    #10;
    in = 4'b1111;

    #10;
    en = 0;
    in = 4'b0110;

    #10;
    $finish;
end

initial begin
    $dumpfile("decoder4x16_wave.vcd");
    $dumpvars(0, in, en, out);

    #11;
    forever begin
        $display("Time=%0t | en=%b | in=%b | out=%b",
                 $time, en, in, out);
        #10;
    end
end

endmodule
```

**Output:**

```
VCD info: dumpfile decoder4x16_wave.vcd opened for output.
Time=11 | en=1 | in=0001 | out=0000000000000010
Time=21 | en=1 | in=0011 | out=0000000000001000
Time=31 | en=1 | in=0101 | out=0000000000100000
Time=41 | en=1 | in=1000 | out=0000000100000000
Time=51 | en=1 | in=1010 | out=0000010000000000
Time=61 | en=1 | in=1111 | out=1000000000000000
Time=71 | en=0 | in=0110 | out=0000000000000000
tb.v:41: $finish called at 80 (1s)
```

**Constraints:**

N/A

**Example:**

**Input:**Output:** out = 0000010000000000

---

### Question 3/3: 2's Complement Preferrance

**Type:** Subjective Text AI · **Difficulty:** Medium · **Portal topic tag:** Two's Complement

**Original link:** https://my.newtonschool.co/playground/subjective/wwu0p6dgmgwk

Why is **two's complement **preferred over sign-magnitude representation for signed integers in modern computer systems? How is it calculated?

---

## Topics covered

**Syllabus units:** Registers, Counters & Shift Registers; Combinational Building Blocks; Number Systems & Two's Complement

- 4-bit synchronous up counter with synchronous reset (Verilog), Q1
- 4-to-16 decoder (Verilog), Q2
- Two's complement vs sign-magnitude: why it's preferred and how it's computed (subjective), Q3
