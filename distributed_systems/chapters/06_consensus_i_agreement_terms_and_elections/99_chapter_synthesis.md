## Chapter 6 Synthesis: Consensus I: Agreement, Terms, and Elections

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    G["Goal: Agreement, Validity, Termination"]
    U["Uncertainty: a silent node may be slow or crashed"]
    F["FLP: deterministic + asynchronous + one possible crash<br/>termination cannot be guaranteed with safety"]
    S["Safety comes from voting rules"]
    L["Progress needs extra help"]

    G --> U --> F
    F --> S
    F --> L

    D["Save term and vote before replying"] --> V["One vote per node per term, even after restart"]
    V --> Q["Winner needs a majority of ALL members"]
    Q --> O["Majorities overlap: at most one leader per term"]
    S --> D

    L --> P["Partial synchrony: delays eventually bounded"]
    L --> R["Randomized election timeouts"]
    R --> T["Leader silence: term + 1, become candidate"]
    P --> T
    T --> Q
    Q -->|"majority reached"| H["Leader sends heartbeats"]
    Q -->|"split or unreachable"| T
    H --> X["Higher term seen: adopt it, step down"]
    X --> O
```

The chapter in one sentence: **voting rules keep you from being wrong, and timing and randomness help you eventually finish.**

### Side-by-Side Discrimination Table

| Confusable pair | First idea: use it when... | Second idea: use it when... | What breaks if you swap them |
| --- | --- | --- | --- |
| **Safety** vs **liveness** | Asking "can something bad happen?" (two different decisions) | Asking "does something good eventually happen?" (someone decides) | You call a stalled election "unsafe", or "fix" a stall by allowing two winners |
| **FLP** vs **no reachable majority** | Explaining why no deterministic asynchronous protocol can *guarantee* termination if a node may crash | Explaining why *this* cluster cannot elect right now (e.g. a 2 + 2 + 1 split) | You blame theory for a broken network, or expect timeouts to create a quorum |
| **Majority overlap** vs **durable storage** | Showing two winning vote sets share a node | Showing that shared node still remembers its vote after a crash | The overlap node forgets and votes twice |
| **Timeout** vs **vote count** | Deciding when to *try* something (start an election) | Deciding whether you *may* act as leader | A slow leader is treated as proof of death, and safety depends on the clock |
| **Term** vs **vote** | Ordering leadership eras and spotting stale messages | Recording whom this node backed *in one term* | Heartbeats appear to free votes, or a new term wrongly keeps the old vote |
| **Higher-term** vs **lower-term message** | Higher: adopt the term, clear the vote, step down, then handle it | Lower: refuse or ignore it; a refusal carries your newer term | A stale node overrides a newer one |
| **One leader per term** vs **one leader at a time** | This is what Raft's election rules guarantee | This is *not* guaranteed | You assume an old leader already knows it was replaced |

### Interleaved Practice Set

Assume crash-stop or crash-restart nodes, no lying (Byzantine) nodes, and empty logs. Full Raft also checks logs before granting a vote.

> [!question] Problem 1: The leader that missed the news  
> Five nodes, A to E, are in term 4 with leader A. The network splits into {A, B} and {C, D, E}. C times out and D and E vote for it.
>
> 1. What term and role does each of A and C have?
> 2. Has a safety rule been broken?
> 3. The network heals, and A's heartbeat reaches D before C's next heartbeat reaches A. What happens?

> [!check]- Answer & Why
>
> 1. C is leader in term 5 with 3 of 5 votes (C, D, E). A still believes it is leader in term 4.
> 2. No. The two leaders are in **different terms**. The guarantee is one leader per term, not one at a time.
> 3. D is in term 5, so it refuses the term 4 heartbeat and replies with term 5. A adopts term 5 and becomes a follower. A does not need to hear from C first.
>
> A could not gather a majority while split, because it could reach only 2 of 5.

> [!question] Problem 2: Three tempting fixes  
> Five nodes must decide `commit` or `abort`. A simple majority vote keeps getting stuck. Which property does each fix break, if any?
>
> 1. "If no majority appears within 2 seconds, decide your own proposal."
> 2. "If stuck, everyone decides `abort`, even if all proposed `commit`."
> 3. "Wait until all five nodes reply."

> [!check]- Answer & Why
>
> 1. **Agreement.** Nodes with different proposals can decide differently. The timeout does not reveal what others did.
> 2. **Validity.** When every proposal is `commit`, deciding `abort` invents a value. Agreement and termination can still hold, which shows why validity is needed.
> 3. **Termination.** One crashed node blocks every correct node forever. It also does not repair a vote that is already split.

> [!question] Problem 3: Who fired first?  
> Five nodes are in term 2. Leader A is dead. B times out at 150 ms and C at 160 ms. Each votes for itself and requests votes. D and E do not time out first.
>
| Request | Reaches D | Reaches E |
| --- | --- | --- |
| B's | 170 ms | 200 ms |
| C's | 190 ms | 165 ms |
>
> Who wins term 3? A teammate then says: "A is dead, so 2 votes out of the 4 live nodes plus a coin toss should settle it."

> [!check]- Answer & Why  
> **Nobody wins.** D receives B's request first and votes B. E receives C's request first and votes C. B and C each have 2 votes, and they refuse each other because each already voted for itself. B fired first, but that does not make it the winner.
>
> The teammate is wrong. The majority is still **3 of 5**, because a silent A cannot be told apart from a slow A. A coin toss run separately by each side could crown both.
>
> The safe path is a later election in term 4 or higher. Randomized timeouts make it likely that one candidate gets a head start. This stall is a liveness delay, not a safety failure. It shows the kind of execution FLP is concerned with, but one split vote is not itself a proof of FLP.

> [!question] Problem 4: The fast reply  
> In term 7, candidates N1 and N2 compete. N3 receives N1's request, **sends** "yes", and then starts saving its term and vote. It crashes before the save finishes. It restarts and receives N2's request. N1 also has N4's vote, and N2 also has N5's.
>
> Trace the result. Would saving only the term before replying fix it?

> [!check]- Answer & Why  
> N1 has N1, N3, N4. N3 has forgotten its vote, so it also votes for N2. N2 has N2, N3, N5. There are **two leaders in term 7**.
>
> The majorities did overlap, at N3, but overlap helps only if N3 remembers.
>
> Saving only the term is not enough. N3 would restart in term 7 with an empty vote and could vote for N2. The term and vote must be saved **together**, durably (including `fsync`), **before** the reply is sent.

### Novel Transfer Challenge

> [!question] The drawbridge with five controllers  
> A harbor drawbridge has five controllers. They elect one "operator" by term-based voting, and only the operator should command the bridge motor. Controllers 1 and 2 sit in the north cabinet, and 3, 4 and 5 sit elsewhere. A vendor proposes:
>
> - **Rule X:** the motor obeys any controller that says it is the operator.
> - **Rule Y:** a controller silent for 3 seconds is removed from the member count.
> - **Rule Z:** each controller saves its term to disk but keeps its vote in memory.
>
> You are the hostile reviewer.
>
> 1. Show a failure caused by each rule.
> 2. Repair the design.
> 3. State what your repaired design still cannot promise.

> [!check]- Answer & Why  
> **1. Failures**
>
> - **Y:** the north cabinet link is cut. Controllers 1 and 2 remove the other three and see a cluster of 2. The other side removes 1 and 2 and sees a cluster of 3. Each side can elect an operator, possibly in the same term, because their majorities no longer need to overlap.
> - **Z:** a controller votes, restarts in the same term with no recorded vote, and votes again. This can produce two operators in one term.
> - **X:** even with correct elections, an old operator that has not heard of the newer term can still move the bridge. It can command "lower" while the new operator commands "raise".
>
> **2. Repairs**
>
> - Keep the member count at 5, so an operator always needs 3 votes.
> - Save the term and vote together, durably, before replying, and before counting a self-vote.
> - Put the term on every motor command. The motor durably records the highest term it has seen and rejects lower ones. A new operator should register its term with the motor before commanding movement.
>
> The motor check applies the "lower term is refused" idea to a device that does not vote.
>
> **3. Remaining limits**
>
> - An operator is not guaranteed within any fixed time. With no connected group of 3, none can be elected.
> - The old operator may still *believe* it is in charge. Until the motor hears the newer term, it may accept the old operator's commands.
> - A lying controller could announce a huge term. These rules do not handle Byzantine behavior.
> - The motor is itself a single point of failure.
