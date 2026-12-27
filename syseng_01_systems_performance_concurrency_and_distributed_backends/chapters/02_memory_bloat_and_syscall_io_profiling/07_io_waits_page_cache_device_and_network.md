## I/O Waits: Page Cache, Device and Network

### Advance Organizer

**Where this fits.** You can already list the system calls (**syscalls**: requests your program makes to the operating system's core, the **kernel**) that a service makes, and time them. This unit explains *why* the same call can take 2 µs once and 4 ms the next time.

**The problem it solves.** A backend has slow requests, but its CPU profile looks harmless. You need to say whether the thread was copying bytes from memory, waiting for a storage device, or waiting for another machine.

Three refreshers:

- **Latency ladder (ch00.it03):** memory (DRAM) answers in about 100 ns, a solid-state drive in tens to hundreds of µs, and a spinning disk in several ms.
- **Off-CPU time (ch01.it06):** time when a thread is not running on any CPU, which a CPU profile cannot see.
- **Syscall tracing (ch02.it05):** `strace -T` records each syscall a process makes and how long it took.

---

> [!question] Entry Prediction  
> A test program reads 10,000 random 4 KiB records from an 8 GB file on a freshly booted machine with plenty of free RAM. It then reads **the same records again**.
>
> - Pass 1 averages 90 µs per read.
> - Pass 2 averages 2 µs per read.
>
> It then does a `write()` of 4 KiB, which returns in 4 µs.
>
> Commit to answers: (a) What does pass 2 tell you about the disk? (b) Has the written data reached the disk?

> [!check]- Answer & Why  
> **(a) Almost nothing.** Pass 1 had to fetch the records from the disk, and the kernel kept copies in RAM. Pass 2 was served from those copies. It measured memory and syscall overhead.
>
> **(b) You cannot assume so.** An ordinary `write()` returns once the kernel has its own copy in RAM. The disk write usually happens later.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete slow trace

`recordd` is a small server. For each request it receives a key over the network, reads one record from a file on an NVMe drive (a fast kind of solid-state drive), and sends the record back. Here `pread` means "read at this position in the file."

```text
14:02:11.100012 recvfrom(9, ..., 64, ...)          = 64   <0.041870>
14:02:11.141950 pread64(5, ..., 4096, 1052672000)  = 4096 <0.000006>
14:02:11.141990 sendto(9, ..., 4096, ...)          = 4096 <0.000011>
14:02:11.142020 recvfrom(9, ..., 64, ...)          = 64   <0.000840>
14:02:11.142900 pread64(5, ..., 4096, 7340032000)  = 4096 <0.004210>
14:02:11.147150 sendto(9, ..., 4096, ...)          = 4096 <0.000012>
```

The number in `<...>` is the call's duration in seconds.

| Line | Duration | What the thread was doing |
| --- | --- | --- |
| First `recvfrom` | 41.9 ms | Waiting for the client to send something. There was no work yet. |
| First `pread64` | 6 µs | Copying a record that was already in RAM. |
| Second `pread64` | 4.2 ms | Waiting for the drive. |

The two `pread64` calls have the same code and size, yet differ by about 700 times. The difference is **where the data was** when the call started. A lone read on this kind of drive usually takes around 100 µs or less, so 4.2 ms also suggests the request waited behind others. That is a hypothesis to confirm, not something this trace proves.

`strace` adds its own delay to every call and can slow a busy service a great deal. Trace briefly, and do not read the small durations as exact.

#### Step 2: The picture

The kernel manages memory in fixed blocks called **pages** (commonly 4 KiB). The **page cache** is the set of pages in RAM that hold copies of file data.

- A **page-cache hit** means every page the read needs is already there.
- A **page-cache miss** means at least one is absent and must be fetched from the device.

```mermaid
flowchart TD
    R["Thread calls pread()"] --> Q{"Needed pages in<br/>the page cache?"}
    Q -- "Yes: HIT" --> C["Copy bytes into your buffer<br/>(no device wait)"]
    Q -- "No: MISS" --> S["Kernel sends a device request<br/>and puts the thread to sleep"]
    S --> W["Request waits its turn<br/>in the device queue"]
    W --> D["Device serves it;<br/>data lands in the page cache"]
    D --> K["Thread is woken and<br/>gets a CPU again"]
    K --> C
    C --> X["pread() returns"]
```

Writing takes a different path. A **dirty page** is a cached page that is newer than the copy on the device. Sending dirty pages to the device is called **writeback**.

```mermaid
flowchart TD
    A["Thread calls write()"] --> B["Kernel copies bytes into cached page<br/>and marks it dirty"]
    B --> C["write() returns"]
    B -. "later, by kernel threads" .-> E["Writeback sends dirty page to device"]
    F["Thread calls fdatasync()"] --> G["Thread sleeps until the file's data<br/>is on stable storage"]
    G --> H["fdatasync() returns"]
```

**Stable storage** means storage that keeps data through a power cut. `fdatasync()` is the call that says "do not return until this file's data is there." (`fsync()` does the same and also flushes more of the file's bookkeeping information.)

#### Step 3: The abstract rule

A syscall's duration splits into time running and time asleep or waiting:

$$
T_{\text{syscall}} = T_{\text{on-CPU}} + T_{\text{off-CPU}}
$$

For a read that misses, approximately:

$$
T_{\text{miss}} \approx T_{\text{on-CPU}} + T_{\text{queue}} + T_{\text{service}}
$$

Here $T_{\text{queue}}$ is time waiting for the device to start on your request, and $T_{\text{service}}$ is time the device spends doing it.

> **The rule:** a call waits for whatever it must have before it can keep its promise.

| Call | Promise on return | May have to wait for |
| --- | --- | --- |
| `read` / `pread` on a file | The data is in your buffer | The device, on a miss |
| `write` on a file | The kernel has taken the bytes | Usually only a memory copy |
| `fdatasync` | The data is on stable storage | The device |
| `recv` on a socket | Some bytes are in your buffer | The network and the other program |
| `send` on a socket | The kernel has taken the bytes | Free space in the kernel's send buffer |

---

### First-Principles Mechanism & Misconceptions

#### Why I/O wait is off-CPU time

A device is thousands of times slower than the CPU. Having a CPU spin while it waits would waste it, so on a miss the kernel puts the thread to sleep and runs something else. When the device finishes, the kernel wakes the thread.

So **I/O wait is off-CPU time**. In an off-CPU profile, the stack of the sleeping thread tells you what it was waiting for. These are abridged Linux kernel function names, which vary between versions:

| Frames near the end of the stack | Meaning |
| --- | --- |
| `pread64 … filemap_read … io_schedule` | Read missed; waiting for the device |
| `fdatasync … io_schedule` or `… jbd2_log_wait_commit` | Waiting for data or file-system records to reach the device |
| `recvfrom … tcp_recvmsg … sk_wait_data` | Waiting for bytes from the network |

A hit leaves **no** sleeping stack for the device. Its cost is on-CPU, mostly syscall entry and copying.

Do not confuse this with the `%iowait` column in tools such as `top`. That column counts time a CPU was *idle* while disk I/O was outstanding. It can read low while many threads are stuck on the disk, because the CPUs are busy with other threads.

#### Device queueing

A device can work on only a limited number of requests at once. The rest wait. This is **device queueing**.

Take a simplified device that serves one request at a time, 100 µs each. Four requests arrive together:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 255" width="100%" role="img" aria-label="Four requests arrive together at a one-at-a-time device; each waits for those ahead, finishing at 100, 200, 300 and 400 microseconds.">  
<title>Device queue timeline (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="10" y="20" font-weight="bold">Device queue, one request at a time (svg_diagram)</text>  
<text x="40" y="62">Req 1</text>  
<text x="40" y="97">Req 2</text>  
<text x="40" y="132">Req 3</text>  
<text x="40" y="167">Req 4</text>  
<rect x="110" y="45" width="120" height="24" fill="`#3b82c4`" />  
<rect x="110" y="80" width="120" height="24" fill="none" stroke="#888" stroke-dasharray="5 4" />  
<rect x="230" y="80" width="120" height="24" fill="`#3b82c4`" />  
<rect x="110" y="115" width="240" height="24" fill="none" stroke="#888" stroke-dasharray="5 4" />  
<rect x="350" y="115" width="120" height="24" fill="`#3b82c4`" />  
<rect x="110" y="150" width="360" height="24" fill="none" stroke="#888" stroke-dasharray="5 4" />  
<rect x="470" y="150" width="120" height="24" fill="`#3b82c4`" />  
<text x="236" y="62">100 µs</text>  
<text x="356" y="97">200 µs</text>  
<text x="476" y="132">300 µs</text>  
<text x="596" y="167">400 µs</text>  
<line x1="110" y1="190" x2="590" y2="190" stroke="#888" />  
<path d="M110 186v8M230 186v8M350 186v8M470 186v8M590 186v8" stroke="#888" fill="none" />  
<text x="106" y="210">0</text>  
<text x="218" y="210">100</text>  
<text x="338" y="210">200</text>  
<text x="458" y="210">300</text>  
<text x="565" y="210">400 µs</text>  
<rect x="110" y="227" width="20" height="14" fill="`#3b82c4`" />  
<text x="138" y="239">being served</text>  
<rect x="260" y="227" width="20" height="14" fill="none" stroke="#888" stroke-dasharray="5 4" />  
<text x="288" y="239">waiting in queue</text>  
</g>  
</svg>

Every request needs 100 µs of service, but the average time observed is $(100+200+300+400)/4 = 250$ µs. The caller's syscall duration includes the dashed part.

Real NVMe drives serve many requests in parallel, so queueing starts at a higher load. The principle holds: once a device is saturated, adding threads that issue reads mostly lengthens the queue instead of raising the completed rate.

#### Misconception 1: "A fast repeated read proves the disk is fast"

> [!question] Predict  
> You restart `recordd` (the process, not the machine) and rerun a benchmark that reads the same records as before. It is fast from the first request. Did the restart prove the disk performs well from a cold start?

> [!check]- Answer & Why  
> **Refute:** No. The page cache belongs to the kernel, not to your process, so it normally survives a process restart. The "cold" run may have been entirely hits.
>
> **Repair:** Before interpreting a read timing, find out whether the device was involved.
>
> - `fincore records.db` shows how much of the file is cached.
> - `iostat -x 1` shows whether reads are reaching the device (`r/s`, reads per second).
> - On a test machine only, `sync; echo 3 | sudo tee /proc/sys/vm/drop_caches` empties clean cached data, so you can measure real misses.

You can reproduce the effect yourself. Create a test file on a real disk, not a RAM-backed file system such as `tmpfs`:

```bash
dd if=/dev/urandom of=big.bin bs=1M count=2048 && sync
```

```c
#define _POSIX_C_SOURCE 200809L
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <unistd.h>

static double pass(int fd, off_t blocks) {
    char buf[4096];
    struct timespec a, b;
    srand(1);                              /* same offsets every pass */
    clock_gettime(CLOCK_MONOTONIC, &a);
    for (int i = 0; i < 10000; i++) {
        off_t off = (off_t)(rand() % blocks) * 4096;
        if (pread(fd, buf, sizeof buf, off) != (ssize_t)sizeof buf) {
            perror("pread"); exit(1);
        }
    }
    clock_gettime(CLOCK_MONOTONIC, &b);
    return ((b.tv_sec - a.tv_sec) * 1e6 + (b.tv_nsec - a.tv_nsec) / 1e3) / 10000;
}

int main(int argc, char **argv) {
    if (argc != 2) return 2;
    int fd = open(argv[1], O_RDONLY);
    if (fd < 0) { perror("open"); return 1; }
    off_t blocks = lseek(fd, 0, SEEK_END) / 4096;
    if (blocks == 0) return 1;
    posix_fadvise(fd, 0, 0, POSIX_FADV_DONTNEED); /* ask to drop clean pages */
    posix_fadvise(fd, 0, 0, POSIX_FADV_RANDOM);   /* ask for no read-ahead */
    printf("pass 1: %.1f us/read\n", pass(fd, blocks));
    printf("pass 2: %.1f us/read\n", pass(fd, blocks));
}
```

Your numbers depend on the hardware. A virtual machine may also cache data on the host, which can make pass 1 look faster than the physical device.

#### Misconception 2: "`write()` latency shows how long the disk takes"

> [!question] Predict  
> A trace shows `write(4, ..., 4096) = 4096 <0.000005>`. A teammate concludes: "Our disk persists 4 KiB in 5 µs." What would you expect if the machine lost power one millisecond later?

> [!check]- Answer & Why  
> **Refute:** The data may be gone. The 5 µs covered a copy from your buffer into the page cache. Writeback may not have started.
>
> **Repair:** Time `fdatasync()` after the `write()` if you need to know the cost of getting data onto stable storage.
>
> A `write()` *can* be slow: if too much dirty data piles up, the kernel pauses writers until writeback catches up. Even then, the duration is not the time for *your* bytes to reach the device.

The same caution applies to sockets. A fast `send()` means your kernel accepted the bytes. It does not mean the other machine received them, and it certainly does not mean the other program processed them before crashing.

#### Boundary conditions

- **Read-ahead:** when reads are sequential, the kernel fetches pages before you ask. A first pass can then be mostly hits.
- **Memory-mapped files:** with `mmap`, a file appears as ordinary memory. A miss happens as a **page fault** (the CPU traps into the kernel when you touch an absent page). There is no `read` call, so `strace` shows nothing, but an off-CPU profile can still show the wait.
- **Direct I/O:** files opened with the `O_DIRECT` flag bypass the page cache in the usual case, so repeated reads go to the device again.

---

### Worked Example: A memory change that looks like a slow disk

**Symptom.** After a release, `recordd`'s 99th-percentile (p99) latency rose from 3 ms to 25 ms. Each request reads 20 records. The service has 16 threads and runs in a container (an isolated group of processes) limited to 8 GiB of memory. The frequently requested data is 4 GiB of the file.

**Step 1: Check the CPU profile.** It looks the same as before the release.  
*Why:* a CPU profile only samples running threads, so the next place to look is off-CPU time.

**Step 2: Trace the syscalls.**

```text
pread64(5</data/records.db>, ..., 4096, 812646400)  = 4096 <0.000007>
pread64(5</data/records.db>, ..., 4096, 3221225472) = 4096 <0.000790>
```

About half of the `pread64` calls are in each group.  
*Why:* two separate groups of durations suggest two paths through the kernel, namely hits and misses. An average would hide this.

**Step 3: Record off-CPU stacks for 30 seconds** with `offcputime-bpfcc -f -p PID 30`. The values are microseconds, summed over all threads.

```text
recordd;worker;…;sys_recvfrom;tcp_recvmsg;sk_wait_data;…           230400000
recordd;handle_get;…;sys_pread64;filemap_read;…;io_schedule        201600000
```

The 16 threads had $16 \times 30 = 480$ thread-seconds in total. Waiting in `recvfrom` took 48% and waiting in `pread64` took 42%.  
*Why the larger stack is not the problem:* here `recvfrom` is where an idle thread waits for its **next** request. The `pread64` wait happens **inside** a request, so it adds to latency.

**Step 4: Ask the device.** `iostat -x 1` reports:

| Field | Meaning | Before | After |
| --- | --- | --- | --- |
| `r/s` | Reads reaching the device per second | about 0 | 8,400 |
| `r_await` | Mean ms per read, queue plus service | not meaningful | 0.80 |
| `aqu-sz` | Mean number of requests outstanding | about 0 | 6.7 |

*Why:* 0.80 ms is well above this drive's lone-read time, so requests are queueing. As a cross-check, $201.6 / 30 \approx 6.7$ threads were waiting on the disk at any moment, which matches `aqu-sz`.

Do not rely on the `%util` column here. It reports how often *at least one* request was outstanding, so a parallel drive can show 100% while it still has spare capacity.

**Step 5: Explain why there are more misses.** The container's memory statistics (`memory.stat`) show:

| Memory use | Before | After |
| --- | --- | --- |
| `anon` (the program's own heap and stacks) | 2 GiB | 6 GiB |
| `file` (page cache) | 4 GiB | 2 GiB |

The release added an in-process object cache. It took memory that the page cache had been using.  
*Why this matters:* page cache counts against the container's limit. With only 2 of the 4 GiB cached, and assuming requests are spread evenly, about half of reads miss.

**Step 6: State the rivals.**

- "The drive got slower" predicts a similar `r/s` with a higher `r_await`. Instead, `r/s` went from about 0 to 8,400.
- "The new code burns more CPU" predicts a changed CPU profile. It did not change.

**Step 7: Confirm.** Give the object cache a fixed capacity so `anon` returns to about 2 GiB. The hypothesis predicts that `file` grows back toward 4 GiB, `r/s` falls toward zero, the `io_schedule` stack nearly vanishes, and p99 recovers. Compare before and after under the same offered load. If these do not happen, the hypothesis is wrong or incomplete.

The chain is: **memory growth → smaller page cache → more misses → queueing → slow requests**.

---

### Faded Example: The slow acknowledgement

A ledger service appends each record to a log file and then replies `OK`. One thread's trace for a typical request:

```text
recvfrom(9, ..., 128, ...)  = 128 <0.000350>
write(4, ..., 128)          = 128 <0.000005>
fdatasync(4)                = 0   <0.006200>
sendto(9, "OK", 2, ...)     = 2   <0.000009>
```

> [!question] Step A  
> After the request arrives, which call dominates, and what is it waiting for?

> [!check]- Answer & Why  
> `fdatasync`, at 6.2 of about 6.21 ms. It waits for the appended data, and the file information needed to read it back, to reach stable storage. That duration can include queueing and file-system work as well as device service.

> [!question] Step B  
> What should the off-CPU profile show for `write` and for `fdatasync`?

> [!check]- Answer & Why  
> Normally no significant sleeping stack under `write`, since it only copies into the page cache. Under `fdatasync`, a sleeping stack such as `io_schedule` or `jbd2_log_wait_commit`, carrying most of the waiting time within a request.

> [!question] Step C  
> A teammate wants to spend a week making the `write` path faster. Estimate the best possible gain.

> [!check]- Answer & Why  
> Even if `write` took zero time, the request would save 5 µs out of about 6,214 µs, under 0.1%. This is Amdahl's limit: the improved fraction is tiny. The wait is in `fdatasync`.

> [!question] Step D  
> Another teammate suggests deleting `fdatasync` because latency would fall by about 6 ms. What changes besides speed?

> [!check]- Answer & Why  
> The meaning of `OK` changes. The service would acknowledge records that exist only in RAM, and a power cut or kernel crash could lose them. A process crash alone would not discard the page cache, but a machine failure can. The latency is the price of the promise.

---

### Contrasting Cases

| Case | Syscall duration | Off-CPU stack | Device reads or writes now? |
| --- | --- | --- | --- |
| Random `pread`, cached | A few µs or less | None for I/O | No |
| Random `pread`, not cached, idle NVMe | Tens to hundreds of µs | Read path to `io_schedule` | Yes |
| Sequential first read with read-ahead | Mostly short, some long | Occasional | Yes, often ahead of your calls |
| Buffered `write` | Usually a few µs | Usually none | Usually later |
| `fdatasync` after writes | Often ms; varies widely by drive | Sync path | Yes |
| `recv` with no data yet | As long as the sender takes | Socket wait | No disk involved |
| `recv` with data already buffered | A few µs | None | No |

The last row works like a cache hit: the bytes arrived before you asked. A fast `recv` therefore does not show that the network is fast.

**Non-example 1: slow, but not I/O wait.** One `pread` of 256 MiB that is fully cached can take tens of milliseconds. The thread is **on-CPU** copying bytes, so the time appears in the CPU profile.

**Non-example 2: off-CPU, but not I/O wait.** A thread sleeping on a mutex, or ready to run but waiting for a free CPU, is off-CPU too. Read the stack and thread state before naming the cause.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain, step by step, why a missed read appears in an off-CPU profile but a cached read does not.

> [!check]- Answer & Why  
> On a miss, the data is not in RAM, so the kernel sends a request to the device and puts the thread to sleep. The request may queue and is then served. The thread is woken and copies the data. The sleep is off-CPU time. A hit only needs a copy the thread can perform immediately, so it has no device wait to record.

> [!question] 2. Discrimination  
> Classify each, and name one piece of evidence that would support your answer.
>
> - (i) `pread` takes 30 ms; the CPU profile shows a wide memory-copy frame under it.
> - (ii) `pread` takes 8 ms; the thread's stack ends in `io_schedule`.
> - (iii) `recvfrom` takes 2 s between requests on a quiet server.

> [!check]- Answer & Why
>
> - (i) A large copy on-CPU, probably from the cache. Support: a large read size and no device reads in `iostat`. A wide copy frame alone does not exclude some misses, so check both.
> - (ii) A miss waiting on the device. Support: device reads in `iostat`; an `r_await` far above the drive's lone-read time would indicate queueing.
> - (iii) Idle waiting for work. Support: the low offered rate. Its long duration is not part of any request's processing.

> [!question] 3. Novel transfer  
> Every night a backup job reads a 200 GB archive on the same 16 GB machine as your database. For some time after the job ends, the database's p99 is high. CPU use is normal. Propose a mechanism and two observations that would test it.

> [!check]- Answer & Why  
> **Hypothesis:** the backup's data displaced the database's frequently used pages from the page cache. After the job ends, the database misses until those pages are read in again.
>
> **Tests:** (1) `fincore` on the database files shows less cached data after the backup than before. (2) `iostat` shows database-time reads rising and then falling as latency recovers. Off-CPU stacks under the database's reads should follow the same pattern.
>
> Linux tries to protect frequently used pages from one-off scans, so displacement is something to measure, not assume. If cached amounts are unchanged, look for another cause.

> [!question] 4. Spiral link  
> A request makes 20 independent reads, each with a 99% hit rate. What fraction of requests wait for the device at least once? Use the latency ladder and off-CPU ideas to explain why a "99% hit rate" can still hurt p99.

> [!check]- Answer & Why  
> $1 - 0.99^{20} \approx 0.18$, so about 18% of requests have at least one miss. A miss costs perhaps 100 µs on an idle NVMe drive and several ms under queueing or on a spinning disk, compared with a few µs or less for a hit. Those waits are off-CPU, so a CPU profile will not show them. Since far more than 1% of requests miss, the p99 request is one that waited for the device. Real reads are often not independent, so treat 18% as a model estimate.

---

### Retention Anchors

**Primitives**

- **Page-cache hit:** the data is already in RAM; the cost is on-CPU.
- **Page-cache miss:** the device must supply the data; the thread sleeps.
- **Device queueing:** observed time is waiting plus service.
- **I/O wait:** off-CPU time whose stack shows what the thread waits for.

**Causal edges**

- Miss → sleeping thread → longer syscall and an off-CPU stack.
- Saturated device → longer queue → longer waits.
- More program memory → less page cache → possibly more misses.
- `write` returns → kernel has a copy. `fdatasync` succeeds → data is on stable storage.

**Refuted misconceptions**

- A fast repeated read measures the disk. **No:** it may measure RAM.
- `write()` duration is disk time. **No:** it usually measures a copy.
- A long syscall is always I/O wait. **No:** check whether the time was on-CPU or off-CPU, and why.
