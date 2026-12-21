## The Context Switch, Register by Register

### Advance Organizer

**Goal.** By the end, you can trace by hand how one CPU stops running thread A and starts running thread B, naming where every register value is saved and where it is restored from.

**What you already have:**

- **Function calls (ch00.it07):** a call records a return address, and each active function keeps its data in a stack frame located using the stack pointer.
- **Timer interrupts (ch01.it02):** a timer can force the CPU out of user code and into the kernel.
- **Threads and queues (ch01.it03):** a thread is what gets scheduled, and it can be running, runnable (on a run queue) or blocked (on a wait queue).
- **Crossing into the kernel (ch01.it01):** a trap enters kernel mode, and return-from-trap goes back to user mode.

**When this procedure applies.** Use it when the kernel stops one thread and resumes a different one on the same core. Here A and B belong to the **same process**, so they share the same memory.

**Three new ideas:**

| Term | Plain meaning |
| --- | --- |
| Per-thread kernel stack | A private stack, in kernel memory, that the kernel uses while working for one particular thread |
| Saved user register frame | A copy of the register values the thread had in user mode, taken on entry to the kernel |
| Kernel context switch | Saving one thread's kernel-mode registers and loading another's |

Two more words appear throughout. A **mode switch** is a change between user mode and kernel mode. The **scheduler** is the kernel code that picks which thread runs next.

> [!question] Entry Prediction
>
> 1. Thread A makes a system call that asks for its process ID. The kernel answers at once and A carries on. How many mode switches happen, and how many context switches?
> 2. Suppose all threads shared **one** kernel stack. A is halfway through some kernel functions when the kernel switches to B. What goes wrong?

> [!check]- Answer & Why
>
> 1. **Two mode switches, zero context switches** (assuming no interrupt switches threads in the meantime). The CPU goes user → kernel → user, but it works for A the whole time. Changing privilege is not the same as changing threads.
> 2. B's kernel function calls would use the same stack memory and **overwrite A's unfinished stack frames**, including return addresses. When A resumed, it would return to the wrong place or read B's data. Each paused thread needs its kernel stack left untouched.

### Conceptual Why + Worked Example

#### Why there are two separate saves

A core has only **one physical set of registers**. A thread uses them in two ways: its own program uses them in user mode, and kernel code working on its behalf uses them in kernel mode. Both sets of values must survive, so they are saved separately.

|  | Saved user register frame | Saved kernel context |
| --- | --- | --- |
| Holds | User-mode values | Kernel-mode values |
| Saved by | Trap entry | The switch routine |
| When | Every trap from user mode | Only when the kernel changes threads |
| Stored in (our model) | Top of that thread's kernel stack | That thread's record (a `struct`) |
| Restored by | Return-from-trap | The switch routine, when the thread is picked again |

#### The teaching machine

Our CPU has four registers: **PC**, **SP**, and two general-purpose registers, **R1** and **R2**. Each saved value takes 4 bytes, so a full set takes 16 bytes. Stacks grow toward lower addresses.

The switch routine, in C-like pseudocode:

```c
/* Real kernels write this in assembly (individual CPU instructions),
   because ordinary C cannot name SP or a chosen register. */
void switch_ctx(struct context *old, struct context *next) {
    old->pc = RETURN_ADDRESS;   /* where the caller should resume */
    old->sp = CALLER_SP;        /* caller's stack position        */
    old->r1 = R1;
    old->r2 = R2;

    R1 = next->r1;
    R2 = next->r2;
    SP = next->sp;
    jump_to(next->pc);          /* "return" into the next thread  */
}
```

#### Starting state

- **A is running in user mode:** PC = `0x0410` (next instruction), SP = `0x7F00`, R1 = 5, R2 = 100.
- **A's kernel stack** starts at `0x9000` and is empty.
- **B is runnable.** A timer interrupted it earlier, so it already has both saves:
  - User frame at `0xAFF0`: PC = `0x0880`, SP = `0x6E00`, R1 = 42, R2 = 7
  - Kernel context in its record `TB`: PC = `0xC250`, SP = `0xAFC0`, R1 = `0x33`, R2 = `0x44`

#### The whole path

```mermaid
sequenceDiagram
    participant AU as A user code
    participant AK as A kernel stack
    participant T as Thread records
    participant BK as B kernel stack
    participant BU as B user code
    AU->>AK: 1. Trap entry saves A's user frame (mode switch)
    AK->>AK: 2. Handler and scheduler run, choose B
    AK->>T: 3. switch_ctx saves A's kernel context in TA
    T->>BK: 4. switch_ctx loads B's kernel context from TB (context switch)
    BK->>BK: 5. B's paused kernel functions return
    BK->>BU: 6. Return-from-trap restores B's user frame (mode switch)
```

#### Step by step

**Step 1: timer interrupt and trap entry.** The CPU enters kernel mode. Trap entry (hardware plus a few kernel instructions) moves SP to A's kernel stack, saves A's user PC, SP, R1 and R2 there, and jumps to the handler at `0xC100`.

*Why:* kernel code is about to use these registers, so A's values must be copied first. The kernel uses its own stack because it cannot trust a user program's SP to point at safe memory.

**Step 2: the handler calls the scheduler.** These calls push stack frames, moving SP down to `0x8FC0`. The kernel code now has `0x11` in R1 and `0x22` in R2. The scheduler chooses B.

*Why:* this is ordinary function calling, on A's kernel stack. A's kernel stack now looks like this:

```text
0x9000            top of A's kernel stack
0x8FF0 - 0x8FFF   saved user frame: PC, SP, R1, R2
0x8FC0 - 0x8FEF   frames of the handler and scheduler   <- SP
below 0x8FC0      free
```

**Step 3: `switch_ctx` saves A.** It writes PC = `0xC250`, SP = `0x8FC0`, R1 = `0x11`, R2 = `0x22` into A's record `TA`. Here `0xC250` is the instruction in the scheduler just after the call to `switch_ctx`.

*Why:* these values describe exactly where A's kernel work paused. A's user values need no second save, since they are already in the frame.

**Step 4: `switch_ctx` loads B.** It loads R1 = `0x33`, R2 = `0x44`, SP = `0xAFC0`, then jumps to `0xC250`. The CPU is now working for B.

*Why:* loading SP changes which stack, and therefore which chain of unfinished function calls, the CPU will continue.

Notice that A and B both paused at `0xC250`, because both called `switch_ctx` from the same line. Their stacks differ, so their later returns follow different paths.

A common wrong expectation is that A's call to `switch_ctx` returns right away. **It does not.** The return that happens now completes **B's** earlier call. A's call completes only when some later switch loads `TA`.

**Step 5: B's kernel functions return.** The scheduler and handler frames are popped, leaving SP at B's user frame, `0xAFF0`.

*Why:* B is finishing the kernel work it had paused.

**Step 6: return-from-trap.** PC, SP, R1 and R2 are restored from B's frame and the CPU enters user mode.

*Why:* B's program continues as if it had never stopped.

#### The registers at each point

| After step | Mode | PC | SP | R1 | R2 | Working for |
| --- | --- | --- | --- | --- | --- | --- |
| Start | user | `0x0410` | `0x7F00` | 5 | 100 | A |
| 1 | kernel | `0xC100` | `0x8FF0` | 5 | 100 | A |
| 2 and 3 | kernel | in scheduler | `0x8FC0` | `0x11` | `0x22` | A |
| 4 | kernel | `0xC250` | `0xAFC0` | `0x33` | `0x44` | **B** |
| 5 | kernel | return path | `0xAFF0` | kernel value | kernel value | B |
| 6 | user | `0x0880` | `0x6E00` | 42 | 7 | B |

The trace has **two mode switches** (steps 1 and 6) and **one context switch** (steps 3 and 4). The context switch happens entirely inside kernel mode.

### Faded Example

Later, B is running and asks to read 64 bytes from an empty pipe, using file descriptor 3. There is nothing to read, so B must block. The scheduler chooses A, whose saves are still those from the worked example.

At the moment of the system call, B has PC = `0x0900` (the instruction to resume at), SP = `0x6DE0`, R1 = 3, R2 = 64. B's kernel stack starts at `0xB000`. When the kernel calls `switch_ctx`, its values are SP = `0xAFA0`, R1 = `0x55`, R2 = `0x66`.

> [!question] Fill in the blanks
>
> 1. Trap entry saves at address `______` the values PC = ____, SP = ____, R1 = ____, R2 = ____.
> 2. `switch_ctx` writes into `TB`: PC = ____, SP = ____, R1 = ____, R2 = ____.
> 3. Just after loading A: mode = ____, PC = ____, SP = ____, R1 = ____, R2 = ____.
> 4. After return-from-trap: mode = ____, PC = ____, SP = ____, R1 = ____, R2 = ____.
> 5. B's state is now ______, and it sits on a ______ queue.

> [!check]- Answer & Why
>
> 1. Address `0xAFF0`: PC = `0x0900`, SP = `0x6DE0`, R1 = 3, R2 = 64. The kernel stack was empty while B ran in user mode, so the frame goes at the top again.
> 2. PC = `0xC250`, SP = `0xAFA0`, R1 = `0x55`, R2 = `0x66`. These are **kernel** values. SP is lower than last time because more functions are unfinished (the read code as well as the scheduler).
> 3. Kernel mode, PC = `0xC250`, SP = `0x8FC0`, R1 = `0x11`, R2 = `0x22`. This comes from `TA`, saved in step 3 of the worked example. A's original call to `switch_ctx` finally returns.
> 4. User mode, PC = `0x0410`, SP = `0x7F00`, R1 = 5, R2 = 100. This comes from A's user frame.
> 5. **Blocked**, on a **wait** queue. It becomes runnable after data arrives and it is woken. A switched-out thread is therefore not always a runnable one.

### Boundary Conditions & Failure Modes

#### When the trace changes

| Situation | What is different |
| --- | --- |
| The scheduler picks the same thread again | The CPU enters and leaves the kernel, with no context switch |
| An interrupt arrives while already in kernel mode | On our machine, the interrupted kernel values are pushed lower on the current kernel stack, with no mode switch |
| The next thread belongs to another process | The address space (the process's view of memory) must also change, which ch03 covers |
| A thread has never run | No earlier saves exist, so the kernel must construct them (see Transfer B below) |

#### How real kernels differ from the model

- **Fewer registers in the switch.** Some registers are ones a function promises to leave unchanged for its caller. The switch must preserve those. The compiler has already saved any other value it still needs before making the call. The xv6 teaching kernel on RISC-V saves 14 registers here: the return address, SP and 12 others.
- **Different storage places.** Linux on x86-64 pushes those switch registers onto the kernel stack and keeps the kernel SP in the thread's record. xv6 on RISC-V keeps the user frame in a separate per-process page instead of on the kernel stack.
- **An extra stop.** xv6 switches from A to a per-core scheduler context, then from that context to B. That is two register switches to get from one thread to another.
- **More state.** Real CPUs have many more registers, including ones for decimal-point arithmetic, which need their own saving rules.

The idea that holds across these designs is that **each thread's user values and kernel resume point are kept in memory belonging to that thread** while it is off the CPU.

#### How it fails

- **A register is left out of the switch:** a resumed thread's kernel code sees another thread's value.
- **A kernel stack is too small:** deep call chains run past its end and corrupt other kernel memory or crash the system. Kernel stacks have a fixed, modest size.
- **A record holds a wrong SP:** the thread resumes on the wrong chain of function calls.

### Exit Check (Unassisted Problem & Transfer)

Work these without scrolling up.

> [!question] Problem: a chain of events  
> Threads C and D are in the same process. Kernel stacks start at `0xE000` (C) and `0xF000` (D). Each user frame takes 16 bytes.
>
> **D is runnable**, with a user frame (PC `0x2000`, SP `0x4F00`, R1 8, R2 8) and a kernel context (PC `0xC250`, SP `0xEFC0`, R1 `0x77`, R2 `0x88`).
>
> Then these events happen in order:
>
> 1. C, in user mode (PC `0x1200`, SP `0x5F00`, R1 1, R2 2), makes a system call that returns at once to C.
> 2. C runs on. A timer interrupts it when PC = `0x1248`, SP = `0x5EE0`, R1 = 9, R2 = 30. The scheduler picks D. At the switch, the kernel values are SP `0xDFC0`, R1 `0xA1`, R2 `0xA2`.
> 3. D runs in user mode, then makes a system call that blocks (PC `0x2010`, SP `0x4F00`, R1 4, R2 16). The scheduler picks C. At the switch, the kernel values are SP `0xEFA0`, R1 `0xB1`, R2 `0xB2`.
> 4. C returns to user mode.
>
> Find: (a) the number of mode switches and context switches; (b) the registers just after the second context switch; (c) C's registers back in user mode; (d) where D's saved values are at the end, and what they are.

> [!check]- Answer & Why  
> **(a) Six mode switches, two context switches.**
>
| Event | Mode switches | Context switches |
| --- | --- | --- |
| Quick system call | 2 | 0 |
| Timer on C, resume D | 2 | 1 |
| D blocks, resume C | 2 | 1 |
>
> **(b)** PC `0xC250`, SP `0xDFC0`, R1 `0xA1`, R2 `0xA2`, in kernel mode. These are C's kernel values from event 2.
>
> **(c)** PC `0x1248`, SP `0x5EE0`, R1 9, R2 30. The timer's trap entry saved a new frame at `0xDFF0`. The values from event 1 were already used and are no longer current.
>
> **(d)** D's user frame at `0xEFF0` holds PC `0x2010`, SP `0x4F00`, R1 4, R2 16. D's record holds PC `0xC250`, SP `0xEFA0`, R1 `0xB1`, R2 `0xB2`. D is blocked on a wait queue.

> [!question] Transfer A: diagnose a bug  
> Someone deletes both `old->r2 = R2` and `R2 = next->r2` from `switch_ctx`. In the worked example's A-to-B switch, what does B find in R2 (i) in kernel mode just after the switch, and (ii) after returning to user mode?

> [!check]- Answer & Why  
> (i) `0x22`, which is **A's kernel value**, instead of `0x44`. Nothing replaced what was in the physical register.
>
> (ii) **7, the correct value.** B's user R2 is restored from its user frame by return-from-trap, which the bug did not touch.
>
> The damage is in kernel mode. It could still spread if B's kernel code used the wrong value, for example as an address. When user registers look right but kernel code misbehaves after a switch, suspect the kernel context.

> [!question] Transfer B: a thread that has never run  
> You create thread E. Its kernel stack starts at `0x11000`. Its program should begin at `0x3000` with user SP `0x3E00`. A kernel routine at `0xC400` does nothing except return-from-trap using the frame at SP.
>
> Without changing `switch_ctx`, what must you write into memory so that an ordinary switch can start E?

> [!check]- Answer & Why  
> **A constructed user frame** at `0x10FF0`: PC `0x3000`, SP `0x3E00`, with chosen starting values for R1 and R2 (for example 0, or an argument for the thread).
>
> **A constructed kernel context** in E's record: PC `0xC400`, SP `0x10FF0`, R1 and R2 set to 0.
>
> Then mark E runnable and put it on a run queue.
>
> *Why:* `switch_ctx` only loads values and jumps. It cannot tell whether they were saved earlier or written by hand. It "returns" into `0xC400`, and return-from-trap then launches E's program as though E had been interrupted just before its first instruction.

**Ready to move on** if you got the counts, both kinds of register values and the reason for each, without looking back. If you mixed up (b) and (c) in the Problem, redo the faded example using two columns labelled "user" and "kernel".

### Retention Anchors

**Decision triggers**

| When you see | Ask or do |
| --- | --- |
| "The CPU entered the kernel" | Do **not** assume the thread changed |
| "Thread X stopped and Y resumed" | Trace X's two saves and Y's two restores |
| A thread blocks inside the kernel | Its unfinished calls stay on its own kernel stack |
| A register value is wrong after a switch | Decide first whether it is a user value or a kernel value |

**Invariants in our model**

- A thread running in user mode has an empty kernel stack.
- A switched-out thread has its user values in its frame and its kernel resume point in its record.
- A context switch happens in kernel mode.

**The order to recite:** trap in (save user) → switch (save A's kernel, load B's kernel) → trap out (restore B's user).

**Error traps**

- A mode switch changes **privilege**. A context switch changes **which thread** the CPU is working for.
- `switch_ctx` is entered on behalf of one thread and returns on behalf of another.
- The saved PC in the kernel context points into **kernel** code. The saved PC in the user frame points into **user** code.

**Next: ch01.it05, First Kernel Traces**, where you will start reading recorded evidence of this activity.
