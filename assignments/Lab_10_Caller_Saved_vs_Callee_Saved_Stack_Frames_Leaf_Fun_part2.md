# Caller-Saved vs Callee-Saved, Stack Frames, Leaf Functions, Non-Leaf Functions a ... - In Class

- **Subject:** MCA - Lab - E
- **Type:** Assignment (In Class)
- **Questions:** 1
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=8xkef4u9hcxv
- Each question below has its own original link.

---

## Questions

### Question 1/1: Fibonacci in MIPS

**Type:** Coding (MIPS (Mars 4.5)) · **Difficulty:** Easy · **Portal topic tag:** Non-Leaf Functions and Recursion

**Original link:** https://my.newtonschool.co/playground/code/0jl06a81iohw

Write a **MIPS assembly program** to generate and print the first `n` Fibonacci numbers using an **iterative/loop-based approach**.

The Fibonacci sequence is defined as:

```
F(0) = 0
F(1) = 1
F(n) = F(n-1) + F(n-2), for n ≥ 2
```

#### Requirements

1. Read a single integer `n` from the user.
2. Generate the Fibonacci sequence iteratively using a loop.
3. Do **not** use recursion.
4. Print the Fibonacci numbers from `F(0)` to `F(n)`.
5. Print a **space between consecutive numbers**.

**Input:**

```
5
```

**Output:**

0 1 1 2 3 5

**Constraints:**

N/A

**Example:**

```
Input:
5

Output:
0 1 1 2 3 5
```

**Starter code (MIPS (Mars 4.5)):**

```asm
.text
.globl main

main:
    li   $v0, 5              # read n
    syscall
    move $t0, $v0            # t0 = n

    li   $t1, 0              # prev = 0
    li   $t2, 1              # curr = 1
    li   $t3, 0              # i = 0

loop:
    bgt  $t3, $t0, exit      # if i > n, exit

    # Print current Fibonacci number
    move $a0, $t1
    li   $v0, 1
    syscall

    # Print space
    li   $a0, 32
    li   $v0, 11
    syscall

    #Your code here

exit:
    li   $v0, 10
    syscall
```

---

## Topics covered

**Syllabus unit:** C-to-MIPS Translation: Control Flow, Loops & Functions (MIPS assembly)

- Iterative Fibonacci with loops, syscalls for input/output, Q1
- Portal tag: non-leaf functions and recursion (calling convention, stack frames), Q1
