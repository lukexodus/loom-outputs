## Replay the Split Brain with Terms as Fences

### Advance Organizer

**Where you are.** Your static-leader store can append, replicate, commit on a majority and recover from its write-ahead log. It has no safe way to *change* leaders.

- **ch08.it01 refresher:** in a *split brain*, two nodes both act as leader, and a stale write can destroy or contradict a newer one.
- **ch08.it09 refresher:** your store has one configured leader that appends entries, sends them to followers with a previous-entry check, and advances the commit index once a majority holds them.

**The problem.** After a leader is replaced, the old one may still be running, and its messages may still arrive. Each receiver needs a way to say "you are out of date" without trusting what the sender believes about itself.

**New ideas**

- A **term** is a whole number naming one period of leadership. It is **monotonic**: a node's recorded term only goes up.
- **Step down** means a node that learns of a higher term stops acting as leader.
- **Stale-message rejection** means refusing any message stamped with a lower term than your own.

Together they form a **fence**: a check at the receiver that blocks an outdated sender.

**Assumption for this unit.** An operator replaces leaders by hand, under this *promotion contract*:

1. Each promotion gets a term higher than any issued before, and each term goes to only one node.
2. The new term is durably recorded on a majority of nodes before the new leader accepts client writes.
3. The promoted node already holds every committed entry. This is true in the trace below. Making a cluster guarantee all of this by itself comes later.

> [!question] Entry Prediction  
> Three nodes A, B, C run a seat-booking store. A is cut off from B and C, and B is promoted. B stores `seat12=Ben` at index 4 on B and C, and tells the client "ok".
>
> The network then heals, and an old message from A reaches C: "after index 3 (tag 1), put `seat12=Ana` at index 4". C has only your chapter 8 previous-entry check. Does C (a) refuse because index 4 is occupied, (b) replace Ben with Ana, or (c) refuse because the message is old?

> [!check]- Answer & Why  
> **(b).** Index 3 with tag 1 matches, so the previous-entry check passes. Index 4 holds a different tag, so C treats it as a conflicting suffix, truncates it and appends Ana.
>
> C has no rule that says which side of a conflict is current. It assumes whoever is sending appends is entitled to send them.

### Concrete-to-Abstract Model

#### The unfenced replay

Before the partition, all three nodes hold indexes 1 to 3, each tagged term 1 and committed.

| Step | Event | A's index 4 | B's index 4 | C's index 4 |
| --- | --- | --- | --- | --- |
| 1 | Partition isolates A | empty | empty | empty |
| 2 | B is promoted, stores Ben on B and C, answers "ok" | empty | Ben | Ben |
| 3 | A, still reachable by one client, appends Ana | Ana | Ben | Ben |
| 4 | Network heals, A's append reaches C | Ana | Ben | **Ana** |
| 5 | C replies "ok", A counts A + C as a majority and answers "ok" | Ana | Ben | Ana |

Two clients have now been told they own seat 12. TCP did not protect you: it can retransmit bytes queued during a partition if the connection survives. Delivering bytes says nothing about whether they are still wanted.

#### The door guard

Picture a guard who writes down the newest badge generation they have seen. A manager arrives with a generation 1 badge, sincerely believing it is valid. The guard's book says 2, so the manager is turned away and told that generation 2 exists.

<!-- tapestry-visual:start id=ch09.it01.v1 -->
> [!info]- Visual Pending (`ch09.it01.v1` — failed)
> *The guard's memory, not the manager's belief, decides who gets through.*
> Run `loom weave visuals syseng_01_systems_performance_concurrency_and_distributed_backends` to retry rendering. (Visual render timed out after 240.0s)
<!-- tapestry-visual:end id=ch09.it01.v1 -->

**How the picture maps.** The guard is the receiving node, the logbook is its durably stored `current_term`, the badge is the term stamped on a message, and the slip is the reject reply.

**Where it breaks.** Every node is its own guard with its own logbook, so one guard learning of generation 2 teaches the others nothing. Nodes also check no badge for forgery: they assume peers report numbers honestly.

#### The fenced replay

```mermaid
sequenceDiagram
    participant A as A (old leader)
    participant B as B (new leader)
    participant C as C (follower)
    Note over A,C: Partition cuts A off from B and C
    Note over B,C: Term 2 is durably recorded on B and C
    B->>C: Append term 2, index 4 is Ben
    C-->>B: OK, term 2
    Note over A: Still term 1, appends Ana locally
    Note over A,C: Partition heals
    A->>C: Append term 1, index 4 is Ana
    Note over C: 1 is below 2, reject before touching the log
    C-->>A: Reject, term 2
    Note over A: Records term 2 and steps down
    B->>A: Append term 2, index 4 is Ben
    Note over A: Replaces Ana with Ben
    A-->>B: OK, term 2
```

#### The invariant

Every request **and every reply** carries the sender's term. Each receiver compares it with its own before doing anything else:

| Message term vs. mine | Meaning | Action |
| --- | --- | --- |
| Lower | Sender is out of date | Reject a request (include my term), drop a reply |
| Equal | Same leadership period | Process normally |
| Higher | **I** am out of date | Record it durably, become follower, then process |

> **A node never acts on a message whose term is below the highest term it has durably recorded.**

This works with quorum intersection. A majority of $N$ nodes is $\lfloor N/2 \rfloor + 1$, and any two majorities share a node. Since term 2 is recorded on a majority before B serves, every majority A could try to assemble includes a node that refuses term 1.

### Worked → Faded Practice + Misconception Repair

#### Worked example: build the gate

```c
typedef enum { FOLLOWER, LEADER } role_t;

typedef struct {
    uint64_t current_term;   /* durable, never decreases */
    role_t   role;           /* volatile */
    /* log, commit_index, next_index[], match_index[] ... */
} node_t;

/* Caller holds the node lock. false means the message is stale. */
bool term_gate(node_t *n, uint64_t msg_term)
{
    if (msg_term < n->current_term)
        return false;                        /* step 1 */

    if (msg_term > n->current_term) {
        if (save_term_file(msg_term) != 0)   /* step 2 */
            abort();
        n->current_term = msg_term;
        step_down(n);                        /* step 3 */
    }
    return true;
}
```

**Step 1, reject first.** The previous-entry check asks "do our logs line up?" The term check asks "are you still allowed to ask?" Permission comes first, because the log check can lead to truncation.

**Step 2, persist before replying.** `save_term_file` writes a temp file, calls `fsync`, renames it into place and calls `fsync` on the directory. If a node forgot its term after a crash, its fence would disappear. A failed save is fatal.

**Step 3, give up the role.** `step_down` does three things:

- It sets `role = FOLLOWER` and stops replication.
- It answers every waiting client **"unknown"**. A cannot tell whether another node stored its entry, so "failed" would be a guess.
- It leaves the log alone. The current leader's previous-entry check repairs any conflicting suffix.

**Keep check and action together.** With several threads, hold one lock across the gate *and* the log change. Otherwise one thread can pass the check at term 1, another can raise the term to 2, and the first then truncates anyway.

#### Faded step 1: predict the verdicts

> [!question] Who rejects what?  
> The network has healed. B and C are at term 2. A is still a term 1 leader. Each message arrives in the order listed. Give the receiver's verdict.
>
> 1. Append, term 1, from A to B.
> 2. Append, term 2, from B to A.
> 3. A delayed "ok" reply, term 1, from C to A.
> 4. Append, term 2, from B to C.

> [!check]- Answer & Why
>
> 1. **B rejects** and replies with term 2. Being leader does not exempt B from the gate.
> 2. **A records term 2, steps down, then processes it.** Index 3 matches, so Ana at index 4 is replaced by Ben.
> 3. **A drops it.** A is now at term 2. An acknowledgment from an earlier period must not count toward `match_index` today.
> 4. **C processes it normally**, because the terms are equal. The previous-entry check still applies.
>
> If message 1 had reached B after A stepped down, B would still reject it: the term was stamped when the message was built.

#### Faded step 2: finish the reply handler

> [!question] Fill the two blanks
>
> 
>
```c
void on_append_reply(node_t *n, const append_reply_t *r)
{
    if (!term_gate(n, r->term)) ______;      /* (1) */
    if (n->role != ______) return;           /* (2) */

    if (r->success)
        record_match_and_advance_commit(n, r);
    else
        backtrack_next_index_and_resend(n, r->from);
}
```
>
> Then explain what happens when A receives C's "Reject, term 2" if line (2) is **deleted**.

> [!check]- Answer & Why  
> (1) `return`. (2) `LEADER`.
>
> Without line (2), A adopts term 2, steps down inside the gate, then falls into the mismatch branch and resends. The new message is stamped **term 2** but carries A's stale log. C sees an equal term, A backtracks until the previous-entry check passes, and Ben is truncated.
>
> Adopting the number without giving up the role turns a harmless stale sender into one that gets past the fence. The two actions belong together. A term rejection is also not a log mismatch, so it must never drive backtracking.

#### Misconception repair: "the newer timestamp is the newer leader"

It is tempting to stamp each message with the wall-clock time and let the latest win. This fails for two separate reasons.

| Case | B's write stamped | A's stale append stamped | "Latest wins" picks |
| --- | --- | --- | --- |
| A's clock runs 10 s fast | 12:00:05 | 12:00:13 (true time 12:00:03) | A, wrong |
| Both clocks are perfect | 12:00:05 | 12:00:09 (A builds it after B's write) | A, still wrong |

The first failure is **clock error**: machine clocks drift and can be stepped forward or backward by time synchronization. The second is deeper. A timestamp records **when a message was made**, while the question is **which promotion authorized it**. A deposed leader can create brand-new messages all day.

A term answers the right question, because it changes only when leadership is handed out. Keep wall-clock times in your logs for diagnosis, not for deciding authority.

### Exit Check (Production & Transfer)

> [!question] 1. The forgetful follower  
> C receives term 2 from the operator but keeps it only in memory. C crashes and restarts before B sends it anything. A's term 1 append for Ana then arrives. A can receive C's reply. What breaks, causally?

> [!check]- Answer & Why  
> C restarts believing the term is 1, because nothing on disk says otherwise. The gate sees equal terms, C stores Ana and replies "ok", and A commits with A + C and tells its client "ok".
>
> B's later append for index 4 carries term 2, so C accepts it and truncates Ana. **An acknowledged write is lost.** The quorum argument relied on C *remembering* term 2. Save the term durably before acknowledging the promotion.

> [!question] 2. Transfer: the stalled job dispatcher  
> A dispatcher writes job assignments to a separate storage server. It stalls for 40 seconds. An operator promotes a replacement, which starts writing. The old dispatcher then wakes and sends a write it prepared before stalling. Design the protection. Where does the check live, what is stored, and why is "am I still the dispatcher?" inside the old process not enough?

> [!check]- Answer & Why  
> **The check lives in the storage server**, the place where damage would happen. Each promotion issues a higher term, and every write carries it. Storage durably keeps the highest term seen, rejects lower ones, and does the comparison and the write as one atomic, crash-safe operation.
>
> The replacement's term must reach storage no later than its first write. For a clean handover, record it at storage *before* the replacement starts.
>
> A self-check inside the old process fails because the process can stall between the check and the send, and it may not have heard of the promotion at all. On rejection, the old dispatcher steps down and reports its pending work as unknown.
>
> This pattern is often called a **fencing token**.

### Retention Anchors

**Core primitives**

- `current_term`: durable, only increases, stamped on every request and reply when the message is built.
- Lower term: reject or drop. Higher term: persist, step down, continue.

**Causal edges**

- Promotion issues a higher term → receivers that record it refuse older senders.
- Rejection carries the term → the old leader learns it was replaced → it steps down.
- Term kept only in memory → crash erases the fence → stale writes get back in.
- Term adopted but role kept → stale log sent under a current term → committed data truncated.

**Boundary conditions**

- A fence works only at a node that has recorded the higher term. An isolated old leader may keep believing it leads.
- Term check and resulting action must be one critical section.
- Terms order leadership periods. They do not show that two logs agree, so keep the previous-entry check.
- This unit relies on the operator's promotion contract. It does not explain how nodes choose a leader themselves.
