## Capstone I: Design from Corpus and Workload

### Advance Organizer

**Where you are.** This is unit 78 of 80. You have built and tested each part of a retrieval system separately. Now you get a collection of documents you have never seen, and you must decide how the parts fit **before writing code**. The next unit builds what you design here.

**Four refreshers:**

- **Chunker comparison (ch02.it07):** compare ways of cutting documents by changing one thing at a time and checking whether the answer evidence stays intact.
- **Index tuning (ch05.it09):** choose a vector index against stated limits on size, memory, speed, and recall.
- **Tenant isolation (ch07.it06):** keep each customer's data walled off from the others.
- **Evaluation set (ch09.it01):** score labeled questions group by group (by *slice*), so an average cannot hide a weak group.

**The problem solved.** You are handed three things:

- a **corpus** (the documents),
- **access metadata** (who may read each document),
- a **workload** (the kinds of questions, how often they arrive, and how fast answers are needed).

You will use three new tools:

| New tool | Plain meaning |
| --- | --- |
| **Corpus and workload audit** | Inspecting and counting the documents and questions before choosing anything |
| **Design record with rejected alternatives** | A written list of each decision, the fact that forced it, what you turned down and why, and what would change your mind |
| **Acceptance criteria per stage** | A pass/fail line for each pipeline step, written before you see any results |

> [!question] Entry Prediction  
> Your last project worked well. The documents were clean help articles for one customer. You cut them every 400 tokens, searched by meaning only (dense retrieval), and kept the top 5.
>
> The new corpus has PDF manuals full of tables, error codes such as `E-4471`, and private support tickets from three customers.
>
> Commit to an answer: **which part of the old design breaks, and would the old project's test scores have warned you?**

> [!check]- Answer & Why  
> Several parts can break: cutting can split tables, meaning-based search can confuse similar codes, and nothing stops one customer from retrieving another's tickets.
>
> The old test scores could not warn you. They had no table questions, no code questions, and no second customer. **A score is evidence only about the kinds of documents and questions it was measured on.**

---

### Concrete-to-Abstract Model

#### Concrete: four failures your design must prevent

**Failure 1: the broken table.** A cut every $N$ tokens lands inside a table.

```text
Chunk 17:  | Model  | Max torque (Nm) | Seal part |
---------------- cut ----------------
Chunk 18:  | PX-200 | 45              | S-118     |
```

A search for "PX-200 torque" may return chunk 18. The model sees `45` with no column name and no unit.

**Failure 2: the look-alike code.** A user asks about `E-4471`. Dense retrieval ranks the page for `E-4417` first, because the two pages use almost the same words and the codes barely affect the vector.

**Failure 3: the after-the-fact permission filter.** The system finds the top 10 chunks across all customers, then deletes the forbidden ones. A customer who may read 5% of chunks keeps about $10 \times 0.05 = 0.5$ results on average. If the deletion happens after a reranker or a log has read the text, restricted text has also reached a place it should never be.

**Failure 4: the confident invention.** A user asks for the warranty period of a model the corpus never mentions. The language model predicts a plausible answer, "24 months", with no evidence behind it.

#### Representational: the audit that exposes these risks

Read a random sample of documents, then deliberately open the odd ones: the longest, the scanned, the table-heavy. Do the same with questions.

| Audit question | What to count or test | Decision it drives |
| --- | --- | --- |
| What shapes do documents have? | Share of tables, lists, code, scans; text lost in extraction | Parsing and chunking |
| What do users type? | Share of exact codes, paraphrases, value lookups, unanswerable questions | Retrievers and slices |
| Who may read what? | Number of tenants and groups; share of chunks each user may read | Isolation design |
| How big is it? | Chunks in total, and in the largest set one query searches | Vector index |
| How fast must it be? | p95 target (95% of requests finish within it) | Candidate depth and time limits |
| How does it change? | Updates per day; how fast permission removal must apply | Versioning and re-checks |

#### Representational: the pipeline and where permission applies

```mermaid
flowchart TD
    subgraph OFF["Offline: ingestion"]
        D["Documents + access lists"] --> P["Parse into typed blocks"]
        P --> C["Structural chunks with tenant, groups, version"]
        C --> L["BM25 index"]
        C --> V["Vector index"]
    end
    subgraph ON["Online: one question"]
        U["Verified user and groups"] --> A["Allowed chunk IDs"]
        A --> S1["BM25 search, allowed only"]
        A --> S2["Dense search, allowed only"]
        S1 --> F["Rank fusion"]
        S2 --> F
        F --> R2["Re-check permission at source of truth"]
        R2 --> RR["Cross-encoder rerank"]
        RR --> K["Pack labeled evidence"]
        K --> G["Generate with citations"]
        G --> VAL["Validate: show, repair once, or abstain"]
    end
    L --> S1
    V --> S2
```

**The security invariant** (a rule that must always hold): no chunk the user may not read enters a candidate list, or any later stage.

#### Representational: choosing the vector index

| Index | How it searches | Choose it when | Cost you accept |
| --- | --- | --- | --- |
| **Flat** | Scores every allowed vector | Exact search meets the time limit | Time grows with the number of vectors |
| **HNSW** | Walks a layered graph of neighbor links, keeping `ef` candidates | Exact search is too slow and full vectors plus links fit in memory | Extra memory; tuning; strict filters can break paths through the graph |
| **IVF-PQ** | Searches only the nearest `nprobe` groups of vectors, stored as short codes | Full vectors do not fit in memory | Misses from unsearched groups and from compression; rescoring helps with the latter |

HNSW and IVF-PQ are **approximate** nearest-neighbor (ANN) indexes. They can miss results that exact search would find. Flat search cannot, though the embedding model can still rank the wrong chunk first.

#### Representational: fusion and the two diagnostic scores

BM25 scores and cosine scores are on different scales. **Reciprocal Rank Fusion (RRF)** ignores the scores and adds up positions:

$$
\text{RRF}(c)=\sum_{\text{lists containing } c}\frac{1}{k+\text{rank of } c}
$$

Here $c$ is a chunk and $k$ is a damping constant, commonly started at 60.

- **Recall@k** asks: of the gold (known correct) evidence, what fraction is in the top $k$?
- **NDCG@k** asks: is the relevant evidence near the top? A value of 1 means the best possible order.

#### Abstract: the design invariant

> **Every choice names the audit fact that forced it, the alternative it beat, and the test that could prove it wrong.**

A **design record** holds the first two. **Acceptance criteria** hold the third.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a pump-maintenance assistant

**Step 1: Audit.** These figures are invented for the exercise.

- About 200,000 chunks: 60% from PDF manuals, 30% from support tickets, 10% from web help pages.
- Ownership: 10% shared by everyone, 70% customer A, 18% customer B, 2% customer C. Some tickets are limited to certain staff groups.
- 500 sampled questions: 150 codes or part numbers, 175 symptom descriptions, 100 table values, 50 unanswerable, 25 asking for something the user may not see.
- Target: p95 of 2,500 ms for a validated answer.

*Why first?* Every later choice must point back to one of these lines.

**Step 2: Chunking.** Cut at headings and record boundaries. Pack blocks up to a size limit. Repeat table headers, and also write each specification row as a sentence: "PX-200 maximum torque is 45 Nm; seal part is S-118." Prefix each chunk with its heading path. Split long tickets between messages.

*Why?* The 100 table questions need the value, unit, and column name together. The size limit must fit both the encoder and the cross-encoder, or text is silently cut off.

**Step 3: Two retrievers.** Run BM25 with a tokenizer that keeps `E-4471` whole, and dense retrieval for symptom descriptions. Take 50 from each.

*Why?* "Grinding noise" may share no words with "bearing wear", which favors dense. An exact code favors BM25.

**Step 4: Isolation.**

- **BM25:** one index per customer, holding that customer's chunks plus the shared ones.
- **Vectors:** separate partitions for shared, A, B, and C. A query searches its own partition and the shared one, then merges by cosine score.
- **Staff groups:** apply an allowed-ID set *while* scoring.

*Why?* Word-rarity statistics then come only from that customer's side and shared material. Cosine scores from the same embedding model are comparable across partitions.

**Step 5: Index.** The largest search is customer A plus shared: 160,000 vectors. With 768 numbers per vector, that is about 123 million multiply-and-add steps. All 200,000 vectors at 4 bytes per number take about 614 MB.

Choose **flat**. [Inference] An optimized array library on an ordinary server should handle this within the 150 ms allowed below, but you must measure it.

**Step 6: Fusion and reranking.** Fuse with RRF, rerank the top 50 with a cross-encoder (a model that reads question and chunk together), and keep 6.

Here is why fusion alone is not enough. `G` is the correct `E-4471` chunk and `H` is the `E-4417` page:

| Chunk | BM25 rank | Dense rank | RRF score |
| --- | --- | --- | --- |
| `H` (wrong code) | 2 | 1 | $1/62+1/61 = 0.0325$ |
| `J` | 3 | 2 | $1/63+1/62 = 0.0320$ |
| `G` (correct) | 1 | 8 | $1/61+1/68 = 0.0311$ |

Fusion kept `G` as a candidate but ranked it third. The reranker must lift it.

**Step 7: Time budget and failure behavior.**

| Stage | Time allowed (ms) | If it times out |
| --- | --- | --- |
| Authorization | 20 | **Block.** Never skip. |
| Both searches, in parallel | 150 | Use whichever finished, and record it |
| Fusion | 10 | Fail the request |
| Rerank | 300 | Use RRF order |
| Re-check and packing | 20 | **Block** |
| Generation | 1,800 | Abstain or return an error |
| Validation | 100 | **Block**; never show unchecked text |

These total 2,400 ms. Per-stage p95 values do not add up exactly to the total p95, so measure the total directly. The 300 ms rerank limit assumes your hardware can score 50 pairs in that time.

**Sharding** (splitting an index across machines) is rejected here: the data fits on one. It would add score merging, waiting for the slowest machine, and partial results.

**Step 8: Answering.** Require a citation for each claim. Check that each cited ID was in this request's evidence, that quotes and numbers match, and that the cited text supports the claim. Allow one repair, then abstain. Treat retrieved text as data, never as instructions.

#### The design record

| Decision | Forced by | Rejected, and why | Revisit if |
| --- | --- | --- | --- |
| Structural chunks | Tables are needed for answers | Fixed-size cuts: separate values from headers | Evidence-intact rate fails |
| BM25 + dense | Codes and paraphrases both occur | Dense only: look-alike codes. BM25 only: word mismatch | One retriever adds no unique hits |
| RRF | Scores have different scales | Raw score sum: one scale can dominate | Gold drops out during fusion |
| Partitions, filtered while scoring | Three customers, plus staff groups | Filter after top-k: loses results, fragile security | Tenant count grows greatly |
| Flat vectors | 160,000 largest search | HNSW: tuning not yet needed. IVF-PQ: memory already fits | Search p95 exceeds 150 ms |
| Rerank 50, keep 6 | Look-alikes survive fusion | No reranker: wrong code can stay first | No paired gain, or too slow |
| Citations and abstention | Unanswerable questions occur | Prompt saying "do not guess": nothing checks it | False refusals exceed limit |

One **remaining risk** belongs in the record too: word statistics within a customer still include staff-restricted tickets. This could leak a faint signal between that customer's groups. If that is unacceptable, compute statistics over narrower permission sets.

#### Acceptance criteria per stage

Set these on a tuning half of the questions, then judge on the untouched test half. The numbers are starting proposals, not industry standards.

| Stage | Passes when | Verdict if it fails |
| --- | --- | --- |
| Parsing and chunking | Evidence-intact rate at least 0.98 | Chunking or parsing |
| BM25 and dense combined | Union Recall@50 at least 0.95 **in every answerable slice** | Recall |
| Fusion | Recall@50 of fused list at least 0.93 in every slice | Fusion |
| Rerank | Recall@6 at least 0.90 and NDCG@6 at least 0.80 | Ranking |
| Authorization | **Zero** forbidden chunks at any stage, using planted canary documents and a user-by-document test table | Authorization |
| Generation, given gold evidence | Citation precision at least 0.95; correct abstention at least 0.90; false refusals at most 0.10 | Generation |
| Whole request | p95 at most 2,500 ms | Latency |

The test half has only about 25 unanswerable questions, so one question moves that rate by about 4 points. Treat near misses with caution.

**Reading NDCG.** Two relevant chunks sit at ranks 2 and 5 among the final 6, so Recall@6 is 1.0. Counting each relevant chunk as 1:

$$
\text{NDCG@6}=\frac{1/\log_2 3+1/\log_2 6}{1/\log_2 2+1/\log_2 3}\approx\frac{1.018}{1.631}\approx 0.62
$$

Everything was found, but ordered poorly. This is a ranking problem, not a recall problem.

#### Splitting retrieval failures from generation failures

Follow the gold evidence and find the **first place it disappears**.

```mermaid
flowchart TD
    Z{"Forbidden chunk anywhere?"} -->|yes| ZA["Authorization failure"]
    Z -->|no| Q{"Answerable for this user?"}
    Q -->|no| QA["Should abstain: if it answered, abstention or generation failure"]
    Q -->|yes| A{"Gold intact in a chunk?"}
    A -->|no| AF["Parsing or chunking"]
    A -->|yes| B{"Gold in BM25 or dense top 50?"}
    B -->|no| BF["Recall"]
    B -->|yes| C{"Gold in fused top 50?"}
    C -->|no| CF["Fusion"]
    C -->|yes| D{"Gold in packed evidence?"}
    D -->|no| DF["Reranking or packing"]
    D -->|yes| E{"Answer correct and supported?"}
    E -->|yes| OK["Pass"]
    E -->|no| H{"Correct with gold evidence only?"}
    H -->|no| HG["Generation"]
    H -->|yes| HD["Distracting or conflicting context: inspect ranking and packing"]
```

If you use an ANN index and recall fails, rerun with exact search. If the gold returns, the index missed it. If not, look at the embedding model, the tokenizer, or the chunk text.

#### The query path without wrapper frameworks

"Without wrapper frameworks" means you write the pipeline logic yourself. Low-level array, ANN, and model libraries are still fine. This sketch shows retrieval only. It uses one vector matrix and runs the searches one after another, for readability.

```python
def can_read(user, chunk):
    # One rule, reused everywhere. No matching group means "no".
    same_wall = chunk["tenant"] in (user["tenant"], "shared")
    return same_wall and bool(set(chunk["groups"]) & set(user["groups"]))

def dense_top(query_vec, ids, matrix, allowed, k):
    scores = matrix @ query_vec          # all vectors have length 1
    pairs = [(float(s), cid) for s, cid in zip(scores, ids) if cid in allowed]
    pairs.sort(key=lambda p: (-p[0], p[1]))
    return [cid for _, cid in pairs[:k]]

def rrf(ranked_lists, k=60):
    total = {}
    for ranked in ranked_lists:
        for rank, cid in enumerate(ranked, start=1):
            total[cid] = total.get(cid, 0.0) + 1.0 / (k + rank)
    return sorted(total, key=lambda cid: (-total[cid], cid))

def retrieve(user, question, s):         # s holds data and model functions
    allowed = {cid for cid, c in s["chunks"].items() if can_read(user, c)}
    lexical = s["bm25_search"](question, allowed, 50)   # filters while scoring
    dense = dense_top(s["embed_query"](question), s["ids"], s["matrix"], allowed, 50)
    fused = rrf([lexical, dense])[:50]
    safe = [cid for cid in fused
            if can_read(user, s["current_access"](cid))]  # source of truth
    scored = [(s["rerank_score"](question, s["chunks"][cid]["text"]), cid)
              for cid in safe]
    scored.sort(key=lambda p: (-p[0], p[1]))
    return scored[:6]
```

Your build still needs time limits, parallel searches, per-request trace records with restricted content redacted, and the answer checks. Building `allowed` by scanning every chunk on each request may also be too slow, so measure it.

#### Faded practice: a law firm

**Audit (given):**

- 1,200,000 chunks of contracts from 40 clients. No question may cross clients.
- A typical client holds 2% of chunks; the largest holds 8%.
- Vectors have 768 numbers at 4 bytes each.
- Questions include clause numbers ("Section 14.2"), paraphrases ("can we end this early?"), and "list **every** contract that forbids transfer."

**Partly completed record:**

| Decision | Choice |
| --- | --- |
| Chunking | Cut at clause boundaries, prefix the heading path, and fetch referenced clauses |
| Retrievers | BM25 keeping clause numbers whole, plus dense, fused with RRF |
| Isolation | **You decide** |
| Vector index | **You decide**, and name a rejected alternative |
| "List every contract" | **You decide** |

> [!question] Faded step  
> Fill the three blank rows. Calculate the size of the largest search before choosing an index.

> [!check]- Answer & Why  
> **Isolation:** one partition per client for both indexes, chosen from the verified user's permissions, with re-checks against the source of truth. No question needs to cross clients, so the partition matches the wall.
>
> **Vector index:** the largest search is $1{,}200{,}000 \times 0.08 = 96{,}000$ vectors, about 74 million multiply-and-add steps. Start with flat search and measure it. Reject one shared HNSW graph: a client filter keeping only 2% can leave the graph poorly connected and the search short of results. All vectors together take about 3.7 GB, but **the size of each search, not the total, drives search time here**.
>
> **"List every contract":** top-k retrieval returns a few likely chunks and cannot show that nothing else exists. The negation ("forbids") also needs care. Route this to a full review of the client's contracts, or return a clearly labeled partial answer. Add it as its own evaluation slice.

#### Misconception repair

| Tempting belief | Why it is false | What to do |
| --- | --- | --- |
| "The last design worked, so reuse it." | Its success depended on that corpus, workload, and access rules. The pump and law designs differ because their audits differ. | Audit first; reuse a choice only after its test passes again. |
| "Dense search makes BM25 unnecessary." | Training may never have rewarded telling `E-4471` from `E-4417`. | Score each retriever on each slice and count its unique hits. |
| "Fixed-token cuts are a safe default." | A token count ignores table rows, headers, and clauses. | Use it as a comparison baseline and measure evidence-intact rate. |
| "Filtering after top-k is equivalent." | Forbidden chunks take up the $k$ places. Fetching more gives no guarantee, and any earlier stage may already have read them. | Filter during the search, then re-check. |

For the pump corpus, customer C may read 12% of chunks. Filtering after a top 50 would leave about 6 on average, and possibly none if other customers' chunks score higher.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A trace shows the gold chunk at BM25 rank 1, absent from the dense top 50, and at position 52 after fusion. The model then gives a wrong answer. Which stage gets the verdict? Why can this happen, and what would you test?

> [!check]- Answer & Why  
> **Fusion.** The first retrieval stage found the gold, and fusion's cutoff removed it. The wrong answer is a later effect.
>
> A chunk found only once at rank 1 scores $1/61 \approx 0.0164$. A chunk found by both searches at rank 50 scores $2/110 \approx 0.0182$. RRF therefore favors agreement, sometimes over a single excellent hit.
>
> Test one change at a time on tuning questions: rerank a deeper fused list, reserve a few places for top BM25 hits, or change $k$. Check the time budget and every slice, then confirm on the test half.

> [!question] 2. Design for a new corpus  
> One company has 30 million chunks of programming-interface documentation and source code. Users ask by function name and by plain description. Every query may search nearly all chunks, although a small part is restricted to administrators. Vectors have 768 numbers at 4 bytes each, and one server offers 32 GB of memory.
>
> Sketch the chunking, retrievers, vector index, permission handling, and one rejected alternative. What must be measured before you accept it?

> [!check]- Answer & Why  
> **Chunking:** split code at function boundaries and documentation at headings, keeping names and signatures with their text.
>
> **Retrievers:** BM25 with identifier-preserving tokenization, plus dense, fused by rank and reranked.
>
> **Index:** full vectors need $30{,}000{,}000 \times 3{,}072$ bytes, about 92 GB, so they do not fit. IVF-PQ with 96-byte codes needs about 2.9 GB for codes, plus IDs, group centers, and codebooks. Keep full vectors on disk and rescore a shortlist.
>
> **Permissions:** apply the allowed set while scanning the searched groups, then re-check. Include restricted material in leak tests.
>
> **Rejected:** flat or HNSW over full vectors in memory on this one server, because the vectors alone exceed it. Spreading them over several machines is a possible alternative, with added cost and merging work.
>
> **Measure:** index recall against exact search, gold-evidence recall per slice, the effect of `nprobe`, p95 including disk reads, BM25 memory and time, and leaks. A good code-size calculation does not show that the design passes.

---

### Retention Anchors

**Core primitives**

- **Audit:** count the documents, questions, permissions, size, speed target, and change rate.
- **Design record:** choice, forcing fact, rejected alternative, and reason to revisit.
- **Acceptance criterion:** measure, slice, threshold, and the stage blamed on failure.

**Causal edges**

- Table split from header → value loses meaning → wrong or unsupported answer.
- Look-alike codes → dense confusion → add exact-term retrieval and reranking.
- Filter after top-k → places wasted on forbidden chunks → lost recall.
- Gold missing at one stage → later stages may be unable to recover it → inspect the first loss.
- Gold present but answer wrong → test generation with gold evidence alone.

**Boundary conditions**

- Flat search is a sound choice while measured time fits the budget.
- Exact nearest neighbors are not necessarily relevant chunks.
- Passing averages do not excuse a failing slice.
- Any permission leak fails the design, whatever the other scores.
- A new corpus, workload, or access rule reopens the design record.

**Carry forward:** take your design record and acceptance table into the build.
