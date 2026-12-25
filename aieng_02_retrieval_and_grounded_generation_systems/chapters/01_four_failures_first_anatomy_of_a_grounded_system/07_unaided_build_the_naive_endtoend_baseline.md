## Unaided Build: The Naive End-to-End Baseline

### Advance Organizer

**Goal.** Write one Python file from a blank page that splits documents, embeds them, retrieves chunks and generates an answer. Then make it fail on purpose, measure Recall@k, and name the stage that caused each miss.

**Prerequisites in one sentence each**

- **Top-k (ch00.it02):** keep records as dictionaries, sort them by score, and take the first `k`, with a fixed tie-break rule.
- **Unit vectors (ch00.it06):** once vectors have length 1, ranking by dot product, cosine or distance gives the same order.
- **Black boxes (ch00.it10):** an *encoder* turns text into a vector, and a *generator* turns a prompt into text.
- **Recall@k (ch01.it06):** for each query, it is the share of gold evidence pieces found in the top `k` chunks.

**When this procedure applies.** Use it at the start of any grounded system, before adding anything clever. It gives you a reference point, so you can tell whether a later change helped.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Walking-skeleton pipeline** | Every stage of the system, each in its simplest form, connected and running end to end |
| **Brute-force vector retrieval** | Compare the query vector with *every* chunk vector, sort by score, keep the top `k` |
| **Prompt assembly from retrieved chunks** | Build one text string from instructions, labelled chunks and the question |

### Entry Prediction

> [!question] Predict before reading on  
> A company's documents describe three look-alike parts: `PX-7731-A`, `PX-7713-A` and `PX-7731-B`. A second company (another tenant) stores its conveyor belt prices in the same system.
>
> 1. A dense retriever gets the query `PX-7731-A`. Does the correct chunk come first?
> 2. A user from the first company asks for the conveyor belt price. You take the top 2 over *all* chunks, then delete the ones the user may not read. How many results remain?

> [!check]- Answer & Why
>
> 1. **No. In the run below it came 4th** among the six chunks the user may read. The encoder scores overall similarity, and it does not require the identifier to match character for character.
> 2. **Zero.** Both top places went to the other tenant's chunks, and deleting them left nothing. Filtering after top-k cannot bring back chunks that were already cut off.

### Conceptual Why + Worked Example

#### The shape of the skeleton

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 230" width="100%" role="img" font-family="sans-serif" font-size="13">  
 <title>Naive grounded pipeline (svg_diagram)</title>  
 <text x="10" y="18" fill="currentColor" font-weight="bold">Offline ingestion path (svg_diagram)</text>  
 <g fill="none" stroke="currentColor" stroke-width="1.3">  
 <rect x="10" y="30" width="140" height="42" rx="6" /><rect x="180" y="30" width="140" height="42" rx="6" /><rect x="350" y="30" width="140" height="42" rx="6" /><rect x="520" y="30" width="150" height="42" rx="6" />  
 <rect x="10" y="150" width="120" height="42" rx="6" /><rect x="145" y="150" width="120" height="42" rx="6" /><rect x="280" y="150" width="120" height="42" rx="6" /><rect x="415" y="150" width="120" height="42" rx="6" /><rect x="550" y="150" width="120" height="42" rx="6" />  
 <path marker-end="url(#arw)" d="M150 51 H178" /><path marker-end="url(#arw)" d="M320 51 H348" /><path marker-end="url(#arw)" d="M490 51 H518" />  
 <path marker-end="url(#arw)" d="M595 72 V112 H205 V148" />  
 <path marker-end="url(#arw)" d="M130 171 H143" /><path marker-end="url(#arw)" d="M265 171 H278" /><path marker-end="url(#arw)" d="M400 171 H413" /><path marker-end="url(#arw)" d="M535 171 H548" />  
 </g>  
 <g fill="currentColor" text-anchor="middle">  
 <text x="80" y="56">Documents</text><text x="250" y="56">Split</text><text x="420" y="56">Embed</text><text x="595" y="56">Chunks + vectors</text>  
 <text x="70" y="176">Query + user</text><text x="205" y="176">Permission filter</text><text x="340" y="176">Score all, top k</text><text x="475" y="176">Build prompt</text><text x="610" y="176">Generate + check</text>  
 </g>  
 <text x="10" y="218" fill="currentColor" font-weight="bold">Online query path</text>  
</svg>

#### Why build the simple version first

A finished answer hides where it came from. If the answer is wrong, the cause could be the split, the search or the generator. A skeleton exposes each stage's output, so you can inspect them one at a time.

Brute force matters for a second reason: it skips nothing. A bad ranking therefore comes from the scoring method or the chunks, never from a search shortcut.

#### You do not need a framework

A *framework* (here, a "wrapper") is a package that connects these stages for you. The connections are only ordinary return values passed into the next function.

| Stage | Input | Output | Invariant (must always hold) |
| --- | --- | --- | --- |
| Split | documents | list of chunk dictionaries | every word lands in one chunk |
| Embed | chunk texts | one vector per chunk | every vector has length 1 |
| Retrieve | query, user, vectors | up to `k` scored chunks | user may read every one |
| Assemble | query, chunks | one string | every chunk carries its ID |
| Generate | string | answer string | citations name supplied IDs (checked afterwards) |

The script does use one library for the encoder. That supplies a black box; it does not run your pipeline.

#### Python shorthand used below

| Code | Meaning |
| --- | --- |
| `lambda x: ...` | a small function without a name |
| `zip(a, b)` | pair up items from two lists |
| `enumerate(a)` | each item with its position |
| `set(a) & set(b)` | set intersection |
| `[:k]` | the first `k` items |

#### The script: paste blocks 1 to 7 into `baseline.py`

**Block 1: corpus.** Each document records its tenant and its access-control list (ACL). The query `user` will be checked against both.

```python
import json, re, urllib.request

K = 2
CHUNK_WORDS = 30

DOCS = {
  "leave": {"tenant": "acme", "acl": ["staff"], "text":
    "Leave policy. Full-time hires receive 15 days of paid vacation per calendar year. "
    "Unused vacation expires on 31 March of the following year. Sick leave is tracked separately."},
  "prices": {"tenant": "acme", "acl": ["staff"], "text":
    "Acme equipment price list, effective January. All prices exclude tax and delivery. "
    "Orders are confirmed by email. Item | Unit | Price (USD)\n"
    "Conveyor belt | metre | 95\nGear motor | each | 610\nControl panel | each | 1275\n"
    "Industrial pump | each | 1840\nAir compressor | each | 2310"},
  "parts-a": {"tenant": "acme", "acl": ["staff"], "text":
    "Part PX-7731-A is a hydraulic seal, 40 mm, for the lift cylinder."},
  "parts-b": {"tenant": "acme", "acl": ["staff"], "text":
    "Part PX-7713-A is a hydraulic seal, 45 mm, for the tilt cylinder."},
  "parts-c": {"tenant": "acme", "acl": ["staff"], "text":
    "Part PX-7731-B is a bearing kit for the drive shaft."},
  "salary": {"tenant": "acme", "acl": ["hr"], "text":
    "Salary bands, HR only. Band 3 technicians earn 52000 to 61000 USD per year."},
  "globex-1": {"tenant": "globex", "acl": ["staff"], "text":
    "Conveyor belt price: the conveyor belt costs 120 USD per metre."},
  "globex-2": {"tenant": "globex", "acl": ["staff"], "text":
    "The price of a replacement conveyor belt is 135 USD per metre, fitted."},
}
```

**Block 2: split.** Cut every 30 words. Words stand in for tokens so that you need no tokenizer here. Each chunk keeps `doc_id`, so its permissions can be looked up.

```python
def split(docs, size):
    chunks = []
    for doc_id, doc in docs.items():
        words = doc["text"].split(" ")
        for n, start in enumerate(range(0, len(words), size)):
            chunks.append({"id": f"{doc_id}#{n}", "doc_id": doc_id,
                           "text": " ".join(words[start:start + size])})
    return chunks
```

**Block 3: embed.** `normalize_embeddings=True` gives length-1 vectors, so a plain dot product is enough to rank them.

```python
def load_encoder():
    from sentence_transformers import SentenceTransformer
    model = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
    return lambda texts: model.encode(texts, normalize_embeddings=True).tolist()
```

**Block 4: retrieve.** There are two scorers:

- **Dense** compares vectors.
- **Lexical** counts shared terms. The text pattern in `terms` keeps `px-7731-a` as one term. This is a plain count, not BM25 (a weighted form of term matching covered later).

`when="pre"` filters before ranking. `when="post"` is the mistake, kept so that you can measure it.

```python
def terms(text):
    return set(re.findall(r"[a-z0-9]+(?:-[a-z0-9]+)*", text.lower()))

def dot(a, b):
    return sum(x * y for x, y in zip(a, b))

def allowed(chunk, user):
    doc = DOCS[chunk["doc_id"]]
    return doc["tenant"] == user["tenant"] and bool(set(doc["acl"]) & set(user["groups"]))

def rank(query, chunks, vectors, embed, mode):
    if mode == "dense":
        q = embed([query])[0]
        scored = [(dot(q, vectors[c["id"]]), c) for c in chunks]
    else:
        wanted = terms(query)
        scored = [(len(wanted & terms(c["text"])), c) for c in chunks]
        scored = [(s, c) for s, c in scored if s > 0]
    return sorted(scored, key=lambda pair: (-pair[0], pair[1]["id"]))

def retrieve(query, user, chunks, vectors, embed, mode="dense", when="pre", k=K):
    if when == "pre":
        visible = [c for c in chunks if allowed(c, user)]
        return rank(query, visible, vectors, embed, mode)[:k]
    top = rank(query, chunks, vectors, embed, mode)[:k]
    return [(s, c) for s, c in top if allowed(c, user)]
```

**Block 5: assemble and generate.** The prompt labels each chunk so the model can cite it, and gives the model an exact way to abstain. These are requests, not guarantees, so the code checks the citations afterwards.

The `generate` function calls Ollama, a free program that runs a language model on your computer. Any generator works if you replace the function body. [Unverified] This network call was not executed while preparing the unit.

```python
def build_prompt(query, hits):
    evidence = "\n".join(f"[{c['id']}] {c['text']}" for _, c in hits)
    return ("Answer using only the evidence below. After each claim, cite its id in "
            "square brackets. If the evidence does not contain the answer, reply "
            "exactly: NOT IN EVIDENCE\n\n"
            f"EVIDENCE:\n{evidence}\n\nQUESTION: {query}\nANSWER:")

def generate(prompt):
    body = json.dumps({"model": "llama3.2", "prompt": prompt, "stream": False}).encode()
    req = urllib.request.Request("http://localhost:11434/api/generate", data=body,
                                 headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req, timeout=120) as resp:
        return json.load(resp)["response"].strip()

def citations_ok(answer, hits):
    if answer == "NOT IN EVIDENCE":
        return True
    cited = re.findall(r"\[([^\]]+)\]", answer)
    return bool(cited) and all(i in {c["id"] for _, c in hits} for i in cited)
```

**Block 6: one traced query.** With no evidence, the code abstains without calling the model. The returned dictionary is your per-stage trace record.

```python
def ask(query, user, chunks, vectors, embed, mode="dense"):
    hits = retrieve(query, user, chunks, vectors, embed, mode)
    prompt = build_prompt(query, hits)
    answer = generate(prompt) if hits else "NOT IN EVIDENCE"
    return {"query": query, "hits": [c["id"] for _, c in hits], "prompt": prompt,
            "answer": answer, "citations_ok": citations_ok(answer, hits)}
```

**Block 7: measure.** A gold piece counts as found only if some retrieved chunk contains the whole string. This step measures retrieval alone and needs no generator.

```python
def recall_at_k(gold, hits):
    found = [g for g in gold if any(g in c["text"] for _, c in hits)]
    return len(found) / len(gold)

USER = {"tenant": "acme", "groups": ["staff"]}
QUERIES = [
  ("How much time off do new employees get?", ["15 days of paid vacation"]),
  ("PX-7731-A", ["Part PX-7731-A is a hydraulic seal"]),
  ("What is the price of the industrial pump?",
   ["Item | Unit | Price (USD)", "Industrial pump | each | 1840"]),
  ("What is the price of the conveyor belt?",
   ["Item | Unit | Price (USD)", "Conveyor belt | metre | 95"]),
]

def main(embed):
    chunks = split(DOCS, CHUNK_WORDS)
    vectors = dict(zip([c["id"] for c in chunks], embed([c["text"] for c in chunks])))
    for mode in ["dense", "lexical"]:
        for when in ["pre", "post"]:
            total = 0
            for query, gold in QUERIES:
                hits = retrieve(query, USER, chunks, vectors, embed, mode, when)
                r = recall_at_k(gold, hits)
                total += r
                print(mode, when, f"{r:.2f}", [c["id"] for _, c in hits], "|", query)
            print(f"== {mode} {when}: mean Recall@{K} = {total / len(QUERIES):.3f}")

if __name__ == "__main__":
    main(load_encoder())
```

Run `pip install sentence-transformers`, then `python baseline.py`. The first run downloads the encoder.

#### What the run shows

[Verified] These results come from running the script with a compressed (8-bit) copy of all-MiniLM-L6-v2, swapped in for Block 3. [Inference] With the full-size model above, scores will differ slightly, and close rankings could swap.

| Query (Recall@2) | Dense, pre | Dense, post | Lexical, pre | Lexical, post |
| --- | --- | --- | --- | --- |
| Time off | 1.00 | 1.00 | 0.00 | 0.00 |
| `PX-7731-A` | 0.00 | 0.00 | 1.00 | 1.00 |
| Pump price | 0.50 | 0.50 | 0.00 | 0.00 |
| Conveyor price | 0.00 | 0.00 | 1.00 | 0.00 |
| **Mean** | **0.375** | **0.375** | **0.500** | **0.250** |

#### Failure 1: the exact-ID miss

| Position | Chunk | Dense score | Contains |
| --- | --- | --- | --- |
| 1 | `parts-c#0` | 0.708 | `PX-7731-B` |
| 2 | `prices#1` | 0.692 | price rows |
| 3 | `parts-b#0` | 0.678 | `PX-7713-A` |
| 4 | `parts-a#0` | 0.664 | **`PX-7731-A` (correct)** |

Lexical search found only `parts-a#0`, because only that chunk has the exact term.

The reverse happened for "time off". Dense found the leave policy, while lexical returned nothing, since the query and "paid vacation" share no terms. **Dense retrieval does not replace lexical retrieval.** Each one caught a query the other missed.

#### Failure 2: the table cut in half

The split produced these two chunks:

- `prices#0` ends with: `... Item | Unit | Price (USD) Conveyor belt | metre | 95 Gear motor |`
- `prices#1` begins with: `each | 610 Control panel | each | 1275 Industrial pump | each | 1840 ...`

Dense search returned `prices#1` for the pump. It shows `1840` but no header saying that this is a price in USD. **A fixed size knows nothing about where a table starts or ends, so it is not a safe default.** Later units build better splitting.

#### Failure 3: the permission filter in the wrong place

With post-filtering, two things go wrong:

- **Lost results.** The conveyor query returned an empty list under dense search, because two `globex` chunks had taken both places. Lexical mean recall fell from 0.500 to 0.250.
- **Exposure.** For "time off", the HR-only chunk `salary#0` ranked 2nd for an ordinary staff user. It was removed before the prompt, but it had already passed out of the ranking step. A log or second scorer placed in that gap would receive restricted text.

Notice that dense mean recall stayed at 0.375 in both designs. **An average can hide a query that now returns nothing**, so read the rows. A prompt instruction such as "do not reveal HR data" is no substitute for filtering first.

#### Failure 4: the confident hallucination

Ask the generator with no evidence:

```python
print(generate("What is part PX-7731-A?"))
```

[Inference] The model has not seen this invented catalogue, so any specific description it gives is an ungrounded claim. It may instead say that it does not know. [Unverified] No generator output was run for this unit.

#### Splitting retrieval failures from generation failures

Work from the source forward, and stop at the first broken step. "Depth 5" is a chosen cut-off that separates "nearly made it" from "badly missed".

```mermaid
flowchart TD
    A{"Does a document this user may read hold every gold piece?"}
    A -- No --> B["Correct behavior is to abstain. Any other answer is a generation failure"]
    A -- Yes --> C{"Does one chunk hold every piece?"}
    C -- No --> D["Chunking failure"]
    C -- Yes --> E{"Is that chunk in the top k?"}
    E -- Yes --> F{"Is the answer correct and supported?"}
    F -- No --> G["Generation failure"]
    F -- Yes --> H["Success"]
    E -- No --> I{"Is it within depth 5?"}
    I -- Yes --> J["Ranking failure"]
    I -- No --> K["Recall failure"]
```

### Faded Example

The function below automates the retrieval half of that chart. Save it as `diag.py` and fill blanks 1 to 4.

```python
import baseline as b
DEPTH = 5

def diagnose(query, gold, user, chunks, vectors, embed, mode, k=b.K):
    visible = [c for c in chunks if b.allowed(c, user)]
    readable = [b.DOCS[c["doc_id"]]["text"] for c in visible]
    if not any(all(g in text for g in gold) for text in readable):
        return "unanswerable for this user: must abstain"
    holders = {c["id"] for c in visible if ____(1)}
    if not holders:
        return ____(2)
    ranked = b.rank(query, ____(3), vectors, embed, mode)
    positions = [i for i, (_, c) in enumerate(ranked, start=1) if c["id"] in holders]
    if positions and positions[0] <= k:
        return "retrieval ok"
    if positions and positions[0] <= ____(4):
        return f"ranking (position {positions[0]})"
    return "recall"
```

> [!question] Fill the four blanks, then predict the label for each of the four queries under dense and lexical search.

> [!check]- Answer & Why
>
> 1. `all(g in c["text"] for g in gold)`. With `any`, the header chunk and the row chunk would each count, and the pump cut would go unnoticed.
> 2. `"chunking"`. The source holds the evidence, but no single chunk does.
> 3. `visible`. Ranking all `chunks` would count forbidden ones and distort positions. The conveyor chunk would show position 5 instead of 3.
> 4. `DEPTH`.
>
> [Verified] Labels from the run:
>
| Query | Dense | Lexical |
| --- | --- | --- |
| Time off | retrieval ok | recall |
| `PX-7731-A` | ranking (position 4) | retrieval ok |
| Pump price | chunking | chunking |
| Conveyor price | ranking (position 3) | retrieval ok |
>
> The pump is labelled chunking under both scorers, because the fault occurs before any scoring. "Retrieval ok" says nothing about the generator, which you still need to check.

### Boundary Conditions & Failure Modes

| Where it breaks | What happens | What to do now |
| --- | --- | --- |
| Many chunks | Work grows with chunks × dimensions. Here: 9 × 384 = 3,456 multiplications per query. At 1,000,000 chunks: 384,000,000, too slow in plain Python | Keep brute force as the exact yardstick. Later, an approximate nearest-neighbor (ANN) index skips vectors for speed and can miss some |
| Raising `k` | [Verified] Dense mean recall at `k` = 2, 3, 4 was 0.375, 0.625, 0.875; lexical stayed at 0.500 | Remember that a larger `k` also puts more unrelated text in the prompt |
| Changing chunk size | [Verified] At 60 words the pump header and row rejoin, yet dense mean Recall@2 **fell** to 0.250 | Re-measure every query after any change to splitting |
| Common words | Lexical search ranked the leave policy above pump rows because of shared words like "the" and "of" | Do not treat a raw shared-term count as a strong scorer |
| Separate facts | `diagnose` expects one chunk to hold all gold pieces | For two independent facts, diagnose each one separately |
| Documents change | Stored chunks and vectors are derived copies that go stale | Rebuild after editing a source document |
| Citation check | It confirms that cited IDs were supplied, not that they support the claim | Read the cited chunk against the answer |
| Small test set | Four queries show how failures happen, not how often | Do not rank dense against lexical from these numbers |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part A: build it unaided  
> Close this unit. Start with a blank file and no wrapper framework.
>
> Write your own corpus containing two tenants, one restricted document, one table that your split will cut, and three look-alike identifiers. Write at least four queries with gold strings. A stand-in `generate` that returns fixed text is acceptable for the retrieval work.
>
> Your script passes if it:
>
> 1. runs from splitting through to a citation check;
> 2. never returns a chunk the user may not read;
> 3. returns identical rankings on two runs;
> 4. saves a trace for each query;
> 5. reports Recall@k for dense and lexical search, with both filter positions;
> 6. names a failing stage for every query with recall below 1.

> [!check]- Answer & Why  
> Add these checks to test items 2 and 3, using your own names:
>
> 
>
```python
for query, gold in QUERIES:
    for mode in ["dense", "lexical"]:
        args = (query, USER, chunks, vectors, embed, mode)
        first = [c["id"] for _, c in retrieve(*args)]
        assert first == [c["id"] for _, c in retrieve(*args)]
        assert all(allowed(c, USER) for _, c in retrieve(*args))
        assert len(first) <= K
```
>
> - **Permissions** are tested on every result because one successful query proves little about the others.
> - **Repeatability** needs the tie-break by chunk ID. Without a fixed order, you cannot tell a real change from shuffled ties.
> - **The table cut** can be checked by printing your chunks and finding a row separated from its header.
> - **The ID miss may not appear** with your identifiers, because it depends on the encoder and the surrounding text. [Inference] Short chunks that differ only in the ID make it more likely. Report what you measured.

> [!question] Part B: transfer to a new case  
> A building-management system serves tenants `north` and `south`. The user is a `north` resident, and `k = 3`. Ranking all chunks gives:
>
| Position | Chunk | Tenant | ACL | Gold |
| --- | --- | --- | --- | --- |
| 1 | `south-rules#0` | south | resident |  |
| 2 | `north-board#2` | north | board |  |
| 3 | `north-rules#1` | north | resident |  |
| 4 | `south-rules#3` | south | resident |  |
| 5 | `north-rules#4` | north | resident | "Quiet hours begin at 10 pm" |
| 6 | `north-faq#0` | north | resident | "Fridays and Saturdays: 11 pm" |
>
> 1. Compute Recall@3 with post-filtering and with pre-filtering.
> 2. After pre-filtering, the model answers "Quiet hours begin at 10 pm every night [north-rules#4]." Does `citations_ok` pass? Which stage failed?
> 3. What would `diagnose` report if given both gold strings at once, and why is that misleading?

> [!check]- Answer & Why
>
> 1. **Post: 0 of 2 = 0.00.** The top 3 are positions 1 to 3, and only `north-rules#1` survives. **Pre: 2 of 2 = 1.00.** The visible top 3 are `north-rules#1`, `north-rules#4` and `north-faq#0`. Filtering first lets allowed chunks compete only with each other.
> 2. **The check passes, but generation failed.** The cited ID was supplied, yet the answer says "every night" and ignores the weekend evidence that was also in the prompt. Retrieval was complete.
> 3. It reports **"unanswerable for this user"**, because no single document holds both strings. The two facts are independent and both readable. Run `diagnose` once per fact, and each returns "retrieval ok".

### Retention Anchors

**Decision triggers**

- New grounded system: build the walking skeleton and measure it before adding parts.
- Wrong answer: check source, chunk, rank and generation, in that order.
- Query with a code or ID: test lexical retrieval alongside dense.
- Any change to splitting, encoder or `k`: re-run every query.

**Invariants**

- Filter by tenant and ACL **before** ranking.
- Every chunk in the prompt carries an ID and is readable by the user.
- Retrieval is measured without the generator.

**Common error traps**

- "I need a framework to connect the stages." Each connection is a function's return value.
- "Dense search covers exact matching." It ranked the correct part 4th.
- "Fixed-size splitting is a safe default." It separated a table's rows from its header.
- "Post-filtering is equivalent." It can return nothing and passes restricted text onward.
- "It cited a source, so it is correct." A valid ID can sit beside a wrong claim.
