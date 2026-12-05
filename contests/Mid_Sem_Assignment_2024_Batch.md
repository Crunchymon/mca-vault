# MCA | Mid Sem | Assignment | 2024 Batch

- **Subject:** MCA - E (Modern Computer Architecture)
- **Type:** Assignment contest (coding / subjective)
- **Questions:** 7
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=d0ktnrdrlntd
- Each question below has its own original link.

---

## Questions

### Question 1/7: 8-to-1 Multiplexer using Verilog

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Medium · **Portal topic tag:** 2:1 MUX

**Original link:** https://my.newtonschool.co/playground/code/zp1bbdwslsjm

Design and implement an **8-to-1 Multiplexer (8×1 MUX)** using Verilog HDL.

#### Requirements

- Module name must be `mux_8x1`
- The multiplexer must have:

   - Eight 1-bit data inputs: `i0`, `i1`, `i2`, `i3`, `i4`, `i5`, `i6`, `i7`
   - One 3-bit select input: `sel`
   - One 1-bit output: `y`

- The output `y` must reflect the input selected by `sel`.
- The design must correctly handle all select values from `3'b000` to `3'b111`.

**Input:**

**Test Bench**

```
module mux_8x1_tb1;

    reg i0, i1, i2, i3, i4, i5, i6, i7;
    reg [2:0] sel;
    wire y;

    mux_8x1 uut (
        .i0(i0),
        .i1(i1),
        .i2(i2),
        .i3(i3),
        .i4(i4),
        .i5(i5),
        .i6(i6),
        .i7(i7),
        .sel(sel),
        .y(y)
    );

    initial begin
        i0 = 0;
        i1 = 1;
        i2 = 0;
        i3 = 1;
        i4 = 1;
        i5 = 0;
        i6 = 1;
        i7 = 0;

        sel = 3'b000;

        #10 sel = 3'b001;
        #10 sel = 3'b010;
        #10 sel = 3'b011;
        #10 sel = 3'b100;
        #10 sel = 3'b101;
        #10 sel = 3'b110;
        #10 sel = 3'b111;

        #10 $finish;
    end

    initial begin
        $dumpfile("mux_8x1_tb1_wave.vcd");
        $dumpvars(1);

        #1;
        forever begin
            $display(
                "i0=%b i1=%b i2=%b i3=%b i4=%b i5=%b i6=%b i7=%b | sel=%b | y=%b",
                i0, i1, i2, i3, i4, i5, i6, i7, sel, y
            );
            #10;
        end
    end

endmodule
```

**Output:**

```
VCD info: dumpfile mux_8x1_tb1_wave.vcd opened for output.
i0=0 i1=1 i2=0 i3=1 i4=1 i5=0 i6=1 i7=0 | sel=000 | y=0
i0=0 i1=1 i2=0 i3=1 i4=1 i5=0 i6=1 i7=0 | sel=001 | y=1
i0=0 i1=1 i2=0 i3=1 i4=1 i5=0 i6=1 i7=0 | sel=010 | y=0
i0=0 i1=1 i2=0 i3=1 i4=1 i5=0 i6=1 i7=0 | sel=011 | y=1
i0=0 i1=1 i2=0 i3=1 i4=1 i5=0 i6=1 i7=0 | sel=100 | y=1
i0=0 i1=1 i2=0 i3=1 i4=1 i5=0 i6=1 i7=0 | sel=101 | y=0
i0=0 i1=1 i2=0 i3=1 i4=1 i5=0 i6=1 i7=0 | sel=110 | y=1
i0=0 i1=1 i2=0 i3=1 i4=1 i5=0 i6=1 i7=0 | sel=111 | y=0
tb.v:40: $finish called at 80 (1s)
```

**Constraints:**

N/A

**Example:**

```
N/A
```

---

### Question 2/7: 8-bit Register with Load Enable using Verilog

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Hard · **Portal topic tag:** Load Enable and Reset

**Original link:** https://my.newtonschool.co/playground/code/3jrtai44h3vk

Design and implement an **8-bit register with synchronous reset and load enable** using Verilog HDL.

#### Requirements

- Module Name should be ` register_8bit`
- The circuit must have:

   - One clock input: `clk`
   - One reset input: `reset`
   - One load enable input: `load`
   - One 8-bit data input: `data_in`
   - One 8-bit output: `data_out`

- On the rising edge of `clk`:

   - If `reset = 1`, `data_out` must become `8'b00000000`.
   - Else if `load = 1`, `data_out` must take the value of `data_in`.
   - Else, `data_out` must retain its previous value.

**Input:**

**Test Bench**

```
module register_8bit_tb1;

    reg clk;
    reg reset;
    reg load;
    reg [7:0] data_in;

    wire [7:0] data_out;

    register_8bit uut (
        .clk(clk),
        .reset(reset),
        .load(load),
        .data_in(data_in),
        .data_out(data_out)
    );

    always #5 clk = ~clk;

    initial begin
        clk = 0;
        reset = 1;
        load = 0;
        data_in = 8'b00000000;

        #10 reset = 0;

        load = 1;
        data_in = 8'b10101010;

        #10 data_in = 8'b11001100;

        #10 load = 0;
        data_in = 8'b11110000;

        #20 $finish;
    end

    initial begin
        $dumpfile("register_8bit_tb1_wave.vcd");
        $dumpvars(1);

        #1;
        forever begin
            $display(
                "reset=%b | load=%b | data_in=%b | data_out=%b",
                reset, load, data_in, data_out
            );
            #10;
        end
    end

endmodule
```

**Output:**

```
VCD info: dumpfile register_8bit_tb1_wave.vcd opened for output.
reset=1 | load=0 | data_in=00000000 | data_out=xxxxxxxx
reset=0 | load=1 | data_in=10101010 | data_out=00000000
reset=0 | load=1 | data_in=11001100 | data_out=10101010
reset=0 | load=0 | data_in=11110000 | data_out=11001100
reset=0 | load=0 | data_in=11110000 | data_out=11001100
tb.v:36: $finish called at 50 (1s)
```

**Constraints:**

N/A

**Example:**

```
N/A
```

---

### Question 3/7: Sum of First N Odd Numbers in MIPS

**Type:** Coding (MIPS (Mars 4.5)) · **Difficulty:** Hard · **Portal topic tag:** Conditional Branching

**Original link:** https://my.newtonschool.co/playground/code/5pxkt80w9ohe

Write a **MIPS assembly program** to calculate the sum of the first `N` odd numbers.

#### Requirements

- Take a positive integer `N` as input.
- Compute the sum:

```
1 + 3 + 5 + 7 + ...
```

for the first `N` odd numbers.

- Use a loop.
- Print the final sum.

**Input:**

```
5
```

**Output:**

```
25
```

**Constraints:**

N/A

**Example:**

**Input**

```
5
```

` **Calculation**

```
1 + 3 + 5 + 7 + 9
```

**Output**

```
25
```

`

**Starter code (MIPS (Mars 4.5)):**

```asm
.text
.globl main

main:
    # Read N
    li $v0, 5
    syscall
    move $t0, $v0          # t0 = N

    li $t1, 0              # t1 = count
    li $t2, 1              # t2 = current odd number
    li $t3, 0              # t3 = sum

loop:
    #Your code here

done:
    # Print sum
    li $v0, 1
    move $a0, $t3
    syscall

    # Exit
    li $v0, 10
    syscall
```

---

### Question 4/7: Print Fibonacci Series in MIPS

**Type:** Coding (MIPS (Mars 4.5)) · **Portal topic tag:** Conditional Branching

**Original link:** https://my.newtonschool.co/playground/code/mptd1l4gk199

Write a **MIPS assembly program** to print the first `N` terms of the Fibonacci series.

#### Requirements

- Take a positive integer `N` as input.
- Generate the Fibonacci sequence starting from:

```
0 1 1 2 3 5 8 ...
```

- Use a loop.
- Print the first `N` Fibonacci numbers separated by spaces.

####

**Input:**

```
7
```

**Output:**

```
0 1 1 2 3 5 8
```

**Constraints:**

N/A

**Example:**

**Input**

```
7
```

**Output**

```
0 1 1 2 3 5 8
```

**Starter code (MIPS (Mars 4.5)):**

```asm
.data
space:  .asciiz " "

.text
.globl main

main:
    # Read N
    li $v0, 5
    syscall
    move $t0, $v0          # t0 = N

    li $t1, 0              # first Fibonacci number
    li $t2, 1              # second Fibonacci number
    li $t3, 0              # count

loop:
    beq $t3, $t0, done

    # Print current Fibonacci number
    li $v0, 1
    move $a0, $t1
    syscall

    # Print space
    li $v0, 4
    la $a0, space
    syscall

    # Compute next Fibonacci number
    #Your code here

done:
    # Exit
    li $v0, 10
    syscall
```

---

### Question 5/7: Explain destructive Read in DRAM.

**Type:** Subjective Text AI · **Difficulty:** Hard · **Portal topic tag:** DRAM

**Original link:** https://my.newtonschool.co/playground/subjective/s03no4lul99y

Explain destructive Read in DRAM.

---

### Question 6/7: Explain the difference between Latch and Flip Flop?

**Type:** Subjective Text AI · **Difficulty:** Hard · **Portal topic tag:** D-Latch

**Original link:** https://my.newtonschool.co/playground/subjective/3ntftiw1qrrw

Explain the difference between Latch and Flip Flop?

---

### Question 7/7: Explain the difference between Von-Neuman and Harvard architecture

**Type:** Subjective Text AI · **Difficulty:** Hard · **Portal topic tag:** Von Neumann vs Harvard Architectures

**Original link:** https://my.newtonschool.co/playground/subjective/1z2vgtsw5k4v

Explain the difference between Von-Neuman and Harvard architecture

---

## Topics covered

**Syllabus coverage:** Mid Sem syllabus

- Combinational design in Verilog: 8-to-1 multiplexer, Q1
- Sequential design in Verilog: 8-bit register with synchronous reset and load enable, Q2
- MIPS assembly: loops and conditional branching (sum of first N odd numbers), Q3
- MIPS assembly: loops and iteration (Fibonacci series), Q4
- SRAM vs DRAM: DRAM 1T1C cell and destructive read (subjective), Q5
- Latches vs flip-flops: level vs edge triggering (subjective), Q6
- Von Neumann vs Harvard architectures (subjective), Q7
