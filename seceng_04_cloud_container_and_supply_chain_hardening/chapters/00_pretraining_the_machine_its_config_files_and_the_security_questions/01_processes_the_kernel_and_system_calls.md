## Processes, the Kernel, and System Calls

### Advance Organizer

**Where you are:** Chapter 0, unit 1 of 80. This course ends with you reading the files that describe a cloud deployment and working out how an intruder could abuse it. Everything those files set up is eventually a running program trying to do something.

**What you bring:** you can create, edit and save a plain-text file, which holds only characters and stays stored after you close the editor.

**Problem this unit solves:** before you can ask "what could this program do to the machine?", you need to know what a running program is and where its requests go.

> [!question] Entry Prediction  
> A text editor does three things: (a) adds 2 + 3, (b) saves your note to a file, (c) shows letters on the screen.
>
> Which can the editor do entirely by itself, and which must it ask the operating system's core to do? When you close the editor, what disappears: the editor's program file, the running editor, or both? Commit to an answer before opening the block below.

> [!check]- Answer & Why  
> Only (a) can be done alone, because the numbers and the arithmetic stay inside the editor's own working memory. Saving (b) and showing letters (c) affect things outside that memory, so the editor must ask the core. Closing removes the **running** editor. The program file stays on disk, which is why you can open the editor again.

### Concrete-to-Abstract Model

#### Words you need first

- A **terminal** is a window where you type text commands.
- A **shell** is the program inside it that reads each line you type and acts on it. A common one is called `bash`.
- A **command** is that line. The first word usually names a program, and the rest tells it what to work on.
- The `$` below is the shell's **prompt**, meaning "ready". You do not type it.

These commands assume a Linux machine using `bash` (macOS has no `/proc`). Your numbers will differ from the ones shown.

#### A grounded case: start two programs and look at them

The program `sleep 300` waits 300 seconds and does nothing else, which makes it easy to inspect. The `&` tells the shell not to wait for it to finish, so you get your prompt back.

```text
$ sleep 300 &
[1] 4821
$ sleep 300 &
[2] 4830
$ ps
    PID TTY          TIME CMD
   4790 pts/0    00:00:00 bash
   4821 pts/0    00:00:00 sleep
   4830 pts/0    00:00:00 sleep
   4831 pts/0    00:00:00 ps
```

A **process** is one running instance of a program, with its own working memory. Its **process ID (PID)** is the number that identifies it while it exists.

Reading the output:

- `ps` shows processes. By default it shows those attached to your terminal, and `ps -e` shows every process on the machine.
- `CMD` is the program's name, `TTY` says which terminal, and `TIME` is how much processor time the process has used.
- There are two `sleep` processes with different PIDs, although there is only one `sleep` program.
- `ps` appears in its own output, because while it runs it is a process too.

#### Read one process's status

Linux offers a special folder called `/proc`. Each running process has a part of it, named by PID. The command `cat` shows a file's contents. Type the file's full name exactly:

```text
$ cat /proc/4821/status
Name:   sleep
...                      (other lines omitted)
State:  S (sleeping)
...
Pid:    4821
PPid:   4790
...
VmRSS:      1024 kB
...
```

| Line | Meaning | What it tells you here |
| --- | --- | --- |
| `Name` | program being run | it is `sleep` |
| `State` | what it is doing now | waiting, not using the processor |
| `Pid` | its process ID | matches `ps` |
| `PPid` | PID of its **parent**, the process that started it | 4790, your shell |
| `VmRSS` | physical memory it holds now | a running process occupies memory |

These "files" are not stored on disk. The **kernel** produces their text at the moment you read them.

#### The kernel and system calls

The **kernel** is the core program of the operating system. It loads when the machine starts and stays in charge. The processor enforces a split: the kernel runs in a mode that can control the hardware, while ordinary processes run in a restricted mode that cannot.

So when a process needs something beyond its own memory and calculations, it makes a **system call**: a formal request that passes control to the kernel. The kernel carries it out or refuses, then returns an answer to the process.

```mermaid
flowchart TD
    F["Program file on disk: sleep<br/>stored, doing nothing"]
    C["Process 4790: bash"]
    A["Process 4821: sleep<br/>own memory"]
    B["Process 4830: sleep<br/>own memory"]
    K["Kernel<br/>carries out a request or refuses it"]
    O["Beyond a process's own memory:<br/>files, screen, network, starting or ending processes"]
    F -. "loaded to run" .-> A
    F -. "loaded again" .-> B
    C <-->|"system call and answer"| K
    A <-->|"system call and answer"| K
    B <-->|"system call and answer"| K
    K -->|"acts"| O
```

#### The rule that always holds

**A process can compute with what is already in its own memory. To affect or learn about anything outside it, the process must go through the kernel.**

| A process wants to... | Must ask the kernel? | Why |
| --- | --- | --- |
| add two numbers it already holds | No | nothing leaves its memory |
| read or save a file | Yes | the file is outside its memory |
| write to the screen | Yes | the screen is hardware it does not control |
| send data over the network | Yes | so is the network connection |
| start or end a process | Yes | the kernel manages all processes |

### Worked -> Faded Practice + Misconception Repair

#### Worked example: what does `cat note.txt` ask for?

**Setup.** In your editor, create `note.txt` containing the line `buy rice` (press Enter after it), then save.

**Step 1: predict.** `cat` must find the file, take in its contents, put them on the screen and finish with the file. *Why predict first:* each of these reaches outside `cat`'s memory, so each should show up as a request.

**Step 2: observe.** The tool `strace` records the system calls a process makes. This command saves the record in `calls.txt`:

```text
$ strace -o calls.txt cat note.txt
buy rice
```

**Step 3: open `calls.txt` in your editor.** If `strace` is not installed, use this trimmed sample. Many start-up lines are left out.

```text
openat(AT_FDCWD, "note.txt", O_RDONLY) = 3
read(3, "buy rice\n", 131072)          = 9
write(1, "buy rice\n", 9)              = 9
read(3, "", 131072)                    = 0
close(3)                               = 0
```

**Step 4: explain each line.** The name before the bracket is the system call, and the value after `=` is the kernel's answer.

1. `openat` asks to open `note.txt` for reading only. The kernel answers `3`, a ticket number for this open file. *Why:* `cat` never handles the disk itself; it quotes the ticket in later requests.
2. `read` asks for data from ticket 3, up to 131072 characters. The answer `9` means nine arrived: eight visible characters and spaces, plus the end of line written `\n`.
3. `write` sends those nine to ticket `1`, the normal output, which here is your screen.
4. `read` again returns `0`: nothing is left. *Why ask again:* this is how `cat` learns it has reached the end.
5. `close` hands the ticket back.

> [!question] Faded Step: finish the work  
> **Part A.** A program reads a price from `price.txt`, multiplies it by 3, saves the result in `total.txt`, and shows `done`. Fill in the blanks.
>
| Action | Kernel needed? | Reason |
| --- | --- | --- |
| read `price.txt` | Yes | the file is outside its memory |
| multiply by 3 | No | the number is already in memory |
| save `total.txt` | ___ | ___ |
| show `done` | ___ | ___ |
>
> **Part B.** You run `sleep 500 &` and see `[1] 5107`. Your shell's PID is 4790. (The command `echo $$` shows your shell's PID.) Write the command that shows the new process's status, and predict its `Name` and `PPid` lines.

> [!check]- Answer & Why  
> **Part A.** Saving: **yes**, because it changes a file outside the process's memory. Showing `done`: **yes**, because the program cannot control the screen itself. The test is not how hard the work is. A huge calculation on data already in memory needs no request for each step, while showing four letters does need one.
>
> **Part B.** `cat /proc/5107/status`, with `Name: sleep` and `PPid: 4790`. The number after `[1]` is the new PID, so it names the part of `/proc` to read. The parent is your shell because your shell started the process.

#### Misconception 1: "A program touches files and the network directly"

It can look that way, because you type `cat note.txt` and the text just appears. The record shows a request at every contact with the file and screen.

A failed request shows it even more clearly. Running `strace -o calls.txt cat missing.txt` records this line:

```text
openat(AT_FDCWD, "missing.txt", O_RDONLY) = -1 ENOENT (No such file or directory)
```

`cat` learns that the file is missing **from the kernel's answer**. The `-1` means the request failed, and `ENOENT` says why. Sending data over the network also goes through system calls.

#### Misconception 2: "A program on disk and a running process are the same thing"

You already saw one program produce two processes. Now end both. The command `kill` asks the kernel to deliver a signal to a process, and by default that signal ends it. Use it only on processes you started.

```text
$ kill 4821 4830
$ cat /proc/4821/status
cat: /proc/4821/status: No such file or directory
$ command -v sleep
/usr/bin/sleep
```

The processes are gone, and so is their part of `/proc`. The program file, whose full name `command -v` shows, is still there.

|  | Program | Process |
| --- | --- | --- |
| What it is | stored instructions | one run of those instructions |
| Has a PID and working memory? | No | Yes |
| How many | one file here | zero, one or many from that file |

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> `tally` is a program file. You start it twice, and `ps` shows PIDs 6001 and 6002. Each run reads numbers from a file, adds them, sends the total over the network and shows `sent`.
>
> 1. Which of the four actions need system calls? Explain the cause, not just yes or no.
> 2. You run `kill 6001`. What still exists, and what does not?
> 3. Write commands to confirm your answer to question 2.
> 4. You suspect `tally` also reads a private file it has no reason to open. The program shows nothing about it on screen. Where could you watch for this, and why is that a good place?

> [!check]- Answer & Why
>
> 1. Reading the file, sending the total and showing `sent` need system calls, because each reaches outside the process's memory, and a restricted process cannot control that hardware. Adding does not, because it works on numbers already in memory.
> 2. PID 6001 is gone. Process 6002 keeps running, and the `tally` program file remains. Ending one run affects neither the other run nor the stored instructions.
> 3. `ps` should show 6002 and not 6001. `cat /proc/6001/status` should report no such file, while `cat /proc/6002/status` should still print.
> 4. Watch its system calls, for example by starting it with `strace -o calls.txt` in front, then look for `openat` lines naming the private file. To open a file, the process has to ask the kernel, whatever it chooses to print. One clean run shows only what happened **in that run**, not what the program could do another time.

### Retention Anchors

**Core primitives**

- **Program:** instructions stored in a file.
- **Process:** one running instance of a program, with its own memory and a PID.
- **Kernel:** the core of the operating system, which controls the hardware and manages processes.
- **System call:** a process's request to the kernel.
- **`ps` and `/proc/PID/status`:** your views of which processes exist and what the kernel records about each.

**Causal edges**

- Processes run in a restricted mode → they cannot control hardware themselves → they ask the kernel.
- The kernel receives the request → it can carry it out or refuse → the process learns the result from the answer.
- A program is started → a process with a PID appears → it ends → its `/proc` entry disappears, but the program file remains.

**Boundary conditions**

- One command can involve many system calls. Typing a command and making a system call are different things.
- `ps` is a snapshot, and a PID can be reused after its process has ended.
- Not every access needs a fresh call. A process can ask the kernel once to connect part of a file to its memory, then use it repeatedly. The kernel still controlled the setup.
- A few frequent questions, such as the current time, can often be answered from information the kernel has placed where processes can read it.
- This unit says the kernel **can** refuse, not **how it decides**. That is the next unit: users, groups and permission checks.
