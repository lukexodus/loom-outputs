## Processes, Signals, and Exit Status

### Advance Organizer

**Where you are.** This is unit 3 of the pre-training floor. From ch00.it01 you have a disposable Linux lab VM and a shell that takes a command, finds the program and runs it.

**Problem this solves.** Operating a service means starting it, stopping it safely and finding out why it died. All three depend on knowing which running thing you are talking to, what you can tell it, and what it reports when it ends. Containers and Kubernetes, later in the course, rely on these same rules.

**You will be able to:**

- Draw which running program started which.
- Predict what a stop request will do.
- Read the number a finished program leaves behind.

> [!question] Entry Prediction  
> Program P started program C, and both are running. You use the `kill` command on P with no extra options. P has no special instructions for that.
>
> 1. Is C still running afterwards?
> 2. Is plain `kill` guaranteed to end whatever you aim it at?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **Yes, C keeps running.** `kill` delivers a message to the one process you name. Ending P does not by itself send anything to C.
> 2. **No.** Plain `kill` sends a polite request called SIGTERM. A program may act on it in its own way, or ignore it.
>
> If you predicted otherwise, that is useful. These are the two beliefs this unit repairs.

---

### Concrete-to-Abstract Model

#### 1. One program, two processes

`sleep 300` is a program that does nothing for 300 seconds and then ends. That makes it a safe practice target. Adding `&` runs it **in the background**, meaning the shell gives you the prompt back immediately instead of waiting.

Run it twice, then list what is running (your numbers will differ):

```text
$ sleep 300 &
[1] 2001
$ sleep 300 &
[2] 2002
$ ps -o pid,ppid,cmd --forest
    PID    PPID CMD
   1500    1490 bash
   2001    1500  \_ sleep 300
   2002    1500  \_ sleep 300
   2003    1500  \_ ps -o pid,ppid,cmd --forest
```

`ps` lists running things started from your terminal. `-o pid,ppid,cmd` chooses the columns, and `--forest` draws who started whom. In `[1] 2001`, the `[1]` is the shell's own job counter and `2001` is the number that matters here.

There is one `sleep` program file on disk, but two separate running copies.

| Term | Meaning | In the output above |
| --- | --- | --- |
| **Program** | A file of instructions, sitting at a path | the `sleep` file |
| **Process** | One running instance of a program, managed by the kernel | each `sleep 300` line |
| **PID** | Process ID: the number naming one process | 2001, 2002 |
| **PPID** | Parent's PID: the process that created this one | 1500 (your shell) |

#### 2. How the tree is built: fork, then exec

A process creates another by asking the kernel for two things:

- **fork**: "Make a near-copy of me, as a new process with a new PID." The original is the **parent** and the copy is the **child**.
- **exec**: "Replace the program I am running with this other one." The PID **stays the same**.

When you type `sleep 300` (without `&`), this happens:

```mermaid
sequenceDiagram
    participant S as Shell bash, PID 1500
    participant C as Child, PID 2001
    S->>C: fork creates a copy of the shell
    C->>C: exec replaces bash with sleep, PID stays 2001
    Note over S: Parent waits
    C-->>S: child ends and leaves an exit status
    Note over S: Prompt returns
```

A few commands, such as `cd`, are **built into** the shell. The shell performs them itself, so no new process appears.

Every process is created by another, except the very first one, **PID 1**, which the kernel starts at boot. So all processes form one tree. In this unit, draw it like this:

```text
bash (1500)
├── sleep 300 (2001)
└── sleep 300 (2002)
```

#### 3. Signals: short messages to a process

A **signal** is a small numbered message that the kernel delivers to a process. The `kill` command sends one. Its name is misleading, because it means "send a signal".

| Signal | Number | Usual way to send it | Meaning | Can the program catch or ignore it? |
| --- | --- | --- | --- | --- |
| **SIGTERM** | 15 | `kill PID` | "Please shut down" | Yes |
| **SIGKILL** | 9 | `kill -KILL PID` or `kill -9 PID` | "End now" | **No** |
| SIGINT | 2 | Ctrl+C on the foreground program | "Interrupt" | Yes |

For each signal that can be caught, a program is in one of three states:

- **Default:** it has made no choice, so the standard action applies. For SIGTERM and SIGINT that action is to terminate.
- **Ignore:** the signal is thrown away.
- **Catch:** the program has registered a **handler**, a piece of its own code that runs when the signal arrives. A server might finish the job in hand, save its data and then exit.

```mermaid
flowchart TD
    A["Signal sent to a process"] --> B{"Is it SIGKILL?"}
    B -- "yes" --> C["Kernel ends the process. The program gets no say"]
    B -- "no: SIGTERM or SIGINT" --> D{"What did the program choose?"}
    D -- "default" --> E["Process is terminated"]
    D -- "ignore" --> F["Nothing happens"]
    D -- "catch" --> G["Its handler runs and decides what happens next"]
```

A real example of ignoring: the interactive `bash` you type into ignores SIGTERM.

You may signal only processes running under your own UID. Root (UID 0) may signal other users' processes.

#### 4. Exit status: what a process leaves behind

When a process ends, it leaves a number from 0 to 255 for its parent: the **exit status**. **0 means success** and anything else means some kind of failure.

To see it, type `echo $?` immediately afterwards. Treat that as one fixed phrase meaning "print the previous command's exit status".

```text
$ ls /nonexistent
ls: cannot access '/nonexistent': No such file or directory
$ echo $?
2
```

| Status shown by the shell | Usual meaning |
| --- | --- |
| 0 | Success |
| 1 to 125 | The program failed and chose this number itself |
| 126 | Found the file but could not run it (for example, no execute bit) |
| 127 | Command not found |
| $128 + N$ | Signal number $N$ ended it: **130** (SIGINT), **137** (SIGKILL), **143** (SIGTERM) |

For a background process, type `wait PID` first. It pauses until that child has ended and picks up its status. If the child is still running, the shell will sit there; Ctrl+C gets your prompt back.

#### The invariant

> A process is **created by fork**, can **change program by exec**, **ends** by exiting or by a signal, and **leaves a status for its parent**. A signal goes to the process you name, not automatically to its children.

---

### Worked -> Faded Practice + Misconception Repair

These experiments only touch `sleep` and shells you start yourself. The `env` option used below needs GNU coreutils 8.31 or newer, which Ubuntu 22.04 and 24.04 include.

#### Worked Example A: stopping a stubborn process

**Goal:** stop two processes, one of which ignores SIGTERM.

**Step 1. Start both.**

```text
$ sleep 300 &
[1] 2101
$ env --ignore-signal=TERM sleep 300 &
[2] 2102
```

*Why:* `env --ignore-signal=TERM` sets SIGTERM to "ignore" and then **execs** `sleep`. The ignore choice survives the exec, and so does PID 2102. `ps` will show it as plain `sleep 300`.

**Step 2. Ask both to stop.**

```text
$ kill 2101 2102; echo $?
0
```

*Why:* Start with SIGTERM so a program has the chance to clean up. The `;` simply runs one command and then the next. The `0` means **`kill` delivered the signals**. It says nothing about whether anything died.

**Step 3. Verify.** Press Enter once if no notice has appeared.

```text
[1]-  Terminated              sleep 300
$ ps -o pid,ppid,cmd --forest
    PID    PPID CMD
   1500    1490 bash
   2102    1500  \_ sleep 300
   2104    1500  \_ ps -o pid,ppid,cmd --forest
```

*Why:* 2101 had the default action, so it was terminated. 2102 ignored the signal and is still there.

**Step 4. Escalate.**

```text
$ kill -KILL 2102
```

*Why:* SIGKILL cannot be ignored. Use it only after SIGTERM has had a reasonable time to work.

**Step 5. Collect both statuses.**

```text
$ wait 2101
$ echo $?
143
$ wait 2102
$ echo $?
137
```

*Why:* $143 = 128 + 15$ (SIGTERM) and $137 = 128 + 9$ (SIGKILL). The shell may also print a "Killed" notice along the way.

> **Misconception repair: "SIGTERM forcibly destroys a process."**  
> Step 3 disproves it: 2102 received SIGTERM and carried on. SIGTERM is a request whose effect depends on the program's choice. SIGKILL is the forced one.

#### Worked Example B: the parent leaves first

**Step 1. Start a second shell inside the first, and give it a child.**

```text
$ bash
$ sleep 400 &
[1] 2201
$ ps -o pid,ppid,cmd --forest
    PID    PPID CMD
   1500    1490 bash
   2200    1500  \_ bash
   2201    2200      \_ sleep 400
   2202    2200      \_ ps -o pid,ppid,cmd --forest
```

*Why:* This builds three generations: shell A (1500), shell B (2200) and `sleep` (2201).

**Step 2. End the middle generation.**

```text
$ exit
$ ps -o pid,ppid,cmd --forest
    PID    PPID CMD
   1500    1490 bash
   2203    1500  \_ ps -o pid,ppid,cmd --forest
   2201       1 sleep 400
```

*Why:* B is gone, but nothing told `sleep` to stop. A process whose parent has ended is an **orphan**. The kernel gives it a new parent: PID 1, or a designated helper process higher in the tree. On a desktop Linux you may therefore see a number other than 1.

```mermaid
flowchart LR
    subgraph BEFORE["Before exit"]
        A1["bash A, 1500"] --> B1["bash B, 2200"] --> S1["sleep, 2201"]
    end
    subgraph AFTER["After exit"]
        P["PID 1 or helper"] --> S2["sleep, 2201"]
        A2["bash A, 1500"]
    end
    BEFORE --> AFTER
```

> **Misconception repair: "Children always die when their parent exits."**  
> Here the parent exited and the child kept running with the same PID and a new PPID. When children do die along with a parent, something **sent them a signal too**, or they ended for their own reasons.

#### Faded Example: your turn

> [!question] Fill the blanks before running anything
>
> 
>
```text
$ bash                                    # shell B, PID 2300
$ env --ignore-signal=TERM sleep 500 &    # PID 2301
$ sleep 600 &                             # PID 2302
```
>
> The starting tree is done for you:
>
> 
>
```text
bash A (1500)
└── bash B (2300)
    ├── sleep 500 (2301)
    └── sleep 600 (2302)
```
>
> Next you run `kill 2301 2302`.
>
> - (a) Which process survives? ______
> - (b) `wait 2302`, then `echo $?`, prints ______
>
> Next you run `kill 2300`.
>
> - (c) What happens to shell B? ______
>
> Finally you run `kill -KILL 2300`.
>
> - (d) You are back in shell A. `echo $?` prints ______
> - (e) Draw the tree now.

> [!check]- Answer & Why
>
> - (a) **2301 survives**, because it ignores SIGTERM. 2302 had the default action.
> - (b) **143**, which is $128 + 15$.
> - (c) **Nothing.** Interactive bash ignores SIGTERM.
> - (d) **137**. A was B's parent, so A receives B's status: ended by signal 9.
> - (e) The survivor is adopted:
>
> 
>
```text
PID 1 (or helper)
└── sleep 500 (2301)    <- still running

bash A (1500)
```
>
> SIGKILL went to 2300 only. It did not travel down the tree. To clean up, run `kill -KILL 2301`.

#### Boundary conditions: where the simple rules need care

| Situation | What actually happens |
| --- | --- |
| Process is stuck inside the kernel, for example waiting on a failing disk | Even SIGKILL takes effect only once that wait allows it |
| Process has ended but its parent has not collected the status | It is a **zombie**, shown as `<defunct>`. It is already dead, so signals do nothing. It disappears when the status is collected |
| Target is PID 1 | The kernel protects it: a signal it has no handler for is not applied. This returns when you study containers |
| You see status 137 or 143 | A program can also choose that number itself, so it is strong evidence of a signal but not proof |
| A program catches SIGTERM and exits normally | The status is whatever it chose, often 0, not 143 |
| You close a terminal window | Programs attached to it are typically sent another signal, SIGHUP. The signal stops them, not the parent's exit alone |
| You reuse an old PID | PIDs are recycled after a process is gone. Check with `ps` before signalling |

One other signal, SIGSTOP (which pauses a process), also cannot be caught or ignored.

---

### Exit Check (Production & Transfer)

Answer on paper without scrolling up. Run commands only after you have committed.

> [!question] 1. Draw the tree and predict every signal  
> Your first shell A has PID 1500.
>
> 
>
```text
$ bash                                     # B = 3000
$ sleep 700 &                              # 3001
$ bash                                     # C = 3002
$ env --ignore-signal=TERM sleep 800 &     # 3003
$ sleep 900 &                              # 3004
$ kill 3002
$ kill 3003
$ kill 3004
$ exit                                     # leaves C
$ kill -KILL 3000
$ echo $?
```
>
> Draw the tree just before `exit` and again at the end. State the effect of each of the four `kill` commands and what `echo $?` prints.

> [!check]- Answer & Why
>
| Command | Effect | Why |
| --- | --- | --- |
| `kill 3002` | Nothing | Interactive bash ignores SIGTERM |
| `kill 3003` | Nothing | SIGTERM was set to ignore before the exec |
| `kill 3004` | 3004 terminates | Default action |
| `kill -KILL 3000` | B is ended | SIGKILL cannot be ignored |
>
> `echo $?` prints **137**.
>
> Just before `exit`:
>
> 
>
```text
bash A (1500)
└── bash B (3000)
    ├── sleep 700 (3001)
    └── bash C (3002)
        └── sleep 800 (3003)
```
>
> At the end:
>
> 
>
```text
bash A (1500)

PID 1 (or helper)
├── sleep 800 (3003)    <- orphaned when C exited
└── sleep 700 (3001)    <- orphaned when B was killed
```
>
> Two different kinds of parent ending, a normal exit and a SIGKILL, both left the children alive.

> [!question] 2. Explain the cause  
> A teammate says: "SIGTERM is just a weak SIGKILL. Always use `kill -9`, because it works." Correct them. Explain what differs in the mechanism and what could go wrong.

> [!check]- Answer & Why  
> The difference is **who gets to decide**, not strength. With SIGTERM the program's choice applies, so a handler can finish a write, save data and exit cleanly. With SIGKILL the kernel ends the process without running any more of the program's code.
>
> A program killed halfway through writing a file may leave it half-written, because its cleanup never runs. So send SIGTERM first, allow time, check, and only then use SIGKILL. A good answer mentions both the handler and the skipped cleanup.

> [!question] 3. Transfer: an automated stop rule  
> A deployment tool stops a service this way: send SIGTERM, wait up to 10 seconds, and if the process is still alive send SIGKILL. It is the service's parent and records the status in the shell's $128 + N$ style.
>
> - **Service X** catches SIGTERM, spends 2 seconds finishing its work, then exits with status 0.
> - **Service Y** has made no choice about SIGTERM.
> - **Service Z** ignores SIGTERM and has started a helper child process.
>
> For each, predict roughly when it ends and what status is recorded. What happens to Z's helper? What single change to Z would make its shutdown both quick and clean?

> [!check]- Answer & Why
>
| Service | Ends after | Status | Why |
| --- | --- | --- | --- |
| X | about 2 s | 0 | Its handler ran and chose a normal exit |
| Y | almost at once | 143 | Default action for signal 15 |
| Z | about 10 s | 137 | SIGTERM was ignored, so SIGKILL was needed |
>
> **Z's helper keeps running** and is adopted, assuming the tool signals only Z and the helper does not end on its own. Some real tools signal a whole group of processes, so check what yours does.
>
> **The fix:** make Z catch SIGTERM, stop its helper and wait for it, finish its own work, then exit 0.
>
> Note that Y is quick but not necessarily safe: the default action gives it no chance to clean up.

---

### Retention Anchors

**Core primitives**

- A **program** is a file. A **process** is a running instance with a PID and a parent (PPID).
- **fork** makes a child with a new PID. **exec** swaps the program and keeps the PID.
- A **signal** is a message to a process. `kill` sends SIGTERM unless told otherwise.
- **Exit status** is the number left for the parent: 0 is success.

**Causal edges**

- SIGTERM → the program's choice applies: default, ignore or catch.
- SIGKILL → the kernel ends the process → no handler or cleanup runs.
- Parent ends → child survives and is adopted, unless something else stops it.
- Signal $N$ ends a process → the shell reports $128 + N$ (137 for KILL, 143 for TERM).

**Boundaries**

- A successful `kill` command means the signal was sent, not that the target died. Verify with `ps`.
- SIGKILL can be delayed by a stuck kernel wait, does nothing to a zombie, and is blocked for protected PID 1.
