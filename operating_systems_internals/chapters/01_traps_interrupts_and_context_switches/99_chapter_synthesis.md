## Chapter 1 Synthesis: Traps, Interrupts, and Context Switches

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    U["Thread running in user mode<br/>kernel stack empty"]
    SC["System call<br/>instruction requests service"]
    EX["Exception<br/>instruction raises it, not a request"]
    IR["Interrupt<br/>outside cause, such as timer or device"]
    K["Kernel mode at a kernel-chosen entry<br/>kernel stack, user registers saved"]
    Q{"What happens to<br/>the current thread?"}
    BL["Blocked<br/>on a wait queue, S or D"]
    RQ["Runnable<br/>on a run queue, R"]
    CS["Context switch<br/>save prev kernel context, load next"]
    RT["Restore user registers<br/>return-from-trap"]
    WK["Awaited event arrives<br/>wakeup"]

    U --> SC --> K
    U --> EX --> K
    U --> IR --> K
    K --> Q
    Q -->|"keeps the core"| RT
    Q -->|"cannot continue"| BL
    Q -->|"preempted, still able to run"| RQ
    BL --> CS
    RQ --> CS
    BL --> WK --> RQ
    RQ -->|"picked as next"| CS
    CS -->|"next thread finishes its kernel work"| RT
    RT --> U

    SC -.->|"visible to"| ST["strace line"]
    CS -.->|"recorded as"| SS["sched_switch"]
    WK -.->|"recorded as"| SW["sched_wakeup"]
```

### Side-by-Side Discrimination Table

| Confusable pair | It is the first when | It is the second when | Failure mode if confused |
| --- | --- | --- | --- |
| **Function call** vs **system call** | Control stays in user mode | A trap raises the mode and enters the kernel | You assume every library call shows up in `strace` |
| **System call** vs **exception** | The instruction asks for service | The instruction raises a condition without asking | You miss kernel entries such as page faults |
| **Exception** vs **interrupt** | The current instruction is the cause | The cause is outside the current instruction | You blame the running code for a device or timer event |
| **Mode switch** vs **context switch** | Privilege changes | The thread the CPU works for changes | You count every system call as a thread change |
| **User frame** vs **kernel context** | You need to resume user code | You need to resume the thread inside the kernel | You read a kernel PC as the program's location |
| **Runnable** vs **blocked** | The thread only needs a core | The thread needs an event first | You add CPU capacity for a thread that is waiting on I/O |
| **Run queue** vs **wait queue** | Waiting for a CPU | Waiting for an event | You expect a wakeup for a preempted thread |
| **`S`** vs **`D`** | An event or signal can wake it | The awaited event wakes it (killable variant excepted) | You expect an ordinary signal to end a `D` wait at once |
| **Voluntary** vs **involuntary switch** | The thread left because it blocked | The thread left while still runnable | You diagnose CPU contention as I/O waiting, or the reverse |
| **`sched_wakeup`** vs **`sched_switch`** | A blocked thread became runnable | A CPU changed from `prev` to `next` | You assume a woken thread ran immediately |
| **`strace`** vs **scheduler trace** | You ask what the program requested | You ask who held the CPU | You read `strace` silence as "nothing happened" |

### Interleaved Practice Set

> [!question] Problem 1: Read the trace  
> A machine has one CPU and no records are lost. The lines are simplified.
>
> 
>
```text
1  sched_switch  prev=editor  prev_state=S ==> next=zip
2  sched_switch  prev=zip     prev_state=R ==> next=backup
3  sched_wakeup  comm=editor
4  sched_switch  prev=backup  prev_state=D ==> next=editor
```
>
> 1. What state is each of the three threads in just after line 2?
> 2. Classify each departure as voluntary or involuntary.
> 3. Which departed threads need a wakeup before running again?
> 4. Did `editor` start running at line 3?

> [!check]- Answer & Why
>
> 1. `editor` is blocked, `zip` is runnable, and `backup` is running.
> 2. Line 1 is voluntary (`editor` blocked). Line 2 is involuntary (`zip` could still run). Line 4 is voluntary (`backup` blocked).
> 3. `editor` and `backup` need one. `editor` gets it at line 3, and the one for `backup` is not in this excerpt. `zip` needs none because it is already on the run queue.
> 4. No. Line 3 made it runnable. It started running at line 4, when `backup` gave up the CPU by blocking.

> [!question] Problem 2: Rebuild the timeline  
> One CPU. Thread A calls `read()` on a keyboard with no input waiting. Thread B was preempted earlier and is runnable. After the key-press handler finishes, the CPU returns to B. Put these events in order.
>
> - **a.** A key-press interrupt arrives while B runs user code.
> - **b.** A traps into the kernel and its user registers are saved.
> - **c.** The handler makes A runnable.
> - **d.** The kernel saves A's kernel context and loads B's.
> - **e.** B returns from the trap into user code.
> - **f.** The kernel finds no input, marks A blocked, and puts it on a wait queue.
> - **g.** A timer interrupt arrives, and the kernel switches from B to A.
> - **h.** A finishes `read()` and returns from the trap.
>
> Then answer: how many context switches occur, and does the key press cause one directly?

> [!check]- Answer & Why  
> **Order:** b → f → d → e → a → c → g → h.
>
> There are **two** context switches: A to B at **d**, and B to A at **g**.
>
> The key press does not cause a switch here. It enters the kernel, wakes A, and returns to B. That is a change of privilege and back, with B remaining the current thread.
>
> When A is switched in at **g**, it resumes its unfinished `read()` on its own kernel stack. Only at **h** are A's user registers restored.

> [!question] Problem 3: The silent loop  
> A program runs a long arithmetic loop and reads the clock now and then. For two seconds, `strace` prints nothing, and `ps` samples show state `R`. A colleague concludes: "It never entered the kernel, so it held the CPU for the whole two seconds." Find the flaws.

> [!check]- Answer & Why
>
> - **`strace` silence covers only system calls.** Timer interrupts, device interrupts, and page faults can all enter the kernel without producing a line.
> - **`R` means running or runnable.** The thread may have spent part of the time on the run queue.
> - **It can be preempted without asking.** A timer interrupt lets the kernel take the core back and switch to another thread.
> - **The clock reads may also be silent.** They can be served by the vDSO without entering the kernel.
>
> To find out whether it kept the CPU, inspect `sched_switch` records or its involuntary switch count, without `strace` attached.

> [!question] Problem 4: The deaf core  
> On a one-CPU machine, a kernel path disables interrupts for 10 ms. The timer ticks every 4 ms. Just after interrupts are disabled, a device signals the event that thread B is blocked on. Only that device's interrupt handler wakes B.
>
> 1. Is B runnable during the 10 ms?
> 2. Would a 1 ms timer period get B running sooner?
> 3. When would the `sched_wakeup` record appear?

> [!check]- Answer & Why
>
> 1. No. The event has happened in the hardware, but the handler that marks B runnable has not run. B is still blocked.
> 2. No. Timer interrupts are also held back while interrupts are disabled. More frequent ticks would stay pending or merge.
> 3. After interrupts are enabled and the device handler runs. B still has to wait to be picked before it is running.

### Novel Transfer Challenge

> [!question] The stuttering announcement system  
> A one-CPU museum kiosk has an `audio` thread that plays announcements and a `compress` thread that archives camera footage. Visitors hear two separate stutters. Times are in milliseconds.
>
> 
>
```text
Stutter 1
100.0  sched_wakeup  comm=audio
112.0  sched_switch  prev=compress  prev_state=R ==> next=audio

Stutter 2
200.0  sched_switch  prev=audio     prev_state=D ==> next=compress
230.0  sched_wakeup  comm=audio
230.1  sched_switch  prev=compress  prev_state=R ==> next=audio
```
>
> At 200.0, `audio` was only reading entries from a large table in its own memory. It was not making a system call.
>
> 1. Where did the time go in each stutter?
> 2. A teammate proposes a faster timer to fix both. Evaluate this.
> 3. How could `audio` block without making a system call?

> [!check]- Answer & Why  
> **1. Two different kinds of delay**
>
> - Stutter 1: `audio` was **runnable** for 12.0 ms before getting the CPU. This is time on the run queue, while `compress` held the core.
> - Stutter 2: `audio` was **blocked** for 30.0 ms, then runnable for only 0.1 ms. Nearly all the delay was waiting for an event.
>
> **2. The faster timer**
>
> - Stutter 1: it gives the kernel more chances to preempt `compress`, so it might help. It does not guarantee that `audio` is picked, and the trace alone does not show why the kernel waited.
> - Stutter 2: it will not shorten the 30 ms wait. A blocked thread cannot be picked, however often the kernel makes a choice.
>
> **3. Blocking without a system call**  
> [Inference] A page fault is the likely cause. The memory read raised an exception, the kernel had to fetch the data from storage, and `audio` blocked in `D` until it arrived. The trace shows the state but not the awaited event, so confirming this needs page-fault evidence.
>
> **Lesson:** first decide whether a slow thread was waiting for a **CPU** or for an **event**. The two need different fixes.
