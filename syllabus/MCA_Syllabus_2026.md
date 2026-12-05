# MCA Syllabus 2026 (exam-wise)

Source: Google Doc "Copy of <MCA> Syllabus 2026" (all 3 tabs: Contest 1, Mid Sem, Contest 2).
PDF copy: `MCA_Syllabus_2026_Contest1_MidSem_Contest2.pdf`

---

## Tab 1 — Contest 1

### Lectures

- The Abstraction Stack
- Boolean Logic Basics: AND, OR, NOT, XOR Gates
- Truth Tables
- Boolean Laws & Simplification
- Worked Simplification Examples

- Motivation for Minimisation (Cost/Power)
- Canonical Forms: SOP and POS
- Karnaugh Maps
- DeMorgan's Theorems and Bubble Pushing
- Universal Gates (NAND/NOR) Demonstration
- Don't-Cares in K-Maps

- From Gates to Reusable Blocks
- Multiplexers
- Cascading
- Demultiplexers
- n-to-2^n Decoders
- Half Adder
- Full Adder
- Ripple Carry Adder

- Number Systems
- Binary, Decimal, Hex Conversions
- Signed Representations Overview
- Two's Complement
- Negation and Range
- Sign Extension
- Binary Addition and Subtraction
- Overflow Detection Rules

- Combinational vs Sequential Circuits
- SR Latch: Structure and Forbidden State
- D-Latch (Level-Triggered)
- D Flip-Flop (Edge-Triggered)
- Setup Time, Hold Time, Metastability

- Scaling from Flip-Flops to Registers
- Registers: Load Enable, Reset
- Asynchronous (Ripple) vs Synchronous Counters
- 4-bit Synchronous Up-Counter Design
- Shift Registers: SISO, SIPO, PISO, PIPO

- From Registers to Register Files
- Register File Architecture (1 Write, 2 Read)
- Introduction to Finite State Machines
- Moore vs Mealy Machines
- Sequence Detector

- SRAM & DRAM

- From Gates to a Complete Machine
- Von Neumann Architecture: Structure and History
- The Von Neumann Bottleneck
- Harvard Architecture: Separate I & D Memories
- Modified Harvard in Modern CPUs

### Labs

- Verilog programming of any concept covered in Lectures

---

## Tab 2 — Mid Sem

### Digital Foundations I: Boolean Algebra
- Course Introduction and Roadmap
- Why Architecture Matters - The Abstraction Stack
- Boolean Logic Basics: AND, OR, NOT, XOR Gates
- Truth Tables
- Boolean Laws & Simplification
- Worked Simplification Examples

### Logic Minimisation & Universal Gates
- Motivation for Minimisation (Cost/Power)
- Canonical Forms: SOP and POS
- Karnaugh Maps: 2, 3, and 4 Variables
- DeMorgan's Theorems and Bubble Pushing
- Universal Gates (NAND/NOR) Demonstration
- Don't-Cares in K-Maps

### Combinational Building Blocks
- Motivation - From Gates to Reusable Blocks
- Multiplexers: 2:1, 4:1, and Cascading
- Demultiplexers and n-to-2^n Decoders
- Half Adder Design
- Full Adder Design
- CPU Preview - ALU and Register File

### Number Systems & Two's Complement
- Number Systems: Binary, Decimal, Hex Conversions
- Signed Representations Overview
- Two's Complement Deep Dive: Negation and Range
- Sign Extension
- Binary Addition and Subtraction
- Overflow Detection Rules

### Latches, Flip-Flops & Timing
- Combinational vs Sequential Circuits
- SR Latch: Structure and Forbidden State
- D-Latch (Level-Triggered)
- D Flip-Flop (Edge-Triggered)
- Setup Time, Hold Time, Metastability

### Registers, Counters & Shift Registers
- Scaling from Flip-Flops to Registers
- Registers: Load Enable, Reset, CPU Preview
- Asynchronous (Ripple) vs Synchronous Counters
- 4-bit Synchronous Up-Counter Design
- Shift Registers: SISO, SIPO, PISO, PIPO

### Register Files & Finite State Machines
- From Registers to Register Files
- Register File Architecture (1 Write, 2 Read)
- Introduction to Finite State Machines
- Moore vs Mealy Machines
- Worked Example: Sequence Detector (1011)

### SRAM vs DRAM & The Memory Stack
- Register Files; Need for Bigger Memory
- SRAM: 6T Cell Structure and Behaviour
- DRAM: 1T1C Cell, Refresh, Destructive Read
- SRAM vs DRAM Comparison
- Memory Hierarchy + The Memory Wall (Preview)

### Von Neumann vs Harvard Architectures
- From Gates to a Complete Machine
- Von Neumann Architecture: Structure and History
- The Von Neumann Bottleneck
- Harvard Architecture: Separate I & D Memories
- Modified Harvard in Modern CPUs

### CISC vs RISC: Design Philosophies
- Recap of Von Neumann/Harvard + Setup
- RISC vs CISC: Definitions and Design Goals
- Historical Context: VAX, x86, MIPS, ARM, RISC-V
- Compiler Implications and Code Density
- Modern Reality: Micro-ops in x86
- Trends: RISC-V Open ISA and AI Accelerators

### MIPS32 & RISC-V: Registers and Instruction Formats
- Why MIPS for Teaching
- MIPS Register Set and Conventions
- R-Format (Register-Register)
- I-Format (Immediate, Loads, Stores, Branches)
- J-Format (Jumps)
- RISC-V's Modular ISA Model

### C-to-MIPS Translation: Control Flow, Loops & Functions
- Recap of Formats; Translation Pattern
- If/Else and Conditional Branching
- Loops: While and For
- Calling Convention: $a, $v, $ra
- Stack Frames: Leaf vs Non-Leaf Functions

### Fetch-Decode-Execute & Single-Cycle MIPS Datapath
- Recap: ISA → Hardware
- The Fetch-Decode-Execute Cycle
- Building the Datapath: PC, IMem, RegFile, ALU, DMem
- Tracing Different Instruction Types
- Critical Path and Clock Period

### Introduction to Pipelining: 5-Stage MIPS Pipeline
- Recap of Single-Cycle; Problem with That Approach
- Pipelining Intuition: The Laundry Analogy
- The 5-Stage MIPS Pipeline + Pipeline Registers
- Pipeline Diagrams
- Throughput, Latency, and Ideal Speedup
- Hazards Preview

### Pipeline Hazards: Data Hazards & Forwarding
- Hazard Taxonomy: Structural, Data, Control
- RAW, WAR, WAW; Why Only RAW for In-Order
- Naive Solution: Stalls (Bubbles)
- Forwarding (Bypassing)
- The Load-Use Hazard: Forwarding + Stall
- Compiler Scheduling

---

## Tab 3 — Contest 2

### Introduction to Pipelining: 5-Stage MIPS Pipeline
- Recap of Single-Cycle; Problem with That Approach
- Pipelining Intuition: The Laundry Analogy
- The 5-Stage MIPS Pipeline + Pipeline Registers
- Pipeline Diagrams
- Throughput, Latency, and Ideal Speedup
- Hazards Preview

### Pipeline Hazards: Data Hazards & Forwarding
- Hazard Taxonomy: Structural, Data, Control
- RAW, WAR, WAW; Why Only RAW for In-Order
- Naive Solution: Stalls (Bubbles)
- Forwarding (Bypassing)
- The Load-Use Hazard: Forwarding + Stall
- Compiler Scheduling

### Control Hazards, Branch Prediction, CPI/IPC & Amdahl's Law
- Control Hazards from Branches
- Static Branch Prediction
- Dynamic Prediction: 1-bit and 2-bit Predictors
- CPI, IPC, MIPS as Performance Metrics
- Amdahl's Law and Worked Examples

### The Memory Wall, DRAM Latency & Locality
- Recap of Memory Hierarchy; The Memory Wall
- Why DRAM is Slow: Physical Organisation
- Locality Principles: Temporal and Spatial
- How Caches Exploit Locality
- AMAT and Preview of Cache Organisation

### Cache Organisation: Direct-Mapped & Set-Associative
- Recap; Cache Anatomy (Lines, Tags, Valid Bits)
- Address Breakdown: Tag / Index / Offset
- Direct-Mapped Caches
- N-Way Set-Associative Caches
- Fully Associative + The Three Cs

### Replacement, Write Policies & Multi-Level AMAT
- Replacement Policies: LRU, FIFO, Random
- Belady's Optimal (Theoretical Reference)
- Write Policies: Write-Through vs Write-Back
- Write-Allocate vs No-Write-Allocate
- AMAT in Multi-Level Hierarchies

### Virtual Memory: Pages, Page Tables & TLBs
- Why Virtual Memory? Process Isolation, Larger AS
- Pages, Frames, Page Table Structure
- Address Translation Step by Step
- The TLB as a Translation Cache
- Page Faults and OS Interaction

### End of Single-Core Scaling: Multicore & MESI
- Dennard Scaling and Its Collapse
- The Power Wall and the Shift to Multicore
- The Cache Coherence Problem
- MESI Protocol: States and Transitions
- Snooping vs Directory-Based Coherence
