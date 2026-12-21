## Locking Inside the Kernel

### Advance Organizer

You already know how a deadlock forms (threads waiting on each other in a cycle) and how a lock is built from an atomic instruction. This unit moves that knowledge inside the kernel, where one participant in the cycle may **not be a thread at all**.

| You already know | One-sentence refresher | What this unit adds |
| --- | --- | --- |
| Interrupts and the timer (ch01.it02) | A device or timer can force a CPU to pause its current code, run a kernel function called an **interrupt handler**, then resume. | The handler may need a lock. |
| Locks from atomics (ch05.it03) | A **spinlock** is taken with an atomic instruction, and a loser loops until the holder releases it. | A loser can loop on top of the holder. |
| Deadlock (ch07.it01) | A cycle in the wait-for graph means nobody in the cycle can progress. | One edge of the cycle involves no lock. |

**The problem solved:** choosing a lock, and a way of taking it, that cannot freeze a CPU.

Three terms used in the code below:

- `u32` and `u64` are unsigned integers of 32 and 64 bits.
- `spin_lock(&l)` and `spin_unlock(&l)` are the kernel's spinlock calls.
- `DEFINE_SPINLOCK(l)` declares a spinlock that starts unlocked.

```c
static DEFINE_SPINLOCK(net_lock);
static u64 packets, bytes;   /* invariant: both describe the same set of packets */

/* Called by the network card's interrupt handler */
void on_packet(u32 len) {
    spin_lock(&net_lock);
    packets++;
    bytes += len;
    spin_unlock(&net_lock);
}

/* Called inside a system call, on behalf of thread T */
void read_stats(u64 *p, u64 *b) {
    spin_lock(&net_lock);
    *p = packets;
    *b = bytes;
    spin_unlock(&net_lock);
}
```

> [!question] Entry Prediction  
> Thread T on CPU 0 has taken `net_lock` in `read_stats` and copied `packets` but not yet `bytes`. The network card now interrupts **CPU 0**, and the handler calls `on_packet`. What happens?
>
> 1. The handler waits briefly, T releases the lock, and the handler proceeds.
> 2. CPU 0 loops forever.
> 3. The scheduler eventually switches back to T, which releases the lock.
>
> Commit to one, with a reason, before opening.

> [!check]- Answer & Why  
> **Option 2.** The handler runs *on top of* T. T cannot execute its next instruction until the handler returns, and the handler cannot return until T releases the lock.
>
> Option 1 assumes T and the handler run side by side. On one CPU they cannot. Option 3 assumes the handler is a thread that the scheduler can set aside. It is not.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: the concrete trace (worked example)

| Step | CPU 0 is doing | `net_lock` | CPU 0 interrupts | Why |
| --- | --- | --- | --- | --- |
| 1 | T runs `spin_lock` | held by T | on | The lock was free. |
| 2 | T executes `*p = packets` | held by T | on | T is mid-way through its critical section. |
| 3 | Card interrupts; handler starts | held by T | **off** | Linux enters a hardware interrupt handler with interrupts off on that CPU. |
| 4 | Handler runs `spin_lock` | held by T | off | The atomic test-and-set fails. |
| 5 | Handler loops | held by T | off | Spinning never gives up the CPU. |
| 6 | Still looping | held by T | off | Even the timer interrupt cannot get in. |

If CPU 1 now calls `read_stats`, it spins too. The hang spreads to every CPU that touches the lock.

#### Step 2: the picture

```mermaid
flowchart LR
    H["Interrupt handler on CPU 0"] -->|"wants"| L["net_lock"]
    L -->|"held by"| T["Thread T on CPU 0"]
    T -->|"can resume only after return of"| H
```

The bottom-line edge is the one people miss. T is not waiting for a lock. It is waiting because **an interrupted computation is buried under its handler**. This is **interrupt self-deadlock**: a CPU's handler wants a lock that the code it interrupted, on the same CPU, already holds.

#### Step 3: the repair

The handler cannot be allowed to start on CPU 0 while T holds the lock. So T turns interrupts off **on its own CPU** before taking the lock. This is the **interrupt-disabling spinlock**.

```c
void read_stats(u64 *p, u64 *b) {
    unsigned long flags;                      /* remembers the old on/off state */
    spin_lock_irqsave(&net_lock, flags);      /* save state, interrupts off, lock */
    *p = packets;
    *b = bytes;
    spin_unlock_irqrestore(&net_lock, flags); /* unlock, restore saved state */
}
```

`irq` means "interrupt request". `flags` is passed without `&` because `spin_lock_irqsave` is a macro (text substitution), so it can assign to the variable directly.

| Order inside `spin_lock_irqsave` | Why this order |
| --- | --- |
| 1. Save the current interrupt state | So it can be put back exactly. |
| 2. Turn interrupts off on this CPU | Close the door **before** holding anything. |
| 3. Stop preemption | No other thread should replace the holder on this CPU. |
| 4. Spin until the lock is acquired | Exclude the other CPUs. |

Reversing steps 2 and 4 would leave a gap, with the lock held and interrupts still on, where the same deadlock fits.

Now the same interrupt arrives at step 3 of the trace. It stays **pending** (the hardware holds it). T finishes, releases, and restores interrupts, and then the handler runs and gets a free lock.

---

> [!question] Check the repair  
> CPU 0 holds `net_lock` via `spin_lock_irqsave`. The card interrupts **CPU 1** instead. Can CPU 1's handler run? Does anything deadlock?

> [!check]- Answer & Why  
> It can run, because CPU 0 turned off only its own interrupts. The handler spins on CPU 1 for a short time. CPU 0 is still executing, so it releases the lock and the handler continues. **Waiting is not deadlock** when the holder can still make progress.
>
> So the two halves do different jobs: interrupts-off handles *this* CPU, and the lock handles *other* CPUs.

#### Step 4: the abstract rule

A second restriction comes from the same trace. A handler is not a schedulable thread, so it has no way to block and be woken later.

- **Sleepable context:** kernel code running for a thread, holding no spinlock, with interrupts on. It may **sleep** (block and let the scheduler run something else).
- **Atomic context:** code that must not sleep, such as an interrupt handler, a spinlock holder, or code with interrupts off.

"Atomic" here does **not** mean an atomic instruction. It means "cannot be suspended by going to sleep".

> **Rule 1.** If a handler can take a lock, every path that takes it with interrupts on must turn local interrupts off first, and keep them off while holding it.
>
> **Rule 2.** Atomic context never calls anything that may sleep.

---

### First-Principles Mechanism & Misconceptions

#### Which calls may sleep?

| Call | What it does | May sleep? | Why |
| --- | --- | --- | --- |
| `mutex_lock` | Takes a sleeping lock | Yes | It blocks when the mutex is taken. |
| `kmalloc(n, GFP_KERNEL)` | Kernel version of `malloc` | Yes | It may wait while memory is reclaimed. |
| `kmalloc(n, GFP_ATOMIC)` | Same, with a "do not wait" flag | No | It can fail instead, so check for `NULL`. |
| `copy_from_user`, `copy_to_user` | Move bytes between user and kernel memory | Yes | The user page may cause a major fault. |

Why is sleeping while holding a spinlock dangerous? Suppose T sleeps with the lock held, and the scheduler runs thread U on that CPU. U tries the lock and spins with preemption stopped. If T needs that CPU to wake up and release, neither can progress.

#### Misconception: "Any lock may be taken from any kernel code"

> [!question] Predict  
> A developer guards data with a `mutex` and calls `mutex_lock` inside an interrupt handler. Ten thousand test runs pass. Is the code correct?

> [!check]- Answer & Why  
> **Refute:** No. The tests probably found the mutex free every time. When it is taken, `mutex_lock` tries to put the caller to sleep, but a handler is not a thread. What would be suspended is the unrelated thread it interrupted, along with the unfinished handler. If that thread is the mutex holder, it can never release.
>
> **Repair:** Use a spinlock. Take it with `spin_lock_irqsave` in thread code, and move any sleeping work outside the locked region.
>
> The legality of a lock depends on **who takes it and from which context**, not on whether a test happened to hang.

#### Misconception: "Turning interrupts off protects the data by itself"

On a multicore machine it does not. CPU 1 keeps executing and can modify `bytes` while CPU 0 has interrupts off. You need the lock as well.

#### Choosing a variant

```mermaid
flowchart TD
    Q1{"Does an interrupt handler ever take this lock?"}
    Q1 -->|Yes| A["Spinlock. Code with interrupts on uses irqsave. Nothing inside may sleep."]
    Q1 -->|No| Q2{"Is any taker in atomic context?"}
    Q2 -->|Yes| B["Plain spinlock. Nothing inside may sleep."]
    Q2 -->|No| Q3{"Must the holder sleep, or hold for a long time?"}
    Q3 -->|Yes| C["Mutex"]
    Q3 -->|No| D["Spinlock or mutex"]
```

Inside a hardware interrupt handler, plain `spin_lock` is enough for Rule 1, because interrupts are already off there.

#### Boundary conditions: where this model breaks

**Real-time kernels.** `PREEMPT_RT` is a kernel build option aimed at predictable response time, and it changes the model:

- Most interrupt handlers run in preemptible task context, and `spinlock_t` is built on RT-mutexes, so it can sleep. [docs.kernel.org](https://docs.kernel.org/locking/locktypes.html?highlight=spinlock)
- The `_irq` and `_irqsave` forms of `spin_lock` leave the CPU's interrupt on/off state unchanged. [kernel](https://kernel.org/doc/html/v5.11/locking/locktypes.html)
- `raw_spinlock_t` still truly spins in every configuration, and is reserved for low-level critical code. [kernel](https://www.kernel.org/doc/html/v5.7/locking/locktypes.html)

The rest of this unit assumes a kernel **without** `PREEMPT_RT`, where `spinlock_t` behaves exactly like `raw_spinlock_t`. [docs.kernel.org](https://docs.kernel.org/next/locking/locktypes.html)

**Non-maskable interrupts (NMIs).** These are hardware signals that ignore the interrupts-off switch. `irqsave` does not protect a lock that an NMI handler also takes.

**Cost.** Interrupts-off delays devices and the timer on that CPU, so keep the locked region short.

---

### Contrasting Cases

| Case | Who takes the lock | Work inside | Correct choice | Deciding feature |
| --- | --- | --- | --- | --- |
| A: statistics | Handler and system call | Two copies | Spinlock, `irqsave` in the system call | A handler takes it. |
| B: settings file reload | System calls only | Allocates with `GFP_KERNEL` | Mutex | The holder may sleep. |
| C: small shared counter | System calls only | One increment | Plain spinlock is fine | No handler, no sleeping. |

**Non-example: it looks safe but is not.** This function uses an interrupt-disabling lock, yet breaks a caller that already had interrupts off.

```c
void helper(void) {
    spin_lock_irq(&b_lock);     /* turns interrupts off */
    update_b();
    spin_unlock_irq(&b_lock);   /* turns them ON, whatever they were before */
}

void outer(void) {
    unsigned long flags;
    spin_lock_irqsave(&a_lock, flags);
    helper();                   /* interrupts are now ON, a_lock still held */
    spin_unlock_irqrestore(&a_lock, flags);
}
```

If a handler takes `a_lock`, it can now interrupt `outer` and self-deadlock. Using `irqsave` and `irqrestore` in `helper` fixes it, because it restores "off" as "off".

#### Faded example: you fill the gaps

An input device's handler adds messages to a linked-list queue, and a system call removes them. `q_lock` protects the queue. `enqueue` and `dequeue` only relink pointers.

```c
void on_input(const char *src) {               /* interrupt handler */
    struct msg *m = kmalloc(sizeof *m, ___A___);
    if (!m)
        return;                                /* drop the message */
    memcpy(m->data, src, 64);
    ___B___(&q_lock);
    enqueue(m);
    spin_unlock(&q_lock);
}

long read_msg(char *user_buf) {                /* system call */
    unsigned long flags;
    struct msg *m;
    long result = 64;

    spin_lock_irqsave(&q_lock, flags);
    m = dequeue();
    ___C___;
    if (!m)
        return -EAGAIN;                        /* nothing yet, try again */
    if (copy_to_user(user_buf, m->data, 64))   /* nonzero means it failed */
        result = -EFAULT;                      /* bad user address */
    kfree(m);
    return result;
}
```

> [!question] Fill A, B and C, then explain why `copy_to_user` can safely run without the lock.

> [!check]- Answer & Why
>
> - **A = `GFP_ATOMIC`.** A handler must not sleep, so allocation must be allowed to fail instead.
> - **B = `spin_lock`.** Interrupts are already off in the handler. The lock is still needed against other CPUs.
> - **C = `spin_unlock_irqrestore(&q_lock, flags)`.** Release before anything that may sleep, including on the empty-queue path.
>
> **Why the copy is safe:** `dequeue` removed `m` from the shared queue while locked. Only this thread can reach it now, so it is private. The general pattern is **detach under the lock, do slow work outside it**.

---

### Exit Check (Unassisted Production)

Close the sections above before answering.

> [!question] 1. Mechanism recall  
> Explain interrupt self-deadlock as a cycle. Then say why the timer cannot rescue the CPU.

> [!check]- Answer & Why  
> The handler wants lock L. L is held by the code it interrupted. That code can resume only when the handler returns. This closes the cycle.
>
> The timer cannot help for two reasons. The handler runs with local interrupts off, so the tick is not delivered. Also, the handler is not a schedulable thread that could be swapped out in favor of the holder.

> [!question] 2. Discrimination  
> Label each as **safe**, **self-deadlock risk**, or **sleeps in atomic context**.
>
> - (i) Handler and system call both use `spin_lock`. The machine has 64 CPUs, and a week of testing passed.
> - (ii) A system call takes a spinlock, then calls `mutex_lock`.
> - (iii) A system call takes a mutex, then calls `kmalloc` with `GFP_KERNEL`. No handler uses the mutex.
> - (iv) A system call uses `spin_lock_irqsave`, and the handler uses `spin_lock` on the same lock.

> [!check]- Answer & Why
>
> - (i) **Self-deadlock risk.** More CPUs make the bad placement less frequent, not impossible. It needs only one interrupt on the holder's CPU during the locked region.
> - (ii) **Sleeps in atomic context.** Holding the spinlock makes the code atomic, even if the mutex is usually free.
> - (iii) **Safe.** Holding a mutex leaves you in sleepable context.
> - (iv) **Safe.** The handler cannot start on the holder's CPU, and on other CPUs it merely waits.

> [!question] 3. Novel transfer  
> A timer interrupt handler reads a configuration that a system call replaces. Find every bug and write a corrected `set_cfg`.
>
> 
>
```c
void on_tick(void) {
    spin_lock(&cfg_lock);
    apply(cfg->rate);          /* short, never sleeps */
    spin_unlock(&cfg_lock);
}

long set_cfg(const struct config *user_ptr) {
    unsigned long flags;
    spin_lock_irqsave(&cfg_lock, flags);
    struct config *fresh = kmalloc(sizeof *fresh, GFP_KERNEL);
    copy_from_user(fresh, user_ptr, sizeof *fresh);
    kfree(cfg);
    cfg = fresh;
    spin_unlock_irqrestore(&cfg_lock, flags);
    return 0;
}
```

> [!check]- Answer & Why  
> **Bugs:** `GFP_KERNEL` allocation and `copy_from_user` both may sleep in atomic context. The allocation result is not checked, and neither is the copy result.
>
> 
>
```c
long set_cfg(const struct config *user_ptr) {
    unsigned long flags;
    struct config *fresh, *old;

    fresh = kmalloc(sizeof *fresh, GFP_KERNEL);   /* may sleep: no lock held */
    if (!fresh)
        return -ENOMEM;                           /* out of memory */
    if (copy_from_user(fresh, user_ptr, sizeof *fresh)) {
        kfree(fresh);
        return -EFAULT;
    }

    spin_lock_irqsave(&cfg_lock, flags);
    old = cfg;
    cfg = fresh;                                  /* only the swap is locked */
    spin_unlock_irqrestore(&cfg_lock, flags);

    kfree(old);
    return 0;
}
```
>
> **Why it is correct:** the handler uses `cfg` only while holding the lock, so it sees either the whole old object or the whole new one. After the swap, no handler can still be using `old`, so freeing it is safe. Switching to `GFP_ATOMIC` would not be enough, because `copy_from_user` would still be inside the lock.

> [!question] 4. Spiral link  
> (a) Your atomic test-and-set lock from ch05.it03 is correct. Why does it not prevent this deadlock? (b) What happens to an interrupt that arrives while interrupts are off? (c) Which of the four deadlock conditions does `irqsave` prevent here?

> [!check]- Answer & Why
>
> - (a) The atomic instruction guarantees **mutual exclusion**: only one winner. It promises nothing about whether the winner can keep running.
> - (b) It is held pending and delivered once interrupts are on again. A brief delay replaces a permanent hang. Do not treat this as an unlimited queue: repeated signals from the same source may merge.
> - (c) **Circular wait.** The handler cannot start above the holder, so the "holder waits for handler to return" edge never forms.

---

### Retention Anchors

**Primitives**

- `spin_lock`: excludes other CPUs and stops preemption. Interrupts stay as they were.
- `spin_lock_irqsave` / `spin_unlock_irqrestore`: also turns local interrupts off, then restores the earlier state.
- `mutex_lock`: may sleep, so use it only in sleepable context.
- Atomic context: interrupt handler, spinlock held, or interrupts off.

**Causal edges**

- Handler interrupts the lock holder → holder cannot resume → handler spins forever.
- Local interrupts off → handler cannot start on this CPU → no self-deadlock.
- Sleeping in atomic context → the thread that must make progress may never run.
- Slow or sleeping work → allocate and copy before locking, or detach and process after unlocking.

**Refuted**

- "Any lock works anywhere." The context of every taker decides.
- "It passed testing." The failure depends on where and when the interrupt lands.
- "Interrupts off protects against everything." It covers only the local CPU, and not NMIs.

**Next:** ch07.it05 covers how to read the evidence a hang leaves behind.

**Sources:**

- [Lock types and their rules (spinlock view)](https://docs.kernel.org/locking/locktypes.html?highlight=spinlock)
- [Lock types and their rules (development docs)](https://docs.kernel.org/next/locking/locktypes.html)
- [Lock types and their rules (v5.11)](https://kernel.org/doc/html/v5.11/locking/locktypes.html)
- [Lock types and their rules (v5.7)](https://www.kernel.org/doc/html/v5.7/locking/locktypes.html)
