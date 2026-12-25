## Encoding Chunks and Queries Correctly

### Advance Organizer

**Goal.** Turn chunk records into a table of normalized vectors, plus a map that says which chunk each row came from. Along the way you will catch text the model never read, and refuse to compare vectors from different models.

**Two refreshers**

- **Chunk records (ch02.it06):** each chunk has a stable ID made from a hash of its content, a document version, and the tenant and ACL (access-control list) inherited from its document.
- **Learned closeness (ch04.it01):** training pulls the vectors of matching text pairs together and pushes non-matching pairs apart.

**When to use this procedure:** on the first build of a corpus, when documents change, when you change anything about the encoder, and on every incoming query.

> [!question] Entry Prediction  
> A model reads at most 12 tokens. In this toy, 1 word = 1 token, the string `passage:`  costs 1 token, and the model adds 2 marker tokens (start and end). You give it this table chunk:
>
> `Help table. Shoes: refund with receipt. Hats: refund allowed. Passwords: reset by security desk.`
>
> The call returns a vector and no error.
>
> 1. A user asks how to reset a password. Does the vector describe the password row?
> 2. A newer version of the model returns vectors of the same size. Can you use it for queries only and keep the old chunk vectors?

> [!check]- Answer & Why
>
> 1. **No.** The chunk has 14 words, so it needs $14+1+2=17$ tokens. Only 9 words fit, and the whole password row is cut off. A vector comes back anyway, and its size is the same as for any other input, so nothing about it reveals the loss.
> 2. **No.** Equal size only means the two lists can be multiplied together. It does not mean position 1 stands for the same thing in both.

### Conceptual Why + Worked Example

#### The shape of the procedure

```mermaid
flowchart TB
  subgraph OFF["Offline ingestion path"]
    C["Chunk record: ID, text, tenant, ACL"] --> F["Add passage format"]
    F --> L{"Tokens within limit?"}
    L -- no --> R["Rejected list: re-chunk"]
    L -- yes --> E["Encode, then L2-normalize"]
    E --> T["Vector table + row-to-ID map + setup record"]
  end
  subgraph ON["Online query path"]
    Q["Query text"] --> QF["Add query format"]
    QF --> QL{"Tokens within limit?"}
    QL -- no --> QR["Refuse, or shorten visibly"]
    QL -- yes --> QE["Encode, then L2-normalize"]
  end
  QE --> M{"Query setup matches table setup?"}
  T --> M
  M -- no --> X["Refuse to search"]
  M -- yes --> S["Score only permitted rows"]
```

#### Idea 1: queries and chunks are encoded separately

A **bi-encoder** turns the query into a vector and each chunk into a vector *independently*. Neither text sees the other while being encoded.

This is why chunk vectors can be computed once, offline. Only the query must be encoded while the user waits.

The cost is that a chunk's vector is fixed before any question is known. Whatever a future question needs (a table header, a heading path) must already be inside the text you encode.

#### Idea 2: each model expects its own text format

Many models were trained with a fixed string glued to the front of the input, called a **prefix**. Model documentation often says **passage** where this course says chunk.

| Model | Query side | Passage (chunk) side |
| --- | --- | --- |
| E5 (`e5-small-v2`) | `query:` | `passage:` |
| BGE English v1.5 | an instruction sentence, recommended for short queries | nothing |
| `all-MiniLM-L6-v2` | nothing | nothing |

For E5, the model card says to use the two prefixes for passage retrieval, because the model was trained that way and performs worse without them. A missing or swapped prefix raises no error. Copy the format from the documentation of the exact model you run. [huggingface](https://huggingface.co/intfloat/e5-small-v2)[github](https://github.com/david-tempelmann/databricks-ml-examples/blob/master/llm-models/embedding/e5-v2)

#### Idea 3: text past the input limit may be cut silently

Every encoder has a maximum number of tokens it reads. **Silent truncation** means the extra tokens are dropped and you still get a normal-looking vector.

**Figure (svg_diagram):** what the toy model reads from the table chunk (marker tokens not drawn).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 150" role="img">  
<title>(svg_diagram) Tokens read and tokens dropped by the toy model</title>  
<text x="10" y="18" font-size="13" fill="#777">Read: prefix + first 9 words</text>  
<g fill="`#d8ecff`" stroke="`#2b6cb0`">  
<rect x="10" y="28" width="64" height="30" /><rect x="76" y="28" width="64" height="30" /><rect x="142" y="28" width="64" height="30" /><rect x="208" y="28" width="64" height="30" /><rect x="274" y="28" width="64" height="30" /><rect x="340" y="28" width="64" height="30" /><rect x="406" y="28" width="64" height="30" /><rect x="472" y="28" width="64" height="30" /><rect x="538" y="28" width="64" height="30" /><rect x="604" y="28" width="64" height="30" />  
</g>  
<g font-size="11" text-anchor="middle" fill="#111">  
<text x="42" y="47">passage:</text><text x="108" y="47">Help</text><text x="174" y="47">table.</text><text x="240" y="47">Shoes:</text><text x="306" y="47">refund</text><text x="372" y="47">with</text><text x="438" y="47">receipt.</text><text x="504" y="47">Hats:</text><text x="570" y="47">refund</text><text x="636" y="47">allowed.</text>  
</g>  
<line x1="10" y1="76" x2="670" y2="76" stroke="`#c53030`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="10" y="96" font-size="13" fill="`#c53030`">Input limit. Never read:</text>  
<g fill="`#ffe0e0`" stroke="`#c53030`">  
<rect x="10" y="106" width="64" height="30" /><rect x="76" y="106" width="64" height="30" /><rect x="142" y="106" width="64" height="30" /><rect x="208" y="106" width="64" height="30" /><rect x="274" y="106" width="64" height="30" />  
</g>  
<g font-size="11" text-anchor="middle" fill="#111">  
<text x="42" y="125">Passwords:</text><text x="108" y="125">reset</text><text x="174" y="125">by</text><text x="240" y="125">security</text><text x="306" y="125">desk.</text>  
</g>  
</svg>

To detect this, count the tokens of the **final string** (prefix, heading path and body together) with the model's **own** tokenizer, including marker tokens:

$$
n_{\text{final string}} + n_{\text{markers not yet counted}} \le \text{limit}
$$

Do not estimate from word counts in real systems. One word can become several tokens, especially identifiers, numbers, code and table punctuation.

#### Idea 4: one model version per vector space

A **vector space** here means the coordinate system that one trained model writes its vectors in. A score between a query and a chunk is meaningful only if both were written in the same system.

So store a small **setup record** next to the table: model name, **revision** (the exact saved snapshot of the model files), both prefixes, input limit, vector size, and whether vectors are normalized. If the query side's record differs, refuse to search.

#### Worked example

The toy model below counts topic words. It is not a real encoder, but you can check every number by hand. It cuts long input silently, as a real one may. (It ignores what the prefix *means*, so it shows only the prefix's token cost.)

```python
import math

SETUP = {"model": "toy-topics", "revision": "v1",
         "query_prefix": "query: ", "passage_prefix": "passage: ",
         "limit": 12, "dim": 3, "normalized": True}
SPECIAL = 2                                   # start and end markers
TOPICS = [{"refund", "receipt"},                       # refunds
          {"shipping", "ship", "ships", "parcels"},    # shipping
          {"password", "passwords", "security"}]       # security

def toy_model(full_text):
    tokens = full_text.split()[:SETUP["limit"] - SPECIAL]     # silent cut
    words = [t.strip(".,:?").lower() for t in tokens]         # drop punctuation
    return [sum(w in topic for w in words) for topic in TOPICS]  # count per topic

def normalize(v):
    length = math.sqrt(sum(x * x for x in v))
    if length == 0:
        raise ValueError("zero vector cannot be normalized")
    return [x / length for x in v]

def encode(text, role):                       # role: "query" or "passage"
    full = SETUP[role + "_prefix"] + text     # 1. format by role
    n = len(full.split()) + SPECIAL           # 2. measure the final string
    if n > SETUP["limit"]:                    # 3. refuse, never cut quietly
        raise ValueError(f"{n} tokens > limit {SETUP['limit']}")
    return normalize(toy_model(full))         # 4. encode and normalize

def build_table(chunks):
    rows, row_to_id, rejected = [], [], []
    for c in chunks:
        try:
            vector = encode(c["text"], "passage")
        except ValueError as err:             # record the failure, do not hide it
            rejected.append((c["id"], str(err)))
            continue
        rows.append(vector)                   # 5. append the row and its ID
        row_to_id.append(c["id"])             #    together, only on success
    table = {"setup": dict(SETUP), "rows": rows, "row_to_id": row_to_id}
    return table, rejected

def search(table, query, allowed_ids, k=1):
    if table["setup"] != SETUP:
        raise ValueError("setup mismatch: rebuild the table")
    q = encode(query, "query")
    scored = []
    for chunk_id, row in zip(table["row_to_id"], table["rows"]):  # walk in pairs
        if chunk_id in allowed_ids:           # permission check BEFORE ranking
            scored.append((sum(a * b for a, b in zip(q, row)), chunk_id))
    scored.sort(key=lambda s: (-s[0], s[1]))  # high score first, then ID
    return scored[:k]

chunks = [
    {"id": "ship-01", "text": "Shipping: parcels ship in two days."},
    {"id": "help-02", "text": "Help table. Shoes: refund with receipt. "
        "Hats: refund allowed. Passwords: reset by security desk."},
    {"id": "desk-03", "text": "Front desk: security ships badge parcels."},
]
allowed = {c["id"] for c in chunks}           # this user may read all three
table, rejected = build_table(chunks)
print(table["row_to_id"])   # ['ship-01', 'desk-03']
print(rejected)             # [('help-02', '17 tokens > limit 12')]
print(search(table, "how do I reset my password", allowed))  # desk-03, about 0.447
```

The IDs are readable stand-ins for content hashes. You can save `table` as a JSON file.

#### Trace it by hand

| Chunk | Words | Total tokens | Counts [refunds, shipping, security] | Stored vector |
| --- | --- | --- | --- | --- |
| ship-01 | 6 | 9 | [0, 3, 0] | [0, 1, 0] |
| help-02 | 14 | **17** | not encoded | rejected |
| desk-03 | 6 | 9 | [0, 2, 1] | [0, 0.894, 0.447] |

For `desk-03`, the length is $\sqrt{0^2+2^2+1^2}=\sqrt5\approx2.236$. Dividing each entry by it gives the stored vector.

**Why normalize?** On unit vectors (ch00.it06), dot product equals cosine, and $\lVert q-c\rVert^2 = 2-2\,(q\cdot c)$. All three give the same ranking, so a plain dot product is enough.

**Why a row-to-ID map?** Rejecting `help-02` made `desk-03` row 1 instead of row 2. A vector carries no name, so the map is the only link back to its text, version and ACL.

**What silent cutting would have done:** `toy_model` alone gives `help-02` the counts [3, 0, 0]. Delete the password row and you get the identical vector. That **tail-change check** shows the row was never read.

#### Fix the cause, then rebuild

Split at row boundaries and repeat the table header. Raising an error only *detects* the problem. Re-chunking solves it.

```python
chunks[1:2] = [   # replace help-02 with two chunks
    {"id": "help-02a", "text": "Help table. Shoes: refund with receipt. Hats: refund allowed."},
    {"id": "help-02b", "text": "Help table. Passwords: reset by security desk."},
]
allowed = {c["id"] for c in chunks}
table, rejected = build_table(chunks)
print(rejected)             # []
print(search(table, "how do I reset my password", allowed))  # help-02b, 1.0
```

| Row | Chunk ID | Vector | Score with query [0, 0, 1] |
| --- | --- | --- | --- |
| 0 | ship-01 | [0, 1, 0] | 0 |
| 1 | help-02a | [1, 0, 0] | 0 |
| 2 | help-02b | [0, 0, 1] | **1.000** |
| 3 | desk-03 | [0, 0.894, 0.447] | 0.447 |

The new text has new content hashes, hence new IDs. For this one query, hit rate@1 goes from 0 to 1. One query shows that the bug is fixed, not that retrieval is good in general.

#### Why matching sizes are not enough

Suppose revision `v2` of the toy model lists its topics as [security, refunds, shipping]. The password query now becomes [1, 0, 0]. Scored against the `v1` table, it matches **`help-02a`, the refund chunk, with a perfect 1.0**.

The sizes match, both vectors have length 1, and no arithmetic fails. Only the setup record can stop it. Real model versions differ in less tidy ways than a reordering, and you should assume no relationship between their spaces unless the publisher documents one.

#### The same steps with a real model

E5-small-v2 produces 384-number vectors, and its card says long texts are cut to at most 512 tokens. [github](https://github.com/david-tempelmann/databricks-ml-examples/blob/master/llm-models/embedding/e5-v2)[huggingface](https://huggingface.co/intfloat/e5-small-v2)

```python
from sentence_transformers import SentenceTransformer

REVISION = "PASTE_COMMIT_HASH"     # replace with the snapshot you tested
model = SentenceTransformer("intfloat/e5-small-v2", revision=REVISION)

def encode_passage(text):
    full = "passage: " + text
    ids = model.tokenizer(full, truncation=False)["input_ids"]  # includes markers
    if len(ids) > model.max_seq_length:
        raise ValueError(f"{len(ids)} tokens > limit {model.max_seq_length}")
    return model.encode(full, normalize_embeddings=True).tolist()
```

The query function is the same with `"query: "`. Read the limit from the component that actually cuts. For `all-MiniLM-L6-v2`, text over 256 word pieces is truncated by default, although a tokenizer loaded on its own may allow 512. [huggingface](https://huggingface.co/mmine/all-MiniLM-L6-v2)[huggingface](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/discussions/66)

### Faded Example

A different toy setup: limit **10** tokens, 2 markers, query prefix `find:` , passage prefix empty. The two vector positions count billing words {invoice, billing} and login words {login, password}.

> [!question] Fill the gaps  
> Chunks:
>
> - `inv-07`: `Invoice totals appear on the billing page.`
> - `log-03`: `Login fails after five tries. Call support to unlock your login.`
> - `mix-11`: `Billing login: use your invoice email.`
>
> 
>
```python
for c in chunks:
    full = ______ + c["text"]                # (a)
    n = len(full.split()) + ______           # (b)
    if n > ______:                           # (c)
        rejected.append(c["id"])
        continue
    rows.append(______(toy_model(full)))     # (d)
    row_to_id.append(______)                 # (e)
```
>
> Then write down `rejected`, `row_to_id` and `rows`, and say how you would repair each rejected chunk.

> [!check]- Answer & Why
>
> - (a) `SETUP["passage_prefix"]`, which is empty here. Adding `find:`  to chunks would use the query format on the wrong side.
> - (b) `SPECIAL`, or 2. Markers occupy room even though you did not type them.
> - (c) `SETUP["limit"]`, or 10.
> - (d) `normalize`.
> - (e) `c["id"]`, appended only after the row succeeds.
>
> Token totals are 9, 13 and 8, so `rejected = ["log-03"]`.
>
> `row_to_id = ["inv-07", "mix-11"]`
>
> `rows = [[1, 0], [0.894, 0.447]]`, from counts [2, 0] and [2, 1].
>
> **Repair:** split into `Login fails after five tries.` (7 tokens) and `Call support to unlock your login.` (8 tokens). Both fit, and each becomes [0, 1]. Check that the split did not separate a condition from its remedy in a way your questions depend on. If it did, the second chunk needs that context repeated within the budget, or the reader needs the parent section.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Chunker counts words or uses another tokenizer | Chunks overflow the encoder | Budget with the encoder's tokenizer, leaving room for prefix, markers and heading path |
| Long query, such as a pasted log | The actual question may be cut off the end | Check query length too |
| A hosted service or library handles length for you | Some reject long input, others may cut it | Read its documentation and test with an oversized input |
| A helper adds the prefix automatically | You add it a second time | Know the exact string that reaches the model |
| You "fix" overflow by cutting every N tokens | Values are severed from headers | Split at structural boundaries, as in ch02 |
| A hosted model changes under the same name | Your setup record still matches | Use a fixed version name where offered, and re-run gold queries regularly |

**When two encoders are allowed.** The rule is one *space*. Some model families are deliberately built to share one. For example, Voyage documents that its Voyage 4 models map text into the same vector space. Mix models only when the publisher states this, and record both names in the setup record. [vercel](https://vercel.com/ai-gateway/models/voyage/voyage-4.md)

**Permissions.** The vector table enforces nothing by itself. Use each row's ID to look up its ACL and exclude forbidden rows *before* taking the top-k. Post-filtering after top-k can leave too few permitted results, lowering recall, and lets restricted text reach a later stage.

**Keep lexical search.** A fully encoded chunk can still lose to a look-alike identifier in dense retrieval. Correct encoding does not replace BM25.

**Diagnosing a missed answer.** Walk the trace in order and stop at the first "no":

1. Is the gold evidence span intact in some chunk record? If not, look at extraction or chunking.
2. Is that chunk's ID in `row_to_id`? If not, it was never stored.
3. Is its formatted length within the limit? If not, part of it was never read.
4. Do the query and table setups match?
5. Is the user permitted to read it?
6. Is it in the top-k? If not, the problem is in ranking.
7. It reached the prompt but the answer is wrong: look at generation.

If the evidence never reached the prompt and the model answered anyway, the answer is an ungrounded claim. Its root cause may still be step 2 or 3.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: build the table  
> Limit 16 tokens, 2 markers, prefixes `query:`  and `passage:`  (1 token each), 1 word = 1 token.
>
| Chunk | Words | Counts if the whole text were read |
| --- | --- | --- |
| p-1 | 11 | [3, 4] |
| p-2 | 15 (answer is in the last 2 words) | [1, 0] |
| p-3 | 13 | [0, 5] |
>
> 1. Give `rows`, `row_to_id` and the rejected list.
> 2. The query's raw counts are [0, 2]. Which chunk ranks first, and with what score?
> 3. A colleague sets `row_to_id = [c["id"] for c in chunks]` before the loop. What happens?

> [!check]- Answer & Why
>
> 1. Totals are 14, 18 and 16. `p-3` fits exactly, because the limit is inclusive. `p-2` is 2 tokens over, so silent cutting would have removed precisely its 2 answer words. Result: `rows = [[0.6, 0.8], [0, 1]]`, `row_to_id = ["p-1", "p-3"]`, rejected `["p-2"]`.
> 2. The query normalizes to [0, 1]. `p-3` scores 1.0 and `p-1` scores 0.8, so `p-3` ranks first. `p-2` cannot appear until it is re-chunked, which is why a non-empty rejected list should fail the build.
> 3. There are now 3 IDs for 2 rows. Row 1 holds the vector of `p-3` but is labeled `p-2`. The search returns `p-2` with score 1.0, so the wrong text goes into the prompt with no error. Check that `len(rows) == len(row_to_id)`, and append both in the same step. Equal lengths alone do not prove the order is right.

> [!question] Problem 2: a new situation  
> A support team upgrades to a new encoder with the same vector size, 768. Their ingestion job skips any chunk whose content hash already has a vector. The query service now uses the new model. Nothing errors. Recently edited articles are found well, but untouched ones rarely are. Diagnose the cause and give a repair.

> [!check]- Answer & Why  
> **Cause:** the table mixes two vector spaces. Unchanged chunks have unchanged hashes, so they kept old-model vectors. Edited chunks got new-model vectors. New-model queries compare meaningfully only with the latter. The table is a derived copy, and here it is stale with respect to the *encoder*, not the text.
>
> **Repair:**
>
> - Decide whether to skip a chunk using both its content hash **and** the setup record.
> - Build a new, separate table by re-encoding every chunk. Recount lengths, since the limit, tokenizer or prefixes may have changed.
> - Confirm that nothing was rejected and every chunk has exactly one row.
> - Compare hit rate or Recall@k on the same gold queries.
> - Switch the query encoder and the table together. Keep the old pair intact in case you must roll back.
>
> A matching vector size of 768 is what let this go unnoticed.

### Retention Anchors

**Decision triggers**

- Turning text into a vector: ask *which role, which format, how many tokens?*
- Changing the model, revision, prefix or normalization: rebuild the whole table.
- Good text exists but is never retrieved: check that it has a row and was read to the end.

**Invariants**

- Every row has exactly one chunk ID, in the same order.
- Every stored input is within the limit, or appears on the rejected list instead.
- Query and table share one setup, or one publisher-documented space.
- Stored and query vectors have length 1.

**Error traps**

- "No error" does not mean "all read."
- "Same size" does not mean "same space."
- A rejected chunk that nobody re-chunks is still missing.
- Cutting to fit can destroy the evidence you meant to retrieve.
