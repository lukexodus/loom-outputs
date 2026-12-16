## Table of Contents: Digital Logic & Computer Architecture

### Pre-training: Bits, Addresses, Traces, and Time

- Counting with Switches: Binary Place Value
- Hexadecimal and Bytes
- Powers of Two and Bit Fields
- Memory as Numbered Bytes
- State and Trace Tables
- Time, Clock Rates, and Weighted Averages

### Boolean Logic: From Switches to Designed Circuits

- Switches, Signals, and the First Three Gates
- Tracing Gate Networks: XOR, NAND, NOR
- Truth Table to Circuit: Sum of Products
- Simplifying with Boolean Laws and De Morgan
- Karnaugh Maps and Don't-Cares

### Combinational Building Blocks and the ALU

- Multiplexers and Decoders: Choosing with Bits
- Half Adders and Full Adders
- Ripple-Carry Addition and Gate Delay
- Two's Complement: Negatives on the Same Wires
- Assembling an ALU

### Sequential Logic: Memory, Clocks, and State Machines

- Feedback and the SR Latch
- From Latches to the Clocked D Flip-Flop
- Registers and the Register File
- Setup, Hold, and the Fastest Safe Clock
- Finite State Machines: Specifying Behavior
- Synthesizing an FSM from Truth Tables
- Design Challenge: Specification to Verified Circuit

### The Single-Cycle Processor

- A Tiny Instruction Set as the Hardware Contract
- Instructions Are Bits: Fields and Decoding
- Datapath I: Fetch and Register Arithmetic
- Datapath II: Loads, Stores, and Branches
- The Control Unit Is a Truth Table
- Clock Period, CPI, and the Cost of One Long Cycle

### Pipelining, Data Hazards, and Forwarding

- Five Stages and Pipeline Registers
- Drawing Pipeline Diagrams
- Data Hazards: Reading Before the Write Lands
- Forwarding Around the Register File
- Load-Use Hazards, Interlocks, and Scheduling

### Control Hazards and Branch Prediction

- Control Hazards and Flushing
- Static Prediction and Earlier Resolution
- Dynamic Prediction with 1-Bit and 2-Bit Counters
- Branch Target Buffer and Effective CPI
- Integrated Trace: A Loop with Every Hazard

### Caches: Locality, Placement, and Misses

- The Speed Gap and Locality
- Blocks and Address Fields
- Tracing a Direct-Mapped Cache
- Set Associativity and Replacement
- Classifying Misses: Compulsory, Capacity, Conflict
- Writes: Write-Through, Write-Back, and Dirty Lines
- From Loop to Miss Pattern: Strides and Thrashing
- Average Access Time and Multi-Level Caches

### Virtual Memory, Page Walks, and the TLB

- Virtual Addresses, Frames, and Offsets
- Page Tables and Protection
- Multi-Level Tables and the Hardware Page Walk
- Page Faults and Demand Paging
- The TLB: A Cache for Translations
- Context Switches and Stale Translations
- One Load End to End: TLB, Walk, and Cache
- Capstone: Diagnosing a Memory-Access Trace
