# MIPS32 / RISC-V ISA, C-to-MIPS Translation, Conditional Branching, Loops, while  ... - In Class

- **Subject:** MCA - Lab - E
- **Type:** Assignment (In Class)
- **Questions:** 3
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=8xkef4u9hcxv
- Each question below has its own original link.

---

## Questions

### Question 1/3: A Number Is Even or Odd in MIPS

**Type:** Coding (MIPS (Mars 4.5)) · **Difficulty:** Easy · **Portal topic tag:** Conditional Branching

**Original link:** https://my.newtonschool.co/playground/code/6pk1sf47w5s2

Complete the given MIPS assembly program to read an integer and print whether it is **Even** or **Odd**.

Your task is to use the **if-else pattern in MIPS**:

- If the number is divisible by 2, print `"Even"`
- Else, print `"Odd"`

**Goal:** Read one integer, check its remainder when divided by 2, and print the correct result. Step through the program line by line and observe how the input register, remainder register, and branch instructions work together.

**Input:**

A single integer `n`.

**Output:**

`Even` if `n` is divisible by 2. `Odd` otherwise

**Constraints:**

- Use the provided boilerplate code.
- Do not modify the input-reading code.
- Use division or bitwise logic to determine parity.
- Use branch instructions to implement the if-else pattern.
- Print the result using syscall `4`.

**Example:**

**Input**

```
2
```

**Output**

```
Even
```

**Starter code (MIPS (Mars 4.5)):**

```asm
.data
even: .asciiz "Even"
odd:  .asciiz "Odd"

.text
.globl main

main:
#Your code here

end:
    li $v0, 10
    syscall
```

---

### Question 2/3: Iterative Factorial of 5 in MIPS

**Type:** Coding (MIPS (Mars 4.5)) · **Difficulty:** Easy · **Portal topic tag:** Loops

**Original link:** https://my.newtonschool.co/playground/code/jzegz11n4o42

Complete the MIPS assembly program to compute the factorial of `5` using an iterative approach.

The program should repeatedly multiply the current result by the counter value, decrease the counter by 1, and stop when the counter becomes 0.

**Input:**

```
No Input
```

**Output:**

Print the factorial of 5.

**Constraints:**

- Use an iterative approach.
- Multiply the running result by the counter in each iteration.
- Decrease the counter by 1 until it becomes 0.
- Print the final factorial value using MIPS syscall `1`.

**Example:**

**Input**

```
No Input
```

**Output**

```
120
```

**Starter code (MIPS (Mars 4.5)):**

```asm
.text
.globl main

main:
   #Your code here

done:
    move $a0, $t0
    li   $v0, 1             
    syscall

    li   $v0, 10            
    syscall
```

---

### Question 3/3: Iterative Factorial of Any Number in MIPS

**Type:** Coding (MIPS (Mars 4.5)) · **Difficulty:** Easy · **Portal topic tag:** Loops

**Original link:** https://my.newtonschool.co/playground/code/awjpv3kaq5hx

Complete the MIPS assembly program to read an integer `n` and compute `n!` using an iterative approach.

- read `n`
- initialize result as `1`
- multiply result by the counter while the counter is greater than `0`
- print the final factorial value

**Input:**

A single integer `n`

**Output:**

Print the factorial of `n`.

**Constraints:**

- Read one integer `n` from input.
- Use an iterative approach to compute the factorial.
- Initialize the result as `1`.
- Print the final factorial value using MIPS syscall `1`.

**Example:**

**Input**

```
5
```

**Output**

```
120
```

**Starter code (MIPS (Mars 4.5)):**

```asm
.text
.globl main

main:
   #Your code here

done:
    move $a0, $t0
    li   $v0, 1            
    syscall

    li   $v0, 10          
    syscall
```

---

## Topics covered

**Syllabus unit:** C-to-MIPS Translation: Control Flow, Loops & Functions (MIPS assembly)

- If/else and conditional branching (even/odd check), Q1
- Loops: iterative factorial with a fixed input, Q2
- Loops with user input and syscalls (read n, compute n!), Q3
