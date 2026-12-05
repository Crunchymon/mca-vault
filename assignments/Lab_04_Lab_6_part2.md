# Lab 6 - In Class

- **Subject:** MCA - Lab - E
- **Type:** Assignment (In Class)
- **Questions:** 4
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=8xkef4u9hcxv
- Each question below has its own original link.

---

## Questions

### Question 1/4: Master-Slave D Flip-Flop

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Hard · **Portal topic tag:** D Flip-Flop

**Original link:** https://my.newtonschool.co/playground/code/vnagcrwqnlnp

Design a Master-Slave D Flip-Flop using Verilog HDL. A Master-Slave D Flip-Flop is built by connecting two D Latches in series with complementary enable signals. This construction is what makes the flip-flop truly **edge-triggered** — the output `q` changes only at the **falling edge** of the clock, solving the transparency problem of a single D Latch.  

**How It Works**  

|  Stage |  CLK = HIGH |  CLK = LOW (Falling Edge) |
|---|---|---|  
|  **Master Latch** |  Transparent — follows D |  Latched — captures D |  
|  **Slave Latch** |  Latched — holds Q |  Transparent — passes Q_M to Q |  

  
**Behaviour**  

|  clk |  d |  q |  Action |
|---|---|---|---|  
|  HIGH |  X |  q_prev |  Slave holds — Q unchanged while CLK is high |  
|  Falling Edge |  0 |  0 |  Capture — Q takes value of D at falling edge |  
|  Falling Edge |  1 |  1 |  Capture — Q takes value of D at falling edge |  
|  LOW |  X |  q_prev |  Hold — Q unchanged while CLK is low |  

  
**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  clk |  Input |  1-bit |  Clock signal (falling edge triggered) |  
|  d |  Input |  1-bit |  Data input |  
|  q |  Output |  1-bit |  Final output (from slave latch) |  
|  q_m |  Output |  1-bit |  Master latch output (internal visibility) |  

  
**Requirements**

- Module name must be `master_slave_dff`
- Port names must be exactly `clk`, `d`, `q`, and `q_m`
- Must instantiate two `d_latch` submodules — one master, one slave
- Master latch enable must be `clk` (transparent when CLK = HIGH)
- Slave latch enable must be `~clk` (transparent when CLK = LOW)
- Output `q` must change only on the **falling edge** of the clock
- Output `q_m` must show the master latch output for verification

**Input:**

The input is provided via a testbench. The testbench drives the clock and applies a single value of `d` to the `master_slave_dff` module, then observes both `q_m` (master output) and `q` (slave output) across one full clock cycle.

**Output:**

For the given input, print the result in the following format:  

```
Time = <time> | clk = <clk>, d = <d> | q_m = <q_m>, q = <q>
```

Where all values are printed in binary format.

**Constraints:**

N/A

**Example:**

**Test Bench**

```
module master_slave_dff_tb;
    reg clk;
    reg d;
    wire q;
    wire q_m;
    master_slave_dff uut (
        .clk(clk),
        .d(d),
        .q(q),
        .q_m(q_m)
    );
    initial clk = 0;
    always #5 clk = ~clk;
    initial begin
        d = 1;
        #20 d = 0;
        #20 d = 1;
        #20 d = 0;
        #10 $finish;
    end
    initial begin
        $dumpfile("master_slave_dff_wave.vcd");
        $dumpvars(0, clk, d, q, q_m);
        $monitor("Time = %0t | clk = %b, d = %b | q_m = %b, q = %b",
                  $time, clk, d, q_m, q);
    end
endmodule
```

**Output**

```
VCD info: dumpfile master_slave_dff_wave.vcd opened for output.
Time = 0 | clk = 0, d = 1 | q_m = x, q = x
Time = 5 | clk = 1, d = 1 | q_m = 1, q = x
Time = 10 | clk = 0, d = 1 | q_m = 1, q = 1
Time = 15 | clk = 1, d = 1 | q_m = 1, q = 1
Time = 20 | clk = 0, d = 0 | q_m = 1, q = 1
Time = 25 | clk = 1, d = 0 | q_m = 0, q = 1
Time = 30 | clk = 0, d = 0 | q_m = 0, q = 0
Time = 35 | clk = 1, d = 0 | q_m = 0, q = 0
Time = 40 | clk = 0, d = 1 | q_m = 0, q = 0
Time = 45 | clk = 1, d = 1 | q_m = 1, q = 0
Time = 50 | clk = 0, d = 1 | q_m = 1, q = 1
Time = 55 | clk = 1, d = 1 | q_m = 1, q = 1
Time = 60 | clk = 0, d = 0 | q_m = 1, q = 1
Time = 65 | clk = 1, d = 0 | q_m = 0, q = 1
tb.v:19: $finish called at 70 (1s)
Time = 70 | clk = 0, d = 0 | q_m = 0, q = 0
```

**Starter code (Verilog (Icarus 13.0)):**

```verilog
module d_latch (
    input  d,
    input  en,
    output reg q,
    output q_n
);

always @(*) begin
    if (en)
        q = d;
    else
        q = q;   
end

assign q_n = ~q;

endmodule

//Your code here
```

---

### Question 2/4: D Flip-Flop with Enable

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Medium · **Portal topic tag:** D Flip-Flop

**Original link:** https://my.newtonschool.co/playground/code/ibokt0nf2jco

Design a D Flip-Flop with Enable using Verilog HDL. A D Flip-Flop is an **edge-triggered** memory element — unlike the D Latch which is level-triggered, the D Flip-Flop captures the value of input `d` only at the **rising edge** of the clock. This makes it predictable, glitch-free, and safe for CPU pipeline design.  

This variant adds an **enable** signal `en`. When `en = 1`, the flip-flop captures `d` on the rising clock edge normally. When `en = 0`, the flip-flop ignores `d` and holds its current value — even on the clock edge. An active-high synchronous reset `rst` is also included: when `rst = 1` on the rising clock edge, `q` is forced to 0 regardless of `d` or `en`.  

**Behaviour**  

|  clk |  rst |  en |  d |  q |  Action |
|---|---|---|---|---|---|  
|  rising edge |  1 |  X |  X |  0 |  Synchronous Reset — force q = 0 |  
|  rising edge |  0 |  1 |  1 |  1 |  Capture — q captures d = 1 |  
|  rising edge |  0 |  1 |  0 |  0 |  Capture — q captures d = 0 |  
|  rising edge |  0 |  0 |  X |  q_prev |  Hold — en=0, q unchanged |  
|  no edge |  X |  X |  X |  q_prev |  Hold — no clock edge, q unchanged |  

  
**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  clk |  Input |  1-bit |  Clock signal (rising edge triggered) |  
|  rst |  Input |  1-bit |  Synchronous reset (1 = reset q to 0) |  
|  en |  Input |  1-bit |  Enable (1 = capture d, 0 = hold q) |  
|  d |  Input |  1-bit |  Data input |  
|  q |  Output |  1-bit |  Stored bit |  

  
**Requirements**

- Module name must be `dff_enable`
- Port names must be exactly `clk`, `rst`, `en`, `d`, and `q`
- Use `always @(posedge clk)` block — rising edge triggered
- Reset is synchronous — `rst` is checked only on the rising clock edge
- When `rst = 1`, force `q = 0` regardless of `en` or `d`
- When `rst = 0` and `en = 1`, capture `d` into `q`
- When `rst = 0` and `en = 0`, hold current value of `q`

**Input:**

The input is provided via a testbench. The testbench drives the clock and applies a single combination of `rst`, `en`, and `d` to the `dff_enable` module, then observes the output `q` after the rising clock edge.

**Output:**

For the given input combination, print the result in the following format:  

```
Time = <time> | clk = <clk>, rst = <rst>, en = <en>, d = <d> | q = <q>
```

Where all values are printed in binary format.

**Constraints:**

N/A

**Example:**

**Test Bench**

```
module dff_enable_tb;
    reg clk;
    reg rst;
    reg en;
    reg d;
    wire q;
    dff_enable uut (
        .clk(clk),
        .rst(rst),
        .en(en),
        .d(d),
        .q(q)
    );
    initial clk = 0;
    always #5 clk = ~clk;
    initial begin
        rst = 0; en = 1; d = 1;
        #10 rst = 0; en = 1; d = 0;
        #10 rst = 0; en = 0; d = 1;
        #10 rst = 1; en = 1; d = 1;
        #10 $finish;
    end
    initial begin
        $dumpfile("dff_enable_wave.vcd");
        $dumpvars(0, clk, rst, en, d, q);
        $monitor("Time = %0t | clk = %b, rst = %b, en = %b, d = %b | q = %b",
                  $time, clk, rst, en, d, q);
    end
endmodule
```

**Output**

```
VCD info: dumpfile dff_enable_wave.vcd opened for output.
Time = 0 | clk = 0, rst = 0, en = 1, d = 1 | q = x
Time = 5 | clk = 1, rst = 0, en = 1, d = 1 | q = 1
Time = 10 | clk = 0, rst = 0, en = 1, d = 0 | q = 1
Time = 15 | clk = 1, rst = 0, en = 1, d = 0 | q = 0
Time = 20 | clk = 0, rst = 0, en = 0, d = 1 | q = 0
Time = 25 | clk = 1, rst = 0, en = 0, d = 1 | q = 0
Time = 30 | clk = 0, rst = 1, en = 1, d = 1 | q = 0
Time = 35 | clk = 1, rst = 1, en = 1, d = 1 | q = 0
tb.v:21: $finish called at 40 (1s)
Time = 40 | clk = 0, rst = 1, en = 1, d = 1 | q = 0
```

---

### Question 3/4: 8-bit Register with Load Enable

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Easy · **Portal topic tag:** Load Enable and Reset

**Original link:** https://my.newtonschool.co/playground/code/5x62pavpbkvp

Design an 8-bit Register with Load Enable using Verilog HDL. A register is a group of D flip-flops sharing a single clock — it stores multiple bits simultaneously. This 8-bit register stores one full byte. A 2:1 MUX before each flip-flop controls whether new data is loaded or the current value is held.  

When `ld = 1` (Load), the register captures the 8-bit input `d` on the rising clock edge. When `ld = 0` (Hold), the MUX feeds `q` back to its own input — the register holds its current value indefinitely while the clock keeps ticking. This is exactly how the CPU register file WRITE ENABLE signal works.  

**Behaviour**  

|  clk |  ld |  d |  q |  Action |
|---|---|---|---|---|  
|  rising edge |  1 |  D_in |  D_in |  Load — q captures d |  
|  rising edge |  0 |  X |  q_prev |  Hold — q unchanged |  
|  no edge |  X |  X |  q_prev |  Hold — no clock edge |  

  
**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  clk |  Input |  1-bit |  Clock signal (rising edge triggered) |  
|  ld |  Input |  1-bit |  Load enable (1 = load d, 0 = hold q) |  
|  d |  Input |  8-bit |  Data input |  
|  q |  Output |  8-bit |  Stored output |  

  
**Requirements**

- Module name must be `register_8bit`
- Port names must be exactly `clk`, `ld`, `d`, and `q`
- Use `always @(posedge clk)` block — rising edge triggered
- When `ld = 1`, capture `d` into `q` on the rising clock edge
- When `ld = 0`, hold current value of `q` unchanged
- No reset — initial value of `q` is undefined until first load

**Input:**

The input is provided via a testbench. The testbench drives the clock and applies a single combination of `ld` and 8-bit `d` to the `register_8bit` module, then observes the 8-bit output `q` after the rising clock edge.

**Output:**

For the given input combination, print the result in the following format:  

```
Time = <time> | clk = <clk>, ld = <ld>, d = <d> | q = <q>
```

Where all values are printed in binary format.

**Constraints:**

N/A

**Example:**

**Test Bench**

```
module register_8bit_tb;
    reg        clk;
    reg        ld;
    reg  [7:0] d;
    wire [7:0] q;
    register_8bit uut (
        .clk(clk),
        .ld(ld),
        .d(d),
        .q(q)
    );
    initial clk = 0;
    always #5 clk = ~clk;
    initial begin
        ld = 1; d = 8'b10101010;
        #10 ld = 1; d = 8'b11001100;
        #10 ld = 0; d = 8'b11111111;
        #10 ld = 1; d = 8'b00001111;
        #10 $finish;
    end
    initial begin
        $dumpfile("register_8bit_wave.vcd");
        $dumpvars(0, clk, ld, d, q);
        $monitor("Time = %0t | clk = %b, ld = %b, d = %b | q = %b",
                  $time, clk, ld, d, q);
    end
endmodule
```

**Output**

```
VCD info: dumpfile register_8bit_wave.vcd opened for output.
Time = 0 | clk = 0, ld = 1, d = 10101010 | q = xxxxxxxx
Time = 5 | clk = 1, ld = 1, d = 10101010 | q = 10101010
Time = 10 | clk = 0, ld = 1, d = 11001100 | q = 10101010
Time = 15 | clk = 1, ld = 1, d = 11001100 | q = 11001100
Time = 20 | clk = 0, ld = 0, d = 11111111 | q = 11001100
Time = 25 | clk = 1, ld = 0, d = 11111111 | q = 11001100
Time = 30 | clk = 0, ld = 1, d = 00001111 | q = 11001100
Time = 35 | clk = 1, ld = 1, d = 00001111 | q = 00001111
tb.v:19: $finish called at 40 (1s)
Time = 40 | clk = 0, ld = 1, d = 00001111 | q = 00001111
```

---

### Question 4/4: 8-bit Register with Synchronous Reset-

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Easy · **Portal topic tag:** Load Enable and Reset

**Original link:** https://my.newtonschool.co/playground/code/9udufpdp18m8

Design an 8-bit Register with Load Enable and Synchronous Reset using Verilog HDL. This register extends the basic load-enable register by adding a synchronous reset signal `rst`. When `rst = 1` on the rising clock edge, all 8 bits of `q` are forced to `00000000` regardless of `ld` or `d`. Reset is synchronous — it only takes effect at the clock edge, not immediately. This makes it glitch-free and safe for synchronous digital designs.  

The priority order on the rising clock edge is:

1. **Reset first** — if `rst = 1`, force `q = 00000000`
2. **Load second** — if `rst = 0` and `ld = 1`, capture `d` into `q`
3. **Hold last** — if `rst = 0` and `ld = 0`, keep current `q`

**Behaviour**  

|  clk |  rst |  ld |  d |  q |  Action |
|---|---|---|---|---|---|  
|  rising edge |  1 |  X |  X |  00000000 |  Synchronous Reset — clears all bits |  
|  rising edge |  0 |  1 |  D_in |  D_in |  Load — q captures d |  
|  rising edge |  0 |  0 |  X |  q_prev |  Hold — q unchanged |  
|  no edge |  X |  X |  X |  q_prev |  Hold — no clock edge |  

  
**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  clk |  Input |  1-bit |  Clock signal (rising edge triggered) |  
|  rst |  Input |  1-bit |  Synchronous reset (1 = clear q to 00000000) |  
|  ld |  Input |  1-bit |  Load enable (1 = load d, 0 = hold q) |  
|  d |  Input |  8-bit |  Data input |  
|  q |  Output |  8-bit |  Stored output |  

  
**Requirements**

- Module name must be `register_8bit_rst`
- Port names must be exactly `clk`, `rst`, `ld`, `d`, and `q`
- Use `always @(posedge clk)` block — rising edge triggered
- Reset is synchronous — checked only on the rising clock edge, not immediately
- Reset has highest priority — overrides `ld` and `d`
- When `rst = 1`, force `q = 8'b00000000` on the rising edge
- When `rst = 0` and `ld = 1`, capture `d` into `q`
- When `rst = 0` and `ld = 0`, hold current value of `q`

**Input:**

The input is provided via a testbench. The testbench drives the clock and applies a single combination of `rst`, `ld`, and 8-bit `d` to the `register_8bit_rst` module, then observes the 8-bit output `q` after the rising clock edge.

**Output:**

For the given input combination, print the result in the following format:  

```
Time = <time> | clk = <clk>, rst = <rst>, ld = <ld>, d = <d> | q = <q>
```

Where all values are printed in binary format.

**Constraints:**

N/A

**Example:**

**Test Bench**

```
module register_8bit_rst_tb;
    reg        clk;
    reg        rst;
    reg        ld;
    reg  [7:0] d;
    wire [7:0] q;
    register_8bit_rst uut (
        .clk(clk),
        .rst(rst),
        .ld(ld),
        .d(d),
        .q(q)
    );
    initial clk = 0;
    always #5 clk = ~clk;
    initial begin
        rst = 0; ld = 1; d = 8'b10101010;
        #10 rst = 0; ld = 1; d = 8'b11001100;
        #10 rst = 0; ld = 0; d = 8'b11111111;
        #10 rst = 1; ld = 1; d = 8'b11111111;
        #10 $finish;
    end
    initial begin
        $dumpfile("register_8bit_rst_wave.vcd");
        $dumpvars(0, clk, rst, ld, d, q);
        $monitor("Time = %0t | clk = %b, rst = %b, ld = %b, d = %b | q = %b",
                  $time, clk, rst, ld, d, q);
    end
endmodule
```

**Output**

```
VCD info: dumpfile register_8bit_rst_wave.vcd opened for output.
Time = 0 | clk = 0, rst = 0, ld = 1, d = 10101010 | q = xxxxxxxx
Time = 5 | clk = 1, rst = 0, ld = 1, d = 10101010 | q = 10101010
Time = 10 | clk = 0, rst = 0, ld = 1, d = 11001100 | q = 10101010
Time = 15 | clk = 1, rst = 0, ld = 1, d = 11001100 | q = 11001100
Time = 20 | clk = 0, rst = 0, ld = 0, d = 11111111 | q = 11001100
Time = 25 | clk = 1, rst = 0, ld = 0, d = 11111111 | q = 11001100
Time = 30 | clk = 0, rst = 1, ld = 1, d = 11111111 | q = 11001100
Time = 35 | clk = 1, rst = 1, ld = 1, d = 11111111 | q = 00000000
tb.v:21: $finish called at 40 (1s)
Time = 40 | clk = 0, rst = 1, ld = 1, d = 11111111 | q = 00000000
```

---

## Topics covered

**Syllabus units:** Latches, Flip-Flops & Timing; Registers, Counters & Shift Registers (Verilog)

- Master-slave D flip-flop from two D latches, Q1
- Edge-triggered D flip-flop with enable, Q2
- 8-bit register with load enable, Q3
- 8-bit register with synchronous reset and load enable, Q4
