# Course Blueprint: Digital Logic & Computer Architecture

- **Expertise Level:** `novice`
- **Learning Goal:** Design combinational and sequential logic circuits from truth tables, trace a pipelined processor datapath with hazards and forwarding, and diagnose cache-miss and virtual-memory TLB behavior from concrete memory-access traces — unaided.
- **Assumed Prerequisites:** Basic arithmetic with whole numbers and decimals, including division with a remainder and percentages, Reading a table by rows and columns, Rearranging a single linear equation, Recognizing a loop over an array when reading short C-like or Python-like code (reading only, not writing)
- **Detected Pre-Training Gaps:** Binary place value and hexadecimal notation, Powers of two, bits needed to name N items, binary size units, and splitting numbers into bit fields, Byte-addressable memory, multi-byte words, alignment, and array element addresses, State and trace tables, including turning a loop into an ordered list of addresses, Time units, clock period versus frequency, and weighted averages from counted fractions (no probability formalism)

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Counting with Switches: Binary Place Value"]
    ch00_it02["ch00.it02: Hexadecimal and Bytes"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Powers of Two and Bit Fields"]
    ch00_it01 --> ch00_it03
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Memory as Numbered Bytes"]
    ch00_it02 --> ch00_it04
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: State and Trace Tables"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Time, Clock Rates, and Weighted Averages"]
    ch01_it01["ch01.it01: Switches, Signals, and the First Three Gates"]
    ch00_it01 --> ch01_it01
    ch01_it02["ch01.it02: Tracing Gate Networks: XOR, NAND, NOR"]
    ch01_it01 --> ch01_it02
    ch00_it05 --> ch01_it02
    ch01_it03["ch01.it03: Truth Table to Circuit: Sum of Products"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Simplifying with Boolean Laws and De Morgan"]
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Karnaugh Maps and Don't-Cares"]
    ch01_it04 --> ch01_it05
    ch02_it01["ch02.it01: Multiplexers and Decoders: Choosing with Bits"]
    ch01_it03 --> ch02_it01
    ch00_it03 --> ch02_it01
    ch02_it02["ch02.it02: Half Adders and Full Adders"]
    ch01_it05 --> ch02_it02
    ch00_it01 --> ch02_it02
    ch02_it03["ch02.it03: Ripple-Carry Addition and Gate Delay"]
    ch02_it02 --> ch02_it03
    ch00_it06 --> ch02_it03
    ch02_it04["ch02.it04: Two's Complement: Negatives on the Same Wires"]
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Assembling an ALU"]
    ch02_it01 --> ch02_it05
    ch02_it04 --> ch02_it05
    ch03_it01["ch03.it01: Feedback and the SR Latch"]
    ch01_it02 --> ch03_it01
    ch00_it05 --> ch03_it01
    ch03_it02["ch03.it02: From Latches to the Clocked D Flip-Flop"]
    ch03_it01 --> ch03_it02
    ch02_it01 --> ch03_it02
    ch03_it03["ch03.it03: Registers and the Register File"]
    ch03_it02 --> ch03_it03
    ch02_it01 --> ch03_it03
    ch00_it02 --> ch03_it03
    ch03_it04["ch03.it04: Setup, Hold, and the Fastest Safe Clock"]
    ch03_it02 --> ch03_it04
    ch02_it03 --> ch03_it04
    ch03_it05["ch03.it05: Finite State Machines: Specifying Behavior"]
    ch03_it02 --> ch03_it05
    ch00_it05 --> ch03_it05
    ch03_it06["ch03.it06: Synthesizing an FSM from Truth Tables"]
    ch03_it05 --> ch03_it06
    ch01_it05 --> ch03_it06
    ch03_it07["ch03.it07: Design Challenge: Specification to Verified Circuit"]
    ch03_it06 --> ch03_it07
    ch03_it04 --> ch03_it07
    ch02_it01 --> ch03_it07
    ch04_it01["ch04.it01: A Tiny Instruction Set as the Hardware Contract"]
    ch00_it04 --> ch04_it01
    ch00_it05 --> ch04_it01
    ch04_it02["ch04.it02: Instructions Are Bits: Fields and Decoding"]
    ch04_it01 --> ch04_it02
    ch00_it03 --> ch04_it02
    ch02_it04 --> ch04_it02
    ch04_it03["ch04.it03: Datapath I: Fetch and Register Arithmetic"]
    ch04_it02 --> ch04_it03
    ch03_it03 --> ch04_it03
    ch02_it05 --> ch04_it03
    ch04_it04["ch04.it04: Datapath II: Loads, Stores, and Branches"]
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: The Control Unit Is a Truth Table"]
    ch04_it04 --> ch04_it05
    ch01_it05 --> ch04_it05
    ch04_it06["ch04.it06: Clock Period, CPI, and the Cost of One Long Cycle"]
    ch04_it05 --> ch04_it06
    ch03_it04 --> ch04_it06
    ch05_it01["ch05.it01: Five Stages and Pipeline Registers"]
    ch04_it06 --> ch05_it01
    ch05_it02["ch05.it02: Drawing Pipeline Diagrams"]
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Data Hazards: Reading Before the Write Lands"]
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Forwarding Around the Register File"]
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Load-Use Hazards, Interlocks, and Scheduling"]
    ch05_it04 --> ch05_it05
    ch06_it01["ch06.it01: Control Hazards and Flushing"]
    ch05_it05 --> ch06_it01
    ch06_it02["ch06.it02: Static Prediction and Earlier Resolution"]
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Dynamic Prediction with 1-Bit and 2-Bit Counters"]
    ch06_it02 --> ch06_it03
    ch03_it05 --> ch06_it03
    ch06_it04["ch06.it04: Branch Target Buffer and Effective CPI"]
    ch06_it03 --> ch06_it04
    ch04_it06 --> ch06_it04
    ch06_it05["ch06.it05: Integrated Trace: A Loop with Every Hazard"]
    ch05_it05 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch07_it01["ch07.it01: The Speed Gap and Locality"]
    ch00_it05 --> ch07_it01
    ch00_it06 --> ch07_it01
    ch04_it04 --> ch07_it01
    ch07_it02["ch07.it02: Blocks and Address Fields"]
    ch07_it01 --> ch07_it02
    ch00_it03 --> ch07_it02
    ch00_it04 --> ch07_it02
    ch07_it03["ch07.it03: Tracing a Direct-Mapped Cache"]
    ch07_it02 --> ch07_it03
    ch02_it01 --> ch07_it03
    ch03_it03 --> ch07_it03
    ch07_it04["ch07.it04: Set Associativity and Replacement"]
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Classifying Misses: Compulsory, Capacity, Conflict"]
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Writes: Write-Through, Write-Back, and Dirty Lines"]
    ch07_it04 --> ch07_it06
    ch07_it07["ch07.it07: From Loop to Miss Pattern: Strides and Thrashing"]
    ch07_it05 --> ch07_it07
    ch00_it05 --> ch07_it07
    ch07_it08["ch07.it08: Average Access Time and Multi-Level Caches"]
    ch07_it05 --> ch07_it08
    ch07_it06 --> ch07_it08
    ch06_it04 --> ch07_it08
    ch08_it01["ch08.it01: Virtual Addresses, Frames, and Offsets"]
    ch00_it03 --> ch08_it01
    ch00_it04 --> ch08_it01
    ch04_it04 --> ch08_it01
    ch08_it02["ch08.it02: Page Tables and Protection"]
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Multi-Level Tables and the Hardware Page Walk"]
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Page Faults and Demand Paging"]
    ch08_it02 --> ch08_it04
    ch04_it04 --> ch08_it04
    ch08_it05["ch08.it05: The TLB: A Cache for Translations"]
    ch08_it03 --> ch08_it05
    ch07_it04 --> ch08_it05
    ch08_it06["ch08.it06: Context Switches and Stale Translations"]
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: One Load End to End: TLB, Walk, and Cache"]
    ch08_it05 --> ch08_it07
    ch07_it08 --> ch08_it07
    ch08_it08["ch08.it08: Capstone: Diagnosing a Memory-Access Trace"]
    ch08_it04 --> ch08_it08
    ch08_it06 --> ch08_it08
    ch08_it07 --> ch08_it08
    ch07_it07 --> ch08_it08
    ch06_it05 --> ch08_it08
```

## Chapter 0: Pre-training: Bits, Addresses, Traces, and Time *(Pre-Training)*

Everything later is a pattern of bits, a numbered location, a table of step-by-step changes, or a delay you can add up.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Counting with Switches: Binary Place Value | `procedural` | bit, binary place value, n bits give 2^n patterns | Basic arithmetic with whole numbers and decimals, including division with a remainder and percentages | n bits can count up to 2^n (the largest unsigned value is actually 2^n - 1); The pattern 1010 inherently means ten |
| `ch00.it02` | Hexadecimal and Bytes | `procedural` | hex digit as a 4-bit group, byte, most and least significant bit | ch00.it01 | 0x10 means ten; Hex data is stored differently from binary data |
| `ch00.it03` | Powers of Two and Bit Fields | `procedural` | bits needed to name N items, KiB, MiB, GiB, high and low bit fields | ch00.it01, ch00.it02 | Doubling the number of items doubles the number of bits needed; 1 KiB is exactly 1000 bytes |
| `ch00.it04` | Memory as Numbered Bytes | `conceptual` | byte-addressable memory, multi-byte word and alignment, element address = base + index × size | ch00.it02, ch00.it03 | Neighboring 4-byte integers sit at addresses 0x1000, 0x1001, 0x1002; An address and the value stored at it are the same thing |
| `ch00.it05` | State and Trace Tables | `procedural` | state, before-and-after trace table, address trace of a loop | Reading a table by rows and columns, Recognizing a loop over an array when reading short C-like or Python-like code (reading only, not writing), ch00.it04 | Every variable named in source code causes a memory access each time it is used; Reading a value removes or changes it |
| `ch00.it06` | Time, Clock Rates, and Weighted Averages | `mixed` | nanoseconds and picoseconds, clock period = 1 / frequency, weighted average from counted fractions | Basic arithmetic with whole numbers and decimals, including division with a remainder and percentages, Rearranging a single linear equation | The average of a fast path and a slow path is their midpoint regardless of how often each occurs |

## Chapter 1: Boolean Logic: From Switches to Designed Circuits

Any rule over 0/1 inputs can be written as a truth table, and any truth table can be built from a few simple gates.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Switches, Signals, and the First Three Gates | `conceptual` | voltage ranges as 0 and 1, AND, OR, NOT, truth table | ch00.it01, Reading a table by rows and columns | OR means one or the other but not both; A 0 means no wire or no signal is present |
| `ch01.it02` | Tracing Gate Networks: XOR, NAND, NOR | `procedural` | signal tracing through a network, XOR, NAND and NOR | ch01.it01, ch00.it05 | Gates take turns like program statements, so unused gates sit idle; NAND is the same as ANDing the two inverted inputs |
| `ch01.it03` | Truth Table to Circuit: Sum of Products | `procedural` | Boolean expression notation, minterm, sum-of-products synthesis | ch01.it02 | Output-0 rows also need their own product terms; Each truth table has exactly one correct circuit |
| `ch01.it04` | Simplifying with Boolean Laws and De Morgan | `procedural` | combining and complement laws, De Morgan's laws, NAND universality | ch01.it03 | NOT(A AND B) equals (NOT A) AND (NOT B); Boolean plus behaves like integer addition, so 1 + 1 gives 2 |
| `ch01.it05` | Karnaugh Maps and Don't-Cares | `procedural` | Gray-code cell adjacency, power-of-two grouping, don't-care inputs | ch01.it04 | Map columns follow ordinary binary counting order 00, 01, 10, 11; Groups may not overlap or wrap around edges |

## Chapter 2: Combinational Building Blocks and the ALU

Select, decode, and add blocks compose into the unit that does a processor's arithmetic.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Multiplexers and Decoders: Choosing with Bits | `mixed` | multiplexer, decoder, select lines | ch01.it03, ch00.it03 | A mux behaves like an if statement that skips computing the unchosen input; A decoder can raise several outputs at once |
| `ch02.it02` | Half Adders and Full Adders | `procedural` | sum and carry bits, half adder, full adder | ch01.it05, ch00.it01 | A half adder is enough for every column because carries are handled automatically |
| `ch02.it03` | Ripple-Carry Addition and Gate Delay | `mixed` | ripple-carry adder, propagation delay, critical path | ch02.it02, ch00.it06 | All output bits become correct at the same instant; Circuit delay is the sum of every gate's delay |
| `ch02.it04` | Two's Complement: Negatives on the Same Wires | `procedural` | negative weight of the top bit, invert-and-add-one negation, signed overflow versus carry-out | ch02.it03 | The top bit is a detachable minus sign on an ordinary magnitude; A carry out of the top bit always means the signed result is wrong |
| `ch02.it05` | Assembling an ALU | `procedural` | operation-select control, one adder for add and subtract, zero and overflow flags | ch02.it01, ch02.it04 | Subtraction requires a completely separate subtractor; Flags are worked out by software after the result is produced |

## Chapter 3: Sequential Logic: Memory, Clocks, and State Machines

Feedback gives circuits memory, and a clock decides exactly when that memory may change.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Feedback and the SR Latch | `conceptual` | feedback loop, set, reset, and hold, forbidden input combination | ch01.it02, ch00.it05 | A gate circuit's output depends only on its current inputs; S = R = 0 clears the stored bit |
| `ch03.it02` | From Latches to the Clocked D Flip-Flop | `conceptual` | clock signal, level-sensitive D latch, edge-triggered D flip-flop | ch03.it01, ch02.it01 | A flip-flop output follows D whenever the clock is high; One clock edge pushes a value through a whole chain of flip-flops |
| `ch03.it03` | Registers and the Register File | `mixed` | multi-bit register, write enable, register-file read and write ports | ch03.it02, ch02.it01, ch00.it02 | A register captures whatever is on its input even when write enable is off; Reading two registers always takes two clock cycles |
| `ch03.it04` | Setup, Hold, and the Fastest Safe Clock | `mixed` | setup and hold times, clock-to-output delay, minimum clock period | ch03.it02, ch02.it03 | Raising the clock frequency speeds up computation without limit; Slowing the clock fixes every timing violation |
| `ch03.it05` | Finite State Machines: Specifying Behavior | `conceptual` | states and transitions, state table, Moore versus Mealy outputs | ch03.it02, ch00.it05 | The state is the same thing as the current input; Input cases not drawn in the diagram can be ignored |
| `ch03.it06` | Synthesizing an FSM from Truth Tables | `procedural` | state encoding, next-state and output logic, reset to a known state | ch03.it05, ch01.it05 | The state changes as soon as next-state logic settles, without a clock edge; Unused state codes can never occur, so reset is unnecessary |
| `ch03.it07` | Design Challenge: Specification to Verified Circuit | `procedural` | closing gaps in a specification, adversarial input-sequence testing | ch03.it06, ch03.it04, ch02.it01 | A design that works on the expected input sequence is correct; A plain-language description already says what happens for every input in every state |

## Chapter 4: The Single-Cycle Processor

A processor is a large state machine that performs one instruction's state change per clock tick.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | A Tiny Instruction Set as the Hardware Contract | `conceptual` | instruction as a state change, load/store register machine, program counter | ch00.it04, ch00.it05 | Every processor can do arithmetic directly on memory operands; The PC holds the instruction itself rather than its address |
| `ch04.it02` | Instructions Are Bits: Fields and Decoding | `procedural` | opcode field, register-number fields, sign-extended immediate | ch04.it01, ch00.it03, ch02.it04 | The hardware reads mnemonic text; Widening a negative number means padding the new bits with zeros |
| `ch04.it03` | Datapath I: Fetch and Register Arithmetic | `procedural` | instruction fetch and PC + 4, register-ALU-write-back path, update only at the clock edge | ch04.it02, ch03.it03, ch02.it05 | The destination register changes the moment the ALU produces a result; One ALU computes both PC + 4 and the instruction's sum in the same cycle |
| `ch04.it04` | Datapath II: Loads, Stores, and Branches | `procedural` | effective address = base + offset, data-memory read and write, branch target and next-PC mux | ch04.it03 | A load writes memory and a store writes a register; The branch target is only computed when the branch is taken |
| `ch04.it05` | The Control Unit Is a Truth Table | `procedural` | control signals, opcode-to-control table, don't-care control values | ch04.it04, ch01.it05 | A single-cycle control unit runs a step-by-step program for each instruction; A don't-care signal has no voltage |
| `ch04.it06` | Clock Period, CPI, and the Cost of One Long Cycle | `mixed` | per-instruction critical path, cycles per instruction (CPI), time = instructions × CPI × period | ch04.it05, ch03.it04 | A fast add finishes early, so the next instruction starts sooner; Higher frequency always means a faster program |

## Chapter 5: Pipelining, Data Hazards, and Forwarding

Overlapping instructions raises throughput, but dependencies force the hardware to forward values or wait.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Five Stages and Pipeline Registers | `conceptual` | IF, ID, EX, MEM, WB stages, pipeline registers, latency versus throughput | ch04.it06 | Pipelining makes a single instruction finish sooner; Five stages give exactly a 5x speedup |
| `ch05.it02` | Drawing Pipeline Diagrams | `procedural` | instruction-by-cycle chart, ideal CPI after filling, structural hazard | ch05.it01 | Only one instruction is being worked on in any cycle; An add skips MEM and finishes a cycle before a load would |
| `ch05.it03` | Data Hazards: Reading Before the Write Lands | `mixed` | read-after-write dependence, dependence distance, stall and bubble | ch05.it02 | Every dependence causes a stall; Ignoring a hazard only costs time and cannot give a wrong answer |
| `ch05.it04` | Forwarding Around the Register File | `procedural` | EX/MEM and MEM/WB bypass paths, register-number comparison, newest-value priority | ch05.it03 | Forwarding sends a value backward in time; When both paths match, the older MEM/WB value should win |
| `ch05.it05` | Load-Use Hazards, Interlocks, and Scheduling | `procedural` | load-use hazard, freeze and inject a bubble, safe instruction reordering | ch05.it04 | Forwarding removes every data hazard, including load-use; Any two instructions may be swapped to fill a stall |

## Chapter 6: Control Hazards and Branch Prediction

A pipeline must fetch before it knows where to go, so it guesses and pays only when wrong.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Control Hazards and Flushing | `procedural` | branch resolution stage, wrong-path flush, branch penalty | ch05.it05 | The outcome is known when the branch is fetched; A flush undoes memory writes made by wrong-path instructions |
| `ch06.it02` | Static Prediction and Earlier Resolution | `mixed` | predict not-taken, backward-taken, forward-not-taken, resolving in ID and its cost | ch06.it01 | A wrong prediction corrupts the program's result; Predict not-taken is free for a loop-closing branch |
| `ch06.it03` | Dynamic Prediction with 1-Bit and 2-Bit Counters | `procedural` | branch history table, last-outcome predictor, 2-bit saturating counter | ch06.it02, ch03.it05 | A 2-bit counter reverses its prediction after any single miss; The predictor knows the loop bound from the source code |
| `ch06.it04` | Branch Target Buffer and Effective CPI | `mixed` | branch target buffer, misprediction rate, CPI with stall sources | ch06.it03, ch04.it06 | Predicting the direction is enough because the target is already known at fetch; 95% accuracy makes branch cost negligible at any pipeline depth |
| `ch06.it05` | Integrated Trace: A Loop with Every Hazard | `procedural` | combined hazard-tracing procedure, steady-state loop CPI | ch05.it05, ch06.it04 | Stall counts are unaffected by instruction order; The first iteration's cost equals every iteration's cost |

## Chapter 7: Caches: Locality, Placement, and Misses

A small fast memory bets on reuse and nearness, and address bits say exactly where to look.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | The Speed Gap and Locality | `conceptual` | memory hierarchy, temporal locality, spatial locality | ch00.it05, ch00.it06, ch04.it04 | A cache stores whole variables or files by name; Programs must explicitly load data into the CPU cache |
| `ch07.it02` | Blocks and Address Fields | `procedural` | cache block and offset, index, tag | ch07.it01, ch00.it03, ch00.it04 | A miss fetches only the requested byte; The index is taken from the top bits of the address |
| `ch07.it03` | Tracing a Direct-Mapped Cache | `procedural` | valid bit, tag match for hit or miss, eviction on collision | ch07.it02, ch02.it01, ch03.it03 | A new block can go into any empty line; A matching index alone means a hit |
| `ch07.it04` | Set Associativity and Replacement | `procedural` | sets and ways, fully associative extreme, least-recently-used replacement | ch07.it03 | Adding ways at fixed capacity leaves the index width unchanged; A two-way cache holds twice the data of a direct-mapped cache of the same stated size |
| `ch07.it05` | Classifying Misses: Compulsory, Capacity, Conflict | `mixed` | compulsory miss, capacity miss, conflict miss | ch07.it04 | Any miss on a previously cached block is a conflict miss; A bigger cache with the same block size removes compulsory misses |
| `ch07.it06` | Writes: Write-Through, Write-Back, and Dirty Lines | `mixed` | write-through, write-back and dirty bit, write-allocate choice | ch07.it04 | A write hit in a write-back cache updates main memory immediately; Every evicted line must be written to memory |
| `ch07.it07` | From Loop to Miss Pattern: Strides and Thrashing | `procedural` | stride, row-major layout, working set and thrashing | ch07.it05, ch00.it05 | Loops doing identical arithmetic run at the same speed; Miss rate depends on how much data is touched, not on the order |
| `ch07.it08` | Average Access Time and Multi-Level Caches | `mixed` | average memory access time, miss penalty, local versus global miss rate | ch07.it05, ch07.it06, ch06.it04 | A 95% hit rate costs only about 5% more than a perfect cache; An L2 with a 50% local miss rate is useless |

## Chapter 8: Virtual Memory, Page Walks, and the TLB

Every program address is translated through OS-managed tables, and the TLB caches those translations.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Virtual Addresses, Frames, and Offsets | `conceptual` | virtual versus physical address, page and frame, page number and offset | ch00.it03, ch00.it04, ch04.it04 | A pointer value printed by a program is its physical RAM location; Translation changes the whole address, including the offset |
| `ch08.it02` | Page Tables and Protection | `procedural` | page-table lookup, present bit, permission bits | ch08.it01 | The page table holds the program's data; A not-present entry means the RAM is damaged |
| `ch08.it03` | Multi-Level Tables and the Hardware Page Walk | `procedural` | per-level index fields, page-table root register, page-walk memory reads | ch08.it02 | A four-level walk costs one memory read; Every lower-level table must exist for the whole address space |
| `ch08.it04` | Page Faults and Demand Paging | `conceptual` | page-fault exception and restart, demand paging, page eviction to storage | ch08.it02, ch04.it04 | Every page fault means the program crashed; Allocation immediately reserves physical frames for all requested memory |
| `ch08.it05` | The TLB: A Cache for Translations | `procedural` | TLB entry, TLB miss and refill, TLB reach | ch08.it03, ch07.it04 | A TLB miss and a page fault are the same event; The TLB caches program data |
| `ch08.it06` | Context Switches and Stale Translations | `conceptual` | TLB flush, address-space identifier, entry invalidation | ch08.it05 | Editing a page-table entry in memory automatically updates the TLB |
| `ch08.it07` | One Load End to End: TLB, Walk, and Cache | `mixed` | translate-then-compare ordering, virtually indexed, physically tagged lookup, access time including translation | ch08.it05, ch07.it08 | A TLB hit guarantees a cache hit; A cache hit means no translation was needed |
| `ch08.it08` | Capstone: Diagnosing a Memory-Access Trace | `mixed` | cause-by-cause miss diagnosis, predict-then-verify fix | ch08.it04, ch08.it06, ch08.it07, ch07.it07, ch06.it05 | A single miss-rate number identifies the cause of a slowdown; Any change that cuts cache misses also cuts TLB misses |
