## Unaided: Choose and Tune a Vector Index

### Advance Organizer

**Where you are:** Chapter 5, on approximate nearest-neighbor (ANN) indexes. An ANN index is a structure that finds *most* of the closest vectors without comparing the query with all of them.

**What you bring:**

- **IVF-PQ scoring and rescoring (ch05.it05):** search a few cells using compact byte codes, then re-score a shortlist with the full vectors.
- **HNSW (ch05.it07):** walk a layered proximity graph, where `M` sets the links per node and `ef` sets how widely you search.
- **Inserts, deletes, tombstones (ch05.it08):** deleted HNSW entries can linger as marked nodes until you rebuild.
- **Spiral links:** you will count bytes and latency (ch00.it08) to decide whether the approximation bargain (ch05.it01) is worth taking at all.

**Problem solved:** given a corpus size and limits on memory, speed and accuracy, choose an index and prove the choice with measurements.

> [!question] Entry Prediction  
> You have 100,000 chunks with 128-number vectors, 200 MB of memory for the index, daily edits, a p95 limit of 20 ms, and you want at least 0.95 index recall@10.
>
> 1. Which do you choose: flat (compare with every vector), HNSW, or IVF-PQ? Why?
> 2. One tenant owns 2% of the chunks. You search everyone's vectors for the top 10, then discard other tenants' results. About how many results remain?

> [!check]- Answer & Why
>
> 1. **Flat.** It measured a p95 of 2.4 to 4.2 ms over two runs in the test below, with recall of exactly 1. HNSW was much faster, but that is speed you did not need, paid for with a build step and tombstone upkeep.
> 2. **About 0.2 results** (10 × 0.02), if the tenant's chunks are no closer to the query than anyone else's. Most queries return nothing.

### Concrete-to-Abstract Model

#### First: which failures can an index fix?

| What you see | Tempting belief | What is actually wrong | Fix |
| --- | --- | --- | --- |
| A table row is retrieved without its column names | "Fixed-size token splitting is a safe default" | Values were severed from their headers | Structural chunking and header repetition |
| A query for code `E-4012` returns the `E-4021` page | "Dense embeddings cover everything BM25 does" | Look-alike identifiers blur together | Keep BM25 with identifier-preserving tokenization |
| A tenant gets empty results, or restricted text reaches a later step | "Filtering after top-k is harmless" | Allowed results were crowded out, and restricted items entered the pipeline | Apply permissions inside the search |
| The answer states something the evidence does not say | "Better retrieval ends hallucination" | An ungrounded claim at generation | Check claims against evidence; abstain when unsupported |

To locate a failure, follow one known **gold evidence** passage (the text that truly answers the query) and stop at the first "no":

1. Is it intact inside one chunk? If not, fix **chunking**.
2. Is that chunk in the exact (flat) dense top-k or the BM25 top-k? If not, fix the **encoder or tokenizer**, because no dense index setting can help.
3. If exact dense search finds it, does the ANN index also find it? If not, fix **index recall**.
4. Did it reach the prompt? If not, fix **ordering, cutoff or filtering**.
5. It reached the prompt and the answer is still wrong: fix **generation**.

This unit works on step 3, plus the permission filter. BM25 keeps its own index alongside; choosing a dense index does not replace it.

#### The budget: four numbers, written down first

- **Corpus size** $N$: how many chunk vectors you must hold, including expected growth.
- **Memory budget:** how much RAM (working memory) the index may use.
- **p95 limit:** 95% of searches must finish within this time.
- **Recall floor:** the lowest index recall@k you will accept.

Memory can be estimated before building anything. Here $d$ is the numbers per vector (4 bytes each), and $m$ is the PQ code bytes per vector. The example uses $N$ = 10 million and $d$ = 768.

| Index | Approximate bytes | Example |
| --- | --- | --- |
| Flat | $N \times 4d$ | 30.7 GB |
| HNSW, `M`=16 | $N \times (4d + 144)$ | 32.2 GB |
| IVF-PQ, $m$=96 | $N \times (m + 8)$, plus small shared tables | about 1.1 GB |

The 144 bytes of graph links per vector comes from the measurement below. The 8 bytes in IVF-PQ is the stored vector ID. IVF-PQ's figure **excludes** the full vectors needed for rescoring, which can live on disk.

#### The parameter sweep

A **parameter sweep** runs the same queries at several settings of a search-time control and records recall and p95 for each. Use a low-level ANN library, meaning one that only stores and searches vectors. Here that is FAISS: `pip install faiss-cpu numpy`, then save this as `sweep.py` and run `python sweep.py`.

```python
import time, numpy as np, faiss

faiss.omp_set_num_threads(1)
rng = np.random.default_rng(0)
N, D, NQ, K = 100_000, 128, 1000, 10

# Synthetic stand-in for embeddings: 500 topics in 24 hidden directions
P = rng.normal(size=(24, D))
topics = rng.normal(size=(500, 24))
def make(n):
    z = topics[rng.integers(500, size=n)] + 0.6 * rng.normal(size=(n, 24))
    x = z @ P + 0.3 * rng.normal(size=(n, D))
    x /= np.linalg.norm(x, axis=1, keepdims=True)
    return x.astype("float32")
X, Q = make(N), make(NQ)

def run(name, search, truth, mb):
    times, hits = [], 0
    for i in range(NQ):
        t = time.perf_counter()
        ids = search(Q[i:i+1])
        times.append((time.perf_counter() - t) * 1000)
        hits += len(set(ids) & set(truth[i]))
    p50, p95 = np.percentile(times, [50, 95])
    print(f"{name:28s} recall={hits/(NQ*K):.3f} p50={p50:.2f}ms p95={p95:.2f}ms MB={mb:.1f}")

def size_mb(index):
    return faiss.serialize_index(index).nbytes / 1e6

flat = faiss.IndexFlatL2(D); flat.add(X)
truth = flat.search(Q, K)[1]
run("flat", lambda q: flat.search(q, K)[1][0], truth, size_mb(flat))

t = time.perf_counter()
hnsw = faiss.IndexHNSWFlat(D, 16)
hnsw.hnsw.efConstruction = 100
hnsw.add(X)
print(f"HNSW build {time.perf_counter()-t:.0f}s")
mb = size_mb(hnsw)
for ef in [10, 20, 40, 80, 160]:
    hnsw.hnsw.efSearch = ef
    run(f"hnsw M=16 ef={ef}", lambda q: hnsw.search(q, K)[1][0], truth, mb)

t = time.perf_counter()
ivf = faiss.IndexIVFPQ(faiss.IndexFlatL2(D), D, 316, 16, 8)
ivf.train(X); ivf.add(X)
print(f"IVF-PQ build {time.perf_counter()-t:.0f}s")
mb = size_mb(ivf)
for nprobe in [1, 4, 8, 16, 32]:
    ivf.nprobe = nprobe
    run(f"ivfpq nprobe={nprobe}", lambda q: ivf.search(q, K)[1][0], truth, mb)
    def rescored(q):
        cand = ivf.search(q, 100)[1][0]
        cand = cand[cand >= 0]
        d = ((X[cand] - q) ** 2).sum(axis=1)
        return cand[np.argsort(d)[:K]]
    run(f"ivfpq nprobe={nprobe} +rescore", rescored, truth, mb)

# One tenant owns 2% of the corpus
mine = np.sort(rng.choice(N, size=N // 50, replace=False))
allowed = set(mine.tolist())
own = faiss.IndexFlatL2(D); own.add(X[mine])
t_truth = mine[own.search(Q, K)[1]]
hnsw.hnsw.efSearch = 40
run("tenant: post-filter", lambda q: [i for i in hnsw.search(q, K)[1][0] if i in allowed], t_truth, size_mb(hnsw))
run("tenant: own flat index", lambda q: mine[own.search(q, K)[1][0]], t_truth, size_mb(own))
sel = faiss.IDSelectorBatch(mine)
for ef in [40, 160, 640]:
    params = faiss.SearchParametersHNSW(sel=sel, efSearch=ef)
    def filtered(q):
        ids = hnsw.search(q, K, params=params)[1][0]
        return ids[ids >= 0]
    run(f"tenant: in-search hnsw ef={ef}", filtered, t_truth, size_mb(hnsw))
```

Why the key lines are there:

- **The flat search produces `truth`.** Index recall needs exact results to compare against.
- **Queries run one at a time on one thread.** This gives a per-query latency; batch timing would hide the slow ones.
- **The vectors have length 1.** Squared distance therefore ranks them the same way as dot product.

#### What it measured

FAISS 1.16.1, one thread, Intel Xeon at 2.30 GHz. `MB` is the saved index size, used here as an estimate of memory. Your times will differ.

| Setting | Recall@10 | p95 (ms) | MB |
| --- | --- | --- | --- |
| Flat | 1.000 | 2.39 | 51.2 |
| HNSW `ef`=10 / 20 / 40 | 0.928 / 0.984 / 0.996 | 0.06 / 0.08 / 0.11 | 65.6 |
| HNSW `ef`=80 / 160 | 0.999 / 1.000 | 0.17 / 0.32 | 65.6 |
| IVF-PQ codes only, `nprobe`=1 / 4 / 8 | 0.640 / 0.675 / 0.680 | 0.02 / 0.03 / 0.08 | 2.7 |
| IVF-PQ codes only, `nprobe`=16 / 32 | 0.682 / 0.682 | 0.11 / 0.17 | 2.7 |
| IVF-PQ + rescore, `nprobe`=1 / 4 / 8 | 0.910 / 0.971 / 0.987 | 0.09 / 0.12 / 0.15 | 2.7* |
| IVF-PQ + rescore, `nprobe`=16 / 32 | 0.994 / 0.997 | 0.17 / 0.25 | 2.7* |

*Excludes the full vectors. In this run they sat in RAM; reading them from disk would add time that you must measure.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" role="img" style="width:100%;height:auto;color:`#6b7280`" font-family="sans-serif" font-size="12">  
<title>Measured recall versus p95 latency (svg_diagram)</title>  
<text x="340" y="16" text-anchor="middle" fill="currentColor" font-size="13">Recall@10 vs p95, log time scale (svg_diagram)</text>  
<path d="M70 30V300H610" fill="none" stroke="currentColor" />  
<path d="M70 63.75H610" stroke="`#dc2626`" stroke-dasharray="6 4" />  
<text x="605" y="79" text-anchor="end" fill="`#dc2626`">recall floor 0.95</text>  
<g fill="currentColor" text-anchor="end"><text x="62" y="34">1.00</text><text x="62" y="169">0.80</text><text x="62" y="304">0.60</text></g>  
<g fill="currentColor" text-anchor="middle"><text x="70" y="318">0.01 ms</text><text x="250" y="318">0.1 ms</text><text x="430" y="318">1 ms</text><text x="610" y="318">10 ms</text></g>  
<polyline points="210,79 233,41 257,33 292,31 341,30" fill="none" stroke="`#2563eb`" stroke-width="2.5" />  
<g fill="`#2563eb`"><circle cx="210" cy="79" r="3.5" /><circle cx="233" cy="41" r="3.5" /><circle cx="257" cy="33" r="3.5" /><circle cx="292" cy="31" r="3.5" /><circle cx="341" cy="30" r="3.5" /></g>  
<polyline points="242,91 264,50 282,39 292,34 322,32" fill="none" stroke="`#ea580c`" stroke-width="2.5" />  
<g fill="`#ea580c`"><circle cx="242" cy="91" r="3.5" /><circle cx="264" cy="50" r="3.5" /><circle cx="282" cy="39" r="3.5" /><circle cx="292" cy="34" r="3.5" /><circle cx="322" cy="32" r="3.5" /></g>  
<polyline points="124,273 156,249 233,246 257,245 292,245" fill="none" stroke="`#9333ea`" stroke-width="2.5" stroke-dasharray="3 3" />  
<g fill="`#9333ea`"><circle cx="124" cy="273" r="3.5" /><circle cx="156" cy="249" r="3.5" /><circle cx="233" cy="246" r="3.5" /><circle cx="257" cy="245" r="3.5" /><circle cx="292" cy="245" r="3.5" /></g>  
<rect x="493" y="25" width="10" height="10" fill="`#16a34a`" />  
<text x="498" y="50" text-anchor="middle" fill="`#16a34a`">flat (exact)</text>  
<g fill="currentColor"><text x="100" y="345">Solid blue: HNSW</text><text x="250" y="345">Solid orange: IVF-PQ + rescore</text><text x="460" y="345">Dotted: codes only</text></g>  
<text x="340" y="375" text-anchor="middle" fill="currentColor">p95 latency per query (further left is faster, higher is more accurate)</text>  
</svg>

**Read the flat dotted line.** Raising `nprobe` stops helping near 0.68. If unvisited cells were the problem, more probing would keep helping. The remaining loss comes mainly from the approximate byte codes, so rescoring is the fix.

#### The invariant

A setting is **feasible** only if all of these hold on your vectors and queries:

$$
\text{memory} \le \text{budget},\quad \text{p95} \le \text{limit},\quad \text{recall} \ge \text{floor}
$$

Among feasible options, choose the simplest to run.

```mermaid
flowchart TD
    A[Write down N, memory, p95, recall floor] --> B{Flat fits memory and meets p95?}
    B -- Yes --> F[Use flat]
    B -- No --> C{HNSW vectors plus links fit in memory?}
    C -- Yes --> D[Sweep efSearch]
    D --> E{A setting meets floor and p95?}
    E -- Yes --> H[HNSW is a candidate]
    E -- No --> R[Rebuild with other M or efConstruction, or try IVF-PQ]
    C -- No --> I[Sweep IVF-PQ nprobe, with rescoring]
    R --> I
    I --> J{A setting meets all budgets?}
    J -- Yes --> K[IVF-PQ is a candidate]
    J -- No --> L[Change the build or revisit a budget]
```

If both HNSW and IVF-PQ qualify, compare build time and how each copes with your edits and deletes.

The recall floor here is **index** recall: agreement with exact search. It does not show that the results answer the question. Choose the floor by checking how hit rate on gold evidence changes as index recall drops.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: tight memory

**Workload:** the measured corpus, 10 MB of RAM for the index, full vectors allowed on disk, p95 at most 1 ms, recall floor 0.95.

1. **Rule out by memory first**, because it needs only arithmetic. Flat needs 51.2 MB and HNSW 65.6 MB, so both fail.
2. **Check IVF-PQ memory.** It needs 2.7 MB, which fits.
3. **Sweep codes only.** Recall levels off at 0.682. More `nprobe` cannot reach the floor.
4. **Add rescoring and sweep again.** `nprobe`=4 passes at 0.971.
5. **Leave some margin.** Pick `nprobe`=8: recall rises to 0.987 for 0.03 ms more. Real queries can drift from the test queries.
6. **State what is still unproven.** Each query rereads 100 full vectors. Before shipping, rerun with those vectors on the real disk.

**Defence:** "IVF-PQ with `nprobe`=8 and 100 rescored candidates fits 10 MB and measured 0.987 recall at 0.15 ms p95, pending a disk-read test."

#### Faded practice: the 2% tenant

**Budget:** recall floor 0.95, p95 at most 2 ms. Recall is measured against exact search *within the tenant's chunks*.

| Method | Recall@10 | p95 (ms) | Index MB |
| --- | --- | --- | --- |
| Shared HNSW, filter afterwards | 0.018 | 0.12 | 65.6 shared |
| Tenant's own flat index | 1.000 | 0.03 | 1.0 extra |
| Shared HNSW, filter in search, `ef`=40 | 0.449 | 0.12 | 65.6 shared |
| Same, `ef`=160 | 0.683 | 0.36 | 65.6 shared |
| Same, `ef`=640 | 0.975 | 1.49 | 65.6 shared |

- Step 1 (done): post-filtering fails the recall floor.
- Step 2 (done): in-search filtering uses a **selector**, a list of permitted IDs that the search must respect.

> [!question] Your step  
> Step 3: Which settings are feasible? Which do you choose, and why does the shared graph need such a large `ef`?

> [!check]- Answer & Why  
> Two are feasible: the tenant's own flat index, and in-search HNSW at `ef`=640. Choose **the flat index**: it is exact and about 50 times faster here, for 1 MB of extra memory.
>
> [Inference] Only about 2 in 100 graph nodes are permitted, so a narrow candidate beam meets few allowed results. A wider beam examines far more nodes.
>
> If a tenant owned 80% of the corpus, this could reverse: filtering would remove little, while a separate flat index would be large. Measure that case separately.

#### Enforcing permissions inside the search

This function uses one flat index per tenant and applies the document ACL within it. `tenants` maps a tenant name to its index, chunk IDs and ACL groups, all in matching row order.

```python
def search_for(user, q, k=10):
    index, chunk_ids, acls = tenants[user["tenant"]]   # one index per tenant
    ok = [row for row, groups in enumerate(acls) if groups & user["groups"]]
    if not ok:
        return []
    sel = faiss.IDSelectorBatch(np.array(ok, dtype="int64"))
    rows = index.search(q, k, params=faiss.SearchParameters(sel=sel))[1][0]
    return [chunk_ids[r] for r in rows if r >= 0]
```

`user` must come from your server's sign-in check, never from the query text or the model's output. Apply the same permission rule to the BM25 search, or restricted text can enter through that path. A changed ACL must also reach these stored copies within your allowed staleness window.

#### Misconception repair: "HNSW is right for every workload"

HNSW had an excellent curve above, yet a curve shows only speed against recall. It can still be the wrong choice:

- **Small corpus or loose p95:** flat already meets the limit, with exact results and no graph to maintain.
- **Tight memory:** this HNSW index keeps every full vector *and* its links.
- **Narrow permission filter:** the tenant's own flat index beat the shared graph.
- **Frequent deletes:** tombstones can erode quality until a rebuild, so sweep again after realistic churn (repeated inserts and deletes).

HNSW earns its place when exact search is too slow, the graph fits in memory, and the measured curve meets your floor.

### Exit Check (Production & Transfer)

> [!question] 1. Choose for a new workload  
> You have 8 million chunks, $d$=768, 16 GB of RAM for the index, fast local disk, a p95 limit of 100 ms and a recall floor of 0.95. Which index do you test first? Show the arithmetic.

> [!check]- Answer & Why
>
> - Flat: 8M × 3,072 bytes = 24.6 GB. Too large.
> - HNSW: 8M × (3,072 + 144) = 25.7 GB. Too large.
> - IVF-PQ with $m$=96: 8M × 104 = 0.83 GB, plus small shared tables. It fits.
>
> Test **IVF-PQ with rescoring from disk**. Memory makes it the candidate; only a sweep can show that it meets recall and p95. [Inference] Flat would also be far too slow: scaling 2.4 ms by the 480-fold increase in $N \times d$ gives over 1 second.

> [!question] 2. Explain a plateau  
> In a hypothetical run of that system, codes-only recall is 0.81 at `nprobe`=32 and still 0.81 at 128. Explain why, and give two experiments.

> [!check]- Answer & Why  
> Probing more cells adds candidates but does not make their code-based distances more accurate. The plateau points to code error.
>
> Experiment A: rescore a shortlist with full vectors, and vary its size. For 100 candidates, that reads about 0.3 MB from disk per query, so measure p95.
>
> Experiment B: use more bytes per code, such as $m$=192, rebuild, and check memory again. Change one thing at a time.

> [!question] 3. Spot the flaw  
> The 8 million chunks belong to 200 tenants of 40,000 each. A teammate says, "Flat was best for the 2% tenant, so keep a flat index in RAM for every tenant." What happens?

> [!check]- Answer & Why  
> Each index is small (40,000 × 3,072 bytes = 123 MB), but 200 of them total **24.6 GB**, exceeding 16 GB. Splitting a corpus does not shrink its vectors.
>
> Alternatives to measure include per-tenant IVF-PQ with rescoring, loading tenant indexes only when needed (including the first-load delay), or exact search over one tenant's vectors read from disk. A winner for one tenant is not automatically affordable for all of them.

> [!question] 4. Diagnose  
> A user asks about error `TX-4097` and gets the `TX-4079` page. Exact flat search returns the same wrong page, although an intact chunk for `TX-4097` exists. Should you raise `nprobe` or `ef`? What should you check?

> [!check]- Answer & Why  
> No. Those settings bring ANN results closer to exact dense results, and the exact results are already wrong. The fault is in dense retrieval of look-alike identifiers. Check that BM25 keeps `TX-4097` as one token, uses the same tokenization at indexing and query time, and returns the gold chunk.

### Retention Anchors

**Core primitives**

- **Budget:** $N$, memory, p95 limit, recall floor.
- **Sweep:** same queries, several settings, record recall and p95 against exact results.
- **Choice:** flat, HNSW or IVF-PQ, whichever simplest option meets every budget.

**Causal edges**

- More `ef` or `nprobe` → more candidates examined → usually higher recall and higher latency.
- PQ code error → recall plateau → rescoring or more code bytes.
- Narrow filter on a shared graph → few permitted candidates → recall falls unless the search widens.
- Post-filtering → allowed results crowded out → empty or short result lists.

**Boundary conditions**

- These measurements come from synthetic 128-number vectors. Repeat them with your own encoder and queries.
- Timings depend on hardware, threads and load. Memory estimates exclude your text, metadata and working overhead.
- Sweep again when the corpus, encoder, filters or churn pattern changes.
- No dense index setting repairs broken chunks, a weak embedding or an ungrounded answer.

**Next:** you now have a dense result list and a BM25 result list. The next unit asks why their scores cannot simply be added.
