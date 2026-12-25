## Unaided Build: The Hybrid Retriever

### Advance Organizer

**Goal.** Build a query path that searches a lexical index and a dense index, combines the results by chunk ID, and never mixes two versions of your documents.

- **Lexical** search (BM25) scores chunks by the terms they share with the query.
- **Dense** search compares vectors. It usually uses **ANN** (approximate nearest neighbor) search, which trades a little exactness for speed.

**Refreshers**

- **Copies and staleness:** an index is a derived copy of your documents, so it can lag behind the source of truth.
- **Vector index choice:** you pick flat, IVF-PQ or HNSW to fit your corpus size, memory, latency and recall limits.
- **Reciprocal Rank Fusion (RRF):** each list gives a chunk $1/(k + \text{rank})$, and the contributions are summed.

**Use this procedure when** queries mix exact identifiers (error codes, part numbers) with everyday paraphrases.

#### Four failures this design has to face

| What you see | Naive choice behind it | Where to look |
| --- | --- | --- |
| A table row arrives without its column names | Fixed-size token splitting | Chunking |
| A passage with similar meaning outranks the exact code | Dense search only | Retrieval |
| Another tenant's text appears in the trace, or results come up short | Permission filter applied after top-k | Retrieval access control |
| The answer says something no supplied chunk says | Trusting the model to stay grounded | Generation |

The first one looks like this. A fixed-size cut can split a table so that the second piece reads:

```text
breaker | | E-4012 | Shut the inlet valve |
```

The `Code | Action` header stayed in the previous piece. Fixed-size splitting is therefore **not a safe default**. Cut at structural boundaries, and repeat the header when a table spans several chunks. Neither index can restore context that the chunk lost.

> [!question] Entry Prediction  
> Version 1 of a manual says "Restart the pump after 5 minutes." Version 2 says "Do not restart. Call service." Chunk IDs are content hashes. The BM25 index has been rebuilt from version 2, but the vector index still holds version 1. Both searches find their chunk. What does the fused list contain?

> [!check]- Answer & Why  
> It contains **both instructions**. Different text gives a different content hash, so merging by ID sees two unrelated chunks. The model receives contradictory evidence, and no error is raised.
>
> Two separately built indexes **do not stay in sync on their own**. Each has its own build job, its own failures and its own delete mechanism (removing postings versus tombstoning graph entries).

### Conceptual Why + Worked Example

#### Three new ideas

**1. Parallel fan-out to two indexes.** *Fan-out* means sending one query to several places at once. Neither search needs the other's output, so both can start immediately. A **thread** is a separate line of execution inside one program. If each branch spends its time waiting, two threads take about as long as the slower branch, not the sum of both.

**2. Merge and deduplicate by chunk ID.** Keep one dictionary entry per chunk ID. When both lists return that ID, add its two RRF contributions to the same entry. BM25 scores and vector similarities are on incompatible scales, so only the ranks are used.

**3. Versioned snapshot with atomic swap.** A **snapshot** is one object holding everything built from one frozen set of chunks: the chunk records, postings, lengths, vector index, row-to-ID map and encoder. You never edit it after publishing. To update, build a complete new one, then point one variable at it. **Atomic** means all-or-nothing: a reader gets the old object or the new one.

```mermaid
flowchart TD
    C["Frozen chunk set, version 2"] --> P["Postings and lengths"]
    C --> V["Vectors and ANN index"]
    P --> S["Complete snapshot 2"]
    V --> S
    S -->|"atomic swap"| R["current"]
    Q["Query, tenant, groups"] --> O["Read current ONCE"]
    R --> O
    O --> A["Allowed chunk IDs"]
    A --> L["BM25 search"]
    A --> D["ANN search"]
    L --> M["Merge by chunk ID with RRF"]
    D --> M
    M --> T["Top k plus trace"]
```

#### Step 1: build both indexes from one list

Install with `pip install hnswlib numpy`. The encoder below is a **toy stand-in** for a real model. It counts words from three topics and is deliberately blind to error codes.

```python
import re, math
from concurrent.futures import ThreadPoolExecutor
import numpy as np
import hnswlib

def tokenize(text):   # keeps "e-4012" as one token
    return re.findall(r"[a-z0-9]+(?:-[a-z0-9]+)*", text.lower())

class ToyEncoder:
    TOPICS = [{"hot", "warm", "cool", "overheating"},
              {"clogged", "filter", "cartridge"},
              {"supplier", "pricing", "margins"}]
    def passage(self, text):
        words = set(tokenize(text))
        # the constant 0.5 prevents an all-zero vector
        v = np.array([len(words & t) for t in self.TOPICS] + [0.5], dtype=np.float32)
        return v / np.linalg.norm(v)
    query = passage   # a real model may need different formats here

class Snapshot:
    def __init__(self, version, chunks, encoder):
        self.version, self.encoder = version, encoder   # encoder travels with its vectors
        self.chunks = {c["id"]: c for c in chunks}
        assert len(self.chunks) == len(chunks), "duplicate chunk ID"
        self.row_to_id = [c["id"] for c in chunks]      # hnswlib labels are integers
        self.postings, self.length = {}, {}
        for c in chunks:
            tokens = tokenize(c["text"])
            self.length[c["id"]] = len(tokens)
            for t in tokens:
                p = self.postings.setdefault(t, {})
                p[c["id"]] = p.get(c["id"], 0) + 1
        self.avgdl = sum(self.length.values()) / len(chunks)
        vectors = np.stack([encoder.passage(c["text"]) for c in chunks])
        self.ann = hnswlib.Index(space="ip", dim=vectors.shape[1])
        self.ann.init_index(max_elements=len(chunks), M=16, ef_construction=100)
        self.ann.add_items(vectors, np.arange(len(chunks)))
        self.ann.set_ef(50)
```

#### Step 2: search only what the user may see

Both functions receive the same `allowed` set and apply it **while choosing candidates**.

```python
def bm25_search(snap, query, allowed, k, k1=1.2, b=0.75):
    N, scores = len(snap.row_to_id), {}
    for term in set(tokenize(query)):
        posting = snap.postings.get(term, {})
        idf = math.log(1 + (N - len(posting) + 0.5) / (len(posting) + 0.5))
        for cid, tf in posting.items():
            if cid in allowed:
                norm = k1 * (1 - b + b * snap.length[cid] / snap.avgdl)
                scores[cid] = scores.get(cid, 0.0) + idf * tf / (tf + norm)
    return sorted(scores, key=lambda c: (-scores[c], c))[:k]

def dense_search(snap, query, allowed, k):
    rows = {r for r, cid in enumerate(snap.row_to_id) if cid in allowed}
    k = min(k, len(rows))   # hnswlib raises an error if it cannot return k
    if k == 0:
        return []
    q = snap.encoder.query(query).reshape(1, -1)
    found, _ = snap.ann.knn_query(q, k=k, num_threads=1,
                                  filter=lambda r: r in rows)
    return [snap.row_to_id[r] for r in found[0]]
```

#### Step 3: fan out, merge, swap

```python
def rrf_merge(ranked_lists, damping=60):
    fused = {}                               # one entry per chunk ID
    for ranked in ranked_lists:
        for rank, cid in enumerate(ranked, start=1):
            fused[cid] = fused.get(cid, 0.0) + 1 / (damping + rank)
    return sorted(fused, key=lambda c: (-fused[c], c)), fused   # fixed tie-break

class HybridRetriever:
    def __init__(self, snapshot):
        self.current = snapshot
        self.pool = ThreadPoolExecutor(max_workers=8)   # shared by all queries

    def publish(self, new_snapshot):
        self.current = new_snapshot          # the swap: one assignment

    def search(self, query, tenant, groups, k=3):
        snap = self.current                  # read ONCE, then use only snap
        allowed = {cid for cid, c in snap.chunks.items()
                   if c["tenant"] == tenant and c["acl"] & groups}
        lexical = self.pool.submit(bm25_search, snap, query, allowed, k)   # start
        dense = self.pool.submit(dense_search, snap, query, allowed, k)    # start
        trace = {"version": snap.version,
                 "bm25": lexical.result(), "dense": dense.result()}        # wait
        order, _ = rrf_merge([trace["bm25"], trace["dense"]])
        trace["fused"] = order[:k]
        return [snap.chunks[c] for c in order[:k]], trace
```

In the standard CPython build, a **global interpreter lock** lets only one thread run Python code at a time. This toy therefore gains little speed. The gain appears when branches wait on a network or run native code that releases the lock.

#### Step 4: run it

```python
def chunk(cid, tenant, group, text):
    return {"id": cid, "tenant": tenant, "acl": {group}, "text": text}

CHUNKS = [
    chunk("a1", "acme", "staff", "Error E-4012: pump seal overheating, check the filter."),
    chunk("a2", "acme", "staff", "Error E-4021: pump filter clogged, swap the cartridge."),
    chunk("a3", "acme", "staff", "If the motor gets too warm, stop it and let it cool."),
    chunk("a4", "acme", "finance", "Supplier pricing and margins for overheating pump seals."),
    chunk("b1", "bolt", "staff", "Error E-4012 on Bolt pumps means a sensor fault."),
]

retriever = HybridRetriever(Snapshot(1, CHUNKS, ToyEncoder()))
hits, trace = retriever.search("pump E-4012 running hot", "acme", {"staff"})
print(trace)
```

| List | Rank 1 | Rank 2 | Rank 3 |
| --- | --- | --- | --- |
| BM25 | a1 | a2 | none |
| Dense | **a3** | a1 | a2 |
| Fused | a1 (0.03252) | a2 (0.03200) | a3 (0.01639) |

- **Dense does not replace BM25.** It ranks a3 above the chunk containing the exact code. The toy exaggerates a real weakness: identifier blur.
- **BM25 does not replace dense.** a3 shares no term with the query, so only dense finds it.
- **Fusion rewards agreement, not correctness.** The wrong-code chunk a2 appears in both lists, so it beats the helpful a3.

#### Why filtering afterwards fails

Run the same query over all chunks, keep the top 3, and only then remove forbidden ones:

| Stage | Result |
| --- | --- |
| BM25, unfiltered | a1, **b1**, a2 |
| Dense, unfiltered | a3, a1, **b1** |
| Fused top 3 | a1, **b1**, a3 |
| After filtering | a1, a3 |

You asked for three and got two. The permitted chunk a2 was lost. Bolt's text had also already reached the fusion stage, where a log or bug could expose it. **Post-filtering preserves neither recall nor security.**

#### Step 5: locate a failure

The **gold evidence span** is the source passage that really answers the question. Check the stages in order:

```python
def diagnose(trace, gold_ids, answer_ok):
    gold = set(gold_ids)        # chunks that hold the whole gold span
    if not gold:
        return "chunking"
    if not gold & set(trace["bm25"] + trace["dense"]):
        return "recall"
    if not gold & set(trace["fused"]):
        return "ranking"
    return "no failure" if answer_ok else "generation"
```

This assumes one chunk can hold the span and that the test user is allowed to see it. For example, suppose the prompt holds a1, a2 and a3, and the model answers "Replace the pump seal." None of them says that. The claim is ungrounded. If gold was in the prompt, this is a generation failure, and changing the index is the wrong fix.

### Faded Example

> [!question] Fill the five blanks  
> `refresh` must publish only a tested snapshot. `to_parents` handles "match a child, read its parent" for one ranked list before fusion.
>
> 
>
```python
def refresh(retriever, chunks, encoder, gold_query, gold_span):
    old = retriever.current
    new = ____(1)____
    found = bm25_search(new, gold_query, set(new.chunks), 3)
    assert any(____(2)____ for c in found), "golden test failed"
    ____(3)____

def to_parents(ranked_children, parent_of):
    seen, parents = set(), []
    for cid in ranked_children:
        pid = ____(4)____
        if ____(5)____:
            seen.add(pid)
            parents.append(pid)
    return parents
```
>
> What do users see if the assertion fails?

> [!check]- Answer & Why
>
> 1. `Snapshot(old.version + 1, chunks, encoder)`. Both indexes are built from the same list.
> 2. `gold_span in new.chunks[c]["text"]`. Test for the evidence text, because content-hash IDs change when text changes.
> 3. `retriever.publish(new)`. Publishing comes last.
> 4. `parent_of[cid]`
> 5. `pid not in seen`. This keeps the parent's best rank. Without it, two children at ranks 1 and 2 would give one parent two RRF contributions from a single retriever, which would look like agreement between retrievers.
>
> If the assertion fails, `publish` never runs and users keep getting the old, internally consistent snapshot. It is stale but not mixed. In production, use an explicit `if` and `raise`, because Python's `-O` option removes `assert` statements.

### Boundary Conditions & Failure Modes

| Situation | What breaks | Response |
| --- | --- | --- |
| `search` reads `self.current` twice | A swap between reads mixes versions | Read once and pass `snap` everywhere |
| Code edits a published snapshot | Running queries see half an update | Build a new one |
| Two refresh jobs run together | An older build can publish last | Allow one builder at a time |
| Large corpus or frequent changes | Full rebuilds are slow, and old and new both occupy memory | Budget for two copies, or design incremental updates with their own consistency rules |
| Access is revoked after the build | The snapshot's ACL copy is stale | Check permissions against the current source of truth |
| Tenants share BM25 statistics | One tenant's documents change another's scores | Build separate indexes per tenant if isolation requires it |
| Filtered ANN search | It may miss allowed neighbors | Measure index recall against exact results with the filter on |
| Indexes live in separate processes | One Python assignment cannot swap both | Use a shared version pointer (see the exit check) |

#### A hidden merge bug

Hashing only the text gives identical boilerplate from two tenants the same ID. Merging then combines two different records, possibly with the wrong permissions. Include identity in the hash:

```python
import hashlib

def chunk_id(tenant, doc_id, text):
    key = "\x1f".join([tenant, doc_id, text])   # separator avoids accidental joins
    return hashlib.sha256(key.encode()).hexdigest()[:16]
```

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: fuse and diagnose  
> BM25 returns `d2, d5, d7`. Dense returns `d9, d5, d2`. Use damping 60. The prompt takes the first two fused chunks. Only d9 holds the gold span, and the answer is wrong. Give the fused order and name the failing stage.

> [!check]- Answer & Why
>
> - d2: $1/61 + 1/63 = 0.03227$
> - d5: $1/62 + 1/62 = 0.03226$
> - d9: $1/61 = 0.01639$
> - d7: $1/63 = 0.01587$
>
> The order is **d2, d5, d9, d7**. This is a **ranking** failure. The gold chunk exists and dense found it first, so chunking and recall worked. It fell below the two chunks that reached the prompt, because each of those got votes from both lists.

> [!question] Problem 2: transfer  
> A help desk runs its BM25 server and vector server as separate processes. The nightly job writes new files and restarts one server, then the other. For a few minutes, answers cite deleted ticket text. Design an update that never mixes versions.

> [!check]- Answer & Why
>
> 1. Build both indexes from one frozen chunk set and label them with the same version number.
> 2. Have each server load the new version **alongside** the old one.
> 3. Test both new indexes.
> 4. Only then change one shared pointer that names the live version. It could be a single database row, or a small file replaced with `os.replace`, which swaps a file in one step on the same filesystem.
> 5. At the start of each query, read the pointer **once** and send that version number to both servers.
> 6. Retire the old version after the queries using it have finished.
>
> Restarting one server after the other fails because the live version is decided in two places at two different times. One pointer makes it a single decision. For urgent deletions or revocations, also check the current source of truth at query time, because a consistent snapshot can still be stale.

### Retention Anchors

**Decision triggers**

- Exact codes and paraphrases in one workload: run BM25 and dense search.
- A wrong answer: check chunk, then retriever lists, then fused list, then generation.
- Any index update: build all of it, test it, then swap once.

**Invariants**

- One query uses one version from start to finish.
- Permission filtering happens inside both searches, before fusion.
- One chunk ID means one record, with one owner and one text.

**Error traps**

- "Dense search covers keywords too."
- "Filtering after top-k is equivalent."
- "Both indexes are rebuilt nightly, so they match."
- "It appeared in both lists, so it must be relevant."
