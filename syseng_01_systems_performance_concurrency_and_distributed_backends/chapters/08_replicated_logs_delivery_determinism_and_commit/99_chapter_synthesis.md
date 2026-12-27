## Chapter 8 Synthesis: Replicated Logs: Delivery, Determinism and Commit

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    PF["Partial failure: silence has many causes"] --> PART["Partition: both sides may act"]
    PF --> UNK["Client outcome is UNKNOWN"]
    UNK --> RETRY["Retry with the same request ID"]
    RETRY --> CMD["Client command with request ID"]
    CMD --> LOG["Leader appends to ordered log"]
    LOG --> LSYNC["Leader syncs, then sends"]
    LSYNC --> CHECK{"Previous entry matches?"}
    CHECK -- "No" --> BACK["Leader moves next_index back"]
    BACK --> CHECK
    CHECK -- "Yes" --> REPAIR["Follower cuts only at a conflict, appends, syncs"]
    REPAIR --> REPLY["Follower reports its durable position"]
    REPLY --> COMMIT["Commit: durable on a majority, term guard holds"]
    PART --> MAJ["Require a majority before OK"]
    MAJ --> COMMIT
    COMMIT --> APPLY["Deterministic apply, in log order"]
    APPLY --> DEDUP["State and dedup table change together"]
    DEDUP --> SNAP["Snapshot keeps both"]
    DEDUP --> ANS["Answer the client"]
    ANS -. "reply lost" .-> UNK
```

**The chapter in one line:** *durable on a majority, then commit, then apply, then answer.* If the answer is lost, the client retries with the same ID.

### Side-by-Side Discrimination Table

An entry climbs a ladder: **appended → durable on one → committed → applied → answered**. Most bugs in this chapter come from skipping a rung.

| Confusable pair | How to tell them apart | What breaks if you swap them |
| --- | --- | --- |
| **Unreachable** vs **crashed** | Silence shows only that no reply reached you in time | A second primary acts while the first is still alive |
| **Transport ACK** vs **application ACK** | The kernel has the bytes vs the program replied after doing what its code does | A lost request is counted as processed |
| **UNKNOWN** vs **rejected** | No answer vs a definite "this attempt was not appended" | A timed-out addition is resent as new and applies twice |
| **At-least-once delivery** vs **deduplication** | Resending gets the command there; the saved ID stops a second effect | Retries without deduplication repeat effects |
| **Durable** vs **committed** | Synced on one machine vs durable on a majority (with the term guard) | A client is told OK for a write held by too few replicas |
| **Committed** vs **applied** | Safe to execute vs already executed here | Reads or replies reflect state that does not exist yet |
| **`next_index`** vs **`match_index`** | A guess about where to send vs proof of what the follower holds | Counting guesses commits entries nobody has |
| **Previous-entry check** vs **conflict scan** | Decides whether to accept the request vs where, if anywhere, to cut | Blind truncation erases good entries |
| **Race-free** vs **deterministic** | No unsafe shared access vs same inputs always give the same result | Correctly locked replicas still diverge |
| **Persistent** vs **volatile** | Cannot be rebuilt safely vs can be rebuilt from disk or peers | You lose history, or sync things you could recompute |

One caution on "rejected": it covers **that attempt only**. An earlier attempt with the same ID may still be unknown.

### Interleaved Practice Set

> [!question] Problem 1: The waiting write  
> A cluster has five replicas with a fixed leader, A. All entries carry the current term. A's log is durable through index 12. The match indexes are B = 12, C = 9, D = 7, E = 7.
>
> Mia sent `ADD 20` with ID `r-88`. It sits at index 10, and her request has timed out.
>
> 1. What is the commit index?
> 2. C's success reply for index 9 arrives a second time. What changes?
> 3. What does Mia know, and what should A do when she retries?
> 4. A and B are now cut off from C, D and E. Can index 10 commit?

> [!check]- Answer & Why
>
> 1. **9.** Sorted durable positions are 12, 12, 9, 7, 7. A majority of five is three, so take the third largest.
> 2. **Nothing.** Progress is tracked per replica identity. A repeated reply is not another copy.
> 3. Her outcome is **UNKNOWN**. She retries with `r-88`. A finds that ID already pending at index 10, so the retry **waits for that entry** and no new one is appended.
> 4. **No.** Only two of five replicas hold it. A keeps it uncommitted and, once its limit on uncommitted writes is reached, rejects new writes. If C reconnects and durably reaches index 10, the third largest becomes 10. A then commits, applies and answers.

> [!question] Problem 2: The replica that disagrees after restart  
> The command `REDEEM` adds 50 points if a promotion has not expired. Apply does this:
>
> 
>
```python
if id not in dedup:
    if local_clock() < promo_expiry:
        balance += 50
    dedup[id] = "done"
```
>
> Snapshots save `balance` and `promo_expiry`, but not `dedup`. Name two independent ways the replicas can end up with different balances.

> [!check]- Answer & Why  
> **Way 1: the clock.** Replicas apply the same entry at different moments, so near the deadline one adds 50 and another does not. Fix: the leader reads the clock **once, before appending**, and stores that value in the command. Apply compares the stored time with `promo_expiry`.
>
> **Way 2: the snapshot.** A replica restored from it has forgotten which IDs ran. Suppose a retry of an old ID is appended again after the snapshot point. Replicas with the table skip it. The restored replica adds 50 again. Fix: put the deduplication table in the snapshot.
>
> Identical logs are not enough. Apply must depend only on logged values and on state that recovery restores completely.

> [!question] Problem 3: Repair, with traps  
> There are three replicas. The leader is fixed for term 3. The follower has leftovers from an earlier term. Entries are written as `index:term`.
>
> 
>
```text
Leader:   1:1  2:1  3:1  4:3  5:3  6:3
Follower: 1:1  2:1  3:1  4:2  5:2
```
>
> The leader starts with `next_index = 7` and moves back one step per rejection.
>
> 1. Which probes are rejected, and which is accepted?
> 2. Before receiving entries 4–6, the follower accepts a heartbeat with `prev_index=3`, `prev_term=1`, no entries and `leader_commit=5`. How far may its commit index go?
> 3. After the repair, a delayed request arrives with `prev_index=3` and only entry `4:3`. What happens to entries 5 and 6?

> [!check]- Answer & Why
>
> 1. `prev_index=6` is rejected because the follower has no entry there. `prev_index=5` and `prev_index=4` are rejected because the terms differ. `prev_index=3` is accepted, so `next_index` went 7 → 6 → 5 → 4. The follower then finds the first conflict at index 4, cuts from there, syncs, appends 4–6, syncs and replies.
> 2. **To 3.** The message verified the log only through index 3. Advancing to 5 would apply the stale term-2 entries.
> 3. **They stay.** Entry 4 already matches, so there is nothing to cut or append. The reply proves a match only through 4, and the leader must keep `match_index = 6` because it never decreases.

> [!question] Problem 4: It passed every `kill -9` test  
> The leader never changes, and its term stays 1 across restarts.
>
> 
>
```text
Leader:   write(entry) → send to followers → fsync
Follower: write(entry) → reply OK → fsync
```
>
> Give one power-loss failure caused by the leader's order and one caused by the follower's order. Why might `kill -9` tests miss both?

> [!check]- Answer & Why  
> **Leader bug.** The leader sends command X at index 8, and a follower saves it. The leader loses power before syncing and restarts with only indexes 1–7. It then puts a different command, Y, at index 8 with term 1. The follower sees a matching index and term, keeps X and reports success. The replicas now differ, and the previous-entry check cannot detect it.
>
> **Follower bug.** With one follower down, the other replies before syncing. The leader counts two of three, commits and answers the client. The follower then loses power and the entry vanishes. Only one durable copy exists, so losing the leader's disk loses an acknowledged write.
>
> **Why tests pass.** `kill -9` stops the process, but data already written to the operating system's cache survives and can still reach disk. Power loss destroys that cache.
>
> **Fix.** Both sides follow write → sync → claim or send. Batch many entries per sync to reduce the cost.

### Novel Transfer Challenge

> [!question] The fish that were fed twice  
> A fish farm has three controllers that replicate a command log. A phone app sends `FEED 200 g` and retries if it gets no reply. Only the leader is wired to the feeder motor, and the leader never changes. Its apply function is:
>
> 
>
```python
def apply(cmd):
    motor.dispense(cmd.grams)
    total_fed += cmd.grams
```
>
> The applied index and `total_fed` are kept only in memory. After a power cut, the leader restarted and the whole day's feed poured out again.
>
> 1. Why did this happen?
> 2. Would saving the applied index to disk fully fix it?
> 3. Overfeeding can kill fish, while one missed meal is harmless. Design the write path.

> [!check]- Answer & Why  
> **1. Replay repeated a physical action.** On restart, the leader rebuilt its memory by applying committed entries again. Rebuilding `total_fed` is correct. Running the motor again is not, because the food from the first run is still in the water.
>
> **2. No.** There are two separate steps, and power can fail between them:
>
| Order | Crash between the steps |
| --- | --- |
| Dispense, then save | Restart dispenses again |
| Save, then dispense | Restart skips a meal that never happened |
>
> **3. Choose "at most once" for the motor:**
>
> - The app sends one request ID per intended meal and reuses it on retries.
> - The leader appends, syncs and replicates. It acts only after **commit**. If it cannot reach a majority, it does not feed.
> - Apply updates only replicated state: the total of **ordered** feed, the dedup table and a list of pending feeds.
> - A separate feeder step on the leader takes a pending feed, durably records `STARTED id`, runs the motor, then durably records `DONE id`.
> - After restart, it never reruns an ID marked `STARTED` or `DONE`. `STARTED` without `DONE` means **UNKNOWN**, so it alerts a person.
>
> **Why this works.** Deduplication protects state covered by the log. The motor is outside that state. The design accepts a possible missed meal to avoid a repeated one. To learn what actually happened after a crash, you would need evidence from the physical world, such as a weight sensor on the hopper.
>
> Note also that "200 g committed" means the order is safe in the log. It does **not** prove that food left the hopper.
