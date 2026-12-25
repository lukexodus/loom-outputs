## Names Lie: comm, argv, exe, and File Hash

> **[Unverified] This label covers the whole unit.** The audit records, alert rules and scenarios are constructed for teaching and are not real incident data. Terminal results marked **Captured** were observed on one test machine (Ubuntu 24.04.5, Linux 6.18.44), so other systems may differ.

### Advance Organizer

You can already reassemble one audit event from records that share a serial number. This unit asks which parts of that event **an intruder can choose**.

**What you need first:**

- **How a command becomes a process (ch01.it01).** `fork`/`clone` creates a child, then `execve` replaces the child's program and carries the argument list.
- **Reassembling an event (ch01.it02).** One auditd event arrives as several records with the same serial number, which you read together.

**Four plain terms:**

- A **path** is a file's address, such as `/usr/bin/sleep`. Its **basename** is the last part, `sleep`.
- **Bytes** are the raw numbers a file is made of.
- The **kernel** is the core of the operating system. It handles system calls.
- **`/proc`** is a virtual folder in which the kernel shows live facts about each process, one subfolder per process ID (PID).

> [!question] Entry Prediction  
> An alert fires when a process named `sleep` runs. (`sleep` is a harmless stand-in for a tool an attacker wants to use.) The attacker copies it to `/tmp/lab/backup-agent` and runs the copy.
>
> Which of these change: the process name, the typed command, the program's location, the file's fingerprint?

> [!check]- Answer & Why  
> The name, the typed command and the location all change. The fingerprint stays the same.
>
> Copying gives the same bytes a new address and a new filename. The alert keyed on `sleep` stays silent.

---

### Intuition to Formalism (Concreteness Fading)

Picture a bottle in a storeroom. It has a **sticker**, an **order slip**, a **shelf position** and **contents** that a lab can test. You can swap the sticker without changing the liquid.

| Bottle | Process | Question it answers |
| --- | --- | --- |
| Sticker | `comm` | What short name does the process carry? |
| Order slip | `argv` | What argument list was it given? |
| Shelf position | `exe` | Which program file did the kernel load? |
| Lab test | file hash | What bytes are in that file? |

The analogy breaks in one place: a running process can rewrite its own sticker.

#### Step 1: Look at an honest process

Run this in a scratch Linux machine.

```bash
mkdir -p /tmp/lab && cd /tmp/lab

# peek PID: show four facts about a running process
peek() {
  echo "comm=$(cat /proc/$1/comm)"
  echo "argv=$(tr '\0' '|' < /proc/$1/cmdline)"      # show item breaks as |
  echo "exe=$(readlink /proc/$1/exe)"                # where the exe link points
  echo "sha=$(sha256sum /proc/$1/exe | cut -c1-12)"  # first 12 characters
}

/usr/bin/sleep 60 &   # & runs it in the background
sleep 1; peek $!      # $! is that process's PID
```

**Captured:**

```text
comm=sleep
argv=/usr/bin/sleep|60|
exe=/usr/bin/sleep
sha=8ac215ec4c1c
```

A **file hash** is a fixed-length fingerprint computed from a file's bytes. Here the method is SHA-256. The same bytes give the same result, and changed bytes give a different one for all practical purposes.

#### Step 2: Copy it (worked example)

```bash
cp /usr/bin/sleep backup-agent
./backup-agent 60 &
sleep 1; peek $!
```

**Captured:**

```text
comm=backup-agent
argv=./backup-agent|60|
exe=/tmp/lab/backup-agent
sha=8ac215ec4c1c
```

Reasoning, one field at a time:

1. `comm` changed because its starting value comes from the basename of the path used to launch.
2. `argv[0]` (the first item of the argument list) changed because the shell put what you typed there.
3. `exe` changed because the kernel loaded a file at a new path.
4. The hash held because copying does not change bytes.

In this test, renaming the copy with `mv` and running it again behaved the same way: new name, new path, same hash.

> [!question] Checkpoint 1  
> You see `exe=/tmp/x/updater` and a hash equal to that of `/usr/bin/sleep`. What can you conclude?

> [!check]- Answer & Why  
> The file at `/tmp/x/updater` has the same contents as `sleep`. The name `updater` tells you nothing about the bytes; the matching hash does.
>
> It does not tell you who put it there or why. That needs other evidence.

#### Step 3: Separate the name from the file

A **symbolic link** is a small file that points to another file, like a shortcut.

```bash
ln -s /usr/bin/sleep metrics        # metrics points at sleep
./metrics 60 &
sleep 1; peek $!

bash -c 'exec -a nginx /usr/bin/sleep 60' &   # exec -a sets argv[0] by hand
sleep 1; peek $!
```

**Captured:**

| Launch | `comm` | `argv[0]` | `exe` | hash |
| --- | --- | --- | --- | --- |
| Symbolic link | `metrics` | `./metrics` | `/usr/bin/sleep` | `8ac2…` |
| `exec -a nginx` | `sleep` | `nginx` | `/usr/bin/sleep` | `8ac2…` |

The link changed the launch name, but `exe` followed it to the real file. `exec -a` changed only the argument list, because whoever calls `execve` supplies that list.

A process can also change these after it starts. It may overwrite its own `comm`, and changes it makes to its argument text show up in `/proc`. [sources.debian.org](https://sources.debian.org/src/manpages/6.15-1/man/man5/proc_pid_comm.5)[man7](https://man7.org/linux/man-pages/man5/proc_pid_cmdline.5.html)

```bash
bash -c 'printf logrotate > /proc/$$/comm; sleep 60; true' &   # $$ = this bash's own PID
sleep 1; peek $!
```

**Captured:** `comm=logrotate`, while `exe=/usr/bin/bash`.

Also, `comm` is short. It holds 16 characters including an end marker, and longer names are cut off without warning. In the test, `very-long-program-name` appeared as `very-long-progr`. [man7](https://man7.org/linux/man-pages/man5/proc_pid_comm.5.html)

> [!question] Checkpoint 2  
> A process shows `comm=sleep`, `argv[0]=sshd`, `exe=/usr/bin/sleep`. Is it the remote login server `sshd`?

> [!check]- Answer & Why  
> No. `argv[0]` is a claim supplied at launch. `exe` shows that the loaded file is `/usr/bin/sleep`. A disagreement like this is worth a closer look.

#### Step 4: Change the bytes

```bash
cp /usr/bin/sleep sleep
printf 'x' >> sleep      # add one byte to the end
./sleep 60 &
sleep 1; peek $!
```

**Captured:** the program still ran, `comm` was `sleep`, and the hash changed from `8ac215ec4c1c` to `5cdf2808404b`.

This breaks a **hash blocklist**, which is a list of known-bad fingerprints to alert on or block. One added byte was enough to leave the list behind while the program kept working.

Rebuilding (turning source code into a program file again) is subtler. In a test with a tiny program:

- Building the same source twice with the same command gave **identical** hashes.
- Building it with a different optimization setting (`-O2`) gave a **different** hash.

So "rebuilt" does not automatically mean "new hash". Check the bytes.

#### The abstract rule

| Action | `comm` | `argv[0]` | `exe` | hash |
| --- | --- | --- | --- | --- |
| Copy or rename, then run | changes | changes | changes | same |
| Run through a symbolic link | changes | changes | same | same |
| `exec -a` | same | changes | same | same |
| Process overwrites its `comm` | changes | same | same | same |
| Alter bytes, same path | same | same | same | changes |

```mermaid
flowchart LR
    L["Launcher calls execve"] -->|"supplies the list"| A["argv"]
    L -->|"picks a path"| K["Kernel loads a program file"]
    K -->|"starting value: basename of that path"| C["comm"]
    K -->|"file actually loaded"| E["exe"]
    E -->|"you compute SHA-256 of its bytes"| H["file hash"]
    P["Running program"] -.->|"can overwrite"| C
    P -.->|"can overwrite"| A
```

**Invariant to remember:** `comm` and `argv` are **self-reported names**, chosen or changeable by the launcher or the program. The **executable path** (`exe`) says where the loaded file is. The **file hash** says which bytes it holds. None of the four says what the program intends to do.

---

### First-Principles Mechanism & Misconceptions

#### Why the fields disagree

They are filled from different sources at different times. `argv` is input to `execve`. `comm` is a short label the kernel sets and the process may replace. `exe` is the kernel's link to the loaded file. The hash is something **you** compute afterwards.

#### Reading it in audit records

The audit `comm` field records the command name, and `exe` records the path of the program file. [access.redhat.com](https://access.redhat.com/kb/4409591)

**Illustrative (constructed) event:**

```text
type=SYSCALL msg=audit(1798156800.101:501): arch=c000003e syscall=59 success=yes ppid=4100 pid=4177 auid=1001 euid=1001 ses=7 comm="backup-agent" exe="/tmp/lab/backup-agent"
type=EXECVE  msg=audit(1798156800.101:501): argc=2 a0="./backup-agent" a1="60"
type=PATH    msg=audit(1798156800.101:501): item=0 name="./backup-agent" nametype=NORMAL
```

1. Serial `501` ties the three lines into one event.
2. `syscall=59` on this processor type is `execve`, so a program was launched.
3. `exe` gives the location: a program running out of `/tmp`, a temporary folder.
4. `comm` and `a0` say "backup-agent". Treat that as a claim.
5. `auid=1001` says which login this traces back to.
6. No field here is a fingerprint of the file's contents. You have to obtain the hash separately.

[Inference] If the file is deleted and the process has exited before anyone hashes it, you may have no bytes left to fingerprint. While it was still running, the test machine showed `exe=/tmp/lab/gone (deleted)` and could still hash it through `/proc`.

An audit record is written about a moment. A `comm` change made later does not rewrite the launch record.

#### Misconception: "The process name tells you which binary is running"

A **binary** is a compiled program file.

> [!question] Predict  
> You run a two-line shell script, `./collect.sh`. What will `comm` and `exe` show?

> [!check]- Answer & Why  
> **Captured:**
>
> 
>
```text
comm=collect.sh
argv=/bin/sh|./collect.sh|
exe=/usr/bin/dash
```
>
> A **script** is a text file of commands. Another program, the **interpreter**, reads and carries them out. The kernel loads the interpreter, so `exe` points to it (`dash` here).

**Refute:** the name said `collect.sh`, but the loaded binary was `dash`. The hash of `exe` was `dash`'s (`6118288fbf63`), while the script file's own hash was different (`febfc8f4b724`). Red Hat's audit reference describes this same split between a shell in `exe` and a script name in `comm`. [docs.redhat.com](https://docs.redhat.com/en/documentation/Red_Hat_Enterprise_Linux/6/html/security_guide/app-audit_reference)

**Repair:** read `exe` to learn which program was loaded, then read `argv` for what it was asked to run. For a script, locate and hash the script file too.

#### Boundary conditions

- `exe` is harder to fake than a name, but it is not absolute. A special system call option can point the `exe` link at a different file, after the process meets demanding conditions. [man.archlinux.org](https://man.archlinux.org/man/core/man-pages/PR_SET_MM_EXE_FILE.2const.en)
- A trusted `exe` path does not mean trusted activity. An honest interpreter can run a harmful script.
- A hash missing from a blocklist means only "not on this list". It does not mean "safe".

---

### Contrasting Cases

| Case | What you observe | Which binary? | Lesson |
| --- | --- | --- | --- |
| Honest | `comm=sleep`, `exe=/usr/bin/sleep` | `sleep` | Fields agree |
| Disguised copy | `comm=backup-agent`, `exe=/tmp/lab/backup-agent`, hash of `sleep` | A copy of `sleep` | Agreement between names proves little |
| Script | `comm=collect.sh`, `exe=/usr/bin/dash` | `dash` | Disagreement can be innocent |
| **Non-example** of disguise | `comm=python3`, `exe=/usr/bin/python3.12` | Python 3.12 | A normal link produces a mismatch |

The disguised copy is the trap: all its names agree with each other. The Python case is the reverse: the names disagree for an ordinary reason. Both were captured on the test machine, except that the copy was of the harmless `sleep`.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> For each of `comm`, `argv`, `exe` and hash, say what determines it.

> [!check]- Answer & Why
>
> - `comm` starts as the basename of the launch path, cut to 15 visible characters. The process can overwrite it.
> - `argv` is supplied by whoever calls `execve`. The process can alter the text later.
> - `exe` is the kernel's link to the program file it loaded.
> - The hash is computed from the file's bytes.
>
> Knowing the source of a field tells you how hard it is to change.

> [!question] 2. Discrimination  
> A record shows `comm="nginx"`, `a0="nginx"`, `exe="/tmp/.cache/nginx"`. Is this the web server `nginx`? What would you check?

> [!check]- Answer & Why  
> [Inference] You cannot tell from these fields. Both names could come from simply naming a file `nginx`. The unusual location is a reason to investigate.
>
> Compute the file's hash and compare it with a trusted copy of `nginx`. A match shows the same bytes. A mismatch shows different bytes, but not by itself malice, since versions differ too.

> [!question] 3. Novel transfer  
> A proposed rule alerts when `comm` differs from the first 15 characters of the basename of `exe`. Find true positives (TP), false positives (FP), false negatives (FN) and true negatives (TN). Then give precision and recall.
>
| Event | Truth | `comm` | `exe` |
| --- | --- | --- | --- |
| A | malicious | `logsvc` | `/tmp/logsvc` |
| B | malicious | `cron-helper` | `/tmp/x` |
| C | benign | `backup.sh` | `/usr/bin/dash` |
| D | benign | `python3` | `/usr/bin/python3.12` |
| E | benign | `ls` | `/usr/bin/ls` |

> [!check]- Answer & Why
>
| Event | Rule fires? | Result |
| --- | --- | --- |
| A | No | FN |
| B | Yes | TP |
| C | Yes | FP |
| D | Yes | FP |
| E | No | TN |
>
> $$
> \text{Precision} = \frac{1}{1+2} \approx 33\% \qquad \text{Recall} = \frac{1}{1+1} = 50\%
> $$
>
> The rule misses A because a renamed copy is consistent with itself. It flags C and D because scripts and links cause ordinary mismatches. A mismatch is a useful clue and a weak rule on its own. These five events are too few to estimate real-world performance.

> [!question] 4. Spiral link  
> A shell runs `bash -c 'exec -a nginx /usr/bin/sleep 60'`. Using what you know about `execve`, explain why the final process has `argv[0]=nginx` but `exe=/usr/bin/sleep`.

> [!check]- Answer & Why  
> The last step is an `execve` call that receives two separate things: the path of the file to load (`/usr/bin/sleep`) and the argument list (starting with `nginx`). The kernel sets `exe` from the loaded file and passes the list to the new program. Nothing requires `argv[0]` to match the path.

---

### Retention Anchors

**Primitives**

- `comm`: short name, changeable.
- `argv`: argument list, caller's claim.
- `exe`: which file was loaded, and from where.
- Hash: which exact bytes.

**Causal edges**

- New filename → new `comm`.
- New location → new `exe`.
- New bytes → new hash.
- Different `argv` supplied → names change, file does not.

**Refuted**

- "The process name identifies the binary." Check `exe` and the bytes.
- "A hash blocklist keeps catching the tool." One added byte changed the hash and the program still ran.
- "Matching names mean an honest process." A renamed copy matches itself.
