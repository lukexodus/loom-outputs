## Chapter 8 Synthesis: Partitioning and Cross-Shard Coordination

The chapter follows one chain of cause and effect: you split data so it can grow, and each split creates a new question about finding, moving or coordinating that data.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Data or load outgrows one machine"] --> B["Partition into shards"]
    B --> R["Each shard has its own replica group and log"]
    B --> C{"Placement rule"}
    C -->|"Key ranges"| D["Range queries ask only overlapping shards"]
    C -->|"Hash"| E["Different keys spread, range queries scatter"]
    D --> F["Load can still be skewed"]
    E --> F
    F --> G["Hot key: split it or add read replicas"]
    B --> H["Cluster grows: rebalance"]
    H --> I["Fixed partitions or ring limit movement"]
    I --> J["Fence old owner, catch up, activate new owner"]
    J --> K["Shard checks ownership epoch on each request"]
    B --> L{"Search by a non-partition key"}
    L -->|"Local index"| M["Writes stay on one shard, reads scatter"]
    L -->|"Global index"| N["Targeted reads, writes cross shards"]
    N -->|"Update together"| O["Need all-or-nothing commit"]
    N -->|"Update later"| P["Index lags"]
    O --> Q["Two-phase commit"]
    Q --> S["Coordinator lost: participants in doubt"]
    S --> T["Replicated commit: survives minority failures"]
    O -->|"If half-done state is tolerable"| U["Saga with compensation"]
    R --> V["No automatic cross-shard order or snapshot"]
    V --> W["Bounded clocks plus commit wait give real-time order"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Choose A when | Choose B when | Failure mode to watch |
| --- | --- | --- | --- |
| **A:** Partitioning **B:** Replication | You need to divide data and write load | You need copies for fault tolerance or read capacity | Treating them as alternatives. Most systems need both. |
| **A:** Key ranges **B:** Hashing | Range queries matter | Lookups by known key dominate and you want keys spread out | A: new keys pile onto one range. B: range queries ask every shard. |
| **A:** Key splitting **B:** Read replicas | One key receives too many **writes** | One key receives too many **reads** | A: reads fan out and whole-value checks are lost. B: stale reads, no write relief. |
| **A:** `hash mod nodes` **B:** Fixed partitions or ring | Membership never changes | Nodes will be added or removed | A: most keys move. B: little movement does not prove balanced load. |
| **A:** Ownership epoch **B:** Request ID | You must reject stale ownership | You must stop a retry from taking effect twice | Using one as a substitute for the other. |
| **A:** Local index **B:** Global index | Writes are frequent, or searches already include the partition key | Searches by the indexed term are frequent | A: scatter-gather waits on the slowest shard. B: lag, or slower cross-shard writes. |
| **A:** 2PC / replicated commit **B:** Saga | A half-done state must never be visible (with suitable isolation) | Others may safely see intermediate states, and steps can be compensated | A: locks held while in doubt. B: others act on half-done work. |
| **A:** Atomic commit **B:** Commit wait | You need all shards to reach the same outcome | You need timestamp order to match real-time order | Expecting either one to do the other's job. |

### Interleaved Practice Set

> [!question] Problem 1: The viral video  
> A view counter uses `shard = hash(video_id) mod 8`, with one shard per node. One video gets 12,000 increments/s and 500 total-count reads/s. A shard can handle 4,000 operations/s. Ignore all other traffic.
>
> 1. A teammate says, "Add a ninth node." What happens?
> 2. What is the smallest number of sub-keys $N$ that keeps each shard within capacity, if each sub-key sits on a different shard?
> 3. What does the reader give up?

> [!check]- Answer & Why
>
> 1. The hot video still has one key, so it still lands on one shard receiving 12,500 operations/s. Changing from `mod 8` to `mod 9` also moves about $8/9$ (89%) of all keys, for no relief to this one. Fixed partitions would move about $1/9$, but would not fix the hot key either.
> 2. Each shard receives $12{,}000/N$ writes plus all 500 reads. We need $12{,}000/N + 500 \le 4{,}000$, so $N \ge 3.43$. **$N = 4$** gives $3{,}000 + 500 = 3{,}500$ operations/s. Check the actual placement, because hashing four sub-keys does not guarantee four different shards.
> 3. Each total now needs four reads. They are not automatically one snapshot, so the sum may include some recent increments and miss others. That is often acceptable for a view count.

> [!question] Problem 2: One account per email  
> User records are hash-partitioned by `user_id` across 16 shards. Login is by email, and no two users may share an email. The current design uses a local email index on each shard. Signup asks all 16 shards "is this email taken?" and then inserts.
>
> 1. What is wrong with this signup?
> 2. What design fixes it, and what new cost or risk appears?

> [!check]- Answer & Why
>
> 1. Two signups can both hear "not taken" from all shards, then insert the same email on different shards. Each local index sees only its own records, so neither insert detects the other. Every login also has to ask all 16 shards.
> 2. Use a **global index partitioned by email**. One shard now owns each email and can check and claim it atomically. Hashing suits exact-email lookup. Login contacts the index shard and then the user's shard.
>
> The cost is that signup may now write two shards. To create both entries all-or-nothing, use atomic commit. If both vote yes and the coordinator then fails before they learn the decision, they are in doubt and the email entry stays locked. Replicating the coordinator and participants lets the protocol continue through minority failures.
>
> Updating the index asynchronously would not enforce uniqueness, because the claim would come after the user was already accepted.

> [!question] Problem 3: The silent merchant  
> A payment is a saga: debit a wallet shard, then credit a merchant shard.
>
> - The router sends the debit with epoch 6, but the wallet partition has moved and is now at epoch 7.
> - The debit is later accepted by the new owner.
> - The credit request then times out.
>
> A teammate says, "No reply, so refund the wallet." What should happen at each stage?

> [!check]- Answer & Why
>
> - **Stale debit:** the old owner checks ownership and rejects it. The router refreshes its map and resends to the epoch-7 owner with the **same request ID**.
> - **Credit timeout:** the outcome is unknown. The credit may have committed and only the reply was lost. Retry with the same request ID, or ask for the status of that ID, until you know the result.
> - **Compensation:** refund only once you know the credit failed **and cannot succeed later**. Otherwise a delayed request could credit the merchant after the wallet was refunded.
>
> The request ID records must move with the partition. If they stay behind, the new owner may apply a retry a second time.

> [!question] Problem 4: The last concert tickets  
> A ticket-stock key must never go below zero. It receives 300 conflicting purchases/s. The database uses commit wait with $\varepsilon = 4$ ms and holds the lock during the wait.
>
> 1. Can one key keep up?
> 2. Would splitting the stock into four sub-keys help, and what changes?

> [!check]- Answer & Why
>
> 1. **No.** The wait is about $2\varepsilon = 8$ ms, so conflicting commits are limited to about $1/0.008 = 125$ per second, even before counting other work. The backlog grows by at least 175 purchases/s.
> 2. It can. Give each sub-key a fixed share of the tickets and require each share to stay at or above zero. The total then cannot go below zero. With evenly spread requests, the upper limit rises to about $4 \times 125 = 500$ commits/s.
>
> The cost is that one share can say "sold out" while others still have tickets. Moving tickets between shares, or making one exact check across all of them, needs extra coordination.
>
> Configuring a smaller $\varepsilon$ than the clocks can honestly guarantee is not a fix. Commits could succeed in the wrong order with no error.

### Novel Transfer Challenge

> [!question] The festival in the game world  
> An online game partitions its world by ranges of map tiles. Each partition has its own replica group. Players often ask, "What is near me?"
>
> Ana and Ben trade a rare sword for gold. Their records are on different partitions, and the trade uses replicated 2PC. Both participants have voted yes. Before the decision arrives, the system starts moving Ana's partition to a new replica group. At the same time, a festival overloads the region.
>
> 1. An engineer proposes hashing tile IDs to cure the overload. Evaluate this.
> 2. What must the handoff preserve, and what goes wrong if it copies only player records?
> 3. The coordinator group now loses its majority. Can Ana's new owner abort to free the sword?
> 4. Would a saga be a better way to trade?

> [!check]- Answer & Why  
> **1. It depends on where the load is, and it has a price.** Hashing can spread many busy tiles across shards, but "what is near me?" would then contact many more of them. If the load is spread over several tiles, splitting the range may help while preserving locality. If one tile is the hot key, neither hashing nor moving range boundaries divides its requests.
>
> **2. Preserve the data and the promise.** The new owner needs all acknowledged writes, the durable `PREPARED` record, the locks or enough information to rebuild them, and any request ID records. The order is: fence the old owner, catch up the new one, then activate it with a higher epoch. The coordinator's decision must be routed or retried to the new owner.
>
> If only player records move, the new owner does not know the sword is promised. It could let Ana trade it again, or fail to apply a later `COMMIT`, breaking all-or-nothing.
>
> **3. No.** Ana's owner voted yes, so silence gives it no right to abort. The coordinator group may already have committed `COMMIT`. It may finish if it learns the decision from another participant, or if Ben's side had never voted and durably aborted. Here both voted yes, so if neither knows the decision, both wait for the coordinator majority to return. The sword stays locked.
>
> **4. Only if the game can tolerate a half-done trade.** A saga avoids cross-shard locks between steps, but others can see the intermediate state. If Ben receives the sword first, he might pass it on before compensation runs. A safer design moves the sword and gold into a held "escrow" state, then releases each once both holds are confirmed. This limits misuse, but it does not make the two releases appear at the same instant.
>
> **The chapter in one habit:** for each operation, ask which shards it touches, who may accept it now, and what others can see if it stops halfway.
