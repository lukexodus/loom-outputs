## Tracing and Regression Gates

### Advance Organizer

A field engineer asks your system, "Max torque for AX-4410-B?" It returns a confident, cited, wrong figure. The complaint reaches you three days later. Since then the index has been rebuilt twice, and your log holds only `200 OK, 1840 ms`. You know the answer was bad, but not which stage made it bad.

**Goal:** record enough about each request to re-run it stage by stage, keep restricted text out of the logs, and block any change that brings back a known failure.

**What you already have:**

- **Failure attribution (ch09.it04):** follow the gold evidence through the stages and find the first one where it is lost or damaged.
- **Noise in small eval sets (ch09.it05):** compare results query by query, because a small change in an average can be chance.
- **Gold evidence and Recall@k (ch01.it06):** gold evidence is the source passage that answers the query. Recall@k is the share of it found in the top $k$ results.
- **Post-filtering leaks (ch07.it03):** removing forbidden chunks after search lets restricted text or statistics reach places they should not.

**When this procedure applies:** any retrieval system that will change after launch, or whose users will report bad answers.

> [!question] Entry Prediction  
> A team writes the full prompt and answer of every request into one shared log. At launch, the system passed 86 of 100 test queries.
>
> 1. What is wrong with the log, even though it makes debugging easy?
> 2. Nobody changes the code for six months. Is 86 of 100 still a fair description of quality?

> [!check]- Answer & Why
>
> 1. The prompt contains retrieved chunk text. Anyone who can read the log can now read documents their access-control list (ACL) would deny them. The log is an unguarded copy of your corpus, and it may outlive deletions and revoked access.
> 2. Not necessarily. The score describes those 100 queries, on that corpus, with those model versions. Users, documents and permissions can all change while your code stays the same.

### Conceptual Why + Worked Example

#### Three terms

| Term | Plain meaning | Why you need it |
| --- | --- | --- |
| **Replayable, redacted request trace** | A record of what each stage did, which lets you re-run the request. "Redacted" means sensitive text is left out. | To diagnose a past answer |
| **Regression suite as a release gate** | A saved set of test cases. A *regression* is something that worked and now fails. A *release* is putting a change live. The *gate* blocks the release if the cases fail. | To stop old failures returning |
| **Workload drift** | The queries, documents or permissions in real use move away from what your tests sampled. | To know when a passing gate has stopped meaning much |

#### Store pointers, not text

A trace can point to evidence without copying it.

| Put in the general log | Keep out of the general log |
| --- | --- |
| Request ID, user ID, tenant, groups | Query text |
| Chunk IDs, ranks, scores per stage | Chunk text |
| Index, model, analyzer and prompt versions | The assembled prompt |
| Settings: $k_1$, $b$, `nprobe` or `efSearch`, rank fusion $k$, depth, cutoff | The model's answer |
| Latency, timeouts, fallbacks, check results | Error messages, which can quote their input |
| Keyed fingerprints of text |  |

A **keyed fingerprint** is a hash computed with a secret key. It tells you whether a text is unchanged. A plain hash of a short text can be guessed: hash every likely salary figure and see which one matches. With a secret key, an outsider cannot run that test.

Replay also needs the query, and diagnosis often needs the original answer. Put these two in a separate **replay vault**: a restricted, tenant-scoped store with short retention. A person may open an entry only if they are authorized for every chunk that was in its context.

```mermaid
flowchart TD
    Q["Query + verified principal"] --> A["Allowed-ID set"]
    A --> B["BM25"]
    A --> D["ANN dense"]
    B --> F["Rank fusion + depth cut"]
    D --> F
    F --> R["Rerank + cutoff"]
    R --> C["Pack context"]
    C --> G["Generate"]
    G --> V["Verify or abstain"]
    B -. "IDs, scores" .-> L[("General log: no text")]
    D -. "IDs, scores" .-> L
    F -. "IDs, scores" .-> L
    R -. "IDs, scores" .-> L
    C -. "IDs, fingerprints" .-> L
    V -. "check results" .-> L
    G -. "query, draft answer" .-> X[("Replay vault: restricted")]
```

#### Worked example, step 1: instrument the hybrid pipeline

Each stage function below is one you built earlier, passed in through `parts`. Each returns `(hits, fallback)`, where a hit is a dictionary with `id`, `score` and `text`. The two searches run one after the other here for readability; in service they fan out in parallel.

```python
import hmac, hashlib, time

class LeakError(Exception):
    pass

def fingerprint(text, key):
    return hmac.new(key, text.encode("utf-8"), hashlib.sha256).hexdigest()

def answer(req, parts, key):
    who = req["principal"]
    allowed = parts["allowed_ids"](who)            # deny by default
    trace = {"request_id": req["id"], "principal": who,
             "versions": parts["versions"],        # snapshot, models, settings
             "query_fp": fingerprint(req["query"], key), "stages": []}

    def run(name, stage, *args):
        start = time.perf_counter()
        hits, fallback = stage(*args)
        ms = round(1000 * (time.perf_counter() - start), 1)
        if any(h["id"] not in allowed for h in hits):   # leak check per stage
            trace["leak_stage"] = name
            raise LeakError()
        trace["stages"].append({"name": name,
            "ids": [h["id"] for h in hits],             # pointers only
            "scores": [round(h["score"], 5) for h in hits],
            "ms": ms, "fallback": fallback})
        return hits

    try:
        q = req["query"]
        lex = run("bm25", parts["bm25"], q, allowed)    # filter during scoring
        dense = run("ann", parts["ann"], q, allowed)    # filter during traversal
        fused = run("fused", parts["fuse"], lex, dense) # RRF, dedupe, depth cut
        top = run("rerank", parts["rerank"], q, fused)
        ctx = run("context", parts["pack"], top)
        trace["context"] = [{"id": c["id"], "fp": fingerprint(c["text"], key)}
                            for c in ctx]
        draft = parts["generate"](q, ctx)
        parts["vault"](req["id"], q, draft, [c["id"] for c in ctx])
        result = parts["verify"](draft, ctx)            # citations, abstention
        trace["outcome"] = {"kind": result["kind"], "cited": result["cited"],
                            "checks": result["checks"]}
        return result["shown_text"]
    except Exception as err:
        trace["error"] = type(err).__name__             # never str(err)
        raise RuntimeError("request failed: " + req["id"]) from None
    finally:
        parts["log"](trace)                             # logged even on failure
```

Why each choice matters:

- **`allowed` goes into both searches.** Post-filtering would lose results. With a top 10 and a user allowed to see 10% of the corpus, you should expect only about $10 \times 0.1 = 1$ survivor.
- **The leak check sits at every boundary.** A final-answer check cannot see that a reranker or log already received forbidden text.
- **`versions` is recorded.** Without it you might replay against a different system and "fail to reproduce" the bug.
- **`finally` writes the trace.** Failed requests are the ones you most need.

#### Step 2: replay the torque complaint

You load the trace and re-run the query against the recorded snapshot. The gold passage is in chunk `c63`. Ranks are listed best first.

| Stage | IDs returned | Gold `c63` present? |
| --- | --- | --- |
| BM25 | c44, c17, **c63**, c52, c08 | yes, rank 3 |
| ANN dense | c91, c17, c44, c08, c52 | **no** |
| Fused, depth 5 | c44, c17, c08, c52, c91 | **no** |
| Rerank top 3 | c44, c17, c91 | no |
| Context | c44, c17, c91 | no |

The dense search missed the exact identifier entirely. BM25 found it, so the claim that dense embeddings make lexical search unnecessary fails on this request.

So why was it lost? Reciprocal Rank Fusion (RRF) adds $1/(k + \text{rank})$ over the lists, here with $k = 60$:

| Chunk | RRF sum | Score |
| --- | --- | --- |
| c44 | $1/61 + 1/63$ | 0.03227 |
| c91 | $1/61$ | 0.01639 |
| c63 | $1/63$ | 0.01587 |

RRF rewards agreement between lists. A chunk found by only one retriever scores low, and `c63` lands sixth of six. A depth of 5 cuts it before the reranker ever reads it.

**Verdict:** recall succeeded, and the fusion cut failed. A better prompt cannot help, because the model never received the evidence. The repair to test is a deeper candidate list, for example 10. Change only that, replay, and confirm that the reranker actually lifts `c63`.

#### Step 3: automate the first-loss search

Chunk IDs change when you change chunking, so define gold evidence as character offsets in the source document.

```python
def covers(chunk, gold):
    return (chunk["doc"] == gold["doc"] and chunk["version"] == gold["version"]
            and chunk["start"] <= gold["start"] and gold["end"] <= chunk["end"])

def first_loss(trace, gold, meta):   # meta: chunk ID -> offsets, this snapshot
    if not any(covers(c, gold) for c in meta.values()):
        return "chunking or parsing"        # no chunk holds the whole span
    ids = {s["name"]: s["ids"] for s in trace["stages"]}
    chain = [("recall", ids["bm25"] + ids["ann"]),
             ("fusion cut", ids["fused"]),
             ("rerank cut", ids["rerank"]),
             ("packing", ids["context"])]
    for label, found in chain:
        if not any(covers(meta[i], gold) for i in found):
            return label
    return "generation (provisional)"       # still inspect the chunk text
```

This assumes the user is allowed to read the gold document. Check that first. If they are not, the system was right to withhold it, or your permissions are wrong, and ranking is not the question.

#### Step 4: turn the failure into a permanent case

A case stores the question, who asks it, where the evidence is and what should happen.

```json
{"case_id": "I1", "slice": "exact-id", "protected": true,
 "query": "Max torque for AX-4410-B?",
 "principal": {"tenant": "acme-test", "user": "u-test-7", "groups": ["field-eng"]},
 "gold": {"doc": "service-manual", "version": 4, "start": 18220, "end": 18296},
 "expect": "answer"}
```

The suite holds query text, so protect it like the vault, or write it against a test tenant with stand-in documents.

A **protected** case must always pass. Start with one for each classic failure:

| Case | Failure it guards | A change that could bring it back |
| --- | --- | --- |
| T1 table value | Header severed from its row | Switching to fixed-size token splitting |
| I1 exact ID | Look-alike identifier confusion | Removing BM25, shrinking depth |
| P1 permission canary | Restricted text reaching a stage | Post-filtering, a new cache key |
| U1 unanswerable | Ungrounded claim instead of abstaining | New prompt or generator model |

For each case, record retrieval (is the gold evidence in context?) separately from generation (are claims supported and is abstention correct?). Also track Recall@k and NDCG@k per slice. NDCG scores how near the top the relevant chunks sit, compared with the ideal order. For index changes such as moving from flat to HNSW or IVF-PQ, also measure index recall against exact search.

#### Step 5: run the gate

The team proposes dropping BM25 because dense-only "handles paraphrases better". The **baseline** is the live system and the **candidate** is the proposed one. Both run the same 10 cases.

```python
def gate(suite, baseline, candidate, allowance=0.05):
    reasons, slices = [], {}
    for case_id, info in suite.items():
        new = candidate.get(case_id, {"passed": 0, "leaks": 0})
        if case_id not in candidate:
            reasons.append(case_id + ": did not run")
        if new["leaks"] > 0:
            reasons.append(case_id + ": restricted ID crossed a stage")
        if info["protected"] and not new["passed"]:
            reasons.append(case_id + ": protected case failed")
        t = slices.setdefault(info["slice"], [0, 0, 0])   # old, new, count
        t[0] += baseline[case_id]["passed"]
        t[1] += new["passed"]
        t[2] += 1
    for name, (old, new_n, n) in slices.items():
        if old / n - new_n / n > allowance:
            reasons.append(f"slice {name}: {old/n:.2f} -> {new_n/n:.2f}")
    return reasons          # empty list means release is allowed
```

| Slice | Cases | Baseline passed | Candidate passed |
| --- | --- | --- | --- |
| paraphrase | 5 | 2 | 5 |
| exact-id (includes I1) | 2 | 2 | 1 |
| table, permission, unanswerable | 3 | 3 | 3 |
| **Total** | **10** | **7** | **9** |

The overall pass rate rises from 70% to 90%, yet the gate blocks: I1 failed, and the exact-id slice fell from 1.00 to 0.50. The paraphrase gain is worth pursuing, but not by giving up exact matching.

On a 2-case slice, one flipped case is a 50-point move. Treat that as a prompt to read the case, not as a precise rate. Retrieval on a fixed snapshot usually repeats exactly. Generation may not, so run generation cases several times.

#### Step 6: watch for drift

Passing at launch does **not** fix quality in place. Suppose paraphrase queries pass 90% of the time and exact-ID queries 60%.

| Period | Paraphrase share | Exact-ID share | Expected pass rate |
| --- | --- | --- | --- |
| Launch | 70% | 30% | $0.7(0.9) + 0.3(0.6) = 0.81$ |
| Six months later | 30% | 70% | $0.3(0.9) + 0.7(0.6) = 0.69$ |

No line of code changed, yet users see 12 points worse. A suite built on the launch mix would not show it.

Watch signals that need no labels: share of each query type, abstention rate, queries with no BM25 match, fallback rate and p95 latency. These signals raise questions; they do not prove a quality loss. When they move, sample recent requests, label gold evidence with proper authorization, and add cases. Keep the protected cases fixed, and keep the cases you tune on apart from the ones you test on.

```mermaid
flowchart LR
    P["Live traffic"] --> T["Traces"]
    T --> M["Watch for drift"]
    T --> B["Replay bad answers"]
    M --> N["Sample and label"]
    B --> S["Regression suite"]
    N --> S
    S --> G{"Gate passes?"}
    H["Proposed change"] --> G
    G -- "yes" --> P
    G -- "no" --> H
```

### Faded Example

**Complaint:** "What is the overtime multiplier for grade 7 on a public holiday?" The system answered 2.0 and cited chunk `c30`.

`first_loss` reports `generation (provisional)`: the gold row is covered by a chunk in every stage. You now load the context text to inspect it. Fill blanks (1) and (2).

```python
def replay_context(record, viewer, source, key):
    out = []
    for item in record["context"]:
        cid = item["id"]
        if not ________(viewer, cid):                          # (1)
            return None
        text = source.get_text(cid)                 # None if deleted
        if text is None or fingerprint(text, key) != ________: # (2)
            out.append((cid, "CHANGED_OR_GONE"))
        else:
            out.append((cid, text))
    return out
```

The replay shows that `c30` contains only `| 7 | 1.5 | 2.0 | 2.6 |`, with no header row. The source table's columns are Grade, Weekday, Rest day, Public holiday.

> [!question] Complete the diagnosis
>
> 1. What goes in blank (1), and whose permissions does it check, as of when?
> 2. What goes in blank (2)?
> 3. What is the real verdict, and which one test would confirm it?
> 4. What should the new regression case require beyond "the answer is 2.6"?

> [!check]- Answer & Why
>
> 1. `is_authorized`, your single authorization predicate. It checks the **person doing the replay**, **now**. Permissions recorded in the trace help reproduce the search filter, but they give nobody the right to read text today.
> 2. `item["fp"]`. A mismatch means you are not looking at what the model saw, so conclusions from the text would be unsound.
> 3. **Chunking.** The value reached the model without the header that gives it meaning. Run a gold-context generation test: supply the intact table with the same prompt and model. If it answers 2.6, generation is not the main problem. The script could not catch this because it checked whether the row was present, not whether it was still readable.
> 4. The context must contain the header together with the row, for example through header repetition. A lucky correct guess from a headerless row must still count as a failure.

### Boundary Conditions & Failure Modes

| Where it breaks | What happens | What to do |
| --- | --- | --- |
| Hosted generator model | Replay may give different wording or a different claim | Keep the original draft in the vault; repeat runs |
| Old index snapshot deleted | Ranks cannot be reproduced | Retain snapshots at least as long as traces |
| Document deleted or access revoked | Text cannot be replayed | Accept it. Deletion and revocation outrank debugging |
| Chunk IDs are plain content hashes | Short content can be guessed from logged IDs | Use keyed hashes for IDs |
| IDs, scores and counts in logs | They can reveal that a restricted document exists | Scope log access by tenant |
| One forgotten code path | A debug print or client library logs the prompt | Test the log itself, as below |
| New kind of failure | No case covers it, so the gate passes | Keep sampling live traffic |
| Judge-based support checks | The judge can be wrong or change with its version | Pin the version; compare with human labels |

Plant unique strings in canary documents, run the suite, then search every log for them:

```python
def canaries_in_log(log_path, canary_strings):
    with open(log_path, encoding="utf-8") as f:
        log = f.read()
    return [c for c in canary_strings if c in log]   # must be empty
```

A clean result covers only the logs you searched and the requests you ran. It is evidence against a leak, not proof.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: decide the release  
> A candidate replaces flat search with HNSW at a low `efSearch`. The allowance is 0.05.
>
| Slice | Cases | Baseline passed | Candidate passed |
| --- | --- | --- | --- |
| paraphrase | 8 | 6 | 8 |
| exact-id (none protected) | 5 | 5 | 4 |
| table | 4 | 4 | 4 |
| permission | 3 | 3 | 3 |
>
> One permission case passed its answer check, but a forbidden ID appeared in the ANN output. Separately, the log shows `rerank timeout, input was: <chunk text>`.
>
> (a) Release or block, and for which reasons? (b) What do you check first for the exact-id drop? (c) What is wrong with the log line?

> [!check]- Answer & Why  
> (a) **Block**, despite the total rising from 18/20 (90%) to 19/20 (95%). The exact-id slice fell from 1.00 to 0.80, a drop of 0.20. The leak blocks on its own: a correct final answer does not undo restricted data crossing a stage.
>
> (b) Read the failed case and replay it with exact search in place of ANN. If the gold chunk returns, the index approximation lost it, so test a higher `efSearch`. If not, look at the embedding or a later stage. Also check how HNSW applies the permission filter, since that is where the leak appeared.
>
> (c) Chunk text reached the general log through an error path. Log the error type, stage and IDs only. Treat the existing entry as an exposure: restrict it, purge it and follow your incident process. Add a canary test that forces a timeout.

> [!question] Problem 2: a new situation  
> Every release has passed the gate for two months, and no code was deployed in the last three weeks. In that time, labelled samples show false refusals rising from 4% to 15%. The company also recently absorbed another firm's staff and documents. How do you investigate?

> [!check]- Answer & Why  
> A passing gate only says the saved cases still work. Suspect changes outside your code:
>
> - **Corpus:** new formats such as scans may parse badly, causing chunking or parsing failures.
> - **Permissions:** new staff may be missing group memberships, so allowed sets are too small.
> - **Workload:** new product names and phrasing may miss in BM25, dense search or both.
> - **Services and indexes:** a hosted model may have changed, or many deletions and additions may have degraded the ANN index.
>
> Group traces by date, tenant, user group, query type and version to find when and for whom refusals rose. Replay a sample of the refused requests, check authorization first, then find the first loss. For requests where evidence reached the model, test the generator and the abstention signal. Add representative cases to the suite. Do not simply lower the abstention threshold: that can trade false refusals for false answers while leaving the real cause in place.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A bad-answer report | Replay, check authorization, find the first loss |
| Gold present but answer wrong | Read the chunk as the model saw it, then run a gold-context test |
| Any change to chunking, index, model, prompt or settings | Run the gate |
| Query mix or abstention rate shifting | Sample, label and extend the suite |

**Invariants**

- The general log holds pointers, versions and numbers, never document text.
- Replay checks the viewer's permissions as they are now.
- Gold evidence points into the source document, not at chunk IDs.
- A leak or a failed protected case blocks release, whatever the average says.

**Error traps**

- "We can just log the prompt." That makes an unguarded copy of restricted text.
- "The average went up." A slice may have collapsed.
- "Dense search covers keywords." Test an exact identifier.
- "Fixed-size splitting is a safe default." Test a table.
- "We filter after search, so it is secure." It loses results and can expose text to earlier stages.
- "It passed at launch." That result describes launch.
