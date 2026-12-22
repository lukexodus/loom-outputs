## Chapter 7 Synthesis: Consensus II: The Replicated Log and What Rests on It

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    AE["AppendEntries checks the previous entry"] --> LM["Log matching: same index and term means same prefix"]
    ER["Election restriction: voters refuse staler logs"] --> LC["Every later leader holds every committed entry"]
    MO["Every two voting majorities overlap"] --> LC
    MC["One-server membership changes"] --> MO
    CR["Count copies only for current-term entries"] --> CM["Entry is committed"]
    CM --> LC
    LM --> LC
    LC --> SMS["No two servers apply different entries at one index"]
    LM --> SMS

    SMS --> SESS["Session table in replicated state"]
    SESS --> ONCE["A retried request takes effect once"]

    SMS --> LOCK["Lock service records one holder"]
    LOCK --> TOK["Token is the log index of the grant"]
    TOK --> FENCE["Resource rejects older tokens"]

    CR --> NOOP["No-op at term start"]
    NOOP --> RI["ReadIndex: confirm with majority, apply, answer"]
    RI --> FRESH["Reads are not stale"]
    DRIFT["Vote promise and bounded clock drift"] --> LEASE["Lease read"]
    LEASE --> FRESH

    CATCH["Non-voting catch-up"] --> LIVE["Cluster keeps making progress"]
    TIME["Elections finish within timeouts"] --> LIVE

    LAB["Fault-injection lab"] -. "tests" .-> SMS
```

### Side-by-Side Discrimination Table

| Confusable pair | First concept: what it is for | Second concept: what it is for | Failure if confused |
| --- | --- | --- | --- |
| **Stored on a majority** vs **committed** | A fact about where copies are | A promise that the entry will never be replaced | An old-term entry is applied, then overwritten |
| **Current term** vs **last log term** | Rejects messages from outdated servers | Judges how up to date a candidate's log is | A server with a high term but a stale log wins |
| **Previous-entry check** vs **election restriction** | Keeps a follower's prefix matching the leader's | Keeps a server missing committed entries from leading | A leader consistently copies an incomplete history |
| **Commit index** vs **applied index** | How far it is safe to apply | How far this server has actually applied | A read misses a write that is committed but not applied |
| **No-op** vs **ReadIndex heartbeat** | Once per term: learn how far the log is committed | Per read or batch of reads: confirm leadership now | A new leader reads too early, or a deposed one answers |
| **ReadIndex** vs **lease read** | Costs a message round, no clock assumption | Saves the round, needs bounded clock drift | Heavy drift lets a lease holder return stale data |
| **Session table** vs **fencing token** | Stops one request from taking effect twice | Stops an older holder after a newer token arrives | Duplicates pass fencing, or stale holders pass deduplication |
| **Lock grant** vs **resource enforcement** | Says who was chosen | Decides which operations are accepted | A paused ex-holder wakes up and writes |
| **Voter** vs **non-voting member** | Counts toward majorities | Receives the log without counting | An empty server becomes necessary for progress |
| **Safety** vs **liveness** | Nothing wrong happens, even when messages are slow | Something eventually happens, given workable timing | Passing safety checks is mistaken for a usable system |

### Interleaved Practice Set

> [!question] Problem 1: The entry on three servers  
> Five servers. Each list shows the **term** of the entry at indexes 1, 2, 3.
>
| Server | Log |
| --- | --- |
| S1 (leader, term 4) | `[1, 2, 4]` |
| S2 | `[1, 2]` |
| S3 | `[1, 2]` |
| S4 | `[1]` |
| S5 | `[1, 3]` |
>
> The entry at index 3 is S1's term-4 no-op, and no follower has it yet.
>
> 1. May S1 mark index 2 committed?
> 2. S1 crashes now. Can S5 win an election in term 5?
> 3. If S5 wins and sends S2 an AppendEntries with `prev_index=1`, `prev_term=1`, and the term-3 entry, what does S2 do?
> 4. Instead, S1 copies index 3 to S2 and S3 before crashing. How do answers 1 and 2 change?

> [!check]- Answer & Why
>
> 1. **No.** Index 2 is on three servers, but it is from term 2 and S1 is in term 4. Copies of an old-term entry are not counted.
> 2. **Yes.** The `(last term, last index)` pairs are S1 `(4,3)`, S2 `(2,2)`, S3 `(2,2)`, S4 `(1,1)`, S5 `(3,2)`. S5 is at least as up to date as S2, S3, S4 and itself, which gives four possible votes.
> 3. **The check passes, then S2 finds a conflict.** S2 has term 1 at index 1. At index 2 it holds term 2 and receives term 3, so it deletes from index 2 onward, appends, persists, and replies success. This is legal because index 2 was never committed.
> 4. **Index 3 is committed, so index 2 is committed with it.** S1, S2 and S3 now have last pair `(4,3)` and refuse S5's `(3,2)`. S5 can get at most two votes: S4 and itself.
>
> **Connection:** the current-term rule works because it raises the last log term on a majority, which the election restriction then uses.

> [!question] Problem 2: The lost reply  
> A five-server bank cluster has leader L1. Client C sends `transfer(50)` with sequence number 7. The entry commits at index 20 and L1 applies it, but the network splits before the reply arrives. L1 is left with one follower. The other three elect L2. C retries at L2, while another client asks L1 for a balance.
>
> 1. Does L2 have index 20?
> 2. L2 appends the retry at index 22. Is money moved twice?
> 3. What must L2 do before trusting its own commit index for reads?
> 4. Can L1 answer the balance query?

> [!check]- Answer & Why
>
> 1. **Yes.** Index 20 was committed, so every winning majority includes a server holding it, and that server refuses candidates with staler logs.
> 2. **No.** When index 22 is applied, every replica sees that C's sequence 7 is already recorded. It returns the saved result and changes no balance. One request may occupy two indexes but has one effect.
> 3. **Commit an entry of its own term**, usually a no-op.
> 4. **It depends on the read method.**
>    - **From memory:** it answers, possibly with stale data, because L2 may have committed newer transfers.
>    - **ReadIndex:** it cannot answer, because it reaches only two of five servers.
>    - **Lease read:** it may answer only while its lease is valid. Under the vote promise and bounded drift, L2 cannot have been elected during that window, so once L2 exists, a correct L1 lease has expired.

> [!question] Problem 3: The worker that woke up  
> Worker A holds a lock with token 33 and has written to storage. A pauses for a long time. Its lease expires and worker B is granted token 41. B reads a file from storage without sending its token. A wakes and writes with token 33. B then writes its result with token 41.
>
> 1. Is A's late write accepted?
> 2. What is damaged?
> 3. What one change to B's steps fixes it?
> 4. B's write times out and B resends it. Does fencing stop a second application?

> [!check]- Answer & Why
>
> 1. **Yes.** Storage has not seen anything higher than 33. The grant of 41 exists in the lock service's log, but the resource does not know about it.
> 2. **A's update is lost.** B computed its result from data read before A's write, then overwrote A.
> 3. **B must present token 41 to storage before reading**, so storage records it. A's later write with 33 is then rejected.
> 4. **No.** Both copies carry token 41, which is not older than 41. B needs a request identity that storage checks, the same idea as the session table.

> [!question] Problem 4: The quick expansion  
> A team grows a cluster from `{A, B, C}` to `{A, B, C, D, E}`. Member lists come from a config file, so servers switch when restarted. C, D and E start with the five-server list while A and B still use the old one. D and E are empty. Entry `x` was committed on A and B only. Their random tests had passed.
>
> 1. Show how `x` can be erased.
> 2. Which proof step breaks?
> 3. Why could the tests pass anyway?
> 4. Give a safe procedure.

> [!check]- Answer & Why
>
> 1. A partition separates `{A, B}` from `{C, D, E}`. C campaigns in a newer term and gets votes from itself, D and E, which is 3 of 5. None of them has `x`. C leads and writes a different entry at that index, while A and B still treat `x` as committed.
> 2. **Overlap.** The old majority `{A, B}` and the new majority `{C, D, E}` share no voter, so the election restriction is never consulted by a holder of `x`.
> 3. The generator probably never combined a membership change, a split along this line, and an election in that window. Passing runs say nothing about events that were not produced.
> 4. Carry configuration changes **through the log**. Add D as a non-voter, let it catch up, then make it a voter. After that change commits, repeat for E. Each step (3 → 4 → 5) keeps neighbouring majorities overlapping.

### Novel Transfer Challenge

> [!question] The harbor crane controller  
> A port runs five replicated servers that order container moves. A physical crane carries them out. The proposed design is:
>
> - **A.** When a server applies a `move` entry, it sends the command to the crane.
> - **B.** The leader keeps a list in memory of request IDs it has already handled.
> - **C.** Operator screens read container positions from the leader's memory.
> - **D.** One "dispatcher" lock is held in the log. The crane obeys whoever says they hold it.
> - **E.** After a leader change, the new leader immediately dispatches every move stored on three or more servers.
>
> Find the flaw in each choice, redesign the system, and state one thing consensus still cannot guarantee.

> [!check]- Answer & Why
>
| Choice | Flaw | Fix |
| --- | --- | --- |
| A | Every replica sends the command, and replay after a restart sends it again | `apply` only records the move as pending; a single dispatcher sends it |
| B | The next leader does not have the list | Put the request ID in the log entry and keep the session table in replicated state |
| C | A deposed leader can show old positions | Use ReadIndex, or a lease with its clock assumption stated |
| D | A paused ex-dispatcher still believes it holds the lock | Send the grant's log index as a token; the crane rejects lower ones |
| E | An old-term entry on a majority may not be committed | Commit a no-op of the new term first, then act only on entries up to the commit index |
>
> **Redesign, in order:**
>
> 1. A client names each move with a session ID and sequence number.
> 2. The entry commits, and replicas record it as pending, once.
> 3. A dispatcher acquires the lock and receives a token.
> 4. It presents the token to the crane **before** reading the crane's state.
> 5. It sends pending moves with the token and the request ID.
> 6. The crane rejects older tokens and remembers which request IDs it has executed.
> 7. Completion is written back through the log.
>
> **What consensus cannot guarantee:** that the physical move happens exactly once. If the crane fails partway through, the log knows what was ordered, not where the container is. The crane must record execution durably and check its sensors, and an uncertain case may need an operator.
>
> **Why "move to bay 7" alone is not enough:** repeating it right away is harmless, but replaying it after a later move would drag the container back. It still needs an identity and ordering.
>
> **Availability boundary:** with three of the five servers unreachable, no new moves are committed and no dispatcher lease is granted or renewed.
