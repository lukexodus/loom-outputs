## Fragmentation and Buffer Reuse

### Advance Organizer

**Where you are:** Chapter 2, memory bloat. You can read a resident set size (RSS) growth trace to an OOM kill, and you can attribute allocated bytes to the code that asked for them.

**Prerequisite refresher:** Allocation profiling tells you which call sites hold the live bytes, meaning bytes that were allocated and not yet freed.

**Problem this unit solves:** RSS keeps climbing toward the kill limit, but the profiler says live bytes are flat. Here is an illustrative trace from a service with a 1 GiB limit (1 MiB is 1,048,576 bytes, and 1 GiB is 1,024 MiB):

```text
time    RSS        live requested bytes
09:00   240 MiB    180 MiB
09:30   610 MiB    185 MiB
10:00   990 MiB    182 MiB
10:20   OOM kill
```

A leak or retained growth would push the right-hand column up. It stays flat, so something else is occupying the memory.

Two terms to learn first:

- The **allocator** is the library code behind `malloc` and `free`. The region it manages is called the **heap**.
- A **page** is the fixed-size unit in which the operating system gives memory to a process. This unit assumes 4 KiB pages (4,096 bytes).

> [!question] Entry Prediction  
> A server does this 10,000 times: `malloc` a 3,064-byte request body, then `malloc` a 1,016-byte session record. It writes to all of them. Later it frees every body and keeps every session.
>
> About 75% of the allocated bytes are now free. Does RSS (a) fall by about 75%, (b) stay about the same, or (c) fall to zero? Write down your reason.

> [!check]- Answer & Why  
> **(b), it stays about the same.** Each body and session pair fills about one page, so every page still holds part of a live session. The operating system can only take back whole pages. The free space is real, but it is scattered in 3 KiB holes. If you chose (a), you were treating memory as a total number of bytes. Where those bytes sit matters too.

---

### Concrete-to-Abstract Model

#### Cost 1: each block is bigger than you asked for

`malloc` must remember each block's size so that `free(p)` works with only a pointer. It stores this in a small **header** just before your bytes. It also rounds block sizes up so that addresses stay properly aligned. The space a block really occupies is called a **chunk**.

**Allocator overhead** is the chunk size minus the size you requested.

In glibc (the usual Linux C library) on 64-bit machines, ordinary heap chunks follow this rule: add 8 bytes, round up to a multiple of 16, and use at least 32.

| You request | Chunk used | Overhead |
| --- | --- | --- |
| 1 | 32 | 31 |
| 24 | 32 | 8 |
| 25 | 48 | 23 |
| 1,016 | 1,024 | 8 |
| 4,096 | 4,112 | 16 |

One million 24-byte objects request 24,000,000 bytes but occupy 32,000,000. Other allocators use different rounding rules, and very large requests are handled separately.

#### Cost 2: free space you cannot use or return

Shrink the prediction to four connections. Assume the heap starts on a page boundary. Each body takes a 3,072-byte chunk and each session takes 1,024, so one pair fills one page.

```text
          Page 1          Page 2          Page 3          Page 4
before  [body 1 |s1]    [body 2 |s2]    [body 3 |s3]    [body 4 |s4]
after   [ free  |s1]    [ free  |s2]    [ free  |s3]    [ free  |s4]
```

**Fragmentation** is memory the process holds that is free but poorly placed: it is split into pieces too small for a request, or it shares pages with live blocks and so cannot be returned.

In the picture below, each **live session block** makes its page a **pinned page**. A **new request** for 4 KiB cannot fit in any **free gap**, even though the gaps add up to 12 KiB.

<!-- tapestry-visual:start id=ch02.it03.v1 -->
![A strip of four equal pages. Each has a large empty gap followed by a small live block. A page-sized block above the strip is longer than any single gap. An inset shows a thin header at the start of a live block.](Attachments/ch02_it03_v1.jpg)
*One small live block per page keeps every page resident and every gap too small for a page-sized request.*
<!-- tapestry-visual:end id=ch02.it03.v1 -->

**Why not slide the sessions together?** Your C program holds their raw addresses. The allocator cannot find and update those pointers, so **live blocks never move**. A bad arrangement lasts until the pinning blocks are freed or the gaps are reused.

#### The invariant

An invariant is a statement that stays true at every step. For the heap:

$$
\text{resident heap} = \text{live requested} + \text{overhead on live blocks} + \text{resident free space}
$$

For the four connections after freeing the bodies:

$$
16{,}384 = 4{,}064 + 32 + 12{,}288
$$

This simplified form assumes every heap page has been touched and ignores the allocator's other bookkeeping. RSS also includes non-heap memory such as program code and thread stacks.

---

### Worked -> Faded Practice + Misconception Repair

#### The rules for hand simulation

This is a **toy allocator**, simple enough to run on paper:

1. Chunk size follows the glibc rounding rule above.
2. A new chunk goes in the lowest-address gap that fits. If none fits, the heap grows at its top by whole pages.
3. Neighbouring free gaps merge.
4. A page with no live bytes is returned to the operating system at once.
5. Live blocks never move.

Rule 2 is simpler than glibc's real search. Rule 4 is **generous**: glibc often keeps free pages resident. It returns free space at the top of the heap once enough builds up, but holes in the middle generally stay until you call `malloc_trim`.

#### Worked example: free bytes, yet the heap grows

| Step | Action | Resident | Live requested | Why |
| --- | --- | --- | --- | --- |
| 1 | Allocate four body and session pairs | 16,384 | 16,320 | No gaps exist, so each chunk goes on top. |
| 2 | Free all four bodies | 16,384 | 4,064 | Each page still has a session, so none can be returned. |
| 3 | Check whether gaps merge | 16,384 | 4,064 | They do not: a live session separates each pair of gaps. |
| 4 | `malloc(4088)`, a 4,096-byte chunk | 20,480 | 8,152 | The largest gap is 3,072, so the heap adds page 5. |

Check step 4 against the invariant: $8{,}152 + 40 + 12{,}288 = 20{,}480$. The process holds 12 KiB of free space and still had to ask for more.

#### Faded step: change only the order

> [!question] Your turn  
> Allocate **all four sessions first**, then all four bodies. Free the bodies, then call `malloc(4088)`. Using the toy rules, find resident bytes (i) after the frees and (ii) after the last `malloc`. Say why they differ from the worked example.

> [!check]- Answer & Why  
> **(i) 4,096. (ii) 8,192.**
>
> The four sessions fill page 1 exactly (4 × 1,024). The bodies fill pages 2 to 4. Freeing them leaves those three pages with no live bytes, and their space merges into one 12 KiB gap, so rule 4 returns them. The new chunk then takes one page.
>
> The sizes and live bytes match the worked example, but resident memory fell from 20,480 to 8,192. **Blocks with different lifetimes were kept apart.** With only 12 KiB free at the top, real glibc would probably keep those pages; the toy rule shows what becomes *possible* to return.

#### Confirm it on a real allocator

Save this as `frag.c` on Linux with glibc, then run `gcc -O0 frag.c -o frag && ./frag`.

```c
#include <malloc.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static void rss(const char *label) {
    char line[256];
    FILE *f = fopen("/proc/self/status", "r");
    if (!f) return;
    while (fgets(line, sizeof line, f))
        if (strncmp(line, "VmRSS:", 6) == 0) printf("%-13s %s", label, line);
    fclose(f);
}

int main(void) {
    enum { N = 10000 };
    static char *body[N], *session[N];
    rss("start");
    for (int i = 0; i < N; i++) {
        body[i] = malloc(3064);
        session[i] = malloc(1016);
        if (!body[i] || !session[i]) return 1;
        memset(body[i], 1, 3064);      /* writing makes pages resident */
        memset(session[i], 2, 1016);
    }
    rss("allocated");
    for (int i = 0; i < N; i++) free(body[i]);
    rss("bodies freed");
    malloc_trim(0);                    /* ask glibc to return free pages */
    rss("after trim");
    for (int i = 0; i < N; i++) free(session[i]);
    malloc_trim(0);
    rss("all freed");
    return 0;
}
```

Expect roughly 39 MiB above the starting value after allocation. It should barely move when the bodies are freed, **even after the trim**, because no 3 KiB hole contains a whole page. It should fall sharply once the sessions are freed too.

#### Worked example: a pool with a hard cap

A **fixed-capacity buffer pool** is a set number of same-size buffers, created once and then borrowed and returned. The list of buffers not in use is called the **free list**.

The design follows from four decisions:

| Decision | Reason |
| --- | --- |
| Allocate one large block (a **slab**) at startup and cut it into buffers | No per-buffer headers, and body buffers no longer mix with session records |
| Write to the whole slab at startup | The full memory cost shows in RSS immediately |
| Return `NULL` when empty | This is what makes the cap hard |
| Guard the free list with a mutex | Two threads must never take the same buffer |

```c
#include <assert.h>
#include <pthread.h>
#include <stdint.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    pthread_mutex_t mu;
    unsigned char  *slab;       /* holds every buffer */
    void          **free_list;  /* stack of unused buffers */
    size_t          nfree, cap, buf_size;
} pool_t;

/* Use a buf_size that is a multiple of 16 to keep buffers aligned. */
int pool_init(pool_t *p, size_t cap, size_t buf_size) {
    if (cap == 0 || buf_size == 0 || cap > SIZE_MAX / buf_size) return -1;
    p->slab = malloc(cap * buf_size);
    p->free_list = calloc(cap, sizeof *p->free_list);
    if (!p->slab || !p->free_list || pthread_mutex_init(&p->mu, NULL) != 0) {
        free(p->slab);
        free(p->free_list);
        return -1;
    }
    memset(p->slab, 0, cap * buf_size);
    for (size_t i = 0; i < cap; i++)
        p->free_list[i] = p->slab + i * buf_size;
    p->nfree = p->cap = cap;
    p->buf_size = buf_size;
    return 0;
}

void *pool_get(pool_t *p) {             /* NULL means the pool is full */
    void *b = NULL;
    pthread_mutex_lock(&p->mu);
    if (p->nfree > 0) b = p->free_list[--p->nfree];
    pthread_mutex_unlock(&p->mu);
    return b;
}

void pool_put(pool_t *p, void *b) {     /* return each buffer exactly once */
    pthread_mutex_lock(&p->mu);
    assert(p->nfree < p->cap);
    p->free_list[p->nfree++] = b;
    pthread_mutex_unlock(&p->mu);
}
```

```mermaid
flowchart LR
    R[Request arrives] --> G{Free buffer?}
    G -- No --> X[Reply busy]
    G -- Yes --> U[Borrow and use it]
    U --> P[pool_put on every exit path]
    P --> F[Free list]
    F -. makes buffers available .-> G
```

The pool's invariant is **borrowed + free = cap**. Buffer memory is therefore set by configuration, not by traffic.

The `assert` catches only some double returns. Returning one buffer twice can hand it to two requests at once. Reused buffers also contain old data, so track how many bytes are valid and never send the rest.

#### Faded step: the caller

> [!question] Fill the two blanks
>
> 
>
```c
int handle(pool_t *p, conn_t *c) {
    void *buf = pool_get(p);
    if (buf == NULL) { /* BLANK 1 */ }
    if (parse(c, buf, p->buf_size) < 0) { /* BLANK 2 */ }
    int rc = process(c, buf);
    pool_put(p, buf);
    return rc;
}
```
>
> Assume `parse` never writes past `buf_size`, and `process` keeps no pointer to `buf` after returning.

> [!check]- Answer & Why  
> **Blank 1:** `return reply_busy(c);` Here `reply_busy` stands for your error reply. Calling `malloc` instead would remove the cap.
>
> **Blank 2:** `pool_put(p, buf); return -1;` Without the `pool_put`, each bad request permanently removes one buffer. After `cap` such requests, the service rejects everything while RSS looks perfectly flat.
>
> A body larger than `buf_size` should also be rejected, or handled by a separate path that has its own limit.

#### Misconception repair

**Misconception 1: "Footprint equals the sum of requested sizes."**

It leaves out two terms of the invariant: overhead and resident free space. The worked example requested 8,152 live bytes and held 20,480. To diagnose a gap between RSS and live bytes:

| Observation | Leading hypothesis | Check |
| --- | --- | --- |
| Live bytes rise with RSS | Leak or retained growth | Heap snapshot diff |
| Very many tiny live blocks | Allocator overhead | Block count × overhead per block |
| Live bytes flat, much free heap space | Fragmentation or allocator holding free pages | Compare RSS before and after `malloc_trim` in a test environment |

A large drop after the trim means whole free pages were being held. Little or no drop, despite much free heap space, points toward pinned pages.

**Misconception 2: "Adding a buffer pool bounds memory."**

This common version does not:

```c
void *b = pool_get(p);
if (!b) b = malloc(p->buf_size);   /* escapes the cap */
```

Suppose a slow database leaves 100,000 requests unfinished, each holding an 8 KiB buffer. That is about 781 MiB, however small the original pool was. A pool gives a hard bound only if it **never grows and has no fallback**. Even then, it bounds only what comes from the pool.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> After a traffic spike, a message broker's live bytes fall from 600 MiB to 90 MiB, but RSS stays near 700 MiB. A teammate says, "It's a leak." Evaluate that claim and give a test that narrows down the cause.

> [!check]- Answer & Why  
> The evidence argues against a leak as the explanation: live bytes fell. Freed memory can stay resident because the allocator keeps it, or because small survivors from the spike pin pages.
>
> First check that the free space is in the heap, using allocator statistics such as glibc's `mallinfo2`. Then call `malloc_trim(0)` in a reproduction. A large RSS drop indicates whole free pages that glibc was holding. A small drop with much free space still reported indicates scattered gaps. If there is little free heap space, look at non-heap memory instead.

> [!question] 2. Apply it to a new service  
> A service has a 512 MiB limit. Other memory peaks at 200 MiB, and you want 100 MiB of headroom. Each request allocates a 2,048-byte context with `malloc`, then calls `pool_get` for a 32 KiB buffer. If the pool is empty, the context joins an unlimited waiting list.
>
> Is memory bounded? Redesign the admission step and choose a cap. Assume the 200 MiB excludes all contexts and buffers.

> [!check]- Answer & Why  
> **It is not bounded.** Buffers are capped, but contexts and waiting-list entries grow with every arriving request.
>
> **Redesign:** call `pool_get` first. If it returns `NULL`, reply busy and keep nothing. Allocate the context only after a buffer is obtained, and on every exit path free the context and return the buffer. If context allocation fails, return the buffer at once.
>
> **Cap:** the budget is 512 − 200 − 100 = 212 MiB, or 222,298,112 bytes. Each admitted request costs 32,768 bytes of buffer plus a 2,064-byte context chunk, for 34,832 bytes. Rounding down, the cap is **6,382**. The small free-list array and any fragmentation come out of headroom, so verify peak RSS under a load test.
>
> Putting the context inside the pool slot would be better still: there would be no separate allocation to fragment the heap or forget to free. You would then recalculate the cap using the slot size.

---

### Retention Anchors

**Core primitives**

- **Allocator overhead:** chunk size minus requested size.
- **Fragmentation:** free memory that is badly placed for reuse or return.
- **Fixed-capacity buffer pool:** a set number of reusable buffers, with refusal when all are borrowed.

**Causal edges**

- Headers and rounding → each live block costs more than requested.
- Mixed lifetimes in one page + immovable blocks → pinned pages and scattered gaps.
- No gap large enough → heap growth despite free bytes.
- Fixed slab + no fallback → bounded buffer memory.
- Missed `pool_put` → shrinking usable capacity → rejected requests.

**Boundary conditions**

- Fragmented gaps can still be reused by requests that fit, so fragmentation does not always cause continuing growth.
- `free` makes memory reusable by the allocator. It does not promise that RSS will fall.
- A pool keeps its memory when idle, and it does not limit contexts, queues or other allocations.

**One-line test:** For any memory claim, ask what is live, what each block really costs, where the free space sits, and which count has a hard limit.
