## Table of Contents: Operating Systems Internals

### Pre-training: C, Machine, and Trace Foundations

- Bits, Bytes, and Hexadecimal
- C from a Blank File
- Writing Functions
- Splitting a Number into Fields
- Memory and Pointers
- Structs, the Heap, and a FIFO Queue
- How a CPU Runs a Function
- Ordered Trees and Graph Cycles
- Processes from User Space
- Reading a Timeline from a Trace

### Traps, Interrupts, and Context Switches

- Crossing into the Kernel
- Interrupts, Exceptions, and the Timer
- Threads, Task States, and Queues
- The Context Switch, Register by Register
- First Kernel Traces

### CPU Scheduling and Starvation

- Measuring a Schedule
- FIFO, Shortest-Job, and Round-Robin
- MLFQ: Learning from Behaviour
- Fair Shares and Virtual Runtime (CFS)
- Wakeups and the Move to EEVDF
- Other Ways to Keep a Task off the CPU
- Unaided Starvation Diagnosis

### Address Translation and Multi-Level Page Tables

- Virtual Address Spaces
- Paging by Hand
- Permissions and Faults
- Multi-Level Page Tables
- The TLB: Caching Translations

### Page Faults, Copy-on-Write, and Thrashing

- Demand Paging
- fork and Copy-on-Write
- Reclaim and Page Replacement
- Working Sets and Thrashing
- Unaided Memory Diagnosis

### Races, Atomicity, Locks, and Futexes

- Shared Memory and Interleavings
- Invariants, Critical Sections, and Mutexes
- Building a Lock from Atomics
- Memory Ordering
- Futexes: Sleep Only When Contended
- Unaided: Write and Defend a Futex Mutex

### Condition Variables, Semaphores, and Synchronization Design

- Waiting for a Condition
- The Bounded Buffer
- Semaphores
- Readers, Writers, and Starvation Again
- Unaided Synchronization Design

### Deadlock, Race, and Hang Diagnosis

- Anatomy of Deadlock
- Preventing Deadlock by Design
- Priority Inversion
- Locking Inside the Kernel
- Reading Hang Evidence
- Finding Races
- Unaided Concurrency Diagnosis

### Block Storage and Filesystem Structures

- Block Devices and Write Ordering
- Inodes, Bitmaps, and Directories
- What One File Operation Writes
- Tracing I/O from System Call to Device

### Crash Consistency, Journaling, and Capstone

- Enumerating Crash States
- fsck and Its Limits
- Write-Ahead Journaling
- Journaling Modes
- Crash-Safe Application Updates
- Unaided Crash-Consistency Diagnosis
- Capstone: A Cross-Subsystem Incident
