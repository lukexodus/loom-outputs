## First Kernel Traces

### Advance Organizer

**Where you are.** This unit closes Chapter 1. You know *how* the kernel switches between threads. Now you will *see* it happen in recorded evidence, which every later diagnosis in this course builds on.

**Three refreshers:**

- **Reading a timeline (ch00.it10):** each log line marks one instant, and a duration is the difference between two timestamps.
- **The context switch (ch01.it04):** the kernel saves one thread's kernel registers, switches to another thread's kernel stack, and restores that thread's registers.
- **Task states (ch01.it03):** a thread is *running* (on a CPU), *runnable* (wants a CPU and waits on the run queue), or *blocked* (waits for an event on a wait queue).

**The problem solved here.** A program seems to pause. Was it computing, sleeping, or waiting for a CPU? The source code alone cannot tell you. Two kinds of record can help:

| Record | Question it answers |
| --- | --- |
| `strace` output | What did this program ask the kernel to do? |
| Kernel scheduling events | Which thread was on each CPU, and when did that change? |

---

> [!question] Entry Prediction  
> A program prints `start`, adds numbers for about four seconds, sleeps for half a second, then prints `done`. You record a list of every system call it makes.
>
> 1. Which pause shows up as a line in that list: the adding, the sleeping, or both?
> 2. Suppose the kernel takes this thread off a CPU five times in total. Must all five be preemptions?
>
> Write down your answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **Only the sleeping.** Sleeping requires a system call. Adding happens entirely in user mode, so there is no call to record.
> 2. **No.** When the thread sleeps, it blocks, and the kernel switches away because the thread cannot continue. That switch is not a preemption. So at most four of the five were preemptions, and possibly fewer.

---

### Concrete-to-Abstract Model

#### 1. The program's view: `strace` output

Here is the program from the prediction, saved as `tick.c`:

```c
#include <time.h>
#include <unistd.h>

int main(void) {
    struct timespec half = {0, 500000000};   /* 0 s + 500,000,000 ns */
    unsigned long sum = 0;
    write(1, "start\n", 6);
    for (unsigned long i = 0; i < 2000000000UL; i++) sum += i;
    nanosleep(&half, NULL);
    write(1, "done\n", 5);
    return (int)(sum & 1);
}
```

`strace` is a tool that runs a program and prints one line for each system call it makes.

```sh
gcc -Wall -Wextra -O0 tick.c -o tick
strace -tt -T -o tick.strace ./tick
```

`-tt` adds the clock time when each call starts. `-T` adds, in `< >`, the seconds spent inside the call. `-o` writes the trace to a file. Here is the end of that file, with startup lines omitted. The numbers are illustrative, so yours will differ.

```text
14:02:10.000100 write(1, "start\n", 6) = 6 <0.000021>
14:02:14.200300 clock_nanosleep(CLOCK_REALTIME, 0, {tv_sec=0, tv_nsec=500000000}, NULL) = 0 <0.500089>
14:02:14.700500 write(1, "done\n", 5) = 5 <0.000018>
14:02:14.700700 exit_group(0) = ?
+++ exited with 0 +++
```

| Piece of line 1 | Meaning |
| --- | --- |
| `14:02:10.000100` | When the call began |
| `write` | Which system call |
| `(1, "start\n", 6)` | Its arguments |
| `= 6` | Its return value (6 bytes written) |
| `<0.000021>` | 21 µs from entering the call to returning |

You called `nanosleep`, but the trace says `clock_nanosleep`. The C library translated your request into that system call. `strace` reports what reached the kernel, not the function names in your source.

**Look at what is missing.** The first `write` ends at about `10.000121`, and the next call starts at `14.200300`. That is about 4.2 s with no lines at all. The loop ran there. The thread may also have been switched out many times, and `strace` would not show it.

`strace` also reports **signals**, which are short notices the kernel delivers to a process. Pressing Ctrl-C sends one, and it appears like this:

```text
--- SIGINT {si_signo=SIGINT, si_code=SI_KERNEL} ---
+++ killed by SIGINT +++
```

#### 2. The CPU's view: `sched_switch` and `sched_wakeup`

The kernel has fixed spots in its code, called **tracepoints**, that can write a record each time execution passes them. Two matter here:

- `sched_switch` records that a CPU is changing from one thread to another.
- `sched_wakeup` records that a blocked thread has been made runnable.

To record them on a Linux machine where you have administrator (`sudo`) rights, use the kernel's built-in tracing directory:

```sh
sudo sh -c 'cd /sys/kernel/tracing &&
  echo 1 > events/sched/sched_switch/enable &&
  echo 1 > events/sched/sched_wakeup/enable &&
  echo > trace && echo 1 > tracing_on'
./tick
sudo sh -c 'cd /sys/kernel/tracing && echo 0 > tracing_on &&
  cat trace > /tmp/sched.txt &&
  echo 0 > events/sched/sched_switch/enable &&
  echo 0 > events/sched/sched_wakeup/enable &&
  echo 1 > tracing_on'
grep tick /tmp/sched.txt
```

Some containers and virtual environments do not allow this. You can complete the unit from the excerpts below.

The excerpts in this unit drop a few columns and fields that you do not need yet. Other tracing tools may lay out the same information differently.

```text
tick-2301  [000] 5012.000000: sched_switch: prev_comm=tick prev_pid=2301 prev_state=S ==> next_comm=editor next_pid=1800
```

| Piece | Meaning |
| --- | --- |
| `tick-2301` | Thread on the CPU when the record was written |
| `[000]` | CPU number |
| `5012.000000` | Time in seconds, from the kernel's own clock |
| `prev_comm`, `prev_pid` | Name and ID of the thread **leaving** |
| `prev_state` | State of the leaving thread |
| `next_comm`, `next_pid` | Name and ID of the thread **arriving** |

In these records, the `pid` number identifies one thread.

A wakeup line reads differently:

```text
editor-1800  [000] 5012.500000: sched_wakeup: comm=tick pid=2301 target_cpu=000
```

Here `comm` and `pid` name the thread **being woken**, and `target_cpu` is the CPU chosen for it. The left column, `editor-1800`, is only whoever was on the CPU that issued the wakeup. That thread may have caused it, or an interrupt may simply have arrived while it was running.

When a CPU has nothing runnable, it runs a placeholder called the **idle task**, shown as `swapper/0` (on CPU 0) with PID 0, or `<idle>-0` in the left column.

#### 3. Why did it leave? Voluntary and involuntary switches

`prev_state` is your main clue:

| `prev_state` | The leaving thread | Goes to | Kind of switch |
| --- | --- | --- | --- |
| `R` or `R+` | could still run | runnable | **involuntary** |
| `S` | is in interruptible sleep | blocked | **voluntary** |
| `D` | is in uninterruptible sleep | blocked | **voluntary** |

- **Voluntary:** the thread left because it blocked. It could not continue until something happened.
- **Involuntary:** the thread left while it still wanted the CPU. In the usual case, the kernel preempted it.

The `+` in `R+` marks one particular preemption path inside the kernel. A preempted thread can also appear as plain `R`, so do not require the `+`.

You will see other letters in real traces. For example, `I` marks an idle kernel helper thread going to sleep, and `Z` marks a thread that has exited.

Linux also counts both kinds for each thread. You can read the counts without administrator rights:

```sh
/usr/bin/time -v ./tick          # prints both totals after the program ends
grep ctxt /proc/<pid>/status     # for a program that is still running
```

`/proc` is a directory where the kernel presents live information as readable files. In it, the involuntary count is named `nonvoluntary_ctxt_switches`.

#### 4. The structure

```mermaid
stateDiagram-v2
    Running --> Runnable : sched_switch out with R (involuntary)
    Running --> Blocked : sched_switch out with S or D (voluntary)
    Blocked --> Runnable : sched_wakeup
    Runnable --> Running : sched_switch names it as next
```

Notice that no arrow goes from Blocked straight to Running. A wakeup only makes a thread runnable. A separate switch puts it on a CPU.

**The chain invariant.** Each CPU runs exactly one thread at a time, counting the idle task. So in a complete trace of **one CPU**, the `next_pid` of one switch equals the `prev_pid` of the following switch. If the chain breaks, you have mixed two CPUs or lines are missing.

**Procedure for a timeline:**

1. Separate the lines by CPU number.
2. Each `sched_switch` ends one segment and starts the next.
3. Subtract neighboring switch times to get each segment's length.
4. Label each departure using `prev_state`.
5. Add wakeups as marks. They do not cut a segment.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example

Three programs share CPU 0:

- `hasher` only does arithmetic.
- `sensor` sleeps on a timer, then writes a reading into a **pipe** (a kernel buffer that carries bytes from a writer to a reader).
- `logger` reads from that pipe.

```text
L1 logger-410 [000] 100.000000: sched_switch: prev_comm=logger prev_pid=410 prev_state=S ==> next_comm=hasher next_pid=420
L2 hasher-420 [000] 100.003000: sched_wakeup: comm=sensor pid=430 target_cpu=000
L3 hasher-420 [000] 100.003010: sched_switch: prev_comm=hasher prev_pid=420 prev_state=R ==> next_comm=sensor next_pid=430
L4 sensor-430 [000] 100.003050: sched_wakeup: comm=logger pid=410 target_cpu=000
L5 sensor-430 [000] 100.003080: sched_switch: prev_comm=sensor prev_pid=430 prev_state=S ==> next_comm=logger next_pid=410
L6 logger-410 [000] 100.003120: sched_switch: prev_comm=logger prev_pid=410 prev_state=S ==> next_comm=hasher next_pid=420
```

**Step 1: check the CPU and the chain.** Every line is `[000]`. The switches link up: L1 brings in 420 and L3 removes 420, L3 brings in 430 and L5 removes 430, L5 brings in 410 and L6 removes 410. No switch is missing.

**Step 2: cut the segments at switch lines only** (L1, L3, L5, L6).

**Step 3: subtract.** For the first segment, $100.003010 - 100.000000 = 0.003010$ s, which is 3010 µs.

| From → to (µs after L1) | On CPU 0 | Length | Why it left |
| --- | --- | --- | --- |
| before → 0 | `logger` | unknown | `S`: voluntary |
| 0 → 3010 | `hasher` | 3010 µs | `R`: involuntary |
| 3010 → 3080 | `sensor` | 70 µs | `S`: voluntary |
| 3080 → 3120 | `logger` | 40 µs | `S`: voluntary |
| 3120 → after | `hasher` | unknown | not shown |

```text
CPU 0:  logger | hasher ................ | sensor | logger | hasher ...
               0                         3010     3080     3120   (µs, not to scale)
```

The first and last segments are open-ended. The excerpt does not show where they start or stop, so do not invent lengths.

**Step 4: explain the causes, keeping facts apart from guesses.**

- **L2 and L3:** a timer interrupt ended `sensor`'s sleep while `hasher` was running. `hasher` did not wake it. The interrupt just landed on top of `hasher`.
- **L3:** the trace *shows* that `hasher` left while runnable. [Inference] The kernel preempted it in favor of the newly woken `sensor`, since the wakeup came 10 µs earlier. The line itself states no reason.
- **L4 and L5:** `sensor` writes to the pipe, which wakes `logger`. Then `sensor` goes back to sleep.
- **L6:** `logger` has consumed the data and reads again. The pipe is empty, so it blocks.

**Result:** of four switches, only one was involuntary.

#### Faded example

The first segment is done for you. Complete the rest.

```text
L1 backup-610 [001] 200.000000: sched_switch: prev_comm=backup prev_pid=610 prev_state=D ==> next_comm=render next_pid=620
L2 render-620 [001] 200.004000: sched_wakeup: comm=backup pid=610 target_cpu=001
L3 render-620 [001] 200.004015: sched_switch: prev_comm=render prev_pid=620 prev_state=R ==> next_comm=backup next_pid=610
L4 backup-610 [001] 200.004215: sched_switch: prev_comm=backup prev_pid=610 prev_state=D ==> next_comm=render next_pid=620
L5 render-620 [001] 200.006215: sched_switch: prev_comm=render prev_pid=620 prev_state=S ==> next_comm=swapper/1 next_pid=0
```

> [!question] Complete the timeline
>
| From → to (µs after L1) | On CPU 1 | Length | Why it left |
| --- | --- | --- | --- |
| 0 → 4015 | `render` | 4015 µs | `R`: involuntary |
| ? | ? | ? | ? |
| ? | ? | ? | ? |
| 6215 → after | ? | unknown | not shown |
>
> Then answer: how long was `backup` runnable before it ran, after the wakeup on L2?

> [!check]- Answer & Why
>
| From → to (µs after L1) | On CPU 1 | Length | Why it left |
| --- | --- | --- | --- |
| 0 → 4015 | `render` | 4015 µs | `R`: involuntary |
| 4015 → 4215 | `backup` | 200 µs | `D`: voluntary |
| 4215 → 6215 | `render` | 2000 µs | `S`: voluntary |
| 6215 → after | idle task | unknown | not shown |
>
> - `backup` was runnable for $4015 - 4000 = 15$ µs. The wakeup made it runnable, and L3 made it running.
> - The same thread, `render`, left once involuntarily and once voluntarily. The kind belongs to each **switch**, not to the program.
> - `D` shows that `backup` blocked uninterruptibly. Disk waits often look like this, but the line does not say what it waited for.

#### Misconception repair

**"Every context switch means the thread was preempted."** This is false. In the worked example, three of the four switches happened because the leaving thread blocked. The kernel carried out each switch, but the existence of a switch tells you nothing about its reason. Read `prev_state`.

A related trap: a timer interrupt is not automatically a switch. If nothing else is waiting for that CPU, the kernel can simply return to the same thread.

**"`sched_wakeup` means the thread is now running."** Look at L4 and L5 of the worked example. `logger` was woken at 3050 µs, but `sensor` kept the CPU until 3080 µs. For those 30 µs, `logger` was runnable and not running.

**Where the "voluntary" label stops matching everyday English.** The `sched_yield()` system call asks to give up the CPU while remaining runnable. The program requested it, yet Linux counts the switch as involuntary because the thread left in a runnable state.

---

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Causal explanation  
> A classmate says: "Kernel code performs every switch, so no switch is voluntary. And if I want to know how often my program was preempted, I'll count the gaps in its `strace` output." Explain what is wrong with each claim.

> [!check]- Answer & Why
>
> - **First claim:** "voluntary" does not describe whose code performs the switch. It describes why the thread could not stay: it blocked (`S` or `D`). The kernel does the switching in both kinds.
> - **Second claim:** `strace` records system calls and signals, not CPU changes. A gap may be pure computation with no switch, or computation interrupted by many switches. A long call may include blocked time, runnable waiting, and running. Use `sched_switch` records or the per-thread counters.

> [!question] 2. New trace, two CPUs  
> `client` sends requests to `server` through one pipe and receives replies through another. `miner` only computes.
>
> 
>
```text
L1 server-710 [000] 300.000000: sched_switch: prev_comm=server prev_pid=710 prev_state=S ==> next_comm=swapper/0 next_pid=0
L2 miner-730  [001] 300.001000: sched_switch: prev_comm=miner prev_pid=730 prev_state=R ==> next_comm=client next_pid=720
L3 client-720 [001] 300.001050: sched_wakeup: comm=server pid=710 target_cpu=000
L4 <idle>-0   [000] 300.001070: sched_switch: prev_comm=swapper/0 prev_pid=0 prev_state=R ==> next_comm=server next_pid=710
L5 client-720 [001] 300.001090: sched_switch: prev_comm=client prev_pid=720 prev_state=S ==> next_comm=miner next_pid=730
L6 server-710 [000] 300.001300: sched_wakeup: comm=client pid=720 target_cpu=001
L7 miner-730  [001] 300.001320: sched_switch: prev_comm=miner prev_pid=730 prev_state=R ==> next_comm=client next_pid=720
L8 server-710 [000] 300.001350: sched_switch: prev_comm=server prev_pid=710 prev_state=S ==> next_comm=swapper/0 next_pid=0
```
>
> a. Draw one timeline for each CPU, with segment lengths.  
> b. How many switches preempted a real (non-idle) thread?  
> c. Between L5 and L7, how long was `client` blocked, and how long runnable?  
> d. For this exchange, suppose `strace` reports `read(5, "OK\n", 64) = 3 <0.000260>` for `client`. Was `client` on a CPU for those 260 µs? Ignore any timing changes caused by tracing.

> [!check]- Answer & Why  
> **a.** Times are in µs after L1.
>
> 
>
```text
CPU 0: server | idle (1070)        | server (280)   | idle ...
              0                    1070             1350

CPU 1: miner  | client (90) | miner (230) | client ...
              1000          1090          1320
```
>
> Split by CPU first. Reading L1 to L8 as one stream would break the chain invariant.
>
> **b. Two:** L2 and L7, both removing `miner`. L4 also shows `R`, but it removes the idle task, which was only filling an empty CPU. L1, L5, and L8 are voluntary.
>
> **c.** Blocked from 1090 to 1300, which is **210 µs**. Runnable from 1300 to 1320, which is **20 µs**. L6, recorded on CPU 0, wakes a thread that then runs on CPU 1.
>
> **d. No.** It was off the CPU for $210 + 20 = 230$ µs of that time, leaving about 30 µs on a CPU. The `<...>` value is elapsed time inside the call, not computing time.

> [!question] 3. Transfer to counters  
> Two programs each ran for one minute:
>
| Program | Voluntary | Involuntary |
| --- | --- | --- |
| A | 6 | 4,180 |
| B | 92,000 | 11 |
>
> What does each pattern suggest? Name one thing these numbers cannot tell you.

> [!check]- Answer & Why
>
> - **A** almost always left while still wanting the CPU. [Inference] It is mostly computing on a machine where other threads also want that CPU.
> - **B** almost always left because it blocked. [Inference] It repeatedly does a little work and then waits, for input or a timer, for example.
> - **They cannot tell you durations:** how long each program ran, stayed blocked, or waited while runnable. They also do not say what B waited for. Counts tell you how often, while timestamps tell you how long.

---

### Retention Anchors

**Core primitives**

- An `strace` line is a system call, its arguments, and its result.
- `sched_switch` means one CPU changed from `prev` to `next`.
- `sched_wakeup` means a blocked thread became runnable.
- Voluntary means the thread left because it blocked. Involuntary means it left while still runnable.

**Causal edges**

- Thread cannot continue → blocks → leaves with `S` or `D` → needs a wakeup before it can run again.
- Thread is taken off while able to continue → leaves with `R` → waits on the run queue, with no wakeup needed.
- Wakeup → runnable → a later switch → running.

**Boundary conditions**

- `strace` does not show ordinary work in user space. It also does not show **page faults**, which are exceptions raised when a memory access needs the kernel's help (a later chapter). A thread can block during one with no `strace` line.
- Some library functions, such as common clock reads, can finish without entering the kernel, so they produce no line.
- `strace` slows the program and adds switches of its own. Do not count switches while it is attached.
- The chain invariant needs one CPU and no lost records.
- `prev_state` tells you the **kind** of departure. It does not, by itself, tell you what event the thread awaits or why the kernel preempted it.
