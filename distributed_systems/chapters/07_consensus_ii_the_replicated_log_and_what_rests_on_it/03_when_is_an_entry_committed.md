## When Is an Entry Committed?

### Advance Organizer

You can now elect a leader per term, copy its log to followers, and block stale candidates from winning. One question remains: **when may the leader tell a client "OK"?**

```mermaid
flowchart LR
    A["Elect a leader<br/>(terms, votes)"] --> B["Copy its log<br/>(previous-entry check)"]
    B --> C["Restrict who can lead<br/>(election restriction)"]
    C --> D["THIS UNIT<br/>When is an entry committed?"]
    D --> E["Next: prove committed<br/>entries survive"]
```

**Refresher (election restriction):** a server refuses to vote for a candidate whose log is less up to date than its own, comparing the **last entry's term first** and its **index** (position in the log) second.

In *What Does OK Promise?* you saw that "OK" is only as good as the failures it survives. Here, an entry is **committed** when the protocol guarantees it will never be replaced at its index. Only then is it safe to **apply** it (run its command on the state machine) and reply OK.

**Notation:** a log is written as the list of its entries' terms. `[1, 2]` means a term-1 entry at index 1 and a term-2 entry at index 2.

> [!question] Entry Prediction  
> Five servers. S1 is the leader in **term 4**. It has just copied its index-2 entry (created back in term 2) to S3.
>
| S1 (leader) | S2 | S3 | S4 | S5 (down) |
| --- | --- | --- | --- | --- |
| `[1,2]` | `[1,2]` | `[1,2]` | `[1]` | `[1,3]` |
>
> Index 2 is now on 3 of 5 servers. May S1 reply OK for it? Write down yes or no, plus one reason.

> [!check]- Answer & Why  
> **No.** S5 holds a term-3 entry at index 2. Its last term (3) beats the last term (2) on S1, S2 and S3, so S5 can still win an election and overwrite them. A majority holds the entry, but that majority would still vote for a server that lacks it.

---

### Intuition to Formalism

#### Step 1: A normal day

S1 leads term 2. Every log is `[1]`. A client sends `x=5`.

| Step | What happens | Why |
| --- | --- | --- |
| 1 | S1 appends `x=5` at index 2 and fsyncs | The leader's copy counts only if it survives a crash |
| 2 | S2 and S3 pass the previous-entry check, append, fsync, reply | Persist before reply |
| 3 | S1 sees 3 of 5 copies of an entry from **its own term** | A majority stores it |
| 4 | S1 moves its **commit index** to 2, applies `x=5`, replies OK | The entry is now committed |
| 5 | S1's next AppendEntries carries `leader_commit = 2` | Followers cannot count copies themselves |

The **commit index** is the highest log index a server *knows* to be committed. It only moves forward while the server runs. A server may apply entries up to it and no further.

A follower sets its commit index to the smaller of `leader_commit` and **the last index this message verified or added**.

**Why not just the end of its own log?** Suppose a follower holds `[1,1,2,2]`, where the last two entries are leftovers from an old leader. The current leader sends a heartbeat (no entries) that checks index 2, with `leader_commit = 4`. The follower may advance only to **2**. Advancing to 4 would apply leftovers that the leader never confirmed.

#### Step 2: The trap (worked trace)

Start with every log at `[1]`. Watch index 2.

| Moment | S1 | S2 | S3 | S4 | S5 |
| --- | --- | --- | --- | --- | --- |
| (a) term 2 | `[1,2]` 💥 | `[1,2]` | `[1]` | `[1]` | `[1]` |
| (b) term 3 | `[1,2]` 💥 | `[1,2]` | `[1]` | `[1]` | `[1,3]` 💥 |
| (c) term 4 | `[1,2]` leader | `[1,2]` | `[1,2]` | `[1]` | `[1,3]` 💥 |
| (d) term 5 | `[1,2]` 💥 | `[1,3]` | `[1,3]` | `[1,3]` | `[1,3]` leader |

💥 means crashed.

- **(a)** S1 leads term 2. `x=5` reaches only S2, then S1 crashes.
- **(b)** S5 wins term 3 with votes from S3, S4 and itself. Their logs are no more up to date than S5's. S5 appends `x=9` locally, then crashes.
- **(c)** S1 restarts and eventually wins term 4. (S3 already voted in term 3, so S1 has to move on to term 4.) It copies `x=5` to S3. **Three copies exist.**
- **(d)** S1 crashes and S5 restarts. It wins term 5 with S2, S3, S4 and itself, because last term 3 beats last term 2. S5 sends its log out, and `x=9` **replaces** `x=5`.

If S1 had counted copies at (c) and replied OK, an acknowledged write would now be gone. S1, S2 and S3 would also have applied `x=5` at index 2, while other servers apply `x=9` there.

#### Step 3: What would have made it safe?

Go back to (c). Before crashing, S1 receives `y=1`, appends it in **term 4**, and gets it onto S2 and S3.

| Moment | S1 | S2 | S3 | S4 | S5 |
| --- | --- | --- | --- | --- | --- |
| (e) term 4 | `[1,2,4]` | `[1,2,4]` | `[1,2,4]` | `[1]` | `[1,3]` 💥 |

Now S2 and S3 end in term 4. Both refuse S5, whose last term is 3. S5 can collect only S4 and itself: 2 votes, not enough.

S1 may commit index 3. Index 2 is committed **along with it**: S2 and S3 could accept index 3 only after matching S1's index 2, and by log matching everything earlier is identical too.

```mermaid
flowchart TD
    C["(c) Old-term x=5 is on 3 of 5<br/>Not committed"]
    C -->|"S1 crashes now"| D["S5 can still win<br/>x=5 is overwritten"]
    C -->|"term-4 entry first reaches a majority"| E["S5 cannot win<br/>Indexes 2 and 3 are committed"]
```

#### Step 4: The rule

> **Current-term commit rule.** A leader in term $T$ may move its commit index up to $N$ only if all of these hold:
>
> 1. $N$ is greater than the present commit index.
> 2. A majority (counting the leader) durably stores the leader's log through $N$.
> 3. The entry at $N$ was created in term $T$.
>
> **Indirect commitment of earlier entries.** When $N$ commits, every entry before $N$ commits with it, whatever its term.

#### Step 5: Run it

`match` records the highest index each server is known to hold in agreement with the leader. Save this as `commit.py` and run `python commit.py`.

```python
def last(log):
    return (log[-1], len(log))          # (last term, last index)

def votes_for(cand, logs, up):          # assumes a fresh term
    return sum(last(logs[cand]) >= last(logs[v]) for v in up)

def advance(commit, leader_log, match, term, check_term):
    for n in range(commit + 1, len(leader_log) + 1):
        copies = sum(m >= n for m in match.values())
        if copies >= 3 and (not check_term or leader_log[n - 1] == term):
            commit = n
    return commit

logs = {"S1": [1, 2], "S2": [1, 2], "S3": [1, 2], "S4": [1], "S5": [1, 3]}
match = {"S1": 2, "S2": 2, "S3": 2, "S4": 1, "S5": 0}
up = ["S2", "S3", "S4", "S5"]           # voters once S1 crashes

print("(c) count only:  ", advance(1, logs["S1"], match, 4, False))
print("(c) current term:", advance(1, logs["S1"], match, 4, True))
print("(c) votes for S5:", votes_for("S5", logs, up))

for s in ["S1", "S2", "S3"]:
    logs[s] = logs[s] + [4]
    match[s] = 3

print("(e) current term:", advance(1, logs["S1"], match, 4, True))
print("(e) votes for S5:", votes_for("S5", logs, up))
```

Expected output, in order: `2`, `1`, `4`, `3`, `2`.

#### Faded Example

A term-7 leader has log `[1,1,4,4,7,7]` and commit index 2. The `match` values are S1=6 (leader), S2=6, S3=4, S4=4, S5=2.

- **Given:** the highest index held by at least 3 servers is 4.

> [!question] Your turn
>
> 1. Can the commit index move to 4? Why?
> 2. S3 then acknowledges through index 5. What is the new commit index, and which entries became committed?

> [!check]- Answer & Why
>
> 1. **No.** The entry at index 4 is from term 4, not term 7. Index 3 has the same problem, and indexes 5 and 6 have only two copies. It stays at 2.
> 2. **5.** S1, S2 and S3 now hold index 5, which is a term-7 entry. Indexes 3, 4 and 5 become committed, with 3 and 4 committed indirectly. Index 6 has only two copies.

---

### First-Principles Mechanism & Misconceptions

**Why copies alone are not enough.** Commitment is a promise about *future elections*. Majorities overlap, so any future candidate must ask at least one holder of the entry. But that holder refuses only if its log is **more up to date** than the candidate's. Holding the entry is not the same as outranking those who lack it.

An old-term entry leaves its holders with a low last term. A current-term entry on top raises their last term to $T$, which is what shut S5 out at (e). The next unit proves that this works across all histories, not just this one.

> [!question] Misconception check: "An entry on a majority is committed"  
> **Predict:** at (c), suppose S1 had also copied `x=5` to S4, giving 4 of 5 copies. Is it committed now?

> [!check]- Answer & Why  
> **Refute:** no. S5 still has last term 3, while S2, S3 and S4 have last term 2. All three would vote for S5.
>
> **Repair:** majority storage is *necessary* for a leader to commit, but for an old-term entry it is *not sufficient*. The leader needs a current-term entry on a majority above it.

> [!question] Misconception check: "The rule stops the overwrite in (d)"  
> **Predict:** S1 follows the rule correctly but crashes at (c). Can S5 still overwrite `x=5`?

> [!check]- Answer & Why  
> **Refute:** yes. The rule changes nothing about who can win this election.
>
> **Repair:** the rule prevents a **false commit**. The overwrite is harmless to the guarantee because nobody was told `x=5` was committed and nobody applied it.

**Boundary conditions**

- **Fault model:** this argument assumes crash-recovery, omission and network partition faults, with term, vote and log persisted before replying. It does not cover Byzantine servers or a disk that loses acknowledged writes.
- **The rule is conservative:** an uncommitted old entry may well survive. "Not committed" means "not yet guaranteed", not "lost".
- **Liveness cost:** if no current-term entry reaches a majority (no new command arrives, or followers are unreachable), older entries stay uncommitted.
- **After a restart:** in basic Raft the commit index is held only in memory. A restarted server learns it again from the leader, or, if it becomes leader, by committing an entry of its new term.

---

### Contrasting Cases

A term-4 leader in a five-server cluster, looking at indexes 2 and 3:

| Case | Index 2 (term 2) | Index 3 (term 4) | What commits? | Deciding reason |
| --- | --- | --- | --- | --- |
| A | on 3 | on 3 | 2 and 3 | Current-term majority carries index 2 |
| B | on 3 | none | Neither | Old term cannot be counted |
| C | on 3 | on 2 | Neither | Current-term entry lacks a majority |
| D (non-example of the rule) | on 4 | none | Neither | More copies do not replace the term check |

If index 2 had been created in **term 4**, 3 copies would commit it directly, as on the normal day.

---

### Exit Check (Unassisted Production)

> [!question] 1. Reproduce the trace  
> From a blank page: five servers all hold `[1]`. Produce a history in which an old-term entry reaches a majority and is then overwritten. Give the logs after each event and the voters in each election.

> [!check]- Answer & Why  
> (a) S1 leads term 2, puts an entry on S1 and S2, crashes. (b) S5 wins term 3 with S3, S4, S5, appends locally, crashes. (c) S1 wins term 4 (for example with S2 and S3) and copies the term-2 entry to S3. (d) S1 crashes; S5 wins term 5 with S2, S3, S4, S5 and replaces index 2.
>
> The essential ingredients are a competing entry with a **higher term** on a server outside the majority, and that server winning later. Any history with both is valid.

> [!question] 2. Discriminate  
> A term-6 leader of five servers has commit index 7. In each case, where can it move?
>
> - (i) Index 8 (term 5) is on 4 servers.
> - (ii) Index 8 (term 5) is on 4; index 9 (term 6) is on 2.
> - (iii) Index 8 (term 5) is on 4; index 9 (term 6) is on 3.

> [!check]- Answer & Why  
> (i) Stays 7: index 8 is from an old term. (ii) Stays 7: the term-6 entry has no majority, so it cannot carry anything. (iii) Moves to 9: a current-term entry is on a majority, and index 8 commits indirectly.

> [!question] 3. Transfer: hostile review  
> A teammate proposes: "Drop the term check. Just require **4 of 5** copies before committing an old-term entry." Accept or reject, with a concrete history.

> [!check]- Answer & Why  
> **Reject.** Extend (c): S1 copies the term-2 entry to S3 and S4, then commits under the new rule and crashes. S5 (`[1,3]`) restarts and collects votes from S2, S3, S4 and itself, then overwrites the "committed" entry. The flaw is that the holders' last term is still 2. Extra copies do not raise it.

> [!question] 4. Follower behavior  
> A follower has commit index 3. An AppendEntries passes the check at index 5, adds entries 6 and 7, and carries `leader_commit = 9`. Its new commit index? What if `leader_commit` were 4?

> [!check]- Answer & Why  
> With 9 it is **7**, the last index this message verified or added; indexes 8 and 9 are not confirmed here. With 4 it is **4**, because holding an entry does not tell a follower it is committed.

> [!question] 5. Spiral link: OK and terms  
> In the trace, the client that sent `x=5` timed out. At moment (c), may it conclude the write failed? May it conclude it succeeded? Why did S5 need term 5 in (d) and not term 4?

> [!check]- Answer & Why  
> **Neither.** The entry may later be committed indirectly, as in (e), or overwritten, as in (d). The outcome is unknown, so a retry needs an idempotent operation or a request ID, or it risks running twice.
>
> **Term 5:** servers in the term-4 majority had already used their one vote in term 4 on S1. S5 had to start a higher term to get those votes.

---

### Retention Anchors

**Primitives**

- **Commit index:** the highest index a server knows is committed. Apply up to here.
- **Current-term commit rule:** a leader counts copies only for an entry from its own term.
- **Indirect commitment:** committing that entry commits everything before it.

**Causal edges**

- Current-term entry on a majority → those voters' last term rises to $T$ → stale candidates are refused.
- Previous-entry check + log matching → a match at $N$ implies matching history before $N$.
- Old-term entry on a majority, nothing newer → a higher-term log can still win → overwrite is possible.

**Refuted**

- ✗ "Stored on a majority means committed."
- ✗ "More copies make an old entry safe enough to count."
- ✗ "The rule prevents every overwrite." It prevents false commits.
