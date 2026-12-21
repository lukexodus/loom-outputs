## Invariants, Critical Sections, and Mutexes

### Advance Organizer

**Goal.** Given data shared between threads, you will write down what must be true about it, then place locks so that it is true whenever the lock is free.

**What you need from earlier units**

- **FIFO queue:** a first-in, first-out chain of heap nodes, where each node points to the next, `head` points to the oldest and `tail` to the newest.
- **Shared memory:** threads of one process can read and write the same bytes, their steps can interleave, and a read-modify-write such as `count++` can lose an update.

**When this procedure applies:** two or more threads can reach the same data at the same time, and at least one of them changes it.

The running example is the queue with one addition, a `count` of its nodes. The code assumes Linux and POSIX threads (`pthread`).

```c
struct node {
    int value;
    struct node *next;
};

struct queue {
    struct node *head;      /* oldest node, NULL if empty */
    struct node *tail;      /* newest node, NULL if empty */
    int count;              /* number of nodes            */
    pthread_mutex_t lock;   /* explained below            */
};
```

### Entry Prediction

Here is the non-empty case of `push` with **no locking**. `n` is a new node whose `next` is `NULL`.

```c
struct node *old = q->tail;   /* P1: find the last node   */
old->next = n;                /* P2: link the new node    */
q->tail = n;                  /* P3: move tail            */
q->count++;                   /* P4: count it             */
```

> [!question] Predict  
> The queue holds one node, 10. Thread A pushes 20 and thread B pushes 30. Steps run in this order: A:P1, B:P1, A:P2, B:P2, B:P3, A:P3, A:P4, B:P4.
>
> What do the chain from `head`, `tail`, and `count` look like at the end? What happens to a later push of 40?

> [!check]- Answer & Why
>
| Step | Chain from `head` | `tail` points to | `count` |
| --- | --- | --- | --- |
| Start | 10 | 10 | 1 |
| A:P1, B:P1 (both remember node 10) | 10 | 10 | 1 |
| A:P2 | 10 → 20 | 10 | 1 |
| B:P2 (overwrites A's link) | 10 → 30 | 10 | 1 |
| B:P3 | 10 → 30 | 30 | 1 |
| A:P3 | 10 → 30 | **20** | 1 |
| A:P4, B:P4 | 10 → 30 | **20** | **3** |
>
> 
>
```mermaid
flowchart LR
    H["head"] --> A["node 10"]
    A -->|next| B["node 30"]
    B -->|next| Z["NULL"]
    T["tail"] --> C["node 20, unreachable from head"]
    C -->|next| Y["NULL"]
```
>
> Two nodes are reachable, but `count` says 3. `tail` points to a node that is not in the chain.
>
> A later push links 40 after node 20, so 40 cannot be reached from `head` either. The damage from one unlucky moment carries into later operations that may run entirely alone.
>
> **Why it happened:** B acted on what it read in P1 after A had already changed the queue.

### Conceptual Why + Worked Example

#### Step 1: State the invariant

To say the queue is "broken", you need a statement of what "not broken" means. A **shared-data invariant** is a condition about shared data that every thread relies on being true when it starts an operation.

For this queue:

1. **Empty case:** if there are no nodes, `head` and `tail` are both `NULL`.
2. **Non-empty case:** following `next` from `head` reaches the node `tail` points to, and that node's `next` is `NULL`.
3. **Count:** `count` equals the number of nodes reachable from `head`.

The prediction trace violated clauses 2 and 3.

#### Step 2: Find where the invariant is temporarily false

Now run one correct `push` of 20 by itself.

| Point in `push` | Chain | `tail` | `count` | Invariant |
| --- | --- | --- | --- | --- |
| Before any change | 10 | 10 | 1 | true |
| After linking | 10 → 20 | 10 | 1 | **false** (clauses 2, 3) |
| After moving `tail` | 10 → 20 | 20 | 1 | **false** (clause 3) |
| After `count++` | 10 → 20 | 20 | 2 | true |

Even correct code must break the invariant for a moment, because it cannot change three things in one step. The fix is to stop other queue operations from running in the middle.

A **critical section** is a stretch of code that uses shared data and must not overlap with other such stretches on the same data. It begins at the first read you base a decision on, and it ends once the invariant is true again.

In `push`, it runs from testing `q->tail` through `count++`. Creating and filling the new node is outside it, because no other thread can reach that node yet.

#### Step 3: Enforce it with a mutex

A **mutex** (short for "mutual exclusion") is a variable that at most one thread can hold at a time. It has two operations.

- `pthread_mutex_lock(&m)`: if `m` is free, the caller now holds it. If another thread holds it, the caller is **blocked** until it can take the mutex.
- `pthread_mutex_unlock(&m)`: the holder gives up `m`, so a blocked thread can get it.

A lock does **not** turn off timer preemption. The scheduler can still switch out the holder in the middle of its critical section.

```mermaid
sequenceDiagram
    participant A as Thread A
    participant M as queue mutex
    participant B as Thread B
    A->>M: lock succeeds, A holds it
    Note over A: links node 20
    Note over A: timer preempts A, which still holds the mutex
    B->>M: lock
    Note over B: blocked
    Note over A: runs again, moves tail, updates count
    A->>M: unlock
    M-->>B: B can now take the mutex
    Note over B: sees a queue that satisfies the invariant
    B->>M: unlock
```

#### Step 4: The annotated solution

```c
int push(struct queue *q, int value) {
    struct node *n = malloc(sizeof *n);  /* outside: n is private   */
    if (n == NULL)
        return -1;                       /* nothing locked yet      */
    n->value = value;
    n->next = NULL;

    pthread_mutex_lock(&q->lock);        /* before first shared read */
    if (q->tail == NULL)
        q->head = n;                     /* empty queue             */
    else
        q->tail->next = n;               /* non-empty queue         */
    q->tail = n;
    q->count++;                          /* invariant true again    */
    pthread_mutex_unlock(&q->lock);      /* only now let others in  */
    return 0;
}
```

The lock protects the whole update, including the `if`. If the test were outside, its answer could be out of date by the time you acted on it.

> [!question] Check  
> Thread A is preempted while holding `q->lock`, with the invariant false. Thread B is scheduled and calls `push`. Can B see the half-updated queue?

> [!check]- Answer & Why  
> No. B can prepare its private node, but its `lock` call cannot succeed while A holds the mutex, so B blocks before reading `q->tail`. Preemption changes which thread is running, not which thread holds the mutex.

#### Step 5: Run it

Put the two `struct` definitions and `push` where the comment is.

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

/* struct node, struct queue, push() go here */

static struct queue q = { .lock = PTHREAD_MUTEX_INITIALIZER };

static void *producer(void *arg) {
    (void)arg;
    for (int i = 0; i < 100000; i++)
        if (push(&q, i) != 0)
            exit(1);
    return NULL;
}

int main(void) {
    pthread_t a, b;
    if (pthread_create(&a, NULL, producer, NULL) != 0 ||
        pthread_create(&b, NULL, producer, NULL) != 0)
        return 1;
    pthread_join(a, NULL);
    pthread_join(b, NULL);

    int nodes = 0;
    struct node *last = NULL;
    for (struct node *n = q.head; n != NULL; n = n->next) {
        nodes++;
        last = n;
    }
    printf("count=%d nodes=%d tail_ok=%d\n",
           q.count, nodes, last == q.tail);
    return 0;
}
```

Compile with `gcc -Wall -Wextra -pthread queue.c -o queue`. The locked version should print `count=200000 nodes=200000 tail_ok=1`.

Then delete the lock and unlock lines and run it several times. Wrong results can appear, but they vary by machine and may not show up. **A correct-looking run does not prove the code is correct.** Adding `-g -fsanitize=thread` to the compile command makes the program report conflicting unsynchronized accesses that it observes.

`main` reads the queue without locking. That is safe here only because both other threads have been joined, so nothing else can touch it.

### Faded Example

Complete `pop`, which removes and returns the oldest node, or returns `NULL` if the queue is empty.

```c
struct node *pop(struct queue *q) {
    /* slot 1 */
    struct node *n = q->head;
    if (n == NULL) {
        /* slot 2 */
        return NULL;
    }
    q->head = n->next;
    if (q->head == NULL)
        q->tail = NULL;
    /* slot 3 */
    q->count--;
    /* slot 4 */
    return n;
}
```

> [!question] Fill the slots  
> For each slot, write `lock`, `unlock`, or nothing. Justify each using the invariant. Then explain whether the caller needs the lock to read `n->value` and call `free(n)`.

> [!check]- Answer & Why
>
| Slot | Put here | Why |
| --- | --- | --- |
| 1 | `pthread_mutex_lock(&q->lock);` | The read of `q->head` decides everything that follows. |
| 2 | `pthread_mutex_unlock(&q->lock);` | This path leaves the function. Without the unlock, the next `lock` call on this queue never succeeds. |
| 3 | nothing | The node is removed but `count` is still too high, so clause 3 is false. |
| 4 | `pthread_mutex_unlock(&q->lock);` | All three clauses are true again. |
>
> The caller does **not** need the lock for `n`. The node is no longer reachable through the queue, so it now belongs to the caller. This assumes no other code saved a pointer to it while it was in the queue.

### Boundary Conditions & Failure Modes

#### Failure 1: code that never locks

A tempting belief is that `q->lock` guards the queue because it is stored inside `struct queue`.

```c
void reset(struct queue *q) {   /* leaks nodes; watch the locking */
    q->head = NULL;
    q->tail = NULL;
    q->count = 0;
}
```

> [!question] Predict  
> Thread A is inside `push` and holds `q->lock`. Thread B calls `reset`. Does B block?

> [!check]- Answer & Why  
> **No.** B never calls `pthread_mutex_lock`, so the mutex has no effect on it. B writes to `head`, `tail`, and `count` in the middle of A's update.
>
> The mutex does not know which bytes you meant it to protect. Placing it inside the struct documents your intention but enforces nothing. Protection is an agreement: **every access path locks the same mutex**.
>
> 
>
```mermaid
flowchart LR
    P["push"] --> L["q->lock"]
    O["pop"] --> L
    L --> D["head, tail, count"]
    R["reset, never locks"] -->|bypasses the mutex| D
```

#### Failure 2: two different mutexes

> [!question] Predict  
> Suppose `push` uses `push_lock` and `pop` uses `pop_lock`. The queue holds one node. Can a push and a pop still damage it?

> [!check]- Answer & Why  
> Yes. Each mutex excludes only threads that lock *that* mutex.
>
> 1. `pop` sets `head = NULL`, because node 10 has no successor.
> 2. `push` sees `tail` pointing to 10, links 20 after it, sets `tail` to 20, and increments `count`.
> 3. `pop` sees `head == NULL`, sets `tail = NULL`, and decrements `count`.
>
> Even if the two `count` updates do not collide, the result is an empty chain with `count == 1`. Node 20 is lost.

#### Failure 3: the right mutex in the wrong place

| Mistake | What goes wrong |
| --- | --- |
| Test `head == NULL`, then lock | Two poppers can both see one node. The second then finds `head` is `NULL` and dereferences it. |
| Lock and unlock around each line | The mutex becomes free while the invariant is false. |
| Return without unlocking | The mutex stays held, and later `lock` calls on it block forever. |
| Lock a mutex you already hold | POSIX leaves this undefined for a default mutex. With Linux's GNU C library, the thread typically blocks forever waiting for itself. |
| Declare the mutex as a local variable in `push` | Each call gets its own mutex, so calls do not exclude one another. |

#### Where this model stops

- **Separate processes:** after `fork`, parent and child have separate copies of an ordinary queue and mutex (copy-on-write). Coordinating processes requires both to be in shared memory, with the mutex configured as process-shared.
- **Order of waiters:** do not assume blocked threads get the mutex in the order they asked.
- **Empty queue:** a mutex controls who may touch the queue. It does not make an item appear, so this `pop` returns `NULL`.
- **Length of the critical section:** keep slow work such as printing outside it when you can, since other threads cannot use the queue meanwhile. Never shorten it so far that the mutex is free while the invariant is false.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before answering.

> [!question] Problem 1: bounded push  
> All insertions into a queue use `push_if_room`, which should never let `count` exceed `max`. Find every flaw and rewrite both functions. `push` and `pop` are the locked versions.
>
> 
>
```c
int queue_size(struct queue *q) {
    return q->count;
}

int push_if_room(struct queue *q, int value, int max) {
    if (queue_size(q) >= max)
        return -1;
    return push(q, value);
}
```

> [!check]- Answer & Why  
> **Flaws.** `queue_size` reads shared data without the mutex. The check and the insertion are also separate. With `max = 2` and `count = 1`, two threads can both pass the check and both push, giving `count = 3`.
>
> Locking only inside `queue_size` is not enough, because the mutex is free again before `push` runs. Holding the lock while calling `push` or `queue_size` would make the thread try to lock it twice.
>
> 
>
```c
int queue_size(struct queue *q) {
    pthread_mutex_lock(&q->lock);
    int c = q->count;
    pthread_mutex_unlock(&q->lock);
    return c;
}

int push_if_room(struct queue *q, int value, int max) {
    struct node *n = malloc(sizeof *n);
    if (n == NULL)
        return -1;
    n->value = value;
    n->next = NULL;

    pthread_mutex_lock(&q->lock);
    if (q->count >= max) {
        pthread_mutex_unlock(&q->lock);
        free(n);
        return -1;
    }
    if (q->tail == NULL)
        q->head = n;
    else
        q->tail->next = n;
    q->tail = n;
    q->count++;
    pthread_mutex_unlock(&q->lock);
    return 0;
}
```
>
> The limit adds a clause to the invariant, `count <= max`, so the test and the update belong in one critical section. A call to plain `push` elsewhere would lock correctly and still break the limit.
>
> The value returned by `queue_size` can be out of date as soon as the mutex is unlocked. It is a snapshot, not a reservation.

> [!question] Problem 2 (transfer): impossible average  
> A server records request times. Every request takes exactly 10 ms. Both counters start at 0.
>
> 
>
```c
void record(struct stats *s, long ms) {
    pthread_mutex_lock(&s->lock);
    s->total_ms += ms;
    pthread_mutex_unlock(&s->lock);

    pthread_mutex_lock(&s->lock);
    s->n++;
    pthread_mutex_unlock(&s->lock);
}

void report(struct stats *s) {
    if (s->n > 0)
        printf("total_ms=%ld n=%ld avg=%ld\n",
               s->total_ms, s->n, s->total_ms / s->n);
}
```
>
> The log shows `total_ms=30 n=2 avg=15`.
>
> State the invariant, explain how this output can happen, and fix the code. Would fixing only one of the two functions be enough?

> [!check]- Answer & Why  
> **Invariant:** `total_ms` is the sum of the times of exactly the `n` requests counted. Here that means `total_ms == 10 * n`.
>
> **One explanation:** two calls to `record` finish. A third adds its 10 ms, then `report` reads before that call increments `n`. It sees 30 and 2.
>
> **Two flaws:** `record` unlocks while the invariant is false, and `report` never locks.
>
> Neither single fix is enough:
>
> - If only `report` locks, it can lock in the gap between `record`'s two critical sections.
> - If only `record` is merged, `report` bypasses the mutex and can read in the middle of the update.
>
> 
>
```c
void record(struct stats *s, long ms) {
    pthread_mutex_lock(&s->lock);
    s->total_ms += ms;
    s->n++;
    pthread_mutex_unlock(&s->lock);
}

void report(struct stats *s) {
    pthread_mutex_lock(&s->lock);
    long total = s->total_ms;
    long n = s->n;
    pthread_mutex_unlock(&s->lock);

    if (n > 0)
        printf("total_ms=%ld n=%ld avg=%ld\n", total, n, total / n);
}
```
>
> `report` copies a matching pair under the mutex, then does the slow printing outside it using private variables.

**You pass this unit** if, without looking back, you stated each invariant, put every check and its dependent update in one critical section, and locked the readers as well as the writers.

### Retention Anchors

**Procedure**

1. List the shared data.
2. Write the invariant.
3. Find **every** function that reads or writes that data.
4. In each, lock before the first read you depend on.
5. Unlock only when the invariant is true, on every exit path.

**Decision triggers**

| When you see | Ask |
| --- | --- |
| Two or more fields that must agree | Are they updated and read in the same critical section? |
| "Check, then act" | Can another thread change the answer in between? |
| `return`, `break`, or an error path after `lock` | Does this path unlock? |
| A call made while holding a mutex | Does the called function lock the same mutex? |
| A "harmless" read without a lock | Can another thread be writing at that moment? |

**Sentence to keep:** a mutex protects data only if every access path uses the same mutex, and the invariant is true whenever that mutex is free.
