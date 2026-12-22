## Persist Before You Reply

### Advance Organizer

**Goal.** You will build a trace in which one restart produces two leaders in the same term, then repair the code that allowed it.

**Two refreshers**

- **ch00.it02, What a Crash Erases:** a crash wipes process memory, and data is only guaranteed to survive power loss once it has reached durable storage, forced there with `fsync`.
- **ch06.it04, Winning an Election:** a candidate raises its term, votes for itself and sends `RequestVote`, and it leads that term if a majority votes for it, with each node voting at most once per term.

**Two ideas introduced here**

- **Persistent term and vote:** a node keeps its current term, and whom it voted for in that term, on durable storage, so a restart brings them back.
- **Persist-before-reply ordering:** the node finishes saving *before* sending any message that depends on what it saved.

**When this applies:** whenever a node can crash, come back under the same name, and keep taking part.

> [!question] Entry Prediction  
> Three nodes are S1, S2 and S3. S2 votes for S1 in term 1, keeping the vote only in a variable. S2 then restarts within one second. A delayed `RequestVote` for term 1 from S3 arrives. What does S2 answer, and does the quick restart help?

> [!check]- Answer & Why  
> S2 answers **yes**. It has no record of its earlier vote, so from its point of view this is the first request it has seen. A quick restart does not help, because the problem is what S2 *forgot*, not how long it was away. A fast return can even make things worse, since S2 is back in time to receive the delayed message.

### Conceptual Why

Why can there be at most one leader per term? Argue by contradiction.

1. Suppose S1 and S3 both lead term 1.
2. Each needed a majority, which is 2 of the 3 nodes.
3. Any two majorities share at least one node.
4. That shared node said yes to both S1 and S3 in term 1.
5. "One vote per term" forbids this.

Step 5 carries a hidden assumption: the node **remembers** its first vote. The rule has to hold over the node's whole life, including before and after a restart. A variable only lasts as long as one run of the process.

### Worked Example

#### Step 1: Build the failing trace

All three nodes start at term 0 with no vote. The link between S1 and S3 is cut. Messages from S3 to S2 are slow.

```mermaid
sequenceDiagram
    participant S1
    participant S2
    participant S3
    Note over S1,S3: S1 and S3 time out, start term 1, and vote for themselves
    S1->>S2: RequestVote term 1
    S2->>S1: yes, vote held only in memory
    Note over S1: 2 of 3 votes, leader of term 1
    Note over S2: crashes and restarts at term 0 with no vote
    S3->>S2: RequestVote term 1, delayed until now
    S2->>S3: yes
    Note over S3: 2 of 3 votes, also leader of term 1
```

S1 has no reason to step down, because it never hears of a higher term. The result is **split-brain**: two nodes both acting as leader, with messages stamped with the same term. The term number can no longer tell them apart.

No node lied and no code line computed a wrong value. One node simply forgot a promise.

#### Step 2: Try the tempting fix

A teammate proposes: "Send the reply first so elections stay fast, and save on the very next line."

```python
send_reply(granted=True)        # S1 can now count this vote
save(term, voted_for)           # a crash before this finishes loses the vote
```

Replay the trace with S2 crashing between these two lines. The reply is already on its way, so S1 becomes leader. The disk still says term 0, so S2 restarts and votes for S3. **The same two leaders appear.**

This refutes the belief that saving just after replying is good enough. A small gap makes the failure rarer, but still possible. The gap also lasts as long as the `fsync`, which can be milliseconds.

#### Step 3: Reverse the order and check every crash point

| Order | Power fails | Disk after restart | Did "yes" leave? | Safe? |
| --- | --- | --- | --- | --- |
| Save, then reply | before the save completes | old value or new vote | no | **Yes:** nothing was promised |
| Save, then reply | after save, before reply | new vote | no | **Yes:** S1 may miss a vote |
| Save, then reply | after reply | new vote | yes | **Yes:** promise remembered |
| Reply, then save | after reply, before save | old value | yes | **No** |

In the second row, S1 hears nothing and may send its request again. S2 sees that it already voted **for S1** and says yes again. This is the idea from ch01.it03, Retries Without Double Effects: record the decision durably, and a retry gets the same answer without a second effect.

#### Step 4: Write the durable save

A second mistaken belief hides here: "`write()` returned, so it is saved." At that point the data may still sit in the operating system's memory. That survives a process crash, but not a power loss.

```python
import json, os

def save(term, voted_for):                 # both values go in one record
    with open("vote.tmp", "w") as f:       # keep the old good file intact for now
        json.dump({"term": term, "voted_for": voted_for}, f)
        f.flush()                          # Python's buffer -> operating system
        os.fsync(f.fileno())               # operating system's memory -> disk
    os.replace("vote.tmp", "vote.json")    # swap old for new in one step
    folder = os.open(".", os.O_RDONLY)
    os.fsync(folder)                       # make the swap itself survive power loss
    os.close(folder)

def load():                                # run at every startup
    if not os.path.exists("vote.json"):
        return 0, None                     # a node that has never saved anything
    with open("vote.json") as f:
        s = json.load(f)
    return s["term"], s["voted_for"]
```

`os.replace` is **atomic**: after a crash, the name `vote.json` refers to the whole old file or the whole new one, never half of each. The folder `fsync` applies to Linux and similar systems.

#### Step 5: Fix the handler

```python
def on_request_vote(node, cand, cand_term):
    if cand_term < node["term"]:
        return node["term"], False          # old term: say no, nothing changed
    changed = False
    if cand_term > node["term"]:            # newer term: step down, fresh vote
        node["term"], node["voted_for"] = cand_term, None
        node["role"] = "follower"
        changed = True
    if node["voted_for"] is None:           # not yet promised in this term
        node["voted_for"] = cand
        changed = True
    granted = node["voted_for"] == cand     # a retry from the same candidate: yes
    if changed:
        save(node["term"], node["voted_for"])   # 1. durable first
    return node["term"], granted                # 2. returning sends the reply
```

Assume the node handles one message at a time.

#### Step 6: Run the experiment

This script models "disk" and "memory" as two dictionaries. You can save it as `sim.py` and run `python3 sim.py`.

```python
def restart(node):
    node["mem"] = dict(node["disk"])          # memory is rebuilt from disk only

def on_request_vote(node, cand, term, order, crash_after=None):
    mem = node["mem"]
    if term < mem["term"]:
        return False
    if term > mem["term"]:
        mem["term"], mem["voted_for"] = term, None
    granted = mem["voted_for"] in (None, cand)
    if granted:
        mem["voted_for"] = cand
    candidate_got_yes = False
    for step in order:                        # run the steps in this order
        if step == "save":
            node["disk"] = dict(mem)
        elif step == "send":
            candidate_got_yes = granted
        if step == crash_after:               # power fails right after this step
            restart(node)
            break
    return candidate_got_yes

def run(label, order, crash_after):
    s2 = {"disk": {"term": 0, "voted_for": None}}
    restart(s2)
    leaders = []
    if on_request_vote(s2, "S1", 1, order, crash_after):
        leaders.append("S1")                  # own vote + S2 = 2 of 3
    if on_request_vote(s2, "S3", 1, order):
        leaders.append("S3")
    print(f"{label:36} leaders in term 1: {leaders}")

run("never save, crash after send", ["send"], "send")
run("send then save, crash after send", ["send", "save"], "send")
run("save then send, crash after save", ["save", "send"], "save")
run("save then send, crash after send", ["save", "send"], "send")
```

Output:

```plaintext
never save, crash after send         leaders in term 1: ['S1', 'S3']
send then save, crash after send     leaders in term 1: ['S1', 'S3']
save then send, crash after save     leaders in term 1: []
save then send, crash after send     leaders in term 1: ['S1']
```

The third line has **no** leader. That is acceptable: the nodes time out and try term 2. Persisting protects safety (never two leaders in a term). It does not promise that every term gets a leader.

### Faded Example

The team fixed the voting handler. They left the candidate code alone, reasoning: "My vote for myself is not a reply to anyone, so it need not be saved."

```python
def start_election(node):
    node["role"] = "candidate"
    node["term"] += 1
    node["voted_for"] = node["id"]
    # (A) ______________________
    # (B) ______________________
```

> [!question] Fill the gaps  
> **Part 1.** Complete the failing trace for the code with no save.
>
> 1. S1 starts term 1, votes for itself in memory only, and sends `RequestVote`.
> 2. S2 saves its vote and says yes. S1 leads term 1.
> 3. S1 crashes and restarts. Its term and vote are now ______.
> 4. A delayed `RequestVote(term 1)` from S3 arrives at S1. S1 answers ______ because ______.
> 5. S3 now has ______ votes, so ______.
>
> **Part 2.** Fill lines (A) and (B).

> [!check]- Answer & Why  
> **Part 1**  
> 3. Term 0, no vote.  
> 4. **Yes**, because term 1 is newer than 0 and S1 remembers no vote.  
> 5. **2 of 3** (S3 and S1), so S3 leads term 1 after S1 already led it.
>
> **Part 2**
>
> 
>
```python
save(node["term"], node["voted_for"])   # (A)
send_request_vote_to_all(node)          # (B)
```
>
> **Why:** a vote for yourself is still a vote, and it counts toward a majority. The request also tells others your term.
>
> The two leaders here need not be alive as leaders at the same moment. "At most one leader per term" covers the whole history. Messages S1 sent while leading may still be in flight, carrying the same term as S3's.
>
> A fine point for a sharp reviewer: what safety strictly needs is that the self-vote is durable before it is *counted*. Saving before sending is the simple order that guarantees this, however replies are processed.

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| Nodes that crash **never** return (crash-stop) | Memory alone cannot cause a double vote | Persistence matters for crash-recovery |
| Disk wiped or replaced | `load()` treats the node as new, so it can vote twice | Do not let it rejoin as if nothing happened; this needs a separate procedure |
| `fsync` raises an error | Memory is ahead of disk, and a retry could get an unsaved "yes" | Stop the process; do not catch the error and continue |
| Storage claims "done" before data is durable | Correct code still loses votes on power loss | Use storage that honors flush requests |
| A node learns a newer term from any message, without voting | Forgetting it moves the node's term backward | Save it before acting on it or replying |
| Byzantine node (lies on purpose) | It can vote twice whatever its disk says | Outside this protocol's fault model |

**Why term and vote go in one record.** Suppose they are two files. Disk holds term 1, vote S1, and that yes was sent. A term 2 request arrives, and the code clears the vote file first, then crashes before writing the term file. The disk now says term 1 with no vote. The term 1 promise has been erased.

> [!question] Check: the impatient retry  
> A node handles messages on two threads at once. Thread 1 has set `voted_for = "S1"` in memory and is still inside `save`. S1's repeated request reaches thread 2. What can go wrong even though `save` comes before `return` in the code?

> [!check]- Answer & Why  
> Thread 2 sees `voted_for == "S1"`, finds nothing to change, and replies yes at once. That reveals a vote that is **not yet on disk**. If power fails now, S1 has the vote and S2 forgets it.
>
> Line order inside one handler is not enough when handlers interleave. Make checking, changing and saving one unit that other handlers cannot enter, for example by processing one vote message at a time.

### Exit Check (Unassisted Problem & Transfer)

Work all three before opening any answer.

> [!question] Problem 1: five nodes  
> Nodes A, B, C, D and E all have term 6 saved. A and E both start term 7 and save their self-votes correctly. The voting handler replies first and saves second.
>
> Write a trace with **exactly one crash** that yields two leaders in term 7. Name the node that must crash and why. Then show where your trace fails once the handler is fixed.

> [!check]- Answer & Why
>
> 1. A's requests reach B and C. Its requests to D and E are lost.
> 2. B and C reply yes. C loses power after replying and before saving.
> 3. A has A, B and C, which is 3 of 5, so A leads term 7.
> 4. C restarts with term 6 on disk.
> 5. E's request reaches D, which says yes. E's delayed request reaches C. Term 7 is newer than 6, so C says yes.
> 6. E has E, D and C, which is 3 of 5, so E also leads term 7.
>
> **Why C:** it is the only node in both majorities, {A, B, C} and {C, D, E}. Forgetting by the one shared node is enough.
>
> **With the fix:** C saves "term 7, vote A" before replying. After restart it refuses E, so E has only 2 votes. If C had crashed before finishing the save, it would have sent no yes, and A would not have counted it.
>
> A different choice of node names is fine if the crashed node is in both majorities.

> [!question] Problem 2: transfer to a lock service  
> A lock server hands out fencing tokens. Storage rejects any write whose token is **lower** than the highest it has seen. The last saved token is 33.
>
> 
>
```python
def on_lock_request(server, client):
    server["token"] += 1
    reply(client, server["token"])
    save_token(server["token"])
```
>
> Find a trace that defeats fencing, fix the code, and say what a crash does after your fix.

> [!check]- Answer & Why  
> **Trace:** client X asks and receives token 34. The server crashes before saving and restarts with 33. Client Y asks and also receives **34**. Storage sees equal tokens, not a lower one, and accepts writes from both.
>
> **Fix:** call `save_token` before `reply`, and have `save_token` be durable.
>
> **After the fix:** a crash between the two lines leaves 34 saved but never delivered. The next client gets 35. A skipped number is harmless; a repeated number is not.
>
> **Why it is the same bug:** a reply is a promise ("34 is yours alone"). The promise left the machine before the memory of it was safe.
>
> The fix protects token uniqueness. A server that also forgets *who holds the lock* could grant it to Y while X still believes it has it. Y's higher token protects storage once Y has written, but remembering the grant itself needs that record saved too.

> [!question] Problem 3: the hostile reviewer  
> "We call `write()` before replying but skip `fsync` to cut latency. We run five replicas, so replication covers us." Rebut this, and say what the reviewer gets right.

> [!check]- Answer & Why  
> **What is right:** data passed to the operating system survives a crash of the process alone. If that were the only possible fault, skipping `fsync` would not lose the vote.
>
> **What is wrong:** power loss or an operating system crash can erase it. Five replicas do not rescue the promise, because each vote is one node's own memory. As Problem 1 shows, one forgetful node in the overlap is enough.
>
> Tolerating 2 failures out of 5 means up to two nodes may be **silent**. It does not mean a node may come back having **forgotten**.
>
> **Latency:** this save happens when terms and votes change. In a stable cluster elections are rare, so there is little speed to gain on this path. A shared power supply also makes several nodes forgetting at once a realistic, correlated failure.

### Retention Anchors

**Decision trigger.** Before any message leaves, ask: *does it reveal a term, a vote or some other promise? If so, is that already on disk?*

**Invariant.** Whatever a node has told others about its term or vote, its disk already records that or something from a newer term.

**The order:** decide → save durably → send.

**Error traps**

- "I save right after replying." A crash can land in between.
- "`write()` returned." Without `fsync`, power loss can take it.
- "My own vote is not a reply." It still counts toward a majority.
- "Term and vote can be saved separately." A partial update can erase a promise.
- "We have replicas." Replicas cover silence, not one node's forgotten vote.

**One-line trace to rebuild from memory:** vote → reply → crash → forget → vote again → two leaders.
