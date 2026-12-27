## Read an RSS Growth Trace to an OOM Kill

### Advance Organizer

In chapter 1 you triaged a backend layer by layer using utilization, saturation and errors. For memory, "used compared with limit" is utilization, and a process killed for lack of memory is an error. This unit opens the memory layer.

The problem: a service grows, then dies. Three different causes can produce that growth, and each needs a different repair. You will learn to read a memory trace and the kernel's death notice, then say which cause is likely and what test would confirm it. The next unit asks which code holds the bytes.

Terms used throughout:

| Term | Plain meaning |
| --- | --- |
| **Kernel** | The core of the operating system, which controls physical RAM |
| **Page** | The unit in which the kernel manages memory (4 KiB on the test machine) |
| **Allocator** | The library code behind `malloc` and `free` (here glibc, the standard C library on many Linux systems) |
| **Heap** | The memory the allocator manages and cuts into the blocks you receive |

The measurements below come from small single-threaded C programs on x86-64 Linux 6.18 with glibc 2.39, default allocator settings and no swap (disk space where the kernel can park pages). Your numbers will differ somewhat.

> [!question] Entry Prediction  
> A program allocates 200,000 blocks of 1 KiB and writes to each. It then occupies about 201 MiB of RAM. Next it frees **every block except the last one allocated**. How much RAM does it occupy now?
>
> (a) about 3 MiB (b) about 100 MiB (c) about 201 MiB
>
> Commit to one, with a reason.

> [!check]- Answer & Why  
> **(c), about 201 MiB.** `free` returns a block to the *allocator*, which is not the same as returning RAM to the *kernel*. Here the one surviving block sits at the top end of the heap, and glibc's automatic shrinking only cuts from that end. In the same program, freeing all 200,000 blocks dropped it to 3 MiB.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a service that dies

`ingestd` accepts 10,000 requests per second, each held in a 4 KiB block, and completes only 8,000. Unfinished requests wait in a linked-list queue. It runs with a 64 MiB memory limit.

Its own once-per-second trace (`rss` in MiB):

```text
t=0  load=on  rss=40
t=1  load=on  rss=48
t=2  load=on  rss=56
t=3  load=on  rss=64
Killed            (exit status 137)
```

The kernel log:

```text
oom-kill:constraint=CONSTRAINT_MEMCG,...,task=ingestd,pid=3889,uid=0
Memory cgroup out of memory: Killed process 3889 (ingestd) total-vm:67980kB,
anon-rss:65280kB, file-rss:1624kB, shmem-rss:0kB, UID:0 pgtables:176kB oom_score_adj:0
```

#### Virtual versus resident memory

The trace and the log report two different sizes.

- **Virtual memory** (`VmSize`, `total-vm`) is the address space the process has been promised.
- **Resident memory** (`VmRSS`, RSS, "resident set size") is the part currently occupying physical RAM.

A promise costs almost no RAM. A page normally becomes resident when the program first touches it. Measured with one large block:

| Step | Virtual | Resident |
| --- | --- | --- |
| Program start | 4 MiB | 1 MiB |
| `malloc` 512 MiB, nothing written | 516 MiB | **1 MiB** |
| Write every byte | 516 MiB | **513 MiB** |
| `free` | 4 MiB | 1 MiB |

So on default Linux settings, `malloc` succeeding does not show that the RAM exists. The shortage tends to appear later, when pages are written.

#### OOM kill

An **OOM (out-of-memory) kill** is the kernel ending a process because memory is needed and cannot be reclaimed. It sends `SIGKILL`, a signal the program cannot catch, so no cleanup code runs.

A **cgroup** (control group) is a set of processes the kernel accounts for together. Containers use it to impose a memory limit. Reading the log above:

| Field | What it tells you |
| --- | --- |
| `CONSTRAINT_MEMCG`, `Memory cgroup` | A group's limit was hit, not necessarily the whole machine's RAM |
| `anon-rss:65280kB` | Resident memory not backed by a file (heap, stacks): 63.75 MiB, against a 64 MiB limit |
| `file-rss` | Resident pages backed by files, such as program code |
| `total-vm` | Virtual size. Do not compare it with the limit |

Exit status 137 means 128 + 9, where 9 is `SIGKILL`. Other things can send that signal, so confirm an OOM kill in the kernel log.

#### Representational: three places a byte can be

```mermaid
flowchart LR
    K["Kernel: owns physical RAM"] -- "pages become resident on first touch" --> A["Allocator: holds free blocks for reuse"]
    A -- "malloc" --> P["Program: blocks in use"]
    P -- "free" --> A
    A -. "only sometimes: hands pages back" .-> K
    P -- "last pointer lost" --> L["Unreachable block: never freed"]
```

A block is **reachable** if the program can still get to it by following pointers from a global or local variable. Otherwise it is **unreachable**: no code can ever free it correctly.

#### Abstract: the invariant

$$
\text{resident heap} \approx \text{blocks in use} + \text{freed memory whose pages are still resident}
$$

"Blocks in use" means allocated and not yet freed, whether reachable or not. This gives the three diagnoses:

| Diagnosis | Where the bytes are | Repair direction |
| --- | --- | --- |
| **Leak** | In use, unreachable | Add the missing `free` |
| **Retained growth** | In use, reachable, piling up | Bound or remove what holds them |
| **Allocator holding** | Freed, not handed back | Often none needed; size the limit for the peak |

---

### First-Principles Mechanism & Misconceptions

#### Why `free` often leaves RSS unchanged

Getting memory from the kernel and giving it back both cost work. A server frees and reallocates constantly, so the allocator keeps freed blocks and hands them out again.

In glibc's main heap, **automatic** shrinking works from the top end only. It happens when the contiguous free space there passes a threshold (128 KiB by default, and it can adjust itself upward). One live block at the top therefore keeps everything beneath it resident.

*(svg_diagram) Heap after the frees. Left is the bottom of the heap, right is the top.*

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" aria-label="(svg_diagram) Three heap states: a live top block pins freed space; a fully free heap shrinks; malloc_trim releases free pages but keeps addresses">  
<rect width="640" height="250" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="20" y="22">A. All freed except the top block: RSS 201 MiB, virtual 202 MiB</text>  
<rect x="20" y="32" width="560" height="30" fill="`#f4b183`" stroke="`#333333`" />  
<rect x="580" y="32" width="40" height="30" fill="`#2f5597`" stroke="`#333333`" />  
<text x="220" y="52">freed, but still resident</text>  
<text x="584" y="52" fill="`#ffffff`">live</text>  
<text x="20" y="97">B. Every block freed: heap shrinks from the top, RSS 3 MiB, virtual 4 MiB</text>  
<rect x="20" y="107" width="14" height="30" fill="`#f4b183`" stroke="`#333333`" />  
<rect x="34" y="107" width="586" height="30" fill="none" stroke="`#888888`" stroke-dasharray="5 4" />  
<text x="230" y="127">returned to the kernel</text>  
<text x="20" y="172">C. State A, then malloc_trim(0): RSS 3 MiB, virtual 202 MiB</text>  
<rect x="20" y="182" width="560" height="30" fill="`#ffffff`" stroke="`#333333`" stroke-dasharray="5 4" />  
<rect x="580" y="182" width="40" height="30" fill="`#2f5597`" stroke="`#333333`" />  
<text x="160" y="202">addresses kept, whole free pages released</text>  
<text x="584" y="202" fill="`#ffffff`">live</text>  
<text x="20" y="238">Block widths are schematic.</text>  
</g>  
</svg>

`malloc_trim(0)` explicitly asks glibc to release free memory, including whole free pages below the top. It makes a useful test: if RSS falls sharply, the allocator was holding that memory.

Boundary conditions:

- **Large blocks behave differently.** A sufficiently large request (starting at 128 KiB, a threshold glibc can raise as the program runs) gets its own separate region, which `free` returns at once. The 512 MiB block above did this.
- **Settings change the answer.** The test machine initially had the environment variable `MALLOC_TRIM_THRESHOLD_` set to 256 MiB. Freeing *every* block then left RSS at 201 MiB. Check the environment before interpreting a trace.
- **Other allocators and multithreaded programs** follow different release patterns. The three diagnoses still apply.

#### Misconception 1: "`free` immediately returns memory to the operating system"

> [!question] Predict  
> In state A, the program allocates the same 199,999 blocks again. Does RSS rise to about 400 MiB?

> [!check]- Answer & Why  
> **No. It stayed at 201 MiB** in the measured run.
>
> **Refute:** if `free` had given the memory away, RSS would have dropped after the frees. It did not.
>
> **Repair:** `free` makes memory reusable *by this process*. A later burst of the same shape fits into it. High RSS that does not climb on a repeat of the same work points to holding, not leaking.

#### Misconception 2: "Memory growth always means a missing `free`"

> [!question] Predict  
> `ingestd` eventually frees every request it completes. Can it still grow until it is killed?

> [!check]- Answer & Why  
> **Yes, and it did.**
>
> **Refute:** no `free` is missing. Each second 2,000 more requests arrive than finish, so the queue holds 2,000 more blocks, all reachable.
>
> **Repair:** growth means blocks are being created faster than they are released *to the kernel*. Lost pointers are only one reason.

---

### Contrasting Cases

Each program below does 6 seconds of load, then 6 idle seconds, twice.

*(svg_diagram) Measured RSS in MiB over 24 s. Shaded bands mark load.*

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" role="img" aria-label="(svg_diagram) Leak rises in a staircase; backlog rises then falls to near zero; allocator holding stays flat at 80">  
<rect width="640" height="390" fill="`#ffffff`" />  
<g fill="`#eeeeee`">  
<rect x="60" y="40" width="120" height="80" /><rect x="348" y="40" width="120" height="80" />  
<rect x="60" y="160" width="120" height="80" /><rect x="348" y="160" width="120" height="80" />  
<rect x="60" y="280" width="120" height="80" /><rect x="348" y="280" width="120" height="80" />  
</g>  
<g stroke="`#555555`" fill="none">  
<path d="M60 40 V120 H612" /><path d="M60 160 V240 H612" /><path d="M60 280 V360 H612" />  
</g>  
<g fill="none" stroke="`#1f4e9c`" stroke-width="2.5">  
<polyline points="60,115 84,111 108,107 132,103 156,99 180,95 204,95 324,95 348,91 372,87 396,84 420,80 444,76 468,72 612,72" />  
<polyline points="60,200 84,192 108,184 132,176 156,168 180,160 204,160 228,239 324,239 348,200 372,192 396,184 420,176 444,168 468,160 492,160 516,239 612,239" />  
<polyline points="60,280 612,280" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="60" y="30">Staircase: leak (and, identically, a never-emptied cache)</text>  
<text x="60" y="150">Rise and drain: request backlog</text>  
<text x="60" y="270">Flat high-water mark: allocator holding</text>  
<text x="28" y="45">80</text><text x="36" y="124">0</text>  
<text x="28" y="165">80</text><text x="36" y="244">0</text>  
<text x="28" y="285">80</text><text x="36" y="364">0</text>  
<text x="56" y="378">0 s</text><text x="340" y="378">12 s</text><text x="592" y="378">23 s</text>  
</g>  
</svg>

To see *where* the bytes are, glibc's `mallinfo2()` reports in-use bytes (`uordblks`, plus `hblkhd` for separately mapped large blocks) and free bytes it holds (`fordblks`). Readings at the end of each run's second load period or later:

| Case | What the code does | In use | Idle behaviour | Diagnosis |
| --- | --- | --- | --- | --- |
| A | 1 request in 10 takes an error path that drops the pointer | 47 MiB | Stays | Leak |
| B | Keeps 1 result in 10 in a list and never removes any | 47 MiB | Stays | Retained growth |
| C | Queues 10,000/s, completes 8,000/s | 47 MiB peak, then 0 | Drains | Retained growth |
| D | Has 20,000 requests in flight, frees them all, keeps one later record | about 0 | RSS stays 80 MiB | Allocator holding |
| Non-example | `malloc` 512 MiB, never writes it | n/a | RSS 1 MiB | **No resident bloat**: virtual only |

In D, `free-held` was 78 MiB. After `malloc_trim(0)`, RSS fell to 1 MiB while `free-held` still read 78 MiB. That counter includes free space whose pages have already been released, so read it together with RSS.

#### A and B look identical

Their RSS traces matched sample for sample. Only reachability separates them. Valgrind is a tool that runs a program and, at exit, sorts unfreed blocks by whether pointers to them survive. Here is a small demonstration that keeps 100 blocks and drops 10:

```c
static char *keep[100];
int main(void){
  for (int i = 0; i < 100; i++) { keep[i] = malloc(4096); memset(keep[i], 1, 4096); }
  for (int i = 0; i < 10; i++)  { char *lost = malloc(4096); memset(lost, 1, 4096); }
}
```

```text
$ valgrind --leak-check=full ./l
   definitely lost: 40,960 bytes in 10 blocks
   still reachable: 409,600 bytes in 100 blocks
```

"Definitely lost" is the leak. "Still reachable" is not automatically healthy or harmful. It becomes retained growth when it **scales with the amount of work done**, so run a reproduction at two request counts and compare. The program must exit normally, because a `SIGKILL` leaves no report.

#### Decision path

```mermaid
flowchart TD
    O["OOM log: confirm the kill, the limit and anon-rss"] --> Q1{"Do in-use bytes grow along with RSS?"}
    Q1 -- "No: RSS high, in-use low, free-held high" --> H["Allocator holding"]
    Q1 -- "Yes" --> Q2{"Do in-use bytes fall when load stops?"}
    Q2 -- "Yes" --> B["Retained growth: backlog"]
    Q2 -- "No" --> Q3{"What grows with request count in a reproduction?"}
    Q3 -- "definitely lost" --> L["Leak"]
    Q3 -- "still reachable" --> C["Retained growth: never removed"]
```

If RSS grows while neither counter explains it, look for memory that did not come from `malloc`, such as thread stacks or regions the program mapped itself.

#### Worked example: diagnose `ingestd`

**Step 1. Read the death notice.** `Memory cgroup` with `anon-rss` of 63.75 MiB against a 64 MiB limit: the group limit was reached, mostly by this process's own memory. *Why first:* it confirms that memory killed the process. It says nothing about which of the three causes applies.

**Step 2. Read the slope.** RSS climbs 8 MiB per second under load.

**Step 3. Compare it with offered and completed rates.**

$$
(10{,}000 - 8{,}000)\ \text{requests/s} \times 4\ \text{KiB} \approx 7.8\ \text{MiB/s}
$$

*Why:* a matching number turns "the queue is growing" from a guess into a specific hypothesis.

**Step 4. Split in-use from held.**

```text
t=0  rss=40  inuse= 7  freeheld=31  depth=2000
t=1  rss=48  inuse=15  freeheld=31  depth=4000
t=2  rss=56  inuse=23  freeheld=31  depth=6000
t=3  rss=64  inuse=31  freeheld=31  depth=8000
```

`depth` is the program's count of queued requests. The growth is all in `inuse`. The steady 31 MiB is memory from each second's 8,000 completed requests, held and reused. *Why:* one trace can contain both held memory and real growth, so ask which part has the slope.

**Step 5. Run a confirming experiment: stop the load.** In the 24-second run (case C, no limit), `depth` went to 0, `inuse` to 0 and RSS to 1 MiB within two seconds. *Why:* leaked blocks could not drain. This eliminates the rival hypothesis.

**Diagnosis:** retained growth from a backlog. A higher limit only delays death: at 128 MiB, $(128 - 40)/7.8 \approx 11$ seconds after the first sample. The repair must restrict how much can wait, which a later chapter builds.

#### Faded example: `sessiond`

These numbers are illustrative, not measured. The limit is 256 MiB.

```text
minute    0    1    2    3    4    5    6
load      on   on   on   off  off  on   on
rss MiB   60   90  120  120  120  150  180
in use    40   70  100  100  100  130  160

Memory cgroup out of memory: Killed process 812 (sessiond) ... anon-rss:261000kB ...
```

Reproduction under Valgrind: 1,000 requests give 0 bytes definitely lost and 4 MB still reachable; 10,000 requests give 0 bytes definitely lost and 40 MB still reachable.

Step 1 is done for you: `anon-rss` is about 255 MiB against a 256 MiB limit, so the group limit was reached.

> [!question] Complete steps 2 to 4  
> 2. Is the allocator holding the growth? Cite one reading.  
> 3. Leak or retained growth? Cite the readings.  
> 4. From minute 6, how many more minutes of load until the limit?

> [!check]- Answer & Why  
> 2. **No.** In-use bytes rise by the same 30 MiB per loaded minute as RSS. Held memory would show as high RSS without matching in-use growth.  
> 3. **Retained growth.** Nothing is definitely lost, while reachable bytes scale tenfold with tenfold requests. Flat idle periods do not prove a leak: nothing removes these entries, so idle time cannot drain them.  
> 4. $(256 - 180)/30 \approx 2.5$ minutes of load. Idle minutes do not count, because RSS is flat then.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: why can a process have 516 MiB virtual and 1 MiB resident? And why can it free nearly everything yet stay at 201 MiB resident?

> [!check]- Answer & Why  
> Virtual size counts promised addresses, while pages normally take RAM only when touched. After `free`, the allocator keeps memory for reuse, and glibc's automatic shrink cuts only free space at the top of the heap, so one live block there can pin the rest.

> [!question] 2. Discrimination  
> A handler contains the code below. One request in 50 is invalid. Predict the RSS and in-use traces during load and idle, name the diagnosis, and say what Valgrind would report.
>
> 
>
```c
char *buf = malloc(8192);
ssize_t n = read(fd, buf, 8192);
if (n <= 0 || !valid(buf, n)) return -1;
process(buf, n);
free(buf);
return 0;
```

> [!check]- Answer & Why  
> **Leak.** The early return drops the only pointer to `buf`. In-use bytes rise with the number of invalid requests and stay flat when idle. RSS follows in a rising staircase, possibly more slowly than in-use bytes: only touched pages are resident, and `read` may fill only part of the buffer. Valgrind reports "definitely lost", growing with the request count.

> [!question] 3. Novel transfer  
> A report service sits at 90 MiB. A nightly job pushes RSS to 900 MiB. It stays there all day, with 40 MiB in use. The next night RSS peaks at 900 MiB again. The limit is 1 GiB. A colleague says, "We have an 810 MiB leak." Judge this, propose one experiment, and name the remaining risk.

> [!check]- Answer & Why  
> **Not supported.** In-use bytes are low, and a second identical job did not raise the peak, so freed memory is being held and reused. To test this, call `malloc_trim(0)` after the job on a test copy. A sharp RSS drop confirms it.
>
> The risk is headroom: the peak leaves about 124 MiB. A larger job, or two overlapping jobs, could reach the limit even with no leak. Releasing memory *after* the job does not lower the peak *during* it.

> [!question] 4. Spiral link: symptom and root cause  
> Two services die with nearly identical OOM log lines. Can they share a repair? Then use the latency ladder: if swap were enabled and busy pages were pushed to an SSD, what would change?

> [!check]- Answer & Why  
> **Not necessarily.** The OOM kill is the symptom. The log gives the victim, limit and size, but not whether the bytes were leaked, queued or held.
>
> With swap, the process might survive longer but run far slower. A DRAM access is on the order of 100 ns and an SSD read on the order of 100 µs, roughly a thousand times longer. A visible crash could become a latency problem.

---

### Retention Anchors

**Primitives**

- **Virtual** memory is promised addresses. **Resident** memory is pages occupying RAM.
- **Leak:** unfreed and unreachable.
- **Retained growth:** unfreed, reachable and accumulating.
- **Allocator holding:** freed but not handed back to the kernel.
- **OOM kill:** the kernel ends a process with `SIGKILL` when memory cannot be reclaimed within a limit or on the machine.

**Causal edges**

- First touch → page becomes resident.
- `free` → reusable by the process; RSS may not change.
- Offered rate above completed rate → queue grows → RSS grows → OOM kill if it continues.

**Reading order**

- Log line → is it an OOM kill, and against which limit?
- In-use versus RSS → held or not?
- Stop the load → does it drain?
- Reachability on a reproduction → lost or retained?

**Refuted**

- ~~Growth always means a missing `free`.~~
- ~~`free` immediately returns memory to the operating system.~~

Sources: [mallopt(3)](https://man7.org/linux/man-pages/man3/mallopt.3.html), [malloc_trim(3)](https://man7.org/linux/man-pages/man3/malloc_trim.3.html), [Linux cgroup v2 documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html) (on current cgroup v2 systems the limit is `memory.max` and kills are counted in `memory.events`; the test run here used the older v1 interface).
