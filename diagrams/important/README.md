# The important diagrams

The short list out of the [[diagrams/README|full set of 164]]: the top 20 in the order of [[MCA_Study_Priority]], then 10 more that would leave a gap if skipped.

Tick the box once you can redraw the diagram from memory.

## Top 20

### 1. Datapath with its control unit
- [ ] drawn from memory · source: [L14, slide 23](../../notes/L14.pdf#page=23)
- Priority 1. Base of every datapath, control-signal and critical-path question. Draw PC, instruction memory, register file, ALU, data memory, the four MUXes and the control unit.

![Datapath with its control unit](01_single_cycle_datapath_with_control.png)

### 2. The pipelined datapath
- [ ] drawn from memory · source: [Lecture_17_MCA_Pipeline_Datapath_and_Registers, slide 5](../../notes/Lecture_17_MCA_Pipeline_Datapath_and_Registers.pdf#page=5)
- Priority 2. The same datapath cut into IF, ID, EX, MEM, WB by four registers.

![The pipelined datapath](02_pipelined_datapath.png)

### 3. The four pipeline registers
- [ ] drawn from memory · source: [Lecture_17_MCA_Pipeline_Datapath_and_Registers, slide 3](../../notes/Lecture_17_MCA_Pipeline_Datapath_and_Registers.pdf#page=3)
- Priority 2. What IF/ID, ID/EX, EX/MEM and MEM/WB each carry.

![The four pipeline registers](03_four_pipeline_registers.png)

### 4. Pipeline chart: 5 instructions, 9 cycles
- [ ] drawn from memory · source: [Lecture_17_MCA_Pipeline_Datapath_and_Registers, slide 7](../../notes/Lecture_17_MCA_Pipeline_Datapath_and_Registers.pdf#page=7)
- Priority 2. The staircase chart: instructions down, cycles across. Cycles = k + (N - 1).

![Pipeline chart: 5 instructions, 9 cycles](04_pipeline_chart_five_instructions.png)

### 5. Stalling: pipeline chart with bubbles
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 15](../../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=15)
- Priority 3. The same chart with bubbles: how a stall is drawn and what it costs.

![Stalling: pipeline chart with bubbles](05_stalling_with_bubbles.png)

### 6. Forwarding chart: one writer, four readers
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 19](../../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=19)
- Priority 3. Forwarding arrows on the chart: from EX/MEM, from MEM/WB, and the register-file case.

![Forwarding chart: one writer, four readers](06_forwarding_one_writer_four_readers.png)

### 7. The forwarding datapath
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 20](../../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=20)
- Priority 3. The two forwarding MUXes, ForwardA/ForwardB and the forwarding unit.

![The forwarding datapath](07_forwarding_datapath.png)

### 8. Load-use fix: one bubble, then forward
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 26](../../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=26)
- Priority 3. Load-use: one bubble, then forward from MEM/WB. Asked in almost every hazard question.

![Load-use fix: one bubble, then forward](08_load_use_bubble_then_forward.png)

### 9. Taken branch: three instructions flushed
- [ ] drawn from memory · source: [Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction, slide 9](../../notes/Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction.pdf#page=9)
- Priority 4. A taken branch decided in MEM flushes three instructions.

![Taken branch: three instructions flushed](09_branch_cost_three_flushed.png)

### 10. 2-bit saturating counter
- [ ] drawn from memory · source: [Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction, slide 17](../../notes/Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction.pdf#page=17)
- Priority 4. The four-state predictor diagram, with every T and N arrow.

![2-bit saturating counter](10_two_bit_saturating_counter.png)

### 11. Tag, index, offset
- [ ] drawn from memory · source: [Lecture_21_MCA_Lecture_18_Cache_Organisation, slide 14](../../notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf#page=14)
- Priority 5. The address bar split into tag, index, offset, with the three formulas.

![Tag, index, offset](11_tag_index_offset.png)

### 12. Direct-mapped vs 2-way vs fully associative
- [ ] drawn from memory · source: [Lecture_21_MCA_Lecture_18_Cache_Organisation, slide 18](../../notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf#page=18)
- Priority 5. The same seats arranged three ways: rows, seats per row, tag checks.

![Direct-mapped vs 2-way vs fully associative](12_direct_vs_set_vs_fully_associative.png)

### 13. Cache lookup in a 2-way cache
- [ ] drawn from memory · source: [Lecture_21_MCA_Lecture_18_Cache_Organisation, slide 20](../../notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf#page=20)
- Priority 5. A lookup in a 2-way cache: pick the row, compare both tags, hit or miss.

![Cache lookup in a 2-way cache](13_cache_lookup_2_way.png)

### 14. The store path as a flowchart
- [ ] drawn from memory · source: [Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT, slide 17](../../notes/Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT.pdf#page=17)
- Priority 6. Write-back + write-allocate against write-through + no-write-allocate, as two flowcharts.

![The store path as a flowchart](14_store_path_flowchart.png)

### 15. AMAT funnel: 10,000 accesses down the hierarchy
- [ ] drawn from memory · source: [Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT, slide 21](../../notes/Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT.pdf#page=21)
- Priority 6. The funnel behind multi-level AMAT and local vs global miss rate (a Contest 2 puzzle type).

![AMAT funnel: 10,000 accesses down the hierarchy](15_amat_funnel.png)

### 16. Pages, frames and disk
- [ ] drawn from memory · source: [Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB, slide 10](../../notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf#page=10)
- Priority 7. Virtual pages mapped to physical frames, with one page on disk.

![Pages, frames and disk](16_pages_and_frames.png)

### 17. Full journey of one address (TLB, page table, fault)
- [ ] drawn from memory · source: [Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB, slide 25](../../notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf#page=25)
- Priority 7. TLB hit, TLB miss with a page-table walk, page fault: one flowchart (a Contest 2 puzzle type).

![Full journey of one address (TLB, page table, fault)](17_tlb_full_journey_flowchart.png)

### 18. The memory hierarchy pyramid
- [ ] drawn from memory · source: [Lecture_20_MCA_Lecture_17_Memory_Wall, slide 21](../../notes/Lecture_20_MCA_Lecture_17_Memory_Wall.pdf#page=21)
- Priority 8. Registers, L1, L2, L3, DRAM, disk with size and speed.

![The memory hierarchy pyramid](18_memory_hierarchy_pyramid.png)

### 19. The coherence bug, step by step
- [ ] drawn from memory · source: [Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II, slide 21](../../notes/Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II.pdf#page=21)
- Priority 9. Two cores, one variable, a stale copy: why coherence is needed.

![The coherence bug, step by step](19_coherence_bug.png)

### 20. MESI: four states from two questions
- [ ] drawn from memory · source: [Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II, slide 24](../../notes/Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II.pdf#page=24)
- Priority 9. The M, E, S, I grid. The decks have no transition diagram, so practise the transitions from the bank's MESI traces.

![MESI: four states from two questions](20_mesi_four_states.png)

## Also essential

### 21. The hazard detection unit
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 27](../../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=27)
- Where the load-use stall is detected and what it freezes (PC, IF/ID) and zeroes (control).

![The hazard detection unit](21_hazard_detection_unit.png)

### 22. Virtual address = VPN + offset
- [ ] drawn from memory · source: [Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB, slide 16](../../notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf#page=16)
- The virtual address split into VPN and offset; pairs with the TLB flowchart.

![Virtual address = VPN + offset](22_vpn_and_offset.png)

### 23. Anatomy of an FSM: Mealy and Moore
- [ ] drawn from memory · source: [L8, slide 5](../../notes/L8.pdf#page=5)
- Mealy vs Moore block diagrams. FSMs are the most-asked topic of the first half.

![Anatomy of an FSM: Mealy and Moore](23_fsm_anatomy_mealy_moore.png)

### 24. Register file: two reads, one write
- [ ] drawn from memory · source: [L8, slide 19](../../notes/L8.pdf#page=19)
- Two read ports, one write port; reads combinational, writes clocked.

![Register file: two reads, one write](24_register_file.png)

### 25. SR latch (NOR)
- [ ] drawn from memory · source: [L5, slide 9](../../notes/L5.pdf#page=9)
- Cross-coupled NOR gates and the forbidden state S = R = 1.

![SR latch (NOR)](25_sr_latch_nor.png)

### 26. Master-slave D flip-flop
- [ ] drawn from memory · source: [L6, slide 4](../../notes/L6.pdf#page=4)
- Two D latches on opposite clock phases: the latch vs flip-flop answer.

![Master-slave D flip-flop](26_master_slave_d_flip_flop.png)

### 27. SRAM cell vs DRAM cell
- [ ] drawn from memory · source: [Lecture_20_MCA_Lecture_17_Memory_Wall, slide 16](../../notes/Lecture_20_MCA_Lecture_17_Memory_Wall.pdf#page=16)
- 6T SRAM cell and 1T1C DRAM cell side by side.

![SRAM cell vs DRAM cell](27_sram_vs_dram_cells.png)

### 28. Von Neumann architecture
- [ ] drawn from memory · source: [Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard, slide 7](../../notes/Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard.pdf#page=7)
- One memory, one bus.

![Von Neumann architecture](28_von_neumann.png)

### 29. Harvard architecture
- [ ] drawn from memory · source: [Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard, slide 17](../../notes/Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard.pdf#page=17)
- Separate instruction and data memories and buses; draw it next to Von Neumann.

![Harvard architecture](29_harvard.png)

### 30. 4:1 MUX from three 2:1 MUXes
- [ ] drawn from memory · source: [L2, slide 10](../../notes/L2.pdf#page=10)
- N:1 MUX from N - 1 two-input MUXes, asked three times so far.

![4:1 MUX from three 2:1 MUXes](30_mux_4to1_from_2to1.png)
