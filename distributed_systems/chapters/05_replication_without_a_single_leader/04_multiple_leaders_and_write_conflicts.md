## Multiple Leaders and Write Conflicts

### Advance Organizer

**Where this sits.** With a single leader, one machine decides the order of all writes. Leaderless quorums removed that machine. This unit covers a third design: **several leaders, each accepting writes**.

**The problem it solves.** A *datacenter* is a building full of servers. Suppose you have one in the East and one in the West, far apart, with the only leader in the East:

- Every write from a West user must cross to the East and back before it is confirmed.
- If the link between the sites is cut, West users cannot write at all.

Putting a leader in each site fixes both. The price is that no single machine now orders all the writes.

**Three refreshers**

- **Last-write-wins (ch02.it02):** keeping the value with the largest timestamp silently discards the others, even writes already confirmed to a user.
- **Log shipping (ch03.it01):** a leader appends writes to a replication log, and another copy applies them in order, remembering its log position.
- **Failover and split-brain (ch03.it05):** if a new leader takes over while the old one still accepts writes, their histories diverge.

> [!question] Entry Prediction  
> Both sites store Ana's phone number as `000`. Sending a message between sites takes 100 ms. The network is healthy.
>
> - At time 10 ms, East accepts "set phone to `111`".
> - At time 40 ms, West accepts "set phone to `222`".
>
> Each site confirms its own user at once, then sends the write to the other, which applies it on arrival. **What does each site store at time 200 ms?** Write down both values before opening.

> [!check]- Answer & Why  
> **East stores `222` and West stores `111`.** East applied `111` first and `222` second. West applied them in the opposite order. Each site kept whatever arrived last, and "last" differs between sites. Nothing crashed and no message was lost, yet the copies now disagree permanently.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: the concrete trace

**Multi-leader replication** means that more than one replica accepts client writes, and each leader sends its writes to the others. Here the sending is *asynchronous*: a leader confirms (*acknowledges*) the user before the other leader has the write.

```mermaid
sequenceDiagram
    participant A as Ana
    participant E as East leader
    participant W as West leader
    participant B as Ben
    A->>E: t=10 set phone 111
    E-->>A: ok
    B->>W: t=40 set phone 222
    W-->>B: ok
    E->>W: replicate 111
    W->>E: replicate 222
    Note over W: t=110 applies 111, now holds 111
    Note over E: t=140 applies 222, now holds 222
```

The two replication messages **cross in flight**. When West accepted `222`, it had never heard of `111`, and East had never heard of `222`.

#### Step 2: run it

Save this as `two_leaders.py` and run `python3 two_leaders.py`. It tries three policies on the same two writes.

```python
DELAY = 100                                # one-way East<->West time, in ms
OTHER = {"East": "West", "West": "East"}
WRITES = [(10, "East", "111"), (40, "West", "222")]   # (time, user's site, new phone)

def run(policy, home="East"):
    events = []                            # list used as a message queue
    for t, site, value in WRITES:
        if policy == "home" and site != home:
            site, t = home, t + DELAY      # forward the request to the home leader
        events.append((t, site, "client", value, (t, site)))
    db = {"East": ("000", (0, "")), "West": ("000", (0, ""))}
    while events:
        events.sort()                      # earliest event first
        t, site, kind, value, stamp = events.pop(0)
        if policy != "lww" or stamp > db[site][1]:
            db[site] = (value, stamp)      # apply the write
        if kind == "client":               # then ship it to the other leader
            events.append((t + DELAY, OTHER[site], "repl", value, stamp))
    print(f"{policy:8} East={db['East'][0]}  West={db['West'][0]}")

for policy in ["arrival", "lww", "home"]:
    run(policy)
```

Output:

```text
arrival  East=222  West=111
lww      East=222  West=222
home     East=222  West=222
```

| Policy | Copies agree? | What happened to `111` |
| --- | --- | --- |
| Apply in arrival order | No | Survives in West only |
| Last-write-wins | Yes | Discarded, although Ana was told "ok" |
| Home leader in East | Yes | Ordered before `222` in East's log |

The last two rows print the same values but behave differently. With a home leader, East sees both requests in one log. It could run an atomic compare-and-set ("change only if the phone is still `000`") and tell Ben his attempt failed. Under last-write-wins, both users had already been told they succeeded.

#### Step 3: the abstract rule

A **write-write conflict** is two writes such that:

1. they change the **same item**,
2. they were accepted by **different leaders**, and
3. they are **concurrent**: neither happens-before the other.

"Concurrent" does not mean "at the same clock time". It means neither leader had applied the other's write when it accepted its own. (If both writes happen to set the identical value, the conflict is harmless for that value.)

You now have two families of response:

- **Merge after the fact:** let both leaders accept, then apply a rule that produces one final result.
- **Avoid:** arrange that the conflict cannot arise.

#### Step 4: merging after the fact

A merge rule must give **the same answer at every site, whichever write that site saw first**. Otherwise the copies stay different.

> [!question] Faded Example 1: which rules make the sites agree?  
> The concurrent writes are `111` (East) and `222` (West). The first row is worked. Complete the other three: do the sites agree, and what is the cost?
>
| Rule | Sites agree? | Cost |
| --- | --- | --- |
| East always wins | Yes, both hold `111` | West's confirmed write is dropped |
| Keep whichever arrives last | ? | ? |
| Store both, joined in arrival order | ? | ? |
| Store both, sorted by site name | ? | ? |

> [!check]- Answer & Why
>
> - **Arrives last: no.** This is the entry prediction. The result depends on arrival order, which differs per site.
> - **Joined in arrival order: no.** East holds "111, 222" and West holds "222, 111". Keeping all the data does not by itself make copies agree.
> - **Sorted by site name: yes.** Both hold "111, 222" regardless of arrival. The cost is that the phone field now holds two numbers, so the application or a person must still choose one.

A real example of silent merging: Amazon's DynamoDB can copy a table across *Regions* (AWS's word for geographic server locations). In its eventually consistent mode, conflicts are resolved by last writer wins using write timestamps, and they are not recorded in its CloudWatch or CloudTrail logs ([AWS overview](https://docs.aws.amazon.com/prescriptive-guidance/latest/dynamodb-global-tables/overview.html)). [aws.amazon.com](https://docs.aws.amazon.com/prescriptive-guidance/latest/dynamodb-global-tables/overview.html)

#### Step 5: avoidance through a home leader

**Conflict avoidance through a home leader:** give each item one leader, its *home*, and send every write for that item there. Different items can have different homes, so both sites stay busy as leaders. AWS calls this pattern "write to your Region" ([AWS write modes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-global-table-design.prescriptive-guidance.writemodes.html)). [aws.amazon.com](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-global-table-design.prescriptive-guidance.writemodes.html)

**Worked example.** Ana's record has home East. Ben, in the West, edits it:

1. West receives the request at t=40 and looks up the home: East. *Why:* only the home may order writes for this item.
2. West forwards it, and it reaches East at t=140. *Why:* East's log now contains both writes in one order.
3. East applies it and replies. Ben hears "ok" at about t=240. *Cost:* he paid a full round trip between sites.
4. East ships the write to West, which applies `111` then `222` in log order.

If the link is cut, Ben **cannot write** Ana's record. That is the forced choice during a partition: for this item, you gave up CAP availability in the West to prevent the conflict.

#### Step 6: what breaks when the home moves

Homes move: a user relocates, or a site needs maintenance. Ana's address is `A`, home East. An operator switches the home to West at t=30. East stops accepting immediately, and West starts immediately.

```mermaid
sequenceDiagram
    participant U as Ana
    participant E as East
    participant W as West
    U->>E: t=10 set address B
    E-->>U: ok
    E->>W: replicate B, arrives t=110
    Note over E,W: t=30 home switches from East to West
    U->>W: t=50 set address C
    W-->>U: ok
    W->>E: replicate C, arrives t=150
    Note over W: t=110 applies B, now holds B
    Note over E: t=150 applies C, now holds C
```

There was **never more than one home**, yet `B` and `C` are concurrent: West accepted `C` before it had seen `B`.

**Safe handoff, worked.** Say `B` is entry 7 in East's log.

| Step | Action | Why it is needed |
| --- | --- | --- |
| 1 | East stops accepting writes for the record | No new old-home writes can appear |
| 2 | East tells West "my last entry for this record is 7" | West cannot guess what it has not received |
| 3 | West waits until it has applied entry 7 | West's next write now happens-after `B` |
| 4 | West starts accepting, under a new epoch number | Marks the new period of ownership |
| 5 | Requests carrying the old epoch are rejected by the leader and rerouted | A server with an outdated home map cannot sneak a write in |

Writes to the record pause during the handoff. That pause is the price.

AWS's guidance has the same requirement: in this mode, writes to the old Region must be fully propagated before writes start in the new one. Its usual method is to pause and wait; for a healthy Region it suggests ten times the recent maximum replication latency ([AWS evacuation guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-global-table-design.prescriptive-guidance.evacuation.html)). The guide also states that no metric proves with absolute certainty that replication has finished. A timed wait is a good estimate; checking a log position, where your system exposes one, is direct evidence. [aws.amazon.com](https://docs.aws.amazon.com/en_en/amazondynamodb/latest/developerguide/bp-global-table-design.prescriptive-guidance.evacuation.html)[aws.amazon.com](https://docs.aws.amazon.com/en_us/amazondynamodb/latest/developerguide/bp-global-table-design.prescriptive-guidance.evacuation.html)

> [!question] Faded Example 2: East goes silent  
> The link to East is cut. West has applied East's log through entry 6. East had accepted and confirmed entry 7. East holds a time-bounded lease on the record, and the lease has now expired.
>
> Which handoff steps are satisfied, which are not, and what are West's two choices?

> [!check]- Answer & Why
>
> - **Step 1 is satisfied**, provided East honors the lease. A paused process can overrun a lease, so East's storage should also check a fencing token.
> - **Steps 2 and 3 are not.** The lease tells West that East has stopped. It says nothing about what East accepted before stopping.
> - **Choice 1: wait.** No conflict, but the record cannot be written until East returns.
> - **Choice 2: force the move.** Writes resume, but entry 7 collides with West's new writes when the link heals. You then need a merge rule after all.

### First-Principles Mechanism & Misconceptions

#### Why a home leader works

One leader puts its writes into one log, so any two of them are ordered. Two leaders have two logs and no shared order between concurrent entries. There is no "true" order for a system to discover; any winner is a rule you chose.

For one item, avoidance needs **both** of these:

- **Exclusivity:** at any moment, at most one leader accepts writes for the item.
- **Complete handoff:** a new home accepts its first write only after applying every write the old home accepted.

By induction over home periods: writes within one period are ordered by one log. Complete handoff makes the last old write happen-before the first new one. The causal chain therefore links every pair of writes, so no two are concurrent. Step 6 showed that exclusivity alone is not enough.

#### Misconception 1: "Conflicts are too rare to design for"

**Predict:** 10,000 shared records. Each is edited 20 times a day from each site. Replication takes 0.5 s. How many conflicts per day?

**Refute:** an East write conflicts with a West write made within 0.5 s before or after it, a window of 1 s. Assuming edits land evenly at random over 86,400 seconds:

$$
20 \times 20 \times \frac{1}{86400} \approx 0.0046 \text{ conflicting pairs per record per day}
$$

For one record, that is about once in 216 days. Across 10,000 records, it is about **46 per day**.

Now cut the link for 10 minutes. Every East write in that period is concurrent with every West write in it. Each site makes $20 \times 600 / 86400 \approx 0.139$ writes per record, so:

$$
10000 \times 0.139^2 \approx 193 \text{ conflicting pairs in 10 minutes}
$$

[Inference] Real edits tend to cluster (two staff handling the same case, a user retrying from another device), which would usually raise these figures.

Scale makes it worse. In a 1996 analytic model of update-anywhere transactional replication, Gray and colleagues found that ten times the nodes and traffic produces about a thousand times the deadlocks or reconciliations ([paper](https://www.cs.cmu.edu/~natassa/courses/15-721/papers/replicas.pdf)). [cs.cmu.edu](https://www.cs.cmu.edu/~natassa/courses/15-721/papers/replicas.pdf)

**Repair:** do not ask *whether* a conflict will happen. Ask what the system does *when* it does, and how anyone finds out.

#### Misconception 2: "A second leader adds capacity without changing any guarantee"

**Predict:** users send 1,000 writes per second in total. With one leader per site, does each site do half the work?

**Refute the capacity claim.** Each site holds a full copy, so it must apply every write.

| Writes per second at East | One leader (East) | Two leaders |
| --- | --- | --- |
| From clients directly | 1,000 | 500 |
| From replication | 0 | 500 |
| **Total applied** | **1,000** | **1,000** |

West also applies 1,000 per second in both designs. [Inference] Applying a replicated change may be cheaper than handling the original request, but the write load is not halved. What you reliably gain is local confirmation and the ability to keep writing during a partition.

**Refute the guarantee claim.** The username `ana` is unclaimed. East runs compare-and-set "if unclaimed, give it to user 501". West runs the same for user 902. **Both succeed.** Each site can be perfectly serializable while the system as a whole is not. Linearizability is also lost: a West read issued after East confirms a write can still return the old value.

**Repair:** list each guarantee the application relies on, then ask whether two leaders that cannot currently talk could both break it.

#### Real tools do not remove the decision

PostgreSQL can copy changes between servers using *logical replication* (shipping row changes). According to the [PostgreSQL 18 documentation](https://www.postgresql.org/docs/18/logical-replication-conflicts.html), when an update hits a row last changed from a different source, the incoming update is still applied, and detecting this case requires the `track_commit_timestamp` setting. [Inference] In a two-way setup, that arrival-order behavior can leave the copies different, as in the entry prediction. Constraint violations behave differently: replication stops until the problem is dealt with. [postgresql](https://www.postgresql.org/docs/18/logical-replication-conflicts.html)[access.crunchydata.com](https://access.crunchydata.com/documentation/postgresql19/19.0/logical-replication-conflicts.html)

#### Boundary conditions

| Situation | What changes |
| --- | --- |
| A leader waits for the other site before confirming | Sites are no longer independent: writes pay the round trip and may block during a partition |
| Every write creates a new item with a globally unique ID | Those inserts never hit the same item, but rules spanning items can still break |
| Home leader, but the application reads, computes, then writes | Lost updates remain possible; the home still needs atomic compare-and-set or serializable transactions |
| Reads served by the non-home site | They can be stale, so read-your-writes may fail |
| Home site destroyed before shipping its log | Confirmed writes are lost or stranded: the data-loss window still exists |

### Contrasting Cases

| Case | Write-write conflict? | Deciding reason |
| --- | --- | --- |
| East and West set the same phone before hearing each other | **Yes** | Same item, concurrent |
| East deletes a record while West edits it | **Yes** | A delete is a write (recorded as a tombstone) |
| East changes phone, West changes address, stored as **one item** | **Yes** | The unit of replacement is the whole record |
| Same edits, stored as **two items** | No | Different items |
| West applies East's write, then changes it | No | The second happens-after the first |
| Two users write through the **same** leader at once | No (non-example) | One log orders them, though a lost update is still possible |
| East books seat 12A as booking #1, West books it as booking #2 | No, but **the seat is double-sold** | Different items, one shared rule |

The last row is the trap. Choose the home by **what the rule protects**: here the seat, not the booking ID.

Merging field by field is also not automatically safe. Combining East's new street with West's new postcode can produce an address that neither user entered.

| Question | Home leader | Merge after the fact |
| --- | --- | --- |
| Can the conflict occur? | No, if both conditions hold | Yes |
| Far user's write latency | Round trip to the home | Local |
| Link down | Sites away from the home cannot write the item | Both sites can write |
| Item rules (such as compare-and-set) | Checked at the home before confirming | Can be broken before anyone checks |
| Main thing to get right | Moving the home | The merge rule |

### Exit Check (Unassisted Production)

Close everything above. Answer in writing before opening each key.

> [!question] 1. Mechanism recall  
> Define a write-write conflict. Then explain why two writes made 40 minutes apart can conflict, while two made 1 ms apart might not.

> [!check]- Answer & Why  
> Two writes to the same item, accepted by different leaders, with neither happening-before the other. Wall-clock distance is not the test. During a 40-minute partition, neither leader sees the other's write, so they are concurrent. If West applies East's write and then writes 1 ms later, the two are ordered.

> [!question] 2. Discrimination  
> A wiki runs one leader per site. Classify each: (a) Two editors, one per site, save the same page while the link is down. (b) Two editors in different sites create different pages that both claim the same unique web address. Pages are stored by numeric ID.

> [!check]- Answer & Why  
> (a) Write-write conflict: same item, concurrent. (b) Not a write-write conflict, because the items differ, but the uniqueness rule is broken. A merge rule that only compares writes to the same page ID will never notice. Route address claims through one home for that address.

> [!question] 3. Novel transfer: defend against a hostile reviewer  
> Offices in two cities book shared video-call licenses, with at most 5 in use per time slot. A colleague proposes: "Give each booking a home leader at the office that created it. Then we have no conflicts and both offices stay fully available." Attack the proposal, then give a better one.

> [!check]- Answer & Why
>
> - **No write-write conflicts, but the limit is unprotected.** Each office can see 4 licenses in use and add a fifth, giving 6. The rule concerns the time slot, not one booking.
> - **Better:** make the home the time slot, and check the count atomically there.
> - **The cost to admit:** during a partition, the other office cannot book that slot.
> - **Alternative if both must stay available:** give East a fixed 3 licenses and West 2. Each enforces its own share with no cross-site message. The cost is that one office may refuse a booking while the other has spare licenses.

> [!question] 4. Home move under failure  
> A runbook says: "To move a home, disable writes at the old site, wait 5 seconds, enable the new site." Give two conditions under which this produces a conflict, and state a better rule.

> [!check]- Answer & Why
>
> - **Replication lag or a partition longer than 5 seconds:** the new site accepts writes before it has the old ones.
> - **The disable step does not take effect:** the old site is unreachable, or some server still sends it writes with no epoch check, so two sites accept at once.
> - **Better rule:** fence the old home, learn its final log position, and enable the new home only after it has applied that position. If you cannot learn it, either keep the item read-only or knowingly accept a possible conflict and say how it will be merged.

> [!question] 5. Spiral link (ch02.it02 and ch03.it05)  
> East is cut off. An operator forces the home to West **without** stopping East. Users in both sites keep writing, and last-write-wins runs when the link heals. Which earlier failures have you rebuilt?

> [!check]- Answer & Why  
> First, **split-brain**: two nodes each act as the item's leader, and their histories diverge, as in a failover where the old leader never stopped. Second, **silent loss under last-write-wins**: healing keeps one timestamped value and discards other confirmed writes. Clock skew can even make the discarded write the later one in real time. Agreement between copies afterward does not show that nothing was lost.

### Retention Anchors

**Primitives**

- **Multi-leader replication:** several replicas accept writes and ship them to each other.
- **Write-write conflict:** same item, different leaders, concurrent.
- **Home leader:** one item, one writing leader at a time.

**Causal edges**

- Confirm before replicating → local speed → a window for concurrent writes.
- Longer lag or partition → more concurrent pairs.
- One home **plus** complete handoff → one ordered history per item.
- Home unreachable → wait (unavailable) or force the move (conflict risk).
- Rule spanning several items → homing each item separately does not protect it.

**Refuted**

- "Conflicts are rare": rare per record is not rare per system.
- "A second leader is free capacity": every copy still applies every write, and guarantees weaken.
- "Only one home at a time, so no conflicts": the new home must also have the old home's writes.

**Next:** ch05.it05 takes up how stored data can reveal that two writes were concurrent.
