# MCA | Contest 2 | Bonus | 2024 Batch

- **Subject:** MCA - E (Modern Computer Architecture)
- **Type:** Quiz contest
- **Date:** 27 Nov 2026
- **Questions:** 2
- **Original link:** https://my.newtonschool.co/course/d0ktnrdrlntd/assessment/8z6b8tfzvj2y
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=d0ktnrdrlntd&contest-tab=quiz

---

## Questions

### Question 1/2

*XP: 3*

A processor must support virtual memory and achieve an effective AMAT of ≤ `3 ns`. Select the appropriate memory technologies and design an optimized memory hierarchy.  

|  Component |  Hit/access time |  Size |  Local miss rate |
|---|---|---|---|  
|  Micron |  15 ns |  8 MB |  30% |  
|  Intel |  1 ns |  32 KB |  8% |  
|  SK hynix |  5 ns |  256 KB |  20% |  
|  Western Digital |  100 ns |  64 GB |  — |  
|  Samsung |  0.6 ns |  256 B |  5% |  
|  Page-table walk |  50 ns |  — |  — |  

Part1: Match the following

| # | Column A | Column B |
|---|---|---|
| 1 | TLB | Micron |
| 2 | L1 Cache | Western Digital |
| 3 | L2 Cache | Intel |
| 4 | L3 Cache | SK hynix |
| 5 | Main Memory | Samsung |

<details><summary>Answer</summary>

**Correct matching:**
- TLB → Samsung
- L1 Cache → Intel
- L2 Cache → SK hynix
- L3 Cache → Micron
- Main Memory → Western Digital

**Explanation:** The given table put Micron (15 ns) on the TLB, Samsung (256 B) on main memory and Western Digital (64 GB) on L3. The sizes and speeds make those impossible.

</details>

---

### Question 2/2

*XP: 3*

A processor must support virtual memory and achieve an effective AMAT of ≤ `3 ns`. Select the appropriate memory technologies and design an optimized memory hierarchy.  

|  Component |  Hit/access time |  Size |  Local miss rate |
|---|---|---|---|  
|  Micron |  15 ns |  8 MB |  30% |  
|  Intel |  1 ns |  32 KB |  8% |  
|  SK hynix |  5 ns |  256 KB |  20% |  
|  Western Digital |  100 ns |  64 GB |  — |  
|  Samsung |  0.6 ns |  256 B |  5% |  
|  Page-table walk |  50 ns |  — |  — |  

Part2: Calculate effective AMAT for each configuration. ***No page-table-walk penalty is included.*** Cache levels are accessed sequentially and miss rates are local(fill the value upto 2 decimal digit, eg xxx.01).

|  Option |  Configuration |  AMAT (ns) |
|---|---|---|  
|  A |  TLB + L1 + L2 + L3 |  `[first]` |  
|  B |  TLB + L1 + L2 (without L3) |  `[second]` |  
|  C |  TLB + L1 + L3 (without L2) |  `[third]` |

*(Fill in the blanks: `first`, `second`, `third`)*

<details><summary>Answer</summary>

**Correct answers:** first = 2.72; second = 3.6; third = 5.2

**Explanation:** Only Option A (2.72 ns) meets the AMAT ≤ 3 ns target, so the full TLB + L1 + L2 + L3 hierarchy is the one to choose.
If the page-table walk were included (0.05 × 50 = 2.5 ns), Option A would rise to 5.22 ns and miss the target. That is why the question excludes it.

</details>

---

## Topics covered

**Syllabus coverage:** Contest 2 syllabus (memory hierarchy and virtual memory)

- AMAT (average memory access time) across multi-level hierarchies, Q1, Q2
- Choosing memory technologies (SRAM caches, DRAM, TLB) to meet an AMAT target, Q1, Q2
- Virtual memory: the TLB's role in address translation cost, Q1, Q2
