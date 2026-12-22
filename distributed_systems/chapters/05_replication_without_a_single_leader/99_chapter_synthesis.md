## Chapter 5 Synthesis: Replication Without a Single Leader

The chapter follows one chain: letting several replicas accept writes keeps a system responsive, but the copies can then disagree. Each unit either limits that disagreement, finds it, or resolves it.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Several replicas accept writes"] --> Q["Leaderless: wait for W acks, ask R replicas"]
    A --> ML["Multi-leader: confirm locally, replicate later"]

    Q --> OV["W + R > N: read and write sets overlap"]
    OV --> BR["Guarantee breaks: partial writes, sloppy quorums, replicas going backward"]
    Q --> DV["Some replicas miss writes and diverge"]
    BR --> DV

    DV --> RR["Read repair: keys that get read"]
    DV --> AE["Anti-entropy: Merkle trees in the background"]
    AE --> TS["Deletes need tombstones, or old data returns"]

    ML --> CW["Concurrent writes to the same item"]
    Q --> CW
    ML --> HL["Home leader plus complete handoff avoids conflicts"]

    CW --> VV["Version vectors: outdated or concurrent?"]
    VV --> SB["Concurrent: keep siblings"]
    SB --> MG["Merge rule, supplied by the application or a CRDT"]
    MG --> CV["Replicas converge once they exchange updates"]
    AE --> CV
    CV --> LM["Limits and uniqueness still need coordination before the ack"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or expect A when | Use or expect B when | Failure if confused |
| --- | --- | --- | --- |
| **Strict quorum** vs **sloppy quorum** | Reads must overlap completed writes | Accepting writes during failures matters more | A successful write is missed by a later read |
| **Read repair** vs **anti-entropy** | The key is read and the stale replica is contacted | The key is rarely read, or a replica missed many writes | Cold keys stay stale indefinitely |
| **Write-back** vs **hinted handoff** | A reader must make sure later reads see what it saw | A stand-in must return a value to its home replica | Treating a hint as if it already counted at home |
| **Single version number** vs **version vector** | Writes are ordered by one monotonic source | Writers can act independently | A concurrent write is silently discarded |
| **Siblings** vs **CRDT merge** | The application must decide how to combine values | The data type has a built-in convergent rule | Siblings pile up unmerged, or an unsuitable rule loses intent |
| **Home leader** vs **write anywhere** | Conflicts on an item are unacceptable | Local availability matters and merging is safe | Either needless unavailability or unexpected conflicts |
| **Convergence** vs **correctness** | You ask whether replicas end up the same | You ask whether that shared state obeys the rules | All replicas agree on an oversold item |

### Interleaved Practice Set

> [!question] Problem 1: The account that came back  
> $N = 3$ (replicas A, B, C), $W = 2$, $R = 2$, strict quorums. A key is deleted while C is offline: A and B store a tombstone at version 2. Anti-entropy is not running. A and B purge the tombstone after one day. C returns on day three, still holding the value at version 1. A read contacts A and C.
>
> What is returned? Since $W + R > N$, why did the quorum not prevent it?

> [!check]- Answer & Why  
> **The deleted value is returned.** A has no entry, C has version 1, so version 1 looks like the only information available. Read repair may then copy it back to A.
>
> The sets did overlap: A was in both. But A **threw away the evidence** of the delete, so for this key it effectively went backward.
>
> **Fix:** purge a tombstone only after every replica has received it. If a replica has been away longer than the retention period, clear and rebuild it before it serves reads.

> [!question] Problem 2: Two against one  
> Replicas are ordered [A, B, C]. A read gets these responses:
>
> - Two replicas return value X with vector [2,1,0].
> - One replica returns value Y with vector [1,2,0].
>
> (a) Which value is current? (b) The application merges and writes through C, passing the context. What vector results? (c) Later, hinted handoff delivers another copy of Y. What happens to it?

> [!check]- Answer & Why  
> **(a) Neither one alone.** X is ahead at A and Y is ahead at B, so they are **siblings**. The fact that two replicas hold X is irrelevant.
>
> **(b)** The context covers both: the position-by-position maximum is [2,2,0]. C increments its own counter, giving **[2,2,1]**.
>
> **(c)** [1,2,0] is less than or equal to [2,2,1] in every position and not equal to it, so the late Y is **outdated** and is discarded. The delay does not make it newer.

> [!question] Problem 3: Likes across a partition  
> Two data centres, L and R, keep a grow-only counter as [L, R]. Both start at [10, 5]. During a partition, L receives 3 likes and R receives 4.
>
> (a) What is the merged value? (b) One of the 3 likes at L succeeded, but the reply was lost, and the client retried it at R. R's 4 includes that retry. What is wrong, and does idempotent merging help?

> [!check]- Answer & Why  
> **(a)** L holds [13, 5] and R holds [10, 9]. Taking the maximum in each slot gives [13, 9], so the value is **22**. Adding the two totals (18 + 19 = 37) counts shared history twice. Taking the larger total (19) loses L's increments.
>
> **(b)** One user action was counted **twice**, once in each slot. The true number of likes is 21. Idempotence means merging the same *state* again changes nothing. A retry is a **new increment**, so it needs deduplication, for example a request ID that both sides can recognise.

> [!question] Problem 4: Moving a seat's home  
> Seat 14C has its home leader in Europe. Europe becomes unreachable. The US replica has the seat's history up to entry 40, but Europe may have confirmed later entries. A teammate says: "Make the US the home. Version vectors will catch any problem, and a CRDT will merge it."
>
> Is this safe?

> [!check]- Answer & Why  
> **No, not if the seat must be sold at most once.** The handoff is incomplete: Europe may have sold the seat in an entry the US never received. A second sale could then be confirmed.
>
> Version vectors would reveal the concurrency **after** both buyers were told "yes". A CRDT would make replicas agree, but agreement cannot give two people one seat. The choice is to **wait** until the history can be handed over completely, or to **force the move** and accept the double-sale risk. A $W + R > N$ rule alone would not provide "only one may succeed" either.

### Novel Transfer Challenge

> [!question] Disaster shelter tablets  
> Three tablets (A, B, C) run shelters with no internet. They sync only when a volunteer carries one past another. A often meets B, and B often meets C, but A never meets C. They track:
>
> 1. **Meals served** (only goes up)
> 2. **Family medical notes** (can be edited and deleted)
> 3. **50 numbered cots** (no cot may be given to two families)
>
> Design each. Then handle this: A's meal slot was 40 and had synced to B. A is restored from an old backup showing 25, and serves 10 meals before syncing. What goes wrong?

> [!check]- Answer & Why  
> **Can data reach everyone?** Yes. A to B to C connects all three, provided those meetings keep happening and new writes eventually pause.
>
> **Meals:** a grow-only counter with one slot per tablet. Merge by maximum, then sum the slots.
>
> **Medical notes:** version vectors, keeping siblings for a person to review, since automatically picking one could lose an allergy. Deletes are tombstones, purged only once all three tablets are known to have them.
>
> **Cots:** merging cannot enforce this. Give each cot one home **in advance**, such as 1–17 to A, 18–34 to B and 35–50 to C. Only the home assigns it. Moving a cot needs the old home to hand over its history. The cost is that a tablet can run out of cots while another has spares.
>
> **The restore:** A went **backward**. It serves 10 meals, raising its slot from 25 to 35. Merging with B gives max(35, 40) = 40, so **all 10 meals vanish**, even though the merge rule worked as designed.
>
> **Fix:** give the restored tablet a **new replica ID**, such as A2. The old slot A merges to 40, the new meals sit in A2 = 10, and both count. Meals that A recorded but never synced or backed up are still lost, since no surviving copy holds them.
