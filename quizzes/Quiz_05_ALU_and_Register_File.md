# ALU and Register File, Number Systems & Two's Complement, Binary to Decimal Conv ... - Revision

- **Subject:** MCA - E (Modern Computer Architecture)
- **Type:** Lecture revision quiz
- **Date:** 25 Aug 2026
- **Questions:** 5
- **Original link:** https://my.newtonschool.co/course/d0ktnrdrlntd/assessment/dmd9yobknb4w
- **Quiz list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Quiz&subject=d0ktnrdrlntd
- **Portal topic tags:** Sign Extension, Two's Complement

---

## Questions

### Question 1/5

What is the **two's complement representation** of `−1` in 8-bit binary?

- **A.** 10000001
- **B.** 11111110
- **C.** 11111111
- **D.** 10000000

---

### Question 2/5

Which of the following is the **signed range** for an 8-bit two's complement integer?

- **A.** 0 to 255
- **B.** −127 to +127
- **C.** −128 to +127
- **D.** −128 to +128

---

### Question 3/5

Why is subtraction A − B implemented as A + (~B) + 1 rather than building a separate subtractor circuit?

- **A.** Subtraction doesn't exist in hardware
- **B.** Because ~B + 1 equals −B in two's complement, so A + (−B) = A − B; one adder handles both operations
- **C.** Because a separate subtractor would give wrong results
- **D.** Because addition is slower than subtraction

---

### Question 4/5

What is the 8-bit two's complement representation of −45?

- **A.** 11010010
- **B.** 11010011
- **C.** 10101101
- **D.** 11001011

---

### Question 5/5

Convert hex 0xB7 to its signed decimal value treating it as an 8-bit two's complement number.

- **A.** +183
- **B.** −73
- **C.** −57
- **D.** +71

---

## Topics covered

**Syllabus unit:** Number Systems & Two's Complement

- Two's complement representation of negative numbers, Q1, Q4
- Signed range of an n-bit two's complement number, Q2
- Subtraction as A + (~B) + 1 (sharing the adder in an ALU), Q3
- Hex → signed decimal conversion, Q5
