## Memory Ordering

### Advance Organizer

**Where this fits.** In the last unit you built a lock out of atomic instructions (a compare-and-swap loop that makes "take the lock" one indivisible step). Atomicity answers the question "can two threads tear one operation in half?" This unit answers a different question: **"in what order do other threads see my writes?"** It sits between *atomic operations* (ch05.it03) and *sleeping locks* (next unit), because a lock that only guarantees atomicity but not ordering would still let a thread read half-prepared data.

**The problem it solves.** You will meet a program with no torn operations and no missing lock around a counter, yet it prints the wrong answer, or hangs, on some compilers or machines.

**Words to pre-train** (used throughout):

- **Reordering:** the compiler or CPU executes or publishes your operations in a different order than you wrote them.
- **Publish:** make a write visible to other cores. A core can compute a write long before other cores can see it.
- **Flag handoff:** one thread writes some data, then sets a flag; another thread waits for the flag, then reads the data.

> [!question] Entry Prediction  
> Thread P runs `data = 42; ready = 1;`. Thread C runs `while (ready == 0) {}` and then `print(data)`. Both variables start at 0, and `ready` is a plain `int`. You may assume every single read or write of an `int` is atomic.  
> Predict: **Can C print 0?** Can C instead **never finish** its loop? Pick "never", "sometimes", or "always" for each, and write one sentence of reasoning before opening the answer.
>
> > [!check]- Answer & Why  
> > Both are possible, for two different reasons. **Printing 0 is possible** because nothing in the code tells the compiler or the CPU that `data = 42` must be published *before* `ready = 1`. They are different addresses with no dependence between them, so either order is legal. **Looping forever is possible** because the compiler sees a loop that never writes `ready`, so it may read `ready` once and reuse the register copy. Neither failure needs a torn write, and the interleaving enumeration from ch05.it01 would not have found either. The rest of this unit explains why.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scenario

Picture a kitchen. A cook (thread P) prepares a dish (`data`), then rings a bell (`ready`). A waiter (thread C) hears the bell, then carries the dish out.

The cook is allowed to be efficient. If ringing the bell does not depend on the dish, the cook may ring first and plate afterward. The waiter hears the bell and picks up an empty plate. The cook never broke any rule the cook was told about. **No one told the cook that the bell must come after the plate.**

The compiler and the CPU play the cook. They keep a program's results correct *as seen by that one thread*, and nothing more.

#### Step 2: Representational trace

Here is the program, with labels:

```c
int data  = 0;
int ready = 0;

void *producer(void *arg) {
    data  = 42;        // (A) prepare the dish
    ready = 1;         // (B) ring the bell
    return NULL;
}

void *consumer(void *arg) {
    while (ready == 0) { }          // (C) wait for the bell
    printf("%d\n", data);           // (D) carry out the dish
    return NULL;
}
```

Here is one bad run in which (B) becomes visible to the other core before (A):

| Step | Who | Operation | `data` seen by others | `ready` seen by others |
| --- | --- | --- | --- | --- |
| 1 | P | (B) `ready = 1` reaches memory first | 0 | 1 |
| 2 | C | (C) reads `ready` → 1, loop exits | 0 | 1 |
| 3 | C | (D) reads `data` → **0** | 0 | 1 |
| 4 | P | (A) `data = 42` arrives late | 42 | 1 |

```mermaid
sequenceDiagram
  participant P as Producer core
  participant M as Shared memory
  participant C as Consumer core
  P->>M: (B) ready = 1 (published first)
  C->>M: (C) read ready, sees 1
  C->>M: (D) read data, sees 0 (stale)
  P->>M: (A) data = 42 (published late)
```

#### Step 3: Why it happens

Two separate layers can reorder:

| Layer | What it may do | Why it is allowed |
| --- | --- | --- |
| **Compiler** | Swap (A) and (B); keep `ready` in a register so the loop in (C) never re-reads memory | It must only preserve what *one* thread can observe. Keeping `ready` in a register is faster. |
| **CPU** | Publish (B) before (A) to other cores; start reading `data` early, before the loop exits | A core hides slow memory by not waiting. Each core stays self-consistent. |

**Compiler and CPU reordering** is the name for this: the code that runs, or the order in which writes become visible to other cores, differs from the source order, in ways a single thread cannot detect but other threads can.

> [!question] Quick check  
> You are shown the compiled loop for (C), and it is just `jmp .` (an infinite jump to itself) after one load of `ready`. Which layer did that, and is it a hardware issue?
>
> > [!check]- Answer & Why  
> > The compiler did it. It decided `ready` cannot change inside a loop that never writes it, so it loaded once and spun on a register. No hardware weakness is involved. This is why a compiler bug-free, x86-only program can still hang with `-O2`. Recall ch00.it07: the CPU only works on registers and the instruction stream it is given. If the compiler gives it a loop over a register, the CPU will faithfully spin forever.

#### Step 4: Abstract rule

We need to tell *both* layers: "this write is a publishing point" and "this read is a receiving point." C11 provides this through atomic variables plus two labels.

- **Release** (on a store): everything this thread did *before* the store must be visible to others *no later than* the store itself. Nothing before it may sink below it.
- **Acquire** (on a load): everything this thread does *after* the load must happen *no earlier than* the load. Nothing after it may rise above it.

Together they produce **happens-before**: if operation X happens-before operation Y, then Y is guaranteed to see everything X did. A release store, read by an acquire load of the same variable, creates exactly this arrow from the writer's earlier work to the reader's later work.

#### Worked Example: the repair

```c
#include <stdatomic.h>

int         data  = 0;           // ordinary variable, written once
_Atomic int ready = 0;           // the flag is now atomic

void *producer(void *arg) {
    data = 42;                                              // (A)
    atomic_store_explicit(&ready, 1, memory_order_release); // (B) publish
    return NULL;
}

void *consumer(void *arg) {
    while (atomic_load_explicit(&ready, memory_order_acquire) == 0) { } // (C)
    printf("%d\n", data);                                   // (D)
    return NULL;
}
```

Causal reasoning, step by step:

1. `ready` is `_Atomic`, so the compiler **must** re-read it on each loop pass. That fixes the infinite-loop problem.
2. (B) is a **release** store. The compiler may not move (A) below (B), and the CPU is told to publish (A) before (B). That fixes "ring before plating."
3. (C) is an **acquire** load. (D) may not rise above (C), neither by the compiler nor by the CPU reading early. That fixes "carry the dish before hearing the bell."
4. When (C) finally reads the `1` that (B) wrote, the pair forms the arrow (A) → (B) → (C) → (D). So (A) **happens-before** (D), and (D) must print 42.

If the acquire load reads `0`, no arrow exists yet, and the loop just continues. The guarantee attaches to *reading the released value*.

*(Experiment to run.)* Compile the broken version with `gcc -O2 -pthread` and run it many times. The consumer may hang. Add `-O0`, and it usually works. That gap is the compiler layer showing itself.

#### Faded Example 1

Below is the spinlock from last unit, with the two orderings left blank.

```c
typedef struct { _Atomic int held; } spin_t;

void spin_lock(spin_t *l) {
    int expected = 0;
    while (!atomic_compare_exchange_weak_explicit(
               &l->held, &expected, 1,
               /* success order: */ ______,
               /* failure order: */ memory_order_relaxed)) {
        expected = 0;
    }
}

void spin_unlock(spin_t *l) {
    atomic_store_explicit(&l->held, 0, ______);
}
```

> [!question]  
> Fill in the two blanks. Then explain, in one sentence each, what goes wrong in a critical section *if you leave each one out*. (`memory_order_relaxed` means "atomic, but no ordering promise.")
>
> > [!check]- Answer & Why  
> > Lock success: `memory_order_acquire`. Unlock store: `memory_order_release`.
> >
> > - **Without release on unlock:** writes made inside the critical section could become visible *after* the lock looks free, so the next owner enters and reads stale data.
> > - **Without acquire on lock:** reads inside the critical section could be started *before* the lock is actually won, so they see old values from before the previous owner finished.
> >
> > The failure order is `relaxed` because a failed attempt acquires nothing; the thread simply retries. This is the same release → acquire arrow as the flag handoff, with "lock free" playing the role of "bell rung." **Correct mutex use therefore already supplies this ordering:** a lock call is an acquire, an unlock call is a release, and everything written under the lock is visible to the next holder.

#### Faded Example 2

> [!question]  
> Producer sets two fields, then raises a flag:
>
> 
>
```c
int a, b;
_Atomic int ready;
// producer:  a = 1; b = 2; atomic_store_explicit(&ready, 1, ______);
// consumer:  while (atomic_load_explicit(&ready, ______) == 0) {}
//            use(a + b);
```
>
> (1) Fill in the blanks. (2) Do you need one flag per field? (3) If the consumer's load were `relaxed`, what could `a + b` evaluate to?
>
> > [!check]- Answer & Why  
> > (1) `memory_order_release` on the store and `memory_order_acquire` on the load. (2) No. A single release covers **every write before it**, so `a` and `b` are both published by one flag. (3) Anything from 0 to 3 in the worst case, e.g. `a` new and `b` old. With `relaxed`, the flag is atomic but creates no arrow, so the CPU or compiler may read `a` and `b` early.

### First-Principles Mechanism & Misconceptions

#### Why hardware reorders

Each core keeps a small waiting line of pending writes before they reach shared memory. A core that must write a cache line it does not own can leave that write waiting and keep going. Different lines are made visible in whatever order they become ready. The core is correct for *itself*, because it checks its own waiting line when it reads. Other cores see only what has been published. This is a performance design, so it is **not a bug** and cannot be disabled by careful coding in ordinary C.

#### Boundary conditions

| Machine / layer | Can another core see two of my stores out of order? | Can the compiler reorder? |
| --- | --- | --- |
| x86-64 hardware | Typically **no**: stores are published in program order. A later load may pass an earlier store. | Yes |
| ARM (and similar weakly ordered CPUs) | **Yes**, unless ordered with release or a barrier | Yes |
| Source-level C | Not defined at all without atomics or locks (a data race is undefined behavior) | n/a |

[Unverified] The hardware rows summarize typical documented behavior; check the architecture manual for any specific CPU. The practical consequence holds regardless: **a missing ordering can hide on x86-64 until the compiler changes or the code is ported to ARM**, because the compiler layer is still active on x86 and the hardware layer becomes active on ARM. "Works on my machine" is not evidence of correct ordering.

#### Misconception 1: "`volatile` makes it thread-safe"

> [!question] Predict  
> Change the first broken program to `volatile int ready;` and leave `data` as a plain `int`. Does the consumer now always print 42? Decide, then open the key.
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Not guaranteed.** What `volatile` does: it forces the compiler to actually re-read `ready` every iteration, so the infinite-loop problem goes away. What it does *not* do: (1) it does not order `ready` relative to the **non-volatile** `data` accesses, so the compiler may still move (A) after (B); (2) it emits no instruction telling the CPU to publish in order, which matters on ARM; (3) the C standard still calls concurrent access to a non-atomic variable a data race. **Repair:** use `_Atomic` with release and acquire, or a mutex. `volatile` is meant for things like hardware registers, where each access itself has an effect, not for communicating between threads.

#### Misconception 2: "Other cores always see writes in source order"

> [!question] Predict  
> Your program runs correctly a million times on an x86-64 laptop. Your teammate says "so the ordering is fine." What is the flaw in that reasoning?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > A million passes only shows that *this compiler on this hardware* did not trigger the bad order. Source order is a promise made to the **same thread**, not to other threads. The compiler may reorder on any platform, and weaker CPUs may reorder stores on top of that. **Repair:** reason from the rule, not from observation. Write down the arrow you need ("A happens-before D") and name the release and acquire (or the lock and unlock) that create it. If you cannot name them, the arrow does not exist.

### Contrasting Cases

| Case | Code idea | Arrow (A → D) exists? | Why |
| --- | --- | --- | --- |
| **1. Release/acquire flag** | `store(release)` / `load(acquire)` | **Yes** | The acquire reads the value the release wrote |
| **2. Mutex handoff** | P: `lock; data=42; ready=1; unlock`. C: `lock; if (ready) use(data); unlock` | **Yes**, from unlock → next lock | Unlock releases, lock acquires; C must also *re-check* the flag, since it may take the lock first |
| **3. Non-example: `volatile` flag** | `volatile int ready` | **No** | No ordering against plain `data`; no CPU ordering |
| **4. Non-example: relaxed atomic flag** | `store(relaxed)` / `load(relaxed)` | **No** | Atomic (no tearing, no stale-loop), but no arrow |

**Compare 1 and 4:** the *same* variable, the *same* flag value, the *same* atomic instruction type. Only the ordering label differs, and that label alone separates "always 42" from "possibly 0." **Compare 1 and 2:** both are correct. The mutex gives you the arrow without you naming it, which is why code that always holds a lock around shared data never needed to think about this. You need to reason about ordering only when you *skip* the lock, as in a flag handoff or when building a lock yourself.

Note: if you write `atomic_store(&ready, 1)` with no `_explicit`, C uses an even stronger ordering by default, which is also correct. This unit uses the explicit pair so you can see which half does which job.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words: (a) name the two layers that can reorder, and give one example of each; (b) state what a release store promises and what an acquire load promises; (c) state precisely when the two *combine* into a happens-before arrow.
>
> > [!check]- Answer & Why  
> > (a) The compiler (swapping two unrelated stores, or keeping `ready` in a register) and the CPU (publishing a later store before an earlier one, or reading early). (b) Release: everything before it is visible no later than the store. Acquire: everything after it happens no earlier than the load. (c) Only when the acquire load **reads the value written by** the release store on the same atomic variable. If the load reads an older value, no arrow exists. This is the "why": the guarantee is anchored to a specific observation, not to the mere existence of both calls.

> [!question] 2. Discrimination  
> For each, say whether it is correct and why: (i) a flag handoff using `volatile int ready` and `__asm__ volatile("" ::: "memory")` as a compiler-only barrier, tested on x86-64; (ii) a flag handoff using a relaxed atomic flag and a mutex-protected data read; (iii) a flag handoff using release/acquire where the consumer reads `data` *before* the loop.
>
> > [!check]- Answer & Why  
> > (i) **Incorrect in general.** The barrier stops the compiler layer, and x86 hardware happens to keep stores in order, so it may work there, but it is not portable and still a data race by the language rules. It would break on ARM. (ii) **Correct, for the data**, provided every access to `data` happens under the same mutex: the lock supplies the arrow. The flag is then only a hint. (iii) **Incorrect.** Reading `data` before the acquire load puts that read outside the arrow, so it can see 0. The acquire only protects operations *after* it.

> [!question] 3. Novel transfer  
> A thread builds a linked-list node and then publishes it with a shared pointer:
>
> 
>
```c
node_t *n = malloc(sizeof *n);
n->value = 7;
n->next  = NULL;
shared_ptr = n;          // plain pointer, other threads poll it
```
>
> Another thread does `node_t *p = shared_ptr; if (p) print(p->value);`.  
> (1) Name the failure that can happen. (2) Rewrite the last store and the polling read so it is correct. (3) Say why a bug here might appear only after a compiler upgrade.
>
> > [!check]- Answer & Why  
> > (1) The reader can see a non-NULL pointer whose fields are not yet written (`value` is garbage), because the pointer store may be published before the field stores. (2) Declare `_Atomic(node_t *) shared_ptr;` then `atomic_store_explicit(&shared_ptr, n, memory_order_release);` and `node_t *p = atomic_load_explicit(&shared_ptr, memory_order_acquire);`. (3) The old compiler may happen to emit the stores in source order, and x86 hardware keeps them in order, so the bug is latent. A new optimizer is free to reorder the unrelated stores, so a hidden missing ordering becomes visible with no source change.

> [!question] 4. Spiral link (ch05.it01 and ch00.it07)  
> In ch05.it01 you listed interleavings by shuffling the *source-level steps* of two threads, always keeping each thread's own steps in source order. (a) Which assumption of that method does this unit break? (b) Which fact from ch00.it07 (how a CPU runs a function) explains the infinite-loop failure?
>
> > [!check]- Answer & Why  
> > (a) The assumption that each thread's operations *take effect in the order written*. With reordering, the set of possible outcomes is larger than any shuffle of source order, so enumerating source-level interleavings can miss real failures. Release/acquire (or locks) restore that assumption for the operations they cover. (b) The CPU executes instructions on **registers**. If the compiler loads `ready` into a register once and loops on it, the CPU never goes back to memory, so a write by another core is never seen. The loop is correct machine code for the program the compiler believed it was given.

### Retention Anchors

**Primitives**

- *Reordering*: compiler and CPU may change execution or publish order if the single thread cannot tell.
- *Release store*: earlier work cannot sink below it. *Acquire load*: later work cannot rise above it.
- *Happens-before*: if A happens-before D, then D sees everything A did.

**Causal edges**

- Release store, read by an acquire load of the same variable → arrow from writer's earlier work to reader's later work.
- Mutex unlock = release, mutex lock = acquire → locked data is ordered automatically.
- Atomic ≠ ordered: `relaxed` prevents tearing but creates no arrow.
- Compiler layer is active on every machine; hardware reordering is stronger on ARM than typically on x86-64, so a missing ordering can hide until a port or compiler change.

**Refuted misconceptions**

- ✗ "`volatile` makes it thread-safe." It stops compiler caching of that one variable and orders nothing else.
- ✗ "Other cores see my writes in source order." Source order is a promise to your own thread only. Passing tests on one machine is not proof.
