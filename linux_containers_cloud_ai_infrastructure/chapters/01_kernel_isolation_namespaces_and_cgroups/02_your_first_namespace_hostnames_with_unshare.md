## Your First Namespace: Hostnames with unshare

### Advance Organizer

**Where you are.** You know that a container is a process on the host, and that a *namespace* gives a process a scoped view of something. Now you will build one namespace by hand and watch what it changes.

**Refreshers**

- **A Container Is a Process:** it runs on the host's kernel, so it is not a separate virtual machine.
- **One Directory Tree, Users, and Permissions:** all files hang from `/`, and root (UID 0) may do administrative actions that ordinary users may not.

**The problem.** A machine has a **hostname**, the name it calls itself, which often shows up in your prompt and in logs. Suppose one program on a server needs to see a different name, without renaming the server or starting a second kernel.

**One new word.** A **system call** is a program's request to the kernel to do something on its behalf.

> [!question] Entry Prediction  
> A lab machine is named `labvm`. You open two terminals, A and B.
>
> In B you run `sudo unshare --uts bash`, which starts a shell with its own private copy of the machine's name. In that shell you run:
>
> 
>
```bash
hostname demo-box
touch /tmp/from-inside
```
>
> Now predict what Terminal A sees:
>
> 1. What does `hostname` print?
> 2. Does `/tmp/from-inside` exist?
> 3. Can `ps` in A see B's new shell?
>
> Write down three answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **`labvm`.** B changed its own copy of the name, not A's.
> 2. **Yes.** You asked for a private copy of the *names* only. Both shells still use the same directory tree.
> 3. **Yes.** You did not ask for anything about processes to be separated.
>
> If you answered "no" to 2 or 3, you pictured a small separate machine. You will test that picture below.

### Concrete-to-Abstract Model

#### A grounded case: you are already in a namespace

Run this in an ordinary terminal:

```bash
$ hostname
labvm
$ readlink /proc/$$/ns/uts
uts:[4026531838]
```

- `$$` is the PID of the current shell.
- `/proc/PID/ns/uts` is a special link that the kernel provides for each process.
- `readlink` prints what a link points to.

The output says that this shell belongs to the **UTS namespace** numbered `4026531838`.

A UTS namespace is a kernel object holding two names: the **hostname** and the **NIS domain name** (a second, rarely used name field). "UTS" comes from "UNIX Time-sharing System" and survives as a historical label.

Every process is in some UTS namespace, even on a machine with no containers. The one the machine boots with is the *initial* namespace.

#### The structure

```mermaid
flowchart LR
    A["Terminal A shell<br/>PID 2140"] -->|member of| U1["uts:[4026531838]<br/>hostname = labvm"]
    S["Most other processes"] -->|member of| U1
    B["Terminal B shell<br/>PID 2201"] -->|member of| U2["uts:[4026532187]<br/>hostname = demo-box"]
    A -->|reads and writes files in| T["One directory tree<br/>/etc  /tmp  /proc"]
    B -->|reads and writes files in| T
```

#### The invariant (the rules that always hold)

1. Each process is a member of exactly one UTS namespace at a time.
2. Reading or setting the hostname acts on the namespace of the process that asks.
3. A child process starts in the same UTS namespace as its parent.
4. A new UTS namespace starts with a **copy** of its creator's names. After that, the two change independently.

#### Two tools

| Command | Meaning | What happens |
| --- | --- | --- |
| `unshare --uts PROGRAM` | "Give me a **new** one." | The `unshare` process moves itself into a fresh namespace, then becomes `PROGRAM` (exec). |
| `nsenter --target PID --uts PROGRAM` | "Put me in the **same one as PID**." | The `nsenter` process joins that process's namespace, then becomes `PROGRAM`. |

Neither command moves the shell you typed it into. Only the program being started ends up in the other namespace.

### Worked → Faded Practice + Misconception Repair

**Lab safety.** Use your lab VM and take a snapshot first. You need two ordinary terminals. Your PIDs and new namespace number will differ from the samples, so substitute your own.

**Two traps to know before you start**

- Your prompt and `$HOSTNAME` are filled in when bash starts. They can show a stale name, so check with the `hostname` command.
- Use `hostname`, **not** `hostnamectl`. `hostnamectl` asks a background system service to do the rename. That service is in the initial namespace, so it would rename the real machine.

#### Worked example A: create, compare, enter

**Step 1, Terminal A: record the starting point.**

```bash
$ hostname
labvm
$ echo $$
2140
$ readlink /proc/$$/ns/uts
uts:[4026531838]
```

*Why:* without a "before" reading, you cannot tell what changed.

**Step 2, Terminal B: create a namespace.**

```bash
$ sudo unshare --uts bash
# echo $$
2201
# readlink /proc/$$/ns/uts
uts:[4026532187]
# hostname
labvm
```

*Why `sudo`:* creating this kind of namespace requires administrative power.

*Why the name is still `labvm`:* the new namespace starts as a copy.

*Why the number matters:* it is the namespace's **identity**. It is an inode number, the ID the kernel gives to a file-like object. Two live processes with the same `uts:[...]` value share a namespace. Different values mean different namespaces, even if both hold the same hostname.

**Step 3, Terminal B: change the name.**

```bash
# hostname demo-box
# hostname
demo-box
# cat /proc/sys/kernel/hostname
demo-box
```

*Why:* `/proc` is a live view of kernel state. This path answers according to the namespace of whoever is reading it.

**Step 4, Terminal A: look from outside.**

```bash
$ hostname
labvm
$ cat /proc/sys/kernel/hostname
labvm
```

*Why:* A is still a member of `4026531838`, whose name nobody touched.

**Step 5, Terminal A: enter B's namespace.**

```bash
$ sudo nsenter --target 2201 --uts bash
# hostname
demo-box
# readlink /proc/$$/ns/uts
uts:[4026532187]
# exit
```

*Why:* you named a member process (2201), and `nsenter` joined its namespace. `exit` ends that temporary shell and returns you to your original one, which never moved.

#### Faded example A: your turn

Keep Terminal B open. Fill in the blanks to create a second namespace.

```bash
# Terminal C
sudo ______ --uts bash
______ build-box
echo $$

# Terminal A: print Terminal C's hostname without opening a shell there
sudo ______ --target <C's PID> ______ hostname
```

> [!question] Faded Step  
> Complete the four blanks. Before running anything, also predict what `hostname` now prints in Terminal B.

> [!check]- Answer & Why
>
> 
>
```bash
sudo unshare --uts bash
hostname build-box
echo $$
sudo nsenter --target <C's PID> --uts hostname
```
>
> Terminal B still prints **`demo-box`**. C received its own copy (of A's `labvm`, because you launched it from an initial-namespace terminal) and then changed only that copy.
>
> The last command runs `hostname` in place of a shell. It joins, prints `build-box`, and exits.
>
> Type `exit` in Terminal C when you finish.

#### Misconception repair: "A new namespace isolates everything"

**The claim:** "I used `unshare`, so this shell has its own processes and files."

**Test it.** In Terminal B:

```bash
# touch /tmp/from-inside
# ps -o pid,user,cmd -p 2140
```

`ps` lists Terminal A's shell. Then in Terminal A:

```bash
$ ls -l /tmp/from-inside
$ ps -o pid,user,cmd -p 2201
```

The file is there, owned by `root` because a root process created it. B's shell is listed too.

Now compare **every** namespace link of the two shells. Run this in Terminal B:

```bash
HOST_PID=2140
for f in /proc/$$/ns/*; do
  name=$(basename "$f")
  mine=$(readlink "$f")
  theirs=$(readlink "/proc/$HOST_PID/ns/$name")
  [ "$mine" = "$theirs" ] || echo "differs: $name"
done
```

```text
differs: uts
```

**The repair.** Linux has several kinds of namespace, and each is requested separately. `--uts` requested one. Files, processes, network interfaces, and the kernel itself stayed shared.

**Boundary:** a UTS namespace is **not a security sandbox**. The shell in B is still the machine's real root, and it can delete files or kill processes that A depends on.

#### Worked example B: when does the namespace disappear?

A namespace lives as long as something **holds** it. Two kinds of holder you can create now are:

- a **member process**
- an **open file descriptor** pointing to its `/proc/PID/ns/uts` link

Terminal B's shell (2201) should still be in `demo-box`, with no background programs.

**Step 1, Terminal A: take a second hold.**

```bash
$ sudo bash
# exec 9< /proc/2201/ns/uts
# readlink /proc/$$/fd/9
uts:[4026532187]
```

`exec 9< FILE` opens the file as descriptor 9 and keeps it open in this shell.

**Step 2, Terminal B: remove the only member.**

```bash
# exit
```

**Step 3, Terminal A: check whether it survived.**

```bash
# nsenter --uts=/proc/$$/fd/9 hostname
demo-box
```

*Why:* there are no member processes, but descriptor 9 still holds the namespace. Here `nsenter` is given the namespace file itself instead of a PID.

**Step 4, Terminal A: release the last hold.**

```bash
# exec 9<&-
# exit
```

`9<&-` closes descriptor 9. With no holder left, the kernel destroys the namespace, and `demo-box` goes with it. There is no separate "delete namespace" command in this workflow.

#### Faded example B: trace the holders

Shell S is the first member of a new namespace. S starts a long-running program T in the background. Separately, a root shell R opens a file descriptor on the namespace.

| Event, in order | Holders left | Alive? |
| --- | --- | --- |
| S exits, T keeps running | ? | ? |
| R closes its descriptor | ? | ? |
| T ends | ? | ? |

> [!question] Faded Step  
> Fill in all six cells.

> [!check]- Answer & Why
>
| Event | Holders left | Alive? |
| --- | --- | --- |
| S exits | T and R's descriptor | Yes |
| R closes | T | Yes |
| T ends | none | No |
>
> T inherited the namespace from S, so it is a member in its own right. The namespace does not belong to the shell that first used it.

### Exit Check (Production & Transfer)

Answer these without scrolling up.

> [!question] 1. Explain the cause  
> A teammate runs `sudo unshare --uts hostname web-01` to rename a server. The command succeeds, but the server's name is unchanged. Explain the full chain of events.

> [!check]- Answer & Why
>
> 1. `unshare` moved itself into a new UTS namespace.
> 2. It then became `hostname web-01`, which renamed **that namespace's** copy.
> 3. `hostname` exited. It was the only member, and nothing else held the namespace.
> 4. The kernel destroyed the namespace and the new name with it.
>
> The command worked exactly as written. To change the running machine's name until the next reboot, run `sudo hostname web-01` without `unshare`.

> [!question] 2. Produce it unaided  
> A program on your lab VM reports its hostname as `job-7`, but the machine is `labvm` and the terminal that started the program is gone. Write commands that find the responsible process, confirm its name, and make that namespace disappear. Explain why your last step works.
>
> To stage it, run these in a spare terminal before writing your solution:
>
> 
>
```bash
sudo unshare --uts bash
hostname job-7
nohup sleep 600 > /dev/null 2>&1 &
exit
```
>
> `nohup` lets `sleep` keep running after its terminal closes.

> [!check]- Answer & Why  
> Start a root shell with `sudo bash`, then compare each process's namespace with your own:
>
> 
>
```bash
mine=$(readlink /proc/$$/ns/uts)
for p in /proc/[0-9]*; do
  theirs=$(readlink ''$p/ns/uts") || continue
  if [ "$theirs'' != ''$mine" ]; then
    pid=$(basename ''$p")
    echo "$pid $theirs $(nsenter --target ''$pid" --uts hostname)"
  fi
done
```
>
> Find the line ending in `job-7`, then run `kill <PID>`, which sends SIGTERM. Run the loop again to confirm the line is gone.
>
> **Why it works:** `sleep` was the holder. Ending the last holder lets the kernel destroy the namespace. If several processes show the same `uts:[...]` value, all of them must end.
>
> **What else you may see:** some system services can appear, because systemd can give a service its own UTS namespace. Do not kill those. Select by the name and namespace number.
>
> **Limit of this method:** the loop finds only namespaces that have member processes. It would miss one held only by a file descriptor.

> [!question] 3. Transfer the boundary  
> A colleague says: "Run the untrusted install script under `sudo unshare --uts`. Then it can't touch our files or stop our services." Judge this claim.

> [!check]- Answer & Why  
> The claim is false. The script would run as real root, with the same directory tree and the same processes visible. It could change files and kill services. Only changes to the hostname and NIS domain name made directly in its namespace would stay private. It could even rename the real machine by asking a service to do it, for example with `hostnamectl`.

### Retention Anchors

**Core primitives**

- **UTS namespace:** a private copy of the hostname and NIS domain name.
- **`unshare --uts`:** make a new one and run a program in it.
- **`nsenter --target PID --uts`:** run a program in an existing one.
- **`readlink /proc/PID/ns/uts`:** check which one a process is in.

**Causal edges**

- New namespace → starts as a copy → later changes are independent.
- Parent creates child → child inherits the namespace.
- Last holder gone → namespace destroyed.

**Boundary conditions**

- One namespace kind scopes one kind of thing. Files and processes stay shared here.
- A UTS namespace alone is not a security boundary.
- Asking another process to rename acts in *that* process's namespace.
- Namespace numbers can be reused after destruction, so compare them only between things that exist at the same time.

**Up next:** the directory tree stayed shared in every experiment here. The next unit works on giving a process its own view of that.
