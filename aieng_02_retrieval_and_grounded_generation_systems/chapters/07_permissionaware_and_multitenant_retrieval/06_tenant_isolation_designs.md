## Tenant Isolation Designs

### Advance Organizer

A **tenant** is one customer whose data must stay walled off from other customers. An **index** is the stored structure that search reads: posting lists for BM25 (lexical search) and vectors for dense search.

Here is the failure this unit is about. An imaginary document search product, Atlas, keeps every customer's chunks in one shared index. The main search endpoint filters by tenant. Months later, someone adds a "related documents" sidebar and forgets the filter. A user at Company A now sees a title and snippet from Company B's pricing table. No error is raised, and no script crashes.

You already have the tools for filtering inside an index:

- **Pre-filtering the lexical index** (ch07.it04): BM25 adds up scores only for chunk IDs the user is allowed to see.
- **Filtered vector search** (ch07.it05): the allowed set is applied during index traversal, with exact search as a fallback when that set is small.

This unit asks the question one level up: **should two tenants share an index at all?**

| Level | Question | Where you are |
| --- | --- | --- |
| Inside one search | Which chunks may this user see? | Previous two units |
| **Across tenants** | **Which data structures and machines do tenants share?** | **This unit** |

The running workload is Atlas with **3 very large tenants** (4,000,000 chunks each) and **2,000 tiny tenants** (1,500 chunks each).

> [!question] Entry Prediction  
> Which layout would you choose for Atlas: (a) one index per user, (b) one index per tenant, (c) one shared index for everyone, or (d) something else? Name one thing your choice makes worse.

> [!check]- Answer & Why  
> A strong default is (d): **dedicated indexes for the 3 large tenants and a partitioned shared index for the 2,000 tiny ones**.
>
> Each large tenant is big enough to justify its own structure. Giving each tiny tenant one too would multiply fixed costs and maintenance work about 2,000 times. What gets worse: you now maintain two code paths, and the tiny tenants rely on a software boundary rather than separate structures.
>
> If every tenant's contract demanded separate storage, (b) would be the right answer despite its cost.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: houses and apartments

Separate houses give strong walls, but each house needs its own roof and boiler. Apartments share those, which is cheaper, but a neighbor can use up the hot water, and one unlocked door exposes a home.

The analogy maps houses to separate indexes and apartments to a shared one. It breaks in one important place: an apartment door stays locked by itself, while a tenant boundary in a shared index is enforced by **code that must run correctly on every request**.

#### Representational: two designs

```mermaid
flowchart TB
  subgraph D1["Index per tenant"]
    R1["Request from tenant A"] --> P1["Open one index"]
    P1 --> IA["Index A"]
    P1 -. "only if wrong index is opened" .-> IB["Index B"]
  end
  subgraph D2["Partitioned shared index"]
    R2["Request from tenant A"] --> S["Shared index and service"]
    S --> PA["Partition A"]
    S -. "only if tenant restriction fails" .-> PB["Partition B"]
  end
```

**Index per tenant:** each tenant gets its own BM25 index and its own vector index. The request picks which one to open, and the search inside it cannot return another tenant's chunks.

**Partitioned shared index:** tenants share one index system, and inside it each tenant's entries form a separate labelled slice called a **partition**. Every search must be confined to one partition. For example, posting lists can be looked up by the pair (tenant, term), and each tenant's vectors stored as their own block.

**Noisy neighbors and operating cost:** a noisy neighbor is a tenant whose activity slows other tenants because they share processor, memory, or disk. Operating cost is the money and human work needed to keep the design running: memory, builds, monitoring, rebuilds, and deletions.

| Property | Index per tenant | Partitioned shared index |
| --- | --- | --- |
| Where the tenant boundary lives | Choice of index | Restriction applied in every search |
| Fixed overhead | Paid once per tenant | Paid once, plus a little per partition |
| Indexes to maintain | One or more per tenant | A few |
| Removing a departed tenant | Delete its index and snapshots | Mark entries deleted, then compact |
| One tenant slowing others | Possible if they share a machine | More likely, since structures are shared too |

#### Abstract: the invariant and the cost rule

An **invariant** is a rule that must hold on every request. Here $p$ is the **principal** (the verified user plus their groups) and $q$ is the query:

$$
\text{results}(q, p) \subseteq \text{allowed}(p) \subseteq \text{chunks of tenant}(p)
$$

The symbol $\subseteq$ means "contains nothing outside of". Both designs must satisfy this rule. They differ in **how many places in the code can break it**.

A first estimate of vector memory is:

$$
M = \Big(\sum_t n_t\Big) \times b + I \times h
$$

Here $n_t$ is tenant $t$'s chunk count, $b$ is bytes per stored vector, $I$ is the number of indexes, and $h$ is the fixed overhead of one index.

### First-Principles Mechanism & Misconceptions

#### Worked example: price the Atlas designs

Assume 768-number vectors at 4 bytes per number, so $b = 3{,}072$ bytes. Also assume $h = 40$ MB. This overhead is a made-up planning figure, so measure it for your own engine. Graph links and the BM25 index are left out to keep the comparison clear.

**Step 1: count chunks.** $3 \times 4{,}000{,}000 + 2{,}000 \times 1{,}500 = 15{,}000{,}000$. *Why first:* every design has to store these.

**Step 2: price the vectors.** $15{,}000{,}000 \times 3{,}072$ bytes is about 46.1 GB. *Why separate:* this part does not change with the layout.

**Step 3: add the overhead.** *Why:* this is the part your design controls.

| Design | Indexes $I$ | Overhead | Total |
| --- | --- | --- | --- |
| Index per tenant | 2,003 | 80.1 GB | 126.2 GB |
| One partitioned shared index | 1 | 0.04 GB | 46.1 GB |
| Mixed: 3 dedicated + 1 shared | 4 | 0.16 GB | 46.2 GB |

Per-partition overhead is taken as negligible here.

**Step 4: count maintenance work.** Suppose a nightly maintenance job takes at least 2 minutes per index, run one at a time. With 2,003 indexes that is 4,006 minutes, about 66.8 hours, so it cannot finish in a day. *Why it matters:* operating cost can rule out a design even when you can afford the memory. Running jobs side by side helps, but adds machines and failure cases.

**Step 5: decide.** The mixed design costs about the same memory as full sharing. It also gives the three largest tenants a structural boundary and their own tuning.

#### Faded example

Atlas EU has 2 large tenants with 5,000,000 chunks each and 500 tiny tenants with 2,000 chunks each. Use the same $b$ and $h$.

**Given:** total chunks are $10{,}000{,}000 + 1{,}000{,}000 = 11{,}000{,}000$, or about 33.8 GB of vectors.

> [!question] Your step  
> Estimate total memory for (1) an index per tenant and (2) 2 dedicated indexes plus 1 shared index.

> [!check]- Answer & Why  
> (1) $502 \times 40$ MB is about 20.1 GB of overhead, for a total of about **53.9 GB**.
>
> (2) $3 \times 40$ MB is 0.12 GB, for a total of about **33.9 GB**.
>
> The vectors cost the same in both. The whole difference comes from how many times the fixed overhead is paid.

#### Misconception 1: "A shared index with a tenant filter isolates as strongly as separate indexes"

> [!question] Predict  
> In the 15,000,000-chunk shared index, a tiny tenant owns 1,500 chunks. Search takes the top 10 across everyone and removes other tenants' chunks afterward. About how many of the 10 survive?

> [!check]- Answer & Why  
> Selectivity (the fraction allowed) is $1{,}500 / 15{,}000{,}000 = 0.0001$. The rough estimate is $10 \times 0.0001 = 0.001$ chunks, so **usually none survive**.
>
> Expecting 10 survivors would take about 100,000 candidates. This assumes relevant matches are spread evenly across tenants, so real counts will vary.

**Refute.** This is the problem from *How Post-Filtering Leaks* (ch07.it03), now at tenant scale. Post-filtering loses recall, as computed above. It also loses security, because other tenants' text may reach the reranker, logs, or traces before it is removed.

Filtering *during* search fixes that path, but sharing still creates risks:

- **One forgotten code path.** A sidebar, export job, or debugging script can read the whole store.
- **Shared statistics.** If BM25 counts document frequency across all tenants, Company B's documents change Company A's scores, which can reveal something about B's content. Count $N$, document frequency, and average length per tenant.
- **Side channels.** Result counts and response times can depend on other tenants' data or load.
- **Shared structures.** A filtered graph can fragment for a tiny tenant. Jointly trained IVF-PQ centroids and codebooks also let one tenant's data affect another's recall.

**Repair.** A filter is a **rule the code must follow** on every path. A separate index is a **structural boundary** once the correct index is open. Separate indexes are stronger against forgotten filters, but they are not perfect: the code can still open the wrong index, and tenants may still share machines and logs. You also still need ACL filtering among users *inside* one tenant.

#### Build the boundary in one place

This plain-Python sketch uses exact search so the boundary is easy to see. In production, a dedicated entry would hold an HNSW or IVF-PQ index alongside a BM25 index.

```python
def dot(a, b):
    total = 0.0
    for x, y in zip(a, b):
        total += x * y
    return total

# Shared store: one partition per tiny tenant.
shared = {
    "tiny-041": [{"id": "c1", "vec": [1.0, 0.0], "acl": {"hr"}}],
    "tiny-042": [{"id": "c2", "vec": [1.0, 0.0], "acl": {"hr"}}],
}
# Separate structures for large tenants.
dedicated = {
    "big-1": [{"id": "c3", "vec": [0.6, 0.8], "acl": {"eng"}}],
}

def rows_for(tenant):
    if tenant in dedicated:
        return dedicated[tenant]
    if tenant in shared:
        return shared[tenant]
    raise PermissionError("unknown tenant")   # deny by default

def search(principal, query_vec, k):
    rows = rows_for(principal["tenant"])      # tenant boundary
    scored = []
    for row in rows:
        if row["acl"] & principal["groups"]:  # ACL inside the tenant
            scored.append((-dot(query_vec, row["vec"]), row["id"]))
    scored.sort()                             # best first, ties by ID
    return [chunk_id for _, chunk_id in scored[:k]]

alice = {"tenant": "tiny-041", "groups": {"hr"}}
print(search(alice, [1.0, 0.0], 5))           # ['c1']
```

The chunk `c2` has the same vector and group name as `c1`, but Alice never receives it. The `principal` must come from a verified login, never from a tenant ID typed into the request. Make this the only route to stored rows, and apply the same rule to BM25.

For a tiny tenant, scanning its own 1,500 vectors needs about 1.15 million multiply-and-add steps per query ($1{,}500 \times 768$). Exact search is often fast enough at this size and avoids approximate-index misses.

#### Misconception 2: "An index per user scales cleanly"

> [!question] Predict  
> One large tenant has 4,000,000 chunks and 20,000 users. Each user can read 500,000 chunks on average. How much vector memory would one index per user need?

> [!check]- Answer & Why  
> $20{,}000 \times 500{,}000 = 10{,}000{,}000{,}000$ stored copies. At 3,072 bytes each, that is about **30.7 TB**, compared with about 12.3 GB for one copy of each chunk: 2,500 times more.

**Refute.** Users share documents, so per-user indexes copy them again and again. At 40 MB each, 20,000 indexes add about 800 GB of overhead. Removing one group's access to a document may require writes to thousands of indexes, and any that are not yet updated still expose it.

**Repair.** Usually, draw the index or partition boundary at the **tenant**, then enforce user ACLs inside it. The exception is data that is truly private to each user, such as a personal notes app with no sharing. There each user is effectively a tiny tenant, and a partitioned shared index is a natural fit.

#### Noisy neighbors: separate data is not separate capacity

Suppose a large tenant re-ingests millions of chunks, and tiny tenants' p95 latency rises from 80 ms to 900 ms although their own traffic has not changed. The boundary on *data* is intact; the sharing of *resources* is the problem.

Useful responses include:

- Cap each tenant's concurrent queries and ingestion rate.
- Build large indexes on a separate machine, then publish with an atomic snapshot swap.
- Give a very demanding tenant its own machine as well as its own index.
- Track p95 latency per tenant, because a combined figure can hide the victims.

#### Check quality per tenant group

Suppose large tenants send 90% of queries with Recall@10 of 0.95, while tiny tenants send 10% with 0.40. The combined figure is $0.9 \times 0.95 + 0.1 \times 0.40 = 0.895$. It looks healthy while tiny tenants are failing badly.

Report Recall@k and NDCG by tenant size. For a single bad answer, check these in order, using one trace:

| Check | If it fails, look at |
| --- | --- |
| Is the gold evidence intact in a chunk? | Extraction or chunking |
| Is that chunk tagged with the right tenant and ACL? | Ingestion metadata |
| Does exact search over the allowed set find it in either BM25 or dense candidates? | Query analysis, encoder, scoring, or candidate depth |
| Does the approximate dense search keep what exact dense search found? | Index recall or filtered traversal |
| Does it survive fusion, reranking, and the final cutoff? | Ranking or budget |
| It is in the prompt, but the answer is wrong or unsupported? | Generation |

### Contrasting Cases

| Situation | Sensible design | Deciding reason |
| --- | --- | --- |
| 5 banks, 10,000,000 chunks each, contracts require separate storage | Index per tenant | Few indexes, and isolation is required |
| 50,000 hobbyists, 200 chunks each | Partitioned shared index | Per-index overhead and upkeep would dominate |
| Atlas: 3 very large and 2,000 tiny | Mixed | Each group has a different limiting cost |

At $h = 40$ MB, the hobbyists' separate indexes would need 2 TB of overhead for about 30.7 GB of vectors.

**Non-example:** source files sit in separate folders per tenant, but all their vectors go into one unlabelled index and are filtered after top-k. The folders look isolated, but the **search path** is not. This is neither of the two designs.

```mermaid
flowchart LR
  L["Verified login"] --> T{"Which tenant layout?"}
  T -->|"large or contract requires"| D["Its dedicated indexes"]
  T -->|"small"| S["Its shared partition"]
  T -->|"unknown"| X["Deny"]
  D --> F["BM25 and dense search with ACL applied inside"]
  S --> F
  F --> N["Fusion, rerank, prompt"]
```

When a small tenant grows, you can move it: build its dedicated indexes from the source of truth, compare recall and latency, atomically switch which index it uses, then delete and compact the old partition. Updates and permission removals that arrive during the move must reach whichever copy is serving.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why does a forgotten tenant filter have different effects in the two designs?

> [!check]- Answer & Why  
> In a shared index, the structure being searched contains other tenants' data, so a missing restriction can return it. In a dedicated index, the structure holds only one tenant's data, so a missing tenant filter cannot reach another tenant. The separate design can still fail by opening the wrong index, and user ACLs can still be missed inside it.

> [!question] 2. Discrimination  
> Every index is separate, yet tenant B slows down whenever tenant A runs a bulk upload. Is this a data leak, a noisy neighbor, or a ranking failure? Why is it possible?

> [!check]- Answer & Why  
> It is a **noisy neighbor** problem. Separate indexes can still compete for the same processor, memory, or disk. Nothing described shows B receiving A's data or a change in result order.

> [!question] 3. Novel transfer  
> A clinic software company has 4 hospital networks with millions of chunks each and 900 small practices with about 3,000 chunks each. Two small practices require separate storage by contract. Propose a layout and name two measurements you would watch.

> [!check]- Answer & Why  
> Give the 4 hospital networks and the 2 contract-bound practices **dedicated indexes**, and put the other 898 practices in a **partitioned shared index**. Size is one reason to separate a tenant, and a contract is another.
>
> Check that the contract does not also require separate machines. Watch per-tenant p95 latency (to find noisy neighbors) and Recall@k by tenant group (to find failures hidden by the average). Memory and maintenance duration are also sound choices.

> [!question] 4. Spiral link  
> A teammate says: "We post-filter by tenant before showing results, so the shared index is safe and only a bit slower." Give two reasons this is wrong.

> [!check]- Answer & Why  
> First, **recall**: a tiny tenant's chunks may all fall outside the global top-k, leaving nothing after filtering. Second, **exposure**: other tenants' text can reach rerankers, logs, or traces before the filter runs. Restrict the search to the allowed data while it runs, not afterward.

> [!question] 5. Diagnosis  
> A tiny tenant reports a missing answer. The gold chunk is intact and correctly tagged. Exact dense search over that tenant ranks it 2nd, but filtered HNSW never returns it. Where is the failure?

> [!check]- Answer & Why  
> It is a **dense index recall** failure: the representation ranks the chunk well, but filtered graph traversal misses it. For a partition this small, use exact search. A change to the prompt or generator cannot restore evidence that was never retrieved. In a hybrid pipeline, also check why BM25 did not supply it.

### Retention Anchors

**Primitives**

- **Index per tenant:** separate structures, so the boundary is set by which index is opened.
- **Partitioned shared index:** shared system, with every search confined to one tenant's slice.
- **Noisy neighbors and operating cost:** shared resources couple performance, and every extra index adds overhead and upkeep.

**Causal edges**

- More indexes → more fixed overhead and maintenance.
- More sharing → more reliance on correct code and more competition for resources.
- A tiny allowed fraction + post-filtering → few or no survivors.
- A few large tenants + many tiny ones → consider dedicated indexes for the large and partitions for the tiny.

**Refuted misconceptions**

- A tenant filter is **not** equal in strength to a separate index.
- An index per user does **not** scale cleanly when users share documents.
- Post-filtering after top-k preserves **neither** reliable recall nor safety.
