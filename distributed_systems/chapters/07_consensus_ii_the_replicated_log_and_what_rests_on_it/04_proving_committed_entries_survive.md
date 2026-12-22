## Proving Committed Entries Survive

### Advance Organizer

**Goal.** By the end you can do two things without help:

1. Prove that no later leader can be missing a committed entry.
2. State, separately, what timing Raft needs in order to make progress.

**When you need this.** A reviewer asks, "A client was told the write succeeded. Can any sequence of crashes and delays erase it?" One successful trace cannot answer that. You need an argument that covers every trace.

**Refresher on the three direct prerequisites:**

- **Arguing that it can never happen:** suppose the bad thing does happen, look at the *first* time, and show that this leads to a contradiction.
- **Majorities overlap:** any two groups of 3 out of 5 servers share at least one server, because 3 + 3 is more than 5.
- **Commitment:** a leader commits an entry by counting copies only if the entry is from its own term and is on a majority. Earlier entries are then committed along with it.

**Words used below.** A **log** is a server's numbered list of commands. The position number is the **index**. A **term** is a numbered period with at most one leader, and each entry records the term in which it was created.

**Sources.** The rules, the two properties, the proof outline and the timing figures are checked against the extended Raft paper by Ongaro and Ousterhout (2014). The server traces are constructed examples, so you can check each step against the rules.

> [!question] Entry Prediction  
> Entry `x` is committed on S1, S2 and S3. A later candidate needs 3 votes out of 5, so at least one voter is in {S1, S2, S3}.
>
> Is that enough to conclude that the new leader has `x`? Name anything that could still go wrong.

> [!check]- Answer & Why  
> No. Overlap only says that some voter is one of the servers that once stored `x`. Three gaps remain:
>
> 1. **Order:** did that voter store `x` *before* or *after* it voted?
> 2. **Survival:** did it *still* have `x` when it voted?
> 3. **Transfer:** the voter has `x`, but why must the *candidate* have it? The voter never checks for `x`. It only compares the last entries of the two logs.
>
> The proof consists of closing these three gaps.

### Conceptual Why + Worked Example

#### Part A: one concrete history

Each log is written as the list of entry terms, so `[1, 2x]` means index 1 is from term 1, and index 2 is command `x` from term 2.

| Moment | S1 | S2 | S3 | S4 | S5 |
| --- | --- | --- | --- | --- | --- |
| 1. S1 leads term 2 and commits `x` | [1, 2x] | [1, 2x] | [1, 2x] | [1] | [1] |
| 2. S1 crashes. S3 wins term 3, adds `y`, reaches only S4 | down | [1, 2x] | [1, 2x, 3y] | [1, 2x, 3y] | [1] |
| 3. S3 crashes. Who can lead next? | down | [1, 2x] | down | [1, 2x, 3y] | [1] |

**The voting rule:** compare last terms first, and the higher one is more up-to-date. If the last terms are equal, the longer log is. A voter refuses a candidate that is less up-to-date than itself.

| Candidate | Votes it can get (each campaign uses a new term) | Result |
| --- | --- | --- |
| S5, lacks `x` | only itself, since S2 and S4 refuse | loses |
| S2, has `x` | S2 and S5, since S4 refuses | loses |
| S4, has `x` | S4, S2 and S5 | **wins** |

Notice two things. Having `x` does not guarantee winning (see S2). But every possible winner has `x`.

S4 was not even in the majority that committed `x`. It got `x` because S3 could not send it `y` without first making its earlier entries match. That is **log matching**: if two logs hold an entry with the same index and term, they are identical up to that point.

#### Part B: the property and the rules it rests on

**Leader completeness** is the general statement of what you just saw: an entry committed in some term is present in the log of every leader of a higher term. [cs.bu.edu](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf)

The proof uses only these rules:

| Label | Rule |
| --- | --- |
| R1 | A leader never deletes or overwrites its own entries. It only appends. |
| R2 | A leader needs votes from a majority, and each server votes once per term. |
| R3 | A server rejects messages from older terms. Term, vote and log are on durable storage before it replies. |
| R4 | A follower removes an entry only if it conflicts with the current leader's log. |
| R5 | Log matching. |
| R6 | A voter refuses a candidate whose log is less up-to-date than its own. |

#### Part C: the worked proof

**Claim.** The leader of term T commits entry `e` of term T by counting a majority. Then every leader of a later term holds `e`.

| Step | Statement | Why this step is valid |
| --- | --- | --- |
| 0 | Suppose the claim is false. Let U be the **smallest** later term whose leader lacks `e`. | Choosing the smallest means every leader between T and U holds `e`. |
| 1 | Leader U lacked `e` when it was elected. | R1: it could not have had `e` and then removed it. |
| 2 | Some voter V both stored `e` for leader T and voted for leader U. | Two majorities overlap. |
| 3 | V stored `e` **before** voting in term U. | R3: after moving to term U, V would reject leader T. |
| 4 | V **still** held `e` when it voted. | R4: every leader in between had `e`, so none conflicted with it. |
| 5 | Leader U's log was at least as up-to-date as V's. | R6: V voted yes. |

Step 5 can be true in only two ways.

**Case A: same last term, and U's log is at least as long.** Call that term L. The single leader of term L created both last entries, and by R1 its log kept the earlier one when it added the later one. So by R5, U's log contains V's last entry and everything before it, including `e`. This contradicts step 0. (The paper states this conclusion briefly; I have spelled out the links.)

**Case B: U's last term is higher than V's.** Call U's last term L. V holds `e`, and terms never decrease along a log, so V's last term is at least T. Therefore L is greater than T and less than U. The leader of term L held `e` (step 0), and appended its own entries after it. By R5, U's log matches that leader's log up to U's last entry, so it includes `e`. Again a contradiction.

Both cases fail, so no such U exists. ∎

Entries from older terms that were committed indirectly sit *before* such an `e`. By R5, a leader that holds `e` holds them too.

```mermaid
flowchart TD
  A["Suppose: U is the first later term whose leader lacks e"] --> B["Majorities overlap: voter V"]
  B --> C["V stored e before voting"]
  C --> D["V still held e when voting"]
  D --> E["V voted yes: candidate at least as up-to-date"]
  E --> F["Case A: same last term, not shorter"]
  E --> G["Case B: higher last term"]
  F --> H["Log matching: candidate has e"]
  G --> I["That term's leader had e, then log matching"]
  I --> H
  H --> J["Contradiction: no such U"]
```

> [!question] Checkpoint  
> Why pick the *smallest* bad term U, and not just any bad term? Which steps break otherwise?

> [!check]- Answer & Why  
> Step 4 and Case B both assume that leaders between T and U had `e`. With an arbitrary U, an earlier leader might also lack `e`. It could have removed `e` from V, or created U's last entry without `e` before it. Picking the first violation rules both out.

#### Part D: state machine safety

A **state machine** applies commands in log order. **State machine safety** says that once any server has applied an entry at some index, no server ever applies a different one at that index. [cs.bu.edu](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf)

This is what users care about. Leader completeness is about *leaders' logs*. State machine safety is about *what gets executed*.

**Worked derivation.** Server P applies `a` at index 5, and server Q applies `b` at index 5.

1. Servers apply only committed entries. So each was covered by some leader's majority-counted commit, in terms Tp and Tq.
2. Suppose Tp = Tq. One term has one leader (R2), and by R1 it has only one entry at index 5. So `a` = `b`.
3. Suppose Tp < Tq. By leader completeness, leader Tq holds what was committed in Tp. By R5, that includes `a` at index 5.
4. Q's entry at index 5 comes from leader Tq's log, so `b` = `a`. The case Tp > Tq is the same with the names swapped. ∎

Since all servers apply the same entries in the same order, deterministic state machines reach the same states.

#### Part E: the timing condition for progress

The proofs above say nothing bad happens (**safety**). They do not say anything good ever happens (**liveness**). You saw that FLP rules out a deterministic protocol that guarantees both agreement and termination in a fully asynchronous system with even one crash. Raft therefore relies on timing, plus random timeouts, for progress.

Raft's **timing condition for progress** is:

$$
\text{broadcastTime} \ll \text{electionTimeout} \ll \text{MTBF}
$$

The symbol $\ll$ means "much smaller than".

| Quantity | Meaning |
| --- | --- |
| broadcastTime | Time to send to all servers in parallel and get their replies, including their disk writes |
| electionTimeout | How long a follower waits in silence before campaigning |
| MTBF | Mean time between failures of one server |

The paper's guidance is that broadcast time should be about ten times smaller than the election timeout, and the timeout a few orders of magnitude smaller than MTBF. [cs.bu.edu](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf)

**Worked numbers.** Take broadcastTime = 15 ms, timeouts of 150 to 300 ms, and an assumed MTBF of 90 days.

- 150 / 15 = 10, so heartbeats arrive well before followers give up.
- 90 days is 7,776,000 s. An outage of about 0.3 s per leader failure is roughly 0.3 / 7,776,000 ≈ 0.000004% of that time.

**Now break it.** Every timeout is between 10 and 20 ms, but a request and reply take 30 ms.

1. S2 campaigns in term 3.
2. Before any reply can arrive, S2 times out and starts term 4 (or someone else starts a newer term).
3. The term 3 votes arrive too late to count.
4. This repeats forever. No leader is elected and nothing commits.

Liveness is gone. Safety is intact: terms climb, but R1 to R6 still hold.

**Misconception to drop: "Raft's safety depends on the same timing as its liveness."** Reread steps 0 to 5. None mentions a duration or a clock. The paper makes this a design requirement: timing must not affect correctness, although availability unavoidably depends on it. [cs.bu.edu](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf)

### Faded Example

The leader of term 4, S2, commits `e` at index 5 on {S2, S4, S5}. Later, S1 wins term 6 with votes from {S1, S3, S4}. S4's log is [1, 1, 2, 4, 4e].

Assume any term 5 leader held `e`, and suppose S1 does not.

> [!question] Fill the gaps
>
> 1. The voter in both majorities is ____.
> 2. It stored `e` before voting in term 6 because ____.
> 3. It still had `e` at voting time because ____.
> 4. Its yes vote means S1's last term is either 4 with length at least ____, or greater than ____.
> 5. A reviewer proposes that S1's log is [1, 1, 2, 5]. "S4 would vote for it, so `e` is lost." Refute this.
> 6. Would S4 vote for [1, 1, 2, 2, 2, 2, 2]?

> [!check]- Answer & Why
>
> 1. **S4**, the only server in both sets.
> 2. Once in term 6, it would **reject messages from the term 4 leader** as stale (R3).
> 3. It removes entries only on conflict, and **any term 5 leader held `e`**, so nothing conflicted (R4).
> 4. Length at least **5**, or last term greater than **4**.
> 5. S4 *would* vote for such a log, but the log cannot exist. A term 5 entry is created by the term 5 leader after its existing entries. That leader held `e` at index 5, so its term 5 entries start at index 6 or later, never at index 4. Check whether a log is reachable before using it as a counterexample.
> 6. **No.** It is longer, but its last term 2 is lower than 4. Last term is compared before length.

### Boundary Conditions & Failure Modes

The proof is only as good as its assumptions. Here is a failure when one is broken.

**Trace: replying before the disk write is durable.**

1. `x` is committed on S1, S2 and S3, but S3 replied before calling fsync.
2. S3 loses power and restarts without `x`.
3. S1 crashes.
4. S5, which lacks `x`, gets votes from S3, S4 and itself. It wins.
5. S5 replaces `x` on S2. A command already reported as successful is gone.

Step 4 of the proof ("V still held `e`") was false.

| Broken assumption | What fails |
| --- | --- |
| Term or vote forgotten after a crash | A server can vote twice, so a term can get two leaders |
| Disk destroyed, server rejoins empty under the same identity | Step 4: the overlap voter no longer has `e` |
| Voter compares only log length | Step 5 no longer leads to Case A or B |
| Older-term entry counted as committed by copies alone | The claim's starting condition is not met, and the entry can be overwritten |
| A Byzantine server that lies or votes twice | Overlap may consist of a server that does not follow the rules |

The proof also assumes a fixed set of servers. Changing the set needs its own safety argument.

**Where progress fails even though safety holds:**

- A majority is not up and able to exchange messages.
- Delays or process pauses keep exceeding the election timeout.
- One server can send messages but cannot receive the leader's heartbeats. It keeps campaigning with higher terms, which forces the leader to step down. So a good timing ratio alone is not enough. The paper describes the same disruption caused by servers removed from a cluster. [cs.bu.edu](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf)

**For a hostile reviewer:** what you wrote above is a hand argument. The paper reports a machine-checked proof of the completeness property that still relies on some invariants not checked by machine. It also says nothing about whether a particular implementation follows the rules. [cs.bu.edu](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf)

### Exit Check (Unassisted Problem & Transfer)

Close or scroll past everything above before answering.

> [!question] Problem 1: from a blank page  
> A cluster has 2f+1 servers.  
> (a) Prove that no later leader can lack a committed entry.  
> (b) Separately, state the timing needed for progress, and give one setting where progress fails but safety holds.

> [!check]- Answer & Why  
> **(a)** Your proof needs all of these:
>
> 1. The entry `e` is from term T and was committed by leader T counting at least f+1 copies.
> 2. Suppose U is the first later term whose leader lacks `e`. It lacked `e` at election, because leaders only append.
> 3. Two groups of f+1 out of 2f+1 overlap, giving voter V.
> 4. V stored `e` before voting, because it would reject term T afterwards.
> 5. V still had it, because no intervening leader conflicted with `e`.
> 6. V voted yes, so the candidate was at least as up-to-date.
> 7. Same last term and not shorter: log matching gives the candidate `e`.
> 8. Higher last term: that term's leader had `e` before its own entries, and log matching gives the candidate `e`.
> 9. Contradiction. Older entries follow by log matching.
>
> **(b)** broadcastTime ≪ electionTimeout ≪ MTBF, with a majority up and communicating. Example: a timeout shorter than the round trip means no election completes. Nothing new commits, and nothing committed is lost.
>
> If your proof stops at "majorities overlap, so the leader has it", you skipped steps 4 to 8.

> [!question] Problem 2: transfer to a new design  
> A team runs 5 servers. An entry commits when **2** servers hold it (current-term rule kept). A candidate needs **4** votes. A reviewer says: "2 is not a majority, so committed entries can be lost." Judge safety and liveness.

> [!check]- Answer & Why  
> **Safety holds**, assuming all other rules are unchanged. This answer is derived from the proof above.
>
> - The proof needs each commit group to overlap each vote group: 2 + 4 = 6, which is more than 5.
> - One leader per term needs any two vote groups to overlap: 4 + 4 = 8, which is more than 5.
> - No other step uses the group size, so both properties still follow.
>
> **Liveness is weaker.** An election needs 4 live, connected servers, so only 1 failure is tolerated at election time. A current leader can still commit with one follower, but if it crashes while another server is down, no replacement can be elected.
>
> The reviewer's error is treating "majority" as the requirement. The requirement is **overlap**.

> [!question] Problem 3: transfer to a new deployment  
> A cluster uses election timeouts of 40 to 50 ms. It is moved across regions, where one broadcast now takes 80 ms. An engineer fears data corruption. Predict what happens and propose a fix.

> [!check]- Answer & Why  
> Expect a loss of availability, not corruption. Candidates time out before replies return, so elections do not complete. Committed entries stay protected by the rules, none of which uses timing.
>
> Raise the timeout to roughly ten times the broadcast time, about 800 ms or more, keeping it randomized and far below MTBF. The cost is slower detection of a crashed leader.

### Retention Anchors

**Proof skeleton:** First bad term → Overlap → Before → Still → Up-to-date → Contradiction.

| When you hear | Ask |
| --- | --- |
| "It is on a majority, so it is safe" | Is it from the leader's current term? |
| "Quorums overlap, so we are fine" | Did the shared server store it first, keep it, and force the candidate to have it? |
| "A slow network will lose data" | Which proof step mentions time? |
| "It is safe, so it works" | Can an election finish within the timeout? |

**Invariants**

- Every later leader holds every committed entry.
- No two servers apply different entries at the same index.

**Error traps**

- Comparing log length before last term.
- Offering a counterexample log that the rules could never produce.
- Treating the timing condition as part of the safety proof.
