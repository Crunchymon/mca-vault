# CPU Registers Preview (PC, IR, GPR), Counters, Asynchronous (Ripple) Counters, S ... - In Class

- **Subject:** MCA - Lab - E
- **Type:** Assignment (In Class)
- **Questions:** 2
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=8xkef4u9hcxv
- Each question below has its own original link.

---

## Questions

### Question 1/2: PISO Shift Register

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Easy · **Portal topic tag:** PISO

**Original link:** https://my.newtonschool.co/playground/code/lqxtyf1yrcy6

Design a 4-bit Parallel In, Serial Out (PISO) Shift Register using Verilog HDL. A PISO shift register is the opposite of SIPO — it loads all 4 bits simultaneously in one clock cycle and then shifts them out one bit at a time on each subsequent clock cycle. This is the fundamental operation of a UART transmitter — it converts a parallel data word from the CPU into a serial bit stream that can be sent over a single wire.  

The operation is controlled by a `sh_ld` (Shift/Load) signal. When `sh_ld = 0` (Load mode), all 4 bits of `d` are loaded into the register simultaneously on the rising clock edge. When `sh_ld = 1` (Shift mode), the register shifts right by one position on each rising clock edge — `q[1]` moves to `q[0]`, `q[2]` moves to `q[1]`, `q[3]` moves to `q[2]`, and 0 is shifted into `q[3]`. The serial output `d_out` is always the LSB `q[0]`.  

**Operation Trace (loading 1011, then shifting out MSB first)**  

|  Phase |  sh_ld |  q[3] |  q[2] |  q[1] |  q[0] |  d_out |
|---|---|---|---|---|---|---|  
|  LOAD |  0 |  1 |  0 |  1 |  1 |  1 |  
|  Shift 1 |  1 |  0 |  1 |  0 |  1 |  1 |  
|  Shift 2 |  1 |  0 |  0 |  1 |  0 |  0 |  
|  Shift 3 |  1 |  0 |  0 |  0 |  1 |  1 |  
|  Shift 4 |  1 |  0 |  0 |  0 |  0 |  0 |  

  
**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  clk |  Input |  1-bit |  Clock signal (rising edge triggered) |  
|  rst |  Input |  1-bit |  Synchronous reset (1 = clear all bits to 0) |  
|  sh_ld |  Input |  1-bit |  Shift/Load control (0 = load d, 1 = shift right) |  
|  d |  Input |  4-bit |  Parallel data input (loaded when sh_ld = 0) |  
|  q |  Output |  4-bit |  Internal register state |  
|  d_out |  Output |  1-bit |  Serial output (always q[0] — LSB exits first) |  

  
**Requirements**

- Module name must be `piso`
- Port names must be exactly `clk`, `rst`, `sh_ld`, `d`, `q`, and `d_out`
- Use `always @(posedge clk)` block — rising edge triggered
- Reset is synchronous — clears all bits to `4'b0000` on rising edge
- When `sh_ld = 0`, load all 4 bits of `d` into `q` simultaneously
- When `sh_ld = 1`, shift right — `q[0] <= q[1]`, `q[1] <= q[2]`, `q[2] <= q[3]`, `q[3] <= 0`
- Serial output `d_out` must always follow `q[0]`

**Input:**

The input is provided via a testbench. The testbench drives the clock and applies `sh_ld` and 4-bit parallel data `d` to the `piso` module. First a parallel load is performed (`sh_ld = 0`), then the data is shifted out serially (`sh_ld = 1`). The serial output `d_out` and internal state `q` are observed after each rising clock edge.

**Output:**

For the given input, print the result in the following format:  

```
Time = <time> | clk = <clk>, rst = <rst>, sh_ld = <sh_ld>, d = <d> | q = <q>, d_out = <d_out>
```

Where all values are printed in binary format.

**Constraints:**

N/A

**Example:**

**Test Bench**

```
module piso_tb;
    reg        clk;
    reg        rst;
    reg        sh_ld;
    reg  [3:0] d;
    wire [3:0] q;
    wire       d_out;
    piso uut (
        .clk(clk),
        .rst(rst),
        .sh_ld(sh_ld),
        .d(d),
        .q(q),
        .d_out(d_out)
    );
    initial clk = 0;
    always #5 clk = ~clk;
    initial begin
        rst = 1; sh_ld = 0; d = 4'b0000;
        #10 rst = 0; sh_ld = 0; d = 4'b1011;
        #10 sh_ld = 1;
        #40 sh_ld = 0; d = 4'b1100;
        #10 sh_ld = 1;
        #40 $finish;
    end
    initial begin
        $dumpfile("piso_wave.vcd");
        $dumpvars(1);
        $monitor("Time = %0t | clk = %b, rst = %b, sh_ld = %b, d = %b | q = %b, d_out = %b",
                  $time, clk, rst, sh_ld, d, q, d_out);
    end
endmodule
```

**Output**

```
VCD info: dumpfile piso_wave.vcd opened for output.
Time = 0 | clk = 0, rst = 1, sh_ld = 0, d = 0000 | q = xxxx, d_out = x
Time = 5 | clk = 1, rst = 1, sh_ld = 0, d = 0000 | q = 0000, d_out = 0
Time = 10 | clk = 0, rst = 0, sh_ld = 0, d = 1011 | q = 0000, d_out = 0
Time = 15 | clk = 1, rst = 0, sh_ld = 0, d = 1011 | q = 1011, d_out = 1
Time = 20 | clk = 0, rst = 0, sh_ld = 1, d = 1011 | q = 1011, d_out = 1
Time = 25 | clk = 1, rst = 0, sh_ld = 1, d = 1011 | q = 0101, d_out = 1
Time = 30 | clk = 0, rst = 0, sh_ld = 1, d = 1011 | q = 0101, d_out = 1
Time = 35 | clk = 1, rst = 0, sh_ld = 1, d = 1011 | q = 0010, d_out = 0
Time = 40 | clk = 0, rst = 0, sh_ld = 1, d = 1011 | q = 0010, d_out = 0
Time = 45 | clk = 1, rst = 0, sh_ld = 1, d = 1011 | q = 0001, d_out = 1
Time = 50 | clk = 0, rst = 0, sh_ld = 1, d = 1011 | q = 0001, d_out = 1
Time = 55 | clk = 1, rst = 0, sh_ld = 1, d = 1011 | q = 0000, d_out = 0
Time = 60 | clk = 0, rst = 0, sh_ld = 0, d = 1100 | q = 0000, d_out = 0
Time = 65 | clk = 1, rst = 0, sh_ld = 0, d = 1100 | q = 1100, d_out = 0
Time = 70 | clk = 0, rst = 0, sh_ld = 1, d = 1100 | q = 1100, d_out = 0
Time = 75 | clk = 1, rst = 0, sh_ld = 1, d = 1100 | q = 0110, d_out = 0
Time = 80 | clk = 0, rst = 0, sh_ld = 1, d = 1100 | q = 0110, d_out = 0
Time = 85 | clk = 1, rst = 0, sh_ld = 1, d = 1100 | q = 0011, d_out = 1
Time = 90 | clk = 0, rst = 0, sh_ld = 1, d = 1100 | q = 0011, d_out = 1
Time = 95 | clk = 1, rst = 0, sh_ld = 1, d = 1100 | q = 0001, d_out = 1
Time = 100 | clk = 0, rst = 0, sh_ld = 1, d = 1100 | q = 0001, d_out = 1
Time = 105 | clk = 1, rst = 0, sh_ld = 1, d = 1100 | q = 0000, d_out = 0
tb.v:25: $finish called at 110 (1s)
Time = 110 | clk = 0, rst = 0, sh_ld = 1, d = 1100 | q = 0000, d_out = 0
```

---

### Question 2/2: SIPO Shift Register

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Hard · **Portal topic tag:** SIPO

**Original link:** https://my.newtonschool.co/playground/code/icyolkaita7j

Design a 4-bit Serial In, Parallel Out (SIPO) Shift Register using Verilog HDL. A SIPO shift register receives data one bit at a time through a serial input and presents all bits simultaneously at parallel outputs after 4 clock cycles. This is the fundamental operation of a UART receiver — it converts an incoming serial bit stream into a parallel data word that the CPU can read all at once.  

On every rising clock edge, the new serial bit `d_in` enters at `q[0]` (LSB), and all existing bits shift one position to the right — `q[0]` moves to `q[1]`, `q[1]` moves to `q[2]`, and `q[2]` moves to `q[3]`. After 4 clock cycles, the complete 4-bit word is available at `q[3:0]` simultaneously. A synchronous reset `rst` clears all bits to 0000.  

**Operation Trace (input stream: 1, 0, 1, 1)**  

|  Cycle |  d_in |  q[0] (FF0) |  q[1] (FF1) |  q[2] (FF2) |  q[3] (FF3) |
|---|---|---|---|---|---|  
|  Init |  — |  0 |  0 |  0 |  0 |  
|  1 ↑ |  1 |  1 |  0 |  0 |  0 |  
|  2 ↑ |  0 |  0 |  1 |  0 |  0 |  
|  3 ↑ |  1 |  1 |  0 |  1 |  0 |  
|  4 ↑ |  1 |  1 |  1 |  0 |  1 |  

  
**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  clk |  Input |  1-bit |  Clock signal (rising edge triggered) |  
|  rst |  Input |  1-bit |  Synchronous reset (1 = clear all bits to 0) |  
|  d_in |  Input |  1-bit |  Serial data input (one bit per cycle) |  
|  q |  Output |  4-bit |  Parallel output (all 4 bits simultaneously) |  

  
**Requirements**

- Module name must be `sipo`
- Port names must be exactly `clk`, `rst`, `d_in`, and `q`
- Use `always @(posedge clk)` block — rising edge triggered
- Reset is synchronous — clears all bits to `4'b0000` on rising edge
- On every rising edge, shift all bits right by one position
- New serial bit `d_in` enters at `q[0]` (LSB) on every clock
- After 4 cycles, the full parallel word is available at `q[3:0]`

**Input:**

The input is provided via a testbench. The testbench drives the clock and serially feeds one bit per cycle via `d_in` to the `sipo` module, then observes the 4-bit parallel output `q` after each rising clock edge.

**Output:**

For the given input, print the result in the following format:  

```
Time = <time> | clk = <clk>, rst = <rst>, d_in = <d_in> | q = <q>
```

Where all values are printed in binary format.

**Constraints:**

N/A

**Example:**

**Test Bench**

```
module sipo_tb;
    reg  clk;
    reg  rst;
    reg  d_in;
    wire [3:0] q;
    sipo uut (
        .clk(clk),
        .rst(rst),
        .d_in(d_in),
        .q(q)
    );
    initial clk = 0;
    always #5 clk = ~clk;
    initial begin
        rst = 1; d_in = 0;
        #10 rst = 0;
        d_in = 1; #10
        d_in = 0; #10
        d_in = 1; #10
        d_in = 1; #10
        rst = 1; #10
        rst = 0;
        d_in = 1; #10
        d_in = 1; #10
        d_in = 0; #10
        d_in = 1; #10
        $finish;
    end
    initial begin
        $dumpfile("sipo_wave.vcd");
        $dumpvars(1);
        $monitor("Time = %0t | clk = %b, rst = %b, d_in = %b | q = %b",
                  $time, clk, rst, d_in, q);
    end
endmodule
```

**Output**

```
VCD info: dumpfile sipo_wave.vcd opened for output.
Time = 0 | clk = 0, rst = 1, d_in = 0 | q = xxxx
Time = 5 | clk = 1, rst = 1, d_in = 0 | q = 0000
Time = 10 | clk = 0, rst = 0, d_in = 1 | q = 0000
Time = 15 | clk = 1, rst = 0, d_in = 1 | q = 0001
Time = 20 | clk = 0, rst = 0, d_in = 0 | q = 0001
Time = 25 | clk = 1, rst = 0, d_in = 0 | q = 0010
Time = 30 | clk = 0, rst = 0, d_in = 1 | q = 0010
Time = 35 | clk = 1, rst = 0, d_in = 1 | q = 0101
Time = 40 | clk = 0, rst = 0, d_in = 1 | q = 0101
Time = 45 | clk = 1, rst = 0, d_in = 1 | q = 1011
Time = 50 | clk = 0, rst = 1, d_in = 1 | q = 1011
Time = 55 | clk = 1, rst = 1, d_in = 1 | q = 0000
Time = 60 | clk = 0, rst = 0, d_in = 1 | q = 0000
Time = 65 | clk = 1, rst = 0, d_in = 1 | q = 0001
Time = 70 | clk = 0, rst = 0, d_in = 1 | q = 0001
Time = 75 | clk = 1, rst = 0, d_in = 1 | q = 0011
Time = 80 | clk = 0, rst = 0, d_in = 0 | q = 0011
Time = 85 | clk = 1, rst = 0, d_in = 0 | q = 0110
Time = 90 | clk = 0, rst = 0, d_in = 1 | q = 0110
Time = 95 | clk = 1, rst = 0, d_in = 1 | q = 1101
tb.v:27: $finish called at 100 (1s)
Time = 100 | clk = 0, rst = 0, d_in = 1 | q = 1101
```

---

## Topics covered

**Syllabus unit:** Registers, Counters & Shift Registers (Verilog)

- PISO (parallel-in, serial-out) shift register, Q1
- SIPO (serial-in, parallel-out) shift register, Q2
