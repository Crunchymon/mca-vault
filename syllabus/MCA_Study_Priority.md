# MCA — Study Priority List (for the End Sem)

> **Update, 2026-12-07:** the official End Sem pattern is out: [[syllabus/MCA_End_Sem_2026_Pattern_Syllabus.pdf|Pattern & Syllabus]]. 100 marks: 20 MCQs (20), 4 puzzles (8), 3 match-the-following (12), coding/debugging any 4 of 6 (20), subjective any 8 of 10 (40). The syllabus is all 24 lectures plus the labs, so pre-mid-sem topics are examined too, mainly through coding/debugging (MIPS and Verilog). The written Contest 2 papers are in [[Contest_2_2026_Set_A]] and [[Contest_2_2026_Set_B]]. The drill order in [[End_Sem_Question_Bank]] now starts with these.

Built from every question on the portal: 114 questions across 9 revision quizzes, 7 contests and 11 assignments. Read it alongside [[MCA_Topic_Map]]. Every section number (e.g. [[MCA_Topic_Map#4.3 Pipeline Hazards — Data Hazards & Forwarding|4.3]]) links to that sub-topic's concept list, notes and practice files.

**Assumptions**
- You're already comfortable with the pre-mid-sem syllabus (Topics 1–3 and [[MCA_Topic_Map#4.1 Fetch-Decode-Execute & the Single-Cycle MIPS Datapath|4.1]]), so it's treated as **revision**.
- Post-mid-sem topics ([[MCA_Topic_Map#4.2 Introduction to Pipelining — the 5-Stage MIPS Pipeline|4.2]] onward) carry **more weight in the End Sem**, which is 40% of the grade, so they come first.

---

## 1. What the data shows

### Questions per sub-topic (all portal questions so far)

| Sub-topic | Questions | XP (marks proxy) | Question types |
|---|---|---|---|
| [[MCA_Topic_Map#3.4 C-to-MIPS Translation — Control Flow, Loops & Functions\|3.4]] C-to-MIPS (loops, arrays, functions) | 13 | 374 | 10 coding, 3 MCQ |
| [[MCA_Topic_Map#2.3 Register Files & Finite State Machines\|2.3]] Register files & FSMs | 15 | 295+ | 9 MCQ, 6 coding |
| [[MCA_Topic_Map#2.2 Registers, Counters & Shift Registers\|2.2]] Registers, counters, shift registers | 14 | 262 | 9 MCQ, 5 coding |
| [[MCA_Topic_Map#2.1 Latches, Flip-Flops & Timing\|2.1]] Latches, flip-flops, timing | 14 | 196 | 9 MCQ, 3 coding, 2 subjective |
| [[MCA_Topic_Map#1.3 Combinational Building Blocks\|1.3]] MUX, decoders, adders | 18 | 176 | 13 MCQ, 5 coding |
| [[MCA_Topic_Map#1.4 Number Systems & Two's Complement\|1.4]] Number systems & two's complement | 17 | 152 | 13 MCQ, 3 coding, 1 subjective |
| [[MCA_Topic_Map#2.4 SRAM vs DRAM & the Memory Stack\|2.4]] SRAM vs DRAM | 2 | 82 | 1 MCQ, 1 subjective |
| [[MCA_Topic_Map#3.1 Von Neumann vs Harvard Architectures\|3.1]] Von Neumann vs Harvard | 1 | 80 | 1 subjective |
| [[MCA_Topic_Map#1.2 Logic Minimisation & Universal Gates\|1.2]] K-maps, DeMorgan, universal gates | 15 | 28 | 15 MCQ (cheap, frequent) |
| [[MCA_Topic_Map#3.3 MIPS32 & RISC-V — Registers and Instruction Formats\|3.3]] MIPS instruction formats | 2–3 | ~10 | MCQ, match-the-column |
| [[MCA_Topic_Map#4.1 Fetch-Decode-Execute & the Single-Cycle MIPS Datapath\|4.1]] Single-cycle datapath | 1–2 | ~7 | control-signal fill-in (Mid Sem bonus) |
| [[MCA_Topic_Map#5.3 Replacement, Write Policies & Multi-Level AMAT\|5.3]] / [[MCA_Topic_Map#5.4 Virtual Memory — Pages, Page Tables & TLBs\|5.4]] AMAT + TLB | 2 | 6 | numerical fill-in (Contest 2 bonus) |
| [[MCA_Topic_Map#4.2 Introduction to Pipelining — the 5-Stage MIPS Pipeline\|4.2]]–[[MCA_Topic_Map#4.4 Control Hazards, Branch Prediction, CPI/IPC & Amdahl's Law\|4.4]], [[MCA_Topic_Map#5.1 The Memory Wall, DRAM Latency & Locality\|5.1]], [[MCA_Topic_Map#5.2 Cache Organisation — Direct-Mapped & Set-Associative\|5.2]], [[MCA_Topic_Map#6. Parallelism, Multicore & Modern Architectures\|6.x]] | 0 | 0 | none on the portal yet |

Counts come from keyword matching, so treat them as ±1–2. XP is what the portal awards per question and works as a rough stand-in for marks.

### What this means
1. **Post-mid-sem topics have almost no practice questions.** The End Sem will be the first time most of them are tested, so their priority comes from **syllabus weight**, not frequency.
2. **The exam format is predictable.** Every major exam so far had three parts, so expect the same in the End Sem:
   - **Quiz:** MCQ, numeric answer, match-the-column, fill-in-the-blank. Mostly **numericals** ("how many bits / flip-flops / MUXes", "what's the AMAT").
   - **Coding:** Verilog (combinational/sequential blocks) and MIPS assembly (loops, Fibonacci, sums).
   - **Subjective:** short "explain / differentiate" answers (DRAM destructive read, latch vs flip-flop, Von Neumann vs Harvard, why two's complement).
3. **Marks concentrate on coding.** One coding question is worth 40–120 XP; one MCQ is worth 1–6. [[MCA_Topic_Map#3.4 C-to-MIPS Translation — Control Flow, Loops & Functions|3.4]] (MIPS) and [[MCA_Topic_Map#2. Sequential Circuits & Memory|2.x]] (Verilog sequential) top the XP table because of coding.

---

## 2. Priority list

### 🔴 Priority 1: post-mid-sem core (study first, in this order)

These are new, heavily weighted, and **numerical-friendly**, which suits the quiz format the course uses. The order follows dependencies, so each one builds on the last.

| #   | Sub-topic                                                                                                                                           | Concepts to master                                                                                                                                                                                  | Likely question types                                                                                                                                                        |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **[[MCA_Topic_Map#4.1 Fetch-Decode-Execute & the Single-Cycle MIPS Datapath\|4.1]] Single-cycle datapath** (quick refresh; the base for pipelining) | Datapath components; tracing R-type, `lw`, `sw`, `beq`; **control-signal table** (RegDst, ALUSrc, MemtoReg, RegWrite, MemRead, MemWrite, Branch); critical path → clock period                      | Fill in control signals for an instruction (already asked in the Mid Sem bonus); clock period from component delays                                                          |
| 2   | **[[MCA_Topic_Map#4.2 Introduction to Pipelining — the 5-Stage MIPS Pipeline\|4.2]] Pipelining intro**                                              | 5 stages IF/ID/EX/MEM/WB; pipeline registers; pipeline diagrams; **speedup, throughput, latency**; ideal vs real speedup                                                                            | Cycles to run N instructions = k + (N − 1); speedup vs single-cycle; drawing or reading a pipeline diagram                                                                   |
| 3   | **[[MCA_Topic_Map#4.3 Pipeline Hazards — Data Hazards & Forwarding\|4.3]] Data hazards & forwarding**                                               | RAW/WAR/WAW (only RAW matters in order); stalls/bubbles; **forwarding paths**; **load-use hazard = forward + 1 stall**; reordering code to remove stalls                                            | Spot the hazards in a code snippet; count stalls with and without forwarding; reorder instructions                                                                           |
| 4   | **[[MCA_Topic_Map#4.4 Control Hazards, Branch Prediction, CPI/IPC & Amdahl's Law\|4.4]] Control hazards, CPI, Amdahl**                              | Branch penalty; static prediction; **1-bit vs 2-bit predictor** state machines; **CPI, IPC, MIPS rating**; **Amdahl's Law**                                                                         | Effective CPI = base CPI + stall cycles; trace a 2-bit predictor over a branch pattern; Amdahl speedup                                                                       |
| 5   | **[[MCA_Topic_Map#5.2 Cache Organisation — Direct-Mapped & Set-Associative\|5.2]] Cache organisation**                                              | Lines, tags, valid bits; **address split into tag/index/offset**; direct-mapped vs N-way set-associative vs fully associative; **the three Cs**                                                     | Given cache size, block size and associativity, find tag/index/offset bits; hit/miss trace for an address sequence; classify misses                                          |
| 6   | **[[MCA_Topic_Map#5.3 Replacement, Write Policies & Multi-Level AMAT\|5.3]] Replacement, write policies, AMAT**                                     | LRU/FIFO/random (Belady as reference); **write-through vs write-back**; write-allocate vs no-write-allocate; **AMAT = hit time + miss rate × miss penalty**; multi-level AMAT with local miss rates | **Already tested** (Contest 2 bonus): pick memory technologies for TLB/L1/L2/L3/DRAM and compute AMAT per configuration; LRU trace; write-through vs write-back (subjective) |
| 7   | **[[MCA_Topic_Map#5.4 Virtual Memory — Pages, Page Tables & TLBs\|5.4]] Virtual memory & TLB**                                                      | Why VM (isolation, larger address space, protection); pages/frames; **VPN → PFN + offset translation**; single- vs multi-level page tables; **TLB and effective access time**; page faults          | Address-split numericals (page size → offset bits, number of pages); EAT with a TLB hit rate; translation walkthrough. **Already tested** with AMAT.                         |
| 8   | **[[MCA_Topic_Map#5.1 The Memory Wall, DRAM Latency & Locality\|5.1]] Memory wall & locality**                                                      | Processor–DRAM speed gap; why DRAM is slow; **temporal vs spatial locality**; how caches exploit locality                                                                                           | Short subjective answers; spotting the locality type in a code snippet                                                                                                       |
| 9   | **[[MCA_Topic_Map#6.2 Cache Coherence & MESI\|6.2]] Cache coherence & MESI**                                                                        | The coherence problem; **MESI states and transitions**; snooping vs directory                                                                                                                       | Trace MESI states through a sequence of reads and writes by 2 cores; explain the coherence problem (subjective)                                                              |
| 10  | **[[MCA_Topic_Map#6.1 End of Single-Core Scaling\|6.1]] End of single-core scaling**                                                                | Dennard scaling and its collapse; the power wall; why multicore                                                                                                                                     | Subjective "why did the industry move to multicore?"                                                                                                                         |

### 🟠 Priority 2: high-frequency pre-mid-sem revision (do after Priority 1)

You know these already; aim to be **fast and error-free** on the question patterns that keep coming back. They're ordered by how often and how heavily they've been tested.

| # | Sub-topic | Revise these recurring patterns |
|---|---|---|
| 11 | **[[MCA_Topic_Map#3.4 C-to-MIPS Translation — Control Flow, Loops & Functions\|3.4]] C-to-MIPS** (most XP of anything) | Writing loops, array sum/max, **Fibonacci** (Lab 10 *and* the Mid Sem coding round), factorial, sum of first N odd numbers; `if` via `beq`/`bne`; syscalls; `$a`/`$v`/`$ra` and stack frames. Also needed for pipelining hazard questions. |
| 12 | **[[MCA_Topic_Map#2.3 Register Files & Finite State Machines\|2.3]] Register files & FSMs** | **Register file sizing**: address bits = log₂(registers) and flip-flops = registers × width (asked ≥ 5 times); reads are combinational, writes are clocked; **the 1011 sequence detector** (Quiz 9, Lab 7 ×2, and the Contest 1 bonus password lock is also 1011); Moore vs Mealy; binary vs one-hot flip-flop count |
| 13 | **[[MCA_Topic_Map#2.2 Registers, Counters & Shift Registers\|2.2]] Counters & shift registers** | **Mod-N counter flip-flops = ⌈log₂N⌉** (Contest 1, Mid Sem, Quiz 7); synchronous vs ripple, and ripple max frequency; **SIPO = UART receiver, PISO = UART transmitter** (asked twice); register with load enable + synchronous reset in Verilog (Lab 4, Mid Sem coding) |
| 14 | **[[MCA_Topic_Map#2.1 Latches, Flip-Flops & Timing\|2.1]] Latches & flip-flops** | **SR latch forbidden state S = R = 1** (Mid Sem, MCA assignment, D-latch lab); **latch vs flip-flop** (subjective in the Mid Sem); D-latch transparency; master-slave D flip-flop; setup/hold, metastability |
| 15 | **[[MCA_Topic_Map#1.4 Number Systems & Two's Complement\|1.4]] Two's complement** | Negate = invert + 1; range −2^(n−1) to 2^(n−1)−1; sign extension; overflow rule; hex → signed decimal; **"why two's complement over sign-magnitude"** (subjective in Contest 1) |
| 16 | **[[MCA_Topic_Map#1.3 Combinational Building Blocks\|1.3]] MUX / decoders / adders** | **N:1 MUX from 2:1 MUXes needs N−1** (asked 3+ times); MUX as a function (XOR, AND, NOR via MUX); 8:1 MUX and 4:16 decoder in Verilog (both contest coding questions); ripple carry adder and adder-subtractor |
| 17 | **[[MCA_Topic_Map#3.3 MIPS32 & RISC-V — Registers and Instruction Formats\|3.3]] MIPS formats** | R/I/J classification (match-the-column); opcode bits = ⌈log₂(opcodes)⌉. Needed for [[MCA_Topic_Map#4.1 Fetch-Decode-Execute & the Single-Cycle MIPS Datapath\|4.1]]. |

### 🟢 Priority 3: low-effort or low-yield (skim last)

| # | Sub-topic | Why it's low priority |
|---|---|---|
| 18 | **[[MCA_Topic_Map#2.4 SRAM vs DRAM & the Memory Stack\|2.4]] SRAM vs DRAM** | Only two question types, but have a ready answer for **"explain DRAM destructive read"** (asked as MCQ *and* subjective) and 6T vs 1T1C |
| 19 | **[[MCA_Topic_Map#3.1 Von Neumann vs Harvard Architectures\|3.1]] Von Neumann vs Harvard** | A single subjective question so far (80 XP). Memorise a 5-point comparison plus the bottleneck and modified Harvard. |
| 20 | **[[MCA_Topic_Map#1.2 Logic Minimisation & Universal Gates\|1.2]] K-maps / DeMorgan / NAND-NOR** | Asked often (15) but worth very little (28 XP total). Practise 2–3 four-variable K-maps and NAND-only constructions. |
| 21 | **[[MCA_Topic_Map#3.2 CISC vs RISC Design Philosophies\|3.2]] CISC vs RISC** | Never tested so far; read the comparison once |
| 22 | **[[MCA_Topic_Map#1.1 Boolean Algebra & the Abstraction Stack\|1.1]] Boolean basics / abstraction stack** | Trivial at this point |
| 23 | **[[MCA_Topic_Map#6.3 Synchronisation & Modern Architectures (handbook Module 6, after Contest 2)\|6.3]] Atomics, heterogeneous computing, Spectre/Meltdown, ILP/GPU/TPU** | In the handbook but not yet taught and no questions exist. Check whether it's covered before the End Sem. If it is, move atomics/mutex and data races up to Priority 1. |

---

## 3. The "general questions": patterns that keep repeating

Know these cold. Each has come up at least twice.

| Pattern | Formula / key idea | Seen in |
|---|---|---|
| How many 2:1 MUXes for an N:1 MUX? | N − 1 | Mid Sem Q25, Contest 1 Q11, Quiz 3 |
| Register file: address bits, flip-flop count | log₂(R); R × width | Quiz 8 Q1/Q5, Contest 1 Q8/Q10, Mid Sem Q24, Q11 |
| Flip-flops for a mod-N counter | ⌈log₂N⌉ | Mid Sem Q16, Contest 1 Q13, Quiz 7 |
| Two's complement of −x in n bits; range; sign extension | invert + 1; −2^(n−1) to 2^(n−1)−1 | Quiz 5 (×5), Mid Sem Q5/Q18/Q19, Contest 1 Q1 |
| SR latch forbidden state | S = R = 1 → Q = Q' = 0 | Mid Sem Q14, MCA assignment, Lab 3 |
| Latch vs flip-flop | level vs edge triggered | Quiz 6, Mid Sem subjective |
| Shift-register mode for UART RX/TX | SIPO / PISO | Mid Sem Q15, Quiz 8 Q2 |
| 1011 sequence detector | Moore FSM, overlapping vs non-overlapping | Quiz 9, Lab 7 ×2, Contest 1 bonus |
| Minimal SOP from Σm / K-map | group into quads/pairs | Quiz 2, Contest 1 Q3, Mid Sem Q6 |
| DRAM destructive read | reading drains the capacitor, so it's rewritten after every read | Mid Sem Q9 + Mid Sem subjective |
| Fibonacci / loops in MIPS | loop with `bgt`/`beq`, syscalls 1 and 5 | Lab 10, Mid Sem coding |
| Register with load enable + synchronous reset (Verilog) | `always @(posedge clk) if (reset) … else if (load) …` | Lab 4, Mid Sem coding |
| AMAT across levels / with a TLB | AMAT = hit + miss rate × miss penalty, nested per level | Contest 2 bonus ×2 |

## 4. Most important questions to prepare (by expected marks)

1. **One MIPS program** (loops, arrays, function calls, Fibonacci/factorial). This is consistently the highest-marked question type.
2. **One Verilog sequential module** (register, counter, shift register, FSM sequence detector, register file).
3. **Pipeline numericals:** cycle counts, stalls with and without forwarding, load-use stalls, CPI with branch penalties, Amdahl's Law.
4. **Cache numericals:** tag/index/offset split, hit/miss trace, multi-level AMAT.
5. **Virtual memory numericals:** address split and translation, TLB effective access time.
6. **MESI state trace** for two cores.
7. **Subjective one-pagers** (rehearse these short answers):
   - write-through vs write-back
   - temporal vs spatial locality
   - why multicore / power wall
   - DRAM destructive read
   - latch vs flip-flop
   - Von Neumann vs Harvard
   - why two's complement

## 5. Suggested study sequence

1. **Datapath → pipelining → hazards → CPI/Amdahl** ([[MCA_Topic_Map#4.1 Fetch-Decode-Execute & the Single-Cycle MIPS Datapath|4.1]]–[[MCA_Topic_Map#4.4 Control Hazards, Branch Prediction, CPI/IPC & Amdahl's Law|4.4]]). Finish with pipeline numericals.
2. **Memory wall → cache organisation → AMAT and policies → virtual memory/TLB** ([[MCA_Topic_Map#5.1 The Memory Wall, DRAM Latency & Locality|5.1]]–[[MCA_Topic_Map#5.4 Virtual Memory — Pages, Page Tables & TLBs|5.4]]). Finish with cache and AMAT numericals; redo the Contest 2 bonus.
3. **Power wall → MESI** ([[MCA_Topic_Map#6.1 End of Single-Core Scaling|6.1]]–[[MCA_Topic_Map#6.2 Cache Coherence & MESI|6.2]]).
4. **Revision sprint:** re-solve the Mid Sem Quiz and Contest 1 Quiz from `../contests/` (answers are in the collapsible blocks), plus one MIPS and one Verilog problem from `../assignments/`.
5. **Skim** Priority 3, and check with your instructor whether [[MCA_Topic_Map#6.3 Synchronisation & Modern Architectures (handbook Module 6, after Contest 2)|6.3]] (atomics, GPU, etc.) is in the End Sem.
