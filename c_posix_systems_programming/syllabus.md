## Table of Contents: C & POSIX Systems Programming

### Pre-training: Machine Foundations

- Bits, Hex, and Two's Complement
- Memory as a Byte-Addressed Array
- The Shell, the Compile Pipeline, and the Build Loop
- CPU Fetch-Decode-Execute, Registers, and Flags

### From Assembly to C: The x86-64 Bridge

- Reading x86-64: Registers, mov, lea, and Addressing
- Control Flow in Assembly: Flags, Jumps, and Loops
- The Call Stack: push, pop, call, ret, and Frames
- First C From a Blank File: Types, Calls, and the ABI

### C Semantics, Integer Rules, and Undefined Behavior

- Scope, Storage Duration, and Pass-by-Value
- Integer Promotion, Conversion, and Overflow Rules
- Undefined Behavior as a Contract With the Optimizer
- Safety Nets: Warnings, UBSan, and a First ASan Run

### Pointers, Arrays, and Strings

- Pointers as Typed Addresses
- Pointer Arithmetic, Arrays, and Bounds
- Out-Parameters, const, and NULL
- C Strings and Buffer Discipline
- Pointer Arrays, Pointer-to-Pointer, and Function Pointers

### Structs, Memory Layout, and Heap Lifetime

- Struct Layout, Padding, and Alignment
- malloc, calloc, free, and the Heap Contract
- Lifetime Bugs: Use-After-Free, Double Free, Dangling, and Leaks
- Ownership, realloc, and Error-Path Cleanup

### Audit Toolchain and Leak-Free Data Structures

- GDB Essentials: Break, Step, Print, Backtrace
- GDB Memory Inspection: x, Registers, Watchpoints, Core Dumps
- Valgrind Memcheck: Invalid Accesses and Leak Categories
- ASan and UBSan Triage
- Capstone: Dynamic Array and Linked List From a Blank File

### System Calls, File Descriptors, and Processes

- System Calls and File Descriptors
- Robust I/O: Short Reads, Short Writes, and EINTR
- fork, wait, and Process Lifecycles
- exec, argv/envp, and File Descriptor Inheritance

### Pipes, Redirection, and Signals

- pipe(): Byte Channels, Blocking, and EOF
- dup2 Redirection and a Two-Stage Pipeline
- Signals, sigaction, and Async-Signal Safety

### Sockets and epoll Event Loops

- TCP Sockets: Client and Server Lifecycle
- Byte Streams, Message Framing, and Partial Reads
- Why Blocking Fails: O_NONBLOCK and Readiness
- epoll: Level-Triggered Event Loop With Per-Connection State
- Edge-Triggered Mode, Connection Cleanup, and Event-Loop Audit

### Threads, Synchronization, and Concurrent Auditing

- pthreads: Shared Memory, Private Stacks, create and join
- Data Races: Non-Atomic Read-Modify-Write and UB
- Mutexes, Critical Sections, and Invariants
- Condition Variables and the Bounded Queue
- Deadlock, Lock Ordering, and Concurrency Audit Tools
- Capstone: Write and Audit a Concurrent Server Unaided
