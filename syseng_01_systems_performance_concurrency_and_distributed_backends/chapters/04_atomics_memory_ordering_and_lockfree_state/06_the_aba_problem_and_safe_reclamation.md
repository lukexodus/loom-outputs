## The ABA Problem and Safe Reclamation

### Advance Organizer

**Where this fits:** CAS retry loop → lock-free stack → **this unit: what makes that stack safe when nodes are reused** → choosing between a lock, shards and lock-free state.

**Refresher:** the lock-free stack pops by reading `top`, reading `top->next`, then using compare-and-swap (CAS) to change `top` from the old node to that next node, retrying if the CAS fails.

**The problem:** your HTTP backend keeps unused request buffers on a *free list*, which is a stack of buffers waiting to be reused. You replaced its mutex with the lock-free stack to remove a convoy. The race detector reports nothing. But once every few million requests, one response contains another request's bytes.

The cause is in **reclamation**, which means taking a node back for another use, either by calling `free()` or by pushing it back into a pool.

> [!question] Entry Prediction  
> The stack is `top → A → B → C`.
>
> 1. Thread 1 (T1) starts `pop`: it reads `top` (A), reads `A->next` (B), and is then paused by the scheduler.
> 2. Thread 2 (T2) pops A, then pops B and keeps using B, then pushes A back.
> 3. T1 resumes and runs `CAS(&top, expected = A, new = B)`.
>
> Commit to answers: Does the CAS succeed? What is `top` afterward? Who owns B?

> [!check]- Answer & Why  
> The CAS **succeeds**, because `top` holds A's address again. `top` becomes B. Now T2 is using B *and* the free list says B is available.
>
> CAS compares the current value with the expected value. It has no record of what happened between your read and now.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the buggy free list

```c
typedef struct Node {
    _Atomic(struct Node *) next;
    char data[4096];
} Node;

_Atomic(Node *) top;

Node *pop(void) {
    Node *old = atomic_load(&top);
    while (old != NULL) {
        Node *next = old->next;                              /* read  */
        if (atomic_compare_exchange_weak(&top, &old, next))  /* CAS   */
            return old;
        /* on failure, C11 writes the current top into old */
    }
    return NULL;
}

void push(Node *n) {
    Node *old = atomic_load(&top);
    do {
        n->next = old;
    } while (!atomic_compare_exchange_weak(&top, &old, n));
}
```

`next` is `_Atomic` so that reading it while another thread rewrites it is not a data race. Every shared access here is atomic, which is why a race detector can stay silent while the logic is still wrong.

#### Representational: the interleaving

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant S as Shared stack
    participant T2 as Thread 2
    Note over S: top → A → B → C
    T1->>S: load top, sees A
    T1->>S: load A.next, sees B
    Note over T1: paused
    T2->>S: pop, takes A
    T2->>S: pop, takes B and keeps it
    Note over S: top → C
    T2->>S: push A back
    Note over S: top → A → C
    T1->>S: CAS top from A to B
    Note over S: top → B → C while T2 still uses B
```

**Worked Example 1: why each step matters**

| Step | What happens | Why it matters |
| --- | --- | --- |
| 1 | T1 saves `old = A`, `next = B` | `next` is now a private copy that can go stale |
| 2 | T2 pops A and B | The fact "B follows A" stops being true |
| 3 | T2 pushes A, so `A->next = C` | `top` looks exactly as T1 last saw it |
| 4 | T1's CAS compares A with A | It succeeds and installs the stale B |
| 5 | A later `pop` returns B | Two requests now write into one buffer |

This is the **ABA interleaving**: a shared value goes from A to something else and back to A between your read and your CAS. Your CAS cannot tell that it left.

#### Fix 1: count every change

A **version-tagged pointer** stores a reference together with a counter, called the *tag* or version. Every successful change to `top` adds 1, and CAS compares both parts at once.

A 64-bit pointer leaves no room for a full counter. A fixed-capacity pool can use a 32-bit array index in place of the pointer, so index plus version fit in one 64-bit word.

```c
#define NIL UINT32_MAX                     /* "no buffer" */
typedef struct { _Atomic uint32_t next; char data[4096]; } Buf;
static Buf pool[1024];
static _Atomic uint64_t top;   /* high half: version, low half: index */

static uint64_t pack(uint32_t ver, uint32_t idx) {
    return ((uint64_t)ver << 32) | idx;
}

uint32_t pop(void) {
    uint64_t old = atomic_load(&top);
    for (;;) {
        uint32_t idx = (uint32_t)old;
        if (idx == NIL) return NIL;
        uint32_t next = pool[idx].next;
        uint64_t want = pack((uint32_t)(old >> 32) + 1, next);
        if (atomic_compare_exchange_weak(&top, &old, want))
            return idx;
    }
}

void push(uint32_t idx) {
    uint64_t old = atomic_load(&top), want;
    do {
        pool[idx].next = (uint32_t)old;
        want = pack((uint32_t)(old >> 32) + 1, idx);
    } while (!atomic_compare_exchange_weak(&top, &old, want));
}
/* Startup code (not shown) chains the buffers and sets top. */
```

> [!question] Faded Example 1: fill in the versions  
> `top = (version 7, A)` and the chain is A → B → C. T1 reads `(7, A)` and `next = B`, then pauses. T2 pops A, pops B, and pushes A.
>
> Give `top` after each of T2's three operations. Then say what T1's CAS does, and what `top` is when T1 finally finishes.

> [!check]- Answer & Why  
> T2 produces `(8, B)`, then `(9, C)`, then `(10, A)`.
>
> T1 expects `(7, A)` and finds `(10, A)`. The index matches but the version does not, so the CAS **fails**. T1 receives `(10, A)`, rereads A's next (now C), and succeeds with `(11, C)`.
>
> The tag turns "same buffer on top" into "no change to `top` since I looked".

#### Now add `free()`

Suppose nodes come from `malloc`, and whoever pops one calls `free` when done. A second failure appears, separate from ABA.

T1 reads `top = A` and pauses. T2 pops A and frees it. T1 resumes and executes `old->next`. This is a **use-after-free**: touching memory after it was freed. C gives no guarantee about the result. You might read garbage, read another object's data, or crash.

The tag cannot help, because the bad read happens **before** the CAS.

**Deferred reclamation** means delaying `free` or reuse until no thread can still be holding the old reference. One way to do it is a **hazard pointer**: each thread has a public slot where it announces "I am about to read this node."

**Worked Example 2: announce, re-check, then read**

```c
_Atomic(Node *) hazard[NTHREADS];       /* one slot per thread */

Node *pop(int me) {
    Node *old;
    for (;;) {
        old = atomic_load(&top);
        if (old == NULL) break;
        atomic_store(&hazard[me], old);          /* 1 announce */
        if (atomic_load(&top) != old) continue;  /* 2 re-check */
        Node *next = old->next;                  /* 3 safe read */
        if (atomic_compare_exchange_strong(&top, &old, next))
            break;                               /* 4 A is mine */
    }
    atomic_store(&hazard[me], NULL);             /* 5 withdraw */
    return old;
}
```

The popper calls `retire(n)` where it used to call `free(n)`:

```c
#define R (2 * NTHREADS)
static _Thread_local Node *retired[R];   /* each thread has its own */
static _Thread_local int nretired;

static int is_hazard(Node *n) {
    for (int i = 0; i < NTHREADS; i++)
        if (atomic_load(&hazard[i]) == n) return 1;
    return 0;
}

void retire(Node *n) {
    retired[nretired++] = n;
    if (nretired < R) return;
    int kept = 0;
    for (int i = 0; i < nretired; i++) {
        if (is_hazard(retired[i])) retired[kept++] = retired[i];
        else free(retired[i]);
    }
    nretired = kept;
}
```

Why each part is there:

- **Announce** tells every thread that scans the slots to leave this node alone.
- **Re-check** covers the gap in which the node was removed before the announcement became visible.
- **Scan** frees only unannounced nodes. At most `NTHREADS` can be kept, so the array always has room afterward.
- **Default atomics** are required. C11's default ordering, *sequentially consistent*, puts these operations in one order that all threads agree on. Release/acquire alone would let the re-check effectively run before other threads see the announcement.

```mermaid
flowchart LR
    A["In stack"] -->|"pop CAS succeeds"| B["Owned by popper"]
    B -->|"retire"| C["Retired, waiting"]
    C --> D{"Named in a hazard slot?"}
    D -->|"yes: keep"| C
    D -->|"no"| E["free or reuse"]
```

> [!question] Faded Example 2: delete the re-check  
> Remove line 2 from `pop`. Write a schedule in which T1 still reads freed memory. Assume T2 scans as soon as it retires.

> [!check]- Answer & Why
>
> 1. T1 loads `top = A`.
> 2. T2 pops A, retires it, scans, finds every slot empty of A, and frees it.
> 3. T1 stores `hazard = A`, which is too late.
> 4. T1 reads `A->next`: use-after-free.
>
> An announcement protects a node only if it is made while the node is still live. The re-check confirms that: A was still on top *after* the announcement.

#### Abstract: two separate rules

1. **CAS validity:** "the compared word still matches" must imply that every fact used to compute the new value is still true.
2. **Node lifetime:** a node may be freed or reused only when no thread can still read it, or compare against it, using an old reference.

---

### First-Principles Mechanism & Misconceptions

A pointer is an address. It identifies a *location*, not a particular *period of that location's life*. A buffer before recycling and the same buffer after recycling have identical addresses, and CAS sees only those bits.

> [!question] Misconception 1: predict  
> A teammate says: "If my CAS succeeded, nothing changed since my read. And if something did change, the retry loop handles it." Which part fails on the buffer pool?

> [!check]- Refute and Repair  
> **Refute:** in Worked Example 1, `top` changed three times and the CAS still succeeded. The retry loop runs only after a **failed** CAS, so it never ran.
>
> **Repair:** success proves only that the compared word equals the expected value at that instant. To make it mean more, put more into the word (a version), or forbid the value from returning while you hold it (deferred reuse).

> [!question] Misconception 2: predict  
> "`pop` removed the node from the stack, so it is mine and I can free it immediately." Is exclusive removal enough?

> [!check]- Refute and Repair  
> **Refute:** removal stops *new* readers from finding the node through `top`. A thread that loaded `top` earlier still holds the address and may be about to read `next`.
>
> **Repair:** separate **unlinking** (removing the node from the structure) from **reclaiming** (freeing or reusing it). Retire first, and reclaim only after no announcement names it.

#### Boundary conditions

- **Tags make ABA very unlikely, within a limit.** A 32-bit version repeats after $2^{32}$ changes. At an assumed 10 million changes per second, that is about 430 seconds. Failure also requires a thread to stall across the wrap and resume on an exactly matching word. A 64-bit counter makes wrap impractical but needs a wider CAS, which may not be lock-free on your platform (check `atomic_is_lock_free`).
- **Never-freed pools avoid use-after-free.** A stale read of `pool[idx].next` still touches valid memory, and the tag rejects the stale result.
- **Hazard pointers stop ABA only if reuse is deferred too.** If you push a popped node straight back without passing through the hazard check, rule 2 is broken.

---

### Contrasting Cases

The two failures are independent:

|  | Nodes never freed | Nodes freed with `free` |
| --- | --- | --- |
| **CAS on bare pointer** | ABA | ABA and use-after-free |
| **CAS with version tag** | Protected (until wrap) | Use-after-free remains |

| Case | What happens behind your back | Harmful? | Why and defense |
| --- | --- | --- | --- |
| Recycled buffer pool | Node leaves and returns | **Yes** | Stale `next`. Use a tag or defer reuse |
| `free`, then `malloc` returns the same address | A new node looks like the old one | **Yes** | Allocators often reuse recent blocks. Defer the `free` |
| Node freed and not reused | `top` no longer matches | **Yes** | CAS fails, but the earlier read was already unsafe. Defer the `free` |
| *Non-example:* `push` | Old top leaves and returns | No | `n->next = A` is still right if A is on top |
| *Non-example:* CAS increment of a counter | 5 → 6 → 5 | No | The new value depends only on the current 5 |

The test to apply: **did I compute the new value from something the compared word does not guarantee?** `pop` did (it relied on `A->next`). `push` and the counter did not.

---

### Exit Check (Unassisted Production)

> [!question] 1. Construct it (mechanism recall)  
> A pool of connection slots is a lock-free stack, `top → X → Y → Z`. Without looking back, write a schedule that leaves a slot both **in use** and **on the free list**.

> [!check]- Answer & Why  
> T1 reads `top = X` and `next = Y`, then pauses. T2 pops X, pops Y (keeps it), and pushes X. T1's CAS from X to Y succeeds. Y is now on the free list while T2 uses it.
>
> The essential ingredients are a saved `next`, a removal of that successor, and the return of the old top.

> [!question] 2. Pick the defense (discrimination)  
> For each, name the hazard and the smallest adequate defense:
>
> - (a) A CAS loop that raises a "maximum latency seen" value
> - (b) `pop` on a never-freed, index-based pool
> - (c) `pop` on a stack whose popped nodes are passed to `free`

> [!check]- Answer & Why
>
> - **(a)** No ABA hazard. The decision `sample > current` depends only on the compared value. A plain CAS loop is enough.
> - **(b)** ABA. A version tag suffices because the memory always stays valid.
> - **(c)** Use-after-free and ABA. Use deferred reclamation. A tag alone leaves the early `next` read unsafe.

> [!question] 3. Hot reload (novel transfer)  
> Request threads run `Config *c = atomic_load(&current);` and then read `c->routes`. A reload thread does `Config *old = atomic_load(&current); atomic_store(&current, fresh); free(old);`. Would a version tag fix the intermittent crash? Design a fix.

> [!check]- Answer & Why  
> No. There is no CAS and no ABA here. A reader still holds `old` when it is freed, which is use-after-free.
>
> Each reader should load `current`, announce it in its hazard slot, re-check `current` (retrying on a mismatch), use the config, and then clear the slot. The reload thread retires `old` and frees it only once no slot names it.
>
> The slot must stay set for the **whole** time the config is being read.

> [!question] 4. Memory keeps climbing (spiral link: RSS growth to OOM kill)  
> A team frees retired nodes only at moments when **no thread at all** is inside `pop`. Under steady load, resident memory climbs until the OOM kill. A heap snapshot diff shows the growth is nodes still referenced by the retired list. Is this a leak? What is the cause, and what would you change?

> [!check]- Answer & Why  
> It is **retained growth**: the program still references the nodes and intends to free them. With many busy threads, their `pop` calls overlap, so a moment with nobody inside may rarely or never occur. One thread stalled inside `pop` also holds back every retired node.
>
> Protect individual nodes with hazard slots instead. A stalled thread then holds back only the node in its slot, while other retired nodes can still be freed. Confirm with a before-and-after memory trace under the same load.

---

### Retention Anchors

**Primitives**

- **ABA interleaving:** read A, others change it and restore A, your CAS succeeds using stale facts.
- **Version-tagged pointer:** compare reference and change count together.
- **Deferred reclamation:** unlink now, free or reuse only when no reader can still hold it.

**Causal edges**

- Saved `next` + node returns to `top` → stale CAS succeeds → one node has two owners.
- Unlink + immediate `free` → an earlier reader touches freed memory.
- Announce + re-check + scan → the node stays valid while it is being read.

**Refuted**

- ~~A successful CAS proves nothing changed.~~ It proves only that the compared bits match.
- ~~A popped node is safe to free at once.~~ Other threads may still hold its address.
