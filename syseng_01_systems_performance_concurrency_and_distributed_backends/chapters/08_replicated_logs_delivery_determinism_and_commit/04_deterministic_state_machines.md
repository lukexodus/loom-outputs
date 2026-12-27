## Deterministic State Machines

### Advance Organizer

Your service already survives a crash on **one** machine: it writes to a write-ahead log (WAL), and recovery rebuilds the state from that log.

> **Refresher (Recovery: Torn Tails, Truncation and Replay):** after a crash, recovery loads the last snapshot, cuts off any half-written final record (caught by its CRC), and replays the valid records that the snapshot does not cover.

Now you want **three replicas**, which are three copies of the service on three machines, so that one failure does not take the data with it.

| Step on the map | Question it answers |
| --- | --- |
| Durability (done) | Can one machine rebuild its state? |
| Delivery (done) | What if a request is retried or its reply is lost? |
| **Determinism (this unit)** | **If three replicas run the same log, do they reach the same state?** |
| Next | How do the replicas come to hold the same log? |

For this whole unit, **assume all three logs are already identical**, with the same records in the same order. You will see that this is still not enough.

Two words to know first:

- A **state machine** is some stored data (the *state*) plus a rule that changes it in response to one input at a time. Your per-connection state machine was a small one. Here the state is the whole service's data.
- To **apply** a command means to run that rule: change the state and produce a reply.

---

> [!question] Entry Prediction  
> Three replicas run the code below on the same log. No crashes, no network faults, no data races.
>
> 
>
```text
LSN 1   PUT  apple = 5
LSN 2   TAKE apple 2
LSN 3   LOCK job:9  client=w1  ttl=10s
LSN 4   LOCK job:9  client=w2  ttl=10s     (requested 9.998 s after LSN 3)
```
>
> 
>
```c
void apply_lock(state_t *s, const cmd_t *c) {
    lock_t *l = table_get_or_create(s, c->key);
    int64_t now = local_clock_ms();
    if (l->owner == 0 || l->expires_ms <= now) {   /* free or expired */
        l->owner      = c->client;
        l->expires_ms = now + c->ttl_ms;           /* ttl = time to live */
    }
}
```
>
> Will all three end with the same owner of `job:9`? At which LSN do their states **first** differ? Write down both answers.

> [!check]- Answer & Why  
> Not necessarily. The states can first differ at **LSN 3**, not LSN 4. Each replica computes `expires_ms` from the moment *it* happens to run the command, so the stored expiry values differ immediately. Clients only notice at LSN 4, when those hidden values lead to different owners. LSN 1 and 2 depend only on the old state and the command, so they agree.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one log, three outcomes

Replica A is healthy. Replica B is off-CPU for 5 ms before applying LSN 4. Replica C restarted much later and is replaying its log.

| Replica | Applies LSN 3 at (s) | Stored expiry | Applies LSN 4 at (s) | Expired? | Owner |
| --- | --- | --- | --- | --- | --- |
| A (healthy) | 1000.000 | 1010.000 | 1009.998 | no | **w1** |
| B (5 ms stall) | 1000.001 | 1010.001 | 1010.003 | yes | **w2** |
| C (replaying) | 2000.000 | 2010.000 | 2000.001 | no | **w1** |

B has now told `w2` "you hold the lock". A and C say `w1` holds it. Every replica ran correct-looking C on a correct log.

It gets worse. If B crashes and replays, it applies LSN 3 and 4 microseconds apart and picks `w1`. **B now disagrees with its own earlier reply.** No second machine is needed to expose this bug.

#### Representational: where may outside information enter?

The repair is to read the clock **once**, while building the command, and store the value inside the record.

```mermaid
flowchart LR
    R["Client request<br/>LOCK job:9"] --> M["Build the command ONCE<br/>stamp now_ms"]
    K["Clock or random source"] --> M
    M --> L["Command log<br/>LSN 3, LSN 4, ..."]
    L --> A["Replica A<br/>apply(state, cmd)"]
    L --> B["Replica B<br/>apply(state, cmd)"]
    L --> C["Replica C<br/>apply(state, cmd)"]
    A --> E["Same state<br/>Same reply"]
    B --> E
    C --> E
    K -. "forbidden path into apply" .-> B
```

```c
void apply_lock(state_t *s, const cmd_t *c) {
    if (c->now_ms > s->now_ms) s->now_ms = c->now_ms;  /* log time never goes back */
    lock_t *l = table_get_or_create(s, c->key);
    if (l->owner == 0 || l->expires_ms <= s->now_ms) {
        l->owner      = c->client;
        l->expires_ms = s->now_ms + c->ttl_ms;
    }
}
```

With LSN 3 stamped 1000.000 and LSN 4 stamped 1009.998, all three replicas reject `w2`, whether they run now, late, or next week.

#### Abstract: the rule

- A **command log** is an ordered, append-only list of **inputs** ("`TAKE apple 2`"), each identified by its log sequence number (LSN).
- A **deterministic apply** produces a new state and reply that depend on **only** the previous state and the command:

$$
(s_n,\ r_n) = \text{apply}(s_{n-1},\ c_n)
$$

- A **source of nondeterminism** is anything else that can influence $s_n$ or $r_n$.

---

### First-Principles Mechanism & Misconceptions

#### Why the rule is enough

Start all replicas from the same $s_0$. If they agree on $s_{n-1}$ and receive the same $c_n$, a deterministic apply must give them the same $s_n$ and $r_n$. Repeating this step covers the whole log. You never need to copy state between healthy replicas; copying the inputs is sufficient.

The argument breaks as soon as apply has one hidden extra input.

#### The sources to hunt for

| Source | How it sneaks in | Why replicas differ | Repair |
| --- | --- | --- | --- |
| Clock | `time()`, `clock_gettime()`, including the monotonic clock | Each applies at a different moment | Stamp the time into the command |
| Randomness | `rand()`, `/dev/urandom`, random IDs | Each draws its own value | Draw once, store it in the command |
| Iteration order | Walking a hash table | Bucket count, insertion history, hash seed | Use an explicit order with no ties |
| Thread scheduling | Several threads applying the log | Lock acquisition order varies | One apply thread, in LSN order |
| Memory details | Sorting by pointer, reading uninitialized bytes | Address layouts and leftover bytes differ | Compare IDs, initialize everything |
| Local environment | `malloc` fails, disk full, different config or code | It happens on one machine only | Stop that replica; keep config and code identical |

For a failed `malloc` inside apply, do not skip the command and continue. Treat it as fatal, as you did with a failed `fsync`. A *business* failure such as "not enough stock" is different: it follows from state and command, so every replica rejects it identically.

#### Misconception: "Replicas may read their own clocks inside apply"

> [!question] Predict  
> Your team says: "We keep the machine clocks synchronized, so reading them inside apply is fine." Suppose the three clocks agree **perfectly**. Does the original `apply_lock` now give identical states?

> [!check]- Answer & Why  
> **No.**
>
> - **Refute:** synchronized clocks agree about what time it is at a given instant. The replicas do not run apply at the same instant. A stall, a queue or a replay changes *when* the clock is read, and so changes the result.
> - **Repair:** treat time as **data**. Read it once before appending, store it in the record (covered by the CRC), and let apply use only that stored value.

#### Worked example: auditing a raffle draw

Members `ana`, `bo` and `cy` are stored in a hash table. The log holds `DRAW raffle=3`.

```c
user_t *u = nth_in_table_walk(s, rand() % s->n_members);
s->winner = u->id;
```

**Step 1: list every value apply reads, and where it comes from.** This audit works because a divergence must enter through some input.

| Value | Comes from | Verdict |
| --- | --- | --- |
| Raffle ID | command | fine |
| `s->n_members` | state contents | fine |
| `rand()` | this process | **hidden input** |
| Walk order | this table's memory layout | **hidden input** |

**Step 2: show the divergence.** Positions count from 0.

| Replica | `rand() % 3` | Walk order | Winner |
| --- | --- | --- | --- |
| A | 2 | ana, bo, cy | cy |
| B | 0 | ana, bo, cy | ana |
| C | 2 | cy, ana, bo | bo |

**Step 3: fix randomness.** Store a raw draw in the command (`DRAW raffle=3 r=2`). Now A picks `cy`, B picks `cy`, and C **still picks `bo`**. One repaired source does not repair another.

**Step 4: fix order.** Pick position `r % n_members` among member IDs **sorted**. All three pick `cy`.

**Why store `r` and not the winner?** Commands ahead in the log may still add or remove members. Capture outside values before appending, but leave decisions that depend on state to apply.

#### Faded example: eviction from a full cache

```c
if (!table_has(s, c->key) && s->n == s->cap)
    table_remove(s, first_in_table_walk(s));
table_put(s, c->key, c->value);
```

> [!question] Complete steps 2 to 4
>
> 1. *(Done)* Inputs: `c->key` and `c->value` from the command; `s->n` and `s->cap` from state; a victim chosen by walking the table.
> 2. *(Yours)* Which input is hidden?
> 3. *(Yours)* Give a concrete history in which two replicas pick different victims.
> 4. *(Yours)* Write a replacement rule. What must you add to the state?

> [!check]- Answer & Why  
> 2. The **walk order**. It reflects table layout, not only which keys are stored.  
> 3. Replica C restores from a snapshot and reinserts keys in a different order from the original inserts. With collision chains, the order within a bucket changes, so the "first" entry changes.  
> 4. Evict the entry with the **smallest `last_write_lsn`**, breaking any tie by key. Add `last_write_lsn` to each entry and include it in snapshots. It comes entirely from the log. A last-*read* time would not work here: reads are served locally and are not in the log. `s->cap` must also be identical on every replica.

#### Boundary conditions

**Race-free is not deterministic.** Suppose stock is 1, and two threads apply two `TAKE 1` commands under a correct lock. No data race exists, yet the scheduler decides who succeeds. Adding apply threads is therefore not a free speed-up. Start with one apply thread. Parallel apply needs a proof that reordered commands cannot affect each other.

**A command log is not automatically safe to replay twice.** A redo record saying `apple = 3` can be repeated harmlessly. `TAKE apple 2` cannot. Recovery must load a snapshot, then apply each later command exactly once. The snapshot must hold **everything apply reads**, including the deduplication table, `s->now_ms` and any ID counters.

**Agreement is not truth.** A badly wrong stamped time makes all replicas agree on a wrong expiry. Also, time in the state advances only when a command carries a newer stamp.

**Keep side effects outside apply.** An email sent inside apply goes out from three replicas and again on replay. Have apply record that an email is owed. A separate sender delivers it, with a request identifier because delivery may repeat.

#### Catching divergence in a test

A **state digest** is a checksum of the logical state. Hash fields in a fixed order, never raw structs or pointers.

```c
uint32_t state_digest(const state_t *s) {
    lock_t **v = collect_entries(s);            /* arbitrary walk order */
    qsort(v, s->n, sizeof *v, by_key);          /* fixed order */
    uint32_t h = crc32_update(0, &s->now_ms, sizeof s->now_ms);
    for (size_t i = 0; i < s->n; i++) {
        h = crc32_update(h, v[i]->key, strlen(v[i]->key) + 1);
        h = crc32_update(h, &v[i]->owner, sizeof v[i]->owner);
        h = crc32_update(h, &v[i]->expires_ms, sizeof v[i]->expires_ms);
    }
    free(v);
    return h;
}
```

Then run three state instances in one process and disturb them on purpose:

```c
state_t *r[3] = { state_new(8), state_new(64), state_new(1024) };  /* bucket counts */
for (size_t i = 0; i < len; i++) {
    for (int k = 0; k < 3; k++) {
        if (k == 1)                              /* delay B to expose clock reads */
            nanosleep(&(struct timespec){0, 3000000}, NULL);
        apply(r[k], &log[i]);
    }
    uint32_t d = state_digest(r[0]);
    if (state_digest(r[1]) != d || state_digest(r[2]) != d) {
        printf("first divergence at LSN %llu\n", (unsigned long long)log[i].lsn);
        break;
    }
}
```

Because the digest includes `expires_ms`, the clock bug is caught at LSN 3, where it starts. A passing run is evidence, not proof: it covers only this log and these disturbances.

---

### Contrasting Cases

| Case | Diverges | Deterministic | Deciding difference |
| --- | --- | --- | --- |
| New order ID | `id = random_id();` | `id = ++s->next_id;` | The counter is part of the state |
| Audit field | `created = time(NULL);` | `created = c->now_ms;` | Time arrives in the command |
| Applying the log | 4 workers take commands from one queue | 1 thread applies in LSN order | Who chooses the order: the scheduler or the log |

**Non-example (looks like a violation but is not):**

```c
int64_t t0 = local_clock_ns();
apply_put(s, c);
histogram_record(&local_metrics, local_clock_ns() - t0);
```

This reads a local clock, and replicas will record different durations. The value never reaches the replicated state or the reply, so determinism holds. The test is **not** "does this code call a clock?" It is "can the clock's value change the state or reply?"

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> State the rule apply must obey. Explain why it makes identical logs sufficient. Name four sources of nondeterminism.

> [!check]- Answer & Why  
> The new state and reply depend only on the previous state and the command. Replicas that start equal and take the same next command therefore stay equal, step after step. Any four of: clocks, randomness, iteration order, thread scheduling, memory addresses or uninitialized bytes, local failures, differing config or code. Each is a route for information that is not in the log.

> [!question] 2. Discrimination  
> Which of these can make replicas diverge? Assume equal starting contents but different table walk orders.
>
> - (a) `s->balance[c->acct] += c->amount;`
> - (b) `e->id = s->next_id++;`
> - (c) Walk the table, adding `uint64_t` amounts into `s->total`.
> - (d) Walk the table, pushing each ID onto `s->payout_queue`.
> - (e) Walk the table, adding `double` amounts into `s->total_f`.

> [!check]- Answer & Why  
> **(d) and (e).**
>
> - (a) and (b) use only state and command.
> - (c) walks in different orders, but unsigned integer addition gives the same total in any order.
> - (d) saves the walk order into the state.
> - (e) rounds after each addition, so order can matter. With doubles, `(1e16 + 1) + 1` gives `1e16`, but `1e16 + (1 + 1)` gives `1e16 + 2`.
>
> Iteration is a problem only when its order can change a result.

> [!question] 3. Novel transfer  
> A rate limiter gives each user a "bucket" of tokens that refills over time. Find the problems and rewrite it.
>
> 
>
```c
int apply_allow(state_t *s, const cmd_t *c) {
    bucket_t *b = bucket_get_or_create(s, c->user);
    b->tokens += (now_sec() - b->last_sec) * s->rate;   /* double */
    if (b->tokens > s->cap) b->tokens = s->cap;
    b->last_sec = now_sec();
    if (b->tokens < 1.0) return 0;
    b->tokens -= 1.0;
    return 1;
}
```

> [!check]- Answer & Why  
> Both clock reads are hidden inputs, and they can even differ from each other. Floating-point results can also differ between builds, so integers remove that risk. Count in thousandths of a token: at a rate of *R* tokens per second, each millisecond adds exactly *R* thousandths.
>
> 
>
```c
int apply_allow(state_t *s, const cmd_t *c) {
    if (c->now_ms > s->now_ms) s->now_ms = c->now_ms;
    bucket_t *b = bucket_get_or_create(s, c->user);  /* new: full, last_ms = s->now_ms */
    b->milli += (s->now_ms - b->last_ms) * s->rate_per_s;
    if (b->milli > s->cap_milli) b->milli = s->cap_milli;
    b->last_ms = s->now_ms;
    if (b->milli < 1000) return 0;
    b->milli -= 1000;
    return 1;
}
```
>
> `ALLOW` changes state, so it must be a logged command. `rate_per_s` and `cap_milli` must be identical everywhere, and every field used here belongs in the snapshot and digest.

> [!question] 4. Spiral link: recovery  
> A snapshot covers LSN 40 and holds `apple = 10`. The log continues:
>
> - LSN 41: `TAKE apple 2`, request `r-17`
> - LSN 42: `TAKE apple 3`, request `r-18`
> - LSN 43: `TAKE apple 2`, request `r-17` (a client retry)
> - LSN 44: half-written
>
> What is the recovered state? Why is replaying `TAKE` acceptable here?

> [!check]- Answer & Why  
> **`apple = 5`.** Truncate the torn LSN 44. Apply 41 and 42. At LSN 43, the deduplication table already holds `r-17`, so apply returns the stored reply without subtracting again.
>
> `TAKE` is not idempotent by itself. Replay is correct because it starts from a state that does not yet contain LSN 41 onward, and applies each record once. If recovery crashes midway, discard the partial in-memory state and restart from the snapshot. The torn record was never acknowledged if you acknowledge only after `fsync`.

---

### Retention Anchors

**Primitives**

- **Command log:** ordered inputs, not resulting state.
- **Deterministic apply:** (old state, command) decides (new state, reply).
- **Source of nondeterminism:** any other influence on that result.

**Causal edges**

- Same start + same log + deterministic apply → same state.
- Clock or random value needed → capture it once, before appending, and store it in the command.
- Order can affect the result → define that order from logged or stored values, with no ties.
- Snapshot omits something apply reads → recovered replica can diverge.

**Refuted**

- "Each replica can read its own clock inside apply." Apply moments differ, even with perfect clocks.
- "Identical logs guarantee identical replicas." Only with deterministic apply.
- "Race-free means deterministic." A correct lock still lets the scheduler choose the order.
