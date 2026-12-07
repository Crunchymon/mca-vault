# MCA | Contest 2 (2026) | Written paper | Set B

- **Subject:** Modern Computer Architecture (CSA01C3202)
- **Date:** 27 November 2026 · **Duration:** 1 hour · **Max marks:** 25
- **Type:** Written contest. Section A: 15 MCQs × 1 mark. Section B: 5 puzzles × 2 marks.
- **Original paper:** [[contests/Contest_2_2026_Set_B.pdf|Contest 2 Set B (PDF)]]
- **Topics covered:** [[MCA_Topic_Map#4.2 Introduction to Pipelining — the 5-Stage MIPS Pipeline|4.2]] · [[MCA_Topic_Map#4.3 Pipeline Hazards — Data Hazards & Forwarding|4.3]] · [[MCA_Topic_Map#4.4 Control Hazards, Branch Prediction, CPI/IPC & Amdahl's Law|4.4]] · 5.2 cache organisation · 5.3 replacement, writes and AMAT · 5.4 virtual memory and TLB
- **Drill queue:** [[End_Sem_Question_Bank]]
- No calculators were allowed.

---

## Section A — MCQs (1 mark each)

### Q1

For a balanced k-stage pipeline processing a very large number of instructions, the ideal speedup over a non-pipelined processor approaches:

- **A.** k/2
- **B.** k
- **C.** k²
- **D.** 1

---

### Q2

In a classic five-stage pipeline with full data forwarding, how many stall cycles are needed for a load-use hazard (an ALU instruction immediately following a load that produces its operand)?

- **A.** 0 cycles
- **B.** 1 cycle
- **C.** 2 cycles
- **D.** 3 cycles

---

### Q3

Which cache write policy updates main memory only when a modified block is evicted from the cache?

- **A.** Write-through
- **B.** Write-back
- **C.** Write-around
- **D.** No-write-allocate

---

### Q4

A miss that occurs on the very first access to a memory block is called a:

- **A.** Conflict miss
- **B.** Capacity miss
- **C.** Compulsory miss
- **D.** Coherence miss

---

### Q5

Increasing the associativity of a cache (keeping size and block size fixed) primarily reduces which type of miss?

- **A.** Compulsory
- **B.** Capacity
- **C.** Conflict
- **D.** Compulsory and capacity equally

---

### Q6

According to Amdahl's Law, if 95% of a program can be perfectly parallelised across an unlimited number of processors, the maximum theoretical speedup is:

- **A.** 10×
- **B.** 19×
- **C.** 20×
- **D.** 95×

---

### Q7

A cache has a hit time of 2 cycles, a miss rate of 8%, and a miss penalty of 100 cycles. The AMAT is:

- **A.** 8 cycles
- **B.** 10 cycles
- **C.** 12 cycles
- **D.** 18 cycles

---

### Q8

In a 32-bit address system, a cache uses 5 bits for the block offset and 10 bits for the index. The number of tag bits is:

- **A.** 15
- **B.** 16
- **C.** 17
- **D.** 18

---

### Q9

Which hazard occurs when two instructions in the pipeline need the same hardware resource in the same clock cycle?

- **A.** Data hazard
- **B.** Structural hazard
- **C.** Control hazard
- **D.** Name hazard

---

### Q10

A direct-mapped cache uses 8 tag bits and 10 index bits. Each block holds 4 bytes, and no other information (valid or dirty bits) is stored. What are the sizes of main memory and the cache, respectively?

- **A.** 1 MB and 4 KB
- **B.** 1 MB and 8 KB
- **C.** 256 KB and 4 KB
- **D.** 512 KB and 4 KB

---

### Q11

A paging system uses 4 KB pages. The page table has: Page 0 → Frame 0x0, Page 1 → Frame 0x1, Page 3 → Frame 0x7, Page 5 → Frame 0x2. Translate the virtual addresses (i) 0x0C25 and (ii) 0x1405.

- **A.** 0x1C25 and 0x0805
- **B.** 0x0C25 and 0x1405
- **C.** 0x0725 and 0x0205
- **D.** 0x1C25 and 0x0205

---

### Q12

A system has 32-bit virtual addresses, 8 KB pages, and 8-byte page-table entries. Find the offset bits, page-number bits, number of page-table entries, and page-table size.

- **A.** 13, 19, 2¹⁹, 4 MB
- **B.** 12, 20, 2²⁰, 8 MB
- **C.** 13, 19, 2¹⁹, 2 MB
- **D.** 14, 18, 2¹⁸, 2 MB

---

### Q13

A system has a TLB search time of 10 ns, a memory access time of 80 ns, a single-level page table, and an 80% TLB hit ratio. Find the EAT and the access time without a TLB.

- **A.** 106 ns; without TLB = 160 ns
- **B.** 98 ns; without TLB = 160 ns
- **C.** 106 ns; without TLB = 80 ns
- **D.** 114 ns; without TLB = 160 ns

---

### Q14

A system spends most of its time swapping pages in and out of memory rather than executing instructions. This condition is called:

- **A.** Fragmentation
- **B.** Thrashing
- **C.** Aliasing
- **D.** Paging overhead

---

### Q15

Which page replacement algorithm replaces the page that has not been accessed for the longest period of time?

- **A.** FIFO
- **B.** LRU
- **C.** Optimal
- **D.** Random

---

## Section B — Puzzles (2 marks each)

### Q16

60% of a program's execution time is spent in a routine that is made 5× faster by a hardware accelerator. Using Amdahl's Law, the overall speedup (rounded to two decimals) is ______.

---

### Q17

A two-level cache hierarchy has an L1 hit time of 1 cycle and a local miss rate of 8%. The L2 hit time is 10 cycles with a local miss rate of 25%. Main memory access takes 120 cycles. The overall AMAT is ______ cycles.

---

### Q18

A fully associative cache has 4 lines and uses LRU replacement. For the block access sequence 1, 2, 3, 4, 1, 5, 2, 6, 3, 1, starting from an empty cache, the total number of cache misses is ______.

---

### Q19

A system has a TLB hit ratio of 98%, a TLB search time of 5 ns, and a memory access time of 50 ns, with a single-level page table. The effective access time is ______ ns.

---

### Q20

A cache has a hit time of 1 ns and a miss rate of 5%. The miss penalty is 40 ns for a clean victim and 60 ns for a dirty victim. If 25% of victims are dirty, the AMAT is ______ ns.

---

## Answers

> No official key came with the paper. These answers were worked out by Claude; the working is shown so each one can be checked.

<details>
<summary>Show answers</summary>

| Q | Answer | Working |
|---|---|---|
| 1 | **B** (k) |  |
| 2 | **B** (1 cycle) | The loaded value exists only after MEM: 1 bubble, then forward. |
| 3 | **B** (Write-back) |  |
| 4 | **C** (Compulsory miss) |  |
| 5 | **C** (Conflict) |  |
| 6 | **C** (20×) | 1 / (1 − 0.95) = 20. |
| 7 | **B** (10 cycles) | 2 + 0.08 × 100 = 10. |
| 8 | **C** (17) | 32 − 5 − 10 = 17. |
| 9 | **B** (Structural hazard) |  |
| 10 | **A** (1 MB and 4 KB) | 4-byte blocks → 2 offset bits. Address = 8 + 10 + 2 = 20 bits → 1 MB. Cache = 2¹⁰ × 4 bytes = 4 KB. |
| 11 | **B** (0x0C25 and 0x1405) | 0x0C25 is in page 0 → frame 0; 0x1405 is in page 1 → frame 1. Both addresses come out unchanged. |
| 12 | **A** (13, 19, 2¹⁹, 4 MB) | 8 KB = 2¹³; 32 − 13 = 19; 2¹⁹ × 8 bytes = 2²² = 4 MB. |
| 13 | **A** (106 ns; without TLB = 160 ns) | 0.8 × 90 + 0.2 × 170 = 72 + 34 = 106. Without a TLB: 80 + 80 = 160. |
| 14 | **B** (Thrashing) |  |
| 15 | **B** (LRU) |  |
| 16 | **1.92** | 1 / (0.4 + 0.6 / 5) = 1 / 0.52. |
| 17 | **4.2** | 1 + 0.08 × (10 + 0.25 × 120) = 1 + 0.08 × 40. |
| 18 | **9** | 1,2,3,4 miss (4). 1 hits. 5 evicts 2. 2 evicts 3. 6 evicts 4. 3 evicts 1. 1 evicts 5. Only one hit in ten accesses. |
| 19 | **56** | 0.98 × 55 + 0.02 × 105 = 53.9 + 2.1. |
| 20 | **3.25** | Average penalty = 0.75 × 40 + 0.25 × 60 = 45. AMAT = 1 + 0.05 × 45. |

</details>
