## Stale Reads and Your Own Writes

### Advance Organizer

In **What Does OK Promise?** you saw that with *asynchronous acknowledgement*, the leader says "OK" without waiting for any follower to confirm it has the write. That unit's concern was whether a write can be **lost**. This one asks whether a write that is safely stored can be **seen**.

| Question about a write | Where it is handled |
| --- | --- |
| Can an acknowledged write be lost? | What Does OK Promise? |
| **Can its author fail to see it?** | **This unit** |
| Can what a reader sees move backwards? | Next unit: Reads That Go Back in Time |

Chapter 1's *Three Disasters in Slow Motion* introduced failure traces. This unit assumes one of them was the **stale read**, a read that returns an old value after a newer one has been written.

**Working assumptions:** there is one leader, it never changes, and it never loses a write it has acknowledged. Followers apply log entries in order, without skipping any.

> [!question] Entry Prediction  
> Maya changes her display name. The leader replies "OK". Her page reloads a split second later and reads from a follower. No machine has crashed and no message has been lost.
>
> Can the page show her **old** name? Write down yes or no, and one sentence saying why.

> [!check]- Answer & Why  
> **Yes.** With asynchronous acknowledgement, "OK" can reach Maya before the new entry reaches the follower. Nothing has to be broken. The read only has to arrive before the replication message does.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete trace

The leader and follower each hold a copy of Maya's profile. Each log entry has a number, its **position**. A follower's **applied position** is the number of the last entry it has replayed into the data that reads can see.

| Time (ms) | Event | Leader applied, name | Follower applied, name |
| --- | --- | --- | --- |
| 0 | Maya sends "set name = Maya Tan" | 40, Maya Lim | 40, Maya Lim |
| 5 | Leader appends and applies entry 41, sends it to the follower, and replies OK | **41, Maya Tan** | 40, Maya Lim |
| 20 | Maya receives OK | 41, Maya Tan | 40, Maya Lim |
| 60 | Maya's reload reads from the follower and gets **Maya Lim** | 41, Maya Tan | 40, Maya Lim |
| 800 | Entry 41 arrives and the follower applies it | 41, Maya Tan | **41, Maya Tan** |

From Maya's side, she saved, was told it worked, and then saw that it apparently had not.

#### Step 2: The same trace as a picture

```mermaid
sequenceDiagram
    participant M as Maya's browser
    participant L as Leader
    participant F as Follower
    Note over L,F: Both at position 40, name is Maya Lim
    M->>L: Set name to Maya Tan
    L->>L: Append and apply entry 41
    L--)F: Entry 41 (still travelling)
    L->>M: OK
    M->>F: Read my name
    F->>M: Maya Lim (applied position is 40)
    Note over F: Entry 41 arrives later and is applied
```

#### Step 3: Name the gap

**Replication lag** is how far a follower is behind the leader. You can measure it in two ways:

- **In entries:** leader position minus follower applied position. At 60 ms this is $41 - 40 = 1$ entry.
- **In time:** how long after the leader applies a write the follower applies it. For entry 41 this is $800 - 5 = 795$ ms.

#### Step 4: State the promise

The **read-your-writes guarantee** says:

> After a user's write has been acknowledged, every later read of that data by **the same user** shows that write, or something newer.

It is a *safety property*: a violation happens at a definite moment in a finite trace (60 ms above). The follower catching up at 800 ms does not undo it.

#### Step 5: Turn the promise into a rule

A **router** is the part of the system that picks which copy answers a read. Let $w$ be the position of the user's latest acknowledged write, and $a_R$ the applied position of copy $R$.

$$
\text{Let copy } R \text{ answer the read only if } a_R \ge w
$$

In the trace, $w = 41$ and the follower has $a_R = 40$. Since $40 < 41$, the follower must not answer.

---

### First-Principles Mechanism & Misconceptions

#### Why the old name appears

Three facts combine:

1. The write goes to **one** machine, the leader.
2. The "OK" and the replication message travel **separately**, and "OK" does not wait for the follower.
3. The read may go to a **different** machine from the one that took the write.

If the leader answers all of Maya's reads, fact 3 disappears. If her reads only go to copies that have reached position 41, the gap in fact 2 can no longer hurt her.

**Why the rule works:** followers apply entries in order with no gaps. So $a_R \ge 41$ means $R$ has applied entry 41. Its value for the name is therefore Maya's write, or a later write that replaced it.

#### Three candidate routing rules

| Rule | How it works | When it fails or what it costs |
| --- | --- | --- |
| **A. Own data from the leader** | Maya's own profile is always read from the leader. Other profiles come from followers. | Keeps the promise for her profile. It does not cover other data she writes, such as a comment on someone else's page, unless you add that too. More reads land on the leader. |
| **B. Time window** | For 5 seconds after a write, send that user's reads to the leader. | **Fails whenever lag exceeds 5 seconds.** |
| **C. Remember the position** | "OK" carries position 41. Later reads carry it too. A follower answers only if it has applied at least 41. | Holds however large the lag is, provided the position reaches the router. |

Rule C in code:

```python
def choose_copy(needed_position, follower_applied):
    if follower_applied >= needed_position:
        return "follower"
    return "leader"

print(choose_copy(41, 40))  # leader
print(choose_copy(41, 41))  # follower
```

After several writes, the client keeps the **largest** position it has received.

The full rule also has to say what happens when a machine cannot be reached:

```mermaid
flowchart TD
    R["Read arrives carrying position w"] --> C{"Follower reachable and applied at least w?"}
    C -- yes --> F["Answer from follower"]
    C -- no --> L{"Leader reachable?"}
    L -- yes --> S["Answer from leader"]
    L -- no --> E["Report an error, not old data"]
```

A router may instead wait briefly for the follower to catch up. The wait needs a timeout: a follower cut off by a network partition might not catch up for a very long time.

#### Misconception 1: "Lag is tiny and bounded, so we can ignore it"

> [!question] Predict  
> A leader accepts 1,000 writes per second. A follower, slowed by a busy disk, applies 900 per second. Both rates stay constant, starting with no backlog. Is a 5-second window (Rule B) safe?

> [!check]- Answer & Why  
> **No.** The follower falls 100 entries further behind every second. A new write must wait for the whole backlog ahead of it, which is processed at 900 per second.
>
| Write made after | Backlog ahead of it | Wait until the follower applies it |
| --- | --- | --- |
| 9 s | 900 entries | 1 s |
| 45 s | 4,500 entries | 5 s |
| 90 s | 9,000 entries | 10 s |
| 10 min | 60,000 entries | about 67 s |
>
> Writes made after the 45-second mark outlast the window. A healthy-looking system with a follower only 10% too slow breaks the rule in under a minute.

**Refute.** Lag is often small, but "often small" is not a limit. It can grow because a follower is overloaded, restarting, or partitioned from the leader. In the *asynchronous* timing model there is no upper bound on message delay at all, so no window length is provably safe.

**Repair.** Treat lag as possibly unbounded. Measure it and raise alarms on it, but make correctness depend on **positions**, not on a guess about time.

> [!question] Your turn (one step)  
> The leader takes 500 writes per second and the follower applies 480 per second, starting with no backlog. About how long does a write made at the 10-minute mark wait?

> [!check]- Answer & Why  
> The backlog is $(500 - 480) \times 600 = 12{,}000$ entries. The follower clears it at 480 per second: $12{,}000 / 480 = 25$ seconds. The divisor is the follower's rate because that is how fast the queue ahead of the new write shrinks.

#### Misconception 2: "Synchronous replication fixes this automatically"

**Predict:** if the leader waits for a follower before saying OK, can Maya still read old data?

**Refute:** yes, in two ways. The follower may acknowledge once the entry is **stored in its log** but before it is **applied**. And the leader may wait for only one follower while Maya's read goes to another.

**Repair:** either the acknowledgement must mean "applied" and the read must go to a follower that sent it (or the leader), or the router must check applied positions as in Rule C.

#### Boundary conditions for Rule C

- **A second device.** A position stored on Maya's phone is unknown to her laptop.
- **A lost position.** Clearing the app's stored data can erase it.
- **A cache in front.** A saved copy of an old page, returned without checking positions, bypasses the rule.
- **A timed-out write.** Without an "OK", Maya's client has no position and does not know whether the write happened. The guarantee as stated covers acknowledged writes only. Reading from the leader shows what it has applied so far, but a delayed request could still arrive afterwards.

---

### Contrasting Cases

In each case the write is "Maya Tan", and the old value is "Maya Lim".

| Case | What is read | Read-your-writes violated? | The deciding feature |
| --- | --- | --- | --- |
| Maya saves, gets OK, reloads, sees Maya Lim | Old value | **Yes** | Same user, after OK |
| Maya saves on her phone, gets OK, opens her laptop, sees Maya Lim | Old value | **Yes** | Still the same user, on another device |
| Her friend Leo reads after Maya gets OK, sees Maya Lim | Old value | No (but it is a stale read) | Leo did not make the write |
| Maya saves, then an administrator changes it to "M. Tan", and Maya sees M. Tan | Newer value | No | Newer than her write is allowed |

The guarantee is deliberately narrow. It says nothing about how quickly Leo sees the change.

#### Faded Example

Sam posts two book reviews. All reviews share one log.

- The first review is acknowledged at position 121.
- The second is acknowledged at position 124.

| Follower | Received up to | Applied up to |
| --- | --- | --- |
| F1 | 122 | 122 |
| F2 | 125 | 125 |
| F3 | 126 | 123 |

**Worked step:** after the first OK, Sam's client stores $w = 121$.

> [!question] Complete the remaining steps
>
> 1. What is $w$ after the second OK?
> 2. Which followers may answer Sam's request for his reviews?
> 3. F2 becomes unreachable. What should the router do?

> [!check]- Answer & Why
>
> 1. $w = \max(121, 124) = 124$. The client must cover its latest write.
> 2. **Only F2.** F1 would show the first review but not the second. F3 has *received* entry 124, but has only *applied* through 123, so reads there cannot see it yet.
> 3. Use the leader, or wait with a timeout for a follower to reach applied position 124. If neither works, report an error. Answering from F1 or F3 would break the guarantee.

---

### Exit Check (Unassisted Production)

Answer each in your own words before opening its key.

> [!question] 1. Mechanism recall  
> Nothing crashed and no message was lost, yet a user cannot see their own acknowledged write. Explain the chain of events, then give the routing condition that prevents it.

> [!check]- Answer & Why  
> The leader applies the write and says OK without waiting for the follower. The replication message is still travelling or queued. The user's next read goes to that follower, which has not applied the entry. The read may be answered only by a copy with $a_R \ge w$. Replication delay becomes visible because the read and the write used different copies.

> [!question] 2. Discrimination  
> A shop uses asynchronous replication. Which of these violate read-your-writes?
>
> - (a) You place an order, get OK, and your order list is empty.
> - (b) A warehouse worker does not yet see your acknowledged order.
> - (c) You press "order", the request times out, and your order list is empty.

> [!check]- Answer & Why
>
> - (a) **Violation.** It is your write, it was acknowledged, and your later read misses it.
> - (b) **Not a violation.** It is a stale read by someone who did not write it.
> - (c) **Not a violation of the guarantee as stated.** There was no acknowledgement. The order may or may not exist, so the app should not assume either.

> [!question] 3. Transfer: defend it against a reviewer  
> A music app uses Rule C, storing the position on the device that made the change. A reviewer says: "I add a song on my phone and my laptop does not show it."
>
> - Trace why.
> - A colleague proposes a server-side table mapping each user to their latest write position, **read from the nearest follower**. Break that proposal.
> - Give a repair and state one cost.

> [!check]- Answer & Why  
> **Trace:** the phone receives OK with position 90. The laptop holds no position for that change, so the router accepts a follower at position 89, and the song is missing.
>
> **Why the proposal fails:** the table is replicated data and can lag too. A follower at 89 may hold the *old* table entry, report that nothing newer than 89 is needed, and then pass its own check.
>
> **Repair:** keep the user's latest position somewhere that is current, for example on the leader, recorded before OK is sent. Every read, from any device, looks it up there and then applies $a_R \ge w$.
>
> **Cost:** an extra trip to that place on reads, added load on it, and reads that cannot be safely checked while it is unreachable. Sending all of the user's own-playlist reads to the leader is a simpler alternative with more leader load.

> [!question] 4. Spiral link: back to Chapter 1's stale read  
> Is every stale read a read-your-writes violation? Then suppose Maya posts a comment, does not see it because of lag, and presses "Post" again. What else can go wrong, and which earlier tool helps?

> [!check]- Answer & Why  
> **No.** A read-your-writes violation is one particular stale read: the reader misses their *own* acknowledged write. Leo reading the old name is stale without being such a violation.
>
> A second press may create a **duplicate comment**, since posting is not idempotent. *Durable request-ID deduplication* helps if both presses carry the same request ID. A button press that creates a new ID would not be caught. Deduplication prevents the duplicate, but the routing rule is still needed to show Maya her comment.

---

### Retention Anchors

**Primitives**

- **Replication lag:** how far a follower is behind the leader, in entries or in time.
- **Read-your-writes:** after OK, the writer's own later reads show that write or something newer.
- **Routing condition:** $a_R \ge w$, using the *applied* position.

**Causal edges**

- Early OK + read from a lagging follower → the author sees old data.
- Follower slower than the incoming writes → backlog grows → any fixed time window is eventually exceeded.
- Position not carried to the router (second device, lost storage) → the check passes when it should not.

**Refuted**

- ~~Lag is tiny and bounded.~~ Asynchronous replication gives no such limit.
- ~~Synchronous acknowledgement means every follower shows the write.~~ Stored is not applied, and one follower is not all followers.
