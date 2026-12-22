## Winning an Election

### Advance Organizer

**Goal.** By the end you can write the code that decides whether to grant a vote, prove that a term never has two leaders, and predict when an election ends with no winner.

**What you already have:**

- **Arguing that it can never happen:** assume the bad state occurred, then show this forces some node to have broken a rule.
- **Majorities overlap:** any two majorities of the same group share at least one member.
- **FLP:** in a fully asynchronous system where a node may crash, no deterministic consensus protocol can guarantee that it always finishes. It does not stop a protocol from always being safe.
- **Raft terms:** time is divided into numbered terms, and a node that sees a higher term adopts it and becomes a follower.

**When this procedure applies.** A follower has waited too long without hearing from a leader. As you saw in *Slow or Dead?*, it cannot know whether the leader crashed or is only slow. It tries to replace the leader anyway, so the replacement rules must be safe even when the suspicion is wrong.

**Words used here:**

| Term | Plain meaning |
| --- | --- |
| Handler | A function that runs when a message arrives |
| RequestVote exchange | A candidate asks "vote for me in term T", and each node replies with its term and yes or no |
| $N$ and majority | $N$ is the fixed number of cluster members, **including dead or unreachable ones**. A majority is more than $N/2$ |
| Election timeout | How long a node waits, hearing no leader and granting no vote, before it starts an election |
| Split vote | A term in which no candidate collects a majority |

This unit assumes that nodes follow the rules and never forget their term or vote. Its vote handler covers the election rules only. Raft adds one more condition for granting a vote, taught later, so this handler is incomplete for a system that stores data.

> [!question] Entry Prediction  
> Five nodes, A to E. Leader A crashes. B, C, D, and E each have a timer of **exactly** 200 ms, and all four timers started at the same instant.
>
> When a timer fires, the node moves to the next term, votes for itself, and asks the others for votes. Each node gives at most one vote per term. Winning takes 3 votes. Every message takes 10 ms.
>
> Will this produce two leaders, one leader, or none? What happens next?

> [!check]- Answer & Why  
> **None, again and again.** At 200 ms all four become candidates for term 2 and vote for themselves. When the requests arrive, every node has already used its vote, so each candidate has 1 vote.
>
> All four restart their 200 ms timers together and collide again in term 3, then term 4. In this idealized model it never ends.
>
> Removing randomness did **not** produce two leaders. It stopped the cluster from producing any. Keep that distinction in mind.

### Conceptual Why + Worked Example

#### Step 1: Watch a clean election

Leader A (term 1) crashes. The survivors last heard from it at $t = 0$. Each drew a **random** timeout: B = 162 ms, C = 210, D = 251, E = 288. Every message takes 10 ms.

```mermaid
sequenceDiagram
    participant A as A (crashed)
    participant B
    participant C
    participant D
    participant E
    Note over B: t=162 timer fires, term 2, votes for B
    B->>C: RequestVote(term 2, B)
    B->>D: RequestVote(term 2, B)
    B->>E: RequestVote(term 2, B)
    Note over C,E: t=172 each grants and restarts its timer
    C-->>B: term 2, yes
    D-->>B: term 2, yes
    E-->>B: term 2, yes
    Note over B: t=182 counts 3 votes, becomes leader
    B->>C: heartbeat, term 2
    B->>D: heartbeat, term 2
    B->>E: heartbeat, term 2
```

| Time | What happens | Why |
| --- | --- | --- |
| 162 | B moves to term 2, votes for itself, sends requests | A new term gives every node one fresh vote |
| 172 | C, D, E vote for B | Term 2 is new to them, so their votes are unused |
| 172 | C, D, E restart their timers | They have backed someone and should give B time to win |
| 182 | B holds its own vote plus replies, reaching 3 | 3 of 5 is a majority, even though A is dead |
| 192 | Heartbeats arrive | They stop the others from starting elections |

C's original timer would have fired at 210. It did not, because granting the vote at 172 restarted it with a new timeout of at least 150 ms.

#### Step 2: Write the rules

The central rule is **one vote per term**. Each node keeps `term` and `voted_for`. It clears `voted_for` only when its term goes **up**.

```python
def observe_term(node, term):          # run on EVERY message, request or reply
    if term > node["term"]:
        node["term"] = term
        node["voted_for"] = None       # new term, so the vote is unused
        node["role"] = "follower"      # step down

def on_request_vote(node, term, candidate):
    observe_term(node, term)                        # 1. catch up if behind
    if term < node["term"]:                         # 2. refuse an old term
        return node["term"], False
    if node["voted_for"] not in (None, candidate):  # 3. vote already given away
        return node["term"], False
    node["voted_for"] = candidate                   # 4. record the vote
    reset_election_timer(node)                      # 5. give the candidate time
    return node["term"], True
```

The reasons for the less obvious lines:

- **Line 2** replies with the newer term, so an out-of-date candidate learns that it must step down.
- **Line 3** allows the *same* candidate again. If a reply is lost and the request is re-sent, the answer is still yes. This makes a duplicate request harmless.
- **Line 5** runs only when the vote is granted. A refused request should not postpone this node's own election.

The candidate's side is:

```python
def start_election(node):
    node["term"] += 1
    node["role"] = "candidate"
    node["voted_for"] = node["id"]     # the self-vote uses up this term's vote
    node["votes"] = {node["id"]}       # a set counts each voter once
    reset_election_timer(node)         # in case this election fails
    return node["term"], node["id"]    # send this to every other node

def on_vote_reply(node, voter, term, granted):
    observe_term(node, term)
    if node["role"] != "candidate" or term != node["term"]:
        return                         # late reply, or no longer campaigning
    if granted:
        node["votes"].add(voter)
        if len(node["votes"]) > N // 2:
            node["role"] = "leader"    # then send heartbeats at once
```

One more rule: a candidate that receives a heartbeat carrying its **own** term becomes a follower, because someone else has won. It keeps its `voted_for`.

#### Step 3: Prove at most one leader per term

This property is called **election safety**. Start concretely with $N = 5$. Suppose both X and Y became leader in the same term T. Each needed 3 voters. That is 6 grants from 5 nodes, so some node, say C, granted both.

```mermaid
flowchart LR
    A -->|granted| X["X leads term T"]
    B -->|granted| X
    C -->|granted| X
    C -.->|impossible second grant| Y["Y leads term T"]
    D -->|granted| Y
    E -->|granted| Y
```

Now the general argument:

1. X and Y each collected grants from more than $N/2$ distinct nodes.
2. Two such groups must share a node V.
3. Say V granted X first, setting `voted_for = X` while in term T.
4. While V stays in term T, `voted_for` is never cleared, so line 3 refuses Y.
5. Once V moves past term T it never goes back, so line 2 refuses Y's term T request.
6. So V cannot have granted Y unless Y is X. Two different leaders in term T are impossible. ∎

**Look at what the proof never mentions:** clocks, timeouts, delays, or message order.

> **Misconception: "Randomized timeouts are what make elections safe."** Safety comes from one vote per term plus overlapping majorities. Randomness only helps some candidate win.

You can test this. Save the four functions above in `election.py`, add the code below, and run `python3 election.py`. It has **no clocks**, and it delivers messages in random order.

```python
import random
N, IDS = 5, "ABCDE"

def reset_election_timer(node):
    pass                                   # no timers in this experiment

def one_term():
    nodes = {i: {"id": i, "term": 0, "voted_for": None,
                 "role": "follower", "votes": set()} for i in IDS}
    requests = []
    for c in random.sample(IDS, random.randint(1, N)):   # who campaigns
        term, cid = start_election(nodes[c])
        requests += [(peer, term, cid) for peer in IDS if peer != c]
    random.shuffle(requests)
    replies = []
    for peer, term, cid in requests:
        rterm, granted = on_request_vote(nodes[peer], term, cid)
        replies.append((cid, peer, rterm, granted))
    random.shuffle(replies)
    for cid, voter, rterm, granted in replies:
        on_vote_reply(nodes[cid], voter, rterm, granted)
    return sum(n["role"] == "leader" for n in nodes.values())

results = [one_term() for _ in range(10000)]
print("fewest:", min(results), "most:", max(results))
```

You should see `fewest: 0 most: 1`. Now delete the two lines of check 3 and run it again. You should see `fewest: 1 most: 5`. Every campaign now wins, so split votes vanish and safety vanishes with them.

A test like this can expose a bug, but only the proof covers every possible run.

#### Step 4: Predict a split vote

Use this procedure:

1. List when each timer fires.
2. A node campaigns only if its timer fires **before** a request for that term reaches it.
3. Each non-candidate votes for the first request that reaches it.
4. Count each candidate's votes and compare with the majority of $N$.

**Worked split.** A is dead. B fires at 162 and C at 166. B's request has not reached C by 166, so both campaign in term 2. Network delays now differ:

| Voter | B's request arrives | C's request arrives | Votes for |
| --- | --- | --- | --- |
| D | 172 | 176 | B |
| E | 177 | 174 | C |

B has {B, D} and C has {C, E}. Each has 2 of the 3 needed, so **term 2 has no leader**. That breaks no safety rule, since "at most one" includes zero.

Recovery uses fresh random timeouts. C's next one happens to be 180 ms, so it fires at $166 + 180 = 346$, before anyone else's. It starts term 3, everyone's vote is fresh, and C wins.

#### Step 5: See what randomness buys

Suppose timeouts are drawn evenly between 150 and $150 + S$ ms, four nodes are waiting, and each message takes $d = 10$ ms. A rival appears if the second timer fires within $d$ of the first.

For four independent draws, a standard probability result (quoted, not derived here) gives that chance as $1 - (1 - d/S)^4$ when $S \ge d$.

| Spread $S$ | Chance a rival appears | Average wait for the first timer |
| --- | --- | --- |
| 0 ms | 100% | 150 ms |
| 50 ms | about 59% | 160 ms |
| 150 ms | about 24% | 180 ms |
| 500 ms | about 8% | 250 ms |

A rival does not guarantee a split, because one candidate may still reach a majority. A wider spread means fewer collisions but slower detection of a dead leader. Timeouts are redrawn each time, so one unlucky tie is unlikely to repeat.

### Faded Example

#### Part A: The minority that times out first

Five nodes, leader **C** in term 1. A network partition creates {A, B} and {C, D, E}. A and B stop hearing heartbeats. B's timer fires first every time in this trace.

Fill in the blanks before opening the key.

1. B's first election: B's term becomes ___ and `voted_for` becomes ___.
2. A receives the request and replies ___ because ___.
3. B holds ___ votes and needs ___. Result: ___.
4. B's timer fires again, and B ___.
5. After five failed elections, B's term is ___.
6. The partition heals. B starts its sixth election and C receives the request. C does ___.
7. Did any term ever have two leaders? ___

> [!check]- Answer & Why
>
> 1. Term **2**, voted for **B**. Starting an election opens a new term and uses the self-vote.
> 2. **Yes**, because the term is new to A and its vote is unused.
> 3. **2** votes, needs **3**. **No leader.** The majority is counted over all 5 members, not the 2 that B can reach.
> 4. Starts another election in a higher term.
> 5. **6**, one increase per election on top of the original 1.
> 6. C sees term 7, adopts it, **steps down**, and grants its vote under this handler. If D or E also grants, B wins term 7.
> 7. **No.** C led term 1, and B can lead only term 7.
>
> Timing out first gives a node a head start, not extra votes. The returning node can still force a healthy leader out. That costs availability but does not break election safety.

> **Misconception: "A minority partition can elect a leader if it times out first."** It cannot, however early or often it tries.

#### Part B: Complete the proof for $N = 7$

Suppose X and Y both lead term T. Each needed at least ___ votes. Together that is ___ grants from only 7 nodes, so ___. That node could not grant both because ___.

> [!check]- Answer & Why  
> Each needed **4** votes, giving **8** grants from 7 nodes, so **at least one node granted both**. It could not, because `voted_for` holds one name for the whole of term T, and after moving to a higher term the node refuses term T requests.
>
> Overlap guarantees that a shared voter **exists**. One vote per term makes that voter **say no** to the second candidate. The proof needs both.

### Boundary Conditions & Failure Modes

#### "One leader per term" is not "one leader at a time"

An old leader cut off in a minority may still believe it leads term 1 while the majority has a leader in term 2. The proof allows this because the terms differ. The old leader steps down only when it sees the higher term. Its belief alone is therefore no proof that it is still the current leader.

#### When the guarantees weaken or break

| Situation | Election safety | Will a leader emerge? |
| --- | --- | --- |
| No group of connected, live nodes forms a majority | Holds | No |
| Delays keep reordering requests unluckily | Holds | Possibly not for a long time, and with no fixed deadline |
| A node restarts having forgotten term or vote | **Can break**, since it may vote twice | Possibly |
| A Byzantine node grants two votes in one term | **Can break** | Possibly |
| Candidates count a majority of *reachable* nodes | **Breaks**, since groups need not overlap | Yes, possibly several |

Randomized timeouts make an eventual winner very likely once the network behaves reasonably for long enough. They do not evade FLP with a guaranteed finishing time.

#### A subtle bug: clearing the vote too often

Suppose a programmer sets `voted_for = None` whenever a heartbeat arrives, even in the same term.

1. In term 2, B and E both campaign. C and D vote for B. A votes for E.
2. B has {B, C, D} and wins.
3. C receives B's heartbeat and wrongly clears its vote.
4. E's delayed request for term 2 now reaches C, which grants it.
5. E has {E, A, C} and also wins term 2.

Step 4 of the proof is exactly what this bug destroys.

### Exit Check (Unassisted Problem & Transfer)

Work all of these without scrolling up.

> [!question] Problem 1: Write it from blank  
> Write `on_request_vote(node, term, candidate)`. It returns the node's term and a yes or no. Include the handling of a newer term.

> [!check]- Answer & Why
>
> 
>
```python
def on_request_vote(node, term, candidate):
    if term > node["term"]:
        node["term"] = term
        node["voted_for"] = None
        node["role"] = "follower"
    if term < node["term"]:
        return node["term"], False
    if node["voted_for"] not in (None, candidate):
        return node["term"], False
    node["voted_for"] = candidate
    reset_election_timer(node)
    return node["term"], True
```
>
> Check yours for four things:
>
> - A newer term is adopted **before** the vote is judged, or you may refuse using last term's vote.
> - The vote is cleared **only** when the term rises.
> - A repeat from the same candidate gets yes.
> - The vote is recorded before you return yes.

> [!question] Problem 2: Predict the election  
> Five nodes, A dead, survivors in term 1. Timers fire at B = 150, D = 153, E = 157, C = 290 ms. Every message takes 10 ms.
>
> (a) Who leads term 2?  
> (b) What changes if E's timer fires at 165 instead?

> [!check]- Answer & Why  
> **(a) Nobody.** B's requests arrive at 160. D and E fire before then, so both campaign. C is the only node with a free vote, and B reaches it first. The counts are B = 2, D = 1, E = 1. A later timeout starts term 3.
>
> **(b) B wins.** B's request reaches E at 160, before E's timer fires. E votes for B and restarts its timer. B then has {B, C, E}, which is 3. D still campaigns but has only its own vote.

> [!question] Problem 3: Prove it  
> For any cluster size $N$, prove that no term has two leaders. Then say which assumption about timing you used.

> [!check]- Answer & Why  
> Assume X and Y are different leaders of term T. Each received grants from more than $N/2$ distinct members, so the two voter sets share a node V. V's term never decreases, and V clears its vote only when the term rises. So in term T it can grant only one candidate, and afterwards it refuses term T. Therefore V cannot have granted both, which is a contradiction.
>
> **No timing assumption was used.** If your proof said that one candidate would time out first, it argued for likely progress, not for safety.

> [!question] Transfer: Review a proposal  
> A colleague says: "Split votes annoy our users. Let each node cast **two** votes per term, for different candidates. To stay safe, require 4 of 5 votes to win."
>
> Is it safe? Would requiring 5 of 5 fix it?

> [!check]- Answer & Why  
> **Unsafe at either threshold.** B and C campaign in term 2. Each self-vote uses one of that node's two votes. B gives its second vote to C, and C gives its second to B. A, D, and E grant both. B and C each collect **5 of 5** and both become leader.
>
> The voter sets overlap completely, but overlap is useless if shared voters may say yes twice. To reduce split votes safely, keep one vote per term and widen the timeout spread. That changes how often elections collide, not whether they are safe.

### Retention Anchors

**Decision triggers**

- A message carries a higher term: adopt it, clear the vote, step down, then handle the message.
- A vote request arrives: check the term first, then whether the vote is free or already belongs to this candidate.
- Predicting an election: find who fires before hearing a rival, assign each free vote to the first arrival, then count against $N$.

**Invariants**

- A node's term never decreases.
- A node grants its vote to at most one candidate per term.
- A winner holds votes from a majority of **all** members.
- Therefore each term has at most one leader.

**Common traps**

| Trap | Correction |
| --- | --- |
| "Random timeouts make it safe" | Voting rules give safety. Randomness helps progress |
| "Whoever times out first wins" | A candidate still needs a majority |
| "A dead node shrinks the majority" | $N$ stays the same |
| "A heartbeat frees my vote" | Only a higher term frees it |
| "One leader per term means one at a time" | A leader from an older term may not know it was replaced |
