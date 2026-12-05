# Setup and Hold Time, Metastability and MTBF, Registers, Counters & Shift Registe ... - Revision

- **Subject:** MCA - E (Modern Computer Architecture)
- **Type:** Lecture revision quiz
- **Date:** 03 Sep 2026
- **Questions:** 5
- **Original link:** https://my.newtonschool.co/course/d0ktnrdrlntd/assessment/q9e81g4u8s67
- **Quiz list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Quiz&subject=d0ktnrdrlntd
- **Portal topic tags:** Counters, Metastability and MTBF, Registers, Counters & Shift Registers

---

## Questions

### Question 1/5

**Metastability** in a flip-flop can result in which of the following outcomes?

- **A.** The output always settles to 0
- **B.** The output always settles to 1
- **C.** The output may oscillate, settle at mid-rail voltage, or randomly resolve to 0 or 1 after an unpredictable delay
- **D.** The flip-flop resets itself automatically and outputs Q_prev

---

### Question 2/5

A 12-bit ripple counter uses flip-flops with a propagation delay of 0.6 ns each. What is the maximum frequency at which this counter can safely operate?

- **A.** 600 MHz
- **B.** 139 MHz
- **C.** 83.3 MHz
- **D.** 12 MHz

---

### Question 3/5

An engineer is crossing a signal from a **100 MHz** clock domain to a **133 MHz** clock domain. They connect the output of the 100 MHz flip-flop directly to the D input of the 133 MHz flip-flop (no synchronizer). What is the primary risk?

- **A.** The signal will always arrive too late, causing a hold violation
- **B.** The asynchronous input may be sampled during its transition, triggering metastability in the receiving domain
- **C.** The signal frequency will double to 233 MHz
- **D.** The receiving flip-flop's setup time will always be violated

---

### Question 4/5

A mod-N counter using the Parallel Load approach (rather than Decode & Reset) is preferred in production designs because:

- **A.** It requires more flip-flops
- **B.** It is harder to implement but runs at lower frequency
- **C.** It avoids a glitch state that would briefly appear when using decode & reset
- **D.** It does not need a clock

---

### Question 5/5

A new LFSR-based pseudo-random number generator uses 8 flip-flops with a proper primitive polynomial. How many unique non-zero states does it cycle through before repeating?

- **A.** 8
- **B.** 64
- **C.** 255
- **D.** 256

---

## Topics covered

**Syllabus units:** Latches, Flip-Flops & Timing; Registers, Counters & Shift Registers

- Metastability: possible outcomes, Q1
- Clock domain crossing and synchronisers (metastability/MTBF), Q3
- Ripple (asynchronous) counter maximum frequency from cumulative propagation delay, Q2
- Mod-N counters: parallel-load vs decode-and-reset, Q4
- LFSR (linear feedback shift register) state count, Q5
