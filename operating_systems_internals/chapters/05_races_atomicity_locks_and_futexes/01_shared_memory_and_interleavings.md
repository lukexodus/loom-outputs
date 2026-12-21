## Shared Memory and Interleavings

[Unverified] This label covers the whole unit because parts of it were not checked directly. The programs were not compiled or run while writing, the assembly and outputs are illustrative, and statements about common learner mistakes are inferences.

### Advance Organizer

**Where you are.** You can already explain how one thread runs instructions and how the kernel switches between threads. This unit asks what happens when two threads use **the same variable**.

**What we need first, and why:**

| Earlier idea | One-sentence refresher | Why we need it now |
| --- | --- | --- |
| How a CPU runs a function (ch00.it07) | The CPU follows the program counter (PC), does work in registers, and keeps each call's data in a stack frame. | A single line of C can take several of these small steps. |
| Context switch (ch01.it04) | The kernel saves one thread's registers and restores another's. | A half-finished calculation can be paused and resumed later. |
| Virtual address spaces (ch03.it01) | A process's addresses are translated through its page tables. | Threads of one process use the same translations, so they see the same memory. |

**Your learning arc:** shared memory → starting threads → one line as several steps → ordering those steps → a lost update.

**The problem this solves:** a program can be correct on one run and wrong on the next, with the same input.

> [!question] Entry Prediction  
> Two threads each run `counter++` 1,000,000 times on one shared `counter` that starts at 0.
>
> 1. What will the program print?
> 2. If the machine has only one CPU core, does your answer change?
>
> Write down both answers, with a reason, before opening the key.

> [!check]- Answer & Why
>
> 1. No single value is guaranteed. You might see 2,000,000, or you might see less, because one thread can overwrite the other's work.
> 2. One core still does not make it safe. The kernel can switch threads in the middle of `counter++`.
>
> If you predicted "always 2,000,000," keep that reasoning in mind. The rest of the unit shows which step of it fails.

---

### Concrete-to-Abstract Model

#### Step 1: A tally on a whiteboard

A whiteboard shows `7`. Asha and Ben each need to add one visitor. Each person must:

1. **Read** the board and remember the number.
2. **Add** one in their head.
3. **Write** the result on the board.

Suppose both read `7` before either writes. Both calculate `8`, and both write `8`. Two visitors arrived, but the tally rose by one.

The board is **shared**. The number in each person's head is **private**. Hold on to that distinction.

#### Step 2: What threads share

A **thread** is a task the kernel can schedule. Threads in the same process share one virtual address space.

| Shared by the threads | Private to each thread |
| --- | --- |
| Global variables (declared outside every function, one copy) | Register values, including the PC and stack pointer |
| Memory obtained from `malloc` (any thread with its address can use it) | Its own stack, used for its function calls and local variables |

One detail: another thread's stack is in the same address space, so it is reachable through a pointer. "Private" here means each thread normally uses only its own.

```mermaid
flowchart TB
    subgraph P["One process, one virtual address space"]
        G["SHARED memory: global counter"]
        subgraph A["Thread A"]
            AR["Private registers: PC, eax, stack pointer"]
            AS["Own stack: local i"]
        end
        subgraph B["Thread B"]
            BR["Private registers: PC, eax, stack pointer"]
            BS["Own stack: local i"]
        end
    end
    AR <-->|"load and store"| G
    BR <-->|"load and store"| G
```

Compare this with `fork`. After `fork`, parent and child have separate logical memory, and copy-on-write gives a writer its own copy of the page. A new thread gets **no copy** of the globals.

#### Step 3: Starting threads with `pthread_create` and `pthread_join`

**POSIX threads** (pthreads) is the standard C interface for threads on Unix-like systems. Save this as `race.c`:

```c
#include <pthread.h>
#include <stdio.h>

int counter = 0;              /* global: one copy, used by both threads */

void *worker(void *arg)
{
    (void)arg;                /* unused; this line silences a warning */
    for (int i = 0; i < 1000000; i++)
        counter++;
    return NULL;
}

int main(void)
{
    pthread_t a, b;           /* handles that identify the two threads */

    if (pthread_create(&a, NULL, worker, NULL) != 0)
        return 1;
    if (pthread_create(&b, NULL, worker, NULL) != 0)
        return 1;

    pthread_join(a, NULL);    /* wait until thread a finishes */
    pthread_join(b, NULL);    /* wait until thread b finishes */

    printf("counter = %d\n", counter);
    return 0;
}
```

```sh
gcc -Wall -Wextra -O0 -pthread race.c -o race
./race
```

`-O0` asks the compiler not to optimize, which keeps the machine code close to the C. `-pthread` enables thread support.

`void *` means "an address of unspecified type." Writing `worker` without parentheses passes the function's address instead of calling it.

| Argument of `pthread_create` | Meaning here |
| --- | --- |
| `&a` | Where to store the new thread's handle |
| `NULL` (second) | Use default settings |
| `worker` | The function the new thread starts in |
| `NULL` (fourth) | The value passed to `worker` as `arg` |

`pthread_create` returns 0 on success. The new thread is then runnable, and the scheduler decides when it runs. Thread `b` might even run before `a`.

`pthread_join` blocks the caller until the named thread finishes. If that thread has already finished, the call returns without waiting. The second argument could receive the worker's return value; `NULL` ignores it.

> [!question] Checkpoint: remove the joins  
> What can go wrong if you delete both `pthread_join` lines?

> [!check]- Answer & Why  
> `main` can print while the workers are still running, or before they start. Returning from `main` then ends the **whole process**, including unfinished threads.
>
> Joining makes `main` wait. It does **not** make `a` and `b` take turns with each other, since both were already created before the first join.

#### Step 4: One line of C, three machine steps

On x86-64, `gcc -O0` typically turns `counter++` into:

```asm
mov  eax, DWORD PTR counter[rip]    ; LOAD:  memory -> register
add  eax, 1                         ; ADD:   change the register
mov  DWORD PTR counter[rip], eax    ; STORE: register -> memory
```

Here `eax` is a 32-bit register, and `DWORD PTR counter[rip]` means the 4 bytes of memory holding `counter`. You can inspect your own compiler's version with `gcc -S -O0 -masm=intel race.c`, then open `race.s`.

This pattern is a **read-modify-write**: read a value, change it, write it back.

An operation is **atomic** if it is indivisible: no other thread can act or look partway through it. This three-instruction sequence is **non-atomic**. Another thread can run between any two of the steps.

#### Step 5: Interleavings

An **interleaving** is one particular order of the steps from several threads. Each thread's own steps stay in order, but the two threads' steps can be mixed.

Start with the smallest version. Treat each increment as just **L** (load) and **S** (compute and store). Here are all six orders for threads A and B, starting from 0:

| Order | Final counter |
| --- | --- |
| `LA SA LB SB` | 2 |
| `LB SB LA SA` | 2 |
| `LA LB SA SB` | 1 |
| `LA LB SB SA` | 1 |
| `LB LA SA SB` | 1 |
| `LB LA SB SA` | 1 |

With all three steps (load, add, store), there are 20 orders. Still only 2 of them give the answer 2: A finishes entirely first, or B does.

**Do not read this as "a 90% failure rate."** Real orders are not equally likely. A thread often runs many instructions before anything interrupts it.

#### Step 6: The general rule

```mermaid
sequenceDiagram
    participant A as Thread A
    participant M as counter in memory
    participant B as Thread B
    Note over M: value is 0
    M->>A: load, A's eax = 0
    M->>B: load, B's eax = 0
    Note over A: add, eax = 1
    Note over B: add, eax = 1
    A->>M: store 1
    B->>M: store 1
    Note over M: value is 1, one update lost
```

**Rule:** a store writes a value based on what that thread loaded earlier. If another thread updated the variable after that load, the store can overwrite the update. This is a **lost update**.

When a program's result depends on which order happens, it has a **race condition**.

The C standard is stricter about this program. Unsynchronized access to an ordinary variable by two threads, with at least one write, is a **data race** and is **undefined behavior**: C promises nothing about the result. Our load/add/store model explains how one particular compiled version loses updates. It is not a guarantee about every compiler or optimization level.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: losing an update on one core

**Setup:** one CPU core, `counter = 7`, and threads A and B each run `counter++` once.

| # | Running | What happens | A's `eax` | B's `eax` | `counter` | Why it matters |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | A | load | 7 | — | 7 | A now holds a private copy. |
| 2 | kernel | timer interrupt, switch to B | 7 (saved) | — | 7 | A's `eax` and PC are saved. Its PC points to `add`. |
| 3 | B | load | 7 (saved) | 7 | 7 | A has not stored, so B sees 7. |
| 4 | B | add | 7 (saved) | 8 | 7 | Only B's register changes. |
| 5 | B | store | 7 (saved) | 8 | **8** | B's update reaches memory. |
| 6 | kernel | switch to A | 7 (restored) | 8 (saved) | 8 | Restoring registers brings back the **old** 7. |
| 7 | A | add | 8 | 8 (saved) | 8 | A does not reload. It continues from `add`. |
| 8 | A | store | 8 | 8 (saved) | **8** | A overwrites 8 with 8. |

Two increments ran, but `counter` rose from 7 to only 8. The context switch worked correctly: it restored exactly what A had. The problem is that A's copy had become out of date.

#### Faded example: you finish the trace

> [!question] Fill in the blanks  
> `counter = 10`. Thread A runs `counter++`. Thread B runs `counter += 5`.
>
| # | Step | A's `eax` | B's `eax` | `counter` |
| --- | --- | --- | --- | --- |
| 1 | B load | — | ? | 10 |
| 2 | A load | ? | ? | 10 |
| 3 | A add | ? | ? | ? |
| 4 | A store | ? | ? | ? |
| 5 | B add | ? | ? | ? |
| 6 | B store | ? | ? | ? |
>
> What is the final value, and whose update was lost?

> [!check]- Answer & Why
>
| # | Step | A's `eax` | B's `eax` | `counter` |
| --- | --- | --- | --- | --- |
| 1 | B load | — | 10 | 10 |
| 2 | A load | 10 | 10 | 10 |
| 3 | A add | 11 | 10 | 10 |
| 4 | A store | 11 | 10 | 11 |
| 5 | B add | 11 | 15 | 11 |
| 6 | B store | 11 | 15 | 15 |
>
> The final value is **15**, although running one after the other would give 16. **A's update is lost**, because B calculated from the 10 it loaded before A's store.

#### Misconception repair

**[Inference] Misconception 1: "One line of C executes as one indivisible step."**

The CPU runs machine instructions, not C lines. In the listing above, `counter++` is three instructions.

Even if a compiler emits a single `add` to memory, that is not enough. On one x86 core, an interrupt will not split that addition, but a plain memory `add` is not atomic with respect to other cores. C also does not promise which instructions you get.

**[Inference] Misconception 2: "With one core, there can be no race."**

One core runs one thread at any instant, but it can **alternate** between threads. The worked example needed only a timer interrupt between A's load and A's store. With several cores, the steps can also overlap in time.

#### Experiment: a passing run proves little

```sh
for n in 1 2 3 4 5; do ./race; done
for n in 1 2 3 4 5; do taskset -c 0 ./race; done   # Linux: one core only
```

`taskset -c 0` restricts the program to CPU 0. An illustrative set of outputs, not a recorded run:

```text
counter = 1183742
counter = 1059311
counter = 2000000
```

[Inference] You may see fewer wrong results on one core, because a switch has to land between a load and its store. If you reduce the loop to 1,000, one thread may finish before the other starts, hiding the problem.

A correct output shows that **this run** produced the right number. It does not show that every possible order will.

#### Boundary conditions

| Situation | Can this lost update happen? |
| --- | --- |
| Two threads update the same variable without coordination | Yes |
| Two threads only read a variable that nobody is changing | No, there is no store to overwrite anything |
| Each thread updates its own separate variable, and `main` adds them after both joins | No, neither worker overwrites the other, and `main` reads after they finish |
| Two processes after `fork` update an ordinary global | No, each updates its own logical copy |

---

### Exit Check (Production & Transfer)

Answer all four without looking back. Move on when you can explain each answer, not just state it.

> [!question] 1. Explain the cause  
> Explain to a classmate how a single-core machine can lose an update. Where is A's out-of-date value while B runs?

> [!check]- Answer & Why  
> A loads the value into a register. Before A stores, an interrupt enters the kernel and the scheduler switches to B. A's register value is **saved in kernel memory** as part of A's state.
>
> B loads the unchanged value, adds, and stores. When A resumes, its old register value is restored. A adds to that old value and stores over B's result.
>
> A complete answer includes the private copy, the switch between load and store, and the overwriting store.

> [!question] 2. Produce it from a blank file  
> Write a C program in which `counter` starts at 100 and two threads each run `counter += 10` once. Then list an instruction order that ends at 110.

> [!check]- Answer & Why
>
> 
>
```c
#include <pthread.h>
#include <stdio.h>

int counter = 100;

void *worker(void *arg)
{
    (void)arg;
    counter += 10;
    return NULL;
}

int main(void)
{
    pthread_t a, b;
    if (pthread_create(&a, NULL, worker, NULL) != 0)
        return 1;
    if (pthread_create(&b, NULL, worker, NULL) != 0)
        return 1;
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    printf("counter = %d\n", counter);
    return 0;
}
```
>
> One losing order, assuming load/add/store code:
>
> `A load (100)` → `B load (100)` → `A add (110)` → `B add (110)` → `A store (110)` → `B store (110)`
>
> Both calculations start from 100, so the second store adds nothing new. [Inference] Real runs of this tiny program will usually print 120, which does not remove the possible bad order.

> [!question] 3. Transfer: the last seat  
> `seats_left` is a shared global equal to 1. Two threads each run:
>
> 
>
```c
if (seats_left > 0)
    seats_left--;    /* a ticket is sold */
```
>
> Find an order that sells two tickets. Can the final value differ between bad orders?

> [!check]- Answer & Why  
> Both threads must check `seats_left > 0` before either stores the decrease. Both then decide to sell.
>
> - **Ends at −1:** A checks, B checks, A loads 1 and stores 0, then B loads 0 and stores −1.
> - **Ends at 0:** A checks, B checks, both load 1 for the decrement, and both store 0.
>
> The second case is harder to notice: the counter looks reasonable, but two people hold one seat. The problem covers the **check and the update together**, because the decision can become out of date before it is used.

> [!question] 4. Judge the evidence  
> A teammate says, "I ran `race` 1,000 times and always got the right total, so there is no race." What do you conclude?

> [!check]- Answer & Why  
> The conclusion does not follow. The runs show only that no wrong total appeared in those 1,000 executions, under those conditions.
>
> A different core count, system load, compiler setting, or switch timing can produce different behavior. To show the race exists, one valid bad order in the code is enough. To show it is absent, you need a reason that covers **all** allowed orders.

---

### Retention Anchors

**Core primitives**

- **`pthread_create`:** starts a thread in the same address space.
- **`pthread_join`:** makes the caller wait for a thread to finish.
- **Interleaving:** one order of several threads' steps, preserving each thread's own order in our model.
- **Read-modify-write:** load, change, store.

**Causal chain**

shared variable → private register copy → another thread updates memory → first thread stores a result based on the old copy → update lost

**Boundary conditions**

- One line of C is not automatically atomic.
- One core does not remove races.
- A passing run does not show that a race is absent.
- The load/add/store trace is a model of particular compiled code. C itself treats the unsynchronized program as undefined behavior.

**Next:** you will work out what must stay true about shared data and how to keep other threads from interfering while it is being updated.
