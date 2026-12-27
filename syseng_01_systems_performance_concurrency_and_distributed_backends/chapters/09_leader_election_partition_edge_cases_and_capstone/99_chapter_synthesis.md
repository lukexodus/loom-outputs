## Chapter 9 Synthesis: Leader Election, Partition Edge Cases and Capstone

The chapter answers one question: **how can a group of servers keep its promises when nobody can tell a dead server from a slow or unreachable one?** A *term* is a numbered period of leadership, and a *majority* is more than half of the configured servers. Most of what follows combines those two ideas with data that survives a crash.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Silence past a randomized deadline"] --> B["Suspect the leader, raise the term, save it"]
    B --> C["Ask for votes"]
    C --> D{"Voter check: term not stale, durable vote available, candidate log up to date"}
    D -->|"No"| E["Refuse the vote, still adopt any newer term"]
    D -->|"Majority says yes"| F["Leader for this term"]
    F --> G["Append a no-op in the current term"]
    G --> H["Current-term entry durable on a majority"]
    H --> I["Commit it and everything before it"]
    I --> J["Apply in order, with duplicate checks"]
    J --> K["Reply OK to writes"]
    F --> L["Read arrives: note read_index"]
    I --> L
    L --> M["Confirm leadership with a majority"]
    M --> N["Wait until applied reaches read_index, then answer"]
    J --> N
    B -.->|"Higher term received"| O["Old leader saves term and steps down"]
    P["Bounded queues"] -->|"Full: refuse before append"| F
    Q["Seeded and scripted partition tests"] -.->|"Check invariants"| D
    Q -.->|"Check invariants"| I
    Q -.->|"Check invariants"| N
```

### Side-by-Side Discrimination Table

| Confusable pair | First idea | Second idea | What breaks if you mix them up |
| --- | --- | --- | --- |
| `current_term` vs `voted_for` | Which leadership period this node knows about | Whom this node chose in that period | A restarted node votes twice in one term |
| Stale-term message vs refused candidate | Lower term: reject or drop | Newer term but old log: adopt the term, refuse the vote | You ignore a real new term, or elect a stale leader |
| Timeout vs crash | A reason to suspect and start an election | A fact you cannot get from silence | You assume the old leader has stopped acting |
| Safety vs liveness | No two leaders in one term, no lost commits | A leader is eventually elected | You weaken a safety rule to get progress |
| Quorum overlap vs log test | Guarantees a shared voter | Gives that voter grounds to refuse | The shared voter says yes to a stale candidate |
| Stored on a majority vs committed | Copies exist | Safe under the current-term commit rule | An acknowledged old-term entry is later erased |
| Term check vs previous-entry check | Is the sender's leadership period old? | Do the two logs agree at this point? | Logs silently diverge |
| `commit_index` vs `last_applied` | Highest entry known to be committed | Highest entry actually run on the state machine | A read misses a committed write |
| "I am leader" vs majority confirmation | A local belief, possibly outdated | Evidence gathered after the read arrived | A cut-off leader serves old data |
| Timed out vs failed | The outcome is unknown | The operation is known not to have happened | A retry applies the write twice |
| Seeded testing vs scripted schedule | Explores many orderings | Forces one dangerous ordering | A passing seed hides an unfixed bug |

### Interleaved Practice Set

> [!question] Problem 1: The longest log  
> Five servers are all at term 4. Each pair below is (last log term, last log index).
>
| Server | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| Last pair | (3, 7) | (4, 5) | (4, 6) | (3, 9) | (4, 5) |
>
> C led term 4. It replied OK for the entry at index 5 after B and E stored it durably. C's index 6 exists only on C.
>
> C is now cut off. D times out first and campaigns in term 5. After D's attempt, E times out and campaigns in term 6. All messages among A, B, D and E arrive.
>
> 1. Who wins each election?
> 2. What happens to index 5 and index 6?

> [!check]- Answer & Why  
> **Term 5:** D gets its own vote and A's, so 2 of 5, and loses. B and E have a higher last log term, so they refuse even though D's log is longer. They still save term 5, and refusing does not reset their election timers.
>
> **Term 6:** E gets votes from E, A, B and D, so 4 of 5, and wins. A and D can vote again because this is a new term.
>
> **Index 5** was committed, and E holds it, so it survives.
>
> **Index 6** was never committed and received no OK. E appends its no-op at index 6 in term 6. When C reconnects, it learns the newer term, steps down, and replaces its conflicting index 6.
>
> **Why it matters:** without the log test, D could have collected a majority and erased an acknowledged write.

> [!question] Problem 2: Elections with no crashes  
> A cluster holds an election every few minutes. No server crashes and the network is healthy. Heartbeats go out every 50 ms, and election timeouts are random between 150 and 300 ms. Profiling shows the leader's event loop sometimes blocks for 400 ms in `fsync` (the call that forces data to disk).
>
> Teammates suggest: (a) reply OK before `fsync`, (b) raise the timeout to 5 s, or (c) move `fsync` off the event loop. Which do you choose, and what do you predict before measuring?

> [!check]- Answer & Why  
> Choose **(c)**. A 400 ms block exceeds even the longest timeout of 300 ms, so heartbeats arrive too late and healthy followers start elections.
>
> - (a) breaks the durability promise. A power loss could erase a write the client was told had succeeded.
> - (b) may hide the symptom, but real failures now take far longer to detect, and the loop still blocks.
>
> With (c), every reply that depends on the data (client OK, follower acknowledgment, vote) must still wait for the sync to finish. The queue of pending syncs needs a limit.
>
> **Prediction:** the longest loop handler time falls well below 50 ms, and elections caused by these stalls stop. Write latency during a disk stall does **not** improve, because the disk is still slow. That is the next ceiling.
>
> **Watch for:** heartbeats can now continue while the disk is stuck and no writes progress. Monitor commit progress separately.

> [!question] Problem 3: A new leader and a balance read  
> The term 6 leader committed index 10 (`balance = 50`, previously 80), replied OK, and crashed before followers learned it was committed. The new term 8 leader has index 10 in its log, but its `commit_index` is 9. A client asks for the balance. The leader has just confirmed its leadership with a majority.
>
> May it answer 80? A teammate says, "Index 10 is on three of five servers, so mark it committed." Is that right?

> [!check]- Answer & Why  
> **No to both.** Answering 80 misses a write that was acknowledged before the read began, so the read is not linearizable. Majority confirmation shows who leads now. It does not show that the new leader's commit position is up to date.
>
> Counting copies of a term 6 entry is the old-term commit trap. The leader must instead append a term 8 no-op at index 11 and get it durable on a majority. That commits index 11 **and** index 10.
>
> Then it serves the read: record `read_index`, confirm leadership with a probe sent after the read arrived, wait until `last_applied >= read_index`, and answer 50 (assuming no later write).

> [!question] Problem 4: A thousand green seeds  
> A client's "add 10 credits" request times out, and it retries with a **new** request ID. Your simulator passes 1,000 seeds. The counters show many partitions, but none where the leader committed a write and its reply was lost.
>
> What is the bug, and how do you prove it?

> [!check]- Answer & Why  
> A timeout means **unknown**, not failed. If the first request committed, a retry with a new ID looks like a different operation, and the client gets 20 credits.
>
> The seeds never reached the dangerous ordering, so their passing says nothing about it. Script it:
>
> 1. The leader appends the request, commits it and applies it.
> 2. Drop the reply, then partition that leader.
> 3. Elect a new leader.
> 4. Let the client time out and retry.
> 5. Assert that exactly 10 credits were added.
>
> The test should fail now. Fix it by reusing the same request ID and checking for duplicates during apply. Make sure the duplicate record is part of the replicated state, so every new leader has it. Then remove the check on purpose and confirm the test catches it.

### Novel Transfer Challenge

> [!question] The irrigation pump  
> A five-node cluster stores a watering schedule. Its leader tells a pump controller, which is **not** a cluster member, to "release 100 litres."
>
> The leader commits today's watering command, then freezes for 20 seconds. A new leader is elected and sends the command. The old leader wakes and, still believing it leads, sends it too.
>
> 1. Why don't the cluster's voting rules alone prevent a double watering?
> 2. What should the controller store and check?
> 3. What can still go wrong if the controller crashes?
> 4. What would you test?

> [!check]- Answer & Why  
> **1. The pump is outside the fence.** A higher term stops an old sender only at a receiver that has recorded that term and checks it. A controller that obeys any message will water twice.
>
> **2. Store two things durably:**
>
> - The highest term seen, so that older senders are refused.
> - The IDs of commands already handled. The ID must name the scheduled watering (for example, its log index) and stay the same when a new leader resends it.
>
> The term check, ID check and recording must happen in one critical section. Both checks are needed. The old leader's message might arrive **first**, before the controller has heard of the new term. The ID check then stops the second watering.
>
> **3. A disk write and a physical action cannot happen as one atomic step.**
>
> - Record first, then pump: a crash in between can skip the watering.
> - Pump first, then record: a crash in between can water twice.
>
> A better design uses a target, such as "bring the durable meter reading up to 5,300 litres." After a restart, the controller reads the meter and pumps only the shortfall. The target is fixed once in the committed command, so every resend means the same thing. This depends on a reliable meter.
>
> **4. Test these orderings:**
>
> - Old message before new, and new before old.
> - A lost completion reply followed by a resend.
> - A controller crash before, during and after pumping.
> - A controller restart followed by an old-term message.
>
> Check that the total water released never exceeds the target, apart from any physical overshoot you have explicitly allowed. Also check that an unfinished watering is eventually completed or reported once communication recovers.
>
> **Transferable lesson:** consensus lets the cluster agree on *what* should happen. Anything outside the cluster needs its own fencing and duplicate protection.
