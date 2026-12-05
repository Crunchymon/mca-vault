# MCA | Mid Sem | Bonus | 2024 Batch

- **Subject:** MCA - E (Modern Computer Architecture)
- **Type:** Quiz contest
- **Date:** 12 Oct 2026
- **Questions:** 1
- **Original link:** https://my.newtonschool.co/course/d0ktnrdrlntd/assessment/mbm0ol2put88
- **Contest list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Contest&subject=d0ktnrdrlntd&contest-tab=quiz

---

## Questions

### Question 1/1

*XP: 6*

Consider a single-cycle MIPS datapath. A processor operation uses register $t1 as the base address, adds a 16-bit signed offset of 0x4 to form the effective memory address, reads a 32-bit word from that memory location, and stores the retrieved data into register $t0.  

![image](images/189d1fc4ca104790bdd85615ea48544a.png)

*(original: https://d3dyfaf3iutrxo.cloudfront.net/ckeditor_uploads/2026/09/30/189d1fc4ca104790bdd85615ea48544a.png)*

Complete the following control-signal table for the single-cycle MIPS processor to execute the above operation:

|     Branch    |     Memtoreg    |     Memread    |     MemWrite    |     ALUSrc    |     RegWrite    |     RegDst    |
|---|---|---|---|---|---|---|
|      `[branch]`    |      `[Memtoreg]`    |      `[Memread]`    |      `[MemWrite]`    |      `[ALUSrc]`    |      `[RegWrite]`    |      `[RegDst]`    |

*(Fill in the blanks: `branch`, `Memtoreg`, `Memread`, `MemWrite`, `ALUSrc`, `RegWrite`, `RegDst`)*

<details><summary>Answer</summary>

**Correct answers:** branch = 0.0; Memtoreg = 1.0; Memread = 1.0; MemWrite = 0.0; ALUSrc = 1.0; RegWrite = 1.0; RegDst = 0.0

</details>

---

## Topics covered

**Syllabus unit:** Fetch-Decode-Execute & Single-Cycle MIPS Datapath

- Tracing a load/store-style instruction through the single-cycle MIPS datapath (base register + sign-extended 16-bit offset → effective address), Q1
- Control signals and datapath components (PC, register file, ALU, data memory, sign extender), Q1
