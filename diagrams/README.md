# Diagrams to practise for the End Sem

**Short on time? Start with [[diagrams/important/README|the 30 that matter most]].**

164 diagram slides cut straight from the lecture decks in `notes/`, grouped by the six modules of [[MCA_Topic_Map]].

- ★ marks the 61 to draw by hand first. They are the ones a Section C answer ("half-page explanation with a diagram") is most likely to need.
- Each heading links to the slide it came from, so the surrounding slides are one click away.
- Tick the box once you can redraw the diagram from memory.

Rebuilt by `_raw/tools/build_diagrams.py`; the list of slides lives in that script.

## Draw these first

- **1. Digital Foundations:** [4-variable K-map (pair, quad, octet)](1_Digital_Foundations/10_kmap_4_variable.png) · [K-map wrap-around and four corners](1_Digital_Foundations/11_kmap_wrap_around.png) · [NOT from NAND](1_Digital_Foundations/14_not_from_nand.png) · [AND from NAND](1_Digital_Foundations/15_and_from_nand.png) · [OR from NAND](1_Digital_Foundations/16_or_from_nand.png) · [2:1 MUX built from gates](1_Digital_Foundations/18_mux_2to1_from_gates.png) · [4:1 MUX from three 2:1 MUXes](1_Digital_Foundations/20_mux_4to1_from_2to1.png) · [Half adder](1_Digital_Foundations/26_half_adder.png) · [Full adder](1_Digital_Foundations/27_full_adder.png) · [Full adder = two half adders + OR](1_Digital_Foundations/28_full_adder_from_half_adders.png) · [Ripple-carry adder](1_Digital_Foundations/29_ripple_carry_adder.png)
- **2. Sequential Circuits & Memory:** [SR latch (NOR)](2_Sequential_Circuits_and_Memory/02_sr_latch_nor.png) · [D latch](2_Sequential_Circuits_and_Memory/04_d_latch.png) · [Master-slave D flip-flop](2_Sequential_Circuits_and_Memory/06_master_slave_d_flip_flop.png) · [Setup time and hold time](2_Sequential_Circuits_and_Memory/07_setup_and_hold_time.png) · [Reading a D flip-flop waveform](2_Sequential_Circuits_and_Memory/08_d_flip_flop_waveform.png) · [Load enable (MUX + flip-flop)](2_Sequential_Circuits_and_Memory/16_register_load_enable.png) · [Ripple (asynchronous) counter](2_Sequential_Circuits_and_Memory/19_ripple_counter.png) · [Synchronous counter](2_Sequential_Circuits_and_Memory/20_synchronous_counter.png) · [Anatomy of an FSM: Mealy and Moore](2_Sequential_Circuits_and_Memory/21_fsm_anatomy_mealy_moore.png) · [State diagram (traffic light)](2_Sequential_Circuits_and_Memory/22_fsm_state_diagram.png) · [Register file: two reads, one write](2_Sequential_Circuits_and_Memory/26_register_file.png) · [6T SRAM cell](2_Sequential_Circuits_and_Memory/27_sram_6t_cell.png) · [1T1C DRAM cell](2_Sequential_Circuits_and_Memory/28_dram_1t1c_cell.png)
- **3. Computer Organisation & ISA:** [Von Neumann architecture](3_Computer_Organisation_and_ISA/01_von_neumann.png) · [Harvard architecture](3_Computer_Organisation_and_ISA/03_harvard.png) · [Modified Harvard (split L1-I / L1-D)](3_Computer_Organisation_and_ISA/05_modified_harvard.png) · [MIPS R, I and J formats side by side](3_Computer_Organisation_and_ISA/09_mips_formats_r_i_j.png) · [The stack grows downward](3_Computer_Organisation_and_ISA/15_stack_grows_downward.png)
- **4. CPU Datapath & Pipelining:** [The complete single-cycle datapath](4_CPU_Datapath_and_Pipelining/08_single_cycle_datapath.png) · [Datapath with its control unit](4_CPU_Datapath_and_Pipelining/09_single_cycle_datapath_with_control.png) · [The four pipeline registers](4_CPU_Datapath_and_Pipelining/15_four_pipeline_registers.png) · [The pipelined datapath](4_CPU_Datapath_and_Pipelining/17_pipelined_datapath.png) · [Pipeline chart: 5 instructions, 9 cycles](4_CPU_Datapath_and_Pipelining/18_pipeline_chart_five_instructions.png) · [The data hazard (collision)](4_CPU_Datapath_and_Pipelining/22_data_hazard_collision.png) · [Stalling: pipeline chart with bubbles](4_CPU_Datapath_and_Pipelining/27_stalling_with_bubbles.png) · [Forwarding chart: one writer, four readers](4_CPU_Datapath_and_Pipelining/28_forwarding_one_writer_four_readers.png) · [The forwarding datapath](4_CPU_Datapath_and_Pipelining/29_forwarding_datapath.png) · [Load-use: the value is born too late](4_CPU_Datapath_and_Pipelining/31_load_use_hazard.png) · [Load-use fix: one bubble, then forward](4_CPU_Datapath_and_Pipelining/32_load_use_bubble_then_forward.png) · [The hazard detection unit](4_CPU_Datapath_and_Pipelining/33_hazard_detection_unit.png) · [Taken branch: three instructions flushed](4_CPU_Datapath_and_Pipelining/36_branch_cost_three_flushed.png) · [Branch fix 2: assume not taken](4_CPU_Datapath_and_Pipelining/38_predict_not_taken.png) · [2-bit saturating counter](4_CPU_Datapath_and_Pipelining/41_two_bit_saturating_counter.png)
- **5. Memory Hierarchy & Cache:** [The memory hierarchy pyramid](5_Memory_Hierarchy_and_Cache/04_memory_hierarchy_pyramid.png) · [Direct-mapped toy cache (blocks to slots)](5_Memory_Hierarchy_and_Cache/06_direct_mapped_toy_cache.png) · [What one cache line stores (V, D, tag, data)](5_Memory_Hierarchy_and_Cache/07_cache_line_contents.png) · [Tag, index, offset](5_Memory_Hierarchy_and_Cache/09_tag_index_offset.png) · [Direct-mapped vs 2-way vs fully associative](5_Memory_Hierarchy_and_Cache/10_direct_vs_set_vs_fully_associative.png) · [Cache lookup in a 2-way cache](5_Memory_Hierarchy_and_Cache/12_cache_lookup_2_way.png) · [LRU: keeping the set in order of last use](5_Memory_Hierarchy_and_Cache/15_lru_order.png) · [The store path as a flowchart](5_Memory_Hierarchy_and_Cache/19_store_path_flowchart.png) · [AMAT funnel: 10,000 accesses down the hierarchy](5_Memory_Hierarchy_and_Cache/20_amat_funnel.png) · [Pages, frames and disk](5_Memory_Hierarchy_and_Cache/22_pages_and_frames.png) · [The page table as an array](5_Memory_Hierarchy_and_Cache/24_page_table.png) · [Virtual address = VPN + offset](5_Memory_Hierarchy_and_Cache/27_vpn_and_offset.png) · [Full journey of one address (TLB, page table, fault)](5_Memory_Hierarchy_and_Cache/29_tlb_full_journey_flowchart.png)
- **6. Parallelism, Multicore & Modern Architectures:** [Every core has its own private cache](6_Parallelism_and_Multicore/01_private_caches_shared_l3.png) · [The coherence bug, step by step](6_Parallelism_and_Multicore/02_coherence_bug.png) · [MESI: four states from two questions](6_Parallelism_and_Multicore/03_mesi_four_states.png) · [Snooping on a shared bus](6_Parallelism_and_Multicore/05_snooping_bus.png)

## 1. Digital Foundations

### The abstraction stack
- [ ] drawn from memory · source: [L0, slide 12](../notes/L0.pdf#page=12)

![The abstraction stack](1_Digital_Foundations/01_abstraction_stack.png)

### NOT gate
- [ ] drawn from memory · source: [L0, slide 17](../notes/L0.pdf#page=17)

![NOT gate](1_Digital_Foundations/02_not_gate.png)

### AND gate
- [ ] drawn from memory · source: [L0, slide 18](../notes/L0.pdf#page=18)

![AND gate](1_Digital_Foundations/03_and_gate.png)

### OR gate
- [ ] drawn from memory · source: [L0, slide 19](../notes/L0.pdf#page=19)

![OR gate](1_Digital_Foundations/04_or_gate.png)

### NAND gate
- [ ] drawn from memory · source: [L0, slide 20](../notes/L0.pdf#page=20)

![NAND gate](1_Digital_Foundations/05_nand_gate.png)

### NOR gate
- [ ] drawn from memory · source: [L0, slide 21](../notes/L0.pdf#page=21)

![NOR gate](1_Digital_Foundations/06_nor_gate.png)

### XOR gate
- [ ] drawn from memory · source: [L0, slide 22](../notes/L0.pdf#page=22)

![XOR gate](1_Digital_Foundations/07_xor_gate.png)

### XNOR gate
- [ ] drawn from memory · source: [L0, slide 23](../notes/L0.pdf#page=23)

![XNOR gate](1_Digital_Foundations/08_xnor_gate.png)

### 3-variable K-map
- [ ] drawn from memory · source: [L1, slide 13](../notes/L1.pdf#page=13)

![3-variable K-map](1_Digital_Foundations/09_kmap_3_variable.png)

### ★ 4-variable K-map (pair, quad, octet)
- [ ] drawn from memory · source: [L1, slide 14](../notes/L1.pdf#page=14)

![4-variable K-map (pair, quad, octet)](1_Digital_Foundations/10_kmap_4_variable.png)

### ★ K-map wrap-around and four corners
- [ ] drawn from memory · source: [L1, slide 15](../notes/L1.pdf#page=15)

![K-map wrap-around and four corners](1_Digital_Foundations/11_kmap_wrap_around.png)

### K-map with don't-cares
- [ ] drawn from memory · source: [L1, slide 16](../notes/L1.pdf#page=16)

![K-map with don't-cares](1_Digital_Foundations/12_kmap_dont_care.png)

### Bubble pushing (DeMorgan as a picture)
- [ ] drawn from memory · source: [L1, slide 20](../notes/L1.pdf#page=20)

![Bubble pushing (DeMorgan as a picture)](1_Digital_Foundations/13_bubble_pushing.png)

### ★ NOT from NAND
- [ ] drawn from memory · source: [L1, slide 24](../notes/L1.pdf#page=24)

![NOT from NAND](1_Digital_Foundations/14_not_from_nand.png)

### ★ AND from NAND
- [ ] drawn from memory · source: [L1, slide 25](../notes/L1.pdf#page=25)

![AND from NAND](1_Digital_Foundations/15_and_from_nand.png)

### ★ OR from NAND
- [ ] drawn from memory · source: [L1, slide 26](../notes/L1.pdf#page=26)

![OR from NAND](1_Digital_Foundations/16_or_from_nand.png)

### 2:1 multiplexer
- [ ] drawn from memory · source: [L2, slide 7](../notes/L2.pdf#page=7)

![2:1 multiplexer](1_Digital_Foundations/17_mux_2to1.png)

### ★ 2:1 MUX built from gates
- [ ] drawn from memory · source: [L2, slide 8](../notes/L2.pdf#page=8)

![2:1 MUX built from gates](1_Digital_Foundations/18_mux_2to1_from_gates.png)

### 4:1 multiplexer
- [ ] drawn from memory · source: [L2, slide 9](../notes/L2.pdf#page=9)

![4:1 multiplexer](1_Digital_Foundations/19_mux_4to1.png)

### ★ 4:1 MUX from three 2:1 MUXes
- [ ] drawn from memory · source: [L2, slide 10](../notes/L2.pdf#page=10)

![4:1 MUX from three 2:1 MUXes](1_Digital_Foundations/20_mux_4to1_from_2to1.png)

### 1:4 demultiplexer
- [ ] drawn from memory · source: [L2, slide 13](../notes/L2.pdf#page=13)

![1:4 demultiplexer](1_Digital_Foundations/21_demux_1to4.png)

### 1:4 DEMUX at gate level
- [ ] drawn from memory · source: [L2, slide 14](../notes/L2.pdf#page=14)

![1:4 DEMUX at gate level](1_Digital_Foundations/22_demux_1to4_gates.png)

### 2-to-4 decoder
- [ ] drawn from memory · source: [L3, slide 2](../notes/L3.pdf#page=2)

![2-to-4 decoder](1_Digital_Foundations/23_decoder_2to4.png)

### 3-to-8 decoder block diagram
- [ ] drawn from memory · source: [L3, slide 3](../notes/L3.pdf#page=3)

![3-to-8 decoder block diagram](1_Digital_Foundations/24_decoder_3to8_block.png)

### Inside a 3-to-8 decoder
- [ ] drawn from memory · source: [L3, slide 5](../notes/L3.pdf#page=5)

![Inside a 3-to-8 decoder](1_Digital_Foundations/25_decoder_3to8_gates.png)

### ★ Half adder
- [ ] drawn from memory · source: [L3, slide 9](../notes/L3.pdf#page=9)

![Half adder](1_Digital_Foundations/26_half_adder.png)

### ★ Full adder
- [ ] drawn from memory · source: [L3, slide 10](../notes/L3.pdf#page=10)

![Full adder](1_Digital_Foundations/27_full_adder.png)

### ★ Full adder = two half adders + OR
- [ ] drawn from memory · source: [L3, slide 11](../notes/L3.pdf#page=11)

![Full adder = two half adders + OR](1_Digital_Foundations/28_full_adder_from_half_adders.png)

### ★ Ripple-carry adder
- [ ] drawn from memory · source: [L3, slide 12](../notes/L3.pdf#page=12)

![Ripple-carry adder](1_Digital_Foundations/29_ripple_carry_adder.png)

### Two's complement number wheel
- [ ] drawn from memory · source: [L4, slide 16](../notes/L4.pdf#page=16)

![Two's complement number wheel](1_Digital_Foundations/30_twos_complement_number_wheel.png)

## 2. Sequential Circuits & Memory

### Bistable element (two inverters in a loop)
- [ ] drawn from memory · source: [L5, slide 7](../notes/L5.pdf#page=7)

![Bistable element (two inverters in a loop)](2_Sequential_Circuits_and_Memory/01_bistable_element.png)

### ★ SR latch (NOR)
- [ ] drawn from memory · source: [L5, slide 9](../notes/L5.pdf#page=9)

![SR latch (NOR)](2_Sequential_Circuits_and_Memory/02_sr_latch_nor.png)

### SR latch (NAND, active-low)
- [ ] drawn from memory · source: [L5, slide 12](../notes/L5.pdf#page=12)

![SR latch (NAND, active-low)](2_Sequential_Circuits_and_Memory/03_sr_latch_nand.png)

### ★ D latch
- [ ] drawn from memory · source: [L5, slide 13](../notes/L5.pdf#page=13)

![D latch](2_Sequential_Circuits_and_Memory/04_d_latch.png)

### D latch transparency waveform
- [ ] drawn from memory · source: [L5, slide 14](../notes/L5.pdf#page=14)

![D latch transparency waveform](2_Sequential_Circuits_and_Memory/05_d_latch_waveform.png)

### ★ Master-slave D flip-flop
- [ ] drawn from memory · source: [L6, slide 4](../notes/L6.pdf#page=4)

![Master-slave D flip-flop](2_Sequential_Circuits_and_Memory/06_master_slave_d_flip_flop.png)

### ★ Setup time and hold time
- [ ] drawn from memory · source: [L6, slide 7](../notes/L6.pdf#page=7)

![Setup time and hold time](2_Sequential_Circuits_and_Memory/07_setup_and_hold_time.png)

### ★ Reading a D flip-flop waveform
- [ ] drawn from memory · source: [L6, slide 12](../notes/L6.pdf#page=12)

![Reading a D flip-flop waveform](2_Sequential_Circuits_and_Memory/08_d_flip_flop_waveform.png)

### Latch vs flip-flop waveform
- [ ] drawn from memory · source: [L7, slide 6](../notes/L7.pdf#page=6)

![Latch vs flip-flop waveform](2_Sequential_Circuits_and_Memory/09_latch_vs_flip_flop_waveform.png)

### D flip-flop symbol and table
- [ ] drawn from memory · source: [L7, slide 8](../notes/L7.pdf#page=8)

![D flip-flop symbol and table](2_Sequential_Circuits_and_Memory/10_d_flip_flop_symbol.png)

### JK flip-flop
- [ ] drawn from memory · source: [L7, slide 9](../notes/L7.pdf#page=9)

![JK flip-flop](2_Sequential_Circuits_and_Memory/11_jk_flip_flop.png)

### T flip-flop (and how to build one)
- [ ] drawn from memory · source: [L7, slide 10](../notes/L7.pdf#page=10)

![T flip-flop (and how to build one)](2_Sequential_Circuits_and_Memory/12_t_flip_flop.png)

### Toggle flip-flop as divide-by-2
- [ ] drawn from memory · source: [L7, slide 11](../notes/L7.pdf#page=11)

![Toggle flip-flop as divide-by-2](2_Sequential_Circuits_and_Memory/13_divide_by_2_waveform.png)

### Preset, clear and reset
- [ ] drawn from memory · source: [L7, slide 13](../notes/L7.pdf#page=13)

![Preset, clear and reset](2_Sequential_Circuits_and_Memory/14_preset_and_clear.png)

### 8-bit register from D flip-flops
- [ ] drawn from memory · source: [L7, slide 15](../notes/L7.pdf#page=15)

![8-bit register from D flip-flops](2_Sequential_Circuits_and_Memory/15_register_8_bit.png)

### ★ Load enable (MUX + flip-flop)
- [ ] drawn from memory · source: [L7, slide 17](../notes/L7.pdf#page=17)

![Load enable (MUX + flip-flop)](2_Sequential_Circuits_and_Memory/16_register_load_enable.png)

### Shift register
- [ ] drawn from memory · source: [L7, slide 18](../notes/L7.pdf#page=18)

![Shift register](2_Sequential_Circuits_and_Memory/17_shift_register.png)

### Counter bits as waveforms
- [ ] drawn from memory · source: [Lecture_09_MCA_Lecture_6_Counters, slide 4](../notes/Lecture_09_MCA_Lecture_6_Counters.pdf#page=4)

![Counter bits as waveforms](2_Sequential_Circuits_and_Memory/18_counter_waveforms.png)

### ★ Ripple (asynchronous) counter
- [ ] drawn from memory · source: [Lecture_09_MCA_Lecture_6_Counters, slide 5](../notes/Lecture_09_MCA_Lecture_6_Counters.pdf#page=5)

![Ripple (asynchronous) counter](2_Sequential_Circuits_and_Memory/19_ripple_counter.png)

### ★ Synchronous counter
- [ ] drawn from memory · source: [Lecture_09_MCA_Lecture_6_Counters, slide 7](../notes/Lecture_09_MCA_Lecture_6_Counters.pdf#page=7)

![Synchronous counter](2_Sequential_Circuits_and_Memory/20_synchronous_counter.png)

### ★ Anatomy of an FSM: Mealy and Moore
- [ ] drawn from memory · source: [L8, slide 5](../notes/L8.pdf#page=5)

![Anatomy of an FSM: Mealy and Moore](2_Sequential_Circuits_and_Memory/21_fsm_anatomy_mealy_moore.png)

### ★ State diagram (traffic light)
- [ ] drawn from memory · source: [L8, slide 7](../notes/L8.pdf#page=7)

![State diagram (traffic light)](2_Sequential_Circuits_and_Memory/22_fsm_state_diagram.png)

### Control (FSM) + datapath
- [ ] drawn from memory · source: [L8, slide 11](../notes/L8.pdf#page=11)

![Control (FSM) + datapath](2_Sequential_Circuits_and_Memory/23_control_plus_datapath.png)

### Register file write port (decoder + enable)
- [ ] drawn from memory · source: [L8, slide 17](../notes/L8.pdf#page=17)

![Register file write port (decoder + enable)](2_Sequential_Circuits_and_Memory/24_register_file_write_port.png)

### Register file read ports (two MUXes)
- [ ] drawn from memory · source: [L8, slide 18](../notes/L8.pdf#page=18)

![Register file read ports (two MUXes)](2_Sequential_Circuits_and_Memory/25_register_file_read_ports.png)

### ★ Register file: two reads, one write
- [ ] drawn from memory · source: [L8, slide 19](../notes/L8.pdf#page=19)

![Register file: two reads, one write](2_Sequential_Circuits_and_Memory/26_register_file.png)

### ★ 6T SRAM cell
- [ ] drawn from memory · source: [L9, slide 6](../notes/L9.pdf#page=6)

![6T SRAM cell](2_Sequential_Circuits_and_Memory/27_sram_6t_cell.png)

### ★ 1T1C DRAM cell
- [ ] drawn from memory · source: [L9, slide 12](../notes/L9.pdf#page=12)

![1T1C DRAM cell](2_Sequential_Circuits_and_Memory/28_dram_1t1c_cell.png)

## 3. Computer Organisation & ISA

### ★ Von Neumann architecture
- [ ] drawn from memory · source: [Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard, slide 7](../notes/Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard.pdf#page=7)

![Von Neumann architecture](3_Computer_Organisation_and_ISA/01_von_neumann.png)

### The Von Neumann bottleneck
- [ ] drawn from memory · source: [Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard, slide 12](../notes/Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard.pdf#page=12)

![The Von Neumann bottleneck](3_Computer_Organisation_and_ISA/02_von_neumann_bottleneck.png)

### ★ Harvard architecture
- [ ] drawn from memory · source: [Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard, slide 17](../notes/Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard.pdf#page=17)

![Harvard architecture](3_Computer_Organisation_and_ISA/03_harvard.png)

### Von Neumann vs Harvard timeline
- [ ] drawn from memory · source: [Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard, slide 20](../notes/Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard.pdf#page=20)

![Von Neumann vs Harvard timeline](3_Computer_Organisation_and_ISA/04_one_cycle_two_transfers.png)

### ★ Modified Harvard (split L1-I / L1-D)
- [ ] drawn from memory · source: [Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard, slide 25](../notes/Lecture_11_MCA_Lecture_9_Von_Neumann_vs_Harvard.pdf#page=25)

![Modified Harvard (split L1-I / L1-D)](3_Computer_Organisation_and_ISA/05_modified_harvard.png)

### The ISA as the hardware/software contract
- [ ] drawn from memory · source: [L11, slide 23](../notes/L11.pdf#page=23)

![The ISA as the hardware/software contract](3_Computer_Organisation_and_ISA/06_isa_contract.png)

### Fixed-width vs variable-length encoding
- [ ] drawn from memory · source: [L11, slide 28](../notes/L11.pdf#page=28)

![Fixed-width vs variable-length encoding](3_Computer_Organisation_and_ISA/07_fixed_vs_variable_encoding.png)

### x86 micro-ops
- [ ] drawn from memory · source: [L11, slide 37](../notes/L11.pdf#page=37)

![x86 micro-ops](3_Computer_Organisation_and_ISA/08_x86_micro_ops.png)

### ★ MIPS R, I and J formats side by side
- [ ] drawn from memory · source: [L12, slide 13](../notes/L12.pdf#page=13)

![MIPS R, I and J formats side by side](3_Computer_Organisation_and_ISA/09_mips_formats_r_i_j.png)

### R-format fields
- [ ] drawn from memory · source: [L12, slide 14](../notes/L12.pdf#page=14)

![R-format fields](3_Computer_Organisation_and_ISA/10_r_format.png)

### I-format fields
- [ ] drawn from memory · source: [L12, slide 16](../notes/L12.pdf#page=16)

![I-format fields](3_Computer_Organisation_and_ISA/11_i_format.png)

### J-format fields and the jump target
- [ ] drawn from memory · source: [L12, slide 17](../notes/L12.pdf#page=17)

![J-format fields and the jump target](3_Computer_Organisation_and_ISA/12_j_format.png)

### if/else control flow
- [ ] drawn from memory · source: [L13, slide 11](../notes/L13.pdf#page=11)

![if/else control flow](3_Computer_Organisation_and_ISA/13_if_else_flowchart.png)

### Arguments and return values (caller/callee)
- [ ] drawn from memory · source: [L13, slide 16](../notes/L13.pdf#page=16)

![Arguments and return values (caller/callee)](3_Computer_Organisation_and_ISA/14_caller_and_callee.png)

### ★ The stack grows downward
- [ ] drawn from memory · source: [L13, slide 18](../notes/L13.pdf#page=18)

![The stack grows downward](3_Computer_Organisation_and_ISA/15_stack_grows_downward.png)

### Stack frames for fact(3): calls
- [ ] drawn from memory · source: [L13, slide 20](../notes/L13.pdf#page=20)

![Stack frames for fact(3): calls](3_Computer_Organisation_and_ISA/16_stack_frames_fact3_calls.png)

### Stack frames for fact(3): unwind
- [ ] drawn from memory · source: [L13, slide 21](../notes/L13.pdf#page=21)

![Stack frames for fact(3): unwind](3_Computer_Organisation_and_ISA/17_stack_frames_fact3_unwind.png)

## 4. CPU Datapath & Pipelining

### Step 1: fetch
- [ ] drawn from memory · source: [L14, slide 7](../notes/L14.pdf#page=7)

![Step 1: fetch](4_CPU_Datapath_and_Pipelining/01_step_1_fetch.png)

### Step 2: decode
- [ ] drawn from memory · source: [L14, slide 8](../notes/L14.pdf#page=8)

![Step 2: decode](4_CPU_Datapath_and_Pipelining/02_step_2_decode.png)

### Step 3: execute
- [ ] drawn from memory · source: [L14, slide 9](../notes/L14.pdf#page=9)

![Step 3: execute](4_CPU_Datapath_and_Pipelining/03_step_3_execute.png)

### Step 4: memory
- [ ] drawn from memory · source: [L14, slide 10](../notes/L14.pdf#page=10)

![Step 4: memory](4_CPU_Datapath_and_Pipelining/04_step_4_memory.png)

### Step 5: write-back
- [ ] drawn from memory · source: [L14, slide 11](../notes/L14.pdf#page=11)

![Step 5: write-back](4_CPU_Datapath_and_Pipelining/05_step_5_write_back.png)

### The ALU and its control
- [ ] drawn from memory · source: [L14, slide 18](../notes/L14.pdf#page=18)

![The ALU and its control](4_CPU_Datapath_and_Pipelining/06_alu_and_control.png)

### The sign extender
- [ ] drawn from memory · source: [L14, slide 19](../notes/L14.pdf#page=19)

![The sign extender](4_CPU_Datapath_and_Pipelining/07_sign_extender.png)

### ★ The complete single-cycle datapath
- [ ] drawn from memory · source: [L14, slide 22](../notes/L14.pdf#page=22)

![The complete single-cycle datapath](4_CPU_Datapath_and_Pipelining/08_single_cycle_datapath.png)

### ★ Datapath with its control unit
- [ ] drawn from memory · source: [L14, slide 23](../notes/L14.pdf#page=23)

![Datapath with its control unit](4_CPU_Datapath_and_Pipelining/09_single_cycle_datapath_with_control.png)

### Trace: R-type (add)
- [ ] drawn from memory · source: [L14, slide 25](../notes/L14.pdf#page=25)

![Trace: R-type (add)](4_CPU_Datapath_and_Pipelining/10_trace_r_type_add.png)

### Trace: load word (lw)
- [ ] drawn from memory · source: [L14, slide 26](../notes/L14.pdf#page=26)

![Trace: load word (lw)](4_CPU_Datapath_and_Pipelining/11_trace_lw.png)

### Trace: store word (sw)
- [ ] drawn from memory · source: [L14, slide 27](../notes/L14.pdf#page=27)

![Trace: store word (sw)](4_CPU_Datapath_and_Pipelining/12_trace_sw.png)

### Trace: branch (beq)
- [ ] drawn from memory · source: [L14, slide 28](../notes/L14.pdf#page=28)

![Trace: branch (beq)](4_CPU_Datapath_and_Pipelining/13_trace_beq.png)

### Critical path and clock period
- [ ] drawn from memory · source: [L14, slide 30](../notes/L14.pdf#page=30)

![Critical path and clock period](4_CPU_Datapath_and_Pipelining/14_critical_path.png)

### ★ The four pipeline registers
- [ ] drawn from memory · source: [Lecture_17_MCA_Pipeline_Datapath_and_Registers, slide 3](../notes/Lecture_17_MCA_Pipeline_Datapath_and_Registers.pdf#page=3)

![The four pipeline registers](4_CPU_Datapath_and_Pipelining/15_four_pipeline_registers.png)

### Control signals travel with the instruction
- [ ] drawn from memory · source: [Lecture_17_MCA_Pipeline_Datapath_and_Registers, slide 4](../notes/Lecture_17_MCA_Pipeline_Datapath_and_Registers.pdf#page=4)

![Control signals travel with the instruction](4_CPU_Datapath_and_Pipelining/16_control_signals_in_pipeline_registers.png)

### ★ The pipelined datapath
- [ ] drawn from memory · source: [Lecture_17_MCA_Pipeline_Datapath_and_Registers, slide 5](../notes/Lecture_17_MCA_Pipeline_Datapath_and_Registers.pdf#page=5)

![The pipelined datapath](4_CPU_Datapath_and_Pipelining/17_pipelined_datapath.png)

### ★ Pipeline chart: 5 instructions, 9 cycles
- [ ] drawn from memory · source: [Lecture_17_MCA_Pipeline_Datapath_and_Registers, slide 7](../notes/Lecture_17_MCA_Pipeline_Datapath_and_Registers.pdf#page=7)

![Pipeline chart: 5 instructions, 9 cycles](4_CPU_Datapath_and_Pipelining/18_pipeline_chart_five_instructions.png)

### Snapshot of the pipeline in cycle 5
- [ ] drawn from memory · source: [Lecture_17_MCA_Pipeline_Datapath_and_Registers, slide 14](../notes/Lecture_17_MCA_Pipeline_Datapath_and_Registers.pdf#page=14)

![Snapshot of the pipeline in cycle 5](4_CPU_Datapath_and_Pipelining/19_pipeline_snapshot_cycle_5.png)

### Which instruction is in which register
- [ ] drawn from memory · source: [Lecture_17_MCA_Pipeline_Datapath_and_Registers, slide 16](../notes/Lecture_17_MCA_Pipeline_Datapath_and_Registers.pdf#page=16)

![Which instruction is in which register](4_CPU_Datapath_and_Pipelining/20_instruction_in_each_register_by_cycle.png)

### Five stages: read in ID, write in WB
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 5](../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=5)

![Five stages: read in ID, write in WB](4_CPU_Datapath_and_Pipelining/21_five_stages_read_early_write_late.png)

### ★ The data hazard (collision)
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 7](../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=7)

![The data hazard (collision)](4_CPU_Datapath_and_Pipelining/22_data_hazard_collision.png)

### Structural hazard
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 9](../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=9)

![Structural hazard](4_CPU_Datapath_and_Pipelining/23_structural_hazard.png)

### Control hazard preview
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 10](../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=10)

![Control hazard preview](4_CPU_Datapath_and_Pipelining/24_control_hazard_preview.png)

### Register file: write first half, read second half
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 13](../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=13)

![Register file: write first half, read second half](4_CPU_Datapath_and_Pipelining/25_register_file_half_cycle_trick.png)

### How far behind is dangerous?
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 14](../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=14)

![How far behind is dangerous?](4_CPU_Datapath_and_Pipelining/26_dependency_distance.png)

### ★ Stalling: pipeline chart with bubbles
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 15](../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=15)

![Stalling: pipeline chart with bubbles](4_CPU_Datapath_and_Pipelining/27_stalling_with_bubbles.png)

### ★ Forwarding chart: one writer, four readers
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 19](../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=19)

![Forwarding chart: one writer, four readers](4_CPU_Datapath_and_Pipelining/28_forwarding_one_writer_four_readers.png)

### ★ The forwarding datapath
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 20](../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=20)

![The forwarding datapath](4_CPU_Datapath_and_Pipelining/29_forwarding_datapath.png)

### MEM hazard: newest value wins
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 23](../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=23)

![MEM hazard: newest value wins](4_CPU_Datapath_and_Pipelining/30_mem_hazard_double_forward.png)

### ★ Load-use: the value is born too late
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 25](../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=25)

![Load-use: the value is born too late](4_CPU_Datapath_and_Pipelining/31_load_use_hazard.png)

### ★ Load-use fix: one bubble, then forward
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 26](../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=26)

![Load-use fix: one bubble, then forward](4_CPU_Datapath_and_Pipelining/32_load_use_bubble_then_forward.png)

### ★ The hazard detection unit
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 27](../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=27)

![The hazard detection unit](4_CPU_Datapath_and_Pipelining/33_hazard_detection_unit.png)

### Forwarding + hazard detection: complete picture
- [ ] drawn from memory · source: [Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding, slide 28](../notes/Lecture_18_MCA_Lecture_15_Pipeline_Hazards_Forwarding.pdf#page=28)

![Forwarding + hazard detection: complete picture](4_CPU_Datapath_and_Pipelining/34_forwarding_and_hazard_detection_complete.png)

### Where the pipeline resolves a branch
- [ ] drawn from memory · source: [Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction, slide 8](../notes/Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction.pdf#page=8)

![Where the pipeline resolves a branch](4_CPU_Datapath_and_Pipelining/35_branch_path_in_pipeline.png)

### ★ Taken branch: three instructions flushed
- [ ] drawn from memory · source: [Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction, slide 9](../notes/Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction.pdf#page=9)

![Taken branch: three instructions flushed](4_CPU_Datapath_and_Pipelining/36_branch_cost_three_flushed.png)

### Branch fix 1: stall until you know
- [ ] drawn from memory · source: [Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction, slide 11](../notes/Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction.pdf#page=11)

![Branch fix 1: stall until you know](4_CPU_Datapath_and_Pipelining/37_branch_stall_until_known.png)

### ★ Branch fix 2: assume not taken
- [ ] drawn from memory · source: [Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction, slide 12](../notes/Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction.pdf#page=12)

![Branch fix 2: assume not taken](4_CPU_Datapath_and_Pipelining/38_predict_not_taken.png)

### How a flush works in hardware
- [ ] drawn from memory · source: [Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction, slide 13](../notes/Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction.pdf#page=13)

![How a flush works in hardware](4_CPU_Datapath_and_Pipelining/39_flush_hardware.png)

### 1-bit branch predictor
- [ ] drawn from memory · source: [Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction, slide 16](../notes/Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction.pdf#page=16)

![1-bit branch predictor](4_CPU_Datapath_and_Pipelining/40_one_bit_predictor.png)

### ★ 2-bit saturating counter
- [ ] drawn from memory · source: [Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction, slide 17](../notes/Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction.pdf#page=17)

![2-bit saturating counter](4_CPU_Datapath_and_Pipelining/41_two_bit_saturating_counter.png)

### Amdahl's law as bars
- [ ] drawn from memory · source: [Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction, slide 25](../notes/Lecture_19_MCA_Lecture_16_Control_Hazards_Branch_Prediction.pdf#page=25)

![Amdahl's law as bars](4_CPU_Datapath_and_Pipelining/42_amdahl_bars.png)

## 5. Memory Hierarchy & Cache

### The memory wall in one graph
- [ ] drawn from memory · source: [Lecture_20_MCA_Lecture_17_Memory_Wall, slide 11](../notes/Lecture_20_MCA_Lecture_17_Memory_Wall.pdf#page=11)

![The memory wall in one graph](5_Memory_Hierarchy_and_Cache/01_memory_wall_graph.png)

### SRAM cell vs DRAM cell
- [ ] drawn from memory · source: [Lecture_20_MCA_Lecture_17_Memory_Wall, slide 16](../notes/Lecture_20_MCA_Lecture_17_Memory_Wall.pdf#page=16)

![SRAM cell vs DRAM cell](5_Memory_Hierarchy_and_Cache/02_sram_vs_dram_cells.png)

### Inside a DRAM chip: rows, sense amps, column MUX
- [ ] drawn from memory · source: [Lecture_20_MCA_Lecture_17_Memory_Wall, slide 17](../notes/Lecture_20_MCA_Lecture_17_Memory_Wall.pdf#page=17)

![Inside a DRAM chip: rows, sense amps, column MUX](5_Memory_Hierarchy_and_Cache/03_dram_chip_grid.png)

### ★ The memory hierarchy pyramid
- [ ] drawn from memory · source: [Lecture_20_MCA_Lecture_17_Memory_Wall, slide 21](../notes/Lecture_20_MCA_Lecture_17_Memory_Wall.pdf#page=21)

![The memory hierarchy pyramid](5_Memory_Hierarchy_and_Cache/04_memory_hierarchy_pyramid.png)

### The cache idea: L1, L2, L3, DRAM
- [ ] drawn from memory · source: [Lecture_20_MCA_Lecture_17_Memory_Wall, slide 28](../notes/Lecture_20_MCA_Lecture_17_Memory_Wall.pdf#page=28)

![The cache idea: L1, L2, L3, DRAM](5_Memory_Hierarchy_and_Cache/05_cache_idea_l1_l2_l3.png)

### ★ Direct-mapped toy cache (blocks to slots)
- [ ] drawn from memory · source: [Lecture_21_MCA_Lecture_18_Cache_Organisation, slide 10](../notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf#page=10)

![Direct-mapped toy cache (blocks to slots)](5_Memory_Hierarchy_and_Cache/06_direct_mapped_toy_cache.png)

### ★ What one cache line stores (V, D, tag, data)
- [ ] drawn from memory · source: [Lecture_21_MCA_Lecture_18_Cache_Organisation, slide 11](../notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf#page=11)

![What one cache line stores (V, D, tag, data)](5_Memory_Hierarchy_and_Cache/07_cache_line_contents.png)

### Splitting an address: worked example
- [ ] drawn from memory · source: [Lecture_21_MCA_Lecture_18_Cache_Organisation, slide 13](../notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf#page=13)

![Splitting an address: worked example](5_Memory_Hierarchy_and_Cache/08_address_split_worked.png)

### ★ Tag, index, offset
- [ ] drawn from memory · source: [Lecture_21_MCA_Lecture_18_Cache_Organisation, slide 14](../notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf#page=14)

![Tag, index, offset](5_Memory_Hierarchy_and_Cache/09_tag_index_offset.png)

### ★ Direct-mapped vs 2-way vs fully associative
- [ ] drawn from memory · source: [Lecture_21_MCA_Lecture_18_Cache_Organisation, slide 18](../notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf#page=18)

![Direct-mapped vs 2-way vs fully associative](5_Memory_Hierarchy_and_Cache/10_direct_vs_set_vs_fully_associative.png)

### Where a block can sit in each arrangement
- [ ] drawn from memory · source: [Lecture_21_MCA_Lecture_18_Cache_Organisation, slide 19](../notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf#page=19)

![Where a block can sit in each arrangement](5_Memory_Hierarchy_and_Cache/11_where_a_block_can_sit.png)

### ★ Cache lookup in a 2-way cache
- [ ] drawn from memory · source: [Lecture_21_MCA_Lecture_18_Cache_Organisation, slide 20](../notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf#page=20)

![Cache lookup in a 2-way cache](5_Memory_Hierarchy_and_Cache/12_cache_lookup_2_way.png)

### Cache trace: blocks 0, 4, 0, 4
- [ ] drawn from memory · source: [Lecture_21_MCA_Lecture_18_Cache_Organisation, slide 21](../notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf#page=21)

![Cache trace: blocks 0, 4, 0, 4](5_Memory_Hierarchy_and_Cache/13_cache_trace_0_4_0_4.png)

### When the row is full: LRU
- [ ] drawn from memory · source: [Lecture_21_MCA_Lecture_18_Cache_Organisation, slide 23](../notes/Lecture_21_MCA_Lecture_18_Cache_Organisation.pdf#page=23)

![When the row is full: LRU](5_Memory_Hierarchy_and_Cache/14_lru_who_leaves.png)

### ★ LRU: keeping the set in order of last use
- [ ] drawn from memory · source: [Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT, slide 6](../notes/Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT.pdf#page=6)

![LRU: keeping the set in order of last use](5_Memory_Hierarchy_and_Cache/15_lru_order.png)

### The write problem: two copies that disagree
- [ ] drawn from memory · source: [Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT, slide 11](../notes/Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT.pdf#page=11)

![The write problem: two copies that disagree](5_Memory_Hierarchy_and_Cache/16_write_two_copies.png)

### Write-through with a write buffer
- [ ] drawn from memory · source: [Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT, slide 12](../notes/Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT.pdf#page=12)

![Write-through with a write buffer](5_Memory_Hierarchy_and_Cache/17_write_through_with_buffer.png)

### Write-back timeline (dirty bit)
- [ ] drawn from memory · source: [Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT, slide 13](../notes/Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT.pdf#page=13)

![Write-back timeline (dirty bit)](5_Memory_Hierarchy_and_Cache/18_write_back_timeline.png)

### ★ The store path as a flowchart
- [ ] drawn from memory · source: [Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT, slide 17](../notes/Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT.pdf#page=17)

![The store path as a flowchart](5_Memory_Hierarchy_and_Cache/19_store_path_flowchart.png)

### ★ AMAT funnel: 10,000 accesses down the hierarchy
- [ ] drawn from memory · source: [Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT, slide 21](../notes/Lecture_22_MCA_Lecture_19_Replacement_Writes_AMAT.pdf#page=21)

![AMAT funnel: 10,000 accesses down the hierarchy](5_Memory_Hierarchy_and_Cache/20_amat_funnel.png)

### The MMU between program and RAM
- [ ] drawn from memory · source: [Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB, slide 6](../notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf#page=6)

![The MMU between program and RAM](5_Memory_Hierarchy_and_Cache/21_mmu_translator.png)

### ★ Pages, frames and disk
- [ ] drawn from memory · source: [Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB, slide 10](../notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf#page=10)

![Pages, frames and disk](5_Memory_Hierarchy_and_Cache/22_pages_and_frames.png)

### Two programs, one RAM
- [ ] drawn from memory · source: [Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB, slide 11](../notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf#page=11)

![Two programs, one RAM](5_Memory_Hierarchy_and_Cache/23_two_programs_one_ram.png)

### ★ The page table as an array
- [ ] drawn from memory · source: [Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB, slide 12](../notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf#page=12)

![The page table as an array](5_Memory_Hierarchy_and_Cache/24_page_table.png)

### Page table base register (PTBR)
- [ ] drawn from memory · source: [Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB, slide 13](../notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf#page=13)

![Page table base register (PTBR)](5_Memory_Hierarchy_and_Cache/25_page_table_base_register.png)

### Inside one page-table entry
- [ ] drawn from memory · source: [Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB, slide 14](../notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf#page=14)

![Inside one page-table entry](5_Memory_Hierarchy_and_Cache/26_page_table_entry.png)

### ★ Virtual address = VPN + offset
- [ ] drawn from memory · source: [Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB, slide 16](../notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf#page=16)

![Virtual address = VPN + offset](5_Memory_Hierarchy_and_Cache/27_vpn_and_offset.png)

### Why the offset never changes
- [ ] drawn from memory · source: [Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB, slide 17](../notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf#page=17)

![Why the offset never changes](5_Memory_Hierarchy_and_Cache/28_offset_never_changes.png)

### ★ Full journey of one address (TLB, page table, fault)
- [ ] drawn from memory · source: [Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB, slide 25](../notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf#page=25)

![Full journey of one address (TLB, page table, fault)](5_Memory_Hierarchy_and_Cache/29_tlb_full_journey_flowchart.png)

### Effective access time with a TLB
- [ ] drawn from memory · source: [Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB, slide 26](../notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf#page=26)

![Effective access time with a TLB](5_Memory_Hierarchy_and_Cache/30_effective_access_time.png)

### Anatomy of a page fault
- [ ] drawn from memory · source: [Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB, slide 29](../notes/Lecture_23_MCA_Lecture_20_Virtual_Memory_Pages_TLB.pdf#page=29)

![Anatomy of a page fault](5_Memory_Hierarchy_and_Cache/31_page_fault_anatomy.png)

## 6. Parallelism, Multicore & Modern Architectures

### ★ Every core has its own private cache
- [ ] drawn from memory · source: [Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II, slide 20](../notes/Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II.pdf#page=20)

![Every core has its own private cache](6_Parallelism_and_Multicore/01_private_caches_shared_l3.png)

### ★ The coherence bug, step by step
- [ ] drawn from memory · source: [Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II, slide 21](../notes/Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II.pdf#page=21)

![The coherence bug, step by step](6_Parallelism_and_Multicore/02_coherence_bug.png)

### ★ MESI: four states from two questions
- [ ] drawn from memory · source: [Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II, slide 24](../notes/Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II.pdf#page=24)

![MESI: four states from two questions](6_Parallelism_and_Multicore/03_mesi_four_states.png)

### MESI: what each state allows
- [ ] drawn from memory · source: [Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II, slide 25](../notes/Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II.pdf#page=25)

![MESI: what each state allows](6_Parallelism_and_Multicore/04_mesi_state_table.png)

### ★ Snooping on a shared bus
- [ ] drawn from memory · source: [Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II, slide 26](../notes/Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II.pdf#page=26)

![Snooping on a shared bus](6_Parallelism_and_Multicore/05_snooping_bus.png)

### Snooping vs directory
- [ ] drawn from memory · source: [Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II, slide 27](../notes/Lecture_24_MCA_Lecture_22_Power_Wall_Multicore_MESI_II.pdf#page=27)

![Snooping vs directory](6_Parallelism_and_Multicore/06_snooping_vs_directory.png)

### Superscalar: dependency graph and ticks
- [ ] drawn from memory · source: [Lecture_25_MCA_Lecture_23_Parallelism_Simplified, slide 6](../notes/Lecture_25_MCA_Lecture_23_Parallelism_Simplified.pdf#page=6)

![Superscalar: dependency graph and ticks](6_Parallelism_and_Multicore/07_superscalar_dependency_graph.png)

### Out-of-order execution
- [ ] drawn from memory · source: [Lecture_25_MCA_Lecture_23_Parallelism_Simplified, slide 7](../notes/Lecture_25_MCA_Lecture_23_Parallelism_Simplified.pdf#page=7)

![Out-of-order execution](6_Parallelism_and_Multicore/08_out_of_order.png)

### SIMD: one instruction, eight answers
- [ ] drawn from memory · source: [Lecture_25_MCA_Lecture_23_Parallelism_Simplified, slide 12](../notes/Lecture_25_MCA_Lecture_23_Parallelism_Simplified.pdf#page=12)

![SIMD: one instruction, eight answers](6_Parallelism_and_Multicore/09_simd_lanes.png)

### GPU: threads and warps
- [ ] drawn from memory · source: [Lecture_25_MCA_Lecture_23_Parallelism_Simplified, slide 17](../notes/Lecture_25_MCA_Lecture_23_Parallelism_Simplified.pdf#page=17)

![GPU: threads and warps](6_Parallelism_and_Multicore/10_gpu_warps.png)

### TPU systolic array
- [ ] drawn from memory · source: [Lecture_25_MCA_Lecture_23_Parallelism_Simplified, slide 23](../notes/Lecture_25_MCA_Lecture_23_Parallelism_Simplified.pdf#page=23)

![TPU systolic array](6_Parallelism_and_Multicore/11_systolic_array.png)

### Systolic array, tick by tick
- [ ] drawn from memory · source: [Lecture_25_MCA_Lecture_23_Parallelism_Simplified, slide 24](../notes/Lecture_25_MCA_Lecture_23_Parallelism_Simplified.pdf#page=24)

![Systolic array, tick by tick](6_Parallelism_and_Multicore/12_systolic_array_ticks.png)

### CPU, SIMD, GPU, TPU: flexible to efficient
- [ ] drawn from memory · source: [Lecture_25_MCA_Lecture_23_Parallelism_Simplified, slide 26](../notes/Lecture_25_MCA_Lecture_23_Parallelism_Simplified.pdf#page=26)

![CPU, SIMD, GPU, TPU: flexible to efficient](6_Parallelism_and_Multicore/13_flexible_vs_efficient.png)

### Heterogeneous chip (big, LITTLE, GPU, NPU)
- [ ] drawn from memory · source: [Lecture_26_MCA_Lecture_24_Real_Chips_Security_Synthesis_Whats_Next, slide 5](../notes/Lecture_26_MCA_Lecture_24_Real_Chips_Security_Synthesis_Whats_Next.pdf#page=5)

![Heterogeneous chip (big, LITTLE, GPU, NPU)](6_Parallelism_and_Multicore/14_heterogeneous_chip.png)

### Separate memories vs unified memory
- [ ] drawn from memory · source: [Lecture_26_MCA_Lecture_24_Real_Chips_Security_Synthesis_Whats_Next, slide 7](../notes/Lecture_26_MCA_Lecture_24_Real_Chips_Security_Synthesis_Whats_Next.pdf#page=7)

![Separate memories vs unified memory](6_Parallelism_and_Multicore/15_unified_memory.png)

### The whole course as one stack
- [ ] drawn from memory · source: [Lecture_26_MCA_Lecture_24_Real_Chips_Security_Synthesis_Whats_Next, slide 25](../notes/Lecture_26_MCA_Lecture_24_Real_Chips_Security_Synthesis_Whats_Next.pdf#page=25)

![The whole course as one stack](6_Parallelism_and_Multicore/16_whole_course_stack.png)
