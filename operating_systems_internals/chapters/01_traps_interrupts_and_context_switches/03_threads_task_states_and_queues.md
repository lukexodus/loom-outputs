## Threads, Task States, and Queues

### Advance Organizer

You already know that a **process** is a running program with a PID, and that a **timer interrupt** lets the kernel take the CPU back from it. This unit answers the next question: **at any instant, which work is using the CPU, which is waiting for its turn, and which is waiting for something else?**

Three refreshers:

- **FIFO queue (ch00.it06):** a linked list where items join at the back and leave from the front.
- **Timeline (ch00.it10):** timestamped events, read in order, let you reconstruct what was true between them.
- **Interrupt (ch01.it02):** a device or timer forces the CPU into kernel code, which can then change its records.

Later chapters on unfair scheduling and deadlocks depend on tracking these states correctly.

> [!question] Entry Prediction  
> A computer has **one CPU core**. A program has three parts that each make their own progress: one does arithmetic, one waits for a key press, and one has asked for data from the disk, which has not arrived.
>
> While the disk is working, what is the CPU doing?  
> (a) Checking the disk over and over for the waiting part  
> (b) Doing the arithmetic  
> (c) Giving a third of its effort to each part

> [!check]- Answer & Why  
> **(b).** The two waiting parts have nothing to compute until something happens outside the CPU. The kernel sets them aside and gives the core to the part that can use it. The disk hardware does its work on its own and raises an interrupt when it finishes.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete program

Picture a photo viewer, running as one process with PID 300. It has three **threads**. A thread is one independent path of execution through a program.

| Name | Job | Thread ID |
| --- | --- | --- |
| **U** (user input) | Waits for key presses | 300 |
| **L** (loader) | Reads photos from disk | 301 |
| **R** (resizer) | Shrinks images, pure arithmetic | 302 |

What each thread owns, and what they share:

| Private to each thread | Shared by all threads in the process |
| --- | --- |
| Program counter, stack pointer, other registers | Memory (globals and `malloc` data) |
| Its own stack of function frames | Open file descriptors |
| Its own **state** (running, waiting, and so on) | The PID |

**The thread is what the kernel schedules.** Scheduling means choosing what runs next on a CPU. Linux calls each thread a **task** and keeps one `struct` for it, holding its state. Each task has a thread ID (TID). The first thread's TID equals the PID.

A process with one thread is therefore one task. Our photo viewer is three tasks, and one can wait for the disk while another computes.

#### Step 2: Three states and two kinds of queue

| State | Plain meaning | Where the task is listed |
| --- | --- | --- |
| **Running** | Its instructions are executing on a core now | On the CPU |
| **Runnable** | It could execute now, but is waiting for a core | **Run queue** |
| **Blocked** (sleeping) | It cannot continue until some event happens | **Wait queue** for that event |

A **run queue** is the list of tasks waiting for a CPU. A **wait queue** is the list of tasks waiting for one particular thing, such as a key press or a disk request.

#### Step 3: Two kinds of sleep

First, one new term. A **signal** is a small notice the kernel delivers to a process. Pressing Ctrl+C sends one (`SIGINT`), and `kill -9` sends one that ends the process (`SIGKILL`).

| Kind of sleep | What can wake it | Typical wait | Linux letter |
| --- | --- | --- | --- |
| **Interruptible** | The awaited event, **or** a signal | Keyboard, network, `sleep` | `S` |
| **Uninterruptible** | The awaited event only; signals are held until later | Disk input/output | `D` |

The letters are what the `ps` command (which lists processes) displays. `ps` shows `R` for **both** running and runnable.

#### Step 4: The state machine

```mermaid
stateDiagram-v2
    direction LR
    state "Runnable (on run queue)" as Ready
    state "Running (on a core)" as Run
    state "Blocked, interruptible S" as SI
    state "Blocked, uninterruptible D" as SU
    Ready --> Run : kernel picks it
    Run --> Ready : timer interrupt, another task waiting
    Run --> SI : must wait, signals may wake it
    Run --> SU : must wait, signals are held
    SI --> Ready : event or signal
    SU --> Ready : event
```

#### Step 5: Worked example

**Rules for this unit's simplified machine** (one core):

1. A free core takes the task at the **front** of the run queue.
2. A running task keeps the core until it blocks, or until a listed timer interrupt finds another task waiting.
3. On such a timer interrupt, the running task joins the **back** of the run queue.
4. A woken task joins the **back** of the run queue. It does not take a busy core.

Real Linux chooses the next task in a more elaborate way, covered later. The states and legal moves are what matter here.

**Start:** U is running. The run queue is [L, R], front first.

| Time | Event | Running | Run queue | Sleeping |
| --- | --- | --- | --- | --- |
| 0 ms | Start | U | [L, R] | none |
| 1 ms | U reads the keyboard; no key yet | L | [R] | U (S, keyboard) |
| 2 ms | L reads a photo from disk | R | [ ] | U (S), L (D, disk) |
| 5 ms | Timer interrupt | R | [ ] | U (S), L (D) |
| 7 ms | Key pressed | R | [U] | L (D) |
| 9 ms | Timer interrupt | U | [R] | L (D) |
| 10 ms | Disk finishes | U | [R, L] | none |
| 12 ms | U reads the keyboard; no key yet | R | [L] | U (S, keyboard) |

**Why each move happens:**

- **1 ms:** U's system call cannot finish without a key. The kernel puts U on the keyboard's wait queue and takes L from the front of the run queue.
- **2 ms:** L's data is not in memory, so L must wait for the disk. R gets the core.
- **5 ms:** No other task is runnable, so R simply continues. A timer interrupt does not always change who runs.
- **7 ms:** The keyboard interrupt handler moves U from blocked to **runnable**. R still holds the core.
- **9 ms:** Now someone is waiting, so R goes to the back and U runs.
- **10 ms:** The disk interrupt arrives while U is running. L becomes runnable and queues behind R.
- **12 ms:** U blocks again. R is at the front, so R runs.

L was blocked from 2 ms to 10 ms and used **no CPU time** during that wait.

#### Step 6: Your turn (faded example)

Same rules. **Start:** A is running, the run queue is [B], and C is in interruptible sleep waiting for network data. The first row is done for you.

> [!question] Complete rows 3, 4, 6, 8 and 11 ms
>
| Time | Event | Running | Run queue | Sleeping |
| --- | --- | --- | --- | --- |
| 1 ms | A reads from disk | B | [ ] | C (S, network), A (D, disk) |
| 3 ms | Network data arrives | ? | ? | ? |
| 4 ms | Timer interrupt | ? | ? | ? |
| 6 ms | C reads the network; nothing there | ? | ? | ? |
| 8 ms | B reads the keyboard; no key | ? | ? | ? |
| 11 ms | Disk finishes | ? | ? | ? |

> [!check]- Answer & Why
>
| Time | Running | Run queue | Sleeping | Why |
| --- | --- | --- | --- | --- |
| 3 ms | B | [C] | A (D) | Waking makes C runnable, not running |
| 4 ms | C | [B] | A (D) | B goes to the back; C is at the front |
| 6 ms | B | [ ] | C (S), A (D) | C blocks, so B gets the core |
| 8 ms | **idle** | [ ] | C (S), B (S), A (D) | Nothing is runnable |
| 11 ms | A | [ ] | C (S), B (S) | A becomes runnable and the free core takes it at once |
>
> At 11 ms, A still passes through runnable. It just spends almost no time there.

---

### First-Principles Mechanism & Misconceptions

**Why have separate queues?** When the kernel needs a task to run, it looks only at tasks that can actually run. When an event happens, it looks only at the tasks waiting for that event. A sleeping task costs memory for its records, but it does not compete for the CPU.

**The invariants (rules that stay true in this model):**

- Each task is in exactly one state.
- One core runs at most one task at a time, and one task runs on at most one core at a time.
- A task must be **running** to ask for something, so it blocks from running.
- A blocked task returns through **runnable**, never straight to running.

#### Misconception 1: "Runnable means running"

> [!question] Predict  
> One core. Fifty threads all do endless arithmetic. How many show `R` in `ps`, and how many are executing at one instant?

> [!check]- Answer & Why  
> **Refute:** About 50 show `R`, but only **one** is executing (at the moment `ps` looks, `ps` itself needs the core, so your threads are all waiting their turn). One core follows one instruction stream at a time.
>
> **Repair:** Read `R` as "running **or** ready to run". The number truly running can never exceed the number of cores. Linux itself records both with a single state value, `TASK_RUNNING`.

#### Misconception 2: "A task waiting for the disk is using the CPU"

> [!question] Predict  
> A thread waits 8 ms for a disk read. How much of that wait is spent executing its instructions?

> [!check]- Answer & Why  
> **Refute:** None. In the worked example, R and U had the core during L's wait.
>
> **Repair:** The thread uses a little CPU to *make the request* and more to *use the result*. In between it is blocked. The disk hardware does the transfer and announces completion with an interrupt.

#### The same signal, two sleepers

Processes X and Y each have one thread. Both receive `SIGKILL` at 3 ms.

| Time | X: interruptible (keyboard) | Y: uninterruptible (disk) |
| --- | --- | --- |
| 3 ms | Signal wakes X, so it is runnable | Signal is noted; Y stays blocked |
| When X next runs | X is terminated | Y is still waiting |
| Disk finishes |  | Y is runnable |
| When Y next runs |  | Y is terminated |

The reason for `D`: some kernel operations are written to assume they will not be abandoned halfway through.

#### Boundary conditions: where this model stops

- **More states exist.** A *stopped* task is paused (for example by Ctrl+Z). A *zombie* has exited but its parent has not yet collected it with `wait`.
- **Not every `D` ignores `kill -9`.** Linux has a *killable* variant that also shows `D` but lets a fatal signal wake it.
- **A signal does not always end a program.** For an interrupted system call, the call may return early with an error (`EINTR`) or be restarted.
- **Multiple cores** mean several tasks can be running at once. Linux keeps a run queue per core.
- **Real Linux** does not pick in plain FIFO order, and a woken task may get the core very soon.

---

### Contrasting Cases

| Situation | State | Reason |
| --- | --- | --- |
| Loop adding numbers, on a core | Running | Executing now |
| Same loop, after a timer interrupt gave the core away | Runnable | Needs only a core |
| Waiting for you to type | Blocked, `S` | Needs a key; a signal may wake it |
| Waiting for a disk block | Blocked, `D` (typical) | Needs the device to finish |
| **Non-example:** `while (!data_ready()) { }` | Running or runnable | It *looks* like waiting, but it keeps executing the check |

The last row is called **busy-waiting**. The programmer intends to wait, but the kernel sees a task with instructions to execute. State depends on what the task has asked the kernel to do, not on the programmer's intention.

#### Try it on a Linux machine

The `&` runs a command in the background, `$!` is its PID, and `yes > /dev/null` prints endlessly into a discard file.

```bash
sleep 100 &
ps -o pid,stat,comm -p $!
kill $!

yes > /dev/null &
ps -o pid,stat,comm -p $!
kill $!
```

> [!question] Predict the first letter under `STAT` for each

> [!check]- Answer & Why  
> `sleep` shows **`S`**: it is waiting for time to pass and a signal can wake it. `yes` normally shows **`R`**: it always has more to do. Extra characters after the first letter carry other details. `yes` can occasionally show a sleep state if caught during a wait.

---

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> A blocked task's event arrives. Name the state it enters, the queue it joins, and why it does not necessarily run immediately.

> [!check]- Answer & Why  
> It becomes **runnable** and joins a **run queue**. The event removes the reason for waiting but does not create a free core. Another task may be running.

> [!question] 2. Discrimination  
> A machine has two cores. P, Q and T are doing arithmetic. V is waiting for a key. W is waiting for a disk read. How many tasks show `R`, `S` and `D`? How many of the `R` tasks can be executing at once?

> [!check]- Answer & Why  
> **Three `R`** (P, Q, T), **one `S`** (V), **one `D`** (W). At most **two** execute at once, one per core, so at least one is runnable and waiting. V and W need no core.

> [!question] 3. Novel transfer  
> A backup program shows `D` for 40 seconds. `kill -9` has no visible effect. A colleague says, "It is stuck in a loop and hogging the CPU." Correct them.

> [!check]- Answer & Why  
> `D` means **blocked**, so it is not executing and not looping on a core. It is waiting for some event, probably input/output that is slow or not completing. The signal is held because this sleep is uninterruptible (and evidently not the killable variant). Investigate the disk or storage it depends on. Once the wait ends, the signal takes effect.

> [!question] 4. Spiral link: queue and timeline  
> One core, unit rules. Find how long A spends **running**, **blocked** and **runnable** between 0 and 12 ms. At which moments is A enqueued or dequeued from the run queue?
>
> 
>
```text
0 ms   A is running; run queue [B]
4 ms   A reads from disk (data not in memory)
9 ms   disk interrupt
12 ms  timer interrupt
```

> [!check]- Answer & Why
>
> - **Running:** 0 to 4 ms, so **4 ms**.
> - **Blocked:** 4 to 9 ms, so **5 ms**. A is on the disk's wait queue.
> - **Runnable:** 9 to 12 ms, so **3 ms**. B holds the core.
>
> A is **enqueued** (back of the run queue) at 9 ms and **dequeued** (from the front) at 12 ms, when B goes to the back. The check: 4 + 5 + 3 = 12 ms.

---

### Retention Anchors

**Primitives**

- **Thread (task):** the thing the kernel schedules.
- **Running:** on a core. **Runnable:** wants a core. **Blocked:** wants an event.
- **Run queue:** waiting for a CPU. **Wait queue:** waiting for an event.
- **`S`:** event or signal wakes it. **`D`:** the event wakes it (killable variant excepted).

**Causal edges**

- Needs something unavailable → running becomes blocked.
- Event arrives → blocked becomes runnable.
- Core picks it → runnable becomes running.
- Timer interrupt with others waiting → running becomes runnable.

**Refuted**

- ~~Runnable means running.~~ Runnable tasks are waiting for a core.
- ~~Disk waiting uses the CPU.~~ A blocked task executes nothing.

**Next Steps:** ch01.it04 looks inside the moment when a core moves from one task to another, register by register.
