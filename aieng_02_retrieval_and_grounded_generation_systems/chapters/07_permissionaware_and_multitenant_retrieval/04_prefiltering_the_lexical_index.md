## Pre-Filtering the Lexical Index

### Advance Organizer

**Goal.** You will enforce permissions *inside* BM25 search, before the ranking is cut to the top $k$. Whenever $k$ permitted matches exist, the result holds $k$ permitted matches.

**Prerequisites.**

- **BM25 top-k (ch03.it06):** BM25 adds up, for each query term, a score for every chunk in that term's posting list, then keeps the $k$ highest totals.
- **One authorization rule (ch07.it01):** A principal (a verified user plus their groups) may read a chunk only if the tenant matches and at least one group is on the chunk's access list; everything else is denied.

**Connections.** The *posting list* (term → IDs of chunks containing it) is where the permission check goes. *Inverse document frequency* (IDF, the extra weight given to rare terms) is where information can leak.

**When this applies.** Use this procedure when several principals search one shared lexical index and not all of them may read every chunk.

| Term | Plain meaning |
| --- | --- |
| **Post-filter** | Rank everything, cut to $k$, then delete what the user may not see |
| **Pre-filter** | Decide what the user may see first, and rank only that |
| **Term statistics** | The counts BM25 scores with: $N$ (number of chunks), $df$ (chunks containing a term), $avgdl$ (average chunk length) |

> [!question] Entry Prediction  
> Dana belongs to tenant `acme`, group `staff`. Another company, `globex`, shares the index. Dana searches `kestrel budget` with $k = 2$.
>
| ID | Tenant | Allowed group | Text |
| --- | --- | --- | --- |
| a1 | acme | staff | travel budget policy update |
| a2 | acme | staff | budget review meeting notes |
| a3 | acme | staff | kestrel nesting box order |
| a4 | acme | finance | budget salary bands confidential |
| a5 | acme | staff | office wifi setup guide |
| g1 | globex | staff | kestrel budget kestrel plan |
| g2 | globex | staff | kestrel budget budget review |
| g3 | globex | exec | kestrel layoff schedule draft |
| g4 | globex | staff | kestrel vendor contract terms |
>
> 1. The system ranks all nine chunks, keeps the top 2, then removes forbidden ones. How many results does Dana get?
> 2. You move the filter before the cut but still count $df$ over all nine chunks. Can `globex` text still affect what Dana sees?

> [!check]- Answer & Why
>
> 1. **Zero.** `g1` and `g2` each contain both query words, one of them twice, so they take both top slots. The filter then deletes both. Dana has three permitted matches (`a1`, `a2`, `a3`) and sees none.
> 2. **Yes.** The `globex` chunks are never returned, but they change the weight of each word. That changes the order of Dana's own results, as the worked example shows.

### Conceptual Why + Worked Example

#### The failure, concretely

With statistics from all nine chunks, `g1` and `g2` score 0.6454 each. Every other matching chunk scores 0.2717. A cut to 2 keeps only `globex` chunks, and post-filtering returns `[]`.

No error is raised. The generator receives no evidence. If abstention is not enforced, it may answer closed-book and produce an ungrounded claim. The per-stage trace shows the real cause: the lexical stage handed over nothing, so this is a **retrieval failure**, not a generation failure.

`kestrel` is also the kind of exact name that dense vectors can blur, which is why the lexical list stays in a hybrid pipeline and must be correct on its own.

#### The shape of the fix

```mermaid
flowchart TD
    subgraph BROKEN["Post-filter: cut, then check"]
        B1["Score every matching chunk"] --> B2["Cut to top k"]
        B2 --> B3["Delete forbidden chunks"]
        B3 --> B4["Anywhere from 0 to k results"]
    end
    subgraph FIXED["Pre-filter: check, then cut"]
        P["Principal"] --> A["Allowed-ID set for this request"]
        Q["Query terms"] --> L["Posting lists"]
        L --> C{"ID in allowed set?"}
        A --> C
        C -- "no" --> X["Skip"]
        C -- "yes" --> S["Add to score"]
        T["Term statistics for this tenant only"] --> S
        S --> K["Cut to top k"]
    end
```

#### Three moves and why each works

**Move 1: build an allowed-ID set per request.** This is the set of chunk IDs *this* principal may read, produced by applying the one authorization rule to each chunk. Build it fresh for each request: a stored copy can go stale when groups change. A set makes each later membership check fast.

**Move 2: filter during score accumulation.** While walking a posting list, skip any ID outside the set *before* adding to its score. A forbidden chunk never gets a score, so it cannot occupy a top-$k$ slot.

**Move 3: use tenant-scoped term statistics.** Count $N$, $df$ and $avgdl$ from the requester's tenant only. Other tenants' text then cannot change any weight.

The smoothed IDF simplifies neatly ($\ln$ is the natural logarithm, `math.log` in Python):

$$
idf = \ln\left(\frac{N - df + 0.5}{df + 0.5} + 1\right) = \ln\left(\frac{N+1}{df+0.5}\right)
$$

Each term then adds:

$$
idf \times \frac{tf}{tf + k_1\left(1 - b + b\cdot\frac{dl}{avgdl}\right)}
$$

Here $tf$ is how often the term occurs in the chunk and $dl$ is the chunk's length. We use $k_1 = 1.2$ and $b = 0.75$. Some versions also multiply by $(k_1+1)$; that constant does not change the order.

#### Complete implementation

```python
import math
from collections import Counter, defaultdict

K1, B = 1.2, 0.75

def chunk(tenant, acl, text):
    return {"tenant": tenant, "acl": set(acl.split()), "text": text}

CHUNKS = {
    "a1": chunk("acme", "staff", "travel budget policy update"),
    "a2": chunk("acme", "staff", "budget review meeting notes"),
    "a3": chunk("acme", "staff", "kestrel nesting box order"),
    "a4": chunk("acme", "finance", "budget salary bands confidential"),
    "a5": chunk("acme", "staff", "office wifi setup guide"),
    "g1": chunk("globex", "staff", "kestrel budget kestrel plan"),
    "g2": chunk("globex", "staff", "kestrel budget budget review"),
    "g3": chunk("globex", "exec", "kestrel layoff schedule draft"),
    "g4": chunk("globex", "staff", "kestrel vendor contract terms"),
}

def build_index(chunks):
    postings = defaultdict(dict)        # term -> {chunk_id: tf}
    length, stats = {}, {}              # stats are kept PER TENANT
    for cid, c in chunks.items():
        counts = Counter(c["text"].split())
        length[cid] = sum(counts.values())
        s = stats.setdefault(c["tenant"],
                             {"N": 0, "total_len": 0, "df": Counter()})
        s["N"] += 1
        s["total_len"] += length[cid]
        s["df"].update(counts.keys())   # each chunk counts once per term
        for term, tf in counts.items():
            postings[term][cid] = tf
    return postings, length, stats

def allowed_ids(principal, chunks):     # Move 1
    return {cid for cid, c in chunks.items()
            if c["tenant"] == principal["tenant"]          # tenant wall
            and c.get("acl", set()) & principal["groups"]} # no ACL: denied

def search(query, principal, chunks, index, k):
    postings, length, stats = index
    allowed = allowed_ids(principal, chunks)
    if not allowed:                     # deny by default
        return []
    s = stats[principal["tenant"]]      # Move 3
    N, avgdl = s["N"], s["total_len"] / s["N"]
    scores = defaultdict(float)
    for term in query.split():
        df = s["df"][term]
        if df == 0:                     # term unused in this tenant
            continue
        idf = math.log((N + 1) / (df + 0.5))
        for cid, tf in postings[term].items():
            if cid not in allowed:      # Move 2: skip BEFORE scoring
                continue
            norm = 1 - B + B * length[cid] / avgdl
            scores[cid] += idf * tf / (tf + K1 * norm)
    # filter is already done, so this cut is safe; ties break by ID
    return sorted(scores.items(), key=lambda p: (-p[1], p[0]))[:k]

dana = {"tenant": "acme", "groups": {"staff"}}
top = search("kestrel budget", dana, CHUNKS, build_index(CHUNKS), k=2)
print([(cid, round(score, 4)) for cid, score in top])
# [('a3', 0.6301), ('a1', 0.245)]
```

The toy analyzer is `split()` because the texts are already lowercase and unpunctuated. In your pipeline, use one identifier-preserving analyzer at both index and query time.

#### The same run by hand

**Allowed set:** `{a1, a2, a3, a5}`. `a4` is in Dana's tenant but not in her group.

**Tenant statistics** (`acme` has $N = 5$, and every chunk has 4 tokens, so $avgdl = 4$):

| Term | $df$ in acme | $idf$ |
| --- | --- | --- |
| kestrel | 1 (a3) | $\ln(6/1.5) = 1.386$ |
| budget | 3 (a1, a2, a4) | $\ln(6/3.5) = 0.539$ |

**Accumulation.** Since $dl = avgdl$ and every permitted match has $tf = 1$, each term part is $1/2.2 = 0.4545$.

| Posting list | Skipped | Scored |
| --- | --- | --- |
| kestrel: a3, g1, g2, g3, g4 | g1, g2, g3, g4 | a3 = $1.386 \times 0.4545 = 0.630$ |
| budget: a1, a2, a4, g1, g2 | a4, g1, g2 | a1 = a2 = $0.539 \times 0.4545 = 0.245$ |

**Cut:** `a3`, then `a1` (it ties with `a2` and wins on ID).

**Compare.** With statistics from all nine chunks, both words have $df = 5$, so `a1`, `a2` and `a3` tie at 0.2717. The top 2 becomes `a1`, `a2`, and `a3` disappears. If `a3` were the gold chunk, Recall@2 would be 0 with corpus-wide statistics and 1 with tenant statistics.

#### Refuting "corpus-wide statistics reveal nothing"

The claim sounds plausible because no foreign text is ever returned. But a score is a calculation, and you can solve a calculation backwards.

Suppose the system pre-filters results correctly, uses corpus-wide statistics, and shows scores. Mallory, an `acme` staff user who knows the formula, wants to learn whether others write about `kestrel`.

1. She uploads one chunk: `kestrel zzqx filler text`. The corpus now has 10 chunks, which she does not know.
2. She searches the made-up word `zzqx` and sees score 0.90565. Only her chunk has it, so $df = 1$. Since $tf = 1$ and length is average, $idf = 2.2 \times score$. Undoing the logarithm (`math.exp`) gives $N + 1 = 1.5 \cdot e^{2.2 \times 0.90565} = 11$.
3. She searches `kestrel` and her chunk scores 0.23913. Solving for $df$: $df = 11 / e^{2.2 \times 0.23913} - 0.5 = 6$.
4. She can see only 2 chunks containing `kestrel` (`a3` and her own). **So 4 hidden chunks contain it.**

With tenant statistics, the same probe scores 0.4680, which solves to $df = 2$: exactly what she can already read.

The toy keeps all lengths equal to keep the algebra short. Hiding scores is not a fix, because result order also depends on the statistics. Büttcher and Clarke (FAST 2005) demonstrated that ranking first and filtering afterwards lets an ordinary user learn about files they have no right to read. The problem is current in real products: Elastic's documentation warns that restricted documents still count toward Elasticsearch's ranking statistics, so enabling its document-level security alone does not give you Move 3. [static.usenix.org](https://static.usenix.org/event/fast05/tech/buettcher.html)[elastic](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/security-limitations.html)

### Faded Example

Lee is in tenant `globex`, group `staff`. Lee searches `kestrel layoff` with $k = 2$.

**Step 1 (done for you).** `allowed = {g1, g2, g4}`. `g3` is `exec` only.

**Step 2.** Fill in the tenant statistics.

| Term | $df$ in globex | $idf$ |
| --- | --- | --- |
| kestrel | ____ | ____ |
| layoff | ____ | ____ |

**Step 3.** Score each allowed chunk. **Step 4.** Cut to 2.

**Step 5.** Complete the two blank lines.

```python
s = ____________________            # which statistics?
for cid, tf in postings[term].items():
    if ____________________:        # when to skip?
        continue
```

> [!question] Faded Check  
> Complete Steps 2 to 5. Which query term has the larger IDF, and how much does it add to Lee's results?

> [!check]- Answer & Why  
> **Statistics** ($N = 4$, so $N+1 = 5$):
>
| Term | $df$ | $idf$ |
| --- | --- | --- |
| kestrel | 4 | $\ln(5/4.5) = 0.105$ |
| layoff | 1 | $\ln(5/1.5) = 1.204$ |
>
> **Scores:** `g1` has $tf = 2$, giving $0.105 \times 2/3.2 = 0.066$. `g2` and `g4` each get $0.105 \times 1/2.2 = 0.048$.
>
> **Top 2:** `g1`, `g2` (`g2` ties with `g4` and wins on ID).
>
> **Code:**
>
> 
>
```python
s = stats[principal["tenant"]]
if cid not in allowed:
```
>
> **Why:** `layoff` has by far the larger IDF but adds **nothing**. Its only chunk, `g3`, is skipped before scoring. A high weight cannot lift a chunk that is never scored. `g3` still counted toward $df$, because these statistics cover the whole tenant, not only Lee's allowed set.

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| Fewer than $k$ permitted chunks match | Fewer than $k$ results | Correct. Never pad with other chunks |
| Empty allowed set or missing ACL | No access | Return `[]` or skip the chunk; never default to open |
| Another code path (exact-ID lookup, suggestions, hit counter) | It can bypass the check | Apply the same rule on every path |
| Groups inside one tenant must not learn about each other | Tenant statistics still leak across groups | Compute statistics over the allowed set |
| Very small tenant | IDF carries little information; with $N = 1$, every present term gets $\ln(2/1.5) = 0.29$ | Expect ranking to rest on $tf$ and length |

**The stricter statistics variant.** Replace the three tenant counts inside `search`:

```python
N = len(allowed)
avgdl = sum(length[c] for c in allowed) / N
# inside the term loop:
df = sum(1 for cid in postings.get(term, {}) if cid in allowed)
```

The price is extra counting on every request.

**What this design does not fix.**

- **Timing.** The loop still visits other tenants' postings before skipping them, so response time can vary with text the user cannot read. This side channel (information escaping through something other than content) remains; record it as a known risk.
- **Cost.** `allowed_ids` scans every chunk. To speed it up, keep a posting list of IDs for each (tenant, group) pair and OR-merge the principal's lists.
- **The dense path.** This protects only the BM25 list. If the ANN list is not also restricted before its own top $k$ cut, forbidden chunks can enter rank fusion and reach the reranker, logs and prompt.

**Locate the failure before changing anything.**

| What the trace shows | Failing stage |
| --- | --- |
| Permitted gold chunk missing and fewer than $k$ candidates after a permission filter | Retrieval: filter placed after the cut |
| Gold chunk matches but sits below the cut | Retrieval: ranking |
| Gold chunk shares no term with the query | Retrieval: lexical recall (dense search may find it) |
| Gold value separated from its header | Chunking |
| Gold evidence is in the prompt but the answer is wrong or uncited | Generation |

Score Recall@k for each principal against gold spans **that principal may read**.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Principal: tenant `north`, group `ops`. Query: `seal`. Use $k = 2$, $k_1 = 1.2$, $b = 0.75$.
>
| ID | Tenant | Group | Length $dl$ | $tf$ of `seal` |
| --- | --- | --- | --- | --- |
| n1 | north | ops | 2 | 1 |
| n2 | north | ops | 6 | 2 |
| n3 | north | hr | 4 | 1 |
| s1 | south | ops | 20 | 1 |
| s2 | south | ops | 20 | 0 |
>
> (a) Give the allowed set, the tenant statistics, both scores and the ranked result.  
> (b) A colleague filters during accumulation but uses corpus-wide statistics. What changes?

> [!check]- Answer & Why  
> **(a)** Allowed = `{n1, n2}`. `s1` has a group named `ops`, but the tenant differs, so it is denied.  
> Tenant statistics: $N = 3$, $avgdl = 12/3 = 4$, $df = 3$, $idf = \ln(4/3.5) = 0.1335$.
>
> - `n1`: $1/(1 + 1.2 \times 0.625) = 0.571$, score **0.0763**
> - `n2`: $2/(2 + 1.2 \times 1.375) = 0.548$, score **0.0732**
>
> Result: `n1`, `n2`.
>
> **(b)** $N = 5$, $avgdl = 52/5 = 10.4$, $df = 4$, $idf = \ln(6/4.5) = 0.2877$. Now `n1` scores 0.195 and `n2` scores 0.204, so **the order flips**.
>
> **Why:** the long `south` chunks raise $avgdl$. That makes `n2` look short, shrinking its length penalty. A north user's ranking now depends on how long south's documents are, even though none is returned. Corpus-wide $avgdl$ is a leak path too, not only $df$.

> [!question] Transfer  
> A help-desk product pre-filters ranked results correctly and uses tenant-scoped statistics. Its search page also shows:
>
> 1. autocomplete suggestions taken from every term in the index;
> 2. "About N results", counted from the OR-merged posting lists.
>
> Is it safe? State the fix for each using set operations.

> [!check]- Answer & Why  
> **No. Both leak, although the ranked list is correct.**
>
> 1. A suggestion can show a project codename or customer name that appears only in another tenant's text. **Fix:** offer a term only if its posting list intersected with the allowed set is non-empty.
> 2. The count includes forbidden chunks, so typing a guessed word shows whether it exists elsewhere. **Fix:** count the merged IDs intersected with the allowed set.
>
> **Why:** authorization covers everything derived from restricted text, not only the text itself. Each feature that reads the index is a separate path that needs the same rule.

### Retention Anchors

**Decision triggers**

- Shared index and differing permissions → build the allowed-ID set first.
- You see "search, take top $k$, then filter" → move the check into accumulation.
- A score, rank, count or suggestion reaches the user → ask which chunks influenced it.

**Invariants**

- **Check → score → cut**, in that order.
- Every returned ID is in the allowed set.
- If $k$ permitted chunks match, $k$ are returned.
- Chunks outside the statistics scope cannot change any score. The scope is the tenant at minimum, or the allowed set when stricter.

**Common error traps**

- Over-fetching (taking more than $k$ before filtering) and calling it fixed. It only makes starvation less frequent.
- Pre-filtering results but keeping corpus-wide $N$, $df$ or $avgdl$.
- Securing BM25 while leaving the dense path, counts or suggestions unfiltered.
