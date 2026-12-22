## Lab: Break Your Own Raft

### Advance Organizer

**Goal.** You will run a small Raft (election plus log replication), attack it with faults, delete one safety rule at a time, and explain the exact damage each rule was preventing.

**Refreshers**

- **Toy unreliable network (ch00.it04):** messages wait in a list, where they can be dropped, duplicated, or delivered out of order, using a seeded random generator so a run can be repeated.
- **Invariants and counterexamples (ch00.it08):** an invariant is a statement that must be true in every state, and a counterexample is a sequence of steps that makes it false.
- **Committed entries survive (ch07.it04):** a committed entry is held by a majority, any later leader needs votes from a majority, and the voter in both groups must block a candidate that lacks the entry.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| Fault-injection schedule | A written list of events you force, in order: cut the network, crash a node, start an election |
| Automated invariant check | Code that watches the whole cluster and stops the run the moment an invariant becomes false |
| Rule removal experiment | Switch off exactly one rule, find a run that goes wrong, then switch the rule back on and replay |

**When this procedure applies:** when you want to know *why* a protocol rule exists, or whether your tests can detect its absence.

### Entry Prediction

> [!question] Predict before reading on  
> You delete Raft's rule "a leader counts copies only for entries from its **own** term". You then run 5,000 random runs of 300 steps each, with drops, duplicates, reordering, partitions, and crashes.
>
> How many runs will report a violation? What would you conclude from that number?

> [!check]- Answer & Why  
> In the version of this lab below, **0 of 5,000**, with 3 nodes and also with 5.
>
> The rule is still necessary: a 22-action schedule shown later breaks safety every time. Random testing only reports on the runs it happened to produce. A bug that needs many particular events in a particular order can be very rare under random choice.

### Conceptual Why + Worked Example

#### The procedure

```mermaid
flowchart TD
    A[Pick one rule and predict what breaks] --> B[Remove only that rule]
    B --> C[Run a schedule]
    C --> D{Checker fires?}
    D -- No --> E[Change the schedule. The rule is NOT shown safe to remove]
    E --> C
    D -- Yes --> F[Replay the same schedule with the rule restored]
    F --> G[Find the message the rule refused and explain why that matters]
```

Removing **one** rule keeps cause and effect clear. Replaying with the rule restored is your control: it shows that this rule blocks this failure.

#### The lab bench

Paste the four blocks below, in order, into `raft_lab.py`. It needs only Python 3. Inside the classes, `s` means "this object" (usually spelled `self`).

**Block 1: node state and the actions a node starts**

```python
import random, sys

RULES = ["persist_vote", "one_vote", "log_check", "prev_check", "current_term"]

class Violation(Exception): pass

class Node:
    def __init__(s, i, sim):
        s.i, s.sim = i, sim
        s.term, s.vote, s.log = 0, None, []   # durable: survives a crash
        s.reset()

    def reset(s):                             # volatile: lost in a crash
        s.role, s.commit, s.votes, s.up = "follower", 0, set(), True
        s.next, s.match = {}, {}

    def last(s):                              # (last term, last index)
        return (s.log[-1][0] if s.log else 0, len(s.log))

    def send(s, dst, *msg):
        s.sim.net.append((s.i, dst, s.term, msg))

    def timeout(s):                           # start an election
        if s.role == "leader": return
        s.term += 1; s.role = "candidate"; s.vote = s.i; s.votes = {s.i}
        for p in s.sim.peers(s.i): s.send(p, "RV", s.last())

    def heartbeat(s):                         # leader sends AppendEntries
        if s.role != "leader": return
        for p in s.sim.peers(s.i): s.append_to(p)

    def append_to(s, p):
        prev = s.next[p] - 1
        prev_term = s.log[prev-1][0] if prev else 0
        s.send(p, "AE", prev, prev_term, s.log[prev:], s.commit)

    def client(s, cmd):
        if s.role == "leader": s.log.append((s.term, cmd))
```

A log entry is a pair `(term, command)`, and log positions start at 1. Message names are short: `RV` is RequestVote, `VR` is the vote reply, `AE` is AppendEntries, and `AR` is its reply.

**Block 2: what a node does when a message arrives**

```python
    def on(s, src, term, msg):
        rules, kind = s.sim.rules, msg[0]
        if term > s.term:                     # higher term: step down
            s.term, s.vote, s.role = term, None, "follower"
        if kind == "RV":
            ok = term == s.term
            if "one_vote" in rules:     ok = ok and s.vote in (None, src)
            if "log_check" in rules:    ok = ok and msg[1] >= s.last()
            if ok: s.vote = src
            s.send(src, "VR", ok)
        elif kind == "VR":
            if s.role == "candidate" and term == s.term and msg[1]:
                s.votes.add(src)
                if len(s.votes) > s.sim.n // 2: s.lead()
        elif kind == "AE":
            _, prev, prev_term, entries, leader_commit = msg
            if term < s.term: return s.send(src, "AR", False, 0)
            s.role = "follower"
            if "prev_check" in rules and prev and (
                    len(s.log) < prev or s.log[prev-1][0] != prev_term):
                return s.send(src, "AR", False, 0)
            for k, e in enumerate(entries):
                idx = prev + k + 1
                if idx <= len(s.log) and s.log[idx-1] != e: del s.log[idx-1:]
                if idx > len(s.log): s.log.append(e)
            s.advance(min(leader_commit, prev + len(entries), len(s.log)))
            s.send(src, "AR", True, prev + len(entries))
        elif kind == "AR":
            if s.role != "leader" or term != s.term: return
            _, ok, upto = msg
            if not ok:                        # back up one entry, retry
                s.next[src] = max(1, s.next[src] - 1); return s.append_to(src)
            s.match[src] = max(s.match[src], upto); s.next[src] = s.match[src] + 1
            for i in range(len(s.log), s.commit, -1):
                copies = 1 + sum(m >= i for m in s.match.values())
                if "current_term" in rules and s.log[i-1][0] != s.term: continue
                if copies > s.sim.n // 2: s.advance(i); break

    def lead(s):
        s.role = "leader"
        s.next = {p: len(s.log) + 1 for p in s.sim.peers(s.i)}
        s.match = {p: 0 for p in s.sim.peers(s.i)}
        s.sim.check_new_leader(s)

    def advance(s, to):
        while s.commit < to:
            s.commit += 1
            s.sim.check_commit(s, s.commit)
```

Each removable rule is one `if` that mentions its name. `persist_vote` appears in Block 4, where restart happens.

| Name in code | Rule |
| --- | --- |
| `persist_vote` | A node's vote survives a crash (ch06.it05: persist before you reply) |
| `one_vote` | At most one vote per term |
| `log_check` | Refuse a candidate whose last (term, index) is behind yours |
| `prev_check` | Accept entries only if your entry just before them has the sender's term |
| `current_term` | A leader counts copies only for entries of its own term |

**Block 3: the automated invariant checks**

```python
class Sim:
    def __init__(s, n=3, without=()):
        assert set(without) <= set(RULES), f"unknown rule in {without}"
        s.n, s.rules = n, set(RULES) - set(without)
        s.net, s.group = [], [0] * n
        s.leaders, s.chosen = {}, {}          # checker's memory, never lost
        s.nodes = [Node(i, s) for i in range(n)]

    def peers(s, i): return [p for p in range(s.n) if p != i]

    # ---- automated invariant checks ----
    def check_new_leader(s, node):
        other = s.leaders.setdefault(node.term, node.i)
        if other != node.i:
            raise Violation(f"ELECTION SAFETY: nodes {other} and {node.i} "
                            f"both lead term {node.term}")
        for i, (entry, when) in s.chosen.items():
            if when < node.term and node.log[i-1:i] != [entry]:
                raise Violation(f"LEADER COMPLETENESS: term-{node.term} leader "
                                f"{node.i} lacks committed index {i} {entry}")

    def check_commit(s, node, i):
        entry = node.log[i-1]
        old = s.chosen.setdefault(i, (entry, node.term))[0]
        if old != entry:
            raise Violation(f"STATE MACHINE SAFETY: index {i} was {old}, "
                            f"node {node.i} commits {entry}")

    def check_logs(s):
        for a in s.nodes:
            for b in s.nodes[a.i+1:]:
                for i in range(min(len(a.log), len(b.log)), 0, -1):
                    if a.log[i-1][0] == b.log[i-1][0]:
                        if a.log[:i] != b.log[:i]:
                            raise Violation(f"LOG MATCHING: nodes {a.i},{b.i} agree on "
                                            f"term at index {i} but differ at or before it")
                        break
```

| Check | Must always be true |
| --- | --- |
| Election safety | No two nodes ever lead the same term |
| Log matching | If two logs have the same term at index `i`, they are identical through `i` |
| Leader completeness | A new leader holds every entry committed in an earlier term |
| State machine safety | No index is ever committed with two different entries |

The checker's `leaders` and `chosen` survive every crash. It sees the whole history, which no single node can.

**Block 4: faults, replay, and random runs**

```python
    # ---- fault-injection vocabulary ----
    def deliver(s, k=0):
        src, dst, term, msg = s.net.pop(k)
        if s.nodes[dst].up and s.group[src] == s.group[dst]:
            s.nodes[dst].on(src, term, msg)
            s.check_logs()

    def step(s, op, *a):
        if op == "partition":
            s.group = [next(g for g, members in enumerate(a) if i in members)
                       for i in range(s.n)]
        elif op == "heal":    s.group = [0] * s.n
        elif op == "crash":   s.nodes[a[0]].up = False
        elif op == "restart":
            node = s.nodes[a[0]]; node.reset()
            if "persist_vote" not in s.rules: node.vote = None
        elif s.nodes[a[0]].up:
            getattr(s.nodes[a[0]], op)(*a[1:])

    def run(s, schedule):
        for num, action in enumerate(schedule, 1):
            s.at = num                        # remembered for the report
            s.step(*action)
            while s.net: s.deliver()          # deliver everything, in order

def replay(schedule, without=(), n=3):
    s = Sim(n, without)
    try:
        s.run(schedule); print("no violation")
    except Violation as v:
        print(f"action {s.at}: {v}")
    for x in s.nodes:
        print(f"  node {x.i}: {x.role:9} term={x.term} commit={x.commit} log={x.log}")

def random_run(seed, without=(), n=3, steps=300):
    r, s, cmd = random.Random(seed), Sim(n, without), 0
    for _ in range(steps):
        x, i = r.random(), r.randrange(n)
        if x < 0.60:
            if s.net: s.deliver(r.randrange(len(s.net)))      # reorder
        elif x < 0.65:
            if s.net: s.net.pop(r.randrange(len(s.net)))      # drop
        elif x < 0.68:
            if s.net: s.net.append(r.choice(s.net))           # duplicate
        elif x < 0.76: s.step("timeout", i)
        elif x < 0.84: cmd += 1; s.step("client", i, f"c{cmd}")
        elif x < 0.90: s.step("heartbeat", i)
        elif x < 0.93: s.step("crash", i)
        elif x < 0.96: s.step("restart", i)
        elif x < 0.98:
            side = [j for j in range(n) if r.random() < 0.5]
            s.step("partition", side, [j for j in range(n) if j not in side])
        else: s.step("heal")

def fuzz(without=(), runs=5000, n=3):
    bad, first = 0, None
    for seed in range(runs):
        try: random_run(seed, without, n)
        except Violation as v:
            bad += 1
            first = first or f"seed {seed}: {v}"
    print(f"removed={list(without) or 'nothing'} n={n}: {bad}/{runs} runs violated",
          "| " + first if first else "")

if __name__ == "__main__":
    rule = sys.argv[1] if len(sys.argv) > 1 else "none"
    n    = int(sys.argv[2]) if len(sys.argv) > 2 else 3
    runs = int(sys.argv[3]) if len(sys.argv) > 3 else 5000
    fuzz(() if rule == "none" else (rule,), runs, n)
```

First run `python3 raft_lab.py none`. With all rules on, it should report 0 violations. This is your **baseline**.

#### Worked experiment: forget the vote

**Rule removed:** `persist_vote`. **Prediction:** a node can vote twice in one term, so two leaders can share a term.

**Design idea:** build a situation where the remembered vote is the *only* thing that would make a node say no.

Put this in `lab.py`, beside `raft_lab.py`:

```python
from raft_lab import *
P = "partition"

A = [(P, [0,1], [2]), ("timeout", 0),
     ("crash", 1), ("restart", 1),
     (P, [1,2], [0]), ("timeout", 2)]

replay(A, without=("persist_vote",))   # keep the trailing comma
replay(A)                              # control: all rules on
```

| Actions | What happens | Why this step is needed |
| --- | --- | --- |
| 1 | Node 2 is cut off | It stays at term 0, so its later election will reuse term 1 |
| 2 | Node 0 wins term 1 with votes from 0 and 1 | Creates the first leader and a vote to forget |
| 3–4 | Node 1 crashes and restarts | It keeps term 1 but loses "I voted for 0" |
| 5 | Nodes 1 and 2 reconnect, node 0 is isolated | The old leader stays leader, unaware |
| 6 | Node 2 starts term 1 and node 1 votes again | Two majorities overlap at node 1, which no longer remembers |

```mermaid
sequenceDiagram
    participant N0 as Node 0
    participant N1 as Node 1
    participant N2 as Node 2
    Note over N2: cut off, still term 0
    N0->>N1: RequestVote term 1
    N1->>N0: granted
    Note over N0: leader of term 1
    Note over N1: crash and restart, vote forgotten
    Note over N0: now cut off
    N2->>N1: RequestVote term 1
    N1->>N2: granted again
    Note over N2: second leader of term 1
```

**Output**

```text
action 6: ELECTION SAFETY: nodes 0 and 2 both lead term 1
  node 0: leader    term=1 commit=0 log=[]
  node 1: follower  term=1 commit=0 log=[]
  node 2: leader    term=1 commit=0 log=[]
no violation
  node 0: leader    term=1 commit=0 log=[]
  node 1: follower  term=1 commit=0 log=[]
  node 2: candidate term=1 commit=0 log=[]
```

**Conclusion.** The control differs at action 6: node 1 remembers its vote and refuses. Persisting the vote is what makes "one vote per term" hold across crashes, and the majority-overlap argument depends on it.

### Faded Example

**Rule removed:** `log_check`. **Target:** elect a leader that lacks a committed entry. Fill in the three blanks.

```python
B = [("timeout", 0),                  # node 0 leads term 1, all connected
     (P, [0,1], [2]),                 # node 2 misses what comes next
     ("client", 0, "x=1"),
     ("heartbeat", 0),                # x=1 committed by nodes 0 and 1
     (P, ____, ____),                 # blank 1 and blank 2
     ("timeout", ____)]               # blank 3
replay(B, without=("log_check",))
```

> [!question] Complete the schedule, then answer two things  
> Which check fires? In the control run, which node refuses, and by comparing which two values?

> [!check]- Answer & Why  
> The blanks are `[1,2]`, `[0]`, and `2`.
>
> Output: `action 6: LEADER COMPLETENESS: term-2 leader 2 lacks committed index 1 (1, 'x=1')`.
>
> - **Why node 2 campaigns:** it is the node that missed `x=1`.
> - **Why nodes 1 and 2 are connected:** node 1 is the only reachable voter that holds the committed entry, so it is the only one able to protect it.
> - **Control run:** node 1 refuses. Node 2's last (term, index) is `(0, 0)`, which is behind node 1's `(1, 1)`. Node 2 remains a candidate.
>
> Node 2 has the newer *term number* (2) but the older *log*. A high term alone does not show that a candidate has the data.

### Boundary Conditions & Failure Modes

#### Misconception: "Thousands of passing random runs prove it correct"

These counts came from running the script above on Python 3.12, with 300 steps per run.

| Rule removed | 3 nodes, violating runs out of 5,000 |
| --- | --- |
| none | 0 |
| `one_vote` | 775 |
| `log_check` | 207 |
| `persist_vote` | 114 |
| `prev_check` | 103 |
| `current_term` | **0** |

With 100,000 runs, removing `current_term` produced 26 violations with 3 nodes and only **1** with 5 nodes. The correct code produced 0 in both sizes.

A rough guide: after 0 failures in $N$ independent runs, the failure rate *under that same generator* is, with about 95% confidence, below $3/N$. For $N = 5000$ that is 0.06%, which still leaves room for a real bug. It also says nothing about events the generator cannot produce.

#### The schedule that random testing missed

This is the situation from Figure 8 of the Raft paper. In the table, `a` means `(1,'a')` and `b` means `(2,'b')`.

```python
F = [("timeout",0),
     (P,[0,1],[2,3,4]), ("client",0,"a"), ("heartbeat",0),
     ("crash",0), (P,[2,3,4],[0,1]), ("timeout",4),
     (P,[4],[0,1,2,3]), ("client",4,"b"), ("heartbeat",4),
     ("crash",4), ("restart",0), (P,[0,1,2],[3,4]),
     ("timeout",0), ("timeout",0), ("heartbeat",0),
     ("crash",0), ("restart",4), ("heal",),
     ("timeout",4), ("timeout",4), ("heartbeat",4)]
replay(F, without=("current_term",), n=5)
replay(F, n=5)
```

| Actions | Effect |
| --- | --- |
| 1–4 | Node 0 leads term 1, and `a` reaches only nodes 0 and 1 |
| 5–7 | Node 0 crashes, and node 4 leads term 2 |
| 8–10 | Node 4 is isolated, so `b` exists only on node 4 |
| 11–15 | Node 4 crashes, node 0 returns and wins term 3 on its second try |
| 16 | `a` is copied to node 2, so it is now on 3 of 5 nodes |
| 17–22 | Node 0 crashes, node 4 returns, and it campaigns twice |

> [!question] At action 16, `a` is on a majority. Is it safe to call it committed?

> [!check]- Answer & Why  
> No. Node 4's last entry has term 2, which beats `a`'s term 1, so nodes 1, 2, and 3 can still vote for it.
>
> - **Rule removed:** node 0 commits `a`. At action 21, node 4 wins term 4 without it, and leader completeness fails.
> - **Rule restored:** `a` is never marked committed. Node 4 may then legally overwrite it with `b`.
>
> Both runs elect node 4. The difference is whether the system had already **promised** that `a` would survive.

#### What this lab cannot see

| Limit | Consequence |
| --- | --- |
| Each message handler runs as one unbreakable step | Crashes *between* a reply and a disk write never happen |
| Only safety is checked | A cluster that never elects a leader still "passes" |
| No new-term no-op entry | Older entries can stay uncommitted until a client writes, and nothing reports it |
| Scripted runs deliver in order | Reordering appears only in random runs, unless you extend `run` |
| Disks are perfect and nodes are honest | Lost or damaged storage and Byzantine faults are not tested |
| No membership changes, client retries, or reads | Those rules are untested |

**Second misconception:** "I removed a rule and nothing failed, so the rule is unnecessary." A silent checker means only that no run you tried exposed it.

A passing run is **evidence about that run**. The argument covering all runs is the induction from ch07.it04, and it applies only to code and fault assumptions that match the proof.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted: break `prev_check`  
> With 3 nodes, write your own schedule that causes a violation when `prev_check` is removed, and passes when it is restored. Before running it, write down:
>
> 1. Which node ends up with a gap in its log, and how.
> 2. Why the leader sends it only the later entries.
> 3. Which check you expect to fire.
>
> Do this before opening the answer.

> [!check]- Answer & Why  
> One working schedule:
>
> 
>
```python
C = [("timeout",0), (P,[0,1],[2]), ("client",0,"a"), ("heartbeat",0),
     ("heal",), ("timeout",1), ("client",1,"b"),
     ("heartbeat",1), ("heartbeat",1)]
replay(C, without=("prev_check",))
replay(C)
```
>
> 1. **The gap:** node 2 is cut off while `a` is committed.
> 2. **Why only later entries:** a *new* leader starts by assuming each follower's log is as long as its own. Node 1 therefore sends `b` as the entry after position 1.
> 3. **The damage:** without the check, node 2 appends `b` at position 1, then reports that it matches through position 2. That report is false. The second heartbeat carries the commit index, and node 2 commits `b` where `a` was committed.
>
> Output: `action 9: STATE MACHINE SAFETY: index 1 was (1, 'a'), node 2 commits (2, 'b')`.
>
> Log matching stays silent here: at the one position both logs share, the terms differ, so that invariant requires nothing. With the rule restored, node 2 rejects, the leader backs up, and it sends both `a` and `b`.
>
> Your schedule may differ. It is correct if it fails only with the rule removed and you can name the message the rule would have rejected.

> [!question] Transfer: a million green runs  
> A teammate's server sends "vote granted" **first** and writes the vote to disk **afterward**. They copy its logic into a harness like this one, where each handler is one unbreakable step, and report 1,000,000 passing random runs. Can those runs detect the bug? What would you change?

> [!check]- Answer & Why  
> **No.** The bug needs a crash after the reply leaves and before the write finishes. The harness can crash a node only between handlers, so that state never occurs. More runs cannot produce an event that is missing from the vocabulary.
>
> Changes to make:
>
> - Keep two copies of the vote: the one in memory and a `saved` one representing disk. `restart` reloads from `saved`.
> - Model the handler as separate steps: send, then save, in the same order as the real server.
> - Add an action such as `crash_before_save`, and let random runs choose it.
> - Reuse schedule A, placing the crash between the two steps. Expect an election safety violation, and confirm that save-then-send passes.
>
> This tests a model of the server. Whether the real write reaches durable storage is a separate question: it needs `fsync`, and testing against power loss, not only process crashes.

### Retention Anchors

**Decision triggers**

- "Our random tests pass" → ask which events the generator *cannot* produce, and how rare the dangerous order is.
- "Why does this rule exist?" → arrange a run where it is the only thing saying no.
- A violation appears → save the seed or schedule, read the **first** failed invariant, and replay with the rule restored.

**Invariants**

- One leader per term.
- Matching term at an index means matching logs up to it.
- Every later leader holds every committed entry.
- One index never gets two committed entries.

**Error traps**

- Treating "stored on a majority" as "committed" for an older term.
- Treating a higher term as proof of a fuller log.
- Removing two rules at once and losing track of the cause.
- Skipping the control run.

**Next Steps:** add `crash_before_save` and confirm it catches the send-first bug. Then continue to ch07.it09, Consensus as a Service: Locks and Configuration.
