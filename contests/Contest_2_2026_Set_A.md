# MCA | Contest 2 (2026) | Written paper | Set A

- **Subject:** Modern Computer Architecture (CSA01C3202)
- **Date:** 27 November 2026 · **Duration:** 1 hour · **Max marks:** 25
- **Type:** Written contest. Section A: 15 MCQs × 1 mark. Section B: 5 puzzles × 2 marks.
- **Original paper:** [[contests/Contest_2_2026_Set_A.pdf|Contest 2 Set A (PDF)]]
- **Topics covered:** [[MCA_Topic_Map#4.2 Introduction to Pipelining — the 5-Stage MIPS Pipeline|4.2]] · [[MCA_Topic_Map#4.3 Pipeline Hazards — Data Hazards & Forwarding|4.3]] · [[MCA_Topic_Map#4.4 Control Hazards, Branch Prediction, CPI/IPC & Amdahl's Law|4.4]] · 5.2 cache organisation · 5.3 replacement, writes and AMAT · 5.4 virtual memory and TLB
- **Drill queue:** [[End_Sem_Question_Bank]]
- No calculators were allowed.

---

## Section A — MCQs (1 mark each)

### Q1

Which key performance metric is significantly enhanced by introducing pipelining in a processor architecture?

- **A.** Instruction Latency
- **B.** Pipeline Register Overhead
- **C.** Power
- **D.** Throughput

---

### Q2

In a five-stage pipelined processor without data forwarding, how many stall cycles are typically required to resolve a RAW data hazard between two consecutive ALU instructions?

- **A.** 0 cycles
- **B.** 1 cycle
- **C.** 2 cycles
- **D.** 3 cycles

---

### Q3

Which of the following expressions correctly represents the Average Memory Access Time (AMAT) in a memory hierarchy?

- **A.** AMAT = Miss Rate + (Hit Time × Miss Penalty)
- **B.** AMAT = (Hit Time × Miss Rate) + Miss Penalty
- **C.** AMAT = Hit Time + (Miss Rate × Miss Penalty)
- **D.** AMAT = (Miss Penalty ÷ Hit Rate) + Hit Time

---

### Q4

Which cache mapping technique provides the maximum placement flexibility by allowing a memory block to be stored in any cache line?

- **A.** Direct-Mapped Cache
- **B.** 2-Way Set-Associative Cache
- **C.** N-Way Set-Associative Cache
- **D.** Fully Associative Cache

---

### Q5

In a conventional five-stage pipelined processor, how many inter-stage pipeline registers are required to store intermediate data and control signals between consecutive stages?

- **A.** 3
- **B.** 4
- **C.** 5
- **D.** 6

---

### Q6

According to Amdahl's Law, if 99% of a program's execution time is perfectly parallelisable using an unlimited number of processors, what is the maximum theoretical speedup achievable?

- **A.** 10×
- **B.** 50×
- **C.** 100×
- **D.** 1000×

---

### Q7

A cache memory has a hit time of 4 clock cycles, a miss rate of 5%, and a miss penalty of 200 clock cycles. Using the AMAT formula, calculate the Average Memory Access Time.

- **A.** 10 cycles
- **B.** 14 cycles
- **C.** 18 cycles
- **D.** 22 cycles

---

### Q8

In a 32-bit address architecture, a cache uses 6 bits for the Block Offset and 12 bits for the Index. How many bits are required for the Tag field?

- **A.** 12 bits
- **B.** 14 bits
- **C.** 16 bits
- **D.** 18 bits

---

### Q9

Which type of pipeline hazard occurs when a branch instruction alters the Program Counter (PC), potentially changing the normal sequence of instruction execution?

- **A.** Data Hazard
- **B.** Structural Hazard
- **C.** Control Hazard
- **D.** Memory Hazard

---

### Q10

A direct-mapped cache uses 4 tag bits and 12 index bits. Each cache block contains 1 byte. No other information is stored for each cache block. What are the sizes of main memory and cache memory, respectively?

- **A.** 64 KB and 4 KB
- **B.** 128 KB and 16 KB
- **C.** 64 KB and 8 KB
- **D.** 128 KB and 6 KB

---

### Q11

In a two-level cache hierarchy, the L1 and L2 cache access times are 1 and 8 clock cycles, respectively. The L2-to-main-memory miss penalty is 18 cycles. If the L1 miss rate is twice the L2 local miss rate and the overall Average Memory Access Time (AMAT) is 2 cycles, determine the L1 and L2 local miss rates, respectively.

- **A.** 0.111 and 0.056
- **B.** 0.056 and 0.111
- **C.** 0.0892 and 0.1784
- **D.** 0.1784 and 0.0892

---

### Q12

A paging system uses a page size of 4 KB. The page table contains the following mappings: Page 0x1 → Frame 0x3, Page 0x2 → Frame 0x8, and Page 0x5 → Frame 0x6. Translate the following virtual addresses into physical addresses: (i) 0x2F10 (ii) 0x5004

- **A.** 0x8F10 and 0x6004
- **B.** 0x3F10 and 0x8004
- **C.** 0x8F10 and 0x5004
- **D.** 0x6F10 and 0x3004

---

### Q13

A system uses 32-bit virtual addresses, 16 KB pages, and 4-byte page-table entries (PTEs). Determine the offset bits, page number bits, total page-table entries, and page-table size.

- **A.** 14, 18, 2¹⁸, 1 MB
- **B.** 12, 20, 2²⁰, 4 MB
- **C.** 14, 18, 2¹⁸, 2 MB
- **D.** 16, 16, 2¹⁶, 256 KB

---

### Q14

A system has a TLB search time of 20 ns, memory access time of 100 ns, a single-level page table, and a TLB hit ratio of 90%. Calculate the Effective Access Time (EAT) and compare it with the access time without a TLB.

- **A.** 130 ns; Without TLB = 200 ns
- **B.** 140 ns; Without TLB = 200 ns
- **C.** 120 ns; Without TLB = 100 ns
- **D.** 150 ns; Without TLB = 200 ns

---

### Q15

A program accesses a valid virtual memory page that is not currently loaded into physical memory. What occurs?

- **A.** Segmentation Fault
- **B.** Page Fault
- **C.** Cache Miss
- **D.** Protection Fault

---

## Section B — Puzzles (2 marks each)

### Q16

An AI workload spends 80% of its execution time on matrix multiplication. A new GPU accelerates this operation by 4×. Using Amdahl's Law, calculate the overall program speedup. The overall speedup is ________.

---

### Q17

A system has a 2-level cache hierarchy. L1 cache has a hit time of 2 cycles and a local miss rate of 10%. L2 cache has a hit time of 15 cycles and a local miss rate of 20%. The main memory access penalty is 200 cycles. The overall AMAT of this memory system is _______.

---

### Q18

A fully associative cache has 8 cache lines and uses LRU replacement. Given the access sequence of block addresses: 1, 2, 3, 4, 5, 6, 7, 8, 1, 9, 2. Total cache misses will occur assuming an initially empty cache is ______.

---

### Q19

A system has a TLB hit ratio of 95%. If the TLB search time is 10 ns and memory access time is 100 ns, the effective access time (EAT) for a single-level page table is ______ ns.

---

### Q20

A cache has a hit time of 2 ns and a miss rate of 10%. The miss penalty is 50 ns for a clean victim and 70 ns for a dirty victim due to write-back overhead. If 40% of victim pages are dirty, the AMAT is ______ ns.

---

## Answers

> No official key came with the paper. These answers were worked out by Claude; the working is shown so each one can be checked.

<details>
<summary>Show answers</summary>

| Q | Answer | Working |
|---|---|---|
| 1 | **D** (Throughput) | Pipelining finishes more instructions per second; one instruction is not faster. |
| 2 | **C** (2 cycles) | The reader's ID must line up with the writer's WB: 2 bubbles. |
| 3 | **C** (AMAT = Hit Time + (Miss Rate × Miss Penalty)) |  |
| 4 | **D** (Fully Associative Cache) |  |
| 5 | **B** (4) | IF/ID, ID/EX, EX/MEM, MEM/WB. |
| 6 | **C** (100×) | 1 / (1 − 0.99) = 100. |
| 7 | **B** (14 cycles) | 4 + 0.05 × 200 = 14. |
| 8 | **B** (14 bits) | 32 − 6 − 12 = 14. |
| 9 | **C** (Control Hazard) |  |
| 10 | **A** (64 KB and 4 KB) | Address = 4 + 12 + 0 = 16 bits → 2¹⁶ = 64 KB. Cache = 2¹² blocks × 1 byte = 4 KB. |
| 11 | **A** (0.111 and 0.056) | 2 = 1 + m1(8 + 18·m2) with m1 = 2·m2 → 36·m2² + 16·m2 − 1 = 0 → m2 = 0.056, m1 = 0.111. |
| 12 | **A** (0x8F10 and 0x6004) | 4 KB → 12-bit offset = last 3 hex digits. Page 2 → frame 8; page 5 → frame 6. |
| 13 | **A** (14, 18, 2¹⁸, 1 MB) | 16 KB = 2¹⁴; 32 − 14 = 18; 2¹⁸ × 4 bytes = 2²⁰ = 1 MB. |
| 14 | **A** (130 ns; Without TLB = 200 ns) | 0.9 × (20 + 100) + 0.1 × (20 + 200) = 108 + 22 = 130. Without a TLB: 100 + 100 = 200. |
| 15 | **B** (Page Fault) |  |
| 16 | **2.5** | 1 / (0.2 + 0.8 / 4) = 1 / 0.4. |
| 17 | **7.5 cycles** | 2 + 0.10 × (15 + 0.20 × 200) = 2 + 0.10 × 55. |
| 18 | **10** | 1–8 miss (8). 1 hits. 9 misses and evicts 2 (least recently used, since 1 was just used). 2 misses. |
| 19 | **115** | 0.95 × 110 + 0.05 × 210 = 104.5 + 10.5. |
| 20 | **7.8** | Average penalty = 0.6 × 50 + 0.4 × 70 = 58. AMAT = 2 + 0.10 × 58. |

</details>
