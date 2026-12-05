# Finite State Machines Introduction, Moore vs Mealy Machines, Sequence Detector,  ... - In Class

- **Subject:** MCA - Lab - E
- **Type:** Assignment (In Class)
- **Questions:** 2
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=8xkef4u9hcxv
- Each question below has its own original link.

---

## Questions

### Question 1/2: Moore Non-Overlapping Sequence Detector for 1011

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Medium · **Portal topic tag:** Moore vs Mealy Machines

**Original link:** https://my.newtonschool.co/playground/code/66s3x4u2or64

Design a Verilog module using a **Moore FSM** to detect the serial input sequence `1011`. The detector must use **non-overlapping detection**.

In a Moore FSM, the output depends only on the current state. Therefore, `detected` should be asserted when the FSM enters a detection state. For this question, assume `detected` goes high **one clock cycle after** the last bit of the sequence is received.

Once a sequence is detected, the FSM must return to the initial state and must not reuse bits from the previous detected sequence.

**Module Interface:**

```
module moore_nonoverlap_1011 (
    input  wire clk,
    input  wire reset,
    input  wire din,
    output reg  detected
);
```

**Input:**

**Test Bench**

```
module moore_nonoverlap_1011_tb;

reg clk;
reg reset;
reg din;

wire detected;

moore_nonoverlap_1011 uut (
    .clk(clk),
    .reset(reset),
    .din(din),
    .detected(detected)
);

always #5 clk = ~clk;

initial begin
    clk = 0;
    reset = 1;
    din = 0;

    #10;
    reset = 0;

    din = 1; #10;
    din = 0; #10;
    din = 1; #10;
    din = 1; #10;

    din = 0; #10; // detected = 1 from first 1011
    din = 1; #10;
    din = 1; #10;

    din = 0; #10; // flush cycle, no overlapping detection

    #10;
    $finish;
end

initial begin
    $dumpfile("moore_nonoverlap_1011_wave.vcd");
    $dumpvars(0, clk, reset, din, detected);

    #10;
    forever begin
        $display("Time=%0t | reset=%b | din=%b | detected=%b",
                 $time, reset, din, detected);
        #10;
    end
end

endmodule
```

**Output:**

```
VCD info: dumpfile moore_nonoverlap_1011_wave.vcd opened for output.
Time=10 | reset=0 | din=1 | detected=0
Time=20 | reset=0 | din=0 | detected=0
Time=30 | reset=0 | din=1 | detected=0
Time=40 | reset=0 | din=1 | detected=0
Time=50 | reset=0 | din=0 | detected=1
Time=60 | reset=0 | din=1 | detected=0
Time=70 | reset=0 | din=1 | detected=0
Time=80 | reset=0 | din=0 | detected=0
Time=90 | reset=0 | din=0 | detected=0
tb.v:38: $finish called at 100 (1s)
Time=100 | reset=0 | din=0 | detected=0
```

**Constraints:**

- Use a Moore FSM.
- Output must depend only on state.
- Detect the sequence `1011`.
- Do not allow overlapping sequences.
- Include a detection state where `detected = 1`.
- After the detection state, return to the initial state.
- `detected` must be high for exactly one clock cycle.
- Detection output appears one clock cycle after the final bit is sampled.
- Use active-high reset.

**Example:**

```
Input:      1 0 1 1 0 1 1
Output:     0 0 0 0 1 0 0 0
Cycle:      1 2 3 4 5 6 7
```

**Starter code (Verilog (Icarus 13.0)):**

```verilog
module moore_nonoverlap_1011 (
    input  wire clk,
    input  wire reset,
    input  wire din,
    output reg  detected
);

    //Your code here

endmodule
```

---

### Question 2/2: Moore Overlapping Sequence Detector for 1011

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Hard · **Portal topic tag:** Moore vs Mealy Machines

**Original link:** https://my.newtonschool.co/playground/code/t6xy3ruipu31

Design a Verilog module using a **Moore FSM** to detect the serial input sequence `1011`. The detector must support **overlapping sequences**.

In a Moore FSM, the output depends only on the **current state**. Therefore, `detected` should go high when the FSM enters a detection state after recognizing the full sequence.

For this question, assume `detected` becomes high **one clock cycle after** the final bit of `1011` is received.

For input:

```
1011011
```

There are two overlapping detections.

**Module Interface:**

```
module moore_overlap_1011 (
    input  wire clk,
    input  wire reset,
    input  wire din,
    output reg  detected
);
```

**Input:**

**Test Bench**

```
module moore_overlap_1011_tb;

reg clk;
reg reset;
reg din;

wire detected;

moore_overlap_1011 uut (
    .clk(clk),
    .reset(reset),
    .din(din),
    .detected(detected)
);

always #5 clk = ~clk;

initial begin
    clk = 0;
    reset = 1;
    din = 0;

    #10;
    reset = 0;

    din = 1; #10;
    din = 0; #10;
    din = 1; #10;
    din = 1; #10;

    din = 0; #10; // detected = 1 from first 1011
    din = 1; #10;
    din = 1; #10;

    din = 0; #10; // detected = 1 from second 1011, flush cycle

    #10;
    $finish;
end

initial begin
    $dumpfile("moore_overlap_1011_wave.vcd");
    $dumpvars(0, clk, reset, din, detected);

    #10;
    forever begin
        $display("Time=%0t | reset=%b | din=%b | detected=%b",
                 $time, reset, din, detected);
        #10;
    end
end

endmodule
```

**Output:**

```
VCD info: dumpfile moore_overlap_1011_wave.vcd opened for output.
Time=10 | reset=0 | din=1 | detected=0
Time=20 | reset=0 | din=0 | detected=0
Time=30 | reset=0 | din=1 | detected=0
Time=40 | reset=0 | din=1 | detected=0
Time=50 | reset=0 | din=0 | detected=1
Time=60 | reset=0 | din=1 | detected=0
Time=70 | reset=0 | din=1 | detected=0
Time=80 | reset=0 | din=0 | detected=1
Time=90 | reset=0 | din=0 | detected=0
tb.v:38: $finish called at 100 (1s)
Time=100 | reset=0 | din=0 | detected=0
```

**Constraints:**

- Use a Moore FSM.
- Output must depend only on state.
- Detect the sequence `1011.`
- Allow overlapping sequences.
- Include a detection state where `detected = 1`.
- `detected` must be high for exactly one clock cycle per detection.
- Because this is Moore-style, detection output appears one cycle after the last bit is sampled.
- Use active-high reset.

**Example:**

```
Input:      1 0 1 1 0 1 1
Output:     0 0 0 0 1 0 0 1
Cycle:      1 2 3 4 5 6 7 8
```

**Starter code (Verilog (Icarus 13.0)):**

```verilog
module moore_overlap_1011 (
    input  wire clk,
    input  wire reset,
    input  wire din,
    output reg  detected
);

  //Your code here

endmodule
```

---

## Topics covered

**Syllabus unit:** Register Files & Finite State Machines (Verilog)

- Moore FSM design for a 1011 sequence detector, Q1, Q2
- Non-overlapping vs overlapping sequence detection, Q1, Q2
