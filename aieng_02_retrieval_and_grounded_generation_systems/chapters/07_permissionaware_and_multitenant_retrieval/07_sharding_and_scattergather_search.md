## Sharding and Scatter-Gather Search

### Advance Organizer

This unit (60/80) sits on the **online query path**, the steps that run while a user waits. It covers what changes when one index is too large or too busy for one machine.

- **Refresher, ch06.it07:** each stage gets a latency budget, and a timeout triggers a planned degraded mode instead of waiting forever.
- **Refresher, ch07.it06:** tenants can have separate indexes or share a partitioned one, trading isolation against operating cost and noisy neighbors.

| New word | Plain meaning |
| --- | --- |
| **Shard** | One piece of the index, holding some of the chunks and searched by its own process |
| **Coordinator** | The program that sends the query to shards and combines their replies |
| **Scatter-gather** | Send the query out to the shards (scatter), then collect and merge the replies (gather) |
| **Fan-out** | The number of shards one query is sent to |

```mermaid
flowchart LR
    Q["Query + verified principal"] --> C["Coordinator"]
    C -->|scatter| A["Shard A: filter, search, top k"]
    C -->|scatter| B["Shard B: filter, search, top k"]
    C -->|scatter| D["Shard C: filter, search, top k"]
    A -->|up to k hits| M["Gather: sort all hits, keep k"]
    B -->|up to k hits| M
    D -->|up to k hits| M
```

Unless stated otherwise, each chunk lives on exactly one shard, and each shard searches exactly (no approximate shortcuts).

> [!question] Entry Prediction  
> You want the best $k = 3$ chunks from 3 shards. To save network traffic, each shard sends only its single best hit. Higher score is better.
>
| Shard | Scores of its chunks |
| --- | --- |
| A | a1 0.92, a2 0.90, a3 0.88, a4 0.50 |
| B | b1 0.75, b2 0.60, b3 0.55 |
| C | c1 0.81, c2 0.52, c3 0.40 |
>
> Write down the three chunks this system returns, and the three that one big index would return.

> [!check]- Answer & Why  
> The system returns **a1, c1, b1**. One big index returns **a1, a2, a3**.
>
> Only 1 of the 3 true results survives. Shard A happened to hold all the best chunks, but it was allowed to send only one. Nothing crashed, and the list still had 3 items, so the loss is silent.

### Intuition to Formalism

#### Concrete: the failure in a support system

A support engineer asks how to fix a payment error. The three chunks that together hold the fix (a1, a2, a3) are steps from one runbook, all stored on shard A. With one hit per shard, the model receives step 1 plus two loosely related chunks. It may then invent steps 2 and 3, which is an ungrounded claim. The generator looks guilty, but the fault happened during merging.

#### Representational: one global order, three local views

| Global rank | Chunk | Score | Shard | Sent with quota 1? | Sent with top 3? |
| --- | --- | --- | --- | --- | --- |
| 1 | a1 | 0.92 | A | yes | yes |
| 2 | a2 | 0.90 | A | **no** | yes |
| 3 | a3 | 0.88 | A | **no** | yes |
| 4 | c1 | 0.81 | C | yes | yes |
| 5 | b1 | 0.75 | B | yes | yes |

#### Abstract: the merge rule

Let $D_i$ be the chunks on shard $i$, and let $D$ be all chunks across the $s$ shards.

$$
\text{top}_k(D) = \text{top}_k\Big(\text{top}_k(D_1) \cup \dots \cup \text{top}_k(D_s)\Big)
$$

In words: **each shard returns up to $k$, the coordinator pools at most $s \times k$ hits, sorts them, and keeps $k$.** The symbol $\cup$ means "put the lists together".

"Up to" matters. A shard with only one permitted match returns one hit and never pads the list.

#### Where each chunk lives: shard placement

A **hash function** turns an ID into a large, scrambled, but repeatable whole number. The **remainder** after dividing by $s$ picks the shard. For example, if a document's hash were 14 and $s = 3$, then $14 = 4 \times 3 + 2$, so it goes to shard 2 (shards numbered 0, 1, 2).

|  | Placement by hash of document ID | Placement by tenant |
| --- | --- | --- |
| Rule | remainder of hash ÷ $s$ | look up `tenant_id` in a table |
| Fan-out for one tenant's query | all shards | one shard, if the tenant fits on one |
| Load balance | usually even | a large tenant overloads its shard |
| One shard fails | most queries lose some chunks | tenants on that shard lose everything |

Hashing the **document** ID rather than the chunk ID keeps a child chunk and its parent on the same shard.

Placement decides **where to look**, not **who may read**. A shard can hold several tenants, and users inside one tenant have different rights. The authorization predicate still runs inside every shard, and the tenant ID comes from the verified principal, never from text the user typed.

#### Worked example: place, search, merge

```python
import hashlib

def shard_of(doc_id, s):
    digest = hashlib.sha256(doc_id.encode("utf-8")).hexdigest()
    return int(digest, 16) % s          # % means "remainder"

def search_shard(shard, query_vec, allowed_ids, k):
    hits = []
    for chunk_id, vec in shard.items():
        if chunk_id in allowed_ids:     # permission check BEFORE top k
            hits.append((dot(query_vec, vec), chunk_id))
    hits.sort(key=lambda h: (-h[0], h[1]))
    return hits[:k]

def merge(replies, k):
    pool = []
    for hits in replies:
        pool.extend(hits)               # add this shard's hits to the pool
    pool.sort(key=lambda h: (-h[0], h[1]))
    return pool[:k]
```

Here `dot` is your dot-product function and all vectors have length 1. A real coordinator calls the shards in parallel.

| Line of reasoning | Why it is there |
| --- | --- |
| `hashlib.sha256` | Python's built-in `hash()` on text can change between program runs, which would send lookups to the wrong shard |
| `if chunk_id in allowed_ids` | Restricted chunks never leave the shard and never take up one of the $k$ slots |
| `(-h[0], h[1])` | Higher score first, then smaller ID, so ties resolve the same way everywhere |
| `hits[:k]` with the full $k$ | One shard might hold every global winner |

> [!question] Faded Example  
> Now $k = 2$. An asterisk marks a chunk this user may **not** read.
>
> Shard A: a1* 0.95, a2 0.80, a3 0.70. Shard B: b1 0.85, b2 0.65. Shard C: c1 0.60, c2* 0.40.
>
> 1. What does each shard return?
> 2. What is the final list?
> 3. What goes wrong if shards skip the check and the coordinator filters after merging?

> [!check]- Answer & Why
>
> 1. A returns **a2, a3**. B returns **b1, b2**. C returns **c1** only.
> 2. The pool sorts as b1 0.85, a2 0.80, a3 0.70, b2 0.65, c1 0.60. The final list is **b1, a2**.
> 3. The unfiltered merge keeps a1 and b1, and filtering then leaves only b1. You lose a2 (a recall failure), and restricted chunk a1 has reached the coordinator, where logs and traces can expose it (a security failure).

#### Do the scores mean the same thing?

The merge rule assumes that 0.80 on shard A and 0.80 on shard B express the same strength of match. This is **score comparability across shards**.

| Score | Comparable across shards? | Reason |
| --- | --- | --- |
| Cosine, same model version | Yes | Depends only on the query vector and that chunk's vector |
| Cross-encoder score, same model and input format | Yes | Depends only on the query-chunk pair |
| BM25 using each shard's own statistics | **No** | Depends on that shard's $N$, document frequency, and average length |
| Per-shard min-max or per-shard rank score | **No** | Depends on the other chunks that happen to share the shard |

**Spiral link, ch03.it03:** IDF (inverse document frequency) gives a term more weight when fewer documents contain it:

$$
\text{idf} = \ln\left(1 + \frac{N - df + 0.5}{df + 0.5}\right)
$$

$N$ counts the chunks and $df$ counts the chunks containing the term. Here $\ln$ is the natural logarithm, a calculator button.

**Worked example.** A query searches for error code `E-4012`. Assume both shards have the same average chunk length. $F$ is the rest of the BM25 term score (term count and length adjustment).

|  | $N$ | $df$ | Local IDF | Chunk | $F$ | Local score |
| --- | --- | --- | --- | --- | --- | --- |
| Shard A | 1000 | 1 | 6.50 | x | 0.50 | **3.25** |
| Shard B | 1000 | 9 | 4.66 | y | 0.60 | **2.79** |

Locally x beats y, although y matches better ($F$ is higher). The code merely happens to be rarer on shard A.

Now pool the counts: $N = 2000$, $df = 10$, so IDF is 5.25 for both. Then x scores $5.25 \times 0.50 = 2.63$ and y scores $5.25 \times 0.60 = 3.15$. **The order flips.**

Two ways to get pooled statistics:

1. **Ask first.** Shards report their counts and total lengths, the coordinator adds them, then sends the totals with the query. This costs an extra round trip.
2. **Keep a shared table** updated during ingestion. This is faster, but it is a derived copy with a staleness window.

"Pooled" means pooled **within the tenant's scope**. Counting other tenants' chunks would reopen the side channel that tenant-scoped statistics closed.

> [!question] Faded Example  
> Shard A has $N = 500$, $df = 2$ and holds chunk y with $F = 0.55$. Shard B has $N = 1500$, $df = 3$ and holds chunk x with $F = 0.50$. Local IDFs are 5.30 (A) and 6.06 (B). Which chunk wins locally, and which wins with pooled statistics?

> [!check]- Answer & Why  
> Locally, x scores $6.06 \times 0.50 = 3.03$ and y scores $5.30 \times 0.55 = 2.92$, so **x wins**.
>
> Pooled: $N = 2000$, $df = 5$, IDF $= \ln(1 + 1995.5/5.5) \approx 5.90$. Then x scores 2.95 and y scores 3.24, so **y wins**. Add the raw counts and recompute IDF once. Averaging the two local IDF values is not the same calculation.

#### Where this fits in hybrid search

```mermaid
flowchart TB
    Q["Query"] --> D["Dense: top k from every shard"]
    Q --> L["BM25: top k from every shard, pooled statistics"]
    D --> MD["Merge shards by cosine score"]
    L --> ML["Merge shards by BM25 score"]
    MD --> R["Reciprocal Rank Fusion"]
    ML --> R
    R --> X["Cross-encoder reranking"]
```

**Merge across shards first, by score. Fuse across retrievers second, by rank.** BM25 stays in the pipeline because sharding does nothing to fix dense retrieval's weakness on exact identifiers.

#### Slow and failed shards

The coordinator cannot finish until every required shard replies, so **the slowest shard sets the latency**.

| One query | Shard A | Shard B | Shard C | Gather finishes at |
| --- | --- | --- | --- | --- |
| Wait for all | 40 ms | 55 ms | 900 ms | about 900 ms |
| 200 ms deadline | 40 ms | 55 ms | cut off | about 200 ms, **partial** |

More shards mean more chances that one is slow. Suppose each shard is fast 95 times in 100, independently of the others. Two shards are both fast only 95% of 95% of the time, about 90%.

| Shards queried | 1 | 5 | 10 | 20 |
| --- | --- | --- | --- | --- |
| Queries with at least one slow shard | 5% | 23% | 40% | 64% |

So with 10 shards, each must be fast about 99.5% of the time for the whole query to be fast 95% of the time. If shards tend to slow down together, these numbers change.

A **partial result** is a merge built without every required shard. It should say so:

```json
{"hits": ["b1", "b2"], "shards_asked": 3, "shards_answered": 2, "missing": ["A"]}
```

Record this in the per-stage trace. If the gold evidence span sits on a missing shard, diagnose a **retrieval** failure, not a generation failure.

### First-Principles Mechanism & Misconceptions

#### Why $k$ per shard is enough

Take any chunk in the global top $k$. Fewer than $k$ chunks **anywhere** rank above it. Its own shard is only part of "anywhere", so fewer than $k$ chunks **on that shard** rank above it. It must therefore be in that shard's top $k$.

#### Why fewer than $k$ is not enough

Nothing in placement stops all $k$ winners from landing on one shard. A shard that sends fewer than $k$ can then drop a winner.

> [!question] Predict → Refute → Repair  
> A teammate says: "Hashing spreads chunks evenly, so asking each of $s$ shards for $k/s$ gives the global top $k$."
>
> With $k = 3$, $s = 3$, and each winner equally likely to land on any shard, how often is this exactly right?

> [!check]- Answer & Why  
> **Predict:** "Almost always, because the spread is even."
>
> **Refute:** there are $3 \times 3 \times 3 = 27$ equally likely layouts for the three winners. The quota works only when each shard holds exactly one, which happens in $3 \times 2 \times 1 = 6$ layouts. That is **6 of 27, about 22%**.
>
> **Repair:** even spreading describes the average over many chunks, not the placement of one query's few winners. Ask every shard for $k$ and cut to $k$ once, at the coordinator.

#### Boundary conditions

- **Same ordering everywhere.** The argument needs comparable scores and one tie-break rule.
- **Approximate indexes.** With HNSW or IVF-PQ inside shards, merging cannot recover a chunk a shard's index missed. Measure index recall against exact search. With IVF-PQ, rescore with full vectors before replying, so approximation error does not distort the merge.
- **Reranking depth.** Here $k$ means the number of candidates the next stage needs. If the reranker needs 50, ask each shard for up to 50.
- **Changing $s$.** Going from 3 to 4 shards with the remainder rule moves about 75% of documents. Build the new layout as a versioned snapshot, then swap atomically.
- **Second copies (ch00.it09).** A copy of a shard can answer when the first is down or slow. It is also a derived copy that can be stale.

### Contrasting Cases

#### The same outage under different designs

|  | Case 1: hash placement | Case 2: tenant placement | Non-example: BM25 + dense fan-out |
| --- | --- | --- | --- |
| What the parallel lists cover | Different chunks | Different tenants' chunks | **The same chunks**, ranked two ways |
| How to combine | Merge by comparable score | Usually one shard, so little to merge | Fuse by rank, then deduplicate by chunk ID |
| One branch fails | About $1/s$ of the winners are lost **on average** | Affected tenants lose all; others lose none | One retrieval method is lost, but the chunks are still searched |

"On average" hides sharp cases. For an exact lookup of invoice `INV-2024-00817`, the one relevant chunk is on one shard. If that shard is down, the loss is total, and the other shards may return convincing look-alike invoices.

#### Why not use Reciprocal Rank Fusion across shards?

Apply it to the Entry Prediction lists. a1, b1, and c1 are each rank 1 in their own shard, so each gets $1/(k_{RRF} + 1)$. With $k_{RRF} = 60$, that is $1/61$ for all three. The result is again **a1, b1, c1**, the same failure as the quota. ($k_{RRF}$ is the damping constant, not the result count.)

#### Return partial results, or fail?

| Query | Sensible choice | Reason |
| --- | --- | --- |
| Broad topic search, 1 of 10 shards missing | Return, flagged partial | Other shards likely hold useful evidence |
| Exact invoice lookup, a shard missing and no match found | Report that the search could not finish | "Not found" would be unsupported |
| Tenant's only shard is down | Report unavailable | An empty list would look like "no evidence exists" |

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why each shard must return up to $k$, and why returning $k$ is enough.

> [!check]- Answer & Why  
> All global winners may sit on one shard, so any smaller limit can drop some. $k$ is enough because a chunk with fewer than $k$ better chunks overall also has fewer than $k$ better chunks on its own shard. "Up to" allows a shard with fewer permitted matches to send fewer.

> [!question] 2. Discrimination  
> Which merges are valid?
>
> - (a) Cosine scores from shards using the same embedding model version
> - (b) BM25 scores computed with each shard's own counts
> - (c) Cosine scores where one shard was re-encoded with a newer model
> - (d) Each shard min-max normalizes its own scores first

> [!check]- Answer & Why  
> Only **(a)**. In (b) the term weights differ by shard. In (c) the vectors belong to different spaces, and the query must be encoded to match each. In (d) every shard with at least two distinct scores promotes its best hit to 1.0, however weak it is.

> [!question] 3. Novel transfer: audit this code  
> The list in brackets collects one reply per shard. Find two defects and state each consequence.
>
> 
>
```python
per_shard_k = max(1, k // len(shards))   # // divides and drops the remainder
replies = [search_shard(sh, q, set(sh), per_shard_k) for sh in shards]
top = merge(replies, k)
top = [h for h in top if h[1] in allowed_ids]
```

> [!check]- Answer & Why  
> **Defect 1:** the quota `k // len(shards)` drops winners when they cluster on one shard. It can also return fewer than $k$ (for $k = 10$ and 3 shards, only $3 \times 3 = 9$).
>
> **Defect 2:** `set(sh)` allows every chunk on the shard, and filtering happens after the cut. Restricted hits take up slots and reach the coordinator, hurting both recall and security.
>
> **Repair:** pass `allowed_ids` into `search_shard`, pass the full `k`, and remove the last line.

> [!question] 4. Novel transfer: predict the outage  
> A large tenant is hashed across shards 1, 2, and 3. Small tenants share shard 4. With $k = 10$, shard 2 times out. What happens to a large-tenant query and to a small-tenant query?

> [!check]- Answer & Why  
> **Large tenant:** fan-out is 3, and at most $2 \times 10 = 20$ hits arrive instead of 30. The list may still show 10 items, but winners stored on shard 2 are absent, about a third on average. Flag it as partial and name shard 2.
>
> **Small tenant:** routed only to shard 4, so this timeout does not affect it, assuming shard 4 is healthy and shares no failing resource with shard 2.

> [!question] 5. Spiral link: ch03.it03 and ch00.it09  
> To avoid an extra round trip, you keep a shared table of $N$ and $df$. A bulk upload has just added many chunks containing a once-rare code, and the table has not updated. What happens to BM25 scores?

> [!check]- Answer & Why  
> The table still reports a low $df$, so the code gets **too high an IDF** relative to its new frequency. Every shard uses the same old values, so this is not a mismatch between shards. In a multi-term query, though, the code can outweigh other terms more than it should and change the ranking. The error lasts for the staleness window.

### Retention Anchors

**Primitives**

- Shard: a piece of the index. Coordinator: scatters the query and gathers the hits.
- Placement: by hash (balance) or by tenant (locality and containment).
- Merge: up to $k$ from each shard, sort, keep $k$.

**Causal edges**

- Winners can cluster on one shard → every shard must send up to $k$.
- BM25 counts differ by shard → scores disagree → pool counts within the tenant's scope.
- Coordinator waits for all → the slowest shard sets latency → use a deadline and flag partial results.
- A shard is missing → the list can look full while evidence is gone.

**Refuted**

- "$k/s$ per shard is enough." It can drop true winners, even with hashing.
- "Rank fusion can merge shards." It fuses rankings of the same chunks, not of separate shards.
- "Filtering after the merge is fine." It loses recall and lets restricted hits travel.
- "Tenant placement is access control." It only routes the query.
