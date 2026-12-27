## Capture an On-CPU Flamegraph with perf

### Advance Organizer

**Goal.** Profile a service while it is under load, and predict how missing function names or missing frame pointers will distort the picture.

**Refreshers.**

- *ch00.it04:* a flamegraph stacks callers below callees, and a frame's width is its share of samples. **Total** time includes its children, while **self** time does not.
- *ch01.it02:* your load harness reproduces the stall on demand, so the service has real work to do while you watch.

**Use this procedure when** the service is slow and its threads are spending time **on-CPU**. It cannot measure how long threads sleep (off-CPU time).

**Terms you need**

- A **symbol** is an entry in a program file that maps a range of machine-code addresses to a function name.
- A **register** is a small named storage slot inside the CPU.
- A **leaf function** is one that calls no other function.

**The service.** Clients send one key per line, such as `user-123`, and get eight hex characters back. One global lock protects a linear search. Save it as `svc.c`. If your harness speaks a different protocol, change it to send this one.

```c
#include <arpa/inet.h>
#include <pthread.h>
#include <signal.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>

#define NKEYS 20000
static char keys[NKEYS][16];
static pthread_mutex_t table_lock = PTHREAD_MUTEX_INITIALIZER;

__attribute__((noinline)) static int find_session(const char *key) {
    for (int i = 0; i < NKEYS; i++)
        if (strcmp(keys[i], key) == 0) return i;
    return -1;
}

__attribute__((noinline)) static uint32_t sign_reply(int id) {
    uint32_t h = 2166136261u;
    for (int i = 0; i < 2000; i++)
        h = (h ^ (uint32_t)(id + i)) * 16777619u;
    return h;
}

__attribute__((noinline)) static uint32_t handle_request(const char *key) {
    pthread_mutex_lock(&table_lock);
    int id = find_session(key);
    uint32_t sig = sign_reply(id);
    pthread_mutex_unlock(&table_lock);
    return sig;
}

static void *serve(void *arg) {
    int fd = (int)(intptr_t)arg;
    FILE *in = fdopen(fd, "r");
    if (!in) { close(fd); return NULL; }
    char line[64], out[16];
    while (fgets(line, sizeof line, in)) {
        line[strcspn(line, "\r\n")] = '\0';
        int n = snprintf(out, sizeof out, "%08x\n", handle_request(line));
        if (write(fd, out, n) != n) break;
    }
    fclose(in);
    return NULL;
}

int main(void) {
    signal(SIGPIPE, SIG_IGN);
    for (int i = 0; i < NKEYS; i++)
        snprintf(keys[i], sizeof keys[i], "user-%d", i);

    int ls = socket(AF_INET, SOCK_STREAM, 0), one = 1;
    setsockopt(ls, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one);
    struct sockaddr_in a = { .sin_family = AF_INET, .sin_port = htons(9000),
                             .sin_addr.s_addr = htonl(INADDR_LOOPBACK) };
    if (bind(ls, (struct sockaddr *)&a, sizeof a) || listen(ls, 128)) {
        perror("bind/listen");
        return 1;
    }
    for (;;) {
        int fd = accept(ls, NULL, NULL);
        if (fd < 0) continue;
        pthread_t t;
        if (pthread_create(&t, NULL, serve, (void *)(intptr_t)fd)) close(fd);
        else pthread_detach(t);
    }
}
```

> [!note] Where the numbers come from  
> Outputs marked **measured** were captured for this unit on a 1-CPU Ubuntu 24.04 VM (GCC 13.3.0, perf 6.8.12, kernel 6.18). The load was a 4-connection closed-loop script standing in for your harness. That is enough to show where CPU time goes in this toy, but not to judge latency. Your numbers will differ.

> [!question] Entry Prediction  
> You build with `-O2 -g -fno-omit-frame-pointer`, and only `find_session` calls `strcmp`.
>
> 1. Under load, which box sits directly below `strcmp` in the flamegraph?
> 2. You profile for 10 seconds with no requests arriving. What do you see?

> [!check]- Answer & Why
>
> 1. **`handle_request`, not `find_session`** (measured). `strcmp` sets up no frame pointer record of its own, so the stack walk skips its caller. The build flag cannot fix this, because it did not rebuild the C library's `strcmp`.
> 2. **Nothing** (measured: zero samples). An idle process uses almost no CPU, so there is nothing to sample. If a real service had a background timer, that timer could fill 100% of the graph while using a tiny amount of CPU, because width is a *share*.

---

### Conceptual Why + Worked Example

#### 1. Sampling frequency: snapshots, not a call log

**Sampling frequency** is how many stack samples per second of CPU running time you ask for. `-F 99` requests about 99. perf throttles this down if it exceeds the kernel's allowed maximum. [stuff.mit.edu](https://stuff.mit.edu/afs/sipb/contrib/linux/tools/perf/Documentation/perf-record.txt)

$$
\text{expected samples} \approx F \times \text{CPU-seconds used}
$$

A sampling profiler **does not record every function call**. Suppose a 3 µs function is called 1,000 times per second. It uses 0.3% of one CPU. In 30 seconds it runs 30,000 times, but the expected number of samples is only

$$
99 \times 30 \times 0.003 \approx 9
$$

So a box's width estimates CPU time share. It says nothing about call count: one long call and a million tiny calls can look the same.

Why 99 and not 100? An odd rate helps avoid lockstep sampling that would skew results. Lockstep means your samples keep landing at the same moment of a program's periodic activity. [manpages.ubuntu.com](https://manpages.ubuntu.com/manpages/noble/man8/cpuwalk.bt.8.html)

#### 2. The pipeline

```mermaid
flowchart LR
    A["Load keeps the service busy"] --> B["perf record: take stack samples"]
    B --> C["perf.data file"]
    C --> D["perf script: one text block per sample, leaf on top"]
    D --> E["stackcollapse-perf.pl: folded stacks, root on left"]
    E --> F["flamegraph.pl: SVG picture"]
```

#### 3. The annotated procedure

```bash
# 1. Build with debug info (-g) and ask for frame pointers.
gcc -O2 -g -fno-omit-frame-pointer -pthread svc.c -o svc

# 2. Check the machine code. Look for push %rbp, then mov %rsp,%rbp.
objdump -d svc --no-show-raw-insn | awk '/<find_session>:/,/^$/' | head -4

# 3. Start the service, then your harness (another terminal, 40 s or more).
./svc & SVC=$!

# 4. Once load is steady, sample that one process for 30 s.
sudo perf record -F 99 -g -p $SVC -o svc.data -- sleep 30

# 5. Turn the binary recording into text.
sudo perf script -i svc.data > svc.perf

# 6. Fold identical stacks, then draw.
git clone --depth 1 https://github.com/brendangregg/FlameGraph
./FlameGraph/stackcollapse-perf.pl svc.perf > svc.folded
./FlameGraph/flamegraph.pl --countname=ns svc.folded > svc.svg
```

| Choice | Why |
| --- | --- |
| Load starts before recording | You want the stalled behavior, not startup or idle |
| `-p $SVC` | Records an existing process, so the harness's own CPU use stays out |
| `-g` | Records the call stack, using frame pointers (`fp`) by default |
| `-- sleep 30` | Sets how long the recording lasts [manpages.ubuntu.com](https://manpages.ubuntu.com/manpages/bionic/man1/perf-record.1.html) |

On Ubuntu, perf came from the `linux-tools-generic` package.

#### 4. Read one raw sample

This is **measured** `perf script` output:

```text
svc    1107    41.051080:   10101010 task-clock:ppp:
    55caff320593 find_session+0x33 (/root/u/svc)
    55caff3205e1 handle_request+0x21 (/root/u/svc)
    55caff32066f serve+0x6f (/root/u/svc)
    7f6c4c49c8a4 start_thread+0x384 (/usr/lib/x86_64-linux-gnu/libc.so.6)
    7f6c4c529b0c clone3+0x2c (/usr/lib/x86_64-linux-gnu/libc.so.6)
```

The running function (the leaf) is on top. `task-clock` is a timer that counts the task's CPU time, and `10101010` is the nanoseconds this sample stands for (1/99 of a second).

#### 5. Folded stacks

**Folded stacks** are a compact text form: each stack becomes a single line. Functions run from root to leaf, separated by `;`, followed by a weight. Identical stacks are added together. [github](https://github.com/tjake/flamegraph)

**Measured** lines, with the socket read and write stacks left out:

```text
svc;clone3;start_thread;serve;handle_request;__strcmp_evex 8969696880
svc;clone3;start_thread;serve;handle_request;find_session 2828282800
svc;clone3;start_thread;serve;handle_request;strcmp@plt 1202020190
svc;clone3;start_thread;serve;sign_reply 888888880
```

- The weight here is **nanoseconds**, not a sample count. Divide by 10101010 to get samples.
- `__strcmp_evex` is the C library's `strcmp` version used on this CPU.
- `strcmp@plt` is the tiny jump stub used to reach a shared library function.

All stacks sum to 22,555,555,330 ns, which is 2,233 samples, or about 22.6 CPU-seconds out of 30. The first line's share is $8969696880 / 22555555330 \approx 39.8\%$.

Look closely: `find_session` is missing above `strcmp`, and `sign_reply` sits beside `handle_request` although `handle_request` calls it.

#### 6. Stack unwinding with frame pointers

**Stack unwinding** means rebuilding the chain of callers from one frozen moment. With **frame pointers**, each function that cooperates does two things on entry:

1. `push %rbp` saves the caller's frame pointer, next to the return address already on the stack.
2. `mov %rsp,%rbp` points the register `rbp` at that saved pair.

The pairs form a linked list. The unwinder takes the leaf from the current instruction address, then follows the list, reading one return address per link.

A function that skips these steps leaves `rbp` pointing at **its caller's** pair:

```mermaid
flowchart TB
    A["Sample lands inside strcmp"] --> B["Instruction address names the leaf: strcmp"]
    B --> C["rbp still points at find_session's saved pair"]
    C --> D["That pair's return address is inside handle_request"]
    D --> E["Reported: handle_request then strcmp. find_session is skipped"]
```

The compiler can also take `rbp` for ordinary data. Then the list is broken entirely. **Measured** disassembly:

| Function and build | First instructions | Saved pair? |
| --- | --- | --- |
| `find_session`, `-fno-omit-frame-pointer` | `push %rbp`, `mov %rsp,%rbp` | Yes |
| `find_session`, `-fomit-frame-pointer` | `push %r12`, later `mov %rdi,%rbp` | No, `rbp` holds the key pointer |
| `find_session`, plain `-O2` | `push %r12` | No |
| `sign_reply`, `-fno-omit-frame-pointer` | `lea`, `mov`, then the loop | No |

GCC's manual warns that the flag does not guarantee a frame pointer in every function. [gcc.gnu.org](https://gcc.gnu.org/onlinedocs/gcc-9.1.0/gcc/Optimize-Options.html)

Ubuntu announced that from 24.04 its GCC package would enable frame pointers by default on 64-bit platforms. The plain `-O2` build above still omitted one. Pass the flag and check the machine code. [ubuntu](https://ubuntu.com/blog/ubuntu-performance-engineering-with-frame-pointers-by-default?format=md)

#### 7. Intact versus distorted

To check the true call chain, I recorded again with `--call-graph dwarf`. This second unwinding method uses compiler-written tables in the binary instead of following `rbp`.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 345" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Same service, three unwinding results (svg_diagram)</title>  
<rect x="0" y="0" width="700" height="345" fill="`#ffffff`" />  
<g fill="`#111111`" font-weight="bold">  
<text x="50" y="18">A. DWARF cross-check: true chain</text>  
<text x="50" y="150">B. Frame pointer build: callers skipped</text>  
<text x="50" y="258">C. Frame pointers omitted: chain broken</text>  
</g>  
<g stroke="`#333333`">  
<rect x="50" y="28" width="264" height="22" fill="`#fcd5a0`" />  
<rect x="50" y="52" width="344" height="22" fill="`#ffb703`" />  
<rect x="394" y="52" width="21" height="22" fill="`#a8dadc`" />  
<rect x="50" y="76" width="367" height="22" fill="`#f4a261`" />  
<rect x="417" y="76" width="233" height="22" fill="`#cfd8dc`" />  
<rect x="50" y="100" width="600" height="22" fill="`#e9c46a`" />  
<rect x="50" y="160" width="76" height="22" fill="`#ffb703`" />  
<rect x="126" y="160" width="239" height="22" fill="`#fcd5a0`" />  
<rect x="365" y="160" width="32" height="22" fill="`#fcd5a0`" />  
<rect x="50" y="184" width="347" height="22" fill="`#f4a261`" />  
<rect x="397" y="184" width="23" height="22" fill="`#a8dadc`" />  
<rect x="420" y="184" width="223" height="22" fill="`#cfd8dc`" />  
<rect x="50" y="208" width="600" height="22" fill="`#e9c46a`" />  
<rect x="50" y="268" width="221" height="22" fill="`#cfd8dc`" />  
<rect x="50" y="292" width="225" height="22" fill="`#e9c46a`" />  
<rect x="275" y="292" width="74" height="22" fill="`#ffb703`" />  
<rect x="349" y="292" width="245" height="22" fill="`#fcd5a0`" />  
<rect x="594" y="292" width="31" height="22" fill="`#fcd5a0`" />  
<rect x="625" y="292" width="24" height="22" fill="`#a8dadc`" />  
<rect x="50" y="316" width="600" height="22" fill="`#ffadad`" />  
</g>  
<g fill="`#111111`">  
<text x="56" y="43">strcmp + stub 44%</text>  
<text x="56" y="67">find_session 57%</text>  
<text x="399" y="67">S</text>  
<text x="56" y="91">handle_request 61%</text>  
<text x="423" y="91">socket I/O</text>  
<text x="56" y="115">serve</text>  
<text x="54" y="175">find 13%</text>  
<text x="132" y="175">strcmp 40%</text>  
<text x="368" y="175">stub</text>  
<text x="56" y="199">handle_request 58%</text>  
<text x="404" y="199">S</text>  
<text x="426" y="199">socket I/O</text>  
<text x="56" y="223">serve</text>  
<text x="56" y="283">socket I/O</text>  
<text x="56" y="307">serve 38%</text>  
<text x="279" y="307">find 12%</text>  
<text x="355" y="307">strcmp 41%</text>  
<text x="596" y="307">stub</text>  
<text x="633" y="307">S</text>  
<text x="56" y="331">[unknown] 100%</text>  
</g>  
</svg>

*Measured shares. S is `sign_reply`. The bottom thread-start frames are left out. A has 740 samples, B has 2,233 and C has 2,248.*

| What you would conclude | Graph B says | Truth |
| --- | --- | --- |
| CPU share of `find_session`, including children | 13% | about 57% |
| Who calls `strcmp` | `handle_request` | `find_session` |

In B, the 13% box is only the samples that landed in `find_session`'s own code. Adding `strcmp` and its stub gives $12.6 + 39.8 + 5.3 = 57.7\%$, which agrees with A. That addition is safe here only because the source shows a single `strcmp` caller.

#### 8. Read socket frames with care

In the measured graph, a large stack under `read` ends in `schedule` and `finish_task_switch`. Its width is **not** how long the thread waited for the network, because this profile counts only CPU time.

`[Inference]` Some samples may pile up there because a timer signal that arrives during a task switch is recorded only once the kernel can take it. I did not test this. The same blind spot applies to the global lock: time a thread sleeps waiting for it is not in this graph.

---

### Faded Example

A second service is built from `quote.c`, and its process ID is 4242. Its source shows `serve → handle → lookup → strcmp`. Also, `handle` calls `parse_price` and `checksum`. Fill in the blanks.

```bash
gcc -O2 -g ______ -pthread quote.c -o quote
# start the service, then start the load
sudo perf record -F ___ ___ -p 4242 -o quote.data -- sleep 30
sudo perf ______ -i quote.data > quote.perf
./FlameGraph/______ quote.perf > quote.folded
./FlameGraph/______ quote.folded > quote.svg
```

Then fold these five samples by hand. Each is written leaf first, and each has weight 1.

| Sample | Stack, leaf → root |
| --- | --- |
| 1 | `parse_price`, `handle`, `serve` |
| 2 | `parse_price`, `handle`, `serve` |
| 3 | `checksum`, `handle`, `serve` |
| 4 | `__strcmp_evex`, `handle`, `serve` |
| 5 | `write`, `serve` |

> [!question] Your turn  
> Complete the five blanks, write the folded lines, and explain what is odd about sample 4.

> [!check]- Answer & Why  
> Blanks: `-fno-omit-frame-pointer`, `99`, `-g`, `script`, `stackcollapse-perf.pl`, `flamegraph.pl`.
>
> 
>
```text
quote;serve;handle;parse_price 2
quote;serve;handle;checksum 1
quote;serve;handle;__strcmp_evex 1
quote;serve;write 1
```
>
> - **Order flips** because `perf script` lists the leaf first and folded form lists the root first.
> - **Samples 1 and 2 merge** because their whole stacks are identical.
> - **`lookup` is missing** from sample 4. `strcmp` made no saved pair, so the unwinder went from `lookup`'s pair straight to `handle`.
> - Five samples show the format only. They are far too few to rank functions.

---

### Boundary Conditions & Failure Modes

| What you see | Likely cause | What to do |
| --- | --- | --- |
| `[unknown]` frames or cut-off stacks | Frame pointers omitted. perf documents that `fp` then produces bogus call graphs | Rebuild with the flag, or use `--call-graph dwarf` |
| A caller missing above a library or leaf function | That function made no saved pair | Cross-check with `dwarf` |
| Boxes named only after the binary, such as `[svc_t]` | Symbols stripped from the file (measured) | Profile a copy built with symbols |
| A function you know runs is absent | Too few samples, or the compiler **inlined** it (copied its body into the caller) | Check sample count and disassembly |
| Zero or very few samples | Idle process, no load, or wrong PID | Start load first and check the PID |
| Permission error | Unprivileged access is limited by the `perf_event_paranoid` setting | Use `sudo` on a machine you are allowed to profile [manpages.debian.org](https://dyn.manpages.debian.org/experimental/linux-perf-4.12/perf_4.12-record.1)[docs.kernel.org](https://docs.kernel.org/7.3/admin-guide/perf-security.html) |

**Cost of the DWARF fallback.** It copies part of the stack into every sample, 8192 bytes by default. Measured: 6.08 MB for 752 samples, compared with 0.30 MB for 2,233 frame pointer samples. [stuff.mit.edu](https://stuff.mit.edu/afs/sipb/contrib/linux/tools/perf/Documentation/perf-record.txt)

**A flag that did not help.** Adding `-mno-omit-leaf-frame-pointer` still left `sign_reply` without a saved pair on this compiler.

**A testing trap.** perf keeps a cache of binaries it has recorded. In my first stripped-binary test, names still appeared from an earlier identical build. Clearing `~/.debug` and using a distinct build exposed the missing symbols.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> At 3 a.m., with no traffic, a teammate runs `perf record -F 99 -g -p PID -- sleep 10` on a service built with plain `gcc -O2`, then stripped. They get 6 samples, all under one box, and report that they found the production bottleneck.
>
> 1. How much CPU time do 6 samples represent?
> 2. Give three reasons the conclusion is unsupported.
> 3. Write the corrected procedure from build to SVG.

> [!check]- Answer & Why
>
> 1. $6 / 99 \approx 0.06$ s, about **0.6% of one CPU** over 10 seconds. A 100% wide box is 100% of almost nothing.
> 2. **No load**, so the stalled behavior never ran. **No reliable frame pointers**, so callers may be missing or wrong. **Stripped symbols**, so names are unavailable.
> 3. Build with `-O2 -g -fno-omit-frame-pointer` and do not strip. Check the disassembly. Start the service, then the harness. Run `perf record -F 99 -g -p PID -o svc.data -- sleep 30`, then `perf script`, `stackcollapse-perf.pl` and `flamegraph.pl`. Cross-check suspicious chains with `--call-graph dwarf`.
>
> Profiling on a test machine only helps if your harness reproduces the production stall.

> [!question] Transfer: a new runtime  
> You run the same `perf record -g` on a busy Node.js service. The C++ and kernel frames have names, but your JavaScript functions show as unnamed addresses. Why, and what would you change?

> [!check]- Answer & Why  
> Node turns JavaScript into machine code **while running**, so those addresses have no symbols in any program file on disk. perf can read names from a map file, `/tmp/perf-PID.map`.
>
> Start the service with `--perf-basic-prof-only-functions` (or `--perf-basic-prof`, whose map file can grow without limit), apply load, then record. A Node perf library also recommends `--interpreted-frames-native-stack` so that more JavaScript functions can be named.  
> [nodejs](https://nodejs.org/learn/diagnostics/poor-performance/using-linux-perf)[github](https://github.com/mmarchini/node-linux-perf)  
> Names and stack walking are **separate problems**. A frame can unwind correctly and still have no name, or have a name but a missing caller. I did not run this Node case.

---

### Retention Anchors

**Decision triggers**

- Slow and busy on CPU → take an on-CPU flamegraph under load.
- `[unknown]`, odd parents or flat stacks → check frame pointers before reading widths.
- Names missing → check symbols, or the runtime's map file.

**Invariants**

- A sampler estimates CPU time share. It does not count calls.
- Width is relative, so always check the total sample count.
- `perf script` is leaf first; folded stacks are root first.
- Frame pointer unwinding sees only the functions that left a saved pair.

**Error traps**

- Profiling an idle service.
- Trusting a build flag without checking the machine code.
- Reading a `read` or `schedule` box as waiting time.

**Sources checked**

- [perf-record documentation](https://stuff.mit.edu/afs/sipb/contrib/linux/tools/perf/Documentation/perf-record.txt) and [Debian man page](https://dyn.manpages.debian.org/experimental/linux-perf-4.12/perf_4.12-record.1)
- [GCC optimize options (9.1 manual)](https://gcc.gnu.org/onlinedocs/gcc-9.1.0/gcc/Optimize-Options.html)
- [Ubuntu frame pointer announcement](https://ubuntu.com/blog/ubuntu-performance-engineering-with-frame-pointers-by-default)
- [FlameGraph README (mirror)](https://github.com/tjake/flamegraph)
- [Kernel perf security guide](https://docs.kernel.org/7.3/admin-guide/perf-security.html)
- [Node.js: using Linux perf](https://nodejs.org/learn/diagnostics/poor-performance/using-linux-perf)
