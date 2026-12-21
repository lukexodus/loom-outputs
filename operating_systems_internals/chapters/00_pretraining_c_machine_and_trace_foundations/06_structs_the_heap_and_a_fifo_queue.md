## Structs, the Heap, and a FIFO Queue

### Advance Organizer

**Goal.** Write `enqueue` (join the back of a line) and `dequeue` (leave from the front) in C from a blank file, correct when the line is empty and when it holds one item.

**Refresher (ch00.it05, Memory and Pointers).** A pointer is a variable that holds an address. `&x` gives the address of `x`, and `*p` reads or writes what lives at the address in `p`.

**When this procedure applies.** Use it when items must leave in the order they arrived and you do not know in advance how many there will be. That order is called **FIFO**: first in, first out. Operating systems keep many such waiting lines, and later chapters rely on you reading and writing them.

**The route:**

| Step | New tool | Question it answers |
| --- | --- | --- |
| 1 | `struct` | How do I keep related values together? |
| 2 | `malloc` / `free` | How do I make a record that outlives the function that made it? |
| 3 | Linked-list FIFO queue | How do I keep records in arrival order? |

> [!question] Entry Prediction  
> This function tries to clear the caller's pointer.
>
> 
>
```c
void try_to_clear(int *x) { x = NULL; }   /* NULL: "points to nothing" */
```
>
> A caller has a pointer `p` that holds some address, and calls `try_to_clear(p)`.
>
> 1. Is `p` now `NULL`?
> 2. C's `free(p)` gives memory back. It receives `p` the same way. Can `free` set your `p` to `NULL`?

> [!check]- Answer & Why
>
> 1. **No.** C passes arguments by value, so `x` is a *copy* of `p`. Assigning to `x` changes only the copy.
> 2. **No.** `free` also receives a copy of the address. It can release the block at that address, but it has no way to reach your variable `p`.
>
> Many people expect `free(p)` to "empty" `p`. It does not. This matters for the one-item queue later in this unit.

---

### Conceptual Why + Worked Example

#### 1. A struct keeps one item's values together

Suppose each waiting job has an id number, and each job must also remember which job is behind it. A **struct** is a type you define that bundles named values, called **fields**, into one record.

```c
struct job {
    int id;            /* which job this is */
    struct job *next;  /* address of the job behind it, or NULL */
};
```

There are two ways to reach a field:

| You have | Write | Example |
| --- | --- | --- |
| the record itself | `.` | `struct job j; j.id = 7;` |
| a pointer to the record | `->` | `struct job *p = &j; p->id = 8;` |

`p->id` is shorthand for `(*p).id`: follow the pointer, then pick the field.

**In memory**, a record is a run of bytes. On a typical 64-bit Linux system (where an address takes 8 bytes), one `struct job` looks like this:

| Byte offset | 0–3 | 4–7 | 8–15 |
| --- | --- | --- | --- |
| Contents | `id` | unused gap | `next` |

The compiler may leave gaps (**padding**) so that fields start at convenient addresses. So never add up field sizes by hand. `sizeof(struct job)` asks the compiler for the true size, which is 16 here.

#### 2. `malloc` and `free` control how long a record lives

A variable declared inside a function disappears when that function returns. A queue needs each job to survive after `enqueue` has returned.

The **heap** is a region of memory where your program requests blocks that stay reserved until it gives them back.

| Call (from `<stdlib.h>`) | What it does | Your duty |
| --- | --- | --- |
| `malloc(n)` | Reserves `n` bytes and returns the address of the first, or `NULL` if it cannot | Check for `NULL`. Fill the block before reading it, because its starting contents are garbage |
| `free(p)` | Gives back the block that starts at `p` | Pass exactly an address that `malloc` returned, and only once |

A block that you never free is a **leak**: it stays reserved while your program keeps going. (`free(NULL)` is allowed and does nothing.)

```c
struct job *p = malloc(sizeof *p);  /* room for what p points to */
if (p == NULL) { /* report failure and stop using p */ }
p->id = 7;
p->next = NULL;
free(p);                            /* the record is gone */
```

#### 3. After `free`, the pointer is dangling

`free(p)` does not assign anything to `p`. The variable is left referring to memory that is no longer yours. Such a pointer is called **dangling**.

```mermaid
flowchart LR
    subgraph before["Before free(p)"]
        p1["variable p: address A"] --> b1["block at A: yours"]
    end
    subgraph after["After free(p)"]
        p2["variable p: not set to NULL"] -.->|dangling| b2["block at A: no longer yours"]
    end
```

Using a dangling pointer is **undefined behavior**: C promises nothing. The program might crash, read wrong data, or seem to work.

**Runnable experiment.** This program is wrong on purpose. Save it as `uaf.c`.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *p = malloc(sizeof *p);
    if (p == NULL)
        return 1;
    *p = 7;
    free(p);
    printf("%d\n", *p);   /* BUG: use after free */
    return 0;
}
```

```bash
gcc -Wall -Wextra -g -fsanitize=address uaf.c -o uaf && ./uaf
```

The option `-fsanitize=address` adds memory checks to your program (the tool is called AddressSanitizer). Expect a report containing `heap-use-after-free`. Your compiler may also warn about it. The report shows that the program reached into the freed block. Had `p` been set to `NULL`, you would see a crash at address zero instead.

#### 4. The queue: records chained by their `next` fields

A **linked list** is a chain of records in which each one holds the address of the following one. To use it as a queue, remember both ends:

```c
struct queue {
    struct job *head;  /* front: next to leave */
    struct job *tail;  /* back: most recent arrival */
};
```

Here is job 7 followed by job 8. The letters A and B stand for block addresses.

```mermaid
flowchart LR
    H["q.head"] --> A["block A: id 7"]
    A -->|next| B["block B: id 8"]
    T["q.tail"] --> B
    B -->|next| N["NULL"]
```

**Why this shape?**

- Jobs join at the tail. Because `tail` is stored, you never have to walk the whole chain to find the back.
- Jobs leave from the head. The leaving record's `next` tells you who is first now.
- Doing it the other way round is awkward: links point only forward, so removing the last record means walking the chain to find the one before it.

**The rules that must be true before and after every operation** (the *invariants*):

| Queue holds | `head` | `tail` | Also true |
| --- | --- | --- | --- |
| 0 jobs | `NULL` | `NULL` |  |
| 1 job | that job | the same job | its `next` is `NULL` |
| 2 or more | oldest | newest | `tail->next` is `NULL` |

Every line of queue code exists to keep this table true.

#### 5. Worked example: `enqueue`

**Plan:** make the record, fill it, link it in, then move `tail`.

```c
#include <stdio.h>
#include <stdlib.h>

struct job   { int id; struct job *next; };
struct queue { struct job *head; struct job *tail; };

/* Returns 0 on success, -1 if no memory is available. */
int enqueue(struct queue *q, int id)
{
    /* Heap, because the job must survive this function.
       q is a pointer so that we change the caller's queue, not a copy. */
    struct job *n = malloc(sizeof *n);
    if (n == NULL)
        return -1;              /* queue is left untouched */

    n->id = id;                 /* fill every field before linking */
    n->next = NULL;             /* the newest job has nobody behind it */

    if (q->tail == NULL)        /* empty: there is no old last job */
        q->head = n;            /*   the new job is also the front */
    else                        /* non-empty */
        q->tail->next = n;      /*   old last job now leads to n */

    q->tail = n;                /* both cases: n is the new back */
    return 0;
}
```

The order of the last two steps matters. `q->tail->next = n` needs the **old** tail, so it must happen before `q->tail = n`.

**Trace** of two calls on a queue that starts with `struct queue q = { NULL, NULL };` (this sets `head`, then `tail`):

| Step | `q.head` | `q.tail` | Chain from head |
| --- | --- | --- | --- |
| start | `NULL` | `NULL` | (empty) |
| `enqueue(&q, 7)`: empty branch | A | A | 7 → `NULL` |
| `enqueue(&q, 8)`: else branch | A | B | 7 → 8 → `NULL` |

---

### Faded Example

Now complete `dequeue`. It removes the front job, hands its id back through `id_out`, and returns 0. If the queue is empty it returns -1. The result and the id travel separately so that no id value has to mean "empty."

> [!question] Fill the four blanks
>
> 
>
```c
int dequeue(struct queue *q, int *id_out)
{
    if (q->head == NULL)
        return -1;                 /* empty: given */

    struct job *first = q->head;   /* keep hold of the leaving job */
    *id_out = ________;            /* (1) */
    q->head = ________;            /* (2) */
    if (q->head == NULL)           /* it was the only job */
        ________;                  /* (3) */
    ________;                      /* (4) */
    return 0;
}
```
>
> Before opening the key, say why blank (4) must come after blanks (1) and (2).

> [!check]- Answer & Why
>
> 1. `first->id`: copy the value out while the record still exists.
> 2. `first->next`: the second job becomes the front. If there is no second job, this is `NULL`.
> 3. `q->tail = NULL`: `tail` still holds the address of the leaving job. Without this line it would dangle after blank (4).
> 4. `free(first)`: give the record back.
>
> **Order:** blanks (1) and (2) read fields *inside* the block. Reading them after `free` is a use after free.
>
> **Why `first = NULL` would not replace blank (3):** it changes only the variable `first`. `q->tail` is a separate copy of the same address and would still dangle.

**Test your answer.** Put your `dequeue` below `enqueue` in `queue.c`, then add:

```c
int main(void)
{
    struct queue q = { NULL, NULL };
    if (enqueue(&q, 7) != 0 || enqueue(&q, 8) != 0)
        return 1;
    int id;
    while (dequeue(&q, &id) == 0)
        printf("%d\n", id);
    return 0;
}
```

```bash
gcc -std=c11 -Wall -Wextra -g -fsanitize=address queue.c -o queue && ./queue
```

You should see `7` then `8`, with no warnings and no sanitizer report. On Linux, this option also reports leaks when the program ends.

```mermaid
flowchart TB
    subgraph one["One job"]
        H1["head"] --> A1["block A: id 8"]
        T1["tail"] --> A1
    end
    subgraph none["After dequeue: empty"]
        H2["head"] --> N1["NULL"]
        T2["tail"] --> N2["NULL"]
    end
    one -->|"update head AND tail, then free A"| none
```

---

### Boundary Conditions & Failure Modes

#### Coding mistakes

| Mistake | What goes wrong |
| --- | --- |
| `dequeue` without the empty check | Follows `NULL`: undefined behavior, typically a crash |
| Forgetting `n->next = NULL` | The last job's `next` is garbage, and a later `dequeue` puts that garbage in `head` |
| `free(first)` before reading `first->next` | Use after free |
| `malloc(sizeof n)` instead of `malloc(sizeof *n)` | Reserves room for an address (8 bytes), not a record (16 bytes) |
| Freeing the same block twice | Undefined behavior |
| `struct queue copy = q;` | Copies only the two addresses. Both queues now share the same jobs |

> [!question] Predict the damage  
> Someone deletes the two "it was the only job" lines from `dequeue`. Then this happens: `enqueue(&q, 7)`, `dequeue(&q, &id)`, `enqueue(&q, 9)`, `dequeue(&q, &id)`. What does the last call return?

> [!check]- Answer & Why  
> It returns **-1 (empty)**, although job 9 was just added.
>
> - After the first `dequeue`, `head` is `NULL`, but `tail` still holds A, which has been freed.
> - `enqueue(&q, 9)` sees `tail != NULL` and takes the non-empty branch. It writes into freed block A, then moves `tail` to the new record.
> - `head` is never set, so `dequeue` sees an empty queue. Job 9 is unreachable from the front.
>
> The fault is in the first `dequeue`, but the symptom appears two calls later. Checking the invariant table after each call finds it at once.

#### Where the model itself stops working

This code is correct **only if each operation finishes before the next one on the same queue begins**. Chapter 5 shows how that can fail to hold. For now, just suppose the lines of two `enqueue` calls got mixed, starting with only job A in the queue:

| Order | Call 1 (adding B) | Call 2 (adding C) | Result |
| --- | --- | --- | --- |
| 1 | `q->tail->next = n;` |  | A leads to B |
| 2 |  | `q->tail->next = n;` | A leads to C, so B is cut off |
| 3 | `q->tail = n;` |  | `tail` is B |
| 4 |  | `q->tail = n;` | `tail` is C |

Both calls used the same old tail. Job B is lost, even though each function is correct on its own. Do not try to fix this yet; the tools come in Chapter 5.

---

### Exit Check (Unassisted Problem & Transfer)

Close the code above before you start.

> [!question] Problem 1: write it from a blank file  
> Each job now has two values, `int id` and `int work` (units of work remaining).
>
> Write both structs, `enqueue`, `dequeue`, and a `main` that does the following in order, printing each result:
>
> 1. dequeue from the empty queue
> 2. enqueue (1, 5), then dequeue
> 3. enqueue (2, 3), then enqueue (3, 4)
> 4. dequeue three times
>
> **Pass condition:** correct output, no compiler warnings, and no sanitizer report.

> [!check]- Answer & Why
>
> 
>
```c
#include <stdio.h>
#include <stdlib.h>

struct job   { int id; int work; struct job *next; };
struct queue { struct job *head; struct job *tail; };

int enqueue(struct queue *q, int id, int work)
{
    struct job *n = malloc(sizeof *n);
    if (n == NULL)
        return -1;
    n->id = id;
    n->work = work;
    n->next = NULL;
    if (q->tail == NULL)
        q->head = n;
    else
        q->tail->next = n;
    q->tail = n;
    return 0;
}

int dequeue(struct queue *q, int *id_out, int *work_out)
{
    struct job *first = q->head;
    if (first == NULL)
        return -1;
    *id_out = first->id;
    *work_out = first->work;
    q->head = first->next;
    if (q->head == NULL)
        q->tail = NULL;
    free(first);
    return 0;
}

static void show(struct queue *q)
{
    int id, work;
    if (dequeue(q, &id, &work) == 0)
        printf("id=%d work=%d\n", id, work);
    else
        printf("empty\n");
}

int main(void)
{
    struct queue q = { NULL, NULL };
    show(&q);
    if (enqueue(&q, 1, 5) != 0) return 1;
    show(&q);
    if (enqueue(&q, 2, 3) != 0) return 1;
    if (enqueue(&q, 3, 4) != 0) return 1;
    show(&q);
    show(&q);
    show(&q);
    return 0;
}
```
>
> Expected output:
>
> 
>
```text
empty
id=1 work=5
id=2 work=3
id=3 work=4
empty
```
>
> **Why this test is useful:** step 1 checks the empty case. Step 2 drains a one-job queue, and step 3 then refills it, which exposes a forgotten `tail = NULL`. Step 4 checks arrival order. (`static` just keeps the helper private to this file.)

> [!question] Problem 2 (new case): send the front job to the back  
> Write `void rotate(struct queue *q)`. It moves the front job to the back **without calling `malloc` or `free`**. State what it does with 0, 1, and 3 jobs, and check the invariants for each.

> [!check]- Answer & Why
>
> 
>
```c
void rotate(struct queue *q)
{
    if (q->head == q->tail)      /* 0 jobs (NULL == NULL) or 1 job */
        return;
    struct job *first = q->head;
    q->head = first->next;       /* second job becomes the front */
    first->next = NULL;          /* first is about to be last */
    q->tail->next = first;       /* old last job leads to it */
    q->tail = first;
}
```
>
| Jobs before | After |
| --- | --- |
| 0 | unchanged (empty) |
| 1 | unchanged |
| 3: X, Y, Z | Y, Z, X, with `tail` at X and `X->next` equal to `NULL` |
>
> **Why the early return is needed:** with 0 jobs, `first->next` would follow `NULL`. With 1 job, `q->head = first->next` makes `head` `NULL` while `tail` still refers to the job, so the queue looks empty while holding a record.
>
> **Why no `malloc` or `free`:** the record already exists. Only the addresses that connect it need to change.

---

### Retention Anchors

**Decision triggers**

| When you see | Do |
| --- | --- |
| A record must outlive the function that creates it | `malloc` it, check for `NULL`, fill every field |
| You are removing a record | Copy out what you need, repair all links, then `free` |
| You change `head` or `tail` | Ask: did the queue just become empty, or stop being empty? |

**Invariants**

- Empty means `head` and `tail` are both `NULL`.
- One job means `head == tail`.
- In a non-empty queue, `tail->next` is `NULL`.
- Each operation must finish before the next one on the same queue starts.

**Error traps**

- `free(p)` does **not** set `p` to `NULL`, because it only receives a copy of the address.
- Writing `p = NULL;` afterward clears that one variable. Other copies of the address still dangle.
- The one-job removal must update **two** pointers.
- `sizeof *n` is the record; `sizeof n` is only the address.

**Self-test for later:** tomorrow, on blank paper, draw the empty, one-job, and two-job pictures, then write both functions beneath them.

**Next (ch00.it07):** how a CPU runs a function.
