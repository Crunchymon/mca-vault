# MCA — End Sem Question Bank

One queue of questions, most important first. We go through it **one question at a time**. Every answer is logged in [[Answer_Log]], and gaps are checked against [[Lecture_Log]].

**Where the questions come from**
- **Lecture** = the Practice / Exit Ticket slide at the end of that lecture's PDF (highest chance of appearing in the End Sem)
- **Gap** = written to close a gap seen in my lecture log or an earlier answer
- **Mine** = a question I asked while studying
- **Extra** = added by Claude to cover something the lecture slides don't ask

**Order:** follows [[MCA_Study_Priority]]. Tier 1 is the post-mid-sem syllabus (most End Sem weight), Tier 2 is high-frequency revision, Tier 3 is a quick skim.

Tick a box when the answer is logged and correct. `[~]` means answered but needs another try.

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
- [ ] **Q11** (Lecture) Set the muxes: `add $t1,$t2,$t3` · `sub $t4,$t1,$t5` · `or $t6,$t1,$t4`. Give ForwardA and ForwardB in the EX cycle of `sub` and of `or`.
- [ ] **Q12** (Lecture) Reorder to remove the stall: `lw $t0,0($s1)` · `add $t1,$t0,$s2` · `sub $t3,$s4,$s5`. Why is it legal?
- [ ] **Q13** (Lecture) Why must the forwarding unit check MEM/WB.RegWrite? Write a three-instruction program that would get a wrong answer without it.
- [x] **Q14** (Extra) What is a load-use hazard, and why does it still need 1 stall even with forwarding?
- [ ] **Q14a** (Mine) Name the three types of pipeline hazard with one line each. What is a dependency? What are RAW, WAR and WAW, and what is a load-use hazard?
- [ ] **Q14b** (Mine) In which stage does an instruction read its register values: decode or execute? What does that mean for a data hazard?
- [ ] **Q14c** (Mine) What is stalling (a bubble), and what is forwarding?
- [ ] **Q14d** (Mine) What extra hardware does forwarding need? And why does `add` pass through the MEM stage in a pipeline when it does not use memory?
- [ ] **Q14e** (Mine) Is a bubble a 5-stage instruction? Where is it created, which stages does it pass through, and how is it different from a nop?

## D. Control hazards, branch prediction, CPI & Amdahl (4.4)
*Notes: [[notes/Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction.pdf|Lecture 16 — Control Hazards & Branch Prediction]]*

- [ ] **Q15** (Lecture) Branch CPI: 25% branches, 40% taken, predict not taken. What is the CPI if the branch is decided in MEM? In ID?
- [ ] **Q16** (Lecture) Trace a counter: a 2-bit counter starts at 01. Outcomes: T T N T T T N. Mark each prediction and count the misses.
- [ ] **Q17** (Lecture) Index the BTB: 256-entry BTB, branch at PC = 0x0040003C. Which index and which tag?
- [ ] **Q18** (Lecture) Amdahl: 80% of a program parallelises. Speedup on 16 cores? The maximum possible?
- [ ] **Q19** (Extra) What is a control hazard? Why does deciding the branch earlier (ID instead of MEM) reduce the penalty?
- [ ] **Q20** (Extra) 1-bit vs 2-bit predictor: why does the 2-bit one do better on a loop branch?

## E. Cache organisation (5.2)
*Notes: [[notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf|Lecture 18 — Cache Organisation]]*

- [ ] **Q21** (Lecture) Field widths: 16 KB cache, direct-mapped (1 seat per row), 32-byte blocks, 32-bit addresses. Find the offset, index and tag widths.
- [ ] **Q22** (Lecture) Same cache, 4-way (4 seats per row), everything else the same. How many rows now? New index and tag widths?
- [ ] **Q23** (Lecture) Trace: toy cache with 4 seats. Blocks 1, 5, 1, 9, 5. Count the misses for direct-mapped, 2-way and fully associative.
- [ ] **Q24** (Lecture) Block 13 (1101) in the toy cache: give the row and the tag for all three arrangements.
- [ ] **Q25** (Lecture) 8 KB cache, 2-way, 64-byte blocks: find offset, index and tag bits.
- [ ] **Q26** (Extra) Name the three Cs of cache misses and give one line on each.

## F. Replacement, write policies & AMAT (5.3)
*Notes: [[notes/Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT.pdf|Lecture 19 — Replacement, Writes & AMAT]] · More practice: [[5.3_Replacement_Write_Policies_AMAT]]*

- [ ] **Q27** (Lecture) Replacement: trace `7 0 1 2 0 3 0 4`, fully associative, 3 slots. Count misses for FIFO, LRU and OPT.
- [ ] **Q28** (Lecture) Write policies: direct-mapped, 2 lines: R0, W0, W2, W2, R0, W1. Count hits, memory reads and memory writes for write-back + allocate and for write-through + no-allocate.
- [ ] **Q29** (Lecture) Three-level AMAT: L1 1 cycle, 3% miss; L2 8 cycles, 30% local miss; L3 30 cycles, 40% local miss; DRAM 200. Find the AMAT and the % of accesses reaching DRAM.
- [ ] **Q30** (Lecture) CPI: base CPI 1.2, 1.4 memory accesses per instruction, L1 miss 3%, penalty 80 cycles. Find the CPI. Then add an L2 (12 cycles, 20% local miss): new CPI and speedup?
- [ ] **Q31** (Mine) What does 2 GHz mean in cycles per second, and what is the cycle time? Then: hit time 2 cycles, miss rate 4%, miss penalty 60 ns at 2 GHz. AMAT in ns and in cycles?
- [ ] **Q32** (Extra) Write-through vs write-back: explain the difference, the dirty bit, and why write-back caches also have a write buffer. *(Likely subjective question.)*

## G. Virtual memory, page tables & TLB (5.4)
*Notes: [[notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf|Lecture 20 — Virtual Memory, Pages & TLB]] · My log: [[Lecture_Log#2026-12-03 — Virtual Memory and Page Tables|VM & Page Tables]], [[Lecture_Log#2026-12-03 — TLB, and the start of Multicore|TLB]]*

- [ ] **Q33** (Gap) Give the three reasons programs don't get direct access to physical memory. What exactly does the page table map to what?
- [x] **Q34** (Gap) What does TLB stand for, what does one TLB entry hold, and what happens on a TLB hit vs a TLB miss?
- [x] **Q35** (Lecture) Sizing: 36-bit virtual address, 32-bit physical address, 8 KB pages, 4-byte entries. Find the offset, VPN and PFN bits, and the page-table size.
- [x] **Q36** (Lecture) Translation: 1 KB pages. Page table: 0→4, 1→9, 2→invalid, 3→1. Translate logical addresses 1100, 2100 and 3300.
- [x] **Q37** (Lecture) TLB: TLB lookup t = 10 ns, memory access m = 80 ns, two-level page table, hit rate h = 95%. Find the EAT. What h keeps EAT ≤ 95 ns?
- [ ] **Q38** (Lecture) Page faults: m = 50 ns. Fault service 5 ms (clean victim) or 12 ms (dirty); 40% dirty. Largest fault rate p for EAT ≤ 60 ns?
- [~] **Q39** (Gap) What is a page fault? List the steps the OS takes to handle one.
- [ ] **Q39a** (Mine) What is a dirty page? Why does a dirty victim make a page fault slower than a clean one?
- [ ] **Q39b** (Mine) On a page fault, why must the page be loaded from disk? Is the OS not just giving the program empty space?
- [x] **Q40** (Mine) What is a segmentation fault, what is it for, and why is it called that?
- [x] **Q41** (Extra) Why use a multi-level page table instead of one flat table?
- [ ] **Q41a** (Mine) What are the "two levels" of a two-level page table? Is the TLB one of them? On a TLB miss, what is each memory access for?
- [ ] **Q41b** (Mine) How do we know a program uses only a small part of its virtual address space? Who knows which pages are in use, and what happens to a multi-level table if a program uses all of them?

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
*No notes PDF in the vault yet · My log: [[Lecture_Log#2026-12-03 — Parallel programs, SIMD, GPUs and TPUs|Parallel programs, SIMD, GPUs and TPUs]]*

- [x] **Q54** (Gap) What does SIMD stand for? Give an example of work it suits, and say how it differs from using multiple cores.
- [x] **Q55** (Gap) Why is a GPU good at graphics and AI training? Compare a GPU's cores with a CPU's cores.
- [x] **Q56** (Gap) What is a TPU and what is a systolic array? What is CUDA?
- [ ] **Q56a** (Mine) What does CUDA stand for, who makes it, and how does a CUDA program use the CPU and the GPU together? What is a kernel?
- [ ] **Q57** (Extra) What makes a task parallelisable? Link your answer to Amdahl's Law.

---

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

- [ ] **Q72** (Lecture) In a register file, why is the read combinational but the write synchronous?
- [ ] **Q73** (Lecture) How many states does a Moore '1011' detector need, and why one more than Mealy?
- [ ] **Q74** (Lecture) Trace the Mealy detector on input '101011'. When does the output pulse?
- [ ] **Q75** (Lecture) Design a register file with 8 registers of 16 bits. Show the write-port decoder logic (3→8). How many address bits and flip-flops?

## N. Latches, flip-flops & timing (2.1)
*Notes: [[notes/L5.pdf|L5]] · [[notes/L6.pdf|L6]]*

- [ ] **Q76** (Lecture) Why is S = R = 1 forbidden in an SR latch? What does the D latch do about it?
- [ ] **Q77** (Lecture) In one sentence, the difference between a latch and a flip-flop.
- [ ] **Q78** (Lecture) What is metastability, and why can't it be fully eliminated for asynchronous inputs?
- [ ] **Q79** (Lecture) A path has 0.28 ns delay; setup is 0.05 ns. What's the fastest safe clock frequency?

## O. Counters & shift registers (2.2)
*Notes: [[notes/L7.pdf|L7]] · [[notes/Lecture_09_MCA_Lecture_6_Counters.pdf|Counters]]*

- [ ] **Q80** (Extra) How many flip-flops does a mod-N counter need? Do it for N = 10 and N = 60.
- [ ] **Q81** (Extra) Which shift-register mode is a UART receiver, and which is a transmitter? Why?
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

---

# 🟢 Tier 3 — Quick skim

## R. SRAM vs DRAM (2.4)
*Notes: [[notes/L9.pdf|L9]] · [[notes/L10.pdf|L10]]*

- [ ] **Q90** (Lecture) List three reasons SRAM is faster than DRAM.
- [ ] **Q91** (Lecture) Why must DRAM be refreshed but SRAM need not be? What is a destructive read?
- [ ] **Q92** (Lecture) Order these by latency: L2, DRAM, registers, L1, SSD.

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
