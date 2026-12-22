## Version Vectors and Siblings

### Advance Organizer

**Goal.** Given several writes to one piece of data on several replicas, you will decide which writes **replace** older ones and which must be **kept side by side**.

**Refreshers.**

- *Vector clocks* (ch02.it05): comparing two lists of counters element by element shows whether one event happened before another or the two were concurrent (neither knew of the other).
- *Multiple leaders* (ch05.it04): when more than one replica accepts writes, two writes to the same data can conflict.

**When this procedure applies.** Use it when more than one replica accepts writes for the same **key** (the name data is stored under, such as `cart:ana`), and silently throwing away a concurrent write is unacceptable. The setting here is **leaderless**: any replica can accept a write.

**Three new ideas**

| Name | Plain meaning |
| --- | --- |
| **Version vector per value** | A stamp stored with each value, such as `{A:2, B:1}`. It says which writes, counted per replica, this value takes into account. A missing entry means 0. |
| **Causal context** | The stamp information a client receives when it reads, and sends back when it writes. It means "this is what I had seen." |
| **Siblings** | Two or more values kept for one key because none of their writers had seen the others. |

This looks like a vector clock, but it counts something narrower: **client writes to one key**, per accepting replica. Reading and copying data between replicas do not increase any counter.

> [!question] Entry Prediction  
> Ana's cart is `[milk]`. Her phone and laptop both load it.
>
> 1. The phone adds eggs through replica A.
> 2. Five seconds later by the wall clock, the laptop, which never saw the eggs, adds bread through replica B.
>
> Both writes are **acknowledged** (the replica replies "saved"). The replicas then exchange data using last-write-wins (ch02.it02). What is in the cart? Is that justified?

> [!check]- Answer & Why  
> The cart is `[milk, bread]`. The eggs are gone, although Ana was told they were saved.
>
> "Later" only describes clock readings. The laptop's write was not made *in knowledge of* the phone's write, so it has no reason to replace it. With skewed clocks, even "later" could be wrong. The question to ask is **"had this writer seen that value?"**

---

### Conceptual Why + Worked Example

#### Why it works

A write is a statement: "Replace **what I saw** with this new value."

- A stored value the writer had seen is safe to replace.
- A stored value the writer had not seen must survive.

The causal context records what the writer saw, and the version vectors let a replica test it.

We say $X \le Y$ when **every** entry of vector X is less than or equal to the matching entry of Y.

#### The procedure

**PUT** (replica R receives a new value and a context):

1. Pick R's next number: one more than the highest R-entry found in the context or in R's stored values for this key.
2. Stamp the new value with a copy of the context, setting entry R to that number.
3. Discard stored values whose vector is $\le$ **the context**. The writer saw them.
4. Keep everything else, and add the new value.

**GET:** return *all* stored values, plus a context made by taking the highest number in each position across their vectors.

**SYNC** (replicas exchange values, the anti-entropy process): pool both sets and compare stamps as below.

```mermaid
flowchart TD
    S["Compare stored stamps X and Y"] --> E{"Identical?"}
    E -- yes --> K["Treat as the same write: keep one copy"]
    E -- no --> L{"Every entry of X ≤ Y?"}
    L -- yes --> DX["X is outdated: discard X"]
    L -- no --> G{"Every entry of Y ≤ X?"}
    G -- yes --> DY["Y is outdated: discard Y"]
    G -- no --> SIB["Concurrent: keep both as siblings"]
```

**Condition for this simple version:** whenever a write arrives at R, its context already includes all of R's earlier writes to that key. All traces below satisfy this. Boundary 1 shows what breaks when it does not hold.

#### Worked example: the shopping cart

Both replicas start with `[milk]` stamped `{A:1}`. To keep the trace small, one replica is enough to acknowledge a write.

```mermaid
sequenceDiagram
    participant P as Phone
    participant A as Replica A
    participant B as Replica B
    participant L as Laptop
    Note over A,B: both hold [milk] {A:1}
    P->>A: GET cart
    A-->>P: [milk], context {A:1}
    L->>B: GET cart
    B-->>L: [milk], context {A:1}
    P->>A: PUT [milk, eggs], context {A:1}
    Note over A: [milk, eggs] {A:2}
    L->>B: PUT [milk, bread], context {A:1}
    Note over B: [milk, bread] {A:1, B:1}
    A->>B: sync
    B->>A: sync
    Note over A,B: two siblings
    P->>A: GET cart
    A-->>P: both siblings, context {A:2, B:1}
    P->>B: PUT [milk, eggs, bread], context {A:2, B:1}
    Note over B: [milk, eggs, bread] {A:2, B:2}
    B->>A: sync
    Note over A,B: one value again
```

**Step 1: the phone writes through A.**  
The context is `{A:1}`. A's next number is 2, so the stamp is `{A:2}`. The old `[milk]` `{A:1}` is $\le$ the context, so A discards it.  
*Why:* the phone saw that value and built on it.

**Step 2: the laptop writes through B.**  
The context is `{A:1}`. B has never accepted a write for this cart, so its number is 1. The stamp is `{A:1, B:1}`, and B discards `[milk]`.  
*Why:* the same reasoning. B knows nothing about the eggs yet.

**Step 3: sync.** Compare `{A:2}` with `{A:1, B:1}`.

| Position | Eggs value | Bread value | Larger side |
| --- | --- | --- | --- |
| A | 2 | 1 | eggs |
| B | 0 | 1 | bread |

Each side is ahead somewhere, so neither is $\le$ the other. They are **siblings**.  
*Why:* each value contains a write the other writer never saw.

**Trap:** `{A:2}` does not beat `{A:1, B:1}` because 2 is the biggest number, and the two totals being equal means nothing either. Only the position-by-position test counts.

**Step 4: the phone reads.** It receives both carts and the context `{A:2, B:1}`, the highest number in each position.

**Step 5: the application resolves the conflict.** Both users only *added* items, so it combines them into `[milk, eggs, bread]` and writes through B with context `{A:2, B:1}`. B's next number is 2, giving `{A:2, B:2}`. Both siblings are $\le$ the context, so both are discarded.  
*Why:* this writer saw both, so it is allowed to replace both.

**Step 6: sync.** A receives `{A:2, B:2}`, which covers everything A holds. Both replicas now have one value.

If another write had slipped in between steps 4 and 5, the context would not include it, so it would survive as a sibling. A resolution replaces only what it actually read.

#### Run it yourself

Save this as `siblings.py` and run `python3 siblings.py`.

```python
def covers(big, small):
    """True if vector `big` includes everything in `small`."""
    return all(big.get(r, 0) >= n for r, n in small.items())

def read(store):
    context = {}
    for _, vector in store:
        for r, n in vector.items():
            context[r] = max(context.get(r, 0), n)
    return [items for items, _ in store], context

def put(store, replica, items, context):
    highest = max([context.get(replica, 0)] +
                  [v.get(replica, 0) for _, v in store])
    vector = dict(context)
    vector[replica] = highest + 1
    kept = [(i, v) for i, v in store if not covers(context, v)]
    return kept + [(items, vector)]

def sync(x, y):
    result = []
    for items, v in x + y:
        outdated = any(covers(w, v) and w != v for _, w in x + y)
        if not outdated and v not in [w for _, w in result]:
            result.append((items, v))
    return result

a = b = [(["milk"], {"A": 1})]
_, phone_context = read(a)
_, laptop_context = read(b)
a = put(a, "A", ["milk", "eggs"], phone_context)
b = put(b, "B", ["milk", "bread"], laptop_context)
a = b = sync(a, b)
values, context = read(a)
print("siblings:", values)
print("context: ", context)
b = put(b, "B", ["milk", "eggs", "bread"], context)
a = b = sync(a, b)
print("resolved:", a)
```

Output:

```plaintext
siblings: [['milk', 'eggs'], ['milk', 'bread']]
context:  {'A': 2, 'B': 1}
resolved: [(['milk', 'eggs', 'bread'], {'A': 2, 'B': 2})]
```

---

### Faded Example

A new cart is empty. There are replicas A and C, and no sync happens until step 3.

| Step | Action | Result (fill in the blanks) |
| --- | --- | --- |
| 0 | Tablet writes `[tea]` through C, empty context | C: `[tea]` `{C:1}` |
| 1 | Phone and laptop both read from C | Each gets context `{C:1}` |
| 2a | Phone writes `[tea, rice]` through A | Stamp: **①** |
| 2b | Laptop writes `[tea, soap]` through C | Stamp: **②**. What does C discard? |
| 3 | A and C sync | **③** Replace or siblings? Why? |
| 4 | Phone reads | Context: **④** |
| 5 | Phone writes `[tea, rice, soap]` through A | Stamp: **⑤**. What remains: **⑥** |

> [!question] Fill in ① to ⑥ before opening the key.

> [!check]- Answer & Why
>
> - **① `{A:1, C:1}`.** Copy the context, then add A's first number. The phone's value includes the tablet's write.
> - **② `{C:2}`.** C's next number is 2. C discards `[tea]` `{C:1}` because the laptop saw it.
> - **③ Siblings.** Position A: 1 against 0. Position C: 1 against 2. Each is ahead in one position.
> - **④ `{A:1, C:2}`.** Take the highest number in each position.
> - **⑤ `{A:2, C:2}`.** Copy the context and raise A to its next number.
> - **⑥ Only `[tea, rice, soap]`.** Both siblings are $\le$ the context, so A discards them. C does the same at its next sync.

---

### Boundary Conditions & Failure Modes

#### 1. Two concurrent writes through the *same* replica

Two clients write to an empty key through A, and neither has read anything.

| Event | A holds |
| --- | --- |
| Client 1 writes `[milk]`, context `{}` | `[milk]` `{A:1}` |
| Client 2 writes `[eggs]`, context `{}` | `[milk]` `{A:1}` and `[eggs]` `{A:2}` |
| A syncs with another replica | `[eggs]` `{A:2}` only |

A correctly kept both at first. But the stamp `{A:2}` **falsely claims** to include write A:1. At sync, milk looks outdated and an acknowledged write is lost. The same can happen whenever a context is older than the replica's latest write.

**Fix: dotted version vectors.** Store two things separately for each value:

- its own **dot**, the single write it is (`A2`), and
- what its writer had **seen** (here, nothing).

Discard value X only if another value's *seen* set includes X's dot. Eggs never saw `A1`, so milk survives. The Riak database offers this mechanism. When you review a design, ask which of the two schemes it uses.

#### 2. A replica forgets its counter

A stamps a value `{A:2}`, sends it to B, then loses its latest data in a power loss. After restarting, A may issue `{A:2}` again for a **different** value. SYNC treats identical stamps as the same write and drops one.

**Guard:** make the value and counter durable (fsync) before acknowledging. If the disk is lost, rejoin under a new replica name.

#### 3. "Just take the union"

The **union** of two lists is every item that appears in either one. It worked above, so it is tempting to use it always.

> [!question] Predict  
> Both devices read `[milk, eggs]`. The phone removes milk, writing `[eggs]`. Concurrently, the laptop adds bread, writing `[milk, eggs, bread]`. What does the union give?

> [!check]- Answer & Why  
> It gives `[milk, eggs, bread]`. **The removed milk comes back.**
>
> The plain list `[eggs]` cannot distinguish "I removed milk" from "I never saw milk". To preserve the removal, the value must record it, for example with a tombstone ("milk: removed"), and the merge must honor it. Deciding what happens if milk is later re-added needs still more information.
>
> Amazon's 2007 Dynamo design paper reports this effect for shopping carts: deleted items could reappear.

Union is also meaningless for many data types. Two concurrent shipping addresses should not become two addresses glued together. **Version vectors tell you *that* values conflict. The application decides *how* to merge them.**

#### 4. Other limits

- **Siblings can pile up.** Clients that write without sending context keep creating them (and can trigger Boundary 1).
- **No automatic single answer.** If no one resolves the siblings, they remain, even after all replicas hold the same set.
- **One key only.** These stamps say nothing about how writes to different keys relate.
- **Detection, not prevention.** Both conflicting writes have already been accepted.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: trace it unaided  
> Replicas A and B both hold `[apple]` stamped `{B:1}`. No sync happens until step 4.
>
> 1. The phone and laptop read, one from each replica.
> 2. The phone writes `[apple, kiwi]` through A.
> 3. The laptop removes apple, writing `[]` through B.
> 4. Before syncing, a tablet reads from A and writes `[apple, kiwi, lime]` through A. Then A and B sync.
> 5. A client reads, resolves, and writes through B.
>
> Give every stamp, every discard, and the context at step 5. What does union produce? What cart respects everyone's actions, and what must be stored for code to compute it?

> [!check]- Answer & Why
>
> - **Step 1:** both contexts are `{B:1}`.
> - **Step 2:** `{A:1, B:1}`. A discards `[apple]`.
> - **Step 3:** `{B:2}`. B discards `[apple]`.
> - **Step 4:** the tablet's context is `{A:1, B:1}`, so its stamp is `{A:2, B:1}` and the phone's value is discarded (the tablet saw it). At sync, `{A:2, B:1}` and `{B:2}` are **concurrent**: A is 2 against 0, B is 1 against 2.
> - **Step 5:** the context is `{A:2, B:2}`. The new stamp is `{A:2, B:3}`, and both siblings are discarded.
>
> **Union** gives `[apple, kiwi, lime]`, which brings apple back. The intended cart is `[kiwi, lime]`. The laptop's value must explicitly record "apple: removed". An empty list alone does not say what was removed.

> [!question] Problem 2: transfer and critique  
> A room-booking system accepts writes on both sides of a network partition. Ana books Room 1 at 3 pm through A, and Ben books the same slot through B. Both see "Confirmed." A teammate says: "We use version vectors, so double booking is handled."
>
> Rebut this. Name the violated safety property, say what the vectors do provide, and propose a design that prevents the problem, including its cost.

> [!check]- Answer & Why
>
> - **Violated property:** "At most one confirmed booking per room per time slot." It is broken as soon as the second confirmation is sent, and no later merge can undo that history.
> - **What vectors provide:** `{A:1}` and `{B:1}` are concurrent, so both bookings survive as siblings and the conflict is *detected* after the partition heals. Nothing is silently lost.
> - **What merging can do:** choose one booking and cancel the other, after that person was told it was confirmed.
> - **Prevention:** decide *before* confirming. For example, send all writes for a room through one leader that does an atomic compare-and-set ("book only if free").
> - **Cost:** a side that cannot reach that leader must refuse or delay bookings. You give up availability during the partition. A new leader must also be chosen safely, or split-brain brings the double booking back.

---

### Retention Anchors

**Decision triggers**

- Several replicas accept writes and loss is unacceptable: use version vectors and keep siblings.
- The rule "only one may succeed" is required: siblings are not enough, so coordinate before acknowledging.

**Invariants**

- A write replaces only what its writer saw.
- $X \le Y$ in every position (and $X \ne Y$): X is outdated.
- Each ahead in some position: siblings.
- Read, merge, then write back **with the context**.

**Error traps**

| Tempting thought | Correction |
| --- | --- |
| "The bigger number or later time wins." | Compare position by position. |
| "Union is always a safe merge." | It can undo removals and corrupt single-value data. |
| "One counter per replica always suffices." | Stale contexts on one replica need dots. |
| "Detecting a conflict resolves it." | The application still needs a merge rule. |

**Next:** data types designed so that concurrent versions can be merged automatically, by rules that always bring replicas to the same result.
