## Chapter 7 Synthesis: Permission-Aware and Multi-Tenant Retrieval

[Inference] This label covers the whole sheet, which I synthesized from your unit anchors. The scenarios and numbers are invented for practice. I cannot verify this against outside sources or a running system.

### Cross-Unit Mental Model Map

**Words you need first**

| Word | Plain meaning |
| --- | --- |
| Chunk | A small piece of a document |
| Top $k$ | The $k$ best-scoring results |
| ACL | The list of who may read something |
| Lexical search (BM25) | Keyword scoring that uses word and document counts |
| Vector (dense) search | Search by similarity of meaning |
| Shard | One piece of a split index |
| Reranker | A second model that re-orders the candidates by reading them |
| Tap / canary | A recording point in the pipeline, and a planted secret string that must not reach it |

**The chapter in one example.** Ana from Company A asks, "What is our travel limit?" The system must establish who Ana is, search only what she may read, check again before using any text, and avoid replaying that answer to someone else.

```mermaid
flowchart TD
    SRC["Source system permissions"] -->|"copied with a lag"| ACL["Copied ACLs and group lists"]
    P["Verified principal: user, tenant, groups"] --> R["One rule: can_read, deny by default"]
    ACL --> R
    Q["Question"] --> C{"Cached answer for this key?"}
    C -->|"hit"| H["Live source check on the answer's sources"]
    H -->|"all pass"| AN["Answer"]
    H -->|"any doubt: treat as miss"| T
    C -->|"miss"| T["Tenant boundary: own index or partition"]
    T --> A["Allowed set in each shard"]
    R --> A
    A --> LEX["Lexical: check, score, cut, with scoped statistics"]
    A --> VEC["Vector: filtered traversal or exact search over allowed set"]
    LEX --> M["Gather up to k per shard, then merge"]
    VEC --> M
    M --> S["Live source check on candidates"]
    SRC --> S
    SRC --> H
    S --> E["Parent expansion: check every added record"]
    E --> U["Reranker, prompt, logs"]
    U --> AN
    AN -->|"key holds permissions and index version"| CA["Cache for later requests"]
    PF["Shortcut: search first, filter later"] -.-> X1["Recall collapse"]
    PF -.-> X2["Leaks through scores, counts, timing, sinks"]
    TEST["Attack tests: taps, canaries, matrix"] -.->|"try to break"| U
    TEST -.->|"try to break"| CA
```

**Read it as three questions, in this order:**

1. **Who is asking, and what may they read?** This is the principal and the rule.
2. **Where is that rule applied?** It applies during search, after search on anything added, and on reuse.
3. **How do you know it works?** You attack it and watch the tests fail when you plant a bug.

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Use A when | Use B when | Failure to watch |
| --- | --- | --- | --- |
| **Pre-filter** vs **post-filter** | Permissions differ within what is searched | Not as your permission boundary | Post-filtering starves results and can leak |
| **Prune** vs **pass-through** (graph search) | Allowed nodes stay well connected (measure it) | Pruning would cut routes between allowed nodes | Prune: silent recall loss. Pass-through: slow walks |
| **Filtered traversal** vs **exact search over the allowed set** | The allowed set is large | The allowed set is small | Know the set's size before choosing |
| **Index per tenant** vs **partitioned shared index** | A few large tenants justify the overhead, or need stronger separation | There are many small tenants | Separate: more upkeep. Shared: relies on correct code |
| **Tenant placement** vs **access control** | You are deciding where to send a query | You are deciding who may read a chunk | Routing alone checks no user permission |
| **Tenant-wide** vs **allowed-set statistics** | Everything in the tenant's counts may safely influence this user | Even hidden documents inside the tenant must not affect scores | Corpus-wide counts cross tenant walls |
| **Copied-ACL pre-filter** vs **live source check** | Choosing candidates quickly, with good recall | Confirming access now, before text is used | Use both. Neither replaces the other |
| **Shard score merge** vs **rank fusion** | Combining different chunks from different shards, with comparable scores | Combining several rankings of the same chunks | Fusion does not make shard scores comparable |

### Interleaved Practice Set

Answer each one aloud or on paper before opening it. If you get stuck, use the "Go back to" line, because the gap is probably in that earlier idea.

> [!question] Problem 1: The bigger fetch  
> A shared index holds 400,000 chunks, and Tenant A owns 2,000 of them. The system fetches the top 100, filters by permission, and keeps 5. A reranker reads the candidates **before** the filter.
>
> 1. About how many chunks survive on average?
> 2. What fetch depth would *average* 5 survivors?
> 3. A teammate proposes that depth as the fix. What do you say?

> [!check]- Answer & Why
>
> 1. $s = 2{,}000 / 400{,}000 = 0.005$. Average survivors are about $100 \times 0.005 = 0.5$.
> 2. $k' = k/s = 5 / 0.005 = 1{,}000$.
> 3. Reject it, for three reasons:
>    - An average of 5 does not give every query 5.
>    - If the index doubles while Tenant A stays the same size, $s$ halves and the average falls to 2.5.
>    - The reranker now reads far more forbidden text.
>
> **Fix:** apply the tenant and permission check during search, in both the lexical and vector paths, before the reranker.
>
> The estimate assumes permission is unrelated to similarity. A tenant's own documents may well be closer to its questions, so measure real queries.
>
> **Go back to:** selectivity, then the text rule.

> [!question] Problem 2: The fast dashboard  
> Inside one tenant's partition of 1,000,000 vectors, Ben may read 800 and Chloe may read 600,000. The graph search (HNSW) uses prune filtering. Ben's queries are faster than Chloe's, so the team calls Ben's path healthy.
>
> What may be wrong, what would you do for Ben, and how would you prove it helped?

> [!check]- Answer & Why
>
> - Ben's selectivity is $800 / 1{,}000{,}000 = 0.0008$. Chloe's is $0.6$.
> - With so few allowed nodes, pruning can break the graph into islands. A search can stop early and look fast while missing good chunks.
> - For Ben, use exact search **over his 800 allowed chunks**. That is at most 800 comparisons.
> - To prove it, treat exact search over the allowed set as the answer key. Count how many of its top results the old graph search also returned.
> - The tenant partition does not remove the need for `can_read`, because Ben and Chloe share a tenant and have different permissions.
>
> **Go back to:** fragmentation. Picture removing most of the stepping stones across a river.

> [!question] Problem 3: Removed at 9:00
>
> - A document permission change passes through a connector (at most 10 min), a queue (at most 5 min), and an index refresh (at most 2 min).
> - Group membership is cached separately and refreshes within 30 min.
> - The answer cache key is user ID, question, and index version. There is no live source check.
>
> Dana asks a question at 8:55. She loses group access at 9:00 and asks again at 9:05.
>
> 1. What is the worst-case lag across the two kinds of change?
> 2. What may Dana receive at 9:05?
> 3. Would adding her cached group list to the key fix it?
> 4. A retrieved child chunk is allowed, but its parent also holds a restricted salary section. What happens at expansion?

> [!check]- Answer & Why
>
> 1. The document path is a chain, so delays add: $10 + 5 + 2 = 17$ min. The group path is independent, so take the maximum: $\max(17, 30) = 30$ min.
> 2. She may receive the old answer. Her user ID, question, and index version are unchanged, so the key matches.
> 3. No. The copied group list may stay stale until 9:30. Check the answer's sources against the system of record on each cache hit, and deny on any doubt. The cache entry must therefore record which sources it used. Keep permissions in the key too.
> 4. Check each child in the parent separately. Include only permitted text, before it reaches the reranker or prompt. Access to one child does not imply access to its siblings.
>
> **Go back to:** propagation lag. Draw the change on a timeline and mark when each copy learns of it.

> [!question] Problem 4: Someone else's upload  
> Two shards are shared by several tenants. Each computes BM25 counts from everything it holds. A Tenant A user sees a document's score change after Tenant B uploads files. Later, one shard times out, yet the screen shows a normal list of 10 results.
>
> Name both problems, the fixes, and a test for the first one.

> [!check]- Answer & Why  
> **Problem one: a side channel.** Tenant B's words change Tenant A's scores, even though no B text is shown. Compute $N$, $df$, and $avgdl$ within Tenant A, pooled across shards. Use the allowed set if the rule must be stricter.
>
> **Problem two: an unflagged partial result.** Ten results can come from the remaining shard while the best evidence is missing. Set a deadline and mark the response as partial.
>
> **Test (delete test):**
>
> - Record A's scores, order, and counts.
> - Compare them with an index built without B's documents, using the same settings. They should match.
> - Plant a bug that uses shard-wide counts, and confirm the test fails.
>
> **Go back to:** what goes into a BM25 score, then the delete test.

### Novel Transfer Challenge

> [!question] The morning digest  
> A platform serving many consulting firms adds a nightly email.
>
> - At 2:00, a job using an account that can read everything gathers each team's new documents.
> - It expands matching chunks to their parent sections and writes **one summary per team**.
> - It logs the full prompt to a log that all engineers can read.
> - At 7:00, it emails the summary, with the footer "14 new documents matched."
> - One source folder is marked "all staff except contractors," and `can_read` cannot express exceptions.
>
> Find the flaws and redesign the feature. Then say how you would test it, and what risk remains.

> [!check]- Answer & Why
>
| Flaw | Idea it breaks | Redesign |
| --- | --- | --- |
| The all-access account decides what goes in | Verified principal and one rule | Apply `can_read` for each recipient, built by the server |
| One summary for a whole team | A decision covers one principal | Build per recipient, or share only when everything affecting the content is identical |
| Parents are added unchecked | Parent expansion | Check every added record |
| Engineers can read the prompts | Text rule and sinks | Keep restricted text out of the log, or restrict the log to the same audience |
| Five hours pass between building and sending | Staleness | Check the sources live at 7:00. If any check fails, discard that summary and rebuild |
| The count may include hidden documents | Counts and side channels | Count only what the recipient may read |
| The exception cannot be expressed | Deny by default | Leave that folder's ACL empty until the rule supports exceptions |
>
> **Tests**
>
> - Put a canary in a restricted sibling section and in another tenant's document.
> - Tap the summarizer input, the log, and the outgoing email.
> - Revoke access between 2:00 and 7:00.
> - Include allow cases too, so that an empty digest cannot pass everything.
> - Plant a bug and watch each test fail.
>
> **Remaining risk:** a sent email cannot be reliably taken back. A stronger design sends a notice with only a link, and the linked page checks permission when opened. A live check still depends on the source system being correct at that moment.
>
> **Why this is a synthesis:** search filtering alone would address only part of this design. The rule has to follow the text through expansion, summarizing, logging, waiting, and delivery.

**Final checkpoint:** without looking back, explain to a new teammate why a clean final answer does not prove that nothing leaked. Then apply your explanation to a feature not covered here, such as search suggestions.
