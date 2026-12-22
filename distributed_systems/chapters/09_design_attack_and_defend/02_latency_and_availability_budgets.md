## Latency and Availability Budgets

### Advance Organizer

**Goal.** Given a replica layout, you will estimate two things: how long a write takes to commit, and how many minutes per year writes cannot commit. You will also state the assumptions behind both numbers.

**When this applies.** Use it for leader-based replication where a write commits once a majority of replicas has it on durable storage, as in Raft.

**About the numbers.** Every round-trip time, disk time and failure probability below is invented for practice. None is a measurement of a real provider. The results are only as good as these inputs and the stated assumptions.

**What you need first**

| Prerequisite | One-sentence refresher |
| --- | --- |
| Majorities must overlap | Any two majorities of the same replica set share at least one replica. |
| Counting failure odds | If failures are independent, the chance they all happen is their probabilities multiplied. |
| AppendEntries and log matching | The leader sends entries, and a follower that passes the previous-entry check saves them durably before acknowledging. |
| Falsifiable guarantees | A guarantee must be stated so that a specific observation could prove it false. |

**Words we need**

- A **zone** here means one data centre with its own power and network.
- A **region** is a geographic area containing several zones.
- A **budget** is a limit the design must stay within, such as "commit in at most 10 ms".
- **Unavailability** here is the long-run fraction of time writes cannot commit. A year has 525,600 minutes, so multiply that fraction by 525,600 to get minutes per year.

This is a different measure from availability in CAP, which asks whether every request to a non-failed node gets a response.

**Order of learning.** We need latency first because it only requires sorting numbers. Placement comes next because it decides which failures happen together. Availability comes last because it depends on placement.

> [!question] Entry Prediction  
> A team runs 3 replicas in one zone. Two proposals arrive.
>
> 1. "Add a 4th replica. More copies means writes are more available."
> 2. "Move the 3 replicas to 3 regions. It is only a change of location, so writes stay as fast."
>
> Which proposals are right? Write down a reason for each.

> [!check]- Answer & Why  
> Neither is right.
>
> 1. A majority of 3 is 2, so one failure is tolerated. A majority of 4 is 3, so still only one failure is tolerated. You now have an extra machine that can fail, with no extra tolerance.
> 2. A write waits for replies from other replicas. Moving them farther away makes each reply take longer.
>
> You will put numbers on both below.

### Conceptual Why + Worked Example

#### Part 1: Quorum round-trip latency

Picture a leader that needs signatures from a majority of a committee, including its own. It mails everyone at once. It can proceed when enough signatures are back, so the slowest members do not matter.

Now with replicas. There are 5, spread over three regions. Each durable write (fsync) takes 2 ms.

| Link from the leader in region A | Round trip |
| --- | --- |
| Other replica in region A | 2 ms |
| Each of two replicas in region B | 30 ms |
| One replica in region C | 80 ms |

A follower's finish time is its round trip plus its fsync. The leader's finish time is just its own fsync, which we assume runs while the messages are in flight.

```mermaid
sequenceDiagram
    participant L as Leader A
    participant A2 as Follower A
    participant B1 as Follower B1
    participant B2 as Follower B2
    participant C as Follower C
    Note over L: t=0 ms, send entries and start own fsync
    L->>A2: AppendEntries
    L->>B1: AppendEntries
    L->>B2: AppendEntries
    L->>C: AppendEntries
    Note over L: t=2, own copy durable (1 of 5)
    A2-->>L: t=4, ack (2 of 5)
    B1-->>L: t=32, ack (3 of 5)
    Note over L: t=32, COMMIT
    B2-->>L: t=32, ack
    C-->>L: t=82, ack (commit did not wait)
```

The sorted finish times are 2, 4, **32**, 32, 82. A majority is 3, so the commit happens at the 3rd time: 32 ms.

This is **quorum round-trip latency**. With $N$ replicas and majority size $Q$:

$$
Q = \lfloor N/2 \rfloor + 1 \qquad \text{commit time} = \text{the } Q\text{-th smallest finish time}
$$

($\lfloor\ \rfloor$ means round down.)

Why it works: the leader may not commit with fewer than $Q$ durable copies, and it has no reason to wait for more. We assume the entry is from the leader's current term, as the commit rule requires.

The client sees more than this. Add the round trip between the client and the leader.

Distance has a physical cost. Light in optical fibre travels at roughly 200,000 km per second, so replicas 1,000 km apart cannot complete a round trip in under about 10 ms.

> [!question] Checkpoint 1  
> Five replicas have finish times 2, 3, 9, 40 and 41 ms. What is the commit time? Does making the 41 ms replica twice as fast help?

> [!check]- Answer & Why  
> $Q = 3$, so the commit time is the 3rd value, 9 ms. Speeding the 41 ms replica to 20.5 ms changes nothing, because it is still outside the fastest three.
>
> If you picked 41, reread the committee picture: the leader waits for a majority, not for everyone.

#### Part 2: Failure-domain placement

A **failure domain** is a set of things that can fail from one shared cause. A zone losing power takes down every replica in it.

**Failure-domain placement** is choosing how many replicas go in each domain. Compare two ways to place 5 replicas in 3 zones, where 3 must survive.

| Layout | Lose zone 1 | Lose zone 2 | Lose zone 3 |
| --- | --- | --- | --- |
| 2 + 2 + 1 | 3 left, commits | 3 left, commits | 4 left, commits |
| 3 + 1 + 1 | **2 left, stops** | 4 left, commits | 4 left, commits |

The rule follows from one line of arithmetic. If a domain holds $h$ replicas and fails, $N - h$ remain. We need $N - h \ge Q$, so:

$$
h \le N - Q
$$

For 3 replicas, put at most 1 in each domain. For 5, at most 2.

This also links back to overlapping majorities. Since $N - Q$ is smaller than $Q$, every commit quorum under this rule spans at least two domains. So losing one domain cannot erase every copy of an acknowledged write.

> [!question] Checkpoint 2  
> You have 5 replicas but only 2 zones. Is there a split that keeps writes working after losing either zone?

> [!check]- Answer & Why  
> No. Each zone may hold at most $5 - 3 = 2$ replicas, so two zones hold at most 4. One zone must hold at least 3, and losing it leaves at most 2. You need a third domain.

#### Part 3: Quorum availability estimate

Suppose each machine is down with probability $p = 0.01$. That means it is down 1% of the time over the long run.

First take 3 replicas whose failures are independent. List every case. Cases that cannot happen at the same moment can be **added**.

| Machines down | Which ones | Probability of each | Total | Writes |
| --- | --- | --- | --- | --- |
| 0 | none | $0.99^3$ | 0.970299 | commit |
| 1 | 1, 2 or 3 | $0.01 \times 0.99^2$ | 0.029403 | commit |
| 2 | 12, 13 or 23 | $0.01^2 \times 0.99$ | 0.000297 | stop |
| 3 | 123 | $0.01^3$ | 0.000001 | stop |

Unavailability is the sum of the "stop" rows: $U = 0.000298$, about 157 minutes per year.

For any single-replica failure chance $q$, the same two rows give:

$$
U_3 = 3q^2(1-q) + q^3 = 3q^2 - 2q^3
$$

For 5 replicas, writes stop when 3 or more are down. There are 10 ways to choose which 3 are down (123, 124, 125, 134, 135, 145, 234, 235, 245, 345), and 5 ways to choose which 4.

$$
U_5 = 10q^3(1-q)^2 + 5q^4(1-q) + q^5
$$

With $q = 0.01$, $U_5 \approx 0.00000985$, about 5 minutes per year.

A **quorum availability estimate** is this sum: the probability of every case that leaves fewer than $Q$ replicas working.

**Test the "more replicas" idea with 4.** Writes stop when 2 or more are down. It is easiest to subtract the good cases from 1:

$$
U_4 = 1 - 0.99^4 - 4(0.01)(0.99^3) = 0.000592
$$

That is about 311 minutes per year, roughly **twice as bad as 3 replicas**.

> [!question] Checkpoint 3  
> Three independent replicas each have $q = 0.1$. What is $U_3$?

> [!check]- Answer & Why  
> $3(0.01) - 2(0.001) = 0.028$. Two or more must fail together, so the result is far smaller than 0.1.

#### Part 4: The complete worked budget

**Brief.** An order service needs all of the following:

- No acknowledged order is lost when any one zone fails.
- Commit time at the leader is at most 10 ms, including with one zone down.
- Writes are unavailable at most 60 minutes per year.

**Inputs.** Machine down $p = 0.01$. Zone down $z = 0.001$. Round trips are 0.5 ms within a zone and 2 ms between zones. Fsync takes 2 ms.

**Assumptions**

1. Machines fail independently of one another.
2. Zones fail independently of one another and of machines.
3. A failed zone takes down every replica inside it.
4. All working replicas can reach each other, and clients can reach the leader.
5. There is no other shared cause, including failure of the whole region.
6. Time spent electing a new leader is ignored.

**Candidate A: 3 replicas in one zone.** Losing that zone stops writes, and no replica exists elsewhere. It fails the first requirement.

Its unavailability is "zone down", or "zone up and at least 2 machines down":

$$
U_A = 0.001 + 0.999 \times 0.000298 \approx 0.001298 \quad (\approx 682 \text{ min/year})
$$

**Candidate B: 3 replicas, one per zone.**

- *Latency:* finish times are 2, 4, 4, so commit takes 4 ms. With one zone down they are 2, 4, still 4 ms.
- *One replica's failure chance:* it works only if its machine **and** its zone work, so $q = 1 - (0.99)(0.999) = 0.01099$.
- *Why we may reuse $U_3$:* each zone holds only one replica, so the three replicas still fail independently.
- *Availability:* $U_B = 3q^2 - 2q^3 \approx 0.000360$, about 189 min/year. It exceeds the 60-minute budget.

**Candidate C: 5 replicas placed 2 + 2 + 1.**

*Latency.* With the leader in a two-replica zone, finish times are 2, 2.5, 4, 4, 4. The 3rd is 4 ms. It stays 4 ms after losing any one zone, assuming a lost leader is replaced by one in the other two-replica zone.

*Availability.* Two replicas in one zone are **not** independent. So first split by what the zones do, then count machine failures among the survivors.

| Zone case | Chance of case | Chance writes stop, given the case | Product |
| --- | --- | --- | --- |
| No zone down | $0.999^3$ | 3+ of 5 down: 0.00000985 | 0.0000098 |
| One 2-replica zone down (2 choices) | $2 \times 0.001 \times 0.999^2$ | any of 3 down: $1 - 0.99^3 = 0.0297$ | 0.0000593 |
| The 1-replica zone down | $0.001 \times 0.999^2$ | 2+ of 4 down: 0.000592 | 0.0000006 |
| Two or more zones down | about 0.000003 | 1 (at most 2 replicas remain) | 0.0000030 |

The sum is $U_C \approx 0.0000727$, about **38 minutes per year**.

**Verdict.**

| Layout | Survives any one zone | Commit | Unavailable min/year | Meets brief |
| --- | --- | --- | --- | --- |
| A: 3 in one zone | no | 2.5 ms | 682 | no |
| B: 3 across zones | yes | 4 ms | 189 | no |
| C: 5 as 2+2+1 | yes | 4 ms | 38 | **yes, under assumptions 1–6** |

**Two checks on the misconceptions**

*Five replicas placed 3 + 1 + 1* give about 531 minutes per year with these inputs. That is much worse than 3 replicas spread across zones (189), because one zone failure removes the majority.

*Three replicas in three regions*, with round trips A–B 30, A–C 80 and B–C 90 ms, commit in 32 ms with the leader in A. The same three across zones took 4 ms. If region A fails and B takes over, commit takes 92 ms. Always check latency **after** a failure too.

### Faded Example

**Brief.** A profile service uses 3 replicas, one in each of regions A, B and C. It requires:

- Healthy commit of at most 30 ms.
- Commit of at most 100 ms with one region down.
- At most 500 unavailable minutes per year.

**Inputs.** A–B 20 ms, A–C 70 ms, B–C 80 ms. Fsync 2 ms. Machine down $p = 0.02$. Region down $g = 0.005$. Assumptions 1–4 and 6 apply, with "region" in place of "zone". There is no shared cause beyond the regions.

> [!question] Fill in the blanks
>
> 1. $Q = 2$.
> 2. Leader in A. Finish times: A = 2, B = ____, C = ____. Commit = ____.
> 3. Commit with B down = ____. With A down and the leader in B = ____.
> 4. One replica's failure chance: $q = 1 - (___)(___) = $ ____.
> 5. $U = $ ____, which is ____ minutes per year.
> 6. Which requirements pass?

> [!check]- Answer & Why  
> 2. B = 22, C = 72. Commit = 22 ms, the 2nd smallest, because the leader needs one follower.  
> 3. With B down it is 72 ms. With A down it is 82 ms. The nearest follower is gone, so the next one sets the pace.  
> 4. $q = 1 - (0.98)(0.995) = 0.0249$. A replica works only if both its machine and its region work.  
> 5. $U = 3(0.0249^2) - 2(0.0249^3) \approx 0.00183$, about 961 minutes per year.  
> 6. Both latency requirements pass. Availability fails. Surviving any one region is not enough to meet a minutes-per-year budget.

### Boundary Conditions & Failure Modes

**A missing shared cause can dominate the answer.** Candidate C assumed the region never fails. Suppose instead the region is down with probability 0.0001:

$$
U = 0.0001 + 0.9999 \times 0.0000727 \approx 0.000173 \quad (\approx 91 \text{ min/year})
$$

Candidate C now **misses** the 60-minute budget. All three zones share that region, so adding replicas inside it cannot remove this term.

**Wrongly assuming independence flatters you.** If you treat C's five replicas as independent with $q = 0.01099$, you get about 7 minutes per year instead of 38. The formula $U_5$ ignores that two replicas fail together.

**Running is not the same as reachable.** A network partition can block a quorum while every machine is up. This estimate excludes that through assumption 4.

**Elections take time.** Writes stall between losing a leader and electing a new one. Add that time separately if the budget is tight.

**Real delays vary.** We used one number per link. A real commit can be slower when a needed follower or disk is slow, so measure your own system.

**Reads need their own budget.** A ReadIndex read needs a majority round trip to confirm leadership. A lease-based read avoids that trip but depends on its timing assumption holding.

**Do not buy speed by shrinking the commit quorum.** In the 5-replica diagram, committing after the 2 copies in region A would take 4 ms. But if region A then failed, the other 3 replicas could elect a leader that never saw the write. An acknowledged write would be lost.

**The result is a long-run average.** "38 minutes per year" does not promise that no single year or outage will be longer.

### Exit Check (Unassisted Problem & Transfer)

Attempt both without looking back.

> [!question] Unassisted problem  
> Five replicas are placed 2 + 2 + 1 in regions A, B and C. Round trips are 2 ms within a region, A–B 40 ms, A–C 60 ms and B–C 100 ms. Fsync takes 2 ms. Machine down $p = 0.02$. Region down $g = 0.001$.
>
> 1. With the leader in A, find the healthy commit time.
> 2. A client in region C writes to that leader. What latency does it see?
> 3. Find the worst commit time after losing any one region, choosing the best surviving leader each time.
> 4. Estimate unavailable minutes per year.
> 5. State your assumptions.

> [!check]- Answer & Why
>
> 1. Finish times are 2, 4, 42, 42, 62. With $Q = 3$, commit takes **42 ms**. The nearby follower alone does not make a majority.
> 2. $60 + 42 =$ **102 ms**. The client's trip to the leader is added to the commit time.
> 3. **102 ms**, when region A is lost. With the leader in B, finish times are 2, 4, 102. A leader in C also gives 102. Losing B gives 62 ms, and losing C gives 42 ms.
> 4. About **105 minutes**:
>
| Case | Contribution |
| --- | --- |
| No region down (3+ of 5 machines down) | 0.0000774 |
| A 2-replica region down (any of 3 survivors down) | 0.0001174 |
| The 1-replica region down (2+ of 4 down) | 0.0000023 |
| Two or more regions down | 0.0000030 |
| **Total** | **0.0002001** |
>
> 5. Independent machines. Independent regions. A region failure removes all its replicas. Working replicas and clients can communicate. No other shared cause. Election time ignored.

> [!question] Transfer: a domain that is not a place  
> The team from the problem above updates all five replicas at the same moment. Suppose a bad update has all of them down for a fraction $s = 0.0005$ of the time, independently of the other failures.
>
> What is the new unavailability? Would 7 replicas solve it? What change attacks the cause?

> [!check]- Answer & Why
>
> $$
> U = 0.0005 + 0.9995 \times 0.0002001 \approx 0.0007 \quad (\approx 368 \text{ min/year})
> $$
>
> Seven replicas would not solve it. If all are updated together, they share one failure domain, and $s$ alone costs about 263 minutes per year.
>
> Update one replica at a time and check its health before continuing. This aims to stop one bad update from reaching a majority. It helps only if the check detects the fault before the next replica is updated, so that is a new assumption to state. A fault that appears days later could still hit every replica.

If the unassisted problem went wrong, find the step that failed. For parts 1–3, return to Part 1 and redo Checkpoint 1. For part 4, return to the zone-case table in Part 4.

### Retention Anchors

**Procedure**

1. Draw which replicas sit in which failure domains.
2. Check that no domain holds more than $N - Q$.
3. Sort finish times and take the $Q$-th. Repeat with each domain removed.
4. Add the client's round trip if the budget is measured at the client.
5. Split availability into domain cases, then count machine failures among the survivors.
6. List every independence assumption next to the number.

**Decision triggers**

- "Move replicas farther apart": recompute commit time.
- "Add replicas": check $Q$, placement and shared causes.
- "These failures are independent": ask what power, network, software or settings they share.

**Invariants**

- Commit needs a majority with durable copies, wherever they are.
- A shared cause that removes the majority sets a floor on unavailability.

**Common traps**

- Using the fastest or slowest reply instead of the $Q$-th finish time.
- Applying $U_3$ or $U_5$ when replicas share a domain.
- Checking latency only while everything is healthy.
- Assuming 4 replicas beat 3.
