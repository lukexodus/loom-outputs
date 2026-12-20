# Course Blueprint: C & POSIX Systems Programming

- **Expertise Level:** `novice`
- **Learning Goal:** Write leak-free, undefined-behavior-free C programs using manual heap allocation, pointers, and structs; implement POSIX process/file/pipe/socket/epoll and pthread synchronization primitives; and audit compiled binaries with GDB and Valgrind/ASan — unaided.
- **Assumed Prerequisites:** Basic arithmetic and rearranging a single equation, Ability to type and save a plain-text file in an editor, Access to a Linux (native, WSL, VM, or container) environment with gcc, make, gdb, and valgrind installed, Reading-level familiarity with the idea that programs contain variables, functions, and loops
- **Detected Pre-Training Gaps:** Binary/hexadecimal positional notation and two's complement integer encoding, Memory as a flat byte-addressed array; alignment and endianness, Shell navigation, exit statuses, and the compile/assemble/link pipeline with an edit-compile-run loop, CPU fetch-decode-execute cycle, registers, program counter, and status flags, Reading x86-64 assembly and the call stack (bridge from architecture to C), Writing C syntax from a blank file (learner can audit code but cannot yet produce it unaided)

## Learner Baseline

Target Expertise Level: novice
General Background: Computer Science student and software engineer with broad, mostly reading-level exposure across software engineering, computer systems, mathematics, natural sciences, economics, accounting, political science, history, and systems thinking. I have just started using constitutional Loom Weave; there may still be gaps in my foundations, so treat me as a novice in every domain and explicitly teach and reinforce prerequisites and fundamentals from first principles rather than assuming mastery.
Do NOT Assume (teach from scratch if needed): Mastery of any domain's foundations or prerequisites — reinforce fundamentals explicitly even if I have encountered the domain before, Syntax-level code recall — I audit code but cannot write it unaided; make me produce it, never assume it, Manual derivation of formulas, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Distributed Systems | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)
Domain [Systems Thinking | novice]: known=none specified (Prior exposure only; treat as novice and reinforce foundations from first principles.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Bits, Hex, and Two's Complement"]
    ch00_it02["ch00.it02: Memory as a Byte-Addressed Array"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: The Shell, the Compile Pipeline, and the Build Loop"]
    ch00_it04["ch00.it04: CPU Fetch-Decode-Execute, Registers, and Flags"]
    ch00_it01 --> ch00_it04
    ch00_it02 --> ch00_it04
    ch01_it01["ch01.it01: Reading x86-64: Registers, mov, lea, and Addressing"]
    ch00_it02 --> ch01_it01
    ch00_it04 --> ch01_it01
    ch01_it02["ch01.it02: Control Flow in Assembly: Flags, Jumps, and Loops"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: The Call Stack: push, pop, call, ret, and Frames"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: First C From a Blank File: Types, Calls, and the ABI"]
    ch01_it03 --> ch01_it04
    ch00_it03 --> ch01_it04
    ch02_it01["ch02.it01: Scope, Storage Duration, and Pass-by-Value"]
    ch01_it04 --> ch02_it01
    ch02_it02["ch02.it02: Integer Promotion, Conversion, and Overflow Rules"]
    ch02_it01 --> ch02_it02
    ch00_it01 --> ch02_it02
    ch02_it03["ch02.it03: Undefined Behavior as a Contract With the Optimizer"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Safety Nets: Warnings, UBSan, and a First ASan Run"]
    ch02_it03 --> ch02_it04
    ch00_it03 --> ch02_it04
    ch03_it01["ch03.it01: Pointers as Typed Addresses"]
    ch02_it01 --> ch03_it01
    ch01_it01 --> ch03_it01
    ch03_it02["ch03.it02: Pointer Arithmetic, Arrays, and Bounds"]
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Out-Parameters, const, and NULL"]
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: C Strings and Buffer Discipline"]
    ch03_it02 --> ch03_it04
    ch02_it04 --> ch03_it04
    ch03_it05["ch03.it05: Pointer Arrays, Pointer-to-Pointer, and Function Pointers"]
    ch03_it03 --> ch03_it05
    ch04_it01["ch04.it01: Struct Layout, Padding, and Alignment"]
    ch03_it02 --> ch04_it01
    ch00_it02 --> ch04_it01
    ch04_it02["ch04.it02: malloc, calloc, free, and the Heap Contract"]
    ch04_it01 --> ch04_it02
    ch03_it03 --> ch04_it02
    ch04_it03["ch04.it03: Lifetime Bugs: Use-After-Free, Double Free, Dangling, and Leaks"]
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Ownership, realloc, and Error-Path Cleanup"]
    ch04_it03 --> ch04_it04
    ch03_it05 --> ch04_it04
    ch05_it01["ch05.it01: GDB Essentials: Break, Step, Print, Backtrace"]
    ch01_it03 --> ch05_it01
    ch02_it04 --> ch05_it01
    ch05_it02["ch05.it02: GDB Memory Inspection: x, Registers, Watchpoints, Core Dumps"]
    ch05_it01 --> ch05_it02
    ch03_it01 --> ch05_it02
    ch05_it03["ch05.it03: Valgrind Memcheck: Invalid Accesses and Leak Categories"]
    ch04_it03 --> ch05_it03
    ch05_it04["ch05.it04: ASan and UBSan Triage"]
    ch05_it03 --> ch05_it04
    ch02_it04 --> ch05_it04
    ch05_it05["ch05.it05: Capstone: Dynamic Array and Linked List From a Blank File"]
    ch04_it04 --> ch05_it05
    ch05_it03 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch06_it01["ch06.it01: System Calls and File Descriptors"]
    ch01_it03 --> ch06_it01
    ch04_it04 --> ch06_it01
    ch06_it02["ch06.it02: Robust I/O: Short Reads, Short Writes, and EINTR"]
    ch06_it01 --> ch06_it02
    ch03_it04 --> ch06_it02
    ch06_it03["ch06.it03: fork, wait, and Process Lifecycles"]
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: exec, argv/envp, and File Descriptor Inheritance"]
    ch06_it03 --> ch06_it04
    ch07_it01["ch07.it01: pipe(): Byte Channels, Blocking, and EOF"]
    ch06_it04 --> ch07_it01
    ch07_it02["ch07.it02: dup2 Redirection and a Two-Stage Pipeline"]
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Signals, sigaction, and Async-Signal Safety"]
    ch07_it02 --> ch07_it03
    ch02_it03 --> ch07_it03
    ch08_it01["ch08.it01: TCP Sockets: Client and Server Lifecycle"]
    ch07_it01 --> ch08_it01
    ch06_it02 --> ch08_it01
    ch08_it02["ch08.it02: Byte Streams, Message Framing, and Partial Reads"]
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Why Blocking Fails: O_NONBLOCK and Readiness"]
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: epoll: Level-Triggered Event Loop With Per-Connection State"]
    ch08_it03 --> ch08_it04
    ch08_it05["ch08.it05: Edge-Triggered Mode, Connection Cleanup, and Event-Loop Audit"]
    ch08_it04 --> ch08_it05
    ch05_it04 --> ch08_it05
    ch09_it01["ch09.it01: pthreads: Shared Memory, Private Stacks, create and join"]
    ch06_it03 --> ch09_it01
    ch04_it02 --> ch09_it01
    ch09_it02["ch09.it02: Data Races: Non-Atomic Read-Modify-Write and UB"]
    ch09_it01 --> ch09_it02
    ch01_it01 --> ch09_it02
    ch09_it03["ch09.it03: Mutexes, Critical Sections, and Invariants"]
    ch09_it02 --> ch09_it03
    ch09_it04["ch09.it04: Condition Variables and the Bounded Queue"]
    ch09_it03 --> ch09_it04
    ch09_it05["ch09.it05: Deadlock, Lock Ordering, and Concurrency Audit Tools"]
    ch09_it04 --> ch09_it05
    ch05_it01 --> ch09_it05
    ch09_it06["ch09.it06: Capstone: Write and Audit a Concurrent Server Unaided"]
    ch09_it05 --> ch09_it06
    ch08_it05 --> ch09_it06
    ch05_it05 --> ch09_it06
```

## Chapter 0: Pre-training: Machine Foundations *(Pre-Training)*

Everything C will later abstract (bits, bytes, addresses, registers, toolchain) is first made concrete and hand-traceable.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Bits, Hex, and Two's Complement | `mixed` | Positional binary and hexadecimal notation, Two's complement signed encoding, Fixed-width wraparound | Basic arithmetic and rearranging a single equation | A byte pattern has one inherent numeric value regardless of declared width and signedness; Overflow is an error the hardware reports |
| `ch00.it02` | Memory as a Byte-Addressed Array | `conceptual` | Byte addresses and address ranges, Word size and alignment, Little-endian byte order | ch00.it01 | Memory is organized as variables with names rather than anonymous bytes with addresses; The most significant byte is always stored at the lowest address |
| `ch00.it03` | The Shell, the Compile Pipeline, and the Build Loop | `procedural` | Shell navigation, files, and exit status ($?), Four compile stages: preprocess, compile, assemble, link, Edit-compile-run loop with a minimal Makefile | Access to a Linux (native, WSL, VM, or container) environment with gcc, make, gdb, and valgrind installed, Ability to type and save a plain-text file in an editor | gcc turns source into an executable in one opaque step; A program that compiles without errors is correct |
| `ch00.it04` | CPU Fetch-Decode-Execute, Registers, and Flags | `conceptual` | Registers and the program counter, Fetch-decode-execute cycle, Status flags (zero, sign, carry, overflow) | ch00.it01, ch00.it02 | The CPU runs whole programs or lines of source, not one machine instruction at a time; Variables live in the CPU rather than being loaded from and stored to memory |

## Chapter 1: From Assembly to C: The x86-64 Bridge

C is understood as a thin, predictable layer over x86-64 instructions, registers, and the call stack.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Reading x86-64: Registers, mov, lea, and Addressing | `procedural` | x86-64 general-purpose registers (Intel syntax), mov versus lea, Memory operand [base + index*scale + disp] | ch00.it02, ch00.it04 | lea reads memory the way mov does; Brackets mean the same as parentheses in math; they actually denote a memory access |
| `ch01.it02` | Control Flow in Assembly: Flags, Jumps, and Loops | `procedural` | cmp/test setting RFLAGS, Conditional jumps and labels, if/while lowered to compare-and-jump | ch01.it01 | cmp stores a boolean result in a register; Jumps are relative to source lines rather than to instruction addresses |
| `ch01.it03` | The Call Stack: push, pop, call, ret, and Frames | `conceptual` | rsp and push/pop semantics, call/ret and the return address, Stack frame layout for locals | ch01.it02 | Local variables persist in memory with valid contents after the function returns; The stack is a separate machine from the rest of memory |
| `ch01.it04` | First C From a Blank File: Types, Calls, and the ABI | `mixed` | C integer types and sizeof, System V argument and return registers, Mapping C statements to instructions with gcc -S | ch01.it03, ch00.it03 | Every C int is 32 bits on every platform; C source lines map one-to-one onto machine instructions |

## Chapter 2: C Semantics, Integer Rules, and Undefined Behavior

C is a contract in which the programmer promises to avoid undefined behavior and the optimizer assumes that promise.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Scope, Storage Duration, and Pass-by-Value | `conceptual` | Block scope versus storage duration (automatic and static), Pass-by-value argument copying, Prototypes, headers, and translation units | ch01.it04 | C passes arguments by reference; A variable's scope and its lifetime are the same thing |
| `ch02.it02` | Integer Promotion, Conversion, and Overflow Rules | `mixed` | Integer promotions and usual arithmetic conversions, Signed overflow (UB) versus unsigned wraparound (defined), Shift and division edge cases | ch02.it01, ch00.it01 | Signed overflow in C simply wraps like the hardware; Comparing signed and unsigned values compares them as mathematical numbers |
| `ch02.it03` | Undefined Behavior as a Contract With the Optimizer | `conceptual` | Undefined versus unspecified versus implementation-defined behavior, Uninitialized reads, Optimizer assumes UB never happens | ch02.it02 | If a program ran correctly once, it has no UB; UB means the program will crash |
| `ch02.it04` | Safety Nets: Warnings, UBSan, and a First ASan Run | `procedural` | -Wall -Wextra and reading diagnostics, UndefinedBehaviorSanitizer (UBSan), First AddressSanitizer (ASan) run | ch02.it03, ch00.it03 | No warnings means no bugs; A clean sanitizer run proves the absence of UB |

## Chapter 3: Pointers, Arrays, and Strings

A pointer is a typed address stored in ordinary memory, and arrays and strings are just disciplined use of that idea.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Pointers as Typed Addresses | `conceptual` | Pointer as typed address, Address-of (&) and dereference (*), A pointer variable itself occupies memory | ch02.it01, ch01.it01 | A pointer contains the value it points to; int *p, q; declares two pointers |
| `ch03.it02` | Pointer Arithmetic, Arrays, and Bounds | `mixed` | Pointer arithmetic scaled by sizeof, Array-to-pointer decay, One-past-the-end and bounds | ch03.it01 | p + 1 adds one byte to the address; Arrays and pointers are the same thing |
| `ch03.it03` | Out-Parameters, const, and NULL | `mixed` | Out-parameters via pointers, const correctness, NULL and invalid-pointer checks | ch03.it02 | Checking a pointer against NULL guarantees it is safe to dereference; const makes the pointed-to data immutable in memory |
| `ch03.it04` | C Strings and Buffer Discipline | `mixed` | NUL-terminated char arrays, Buffer sizing including the terminator, Bounded copy idioms (snprintf, memcpy with explicit length) | ch03.it02, ch02.it04 | C has a string type that tracks its own length; strncpy is the safe version of strcpy |
| `ch03.it05` | Pointer Arrays, Pointer-to-Pointer, and Function Pointers | `mixed` | Function pointers and their declaration syntax, Arrays of pointers and pointer-to-pointer (argv), Callbacks (qsort comparator) | ch03.it03 | Function pointer declarations can be read left to right like ordinary types; A pointer-to-pointer must point at a heap object |

## Chapter 4: Structs, Memory Layout, and Heap Lifetime

Every object has a layout and a lifetime, and manual heap management means you own both.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Struct Layout, Padding, and Alignment | `conceptual` | Struct member offsets, Padding and alignment, Passing structs by value versus by pointer | ch03.it02, ch00.it02 | sizeof(struct) equals the sum of member sizes; Member order does not affect size |
| `ch04.it02` | malloc, calloc, free, and the Heap Contract | `mixed` | Heap versus stack lifetime, malloc/calloc/free contract, Sizing with sizeof *p and checking for failure | ch04.it01, ch03.it03 | malloc zeroes the memory it returns; free(p) makes p NULL or otherwise safe to use |
| `ch04.it03` | Lifetime Bugs: Use-After-Free, Double Free, Dangling, and Leaks | `mixed` | Use-after-free and double free, Dangling pointers to stack objects, Leaks and lost ownership | ch04.it02 | Freed memory is immediately zeroed or unmapped so misuse always crashes; A leak is a bug only if the program runs for a long time |
| `ch04.it04` | Ownership, realloc, and Error-Path Cleanup | `procedural` | Ownership and create/destroy pairing, realloc and pointer invalidation, Single-exit cleanup with goto | ch04.it03, ch03.it05 | p = realloc(p, n) is always safe; Early return on error is harmless once the main work has not started |

## Chapter 5: Audit Toolchain and Leak-Free Data Structures

GDB, Valgrind, and ASan turn invisible memory behavior into evidence, which is then used to build verified containers.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | GDB Essentials: Break, Step, Print, Backtrace | `procedural` | Breakpoints and stepping (break/run/next/step/continue), print and display of variables, backtrace and frame navigation | ch01.it03, ch02.it04 | The line GDB reports at a crash is always where the bug was introduced; Debugging requires editing source with printf |
| `ch05.it02` | GDB Memory Inspection: x, Registers, Watchpoints, Core Dumps | `procedural` | x command and info registers, Watchpoints, Post-mortem analysis with core dumps | ch05.it01, ch03.it01 | print shows what is in memory regardless of type; it interprets bytes by the declared type; Core dumps require the program to still be running |
| `ch05.it03` | Valgrind Memcheck: Invalid Accesses and Leak Categories | `procedural` | Invalid read/write and uninitialized-value reports, Definitely/indirectly/possibly lost versus still reachable, Allocation and free stack traces | ch04.it03 | Still reachable memory is always a leak bug; Valgrind reports only crashes |
| `ch05.it04` | ASan and UBSan Triage | `procedural` | Reading ASan reports (access type, shadow bytes, allocation site), Redzones and quarantine as detection mechanism, Choosing among ASan, UBSan, and Valgrind | ch05.it03, ch02.it04 | ASan and Valgrind detect exactly the same bugs; A sanitizer report line number always marks the root cause |
| `ch05.it05` | Capstone: Dynamic Array and Linked List From a Blank File | `mixed` | Container invariants (size, capacity, head/next), Test-driven leak audit workflow | ch04.it04, ch05.it03, ch05.it04 | Freeing the head node frees the whole list; A container that passes its tests is leak-free without an audit run |

## Chapter 6: System Calls, File Descriptors, and Processes

A process is an address space plus a table of file descriptors that cross into the kernel only through system calls.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | System Calls and File Descriptors | `conceptual` | User/kernel boundary and system calls, File descriptor table, open/read/write/close with errno | ch01.it03, ch04.it04 | A file descriptor is the file itself rather than an index into a per-process table; errno is reset to 0 on each success |
| `ch06.it02` | Robust I/O: Short Reads, Short Writes, and EINTR | `procedural` | Short reads and short writes, EINTR and retry loops, Error reporting with perror/strerror | ch06.it01, ch03.it04 | write() writes everything it is given or fails; read() returning 0 means an error |
| `ch06.it03` | fork, wait, and Process Lifecycles | `conceptual` | fork and the duplicated address space, Return-value branching (parent versus child), wait/waitpid, exit status, and zombies | ch06.it02 | fork returns twice in the same process; Parent and child share variables after fork |
| `ch06.it04` | exec, argv/envp, and File Descriptor Inheritance | `procedural` | execve and argv/envp, fork-exec pattern, fd inheritance and FD_CLOEXEC | ch06.it03 | exec creates a new process; Code after a successful exec runs when the new program exits |

## Chapter 7: Pipes, Redirection, and Signals

Processes communicate through kernel-managed byte channels whose open and closed ends define their behavior.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | pipe(): Byte Channels, Blocking, and EOF | `conceptual` | pipe() returning two descriptors, Blocking and EOF semantics, Close-every-unused-end rule | ch06.it04 | EOF arrives when the writer finishes writing, regardless of open descriptors; A pipe preserves message boundaries |
| `ch07.it02` | dup2 Redirection and a Two-Stage Pipeline | `procedural` | dup2 and fd table rewiring, Building a | b pipelines, Exit-status propagation | ch07.it01 | dup2 copies the file contents; The shell itself implements the pipe data transfer |
| `ch07.it03` | Signals, sigaction, and Async-Signal Safety | `mixed` | Signals and sigaction handlers, Async-signal-safe functions, Flag-and-handle pattern with volatile sig_atomic_t | ch07.it02, ch02.it03 | A signal handler runs in a separate thread; It is safe to call printf or free inside a handler |

## Chapter 8: Sockets and epoll Event Loops

A network server is a file-descriptor state machine that must handle partial I/O and never block on one client.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | TCP Sockets: Client and Server Lifecycle | `procedural` | Socket as a file descriptor, Server lifecycle: socket, bind, listen, accept, Client connect, Network byte order (htons/htonl) | ch07.it01, ch06.it02 | accept returns the listening socket again; Host byte order is correct for port numbers on the wire |
| `ch08.it02` | Byte Streams, Message Framing, and Partial Reads | `mixed` | TCP stream versus message boundaries, Length-prefix framing, Accumulation buffer for partial reads | ch08.it01 | One send() corresponds to exactly one recv(); A length field from the network can be trusted for allocation |
| `ch08.it03` | Why Blocking Fails: O_NONBLOCK and Readiness | `conceptual` | One blocked client stalls an iterative server, O_NONBLOCK and EAGAIN, Readiness versus completion | ch08.it02 | Nonblocking I/O means the data is delivered faster; EAGAIN is a fatal error |
| `ch08.it04` | epoll: Level-Triggered Event Loop With Per-Connection State | `procedural` | epoll_create1, epoll_ctl, epoll_wait, Level-triggered event loop, Per-connection state struct | ch08.it03 | epoll_wait returns the data itself; A per-connection struct can live on the loop's stack |
| `ch08.it05` | Edge-Triggered Mode, Connection Cleanup, and Event-Loop Audit | `mixed` | Edge-triggered drain-until-EAGAIN, Connection teardown (EPOLLRDHUP, close removes from epoll), Leak and fd-leak audit of a running server | ch08.it04, ch05.it04 | Edge-triggered mode redelivers the event until data is read; Closing the socket is enough to free the connection's heap state |

## Chapter 9: Threads, Synchronization, and Concurrent Auditing

Threads share memory, so every shared mutable object needs an explicit synchronization contract that tools can check.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch09.it01` | pthreads: Shared Memory, Private Stacks, create and join | `conceptual` | Threads share heap and globals but have private stacks, pthread_create and pthread_join, Passing thread arguments safely (stack versus heap lifetime) | ch06.it03, ch04.it02 | Each thread gets its own copy of global variables; Passing the address of a loop variable to a thread is safe |
| `ch09.it02` | Data Races: Non-Atomic Read-Modify-Write and UB | `conceptual` | Data race definition, counter++ as load/add/store interleaving, Data race is UB in C11 | ch09.it01, ch01.it01 | counter++ is a single indivisible operation; A data race just yields an old value, not undefined behavior |
| `ch09.it03` | Mutexes, Critical Sections, and Invariants | `mixed` | pthread_mutex lock/unlock and critical sections, Invariants protected by a lock, Lock scope and granularity | ch09.it02 | A mutex protects variables automatically; Locking only the writers is enough |
| `ch09.it04` | Condition Variables and the Bounded Queue | `procedural` | pthread_cond_wait/signal/broadcast, Predicate loop and spurious wakeups, Producer/consumer bounded queue | ch09.it03 | pthread_cond_wait can use if instead of while; A signal is remembered until a thread waits |
| `ch09.it05` | Deadlock, Lock Ordering, and Concurrency Audit Tools | `mixed` | Deadlock conditions and lock ordering, ThreadSanitizer and Helgrind race reports, GDB thread inspection (info threads, thread apply all bt) | ch09.it04, ch05.it01 | Deadlock needs more than two threads; A clean TSan run proves there are no races |
| `ch09.it06` | Capstone: Write and Audit a Concurrent Server Unaided | `mixed` | Integrated design under constraints, Audit workflow checklist (static, sanitizer, Valgrind, GDB) | ch09.it05, ch08.it05, ch05.it05 | Auditing is a one-time step done after the code is finished; Passing all tests means ownership and locking are correct |
