## Unaided: BM25 vs Dense Head-to-Head

### Advance Organizer

**Where you are.** Chapter 4, unit 36. You have two retrievers and have seen each one fail:

- **BM25** (ch03.it07) scores only shared terms, so a chunk that says the same thing in different words can be invisible to it (*vocabulary mismatch*).
- **Dense retrieval** (ch04.it04) compares vectors, so it can blur identifiers, numbers, and negation. This is the exact-ID miss from ch01.it03.

**The problem this unit solves.** Knowing that both *can* fail does not tell you how often each fails on *your* documents and *your* users' questions. You will build a measurement that answers three questions:

1. Which queries does only BM25 get right?
2. Which queries does only dense get right?
3. How much evidence could you recover by taking candidates from both?

Dense search here is **exact** (every allowed chunk is scored), so a dense miss comes from the vectors and not from a search shortcut.

> [!question] Entry Prediction  
> On the same 10 queries, dense has mean Recall@3 of **0.65** and BM25 has **0.45**. You now pool both top-3 lists for each query. What is the recall of the pooled set?
>
> - (a) 0.65, because the stronger retriever already covers the weaker one.
> - (b) 1.10, because the two recalls add.
> - (c) Somewhere from 0.65 to 1.00, and the two averages cannot tell you where.

> [!check]- Answer & Why  
> **(c).** An average says *how much* each retriever found, not *which* chunks it found. If BM25's finds are all inside dense's finds, pooling gives 0.65. If they barely overlap, pooling can approach 1.00. Recall cannot exceed 1.00, so (b) is impossible. You have to compare the found chunks one by one.

### Concrete-to-Abstract Model

#### Concrete: two queries from a router help desk

| Query | The chunk that answers it | BM25 | Dense |
| --- | --- | --- | --- |
| "E-4417 on boot" | Troubleshooting entry for code E-4417 | Finds it: the code is a rare shared term | Misses: ranks the look-alike E-4471 entry instead |
| "how do I get money back" | Section titled "Refund eligibility" | Misses: the answer chunk shares no informative term | Finds it: the meanings are close |

Each retriever wins a query the other loses. **Recall@k** is the share of a query's gold chunks that appear in the top k results. With one gold chunk per query, both retrievers score $(1+0)/2 = 0.5$ here. The two equal scores hide two completely different sets of successes.

#### Representational: every gold chunk lands in one of four places

Check each gold chunk against both top-k lists. The picture below counts the 11 gold chunks from the 10-query worked example that follows.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 290" width="100%" role="img" font-family="sans-serif">  
<title>Four places a gold chunk can land (svg_diagram)</title>  
<rect x="10" y="10" width="500" height="270" rx="10" fill="none" stroke="currentColor" stroke-opacity="0.4" />  
<circle cx="200" cy="140" r="100" fill="`#d9822b`" fill-opacity="0.25" stroke="`#d9822b`" stroke-width="2" />  
<circle cx="320" cy="140" r="100" fill="`#3b7dd8`" fill-opacity="0.25" stroke="`#3b7dd8`" stroke-width="2" />  
<g fill="currentColor" text-anchor="middle">  
<text x="140" y="30" font-size="14">BM25 top-3</text>  
<text x="380" y="30" font-size="14">Dense top-3</text>  
<text x="155" y="138" font-size="26">3</text>  
<text x="155" y="160" font-size="12">BM25 only</text>  
<text x="260" y="138" font-size="26">2</text>  
<text x="260" y="160" font-size="12">both</text>  
<text x="365" y="138" font-size="26">5</text>  
<text x="365" y="160" font-size="12">dense only</text>  
<text x="260" y="266" font-size="13">Outside both circles (neither): 1</text>  
</g>  
</svg>

#### Abstract: three definitions and one invariant

For one query, let $G$ be the set of gold chunk IDs, $B$ the BM25 top-k IDs, and $D$ the dense top-k IDs. The symbols mean:

- $B \cup D$ (**union**): IDs in either list, each counted once.
- $B \cap D$ (**intersection**): IDs in both lists.
- $B - D$ (**difference**): IDs in $B$ that are not in $D$.
- $|S|$: how many items are in set $S$.

**Retriever-exclusive hits** are gold chunks that only one retriever found: $G \cap (B - D)$ for BM25, and $G \cap (D - B)$ for dense.

**Union recall** is the share of gold chunks found by at least one of them:

$$
\text{Union Recall@}k = \frac{|G \cap (B \cup D)|}{|G|}
$$

A **per-query-type scoreboard** reports BM25 recall, dense recall, union recall, and the exclusive hits separately for each kind of query (identifier, paraphrase, and so on).

> **Invariant:** at the same k, union recall is never lower than either retriever's recall. Adding a second list cannot remove a chunk from the first.

The union holds between k and 2k chunks. It is a **candidate set** (chunks available to be chosen from), not a final top-k list. Union recall is therefore a **ceiling**: a later step that picks the final chunks from this set can keep that much evidence or lose some, but cannot add any.

### Worked -> Faded Practice + Misconception Repair

#### Before measuring: make the fight fair

Only the retriever should differ between the two runs. (A **run** is the saved ranked results for all queries.)

| Hold fixed | What goes wrong otherwise |
| --- | --- |
| **Same chunks**, cut at structural boundaries | A fixed-size split can cut a parts table so the row `PN-88012, 40 mm, 12 V` loses its column headers. Both retrievers may struggle, and you blame them for a chunking fault. Fixed-size splitting is not a safe default. |
| **Same tenant and ACL filter, applied before top-k** | See the case below. |
| **Same queries, gold evidence, and k** | Scores from different conditions cannot be compared. |

**The post-filtering trap.** A user from tenant A searches with k = 3. The ranking over *all* tenants is `B1, B2, A7, A9`, where A9 is the gold chunk.

- **Filter after top-3:** take `B1, B2, A7`, drop tenant B, and only `A7` remains. A9 is lost. Tenant B's text also entered your candidate list, where a trace log or a misplaced step could expose it.
- **Filter before top-3:** rank only A's chunks, giving `A7, A9`. The gold chunk is found and no B text moves downstream.

```mermaid
flowchart TD
    Q["Query plus the user's tenant and groups"] --> F["Keep only chunks this user may read"]
    F --> B["BM25 top-k"]
    F --> D["Dense exact top-k"]
    G["Gold chunk IDs"] --> C["Place each gold chunk: BM25 only, dense only, both, neither"]
    B --> C
    D --> C
    C --> S["Scoreboard per query type"]
```

#### Worked example: 10 queries, k = 3

**Step 1. Tag each query's type before looking at any results.** If you invent categories afterward, you can shape them to flatter a retriever.

**Step 2. Run both retrievers and place each gold chunk.** Gold chunks are shown in bold.

| Query | Type | Text | Gold | BM25 top-3 | Dense top-3 | Gold found by |
| --- | --- | --- | --- | --- | --- | --- |
| Q1 | identifier | "E-4417 on boot" | c12 | **c12**, c40, c07 | c13, c11, c40 | BM25 only |
| Q2 | identifier | "firmware for RX-200B" | c22 | **c22**, c23, c90 | c23, c24, c25 | BM25 only |
| Q3 | identifier | "PN-88012 fan is noisy" | c31, c32 | **c31**, c50, c51 | **c32**, c33, c52 | c31 BM25, c32 dense |
| Q4 | paraphrase | "box keeps restarting by itself" | c60 | c70, c71, c72 | **c60**, c61, c72 | dense only |
| Q5 | paraphrase | "how do I get money back" | c80 | c81, c82, c83 | **c80**, c84, c81 | dense only |
| Q6 | paraphrase | "internet is slow in the bedroom" | c85 | c86, c87, c88 | c89, **c85**, c86 | dense only |
| Q7 | paraphrase | "stop my kid going online at night" | c91 | c92, c93, c94 | **c91**, c93, c97 | dense only |
| Q8 | paraphrase | "will it work with my old phone line" | c99 | c41, c42, c43 | c44, c45, c46 | neither |
| Q9 | plain | "reset the admin password" | c95 | **c95**, c98, c07 | **c95**, c98, c96 | both |
| Q10 | plain | "factory reset button" | c96 | **c96**, c95, c07 | **c96**, c95, c98 | both |

Q3 is worth a close look. The part-table row (c31) carries the number, while the fan replacement steps (c32) describe the symptom without it. Each retriever finds half of the evidence, and the union holds all of it.

**Step 3. Compute recall per query, then average within each type.** For Q3, BM25 scores $1/2$, dense scores $1/2$, and the union scores $2/2$. Averaging per query gives every query equal weight, including queries with several gold chunks.

| Type | Queries | BM25 R@3 | Dense R@3 | Union R@3 | BM25-only chunks | Dense-only | Both | Neither |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Identifier | 3 | 0.83 | 0.17 | 1.00 | 3 | 1 | 0 | 0 |
| Paraphrase | 5 | 0.00 | 0.80 | 0.80 | 0 | 4 | 0 | 1 |
| Plain | 2 | 1.00 | 1.00 | 1.00 | 0 | 0 | 2 | 0 |
| **All** | **10** | **0.45** | **0.65** | **0.90** | **3** | **5** | **2** | **1** |

**Step 4. Read the gain.** Union minus dense is $0.90 - 0.65 = 0.25$. That is what BM25 could add, even though it loses on the overall average.

**Step 5. Check the gain against simply asking dense for more.** The union may hold up to 6 chunks, so compare it with dense at k = 6. In this run, dense at 6 recovers only one extra gold chunk (c12, at rank 5), giving 0.75. The union's 0.90 is still higher, so the gain is not just from a longer list.

**Step 6. State the limits.** Three identifier queries is far too few for a real decision, since one query moves that row by about 0.33. These numbers teach the method. They are not evidence about BM25 or dense models in general.

#### The same steps as code

```python
def recall(found, gold):
    return len(found & gold) / len(gold)   # gold must not be empty

def scoreboard(queries, bm25_runs, dense_runs, k):
    rows = {}
    for q in queries:
        gold = set(q["gold"])
        b = set(bm25_runs[q["id"]][:k])    # already tenant/ACL filtered
        d = set(dense_runs[q["id"]][:k])   # already tenant/ACL filtered
        for name in (q["type"], "ALL"):
            if name not in rows:
                rows[name] = {"n": 0, "bm25": 0, "dense": 0, "union": 0,
                              "bm25_only": 0, "dense_only": 0,
                              "both": 0, "neither": 0}
            row = rows[name]
            row["n"] += 1
            row["bm25"] += recall(b, gold)
            row["dense"] += recall(d, gold)
            row["union"] += recall(b | d, gold)        # | is union
            row["bm25_only"] += len(gold & (b - d))    # & is intersection
            row["dense_only"] += len(gold & (d - b))   # - is difference
            row["both"] += len(gold & b & d)
            row["neither"] += len(gold - (b | d))
    for row in rows.values():
        for key in ("bm25", "dense", "union"):
            row[key] /= row["n"]
    return rows
```

#### Faded practice: finish the number-query slice

> [!question] Fill in the blanks (k = 3)  
> F1 is done for you. Complete F2 to F4, then give BM25, dense, and union recall for the slice, plus the four bucket counts.
>
| Query | Gold | BM25 top-3 | Dense top-3 | Gold found by | Union recall |
| --- | --- | --- | --- | --- | --- |
| F1 "adapter rated 12 V 1.5 A" | a1 | a1, a2, a3 | a2, a3, a4 | BM25 only | 1.0 |
| F2 "device limit on 2.4 GHz" | b1, b2 | b1, b7, b8 | b1, b2, b9 | ___ | ___ |
| F3 "known issues in 3.1.4" | d1 | d1, d5, d6 | d4, d5, d6 | ___ | ___ |
| F4 "ports not open by default" | e1 | e3, e4, e5 | e6, e7, e8 | ___ | ___ |

> [!check]- Answer & Why
>
> - **F2:** b1 is found by both and b2 by dense only. Union recall is 1.0.
> - **F3:** d1 is BM25 only. Union recall is 1.0. The exact version string is the clue BM25 can use.
> - **F4:** e1 is found by neither. Union recall is 0.0.
>
> **Slice recall:** BM25 $(1 + 0.5 + 1 + 0)/4 = 0.625$. Dense $(0 + 1 + 0 + 0)/4 = 0.25$. Union $(1 + 1 + 1 + 0)/4 = 0.75$.
>
> **Buckets (5 gold chunks):** 2 BM25-only, 1 dense-only, 1 both, 1 neither. Pooling cannot rescue F4, because neither list contains its evidence.

#### Misconception repair: "Dense wins on average, so BM25 adds nothing"

This fails for two separate reasons.

**The average hides exclusive hits.** In the worked example dense wins 0.65 to 0.45, yet 3 gold chunks were reachable only through BM25. Removing BM25 lowers the ceiling from 0.90 to 0.65.

**The average depends on the query mix.** Keep the same per-type scores, but suppose real traffic is 60% identifier, 20% paraphrase, and 20% plain:

|  | Weighted calculation | Recall@3 |
| --- | --- | --- |
| BM25 | $0.6(0.833) + 0.2(0) + 0.2(1)$ | **0.70** |
| Dense | $0.6(0.167) + 0.2(0.8) + 0.2(1)$ | **0.46** |
| Union | $0.6(1) + 0.2(0.8) + 0.2(1)$ | **0.96** |

The "winner" flips without any change to either retriever.

The opposite claim, "you always need both," is not justified either. If a large, representative query set shows almost no BM25-only hits, BM25 may not be worth running. Measure it.

#### When the answer is still wrong: locate the stage

Work down this list for a failing query:

| Check, in order | If so, the problem is |
| --- | --- |
| The evidence is split apart or missing its header in the chunks | **Chunking or extraction** |
| The user is not allowed to read the gold chunk | **Not a retrieval miss.** Fix the gold label for this user; the system should say it cannot answer. |
| Gold appears only deeper than k in a run | **Ranking or depth** |
| Gold is absent from both runs even at a generous depth | **Recall:** neither retriever reaches it |
| Gold was in the union but did not reach the prompt | **Selection of the final chunks** |
| Gold was in the prompt and the answer is still unsupported or wrong | **Generation** |

A query like Q8 also carries a risk downstream: if the model answers anyway, it may produce an **ungrounded claim** that sounds just as confident as a supported one.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "Dense beat BM25, 0.81 to 0.62, on our test set. Delete the BM25 index." Explain in two or three sentences why this does not follow, and name the measurements you would ask for.

> [!check]- Answer & Why  
> Two averages do not show whether BM25's successes are contained in dense's successes, and the overall figure depends on how many queries of each type the test set has. Ask for a per-type scoreboard with BM25-only hits and union recall, compare the union against dense at a larger k, and check that the test set's mix matches real traffic. The reason is that the value of a second retriever lies in *what it finds that the first does not*.

> [!question] 2. New data, different conclusion  
> On an HR policy corpus, the paraphrase slice has 20 gold chunks. At k = 5: both found 9, BM25 only 1, dense only 6, neither 4. Dense alone at k = 10 finds 17. Using counts over all 20 chunks, give each recall at k = 5 and the union. What do you conclude about BM25 for this slice?

> [!check]- Answer & Why  
> BM25 is $10/20 = 0.50$, dense is $15/20 = 0.75$, and the union is $16/20 = 0.80$. BM25 adds $0.05$ at k = 5. Dense at k = 10 reaches $17/20 = 0.85$, which beats the union at a comparable candidate budget (at most 10 chunks).
>
> So **this slice** gives little reason to run BM25. It does not justify removing it overall: identifier or number queries may behave very differently. You could also check whether the one BM25-only chunk is among dense's top 10.
>
> Note that these are pooled counts over chunks. They can differ from the mean of per-query recalls, so label which one you report.

> [!question] 3. Spot the broken experiment  
> A teammate applies the tenant filter **before** top-k for BM25 and **after** top-k for dense, then reports that BM25 wins most queries for small tenants. What is wrong, and what do you rerun?

> [!check]- Answer & Why  
> Two things changed at once: the retriever and the filter position. With post-filtering, other tenants' chunks can occupy dense's top-k slots and then be deleted, leaving a small tenant with few or no results. That effect can produce the reported "BM25 win" by itself. Rerun dense with the filter applied before top-k, then rebuild the scoreboard. This also stops other tenants' text from entering the candidate list.

> [!question] 4. Unaided build  
> Without looking back, write `scoreboard()` from a blank file. Test it with k = 2 on one query: gold `{x, y}`, BM25 returns `[x, z]`, dense returns `[z, w]`. Write down the expected row **by hand** before running your code. Then run it on your own documents, with at least two query types.

> [!check]- Answer & Why  
> Expected: BM25 recall 0.5, dense 0.0, union 0.5, BM25-only 1, dense-only 0, both 0, neither 1.
>
> Chunk x is found only by BM25 and y by neither. Chunk z appears in both lists but is not gold, so it must **not** count in the "both" bucket. If yours shows 1 there, you intersected the two runs without also intersecting with the gold set.
>
> On your own documents, confirm that both runs use the same chunks, the same permission filter before top-k, the same queries, and the same k.

### Retention Anchors

**Core primitives**

- **Per-query-type scoreboard:** BM25, dense, and union recall, plus bucket counts, for each kind of query.
- **Retriever-exclusive hit:** a gold chunk that only one retriever placed in its top k.
- **Union recall:** the share of gold chunks that at least one retriever found.

**Causal edges**

- Shared rare terms help BM25 reach identifiers that dense may blur.
- Closeness in meaning helps dense reach paraphrases that BM25 cannot see.
- Different successes make the union larger than either alone.
- A change in query mix changes the overall average, and can change the winner.

**Boundary conditions**

- Union recall is a ceiling on a candidate set, not the recall of a final top-k list.
- Compare the union with each retriever at a larger k before crediting the second retriever.
- Results hold for this corpus, these chunks, these models, and this query set. Re-measure when any of them changes.
- A scoreboard built on unequal permission filtering or broken chunks measures those faults too.
