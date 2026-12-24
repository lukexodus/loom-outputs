## cgroups v2: Grouping and Accounting

### Advance Organizer

**Where this fits.** Namespaces changed what a process can *see*. This unit introduces the second kernel mechanism behind containers, **control groups** (**cgroups**), which let the kernel treat a set of processes as one unit and count what that set uses.

**What you are building on:**

- A container is a host process that has been given scoped views of the system.
- A shell script can create directories, write to files, and clean up after itself with a `trap`.
- A process consumes CPU time (time actually running on a core) and memory (resident memory is the part currently held in RAM).

**The problem.** A web service is rarely one process. It might be a main process, eight workers, and a helper script that comes and goes. "How much CPU and memory is *the service* using?" is hard to answer one PID at a time, because PIDs appear and disappear while you are adding them up.

**By the end** you can create a group, move a process into it, read the group's usage, and predict which group each new process lands in.

**Lab assumption:** an Ubuntu 22.04 or newer lab VM. Take a snapshot first, and run the commands on the VM itself, not inside a container.

> [!question] Entry Prediction  
> Your shell starts `sleep` **A** in the background. You then move *the shell* into a new group called `web`. Then the shell starts `sleep` **B**.
>
> 1. Which of A and B is in `web`?
> 2. Later, `web` runs two endless loops for 10 seconds on a machine with two idle cores. Does the group report about 10 or about 20 seconds of CPU time?

> [!check]- Answer & Why
>
> 1. **Only B.** A new process starts in the group its parent is in *at the moment of creation*. A was created before the move, and moving a parent does not drag existing children along.
> 2. **About 20 seconds.** The group keeps one total for all its members. Two loops running on two cores for 10 seconds use 20 core-seconds.

---

### Concrete-to-Abstract Model

#### Case: you are already in a group

Run this in an ordinary shell:

```bash
stat -fc %T /sys/fs/cgroup     # what kind of filesystem is here?
cat /proc/self/cgroup          # which group is this process in?
```

Typical output:

```text
cgroup2fs
0::/user.slice/user-1000.slice/session-3.scope
```

`cgroup2fs` confirms you have **version 2** of cgroups. In the second line, `0::` is a fixed prefix in version 2, and everything after it is your group's path. `self` means "the process doing the reading", which here is `cat`.

The path looks like a folder path because it is one. **Each cgroup is a directory** under `/sys/fs/cgroup`. The files inside are like those in `/proc`: they are not stored on disk, and the kernel produces their contents when you read them.

The names come from **systemd**, the program that starts your services. A `.slice` is a branch that holds other groups, a `.service` holds one service's processes, and a `.scope` holds processes started by something else, such as your login session.

#### Concept 1: the unified hierarchy

A **hierarchy** is a tree: one root, with branches below it. **Unified** means version 2 has a *single* tree for all kinds of resources. Every process sits in exactly one place in it. (The older version 1 had separate trees for separate resources.)

This is the tree you are about to extend:

```mermaid
flowchart TD
    R["root group: /sys/fs/cgroup"] --> S["system.slice<br/>services"]
    R --> U["user.slice<br/>login sessions, your shell"]
    R --> L["lab<br/>total of everything below"]
    L --> W["lab/web<br/>member processes"]
    L --> B["lab/batch<br/>member processes"]
```

#### Concept 2: resource controllers

A **controller** is the part of the kernel that tracks, and can restrict, one kind of resource for each group.

| Controller | Resource | A file it provides | What the file reports |
| --- | --- | --- | --- |
| `memory` | RAM | `memory.stat` | Bytes in use, broken down by kind |
| `pids` | Number of processes and threads (a thread is one line of execution inside a process) | `pids.current` | How many exist in the group now |
| `cpu` | Processor time | `cpu.stat` | CPU time used so far |
| `io` | Disk reading and writing | `io.stat` | Bytes read and written |

Controllers are handed **down** the tree, one level at a time, using two files:

- `cgroup.controllers` lists what this group **received** from its parent.
- `cgroup.subtree_control` lists what this group **passes on** to its children.

One convenience: the basic CPU time counter in `cpu.stat` exists in every group, even when the `cpu` controller has not been passed down.

#### Concept 3: membership and inheritance

A group's direct members are listed by PID in its `cgroup.procs` file. Four rules decide membership:

1. Writing a PID into a group's `cgroup.procs` **moves** that process there.
2. A newly forked child starts in **its parent's current group**.
3. `exec` (replacing the running program) does not change the group.
4. A process stays put until someone moves it, even if its parent moves or exits.

**The invariant** (the thing that is always true): every process is in exactly one group, and a group's usage figures are **one total** covering that group and every group below it.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example, part 1: create, move, inherit

Open a root shell, because changing the tree requires UID 0. In bash, `$$` is the current shell's PID and `$!` is the PID of the latest background process.

```bash
sudo bash
cd /sys/fs/cgroup

# 1. A child created BEFORE the move
sleep 600 &
early=$!

# 2. Build lab and lab/web
echo "+memory +pids" > cgroup.subtree_control      # root passes these to lab
mkdir lab
echo "+memory +pids" > lab/cgroup.subtree_control  # lab passes these to web
mkdir lab/web
ls lab/web                                         # the files already exist

# 3. Move this shell
echo $$ > lab/web/cgroup.procs

# 4. A child created AFTER the move
sleep 600 &
late=$!

cat /proc/$$/cgroup        # 0::/lab/web
cat /proc/$late/cgroup     # 0::/lab/web
cat /proc/$early/cgroup    # still your old session path
```

| Step | Why it works this way |
| --- | --- |
| 1 | `early` is forked while the shell is in the session group, so it starts there. |
| 2 | `mkdir` *is* how you create a cgroup. A child gets a controller's files only if its parent passes that controller down. |
| 3 | Writing the PID moves only that one process. |
| 4 | `late` is forked from a shell that is now in `lab/web`, so it is born there. |

The process tree (who created whom) and the cgroup tree (who is counted where) are **separate**:

```mermaid
flowchart LR
    subgraph OLD["old session group"]
        E["early sleep"]
    end
    subgraph WEB["lab/web"]
        SH["your shell, moved here"]
        LT["late sleep"]
    end
    SH -- "parent of" --> E
    SH -- "parent of" --> LT
```

Now read the membership:

```bash
cat lab/web/cgroup.procs   # three PIDs: shell, late, and cat itself
cat lab/cgroup.procs       # empty: lab has no DIRECT members
cat lab/pids.current       # 3: the total includes lab/web
```

`cat` appears in the list because it is also a child of your shell, so it was born in `lab/web`.

#### Misconception repair: "a cgroup controls what a process can see"

Still inside `lab/web`, try to look outside the group:

```bash
ps -o pid,comm -p 1,$early    # both are visible
hostname                      # unchanged
```

Your shell can still see PID 1 and the `sleep` that is outside its group. Joining a cgroup changes **no view at all**.

| Question | Mechanism |
| --- | --- |
| Which processes, mounts, or network interfaces can I see? | Namespaces |
| Which total does my resource use count toward? | cgroups |

A container uses both. Neither one does the other's job.

#### Worked Example, part 2: read CPU and memory usage

Start two endless loops. `:` is a command that does nothing, so each loop just keeps a core busy.

```bash
while :; do :; done &
loop1=$!
while :; do :; done &
loop2=$!

# awk prints the second word of the line starting with usage_usec
before=$(awk '/^usage_usec/ {print $2}' lab/web/cpu.stat)
sleep 5
after=$(awk '/^usage_usec/ {print $2}' lab/web/cpu.stat)
echo $((after - before))

kill $loop1 $loop2
wait $loop1 $loop2
```

`usage_usec` is CPU time in **microseconds** (millionths of a second), counted as a running total. One reading tells you little, so you subtract two readings.

With at least two idle cores (check with `nproc`), expect roughly `10000000`: 2 loops × 5 seconds = 10 CPU-seconds. With one core, expect roughly `5000000`, because the loops take turns.

Now memory. Each command below holds 100 MiB (100 × 1,048,576 = 104,857,600 bytes):

```bash
hold='import time; x = b"x" * (100*1024*1024); time.sleep(600)'

python3 -c "$hold" &
mem1=$!
sleep 2
grep '^anon ' lab/web/memory.stat    # a bit over 104857600

python3 -c "$hold" &
mem2=$!
sleep 2
grep '^anon ' lab/web/memory.stat    # about double

kill $mem1 $mem2
wait $mem1 $mem2
```

`anon` (anonymous memory) is memory that does not come from a file, such as the data a program builds while running. The reading exceeds 100 MiB per process because Python needs some memory of its own.

#### Misconception repair: "a group limit applies to each member separately"

The counters above were group totals. A **limit** on a group is checked against that same total. You can see this with a process-count limit, the only limit used in this unit. The group currently holds 2 processes (your shell and `late`).

```bash
echo 4 > lab/web/pids.max            # at most 4 in the whole group

sleep 100 &                          # 3rd
p1=$!
sleep 100 &                          # 4th
p2=$!
sleep 100 &                          # refused

read n < lab/web/pids.current        # read is built into bash: no new process
echo "$n"                            # 4

echo max > lab/web/pids.max          # remove the limit
kill $late $p1 $p2
wait $late $p1 $p2
```

The refused command prints `fork: retry: Resource temporarily unavailable` for several seconds and then gives up. If "4" meant 4 *per process*, this would have succeeded. It means **4 for the whole group, shared**.

#### Faded Example: you finish it

Only your shell is now in `lab/web`. Predict before you run.

```bash
mkdir lab/batch
sleep 300 &                  # process A
A=$!
echo $$ > lab/batch/cgroup.procs
( sleep 300 & )              # process B: its parent subshell exits at once

# YOUR STEP: move A into lab/batch
echo ______ > ______________________

cat lab/web/pids.current     # prediction: ____
cat lab/batch/pids.current   # prediction: ____
cat lab/pids.current         # prediction: ____
```

> [!question] Fill the blanks  
> Write the missing command and all three numbers. Also state which group B is in.

> [!check]- Answer & Why
>
> 
>
```bash
echo $A > lab/batch/cgroup.procs
```
>
> - **A** was born in `lab/web`, so moving the shell left it behind. It has to be moved by its own PID.
> - **B** is in `lab/batch`. It was forked after the shell moved, and the subshell inherited `batch`. B's parent exiting gives B a new parent but **not a new group**.
> - `lab/web` shows **0**.
> - `lab/batch` shows **4**: your shell, A, B, and the `cat` doing the reading.
> - `lab` shows **4**: the total of both children. This `cat` also runs in `batch`.

Clean up:

```bash
echo $$ > cgroup.procs                              # shell back to the root group
for p in $(cat lab/*/cgroup.procs); do kill "$p"; done
kill $early
sleep 1
rmdir lab/web lab/batch lab
exit
```

`rmdir` removes a cgroup only when it has no processes and no child groups. The listed files do not count, because the kernel supplies them.

#### Boundary conditions: where the simple model needs care

- **Past usage does not follow a moved process.** CPU time already used and memory already allocated stay counted in the old group. To measure a program fully, put it in the group *before* it starts.
- **Shared memory is counted once.** A piece of memory used by processes in different groups is charged to one of them, generally the first to use it.
- **Processes belong at the ends of branches.** A non-root group that passes the `memory` controller to children cannot also hold processes. Writing a PID into `lab/cgroup.procs` above would fail with `Device or resource busy`.
- **systemd normally manages this tree.** Hand-made groups suit a lab. For a real service, use a unit file, and systemd gives the service its own group.
- **This is not a security wall.** A root process with write access to the tree can move itself to another group.
- **Version matters.** If `stat` printed `tmpfs` instead of `cgroup2fs`, these commands do not apply as written.

---

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Explain the cause  
> A server already has 8 running workers. An operator creates a group `svc` and writes only the **main** process's PID into it. The server is busy, but `svc` shows almost no CPU use. Why? Give a fix.

> [!check]- Answer & Why  
> The 8 workers were forked **before** the move, so they are still in the old group, and their CPU use counts there. Only the main process, which may mostly wait, is in `svc`. Workers it creates *from now on* will be born in `svc`.
>
> Fix: write each existing worker's PID into `svc/cgroup.procs`, one write per PID. A cleaner fix is to move the launching shell into `svc` first and then start the server, so every process is born there. CPU time used before the move stays with the old group either way.

> [!question] 2. Apply it to a new case  
> A group `report` passes `memory` and `pids` to two children. `report/ingest` holds two endless loops and one sleeping program with 200 MiB of anonymous memory. `report/render` holds one sleeping program with 50 MiB. All were started inside their groups, on a 4-core idle machine.
>
> Estimate for `report`: (a) CPU time added over 30 seconds, (b) `anon` memory, (c) the contents of `report/cgroup.procs`. Then say whether a monitoring process can be moved directly into `report`.

> [!check]- Answer & Why
>
> - **(a)** About 60 seconds (`60000000` microseconds). Two loops each use one core for 30 seconds. Sleeping programs add almost nothing, and the two spare cores stay idle.
> - **(b)** A little over 250 MiB (262,144,000 bytes) plus each program's own overhead. The parent totals both children.
> - **(c)** Empty. It lists direct members only.
> - **No.** `report` passes `memory` to its children, so it cannot hold processes. Create a third child such as `report/monitor`. Its usage will then be included in `report`'s total.

> [!question] 3. Build it from a blank file  
> Write `measure.sh` that runs any command inside a new cgroup, prints the CPU time used, removes the group even if the command fails, and returns the command's exit status. Assume it runs as root and the command leaves no background processes.

> [!check]- Answer & Why
>
> 
>
```bash
#!/usr/bin/env bash
set -euo pipefail

g=/sys/fs/cgroup/measure-$$
mkdir ''$g''
trap 'echo $$ > /sys/fs/cgroup/cgroup.procs; rmdir "$g"' EXIT

echo $$ > "$g/cgroup.procs"      # move BEFORE starting the work
status=0
"$@'' || status=$?                # child is born in the group
awk '/^usage_usec/ {print "CPU microseconds:", $2}' ''$g/cpu.stat"
exit "$status"
```
>
> - Moving the script first means the command and all its descendants inherit the group, with nothing to chase afterward.
> - `|| status=$?` stops strict mode from exiting before the report is printed.
> - The trap moves the script out before `rmdir`, because an occupied group cannot be removed.
> - No controller setup is needed for the `usage_usec` line.
> - The total includes a very small amount used by the script and `awk`.

---

### Retention Anchors

**Core primitives**

- A cgroup is a directory in one tree under `/sys/fs/cgroup`. `mkdir` creates it and `rmdir` removes it.
- `cgroup.procs` holds direct membership. Writing a PID moves that process.
- `cgroup.controllers` is what a group received. `cgroup.subtree_control` is what it passes down.

**Causal edges**

- Fork → the child joins the parent's **current** group.
- Move a parent → existing children stay where they are.
- Parent exits → the child keeps its group.
- Use by any member → added to that group and every group above it.
- A group limit → shared by all members together.

**Boundary conditions**

- cgroups group and account. Namespaces scope what is visible.
- Charges already made do not move with a process.
- Groups that pass `memory` to children hold no processes of their own (the root is the exception).

**Next:** what happens when a group's memory use is limited.
