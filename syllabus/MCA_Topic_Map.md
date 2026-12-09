# MCA — Topic Map (Topics → Sub-topics → Concepts)

Modern Computer Architecture (MCA - E + MCA - Lab - E), 2024 batch, odd semester 2026.

**See also:** [[MCA_Study_Priority]], which says what to study first.

**How to read this**
- `##` **Topic** = course module (from the handbook's Programme Outline)
- `###` **Sub-topic** = lecture-level unit (from the exam-wise syllabus doc)
- bullets = **Concepts** (syllabus wording, filled out with what the quizzes, contests and labs actually test)
- The italic line under each sub-topic says where to study and practise it:
  - **Lec** = lecture number on the portal (each number links to that lecture's page)
  - **Notes** = files in `../notes/`. `L0.pdf`–`L14.pdf` are the notes attached to portal lectures 1–15. `Lecture_NN_*.pdf` are named after the portal lecture they're attached to. From lecture 9 on, the instructor's slide decks use their own numbering (e.g. "MCA_Lecture_18"), and decks are often attached one lecture early, so this map links each deck by topic.
  - **Exams** = which exam syllabus includes it: C1 = Contest 1, MS = Mid Sem, C2 = Contest 2
  - **Practice** = files in `../quizzes/`, `../contests/`, `../assignments/`. Each of those files also links back to the original question on the portal.

**Sources:** [[syllabus/MCA_Syllabus_2026|MCA_Syllabus_2026.md]] (exam-wise syllabus, 3 tabs; [original Google Doc](https://docs.google.com/document/d/17LLGoFGx0xu9zw0ZuvZAyenju48MFu69xMbPo4HZzmk/edit)), [[syllabus/MCA_Syllabus_Modern_Computer_Architecture.pdf|MCA_Syllabus_Modern_Computer_Architecture.pdf]] (handbook outline), lecture titles and notes, and every quiz, contest and assignment question.

**Exam coverage at a glance**

| Exam | Covers |
|---|---|
| Contest 1 | Topics 1–2, plus Von Neumann vs Harvard (3.1) |
| Mid Sem | Topics 1–3, plus 4.1–4.3 (datapath, pipelining intro, data hazards) |
| Contest 2 | 4.2–4.4 (pipelining and hazards), all of Topic 5, plus 6.1–6.2 (multicore, MESI) |
| End Sem | Whole course (40% of the grade) |

The handbook lists a "Contest 3 (Modules 5–6)" and puts Contest 2 at Modules 3–4. The exam-wise syllabus doc is newer, and its Contest 2 tab covers pipelining through MESI, so this table follows the doc.

---

## 1. Digital Foundations

### 1.1 Boolean Algebra & the Abstraction Stack
*Lec [1](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/n8s7y4sz9rri)–[2](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/1rxaovb7c5l1) · Notes: [[notes/L0.pdf|L0]], [[notes/L1.pdf|L1]] · Exams: C1, MS · Practice: [[quizzes/Quiz_01_Course_Introduction_Boolean_Algebra|Quiz_01]], [[quizzes/Quiz_02_Boolean_Laws_Simplification|Quiz_02]]*
- Why architecture matters: the abstraction stack (application → OS → ISA → microarchitecture → logic → circuits)
- Logic gates: AND, OR, NOT, XOR, XNOR
- Truth tables
- Boolean laws (identity, null, idempotent, complement, distributive, absorption, involution)
- Algebraic simplification with worked examples
- Expressions with complemented terms, e.g. (A' + B)(A' + B')(A + B)

### 1.2 Logic Minimisation & Universal Gates
*Lec [2](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/1rxaovb7c5l1)–[3](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/96vnmqzy8yji) · Notes: [[notes/L1.pdf|L1]], [[notes/L2.pdf|L2]] · Exams: C1, MS · Practice: [[quizzes/Quiz_02_Boolean_Laws_Simplification|Quiz_02]], [[quizzes/Quiz_03_4_Variable_K_Map|Quiz_03]], [[contests/Contest_1_Quiz_Batch_E|Contest_1_Quiz]], [[contests/Mid_Sem_Quiz_2024_Batch|Mid_Sem_Quiz]]*
- Why minimise: cost, power, gate count
- Canonical forms: SOP (minterms, Σm) and POS (maxterms)
- Writing a minterm from a truth-table row
- Karnaugh maps: 2-, 3- and 4-variable
- Grouping rules: pairs, quads, octets, wrap-around
- Don't-care conditions in K-maps
- Counting product terms after optimal minimisation
- DeMorgan's theorems and bubble pushing
- Universal gates: NOT, AND and OR built from NAND (and NOR), and how many gates each needs

### 1.3 Combinational Building Blocks
*Lec [3](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/96vnmqzy8yji)–[5](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/09sw631wo86y) · Notes: [[notes/L2.pdf|L2]], [[notes/L3.pdf|L3]], [[notes/L4.pdf|L4]] · Exams: C1, MS · Practice: [[quizzes/Quiz_03_4_Variable_K_Map|Quiz_03]], [[quizzes/Quiz_04_Demultiplexers_and_Decoders|Quiz_04]], [[contests/Contest_1_Quiz_Batch_E|Contest_1_Quiz]], [[contests/Contest_1_Coding_Subjective_Batch_E|Contest_1_Coding]], [[contests/Mid_Sem_Quiz_2024_Batch|Mid_Sem_Quiz]], [[contests/Mid_Sem_Assignment_2024_Batch|Mid_Sem_Assignment]], [[assignments/Lab_01_Lab_4|Lab_01]], [[assignments/Lab_02_Lab_5|Lab_02]]*
- From gates to reusable blocks
- Multiplexers: 2:1, 4:1, 8:1, select-line behaviour
- Cascading MUXes: an N:1 MUX needs N−1 2:1 MUXes
- MUX as a universal function (MUX-as-XOR, MUX-based AND/NOR, finding the select and data inputs)
- Cascaded MUX → minimal SOP of the output
- Demultiplexers (1-to-4 DEMUX)
- Decoders: n-to-2^n (3-to-8, 4-to-16), one-hot output
- Choosing the right block for a scenario (MUX vs decoder vs DEMUX vs adder)
- Half adder: Sum = A⊕B, Carry = A·B
- Full adder: three inputs, sum and carry-out
- Ripple carry adder: chained full adders, LSB stage can be a half adder
- Ripple carry adder delay grows linearly with width
- Adder-subtractor: XOR on B, carry-in = 1 to subtract
- Carry look-ahead adder (handbook lab)
- CPU preview: ALU and register file
- Lab skill: describing these blocks in Verilog (modules, `assign`, testbenches, GTKWave)

### 1.4 Number Systems & Two's Complement
*Lec [5](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/09sw631wo86y), [7](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/cbhbufj88dye) · Notes: [[notes/L4.pdf|L4]], [[notes/L6.pdf|L6]] · Exams: C1, MS · Practice: [[quizzes/Quiz_05_ALU_and_Register_File|Quiz_05]], [[contests/Contest_1_Quiz_Batch_E|Contest_1_Quiz]], [[contests/Contest_1_Coding_Subjective_Batch_E|Contest_1_Coding]], [[contests/Mid_Sem_Quiz_2024_Batch|Mid_Sem_Quiz]], [[assignments/Lab_02_Lab_5|Lab_02]]*
- Binary, decimal and hex conversions, e.g. (3A7)₁₆ = 935
- Signed representations: sign-magnitude, one's complement, two's complement
- Why two's complement is preferred (single zero, the same adder does subtraction)
- Two's complement negation: invert and add 1
- Signed range of n bits: −2^(n−1) to 2^(n−1)−1
- Hex → signed decimal, e.g. 0xB7 = −73
- N + (−N) = 0 (mod 2^n)
- Sign extension: replicate the sign bit to widen a value
- Binary addition and subtraction (A − B = A + ~B + 1)
- Overflow detection rules: two same-sign operands giving an opposite-sign result
- Signed vs unsigned overflow

---

## 2. Sequential Circuits & Memory

### 2.1 Latches, Flip-Flops & Timing
*Lec [6](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/ihignn0v8ke0)–[8](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/fqdxt49iq1ea) · Notes: [[notes/L5.pdf|L5]], [[notes/L6.pdf|L6]], [[notes/L7.pdf|L7]] · Exams: C1, MS · Practice: [[quizzes/Quiz_06_Overflow_Detection|Quiz_06]], [[quizzes/Quiz_07_Setup_and_Hold_Time|Quiz_07]], [[assignments/MCA_01_Lecture_6|Assignment MCA_01]], [[contests/Mid_Sem_Quiz_2024_Batch|Mid_Sem_Quiz]], [[contests/Mid_Sem_Assignment_2024_Batch|Mid_Sem_Assignment]], [[contests/Contest_1_Bonus_Batch_E|Contest_1_Bonus]], [[assignments/Lab_03_Lab_6|Lab_03]], [[assignments/Lab_04_Lab_6_part2|Lab_04]]*
- Combinational vs sequential circuits
- Feedback and ring oscillators: an odd inverter loop oscillates
- SR latch (NOR-based): structure, set/reset/hold
- SR latch forbidden state: S = R = 1 forces Q = Q' = 0
- D-latch (level-triggered): transparent when enable = 1, holds when enable = 0
- Why latches are unsafe in pipelines (transparency, races)
- D flip-flop (edge-triggered), master-slave construction
- D flip-flop with enable
- T flip-flop: toggle or hold
- Latch vs flip-flop: level vs edge triggering
- Setup time and hold time
- Metastability: possible outcomes and MTBF
- Clock domain crossing and synchronisers
- Lab skill: sequential Verilog (`always @(posedge clk)`, non-blocking assignment, reset)
- Lab skill: debugging RTL code

### 2.2 Registers, Counters & Shift Registers
*Lec [8](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/fqdxt49iq1ea)–[9](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/wbqdhixfyumb) · Notes: [[notes/L7.pdf|L7]], [[notes/Lecture_09_MCA_Lecture_6_Counters.pdf|Lecture_09_MCA_Lecture_6_Counters]] · Exams: C1, MS · Practice: [[quizzes/Quiz_07_Setup_and_Hold_Time|Quiz_07]], [[quizzes/Quiz_08_Synchronous_Counters|Quiz_08]], [[contests/Contest_1_Quiz_Batch_E|Contest_1_Quiz]], [[contests/Contest_1_Coding_Subjective_Batch_E|Contest_1_Coding]], [[contests/Mid_Sem_Quiz_2024_Batch|Mid_Sem_Quiz]], [[contests/Mid_Sem_Assignment_2024_Batch|Mid_Sem_Assignment]], [[assignments/Lab_04_Lab_6_part2|Lab_04]], [[assignments/Lab_05_CPU_Registers_Preview_PC_IR_GPR_Counters_Asynchron|Lab_05]]*
- Scaling from flip-flops to registers (n-bit register = n flip-flops on one clock)
- Load enable
- Synchronous vs asynchronous reset
- Asynchronous (ripple) counters: cumulative delay and maximum frequency
- Synchronous counters: why they're preferred over ripple counters
- 4-bit synchronous up-counter design
- Mod-N counters: flip-flops needed = ⌈log₂N⌉
- Mod-N counters: parallel-load vs decode-and-reset
- Shift registers: SISO, SIPO (UART receiver), PISO (UART transmitter), PIPO
- LFSR (linear feedback shift register): sequence and state count (2^n − 1)

### 2.3 Register Files & Finite State Machines
*Lec [9](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/wbqdhixfyumb)–[10](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/zw3g5nu29vm5) · Notes: [[notes/L8.pdf|L8]] · Exams: C1, MS · Practice: [[quizzes/Quiz_08_Synchronous_Counters|Quiz_08]], [[quizzes/Quiz_09_Finite_State_Machines_Introduction|Quiz_09]], [[contests/Contest_1_Quiz_Batch_E|Contest_1_Quiz]], [[contests/Contest_1_Bonus_Batch_E|Contest_1_Bonus]], [[contests/Mid_Sem_Quiz_2024_Batch|Mid_Sem_Quiz]], [[assignments/Lab_06_Register_Files_Finite_State_Machines_From_Register|Lab_06]], [[assignments/Lab_07_Finite_State_Machines_Introduction_Moore_vs_Mealy|Lab_07]]*
- From registers to register files
- Register file architecture: 1 write port (clocked), 2 read ports (combinational)
- Address width = log₂(number of registers); flip-flop count = registers × width
- Hardwired zero register (like MIPS `$zero`)
- Synchronous reset in a register file
- Verilog memory arrays, e.g. `reg [7:0] mem [0:63]` = 512 bits
- FSM formal definition: states, inputs, outputs, next-state function, output function
- Moore vs Mealy machines
- State diagrams and transition tables
- State encoding: binary vs one-hot, flip-flop count for each
- Sequence detector (1011): overlapping vs non-overlapping detection
- FSM-based controllers, e.g. a serial password lock

### 2.4 SRAM vs DRAM & the Memory Stack
*Lec [11](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/a4clob1y7lwk) · Notes: [[notes/L9.pdf|L9]] · Exams: C1, MS · Practice: [[contests/Mid_Sem_Quiz_2024_Batch|Mid_Sem_Quiz]], [[contests/Mid_Sem_Assignment_2024_Batch|Mid_Sem_Assignment]]*
- Why register files aren't enough: the need for bigger memory
- SRAM: 6T cell, structure and behaviour
- DRAM: 1T1C cell, refresh
- DRAM destructive read: reading drains the capacitor, so the value must be rewritten
- SRAM vs DRAM: speed, density, cost, where each is used
- Memory hierarchy and the memory wall (preview)

---

## 3. Computer Organisation & ISA

### 3.1 Von Neumann vs Harvard Architectures
*Lec [12](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/oi3ruux4kqgi) · Notes: [[notes/L10.pdf|L10]], [[notes/Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard.pdf|Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard]] · Exams: C1, MS · Practice: [[contests/Mid_Sem_Assignment_2024_Batch|Mid_Sem_Assignment]]*
- From gates to a complete machine
- Von Neumann architecture: structure and history
- The Von Neumann bottleneck
- Harvard architecture: separate instruction and data memories
- Modified Harvard in modern CPUs (split L1 caches, unified memory)

### 3.2 CISC vs RISC Design Philosophies
*Lec [13](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/tp0imwb9cg8v) · Notes: [[notes/L11.pdf|L11]] · Exams: MS*
- RISC vs CISC: definitions and design goals
- Historical context: VAX, x86, MIPS, ARM, RISC-V
- Compiler implications and code density
- Modern reality: x86 decodes to micro-ops
- Trends: RISC-V open ISA and AI accelerators

### 3.3 MIPS32 & RISC-V — Registers and Instruction Formats
*Lec [14](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/6qtvnew16tob) · Notes: [[notes/L12.pdf|L12]], [[notes/Lecture_13_MIPS_Encoding_Reference.pdf|Lecture_13_MIPS_Encoding_Reference]] · Exams: MS · Practice: [[contests/Mid_Sem_Quiz_2024_Batch|Mid_Sem_Quiz]]*
- Why MIPS for teaching
- MIPS register set (32 registers, fixed 32-bit instructions) and conventions (`$t`, `$s`, `$a`, `$v`, `$ra`, `$zero`)
- R-format: register-register ALU (`add rd, rs, rt`)
- I-format: immediates, loads/stores, branches (`addi`, `lw`, `beq`)
- J-format: jumps (`j`)
- Classifying instructions by format
- Opcode field width = ⌈log₂(number of opcodes)⌉
- Instruction encoding (MIPS encoding reference)
- RISC-V's modular ISA model (base + extensions)

### 3.4 C-to-MIPS Translation — Control Flow, Loops & Functions
*Lec [15](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/vttgm98imikw) · Notes: [[notes/L13.pdf|L13]] · Exams: MS · Practice: [[contests/Mid_Sem_Quiz_2024_Batch|Mid_Sem_Quiz]], [[contests/Mid_Sem_Assignment_2024_Batch|Mid_Sem_Assignment]], [[assignments/Lab_08_MIPS32_RISC_V_ISA_C_to_MIPS_Translation_Conditiona|Lab_08]], [[assignments/Lab_09_Caller_Saved_vs_Callee_Saved_Stack_Frames_Leaf_Fun|Lab_09]], [[assignments/Lab_10_Caller_Saved_vs_Callee_Saved_Stack_Frames_Leaf_Fun_part2|Lab_10]]*
- Translation pattern from C to MIPS
- If/else and conditional branching: `beq`/`bne`, branching into vs over the true block
- Loops: while and for
- Syscalls in MARS: read int (5), print int (1), print string
- Arrays: base address and `lw` with offsets
- Array traversal: sum, maximum
- Calling convention: `$a` (arguments), `$v` (return values), `$ra` (return address)
- Caller-saved vs callee-saved registers
- Stack frames: leaf vs non-leaf functions
- Recursion, e.g. recursive factorial
- Classic programs: factorial, Fibonacci, sum of first N odd numbers, even/odd check

---

## 4. CPU Datapath & Pipelining

### 4.1 Fetch-Decode-Execute & the Single-Cycle MIPS Datapath
*Lec [16](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/3oubn2fo10j3) · Notes: [[notes/L14.pdf|L14]] · Exams: MS · Practice: [[contests/Mid_Sem_Bonus_2024_Batch|Mid_Sem_Bonus]]*
- Recap: from ISA to hardware
- The fetch-decode-execute cycle
- Building the datapath: PC, instruction memory, register file, ALU, data memory, sign extender, MUXes
- Tracing different instruction types (R-type, `lw`/`sw`, `beq`)
- Control signals: RegDst, ALUSrc, MemtoReg, RegWrite, MemRead, MemWrite, Branch (e.g. filling them in for `lw`)
- Critical path and clock period

### 4.2 Introduction to Pipelining — the 5-Stage MIPS Pipeline
*Lec [17](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/qg688z8r7l5y) · Notes: [[notes/Lecture_17_MCA_Pipeline_Datapath_and_Registers.pdf|Lecture_17_MCA_Pipeline_Datapath_and_Registers]] · Exams: MS, C2*
- The problem with single-cycle: the clock is set by the slowest instruction
- Pipelining intuition: the laundry analogy
- The 5-stage MIPS pipeline: IF → ID → EX → MEM → WB
- Pipeline registers (IF/ID, ID/EX, EX/MEM, MEM/WB)
- Pipeline diagrams
- Throughput, latency and ideal speedup
- Hazards preview

### 4.3 Pipeline Hazards — Data Hazards & Forwarding
*Lec [19](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/wrj76056euce) (confirmed 2026-12-07 by content; the portal titles this one "Control Hazards" and titles [Lec 18](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/aln0926xft4s) "Pipeline Hazards & Forwarding", so portal titles do not match the content; I watched Lec 18 on 2026-12-09 and it was a MIPS revision lecture) · Notes: [[notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf|Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding]] · Exams: MS, C2*
- Hazard types: structural, data, control
- RAW, WAR, WAW, and why only RAW matters for in-order pipelines
- The naive fix: stalls (bubbles)
- Forwarding (bypassing)
- The load-use hazard: forwarding plus a 1-cycle stall
- Compiler scheduling and instruction reordering

### 4.4 Control Hazards, Branch Prediction, CPI/IPC & Amdahl's Law
*Lec: watched 2026-12-07 as [this recording](https://my.newtonschool.co/course/92xcz4jmqrkv/lecture/0og5am0e4ddk) in another course section (`92xcz4jmqrkv`) · Notes: [[notes/Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction.pdf|Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction]] · Exams: C2*
- Control hazards from branches, and the branch penalty
- Static branch prediction
- Dynamic prediction: 1-bit and 2-bit predictors
- Performance metrics: CPI, IPC and MIPS
- Amdahl's Law with worked examples

---

## 5. Memory Hierarchy & Cache

### 5.1 The Memory Wall, DRAM Latency & Locality
*Lec [20](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/8g2d3pl9kzes) (confirmed 2026-12-08; the portal titles it "Control Hazards", so recordings match their attached deck, not their title) · Notes: [[notes/Lecture_20_MCA_Lecture_17_Memory_Wall.pdf|Lecture_20_MCA_Lecture_17_Memory_Wall]] · Exams: C2*
- Memory hierarchy recap; the memory wall (processor vs DRAM speed gap)
- Why DRAM is slow: physical organisation
- Locality: temporal and spatial
- How caches exploit locality
- AMAT, and a preview of cache organisation

### 5.2 Cache Organisation — Direct-Mapped & Set-Associative
*Lec [21](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/7vfzg7d8fepc) (confirmed 2026-12-08) · Notes: [[notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf|Lecture_21_MCA_Lecture_18_Cache_Organisation]] · Exams: C2*
- Cache anatomy: lines/blocks, tags, valid bits
- Address breakdown into tag, index and offset
- Lookup examples
- Direct-mapped caches
- N-way set-associative caches
- Fully associative caches
- The three Cs of misses: compulsory, capacity, conflict

### 5.3 Replacement, Write Policies & Multi-Level AMAT
*Lec [22](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/ftvia39edfei) (confirmed 2026-12-09) · Notes: [[notes/Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT.pdf|Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT]] · Exams: C2 · Practice: [[contests/Contest_2_Bonus_2024_Batch|Contest_2_Bonus]]*
- Replacement policies: LRU, FIFO, random
- Belady's optimal (theoretical reference)
- Write policies: write-through vs write-back
- Write-allocate vs no-write-allocate
- AMAT = hit time + miss rate × miss penalty
- AMAT across multi-level hierarchies (local miss rates, sequential access)
- Choosing memory technologies (SRAM, DRAM, storage) to meet an AMAT target

### 5.4 Virtual Memory — Pages, Page Tables & TLBs
*Lec [23](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/o7rrxx96z0j8)–[24](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/gbxozpsn6u5g) · Notes: [[notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf|Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB]] · Exams: C2 · Practice: [[contests/Contest_2_Bonus_2024_Batch|Contest_2_Bonus]]*
- Why virtual memory: process isolation, address spaces larger than RAM, memory protection
- Pages and frames
- Page table structure: single-level and multi-level
- Address translation step by step (virtual page number → physical frame number + offset)
- The TLB as a translation cache: structure and lookup
- Effective access time with a TLB
- Page faults and the OS's role
- Page-table-walk cost and where the TLB sits in the hierarchy

---

## 6. Parallelism, Multicore & Modern Architectures

### 6.1 End of Single-Core Scaling
*Lec [24](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/gbxozpsn6u5g), [26](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/sp2ugavuxskm) · Notes: [[notes/Lecture_24_MCA_Lecture_21_Power_Wall_Multicore_MESI.pdf|Lecture_24_MCA_Lecture_21_Power_Wall_Multicore_MESI]] · Exams: C2*
- Dennard scaling and its collapse
- The power wall
- The shift to multicore: motivation

### 6.2 Cache Coherence & MESI
*Lec [26](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/sp2ugavuxskm) · Notes: [[notes/Lecture_24_MCA_Lecture_21_Power_Wall_Multicore_MESI.pdf|Lecture_24_MCA_Lecture_21_Power_Wall_Multicore_MESI]], [[notes/Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II.pdf|Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II]] · Exams: C2*
- The cache coherence problem
- MESI protocol: Modified, Exclusive, Shared, Invalid
- MESI state transitions
- Snooping vs directory-based coherence

### 6.3 Synchronisation & Modern Architectures (handbook Module 6, after Contest 2)
*Lec [25](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/bh55wwnbkgqs), [26](https://my.newtonschool.co/course/d0ktnrdrlntd/lecture/sp2ugavuxskm) · Notes: [[notes/Lecture_25_MCA_Lecture_23_Parallelism_Simplified.pdf|Lecture_25_MCA_Lecture_23_Parallelism_Simplified]], [[notes/Lecture_26_MCA_Lecture_24_Real_Chips_Security_Synthesis_Whats_Next.pdf|Lecture_26_MCA_Lecture_24_Real_Chips_Security_Synthesis_Whats_Next]] · Exams: End Sem*
*Checked on the portal 2026-12-07: decks exist for syllabus L23 and L24. There is no deck for syllabus L22 (memory consistency, atomics, synchronisation), and the L24 deck only names Spectre; it does not explain Spectre or Meltdown.*
- Atomics (test-and-set, compare-and-swap) → mutexes
- Data races and how to fix them (mutex vs atomic)
- Heterogeneous computing: big.LITTLE, CPU+GPU, CPU+NPU
- Spectre and Meltdown
- *If time permits:* ILP (superscalar, out-of-order, register renaming)
- *If time permits:* SIMD and vector processing
- *If time permits:* GPU (SIMT, warps, blocks, HBM)
- *If time permits:* TPU and AI hardware (systolic arrays, chiplets)

---

## Lab Track (MCA - Lab - E)

The labs practise the topics above in two tools:

| Tool | Used for | Sub-topics | Practice |
|---|---|---|---|
| Verilog (Icarus, GTKWave) | Gates, adders, negator, sign extender, latches/flip-flops, registers, shift registers, register file, FSM sequence detectors, RTL debugging | 1.3, 1.4, 2.1–2.3 | [[assignments/Lab_01_Lab_4\|Lab_01]]–[[assignments/Lab_07_Finite_State_Machines_Introduction_Moore_vs_Mealy\|Lab_07]], [[contests/Contest_1_Coding_Subjective_Batch_E\|Contest_1_Coding]], [[contests/Contest_1_Bonus_Batch_E\|Contest_1_Bonus]], [[contests/Mid_Sem_Assignment_2024_Batch\|Mid_Sem_Assignment]] |
| MIPS assembly (MARS 4.5) | Branching, loops, arrays, functions/stack frames, Fibonacci/factorial | 3.3, 3.4 | [[assignments/Lab_08_MIPS32_RISC_V_ISA_C_to_MIPS_Translation_Conditiona\|Lab_08]]–[[assignments/Lab_10_Caller_Saved_vs_Callee_Saved_Stack_Frames_Leaf_Fun_part2\|Lab_10]], [[contests/Mid_Sem_Assignment_2024_Batch\|Mid_Sem_Assignment]] |
| Datapath tracing (MARS) | ALU, register file, data memory, sign extender, MUXes; tracing instruction types | 4.1 | Latest lab lecture (30 Nov 2026); no assignment yet |
