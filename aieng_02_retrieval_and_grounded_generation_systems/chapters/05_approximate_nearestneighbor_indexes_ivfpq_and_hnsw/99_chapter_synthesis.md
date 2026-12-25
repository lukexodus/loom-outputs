## Chapter 5 Synthesis: Approximate Nearest-Neighbor Indexes: IVF-PQ and HNSW

The chapter in one line: **skip or shrink work, measure what you lost against exact search, and keep the simplest index that meets every budget.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Exact scan: N x d work per query"] --> B{"Meets memory and p95 budgets?"}
    B -->|"Yes"| C["Keep flat search"]
    B -->|"No"| D["Approximate index"]

    D --> E["IVF: k-means builds cells"]
    E --> F["nprobe picks cells to scan"]
    F --> G["Loss: true neighbor in a skipped cell"]

    E --> H["PQ: slices become byte codes"]
    H --> I["Table scores are approximate"]
    I --> J["Shortlist R, then exact rescoring"]
    J --> K["Loss: true neighbor cut before R"]

    D --> L["HNSW: layered neighbor graph"]
    L --> M["Beam search with efSearch"]
    M --> N["Loss: route dropped or missing"]

    G --> O["Sweep: index recall and p95 against flat"]
    K --> O
    N --> O
    O --> P["Choose the simplest option within budget"]

    Q["Inserts, deletes, data drift"] --> R["Tombstones and outdated structure"]
    R --> S["Compact, rebuild, then sweep again"]
    S --> O

    T["Permission filter"] -->|"before or during selection"| F
    T -->|"before or during selection"| M

    C --> U{"Flat finds the gold evidence?"}
    P --> U
    U -->|"No"| V["Look upstream: chunking, embedding, lexical"]
```

### Side-by-Side Discrimination Table

**Which index?**

| Index | Use when | Main dial | Typical failure |
| --- | --- | --- | --- |
| Flat | Exact search meets the budget, or the allowed set is small | None | Latency grows with vectors searched |
| IVF-PQ | Memory is tight | `nprobe`, $R$, code bytes | Skipped cells, code error, outdated centroids |
| HNSW | You need low latency and high recall, and can afford vectors plus links in memory | `efSearch` (query), `M` and `efConstruction` (build) | Dead ends, memory cost, tombstone buildup |

**Easily confused pairs**

| A | B | The difference | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| Index recall | Relevance recall | Agreement with exact search vs. gold evidence returned | You tune the index when the embedding is at fault |
| `nlist` | `nprobe` | Cells built vs. cells searched per query | You rebuild when a query setting would do |
| `nprobe` | $R$ | Which codes get scored vs. which scored results get rescored | You widen the wrong stage |
| Table score | Rescored score | Distance to the approximation vs. to the full vector | You trust a slightly wrong order |
| `efSearch` | `efConstruction` | Query effort vs. build effort | You expect a query setting to repair stored links |
| Tombstone | Compaction | Marks as dead vs. removes the dead | You think deleted data is gone |
| Compaction | Rebuild | Cleans entries vs. relearns structure | You expect cleanup to fix data drift |
| Pre-filter or in-search filter | Post-filter | Limits candidates vs. discards after top-`k` | Short or empty result lists |

**A subtlety worth holding:** with exact scoring, raising `nprobe` never lowers index recall. With PQ scores and a fixed $R$, more cells also add more competitors, so a true neighbor *can* be pushed off the shortlist. Measure it.

### Interleaved Practice Set

> [!question] 1. The twice-lost chunk  
> An IVF-PQ index holds 1,000,000 vectors in `nlist` = 1,000 cells. Settings are `nprobe` = 2, $R$ = 50, $k$ = 10.
>
> A chunk ranks 3rd in flat search but is not returned. Its cell has the 4th closest centroid. At `nprobe` = 4, the chunk is scored but ranks 140th by table score.
>
> (a) Why was it lost at each setting? (b) What change gets it into the final results? (c) Assuming 1,000 vectors per list, how many comparisons does `nprobe` = 4 make?

> [!check]- Answer & Why  
> **(a)** At `nprobe` = 2, its cell was never searched. At `nprobe` = 4, it was scored, but 140th is outside $R$ = 50.
>
> **(b)** Keep `nprobe` at 4 or more **and** raise $R$ to at least 140, then rescore exactly. A better code (more bytes) could also raise its table rank. Since it is 3rd in exact search, at most two shortlisted chunks can beat it after rescoring, so it lands in the top 10.
>
> **(c)** $1{,}000 + 4 \times 1{,}000 = 5{,}000$ comparisons: centroids first, then list entries. Rescoring work is extra.
>
> **Why it matters:** one missing chunk can fail at two separate stages. Fixing only the first still leaves it missing.

> [!question] 2. The flat line on the sweep  
> You have 5,000,000 vectors of 768 float32 numbers, and 8 GB of memory for the index. The recall floor is 0.95. IVF-PQ with 96-byte codes and no rescoring gives recall 0.82 at `nprobe` = 32, 64 and 128.
>
> A teammate says: "Switch to HNSW with full vectors." Check that, then propose the next experiment.

> [!check]- Answer & Why  
> **HNSW does not fit as described.** Raw vectors alone need $5{,}000{,}000 \times 768 \times 4 = 15.36$ GB, before any links.
>
> **PQ codes are small:** $5{,}000{,}000 \times 96 = 0.48$ GB, plus IDs, centroids, codebooks and overhead.
>
> **The plateau** shows that searching more cells no longer helps. PQ code error is the likely limit.
>
> **Next experiment:** rescore a shortlist with $R > k$, reading full vectors from disk, and sweep $R$. Also try 192-byte codes (0.96 GB of codes). Record both recall and p95, because each fix has a cost. Neither is guaranteed to reach 0.95 until measured.

> [!question] 3. The revoked reader  
> A shared HNSW index holds 500,000 vectors. Search takes the top 10 and **then** applies permissions. One tenant owns 2% of the vectors.
>
> Separately, a user's access to a document was revoked. The indexer only updates entries whose content hash changed.
>
> Name both bugs and fix them.

> [!check]- Answer & Why  
> **Bug 1: post-filtering.** If permitted vectors are spread evenly through the results, the tenant expects $10 \times 0.02 = 0.2$ results, so most queries return nothing. Filter during search and widen it as needed, or flat search the tenant's 10,000 allowed vectors.
>
> **Bug 2: the revocation never arrives.** A permission change leaves the content hash unchanged. Sync permission changes on their own, and check the source of truth at query time before any text reaches the model.
>
> **Why they differ:** the first loses results the user *should* see. The second exposes results the user *should not* see.

> [!question] 4. Audit the trace  
> Smaller distance is better. The entry point is A, and $k = 1$.
>
| Node | Distance to query | Links |
| --- | --- | --- |
| A | 9 | B, C |
| B | 6 | A, D |
| C | 8 | A, E |
| D | 5 | B |
| E | 1 | C |
>
> A teammate ran `ef` = 1 and `ef` = 2, got D both times, and concluded: "The graph has no path to E." Are they right? What if C is then tombstoned?

> [!check]- Answer & Why  
> **They are wrong.** `ef` is still too small.
>
| `ef` | Beam after expanding A | Beam after expanding B | Result |
| --- | --- | --- | --- |
| 1 | B | D | D |
| 2 | B, C | D, B (C trimmed) | D |
| 3 | B, C (plus A) | D, B, C | E |
>
> With `ef` = 3, A is trimmed when D arrives. C survives, gets expanded, and leads to E.
>
> **Tombstoned C:** the search should still walk through C to reach E, but must not return C. Erasing C without repairing links would cut off E.

### Novel Transfer Challenge

> [!question] The factory that changed its sound  
> A factory system embeds short machine sound clips so technicians can find similar past faults.
>
> - About 200,000 clips arrive each week and expire after 90 days.
> - Technicians may see only their own site.
> - The IVF-PQ centroids and codebooks were trained at launch. Compaction runs nightly.
> - In month 4, a new type of machine was installed.
> - By month 6, index recall has fallen from 0.93 to 0.78.
>
> The team proposes raising `nprobe`. A small site also gets very few results, and one known fault clip is missed **even by flat search**.
>
> Write your investigation plan. Treat the three symptoms separately.

> [!check]- Answer & Why  
> **Symptom 1: falling recall**
>
> 1. Build ground truth by flat search over the **current live** clips, with the same permission filter. Launch-era answers have expired.
> 2. Split recall by old machines and the new type.
> 3. For each lost neighbor, find the stage: cell not probed (`nprobe`), scored but beyond $R$ (raise $R$ or improve codes), or filtered out.
> 4. Rebuild a copy, relearning centroids and codebooks from live data. Compare old and new on the same queries, recording recall and p95.
>
> Drift from the new machines is a strong **hypothesis**, not yet a finding. Compaction removes dead entries but keeps the old centroids and codebooks. `nprobe` may win back some recall at higher latency, but it cannot repair code error.
>
> **Symptom 2: the small site**  
> Check where the site filter runs. If it runs after top-`k`, move it before or during selection. If the site's live set is small, flat search over it may meet the budget and remove ANN loss entirely.
>
> **Symptom 3: flat search also misses**  
> Index dials cannot help. First confirm the clip is live, permitted and actually indexed. Then inspect how audio is cut into clips (the counterpart of chunking) and whether the embedding captures that fault. Matching on metadata such as fault codes may help as a second retrieval route.
>
> **Also check:** expiry must be enforced at query time, not only by the nightly job.
