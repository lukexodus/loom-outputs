## Interrupts, Exceptions, and the Timer

### Advance Organizer

**Refresher (ch01.it01):** a user program enters the kernel through a *system-call trap*, a special instruction that switches the core into kernel mode at an entry point the kernel chose, and *return-from-trap* sends it back.

That crossing has a gap: it happens only when the program **asks**. A program stuck in a loop never asks. This unit answers two questions:

1. How does the kernel get a CPU core back from a program that will not give it up?
2. When a core enters the kernel, what *kind* of event caused it?

**Where this fits:** crossing into the kernel → **the other ways in (this unit)** → how the kernel keeps track of the work waiting for a core. Later, when you diagnose one program getting too little CPU time, this is the mechanism underneath.

**Words used below**

| Word | Plain meaning |
| --- | --- |
| Instruction | One machine-level step the core carries out |
| Entry | Any event that makes a core switch into kernel code |
| Handler | The kernel function that runs for a particular kind of entry |
| Timer | A hardware circuit that sends a signal to a core after a set amount of time |

All machine-specific examples assume **Linux on x86-64** (the usual 64-bit Intel/AMD PC).

> [!question] Entry Prediction  
> A computer has **one core**. You run `int main(void) { for (;;) { } }`. The loop makes no system calls. What happens to the other programs?
>
> - **A.** They are frozen until you switch the machine off.
> - **B.** The operating system, running alongside, notices the loop and stops it.
> - **C.** Something outside the loop forces the core into the kernel.
>
> Pick one. If you pick B or C, name what does the noticing or forcing.

> [!check]- Answer & Why  
> **C.** A hardware timer sends a signal to the core. The core responds by entering the kernel, whatever instruction the program was about to do next.
>
> A would be true on a machine with no timer (or other interrupt) available. B fails because with one core busy executing the loop, no operating system instruction is executing to do any noticing.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a loop that never asks

The compiled form of `for (;;) { }` can be a single instruction that jumps to itself:

```asm
again:
    jmp again      ; set the program counter back to this same line
```

A core repeats one cycle: read the instruction at the program counter, execute it, move on. Here the program counter keeps returning to `again`. There is no system call, and nothing in the program's own code leads to the kernel.

#### Worked Example 1: the timer breaks in

Setup (illustrative numbers): one core, a timer that fires every 4 ms, process A (PID 41) spinning, and process B (PID 57) waiting for its turn.

| Time | Core mode | What happens | Why it matters |
| --- | --- | --- | --- |
| 0 ms | kernel → user | Return-from-trap into A. The timer is already set. | The kernel arranges its way back **before** letting go. |
| 0 to 4 ms | user | A executes `jmp` millions of times. | No kernel instruction runs on this core. |
| 4 ms | user → kernel | The timer fires. The core saves where A was, switches to kernel mode, and jumps to the timer handler. | A did not ask and did nothing to cause this. |
| just after 4 ms | kernel | The handler records that time has passed. The kernel decides B should go next. | Having the core back lets the kernel **choose**. |
| just after 4 ms | kernel → user | Return-from-trap into B. | A is paused, not destroyed. |
| 8 ms | user → kernel | The timer fires again. The kernel may resume A at its saved `jmp`. | A continues as if nothing happened. |

At a clock speed of 3 GHz, 4 ms is $3 \times 10^9 \times 0.004 = 12{,}000{,}000$ clock cycles. The loop gets a lot done between ticks, but it cannot prevent the next one.

#### Representation

```mermaid
sequenceDiagram
    participant A as Process A, user mode
    participant T as Timer hardware
    participant K as Kernel, kernel mode
    participant B as Process B, user mode
    K->>T: set timer (only the kernel may)
    K->>A: return-from-trap
    Note over A: endless loop
    T->>K: interrupt, core enters timer handler
    Note over K: A's registers saved, kernel chooses B
    K->>B: return-from-trap
```

#### Worked Example 2: all three kinds of entry in one program

```c
#include <stdio.h>

int main(void) {
    volatile int d = 0;                 /* volatile: really read it from memory */
    printf("start\n");                  /* step 1 */
    for (volatile long i = 0; i < 2000000000L; i++) { }   /* step 2 */
    printf("%d\n", 10 / d);             /* step 3 */
}
```

Compile with `gcc -Wall -O0 entries.c -o entries` and run it in a terminal. You should see `start`, a pause, and then a report of a `Floating point exception`.

| Step | What enters the kernel | Did the current instruction cause it? | Kind | Afterwards |
| --- | --- | --- | --- | --- |
| 1 | `printf` asks the kernel to write the text | Yes, on purpose | **System call** | Continues at the next instruction |
| 2 | Timer fires during the loop, many times | No | **Interrupt** | Continues where it left off |
| 3 | The divide instruction cannot produce a result | Yes, not as a request | **Exception** | The kernel ends the process |

For step 3, Linux reports the problem to the process with a *signal* (a notice delivered by the kernel), here named `SIGFPE`, whose default effect is to end the process. The "floating point" name is historical. This division uses integers.

#### Abstract: the rule

After the computer has started up, when a core is executing user code, kernel code begins on that core only through an entry. Classify the entry with two questions.

```mermaid
flowchart TD
    E["The core enters the kernel"] --> Q1{"Did the current instruction cause it?"}
    Q1 -->|No| I["Asynchronous interrupt"]
    Q1 -->|Yes| Q2{"Was it the instruction for requesting kernel service?"}
    Q2 -->|Yes| S["System call"]
    Q2 -->|No| X["Synchronous exception"]
```

- **Asynchronous interrupt:** an entry caused by something outside the current instruction, such as a timer, a keyboard or a network card. *Asynchronous* means its timing is not tied to the program's steps.
- **Synchronous exception:** an entry raised by the core because of the instruction it is executing. *Synchronous* means it is tied to that exact step.
- **Timer-driven preemption:** the kernel taking a core away from a program, without the program's cooperation, by way of a timer interrupt. *Preempt* means to take over before the other party is finished.

Names vary between books and processor manuals. Some use "trap" or "exception" for all entries. In this course, use the three categories above.

### First-Principles Mechanism & Misconceptions

#### Why the guarantee works

Preemption rests on three hardware facts working together.

| Requirement | If it were missing |
| --- | --- |
| The timer counts on its own, separately from the program | The loop could stop time from being measured by never cooperating |
| Only kernel mode can set the timer, disable interrupts, or choose handler addresses | A program could turn off the alarm or redirect it to its own code |
| The core checks for a waiting interrupt as it executes, normally between instructions | The signal would arrive and be ignored forever |

The handler addresses are in a table the kernel hands to the hardware at startup. The interrupted program does not choose where the core goes.

Notice that the timer gives the kernel an **opportunity**. It does not force a change of process. The kernel may look around and return straight to the same program.

#### Boundary: interrupts disabled

Kernel code can tell a core to hold off on interrupts for a short stretch, for example while updating data that a handler also uses. A timer signal that arrives then is not thrown away. It waits, marked as **pending**, until interrupts are enabled again.

**Worked Example 3.** Ticks are due at 4, 8 and 12 ms. Interrupts are disabled from 3 ms to 11 ms.

| Time | Event |
| --- | --- |
| 3 ms | Kernel disables interrupts |
| 4 ms | Tick arrives and becomes pending |
| 8 ms | Another tick arrives while one is already pending, so they merge |
| 11 ms | Interrupts enabled, and **one** timer interrupt is delivered |
| 12 ms | Next tick is delivered on time |

The response to the 4 ms tick was delayed by $11 - 4 = 7$ ms. Pending is a yes/no mark, not a counter, which is why two ticks became one delivery.

Where the simple model needs care:

- Disabling interrupts does **not** disable exceptions. A faulting instruction still enters the kernel.
- A few urgent *non-maskable* interrupts get through even when ordinary ones are disabled.
- "A tick every 4 ms" is a simplification. Linux can reduce or stop regular ticks on some cores, for instance idle ones. What matters is that the kernel has a timer or another interrupt arranged when it needs the core back.
- Each core is interrupted individually. A tick on core 0 does not move core 1 into the kernel.
- This unit's loop is in **user** code. An endless loop inside the kernel with interrupts disabled is not rescued by the timer.

#### Misconception 1: "The OS is a program that runs alongside and watches everything"

**Predict.** While process A spins on a one-core machine, how many operating system instructions execute between two timer ticks, assuming no other event occurs?

**Refute.** None. One core follows one program counter, and that counter is inside A's loop. Nothing is looking at A. The kernel is code that sits in memory and runs when an entry leads into it.

**Repair.** Replace "the OS watches" with "**the OS sets an alarm, lets go, and is called back**." With several cores, another core may be executing kernel code, but to pull this core into the kernel it has to send it an interrupt. Linux does have some background kernel processes, but they need a turn on a core too.

You can test part of this yourself. Save the loop as `spin.c`.

```bash
gcc -Wall -O2 spin.c -o spin
taskset -c 0 ./spin &                        # start the loop, restricted to core 0
taskset -c 0 echo "core 0 still serves others"
grep LOC /proc/interrupts                    # local timer interrupt counts per core
sleep 1
grep LOC /proc/interrupts
kill %1                                      # stop the loop
```

The `echo` should appear even though it must share core 0 with an endless loop. The first count column (core 0) should grow between the two readings, by an amount that depends on your kernel's settings. The `echo` shows that the kernel took the core back, but not *which* interrupt did it.

#### Misconception 2: "An exception means the program has a bug and dies"

**Predict.** Must every exception end the process?

**Refute.** No. An exception means the current instruction needs the kernel's attention. Sometimes the kernel can fix the underlying condition and let the **same instruction** run again. You will see the main example, the *page fault*, in the virtual memory chapter.

**Repair.** "Exception" describes **how** the kernel was entered. What the kernel does next is a separate decision.

### Contrasting Cases

| Situation | Caused by current instruction? | Classification | Reason |
| --- | --- | --- | --- |
| A network packet arrives while a program is adding numbers | No | Interrupt | The addition had nothing to do with the packet |
| A user program executes `cli`, the x86 instruction for disabling interrupts | Yes | Exception | User mode is not allowed to do this, so the core raises an exception and Linux normally ends the process |
| A program calls `read` to get bytes from a file | Yes, deliberately | System call | It is a request for kernel service |
| **Non-example:** a program calls its own function `add(2, 3)` | Not an entry | None | Control stays in user mode |
| **Non-example:** `if (d == 0)` skips a division | Not an entry | None | The program handled the case itself, and the faulty divide never ran |

The key contrast is between a timer interrupt and a divide exception. Run the Worked Example 2 program again: the divide fails at the same instruction every time, while the ticks land at different points in the loop from run to run.

> [!question] Faded Example  
> Ticks are due at 10, 20 and 30 ms. Interrupts are disabled from 7 ms to 13 ms. Fill in the blanks.
>
> 1. The 10 ms tick arrives and becomes ______.
> 2. It is delivered at ______ ms.
> 3. The delay is ______ ms.
> 4. The 20 ms tick is delivered at ______ ms.
> 5. This entry is classified as ______ because ______.

> [!check]- Answer & Why
>
> 1. **Pending.** The signal is held, not discarded.
> 2. **13 ms**, the moment interrupts are enabled.
> 3. $13 - 10 = 3$ ms. The delay runs from the tick's arrival, not from when interrupts were disabled.
> 4. **20 ms.** Interrupts are enabled by then, and the timer kept counting on its own.
> 5. **An asynchronous interrupt**, because the timer caused it, not the instruction the core happened to be on.

### Exit Check (Unassisted Production)

Answer in your own words before opening each key.

> [!question] 1. Mechanism recall  
> Explain how the kernel regains a core from an infinite loop. Include what must be set up beforehand and why the loop cannot prevent it.

> [!check]- Answer & Why  
> Beforehand, the kernel registers its handler addresses and sets a hardware timer, then returns into the program. The timer counts independently. When it fires, the core saves where the program was, switches to kernel mode and runs the timer handler. The kernel can then resume the same process or a different one.
>
> The loop cannot prevent this because user mode is not allowed to stop the timer, disable interrupts or change the handler addresses. A complete answer does not rely on the kernel "watching".

> [!question] 2. Discrimination  
> Classify each as system call, interrupt, exception, or no entry.
>
> - (a) A disk reports that data a program requested earlier is ready.
> - (b) A program dereferences address 0 and is terminated.
> - (c) A program calls `fork`.
> - (d) A program shifts and masks an integer to extract a field.
> - (e) A key is pressed while a program is in a loop.

> [!check]- Answer & Why
>
> - (a) **Interrupt.** The request came from a system call earlier, but the completion signal comes from the device at its own time. These are two separate entries.
> - (b) **Exception.** The memory-accessing instruction itself could not be completed.
> - (c) **System call.** It is a deliberate request to create a process.
> - (d) **No entry.** Ordinary instructions on the program's own data stay in user mode.
> - (e) **Interrupt.** The keyboard is outside the instruction stream.

> [!question] 3. Novel transfer  
> A device controller's kernel has a timer that fires at every whole millisecond. A faulty piece of kernel code disables interrupts at 2.4 ms and enables them at 7.9 ms.
>
> - (a) How many timer interrupts are delivered at 7.9 ms?
> - (b) How late is the response to the oldest waiting tick?
> - (c) A teammate suggests making the timer fire ten times as often. Does that fix the delay?

> [!check]- Answer & Why
>
> - (a) **One.** Ticks at 3, 4, 5, 6 and 7 ms arrived while interrupts were disabled, and the pending mark cannot count them.
> - (b) $7.9 - 3 = 4.9$ ms.
> - (c) **No.** More ticks still cannot get in while interrupts are disabled. The first would arrive sooner, at 2.5 ms, but delivery would still be at 7.9 ms. The fix is to shorten the stretch with interrupts disabled.

> [!question] 4. Spiral link to ch01.it01  
> Compare a system-call trap with a timer interrupt. Name two things they share and two ways they differ.

> [!check]- Answer & Why  
> **Shared:** both switch the core into kernel mode at an address the kernel chose, and both normally leave by return-from-trap.
>
> **Different:** the program initiates a system call, while hardware outside the instruction stream initiates a timer interrupt. A system call is expected to hand back a result, while an interrupt must leave the program's registers as they were, because the program does not know it happened and may be in the middle of a calculation.

### Retention Anchors

**Primitives**

- **Interrupt:** outside cause, any moment.
- **Exception:** the current instruction raises it without being a request.
- **System call:** the current instruction requests service.
- **Timer-driven preemption:** the kernel takes the core back using a timer interrupt.

**Causal edges**

- Kernel sets timer → returns to user code → timer fires → core enters handler → kernel chooses who goes next.
- Interrupts disabled → tick stays pending → response is delayed → repeated ticks may merge.

**Refuted misconceptions**

- ~~The OS constantly watches processes.~~ It runs on a core when an entry brings that core into it.
- ~~Every exception is fatal.~~ The entry type does not decide the outcome.
- ~~A faster timer overcomes disabled interrupts.~~ Delivery waits until they are enabled.
