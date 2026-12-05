# Overflow Detection, Latches, Flip-Flops & Timing, Combinational vs Sequential Ci ... - Revision

- **Subject:** MCA - E (Modern Computer Architecture)
- **Type:** Lecture revision quiz
- **Date:** 01 Sep 2026
- **Questions:** 4
- **Original link:** https://my.newtonschool.co/course/d0ktnrdrlntd/assessment/cdimsnixfc44
- **Quiz list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Quiz&subject=d0ktnrdrlntd
- **Portal topic tags:** D-Latch, D Flip-Flop, Latches, Flip-Flops & Timing

---

## Questions

### Question 1/4

A D-Latch is said to be in **"transparent mode"** when:

- **A.** Enable (E) = LOW
- **B.** Enable (E) = HIGH
- **C.** D = Q
- **D.** The clock edge arrives

---

### Question 2/4

A T flip-flop with `T = 0` will:

- **A.** Toggle its output on every clock edge
- **B.** Reset its output to 0
- **C.** Hold its current value
- **D.** Set its output to 1

---

### Question 3/4

In a **Master-Slave D Flip-Flop**, when does the output Q change?

- **A.** Whenever D changes
- **B.** When the clock is HIGH
- **C.** At the falling edge of the clock (in the standard configuration)
- **D.** When both master and slave are simultaneously transparent

---

### Question 4/4

Why is a D-Latch considered **"unsafe"** for use in CPU pipelines, while a D Flip-Flop is the standard choice?

- **A.** A D-Latch is more expensive to manufacture than a D Flip-Flop
- **B.** A D-Latch is transparent for the entire clock-high phase
- **C.** A D Flip-Flop cannot store a 0, making it unsuitable for latches
- **D.** A D-Latch requires two clock signals whereas a D Flip-Flop uses one

---

## Topics covered

**Syllabus unit:** Latches, Flip-Flops & Timing

- D-latch transparent (level-triggered) behaviour, Q1
- T flip-flop hold/toggle behaviour, Q2
- Master-slave D flip-flop: edge-triggered output change, Q3
- Why flip-flops, not latches, are used in CPU pipelines (transparency/race problems), Q4
