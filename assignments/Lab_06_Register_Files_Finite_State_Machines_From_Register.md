# Register Files & Finite State Machines, From Registers to Register Files, Regist ... - In Class

- **Subject:** MCA - Lab - E
- **Type:** Assignment (In Class)
- **Questions:** 2
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=8xkef4u9hcxv
- Each question below has its own original link.

---

## Questions

### Question 1/2: Build a 4-Register 32-Bit Register File with Dual Read Ports

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Hard · **Portal topic tag:** From Registers to Register Files

**Original link:** https://my.newtonschool.co/playground/code/sat996isrjqt

Design a **4-register, 32-bit Register File** using Verilog HDL. The register file contains four 32-bit registers (`R0`–`R3`) and supports **one synchronous write port** and **two asynchronous read ports**.

- Data is written into the selected register on the **positive edge of the clock** when `we` (write enable) is HIGH.
- Two registers can be read simultaneously using independent read addresses.
- If `we` is LOW, no register should be updated.
- Assume all registers are initialized to `32'b0`.
**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  clk |  Input |  1-bit |  Clock input |  
|  we |  Input |  1-bit |  Write enable |  
|  wr_addr |  Input |  2-bit |  Write register address |  
|  wr_data |  Input |  32-bit |  Data to be written into the selected register |  
|  rd_addr1 |  Input |  2-bit |  Read address for read port 1 |  
|  rd_addr2 |  Input |  2-bit |  Read address for read port 2 |  
|  rd_data1 |  Output |  32-bit |  Data read from register selected by `rd_addr1` |  
|  rd_data2 |  Output |  32-bit |  Data read from register selected by `rd_addr2` |  

  
**Register Address Mapping**

|  Address |  Register |
|---|---|  
|  2'b00 |  R0 |  
|  2'b01 |  R1 |  
|  2'b10 |  R2 |  
|  2'b11 |  R3 |  

  
**Requirements**

- Module name must be `register_file`.
- Port names must be exactly `clk`, `we`, `wr_addr`, `wr_data`, `rd_addr1`, `rd_addr2`, `rd_data1`, and `rd_data2`.
- Implement exactly four 32-bit registers.
- Write operations must occur only on the positive edge of `clk` when `we` is HIGH.
- Read operations must be asynchronous (continuous).
- Only the register selected by `wr_addr` should be updated during a write.
- Assume all registers are initialized to `32'b0`.

**Input:**

**Test Bench**

```
module register_file_tb;
reg clk;
reg we;
reg [1:0] wr_addr;
reg [31:0] wr_data;
reg [1:0] rd_addr1;
reg [1:0] rd_addr2;
wire [31:0] rd_data1;
wire [31:0] rd_data2;

register_file uut (
    .clk(clk), .we(we), .wr_addr(wr_addr), .wr_data(wr_data),
    .rd_addr1(rd_addr1), .rd_addr2(rd_addr2),
    .rd_data1(rd_data1), .rd_data2(rd_data2)
);

always #5 clk = ~clk;

initial begin
    clk = 0; we = 0;
    wr_addr = 2'b00; wr_data = 32'hFFFFFFFF;
    rd_addr1 = 2'b00; rd_addr2 = 2'b00;
    #20;
    we = 1; wr_addr = 2'b00; wr_data = 32'h12345678;
    #10;
    we = 0; wr_data = 32'h09999999;   // attempted write while we=0 must be ignored
    #10;
    $finish;
end

initial begin
    $dumpfile("tb2_wave.vcd");
    $dumpvars(0, clk, we, wr_addr, wr_data, rd_addr1, rd_addr2, rd_data1, rd_data2);
    $monitor("Time=%0t | WE=%b | WR=%b DATA=%h | RD1=%b DATA1=%h | RD2=%b DATA2=%h",
             $time, we, wr_addr, wr_data, rd_addr1, rd_data1, rd_addr2, rd_data2);
end
endmodule
```

**Output:**

```
VCD info: dumpfile tb2_wave.vcd opened for output.
Time=0 | WE=0 | WR=00 DATA=ffffffff | RD1=00 DATA1=00000000 | RD2=00 DATA2=00000000
Time=20 | WE=1 | WR=00 DATA=12345678 | RD1=00 DATA1=00000000 | RD2=00 DATA2=00000000
Time=25 | WE=1 | WR=00 DATA=12345678 | RD1=00 DATA1=12345678 | RD2=00 DATA2=12345678
Time=30 | WE=0 | WR=00 DATA=09999999 | RD1=00 DATA1=12345678 | RD2=00 DATA2=12345678
tb.v:28: $finish called at 40 (1s)
```

**Constraints:**

N/A

**Example:**

Write all 4 registers, then read all combinations

**Test Bench**

```
module register_file_tb;
reg clk;
reg we;
reg [1:0] wr_addr;
reg [31:0] wr_data;
reg [1:0] rd_addr1;
reg [1:0] rd_addr2;
wire [31:0] rd_data1;
wire [31:0] rd_data2;

register_file uut (
    .clk(clk), .we(we), .wr_addr(wr_addr), .wr_data(wr_data),
    .rd_addr1(rd_addr1), .rd_addr2(rd_addr2),
    .rd_data1(rd_data1), .rd_data2(rd_data2)
);

always #5 clk = ~clk;

initial begin
    clk = 0; we = 0;
    wr_addr = 2'b00; wr_data = 32'h00000000;
    rd_addr1 = 2'b00; rd_addr2 = 2'b11;
    #10;
    we = 1; wr_addr = 2'b00; wr_data = 32'hAAAAAAAA;
    #10;
    wr_addr = 2'b01; wr_data = 32'hBBBBBBBB;
    #10;
    wr_addr = 2'b10; wr_data = 32'hCCCCCCCC;
    #10;
    wr_addr = 2'b11; wr_data = 32'hDDDDDDDD;
    #10;
    we = 0; rd_addr1 = 2'b00; rd_addr2 = 2'b01;
    #10;
    rd_addr1 = 2'b10; rd_addr2 = 2'b11;
    #10;
    rd_addr1 = 2'b11; rd_addr2 = 2'b00;
    #10;
    $finish;
end

initial begin
    $dumpfile("tb1_wave.vcd");
    $dumpvars(0, clk, we, wr_addr, wr_data, rd_addr1, rd_addr2, rd_data1, rd_data2);
    $monitor("Time=%0t | WE=%b | WR=%b DATA=%h | RD1=%b DATA1=%h | RD2=%b DATA2=%h",
             $time, we, wr_addr, wr_data, rd_addr1, rd_data1, rd_addr2, rd_data2);
end
endmodule
```

**Output**

```
VCD info: dumpfile tb1_wave.vcd opened for output.
Time=0 | WE=0 | WR=00 DATA=00000000 | RD1=00 DATA1=00000000 | RD2=11 DATA2=00000000
Time=10 | WE=1 | WR=00 DATA=aaaaaaaa | RD1=00 DATA1=00000000 | RD2=11 DATA2=00000000
Time=15 | WE=1 | WR=00 DATA=aaaaaaaa | RD1=00 DATA1=aaaaaaaa | RD2=11 DATA2=00000000
Time=20 | WE=1 | WR=01 DATA=bbbbbbbb | RD1=00 DATA1=aaaaaaaa | RD2=11 DATA2=00000000
Time=30 | WE=1 | WR=10 DATA=cccccccc | RD1=00 DATA1=aaaaaaaa | RD2=11 DATA2=00000000
Time=40 | WE=1 | WR=11 DATA=dddddddd | RD1=00 DATA1=aaaaaaaa | RD2=11 DATA2=00000000
Time=45 | WE=1 | WR=11 DATA=dddddddd | RD1=00 DATA1=aaaaaaaa | RD2=11 DATA2=dddddddd
Time=50 | WE=0 | WR=11 DATA=dddddddd | RD1=00 DATA1=aaaaaaaa | RD2=01 DATA2=bbbbbbbb
Time=60 | WE=0 | WR=11 DATA=dddddddd | RD1=10 DATA1=cccccccc | RD2=11 DATA2=dddddddd
Time=70 | WE=0 | WR=11 DATA=dddddddd | RD1=11 DATA1=dddddddd | RD2=00 DATA2=aaaaaaaa
tb.v:38: $finish called at 80 (1s)
```

`

**Starter code (Verilog (Icarus 13.0)):**

```verilog
module register_file (
    input clk,
    input we,
    input [1:0] wr_addr,
    input [31:0] wr_data,
    input [1:0] rd_addr1,
    input [1:0] rd_addr2,
    output [31:0] rd_data1,
    output [31:0] rd_data2
);

//Your code here

endmodule
```

---

### Question 2/2: Register File with Synchronous Reset & Hardwired Zero Register

**Type:** Coding (Verilog (Icarus 13.0)) · **Difficulty:** Hard · **Portal topic tag:** From Registers to Register Files

**Original link:** https://my.newtonschool.co/playground/code/aeix61uyf7ca

Design a 4-register, 32-bit Register File named `regfile` with one synchronous write port and two independent asynchronous (combinational) read ports. In addition to normal register storage, the file must implement two special behaviors:

1. **Synchronous reset** — when `rst` is HIGH on the rising edge of `clk`, all four registers are cleared to `32'b0`, overriding any pending write.
2. **Hardwired-zero register (R0)** — register `R0` (address `2'b00`) always behaves as constant zero:

   - Any write targeting `wr_addr == 2'b00` must be silently dropped (register 0 never actually changes).
   - Any read from address `2'b00` on either port must return `32'b0`, always — regardless of what may or may not be stored there.

**Module Interface**

|  Port |  Direction |  Width |  Description |
|---|---|---|---|  
|  clk |  Input |  1-bit |  Clock input |  
|  rst |  Input |  1-bit |  Synchronous reset (active-high) |  
|  we |  Input |  1-bit |  Write enable |  
|  wr_addr |  Input |  2-bit |  Write register address |  
|  wr_data |  Input |  32-bit |  Data to be written into the selected register |  
|  rd_addr_a |  Input |  2-bit |  Read address for read port A |  
|  rd_addr_b |  Input |  2-bit |  Read address for read port B |  
|  rd_data_a |  Output |  32-bit |  Data read from register selected by `rd_addr_a` |  
|  rd_data_b |  Output |  32-bit |  Data read from register selected by `rd_addr_b` |  

**Register Address Mapping**

|  Address |  Register |  Behavior |
|---|---|---|  
|  2'b00 |  R0 |  Hardwired zero — writes ignored, reads always return 0 |  
|  2'b01 |  R1 |  Normal read/write |  
|  2'b10 |  R2 |  Normal read/write |  
|  2'b11 |  R3 |  Normal read/write |  

**Requirements**

- Module name must be `regfile`.
- Port names must be exactly `clk`, `rst`, `we`, `wr_addr`, `wr_data`, `rd_addr_a`, `rd_addr_b`, `rd_data_a`, and `rd_data_b`.
- Implement exactly four 32-bit registers.
- On `posedge clk`, if `rst` is HIGH, all four registers must clear to `32'b0`, taking priority over any write.
- Write operations must occur only on the positive edge of `clk` when `we` is HIGH and `rst` is LOW.
- Writes targeting `wr_addr == 2'b00` must never change any register.
- Read operations must be asynchronous (continuous) on both ports.
- Reads from address `2'b00` on either port must always output `32'b0`, unconditionally.
- Only the register selected by `wr_addr` (if not `2'b00`) should be updated during a write.
- Assume all registers are initialized to `32'b0` after reset.

**Input:**

```
module regfile_tb;
reg clk, rst, we;
reg [1:0] wr_addr, rd_addr_a, rd_addr_b;
reg [31:0] wr_data;
wire [31:0] rd_data_a, rd_data_b;

regfile uut (
    .clk(clk), .rst(rst), .we(we),
    .wr_addr(wr_addr), .wr_data(wr_data),
    .rd_addr_a(rd_addr_a), .rd_addr_b(rd_addr_b),
    .rd_data_a(rd_data_a), .rd_data_b(rd_data_b)
);

always #5 clk = ~clk;

initial begin
    clk = 0; rst = 1; we = 0;
    wr_addr = 2'b00; wr_data = 32'h00000000;
    rd_addr_a = 2'b01; rd_addr_b = 2'b10;
    #10;
    rst = 0; we = 1; wr_addr = 2'b01; wr_data = 32'hAAAA1111;
    #10;
    wr_addr = 2'b10; wr_data = 32'hBBBB2222;
    #10;
    we = 0;
    #10;
    rst = 1;                   // reset again — must clear R1 & R2 back to zero
    #10;
    rst = 0;
    #10;
    $finish;
end

initial begin
    $dumpfile("regfile_tb3.vcd");
    $dumpvars(0, clk, rst, we, wr_addr, wr_data, rd_addr_a, rd_data_a, rd_addr_b, rd_data_b);
    $monitor("Time=%0t | RST=%b WE=%b | WR=%b DATA=%h | A_addr=%b A_data=%h | B_addr=%b B_data=%h",
             $time, rst, we, wr_addr, wr_data, rd_addr_a, rd_data_a, rd_addr_b, rd_data_b);
end
endmodule
```

`

**Output:**

VCD info: dumpfile regfile_tb3.vcd opened for output.
Time=0 | RST=1 WE=0 | WR=00 DATA=00000000 | A_addr=01 A_data=xxxxxxxx | B_addr=10 B_data=xxxxxxxx
Time=5 | RST=1 WE=0 | WR=00 DATA=00000000 | A_addr=01 A_data=00000000 | B_addr=10 B_data=00000000
Time=10 | RST=0 WE=1 | WR=01 DATA=aaaa1111 | A_addr=01 A_data=00000000 | B_addr=10 B_data=00000000
Time=15 | RST=0 WE=1 | WR=01 DATA=aaaa1111 | A_addr=01 A_data=aaaa1111 | B_addr=10 B_data=00000000
Time=20 | RST=0 WE=1 | WR=10 DATA=bbbb2222 | A_addr=01 A_data=aaaa1111 | B_addr=10 B_data=00000000
Time=25 | RST=0 WE=1 | WR=10 DATA=bbbb2222 | A_addr=01 A_data=aaaa1111 | B_addr=10 B_data=bbbb2222
Time=30 | RST=0 WE=0 | WR=10 DATA=bbbb2222 | A_addr=01 A_data=aaaa1111 | B_addr=10 B_data=bbbb2222
Time=40 | RST=1 WE=0 | WR=10 DATA=bbbb2222 | A_addr=01 A_data=aaaa1111 | B_addr=10 B_data=bbbb2222
Time=45 | RST=1 WE=0 | WR=10 DATA=bbbb2222 | A_addr=01 A_data=00000000 | B_addr=10 B_data=00000000
Time=50 | RST=0 WE=0 | WR=10 DATA=bbbb2222 | A_addr=01 A_data=00000000 | B_addr=10 B_data=00000000
tb.v:31: $finish called at 60 (1s)

**Constraints:**

N/A

**Example:**

#### R0 always reads zero, even mid-attack with repeated write attempts

**Testbench**

```
module regfile_tb2;
reg clk, rst, we;
reg [1:0] wr_addr, rd_addr_a, rd_addr_b;
reg [31:0] wr_data;
wire [31:0] rd_data_a, rd_data_b;

regfile uut (
    .clk(clk), .rst(rst), .we(we),
    .wr_addr(wr_addr), .wr_data(wr_data),
    .rd_addr_a(rd_addr_a), .rd_addr_b(rd_addr_b),
    .rd_data_a(rd_data_a), .rd_data_b(rd_data_b)
);

always #5 clk = ~clk;

initial begin
    clk = 0; rst = 1; we = 0;
    wr_addr = 2'b00; wr_data = 32'h00000000;
    rd_addr_a = 2'b00; rd_addr_b = 2'b00;
    #10;
    rst = 0; we = 1; wr_addr = 2'b00; wr_data = 32'hDEAD0000;  // attempt write R0
    #10;
    wr_addr = 2'b01; wr_data = 32'h12345678;                   // legit write to R1
    #10;
    wr_addr = 2'b00; wr_data = 32'hFACEFACE;                   // attempt write R0 again
    #10;
    we = 0; rd_addr_a = 2'b00; rd_addr_b = 2'b01;
    #10;
    rd_addr_a = 2'b01; rd_addr_b = 2'b00;
    #10;
    $finish;
end

initial begin
    $dumpfile("regfile_tb2.vcd");
    $dumpvars(0, clk, rst, we, wr_addr, wr_data, rd_addr_a, rd_data_a, rd_addr_b, rd_data_b);
    $monitor("Time=%0t | RST=%b WE=%b | WR=%b DATA=%h | A_addr=%b A_data=%h | B_addr=%b B_data=%h",
             $time, rst, we, wr_addr, wr_data, rd_addr_a, rd_data_a, rd_addr_b, rd_data_b);
end
endmodule
```

**Output**

```
VCD info: dumpfile regfile_tb2.vcd opened for output.
Time=0 | RST=1 WE=0 | WR=00 DATA=00000000 | A_addr=00 A_data=00000000 | B_addr=00 B_data=00000000
Time=10 | RST=0 WE=1 | WR=00 DATA=dead0000 | A_addr=00 A_data=00000000 | B_addr=00 B_data=00000000
Time=20 | RST=0 WE=1 | WR=01 DATA=12345678 | A_addr=00 A_data=00000000 | B_addr=00 B_data=00000000
Time=30 | RST=0 WE=1 | WR=00 DATA=faceface | A_addr=00 A_data=00000000 | B_addr=00 B_data=00000000
Time=40 | RST=0 WE=0 | WR=00 DATA=faceface | A_addr=00 A_data=00000000 | B_addr=01 B_data=12345678
Time=50 | RST=0 WE=0 | WR=00 DATA=faceface | A_addr=01 A_data=12345678 | B_addr=00 B_data=00000000
tb.v:31: $finish called at 60 (1s)
```

**Starter code (Verilog (Icarus 13.0)):**

```verilog
module regfile (
    input         clk,
    input         rst,
    input         we,
    input  [1:0]  wr_addr,
    input  [31:0] wr_data,
    input  [1:0]  rd_addr_a,
    input  [1:0]  rd_addr_b,
    output [31:0] rd_data_a,
    output [31:0] rd_data_b
);

//Your code here

endmodule
```

---

## Topics covered

**Syllabus unit:** Register Files & Finite State Machines (Verilog)

- Register file architecture: 1 synchronous write port, 2 asynchronous read ports, Q1, Q2
- Synchronous reset and a hardwired zero register (like MIPS $zero), Q2
