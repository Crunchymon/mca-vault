# Caller-Saved vs Callee-Saved, Stack Frames, Leaf Functions, Non-Leaf Functions a ... - In Class

- **Subject:** MCA - Lab - E
- **Type:** Assignment (In Class)
- **Questions:** 4
- **Assignments list page:** https://my.newtonschool.co/course/fj2b9gt1im6q/details?tab=course&subTab=Assignments&subject=8xkef4u9hcxv
- Each question below has its own original link.

---

## Questions

### Question 1/4: Access First Element of an Array in MIPS

**Type:** Coding (MIPS (Mars 4.5)) · **Difficulty:** Easy · **Portal topic tag:** Stack Frames

**Original link:** https://my.newtonschool.co/playground/code/rxg96w7qd0hs

Complete the given MIPS program to print the **first element** of an array.

The array is already created and populated using the provided boilerplate code. Your task is to access the first element of the array and print it.

**Goal:** Print `arr[0]`. Step through the program line by line and observe every register that the program modifies.

**Input:**

The first line contains an integer `n` `(1 ≤ n ≤ 100)`. The next `n` integers represent the elements of the array.

**Output:**

Print the value of the first element of the array.

**Constraints:**

`1 ≤ n ≤ 100` Access the first element using the `lw` instruction. Print the value using syscall `1`.

**Example:**

**Input**

```
5
10
20
30
40
50
```

**Output**

```
10
```

**Starter code (MIPS (Mars 4.5)):**

```asm
.data
arr: .space 400              # Space for 100 integers

.text
.globl main

main:
    # Read n
    li $v0, 5
    syscall
    move $t0, $v0            # n

    # Read array
    la $t1, arr              # Base address
    li $t2, 0                # i = 0

read_loop:
    beq $t2, $t0, array_done

    li $v0, 5
    syscall

    sw $v0, 0($t1)

    addi $t1, $t1, 4
    addi $t2, $t2, 1
    j read_loop

array_done:

    #Your code here

    li $v0, 10
    syscall
```

---

### Question 2/4: Sum of Array Elements in MIPS

**Type:** Coding (MIPS (Mars 4.5)) · **Difficulty:** Easy · **Portal topic tag:** Stack Frames

**Original link:** https://my.newtonschool.co/playground/code/o4wqpvfiiorn

Complete the given MIPS assembly program to compute and print the **sum of all elements** in an array.

The array is already created and populated using the provided boilerplate code. Your task is to traverse the array, compute the sum of its elements, and print the final result.

**Goal:** Iterate through the array, accumulate the sum of all elements, and print the sum. Step through the program line by line and observe how the array pointer and accumulator register change during execution.

**Input:**

The first line contains an integer `n` `(1 ≤ n ≤ 100)`. The next `n` integers represent the elements of the array.

**Output:**

Print the sum of all array elements.

**Constraints:**

- Use the provided boilerplate code.
- Do not modify the input-reading code.
- Traverse the array using `lw`.
- Use registers to maintain the running sum.
- Print the answer using syscall `1`.

**Example:**

**Input**

```
5
10
20
30
40
50
```

**Output**

```
150
```

**Starter code (MIPS (Mars 4.5)):**

```asm
.data
arr: .space 400              # Space for 100 integers

.text
.globl main

main:
    # Read n
    li $v0, 5
    syscall
    move $t0, $v0            # n

    # Read array
    la $t1, arr              # Base address
    li $t2, 0                # i = 0

read_loop:
    beq $t2, $t0, array_done

    li $v0, 5
    syscall

    sw $v0, 0($t1)

    addi $t1, $t1, 4
    addi $t2, $t2, 1
    j read_loop

array_done:
    #Your code here
    

print_sum:
    move $a0, $t3

    li   $v0, 1
    syscall

    li $v0, 10
    syscall
```

---

### Question 3/4: Maximum Element in an Array in MIPS

**Type:** Coding (MIPS (Mars 4.5)) · **Difficulty:** Easy · **Portal topic tag:** Stack Frames

**Original link:** https://my.newtonschool.co/playground/code/mqxigcdag7g1

Complete the given MIPS assembly program to find and print the **maximum element** in an array.

The array is already created and populated using the provided boilerplate code. Your task is to traverse the array, determine the largest element, and print it.

**Goal:** Iterate through the array, compare each element with the current maximum, update the maximum when necessary, and print the final maximum value. Step through the program line by line and observe how the array pointer, loop counter, and maximum value register change during execution.

**Input:**

The first line contains an integer `n` `(1 ≤ n ≤ 100)`. The next `n` integers represent the elements of the array.

**Output:**

Print the maximum element of the array.

**Constraints:**

Use the provided boilerplate code. Do not modify the input-reading code. Traverse the array using `lw`. Store the current maximum in a register. Print the answer using syscall `1`.

**Example:**

**Input**

```
5
10
20
30
40
50
```

**Output**

```
50
```

**Starter code (MIPS (Mars 4.5)):**

```asm
.data
arr: .space 400              # Space for 100 integers

.text
.globl main

main:
    # Read n
    li $v0, 5
    syscall
    move $t0, $v0            # n

    # Read array
    la $t1, arr              # Base address
    li $t2, 0                # i = 0

read_loop:
    beq $t2, $t0, array_done

    li $v0, 5
    syscall

    sw $v0, 0($t1)

    addi $t1, $t1, 4
    addi $t2, $t2, 1
    j read_loop

array_done:

    #Your code here
    
print_max:
    move $a0, $t3

    li   $v0, 1
    syscall

    li $v0, 10
    syscall
```

---

### Question 4/4: Find the Sum from 0 to 9 in MIPS

**Type:** Coding (MIPS (Mars 4.5)) · **Difficulty:** Easy · **Portal topic tag:** Stack Frames

**Original link:** https://my.newtonschool.co/playground/code/lpoayd58baqj

Complete the given MIPS assembly program to calculate and print the **sum of numbers from 0 to 9**.

Your task is to use a loop to add all integers starting from `0` up to `9`, store the running sum in a register, and print the final result.

**Goal:** Initialize a counter and a sum variable, repeatedly add the counter value to the sum, increment the counter, and stop when the counter reaches `10`.

**Input:**

```
Not Applicable
```

**Output:**

Print the sum of numbers from `0` to `9`.

**Constraints:**

- Use a loop in MIPS.
- Store the running sum in a register.
- Increment the counter in each iteration.
- Print the final answer using syscall `1`.

**Example:**

**Input**

```
Not Applicable
```

` **Output**

```
45
```

**Starter code (MIPS (Mars 4.5)):**

```asm
.text
.globl main

main:
#Your code here

end:
    li $v0, 1
    move $a0, $t1
    syscall

    li $v0, 10
    syscall
```

---

## Topics covered

**Syllabus unit:** C-to-MIPS Translation: Control Flow, Loops & Functions (MIPS assembly)

- Memory access with `lw` and array base addresses, Q1
- Array traversal loops (sum, maximum), Q2, Q3
- Counting loops (sum 0..9), Q4
- Stepping through registers in MARS (register usage conventions), Q1 to Q4
