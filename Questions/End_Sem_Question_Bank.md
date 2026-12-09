# MCA — End Sem Question Bank

One queue of questions, most important first. We go through it **one question at a time**. Every answer is logged in [[Answer_Log]], and gaps are checked against [[Lecture_Log]].

**Where the questions come from**
- **Lecture** = the Practice / Exit Ticket slide at the end of that lecture's PDF (highest chance of appearing in the End Sem)
- **Gap** = written to close a gap seen in my lecture log or an earlier answer
- **Mine** = a question I asked while studying
- **Extra** = added by Claude to cover something the lecture slides don't ask
- **Contest 2** = asked in the written Contest 2 of 27 Nov 2026 (the closest thing to the End Sem paper)
- **Pattern** = written to match a question type in the End Sem pattern (coding/debugging, match the following)

**Order:** Tier 0 first (the real 2026 papers and the End Sem question types), then Tier 1 (post-mid-sem syllabus), Tier 2 (high-frequency revision) and Tier 3 (quick skim), following [[MCA_Study_Priority]]. The End Sem covers **all 24 lectures and the labs**, so Tiers 2 and 3 are in the exam too.

Tick a box when the answer is logged and correct. `[~]` means answered but needs another try.

---

# 📋 End Sem 2026 — pattern and what to practise

*Source: [[syllabus/MCA_End_Sem_2026_Pattern_Syllabus.pdf|End Sem 2026 Pattern & Syllabus]] · 100 marks · 3 hours · syllabus = Lectures 1–24 + Labs 01–12*

| Section | Question type | Count | Marks | What to practise | Where in this bank |
|---|---|---|---|---|---|
| A | MCQs | 20 × 1 | 20 | Fast recall of definitions and one-step numericals | W (Contest 2 MCQs), then the short questions in every section |
| A | Puzzles | 4 × 2 | 8 | Fill-in-the-number numericals, no calculator | V (Contest 2 puzzles), Q15, Q18, Q29–Q31, Q37, Q38, Q49, Q50 |
| A | Match the Following | 3 × 4 | 12 | Term ↔ meaning tables | Y |
| B | Coding / Debugging | any 4 of 6, 5 each | 20 | Writing and fixing MIPS and Verilog by hand | X, K, L |
| C | Subjective | any 8 of 10, 5 each | 40 | Half-page explanations with a diagram or example | every question marked *(Likely subjective question.)*, plus the Gap questions |

**What the Contest 2 paper tells us**
- Both sets asked the **same 5 puzzle types**: Amdahl's Law speedup, two-level AMAT, counting LRU misses, TLB effective access time, and AMAT with clean/dirty victims. Expect the End Sem's 4 puzzles to come from these.
- The MCQs repeat a small set of ideas: pipeline throughput and speedup, stall counts (2 without forwarding, 1 for load-use), the three hazard types, the AMAT formula, tag/index/offset bits, cache and memory size from field widths, the three Cs of misses, write-back, page translation in hex, page-table sizing, TLB EAT, page fault vs segmentation fault, thrashing, LRU.
- **No calculator.** Practise the arithmetic by hand.
- Sections B and C (60 marks) were not in Contest 2. Past coding questions on the portal were **Verilog** (MUX, register with load enable, counter, decoder, debugging an FSM) and **MIPS** (sum of odd numbers, Fibonacci). Labs 09–12 add hand-assembly and iterative factorial.

---

# ⭐ Tier 0 — The real 2026 paper and the End Sem question types

## V. Contest 2 puzzles (2 marks each — same type as the End Sem puzzles)
*Papers: [[Contest_2_2026_Set_A]] · [[Contest_2_2026_Set_B]] (answers with working are at the bottom of each)*

- [x] **C2A-16** (Contest 2) An AI workload spends 80% of its execution time on matrix multiplication. A new GPU accelerates this operation by 4×. Using Amdahl's Law, calculate the overall program speedup. The overall speedup is ________.
- [x] **C2A-17** (Contest 2) A system has a 2-level cache hierarchy. L1 cache has a hit time of 2 cycles and a local miss rate of 10%. L2 cache has a hit time of 15 cycles and a local miss rate of 20%. The main memory access penalty is 200 cycles. The overall AMAT of this memory system is _______.
- [x] **C2A-18** (Contest 2) A fully associative cache has 8 cache lines and uses LRU replacement. Given the access sequence of block addresses: 1, 2, 3, 4, 5, 6, 7, 8, 1, 9, 2. Total cache misses will occur assuming an initially empty cache is ______.
- [x] **C2A-19** (Contest 2) A system has a TLB hit ratio of 95%. If the TLB search time is 10 ns and memory access time is 100 ns, the effective access time (EAT) for a single-level page table is ______ ns.
- [ ] **C2A-20** (Contest 2) A cache has a hit time of 2 ns and a miss rate of 10%. The miss penalty is 50 ns for a clean victim and 70 ns for a dirty victim due to write-back overhead. If 40% of victim pages are dirty, the AMAT is ______ ns.
- [ ] **C2B-16** (Contest 2) 60% of a program's execution time is spent in a routine that is made 5× faster by a hardware accelerator. Using Amdahl's Law, the overall speedup (rounded to two decimals) is ______.
- [x] **C2B-17** (Contest 2) A two-level cache hierarchy has an L1 hit time of 1 cycle and a local miss rate of 8%. The L2 hit time is 10 cycles with a local miss rate of 25%. Main memory access takes 120 cycles. The overall AMAT is ______ cycles.
- [ ] **C2B-18** (Contest 2) A fully associative cache has 4 lines and uses LRU replacement. For the block access sequence 1, 2, 3, 4, 1, 5, 2, 6, 3, 1, starting from an empty cache, the total number of cache misses is ______.
- [ ] **C2B-19** (Contest 2) A system has a TLB hit ratio of 98%, a TLB search time of 5 ns, and a memory access time of 50 ns, with a single-level page table. The effective access time is ______ ns.
- [x] **C2B-20** (Contest 2) A cache has a hit time of 1 ns and a miss rate of 5%. The miss penalty is 40 ns for a clean victim and 60 ns for a dirty victim. If 25% of victims are dirty, the AMAT is ______ ns.

## W. Contest 2 MCQs (1 mark each)
*Options are in the papers: [[Contest_2_2026_Set_A]] · [[Contest_2_2026_Set_B]]. In the drill, answer without looking at the options first.*

- [ ] **C2A-1** (Contest 2) Which key performance metric is significantly enhanced by introducing pipelining in a processor architecture?
- [x] **C2A-2** (Contest 2) In a five-stage pipelined processor without data forwarding, how many stall cycles are typically required to resolve a RAW data hazard between two consecutive ALU instructions?
- [ ] **C2A-3** (Contest 2) Which of the following expressions correctly represents the Average Memory Access Time (AMAT) in a memory hierarchy?
- [ ] **C2A-4** (Contest 2) Which cache mapping technique provides the maximum placement flexibility by allowing a memory block to be stored in any cache line?
- [ ] **C2A-5** (Contest 2) In a conventional five-stage pipelined processor, how many inter-stage pipeline registers are required to store intermediate data and control signals between consecutive stages?
- [ ] **C2A-6** (Contest 2) According to Amdahl's Law, if 99% of a program's execution time is perfectly parallelisable using an unlimited number of processors, what is the maximum theoretical speedup achievable?
- [ ] **C2A-7** (Contest 2) A cache memory has a hit time of 4 clock cycles, a miss rate of 5%, and a miss penalty of 200 clock cycles. Using the AMAT formula, calculate the Average Memory Access Time.
- [ ] **C2A-8** (Contest 2) In a 32-bit address architecture, a cache uses 6 bits for the Block Offset and 12 bits for the Index. How many bits are required for the Tag field?
- [ ] **C2A-9** (Contest 2) Which type of pipeline hazard occurs when a branch instruction alters the Program Counter (PC), potentially changing the normal sequence of instruction execution?
- [x] **C2A-10** (Contest 2) A direct-mapped cache uses 4 tag bits and 12 index bits. Each cache block contains 1 byte. No other information is stored for each cache block. What are the sizes of main memory and cache memory, respectively?
- [x] **C2A-11** (Contest 2) In a two-level cache hierarchy, the L1 and L2 cache access times are 1 and 8 clock cycles, respectively. The L2-to-main-memory miss penalty is 18 cycles. If the L1 miss rate is twice the L2 local miss rate and the overall Average Memory Access Time (AMAT) is 2 cycles, determine the L1 and L2 local miss rates, respectively.
- [ ] **C2A-12** (Contest 2) A paging system uses a page size of 4 KB. The page table contains the following mappings: Page 0x1 → Frame 0x3, Page 0x2 → Frame 0x8, and Page 0x5 → Frame 0x6. Translate the following virtual addresses into physical addresses: (i) 0x2F10 (ii) 0x5004
- [ ] **C2A-13** (Contest 2) A system uses 32-bit virtual addresses, 16 KB pages, and 4-byte page-table entries (PTEs). Determine the offset bits, page number bits, total page-table entries, and page-table size.
- [ ] **C2A-14** (Contest 2) A system has a TLB search time of 20 ns, memory access time of 100 ns, a single-level page table, and a TLB hit ratio of 90%. Calculate the Effective Access Time (EAT) and compare it with the access time without a TLB.
- [x] **C2A-15** (Contest 2) A program accesses a valid virtual memory page that is not currently loaded into physical memory. What occurs?
- [ ] **C2B-1** (Contest 2) For a balanced k-stage pipeline processing a very large number of instructions, the ideal speedup over a non-pipelined processor approaches:
- [ ] **C2B-2** (Contest 2) In a classic five-stage pipeline with full data forwarding, how many stall cycles are needed for a load-use hazard (an ALU instruction immediately following a load that produces its operand)?
- [x] **C2B-3** (Contest 2) Which cache write policy updates main memory only when a modified block is evicted from the cache?
- [ ] **C2B-4** (Contest 2) A miss that occurs on the very first access to a memory block is called a:
- [x] **C2B-5** (Contest 2) Increasing the associativity of a cache (keeping size and block size fixed) primarily reduces which type of miss?
- [ ] **C2B-6** (Contest 2) According to Amdahl's Law, if 95% of a program can be perfectly parallelised across an unlimited number of processors, the maximum theoretical speedup is:
- [ ] **C2B-7** (Contest 2) A cache has a hit time of 2 cycles, a miss rate of 8%, and a miss penalty of 100 cycles. The AMAT is:
- [ ] **C2B-8** (Contest 2) In a 32-bit address system, a cache uses 5 bits for the block offset and 10 bits for the index. The number of tag bits is:
- [x] **C2B-9** (Contest 2) Which hazard occurs when two instructions in the pipeline need the same hardware resource in the same clock cycle?
- [ ] **C2B-10** (Contest 2) A direct-mapped cache uses 8 tag bits and 10 index bits. Each block holds 4 bytes, and no other information (valid or dirty bits) is stored. What are the sizes of main memory and the cache, respectively?
- [x] **C2B-11** (Contest 2) A paging system uses 4 KB pages. The page table has: Page 0 → Frame 0x0, Page 1 → Frame 0x1, Page 3 → Frame 0x7, Page 5 → Frame 0x2. Translate the virtual addresses (i) 0x0C25 and (ii) 0x1405.
- [x] **C2B-12** (Contest 2) A system has 32-bit virtual addresses, 8 KB pages, and 8-byte page-table entries. Find the offset bits, page-number bits, number of page-table entries, and page-table size.
- [~] **C2B-13** (Contest 2) A system has a TLB search time of 10 ns, a memory access time of 80 ns, a single-level page table, and an 80% TLB hit ratio. Find the EAT and the access time without a TLB.
- [~] **C2B-14** (Contest 2) A system spends most of its time swapping pages in and out of memory rather than executing instructions. This condition is called:
- [x] **C2B-15** (Contest 2) Which page replacement algorithm replaces the page that has not been accessed for the longest period of time?

## X. Coding / Debugging — Section B (any 4 of 6, 5 marks each)
*Notes: [[notes/MIPS_Green_Card_Reference.pdf|MIPS Green Card]] · [[notes/Lecture_13_MIPS_Encoding_Reference.pdf|MIPS Encoding Reference]] · Past papers: [[Mid_Sem_Assignment_2024_Batch]] · [[Contest_1_Coding_Subjective_Batch_E]] · [[Contest_1_Bonus_Batch_E]]*

**MIPS**
- [~] **Q103** (Pattern) Write a MIPS program that computes n! with a loop (iterative factorial). n is in `$a0`, the result goes in `$v0`. *(Lab 12.)*
- [~] **Q104** (Pattern) Write a MIPS program for the sum of the first N odd numbers. *(Asked in the Mid Sem.)*
- [x] **Q104a** (Mine) Is `bl` or `blt` a MIPS instruction? How do you write "branch if less than" using only base MIPS instructions?
- [ ] **Q104b** (Mine) What is the difference between `mul` and `mult`? What do `mfhi` and `mflo` do?
- [ ] **Q104c** (Mine) What is a pseudo-instruction, and how is it different from a base instruction? Give two examples of each.
- [ ] **Q104d** (Mine) Write the skeleton of a full MIPS program: a `.data` section with an integer, an array and a string, and a `.text` section with `main` that exits properly.
- [ ] **Q104e** (Mine) How does a syscall work in MIPS? Which registers are used, and what do services 1, 4, 5 and 10 do?
- [~] **Q105** (Pattern) Write a MIPS program that prints the first N Fibonacci numbers. *(Asked in the Mid Sem.)*
- [~] **Q106** (Pattern) Translate to MIPS: `for (i = 0; i < n; i++) sum += a[i];` with `a` in `$s0`, `n` in `$s1`, `sum` in `$s2`.
- [x] **Q106a** (Gap) Translate to MIPS: `b[i] = a[i] + 1;` with `i` in `$t0`, base of `a` in `$s0`, base of `b` in `$s1`.
- [~] **Q107** (Pattern) Hand-assemble `addi $t0, $t1, -4` into 32-bit binary and hex. Show every field. *(Lab 11.)*
- [x] **Q108** (Pattern) Debug. This should return 1 + 2 + … + n (n in `$a0`, result in `$v0`). Find and fix the bugs.
  ```
        li   $v0, 0
        li   $t0, 1
  loop: bgt  $t0, $a0, loop
        add  $v0, $v0, $t0
        addi $t0, $t0, 1
        j    done
  done: jr   $ra
  ```
- [~] **Q108a** (Mine) What is `jr`? What does `jr $ra` do at the end of a function, and which instruction put the address in `$ra`?
- [~] **Q109** (Pattern) Write a MIPS function `square(x)` and a caller that uses `jal` and `jr $ra`. Which registers must the caller assume are destroyed?
- [x] **Q109a** (Gap) What is the difference between `lw $a0, 0($t3)` and `move $a0, $t3`? When do you use each?

**Verilog**
- [~] **Q110** (Pattern) Write an 8-to-1 multiplexer in Verilog. *(Asked in the Mid Sem.)*
- [x] **Q110a** (Gap) Write a 4-to-1 multiplexer in Verilog: module `mux_4x1`, inputs `i0`–`i3`, 2-bit `sel`, output `y`.
- [ ] **Q110b** (Mine) In Verilog, what does `always @(*)` mean, how do you read a number like `2'b0` or `8'hFF`, and what is `default` for in a `case`?
- [ ] **Q110c** (Mine) What is the difference between a combinational block and a clocked block in Verilog? Which assignment does each use?
- [ ] **Q110d** (Mine) Why is `=` wrong inside a clocked block? Show what goes wrong with two flip-flops in a row.
- [ ] **Q110e** (Mine) What are `wire` and `reg` in Verilog, and what is an `always` block for? How do you decide which type a signal is?
- [x] **Q110f** (Gap) Say `wire` or `reg` for each: (a) `y` in `assign y = a ^ b;` (b) `q` in `always @(posedge clk) q <= d;` (c) `c1`, which joins one full adder's `cout` to the next one's `cin` (d) `out` assigned in a `case` inside `always @(*)`.
- [~] **Q111** (Pattern) Write an 8-bit register with load enable and reset in Verilog. *(Asked in the Mid Sem.)*
- [x] **Q112** (Pattern) Write a 4-bit synchronous up-counter in Verilog. *(Asked in Contest 1.)*
- [~] **Q113** (Pattern) Write a 4-to-16 decoder in Verilog. *(Asked in Contest 1.)*
- [x] **Q113a** (Gap) Write a 2-to-4 decoder with an active-high enable in Verilog: module `decoder2x4`, inputs `in` (2 bits) and `en`, output `out` (4 bits).
- [~] **Q114** (Pattern) Write a 4-bit adder in Verilog from full adders. *(Lab 03.)*
- [x] **Q114a** (Gap) Given a module `half_adder(input a, input b, output sum, output carry)`, write a `full_adder` module in Verilog that is built from two half adders and an OR gate.
- [ ] **Q114b** (Mine) How do you use one Verilog module inside another? Where does the line go, and are the connected outputs `reg` or `wire`?
- [~] **Q115** (Pattern) Debug. This should be a D flip-flop with synchronous reset. Find and fix the bugs.
  ```verilog
  module dff(input clk, input rst, input d, output q);
    always @(clk) begin
      if (rst) q = 0;
      else     q = d;
    end
  endmodule
  ```
- [ ] **Q116** (Pattern) Debug the serial password lock FSM (sequence `1011`) from [[Contest_1_Bonus_Batch_E]]. List each bug and its fix.

## Y. Match the Following — Section A (3 questions, 4 marks each)
*For each one: pair every item on the left with one on the right.*

- [ ] **Q117** (Pattern) Hazards. Left: structural hazard · data hazard (RAW) · control hazard · load-use hazard. Right: needs 1 bubble even with forwarding · the next instruction is not known until a branch is decided · two instructions need the same hardware in one cycle · an instruction reads a register before an earlier one has written it.
- [x] **Q118** (Pattern) Pipeline registers. Left: IF/ID · ID/EX · EX/MEM · MEM/WB. Right: ALU result, rt value, destination register number · memory data, ALU result, destination register number · instruction and PC+4 · rs value, rt value, immediate, control bits.
- [ ] **Q119** (Pattern) Cache misses and writes. Left: compulsory miss · conflict miss · capacity miss · write-back. Right: memory is updated only when a modified block is evicted · the first ever access to a block · the cache is too small for the data in use · two blocks compete for the same row although other rows are free.
- [ ] **Q120** (Pattern) Virtual memory. Left: TLB · page fault · segmentation fault · thrashing. Right: the system spends its time swapping pages instead of running programs · a cache of recent page → frame translations · a valid page that is not in RAM is accessed · the program accesses memory it is not allowed to use.
- [x] **Q121** (Pattern) MESI. Left: Modified · Exclusive · Shared · Invalid. Right: the copy must not be used · the only copy, same as memory · other caches hold it too, same as memory · the only copy, and memory is stale.
- [ ] **Q122** (Pattern) Parallel hardware. Left: SIMD · GPU · TPU · CUDA. Right: NVIDIA's platform for running general programs on a GPU · one instruction applied to several data values at once · thousands of simple cores for independent work · a chip built around matrix multiplication with a systolic array.
- [ ] **Q123** (Pattern) Digital blocks. Left: multiplexer · decoder · D latch · D flip-flop. Right: stores a bit, changes only on the clock edge · selects one of many inputs · stores a bit, follows the input while enabled · turns an n-bit number into one of 2ⁿ lines.
- [ ] **Q124** (Pattern) Control signals. Left: RegWrite · MemtoReg · ALUSrc · RegDst. Right: chooses rd or rt as the register to write · chooses the immediate or a register as the ALU's second input · chooses memory data or the ALU result to write back · allows a register to be written.

---
# 🔴 Tier 1 — Post-mid-sem core

## A. Single-cycle datapath (4.1) — the base for pipelining
*Notes: [[notes/L14.pdf|L14]]*

- [x] **Q1** (Lecture) Explain why the single-cycle clock period is set by `lw` and not by `add`.
- [ ] **Q1a** (Mine) What is the difference between registers and data memory, and why do we need both?
- [ ] **Q1b** (Mine) What exactly happens in the write-back step? Which instructions skip it?
- [ ] **Q1c** (Mine) How does the program counter work, and how does the fetch stage add 4 to it? What changes on a branch?
- [ ] **Q1d** (Mine) Where is instruction memory: inside the CPU like the registers, or outside like RAM? Why does the datapath draw it separately from data memory?
- [x] **Q2** (Lecture) List which datapath blocks are active for `sw $t0, 8($sp)`. Justify each.
- [x] **Q3** (Extra) Fill in the control signals for `lw`, `sw`, `beq` and an R-type instruction: RegDst, ALUSrc, MemtoReg, RegWrite, MemRead, MemWrite, Branch. *(Asked in the Mid Sem bonus.)*
- [x] **Q3a** (Mine) What does the funct field of an R-type instruction do, and why is it wired to the ALU control? What is ALUOp?
- [x] **Q4** (Lecture) Sketch the datapath changes needed to add `addiu`.

## B. Pipelining — the 5-stage MIPS pipeline (4.2)
*Notes: [[notes/Lecture_17_MCA_Pipeline_Datapath_and_Registers.pdf|Pipeline Datapath & Registers]]*

- [ ] **Q5** (Extra) Name the 5 pipeline stages and say what each one does in one line.
- [ ] **Q6** (Extra) How many cycles does a 5-stage pipeline need to run 100 instructions with no stalls? What is the speedup over a single-cycle CPU if each stage takes 200 ps?
- [ ] **Q7** (Extra) What is a pipeline register and why is one needed between every two stages? Name the four.
- [ ] **Q7a** (Mine) Why do IF/ID and ID/EX carry PC+4? Why is it gone after EX?
- [ ] **Q7b** (Mine) ID/EX has no funct or shamt field. Where does the ALU control get funct from?
- [ ] **Q7c** (Mine) Why does EX/MEM carry the rt value as well as the ALU result?
- [ ] **Q8** (Extra) A program is `lw, add, sw, sub, beq`. Which instruction is in which stage during cycle 5?
- [ ] **Q9** (Extra) Why do the control bits travel with the instruction through the pipeline registers, and why do they shrink from 9 bits to 5 to 2?

## C. Data hazards & forwarding (4.3)
*Notes: [[notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf|Lecture 15 — Hazards & Forwarding]]*

- [x] **Q10** (Lecture) Count the bubbles: `lw $t0,0($t1)` · `add $t2,$t0,$t3` · `sub $t4,$t2,$t5`. How many cycles with (a) no forwarding, stalls only; (b) forwarding + hazard detection?
- [x] **Q10a** (Mine) In Q10 (a), in which cycle is `sub` fetched? What do `add` and `sub` do while they wait during a stall?
- [~] **Q11** (Lecture) Set the muxes: `add $t1,$t2,$t3` · `sub $t4,$t1,$t5` · `or $t6,$t1,$t4`. Give ForwardA and ForwardB in the EX cycle of `sub` and of `or`.
- [ ] **Q12** (Lecture) Reorder to remove the stall: `lw $t0,0($s1)` · `add $t1,$t0,$s2` · `sub $t3,$s4,$s5`. Why is it legal?
- [~] **Q13** (Lecture) Why must the forwarding unit check MEM/WB.RegWrite? Write a three-instruction program that would get a wrong answer without it.
- [ ] **Q13a** (Gap) What does the RegWrite control signal mean? Give its value (0 or 1) for `add`, `addi`, `lw`, `sw` and `beq`.
- [x] **Q14** (Extra) What is a load-use hazard, and why does it still need 1 stall even with forwarding?
- [ ] **Q14a** (Mine) Name the three types of pipeline hazard with one line each. What is a dependency? What are RAW, WAR and WAW, and what is a load-use hazard?
- [ ] **Q14b** (Mine) In which stage does an instruction read its register values: decode or execute? What does that mean for a data hazard?
- [ ] **Q14c** (Mine) What is stalling (a bubble), and what is forwarding?
- [ ] **Q14d** (Mine) What extra hardware does forwarding need? And why does `add` pass through the MEM stage in a pipeline when it does not use memory?
- [ ] **Q14e** (Mine) Is a bubble a 5-stage instruction? Where is it created, which stages does it pass through, and how is it different from a nop?
- [ ] **Q14f** (Mine) Why is a bubble drawn with only 3 stages (EX, MEM, WB)? Why are the first two cells empty?
- [ ] **Q14g** (Mine) When does the hardware decide to add a bubble? Is adding a bubble the same as stalling? Why is a bubble needed at all, instead of letting the instruction move on and wait?
- [ ] **Q14h** (Mine) What do the EX, MEM and WB stages hold in the first cycle of a program? Why can't the hardware just keep the waiting instruction in ID and let everything else run, without a bubble?

## D. Control hazards, branch prediction, CPI & Amdahl (4.4)
*Notes: [[notes/Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction.pdf|Lecture 16 — Control Hazards & Branch Prediction]]*

- [x] **Q15** (Lecture) Branch CPI: 25% branches, 40% taken, predict not taken. What is the CPI if the branch is decided in MEM? In ID?
- [x] **Q15a** (Mine) What is CPI?
- [x] **Q15b** (Gap) 20% of instructions are branches, the predictor is right 90% of the time, and the branch is decided in MEM. What is the CPI?
- [x] **Q16** (Lecture) Trace a counter: a 2-bit counter starts at 01. Outcomes: T T N T T T N. Mark each prediction and count the misses.
- [ ] **Q17** (Lecture) Index the BTB: 256-entry BTB, branch at PC = 0x0040003C. Which index and which tag?
- [x] **Q17a** (Gap) A branch target buffer has 1024 entries. A branch is at PC = 0x00400128. Find the index and the tag.
- [ ] **Q17b** (Mine) What is a branch target buffer? What does one entry hold, what are the index and tag for, and why are the last 2 bits of the PC dropped?
- [ ] **Q18** (Lecture) Amdahl: 80% of a program parallelises. Speedup on 16 cores? The maximum possible?
- [x] **Q19** (Extra) What is a control hazard? Why does deciding the branch earlier (ID instead of MEM) reduce the penalty?
- [ ] **Q20** (Extra) 1-bit vs 2-bit predictor: why does the 2-bit one do better on a loop branch?

## E. Cache organisation (5.2)
*Notes: [[notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf|Lecture 18 — Cache Organisation]]*

- [x] **Q21** (Lecture) Field widths: 16 KB cache, direct-mapped (1 seat per row), 32-byte blocks, 32-bit addresses. Find the offset, index and tag widths.
- [x] **Q22** (Lecture) Same cache, 4-way (4 seats per row), everything else the same. How many rows now? New index and tag widths?
- [x] **Q23** (Lecture) Trace: toy cache with 4 seats. Blocks 1, 5, 1, 9, 5. Count the misses for direct-mapped, 2-way and fully associative.
- [x] **Q24** (Lecture) Block 13 (1101) in the toy cache: give the row and the tag for all three arrangements.
- [ ] **Q25** (Lecture) 8 KB cache, 2-way, 64-byte blocks: find offset, index and tag bits.
- [x] **Q26** (Extra) Name the three Cs of cache misses and give one line on each.
- [ ] **Q26a** (Mine) If the CPU already has the full address, why can't it just read that memory directly? Why does a cache need blocks and slots?
- [ ] **Q26b** (Mine) A cache has 512 rows, 64-byte blocks, a 17-bit tag, a valid bit and a dirty bit. How many bits does it really store? Why is the 64 multiplied by 8?
- [ ] **Q26c** (Mine) What does one row of a cache actually store? Of the tag, index and offset, which are stored and which are not?
- [x] **Q26d** (Gap) A direct-mapped cache has 256 rows and 32-byte blocks, with 32-bit addresses. Each row also stores a valid bit and a dirty bit. How many bits does the cache store in total?

## F. Replacement, write policies & AMAT (5.3)
*Notes: [[notes/Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT.pdf|Lecture 19 — Replacement, Writes & AMAT]] · More practice: [[5.3_Replacement_Write_Policies_AMAT]]*

- [ ] **Q27** (Lecture) Replacement: trace `7 0 1 2 0 3 0 4`, fully associative, 3 slots. Count misses for FIFO, LRU and OPT.
- [~] **Q28** (Lecture) Write policies: direct-mapped, 2 lines: R0, W0, W2, W2, R0, W1. Count hits, memory reads and memory writes for write-back + allocate and for write-through + no-allocate.
- [ ] **Q28a** (Mine) On a write miss, what is the difference between write-allocate and no-write-allocate? Which write policy is each usually paired with?
- [ ] **Q28b** (Gap) A cache uses write-back and write-allocate. The CPU writes to block 5, which is not in the cache. Say what happens, step by step. When does main memory get the new value?
- [ ] **Q28c** (Mine) What is the difference between write-back and write-allocate? Why does a cache need one policy of each kind, and why are there no such policies for reads?
- [ ] **Q29** (Lecture) Three-level AMAT: L1 1 cycle, 3% miss; L2 8 cycles, 30% local miss; L3 30 cycles, 40% local miss; DRAM 200. Find the AMAT and the % of accesses reaching DRAM.
- [ ] **Q30** (Lecture) CPI: base CPI 1.2, 1.4 memory accesses per instruction, L1 miss 3%, penalty 80 cycles. Find the CPI. Then add an L2 (12 cycles, 20% local miss): new CPI and speedup?
- [ ] **Q31** (Mine) What does 2 GHz mean in cycles per second, and what is the cycle time? Then: hit time 2 cycles, miss rate 4%, miss penalty 60 ns at 2 GHz. AMAT in ns and in cycles?
- [ ] **Q32** (Extra) Write-through vs write-back: explain the difference, the dirty bit, and why write-back caches also have a write buffer. *(Likely subjective question.)*
- [ ] **Q27a** (Mine) What is a victim in a cache? What is a dirty victim, and why does it cost more?
- [ ] **Q27b** (Mine) What is pseudo-LRU, and why do real chips use it in place of exact LRU?
- [ ] **Q27c** (Mine) Hit time 2 ns, miss rate 10%. Miss penalty is 50 ns for a clean victim and 70 ns for a dirty victim; 40% of victims are dirty. Find the AMAT.

## G. Virtual memory, page tables & TLB (5.4)
*Notes: [[notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf|Lecture 20 — Virtual Memory, Pages & TLB]] · My log: [[Lecture_Log#2026-12-03 — Virtual Memory and Page Tables|VM & Page Tables]], [[Lecture_Log#2026-12-03 — TLB, and the start of Multicore|TLB]]*

- [ ] **Q33** (Gap) Give the three reasons programs don't get direct access to physical memory. What exactly does the page table map to what?
- [x] **Q34** (Gap) What does TLB stand for, what does one TLB entry hold, and what happens on a TLB hit vs a TLB miss?
- [x] **Q35** (Lecture) Sizing: 36-bit virtual address, 32-bit physical address, 8 KB pages, 4-byte entries. Find the offset, VPN and PFN bits, and the page-table size.
- [x] **Q36** (Lecture) Translation: 1 KB pages. Page table: 0→4, 1→9, 2→invalid, 3→1. Translate logical addresses 1100, 2100 and 3300.
- [x] **Q37** (Lecture) TLB: TLB lookup t = 10 ns, memory access m = 80 ns, two-level page table, hit rate h = 95%. Find the EAT. What h keeps EAT ≤ 95 ns?
- [ ] **Q38** (Lecture) Page faults: m = 50 ns. Fault service 5 ms (clean victim) or 12 ms (dirty); 40% dirty. Largest fault rate p for EAT ≤ 60 ns?
- [x] **Q39** (Gap) What is a page fault? List the steps the OS takes to handle one.
- [ ] **Q39a** (Mine) What is a dirty page? Why does a dirty victim make a page fault slower than a clean one?
- [ ] **Q39b** (Mine) On a page fault, why must the page be loaded from disk? Is the OS not just giving the program empty space?
- [x] **Q40** (Mine) What is a segmentation fault, what is it for, and why is it called that?
- [x] **Q41** (Extra) Why use a multi-level page table instead of one flat table?
- [ ] **Q41a** (Mine) What are the "two levels" of a two-level page table? Is the TLB one of them? On a TLB miss, what is each memory access for?
- [ ] **Q41b** (Mine) How do we know a program uses only a small part of its virtual address space? Who knows which pages are in use, and what happens to a multi-level table if a program uses all of them?
- [ ] **Q41c** (Mine) How are pages, frames and cache blocks related? Which system does each belong to, and how many 64-byte blocks fit in a 4 KB frame?
- [ ] **Q41d** (Mine) A system uses 32-bit virtual addresses, 16 KB pages and 4-byte page-table entries. Find the offset bits, page number bits, number of page-table entries and page-table size.
- [ ] **Q41e** (Mine) Page size is 4 KB. Page 0x1 → Frame 0x3, Page 0x2 → Frame 0x8, Page 0x5 → Frame 0x6. Translate the virtual addresses 0x2F10 and 0x5004 into physical addresses.

## H. Memory wall & locality (5.1)
*Notes: [[notes/Lecture_20_MCA_Lecture_17_Memory_Wall.pdf|Lecture 17 — Memory Wall]]*

- [ ] **Q42** (Lecture) AMAT: L1 hit time 2 cycles, 90% hit rate, DRAM 150 cycles. AMAT? What hit rate is needed for AMAT = 5?
- [ ] **Q43** (Lecture) Line math: a loop reads a `double` array (8 bytes each) in order. With 64-byte lines, what is the hit rate?
- [ ] **Q44** (Lecture) Why does summing a 2-D array column by column run so much slower than row by row in C? Use the words line, miss and stride.
- [ ] **Q45** (Lecture) Cycles to time: a DDR4-2666 module (1333 MHz clock) is sold as CL19. What is CL in nanoseconds? Compare with DDR4-3200 CL16.
- [ ] **Q46** (Extra) Temporal vs spatial locality: define each and give one code example of each.

## I. Power wall, multicore & MESI (6.1–6.2)
*Notes: [[notes/Lecture_24_MCA_Lecture_21_Power_Wall_Multicore_MESI.pdf|Lecture 21]] · [[notes/Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II.pdf|Lecture 21 (II)]] · My log: [[Lecture_Log#2026-12-03 — TLB, and the start of Multicore|start of Multicore]]*

- [x] **Q47** (Lecture) MESI trace: both caches start I. Steps: Core 1 reads X, Core 1 writes X, Core 0 reads X, Core 0 writes X. Give both states after each step.
- [x] **Q48** (Lecture) Which MESI state means memory holds an old value? Which state lets a core write with no bus message at all?
- [x] **Q49** (Lecture) Power: a core runs at 3 GHz and 1.0 V and uses 60 W. To reach 3.6 GHz it needs 1.2 V. What is its new power?
- [x] **Q50** (Lecture) Cores vs clock: instead, use two cores, each at 75% of the original voltage and clock. Total power compared with one full core? Total work?
- [x] **Q51** (Gap) State Moore's Law and Dennard scaling precisely. What exactly stopped working, and what is the "power wall"?
- [~] **Q52** (Gap) What is the cache coherence problem? Explain it with two cores and one variable. What do the four letters of MESI stand for?
- [ ] **Q52a** (Mine) Why does MESI send an "invalidate" message instead of sending the new value itself to the other cores?
- [ ] **Q52b** (Mine) When a cache line is Modified and memory is stale, who updates memory, and when?
- [ ] **Q53** (Extra) Why did the industry move to multicore? *(Likely subjective question.)*

## J. Parallel programs, SIMD, GPUs & accelerators (6.3)
*Notes: [[notes/Lecture_25_MCA_Lecture_23_Parallelism_Simplified.pdf|Lecture 23 deck]] · My log: [[Lecture_Log#2026-12-03 — Parallel programs, SIMD, GPUs and TPUs|Parallel programs, SIMD, GPUs and TPUs]]*

- [x] **Q54** (Gap) What does SIMD stand for? Give an example of work it suits, and say how it differs from using multiple cores.
- [x] **Q55** (Gap) Why is a GPU good at graphics and AI training? Compare a GPU's cores with a CPU's cores.
- [x] **Q56** (Gap) What is a TPU and what is a systolic array? What is CUDA?
- [ ] **Q56a** (Mine) What does CUDA stand for, who makes it, and how does a CUDA program use the CPU and the GPU together? What is a kernel?
- [ ] **Q57** (Extra) What makes a task parallelisable? Link your answer to Amdahl's Law.

## J2. Synchronisation, ILP, heterogeneous computing & security (Lectures 22–24)
*Notes: [[notes/Lecture_25_MCA_Lecture_23_Parallelism_Simplified.pdf|Lecture 23 deck]] (ILP, SIMD, GPU, TPU), [[notes/Lecture_26_MCA_Lecture_24_Real_Chips_Security_Synthesis_Whats_Next.pdf|Lecture 24 deck]] (heterogeneous computing, wrap-up). Added 2026-12-07. The portal has no deck for syllabus L22 (Memory Consistency, Atomics & Synchronisation), and the L24 deck does not explain Spectre or Meltdown, so Q125–Q128 and Q132 rest on standard definitions.*

- [~] **Q125** (Extra) What is a race condition? Show it with two cores both running `count = count + 1`.
- [~] **Q126** (Extra) What is an atomic operation? What does compare-and-swap do?
- [~] **Q127** (Extra) What is a lock (mutex)? What is a deadlock?
- [~] **Q128** (Extra) What is a memory consistency model? What does sequential consistency promise?
- [~] **Q129** (Extra) What is instruction-level parallelism (ILP)? What do superscalar and out-of-order execution add to a simple pipeline?
- [~] **Q130** (Extra) SIMD vs SIMT: what is the difference, and which one does a GPU use?
- [~] **Q131** (Extra) What is heterogeneous computing? Give two examples of mixing different kinds of processors.
- [~] **Q132** (Extra) What are Spectre and Meltdown? Which CPU feature do they exploit, and what do they leak?
- [ ] **Q133** (Contest 2) What is thrashing, and what causes it?

---
- [ ] **Q134** (Extra) A 2-wide superscalar core runs: `1: a = b + c`, `2: d = a + 1`, `3: e = f + g`, `4: h = d + e`. How many ticks does it take, and which instructions share a tick? *(Lecture 23 quick check)*
- [ ] **Q135** (Extra) What does out-of-order execution do? Why do cores that can start 6–8 instructions per tick manage only about 2 on real programs?
- [ ] **Q135a** (Mine) If cores can run independent instructions together, why isn't software simply written that way? What can the hardware know that the compiler cannot?
- [ ] **Q136** (Extra) How many AVX instructions (8 numbers each) does it take to add two arrays of 1,000 numbers? *(Lecture 23 quick check)*
- [ ] **Q137** (Extra) What is a warp? In one warp, half the threads take a path of 10 ticks and the other half a path of 6 ticks. How long does the warp take, and why? *(Lecture 23 quick check)*
- [ ] **Q138** (Extra) A = [[2, 0], [1, 3]], B = [[1, 4], [2, 1]]. Work out C = A × B. Which cell of a 2×2 systolic array finishes last? *(Lecture 23 quick check)*
- [ ] **Q139** (Extra) Which of the four tricks (ILP, SIMD, GPU, TPU) suits each job: (a) a game drawing a 4K screen, (b) a Python script, (c) face unlock, (d) turning up a song's volume? *(Lecture 23 quick check)*
- [ ] **Q140** (Extra) What is big.LITTLE? Why can a program move between a big core and a LITTLE core? Who decides which core a thread runs on?
- [ ] **Q141** (Extra) What is unified memory, and what cost does it remove compared with a PC that has separate CPU RAM and GPU RAM?

# 🟠 Tier 2 — High-frequency pre-mid-sem revision

## K. C-to-MIPS translation (3.4) — highest marks of any topic
*Notes: [[notes/L13.pdf|L13]] · More practice: [[3.3-3.4_MIPS_ISA_and_Assembly]]*

- [ ] **Q58** (Lecture) Translate `if (a == b) c = 1; else c = 0;` to MIPS. Show your labels.
- [ ] **Q59** (Lecture) Translate `int sum(int n){int s=0; for(i=1;i<=n;i++) s+=i; return s;}` to MIPS.
- [ ] **Q60** (Lecture) Translate a recursive factorial to MIPS with a proper stack frame (save `$ra` and `$a0`).
- [ ] **Q61** (Lecture) Where are function arguments passed? Where are return values placed?
- [ ] **Q62** (Lecture) What exactly does `jal` do, in two steps?
- [ ] **Q63** (Lecture) Why must a non-leaf function save `$ra`, but a leaf function need not?
- [ ] **Q64** (Extra) Write a MIPS program that prints the first N Fibonacci numbers. *(Asked in Lab 10 and the Mid Sem coding round.)*

## L. MIPS registers & instruction formats (3.3)
*Notes: [[notes/L12.pdf|L12]] · [[notes/MIPS_Green_Card_Reference.pdf|Green Card]]*

- [x] **Q65** (Lecture) Decode `0x012A4020` to MIPS assembly. Show every field and the final mnemonic.
- [ ] **Q66** (Lecture) Convert `lw $t1, 16($sp)` into 32-bit binary, then to hex. Show the fields.
- [ ] **Q67** (Lecture) Which fields does the R-format have, in order?
- [ ] **Q67a** (Mine) Give the field layout of the I-format and the J-format. Why is the immediate 16 bits, and how does the datapath turn it into 32 bits?
- [ ] **Q67b** (Mine) What do rs, rt and rd stand for? Which field holds the destination in an R-type instruction, and which in `lw`?
- [ ] **Q67c** (Mine) What is the shamt field in an R-type instruction? Which instructions use it, and why is it 5 bits?
- [ ] **Q68** (Lecture) Explain the difference between `$t` registers and `$s` registers in the calling convention.
- [ ] **Q69** (Lecture) What value does `$zero` always hold, and what happens if you write to it?
- [ ] **Q70** (Mine) What is an operand? What are PC-relative and pseudo-direct addressing, and which instructions use each?
- [ ] **Q70a** (Mine) In a J-type instruction, what are the bits after the 6-bit opcode, how many are there, and how do they become a full 32-bit address?
- [ ] **Q70b** (Mine) What does `jal` do, and how is it different from `j`? Which register does it use, and how does a function return?
- [ ] **Q71** (Mine) Decode `0x8FA90010` into assembly. *(Still open in the 3.3–3.4 file.)*

## M. Register files & FSMs (2.3)
*Notes: [[notes/L8.pdf|L8]]*

- [~] **Q72** (Lecture) In a register file, why is the read combinational but the write synchronous?
- [ ] **Q73** (Lecture) How many states does a Moore '1011' detector need, and why one more than Mealy?
- [ ] **Q74** (Lecture) Trace the Mealy detector on input '101011'. When does the output pulse?
- [ ] **Q75** (Lecture) Design a register file with 8 registers of 16 bits. Show the write-port decoder logic (3→8). How many address bits and flip-flops?

## N. Latches, flip-flops & timing (2.1)
*Notes: [[notes/L5.pdf|L5]] · [[notes/L6.pdf|L6]]*

- [x] **Q76** (Lecture) Why is S = R = 1 forbidden in an SR latch? What does the D latch do about it?
- [x] **Q77** (Lecture) In one sentence, the difference between a latch and a flip-flop.
- [x] **Q77a** (Gap) A D latch's enable and a D flip-flop's clock are wired to the same clock. D changes twice while the clock is high. What does each output do?
- [x] **Q78** (Lecture) What is metastability, and why can't it be fully eliminated for asynchronous inputs?
- [ ] **Q78a** (Mine) A metastable flip-flop holds some voltage. Why can't the circuit just read it as a 0 or a 1?
- [ ] **Q78b** (Mine) What exactly is a synchroniser, and why does it help?
- [ ] **Q78c** (Mine) In a master-slave flip-flop the master is closed while the slave is open. So how can a change in D at the clock edge cause a problem?
- [x] **Q79** (Lecture) A path has 0.28 ns delay; setup is 0.05 ns. What's the fastest safe clock frequency?
- [x] **Q79a** (Gap) The logic between two flip-flops takes 1.8 ns and the setup time is 0.2 ns. What is the minimum clock period and the maximum clock frequency?

## O. Counters & shift registers (2.2)
*Notes: [[notes/L7.pdf|L7]] · [[notes/Lecture_09_MCA_Lecture_6_Counters.pdf|Counters]]*

- [x] **Q80** (Extra) How many flip-flops does a mod-N counter need? Do it for N = 10 and N = 60.
- [~] **Q81** (Extra) Which shift-register mode is a UART receiver, and which is a transmitter? Why?
- [x] **Q81a** (Gap) How many clock pulses does it take to load an 8-bit value into a SIPO register, and how many into a PIPO register? Why?
- [x] **Q81b** (Gap) A 4-bit shift register holds 0000. New bits enter at the left and everything shifts one place right per clock. The serial input is 1, 1, 0, 1 over four clocks. What does it hold after each clock?
- [ ] **Q82** (Extra) Write Verilog for a register with load enable and synchronous reset.

## P. Number systems & two's complement (1.4)
*Notes: [[notes/L4.pdf|L4]]*

- [ ] **Q83** (Lecture) Convert −45 to 8-bit two's complement.
- [ ] **Q84** (Lecture) Compute 0110 + 1100 in 4-bit two's complement. Did overflow occur?
- [ ] **Q85** (Lecture) Convert 0xB7 to binary and to a signed 8-bit decimal value.
- [ ] **Q86** (Extra) Why is two's complement used instead of sign-magnitude? *(Subjective in Contest 1.)*

## Q. MUX, decoders & adders (1.3)
*Notes: [[notes/L3.pdf|L3]]*

- [ ] **Q87** (Lecture) Implement a 4:1 MUX using only 2:1 MUXes. How many 2:1 MUXes does an N:1 MUX need?
- [ ] **Q88** (Lecture) Use a 4:1 MUX to implement F(A,B,C) = Σm(1,3,5,6).
- [ ] **Q89** (Lecture) A 3-to-8 decoder: how many AND gates does it use, and what does each compute?
- [ ] **Q89a** (Mine) A full adder is built from two half adders. Why are the two carry outputs joined with an OR gate?

---

# 🟢 Tier 3 — Quick skim

## R. SRAM vs DRAM (2.4)
*Notes: [[notes/L9.pdf|L9]] · [[notes/L10.pdf|L10]]*

- [ ] **Q90** (Lecture) List three reasons SRAM is faster than DRAM.
- [ ] **Q91** (Lecture) Why must DRAM be refreshed but SRAM need not be? What is a destructive read?
- [ ] **Q92** (Lecture) Order these by latency: L2, DRAM, registers, L1, SSD.
- [ ] **Q92a** (Mine) Is the cache built from SRAM or DRAM? What about main memory, and why?

## S. Von Neumann vs Harvard (3.1)
*Notes: [[notes/Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard.pdf|Lecture 9]]*

- [ ] **Q93** (Lecture) In one sentence, state the Von Neumann bottleneck.
- [ ] **Q94** (Lecture) Why can a Harvard machine fetch an instruction and a data word in the same cycle?
- [ ] **Q95** (Lecture) How does an x86 chip's split L1 cache reflect Harvard thinking?

## T. CISC vs RISC (3.2)
*Notes: [[notes/L11.pdf|L11]]*

- [ ] **Q96** (Lecture) Name the two hallmarks of RISC (instruction length + memory access).
- [ ] **Q97** (Lecture) What are micro-ops, and why does x86 use them?
- [ ] **Q98** (Lecture) List 3 reasons RISC is friendlier to pipelining.

## U. Boolean algebra & K-maps (1.1–1.2)
*Notes: [[notes/L0.pdf|L0]] · [[notes/L1.pdf|L1]]*

- [ ] **Q99** (Lecture) Minimise F(A,B,C,D) = Σm(0,2,5,7,8,10,13,15) using a K-map.
- [ ] **Q100** (Lecture) Apply DeMorgan to ~(A·B + C).
- [ ] **Q101** (Lecture) Build a 2-input OR gate using only NAND gates.
- [ ] **Q102** (Lecture) Simplify A·(A + B) and name the law.
