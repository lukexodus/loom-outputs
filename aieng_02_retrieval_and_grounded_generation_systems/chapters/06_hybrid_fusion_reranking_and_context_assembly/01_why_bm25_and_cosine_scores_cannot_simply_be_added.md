## Why BM25 and Cosine Scores Cannot Simply Be Added

### Advance Organizer

You have built BM25 search, which ranks chunks by the words they share with the query. You have also compared it with dense retrieval, which ranks chunks by how close their vectors are. Each found some correct chunks that the other missed, so dense retrieval does **not** replace BM25.

That leaves a practical problem. You have two ranked lists, but the prompt needs **one**. Combining several result lists into one is called **fusion**. The obvious method is to add the two scores for each chunk. This unit shows why that fails, what one repair fixes and distorts, and why positions in a list are easier to compare than scores.

Every chunk below has already been permission-filtered: the user belongs to the tenant Acme and may read all of them.

> [!question] Entry Prediction  
> A user asks: *"why does checkout freeze when my card is charged"*. Chunk **W** holds the answer.
>
| Chunk | BM25 score | Cosine score |
| --- | --- | --- |
| V (gift card rules) | 3.36 | 0.74 |
| U (loyalty card rules) | 1.75 | 0.69 |
| W (payment stalls, **the answer**) | 0.00 | 0.86 |
>
> Dense retrieval clearly prefers W. If you add the two columns, where does W finish?

> [!check]- Answer & Why  
> **Last.** The sums are V = 4.10, U = 2.44, W = 0.86. Dense retrieval's lead for W over V is 0.12. BM25's lead for V over W is 3.36, which is 28 times larger. The addition runs without any error message, but the dense opinion has almost no effect.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete scores

Here is a second query against the same corpus: *"E-4012 timeout error"*.

- **X:** "Error reference › E-4012. Code E-4012: gateway timeout. Action: retry after 30 seconds." This is a table row rewritten as sentences, with its heading kept. **X is the answer.**
- **Y:** "Error reference: code E-4021, database timeout."
- **Z:** "Timeouts explained: what a timeout is and how to set timeout limits."

The BM25 scores below are calculated, not invented. The corpus has 1,000 chunks, $k_1 = 1.2$, and all three chunks have average length, so the length correction drops out. Each matching word then adds $\text{IDF} \times \frac{tf}{tf + 1.2}$. Here $tf$ is the number of times the word appears in the chunk, and IDF is the weight that makes rare words count more.

| Word (chunks containing it) | IDF | X | Y | Z |
| --- | --- | --- | --- | --- |
| e-4012 (2) | 5.99 | $tf=2$: 3.75 | 0 | 0 |
| error (100) | 2.30 | $tf=1$: 1.05 | $tf=1$: 1.05 | 0 |
| timeout (40) | 3.21 | $tf=1$: 1.46 | $tf=1$: 1.46 | $tf=3$: 2.29 |
| **BM25 total** (from unrounded values) |  | **6.25** | **2.50** | **2.29** |

The cosine scores are **illustrative values that I chose**, not output from a particular model: X = 0.69, Y = 0.81, Z = 0.84. Dense retrieval blurs the look-alike codes and ranks the answer last.

Adding gives X = 6.94, Y = 3.31, Z = 3.13. The order is X, Y, Z, which is **exactly the BM25 order**. The answer wins, but only because the retriever that happened to be right was also the one with the bigger numbers.

#### Step 2: Picture the two scales

A retriever's **score scale** is the range of numbers it produces and how far apart those numbers usually sit.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 205" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
 <title>BM25 and cosine scores on one number line (svg_diagram)</title>  
 <text x="40" y="22" fill="currentColor">BM25 scores for "E-4012 timeout error"</text>  
 <line x1="40" y1="55" x2="600" y2="55" stroke="currentColor" stroke-opacity="0.25" />  
 <circle cx="223" cy="55" r="5" fill="`#3b82c4`" />  
 <circle cx="240" cy="55" r="5" fill="`#3b82c4`" />  
 <circle cx="540" cy="55" r="5" fill="`#3b82c4`" />  
 <text x="212" y="44" text-anchor="middle" fill="currentColor">Z 2.29</text>  
 <text x="264" y="44" text-anchor="middle" fill="currentColor">Y 2.50</text>  
 <text x="540" y="44" text-anchor="middle" fill="currentColor">X 6.25</text>  
 <path d="M240 66 V74 H540 V66" fill="none" stroke="currentColor" />  
 <text x="390" y="90" text-anchor="middle" fill="currentColor">gap from X to Y: 3.75</text>  
 <text x="40" y="115" fill="currentColor">Cosine scores, same query</text>  
 <line x1="40" y1="135" x2="600" y2="135" stroke="currentColor" stroke-opacity="0.25" />  
 <circle cx="95" cy="135" r="3" fill="`#d9822b`" />  
 <circle cx="105" cy="135" r="3" fill="`#d9822b`" />  
 <circle cx="108" cy="135" r="3" fill="`#d9822b`" />  
 <text x="122" y="140" fill="currentColor">X 0.69, Y 0.81, Z 0.84: all three sit in this sliver</text>  
 <line x1="40" y1="165" x2="600" y2="165" stroke="currentColor" />  
 <path d="M40 162v6 M120 162v6 M200 162v6 M280 162v6 M360 162v6 M440 162v6 M520 162v6 M600 162v6" stroke="currentColor" />  
 <g text-anchor="middle" fill="currentColor">  
 <text x="40" y="182">0</text><text x="120" y="182">1</text><text x="200" y="182">2</text><text x="280" y="182">3</text><text x="360" y="182">4</text><text x="440" y="182">5</text><text x="520" y="182">6</text><text x="600" y="182">7</text>  
 <text x="320" y="200">score value (one shared axis)</text>  
 </g>  
</svg>

#### Step 3: The abstract rule

Let $B$ be a chunk's BM25 score and $C$ its cosine score. To see which of two chunks, $x$ or $y$, comes first, subtract their sums:

$$
\text{sum}(x) - \text{sum}(y) = \underbrace{(B_x - B_y)}_{\text{BM25 gap}} + \underbrace{(C_x - C_y)}_{\text{cosine gap}}
$$

**Rule:** when the two retrievers disagree about a pair, the one with the **larger gap** decides. Which retriever has larger gaps depends on the scales, and size alone says nothing about which one is right.

### First-Principles Mechanism & Misconceptions

#### Why the scales are incompatible and change with each query

- **BM25** is a sum of per-word contributions. In the version used here, each word adds less than its IDF. For query 1 the limit is $5.99 + 2.30 + 3.21 = 11.50$. For the words *card* and *checkout* in query 2 it is 5.80. The limit moves with the number and rarity of the query words.
- **Cosine** always lies between −1 and 1 and measures direction only. Many text encoders produce values bunched in a much narrower band, and the band depends on the model.
- **Neither number is a probability of relevance.** Encoder training pulls matching pairs together and pushes other pairs apart. That does not make 0.80 mean "80% likely to be correct".

So the two scores have **incompatible, query-dependent scales**. Incompatible means that one point of BM25 and one point of cosine are not the same amount of anything.

#### Misconception: "Scores from different retrievers are directly summable"

> [!question] Predict  
> Some BM25 versions multiply every word's contribution by $(k_1 + 1) = 2.2$. BM25's own ranking stays identical. Take two chunks:
>
| Chunk | BM25 | Cosine |
| --- | --- | --- |
| P | 1.30 | 0.70 |
| Q | 1.25 | 0.80 |
>
> Can switching BM25 versions change which chunk the **sum** puts first?

> [!check]- Answer & Why  
> **Yes. Refuted.** Before the switch, P = 2.00 and Q = 2.05, so Q wins. After it, P = 2.86 + 0.70 = 3.56 and Q = 2.75 + 0.80 = 3.55, so P wins. Neither retriever changed its opinion. Only an arbitrary unit changed, so the summed order partly reflects a library's bookkeeping.

A natural repair is to multiply every cosine score by a fixed weight $w$ so both scales have a similar size.

> [!question] Faded Example: find the weight
>
> 1. Query 2: W must beat V, so $0.86w > 3.36 + 0.74w$. Solve for $w$.
> 2. Query 1: X must beat Z, so $6.25 + 0.69w > 2.29 + 0.84w$. Solve for $w$.
> 3. Does one weight satisfy both?

> [!check]- Answer & Why
>
> 1. $0.12w > 3.36$, so $w > 28$.
> 2. $3.96 > 0.15w$, so $w < 26.4$.
> 3. **No.** No number is both above 28 and below 26.4. A weight can be tuned to help one kind of query while it harms another. Weighted sums are still usable, but the weight must be tested on a mix of query types, and it does not remove the scale problem.

#### Repair 1: per-query min-max normalization

**Min-max normalization** stretches one retriever's scores for one query so that its lowest returned score becomes 0 and its highest becomes 1:

$$
\text{norm}(s) = \frac{s - \text{min}}{\text{max} - \text{min}}
$$

This differs from L2 normalization, which rescales a vector, and from text normalization, which cleans up words.

**Worked example, query 2:**

1. **Normalize BM25 over what it returned.** W matched no words, so BM25 did not return it. For V and U, min = 1.75 and max = 3.36, giving V = 1 and U = 0. *Why:* each query gets its own min and max because its scale differs.
2. **Normalize cosine separately.** Min = 0.69 and max = 0.86, giving W = 1, V = 0.05 / 0.17 = 0.29, U = 0. *Why:* the separate stretch gives both retrievers the same 0-to-1 width.
3. **Give a missing score 0.** W gets 0 from BM25. *Why:* we need some value, and "not returned" earns no credit. This is a design choice.
4. **Add.** V = 1.29, W = 1.00, U = 0.00.

W rose from last to second. The repair stopped BM25 from swamping the cosine scores, but it did **not** make the right chunk win.

> [!question] Faded Example: query 1  
> BM25: X 6.25, Y 2.50, Z 2.29. Cosine: X 0.69, Y 0.81, Z 0.84. Normalize each, add, and break ties by chunk ID in alphabetical order.

> [!check]- Answer & Why  
> BM25 (range 3.96): X = 1, Y = 0.05, Z = 0. Cosine (range 0.15): X = 0, Y = 0.80, Z = 1. Sums: **X = 1.00, Z = 1.00**, Y = 0.85. X comes first only because of the tie-break. BM25's decisive exact-code match and dense retrieval's 0.03 preference for Z over Y were both stretched onto the same 0-to-1 width. Each list's best gets 1, however convincing its lead was.

In code:

```python
def minmax(scores):            # {chunk_id: score}, one retriever, one query
    if not scores:
        return {}
    lo, hi = min(scores.values()), max(scores.values())
    if hi == lo:               # one result or all tied: avoid dividing by zero
        return {cid: 1.0 for cid in scores}
    return {cid: (s - lo) / (hi - lo) for cid, s in scores.items()}

def add_normalized(bm25, dense, k):
    b, d = minmax(bm25), minmax(dense)
    total = {cid: b.get(cid, 0.0) + d.get(cid, 0.0)
             for cid in b.keys() | d.keys()}   # returned by either one
    return sorted(total.items(), key=lambda item: (-item[1], item[0]))[:k]
```

#### What min-max distorts

- **Tiny gaps become huge.** Cosines of 0.801, 0.800 and 0.799 become 1, 0.5 and 0.
- **The result depends on the other items.** Suppose dense retrieval also returns an unrelated chunk R with cosine 0.44 in query 1. The cosine minimum drops, and the totals become X = 1.63, Z = 1.00, Y = 0.98, R = 0. The tie turns into a clear win because of an irrelevant chunk.
- **The best result always looks perfect.** A list of pure junk still has a top score of 1. Do not use this value to decide whether to answer or say "I don't know".
- **Last place can look like no match.** In query 2, U matched a word but normalized to 0.

#### Boundary condition: filter before you normalize

Suppose another tenant's chunk S, with BM25 score 12.00, is still in the list during normalization and is removed afterward. BM25's maximum becomes 12.00, so V's normalized BM25 value falls from 1 to 0.16. V's total becomes 0.45, and **W now ranks above V**.

The user never sees S, yet S changed what they do see. That leaks information about restricted content. Post-filtering can also leave you with fewer than $k$ results. Apply the access-control filter **inside retrieval, before any score statistics are taken from the result lists**.

#### Repair 2: rank as a common currency

A chunk's **rank** is its position in one retriever's list: 1st, 2nd, 3rd.

| Query 1 chunk | BM25 rank | Dense rank |
| --- | --- | --- |
| X | 1 | 3 |
| Y | 2 | 2 |
| Z | 3 | 1 |

Ranks from both retrievers are expressed in the same unit, "position in a list". This is what **rank as a common currency** means. Multiplying BM25 by 2.2, or changing the cosine band without reordering it, leaves every rank unchanged.

The currency comparison has a limit. A shared unit does not mean equal trustworthiness: one retriever's 1st place may be far more reliable than the other's on a given query. Ranks also **discard gap size**. BM25's lead of 3.75 and dense retrieval's lead of 0.03 both become "one place".

| Method | Unaffected by multiplying one retriever's scores by 2.2? | Unaffected by any change that keeps each list's order? | Keeps gap sizes? |
| --- | --- | --- | --- |
| Raw sum | No | No | Yes, in raw units |
| Min-max, then sum | Yes | No | Yes, relative to each list's range |
| Ranks | Yes | Yes | No |

How to turn two ranks into one ordering is the next unit's subject.

### Contrasting Cases

| Case | What happens | Lesson |
| --- | --- | --- |
| Exact code (query 1), raw sum | BM25's gaps decide; X wins | A correct result can hide a broken method |
| Paraphrase (query 2), raw sum | BM25's word matches decide; W finishes last | The same method now buries the answer |
| No shared words at all | BM25 returns nothing; the sum equals the cosine order | With one list, there is no scale conflict |
| Two different encoders, cosines added | Each model has its own spread | The same metric name does not guarantee the same scale |
| **Non-example:** adding BM25 word contributions | All come from one formula on one scale | This addition is intended and valid |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a raw sum can follow the BM25 order almost exactly, even though both retrievers ran correctly.

> [!check]- Answer & Why  
> The order of any pair depends on the sum of the two gaps. BM25 gaps are often several points, while cosine gaps are often hundredths or tenths. The larger gap decides. The cause is the difference in spread, not better judgment by BM25. A large constant added to every cosine score would change nothing when every chunk has both scores.

> [!question] 2. Discrimination  
> Every BM25 score is multiplied by 10. Under which of these can the fused order change: raw sum, min-max then sum, or a method that reads only ranks?

> [!check]- Answer & Why  
> **Only the raw sum.** Min-max divides the factor of 10 out, because it appears in both the top and bottom of the fraction. Ranks do not change because the order within BM25 is the same. Note that min-max can still change under an uneven stretch that keeps the order.

> [!question] 3. Novel transfer  
> A lab's protocol search returns these for *"calibrate pipette"*:  
> BM25: A 8.0, B 7.8, C 2.0. Cosine: B 0.62, C 0.61, A 0.55.  
> (a) Give the raw-sum order and the min-max order. (b) A teammate says, "Answer only when the top min-max total is above 1.5." What is wrong with this?

> [!check]- Answer & Why  
> (a) Raw sum: A 8.55, B 8.42, C 2.61, so **A, B, C**. Min-max: BM25 gives A 1, B 0.97, C 0. Cosine gives B 1, C 0.86, A 0. Totals are B 1.97, A 1.00, C 0.86, so **B, A, C**.  
> (b) Each list's best is forced to 1, even when every result is irrelevant. The total mostly shows how much the two lists agree **relative to their own contents**, not whether the evidence supports an answer. Junk that tops both lists scores 2.0.

> [!question] 4. Diagnosis and spiral link  
> A trace (the per-stage record) shows that the gold chunk is intact, dense rank is 1, BM25 did not return it, and it finished 14th after a raw sum. Only the top 5 went into the prompt, and the answer was unsupported. Is this a chunking, recall, ranking or generation failure? Then use BM25's construction and encoder training to explain why the two scores were never comparable.

> [!check]- Answer & Why  
> It is a **ranking failure, located at fusion**. Chunking is not the cause, because the chunk is intact. The retrievers did recall it. The generator never received it. It may also have produced an unsupported claim instead of saying the evidence was missing, which is a second problem to fix separately, but improving the prompt would not restore the lost chunk.
>
> BM25 adds rarity-weighted word contributions, so its size depends on the query and the corpus. Encoder training shapes which texts are relatively close, on a scale set by that model. Nothing in either process ties one scale to the other.

### Retention Anchors

**Primitives**

- **Score scale:** the range and spread of one retriever's numbers, which vary by query and method.
- **Per-query min-max:** $(s - \text{min}) / (\text{max} - \text{min})$, applied to each list separately.
- **Rank:** position in a list; a shared unit without gap size.

**Causal edges**

- Larger gaps → control of the raw sum.
- Min-max → equal widths → tiny gaps can be magnified.
- A changed list minimum or maximum → changed normalized scores → possible order flip.
- Restricted chunk included in the statistics → visible order changes → leak.
- Ranks only → no unit conflict, but margins are lost.

**Refuted**

- ❌ "Scores from different retrievers are directly summable."
- ❌ "A fixed weight solves the scale mismatch for every query."
- ❌ "A normalized score of 1 means the chunk is relevant."
- ❌ "Removing restricted chunks after scoring is harmless."
