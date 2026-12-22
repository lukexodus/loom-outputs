## Who May Lead: The Election Restriction

### Advance Organizer

You already have two pieces of the Raft consensus protocol:

- **Elections:** a candidate that collects votes from a majority becomes the one leader for that term.
- **Log replication:** the leader uses AppendEntries to make follower logs match its own, *replacing* any conflicting suffix.

Together they create a danger. Whoever wins may overwrite everyone else. If the winner is **missing a write that a client was already told succeeded**, ordinary replication can destroy it.

| Where you are | Question answered |
| --- | --- |
| Winning an election | How do we get at most one leader per term? |
| AppendEntries and log matching | How does a leader make logs agree? |
| **This unit** | **Which servers are allowed to become leader?** |
| Next unit | When exactly is an entry committed? |

Two refreshers:

- **Majorities must overlap:** any two majorities of the same cluster share at least one server.
- **Log matching:** if two logs hold an entry with the same index and term, the logs are identical up to that index.

**Notation.** `[1,2,2]` is a log with three entries. Each number is the **term** in which that entry was created, and its position (counting from 1) is its **index**.

**"Committed", as used in this unit.** The leader that created the entry got it safely onto disk on a majority while still leading, and only then told the client "OK". Such an entry must never disappear. The next unit examines the word more carefully.

---

> [!question] Entry Prediction  
> Five servers are all running and connected. S1 led term 3, stored a write at index 2 on S1, S2 and S3, and told the client "OK".
>
| Server | Log |
| --- | --- |
| S1 | `[1,3]` |
| S2 | `[1,3]` |
| S3 | `[1,3]` |
| S4 | `[1]` |
| S5 | `[1,2,2,2]` |
>
> A new election is about to happen. **Which servers should be allowed to win?** S5 has the most entries. Is it a good choice? Write down your answer and one reason.

> [!check]- Answer & Why  
> Only S1, S2 or S3 should win. S5 has more entries, but it lacks the term-3 write. If S5 led and added or sent its entries, followers would see a conflict at index 2 and delete the confirmed write. The traces below show this happening and then show what stops it.

---

### Intuition to Formalism

#### Step 1: How five logs come to differ

| # | Event | Why this can happen |
| --- | --- | --- |
| 1 | Term 1: a leader stores `balance=100` at index 1 on all five. | Normal replication. |
| 2 | Term 2: S5 wins with votes from S3, S4 and S5. | All logs are still identical. |
| 3 | The network cuts S5 off. It appends three client writes that reach nobody. | A leader appends locally first, and S5 has not learned that it is isolated. |
| 4 | Term 3: S1 wins with votes from S1, S2 and S3. It stores `balance=70` at index 2 on those three and replies "OK". | Three of five is a majority. Messages to S4 are lost. |
| 5 | The network heals. S1 then crashes. | An election will follow. |

S5's three writes were never confirmed to anyone. `balance=70` was.

#### Step 2: Worked trace with no log check

Suppose a voter only asks, "Is this term new enough, and have I not yet voted in it?"

```mermaid
sequenceDiagram
    participant S5
    participant S4
    participant S3
    participant S2
    Note over S5: log [1,2,2,2]
    Note over S3,S2: log [1,3], client was told OK
    S5->>S3: RequestVote, term 4
    S3-->>S5: yes (no log check)
    S5->>S4: RequestVote, term 4
    S4-->>S5: yes
    Note over S5: 3 of 5 votes, S5 leads term 4
    S5->>S3: AppendEntries after index 1 (term 1), entries [2,2,2]
    Note over S3: index 2 conflicts, term 3 entry deleted
    S3-->>S5: success
    S5->>S2: same AppendEntries
    Note over S2: term 3 entry deleted here too
```

Read the causes in order:

1. S3 votes yes, although it holds a write that S5 lacks.
2. S5 becomes a legitimate leader. No rule about "one leader per term" has been broken.
3. S5 probes backward with the previous-entry check until the logs match, at index 1.
4. S3 and S2 replace everything after index 1. S1 will do the same after it restarts.

`balance=70` is now in **no log**. An acknowledged write has been silently lost. Every step after the vote was correct behavior, so **the vote is where the protection must go**.

#### Step 3: Worked repair

A candidate now puts two extra facts in RequestVote: the **term of its last entry** and the **index of its last entry**. The voter compares them with its own.

S5 asks S3 again:

|  | Last entry's term | Last entry's index |
| --- | --- | --- |
| Candidate S5 | 2 | 4 |
| Voter S3 | **3** | 2 |

1. **Compare terms first.** S5's 2 is less than S3's 3.
2. S3 **refuses**. The indexes are never examined.
3. S2 refuses for the same reason, and so would S1.
4. S5 can collect only S4 and itself. Two of five is not enough.

This is **vote refusal to stale candidates**. A candidate is *stale* for a given voter when its log is less up to date than that voter's log.

#### Step 4: The grant table

Write each log as a pair `(last term, last index)`. Assume everyone is reachable and nobody has voted yet in the new term. A ✓ means the voter in that column would grant its vote.

| Candidate ↓ / Voter → | S1 (3,2) | S2 (3,2) | S3 (3,2) | S4 (1,1) | S5 (2,4) | Votes | Can win? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S1 (3,2) | ✓ | ✓ | ✓ | ✓ | ✓ | 5 | **Yes** |
| S2 (3,2) | ✓ | ✓ | ✓ | ✓ | ✓ | 5 | **Yes** |
| S3 (3,2) | ✓ | ✓ | ✓ | ✓ | ✓ | 5 | **Yes** |
| S4 (1,1) | ✗ | ✗ | ✗ | ✓ | ✗ | 1 | No |
| S5 (2,4) | ✗ | ✗ | ✗ | ✓ | ✓ | 2 | No |

The servers that can win are exactly those holding `balance=70`.

#### Faded example

> [!question] Complete the table  
> A term-1 leader stored indexes 1 and 2 everywhere. A led term 2, was cut off, and appended three entries alone. C led term 3. Its entry at index 3 reached B, C and D and was confirmed. Its entry at index 4 reached only C and D and was **not** confirmed.
>
> Logs: A `[1,1,2,2,2]`, B `[1,1,3]`, C `[1,1,3,3]`, D `[1,1,3,3]`, E `[1,1]`
>
> Two rows are done:
>
| Candidate | A | B | C | D | E | Can win? |
| --- | --- | --- | --- | --- | --- | --- |
| C | ✓ | ✓ | ✓ | ✓ | ✓ | Yes |
| E | ✗ | ✗ | ✗ | ✗ | ✓ | No |
>
> Fill in rows A, B and D. Then say what happens to indexes 3 and 4 if B wins.

> [!check]- Answer & Why  
> Pairs: A (2,5), B (3,3), C (3,4), D (3,4), E (1,2).
>
| Candidate | A | B | C | D | E | Can win? |
| --- | --- | --- | --- | --- | --- | --- |
| A | ✓ | ✗ | ✗ | ✗ | ✓ | No (2 votes) |
| B | ✓ | ✓ | ✗ | ✗ | ✓ | **Yes (3 votes)** |
| D | ✓ | ✓ | ✓ | ✓ | ✓ | Yes (5 votes) |
>
> B wins even though C and D are more up to date, because it needs only a majority. Index 3 survives since B holds it. Index 4 can be replaced once B appends its own entry there. That is allowed because no client was told it succeeded.

#### Step 5: The abstract rule

This is the **last-term-then-index comparison**. With $t$ for last term, $i$ for last index, $c$ for candidate and $v$ for voter, the candidate's log is at least as up to date when

$$
t_c > t_v \quad \text{or} \quad (t_c = t_v \ \text{and} \ i_c \ge i_v)
$$

An empty log counts as $(0,0)$. In code, Python compares pairs in exactly this order:

```python
def grant_vote(me, req):
    if req.term < me.current_term:
        return False
    if req.term > me.current_term:
        me.step_down(req.term)        # adopt term, clear vote, save both to disk
    if me.voted_for not in (None, req.candidate):
        return False
    mine = (me.last_log_term(), me.last_log_index())
    theirs = (req.last_log_term, req.last_log_index)
    if theirs < mine:                 # stale candidate
        return False
    me.voted_for = req.candidate
    me.persist()                      # on disk BEFORE replying
    return True
```

A voter that refuses a stale candidate still adopts the higher term. It has not used its vote, so it can grant it to a better candidate in that same term.

---

### First-Principles Mechanism & Misconceptions

#### Why a voter can guard what it does not fully know

The voter needs no list of committed entries. It only compares logs. The protection comes from overlap:

- A committed write is stored on a majority.
- A winner needs votes from a majority.
- So at least one voter **holds the write** and judges the candidate against a log containing it.

#### Why this is enough

Let E be a committed entry from term T. Suppose some later leader lacks it, and take the **first** such leader, L. Some voter v both stored E and voted for L.

v still had E when it voted. It could not accept E after moving to L's newer term, and no earlier leader would have removed E, since they all had it.

Terms never decrease from left to right in a log, so v's last term is at least T. Now check L's last term:

| L's last term | What follows | Result |
| --- | --- | --- |
| Below T | v's log is more up to date, so v refuses. | L could not get this vote. |
| Equal to T | v's last term is also T, so L's log is at least as long as v's. Log matching with the term-T leader means L has E. | Contradiction |
| Above T | L's last entry came from an intermediate leader, which had E. Log matching means L has E too. | Contradiction |

No such first leader L can exist.

#### Why term comes before length

An entry's term records **which leader created it**. A higher last term means the log has heard from a newer leader, one that itself had to pass this voting test. Length only counts appends, and an isolated leader can append without anyone's agreement.

#### Misconception 1: "The longest log is the most up to date"

> [!question] Predict  
> Save this as `who_can_win.py`. Before running `python3 who_can_win.py`, predict which of the three rules let S5 win.
>
> 
>
```python
logs = {"S1": [1,3], "S2": [1,3], "S3": [1,3], "S4": [1], "S5": [1,2,2,2]}

def pair(log):
    return (log[-1], len(log)) if log else (0, 0)

def voters(c, rule):
    if rule == "raft":
        return [v for v in logs if pair(logs[c]) >= pair(logs[v])]
    if rule == "length":
        return [v for v in logs if len(logs[c]) >= len(logs[v])]
    return list(logs)          # "none": everyone says yes

for rule in ("none", "length", "raft"):
    print("--- rule:", rule)
    for c in logs:
        v = voters(c, rule)
        print(c, len(v), "wins" if len(v) >= 3 else "loses", v)
```

> [!check]- Answer & Why  
> S5 wins under `none` (5 votes) and under `length` (5 votes). Under `raft` it prints `S5 2 loses ['S4', 'S5']`.
>
> **Refute:** the length rule is no protection here. It rates S5's unconfirmed entries above the confirmed `balance=70`.
>
> **Repair:** "up to date" means *newest last term first*. Length only breaks ties within the same last term.

#### Misconception 2: "Compare the servers' current terms"

> [!question] Predict  
> S4, with log `[1]`, is cut off and times out again and again until its **current term** is 40. It reconnects and asks for votes. Does it win?

> [!check]- Answer & Why  
> No. The others adopt term 40, so any current leader steps down. They then refuse the vote because S4's pair (1,1) is smaller than theirs.
>
> A server can raise its current term alone by timing out. It cannot raise its **last log term** that way, because only an elected leader creates entries. The cost here is a disrupted leader and an extra election, while the data stays safe.

#### Boundary conditions

| The argument relies on or says | Where it stops |
| --- | --- |
| Voters remember their log, term and vote after a crash. | A wiped disk, or a reply sent before the data was durable, can remove the only overlapping copy. |
| Servers report their logs honestly. | A Byzantine server can lie about its last term. |
| The rule says who **may** win. | Timeouts, reachability and votes already cast decide who **does** win. |
| It protects committed entries, as defined above. | Unconfirmed entries may survive or vanish. Entries that reach a majority by a less direct route are the next unit's subject. |
| It does not strand a connected majority. | Its most up-to-date member is eligible to get all their votes, though it may take several election rounds. |

Restricting votes is Raft's design choice. Some other consensus protocols let a server that is behind win and then collect missing entries before serving. Raft instead keeps entries flowing only from leader to follower.

---

### Contrasting Cases

| Case | Candidate | Voter | Grant? | Decided by |
| --- | --- | --- | --- | --- |
| A: same last term, candidate longer | `[1,2,2]` | `[1,2]` | Yes | Index |
| B: newer last term, candidate shorter | `[1,3]` | `[1,2,2,2]` | Yes | Term |
| C: older last term, candidate longer | `[1,2,2,2]` | `[1,3]` | No | Term |
| D: identical logs | `[1,3]` | `[1,3]` | Yes | A tie is good enough |
| **Non-example:** "longer wins" applied to C | `[1,2,2,2]` | `[1,3]` | Yes (unsafe) | Length, which is not Raft's rule |

**Case E: two different acceptable winners.** S1 led term 4, appended one entry locally and crashed, then restarted. S1 has `[1,1,4]`, while S2 to S5 have `[1,1]`.

- S1 can win with all five votes, and its extra entry stays in its log.
- S2 can win with four votes (S2 to S5), and the extra entry may later be overwritten.

Both outcomes are safe because no client was told the extra entry succeeded. The restriction does **not** require the winner to hold every entry that exists anywhere.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> State the voter's log test. Then explain in three sentences why it stops a candidate that lacks a committed entry from the most recent leader's term.

> [!check]- Answer & Why  
> Grant only if the candidate's (last term, last index) is at least the voter's, comparing term first. The committed entry is on a majority. Any winning majority includes at least one of those holders, and a candidate lacking the entry compares as older than that holder.
>
> The other voting conditions (term not old, vote not already given to someone else) still apply.

> [!question] 2. Discrimination  
> Which of these can win? Index 2 was confirmed to its client. Everyone is reachable and unvoted.
>
> P `[1,2,2,2,2,2]`, Q `[1,4,4]`, R `[1,4,5]`, T `[1,4,4]`, U `[1]`

> [!check]- Answer & Why
>
| Server | Pair | Voters | Can win? |
| --- | --- | --- | --- |
| P | (2,6) | P, U | No |
| Q | (4,3) | P, Q, T, U | Yes |
| R | (5,3) | all five | Yes |
| T | (4,3) | P, Q, T, U | Yes |
| U | (1,1) | U | No |
>
> Q and T win without R's vote. Every possible winner holds index 2. P has the longest log and loses.

> [!question] 3. Produce the failure trace  
> Using three servers X, Y and Z, write a trace in which removing the log test erases a committed entry. Show the exact step where the entry disappears, and the step where the real rule would block it.

> [!check]- Answer & Why
>
> 1. X leads term 1. Write `w` is stored at index 1 on X and Y, and the client is told "OK". Messages to Z are lost.
> 2. X crashes.
> 3. Z times out, starts term 2 and asks Y. With no log test, Y agrees, and Z has two of three votes. **The real rule blocks here:** Z's (0,0) is less than Y's (1,1).
> 4. Z accepts a new write `z` at index 1, with term 2.
> 5. Z sends it to Y. Index 1 conflicts, so Y **deletes `w`** and stores `z`.
> 6. X restarts and is overwritten the same way.
>
> Step 4 matters. A follower removes entries only when an incoming entry conflicts with them. A shorter leader log alone does not erase `w`.

> [!question] 4. Transfer: face a hostile reviewer  
> A reviewer says, "Make it safer. Grant a vote only if the candidate's last term **and** last index are both at least the voter's." In a three-server cluster, A has `[1,2,2]`, B has `[1,3]`, and C is down for hours. Judge the proposal on safety and on liveness.

> [!check]- Answer & Why  
> **Safety holds:** every vote this stricter rule grants, Raft's rule would also grant.
>
> **Liveness fails:** A needs B's vote, but A's last term is lower. B needs A's vote, but B's last index is lower. A majority is up and connected, yet no leader can be elected until C returns.
>
> Under Raft's rule, B (3,2) is more up to date than A (2,3), so B wins. A stronger-looking safety check can cost progress.

> [!question] 5. Spiral link  
> Majority overlap helped you guarantee one leader per term. It is used again here. What does the shared server refuse to do in each use?

> [!check]- Answer & Why
>
| Use | The shared server refuses | Guarantee obtained |
| --- | --- | --- |
| Winning an election | A second vote in the same term | At most one leader per term |
| Election restriction | A vote for a log older than its own | The new leader keeps committed entries |
>
> Overlap only guarantees that such a server **exists**. A voting rule is needed to make its presence do something.

---

### Retention Anchors

**Primitives**

- Each log is summarized as `(last term, last index)`.
- Compare term first, then index. A tie passes.
- A voter refuses any candidate whose pair is smaller than its own.

**Causal chain**  
committed on a majority → every winning majority includes a holder → the holder refuses stale candidates → the winner has the entry → replication preserves it

**Five-log method**

1. Write the five pairs.
2. For each candidate, count the pairs less than or equal to its own, including itself.
3. A count of three or more means it can win.

**Refuted**

- "The longest log is the most up to date." A newer last term beats any length.
- "A higher current term means a newer log." Only the last *entry's* term counts.
- "The winner must be the most up to date of all." It only has to satisfy a majority.
