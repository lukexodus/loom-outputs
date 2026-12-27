## The Old-Term Commit Trap

### Advance Organizer

You have built replication, elections and the vote restriction. One gap remains between them, and it can erase an entry **after** your service has applied it.

| You already have | What it does (one-line refresher) |
| --- | --- |
| Commit index (ch08.it06) | The highest log position the leader treats as permanent, and therefore safe to apply. |
| Up-to-date log restriction (ch09.it04) | A voter refuses a candidate whose last (term, index) is older than its own. |

**The problem this unit solves:** after a leader change, the new leader often finds entries from earlier terms that are only partly copied. It finishes copying them. When may it call them committed?

The obvious answer, "when a majority has them", is wrong.

> [!question] Entry Prediction  
> A cluster has five servers, S1 to S5. S1 is leader in **term 4**. Its log holds an entry created back in **term 2**, and S1 has just copied it to S3. Now S1, S2 and S3 all store it durably (fsynced).
>
> Can any future leader still erase this entry? Answer yes or no, and name the rule that decides.

> [!check]- Answer & Why  
> **Yes, it can be erased.** The deciding rule is the vote comparison, which looks only at the **last** entry of each log. It never counts how many servers hold an older entry. If another server has a last entry from term 3, then S2 and S3, whose last entry is from term 2, will vote for it. The trace below shows this happening.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the buggy trace

The service stores one setting, `plan`. All five servers already hold index 1 (term 1). The leader's commit logic is "majority has it, so commit it".

```text
t=0.00  S1 term=2 LEADER  append idx=2 term=2 "SET plan=pro"
t=0.01  S1 -> S2          replicate ok        (S3, S4, S5 not reached)
t=0.02  S1                CRASH
t=1.00  S5 term=3 LEADER  votes={S3,S4,S5}
t=1.01  S5                append idx=2 term=3 "SET plan=trial"
t=1.02  S5                CRASH before sending it
t=2.00  S1 term=4 LEADER  votes={S1,S2,S3}    (S1 restarted)
t=2.01  S1 -> S3          replicate idx=2 term=2 ok
t=2.02  S1                commit_index=2 (3 of 5), apply "plan=pro"    <-- BUG
t=2.03  S1                PARTITIONED from everyone, still running
t=3.00  S5 term=5 LEADER  votes={S2,S3,S4,S5} (S5 restarted)
t=3.01  S5 -> S2,S3,S4    replicate idx=2 term=3; S2,S3 truncate their idx=2
t=3.02  S5                commit_index=2, apply "plan=trial"
t=4.00  partition heals   S1 steps down, truncates idx=2, appends term-3 entry
t=4.01  S1                last_applied is already 2, so nothing is re-applied
RESULT  S1 says plan=pro. S2, S3, S4, S5 say plan=trial. Permanently.
```

Why each step is legal under the rules you already implemented:

| Step | Why nothing rejects it |
| --- | --- |
| S5 wins term 3 | S3 and S4 have the same last entry as S5 (term 1, index 1). |
| S1 wins term 4 | Its last term, 2, beats S3's last term, 1. (A first attempt in term 3 fails because S3 already voted.) |
| S5 wins term 5 | Its last term, 3, beats the last term of S2 and S3, which is 2. |
| S2 and S3 truncate | The previous-entry check passes at index 1, and index 2 conflicts. |

The only faulty step is `t=2.02`. Every other line is correct protocol behaviour.

#### Representational: what the voters see

Each cell shows the term in which that entry was **created**. The right-hand column of each panel shows how that server answers when S5 asks for a vote.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 740 290" font-family="sans-serif" font-size="13" role="img" aria-label="(svg_diagram) Five server logs compared: an old-term entry on three servers can be erased, while a current-term entry on top blocks the rival">  
<title>(svg_diagram) Old-term majority versus current-term majority</title>  
<rect x="0" y="0" width="740" height="290" fill="`#ffffff`" />  
<g fill="`#111111`" font-weight="bold">  
<text x="20" y="24">A. Trap: term-2 entry on 3 of 5</text>  
<text x="390" y="24">B. Closed: term-4 entry on top</text>  
</g>  
<g fill="`#555555`" font-size="12">  
<text x="68" y="50">idx 1</text><text x="132" y="50">idx 2</text><text x="200" y="50">vote for S5?</text>  
<text x="438" y="50">idx 1</text><text x="502" y="50">idx 2</text><text x="566" y="50">idx 3</text><text x="634" y="50">vote for S5?</text>  
</g>  
<g stroke="`#333333`">  
<g fill="`#e0e0e0`">  
<rect x="60" y="60" width="60" height="28" /><rect x="60" y="96" width="60" height="28" /><rect x="60" y="132" width="60" height="28" /><rect x="60" y="168" width="60" height="28" /><rect x="60" y="204" width="60" height="28" />  
<rect x="430" y="60" width="60" height="28" /><rect x="430" y="96" width="60" height="28" /><rect x="430" y="132" width="60" height="28" /><rect x="430" y="168" width="60" height="28" /><rect x="430" y="204" width="60" height="28" />  
</g>  
<g fill="`#a5c8ff`">  
<rect x="124" y="60" width="60" height="28" /><rect x="124" y="96" width="60" height="28" /><rect x="124" y="132" width="60" height="28" />  
<rect x="494" y="60" width="60" height="28" /><rect x="494" y="96" width="60" height="28" /><rect x="494" y="132" width="60" height="28" />  
</g>  
<g fill="`#ffc078`">  
<rect x="124" y="204" width="60" height="28" /><rect x="494" y="204" width="60" height="28" />  
</g>  
<g fill="`#b2e57a`">  
<rect x="558" y="60" width="60" height="28" /><rect x="558" y="96" width="60" height="28" /><rect x="558" y="132" width="60" height="28" />  
</g>  
</g>  
<g fill="`#111111`">  
<text x="20" y="79">S1</text><text x="20" y="115">S2</text><text x="20" y="151">S3</text><text x="20" y="187">S4</text><text x="20" y="223">S5</text>  
<text x="390" y="79">S1</text><text x="390" y="115">S2</text><text x="390" y="151">S3</text><text x="390" y="187">S4</text><text x="390" y="223">S5</text>  
<text x="83" y="79">t1</text><text x="83" y="115">t1</text><text x="83" y="151">t1</text><text x="83" y="187">t1</text><text x="83" y="223">t1</text>  
<text x="147" y="79">t2</text><text x="147" y="115">t2</text><text x="147" y="151">t2</text><text x="147" y="223">t3</text>  
<text x="453" y="79">t1</text><text x="453" y="115">t1</text><text x="453" y="151">t1</text><text x="453" y="187">t1</text><text x="453" y="223">t1</text>  
<text x="517" y="79">t2</text><text x="517" y="115">t2</text><text x="517" y="151">t2</text><text x="517" y="223">t3</text>  
<text x="581" y="79">t4</text><text x="581" y="115">t4</text><text x="581" y="151">t4</text>  
<text x="200" y="79">cut off</text><text x="200" y="115">yes: 3 &gt; 2</text><text x="200" y="151">yes: 3 &gt; 2</text><text x="200" y="187">yes: 3 &gt; 1</text><text x="200" y="223">self</text>  
<text x="634" y="79">cut off</text><text x="634" y="115">no: 3 &lt; 4</text><text x="634" y="151">no: 3 &lt; 4</text><text x="634" y="187">yes: 3 &gt; 1</text><text x="634" y="223">self</text>  
</g>  
<g font-weight="bold">  
<text x="20" y="265" fill="`#b02a2a`">S5 gets 4 votes and erases t2</text>  
<text x="390" y="265" fill="`#2b6b12`">S5 gets 2 votes and loses</text>  
</g>  
</svg>

Panel B is the repair. Before counting anything as committed, S1 writes **one new entry in its own term** and replicates it on top of the old one.

#### Abstract: the rule

Three new ideas:

1. **Overwritable majority-stored entry:** an entry from an earlier term that sits on a majority but can still be replaced by a future leader.
2. **Current-term commit rule:** a leader counts copies to advance its commit index **only for entries created in its own term**. Older entries become committed indirectly, because they sit beneath such an entry.
3. **New-leader no-op entry:** an entry with no command ("no operation") that a leader appends as soon as it is elected, so that it has a current-term entry to commit.

For a cluster of $S$ servers, the leader may advance its commit index to position $N$ only if all three hold:

$$
N > \text{commitIndex} \;\wedge\; \text{copies}(N) \ge \left\lfloor S/2 \right\rfloor + 1 \;\wedge\; \text{term}(N) = \text{currentTerm}
$$

The third condition closes the gap.

---

### First-Principles Mechanism & Misconceptions

#### Why copying an old entry does not protect it

"Committed" is a promise about the future: **every later leader will have this entry**. The only thing enforcing that promise is the vote comparison, and it reads two numbers: last term and last index.

```mermaid
flowchart TD
    A["Term 4 leader copies a term 2 entry to S3"] --> B["Entry keeps its term 2 stamp"]
    B --> C["S2 and S3 still have last term 2"]
    C --> D["S5 with last term 3 looks newer"]
    D --> E["S5 is elected and truncates index 2"]
    F["Term 4 leader also replicates a term 4 entry"] --> G["S2 and S3 now have last term 4"]
    G --> H["S5 with last term 3 is refused"]
    H --> I["Term 4 entry survives, with everything beneath it"]
```

Copying changes **how many** servers hold the entry. It does not change the entry's term, so it does not make any voter harder to win over.

#### Why one current-term entry is enough

Suppose the term-$T$ leader has its own entry at position $N$ on a majority.

1. Any later election needs a majority, so it needs at least one voter that holds that entry.
2. A candidate whose last term is **older than** $T$ is refused by that voter.
3. A candidate whose last term **equals** $T$ needs a last index at least as high as the voter's. Both logs come from the single leader of term $T$, so the candidate has position $N$.
4. A candidate whose last term is **newer than** $T$ got that entry from a later leader, which, applying this argument term by term, already had position $N$.
5. The log matching property says that if two logs agree on the term at position $N$, they agree on everything before it. So the older entries are protected too.

This argument depends on your earlier work: a durable log, a persisted current term and voted-for field, and the previous-entry consistency check.

#### The code: find the missing line

`match_index[p]` is the highest position the leader knows follower `p` has durably stored.

```c
static int copies_of(const struct raft *r, uint64_t n) {
    int c = 1;                       /* the leader's own durable log */
    for (int p = 0; p < NPEERS; p++)
        c += (r->match_index[p] >= n);
    return c;
}

static void advance_commit(struct raft *r) {
    for (uint64_t n = log_last_index(r); n > r->commit_index; n--) {
        /* MISSING GUARD */
        if (copies_of(r, n) >= MAJORITY) {
            r->commit_index = n;
            break;
        }
    }
}
```

> [!question] Faded Step  
> Write the missing guard. Then say whether it should use `break` or `continue`, and why.

> [!check]- Answer & Why
>
> 
>
```c
if (log_term_at(r, n) != r->current_term) break;
```
>
> Terms never decrease as you move forward through a log. Scanning downward, once you meet an older term, every lower position is older too. `continue` would give the same result but waste work. The guard does not stop older entries from committing: setting `commit_index = n` covers every position up to `n`.

#### The no-op: why the rule alone is not enough

With only the guard, a leader that receives **no new client writes** has no current-term entry. Old entries then stay uncommitted for as long as the service is idle. The no-op fixes this.

```c
static int become_leader(struct raft *r) {
    r->role = LEADER;
    for (int p = 0; p < NPEERS; p++) {
        r->next_index[p]  = log_last_index(r) + 1;
        r->match_index[p] = 0;       /* never reuse an earlier term's values */
    }
    struct entry noop = {
        .index = log_last_index(r) + 1,
        .term  = r->current_term,
        .type  = ENTRY_NOOP,
        .len   = 0,
    };
    if (log_append_durable(r, &noop) != 0)
        return -1;                   /* caller treats fsync failure as fatal */
    broadcast_append(r);             /* persist first, then send */
    return 0;
}

static void apply_committed(struct raft *r) {
    while (r->last_applied < r->commit_index) {
        const struct entry *e = log_at(r, ++r->last_applied);
        if (e->type != ENTRY_NOOP)   /* advance the pointer, change no state */
            state_apply(r->sm, e);
    }
}
```

The no-op is an ordinary log record in every other way: it has an index and a term, is covered by the CRC, and must be replayed on recovery. Its `type` must therefore be part of your on-disk encoding.

#### Misconception: "A majority has it, so it can never be overwritten"

**Predict.**

> [!question] Predict  
> S1, S2 and S3 hold the term-2 entry. Every election needs three of five votes, so at least one voter must hold it. Does that overlap guarantee the next leader has it?

**Refute.**

> [!check]- Answer & Why  
> **No.** The overlap guarantees that some voter **holds** the entry. It does not guarantee that the voter **refuses** a candidate that lacks it. At `t=3.00`, S2 and S3 both held `plan=pro` and both voted for S5, correctly, because S5's last term was higher.

**Repair.** Replace the belief with this: *a majority-stored entry is permanent once an entry from the current leader's term, at or above it, is also on a majority.*

#### Boundary conditions

- **Uncommitted does not mean doomed.** The old entry may survive or be erased. A client that wrote it faces an ambiguous outcome.
- **The rule never un-commits anything.** An entry committed by an earlier leader stays committed. A new or restarted leader may not yet know this, since `commit_index` is volatile; its no-op lets it find out.
- **Do not re-stamp old entries with the new term.** The pair (index, term) identifies one specific command. Rewriting the term would give one command two identities and break the previous-entry check.
- **Followers need no extra guard.** A follower takes the leader's commit index, capped at the last position it has verified against that leader.
- **Failure signature.** A request to truncate at or below `commit_index` means a safety bug. Assert on it and stop the process; do not truncate.

---

### Contrasting Cases

In all cases S5 holds `[t1, t3]` and S4 holds `[t1]`. S1 is the term-4 leader.

| Case | Who holds what | Can S5 still win? | May S1 commit index 2? |
| --- | --- | --- | --- |
| **1. Old entry on a majority** | S1, S2, S3: `[t1, t2]` | Yes (S2, S3, S4, S5) | **No** |
| **2. No-op on a minority** | S1, S2: `[t1, t2, t4]`; S3: `[t1, t2]` | Yes (S3, S4, S5) | **No**: index 3 has 2 copies, index 2 is from an old term |
| **3. No-op on a majority** | S1, S2, S3: `[t1, t2, t4]` | No (only S4, S5) | **Yes**, indirectly, by committing index 3 |

**Non-example of the trap:** S1 appends a client write in term 4 and it reaches S1, S2 and S3. This is normal operation. The entry's term equals the current term, so counting copies is valid at once.

**Edge contrast:** suppose all five servers, including S5, hold the term-2 entry. It can no longer be erased, because every possible leader has it. The rule still makes S1 wait for its no-op. The rule is deliberately conservative: it never commits too early, and sometimes commits slightly late.

#### Your turn: a three-server cluster

All of A, B and C start with `[t1]`.

1. A leads term 2, appends `DEL session:9` locally, then crashes.
2. C leads term 3 with B's vote, appends `SET session:9=active` locally, then crashes.
3. A returns, leads term 4 with B's vote, and copies its term-2 entry to B. Then A is partitioned away.

> [!question] Faded Example  
> (a) The `DEL` is on 2 of 3 servers. Is it committed?  
> (b) C restarts and campaigns. What happens to the `DEL`?  
> (c) Change step 3 so the `DEL` is safe. Which votes does C then get?

> [!check]- Answer & Why  
> **(a)** No. Its term is 2 and A's current term is 4.  
> **(b)** C's last term (3) beats B's last term (2), so B votes for C. With 2 of 3 votes, C leads and replaces the `DEL` with the `SET`. A deleted session can come back as active.  
> **(c)** A appends a term-4 no-op and replicates it to B before the partition. B's last term becomes 4, so it refuses C. C has only its own vote and cannot lead.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences: why does copying a term-2 entry to a majority during term 4 fail to stop a candidate whose last term is 3?

> [!check]- Answer & Why  
> A voter compares only the last term and last index of the two logs. The copied entry keeps term 2, so a voter whose log ends there sees term 3 as newer and grants the vote. The number of copies of the term-2 entry is never examined.

> [!question] 2. Discrimination  
> Five servers, `current_term = 7`, `commit_index = 2`. The leader's log terms for indexes 1 to 8 are `1, 1, 4, 4, 5, 7, 7, 7`.  
> Find the new commit index when the four followers' `match_index` values are:  
> (a) `8, 6, 5, 3`  
> (b) `8, 5, 5, 3`

> [!check]- Answer & Why  
> **(a) 6.** Indexes 8 and 7 have only 2 copies. Index 6 has 3 copies and term 7, so it commits, and indexes 3 to 5 commit with it.  
> **(b) stays 2.** Indexes 8, 7 and 6 have only 2 copies. At index 5 the term is 5, not 7, so the scan stops. Index 5 is on **4 of 5** servers and still cannot be committed by counting: the fifth could hold a term-6 entry and win with the votes of followers whose logs end at term 5.

> [!question] 3. Novel transfer  
> A teammate deletes the no-op "to save one fsync per election" and keeps the current-term guard. After a full cluster restart overnight, with no incoming writes, the in-memory key-value store on every server stays empty. The logs on disk are intact. Diagnose it, and say whether this is a safety or a liveness failure.

> [!check]- Answer & Why  
> `commit_index` is volatile, so it restarts at 0. All stored entries are from earlier terms, and without a no-op or a client write there is nothing from the current term to commit. The commit index never advances, so nothing is applied. This is a **liveness** failure: no data is lost or contradicted, but progress stops. Restoring the no-op lets one commit carry the whole prior log with it.

> [!question] 4. Spiral link  
> Connect ch08.it06 (the commit index) with ch09.it04 (the up-to-date log restriction). What must the first do so that the second can keep committed entries safe?

> [!check]- Answer & Why  
> The restriction protects entries only through the **last** (term, index) of each voter's log. So the commit index must advance by counting only when the counted entry carries the current term, because only then do a majority of voters have a last term high enough to refuse every candidate that lacks it. Majority overlap alone is not enough; overlap and the vote comparison must work on the same evidence.

---

### Retention Anchors

**Primitives**

- **Overwritable majority-stored entry:** old term, on a majority, still erasable.
- **Current-term commit rule:** count copies only for entries of the leader's own term.
- **No-op entry:** appended on election, changes no state, lets the prior log commit.

**Causal edges**

- Re-replicating an entry → more copies, same term.
- Voters compare last (term, index) → an old-term tail can lose to a rival.
- Current-term entry on a majority → rivals with older logs are refused → everything beneath is permanent.
- No current-term entry → commit index stalls.

**Refuted**

- ✗ "On a majority means permanent." ✓ Only with a current-term entry on a majority at or above it.
- ✗ "Quorum overlap alone protects the entry." ✓ The overlapping voter must also have grounds to refuse.
