## Merges That Always Converge: CRDTs

### Advance Organizer

**Goal.** By the end you can write a counter that several replicas update independently, combine their copies safely, test that the combining rule is safe, and say what it *cannot* protect.

**Prerequisite refreshers.**

- **Invariants and counterexamples:** an invariant is a statement that must be true in every reachable state, and one trace that makes it false refutes it.
- **Retries without double effects:** an idempotent operation has the same effect whether applied once or many times.
- **Version vectors and siblings:** element-wise comparison of per-replica counters detects concurrent writes, which are then kept as *sibling* values for someone to merge.

**When this applies.** Several replicas accept writes on their own (multi-leader or leaderless), including during a partition, and you want their copies to combine without a person or a leader choosing a winner.

**Terms.**

- A **merge** is a function that takes two copies of the state and returns one.
- Replicas **converge** when they end up holding the same state.
- A **CRDT** (conflict-free replicated data type) is a data type whose state, updates and merge are designed together so that replicas always converge.

> [!question] Entry Prediction  
> Replicas A and B both show a post with **10 likes**. A partition separates them. A receives 3 new likes (shows 13). B receives 2 (shows 12). The partition heals.
>
> 1. What total *should* both show?
> 2. What happens if the merge **adds** the two totals, and B's message is delivered twice?
> 3. What happens if the merge takes the **larger** total?

> [!check]- Answer & Why
>
> 1. **15**: the 10 shared likes, plus 3, plus 2.
> 2. A computes 13 + 12 = 25, then 25 + 12 = 37 on the duplicate. Adding counts the shared 10 again, and every redelivery counts B's total again.
> 3. Both show 13. B's 2 likes vanish, although users were told they succeeded.
>
> A single total has forgotten *who counted what*, so no merge of two bare totals can recover 15 without extra information.

### Conceptual Why + Worked Example

#### Step 1: Name what the network can do to a merge

The network delays, duplicates and reorders messages. A replica may also receive states bundled together by a middle replica. A safe merge must not care about any of this.

| Network behaviour | Law the merge needs | Formula |
| --- | --- | --- |
| Copies arrive in either order | **Commutative**: swapping inputs changes nothing | $m(a,b) = m(b,a)$ |
| Copies are combined in different groupings, e.g. through a relay | **Associative**: regrouping changes nothing | $m(m(a,b),c) = m(a,m(b,c))$ |
| The same copy arrives again | **Idempotent**: merging a copy with itself changes nothing | $m(a,a) = a$ |

#### Step 2: Test candidate merges with small numbers

| Merge | Swap order | Regroup (2, 4, 8) | Repeat (2 with 2) |
| --- | --- | --- | --- |
| add | ✅ | ✅ 14 = 14 | ❌ gives 4 |
| average | ✅ | ❌ 5.5 vs 4 | ✅ gives 2 |
| keep the first input | ❌ | ✅ | ✅ |
| **max** | ✅ | ✅ 8 = 8 | ✅ gives 2 |

`max` passes all three. But the Entry Prediction showed that `max` on *totals* loses likes. The fix is to change **what we store**.

#### Step 3: Give each replica its own slot

A **grow-only counter** is a counter that supports only increments. Its state is a dictionary with one entry (a **slot**) per replica.

- **Increment:** a replica adds 1 to *its own slot only*.
- **Value:** the sum of all slots.
- **Merge:** for each slot, take the max.

Why each rule works:

- **Max within a slot is safe** because only the owner writes that slot, and it only goes up. A larger number is therefore a newer one that already includes the smaller one.
- **Sum across slots is safe** because different slots count different increments, so nothing is counted twice.

This has the same shape as merging version vectors: an element-wise max. Here the numbers *are* the data.

#### Step 4: Trace the same failure again

Assume the original 10 likes were 6 counted at A and 4 at B.

```mermaid
sequenceDiagram
    participant A as Replica A
    participant B as Replica B
    Note over A,B: Both hold [A=6, B=4], value 10
    Note over A,B: Partition begins
    Note over A: 3 likes give [A=9, B=4], value 13
    Note over B: 2 likes give [A=6, B=6], value 12
    Note over A,B: Partition heals
    B->>A: [A=6, B=6]
    Note over A: max per slot gives [A=9, B=6], value 15
    B->>A: duplicate of [A=6, B=6]
    Note over A: unchanged, value 15
    A->>B: [A=9, B=6]
    Note over B: max per slot gives [A=9, B=6], value 15
```

An old `[A=6, B=4]` message arriving even later also changes nothing, because every one of its slots is already covered.

#### Step 5: Write it in code

Save this as `gcounter.py`.

```python
import random

def new_counter():
    return {}                        # a missing slot means 0

def increment(state, me):
    new = dict(state)                # copy, so messages already "sent" don't change
    new[me] = new.get(me, 0) + 1     # only MY slot, only upward
    return new

def value(state):
    return sum(state.values())       # slots count different events, so add them

def merge(x, y):
    # "|" collects every replica name found in either copy
    return {r: max(x.get(r, 0), y.get(r, 0)) for r in x.keys() | y.keys()}
```

#### Step 6: Attack it with a hostile network

Add this below. It drops, duplicates and reorders messages using a seeded random generator, so any failure can be replayed.

```python
def simulate(seed):
    rng = random.Random(seed)
    replicas = {r: new_counter() for r in "ABC"}
    network = []                               # list used as a message queue
    done = 0                                   # true number of increments
    for _ in range(200):
        r = rng.choice("ABC")
        roll = rng.random()
        if roll < 0.4:
            replicas[r] = increment(replicas[r], r)
            done += 1
        elif roll < 0.7:
            dest = rng.choice([d for d in "ABC" if d != r])
            network.append((dest, replicas[r]))
        elif network:
            i = rng.randrange(len(network))    # reorder
            dest, state = network[i]
            if rng.random() < 0.8:
                network.pop(i)                 # otherwise it stays and can repeat
            if rng.random() < 0.8:             # otherwise this delivery is lost
                replicas[dest] = merge(replicas[dest], state)
    for src in "ABC":                          # heal: everyone hears from everyone
        for dst in "ABC":
            replicas[dst] = merge(replicas[dst], replicas[src])
    assert all(value(s) == done for s in replicas.values()), (seed, replicas, done)

for seed in range(1000):
    simulate(seed)
print("all runs converged to the true count")
```

Run `python gcounter.py`. Then change `max(...)` in `merge` to addition and run it again. The assertion should fail, and its message shows you the seed and the inflated states.

#### Step 7: Name the guarantee

**Strong eventual consistency** has two halves:

1. **Liveness:** an update held by a live replica eventually reaches every live replica.
2. **Safety:** any two replicas that have received the same set of updates are in the same state, whatever the order, grouping or repetition.

Plain eventual consistency promises only that replicas converge at *some later point* once writes stop. The strong version says that having the same updates is already enough: no extra round, vote or rollback.

Why the counter satisfies the safety half: the three laws mean a replica's state depends only on *which* states were merged into it. Each slot is the largest owner count it has seen, and upward-only updates make that the latest one.

"Strong" does **not** mean linearizable. During a partition, A can read 13 while B reads 12. Both reads are stale, and both are allowed.

### Faded Example

Now support a bank-style account with deposits and withdrawals. Slots cannot go down, so keep **two** grow-only counters: total deposited and total withdrawn. Amounts are always positive.

> [!question] Fill in blanks 1 to 3, then answer 4
>
> 
>
```python
def new_account():
    return {"dep": {}, "wd": {}}

def withdraw(acct, me, amount):
    wd = dict(acct["wd"])
    wd[me] = wd.get(me, 0) + amount
    return {"dep": acct["dep"], "wd": wd}

def deposit(acct, me, amount):
    dep = dict(acct["dep"])
    dep[me] = __________                      # blank 1
    return {"dep": dep, "wd": acct["wd"]}

def balance(acct):
    return __________                         # blank 2

def merge_account(x, y):
    return {"dep": __________,                # blank 3
            "wd":  __________}
```
>
> 4. Both replicas hold deposits `{A: 50}`. During a partition, A deposits 20 and B withdraws 10. What is the merged balance?

> [!check]- Answer & Why
>
> 1. `dep.get(me, 0) + amount`: only your own slot, and upward because the amount is positive.
> 2. `value(acct["dep"]) - value(acct["wd"])`: subtraction happens only when **reading**. Stored numbers never decrease.
> 3. `merge(x["dep"], y["dep"])` and `merge(x["wd"], y["wd"])`: merge like with like. Each part obeys the three laws, so the pair does too.
> 4. Deposits `{A: 70}`, withdrawals `{B: 10}`, balance **60**.
>
> If a withdrawal instead lowered a deposit slot, a peer's older, larger number would win the next `max` and undo the withdrawal.

### Boundary Conditions & Failure Modes

#### Converging is not the same as staying correct

Invariant: **balance ≥ 0**. Each replica checks it before withdrawing.

| Step | Replica A | Replica B |
| --- | --- | --- |
| Synced | deposits `{A: 100}`, balance 100 | same |
| Partition: each withdraws 80 | check passes, balance 20 | check passes, balance 20 |
| Heal and merge | withdrawals `{A: 80, B: 80}`, balance **−60** | balance **−60** |

The merge worked perfectly: both replicas agree on a forbidden state. **Misconception refuted:** "CRDTs make any application logic conflict-free." They resolve differences in *data*. They cannot take back a decision already made on incomplete information. Unique usernames and the last seat on a flight fail the same way.

Your options:

| Option | What you gain | What you pay |
| --- | --- | --- |
| Send all withdrawals to one home leader | The check sees every withdrawal (while there is only one leader) | Replicas cut off from it must refuse |
| Pre-split the allowance (A may spend 50, B may spend 50) | Safe while partitioned | A request may be refused although money remains elsewhere |
| Allow overdrafts and compensate later | Always accepts | The invariant is no longer guaranteed |

#### When convergence or counting itself breaks

| Failure | What happens | Defence |
| --- | --- | --- |
| A sends slot = 5, loses unsynced data, restarts at 3, increments to 4 | `max(4, 5) = 5`: the new increment disappears | fsync before acknowledging or sharing; after possible disk loss, use a new replica ID |
| Two processes use the same ID (e.g. a cloned machine) | Their separate increments hide each other under `max` | Unique ID per writer |
| A client retries "like" after a timeout | Counted twice: **idempotent merge does not make increment idempotent** | Durable request-ID deduplication, covering every replica a retry can reach |
| A retired replica's slot is deleted | An old copy brings it back; if all copies drop it, its counts are lost | Keep the slot |
| A partition never heals | No convergence between the two sides | The liveness half needs delivery, for example by repeated anti-entropy |

Also note that "last-write-wins with a tie-break" can pass all three laws. Replicas converge while acknowledged writes are silently lost. **The laws guarantee sameness, not meaning.**

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Problem 1: From a blank file  
> Write `new_counter`, `increment`, `value` and `merge`. Then write a randomized test of the three merge laws, plus a test that an increment is never undone by merging with the older state.

> [!check]- Answer & Why
>
> 
>
```python
import random

def new_counter():
    return {}

def increment(state, me):
    new = dict(state)
    new[me] = new.get(me, 0) + 1
    return new

def value(state):
    return sum(state.values())

def merge(x, y):
    return {r: max(x.get(r, 0), y.get(r, 0)) for r in x.keys() | y.keys()}

rng = random.Random(1)

def rand_state():
    return {r: rng.randint(0, 5) for r in "ABC" if rng.random() < 0.7}

for _ in range(10_000):
    x, y, z = rand_state(), rand_state(), rand_state()
    assert merge(x, y) == merge(y, x)                        # commutative
    assert merge(merge(x, y), z) == merge(x, merge(y, z))    # associative
    assert merge(x, x) == x                                  # idempotent
    after = increment(x, rng.choice("ABC"))
    assert merge(x, after) == after                          # update survives
    assert value(after) == value(x) + 1
```
>
> The fourth check matters because the three laws say nothing about updates. Passing random tests is evidence, not proof. The proof here is that `max` obeys all three laws in each slot independently.

> [!question] Problem 2: Judge the merges  
> For each, give a counterexample or explain why it is safe for a grow-only counter.
>
> - **M1:** keep whichever dictionary has the larger total (on a tie, keep the first).
> - **M2:** add slot by slot.
> - **M3:** take the min slot by slot, treating a missing slot as 0.

> [!check]- Answer & Why
>
> - **M1 is unsafe.** With `x = {A: 1}` and `y = {B: 1}`, `M1(x, y)` returns `x` but `M1(y, x)` returns `y`, so it is not commutative. It also discards one side's increments.
> - **M2 is unsafe.** `M2({A: 1}, {A: 1}) = {A: 2}`, so it is not idempotent. A duplicate delivery invents a like.
> - **M3 is unsafe even though it passes all three laws.** Start at `{}`, increment to `{A: 1}`, then merge with the old `{}`: the result is `{A: 0}`. Updates move up while the merge moves down, so merging erases work.

> [!question] Transfer: Face the hostile reviewer  
> Three kiosks sell tickets for a 100-seat hall, sometimes offline. You propose that each kiosk stores a **set of sale IDs**, the merge is set union, and tickets sold is the set's size. A retry keeps its original ID.
>
> 1. Does the merge obey the three laws?
> 2. Reviewer: "A customer retries at a second kiosk. You will count the sale twice."
> 3. Reviewer: "You said CRDT, so overselling is impossible. Correct?"

> [!check]- Answer & Why
>
> 1. **Yes.** Union ignores order and grouping, and a set unioned with itself is unchanged. Sales only add IDs, so merging never removes one.
> 2. **Not in the merged count.** Both kiosks hold the same ID, and union keeps one copy. This works across replicas where separate counter slots would count two. The price is that stored state grows with every sale.
> 3. **No.** With 99 seats sold and known everywhere, two partitioned kiosks can each sell one more, giving 101. To enforce the limit offline, give the kiosks fixed allowances of 34, 33 and 33. Each checks its own set against its share, so the union cannot exceed 100. A kiosk may then turn customers away while another has unsold seats. A retry at a second kiosk also uses up part of that kiosk's share until the duplicate is reconciled with its allowance.

### Retention Anchors

**Decision triggers**

- "Replicas accept writes independently" → ask what the merge function is.
- "The merge is safe" → test order, grouping and repetition, then check that updates survive merging.
- "There is a limit, uniqueness rule or last item" → merging alone will not protect it.

**Invariants**

- Only the owner increases its slot.
- Value = sum across slots. Merge = max within each slot.
- Same updates received means same state.

**Common traps**

| Trap | Correction |
| --- | --- |
| "Add the two replicas' totals" | Shared history and duplicates get counted again |
| "Take the larger total" | Concurrent increments are lost |
| "Idempotent merge, so retries are harmless" | A retried increment is a new increment unless deduplicated |
| "Converged, so correct" | Replicas can all agree on a negative balance |
| "Strong eventual consistency is strong consistency" | Stale reads are still allowed |
