## Capstone: Dynamic Array and Linked List From a Blank File

### Advance Organizer

**Where you are.** Chapter 5 gave you two audit tools, Valgrind and ASan/UBSan, and the reports they print. Until now you aimed them at small programs with one or two allocations. This unit points them at a **container**: a struct plus the heap memory it manages to store a collection of items. It is also the first unit where you write C from a blank file with no scaffold.

**What you already own** (one-line refreshers):

- *Ownership and realloc (ch04.it04):* exactly one piece of code is responsible for each `free`, and `realloc` may move a block, so you assign its result to a temporary pointer before overwriting the original.
- *Valgrind (ch05.it03):* it reports invalid reads and writes, and sorts lost memory into *definitely*, *indirectly*, *possibly*, and *still reachable*.
- *ASan and UBSan (ch05.it04):* these compile checks into your program, and ASan's redzones (poisoned bytes around each block) catch out-of-bounds accesses and freed-memory accesses.

**The problem.** A single `malloc` is easy to track. A container makes many small allocations that point at each other, and any function can leave them inconsistent. You need two new tools:

1. **Container invariants**: facts about the container's fields (`size`, `capacity`, `head`/`next`) that must be true *every time a function starts and every time it returns*. Inside a function they may be briefly false, as a bookkeeping step in the middle of an update.
2. **Test-driven leak audit workflow**: a fixed routine that treats tests and audits as different jobs, because tests check *values* and audits check *memory*.

> [!question] Entry Prediction  
> A teammate's `vec_destroy` is missing its `free(v->data)` line. Their test program calls `vec_push` and `vec_pop`, checks every return value and every popped value, and prints `all tests passed`. Predict two things: (1) the test program's exit status (`$?`), and (2) whether Valgrind says anything. Commit to both before opening the answer.

> [!check]- Answer & Why  
> (1) Exit status **0**, and the program prints `all tests passed`. (2) Valgrind **does** report a leak (*definitely lost*), because the heap block is still allocated at exit and nothing points at it any more.
>
> **Why:** tests observe the container only through its API (values in, values out). A leak is memory the program never touches again, so no API call can reveal it. Only a tool that tracks every allocation until the process ends can see it. You will run exactly this experiment below.

---

### Concrete-to-Abstract Model

#### Concrete: one vector, five pushes

An `IntVec` ("growable array of `int`") is a small header struct on the stack that points at a heap block. Two numbers describe the block:

- **`cap`** (capacity): how many `int` slots the heap block has room for.
- **`size`**: how many of those slots hold real values.

Trace the pushes, with the growth rule "when full, double the capacity, starting at 4":

| push # | `size` before | `cap` before | full? | `cap` after | `size` after |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | yes (0 == 0) | 4 | 1 |
| 2 | 1 | 4 | no | 4 | 2 |
| 4 | 3 | 4 | no | 4 | 4 |
| 5 | 4 | 4 | **yes** | 8 | 5 |
| 9 | 8 | 8 | **yes** | 16 | 9 |

Each growth is one `realloc`. Doubling means growth is rare. Pushes 5 through 8 cost no allocation at all.

#### Representational: the structure, drawn

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 190" role="img" aria-labelledby="vt">  
 <title id="vt">(svg_diagram) IntVec header on the stack pointing to a heap block with cap 4: three live slots and one spare slot</title>  
 <rect x="10" y="35" width="160" height="100" fill="`#eef3fb`" stroke="#223" />  
 <text x="20" y="55" font-family="monospace" font-size="13" fill="#111">IntVec v (stack)</text>  
 <text x="20" y="80" font-family="monospace" font-size="13" fill="#111">data</text>  
 <text x="20" y="102" font-family="monospace" font-size="13" fill="#111">size = 3</text>  
 <text x="20" y="124" font-family="monospace" font-size="13" fill="#111">cap = 4</text>  
 <line x1="70" y1="77" x2="245" y2="77" stroke="#223" stroke-width="2" marker-end="url(#ah)" />  
 <text x="250" y="28" font-family="monospace" font-size="12" fill="#111">heap block: cap * sizeof(int) = 16 bytes</text>  
 <rect x="250" y="50" width="62" height="55" fill="`#cfe8cf`" stroke="#223" />  
 <rect x="312" y="50" width="62" height="55" fill="`#cfe8cf`" stroke="#223" />  
 <rect x="374" y="50" width="62" height="55" fill="`#cfe8cf`" stroke="#223" />  
 <rect x="436" y="50" width="62" height="55" fill="`#eeeeee`" stroke="#223" stroke-dasharray="5,3" />  
 <text x="274" y="84" font-family="monospace" font-size="16" fill="#111">7</text>  
 <text x="336" y="84" font-family="monospace" font-size="16" fill="#111">5</text>  
 <text x="398" y="84" font-family="monospace" font-size="16" fill="#111">9</text>  
 <text x="462" y="84" font-family="monospace" font-size="16" fill="#111">?</text>  
 <text x="250" y="124" font-family="monospace" font-size="11" fill="#111">data[0]</text>  
 <text x="312" y="124" font-family="monospace" font-size="11" fill="#111">data[1]</text>  
 <text x="374" y="124" font-family="monospace" font-size="11" fill="#111">data[2]</text>  
 <text x="436" y="124" font-family="monospace" font-size="11" fill="#111">data[3]</text>  
 <text x="250" y="150" font-family="monospace" font-size="12" fill="#111">live: slots 0..size-1</text>  
 <text x="250" y="168" font-family="monospace" font-size="12" fill="#111">spare (allocated, not live): slots size..cap-1</text>  
</svg>

A linked list uses the same idea with a different shape. Each item gets its own heap block (a **node**) holding a value and a `next` pointer, and the header holds only the first node's address (`head`):

```mermaid
graph LR
  H["IntList l (stack)<br/>head, size = 3"] --> A["Node A (heap, 16 B)<br/>value = 7"]
  A -- next --> B["Node B (heap, 16 B)<br/>value = 5"]
  B -- next --> C["Node C (heap, 16 B)<br/>value = 9"]
  C -- next --> N["NULL"]
```

Each node is 16 bytes on x86-64: a 4-byte `int`, 4 bytes of padding, and an 8-byte pointer. This is the padding and alignment you met in the struct units.

#### Abstract: the invariants

| Container | Invariant (true on entry and exit of every function) | Why it matters |
| --- | --- | --- |
| Vector | **V1** `size <= cap` | A push writes at `data[size]`, so this keeps the write inside the block. |
| Vector | **V2** `cap == 0` exactly when `data == NULL` | `free(NULL)` is legal, and a nonzero `cap` with a dangling `data` is not. |
| Vector | **V3** slots `0..size-1` hold real values; the header exclusively owns the block | Pop and read are safe, and there is exactly one `free` to do. |
| List | **L1** `size` equals the number of nodes reachable from `head` | Counting and iteration agree. |
| List | **L2** the last node's `next` is `NULL`; there are no cycles | Every walk terminates. |
| List | **L3** `head == NULL` exactly when `size == 0` | An empty list has one representation. |
| List | **L4** every node was allocated once and is freed once | No leaks, no double free. |

**Rule of thumb:** write the invariants *before* the code. Each function then has a clear job, which is to take a container satisfying them and hand back one that still does.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: build and audit `IntVec`

Create three files. Every choice is annotated with its causal reason.

**`vec.h`** (the invariants live next to the struct, because that is where a future maintainer looks):

```c
#ifndef VEC_H
#define VEC_H
#include <stddef.h>

typedef struct {
    int    *data;  /* heap block, or NULL when cap == 0          */
    size_t  size;  /* live elements.            Invariant: size <= cap */
    size_t  cap;   /* allocated slots.   cap == 0  <=>  data == NULL   */
} IntVec;

void vec_init(IntVec *v);
int  vec_push(IntVec *v, int value);  /* 0 ok, -1 on allocation failure */
int  vec_pop(IntVec *v, int *out);    /* 0 ok, -1 if empty              */
void vec_destroy(IntVec *v);          /* frees; safe on an empty vector */
#endif
```

**`vec.c`:**

```c
#include <stdlib.h>
#include <stdint.h>
#include "vec.h"

void vec_init(IntVec *v)
{
    v->data = NULL;   /* establishes V2 for cap == 0 */
    v->size = 0;
    v->cap  = 0;
}

int vec_push(IntVec *v, int value)
{
    if (v->size == v->cap) {                       /* full: V1 is about to be at risk */
        if (v->cap > (SIZE_MAX / sizeof(int)) / 2) /* 1 */
            return -1;
        size_t new_cap = (v->cap == 0) ? 4 : v->cap * 2;
        int *bigger = realloc(v->data, new_cap * sizeof *bigger);  /* 2 */
        if (bigger == NULL)
            return -1;                             /* 3 */
        v->data = bigger;
        v->cap  = new_cap;
    }
    v->data[v->size] = value;                      /* 4 */
    v->size++;
    return 0;
}

int vec_pop(IntVec *v, int *out)
{
    if (v->size == 0)
        return -1;
    v->size--;                                     /* 5 */
    *out = v->data[v->size];
    return 0;
}

void vec_destroy(IntVec *v)
{
    free(v->data);                                 /* 6 */
    v->data = NULL;
    v->size = 0;
    v->cap  = 0;
}
```

**Why each numbered line is there:**

1. Unsigned multiplication wraps silently (defined, but wrong). Without this guard, a huge `cap * 2` could wrap to a tiny number, `realloc` would succeed, and the next write would land outside the block. This is the wraparound you studied, now producing a heap bug.
2. `sizeof *bigger` follows the type of the pointer, so changing `int` later cannot desynchronize the size. The result goes into a *temporary* because `realloc` returns `NULL` on failure while the old block is still valid.
3. On failure, `v->data` still points at the old valid block and `cap` is unchanged, so V1 to V3 still hold. Writing `v->data = realloc(v->data, ...)` directly would overwrite the only pointer to that block with `NULL`, leaking it.
4. Write first, then increment. Between those two lines `size <= cap` still holds, so the invariant is never broken.
5. Decrement first, so `size` indexes the last live element. Pop does not shrink the block. `cap` stays, and spare slots are allowed by V1.
6. `free(NULL)` does nothing, so destroying an empty or already-destroyed vector is safe. Resetting the fields makes a second destroy harmless and turns a later accidental use into a crash you can see, instead of a use of freed memory that looks like it works.

**`test_vec.c`** (it checks invariants after every mutation, so a break is caught at the first bad step):

```c
#include <stdio.h>
#include "vec.h"

static int failures = 0;

static void check(int cond, const char *what)
{
    if (!cond) { printf("FAIL: %s\n", what); failures++; }
}

static void check_invariants(const IntVec *v)
{
    check(v->size <= v->cap, "V1: size <= cap");
    check((v->cap == 0) == (v->data == NULL), "V2: cap==0 iff data==NULL");
}

int main(void)
{
    IntVec v;
    vec_init(&v);
    check_invariants(&v);

    for (int i = 0; i < 100; i++) {
        check(vec_push(&v, i * 3) == 0, "push succeeds");
        check_invariants(&v);
    }
    check(v.size == 100, "size after 100 pushes");
    check(v.data[99] == 297, "last element value");

    int out = -1;
    for (int i = 99; i >= 0; i--) {
        check(vec_pop(&v, &out) == 0, "pop succeeds");
        check(out == i * 3, "pop returns values in reverse order");
    }
    check(vec_pop(&v, &out) == -1, "pop on empty fails");
    check_invariants(&v);

    vec_destroy(&v);
    check_invariants(&v);

    if (failures == 0) printf("all tests passed\n");
    return failures == 0 ? 0 : 1;
}
```

**`Makefile`** (recipe lines must begin with a Tab character):

```make
CC     = gcc
CFLAGS = -std=c11 -Wall -Wextra -g -O0

test_vec: test_vec.c vec.c vec.h
	$(CC) $(CFLAGS) -o $@ test_vec.c vec.c

test_vec_asan: test_vec.c vec.c vec.h
	$(CC) $(CFLAGS) -fsanitize=address,undefined -fno-omit-frame-pointer -o $@ test_vec.c vec.c

audit: test_vec test_vec_asan
	./test_vec
	./test_vec_asan
	valgrind --leak-check=full --show-leak-kinds=all --error-exitcode=1 ./test_vec

.PHONY: audit
```

#### The audit workflow (concept 2)

| Step | Command | What it proves |
| --- | --- | --- |
| 1. Behavior | `./test_vec` | Values are right. It says nothing about memory. |
| 2. Fast audit | `./test_vec_asan` | No out-of-bounds or freed-memory access, no undefined behavior, and (on Linux x86-64) leaks reported at exit. |
| 3. Independent audit | `valgrind ... ./test_vec` | A second tool that works differently, run on an unsanitized binary. It also catches uninitialized reads. |
| 4. Deliberate break | Remove one `free`, rerun | Proves the audit *can* fail. An audit you have never seen fail is unverified. |

Do not run Valgrind on the ASan binary. Both tools hook allocation, and they conflict. Also, an audit only covers code that *ran*, so the tests must exercise empty, growing, full, and destroyed states.

Run `make audit`. A clean Valgrind run ends like this (abridged; allocation counts vary by system):

```
HEAP SUMMARY:
    in use at exit: 0 bytes in 0 blocks
  total heap usage: N allocs, N frees, ... bytes allocated
All heap blocks were freed -- no leaks are possible
ERROR SUMMARY: 0 errors from 0 contexts
```

What matters is that the allocs and frees counts are **equal** and the last line says no leaks are possible.

#### Misconception repair 1: "My tests passed, so it's leak-free"

Now do step 4. Delete only the line `free(v->data);` from `vec_destroy` and rebuild. The test program still prints `all tests passed` and exits 0, which is what you predicted at the start. Valgrind now reports:

```
512 bytes in 1 blocks are definitely lost
   at realloc ... by vec_push (vec.c:...) by main (test_vec.c:...)
LEAK SUMMARY: definitely lost: 512 bytes in 1 blocks
```

The 512 bytes is $128 \times 4$, the final capacity times `sizeof(int)`. The block is *definitely* lost because `destroy` also set `data = NULL`, so nothing points at it any more. ASan's leak checker reports the same thing as `Direct leak of 512 byte(s) in 1 object(s)`. The stack trace names the *allocation site* (`vec_push`), but the bug is in the *missing free* in `vec_destroy`. A leak report tells you who allocated, and you must then ask who owned it. Restore the `free` before moving on.

#### Worked example: list push and destroy

Same method, now for `IntList`. The invariants L1 to L4 from the table apply.

```c
typedef struct Node {
    int          value;
    struct Node *next;
} Node;

typedef struct {
    Node  *head;
    size_t size;
} IntList;

void list_init(IntList *l) { l->head = NULL; l->size = 0; }

int list_push_front(IntList *l, int value)
{
    Node *n = malloc(sizeof *n);
    if (n == NULL) return -1;
    n->value = value;
    n->next  = l->head;   /* step 1: new node points at the old first node */
    l->head  = n;         /* step 2: header points at the new node         */
    l->size++;
    return 0;
}

void list_destroy(IntList *l)
{
    Node *cur = l->head;
    while (cur != NULL) {
        Node *next = cur->next;   /* read BEFORE free: freed memory must not be read */
        free(cur);
        cur = next;
    }
    l->head = NULL;
    l->size = 0;
}
```

**Why the order matters:** in `push_front`, swapping steps 1 and 2 would set `head = n` first, then copy `n->next = l->head`, so the new node would point at itself and the old list would be unreachable. In `destroy`, `free(cur); cur = cur->next;` reads memory you just gave back, which is a use-after-free.

#### Misconception repair 2: "Freeing the head frees the whole list"

> [!question] Predict: free only the head  
> `list_init` a list, push three values, then call just `free(l.head);` and exit without any other cleanup. Valgrind's leak summary: how many blocks are freed, how many are lost, and in which categories? (Each node is 16 bytes.)

> [!check]- Answer & Why  
> One block is freed (the head node). The other two nodes leak: **16 bytes in 1 block definitely lost** (the second node) and **16 bytes in 1 block indirectly lost** (the third node).
>
> **Why:** `free` releases exactly the one block whose address you pass. It never follows `next`. The second node is lost because the only pointer to it lived inside the freed head. The third node is only reachable *through* the lost second node, so it is *indirectly* lost. Fixing the second node fixes the third, which is why Valgrind separates the two categories. The real cure is the loop in `list_destroy`, where each block is freed individually.

#### Faded practice 1: insert at the tail

Complete `list_push_back`. The invariants L1 to L3 constrain every blank.

> [!question] Fill in A, B, C, D
>
> 
>
```c
int list_push_back(IntList *l, int value)
{
    Node *n = malloc(sizeof *n);
    if (n == NULL) return -1;
    n->value = value;
    n->next  = /* A */;
    if (l->head == NULL) {
        l->head = /* B */;
    } else {
        Node *last = l->head;
        while (/* C */)
            last = last->next;
        last->next = /* D */;
    }
    l->size++;
    return 0;
}
```

> [!check]- Answer & Why  
> **A** = `NULL`. **B** = `n`. **C** = `last->next != NULL`. **D** = `n`.
>
> **Why:** the new node becomes the last one, so L2 requires its `next` to be `NULL` (A). In an empty list L3 says `head` must point at the new node (B). Otherwise walk until the node whose `next` is `NULL`, which is the last node (C). Testing `last != NULL` instead would walk off the end, and `last` would be `NULL` when you try to use it. Then link the new node after it (D). `size++` keeps L1 true.

#### Faded practice 2: remove the first match

This one uses the pointer-to-pointer idea from ch03.it05. `link` holds the *address of the pointer that points at the current node*, first `&l->head`, then `&node->next`. Unlinking then needs no special case for the head.

> [!question] Fill in A, B, C, D, E
>
> 
>
```c
int list_remove_value(IntList *l, int value)   /* 0 removed, -1 not found */
{
    Node **link = &l->head;
    while (*link != NULL && (*link)->value != /* A */)
        link = /* B */;
    if (*link == NULL)
        return /* C */;
    Node *victim = *link;
    *link = /* D */;
    free(/* E */);
    l->size--;
    return 0;
}
```

> [!check]- Answer & Why  
> **A** = `value`. **B** = `&(*link)->next`. **C** = `-1`. **D** = `victim->next`. **E** = `victim`.
>
> **Why:** the loop advances while the current node is not a match (A) by moving `link` to the address of that node's `next` field (B). Reaching `NULL` means no match (C). To unlink, overwrite the pointer that was aimed at the victim so it skips ahead to `victim->next` (D). This preserves L1 and L2. Only after the list no longer references the victim do you free it (E). Reversing D and E would read `victim->next` from freed memory. If the victim was the head, `link` was `&l->head`, so the header itself was updated and L3 still holds once `size` is decremented.

---

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> Explain, in your own words, why a passing test suite cannot show a container is leak-free, and why the workflow runs *both* ASan and Valgrind instead of one.

> [!check]- Answer & Why  
> Tests observe the container only through values returned by its API. A leak is a block that the program no longer references but never freed, and no API call exposes that. Only a tool that records every allocation and checks at exit what is still unfreed can see it. The audit also covers only code that actually ran, so the tests must exercise empty, growing, removing, and destroyed states.
>
> The two tools detect through different mechanisms. ASan is compiled into the program (redzones, a quarantine of freed blocks), so it is fast and good at stack and global overflows. Valgrind runs the unmodified binary on a simulated CPU, so it independently catches uninitialized-value use and gives the categorized leak report. They overlap on heap bugs, and agreement between them is strong evidence.

> [!question] Transfer: ownership in a different container  
> Suppose your vector stores `char *` values, each a heap string made by the caller's `malloc`, and the container *owns* them. `vec_destroy` only frees `data`. (1) What does Valgrind report for 50 pushed strings? (2) What invariant do you add, and what must `vec_destroy` do?

> [!check]- Answer & Why  
> (1) Each of the 50 strings is reported *definitely lost*. Their only references lived in the freed `data` block, which nothing scans, so they are not even "indirectly" lost. (2) Add an ownership invariant: *every pointer in `data[0..size-1]` is a unique heap block owned by the vector.* `vec_destroy` must loop over those slots calling `free` on each one *before* freeing `data` itself, and `vec_pop` must hand ownership to the caller instead of freeing. The invariant makes the cleanup rule mechanical.

> [!question] Capstone gate (unaided, from a blank file)  
> **Do this without looking at the answer.** Write a **string-keyed integer map stored as a singly linked list** (`StrMap`), or a string-keyed vector if you prefer, with these functions: `smap_init`, `smap_put(m, key, value)` (insert, or update if the key exists, and *copy* the key onto the heap), `smap_get(m, key)` (returns `int *`, or `NULL`), `smap_remove(m, key)`, `smap_destroy`.
>
> 1. Write the invariants as comments first (size equals node count, every key is an owned heap string, and so on).
> 2. Write `smap.h`, `smap.c`, `test_smap.c`, and a Makefile with an `audit` target as above. The tests must cover: empty map, three inserts, update of an existing key, `get` on a missing key, removal of the head, a middle node, the last node, and a missing key, and `destroy` on both an empty and a full map. Call an invariant checker after every mutation.
> 3. Achieve **zero** errors and zero leaks under both ASan/UBSan and Valgrind.
> 4. Then break it deliberately **three different ways**, run the audit each time, record which tool reported what, fix it, and confirm the audit is clean again.

> [!check]- Answer & Why  
> **One reference solution** (compare after you have your own working version):
>
> 
>
```c
/* smap.h */
typedef struct Entry {
    char         *key;    /* owned: heap copy                  */
    int           value;
    struct Entry *next;
} Entry;
typedef struct { Entry *head; size_t size; } StrMap;
/* S1: size == number of nodes.  S2: every key is a unique, owned heap string.
   S3: head == NULL iff size == 0.  S4: list ends in NULL, no cycles. */
```
>
> 
>
```c
/* smap.c */
#include <stdlib.h>
#include <string.h>
#include "smap.h"

static char *str_dup(const char *s)
{
    size_t len = strlen(s);
    char *copy = malloc(len + 1);          /* +1 for the terminator */
    if (copy == NULL) return NULL;
    memcpy(copy, s, len + 1);
    return copy;
}

void smap_init(StrMap *m) { m->head = NULL; m->size = 0; }

static Entry *find(const StrMap *m, const char *key)
{
    for (Entry *e = m->head; e != NULL; e = e->next)
        if (strcmp(e->key, key) == 0) return e;
    return NULL;
}

int smap_put(StrMap *m, const char *key, int value)
{
    Entry *e = find(m, key);
    if (e != NULL) { e->value = value; return 0; }
    e = malloc(sizeof *e);
    if (e == NULL) return -1;
    e->key = str_dup(key);
    if (e->key == NULL) { free(e); return -1; }   /* undo the first allocation */
    e->value = value;
    e->next  = m->head;
    m->head  = e;
    m->size++;
    return 0;
}

int *smap_get(StrMap *m, const char *key)
{
    Entry *e = find(m, key);
    return e ? &e->value : NULL;
}

int smap_remove(StrMap *m, const char *key)
{
    Entry **link = &m->head;
    while (*link != NULL && strcmp((*link)->key, key) != 0)
        link = &(*link)->next;
    if (*link == NULL) return -1;
    Entry *victim = *link;
    *link = victim->next;       /* unlink first */
    free(victim->key);          /* then free what the node owns... */
    free(victim);               /* ...then the node itself */
    m->size--;
    return 0;
}

void smap_destroy(StrMap *m)
{
    Entry *cur = m->head;
    while (cur != NULL) {
        Entry *next = cur->next;
        free(cur->key);
        free(cur);
        cur = next;
    }
    m->head = NULL;
    m->size = 0;
}
```
>
> **Key design points:** the map owns *two* allocations per entry (node and key), so remove and destroy each free both. `smap_put` has an error path that frees the node if the key copy fails (the single-exit cleanup idea from ch04.it04, done here with an early return). The invariant checker for tests walks the list, counts nodes, compares to `size`, and checks `(head == NULL) == (size == 0)`.
>
> **Three deliberate breaks, and what the audit says** (exact wording varies by tool version):
>
| Break | Edit | Test output | ASan/LSan | Valgrind |
| --- | --- | --- | --- | --- |
| 1. Leak | Delete `free(victim->key);` in `smap_remove` | Still passes | `Direct leak of N byte(s)`, allocated in `str_dup` | `N bytes in 1 blocks are definitely lost`, allocated via `str_dup` from `smap_put` |
| 2. Use-after-free | In `smap_destroy`, use `free(cur->key); free(cur); cur = cur->next;` | May pass or crash, depending on what reuses the memory | `heap-use-after-free`, READ of size 8, with three stacks: access, freed-by, allocated-by | `Invalid read of size 8 ... 16 bytes inside a block of size 24 free'd` |
| 3. Off-by-one | `malloc(len)` instead of `malloc(len + 1)` in `str_dup` | Usually passes silently (the allocator rounds block sizes up) | `heap-buffer-overflow`, WRITE from `memcpy`, `0 bytes after` the region | `Invalid write` inside `memcpy`, address `0 bytes after a block of size N alloc'd` |
>
> **Why these are the right three:** each is a different failure class (lost ownership, lifetime ended too early, bounds), and in each the ordinary test is the *weakest* detector. In break 2, the "16 bytes inside a block of size 24" is `offsetof(Entry, next)` inside `sizeof(Entry)`: 8-byte pointer, 4-byte int, 4 bytes padding, then the pointer at offset 16. Seeing that number match your struct layout is how you confirm you diagnosed the right line. After each fix, rerun `make audit` and require a clean result before the next break.
>
> **Gate rubric (all required):** invariants written before code; every test case listed above present; clean ASan/UBSan and Valgrind (allocs equal frees); three distinct breaks each detected by at least one tool and fixed; a short note on which tool *first* caught each one.

---

### Retention Anchors

**Core primitives**

- A **container** is a header struct plus heap blocks it owns. An **invariant** is a fact about its fields that holds on entry and exit of every function.
- Vector: `size <= cap`, `cap == 0` iff `data == NULL`, one block owned. List: `size` equals node count, tail `next` is `NULL`, `head == NULL` iff empty, each node freed exactly once.
- **Test-driven leak audit:** behavior tests, then ASan/UBSan, then Valgrind, then a deliberate break to prove the audit can fail.

**Causal edges**

- `free(p)` releases the one block at `p`. It does not follow pointers inside it, so a container is cleaned up by a loop that frees each block it owns.
- Read `next` before freeing the node that holds it, and unlink before freeing.
- `realloc` goes through a temporary pointer, so failure leaves the original block and invariants intact.
- Tests see values and audits see memory, so a leak can pass every test.
- A leak report's allocation stack names the *allocator*, and you must decide which code *owned* the block.

**Boundary conditions**

- These invariants are **single-threaded**. A second thread looking at the container between "write element" and "increment size" would see a broken invariant. That is the subject of ch09.
- Pointers into `data` are invalidated by any `push` that grows the vector, because `realloc` may move the block.
- Audits only check executed paths, and ASan and Valgrind should not be run together on the same binary.
- Next, ch06.it01 (*System Calls and File Descriptors*) leaves the world of memory your program owns by itself.
