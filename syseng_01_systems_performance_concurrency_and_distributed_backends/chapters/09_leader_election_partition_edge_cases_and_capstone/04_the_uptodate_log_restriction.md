## The Up-to-Date Log Restriction

### Advance Organizer

**Where you are.** Your replicated state machine can elect a leader, replicate a log, repair followers and record one vote per term. It still has a hole: nothing stops a server with a stale log from winning an election and then "repairing" everyone else into data loss.

**Prerequisite refreshers.**

- **Repair a Diverged Follower:** the leader finds the last entry it shares with a follower, then the follower durably removes its conflicting suffix and appends the leader's entries.
- **One Durable Vote per Term:** each server saves `current_term` and `voted_for` to disk before replying, and votes for at most one candidate per term.

**Problem solved here.** A voter needs a local test, using only two numbers from the candidate, that blocks any candidate missing a committed write.

**Notation.** A **log** is the ordered list of commands. Each entry has an **index** (its position) and a **term** (the leadership period in which a leader created it). `[1,2,2]` means three entries with terms 1, 2 and 2.

**Scope of "committed".** In this unit, an entry is committed when the leader of *the term stamped on that entry* has seen it durably stored on a majority, while still leading that term. Leftover entries from older terms need one more rule, which belongs to the next unit. Every example here stays inside this scope.

> [!question] Entry Prediction  
> Five servers hold these logs. S2 has crashed. The other four can all talk to each other, and entries 1 to 3 on S2, S3 and S4 are committed.
>
| Server | Log (terms by index) |
| --- | --- |
| S1 | `[1,1,1,1,1]` |
| S2 (crashed) | `[1,2,2]` |
| S3 | `[1,2,2]` |
| S4 | `[1,2,2]` |
| S5 | `[1]` |
>
> Which servers *should* be allowed to win the next election? Write down your choice and your one-line reason.

> [!check]- Answer & Why  
> Only **S3 or S4**. They hold the committed term-2 entries.
>
> S1 has the longest log, but its entries 2 to 5 are from term 1. They were never committed, and S1 does not have the committed term-2 writes. S5 is missing those writes too.
>
> If you chose S1 because it has the most data, keep that reasoning in mind. The trace below shows what it costs.

### Concrete-to-Abstract Model

#### The grounded case: an election that erases acknowledged writes

How these logs arose:

1. S1 led term 1 and replicated entry 1.
2. A network partition cut S1 off. It kept accepting client writes (entries 2 to 5) that it could never commit.
3. The other side elected S2 for term 2. S2 committed entries 2 and 3 and told clients "success".
4. S2 crashed, then the partition healed. S1 learned of term 2 and stepped down to follower.

This build's voter compares only log length:

```text
# BUG: grant if cand.last_index >= my.last_index
S1  election timeout -> campaign term=3 last_index=5
S3  mine=3   5 >= 3  GRANT
S4  mine=3   5 >= 3  GRANT
S5  mine=1   5 >= 1  GRANT
S1  elected leader, term=3
S3  append from S1: index 2 conflicts (mine t2, leader t1) -> truncate 2..3
S4  append from S1: index 2 conflicts (mine t2, leader t1) -> truncate 2..3
S3  appended 2..5 (t1)
S4  appended 2..5 (t1)
```

Two writes that clients were told had succeeded are now gone from every running server. The durable vote worked, and log repair did exactly what it was built to do. The fault is that **S1 should never have become leader**.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" aria-label="Five server logs colored by entry term (svg_diagram)" font-family="sans-serif" font-size="13">  
<rect x="0" y="0" width="640" height="310" fill="`#ffffff`" />  
<text x="20" y="22" fill="`#111111`" font-weight="bold">Five logs at election time (svg_diagram)</text>  
<g fill="`#111111`" text-anchor="middle">  
<text x="120" y="48">idx 1</text><text x="180" y="48">idx 2</text><text x="240" y="48">idx 3</text><text x="300" y="48">idx 4</text><text x="360" y="48">idx 5</text>  
<text x="480" y="48">(last term, last index)</text>  
</g>  
<g fill="`#111111`"><text x="20" y="77">S1</text><text x="20" y="117">S2 (down)</text><text x="20" y="157">S3</text><text x="20" y="197">S4</text><text x="20" y="237">S5</text></g>  
<g stroke="`#333333`" fill="`#cfe3ff`">  
<rect x="90" y="56" width="60" height="32" /><rect x="150" y="56" width="60" height="32" /><rect x="210" y="56" width="60" height="32" /><rect x="270" y="56" width="60" height="32" /><rect x="330" y="56" width="60" height="32" />  
<rect x="90" y="96" width="60" height="32" /><rect x="90" y="136" width="60" height="32" /><rect x="90" y="176" width="60" height="32" /><rect x="90" y="216" width="60" height="32" />  
</g>  
<g stroke="`#333333`" fill="`#ffd9a8`">  
<rect x="150" y="96" width="60" height="32" /><rect x="210" y="96" width="60" height="32" />  
<rect x="150" y="136" width="60" height="32" /><rect x="210" y="136" width="60" height="32" />  
<rect x="150" y="176" width="60" height="32" /><rect x="210" y="176" width="60" height="32" />  
</g>  
<g fill="`#111111`" text-anchor="middle">  
<text x="120" y="77">t1</text><text x="180" y="77">t1</text><text x="240" y="77">t1</text><text x="300" y="77">t1</text><text x="360" y="77">t1</text>  
<text x="120" y="117">t1</text><text x="180" y="117">t2</text><text x="240" y="117">t2</text>  
<text x="120" y="157">t1</text><text x="180" y="157">t2</text><text x="240" y="157">t2</text>  
<text x="120" y="197">t1</text><text x="180" y="197">t2</text><text x="240" y="197">t2</text>  
<text x="120" y="237">t1</text>  
<text x="480" y="77">(1, 5)</text><text x="480" y="117">(2, 3)</text><text x="480" y="157">(2, 3)</text><text x="480" y="197">(2, 3)</text><text x="480" y="237">(1, 1)</text>  
</g>  
<line x1="270" y1="92" x2="270" y2="256" stroke="`#b00020`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="270" y="275" fill="`#b00020`" text-anchor="middle">committed through index 3 (on S2, S3, S4)</text>  
<text x="20" y="298" fill="`#111111`">Blue = created in term 1. Orange = created in term 2.</text>  
</svg>

S1's row is long, but it is all blue. It never saw term 2's entries.

#### The rule: last term first, then last index

A candidate sends the term and index of its **last** entry. The voter compares that pair with its own, in this order:

1. **Different last terms:** the higher term is more up to date, whatever the lengths.
2. **Same last term:** the higher index is more up to date. A tie counts as good enough.

With $c$ for candidate, $v$ for voter, $t$ for last log term and $i$ for last log index:

$$
\text{log acceptable} \iff (t_c > t_v) \lor (t_c = t_v \land i_c \ge i_v)
$$

When a candidate fails this test, the voter performs a **vote refusal**: it replies `granted = false`. This test is added to your existing checks and does not replace them.

```mermaid
flowchart TD
    A["Vote request: term, last_log_term, last_log_index"] --> B{"Request term older than mine?"}
    B -- yes --> R["Refuse"]
    B -- no --> C["If term is newer: adopt it, clear voted_for, become follower"]
    C --> D{"Already voted for another server this term?"}
    D -- yes --> R
    D -- no --> E{"Candidate last log term compared with mine"}
    E -- higher --> G["Grant"]
    E -- lower --> R
    E -- equal --> F{"Candidate last index at least mine?"}
    F -- yes --> G
    F -- no --> R
    G --> P["Persist vote, then reply"]
    R --> Q["Persist any term change, then reply"]
```

#### The invariant: leader completeness

**Leader completeness** means that every committed entry is present in the log of every leader of every later term.

This connects back to **Commit Index: From Quorum Theory to Code**. Committing needs a majority to *store* the entry, and winning needs a majority to *vote*. With five servers:

$$
3 + 3 = 6 > 5
$$

So at least one voter also stored the entry. Call it the **overlap voter**. Overlap alone protects nothing, as the buggy trace showed: S3 and S4 held the writes and voted for S1 anyway. The log test is what lets the overlap voter block a bad candidate.

#### Why the test is enough

Suppose an entry was committed in term $T$. Assume every leader after $T$ has kept it so far, and a candidate now wins a later election. The overlap voter still holds the entry and granted its vote, so one of two cases applies:

| Case | Why the candidate must hold the entry |
| --- | --- |
| Same last term, candidate's index at least as high | Both logs follow the same term's leader. By log matching, the shorter is contained in the longer, so the candidate has everything the voter has. |
| Candidate's last term is higher | That last entry was created by a leader later than $T$. That leader held the committed entry (our assumption), and by log matching the candidate's log agrees with that leader's log up to that entry. |

Both cases give the same result, so the new leader holds the entry too. The assumption then carries forward to the next election, and the one after.

**This depends on durability.** If the overlap voter acknowledged the entry before `fsync` and lost it in a power cut, the overlap no longer holds the evidence, and the argument fails.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: who can win?

A new set of logs, with all five servers reachable and a fresh term:

| Server | Log | How it got there |
| --- | --- | --- |
| S1 | `[1,1,1,1,1]` | Cut off while leading term 1 |
| S2 | `[1,1,2,2,2]` | Led term 2, committed index 3, then was cut off |
| S3 | `[1,1,2,3]` | Led term 3, index 4 reached only S3 and S5 |
| S4 | `[1,1,2]` | Missed term 3's new entry |
| S5 | `[1,1,2,3]` | Received term 3's entry |

Committed entries are indexes 1 to 3.

**Step 1: reduce each log to one pair.** The test reads nothing else.  
S1 = (1,5), S2 = (2,5), S3 = (3,4), S4 = (2,3), S5 = (3,4).

**Step 2: order the pairs, term first.** This shows at once who accepts whom.

$$
(1,5) < (2,3) < (2,5) < (3,4) = (3,4)
$$

That is S1, then S4, then S2, then S3 and S5 tied.

**Step 3: count votes.** A candidate collects every server at or below its own position, itself included, because those are the logs it passes.

| Candidate | Voters that accept its log | Count | Can win? |
| --- | --- | --- | --- |
| S1 | S1 | 1 | No |
| S4 | S1, S4 | 2 | No |
| S2 | S1, S4, S2 | 3 | **Yes** |
| S3 | all five | 5 | **Yes** |
| S5 | all five | 5 | **Yes** |

**Step 4: check the committed entries.** S2, S3 and S5 all hold indexes 1 to 3, as leader completeness requires.

**What this shows:**

- **S2 can win without having the most up-to-date log.** A candidate needs to pass a majority, not everyone. If S2 wins, the term-3 entry at index 4 on S3 and S5 is removed. That is allowed because it was never committed.
- **S4 holds every committed entry and still cannot win.** The test is cautious: it rules out every log that is missing a committed entry, and may rule out some complete ones too.

"Can win" also assumes that the voters have not already voted in this term and that the candidate's election term is not behind theirs.

#### Faded step 1: complete the count

> [!question] Now S2 and S3 are unreachable  
> Using the same logs, fill in the blanks.
>
| Candidate | Pair | Reachable voters that accept | Can win? |
| --- | --- | --- | --- |
| S1 | (1,5) | S1 | No |
| S4 | (2,3) | ____ | ____ |
| S5 | (3,4) | ____ | ____ |
>
> Then say whether committed index 3 survives.

> [!check]- Answer & Why
>
> - **S4:** S1 and S4, which is 2 votes, so it cannot win. S5's last term is 3, higher than S4's 2, so S5 refuses.
> - **S5:** S1, S4 and S5, which is 3 votes, so it wins.
>
> Index 3 survives. S5 was not one of the three servers that first committed it (S2, S3, S4), but it received the entry when S3 repaired it. S4 is the overlap voter here, and it only accepts a candidate whose log passes its own.
>
> The majority is still 3 of the **5 configured** servers. Unreachable servers do not shrink it.

#### Faded step 2: write the test

> [!question] Fill the two blanks
>
> 
>
```c
/* Is the candidate's log at least as up to date as mine? */
static bool log_ok(uint64_t cand_term, uint64_t cand_idx,
                   uint64_t my_term,   uint64_t my_idx)
{
    if (cand_term != my_term)
        return ______;
    return ______;
}
```

> [!check]- Answer & Why
>
> 
>
```c
    if (cand_term != my_term)
        return cand_term > my_term;   /* term decides; ignore length */
    return cand_idx >= my_idx;        /* tie on term: length decides */
```
>
> The `>=` matters. With `>`, servers with identical logs would refuse each other, and a fully synchronized cluster could never elect a leader.

#### The handler around it

```c
struct vote_reply on_request_vote(struct replica *r, const struct vote_req *q)
{
    if (q->term < r->current_term)
        return (struct vote_reply){ .term = r->current_term, .granted = false };

    bool dirty = false;
    if (q->term > r->current_term) {      /* happens even if we then refuse */
        r->current_term = q->term;
        r->voted_for = NONE;
        r->role = FOLLOWER;
        dirty = true;
    }

    bool free_to_vote = r->voted_for == NONE || r->voted_for == q->candidate_id;
    bool grant = free_to_vote &&
                 log_ok(q->last_log_term, q->last_log_index,
                        last_term(r), last_index(r));   /* both 0 if empty */
    if (grant) {
        r->voted_for = q->candidate_id;
        dirty = true;
    }

    if (dirty)
        persist_or_die(r);                /* durable before any reply */
    if (grant)
        reset_election_timer(r);          /* never on refusal */

    return (struct vote_reply){ .term = r->current_term, .granted = grant };
}
```

A refusal leaves `voted_for` unused, so a better candidate in the same term can still get the vote. It also leaves the election timer running. If refusals reset the timer, a stale server that kept campaigning could keep postponing the servers able to win, and the cluster might make no progress.

#### Misconception repair: "The longest log is always the most up to date"

**Why it is tempting:** on a healthy cluster with one leader, a longer log really does contain more of the history.

**Why it fails:** a cut-off leader can keep appending entries that will never commit. Length measures how many entries a server appended. The last term shows **how recent a leadership its history reaches**. In the trace, S1's five term-1 entries rank below S3's three entries ending in term 2.

Three related shortcuts also fail:

| Wrong comparison | Failure |
| --- | --- |
| The candidate's **current term** in place of its last log term | A cut-off server can raise its term by timing out repeatedly while its log stays stale. |
| **Commit index** | It is volatile and followers can lag, so a voter may not yet know that an entry it holds is committed. |
| Length first, term as a tie-breaker | This is the original bug: S1 still beats S3. |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A reviewer says: "Majorities always overlap, so committed entries are automatically safe across elections. Delete `log_ok`." Explain in two or three sentences why this is wrong.

> [!check]- Answer & Why  
> Overlap guarantees only that some voter **holds** the committed entry. Without `log_ok`, that voter can still grant its vote to a candidate that lacks the entry, and the new leader's repair then removes it. The test turns the overlap from a fact about storage into a refusal that blocks the election.

> [!question] 2. Apply it to unseen logs  
> All five servers are reachable. Indexes 1 and 2 are committed. Index 3 on B and C is not.
>
| Server | Log | `current_term` |
| --- | --- | --- |
| A | `[1,1,1,1,1,1,1]` | 1 |
| B | `[1,4,4]` | 4 |
| C | `[1,4,4]` | 4 |
| D | `[1,4]` | 4 |
| E | `[1]` | 37 |
>
> (a) E times out and campaigns. What happens?  
> (b) Which servers could win a later election?  
> (c) Is it safe for D to win?

> [!check]- Answer & Why  
> **(a)** E campaigns in term 38. Its pair is (1,1), so A, B, C and D all refuse, and E gets 1 vote. A, B, C and D still adopt term 38 and persist it, so the next candidate needs term 39 or higher. The high term forced everyone forward but did not make E's log acceptable.
>
> **(b)** **B, C and D.**
>
> - B and C have (4,3), which passes all five servers.
> - D has (4,2), which passes A, D and E, giving exactly 3 votes.
> - A has (1,7), which passes only A and E, giving 2 votes. Its longer log does not help.
>
> **(c)** **Yes.** D holds both committed entries. Its leadership would remove B's and C's index 3, which only two of five servers stored and which was not committed. A client waiting on that write has an ambiguous outcome and was never told it succeeded, provided your server acknowledges only after commit.

### Retention Anchors

**Core primitives**

- **Log pair:** (last log term, last log index). Compare the term first and the index only on a tie.
- **Vote refusal:** reply `granted = false`. Still adopt and persist a newer term, but do not record a vote or reset the election timer.
- **Leader completeness:** later leaders hold every committed entry.

**Causal edges**

- Commit majority + election majority → at least one overlap voter.
- Overlap voter + log test → a candidate missing a committed entry cannot collect a majority.
- No log test → stale leader elected → follower repair erases acknowledged writes.

**Five-log procedure**

1. Write each server's pair.
2. Order the pairs.
3. For each candidate, count reachable servers at or below it, including itself.
4. Three or more of five means it can win, subject to term and unused-vote conditions.

**Boundary conditions**

- Entries must be durable before they are acknowledged.
- A candidate need not have the most up-to-date log of all five.
- Some servers with every committed entry may still be unable to win.
- The commitment argument here covers entries committed by the leader of their own term. **The Old-Term Commit Trap** comes next.
