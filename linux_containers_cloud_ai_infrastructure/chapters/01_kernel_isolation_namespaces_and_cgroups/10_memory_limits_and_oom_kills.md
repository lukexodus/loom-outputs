## Memory Limits and OOM Kills

### Advance Organizer

**Position.** Unit 24 of 81, in Chapter 1 (Kernel Isolation). You can already put processes into a cgroup. This unit makes the cgroup **enforce** a memory ceiling.

**Refreshers.**

- *cgroups v2 (ch01.it09):* a cgroup is a directory under `/sys/fs/cgroup` that groups processes and accounts for the resources they use.
- *Units (ch00.it12):* 1 MiB is 1,048,576 bytes, while 1 MB is 1,000,000 bytes.
- *Memory consumption (ch00.it06):* asking for memory only reserves addresses; a page becomes **resident** (occupies real RAM) when the program first touches it.
- *Signals (ch00.it03):* `SIGKILL` ends a process immediately, and the process cannot catch it.

**Problem solved.** One leaking service can consume a machine's RAM and take its neighbours down. A limit contains the damage, provided you can predict what happens at the limit and prove afterwards what did happen.

**Terms used below.**

| Term | Plain meaning |
| --- | --- |
| Charge | Count a page of memory against a particular cgroup |
| Reclaim | The kernel takes memory back from a cgroup without killing anything |
| Anonymous memory | Memory with no file behind it, such as a program's variables |
| Dirty page | Cached file data that has been changed but not yet written to disk |
| Swap | Disk space where the kernel can park anonymous memory |
| OOM | "Out of memory" |

> [!question] Entry Prediction  
> A cgroup is limited to 100 MiB and has no swap. Job A writes a 300 MiB file to disk. Job B builds 300 MiB of data in its own variables. For each job, predict: does it finish, slow down, or die? Write down your reason before opening the answer.

> [!check]- Answer & Why  
> **A finishes. B is killed.** Both ask for 300 MiB of pages, but the pages differ. A's pages are copies of file data: once written to disk, the kernel can discard them and reuse the room. B's pages are the only copy of its data, and with no swap there is nowhere to put them. The size requested does not decide the outcome. What decides it is how much memory **cannot be given back**.

### Concrete-to-Abstract Model

#### A grounded case

A cgroup has a 100 MiB limit and no swap. The numbers are idealized: they ignore the program's own overhead and the kernel's habit of reclaiming in batches.

| Step | What the program does | Anonymous | File cache | Total charged | Kernel response |
| --- | --- | --- | --- | --- | --- |
| 1 | Builds 60 MiB of data | 60 | 0 | 60 | Grants it |
| 2 | Reads a 38 MiB file | 60 | 38 | 98 | Grants it |
| 3 | Builds 20 MiB more | 80 | 20 | 100 | Discards 18 MiB of cache |
| 4 | Builds 30 MiB more | needs 110 | 0 | at most 100 | Discards all cache, still short, **kills** |

At step 3 the limit was reached and nothing died. At step 4 reclaim ran out of things to take.

#### The two files

- **`memory.max`** is the ceiling, in bytes. The word `max` in this file means "no limit". You can write `100M`, which the kernel reads as 100 MiB (104,857,600 bytes).
- **`memory.current`** is what is charged to the cgroup and its child cgroups right now. It includes anonymous memory, **page cache**, and some kernel memory used on the group's behalf. It is therefore not the same as the sum of your programs' own data.

#### Reclaim before killing

What can the kernel take back?

| Kind of memory | Reclaimable? | How |
| --- | --- | --- |
| Unchanged file cache | Yes | Discard it; the disk still has a copy |
| Dirty file cache | Yes, with a delay | Write it to disk, then discard |
| Anonymous memory | Only with swap | Move it to swap |
| Files in **tmpfs** (a filesystem that lives in RAM) | Only with swap | There is no disk copy |

#### Structure

```mermaid
flowchart TD
    A["Process touches a new page"] --> B{"Would charging it exceed memory.max<br/>in this cgroup or an ancestor?"}
    B -- "No" --> C["Page charged, memory.current rises"]
    B -- "Yes: max counter rises" --> D["Reclaim inside the limited cgroup"]
    D --> E{"Enough room freed?"}
    E -- "Yes" --> C
    E -- "No, after retries: oom counter rises" --> F["OOM killer picks a victim inside that cgroup"]
    F --> G["Victim gets SIGKILL: oom_kill counter rises"]
    G --> H["Victim's private memory is freed"]
```

#### Invariant and prediction rule

**Invariant:** the kernel holds usage at or below `memory.max` (brief overshoots are possible). When a new page will not fit, it reclaims first and kills only if reclaim cannot make room.

Let $U$ be the memory that cannot be reclaimed, and $M$ the limit. With no swap:

$$
U > M \implies \text{OOM kill}
$$

$$
U < M \text{ with comfortable headroom} \implies \text{reclaim is enough}
$$

When $U$ sits just under $M$, do not trust a prediction: the program may crawl or be killed.

#### The evidence: `memory.events`

This file holds running totals. The three that matter here:

- `max`: how often usage was about to go over the limit.
- `oom`: how often reclaim failed at the limit and an allocation was about to fail.
- `oom_kill`: how many processes in this cgroup (or below it) were killed by any OOM killer.

**Exit code 137** is $128 + 9$, the shell's way of reporting death by signal 9 (`SIGKILL`). It names the signal, not the sender or the reason.

### Worked -> Faded Practice + Misconception Repair

#### Setup

Use the lab VM and **take a snapshot first**. You need cgroup v2 and Python 3.

```bash
sudo -i                                   # cgroup limits need root here
stat -fc %T /sys/fs/cgroup                # expect: cgroup2fs
echo +memory > /sys/fs/cgroup/cgroup.subtree_control   # give child groups memory files

CG=/sys/fs/cgroup/memlab

fresh() {                                 # new group, so counters start at zero
  [ -d "$CG" ] && rmdir "$CG"
  mkdir "$CG"
  echo 100M > "$CG/memory.max"
  echo 0 > "$CG/memory.swap.max"          # forbid swap, so the result is predictable
}

incg() {                                  # run one command inside the group
  sh -c 'echo $$ > "$1/cgroup.procs"; shift; exec "$@"' sh "$CG" "$@"
}
```

`incg` starts a small shell, moves that shell into the group, then uses `exec` to turn it into your command. The command is inside the group from its first instruction. If `memory.swap.max` does not exist on your VM, run `swapoff -a` instead.

#### Worked example A: reclaim saves the process

```bash
fresh
incg dd if=/dev/zero of=/var/tmp/big.bin bs=1M count=300
echo "exit=$?"
cat "$CG/memory.peak"      # highest usage seen (kernel 5.19 or newer)
cat "$CG/memory.events"
rm /var/tmp/big.bin
```

| Observation | Expected | Why |
| --- | --- | --- |
| `exit=` | `0` | `dd` was never killed |
| `memory.peak` | about 104857600 or less | 300 MiB passed through a 100 MiB space |
| `max` | above 0 | The ceiling was hit repeatedly |
| `oom`, `oom_kill` | `0`, `0` | Reclaim succeeded every time |

`/var/tmp` is used on purpose. On some distributions `/tmp` is tmpfs, which would change the result.

#### Worked example B: reclaim cannot help

```bash
cat > /var/tmp/eat.py <<'EOF'
import time

CHUNK = 10 * 1024 * 1024        # 10 MiB
held = []                       # keeps every chunk alive
for i in range(1, 31):          # tries to reach 300 MiB
    held.append(b"x" * CHUNK)   # writes every byte, so pages become resident
    print(f"holding {i * 10} MiB", flush=True)
    time.sleep(0.2)
print("finished")
EOF

fresh
incg python3 /var/tmp/eat.py
echo "exit=$?"
cat "$CG/memory.events"
journalctl -k | grep -i "out of memory" | tail -n 1
```

| Observation | Expected | Why |
| --- | --- | --- |
| Last progress line | around `holding 90 MiB` | Python itself also uses some of the 100 MiB |
| `exit=` | `137` | Ended by `SIGKILL`; `finished` never prints |
| `max`, `oom`, `oom_kill` | all above 0 | Limit reached, reclaim failed, process killed |
| Kernel log | `Memory cgroup out of memory: Killed process ...` | The words `Memory cgroup` point to a cgroup limit |

The counters and the log establish the cause. The 137 on its own does not.

> [!question] Faded Step  
> A new group has `memory.max` = 200 MiB and no swap. One process (1) builds 120 MiB of data and keeps it, then (2) reads a 500 MiB file from disk, then (3) builds another 100 MiB and keeps it. Ignore overhead. Fill in the blanks.
>
> - After (2): `memory.current` is about ____ MiB, of which file cache is about ____ MiB. `max` is ____ (zero / above zero) and `oom_kill` is ____.
> - During (3): the kernel first ____, then ____, because ____.
> - Command to confirm: `cat "$CG/________"`

> [!check]- Answer & Why
>
> - After (2): `memory.current` is about **200** MiB, with about **80** MiB of file cache. `max` is **above zero** and `oom_kill` is **0**. Only $200 - 120 = 80$ MiB is free for cache, so the kernel keeps discarding old file pages to admit new ones.
> - During (3): the kernel first **reclaims the file cache**, then **kills the process**, because the data that cannot be reclaimed would be $120 + 100 = 220$ MiB, which exceeds 200 MiB.
> - Command: `cat "$CG/memory.events"`
>
> A full `memory.current` in step (2) was not a fault. Page cache expands into spare room.

#### Misconception 1: "Exceeding `memory.max` only slows the process down"

**Refutation:** worked example B ended in `SIGKILL`, not in a slow finish. `memory.max` is a hard ceiling. Slowness can happen **before** a kill, while the kernel is busy reclaiming.

**Where the belief has some truth:**

- With swap allowed, anonymous memory can be moved to disk, so a program may survive well past the limit and run very slowly.
- A program whose unreclaimable memory nearly fills the limit can spend most of its time discarding and re-reading file pages, including its own program code.

#### Misconception 2: "Tools inside a container report the limit as total memory"

Test it:

```bash
fresh
incg free -m            # "total" shows the VM's RAM, not 100
cat "$CG/memory.max"    # 104857600
```

**Refutation:** `free` reads `/proc/meminfo`, which describes the **whole machine**. Joining a cgroup does not rewrite it, and neither do the namespaces you have built. A program that sizes its caches from "total RAM" can therefore plan far beyond its limit and be killed.

**Read instead:** `memory.max` and `memory.current` for the cgroup. Inside many containers these appear directly under `/sys/fs/cgroup/`.

**Boundary:** some setups substitute a filtered `/proc/meminfo`, and some language runtimes (recent Java versions, for example) read cgroup limits themselves. Verify rather than assume either way.

#### Reading the counters

Start from a fresh group, or compare readings taken before and after, because the totals never reset on their own.

| `max` | `oom` | `oom_kill` | Reading |
| --- | --- | --- | --- |
| 0 | 0 | 0 | No sign of the limit or of an OOM kill; find another sender of `SIGKILL` |
| above 0 | 0 | 0 | Limit reached, reclaim coped |
| above 0 | above 0 | above 0 | Consistent with a kill caused by this limit; confirm in the kernel log |
| 0 | 0 | above 0 | Killed for a shortage elsewhere: a parent group's limit or the whole machine |

#### Boundary conditions

- **Parent limits apply.** A child set to `max` is still bound by every ancestor's `memory.max`.
- **The machine can run out first.** A group far below its own limit can still lose a process to the machine-wide OOM killer.
- **The victim may not be the requester.** The killer favours large memory users within the affected group.
- **One process or all.** By default individual processes are chosen. With `memory.oom.group` set to `1`, the group's processes are killed together.
- **A kill is not the only failure.** Some requests can return an "out of memory" error to the program instead.
- **Cache is charged to whoever brought it in first.** A file already cached by another group is not charged to yours, so repeat runs can show lower usage.
- **Counters vanish with the group.** Service managers and container tools often remove the group on exit. The kernel log is then your remaining evidence.

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Causal explanation  
> A colleague says: "The job exited with 137, so it ran out of memory. Double the limit." Explain what 137 does and does not show, and what you would read before changing anything.

> [!check]- Answer & Why  
> 137 shows, by convention, that the process ended on `SIGKILL` (a program could also choose to exit with that number). It does not show who sent it. A person running `kill -9`, or a service manager whose stop timeout expired after `SIGTERM`, produces the same code.
>
> Read `memory.events` for the group and the kernel log. Rising `oom` and `oom_kill` with a `Memory cgroup out of memory` line support a limit kill. All zeros point elsewhere, so raising the limit would change nothing. Even after a confirmed limit kill, check whether usage is a stable need or a leak: a leak reaches the doubled limit too.

> [!question] 2. Novel application  
> A service runs with `memory.max` = 512 MiB and no swap. It holds a steady 200 MiB of anonymous memory. Each upload is saved as a 100 MiB file in a tmpfs mounted at `/scratch` (size cap 2 GiB), and the files are never deleted.
>
> Predict when it dies. Name the reading that would expose the cause. Say whether doubling the limit fixes it.

> [!check]- Answer & Why  
> **It is killed during the fourth upload.** Three files give $200 + 300 = 500$ MiB, which fits. The fourth would need 600 MiB. The files look like ordinary files, but tmpfs has no disk copy, so without swap they cannot be reclaimed. The 2 GiB cap is irrelevant because the cgroup limit is reached first.
>
> **Reading:** `grep -E '^(anon|file|shmem) ' memory.stat`. A large `shmem` value (RAM used by tmpfs and shared memory) is the clue. It is counted inside `file`, so a large `file` value does not mean all of it can be discarded. Confirm the kill in `memory.events`.
>
> **Doubling only delays it.** At 1024 MiB, eight files fit and the ninth fails. Delete files after use, or store them on disk. Killing the process does not delete the files, so if the group and mount survive a restart, the next failure arrives sooner.

> [!question] 3. Transfer  
> A parent process runs four worker processes in one group. Users report failed requests, yet the service is still "running" and nothing reported exit code 137 for it. `memory.events` shows `oom_kill 3`. Explain, and state what you would check next.

> [!check]- Answer & Why  
> The OOM killer kills **processes**, not necessarily whole services. It chose workers, probably the largest memory users. The parent survived, so the service never exited and its status was never reported. The parent can see each worker's death by `SIGKILL`, and may be starting replacements.
>
> Next: check `max` and `oom` to learn whether this group's limit was the cause, read the kernel log for the victims' process IDs, and compare `memory.current` and `memory.stat` with `memory.max` over time. Monitoring only the parent's exit status would miss this failure.

### Retention Anchors

**Core primitives**

- `memory.max`: the hard ceiling.
- `memory.current`: everything charged now, including page cache.
- `memory.events`: cumulative proof of what happened at the limit.
- Exit code 137: $128 + 9$, meaning `SIGKILL`.

**Causal edges**

- Touching pages → charge to the cgroup → `memory.current` rises.
- Charge would exceed `memory.max` → reclaim.
- Reclaim falls short → cgroup OOM kill → `oom_kill` rises → status 137 from a shell.

**Boundary conditions**

- Predict from **unreclaimable** memory, not from total memory requested.
- Swap turns some kills into slowness.
- tmpfs data is file-like but not discardable.
- `/proc/meminfo` and `free` describe the machine, not your limit.
- 137 is a symptom; counters and the kernel log supply the cause.
