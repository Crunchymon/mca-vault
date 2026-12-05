# Synchronous Counters, 4-bit Synchronous Up-Counter Design, Shift Registers, SISO ... - Revision

- **Subject:** MCA - E (Modern Computer Architecture)
- **Type:** Lecture revision quiz
- **Date:** 08 Sep 2026
- **Questions:** 5
- **Original link:** https://my.newtonschool.co/course/d0ktnrdrlntd/assessment/84iijysw8r2r
- **Quiz list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Quiz&subject=d0ktnrdrlntd
- **Portal topic tags:** Shift Registers, Synchronous Counters, Register File Architecture, From Registers to Register Files

---

## Questions

### Question 1/5

A register file is designed with exactly 64 registers.  

What is the minimum number of bits required for the write address (WA)?

*(Numerical answer type)*

---

### Question 2/5

Which shift register mode is used in a **UART transmitter** to send data one bit at a time over a single wire?

- **A.** SISO
- **B.** SIPO
- **C.** PISO
- **D.** PIPO

---

### Question 3/5

A student claims: *"Register file reads are slow because they need to wait for a clock edge."* Why is this claim incorrect?

- **A.** Reads actually require two clock cycles
- **B.** Reads are combinational (asynchronous) — no clock edge is needed
- **C.** Reads and writes both happen simultaneously on the same clock edge
- **D.** Register file reads are indeed synchronous in RISC-V

---

### Question 4/5

What is the key advantage of a synchronous counter over a ripple counter?

- **A.** It uses fewer flip-flops
- **B.** It requires no clock signal
- **C.** All flip-flops update simultaneously, eliminating cumulative propagation delay
- **D.** It can only count up, which simplifies design

---

### Question 5/5

A register file has **16 registers, each 8 bits wide**. How many flip-flops does it contain in total, and how many bits wide must each read address be?

- **A.** 64 flip-flops, 3-bit address
- **B.** 128 flip-flops, 4-bit address
- **C.** 128 flip-flops, 3-bit address
- **D.** 256 flip-flops, 4-bit address

---

## Topics covered

**Syllabus units:** Registers, Counters & Shift Registers; Register Files & Finite State Machines

- Register file addressing: address bits = log2(number of registers), Q1, Q5
- Register file sizing (flip-flop count = registers × width), Q5
- Register file reads are combinational (asynchronous), writes are clocked, Q3
- Shift register modes: PISO for a UART transmitter, Q2
- Synchronous vs ripple counters, Q4
