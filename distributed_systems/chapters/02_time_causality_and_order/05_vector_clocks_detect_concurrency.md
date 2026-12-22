## Vector Clocks Detect Concurrency

### Advance Organizer

**Goal.** By the end you can, from a blank page:

- write the code that **compares** and **merges** vector timestamps,
- label any two events *before*, *after*, or *concurrent*, and
- predict how much extra data this costs as the number of writers grows.

**Prerequisite refresher.** A Lamport clock is one counter per process, increased on every event and set by max-then-increment on receive, so if event $e$ happens before event $f$, then $L(e) < L(f)$, but the reverse does not follow.

**When to use this procedure.** Use it when several processes can change the same data, and you must know whether one change was made *with knowledge of* another. You saw that last-write-wins (LWW) can silently discard an acknowledged write. Vector clocks let you detect when that is about to happen.

**Reminder.** *Concurrent* means neither event happens before the other. It does not mean "at the same instant."

---

### Entry Prediction

> [!question] Predict before reading on  
> Replica A writes `cart = {milk}` at Lamport time 1. Replica B has done six unrelated events, then writes `cart = {eggs}` at Lamport time 7. No messages pass between A and B before these writes.
>
> Later they exchange data and keep the value with the larger timestamp. What is in the cart? Can the numbers 1 and 7 tell you whether B had seen the milk?

> [!check]- Answer & Why  
> The cart is `{eggs}`, and the milk is silently lost.
>
> The numbers **cannot** tell you whether B had seen it. If B had received A's write first, B's number would be larger than 1. But B's number can also be larger just because B was busy. One number mixes "what I did" with "what I heard about," so you cannot separate them afterwards.

---

### Conceptual Why + Worked Example

#### The idea: keep a separate tally per process

Instead of one number, each process keeps a short list with **one counter for every process**. With processes A, B, and C, the list is written `[A, B, C]`.

A **vector timestamp** is a copy of that list attached to an event. ("Vector" here just means an ordered list of numbers.) Read `[2,3,0]` as: "This event knows about 2 events at A, 3 at B, and none at C."

Three rules maintain it. All entries start at 0.

| When | What the process does |
| --- | --- |
| Local event (such as a write) | Add 1 to **its own** entry |
| Send | Add 1 to its own entry, then attach a copy of the whole list |
| Receive | **Merge on receive:** keep the larger number in each position, *then* add 1 to its own entry |

#### Worked trace

Three replicas each hold a shopping cart.

```mermaid
sequenceDiagram
    participant A
    participant B
    participant C
    Note over A: a1 write milk [1,0,0]
    Note over B: b1 write eggs [0,1,0]
    Note over C: c1 write tea [0,0,1]
    A->>B: a2 send, clock [2,0,0]
    Note over B: b2 receive [2,2,0]
    B->>C: b3 send, clock [2,3,0]
    Note over C: c2 receive [2,3,2]
    Note over C: c3 write combined cart [2,3,3]
```

| Event | Calculation | Clock after | Why |
| --- | --- | --- | --- |
| a1: A writes | A's entry +1 | `[1,0,0]` | A knows only its own write |
| b1: B writes | B's entry +1 | `[0,1,0]` | B has heard nothing from A |
| c1: C writes | C's entry +1 | `[0,0,1]` | C has heard nothing |
| a2: A sends to B | A's entry +1 | `[2,0,0]` | Sending is an event, and the message carries this list |
| b2: B receives | larger of `[0,1,0]` and `[2,0,0]` is `[2,1,0]`, then B +1 | `[2,2,0]` | B absorbs A's knowledge, then counts the receive itself |
| b3: B sends to C | B's entry +1 | `[2,3,0]` | The message passes on what B knows about A too |
| c2: C receives | larger of `[0,0,1]` and `[2,3,0]` is `[2,3,1]`, then C +1 | `[2,3,2]` | C learns about A without ever hearing from A directly |
| c3: C writes | C's entry +1 | `[2,3,3]` | This write is made after hearing all of the above |

#### Comparing two timestamps

**Element-wise comparison** means comparing position by position: A against A, B against B, C against C.

| What you find comparing X with Y | Verdict |
| --- | --- |
| No position of X is larger, and at least one position of Y is larger | X is **before** Y |
| At least one position of X is larger, and no position of Y is larger | X is **after** Y |
| Each side is larger somewhere | **Concurrent** |
| All positions match | **Equal** (the same event, or a copy of the same timestamp) |

Apply it to the trace, and set it beside the Lamport numbers for the same events:

| Pair | Vectors | Verdict for the first event | Lamport numbers |
| --- | --- | --- | --- |
| a1, b2 | `[1,0,0]`, `[2,2,0]` | before | 1, 3 |
| a2, b1 | `[2,0,0]`, `[0,1,0]` | concurrent (A larger on left, B on right) | 2, 1 |
| c1, b3 | `[0,0,1]`, `[2,3,0]` | concurrent | 1, 4 |
| c2, a1 | `[2,3,2]`, `[1,0,0]` | after | 5, 1 |

Look at the third row. Lamport numbers 1 and 4 suggest an order. The vectors show that neither event knew of the other.

#### Using it on stored values

Keep two things separate:

- the **replica's clock**, which changes with every event, and
- each stored value's **tag**, which is the timestamp of the write that created it and never changes.

A message carries the sender's clock *and* the values with their tags. The clock is merged. The **tags** are compared to decide what to keep.

| Moment | Already stored | Arriving | Result |
| --- | --- | --- | --- |
| b2, at B | eggs `[0,1,0]` | milk `[1,0,0]` | Concurrent, so keep **both** |
| c2, at C | tea `[0,0,1]` | milk `[1,0,0]`, eggs `[0,1,0]` | All concurrent, so keep **three** |
| c3, at C | the three above | application writes `{milk, eggs, tea}` tagged `[2,3,3]` | New tag is after all three, so it replaces them |

Notice who did what. The vectors **detected** the conflict. The application **chose** the combined cart. The vector on that new write then records that it supersedes the three old versions.

#### The code

Save this as `vc.py` and run `python3 vc.py`. Positions 0, 1, 2 stand for A, B, C.

```python
def merge(mine, theirs):
    result = []
    for k in range(len(mine)):
        result.append(max(mine[k], theirs[k]))  # larger knowledge per process
    return result

def on_receive(mine, theirs, me):
    v = merge(mine, theirs)   # first absorb what the sender knew
    v[me] += 1                # then count the receive as my own event
    return v

def compare(x, y):            # answers: what is x relative to y?
    x_bigger = False
    y_bigger = False
    for k in range(len(x)):   # check EVERY position before deciding
        if x[k] > y[k]:
            x_bigger = True
        elif y[k] > x[k]:
            y_bigger = True
    if x_bigger and y_bigger:
        return "concurrent"
    if x_bigger:
        return "after"
    if y_bigger:
        return "before"
    return "equal"

print(on_receive([0,1,0], [2,0,0], 1))   # [2, 2, 0]
print(compare([0,0,1], [2,3,0]))         # concurrent
print(compare([1,0,0], [2,2,0]))         # before
```

#### Why it works

The rules preserve one invariant:

> For an event $e$, entry $k$ of its vector $V(e)$ equals the number of events at process $k$ that are $e$ itself or happen before $e$.

- **Own entry +1** adds the new event to that count.
- **Larger value on receive** combines two histories. A history containing A's 2nd event also contains A's 1st. So one history holding 1 event of A and another holding 2 combine to hold **2**, not 3. That is why you take the maximum and do not add.

This gives the property Lamport clocks lack, for two different events:

$$
e \rightarrow f \quad\text{exactly when}\quad V(e) \text{ is before } V(f)
$$

- **Forward:** if $e$ happens before $f$, everything $e$ knew, $f$ knows too, plus at least $f$ itself.
- **Backward:** suppose $e$ is the 2nd event at A, and $f$'s A entry is at least 2. Then $f$'s history includes A's 2nd event, which is $e$.

#### Worked calculation: what does it cost?

The extra bookkeeping stored beside a value is called **metadata**. With $n$ writers and 8 bytes per counter, one full vector takes $8n$ bytes. For 10 million stored versions:

| Writers | Per version | All versions |
| --- | --- | --- |
| 3 | 24 bytes | 240 MB |
| 1,000 | 8,000 bytes | 80 GB |

Growth is linear in the number of writer identities, and every message carries it too. If you store names with the counters, the cost is higher still. This is not just a clumsy design: it has been proven (Charron-Bost, 1991) that capturing happens-before exactly by position-wise comparison can require $n$ entries for $n$ processes.

---

### Faded Example

Fill in the blanks. The order is `[A,B,C]`, and all clocks start at zero.

> [!question] Part 1: Complete the trace
>
| Event | Clock after |
| --- | --- |
| b1: B writes `{pen}` | `[0,1,0]` |
| b2: B sends to A, carrying `{pen}` and its tag | `[0,2,0]` |
| a1: A writes `{ink}` before the message arrives | ______ |
| a2: A receives B's message | merged: ______ then final: ______ |
| a3: A writes `{pen, ink}` | ______ |
| c1: C writes `{cap}`, with no messages | `[0,0,1]` |
>
> 1. At a2, how does the arriving `{pen}` tag compare with the `{ink}` tag, and what does A store?
> 2. Label a3 relative to b1, and a3 relative to c1.

> [!check]- Answer & Why
>
> - a1 is `[1,0,0]`: A has heard nothing yet.
> - a2 merges to `[1,2,0]`, then A adds 1, giving `[2,2,0]`.
> - a3 is `[3,2,0]`.
>
> 1. `[0,1,0]` and `[1,0,0]` are **concurrent**, so A stores both. Arriving later at A does not make `{pen}` newer.
> 2. a3 is **after** b1, because A had received B's knowledge. a3 is **concurrent** with c1: A is larger on the A and B positions, while C is larger on the C position.

> [!question] Part 2: Complete the keep-or-discard rule  
> `stored` is a list of `(value, tag)` pairs that are all concurrent with each other. `incoming` is one more pair.
>
> 
>
```python
def receive_version(stored, incoming):
    new_value, new_tag = incoming        # split the pair into two variables
    kept = []
    for value, tag in stored:
        r = compare(new_tag, tag)
        if r == ______ or r == ______:
            return stored                # incoming adds nothing
        if r != ______:
            kept.append((value, tag))
    kept.append(incoming)
    return kept
```

> [!check]- Answer & Why  
> The blanks are `"before"`, `"equal"`, and `"after"`.
>
> - **Before or equal:** you already hold something at least as new, so ignore the arrival. This also makes duplicate delivery harmless.
> - **After:** the incoming write was made with knowledge of this stored one, so drop the stored one.
> - **Concurrent:** keep both.
>
> Returning early is safe. If the arrival were before one stored version and after another, those two stored versions would be ordered, which contradicts the starting condition.

---

### Boundary Conditions & Failure Modes

#### Misconception 1: "Vector clocks resolve conflicting writes"

They only report the relationship. Start with `{milk, eggs}`. One replica removes milk, giving `{eggs}`. Concurrently, another adds tea, giving `{milk, eggs, tea}`.

The vectors say "concurrent." If your application combines the two sets, **the removed milk comes back**. If it picks one, a change is lost. The vectors hold no information about what a cart is or what the user meant. You need a separate, application-specific rule.

Also, merging **clocks** (the larger number per position) is not merging **data**.

#### Misconception 2: "Incomparable vectors indicate a bug"

In the worked trace, b1 `[0,1,0]` and c1 `[0,0,1]` are incomparable because B and C had not communicated. That is the **correct** answer. During a network partition, replicas that keep accepting writes are expected to produce concurrent versions. Treating this as an error, or forcing an order, brings back silent data loss.

#### Failure: the counter is lost in a crash

Order here is `[A,B]`.

1. A writes `{milk}` `[1,0]`, then `{milk, tea}` `[2,0]`, and sends the latter to B.
2. A crashes. Its counter was only in memory, so it restarts at `[0,0]`.
3. A accepts a write `{jam}`, tags it `[1,0]`, and sends it to B.
4. B sees `[1,0]` as **before** `[2,0]` and discards the jam.

An acknowledged write is gone. Either save the counter durably (with fsync) **before** any tag leaves the process or a write is acknowledged, or restart under a new identity such as `A2`. A new identity adds another entry to the vectors.

#### Other limits

| Situation | What goes wrong |
| --- | --- |
| You compare the replica's **clock** instead of the value's **tag** | A delayed write can look old merely because the replica heard later news from its sender, so a value never stored gets discarded |
| You delete entries to save space | Results can change. Removing A from `{A:1}` leaves `{}`, which looks before `{B:1}` although the two were concurrent |
| Information travels outside the system, such as by phone call | The vectors say "concurrent" although a person's action depended on the other write |
| A write is labeled "after" another | The writer's process **could have** known the old value. This does not prove the new value includes it |
| A process lies about its counters (Byzantine fault) | The invariant no longer holds, and the verdicts cannot be trusted |

Message loss, delay, and reordering do **not** break the comparison. A lost message just means less knowledge was passed on.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] 1. Write it from blank  
> Vector timestamps are now dictionaries such as `{"A": 2, "B": 1}`. A missing name means 0. Write `merge(x, y)` and `compare(x, y)`. The call `d.get(name, 0)` returns 0 when `name` is absent.
>
> Test cases:
>
> - `compare({"A":1}, {"B":1})`
> - `compare({"A":1}, {"A":1, "B":2})`
> - `compare({"A":1, "B":0}, {"A":1})`
> - `merge({"A":2}, {"A":1, "B":3})`

> [!check]- Answer & Why
>
> 
>
```python
def merge(x, y):
    result = dict(x)                  # copy, so the input is not changed
    for name in y:
        result[name] = max(result.get(name, 0), y[name])
    return result

def compare(x, y):
    x_bigger = False
    y_bigger = False
    for name in merge(x, y):          # every name found on either side
        if x.get(name, 0) > y.get(name, 0):
            x_bigger = True
        elif y.get(name, 0) > x.get(name, 0):
            y_bigger = True
    if x_bigger and y_bigger:
        return "concurrent"
    if x_bigger:
        return "after"
    if y_bigger:
        return "before"
    return "equal"
```
>
> The expected results are `"concurrent"`, `"before"`, `"equal"`, and `{"A":2, "B":3}`.
>
> The common bug is looping over only `x`'s names. That misses entries found only in `y`, and reports wrong verdicts.

> [!question] 2. Label the pairs  
> Order is `[A,B,C]`. These events happen:
>
> - c1: C writes. c2: C sends to B.
> - a1: A writes.
> - b1: B receives C's message. b2: B writes. b3: B sends to A.
> - a2: A writes before B's message arrives. a3: A receives it.
>
> Label the first event relative to the second: (c1, b2), (a1, b2), (a2, b3), (a3, c2). For which of the first two pairs could Lamport numbers mislead you, and why?

> [!check]- Answer & Why  
> The vectors are: c1 `[0,0,1]`, c2 `[0,0,2]`, a1 `[1,0,0]`, b1 `[0,1,2]`, b2 `[0,2,2]`, b3 `[0,3,2]`, a2 `[2,0,0]`, a3 `[3,3,2]`.
>
> - (c1, b2): **before**, through the chain c1, c2, b1, b2.
> - (a1, b2): **concurrent**, since no chain of local steps and messages links them.
> - (a2, b3): **concurrent**, since A had not yet received anything.
> - (a3, c2): **after**, since C's knowledge reached A through B.
>
> The pair (a1, b2) misleads: the Lamport numbers are 1 and 4, which looks like an order although neither event could have influenced the other.

> [!question] 3. Predict the growth  
> A store holds 2,000,000 versions with 8-byte counters. Compare metadata size for 5 writing servers against 50,000 writing phones. Assume the worst case, where every writer appears in every version's history, and ignore the bytes for names.

> [!check]- Answer & Why
>
> - **5 writers:** 40 bytes per version, for 80 MB in total.
> - **50,000 writers:** 400,000 bytes per version, for 800 GB in total.
>
> Writers increased 10,000 times, so metadata did too. This is an upper bound. A dictionary stores only the writers in that version's history, so the real figure may be much smaller, while the names add some bytes back.

> [!question] 4. Transfer: face a hostile reviewer  
> To shrink vectors, your team gives entries only to the 5 servers. A server receiving a phone's write adds 1 to its own entry and tags the value.
>
> Phones P1 and P2 both read an empty cart tagged `{}`. P1 writes `{milk}` through server A, then P2 writes `{eggs}` through server A without seeing the milk.
>
> A reviewer says, "This loses data." Is the reviewer right? Propose a repair using something you already know, and state its cost.

> [!check]- Answer & Why  
> **The reviewer is right.** The tags are `{A:1}` and `{A:2}`, so milk appears to be before eggs and is discarded. Both phones may have been told their write succeeded.
>
> The vector correctly records that server A handled eggs after milk. It does **not** record what P2 had seen, because phones have no entries.
>
> **One repair:** use atomic compare-and-set. Each phone sends the tag it read. Server A accepts only if that tag still equals the current one. P1 succeeds. P2 sends `{}` while the current tag is `{A:1}`, so it is rejected and must read again.
>
> **Cost:** rejections and retries, plus an extra round trip for the rejected writer. This check protects writes at one server only. If two servers accept writes independently during a partition, their tags `{A:1}` and `{B:1}` are still correctly reported as concurrent, and the application must resolve them.

---

### Retention Anchors

**Decision triggers**

- "Did this writer know about that write?" Use a vector comparison.
- "I only need some consistent order." A Lamport clock with a tie-break is enough, but it cannot detect concurrency.
- "The vectors are concurrent." Keep both versions and apply an application rule.
- "Who gets an entry?" Ask whose independent actions you need to tell apart, then count the cost.

**Invariant**

- Entry $k$ counts the events of process $k$ in this event's history, including the event itself.

**The procedure in one line**

- Own event: add 1. Receive: larger per position, then add 1. Compare: check every position.

**Error traps**

- Adding vectors instead of taking the maximum.
- Deciding the verdict after looking at only one position.
- Comparing the replica's clock where the value's tag is needed.
- Forgetting to save the counter before a crash can happen.
- Believing that detecting a conflict resolves it.
