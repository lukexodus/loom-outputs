## An Index with Counts and Lengths

### Advance Organizer

**Goal.** Build an index over chunk records that stores:

- how often each term occurs in each chunk
- how many chunks contain each term
- how long each chunk is, and the average length

Then you will check the stored numbers against counts made by hand.

**What you already have**

- **Posting list:** for each term, the list of IDs of the items that contain it.
- **Chunk record:** one retrievable piece of text with a stable ID, a version, a tenant and an access-control list (ACL).
- **Analyzer:** the rule that turns text into **tokens** (the pieces that get counted). A **term** is one distinct token value, used as a lookup key. In `reset, reset`, there are two tokens and one term.

**Four new quantities**

| Name | Short form | Question it answers |
| --- | --- | --- |
| Term frequency | tf | How many times does this term occur **in this chunk**? |
| Document frequency | df | **In how many chunks** does this term occur at all? |
| Chunk length | dl | How many tokens does this chunk have? |
| Average length | avgdl | What is the mean of all chunk lengths? |

The word "document" in *document frequency* is a historical name. It means whatever unit you retrieve, which here is the **chunk**.

**When this applies.** Use this procedure in the offline ingestion path, whenever you need keyword (lexical) search that does more than report whether a term is present.

---

> [!question] Entry Prediction  
> Here are three chunks:
>
> - `c1`: "E-4012: bleed the pump. Bleed slowly, then bleed again."
> - `c2`: "E-4021: replace the pump seal."
> - `c3`: "Pump warranty covers parts."
>
> A first attempt builds plain posting lists and adds the chunk ID once **for every token**:
>
> 
>
```python
for term in analyze(chunk["text"]):
    if term not in postings:
        postings[term] = []
    postings[term].append(chunk["chunk_id"])
```
>
> The author then treats `len(postings[term])` as the number of chunks containing the term. What does it report for `bleed` and for `pump`?

> [!check]- Answer & Why  
> It reports **3 for both**.
>
> - `bleed` gives `["c1", "c1", "c1"]`: three occurrences, but only **one** chunk.
> - `pump` gives `["c1", "c2", "c3"]`: three occurrences in **three** chunks.
>
> The list length counts total occurrences, not chunks. Two very different situations now look the same, so the index must keep "how often here" and "in how many places" apart.

---

### Conceptual Why + Worked Example

#### Why store these numbers at all?

A posting list of bare IDs can say that `c1` contains `bleed`, but not whether it says so once or three times. Storing **tf** inside each posting (one entry in a posting list) keeps that information.

**df** describes a term across the whole collection. **dl** records how big each chunk is, and **avgdl** records what a typical size is. Later scoring will need all of these.

You compute them during ingestion because otherwise every query would have to re-read and re-analyze the chunk text, and that work grows with the number of chunks.

```mermaid
flowchart LR
    A["Chunk records<br/>chunk_id, tenant, acl, text"] --> B["Analyzer<br/>text to tokens"]
    B -->|"count all tokens per chunk"| C["lengths<br/>chunk_id to dl"]
    B -->|"count repeats per term"| D["postings<br/>term to chunk_id and tf"]
    D -->|"count entries per term"| E["df<br/>term to number of chunks"]
    C -->|"count and average"| F["N and avgdl"]
```

Here $N$ is the number of chunks in the index.

#### Step 1: Fix the analyzer and write out the tokens

Every count depends on what counts as a token, so decide that first. This unit's rule is:

- lowercase everything
- keep hyphenated identifiers such as `e-4012` whole
- drop other punctuation
- no stemming (cutting words down to a root) and no removal of common words

| Chunk | Tokens | dl |
| --- | --- | --- |
| `c1` | `e-4012` `bleed` `the` `pump` `bleed` `slowly` `then` `bleed` `again` | 9 |
| `c2` | `e-4021` `replace` `the` `pump` `seal` | 5 |
| `c3` | `pump` `warranty` `covers` `parts` | 4 |

Length counts **every token, including repeats**. It does not count characters or distinct terms.

#### Step 2: Lay the counts out as a grid

Each cell is a tf. A dot means the term is absent.

| Term | `c1` | `c2` | `c3` | df | Total occurrences |
| --- | --- | --- | --- | --- | --- |
| `e-4012` | 1 | · | · | 1 | 1 |
| `bleed` | **3** | · | · | **1** | **3** |
| `the` | 1 | 1 | · | 2 | 2 |
| `pump` | 1 | 1 | 1 | **3** | **3** |
| `slowly` | 1 | · | · | 1 | 1 |
| `then` | 1 | · | · | 1 | 1 |
| `again` | 1 | · | · | 1 | 1 |
| `e-4021` | · | 1 | · | 1 | 1 |
| `replace` | · | 1 | · | 1 | 1 |
| `seal` | · | 1 | · | 1 | 1 |
| `warranty` | · | · | 1 | 1 | 1 |
| `covers` | · | · | 1 | 1 | 1 |
| `parts` | · | · | 1 | 1 | 1 |
| **dl** (column sum) | **9** | **5** | **4** |  | 18 |

Read the grid in three directions:

- **One cell** is a tf.
- **Across a row**, the number of filled cells is df.
- **Down a column**, the sum of the cells is dl.

So **tf and df do not measure the same thing**. `bleed` and `pump` both occur 3 times in total. `bleed` has tf = 3 in one chunk and df = 1. `pump` has tf = 1 in each chunk and df = 3.

The average length is $(9 + 5 + 4) / 3 = 6$.

#### Step 3: State the general rules

$$
\text{tf}(t, c) = \text{number of times term } t \text{ occurs in chunk } c
$$

$$
\text{df}(t) = \text{number of chunks where } \text{tf}(t, c) \ge 1
$$

$$
\text{dl}(c) = \sum_{t} \text{tf}(t, c) \qquad \text{avgdl} = \frac{1}{N} \sum_{c} \text{dl}(c)
$$

#### Step 4: Turn the rules into code

The index is a dictionary of dictionaries: `postings[term][chunk_id]` holds tf. `re` is Python's module for **regular expressions**, which are small text patterns. The pattern below means "a run of letters or digits, optionally joined to more runs by hyphens."

```python
import re

TOKEN = re.compile(r"[a-z0-9]+(?:-[a-z0-9]+)*")

def analyze(text):
    return TOKEN.findall(text.lower())        # list of every match, in order

def build_index(chunks):
    if len(chunks) == 0:
        raise ValueError("no chunks to index")  # an average of nothing is undefined
    postings = {}                             # term -> {chunk_id: tf}
    lengths = {}                              # chunk_id -> dl
    for chunk in chunks:
        cid = chunk["chunk_id"]
        if cid in lengths:                    # same chunk twice would double its tf
            raise ValueError("duplicate chunk_id: " + cid)
        tokens = analyze(chunk["text"])       # analyze once, use for both counts
        if len(tokens) == 0:
            raise ValueError("empty chunk: " + cid)
        lengths[cid] = len(tokens)            # repeats included
        for term in tokens:
            if term not in postings:
                postings[term] = {}
            # one key per chunk; its value grows with each repeat
            postings[term][cid] = postings[term].get(cid, 0) + 1

    df = {}
    for term in postings:                     # after all chunks are in
        df[term] = len(postings[term])        # number of chunk keys = number of chunks

    total = 0
    for cid in lengths:
        total = total + lengths[cid]

    return {"postings": postings, "lengths": lengths, "df": df,
            "N": len(lengths), "avgdl": total / len(lengths)}
```

`.get(cid, 0)` means "the stored count, or 0 if there is none yet." `raise ValueError` stops the script with your message.

The index holds only chunk IDs. Text, version, tenant and ACL stay in the chunk record, which you look up by ID.

#### Step 5: Verify against the hand counts

`assert` stops the script if the statement after it is false. The real IDs would be content hashes; `c1` to `c3` keep the example readable.

```python
chunks = [
    {"chunk_id": "c1", "tenant": "acme", "acl": ["support"],
     "text": "E-4012: bleed the pump. Bleed slowly, then bleed again."},
    {"chunk_id": "c2", "tenant": "acme", "acl": ["support"],
     "text": "E-4021: replace the pump seal."},
    {"chunk_id": "c3", "tenant": "acme", "acl": ["support", "sales"],
     "text": "Pump warranty covers parts."},
]
idx = build_index(chunks)

assert idx["postings"]["bleed"] == {"c1": 3}
assert idx["df"]["bleed"] == 1
assert idx["postings"]["pump"] == {"c1": 1, "c2": 1, "c3": 1}
assert idx["df"]["pump"] == 3
assert idx["lengths"] == {"c1": 9, "c2": 5, "c3": 4}
assert idx["avgdl"] == 6.0

# Consistency check: each column of the grid must add up to that chunk's length
for cid in idx["lengths"]:
    column_sum = 0
    for term in idx["postings"]:
        column_sum = column_sum + idx["postings"][term].get(cid, 0)
    assert column_sum == idx["lengths"][cid]

print("all checks passed")
```

You need both kinds of check. The column check catches bookkeeping bugs. The hand counts catch a wrong analyzer, which can produce numbers that agree with each other and are still not what you meant.

---

### Faded Example

A different tenant has these chunks:

- `g1`: "Router R-7 reboot: hold reset, then reset again."
- `g2`: "Reset the router password."
- `g3`: "Change your password often. A password should be long."

> [!question] Fill the blanks  
> The first row is done for you.
>
| Chunk | Tokens | dl |
| --- | --- | --- |
| `g1` | `router` `r-7` `reboot` `hold` `reset` `then` `reset` `again` | 8 |
| `g2` | (A) | (B) |
| `g3` | (C) | (D) |
>
| Term | postings (chunk: tf) | df |
| --- | --- | --- |
| `r-7` | {g1: 1} | 1 |
| `reset` | (E) | (F) |
| `password` | (G) | (H) |
>
> avgdl = (I)
>
> Complete the two key lines of code:
>
> 
>
```python
postings[term][cid] = ______          # (J)
df[term] = ______                     # (K)
```

> [!check]- Answer & Why
>
> - **(A), (B):** `reset` `the` `router` `password`, so dl = 4.
> - **(C), (D):** `change` `your` `password` `often` `a` `password` `should` `be` `long`, so dl = 9. Both copies of `password` count.
> - **(E), (F):** {g1: 2, g2: 1}, df = 2. There are 3 occurrences but only 2 chunks.
> - **(G), (H):** {g2: 1, g3: 2}, df = 2. The repeat inside `g3` raises tf, not df.
> - **(I):** $(8 + 4 + 9) / 3 = 7$.
> - **(J):** `postings[term].get(cid, 0) + 1`. It starts at 0 and adds one per occurrence in this chunk.
> - **(K):** `len(postings[term])`. Each chunk appears as a key only once, so the number of keys is the number of chunks.

---

### Boundary Conditions & Failure Modes

| What goes wrong | What you see | Caught by column check? | Fix |
| --- | --- | --- | --- |
| Analyzer splits identifiers | `e-4012` becomes `e` and `4012` | No | Keep identifiers whole and check them by hand |
| Same chunk ID indexed twice without the guard | tf doubles while dl stays the same | Yes | Keep the duplicate guard |
| Old and new versions both indexed | df, $N$ and avgdl include stale text | No | Rebuild from current chunk records only |
| df counted per source file | df is too low when many chunks of one file share a term | No | Count the retrieval unit, the chunk |
| dl measured on text other than what was indexed | dl disagrees with the sum of tf | Yes | Analyze once and use those tokens for both |

**The identifier case in numbers.** With the pattern `[a-z0-9]+`, both `c1` and `c2` gain the term `e`, so df(`e`) = 2. Lengths change to 10, 6 and 4. A search for `E-4012` can now match the `E-4021` chunk through the shared `e`. This is look-alike identifier confusion, created by your own analyzer.

**Indexed text decides the counts.** If you add a heading-path prefix to a chunk's indexed text, its tokens count toward tf and dl. If your analyzer emits both a whole identifier and its parts, decide whether the extra tokens count toward length, and apply that rule to every chunk. Use the same analyzer for queries.

#### Tenants: statistics can leak too

Put all tenants in one index and df(`pump`) counts other customers' chunks. Removing their chunks from the results afterwards does not remove their influence from df, $N$ or avgdl. Anything computed from those numbers is then shaped by restricted text.

The default for this course is **one set of postings and statistics per tenant**:

```python
def build_tenant_indexes(chunks):
    by_tenant = {}
    for chunk in chunks:
        tenant = chunk["tenant"]
        if tenant not in by_tenant:
            by_tenant[tenant] = []
        by_tenant[tenant].append(chunk)

    indexes = {}
    for tenant in by_tenant:
        indexes[tenant] = build_index(by_tenant[tenant])
    return indexes
```

This separates tenants. It does **not** enforce user-level ACLs inside a tenant. Search must still exclude unreadable chunks *before* taking the top-k, and the tenant's statistics still reflect all of that tenant's chunks. If that is unacceptable for some group of documents, give the group its own index.

When an answer is wrong, inspect these stored counts in your per-stage trace before blaming the language model. A counting defect happens in ingestion, before any prompt exists.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Using this unit's analyzer, index these chunks. Each already includes its heading-path prefix.
>
> - `h1`: "Refunds > EU: Refunds take 14 days."
> - `h2`: "Refunds > US: Refunds take 30 days."
> - `h3`: "Shipping > EU: Orders ship in 2 days; express orders ship next day."
>
> 1. By hand, give dl for each chunk and avgdl.
> 2. Give the postings with tf, and df, for `refunds`, `days`, `eu`, `orders` and `day`.
> 3. Write `build_index` from memory and assert your hand counts.

> [!check]- Answer & Why  
> **Lengths:** `h1` = 6, `h2` = 6, `h3` = 12, so avgdl = $24 / 3 = 8$. The `>` symbol produces no token, but the heading words do.
>
| Term | postings | df | Why |
| --- | --- | --- | --- |
| `refunds` | {h1: 2, h2: 2} | 2 | Heading and body both count toward tf |
| `days` | {h1: 1, h2: 1, h3: 1} | 3 | Once in each chunk |
| `eu` | {h1: 1, h3: 1} | 2 | Comes from the heading path |
| `orders` | {h3: 2} | 1 | Repeats raise tf only |
| `day` | {h3: 1} | 1 | Without stemming, `day` and `days` are different terms |
>
> For the code, check that tf is stored per chunk, dl includes repeats, df is computed from the number of chunk keys, and duplicate IDs and empty input are rejected.
>
> Also note that lowercasing turns the region `US` into `us`, the same term as the pronoun. A consistency check cannot reveal that kind of analyzer choice.

> [!question] Transfer: two bug reports from other systems  
> **A.** A log-search dashboard shows df(`timeout`) = 40 for an index of $N$ = 25 chunks.
>
> **B.** A configuration-search tool re-ingests one edited file overnight. Only one current chunk contains `retry-limit`, but df reports 2. Every column check passes, and the duplicate-ID guard never fired.
>
> For each, name the likely cause and the fix.

> [!check]- Answer & Why  
> **A.** df can never exceed $N$, because each chunk counts at most once. The dashboard is probably adding up **occurrences** and calling the total df. Another possibility is that df and $N$ come from different builds of the index. Recompute df as the number of distinct chunk IDs, and read both numbers from the same build.
>
> **B.** The edited chunk has new content, so it has a new content-hash ID. The old entry was probably **never removed**. The guard stays silent because the two IDs differ, and each stale or current chunk is internally consistent, so its column still adds up. Rebuild the index from the current chunk records, which are the source of truth. This also corrects $N$ and avgdl. Until then, the tool may return the outdated setting.

---

### Retention Anchors

**Decision triggers**

- "How often in **this** chunk?" means tf.
- "In **how many** chunks?" means df.
- "How big is this chunk?" means dl.
- A chunk was added, edited or deleted: update or rebuild the postings and every statistic together.

**Invariants** (statements that must always be true)

- For every indexed term, $1 \le \text{df} \le N$.
- For every chunk, the tf values add up to dl.
- One analyzer serves all chunks and all queries.
- Statistics include only the tenant's current chunks.

**Error traps**

- Appending an ID once per token and calling the list length df.
- Using the number of distinct terms as dl.
- Counting source files when you retrieve chunks.
- Trusting consistency checks without any hand counts.

**One-line memory:** tf is a cell, df counts a row's filled cells, dl sums a column.

**Next:** the following unit puts df to work in weighting query terms.
