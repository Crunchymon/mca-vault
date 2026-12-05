# MCA | Contest 1 | Bonus | Batch E

- **Subject:** MCA - E (Modern Computer Architecture)
- **Type:** Assignment contest (coding / subjective)
- **Questions:** 1
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=d0ktnrdrlntd
- Each question below has its own original link.

---

## Questions

### Question 1/1: Resolve the bugs in given RTL code

**Type:** Coding (Verilog (Icarus 13.0)) · **Portal topic tag:** Latches, Flip-Flops & Timing

**Original link:** https://my.newtonschool.co/playground/code/yx4myxrmw87j

Design verification engineers are provided with a partially implemented digital safe controller that accepts a serial binary password through `din`. The authorized password is `1011`. Upon successful authentication, the controller must assert unlock for one clock cycle.  
The supplied RTL contains bugs, including syntax, compilation, FSM transition, and functional logic errors.  

You are required to fix the bugs.

**Input:**

**Test Bench**

```
module digital_safe_tb;

    reg clk;
    reg reset;
    reg din;
    wire unlock;

    integer pass_count;
    integer fail_count;

    // DUT
    digital_safe uut (
        .clk(clk),
        .reset(reset),
        .din(din),
        .unlock(unlock)
    );

    // Clock: 10 ns period
    always #5 clk = ~clk;

    // Generate VCD waveform
    initial begin
        $dumpfile("digital_safe.vcd");
        $dumpvars(0, digital_safe_tb);
    end

    // Send one bit
    task send_bit(input reg bit_value);
        begin
            din = bit_value;
            @(posedge clk);
            #1;
        end
    endtask

    // Test a 4-bit code
    task test_code(
        input [3:0] code,
        input expected,
        input [127:0] test_name
    );
        begin
            $display("\nTesting: %s", test_name);

            send_bit(code[3]);
            send_bit(code[2]);
            send_bit(code[1]);
            send_bit(code[0]);

            if (unlock == expected) begin
                $display("PASS: Input = %b, Unlock = %b",
                         code, unlock);
                pass_count = pass_count + 1;
            end
            else begin
                $display("FAIL: Input = %b, Expected = %b, Got = %b",
                         code, expected, unlock);
                fail_count = fail_count + 1;
            end
        end
    endtask

    // Main test
    initial begin

        clk = 0;
        reset = 1;
        din = 0;

        pass_count = 0;
        fail_count = 0;

        // Reset
        #12;
        reset = 0;

        test_code(4'b1011, 1'b1, "Correct Password 1011");

        test_code(4'b1010, 1'b0, "Wrong Password 1010");

        test_code(4'b1111, 1'b0, "Wrong Password 1111");

        test_code(4'b0000, 1'b0, "Wrong Password 0000");

        test_code(4'b1011, 1'b1, "Correct Password Again");

        $display("\nTesting continuous stream");

        send_bit(1);
        send_bit(1);
        send_bit(0);
        send_bit(1);
        send_bit(1);

        if (unlock == 1'b1) begin
            $display("PASS: Password detected in stream");
            pass_count = pass_count + 1;
        end
        else begin
            $display("FAIL: Password not detected");
            fail_count = fail_count + 1;
        end

        $display("       TEST SUMMARY");
        $display("PASS = %0d", pass_count);
        $display("FAIL = %0d", fail_count);

        if (fail_count == 0)
            $display("ALL TESTS PASSED!");
        else
            $display("SOME TESTS FAILED!");

        #10;
        $finish;
    end

endmodule
```

**Output:**

```
VCD info: dumpfile digital_safe.vcd opened for output.

Testing: ct Password 1011
PASS: Input = 1011, Unlock = 1

Testing: ng Password 1010
PASS: Input = 1010, Unlock = 0

Testing: ng Password 1111
PASS: Input = 1111, Unlock = 0

Testing: ng Password 0000
PASS: Input = 0000, Unlock = 0

Testing: t Password Again
PASS: Input = 1011, Unlock = 1

Testing continuous stream
PASS: Password detected in stream
       TEST SUMMARY
PASS = 6
FAIL = 0
ALL TESTS PASSED!
tb.v:116: $finish called at 266 (1s)
```

**Constraints:**

N/A

**Example:**

```
N/A
```

**Starter code (Verilog (Icarus 13.0)):**

```verilog
module digital_safe (
    input clk,
    input reset,
    input din,
    output reg unlock
);

    reg [1:0] state;

    parameter IDLE = 2'b00,
              S1   = 2'b01,
              S10  = 2'b10,
              S101 = 2'b11;

    always @(posedge clk or posedge reset) begin

              if (!reset) begin
            state  <= IDLE;
            unlock <= 1'b0;
        end

        else begin

                   unlock <= 1'b0

            case (state)

                IDLE: begin

                 
                    if (din)
                        state <= S1;
                    else
                        state <= S1;
                end

                S1: begin

                                        if (din)
                        state <= S10;
                    else
                        state <= IDLE;
                end

                S10: begin

               
                    if (din
                        state <= S101;
                    else
                        state <= IDLE;
                end

                S101: begin

                    if (din) begin

                        unlock <= 1'b1;

        
                        state <= IDLE;

                    end
                    else begin

            
                        state <= S10;

                    end
                end



            endcase
        end
    end

    
endmodule
```

---

## Topics covered

**Syllabus units:** Latches, Flip-Flops & Timing; Register Files & Finite State Machines (Verilog lab skills)

- RTL debugging in Verilog: reading and fixing a sequential design, Q1
- FSM-based serial password detection (digital safe controller), Q1
- Flip-flops, clocked always blocks, reset behaviour, Q1
