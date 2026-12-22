## Changing Membership Safely

### Advance Organizer

**Where you are.** You can elect a leader, replicate a log, decide when an entry is committed, and serve reads safely. All of that assumed a fixed list of servers. This unit removes that assumption.

**Two refreshers.**

- **Majorities overlap (ch00.it10):** two majorities of the *same* list of servers always share at least one server.
- **Committed entries survive (ch07.it04):** a candidate needs votes from a majority, and at least one of those voters holds each committed entry and refuses any candidate whose log is less up to date.

**Why we need these first.** Both proofs depend on the words *same list*. You also need the election rules from Winning an Election (ch06.it04): one vote per term, and a majority wins.

**New words.**

- A **voter** is a server whose vote and acknowledgement count toward a majority.
- The **configuration** is the list of voters.
- Two groups are **disjoint** if they share no member.

**The problem.** You must add or replace servers while the cluster keeps running, and the servers cannot all learn the new list at the same instant.

> [!question] Entry Prediction  
> Servers S1, S2, S3 form a cluster. You add S4 and S5 by updating each server's configuration file, one machine at a time. Every server runs correct Raft. Can this produce two leaders **in the same term**?
>
> (A) No, one vote per term prevents it. (B) Only if a server loses its disk. (C) Yes.
>
> Commit to an answer and a one-sentence reason.

> [!check]- Answer & Why  
> **(C).** One vote per term stops a *single server* from voting twice. It only stops two winners if the two winning groups must share a server. Servers holding different lists can form groups that share nobody, as the trace below shows.

### Concrete-to-Abstract Model

#### The grounded case

S1 leads in term 4. Entry 8, `balance=50`, is stored on S1 and S2. That is 2 of 3, so it is **committed**. S3 is slow and its log ends at entry 7.

The rollout reaches S3 first. S4 and S5 boot with empty logs and the new list. Then the network splits into {S1, S2} and {S3, S4, S5}.

| Event in term 5 | Who is asked | Votes received | Needed | Result |
| --- | --- | --- | --- | --- |
| S2 times out, holding the **old** list | S1, S2, S3 | S1, S2 | 2 of 3 | S2 leads |
| S3 times out, holding the **new** list | S1 to S5 | S3, S4, S5 | 3 of 5 | S3 leads |

S4 and S5 have empty logs, so they accept S3 as up to date enough. S3 does not have entry 8. It can now commit a *different* command at position 8 using S3, S4, S5.

```mermaid
graph TB
  subgraph OLD["Old list: majority is 2 of 3"]
    S1["S1: has entry 8"]
    S2["S2: has entry 8, leader of term 5"]
  end
  subgraph NEW["New list: majority is 3 of 5"]
    S3["S3: lacks entry 8, leader of term 5"]
    S4["S4: empty"]
    S5["S5: empty"]
  end
  OLD -. "no shared voter" .- NEW
```

This is the **disjoint-majorities hazard**: two configurations are in use at once, and a majority of one shares no server with a majority of the other.

It breaks two **safety properties** (things that must never happen): two leaders in one term, and two different committed entries at one position.

#### The invariant

> Whenever two configurations can both be making decisions, every majority of one must share a server with every majority of the other.

#### The fix: change one server at a time

The **one-server-at-a-time change** means each new configuration adds *or* removes exactly one voter.

Why does this work? Go from $n$ voters to $n+1$. A majority is $\lfloor n/2 \rfloor + 1$, where $\lfloor\ \rfloor$ means "round down". Add the two majority sizes:

$$
\left(\left\lfloor \tfrac{n}{2} \right\rfloor + 1\right) + \left(\left\lfloor \tfrac{n+1}{2} \right\rfloor + 1\right) = n + 2
$$

Only $n+1$ different servers exist across both lists. Picking $n+2$ seats from $n+1$ servers forces at least one server into both groups. Removing a server is the same pair of lists in the other order.

> [!question] Checkpoint  
> Use the two majority sizes to test 3 → 4 and 3 → 5. Which one can produce disjoint majorities?

> [!check]- Answer & Why  
> **3 → 4:** $2 + 3 = 5$ seats, but only 4 servers, so the groups must overlap.
>
> **3 → 5:** $2 + 3 = 5$ seats and 5 servers, so the groups can fit side by side with no overlap. That is exactly {S1, S2} and {S3, S4, S5}.

#### The second idea: catch up before voting

A **non-voting member** receives the leader's log but is not counted in any majority and does not start elections. Some systems call it a learner. **Non-voting catch-up** means copying the log to a new server in this role, then making it a voter. The purpose is to give the new server a full copy of the log without delaying new commits. [danniel1205.github.io](https://danniel1205.github.io/tech-notes/general-knowledge-base/distributed-consensus/deep-dive-config-change.html)[csail.mit.edu](https://pdos.csail.mit.edu/6.824/papers/raft2-faq.txt)

#### The safe sequence

The configuration is itself stored as a log entry, called a **configuration entry**. A server uses the newest configuration in its log, committed or not, for counting votes and commitment. If that entry is later replaced by a new leader, the server goes back to the previous configuration. [groups.google.com](https://groups.google.com/g/raft-dev/c/t4xj6dJTP6E/m/d2D9LrWRza8J)

```mermaid
flowchart TD
  A["Leader commits a no-op in its OWN term"] --> B["Previous configuration entry is committed"]
  B --> C["Adding? Copy log to newcomer as non-voter"]
  C --> D["Append configuration entry that differs by one server"]
  D --> E["Commit it using a majority of the NEW list"]
  E --> F["Only now start the next change"]
  F --> B
```

A **no-op** is a log entry that carries no command. The first box looks unnecessary. The second worked example shows why it is required.

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: grow from 3 to 5

| Step | Action | Voters / majority | Why |
| --- | --- | --- | --- |
| 0 | Leader S1 confirms its own no-op is committed | 3 / 2 | Settles its authority before any change |
| 1 | Copy the log to S4 as a non-voter | 3 / 2 | An unfinished S4 cannot delay commits |
| 2 | Append {S1, S2, S3, S4} | 4 / 3 | Differs by one, so majorities overlap |
| 3 | Wait until that entry is committed | 4 / 3 | Never stack a second change on an unsettled one |
| 4 | Copy the log to S5 as a non-voter | 4 / 3 | Same reason as step 1 |
| 5 | Append {S1, S2, S3, S4, S5} and commit it | 5 / 3 | Differs by one again |

The cluster tolerates one crash through step 4 and two crashes after step 5.

**When is a newcomer caught up?** Copying takes time, and new writes keep arriving. So the leader copies in rounds, where each round sends what the leader has when that round starts. After a fixed number of rounds, it promotes the newcomer only if the last round was shorter than an election timeout. [danniel1205.github.io](https://danniel1205.github.io/tech-notes/general-knowledge-base/distributed-consensus/deep-dive-config-change.html)

Assume 6,000,000 entries, a copy rate of 20,000 per second, 2,000 new writes per second, and a 0.5 s election timeout.

| Round | Entries to copy | Time | New entries meanwhile |
| --- | --- | --- | --- |
| 1 | 6,000,000 | 300 s | 600,000 |
| 2 | 600,000 | 30 s | 60,000 |
| 3 | 60,000 | 3 s | 6,000 |
| 4 | 6,000 | 0.3 s | 600 |

Round 4 is under 0.5 s, so the remaining gap is small and S4 can be promoted.

> [!question] Faded step: finish the calculation  
> Same election timeout, but new writes now arrive at 25,000 per second. How long is round 2, what happens to later rounds, and what should the leader do?

> [!check]- Answer & Why  
> Round 1 still takes 300 s, during which $300 \times 25{,}000 = 7{,}500{,}000$ entries arrive. Round 2 takes $7{,}500{,}000 / 20{,}000 = 375$ s.
>
> Each round is $1.25$ times longer than the last, so the newcomer never catches up. The leader should **abort** the change. The old configuration keeps working because S4 never became a voter. This is a failure of **liveness** (the change never finishes), while safety is intact.

#### Worked example 2: why the own-term no-op matters

One-at-a-time overlap compares a new list with the list before it. A leader change can create **two different successors** of the same list. The author of Raft reported this bug in the single-server method described in his dissertation. [groups.google.com](https://groups.google.com/g/raft-dev/c/t4xj6dJTP6E/m/d2D9LrWRza8J)

Start: voters {S1, S2, S3, S4}, leader S1 in term 1. Below, `1:x` means "entry `x` created in term 1". Here we **omit** the own-term rule for any new leader.

| Step | S1 | S2 | S3 | S4 | S5 |
| --- | --- | --- | --- | --- | --- |
| a. S1 catches up S5, appends D (adds S5), and is cut off with S5 | `1:noop, 1:D` | `1:noop` | `1:noop` | `1:noop` | `1:noop, 1:D` |
| b. S2 wins term 2 (votes S2, S3, S4) and at once appends E (removes S1) | same | `1:noop, 2:E` | `1:noop, 2:E` | `1:noop` | same |

- **c.** E lists {S2, S3, S4}, so S2 and S3 are a majority. **E is committed.**
- **d.** S1 reaches S4 and S5 again and campaigns in term 3 using D. It needs 3 of 5 and gets S1, S5, and S4. S4 agrees because S1's last entry has the same term as S4's and a higher position.
- **e.** S1 replicates its log. S2 and S3 replace E with D. **A committed entry is erased.**

```mermaid
graph TD
  C["C: S1 S2 S3 S4"] -->|"term 1 adds S5"| D["D: S1 S2 S3 S4 S5"]
  C -->|"term 2 removes S1"| E["E: S2 S3 S4"]
  D -. "majority S1 S4 S5 misses majority S2 S3" .- E
```

D overlaps with C, and E overlaps with C, but **D and E need not overlap with each other**.

> [!question] Faded step: apply the fix  
> Now S2 must commit `2:noop` under list C **before** appending E. Which servers must store it? What happens when S1 campaigns in term 3?

> [!check]- Answer & Why  
> C has 4 voters, so 3 must store `2:noop`: here S2, S3, and S4.
>
> S1's last entry is from term 1. S2, S3, and S4 now end in term 2, so all three refuse. S1 gets only S1 and S5, which is 2 of 5, and loses.
>
> The no-op forces a majority of the *shared parent list* to hold newer history. That shuts out the abandoned configuration D before E is created. It is the same no-op you used for reads, now doing a second job.

#### Faded practice: replace a healthy server

> [!question] Plan the change  
> Voters are {S1, S2, S3}. S3 is healthy but must be retired and replaced by S4. S1 is leader and has committed its own no-op. Fill the blanks, and say why your order is better than the reverse.
>
> 1. S4 joins as ______.
> 2. Append configuration ______ and wait for ______.
> 3. Append configuration ______ and wait for ______.

> [!check]- Answer & Why
>
> 1. A **non-voting member**, until caught up.
> 2. **{S1, S2, S3, S4}**, and wait for commit by 3 of 4.
> 3. **{S1, S2, S4}**, and wait for commit by 2 of 3.
>
> **Why add first:** every stage still tolerates one crash. Removing first creates {S1, S2}, where the majority is 2 of 2, so a single crash stops all writes. Both orders satisfy overlap, but they differ in availability.

#### Misconception repair

**"Changing members is just a configuration file rollout."** A rollout guarantees that servers temporarily hold different lists. In the first trace, that alone produced two leaders in one term. The list decides what "majority" means, so changes to it must be ordered through the log, under the rules above.

**"An empty new server can vote immediately with no risk."** Add empty S4 directly to {S1, S2, S3}. The majority rises from 2 to 3. Now S3 crashes. Commits need S1, S2, **and S4**, but S4 cannot acknowledge a new entry until it holds everything before it. With the numbers above, writes stall for at least 300 s. Before the change, the same crash would not have stopped writes.

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Explain the cause  
> "Each change adds only one server, so overlap is guaranteed." What is missing from this argument?

> [!check]- Answer & Why  
> It guarantees overlap only between a configuration and its **immediate predecessor**. After a leader change, two competing successors of one parent can have disjoint majorities. A new leader must first commit an entry in its own term under its current list, so that a majority rejects candidates still holding the abandoned successor.

> [!question] 2. Defend against a reviewer  
> A design swaps server C for server D in one step: {A, B, C} → {A, B, D}. The reviewer says, "Three voters before and after, majority 2 both times. It is safe." Give a counterexample and a repair.

> [!check]- Answer & Why  
> **Counterexample:** {A, C} is a majority of the old list and {B, D} is a majority of the new list. They share nobody. If A and C hold the old list while B and D hold the new one, each group can elect a leader.
>
> **Why the size argument fails:** the swap is *two* changes, one removal and one addition. Equal majority sizes say nothing about shared members.
>
> **Repair:** catch up D as a non-voter, commit {A, B, C, D}, then commit {A, B, D}.

> [!question] 3. New situation  
> In {S1, S2, S3}, S2 and S3 are permanently destroyed. An operator says, "Use a membership change to remove them." Will it work?

> [!check]- Answer & Why  
> **No.** A membership change is a log operation run by a leader. S1 alone is 1 of 3, so it cannot win an election. If it was already leader, removing S2 gives {S1, S3}, which needs 2 and still includes a dead server, so the entry cannot commit.
>
> Ordinary membership change must happen **while a majority is still working**. Forcing S1 to act alone steps outside Raft's safety guarantee, because S1 might lack committed entries.

### Retention Anchors

**Core primitives**

- **Disjoint-majorities hazard:** two lists in use, two majorities with no shared voter.
- **One-server-at-a-time change:** neighbouring lists always have overlapping majorities.
- **Non-voting catch-up:** copy first, count the vote later.

**Causal edges**

- Different lists → disjoint majorities possible → two leaders or erased commits.
- Empty voter → larger majority that depends on it → one crash can stall writes.
- Own-term commit → abandoned configurations cannot win elections.

**Boundary conditions**

- One at a time is **sufficient, not necessary**. Some bigger jumps, such as 4 → 6, still overlap (3 + 4 seats, 6 servers). The rule removes the need to check case by case.
- The original Raft paper presents a different method, joint consensus, which this bug does not affect. It passes through a stage that requires majorities of both old and new lists. [groups.google.com](https://groups.google.com/g/RAFT-dev/c/t4xj6dJTP6E)
- A leader that removes itself should step down only after the new configuration is committed. [danniel1205.github.io](https://danniel1205.github.io/tech-notes/general-knowledge-base/distributed-consensus/deep-dive-config-change.html)
- A removed server may stop hearing heartbeats and start disruptive elections. One defense is to refuse vote requests that arrive soon after hearing from the leader. [csail.mit.edu](https://pdos.csail.mit.edu/6.824/papers/raft2-faq.txt)
- Message delay affects whether a change **finishes**. The safety argument does not depend on clocks.

**Next:** in the lab, you will try to break your own Raft. The two traces here are good attacks to reproduce.
