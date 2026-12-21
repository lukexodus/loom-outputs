## Demand Paging

### Advance Organizer

**Where you are.** You know how a multi-level page table translates a virtual address into a physical one. This unit asks *when* those translations get created.

**What you need, in one line each:**

- **Structs, heap and queue:** `malloc` hands your program an address for a block such as a queue node, and `free` gives the block back to the allocator (the library code that manages these blocks).
- **Permissions and faults:** if a page's entry is not present, or forbids the access, the CPU raises an exception and the kernel decides what happens.
- **Multi-level page tables:** the virtual page number is split into indexes that lead down a tree to a page table entry (PTE), and unused branches need not exist.

**The problem solved.** Programs often ask for far more memory than they use. If the kernel assigned RAM to every requested page at once, it would spend time and memory on pages that might never be touched.

> [!question] Entry Prediction  
> A program asks Linux for 1 GiB of new memory and writes **one byte** into it. Pages are 4 KiB. How much does its use of physical RAM grow: about 1 GiB, about 4 KiB, or exactly 1 byte? Commit to an answer and a reason.

> [!check]- Answer & Why  
> About **4 KiB**. The request only records that the address range is allowed. The write is the first use of one page, so the kernel supplies one frame. It cannot supply one byte, because translation works on whole pages. This assumes ordinary 4 KiB pages; the boundary section shows when the figure differs.

### Concrete-to-Abstract Model

#### Three new ideas

**1. `mmap` and virtual memory areas.** `mmap` is a system call that asks the kernel to add a range of addresses to your process. The kernel records each range as a **virtual memory area (VMA)**: a start, an end, permissions, and where the contents come from. The contents may come from a file, or from no file at all, in which case the memory starts as zeros.

**2. Lazy allocation.** The kernel creates the VMA immediately but waits to assign a frame until a page is first used. The first use of a page is called the **first touch**.

**3. Minor and major faults.** A first touch raises a page fault. If the access is legal, the kernel fixes the problem and the program continues.

- A **minor fault** is fixed without waiting for storage (SSD or disk). A fresh zero-filled frame is one example.
- A **major fault** requires reading from storage, so the thread blocks, typically in uninterruptible sleep, until the data arrives.

#### A four-page case

Assume x86-64 Linux, 4 KiB pages, and one frame per fault. A program reserves 16 KiB (pages 0 to 3):

```c
char *p = mmap(NULL, 16384, PROT_READ | PROT_WRITE,
               MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
```

Read the arguments as: any address, 16 KiB, readable and writable, private to this process, and not backed by a file (`-1, 0` means there is no file or file position).

Two terms measure the result. **Virtual size** is the total address space covered by VMAs. **Resident size** is the amount that currently has frames in RAM.

| Step | What happens | Fault | Pages with frames | Change in resident size |
| --- | --- | --- | --- | --- |
| 1 | `mmap` returns | none | none | 0 KiB |
| 2 | `p[0] = 1` | minor | 0 | 4 KiB |
| 3 | `p[100] = 1` | none (same page) | 0 | 4 KiB |
| 4 | `p[8192] = 1` | minor | 0, 2 | 8 KiB |
| 5 | read `p[0]` | none | 0, 2 | 8 KiB |

Virtual size rose by 16 KiB at step 1 and then stayed there. Resident size rose only when a **new page** was touched.

#### How the kernel decides

The diagram covers an access to a page that may not be present yet.

```mermaid
flowchart TD
    A["Thread accesses an address"] --> B{"Present translation?"}
    B -->|yes, permission OK| C["Access completes, no fault"]
    B -->|no| D["CPU raises page-fault exception"]
    D --> E{"VMA covers address and allows access?"}
    E -->|no| F["Kernel sends SIGSEGV"]
    E -->|yes| G{"Read from storage needed?"}
    G -->|no| H["Minor fault: supply frame, set PTE"]
    G -->|yes| I["Major fault: block, read, set PTE"]
    H --> J["Return from trap, retry the same instruction"]
    I --> J
    J --> C
```

Note the retry. After a system call, execution continues at the next instruction. After a repaired page fault, the CPU runs the **faulting instruction again**, and this time translation succeeds. Your C code never notices.

#### The invariant

The kernel keeps two separate records:

| Record | Question it answers | Created when |
| --- | --- | --- |
| VMA | Is this address *allowed*? | At reservation (`mmap`) |
| Present PTE | Which frame *holds* it right now? | Usually at first touch |

> **Reserving creates permission to use addresses. Touching creates the need for frames.**

For new memory with no file behind it, under this unit's assumptions (first touch is a write, 4 KiB per fault, nothing filled in ahead of time, no frame taken back):

$$
\text{minor faults} = \text{distinct new pages written}
$$

$$
\text{resident growth} = \text{that number} \times 4\ \text{KiB}
$$

### Worked -> Faded Practice + Misconception Repair

#### Worked example: count before you run

A trace shows this reservation:

```text
mmap(NULL, 1048576, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7f3a10000000
```

The program then runs:

```c
for (size_t off = 0; off < 65536; off += 1024)
    p[off] = 1;
```

**Step 1: find the virtual growth.** $1048576 = 1$ MiB, so virtual size grows by 1024 KiB. *Why:* the VMA covers the whole request.

**Step 2: count accesses.** $65536 / 1024 = 64$ writes. *Why:* this is a useful number to compare against, but it is not yet the fault count.

**Step 3: count distinct pages.** $65536 / 4096 = 16$ pages. *Why:* frames are assigned per page, and four consecutive writes land in each page.

**Step 4: predict.** There are **16 minor faults**, and resident size grows by $16 \times 4 = 64$ KiB. The other 48 writes find a present PTE.

**Step 5: predict a second pass.** Running the loop again causes **0 faults**. *Why:* all 16 translations now exist. A TLB miss may still occur, but the hardware can finish it by reading the page table, with no exception.

`strace` shows the `mmap` line but **no line for any fault**. A page fault is an exception, not a system call, so you need fault counters to see it.

#### Run it yourself

```c
#define _DEFAULT_SOURCE
#include <stdio.h>
#include <sys/mman.h>
#include <sys/resource.h>

static long minflt(void) {
    struct rusage u;
    getrusage(RUSAGE_SELF, &u);   /* this process's counters */
    return u.ru_minflt;           /* minor faults so far */
}

int main(void) {
    size_t len = 100UL << 20;     /* 100 MiB */
    size_t used = 10UL << 20;     /* 10 MiB  */
    long a = minflt();
    char *p = mmap(NULL, len, PROT_READ | PROT_WRITE,
                   MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (p == MAP_FAILED) { perror("mmap"); return 1; }
    /* ask for small pages only, so counts are predictable */
    if (madvise(p, len, MADV_NOHUGEPAGE) != 0) perror("madvise");
    long b = minflt();
    for (size_t off = 0; off < used; off += 4096) p[off] = 1;
    long c = minflt();
    for (size_t off = 0; off < used; off += 4096) p[off] = 2;
    long d = minflt();
    printf("reserve %ld, first pass %ld, second pass %ld\n",
           b - a, c - b, d - c);
    return 0;
}
```

Compile with `gcc -Wall -Wextra -O0 demand.c -o demand`.

The model predicts about **0**, **2560**, and **0**, since $10\ \text{MiB} / 4\ \text{KiB} = 2560$. A few extra faults are normal, because the program's own code and data are demand-paged too. These are predictions, so compare them with what your machine prints.

#### Faded example

A program reserves 2 MiB of new memory with `mmap`, with small pages only. It then runs two loops:

```c
for (size_t off = 0; off < 262144; off += 8192) p[off] = 1;   /* A */
for (size_t off = 0; off < 262144; off += 4096) p[off] = 2;   /* B */
```

> [!question] Complete the trace  
> Given: virtual size grows by 2048 KiB, and the loops cover $262144 / 4096 = 64$ pages.
>
> 1. How many faults does loop A cause, and which pages get frames?
> 2. How many faults does loop B cause?
> 3. What is the total resident growth?

> [!check]- Answer & Why
>
> 1. **32 faults.** Loop A makes $262144 / 8192 = 32$ writes, each two pages apart, so pages 0, 2, 4, ..., 62 get frames.
> 2. **32 faults.** Loop B makes 64 writes, but the even pages are already present. Only the 32 odd pages fault.
> 3. **256 KiB**, which is $64 \times 4$ KiB. The rest of the 2 MiB is allowed but not resident.

#### Misconception repair 1: "A large `malloc` uses that much RAM immediately"

For a very large request such as 1 GiB, glibc (the usual Linux C library) obtains the memory with `mmap`. It writes a small bookkeeping header just before the pointer it returns. That write touches about **one page**, not 262,144.

```c
char *buf = malloc(1UL << 30);    /* virtual: about +1 GiB; resident: about +4 KiB */
if (buf) memset(buf, 1, 1UL << 30);   /* now the whole GiB is touched */
```

`memset` writes every byte, so it is what forces the frames to be assigned: about $2^{30} / 2^{12} = 262{,}144$ faults with small pages. A successful `malloc` shows that you received addresses. It does not show that frames have been set aside for them.

#### Misconception repair 2: "A page fault means the program has a bug"

Most faults in a healthy program are routine first touches.

On x86-64, a user-mode write to a not-present page reports error code 6 (binary `110`: user mode, write, not present). A legal first write to your new mapping and a write through a wild pointer can **both report 6**. The difference is the VMA check:

- A VMA covers the address and permits writing: the kernel repairs the fault.
- No VMA covers it, or the VMA forbids writing: the kernel sends `SIGSEGV`.

#### When the simple count breaks

| Situation | What changes |
| --- | --- |
| **Huge pages** (Linux may use one 2 MiB page where 512 small pages would go) | One fault can make 2 MiB resident, so there are far fewer faults. |
| **Prefaulting** (filling pages before use, for example with the `mmap` flag `MAP_POPULATE`) | The work moves into the `mmap` call, so later touches need not fault. Resident size rises early. |
| **Allocator reuse** | `free` may keep the block mapped and resident, so a later `malloc` can reuse it with no new faults. |
| **File-backed mappings** | The kernel may read or map neighboring pages too, so faults can be fewer than pages touched. |
| **First touch is a read** of never-written memory | Linux can handle this without giving the page its own frame. Do not apply the write formula. |

`calloc` is also worth knowing: for a fresh large `mmap` block, glibc can skip writing zeros because the kernel already guarantees them. The pages therefore stay untouched.

> [!question] Boundary check  
> A program does `malloc`, fills the whole block, calls `free`, then does `malloc` of the same size and fills it again. Compare the second fill for a 32 KiB block and a 100 MiB block, using default glibc settings and small pages.

> [!check]- Answer & Why  
> **32 KiB:** typically few or no new faults. The allocator keeps small freed blocks inside the heap, so the same resident pages are likely to be handed back.
>
> **100 MiB:** about 25,600 faults again. A block this large has its own mapping, and `free` removes it with `munmap` (the opposite of `mmap`). The next request gets a new, untouched mapping, even if the address happens to match.

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Causal explanation  
> A thread writes for the first time to a page inside a new, writable mapping. Explain the chain of events from the write instruction to its successful completion. Why is this not a segmentation fault?

> [!check]- Answer & Why  
> The CPU finds no usable TLB entry, walks the page table, and finds no present PTE. It raises a page-fault exception and enters kernel mode. The kernel finds a VMA that covers the address and permits writing. It assigns a zero-filled frame, sets the PTE, and returns from the trap. The CPU retries the write, which now succeeds.
>
> It is not a segmentation fault because "not present" only means that no translation exists yet. The VMA says the access is legal. This repair needs no storage read, so it is a minor fault.

> [!question] 2. Transfer: a job queue pool  
> A scheduler reserves 64 MiB with `mmap` to hold job records for a FIFO queue. Each `struct job` is 256 bytes. Use small pages and assume nothing is prefaulted.
>
> (a) It fills in the first 1000 records completely, in order. How many faults occur, and how much does resident size grow?
>
> (b) A colleague adds startup code that writes the `next` pointer in **every** record to chain all the free slots. What happens to the counts?

> [!check]- Answer & Why  
> **(a)** The records cover $1000 \times 256 = 256{,}000$ bytes. Since $256000 = 62 \times 4096 + 2048$, they reach into a 63rd page. That gives **63 minor faults** and $63 \times 4 = 252$ KiB of resident growth.
>
> **(b)** Records are 256 bytes apart, which is less than a page, so every page gets written. That gives $64\ \text{MiB} / 4\ \text{KiB} = 16{,}384$ pages in total: **16,384 faults** across startup and use, and 64 MiB resident, even if only 1000 jobs ever run. Writing just one pointer per record still costs a whole page at a time.

> [!question] 3. Diagnosis  
> A program maps a large data file and reads through it. Two back-to-back runs report:
>
| Run | Major faults | Minor faults | Elapsed |
| --- | --- | --- | --- |
| First | 1200 | 300 | 2.4 s |
| Second | 0 | 1500 | 0.3 s |
>
> Explain the difference. What would you avoid concluding from the file's page count alone?

> [!check]- Answer & Why  
> In the first run, many faults needed data from storage, so the thread repeatedly blocked. By the second run, the data was evidently still in RAM. Each process starts with its own page table entries missing, so faults still occur, but they can be fixed without storage and are therefore minor. The drop in major faults is the likely reason for the shorter time.
>
> Do not conclude that there is one fault per file page. The kernel may read ahead or map neighboring pages, so the number of faults does not tell you the file's size.

These counters are available from `/usr/bin/time -v ./program`, or for a live process from `ps -o vsz,rss,min_flt,maj_flt -p PID`. Here `vsz` is virtual size and `rss` (resident set size) is resident size, both in KiB.

### Retention Anchors

**Core primitives**

- **VMA:** the kernel's record that a range of addresses is allowed, with its permissions and source of contents.
- **Lazy allocation:** frames are assigned when pages are used, not when addresses are reserved.
- **Minor fault:** repaired without reading storage.
- **Major fault:** repaired only after reading storage, so the thread waits.

**Causal edges**

- `mmap` → VMA created → virtual size grows.
- First write → not present → exception → VMA check → frame and PTE → retry → resident size grows.
- Illegal access → no permitting VMA → `SIGSEGV`.
- Storage read needed → thread blocks → major fault.

**Boundary conditions**

- "One page written, one fault" assumes small pages, a first write, no prefaulting, and new memory with no file behind it.
- Allocator reuse can remove faults, while a fresh mapping brings them back.
- To predict faults, count **distinct untouched pages**, not bytes requested or accesses made.
