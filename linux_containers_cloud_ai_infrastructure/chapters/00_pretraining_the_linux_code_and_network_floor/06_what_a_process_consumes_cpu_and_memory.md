## What a Process Consumes: CPU and Memory

### Advance Organizer

You can already start, inspect, and stop processes. This unit asks **what a running process costs the machine**. It costs two things:

- **CPU time:** turns on a processor **core**, a unit that runs one thing at a time.
- **Memory:** space in **RAM**, the fast working storage that empties at power-off.

Production questions such as "why is it slow?" and "why did it die?" often start here. Later container limits build directly on these ideas.

**Refresher:** `/proc` is the kernel's live view of each process, presented as files you can read.

You will learn four ideas: CPU time-slicing, virtual versus resident memory, the page cache, and the OOM killer.

> [!question] Entry Prediction  
> Your lab VM has 2 cores and 4000 MB of RAM. Commit to an answer for each.
>
> 1. Four processes each run an endless calculation. What percentage of one core does each get?
> 2. A program reserves 1000 MB of memory but writes to only 500 MB. About how much RAM does that data occupy?
> 3. The machine reports only 200 MB of "free" memory. Is it in trouble?

> [!check]- Answer & Why
>
> 1. About **50%** each, because 2 cores' worth of time is split 4 ways.
> 2. About **500 MB**, because RAM is assigned when memory is first written, not when it is reserved.
> 3. **You cannot tell yet.** Linux uses spare RAM to hold copies of files and can take much of it back. You need the "available" figure.

---

### Intuition to Formalism 1: Sharing the CPU

#### Concrete: four busy loops

A **busy loop** is a loop that never waits for anything. Here `:` is a shell command that does nothing, and `&` runs a command in the background so your prompt returns.

In the lab VM, check the core count, then start four busy loops and one sleeper:

```bash
nproc                      # prints the number of cores; assume 2
for i in 1 2 3 4; do
  while :; do :; done &
done
sleep 1000 &
sleep 10
ps -o pid,%cpu,stat,comm --ppid $$     # children of this shell
```

Illustrative output:

```text
    PID %CPU STAT COMMAND
   2101 49.7 R    bash
   2102 49.9 R    bash
   2103 49.6 R    bash
   2104 49.8 R    bash
   2105  0.0 S    sleep
   2112  0.0 R+   ps
```

Stop the five jobs (`%1` means "background job 1"):

```bash
kill %1 %2 %3 %4 %5
```

In `%CPU`, 100 means one full core. `ps` reports CPU time used divided by time since the process started. State `R` means **runnable** (running or waiting for a core). State `S` means **sleeping** (waiting for something, such as a timer or input).

#### Representational: taking turns

The kernel's **scheduler** gives each runnable task a short turn, a few thousandths of a second, then switches. This is **time-slicing**. A simplified picture, with processes A to D:

| Turn | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Core 0 | A | C | A | C | A | C |
| Core 1 | B | D | B | D | B | D |

Each letter gets 3 of 6 turns on one core, so 50%. The sleeper gets no turns because it has nothing to do.

#### Abstract: the share rule

For $N$ runnable tasks of equal priority on $C$ cores:

$$
\text{share per task} = \min\left(1,\ \frac{C}{N}\right)\text{ of a core}
$$

`min` means "take the smaller value". A single line of execution cannot run on two cores at once, so its share never exceeds 1.

A **thread** is one line of execution inside a process. The scheduler actually shares time among threads. The processes above have one thread each.

#### Worked example

**Problem:** A 2-core machine runs 4 identical calculations. Each needs 10 seconds of CPU time. How long until they finish?

1. **Count runnable tasks:** $N = 4$. Only tasks that want the CPU compete.
2. **Find the share:** $\min(1, 2/4) = 0.5$. Two cores are split among four.
3. **Convert to elapsed time:** $10 / 0.5 = 20$ seconds. Each task advances half a CPU-second per real second.

#### Faded example

> [!question] Your turn  
> A 4-core machine has 10 runnable single-threaded tasks and 30 sleeping ones. Each runnable task needs 8 CPU-seconds.
>
> - Step 1: $N = 10$, because sleeping tasks do not compete.
> - Step 2: share = ____
> - Step 3: elapsed time = ____

> [!check]- Answer & Why  
> Share = $\min(1, 4/10) = 0.4$, or 40% of a core. Elapsed time = $8 / 0.4 = 20$ seconds. Using $N = 40$ would be wrong: sleeping tasks take no turns.

**Where the rule bends:**

- It is a long-run target. With 3 loops on 2 cores the ideal is 67% each, but you may see 100, 50, 50 for long stretches, because moving a task between cores has a cost.
- Priority settings change shares. The system can also divide CPU among *groups* of tasks first, for example among terminal sessions.
- Some "cores" reported by `nproc` are two hardware threads on one physical core, which together are slower than two separate cores.

---

### Intuition to Formalism 2: Reserved Versus Resident Memory

#### Concrete: reserve, then write

Save this Python program as `reserve.py`. You only need to read it, guided by the comments.

```python
import mmap, time
block = mmap.mmap(-1, 1_000_000_000, flags=mmap.MAP_PRIVATE)  # reserve about 1000 MB
time.sleep(30)                           # pause A: reserved, nothing written
for i in range(0, 500_000_000, 4096):    # walk the first half in 4096-byte steps
    block[i] = 1                         # write one byte in each step
time.sleep(60)                           # pause B: half has been written
```

Run it and look twice (`$!` is the PID of the last background command):

```bash
python3 reserve.py &
sleep 5
ps -o pid,vsz,rss,comm -p $!    # during pause A
sleep 40
ps -o pid,vsz,rss,comm -p $!    # during pause B
```

Illustrative values, in kilobytes (drop three digits for approximate MB):

| Moment | VSZ | RSS |
| --- | --- | --- |
| Pause A | 995,000 | 9,500 |
| Pause B | 995,000 | 498,000 |

`VSZ` did not change when the program wrote. `RSS` grew by about 500 MB. The same figures appear as `VmSize` and `VmRSS` in `/proc/PID/status`.

#### Representational: two views of one process

The kernel handles memory in fixed-size chunks called **pages**, commonly 4 KB. That is why writing one byte per 4096 was enough to make every page in the first half real.

```mermaid
flowchart LR
  subgraph V["Addresses the process reserved: 1000 MB"]
    W["First half: written"]
    U["Second half: never written"]
  end
  R["RAM pages assigned: about 500 MB"]
  N["No RAM assigned"]
  W -->|"first write assigns a page"| R
  U -.->|"reservation recorded only"| N
```

#### Abstract: the invariant

- **Virtual memory (VSZ)** is the total range of addresses the process has set up. It is a claim, not a measure of RAM.
- **Resident memory (RSS)** is the part occupying physical RAM *right now*.
- A newly reserved page normally gets RAM **on first use**.

The kernel may therefore promise more memory in total than the machine has. This is called **overcommit**.

#### Faded example

> [!question] Your turn  
> A process shows VSZ 2000 MB and RSS 40 MB. It then writes for the first time to 300 MB of memory it had already reserved. Predict the new VSZ and RSS, and give the reason for each.

> [!check]- Answer & Why  
> VSZ stays about **2000 MB** because no new addresses were reserved. RSS rises to about **340 MB** because each first write causes a page of RAM to be assigned.

**Where the model bends:**

- **Swap** is disk space where the kernel can park memory pages. A swapped-out page is in use but not resident, so RSS can *fall* without the program releasing anything.
- RSS includes pages shared between processes, such as common library code. Adding up every RSS can count those pages many times.

---

### Intuition to Formalism 3: The Page Cache

#### Concrete: create a file and watch "free"

```bash
free -m                                  # memory summary in megabytes
head -c 500000000 /dev/urandom > ~/big.bin   # write about 500 MB of random bytes
free -m
rm ~/big.bin
free -m
```

Illustrative, rounded results:

| Moment | total | used | free | buff/cache | available |
| --- | --- | --- | --- | --- | --- |
| Before | 4000 | 600 | 2900 | 500 | 3400 |
| File written | 4000 | 600 | **2400** | **1000** | 3400 |
| File removed | 4000 | 600 | 2900 | 500 | 3400 |

No program kept 500 MB, yet "free" fell. The kernel kept the file's contents in RAM. This store is the **page cache**.

#### Representational and abstract

| Category | Meaning |
| --- | --- |
| used | Memory that is not readily obtainable |
| free | RAM holding nothing at all |
| buff/cache | Mostly copies of file data |
| **available** | Estimate of what programs can obtain without swapping |

**Rule:** judge memory shortage by `available`, not `free`. Reading a file from RAM is much faster than reading it from disk, so idle RAM is put to work and handed back when needed.

Not all of `buff/cache` can be dropped at once. Changed data must be written to disk first, and files held only in memory (in a `tmpfs` filesystem) cannot simply be discarded. This is why `available` is smaller than `free + buff/cache` on many machines.

---

### Intuition to Formalism 4: When RAM Runs Out

#### Concrete: who dies?

A machine has 4000 MB of RAM and no swap. After the cache has been given up:

| Consumer | RAM held |
| --- | --- |
| Kernel and system programs | 500 MB |
| `database` | 2500 MB |
| `backup` | 600 MB |
| Unused | 400 MB |

`backup` now tries to write 800 MB of new memory.

1. **The first 400 MB succeed.** Unused pages exist. `backup` now holds 1000 MB.
2. **The next write finds no page.** There is no cache left to drop and no swap.
3. **The kernel runs the Out-Of-Memory (OOM) killer.** It scores processes, mainly by how much memory each holds.
4. **`database` is killed**, since 2500 exceeds 1000.

The process that *asked* for the last page is not necessarily the one that dies.

#### Representational: the decision path

```mermaid
flowchart TD
  A["Process writes to a page with no RAM yet"] --> B{"Unused RAM available?"}
  B -->|yes| C["Assign page and continue"]
  B -->|no| D{"Can memory be reclaimed by dropping cache or using swap?"}
  D -->|yes| C
  D -->|no| E["OOM killer picks the highest score"]
  E --> F["Victim gets SIGKILL and its memory is freed"]
```

#### Abstract rule

When the kernel needs a page and cannot reclaim one, it sends `SIGKILL` to a chosen victim. The choice depends on memory held, adjusted by a per-process setting in `/proc/PID/oom_score_adj`, from -1000 (never pick) to 1000 (pick first).

#### Faded example

> [!question] Your turn  
> In the scene above, `database` has `oom_score_adj` set to -500. Each point is worth one thousandth of RAM plus swap. `backup` has 0.
>
> - One point = $4000 / 1000 = 4$ MB
> - Adjusted score of `database`, in MB = ____
> - Victim = ____

> [!check]- Answer & Why  
> $2500 - (500 \times 4) = 500$. `backup` scores 1000, so **`backup` is killed**. The setting does not reduce what `database` uses. It only changes which process is sacrificed.

#### Lab experiment

Take a VM snapshot first, because the kill can hit something you did not intend.

```bash
tail /dev/zero            # tail keeps storing an endless "line" in memory
echo "status=$?"
sudo journalctl -k | grep -i "out of memory"
```

Expect `Killed`, `status=137`, and a kernel log line naming the victim. With swap, the VM may be sluggish for a while first; Ctrl+C stops the experiment.

Your system may behave differently. A memory-watching service such as `systemd-oomd` can act earlier, without that kernel log line. If `tail` instead reports that memory is exhausted, the kernel refused its request and the OOM killer did not run.

---

### First-Principles Mechanism & Misconceptions

All four ideas come from one design: **the kernel controls the hardware and hands it out as needed.** Cores are lent in short turns. RAM is assigned page by page on use. Spare RAM is filled with useful file copies. When the promises cannot be kept, something must be removed.

#### Misconception 1: "A large virtual figure means that much RAM is in use"

> [!question] Predict  
> Three processes each show VSZ 3000 MB on a 4000 MB machine. Must the machine be out of memory?

> [!check]- Answer & Why  
> **Refute:** No. The total of 9000 MB counts reserved addresses, many of which may never have been written.
>
> **Repair:** Look at each process's RSS and the machine's `available` figure. VSZ describes what a process has set up; RSS describes what it occupies now.

#### Misconception 2: "Low free memory means the machine is short of memory"

> [!question] Predict  
> `free -m` shows total 8000, free 150, buff/cache 6000, available 6100. Should you add RAM?

> [!check]- Answer & Why  
> **Refute:** Not on this evidence. About 6100 MB can still be obtained by programs.
>
> **Repair:** `free` counts only untouched RAM. A healthy, long-running machine often has little of it. Check `available`, swap activity, and any OOM kills.

---

### Contrasting Cases

| Observation | Looks like | Actually | Deciding clue |
| --- | --- | --- | --- |
| VSZ 20,000 MB, RSS 80 MB | Huge memory use | Small RAM use now | RSS |
| VSZ 900 MB, RSS 850 MB | Modest next to the row above | Much heavier RAM use | RSS |
| free 150 MB, available 3000 MB | Shortage | Spare RAM used as cache | available |
| free 150 MB, available 160 MB, swap full | Same "free" as above | Real shortage | available and swap |
| 2 cores, 200 sleeping processes | Overload | No CPU competition | State `S` |
| 2 cores, 6 busy loops | Only a few processes | Each gets about 33% | State `R` |
| One process at 300% CPU | A broken reading | Several threads on several cores | 100 means one core |

**Non-example of an OOM kill:** a script exits with status 137 after a colleague runs `kill -9` on it. The status is identical, but memory played no part. Status 137 says only that `SIGKILL` ended it ($128 + 9$). The kernel log is what identifies an OOM kill.

---

### Exit Check (Unassisted Production)

Answer each without scrolling up, then open the key.

> [!question] 1. Mechanism recall  
> A program reserves 1500 MB and its RSS barely moves. Explain why, and say what would make RSS grow.

> [!check]- Answer & Why  
> Reserving records that the addresses belong to the process but normally assigns no RAM. RSS grows as the program first uses the pages, because each first use (for example a write) causes a real page to be assigned.

> [!question] 2. Discrimination  
> Machine X: free 100, buff/cache 5000, available 5200. Machine Y: free 600, buff/cache 200, available 650. Both have 8000 MB of RAM. Which is closer to running out, and why?

> [!check]- Answer & Why  
> **Machine Y.** It can supply only about 650 MB more, while X can supply about 5200 MB. X has less "free" memory only because it is using spare RAM as cache.

> [!question] 3. Novel transfer  
> A 2-core machine runs a report job that normally takes 60 seconds alone and is pure calculation on one thread. Tonight 5 other busy single-threaded processes of equal priority run alongside it for the whole job. Predict its duration.

> [!check]- Answer & Why  
> $N = 6$, so its share is $2/6 = 1/3$ of a core. It needs 60 CPU-seconds, so it takes about $60 / (1/3) = 180$ seconds. The job is not doing more work; it is getting fewer turns.

> [!question] 4. Novel diagnosis  
> A nightly image-processing script vanished, and its parent recorded status 137. State two possible explanations and how you would tell them apart.

> [!check]- Answer & Why  
> Either the OOM killer chose it, or something else sent `SIGKILL` (a person, a script, or a monitoring tool). Search the kernel log around that time for an out-of-memory line naming its PID. If there is none, do not call it an OOM kill; investigate other senders. A user-space memory service would record its action in its own log.

> [!question] 5. Spiral link: processes, signals, exit status  
> Why can an OOM victim not save its work first, and what does its parent see?

> [!check]- Answer & Why  
> The kernel sends `SIGKILL`, which a process cannot catch, ignore, or delay with cleanup, unlike `SIGTERM`. Any shell cleanup trap in the victim does not run. A parent shell sees exit status 137. Programs whose data matters must therefore stay consistent even if stopped at any instant.

---

### Retention Anchors

**Primitives**

- **Runnable:** wants a core now. Sleeping tasks take no turns.
- **VSZ:** address range set up. **RSS:** RAM occupied now.
- **Page cache:** file data held in RAM.
- **OOM killer:** the kernel's last resort when it cannot obtain a page.

**Causal edges**

- More runnable tasks than cores → smaller share each → longer elapsed time.
- First use of a reserved page → RAM assigned → RSS rises.
- File reads and writes → page cache grows → `free` falls, while `available` may barely change.
- No reclaimable memory → OOM killer → `SIGKILL` → status 137.

**Refuted**

- "Big VSZ means big RAM use." Check RSS.
- "Low free means shortage." Check `available`.
- "Status 137 proves an OOM kill." Check the kernel log.
