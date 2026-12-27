## Commit Index: From Quorum Theory to Code

### Advance Organizer

**Goal.** Given acknowledgments arriving in any order, you will update three kinds of pointer and say exactly when a client may be told "your write succeeded."

**You already have:**

- **Quorum intersection:** any two majorities of the same group share at least one member.
- **Previous-entry check (ch08.it05):** a follower accepts an entry only if its log agrees with the leader's at the position just before it.

**Use this procedure** when a **leader** (the one replica that orders writes) copies a log to **followers** (the other replicas), and clients need an answer that survives the loss of a minority of machines.

**Scope.** One leader stays in charge for every trace in this unit. An **index** is an entry's position in the log.

**Spiral link (ch07.it03, the Write-Ahead Rule).** On one machine, you made the record durable before acting on it. Here the rule is the same, but "durable" means *durable on a majority of replicas*.

---

> [!question] Entry Prediction  
> A key-value service has 5 replicas (1 leader, followers F1 to F4). A majority is 3. The leader uses this code, with `acks[5]` set to 1 once its own copy is on disk:
>
> 
>
```c
void on_reply(uint64_t idx) {
    if (++acks[idx] == 3)
        reply_ok_to_client(idx);
}
```
>
> F1 stores entry 5 and replies. Its reply is slow, so the leader resends the entry, and F1 replies again. F2, F3 and F4 are cut off by a network partition. What does the client hear, and how many machines hold entry 5?

> [!check]- Answer & Why  
> The client hears **OK**, but only **2 machines** (leader and F1) hold the entry. The code counts *reply messages*, not *distinct replicas*.
>
> If the leader and F1 are then lost, the three remaining replicas form a majority that has never seen a write the client was promised. A resend is normal under at-least-once delivery, so duplicate replies must be harmless.

---

### Conceptual Why + Worked Example

#### Three pointers, three different claims

| Pointer | Kept by | The claim it makes |
| --- | --- | --- |
| **match index** (one per follower) | leader | "Follower *f* durably holds my log through this index." |
| **commit index** | every replica | "Entries through here are decided: a majority holds them." |
| **apply pointer** (`last_applied`) | every replica | "I have executed entries through here on my state." |

The **state** is whatever the log's commands modify, such as the key-value table. **Applying** an entry means executing its command.

**Why a match index instead of a counter?** It records *which* replica holds *how much*. A duplicate reply writes the same number again, which changes nothing. An older reply is ignored because the value only moves forward.

**Why can one number cover many entries?** A successful reply means the follower passed the previous-entry check and stored the entry. "Through 7" therefore includes everything before 7.

**The commit rule.** With $n$ replicas, a majority is $k=\lfloor n/2\rfloor+1$. The leader includes its own durable index in the list, sorts the list from largest to smallest, and takes the $k$-th value. At least $k$ replicas are at or above that value.

For 5 replicas that is the 3rd largest. You have already picked a value by position in a sorted list when computing percentiles.

#### Why not commit earlier, or wait longer?

Suppose the appends are sent at time 0, and each replica's copy is confirmed durable at these times:

| Leader's own fsync | F1 | F2 | F3 | F4 |
| --- | --- | --- | --- | --- |
| 4 ms | 2 ms | 3 ms | 9 ms | 400 ms |

- **Commit when the leader writes:** the entry exists on one machine. A partition or disk loss can strand or destroy a write you already confirmed.
- **Wait for all five:** this takes 400 ms. If F4 is dead, it never finishes.
- **Wait for a majority:** the 3rd confirmation arrives at **4 ms**. Two slow or dead followers do not stop progress.

Majority is enough because any later group of 3 replicas includes at least one holder of the entry. How a new leader is guaranteed to use that copy is a later topic.

#### The procedure

```mermaid
flowchart TD
    A["Report: replica r durably holds entries through X"] --> B["match[r] = max of match[r] and X"]
    B --> C["N = k-th largest match value"]
    C --> D{"N above commit, and entry N has leader's term tag?"}
    D -->|yes| E["commit = N"]
    D -->|no| F{"applied below commit?"}
    E --> F
    F -->|yes| G["advance applied by 1, apply that entry, answer its client"]
    G --> F
    F -->|no| H["wait for the next report"]
```

```c
#include <stdint.h>
#include <stdlib.h>
#include <string.h>
#define NREP 5
#define MAJORITY (NREP / 2 + 1)

struct leader {
    uint64_t match[NREP];   /* match[0] = leader's own durable index */
    uint64_t commit, applied;
    uint64_t term;          /* this leader's term tag */
};

static int desc(const void *a, const void *b) {
    uint64_t x = *(const uint64_t *)a, y = *(const uint64_t *)b;
    return (x < y) - (x > y);              /* no overflow from subtraction */
}

/* Call on each successful follower reply, and when the leader's fsync ends. */
void on_durable(struct leader *L, int r, uint64_t through) {
    if (through > L->match[r])             /* late or duplicate: no effect */
        L->match[r] = through;

    uint64_t s[NREP];
    memcpy(s, L->match, sizeof s);         /* sort a copy, keep identities */
    qsort(s, NREP, sizeof s[0], desc);
    uint64_t n = s[MAJORITY - 1];          /* arrays start at 0 */

    if (n > L->commit && term_at(n) == L->term)   /* see Boundary Conditions */
        L->commit = n;

    while (L->applied < L->commit) {       /* strictly in index order */
        uint64_t i = ++L->applied;
        struct result res = apply(entry_at(i));   /* deterministic */
        answer_waiter(i, res);             /* queue the reply; do not block */
    }
}
```

`term_at`, `entry_at`, `apply`, `answer_waiter` and `struct result` stand for your log and service code. Call `on_durable` from one thread, such as your event loop, so that two callers never update or apply at once.

#### Worked trace

All replicas start at index 4, with commit = applied = 4. Clients A, B and C send writes that become entries 5, 6 and 7.

| # | Event | match: L, F1, F2, F3, F4 | Sorted | commit = applied | Answer |
| --- | --- | --- | --- | --- | --- |
| 1 | Leader fsync through 7 | 7, 4, 4, 4, 4 | 7,4,**4**,4,4 | 4 | none |
| 2 | F1 through 5 | 7, 5, 4, 4, 4 | 7,5,**4**,4,4 | 4 | none |
| 3 | F3 through 6 | 7, 5, 4, 6, 4 | 7,6,**5**,4,4 | 5 | A |
| 4 | F1 through 7 | 7, 7, 4, 6, 4 | 7,7,**6**,4,4 | 6 | B |
| 5 | F2 through 5 | 7, 7, 5, 6, 4 | 7,7,**6**,5,4 | 6 | none |
| 6 | Late F1 through 5 | 7, 7, 5, 6, 4 | 7,7,**6**,5,4 | 6 | none |
| 7 | F2 through 7 | 7, 7, 7, 6, 4 | 7,7,**7**,6,4 | 7 | C |

**Rationale at the turning points:**

- **Event 1:** the leader's fsync gives one copy of entries 5 to 7. One copy is not a majority.
- **Event 3:** entry 5 is now on the leader, F1 and F3. F3 reached 6, but only two replicas (leader and F3) are known to hold 6.
- **Event 6:** a resent or delayed reply cannot move F1 backward.
- **Event 7:** C is answered although F4 never replied.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 300" role="img" aria-label="Leader's view of five replica logs after event 4; commit line sits after index 6 (svg_diagram)" width="100%" style="max-width:560px">  
<title>Leader's view after event 4 (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="10" y="18" font-weight="bold">Leader's view after event 4 (svg_diagram)</text>  
<text x="165" y="50" text-anchor="middle">4</text><text x="235" y="50" text-anchor="middle">5</text><text x="305" y="50" text-anchor="middle">6</text><text x="375" y="50" text-anchor="middle">7</text>  
<text x="20" y="80">Leader</text><text x="20" y="116">F1</text><text x="20" y="152">F2</text><text x="20" y="188">F3</text><text x="20" y="224">F4</text>  
<g fill="`#4c8bf5`" fill-opacity="0.45" stroke="currentColor">  
<rect x="130" y="60" width="70" height="30" /><rect x="200" y="60" width="70" height="30" /><rect x="270" y="60" width="70" height="30" /><rect x="340" y="60" width="70" height="30" />  
<rect x="130" y="96" width="70" height="30" /><rect x="200" y="96" width="70" height="30" /><rect x="270" y="96" width="70" height="30" /><rect x="340" y="96" width="70" height="30" />  
<rect x="130" y="132" width="70" height="30" />  
<rect x="130" y="168" width="70" height="30" /><rect x="200" y="168" width="70" height="30" /><rect x="270" y="168" width="70" height="30" />  
<rect x="130" y="204" width="70" height="30" />  
</g>  
<g fill="none" stroke="currentColor" stroke-dasharray="4 3" stroke-opacity="0.5">  
<rect x="200" y="132" width="70" height="30" /><rect x="270" y="132" width="70" height="30" /><rect x="340" y="132" width="70" height="30" />  
<rect x="340" y="168" width="70" height="30" />  
<rect x="200" y="204" width="70" height="30" /><rect x="270" y="204" width="70" height="30" /><rect x="340" y="204" width="70" height="30" />  
</g>  
<text x="425" y="80">durable = 7</text><text x="425" y="116">match = 7</text><text x="425" y="152">match = 4</text><text x="425" y="188">match = 6</text><text x="425" y="224">match = 4</text>  
<line x1="340" y1="34" x2="340" y2="244" stroke="`#e8710a`" stroke-width="3" />  
<text x="340" y="260" text-anchor="middle" font-weight="bold">commit = applied = 6</text>  
<text x="20" y="284">Known copies</text><text x="165" y="284" text-anchor="middle">5</text><text x="235" y="284" text-anchor="middle">3</text><text x="305" y="284" text-anchor="middle">3</text><text x="375" y="284" text-anchor="middle">2</text>  
</g>  
</svg>

Dashed cells mean **not confirmed**, not necessarily absent. F2 may already hold entry 5 while its reply is still in flight. A match index is the leader's safe underestimate.

#### How followers advance

The leader puts its commit index on later append messages. After a message passes the previous-entry check and its entry (if any) is durable, the follower computes:

```c
uint64_t c = leader_commit < last_verified ? leader_commit : last_verified;
if (c > commit) commit = c;    /* then run the same in-order apply loop */
```

`last_verified` is the highest index this message confirmed. Taking the smaller value stops a lagging follower from applying entries it lacks or has not checked. Followers apply but do not answer the writer.

---

### Faded Example

Again 5 replicas, all starting at 10. Writes A, B and C become entries 11, 12 and 13. All carry the leader's term tag.

| # | Event | match: L, F1, F2, F3, F4 | commit | Answer |
| --- | --- | --- | --- | --- |
| 1 | F2 through 12 | 10, 10, 12, 10, 10 | 10 | none |
| 2 | F4 through 11 | 10, 10, 12, 10, 11 | 10 | none |
| 3 | F1 through 13 | ___ | ___ | ___ |
| 4 | Leader fsync through 13 | ___ | ___ | ___ |
| 5 | Late F2 through 11 | ___ | ___ | ___ |
| 6 | F4 through 13 | ___ | ___ | ___ |

> [!question] Fill rows 3 to 6  
> Also explain why row 3 may look surprising. Then state the array position `s[?]` you would read for a **7-replica** group.

> [!check]- Answer & Why
>
| # | match | Sorted | commit | Answer |
| --- | --- | --- | --- | --- |
| 3 | 10, 13, 12, 10, 11 | 13,12,**11**,10,10 | 11 | A |
| 4 | 13, 13, 12, 10, 11 | 13,13,**12**,11,10 | 12 | B |
| 5 | 13, 13, 12, 10, 11 | 13,13,**12**,11,10 | 12 | none |
| 6 | 13, 13, 12, 10, 13 | 13,13,**13**,12,10 | 13 | C |
>
> **Row 3:** entry 11 commits before the leader's own fsync has finished, because F1, F2 and F4 already hold it durably. The rule counts durable copies, and the leader is only one possible holder.
>
> **7 replicas:** the majority is 4, so read `s[3]`, the 4th largest.

---

### Boundary Conditions & Failure Modes

**A TCP acknowledgment is not a replica acknowledgment.** It says the follower's kernel received bytes. The process can crash before writing them. Advance `match` only on an application reply sent after the follower's fsync.

**Entries with an older term tag.** A leader may inherit entries tagged by an earlier leader. Counting their copies alone is not enough to commit them. Once an entry with the current leader's tag commits, everything before it commits too. Keep the `term_at(n) == L->term` guard. The failure it prevents involves leader changes, covered later.

**No majority reachable.** Commit stops, which is intended. Waiting requests do not stop arriving. At 8,000 writes/s, a 30 s partition could leave 240,000 waiters. At 2 KB each, that is about 480 MB.

- Bound the number of uncommitted writes.
- Reject excess requests **before appending**. The client then knows the write did not happen.
- A timeout **after appending** means *unknown*, because the entry may still commit. The client retries with the same request identifier, and the deduplication table prevents a second effect.

**Stalls that more threads will not fix.** Handlers waiting for commit are off-CPU, waiting on disks and networks. Extra handler threads only create more waiters. Application is also serial in index order, so one slow `apply` delays every later answer. Making the handlers `async` does not remove that queue.

**Lock convoys.** If a mutex guards these pointers, do not hold it during socket writes or fsync. You can hand committed entries to a single applier thread, which keeps the order while shortening the critical section.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Trace under partition  
> There are **3 replicas**, all starting at 20. The leader has fsynced through 24. Events: F1 through 22, then F2 through 21, then a late F1 through 21. A partition now cuts off both followers, and the leader appends and fsyncs entry 25.
>
> Give the final commit index. Which writes (21 to 25) have been answered? What should the service tell the rest when they time out?

> [!check]- Answer & Why  
> The majority is 2, so read the 2nd largest. The match values end as L=25, F1=22, F2=21, so **commit = 22**.
>
> Writes **21 and 22** were answered. Writes 23 to 25 time out as **outcome unknown**, not "failed." F1 might hold 23 with its reply lost, and the entries remain in the leader's log, so they could commit after the partition heals.

> [!question] Problem 2: Find three bugs  
> In this 3-replica leader, `match[0]` is updated elsewhere when the leader's fsync ends.
>
> 
>
```c
void on_reply(int f, uint64_t through) {
    match[f] = through;
    if (through > commit) commit = through;
    while (applied < commit) {
        applied++;
        reply_ok(applied);
        apply(applied);
    }
}
```

> [!check]- Answer & Why
>
> 1. **`match[f]` can move backward** on a late reply. Assign only if `through` is larger.
> 2. **Commit ignores the majority calculation.** One follower reply proves only one durable copy if the leader's fsync has not finished. Take the 2nd largest of all three values, with the term-tag guard. The fsync completion must also run this calculation, or commit can stall with enough copies present.
> 3. **The reply precedes application.** The client could read immediately and miss its own write, and any result of the command is not yet known. Apply first, then answer.

> [!question] Transfer: A chunk uploader  
> A recorder sends numbered chunks to 5 storage nodes. It may delete its local chunks through `W` only when **every** chunk up to `W` is durable on **at least 4** nodes. Unlike your log, nodes accept chunks with gaps, and each reply names **one chunk**.
>
| Node | Chunks confirmed |
| --- | --- |
| N0 | 1, 2, 3, 4, 5, 6 |
| N1 | 1, 2, 3, 6 |
| N2 | 1, 2, 3, 4 |
| N3 | 2, 3, 4, 6 |
| N4 | 1, 2, 3, 4, 5 |
>
> A teammate stores each node's **highest** confirmed chunk and takes the 4th largest. What goes wrong, what is the correct `W`, and what would you store?

> [!check]- Answer & Why  
> The highest values are 6, 6, 4, 6, 5, so the teammate gets **W = 5**. Chunk 5 is on only N0 and N4, so deleting it breaks the requirement. A highest number says nothing about gaps below it.
>
> The correct answer is **W = 4**. Chunks 1 to 4 each have at least 4 copies, and chunk 5 has 2.
>
> Store a set of confirming nodes for each pending chunk, for example as a bitmask. Setting the same bit twice is harmless. Advance `W` while chunk `W+1` has at least 4 bits set.
>
> Using each node's highest **gap-free** prefix gives 6, 3, 4, 0, 5, and so W = 3. That is safe but overly cautious here. A single match index works well in your replicated log because the previous-entry check rules out gaps.

---

### Retention Anchors

**Decision triggers**

| When this happens | Do this |
| --- | --- |
| Follower reply or leader fsync completes | Raise that replica's durable position, then recompute commit |
| Commit index advances | Apply in order up to it |
| Apply pointer passes a waiting write | Answer that client |
| Too many writes are uncommitted | Reject new ones before appending |

**Invariants** (with one fixed leader)

- `applied ≤ commit ≤ leader's last log index`
- Match indexes and commit index never move backward.
- Commit is the $k$-th largest durable position, subject to the term-tag guard.

**Error traps**

- "The leader wrote it, so it is committed." One copy is not a majority.
- "Wait for everyone to be safe." This lets one dead follower stop all writes.
- "Three replies means three replicas." Track identities, not message counts.
- "It timed out, so it failed." After an append, the outcome is unknown.

**One sentence to keep:** *durable on a majority, then commit, then apply, then answer.*
