## fork and Copy-on-Write

### Advance Organizer

**Where you are.** You have seen that a page can get its frame late, on first touch. This unit applies the same trick to `fork`: the kernel postpones *copying* a page until somebody writes to it.

**Three refreshers:**

- **Processes:** `fork` creates a child whose memory starts as a logical copy of the parent's, and it returns `0` in the child and the child's PID in the parent.
- **TLB:** the CPU caches translations *and their permissions*, so the kernel must invalidate a cached entry after changing the page table.
- **Demand paging:** a page fault lets the kernel repair a page-table entry and then retry the same instruction.

**The problem.** A process with 256 MiB of data calls `fork`, and the child may immediately call `exec`, which throws that memory away. Copying 256 MiB first would be wasted work. Yet parent and child must never see each other's changes to private memory.

> [!question] Entry Prediction  
> A parent has written to 1000 private pages. It calls `fork`. The child writes one byte to each page and exits. The parent waits for that, then writes one byte to each page.
>
> 1. How many of the 1000 pages are copied during `fork` itself?
> 2. How many page faults does the child take while writing?
> 3. How many does the parent take while writing?
>
> Write down three numbers before opening the answer.

> [!check]- Answer & Why  
> **0, about 1000, and about 1000.**
>
> 1. `fork` gives the child page-table entries that point at the parent's frames, so no data is copied.
> 2. Each first write hits an entry that the kernel marked read-only, so it faults, and the kernel copies that one page.
> 3. The parent's entries were marked read-only too. The child's exit does not rewrite them, so each parent write still faults once. No copy is needed, because nobody else uses the frame any more.
>
> If you predicted 0 for the parent, keep that in mind. It is the mistake this unit is built to repair.

### Concrete-to-Abstract Model

#### 1. Concrete: count the faults

This program uses two Linux calls that may be new:

- `getrusage` reports statistics about the process. Its field `ru_minflt` is the number of minor faults so far.
- `madvise(..., MADV_NOHUGEPAGE)` asks the kernel to use only ordinary 4 KiB pages here. Larger pages are covered under the boundaries below.

`MAP_PRIVATE` means "changes are mine alone". `MAP_ANONYMOUS` means there is no file behind the memory. `volatile` forces the compiler to perform every read and write.

```c
/* cow.c */
#define _DEFAULT_SOURCE
#include <stdio.h>
#include <sys/mman.h>
#include <sys/resource.h>
#include <sys/wait.h>
#include <unistd.h>

#define PAGES 1000L

static long faults(void) {            /* minor faults so far, this process */
    struct rusage r;
    getrusage(RUSAGE_SELF, &r);
    return r.ru_minflt;
}

static long write_all(volatile char *p, long ps, char v) {
    long before = faults();
    for (long i = 0; i < PAGES; i++) p[i * ps] = v;   /* one byte per page */
    return faults() - before;
}

static long read_all(volatile char *p, long ps) {
    long before = faults(), sum = 0;
    for (long i = 0; i < PAGES; i++) sum += p[i * ps];
    (void)sum;
    return faults() - before;
}

int main(void) {
    long ps = sysconf(_SC_PAGESIZE);
    char *p = mmap(NULL, PAGES * ps, PROT_READ | PROT_WRITE,
                   MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (p == MAP_FAILED) { perror("mmap"); return 1; }
    madvise(p, PAGES * ps, MADV_NOHUGEPAGE);
    write_all(p, ps, 'A');                    /* give every page a frame */

    pid_t pid = fork();
    if (pid < 0) { perror("fork"); return 1; }
    if (pid == 0) {
        long r  = read_all(p, ps);
        long w1 = write_all(p, ps, 'B');
        long w2 = write_all(p, ps, 'C');
        printf("child : read %ld, write#1 %ld, write#2 %ld\n", r, w1, w2);
        return 0;
    }
    waitpid(pid, NULL, 0);                    /* child is gone after this */
    long w1 = write_all(p, ps, 'D');
    long w2 = write_all(p, ps, 'E');
    printf("parent: write#1 %ld, write#2 %ld\n", w1, w2);
    return 0;
}
```

Build with `gcc -Wall -Wextra -O1 -o cow cow.c`. Observed on x86-64, Linux 6.18.44, GCC 13.3.0, 4 KiB pages:

```text
child : read 0, write#1 1000, write#2 0
parent: write#1 1000, write#2 0
```

| Observation | What it tells you |
| --- | --- |
| Child reads: 0 faults | The child can already reach the data |
| Child's first writes: 1000 | Writing is what triggers the work, once per page |
| Second writes: 0 | Each page is repaired permanently |
| Parent's first writes: 1000 | The parent's permissions were restricted too |

#### 2. Representational: draw both tables

Take a smaller process with three pages: code, one heap page holding `int *x` with `*x == 7`, and one stack page. Right after `fork`:

```mermaid
flowchart LR
    subgraph P["Parent page table"]
        P1["code page: read, execute"]
        P2["heap page: READ-ONLY"]
        P3["stack page: READ-ONLY"]
    end
    subgraph F["Physical frames"]
        F40["frame 40: code, count 2"]
        F41["frame 41: x = 7, count 2"]
        F42["frame 42: stack, count 2"]
    end
    subgraph C["Child page table"]
        C1["code page: read, execute"]
        C2["heap page: READ-ONLY"]
        C3["stack page: READ-ONLY"]
    end
    P1 --> F40
    P2 --> F41
    P3 --> F42
    F40 --- C1
    F41 --- C2
    F42 --- C3
```

The picture contains the three ideas of this unit:

1. **Shared frames after fork.** The child gets its *own page table*, but the entries name the *same frames*.
2. **Write-protect, then copy on fault.** The kernel removes write permission from writable private pages in **both** tables. A later write faults, and the fault handler makes a copy if one is needed. This is **copy-on-write (COW)**.
3. **Frame reference count.** For each frame, the kernel tracks how many users it has. In this model, that is the number of page-table entries pointing at it.

#### 3. How the kernel tells COW from a real violation

The kernel keeps two different records:

- The **virtual memory area (VMA)** records what the program is *allowed* to do in a region.
- The **page-table entry** records what the hardware will let happen *right now*.

For a COW page, the VMA says "writable" while the entry says "read-only". That deliberate mismatch is the signal.

On x86-64, the low bits of the fault error code mean: bit 0 = page present, bit 1 = write, bit 2 = from user mode. A COW fault is therefore $111_2 = 7$. A first-touch write under demand paging is $110_2 = 6$, because no page is present yet.

```mermaid
flowchart TD
    A["Store hits a present, read-only entry"] --> B["Fault: trap into the kernel"]
    B --> C{"Does the VMA allow writing?"}
    C -->|No| D["Send SIGSEGV"]
    C -->|Yes| E{"Frame count greater than 1?"}
    E -->|Yes| F["Allocate a frame, copy 4 KiB, point writer's entry at it, old count minus 1"]
    E -->|No| G["Keep the same frame, no copy"]
    F --> H["Make writer's entry writable, invalidate the old TLB entry"]
    G --> H
    H --> I["Return from trap, CPU retries the store"]
```

#### 4. Abstract: the invariant

> **A private frame with more than one user is never writable through any of their entries.**

If nobody can write a shared frame, sharing it is indistinguishable from having separate copies.

This is a teaching model of the count. Real Linux keeps additional bookkeeping to decide whether a frame can safely be reused, but the copy-or-reuse reasoning is the same.

### Worked → Faded Practice + Misconception Repair

#### Worked example: who pays for each copy?

```c
int *x = malloc(sizeof *x);
*x = 7;
pid_t pid = fork();                 /* return value is stored in pid */
if (pid == 0) { *x = 100; _exit(0); }
*x = 8;
waitpid(pid, NULL, 0);
```

Assume `pid` lives on the stack, the parent runs first after `fork`, then the child runs, then the parent finishes. Both processes stay alive through step 5. Only the three data frames from the diagram, plus any copies, are counted.

| Step | Event | Fault action | Parent's frame (stack / heap) | Child's frame (stack / heap) | Frames in use |
| --- | --- | --- | --- | --- | --- |
| 1 | `fork` | none | 42 RO / 41 RO | 42 RO / 41 RO | 3 |
| 2 | Parent stores `pid` | count(42) = 2, **copy** to 57 | 57 RW / 41 RO | 42 RO / 41 RO | 4 |
| 3 | Child stores `pid` | count(42) = 1, **reuse** | 57 RW / 41 RO | 42 RW / 41 RO | 4 |
| 4 | Child: `*x = 100` | count(41) = 2, **copy** to 58 | 57 RW / 41 RO | 42 RW / 58 RW | 5 |
| 5 | Parent: `*x = 8` | count(41) = 1, **reuse** | 57 RW / 41 RW | 42 RW / 58 RW | 5 |

Why each step happens:

- **Step 2:** the parent writes first, so the *parent* receives the new frame. The child keeps the original.
- **Step 3:** the child's entry is still read-only, so it faults. It is now the only user of frame 42, so restoring write permission is enough.
- **Step 4:** frame 41 still has two users. Copying before writing keeps the parent's `7` intact.
- **Step 5:** the parent faults but copies nothing. Frame 41 now belongs to it alone.

The code page is never written, so frame 40 stays shared for as long as both processes use this program.

The rule is **the first writer to a shared page copies it**, whether that writer is the parent or the child.

#### Faded practice: three users

Process P calls `fork` twice, creating C1 and then C2, with no writes to the heap page in between. All three share frame 90. Then C1 writes, P writes, and C2 writes, in that order. All three stay alive.

| Write | Count of frame 90 before | Action | Count of frame 90 after |
| --- | --- | --- | --- |
| C1 | 3 | copy to frame 91 | 2 |
| P | ? | ? | ? |
| C2 | ? | ? | ? |

> [!question] Complete the last two rows  
> Then state how many frames hold versions of this page at the end.

> [!check]- Answer & Why
>
| Write | Count before | Action | Count after |
| --- | --- | --- | --- |
| P | 2 | fault, copy to frame 92 | 1 |
| C2 | 1 | fault, reuse frame 90, no copy | 1 |
>
> **Three frames** (90, 91, 92) for three processes. P must copy because C2 still depends on the original contents. C2 faults because its entry was never made writable, but it is the last user, so a copy would be pointless. In general, $n$ users that all write need $n - 1$ copies.

#### Misconception repair

**"`fork` copies all the memory at once."** It does not copy the private data frames. A 256 MiB region holds $256 \times 1024 / 4 = 65{,}536$ pages of 4 KiB, and `fork` copies none of their contents.

`fork` is still not free. It must build the child's page tables, so its cost grows with the amount of mapped memory. The accurate statement is: *translations are set up at `fork` time, and data is copied at write time*.

**"Only the child's writes cause faults."** The parent's line in the experiment shows 1000 faults. Both tables were write-protected, because an unprotected parent could change a frame the child is still reading.

Also keep **fault** separate from **copy**. The fault counter cannot tell them apart. The model says the parent's 1000 faults copied nothing, because the child's exit had already reduced each count to 1.

#### Boundary 1: shared mappings are not copied

A `MAP_SHARED` region is a request for both processes to see the same data, so copy-on-write does not apply.

```c
/* see.c */
#define _DEFAULT_SOURCE
#include <stdio.h>
#include <sys/mman.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    int *priv = mmap(NULL, 4096, PROT_READ | PROT_WRITE,
                     MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    int *shrd = mmap(NULL, 4096, PROT_READ | PROT_WRITE,
                     MAP_SHARED | MAP_ANONYMOUS, -1, 0);
    if (priv == MAP_FAILED || shrd == MAP_FAILED) return 1;
    *priv = 7;
    *shrd = 7;
    pid_t pid = fork();
    if (pid < 0) return 1;
    if (pid == 0) { *priv = 100; *shrd = 100; return 0; }
    waitpid(pid, NULL, 0);
    printf("private=%d shared=%d\n", *priv, *shrd);
    return 0;
}
```

Observed output:

```text
private=7 shared=100
```

Changing `cow.c` to `MAP_SHARED` produced 63 faults on the child's reads and 0 on all the writes. Here Linux did not fill in the child's entries at `fork`. It filled several at a time when the child first touched them. Those are faults with no copying at all.

#### Boundary 2: huge pages can change the copy size

A **huge page** is one large mapping, commonly 2 MiB on x86-64, in place of 512 entries of 4 KiB each. There are two cases.

| Kind | What one write to a shared huge page does |
| --- | --- |
| **Transparent huge page** (the kernel chose it automatically) | Current kernels split the writer's mapping and copy 4 KiB |
| **Explicit huge page** (the program requested it with `MAP_HUGETLB`) | Copies the whole 2 MiB |

For the transparent case, the behaviour changed in 2020 so that the kernel splits the large mapping and allocates a 4 KiB page (Linux 5.8). Older kernels could copy 2 MiB, so check the version before interpreting a trace. [git.zx2c4.com](https://git.zx2c4.com/linux-dev/commit/arch/tile/ssh:/git@git.zx2c4.com?id=3917c80280c93a7123f1a3a6dcdb10a3ea19737d)

In the explicit case, a one-byte write can cost a 2 MiB copy. It needs a free huge page, and if none is available the process can be killed with `SIGBUS`, a signal for a memory access that cannot be completed.

### Exit Check (Production & Transfer)

Answer in writing, without looking back.

> [!question] 1. Explain the cause  
> (a) A faulty kernel write-protects only the **child's** entries at `fork`. What goes wrong?
>
> (b) A second faulty kernel protects both tables but does not invalidate the parent's TLB entries. What can go wrong now?

> [!check]- Answer & Why  
> (a) The parent's writes do not fault. They change the shared frame directly, so the child sees values written after the `fork`. Isolation is broken.
>
> (b) The TLB may still hold the old *writable* translation. The CPU uses it without consulting the updated page table, so no fault occurs and the parent writes into the shared frame. The symptom is intermittent, because it depends on whether that translation was still cached.

> [!question] 2. Diagnose two faults  
> A forked child takes two faults, both with error code 7. Address A is in a heap region whose VMA is `rw-`. Address B is inside a string literal, in a region whose VMA is `r--`. What happens in each case, and why does the error code not settle it?

> [!check]- Answer & Why  
> **A** is a copy-on-write fault: the VMA permits writing, so the kernel copies or reuses the frame and retries the store.
>
> **B** is a real violation: the VMA forbids writing, so the process receives `SIGSEGV`.
>
> The error code describes only what the *hardware* saw: a user write to a present page that the entry did not permit. The *intended* permission is in the VMA.

> [!question] 3. Apply it to a new system  
> A server holds 2 GiB of private data in 4 KiB pages. It calls `fork`, and the child writes a snapshot of the data to a file without modifying it. While the child is alive, the parent changes one byte in each of 10,000 different pages, then changes those same pages 50 more times.
>
> (a) How much extra data memory does copying consume?
>
> (b) What is the worst case?
>
> (c) Why not use `MAP_SHARED` to avoid the cost?

> [!check]- Answer & Why  
> (a) $10{,}000 \times 4 \text{ KiB} = 40{,}000 \text{ KiB} \approx 39 \text{ MiB}$. Only the first write to each shared page copies it. The 50 later rounds write to pages the parent already owns.
>
> (b) The parent modifies every page: $2 \text{ GiB} / 4 \text{ KiB} = 524{,}288$ copies, or another 2 GiB. A snapshot that looks free at `fork` can nearly double data memory use under heavy writing.
>
> (c) The child would see the parent's later changes. The file could mix old and new values, so it would no longer be a snapshot of one moment.

### Retention Anchors

**Core primitives**

- **Shared frames:** two page tables, same frame numbers.
- **Write-protect:** private writable pages become read-only in both parent and child.
- **Reference count:** on a write fault, a count above 1 means copy, and a count of 1 means reuse.

**Causal chain**

`fork` → shared frames + read-only entries → first write faults → VMA allows writing → copy or reuse → invalidate TLB entry → retry the store

**Boundary conditions**

| Situation | What to expect |
| --- | --- |
| Read after `fork` | No copy |
| Private page, shared frame, write | Fault and copy |
| Private page, last user, entry still read-only | Fault, no copy |
| `MAP_SHARED` | Writes stay visible to both, no copy-on-write |
| Explicit huge page | Copy unit is the huge page |
| VMA forbids writing | `SIGSEGV`, not copy-on-write |

**Habit for any trace:** draw both tables, mark each entry RO or RW, label each frame with its count, and update the drawing after every write.
