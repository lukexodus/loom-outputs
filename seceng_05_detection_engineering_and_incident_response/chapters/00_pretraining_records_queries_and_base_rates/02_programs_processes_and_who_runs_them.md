## Programs, Processes, and Who Runs Them

*All records, names, and numbers in this unit are made up for teaching and simplified. They do not come from a real system.*

### Advance Organizer

In unit 1 you learned that **a log line is a witness statement**: one recorder's account, in named fields, of an event at a UTC time. This unit is about what many of those witnesses on a Linux machine describe: **something started running**.

When you reconstruct an intrusion, three early questions are:

1. What ran?
2. What started it?
3. Which user was it running as?

This unit covers only those questions, on one Linux machine. Cloud logs, network records, detection rules, and containment come later.

**What you need already:** running a command in a terminal, and reading named fields and UTC timestamps.

**The learning path, and why it is in this order:**

1. **Program versus process.** We need this first because the ID numbers label processes, not files.
2. **Process ID and parent process ID.** We need these next because they show what started what.
3. **User ID and root.** These come last because a new process usually gets its user from its parent.

> [!question] Entry Prediction  
> Maria has one terminal open. She types a command that waits 60 seconds, and starts it a second time before the first one finishes. Both use the same file, `/usr/bin/sleep`.
>
> Write down your answers:
>
> 1. How many programs are involved, and how many running things?
> 2. What started each running thing?
> 3. Which user is each one running as?

> [!check]- Answer & Why
>
> 1. **One program, two processes.** There is one file of instructions and two separate live runs of it.
> 2. Both were started by Maria's **shell**, the program that reads what you type and starts other programs.
> 3. Both run as **Maria**, because a new process normally takes its user from whatever started it.
>
> If any of these surprised you, the next three steps build each one.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A file is not a run

Think of a recipe card and the act of cooking from it.

| Kitchen | Computer |
| --- | --- |
| Recipe card in a drawer | **Program**: a file of instructions stored on disk |
| One cooking session using the card | **Process**: one live run of a program |
| Two cooks using one card at once | Two processes from one program |
| A session's half-mixed bowl | A process's own working memory |

**Where the analogy breaks:** starting a process involves copying the process that asked for it, and cooking has nothing like that. You will see this in the mechanism section.

Now try the real thing on a Linux machine. The `&` means "keep running, and give me my prompt back".

```bash
sleep 300 &                  # start one run of the sleep program
sleep 300 &                  # start a second run of the same file
ps -o pid,ppid,user,args     # list the processes in this terminal
```

Sample output (your numbers will differ):

```
    PID    PPID USER     COMMAND
   4100    4090 maria    bash
   4201    4100 maria    sleep 300
   4202    4100 maria    sleep 300
   4203    4100 maria    ps -o pid,ppid,user,args
```

There are two `sleep` lines from one file. `ps` lists itself too, because it is also a program that is running.

> [!question] Checkpoint 1  
> You stop one of the two with `kill 4201`. What happens to process 4202, and to the file `/usr/bin/sleep`?

> [!check]- Answer & Why  
> Nothing happens to either. `kill 4201` ends one **run**. Process 4202 is a separate run with its own state, and the file is only the stored instructions.

#### Step 2: Every process has a number and a parent

- **Process ID (PID):** the number that labels one running process.
- **Parent process ID (PPID):** the PID of its **parent**, the process that created it. The created process is the **child**.

In the output above, both `sleep` lines have PPID `4100`, which is the PID of `bash`. So `bash` is their parent.

Following parent links gives a **process tree**. At the top of a Linux machine is the first process, **PID 1**. On many Linux systems it is `systemd`, which starts **services** (programs that run in the background without anyone typing their names).

> [!question] Checkpoint 2  
> A record says `pid=900 ppid=850`. Another says `pid=850 ppid=1`. Which process created which?

> [!check]- Answer & Why  
> PID 1 created 850, and 850 created 900. Read `ppid` as "who made me". Matching one record's `ppid` to another record's `pid` moves you one step up the tree.

#### Step 3: Every process runs as a user

Linux identifies each account by a number, the **user ID (UID)**. A process carries a user ID, and that decides whose powers it uses.

- **root** is the account with user ID `0`. It has the widest powers on the machine: it can change almost any file and stop other users' processes.
- People's accounts have other numbers, such as `1001`.
- Services often have their own accounts. On Debian and Ubuntu, web software commonly runs as `www-data`, user ID `33`.

You can see your own number, then root's, on a machine where you are allowed to use `sudo` (a program that runs one command as root):

```bash
id -u          # prints your user ID
sudo id -u     # prints 0
```

Records from **auditd** (Linux's auditing service) can show two different "who" fields:

| Field | Plain meaning |
| --- | --- |
| `auid` | Who originally **logged in**. It stays the same even after `sudo`. |
| `euid` | Whose powers the process is **using now**. |

A service that nobody logged in to start has `auid=unset`.

#### Worked example: reading a web machine's records

A company website is run by a program called `webapp` on the machine `web-01`. An **execve record** says that a process loaded a program file in order to run it. Here `exe` is the file loaded, and `args` is the command text it was given.

```
time=2026-03-13T22:00:05Z host=web-01 pid=812  ppid=1    auid=unset euid=33 exe=/opt/shop/webapp args="webapp"
time=2026-03-14T02:17:03Z host=web-01 pid=3004 ppid=812  auid=unset euid=33 exe=/usr/bin/dash    args="sh -c 'whoami; uname -a'"
time=2026-03-14T02:17:03Z host=web-01 pid=3005 ppid=3004 auid=unset euid=33 exe=/usr/bin/whoami  args="whoami"
```

**Step A: start at the line that interests you.** Process 3005 ran `whoami`, a command that prints which user you are.

**Step B: find its parent.** Its `ppid` is `3004`. That record shows `dash`, a shell, started under the name `sh`. A shell starts other programs, so this explains how `whoami` began.

**Step C: go up again.** Process 3004 has `ppid=812`, which is `webapp`. The website program started a shell.

**Step D: stop at PID 1.** Process 812 has `ppid=1`, so it was started as a service.

**Step E: read the users.** All three have `euid=33` and `auid=unset`. The command ran with the web service's powers, not root's, and the records tie it to no login.

**Step F: separate what was seen from what you conclude.**

- **Observed in these records:** `webapp` created a shell, and the shell created `whoami`.
- **[Inference]** Someone may have found a way to make the website program run commands. This is worth investigating.
- **Not shown:** whether this program runs shell commands as part of its normal job, or what caused it to do so this time.

Here is roughly how the middle record might look in auditd itself. It is trimmed, and the text is decoded so you can read it. `syscall=59` means execve on common 64-bit Intel and AMD machines, and `4294967295` is how "unset" is stored.

```
type=SYSCALL msg=audit(1773454623.114:5012): syscall=59 ppid=812 pid=3004 auid=4294967295 uid=33 euid=33 exe="/usr/bin/dash"
type=EXECVE  msg=audit(1773454623.114:5012): argc=3 a0="sh" a1="-c" a2="whoami; uname -a"
```

#### The same machine, a few hours later

An administrator with user ID `1001` logs in and restarts the website. Login steps and any helper processes that `sudo` may add are left out.

```
time=2026-03-14T09:02:11Z host=web-01 pid=2100 ppid=2088 auid=1001 euid=1001 exe=/usr/bin/bash      args="bash"
time=2026-03-14T09:02:40Z host=web-01 pid=2150 ppid=2100 auid=1001 euid=0    exe=/usr/bin/sudo      args="sudo systemctl restart webapp"
time=2026-03-14T09:02:41Z host=web-01 pid=2151 ppid=2150 auid=1001 euid=0    exe=/usr/bin/systemctl args="systemctl restart webapp"
time=2026-03-14T09:02:41Z host=web-01 pid=2160 ppid=1    auid=unset euid=33  exe=/opt/shop/webapp   args="webapp"
```

```mermaid
flowchart TD
    S["systemd<br/>pid 1, euid 0"]
    S --> W["webapp<br/>pid 812, euid 33"]
    W --> SH["sh<br/>pid 3004, euid 33"]
    SH --> WH["whoami<br/>pid 3005, euid 33"]
    S -. "login steps omitted" .-> B["bash<br/>pid 2100, euid 1001"]
    B --> SU["sudo<br/>pid 2150, euid 0"]
    SU --> SC["systemctl<br/>pid 2151, euid 0"]
    SC -. "asks for a restart" .-> S
    S --> W2["new webapp<br/>pid 2160, euid 33"]
```

Solid arrows mean "created". Dotted arrows mean something else, as labelled.

Look at process 2160. The administrator asked for it, but `systemctl` did not create it. `systemctl` sent a request, and `systemd` did the creating. So the new `webapp` has `ppid=1`. **Asking for something to start is different from being its parent.**

#### Faded example: fill in the blanks

> [!question] Your turn  
> Ben (user ID `1002`) logs in. His shell is PID `5100`. He types `sudo bash`, and `sudo` (PID `5140`) creates a new `bash` (PID `5141`). Inside that new shell he types `cat /root/notes.txt`, which runs as PID `5160`. Assume no extra helper processes.
>
> Fill in the blanks:
>
> 
>
```
pid=5140 ppid=____ auid=1002 euid=0    exe=/usr/bin/sudo
pid=5141 ppid=5140 auid=____ euid=____ exe=/usr/bin/bash
pid=5160 ppid=____ auid=____ euid=____ exe=/usr/bin/cat
```

> [!check]- Answer & Why
>
> 
>
```
pid=5140 ppid=5100 auid=1002 euid=0 exe=/usr/bin/sudo
pid=5141 ppid=5140 auid=1002 euid=0 exe=/usr/bin/bash
pid=5160 ppid=5141 auid=1002 euid=0 exe=/usr/bin/cat
```
>
> - `sudo` was typed into shell 5100, so 5100 is its parent.
> - `cat` was typed into the **new** shell, so its parent is 5141, not 5100.
> - `euid=0` passes down from the root shell to `cat`.
> - `auid=1002` stays, so the records still show that this root activity came from Ben's login. They do not show who was physically at the keyboard.

#### The rules, now that you have seen them

1. A **program** is a file. A **process** is one live run of a program.
2. A new process gets a new PID. Its PPID is the PID of the process that created it.
3. A child starts with its parent's user IDs.
4. Specific actions can change the acting user. Without one, it stays the same.

---

### First-Principles Mechanism & Misconceptions

#### Why children resemble parents

The **kernel** is the core of the operating system, which creates and tracks processes. Starting a program from a shell typically takes two steps:

| Step | Name | What happens | PID | User |
| --- | --- | --- | --- | --- |
| Copy | `fork` (or a close relative) | The parent is copied into a new child | New | Copied from parent |
| Load | `execve` | The child replaces what it is running with a program file | **Unchanged** | Usually unchanged |

This is the causal reason behind rule 3. The child **began as a copy**, so it has the parent's user IDs. Loading a different program does not normally change them.

#### Boundary conditions

**The set-user-ID mark.** A program file can carry a mark meaning "run with the powers of this file's owner". `sudo` is owned by root and carries it, which is why `euid` becomes `0`.

**Root stepping down.** A process running as root can deliberately switch to a less powerful user. This is how a service started by `systemd` can end up running as user 33.

**Load without copy.** A process can run `execve` on itself. Some shells do this for the last command they are given:

```
time=2026-03-14T10:00:00.001Z host=web-01 pid=3300 ppid=2100 exe=/usr/bin/dash  args="sh -c 'sleep 60'"
time=2026-03-14T10:00:00.003Z host=web-01 pid=3300 ppid=2100 exe=/usr/bin/sleep args="sleep 60"
```

This is **one process that ran two programs**, one after the other.

**A parent can end first.** The child keeps running and is adopted by another process, such as PID 1. A list taken later may then show a different PPID from the one recorded at the start.

**PIDs get reused.** Two processes alive at the same moment on one machine have different PIDs. After one ends, its number can eventually go to a new process. Always read a PID together with its `host` and `time`.

#### Misconception: "the file and the process are the same thing"

> [!question] Predict  
> A teammate finds a suspicious program running from `/tmp/helper`. They delete the file and say, "Good, it's gone." Is the process gone?

> [!check]- Answer & Why  
> **Refute:** No. On Linux, deleting a program file does not stop a process that is already running it. The process carries on.
>
> **Repair:** There were two things to think about, the stored **file** and the live **run**.
>
| Action | File | Running process |
| --- | --- | --- |
| Delete the file | Removed from its folder | Keeps running |
| Stop the process | Stays on disk | Ends, and its working memory is gone |
>
> The last cell matters for investigators: stopping a process can destroy evidence. Later units return to this when deciding what to do first.

---

### Contrasting Cases

| Case | Program files | Processes | Parent of the `sleep` run | Acting user |
| --- | --- | --- | --- | --- |
| Maria types `sleep 60 &` twice | 1 | 2 | Her shell, for both | Maria |
| Maria types `sudo sleep 60` | 2 (`sudo`, `sleep`) | At least 2 | `sudo`, or a helper it created | root for `sleep` |
| A shell loads `sleep` into itself | 2 (shell, `sleep`) | 1 | The shell's original parent | Same as the shell |
| **Non-example:** `sleep` sits on disk, never run | 1 | 0 | None | None |

The last row has no PID because nothing is running. Remember the witness rule, though: **finding no execve record does not prove a file never ran**. The recorder may have been off, or not set to record that event.

A file's name is also weak evidence. Anyone who can copy a program can give the copy a different name. The full `exe` path, the parent, and the user tell you more than the name alone.

---

### Exit Check (Unassisted Production)

Answer each one before opening it. If one is hard, go back to the step named in its answer.

> [!question] 1. Mechanism recall  
> Without looking back, explain why a child process usually runs as the same user as its parent.

> [!check]- Answer & Why  
> The child is first created as a **copy** of the parent, including its user IDs. It then **loads** a new program, which normally leaves those IDs alone. Exceptions include a set-user-ID file or a root process deliberately switching users.
>
> Review: "Why children resemble parents".

> [!question] 2. Discrimination  
> All records are from one machine. How many processes does each pair describe?
>
> - **A:** `pid=700 exe=bash`, then 0.002 seconds later `pid=700 exe=python3`. PID 700 did not end in between.
> - **B:** `pid=701 exe=python3` and `pid=702 exe=python3`.
> - **C:** `pid=900 exe=cp`, which then ends. A week later, `pid=900 exe=ls`.

> [!check]- Answer & Why
>
> - **A: one process.** It loaded a second program and kept its PID.
> - **B: two processes** running one program. Different PIDs label different runs.
> - **C: two processes.** The number was reused after the first ended.
>
> So the program name does not count processes, and a PID identifies one only within its machine and lifetime.

> [!question] 3. Novel transfer: predict the parent and user  
> A scheduler program (PID `600`, running as root) creates a child, PID `7001`. The child switches to user ID `1003`, then loads `bash` to run a backup script. The script creates a child, PID `7002`, that runs `tar`, a file-bundling program.
>
> Give the `ppid` and `euid` for 7001 and 7002.

> [!check]- Answer & Why
>
> - 7001: `ppid=600`, `euid=1003`
> - 7002: `ppid=7001`, `euid=1003`
>
> Process 7001 began as a copy of a root process, then stepped down before loading `bash`. Its child copies the **new** user ID. The grandparent being root does not make `tar` run as root.

> [!question] 4. Novel transfer: a familiar name  
> A record shows `pid=3010 ppid=3004 euid=33 exe=/tmp/systemd`. Process 3004 is the shell under `webapp` from the worked example. Is this the machine's `systemd`? What can you conclude?

> [!check]- Answer & Why  
> It is **not** the PID 1 process. It has PID 3010, runs as user 33, was created by a shell, and was loaded from `/tmp`, a folder for temporary files.
>
> **[Inference]** The file was probably named to look ordinary, which makes it a strong reason to investigate. The record alone does not show what the file does or who put it there.

> [!question] 5. Spiral link: the witness statement  
> For the record in question 4, write one thing the witness **states** and one thing you would be **adding**.

> [!check]- Answer & Why  
> **Stated:** at the recorded time, a process with PID 3010, parent 3004, and acting user 33 loaded `/tmp/systemd`.
>
> **Added:** "an attacker installed malicious software". The record names no attacker and does not describe the file's behaviour.
>
> Other acceptable answers keep the same line between recorded fields and your explanation of them.

---

### Retention Anchors

**Primitives**

- **Program:** a stored file of instructions.
- **Process:** one live run, labelled by a PID.
- **PPID:** the parent's PID.
- **UID:** an account's number. **root is 0.**
- **`auid`:** who logged in. **`euid`:** whose powers are in use now.

**Causal edges**

- Copy the parent → new PID, same user.
- Load a program → same PID, usually the same user.
- Set-user-ID file, or root switching → acting user changes.
- Asking a service manager to start something → the manager is the parent.

**Refuted misconceptions**

- "File and process are the same." Deleting one does not stop the other.
- "Same program means same process." Two runs have two PIDs.
- "A PID names a process forever." PIDs can be reused.
- "A familiar name shows what ran." Check the path, parent, and user.
