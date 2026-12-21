# Course Blueprint: Operating Systems Internals

- **Expertise Level:** `novice`
- **Learning Goal:** Diagnose CPU scheduling starvation, virtual-memory page-table/COW/thrashing behavior, concurrency deadlocks/race conditions, and filesystem journaling/crash-consistency failures from kernel-level traces and design correct synchronization — unaided.
- **Assumed Prerequisites:** Integer arithmetic including division with remainder, Rearranging a single linear equation, Reading code at an audit level, Everyday use of files and a text editor
- **Detected Pre-Training Gaps:** Binary and hexadecimal notation, powers of two, bit masks and shifts, Unaided writing, compiling and running of small C programs with functions, Byte-addressed memory, pointers, structs, heap allocation and linked queues, CPU execution model: registers, program counter, stack and multiple cores, Ordered trees, directed graphs and cycle finding, Processes, fork/exec/wait and file descriptors, Time units, state machines and reading timestamped traces

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Distributed Systems | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)
Domain [Systems Thinking | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Bits, Bytes, and Hexadecimal"]
    ch00_it02["ch00.it02: C from a Blank File"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Writing Functions"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Splitting a Number into Fields"]
    ch00_it01 --> ch00_it04
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Memory and Pointers"]
    ch00_it01 --> ch00_it05
    ch00_it03 --> ch00_it05
    ch00_it06["ch00.it06: Structs, the Heap, and a FIFO Queue"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: How a CPU Runs a Function"]
    ch00_it03 --> ch00_it07
    ch00_it05 --> ch00_it07
    ch00_it08["ch00.it08: Ordered Trees and Graph Cycles"]
    ch00_it06 --> ch00_it08
    ch00_it09["ch00.it09: Processes from User Space"]
    ch00_it03 --> ch00_it09
    ch00_it05 --> ch00_it09
    ch00_it10["ch00.it10: Reading a Timeline from a Trace"]
    ch00_it09 --> ch00_it10
    ch01_it01["ch01.it01: Crossing into the Kernel"]
    ch00_it07 --> ch01_it01
    ch00_it09 --> ch01_it01
    ch01_it02["ch01.it02: Interrupts, Exceptions, and the Timer"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Threads, Task States, and Queues"]
    ch00_it06 --> ch01_it03
    ch00_it10 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: The Context Switch, Register by Register"]
    ch00_it07 --> ch01_it04
    ch01_it02 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: First Kernel Traces"]
    ch00_it10 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch02_it01["ch02.it01: Measuring a Schedule"]
    ch01_it03 --> ch02_it01
    ch02_it02["ch02.it02: FIFO, Shortest-Job, and Round-Robin"]
    ch01_it04 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: MLFQ: Learning from Behaviour"]
    ch00_it06 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Fair Shares and Virtual Runtime (CFS)"]
    ch00_it08 --> ch02_it04
    ch02_it02 --> ch02_it04
    ch02_it05["ch02.it05: Wakeups and the Move to EEVDF"]
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: Other Ways to Keep a Task off the CPU"]
    ch00_it07 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch02_it07["ch02.it07: Unaided Starvation Diagnosis"]
    ch01_it05 --> ch02_it07
    ch02_it03 --> ch02_it07
    ch02_it06 --> ch02_it07
    ch03_it01["ch03.it01: Virtual Address Spaces"]
    ch00_it05 --> ch03_it01
    ch00_it09 --> ch03_it01
    ch01_it01 --> ch03_it01
    ch03_it02["ch03.it02: Paging by Hand"]
    ch00_it04 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Permissions and Faults"]
    ch01_it02 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Multi-Level Page Tables"]
    ch00_it08 --> ch03_it04
    ch03_it02 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: The TLB: Caching Translations"]
    ch01_it04 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch04_it01["ch04.it01: Demand Paging"]
    ch00_it06 --> ch04_it01
    ch03_it03 --> ch04_it01
    ch03_it04 --> ch04_it01
    ch04_it02["ch04.it02: fork and Copy-on-Write"]
    ch00_it09 --> ch04_it02
    ch03_it05 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Reclaim and Page Replacement"]
    ch03_it03 --> ch04_it03
    ch04_it01 --> ch04_it03
    ch04_it04["ch04.it04: Working Sets and Thrashing"]
    ch02_it01 --> ch04_it04
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Unaided Memory Diagnosis"]
    ch01_it05 --> ch04_it05
    ch04_it02 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch05_it01["ch05.it01: Shared Memory and Interleavings"]
    ch00_it07 --> ch05_it01
    ch01_it04 --> ch05_it01
    ch03_it01 --> ch05_it01
    ch05_it02["ch05.it02: Invariants, Critical Sections, and Mutexes"]
    ch00_it06 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Building a Lock from Atomics"]
    ch00_it04 --> ch05_it03
    ch02_it02 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Memory Ordering"]
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Futexes: Sleep Only When Contended"]
    ch01_it01 --> ch05_it05
    ch01_it03 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Unaided: Write and Defend a Futex Mutex"]
    ch05_it05 --> ch05_it06
    ch06_it01["ch06.it01: Waiting for a Condition"]
    ch05_it02 --> ch06_it01
    ch05_it05 --> ch06_it01
    ch06_it02["ch06.it02: The Bounded Buffer"]
    ch00_it06 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Semaphores"]
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Readers, Writers, and Starvation Again"]
    ch02_it07 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Unaided Synchronization Design"]
    ch06_it02 --> ch06_it05
    ch06_it03 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch07_it01["ch07.it01: Anatomy of Deadlock"]
    ch00_it08 --> ch07_it01
    ch05_it02 --> ch07_it01
    ch06_it03 --> ch07_it01
    ch07_it02["ch07.it02: Preventing Deadlock by Design"]
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Priority Inversion"]
    ch02_it06 --> ch07_it03
    ch05_it05 --> ch07_it03
    ch07_it01 --> ch07_it03
    ch07_it04["ch07.it04: Locking Inside the Kernel"]
    ch01_it02 --> ch07_it04
    ch05_it03 --> ch07_it04
    ch07_it01 --> ch07_it04
    ch07_it05["ch07.it05: Reading Hang Evidence"]
    ch01_it05 --> ch07_it05
    ch05_it05 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Finding Races"]
    ch01_it05 --> ch07_it06
    ch05_it04 --> ch07_it06
    ch07_it07["ch07.it07: Unaided Concurrency Diagnosis"]
    ch06_it05 --> ch07_it07
    ch07_it02 --> ch07_it07
    ch07_it03 --> ch07_it07
    ch07_it05 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch08_it01["ch08.it01: Block Devices and Write Ordering"]
    ch00_it01 --> ch08_it01
    ch00_it09 --> ch08_it01
    ch01_it02 --> ch08_it01
    ch08_it02["ch08.it02: Inodes, Bitmaps, and Directories"]
    ch00_it08 --> ch08_it02
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: What One File Operation Writes"]
    ch04_it03 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Tracing I/O from System Call to Device"]
    ch01_it05 --> ch08_it04
    ch08_it03 --> ch08_it04
    ch09_it01["ch09.it01: Enumerating Crash States"]
    ch08_it01 --> ch09_it01
    ch08_it03 --> ch09_it01
    ch09_it02["ch09.it02: fsck and Its Limits"]
    ch09_it01 --> ch09_it02
    ch09_it03["ch09.it03: Write-Ahead Journaling"]
    ch09_it01 --> ch09_it03
    ch09_it04["ch09.it04: Journaling Modes"]
    ch09_it03 --> ch09_it04
    ch09_it05["ch09.it05: Crash-Safe Application Updates"]
    ch00_it09 --> ch09_it05
    ch08_it04 --> ch09_it05
    ch09_it04 --> ch09_it05
    ch09_it06["ch09.it06: Unaided Crash-Consistency Diagnosis"]
    ch08_it04 --> ch09_it06
    ch09_it02 --> ch09_it06
    ch09_it05 --> ch09_it06
    ch09_it07["ch09.it07: Capstone: A Cross-Subsystem Incident"]
    ch02_it07 --> ch09_it07
    ch04_it05 --> ch09_it07
    ch07_it07 --> ch09_it07
    ch09_it06 --> ch09_it07
```

## Chapter 0: Pre-training: C, Machine, and Trace Foundations *(Pre-Training)*

[Inference] Build by hand the bit, C, machine, data-structure and trace skills that later kernel mechanisms reuse, with Linux on x86-64 as the assumed reference platform.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Bits, Bytes, and Hexadecimal | `procedural` | Binary and hexadecimal place value, Byte, Powers of two (KiB, MiB, GiB) | Integer arithmetic including division with remainder | [Inference] Thinks a hex number is a different value from the same bits written in binary. |
| `ch00.it02` | C from a Blank File | `procedural` | Compile-run cycle with warnings, Typed variables, Loops and conditionals | ch00.it01, Reading code at an audit level, Everyday use of files and a text editor | [Inference] Thinks being able to read C means being able to write it.; [Inference] Thinks a program that compiles is correct. |
| `ch00.it03` | Writing Functions | `procedural` | Parameters and return values, Pass-by-value, Splitting a task into functions | ch00.it02 | [Inference] Thinks assigning to a parameter changes the caller's variable. |
| `ch00.it04` | Splitting a Number into Fields | `procedural` | Bitwise AND/OR masks, Shifts, Field extraction | ch00.it01, ch00.it03 | [Inference] Confuses bitwise & with logical &&.; [Inference] Thinks applying a mask changes a variable without an assignment. |
| `ch00.it05` | Memory and Pointers | `mixed` | Memory as a byte-addressed array, Address-of and dereference, Arrays and pointer arithmetic | ch00.it01, ch00.it03 | [Inference] Thinks a pointer holds the object rather than its address.; [Inference] Thinks p + 1 always advances by one byte. |
| `ch00.it06` | Structs, the Heap, and a FIFO Queue | `procedural` | struct records, malloc and free, Linked-list FIFO queue | ch00.it05 | [Inference] Thinks free() clears the pointer variable. |
| `ch00.it07` | How a CPU Runs a Function | `conceptual` | Registers, program counter and stack pointer, Stack frames and return address, Multiple cores sharing memory | ch00.it03, ch00.it05 | [Inference] Thinks each function has private registers.; [Inference] Thinks local variables always live in memory. |
| `ch00.it08` | Ordered Trees and Graph Cycles | `mixed` | Ordered binary tree with leftmost minimum, Directed graph, Cycle finding by hand | ch00.it06 | [Inference] Thinks the smallest key sits at the root.; [Inference] Thinks any long chain of arrows is a cycle. |
| `ch00.it09` | Processes from User Space | `mixed` | Process and PID, fork, exec and wait, File descriptors | ch00.it03, ch00.it05 | [Inference] Thinks fork returns only once.; [Inference] Thinks a process and its program file are the same thing. |
| `ch00.it10` | Reading a Timeline from a Trace | `procedural` | Time units (ms, µs, ns), Timestamped event log, State machine | ch00.it09 | [Inference] Thinks a trace records everything.; [Inference] Thinks the line just before a symptom must be its cause. |

## Chapter 1: Traps, Interrupts, and Context Switches

[Inference] The kernel takes control through defined entry points, and a context switch is a careful swap of saved CPU state.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Crossing into the Kernel | `conceptual` | User mode and kernel mode, System-call trap, Return-from-trap | ch00.it07, ch00.it09 | [Inference] Thinks a system call is an ordinary function call.; [Inference] Thinks every system call switches to another process. |
| `ch01.it02` | Interrupts, Exceptions, and the Timer | `conceptual` | Asynchronous interrupt, Synchronous exception, Timer-driven preemption | ch01.it01 | [Inference] Thinks the OS is a program running alongside processes and constantly watching them. |
| `ch01.it03` | Threads, Task States, and Queues | `conceptual` | Thread as the schedulable task, Running, runnable and blocked, Run queue and wait queue, Interruptible and uninterruptible sleep | ch00.it06, ch00.it10, ch01.it02 | [Inference] Thinks runnable means running.; [Inference] Thinks a task waiting for disk is using the CPU. |
| `ch01.it04` | The Context Switch, Register by Register | `procedural` | Saved user register frame, Per-thread kernel stack, Kernel context switch | ch00.it07, ch01.it02, ch01.it03 | [Inference] Thinks a mode switch and a context switch are the same event. |
| `ch01.it05` | First Kernel Traces | `mixed` | strace output, sched_switch and sched_wakeup events, Voluntary and involuntary switches | ch00.it10, ch01.it04 | [Inference] Thinks every context switch means the task was preempted. |

## Chapter 2: CPU Scheduling and Starvation

[Inference] A scheduler is a rule for choosing among runnable tasks, and starvation is a runnable task that keeps being passed over.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Measuring a Schedule | `procedural` | Turnaround time, Response time, CPU utilization | ch01.it03, Rearranging a single linear equation | [Inference] Thinks a good average means no task waits long. |
| `ch02.it02` | FIFO, Shortest-Job, and Round-Robin | `mixed` | Convoy effect, Time slice and preemption, Response versus turnaround trade-off | ch01.it04, ch02.it01 | [Inference] Thinks a shorter time slice is always better, ignoring switching cost. |
| `ch02.it03` | MLFQ: Learning from Behaviour | `procedural` | Multiple priority queues, Demotion after using an allotment, Periodic priority boost | ch00.it06, ch02.it02 | [Inference] Thinks MLFQ knows in advance which jobs are interactive.; [Inference] Thinks a job cannot exploit a rule that demotes only after one uninterrupted full slice. |
| `ch02.it04` | Fair Shares and Virtual Runtime (CFS) | `mixed` | Weight and nice value, Virtual runtime, Smallest-vruntime selection | ch00.it08, ch02.it02 | [Inference] Thinks a niced task never runs while a higher-weight task is runnable. |
| `ch02.it05` | Wakeups and the Move to EEVDF | `conceptual` | Placement of a woken task, Lag and eligibility, Virtual deadline | ch02.it04 | [Inference] Thinks every Linux kernel simply picks the smallest vruntime.; [Inference] Thinks a task that slept for an hour is owed an hour of CPU. |
| `ch02.it06` | Other Ways to Keep a Task off the CPU | `mixed` | Real-time scheduling classes, cgroup CPU quota throttling, CPU affinity and per-CPU run queues | ch00.it07, ch02.it05 | [Inference] Thinks an idle CPU elsewhere rules out starvation. |
| `ch02.it07` | Unaided Starvation Diagnosis | `mixed` | Run-queue latency, Starved versus blocked, Evidence-to-mechanism report | ch01.it05, ch02.it03, ch02.it06 | [Inference] Thinks any task off the CPU is starved, even while it sleeps. |

## Chapter 3: Address Translation and Multi-Level Page Tables

[Inference] Each address a user program uses is translated through kernel-managed tables that the hardware walks.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Virtual Address Spaces | `conceptual` | Virtual and physical addresses, Code, heap and stack regions, Isolation | ch00.it05, ch00.it09, ch01.it01 | [Inference] Thinks a printed pointer is a location on a RAM chip. |
| `ch03.it02` | Paging by Hand | `procedural` | Pages and frames, Virtual page number and offset, Single-level page table | ch00.it04, ch03.it01 | [Inference] Thinks the offset is translated too.; [Inference] Thinks neighbouring virtual pages must be neighbouring frames. |
| `ch03.it03` | Permissions and Faults | `mixed` | Present and permission bits, Accessed and dirty bits, Fault error code and SIGSEGV | ch01.it02, ch03.it02 | [Inference] Thinks every page fault is a program bug. |
| `ch03.it04` | Multi-Level Page Tables | `procedural` | Page-table tree, Per-level index fields, Sparse allocation of tables | ch00.it08, ch03.it02, ch03.it03 | [Inference] Thinks multi-level tables save memory even when the whole address space is mapped. |
| `ch03.it05` | The TLB: Caching Translations | `conceptual` | TLB hit and miss, Locality of reference, Invalidation after mapping changes | ch01.it04, ch03.it04 | [Inference] Thinks editing a page table takes effect at once on all CPUs. |

## Chapter 4: Page Faults, Copy-on-Write, and Thrashing

[Inference] Page faults let the kernel postpone memory work until it is needed, and thrashing begins when it cannot keep up with that need.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Demand Paging | `mixed` | mmap and virtual memory areas, Lazy allocation, Minor and major faults | ch00.it06, ch03.it03, ch03.it04 | [Inference] Thinks a large malloc consumes physical memory immediately. |
| `ch04.it02` | fork and Copy-on-Write | `mixed` | Shared frames after fork, Write-protect then copy on fault, Frame reference count | ch00.it09, ch03.it05, ch04.it01 | [Inference] Thinks fork copies all memory at once.; [Inference] Thinks only the child's writes cause faults. |
| `ch04.it03` | Reclaim and Page Replacement | `procedural` | Page cache and anonymous pages, Swap and dirty writeback on eviction, LRU and clock approximation | ch03.it03, ch04.it01 | [Inference] Thinks every evicted page is written to swap.; [Inference] Thinks adding frames reduces faults under any policy. |
| `ch04.it04` | Working Sets and Thrashing | `conceptual` | Working set, Reinforcing feedback loop, Thrashing | ch02.it01, ch04.it03 | [Inference] Thinks low CPU utilization always means more processes should be started. |
| `ch04.it05` | Unaided Memory Diagnosis | `mixed` | Fault and reclaim rates, Pressure stall information, OOM-killer report | ch01.it05, ch04.it02, ch04.it04 | [Inference] Thinks a large virtual size proves a leak.; [Inference] Thinks little free memory proves pressure, ignoring reclaimable cache. |

## Chapter 5: Races, Atomicity, Locks, and Futexes

[Inference] A race is correct-looking code meeting an unlucky interleaving, and synchronization rules the unlucky ones out.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Shared Memory and Interleavings | `mixed` | pthread create and join, Interleaving, Non-atomic read-modify-write | ch00.it07, ch01.it04, ch03.it01 | [Inference] Thinks one line of C executes indivisibly.; [Inference] Thinks a single core cannot have races. |
| `ch05.it02` | Invariants, Critical Sections, and Mutexes | `procedural` | Shared-data invariant, Critical section, Mutex lock and unlock | ch00.it06, ch05.it01 | [Inference] Thinks a lock guards data even from code that never acquires it. |
| `ch05.it03` | Building a Lock from Atomics | `procedural` | Test-and-set and compare-and-swap, Spinlock, Spinning versus sleeping cost | ch00.it04, ch02.it02, ch05.it02 | [Inference] Thinks checking a flag and then setting it makes a lock. |
| `ch05.it04` | Memory Ordering | `conceptual` | Compiler and CPU reordering, Acquire and release, Happens-before | ch05.it03 | [Inference] Thinks volatile makes code thread-safe.; [Inference] Thinks other cores always see writes in source order. |
| `ch05.it05` | Futexes: Sleep Only When Contended | `mixed` | Futex wait with expected-value check, Futex wake, Uncontended fast path | ch01.it01, ch01.it03, ch05.it04 | [Inference] Thinks every pthread mutex operation is a system call.; [Inference] Thinks an ordinary futex wake hands over lock ownership. |
| `ch05.it06` | Unaided: Write and Defend a Futex Mutex | `procedural` | Three-state lock word, Invariant-based correctness argument, Adversarial interleaving search | ch05.it05 | [Inference] Thinks passing a stress test proves a lock correct. |

## Chapter 6: Condition Variables, Semaphores, and Synchronization Design

[Inference] Waiting is a question about shared state, so define the state first and then decide who sleeps and who wakes.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Waiting for a Condition | `mixed` | Condition variable wait and signal, Atomic unlock-and-sleep, Lost wakeup | ch05.it02, ch05.it05 | [Inference] Thinks a signal with no waiter is saved for later. |
| `ch06.it02` | The Bounded Buffer | `procedural` | Predicate re-check in a while loop, Signal versus broadcast, Bounded-buffer invariant | ch00.it06, ch06.it01 | [Inference] Thinks returning from wait guarantees the predicate is true.; [Inference] Thinks one condition variable with signal is always enough. |
| `ch06.it03` | Semaphores | `mixed` | Counter with wait and post, Semaphore as lock, event or resource count, Acquisition order | ch06.it02 | [Inference] Thinks a binary semaphore and a mutex are identical. |
| `ch06.it04` | Readers, Writers, and Starvation Again | `mixed` | Shared and exclusive access, Writer starvation, Admission policy | ch02.it07, ch06.it03 | [Inference] Thinks a reader-writer lock is always faster than a mutex. |
| `ch06.it05` | Unaided Synchronization Design | `procedural` | Safety property, Liveness property, State-predicate-waker design recipe | ch06.it02, ch06.it03, ch06.it04 | [Inference] Thinks adding more locks can only make code safer. |

## Chapter 7: Deadlock, Race, and Hang Diagnosis

[Inference] A concurrency failure has a specific mechanism, such as a waiting cycle, lost wakeup or missing ordering, and evidence tells them apart.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Anatomy of Deadlock | `conceptual` | Four necessary conditions, Wait-for graph, Cycle as evidence | ch00.it08, ch05.it02, ch06.it03 | [Inference] Thinks any long wait is a deadlock.; [Inference] Thinks a deadlock needs exactly two threads. |
| `ch07.it02` | Preventing Deadlock by Design | `procedural` | Global lock order, Try-lock with back-off, Livelock | ch07.it01 | [Inference] Thinks releasing and retrying guarantees progress. |
| `ch07.it03` | Priority Inversion | `mixed` | Priority inversion, Priority inheritance, Lock ownership | ch02.it06, ch05.it05, ch07.it01 | [Inference] Thinks a medium-priority thread can never delay a high-priority one. |
| `ch07.it04` | Locking Inside the Kernel | `conceptual` | Sleepable and atomic contexts, Interrupt self-deadlock, Interrupt-disabling spinlock | ch01.it02, ch05.it03, ch07.it01 | [Inference] Thinks any lock may be taken from any kernel code. |
| `ch07.it05` | Reading Hang Evidence | `procedural` | Blocked-thread stacks, Futex waits in strace, Lockdep and hung-task reports | ch01.it05, ch05.it05, ch07.it04 | [Inference] Thinks a user-space mutex deadlock will raise a kernel hung-task warning.; [Inference] Thinks a lockdep warning means a deadlock already happened. |
| `ch07.it06` | Finding Races | `mixed` | Data race versus race condition, ThreadSanitizer report, KCSAN report | ch01.it05, ch05.it04 | [Inference] Thinks a clean sanitizer run proves there is no race condition. |
| `ch07.it07` | Unaided Concurrency Diagnosis | `mixed` | Failure-class discrimination, CPU and context-switch signatures, Root-cause-and-fix report | ch06.it05, ch07.it02, ch07.it03, ch07.it05, ch07.it06 | [Inference] Thinks a hang at zero CPU and one at full CPU have the same cause. |

## Chapter 8: Block Storage and Filesystem Structures

[Inference] A filesystem is a data structure on a block device that may persist writes later, and in a different order, than software issued them.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Block Devices and Write Ordering | `conceptual` | Sectors and blocks, Volatile device write cache, Flush as an ordering point | ch00.it01, ch00.it09, ch01.it02 | [Inference] Thinks writes persist in the order issued.; [Inference] Thinks a completed write is already on stable media. |
| `ch08.it02` | Inodes, Bitmaps, and Directories | `mixed` | Superblock and allocation bitmaps, Inode and block pointers, Directory entry | ch00.it08, ch08.it01 | [Inference] Thinks a file's name is stored in its inode. |
| `ch08.it03` | What One File Operation Writes | `procedural` | Multi-block update, Data versus metadata, Delayed writeback | ch04.it03, ch08.it02 | [Inference] Thinks a successful write() means the data is durable. |
| `ch08.it04` | Tracing I/O from System Call to Device | `mixed` | File I/O system-call trace, Block-layer trace, Request merging and reordering | ch01.it05, ch08.it03 | [Inference] Thinks each write() becomes exactly one device request. |

## Chapter 9: Crash Consistency, Journaling, and Capstone

[Inference] Crash consistency means a failure at any instant of a multi-block update still leaves a recoverable state, which you check point by point.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | Enumerating Crash States | `procedural` | Partial failure, Crash state, On-disk consistency invariant | ch08.it01, ch08.it03 | [Inference] Thinks a crash leaves an operation either fully done or not started. |
| `ch09.it02` | fsck and Its Limits | `conceptual` | Post-crash consistency check, Structural repair, Consistent versus correct | ch09.it01 | [Inference] Thinks fsck restores lost file contents. |
| `ch09.it03` | Write-Ahead Journaling | `mixed` | Transaction and commit record, Checkpoint, Idempotent replay | ch09.it01 | [Inference] Thinks journaling means no data can be lost.; [Inference] Thinks replaying a committed transaction twice must corrupt the disk. |
| `ch09.it04` | Journaling Modes | `conceptual` | Data journaling, Ordered metadata journaling, Writeback metadata journaling | ch09.it03 | [Inference] Thinks metadata journaling protects file contents. |
| `ch09.it05` | Crash-Safe Application Updates | `procedural` | fsync durability, Write-then-rename replacement, Directory fsync | ch00.it09, ch08.it04, ch09.it04 | [Inference] Thinks rename() alone makes new contents durable.; [Inference] Thinks retrying a failed fsync safely recovers the write. |
| `ch09.it06` | Unaided Crash-Consistency Diagnosis | `mixed` | Journal (jbd2) trace events, Missing ordering point, Recovery log evidence | ch08.it04, ch09.it02, ch09.it05 | [Inference] Thinks a clean remount means application data is intact. |
| `ch09.it07` | Capstone: A Cross-Subsystem Incident | `mixed` | Cross-subsystem causal chain, Competing-hypothesis elimination, Verification by reproduction | ch02.it07, ch04.it05, ch07.it07, ch09.it06 | [Inference] Thinks the first visible anomaly in a trace is the root cause. |
