## AppendEntries and Log Matching

### Advance Organizer

**Goal.** By the end of this unit you can write the code a follower runs when the leader sends it log entries, repair a follower whose log has gone wrong, and argue why the repair works.

**Refreshers**

- **ch00.it05 (logs and replay):** replaying the same commands in the same order rebuilds the same state.
- **ch00.it09 (proving "never"):** show a statement is true at the start, then show that no single step can make it false.
- **ch06.it05 (persist before you reply):** save to durable storage before telling anyone you did something.

**Words used here**

- A log **entry** is a command plus the **term** in which a leader first added it.
- An entry's **index** is its position in the log, counting from 1.
- A **prefix** is the log from the start up to some index. A **suffix** is the tail from some index to the end.
- **AppendEntries** is the message a leader sends to put entries in a follower's log. With an empty entry list, it serves as the heartbeat.

**When this applies.** Use this procedure every time a leader sends log data to a follower. We assume messages can be delayed, lost, duplicated or reordered, nodes can crash and recover, and no node lies.

### The situation

Three nodes, A, B and C, go through these events:

1. **Term 1:** A leads. `x=1` and `y=2` reach all three nodes.
2. A is cut off by a partition. It still believes it leads, and it appends `x=5` and `x=6` to its own log only.
3. **Term 2:** B wins with votes from B and C. It appends `y=7` and `z=4`, which reach C.
4. B crashes and the partition heals. **Term 3:** C wins with votes from C and A.

| Node | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| A (follower) | t1 `x=1` | t1 `y=2` | **t1 `x=5`** | **t1 `x=6`** |
| B (crashed) | t1 `x=1` | t1 `y=2` | t2 `y=7` | t2 `z=4` |
| C (leader, term 3) | t1 `x=1` | t1 `y=2` | t2 `y=7` | t2 `z=4` |

> [!question] Entry Prediction  
> In ch03.it01 the leader tracked a follower's log **position** and shipped whatever came after it. Suppose C receives a new command `w=9` and simply tells A: "put this at index 5."
>
> What do A's and C's logs look like? What state does each produce on replay?

> [!check]- Answer & Why
>
> - A: `x=1, y=2, x=5, x=6, w=9`, which replays to `x=6, y=2, w=9`.
> - C: `x=1, y=2, y=7, z=4, w=9`, which replays to `x=1, y=7, z=4, w=9`.
>
> The logs have the same length and the same last entry, yet the states differ. **A position says how long a log is, not what is in it.** Position tracking was enough while one leader's history was the only history. A leader change can create a second one.

### Conceptual Why + Worked Example

#### Step 1: Say what came before

C does not just send new entries. It also describes the entry immediately **before** them:

| Field | Meaning |
| --- | --- |
| `term` | the sender's current term |
| `prev_index` | index of the entry just before the new ones |
| `prev_term` | term of that entry |
| `entries` | the entries to store, possibly none |

The **previous-entry consistency check** is this: the follower accepts only if it has an entry at `prev_index` whose term is `prev_term`. `prev_index = 0` means "before the first entry" and always passes.

#### Step 2: Back up until you agree

The leader keeps a `next_index` for each follower: the index of the next entry to send. A new leader starts optimistically at its own last index + 1, which here is 5. Each rejection moves it back by one.

```mermaid
sequenceDiagram
    participant C as C (leader, term 3)
    participant A as A (follower)
    C->>A: prev=(4, t2), entries=[]
    A-->>C: false (my index 4 is t1)
    C->>A: prev=(3, t2), entries=[z=4]
    A-->>C: false (my index 3 is t1)
    C->>A: prev=(2, t1), entries=[y=7, z=4]
    Note over A: check passes, index 3 conflicts,<br/>delete 3 to end, append y=7 and z=4
    A-->>C: true
```

#### Step 3: Replace the conflicting suffix

Two entries **conflict** when they have the same index but different terms. On finding a conflict, the follower deletes that entry **and everything after it**, then appends the leader's entries. This is **conflicting suffix replacement**.

Everything after goes too, because those entries were built on top of a history the current leader does not have.

This refutes two tempting beliefs:

- **"A follower keeps its conflicting entries alongside the leader's."** It does not. Each index holds exactly one entry. `x=5` and `x=6` are erased, not stored in a side branch or merged like sibling values.
- **"Every entry that reaches any log will eventually be committed (kept for good)."** `x=5` and `x=6` reached a log, and it was even a leader's log. They are now gone. Being written to a log is not a promise of survival.

#### Step 4: The handler

```mermaid
flowchart TD
    M["AppendEntries arrives"] --> T{"Is the message term older than mine?"}
    T -- yes --> F1["Reply false with my term"]
    T -- no --> U["Adopt the term, act as follower"]
    U --> P{"Do I match prev_index and prev_term?"}
    P -- no --> F2["Reply false"]
    P -- yes --> E["Take each incoming entry in order"]
    E --> S{"What is at that index?"}
    S -- nothing --> AP["Append"]
    S -- "same term" --> K["Keep it, skip"]
    S -- "different term" --> D["Delete from here to the end, then append"]
    AP --> W["Persist, then reply true"]
    K --> W
    D --> W
```

Here is the complete experiment. Save it as `append.py` and run `python append.py`.

```python
def persist(node):
    pass  # stand-in: a real node must fsync term, vote and log here

def handle_append(node, msg):
    # A replaced leader must not change anything.
    if msg["term"] < node["term"]:
        return {"term": node["term"], "ok": False}
    # A newer term means my old vote belongs to the past.
    if msg["term"] > node["term"]:
        node["term"], node["voted_for"] = msg["term"], None
    node["role"] = "follower"      # also reset the election timer here
    persist(node)

    log = node["log"]              # index i is stored at log[i-1]
    p = msg["prev_index"]
    # Test "too short" first, so log[p-1] is never out of range.
    if p > 0 and (p > len(log) or log[p-1][0] != msg["prev_term"]):
        return {"term": node["term"], "ok": False}

    for i, entry in enumerate(msg["entries"], start=p + 1):
        if i <= len(log):
            if log[i-1][0] == entry[0]:
                continue           # already have it
            del log[i-1:]          # conflict: drop the whole suffix
        log.append(entry)

    persist(node)                  # durable BEFORE saying yes
    return {"term": node["term"], "ok": True}

leader_log = [(1, "x=1"), (1, "y=2"), (2, "y=7"), (2, "z=4")]
A = {"term": 3, "voted_for": "C", "role": "follower",
     "log": [(1, "x=1"), (1, "y=2"), (1, "x=5"), (1, "x=6")]}

next_index = len(leader_log) + 1
while True:
    p = next_index - 1
    msg = {"term": 3, "prev_index": p,
           "prev_term": leader_log[p-1][0] if p > 0 else 0,
           "entries": leader_log[p:]}
    reply = handle_append(A, msg)
    print(f"prev=({p}, t{msg['prev_term']}) ok={reply['ok']} A={A['log']}")
    if reply["ok"] or reply["term"] > 3:   # done, or must step down
        break
    next_index -= 1
```

You should see two `False` lines with A unchanged, then one `True` line with A's log equal to the leader's.

#### Step 5: Why one check is enough

The check looks at only **one** earlier entry. It can vouch for the whole prefix because of the **log matching property**:

> If two logs have an entry with the same index and term, they are identical in every entry from index 1 through that index.

**First fact: an (index, term) pair names only one command.** A term has at most one leader, because any two majorities overlap and each node's saved vote is given once per term. That leader only appends to its own log, so it fills each index at most once.

**Then induction.** Apply the claim to every log that has *ever* existed on any node, including the sender's log at the moment it built a message. That covers messages that arrive late.

- **Start:** all logs are empty, so the claim holds.
- **Leader appends a new entry:** no other log has that (index, term) yet, so nothing can disagree with it.
- **Follower deletes a suffix:** what remains is a prefix of a log that already satisfied the claim.
- **Follower accepts entries:** the check found a shared entry at `prev_index`. By the claim so far, follower and sender match through there. The handler then either changes nothing or makes the follower's log equal to the sender's log through the last entry sent.

No step can break the claim, so it always holds.

### Faded Example

Terms only are shown. The leader is in term 4.

| Node | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Leader | 1 | 1 | 4 | 4 | 4 |
| Follower | 1 | 1 | 2 |  |  |

> [!question] Part A: finish the repair
>
| Message | `prev` (index, term) | Result | Follower log afterwards |
| --- | --- | --- | --- |
| 1 | (5, 4) | false: nothing at index 5 | 1,1,2 |
| 2 | ____ | ____ | ____ |
| 3 | ____ | ____ | ____ |
| 4 | ____ | ____ | ____ |

> [!check]- Answer & Why
>
| Message | `prev` | Result | Follower log afterwards |
| --- | --- | --- | --- |
| 2 | (4, 4) | false: nothing at index 4 | 1,1,2 |
| 3 | (3, 4) | false: index 3 has term 2 | 1,1,2 |
| 4 | (2, 1) | true | 1,1,4,4,4 |
>
> "Too short" and "wrong term" are both rejections, and a rejection never edits the log. In message 4, index 3 conflicts, so the suffix from 3 is deleted before the three entries are appended.

> [!question] Part B: finish the argument  
> A follower accepts `prev=(7, 3)` plus entries for indexes 8 and 9. Fill the blanks.
>
> "The follower and the sender both have an entry with index ____ and term ____. By the ____ property, they are identical from index 1 through ____. After the entries are processed, they are also identical through index ____."

> [!check]- Answer & Why  
> Index **7**, term **3**, **log matching**, through **7**, then through **9**.
>
> The check supplies the one shared entry, the induction assumption extends agreement backward to index 1, and copying extends it forward. The follower may still hold entries past index 9 if nothing conflicted, so this claims agreement only *through 9*.

### Boundary Conditions & Failure Modes

#### A late message and blind truncation

A tempting shortcut is `log = log[:p] + entries`. The same leader sends M1 (entry 3) and later M2 (entries 3 and 4). The network delivers M2 first.

| Arrival | Shortcut | Correct handler |
| --- | --- | --- |
| M2 | entries 1 to 4 | entries 1 to 4 |
| late M1 | **entries 1 to 3** | entries 1 to 4 |

The shortcut erases entry 4 after the follower already confirmed it. Truncate only on an actual conflict. That also makes duplicate deliveries harmless (the handler is idempotent).

#### The previous-entry check does not stop an old leader

Return to the worked example. Suppose a delayed message from A in term 1 reaches C with `prev=(2, 1)` and `x=5`. The previous-entry check **passes**. Only the term check stops C from replacing `y=7` with an outdated entry. You need both checks.

#### What the proof depends on

- **A saved vote.** If a node forgets its vote after a crash, one term can get two leaders. Then the same (index, term) can name two commands, and the check accepts a false match.
- **A durable log.** A follower that replies true before fsync can lose the entry it confirmed.
- **Truncating in place.** A crash after truncation but before appending leaves a shorter prefix, which the leader can repair. Rewriting the whole log file non-atomically can destroy entries that never conflicted.

#### What log matching does not say

- It does not say all logs are equal. A follower may be behind or divergent right now.
- It does not say which entries will survive.
- It does not say who should lead. Nothing in this unit stops a node with a short log from winning and overwriting entries that most nodes hold. The next unit takes up who may lead.

**Cost.** Backing up one index per round trip is slow after a long divergence. A follower can speed it up by sending a hint in its rejection, such as its log length. The acceptance rule stays the same.

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back.

> [!question] 1. Write it from blank  
> Write `handle_append(node, msg)`. Include the reply in every path and mark where state must be persisted.

> [!check]- Answer & Why  
> Compare your code with these six requirements, in order:
>
> 1. Reject an older term, so a replaced leader changes nothing.
> 2. Adopt a newer term, clear the old vote, act as follower, and persist.
> 3. Reject if the log is too short or the term at `prev_index` differs. Index 0 passes.
> 4. Skip entries that already match, so late and duplicate messages do no harm.
> 5. At the first conflict, delete that entry and all after it, then append.
> 6. Persist the log **before** replying true.

> [!question] 2. Repair this follower  
> The leader is in term 5, and `next_index` for the follower is 6. Trace every message. Then say what happens if the last message is delivered twice.
>
| Node | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Leader | 1 | 1 | 3 | 3 | 5 |  |
| Follower | 1 | 1 | 2 | 2 | 2 | 2 |

> [!check]- Answer & Why
>
| `next_index` | `prev` | Entries sent (indexes) | Result |
| --- | --- | --- | --- |
| 6 | (5, 5) | none | false, follower has term 2 |
| 5 | (4, 3) | 5 | false, follower has term 2 |
| 4 | (3, 3) | 4, 5 | false, follower has term 2 |
| 3 | (2, 1) | 3, 4, 5 | true |
>
> Index 3 conflicts, so indexes 3 to 6 are deleted and the log becomes `1,1,3,3,5`. Index 6 disappears even though the leader sent nothing for index 6: it was part of the conflicting suffix.
>
> On the duplicate, all three entries match, nothing changes, and the follower replies true again.

> [!question] 3. Transfer: answer the hostile reviewer  
> "Terms in the check are pointless. Send the previous **command** instead. If it matches, the logs match." Give a failure trace, or prove the reviewer right.

> [!check]- Answer & Why  
> The reviewer is wrong, because equal commands can come from different histories.
>
> 1. In term 1, A leads, is cut off, and appends `x=5, y=1`.
> 2. In term 2, B leads with C's vote and appends `x=7, y=1`.
> 3. B sends index 3 to A with "previous command = `y=1`."
> 4. A's index 2 is `y=1`, so it accepts and keeps `x=5` at index 1 while B has `x=7`.
>
> With terms, A rejects `prev=(2, 2)` because its term there is 1. It rejects `prev=(1, 2)` for the same reason, then accepts at `prev_index = 0` and replaces both entries. A command says *what* to do. The (index, term) pair says *which entry* this is, and therefore which history precedes it.

### Retention Anchors

**Decision triggers**

| You see | Follower does |
| --- | --- |
| Older term | reject, change nothing |
| No entry at `prev_index`, or wrong term there | reject, leader backs up |
| Incoming entry already present with the same term | skip |
| Same index, different term | delete from there to the end, append |
| Ready to reply true | persist first |

**Invariant.** Same index and same term mean identical logs through that index.

**How to argue it.** Empty logs satisfy it. Each check anchors the next copy to an already matching prefix.

**Error traps**

- Treating equal length or equal last command as equal history.
- Truncating when there is no conflict.
- Dropping the term check because the previous-entry check exists.
- Assuming that an entry in a log is there for good.
