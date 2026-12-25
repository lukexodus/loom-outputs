## Length Normalization

### Advance Organizer

Your lexical scorer so far asks two questions about a query term: how rare is it across the corpus (IDF), and how often does it appear in this chunk (saturating term frequency)?

**Refresher (ch03.it04):** the curve $tf/(tf+k_1)$ rises with each extra occurrence, but by less each time, and never reaches 1.

Here $tf$ (term frequency) is the number of times the term occurs in the chunk, and $k_1$ is the setting that controls how fast the curve levels off.

The missing question is **how long was the text you had to search to find those occurrences?** Three mentions in a short table row and three mentions in a long page of release notes are different evidence. This unit adds that correction to the curve.

Throughout, we score **one query term**. Its IDF is the same positive number for every chunk, so it cannot change their order, and we leave it out. We use $k_1 = 1.2$, and assume every chunk shown is one the user is allowed to read.

> [!question] Entry Prediction  
> A user searches for the error code `err-4012`. Your analyzer keeps it as one token.
>
| Chunk | What it is | Length in tokens | $tf$ |
| --- | --- | --- | --- |
| A | Error-table row with its heading path; gives the fix | 50 | 2 |
| B | Release notes on many topics; mentions the code in passing | 300 | 3 |
>
> Using only $tf/(tf+1.2)$, which chunk ranks first? Which one *should*?

> [!check]- Answer & Why  
> A scores $2/3.2 = 0.625$. B scores $3/4.2 = 0.714$. **B ranks first**, although A holds the evidence.
>
> The curve never looks at length. B had six times as much text in which to collect mentions, and collected only one more.

### Intuition to Formalism

#### Concrete: the problem

A longer chunk has more room for any word to appear, and to appear repeatedly. The **long-chunk advantage** is the extra score a chunk picks up from that room alone.

#### Representational: measure length against the typical chunk

"300 tokens" is long in one index and short in another. So we compare each chunk with the average:

$$
r = \frac{dl}{avgdl}
$$

- $dl$ is this chunk's length in tokens, counted after your analyzer runs.
- $avgdl$ is the mean $dl$ over all chunks in the index.
- $r$ is the **relative length**. $r = 1$ is average, $r = 3$ is three times average, and $r = 0.5$ is half.

(The "d" stands for "document". In your pipeline the scored unit is the chunk.)

#### Abstract: insert it one step at a time

**Step 1. Start with saturation.**

$$
s = \frac{tf}{tf + k_1}
$$

Notice that when $tf = k_1$, the score is exactly 0.5. So the number added to $tf$ in the bottom is the **half-way count**: how many mentions it takes to reach half of the maximum.

**Step 2. Make long chunks need more mentions.** Multiply the half-way count by $r$:

$$
s = \frac{tf}{tf + k_1 \cdot r}
$$

A chunk three times the average now needs three times as many mentions to reach the same score. Dividing top and bottom by $r$ shows another reading: this is the old curve applied to $tf/r$, a length-adjusted count.

**Step 3. Add a dial for how strongly length counts.** Full correction may be too harsh, so we blend "ignore length" (multiplier 1) with "use length fully" (multiplier $r$):

$$
s = \frac{tf}{tf + k_1 \,(1 - b + b \cdot r)}
$$

The **strength parameter** $b$ runs from 0 to 1.

| Setting | Multiplier $1-b+b\cdot r$ | Behavior |
| --- | --- | --- |
| $b = 0$ | $1$ | Length ignored; plain saturation |
| $b = 1$ | $r$ | Half-way count fully proportional to length |
| $b = 0.75$ | $0.25 + 0.75r$ | Partial correction |
| any $b$, with $r = 1$ | $1$ | Average-length chunk: score unaffected by $b$ |

```mermaid
flowchart LR
    DL["dl: tokens in this chunk"] --> R["r = dl / avgdl"]
    AV["avgdl: mean over the index"] --> R
    R --> M["multiplier = 1 - b + b times r"]
    B["b: strength, 0 to 1"] --> M
    M --> K["half-way count = k1 times multiplier"]
    K1["k1: saturation setting"] --> K
    K --> S["score = tf / (tf + half-way count)"]
    TF["tf: mentions in this chunk"] --> S
```

#### Worked example: rescue chunk A

Take $avgdl = 100$ and $b = 0.75$.

| Step | Why we do it | A ($dl=50$, $tf=2$) | B ($dl=300$, $tf=3$) |
| --- | --- | --- | --- |
| 1. $r = dl/avgdl$ | Judge length against typical | $0.5$ | $3$ |
| 2. $0.25 + 0.75r$ | Apply only as much as $b$ allows | $0.625$ | $2.5$ |
| 3. times $k_1 = 1.2$ | Get this chunk's half-way count | $0.75$ | $3.0$ |
| 4. $tf/(tf + \text{count})$ | Saturate as before | $2/2.75 = 0.727$ | $3/6 = 0.500$ |

**A now ranks first.** B needs 3 mentions just to reach 0.5, while A needs only 0.75.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 310" width="100%" role="img" aria-label="Three saturation curves for relative lengths 0.5, 1 and 3. Longer chunks climb more slowly.">  
<title>Length stretches the saturation curve (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<path d="M60 30 V260 H470" />  
<path d="M60 150 H470" stroke-dasharray="2 4" opacity="0.5" />  
</g>  
<g fill="none" stroke-width="2.5">  
<polyline stroke="`#2f80ed`" points="60,260 110,134 160,100 210,84 260,75 360,64 460,59" />  
<polyline stroke="`#888888`" stroke-dasharray="7 4" points="60,260 110,160 160,123 210,103 260,91 360,77 460,69" />  
<polyline stroke="`#e07a1f`" points="60,260 110,205 160,172 210,150 260,134 360,113 460,100" />  
</g>  
<circle cx="160" cy="100" r="5" fill="`#2f80ed`" />  
<circle cx="210" cy="150" r="5" fill="`#e07a1f`" />  
<g fill="currentColor" font-family="sans-serif" font-size="12">  
<text x="60" y="18">score (b = 0.75, k1 = 1.2) (svg_diagram)</text>  
<text x="34" y="264">0</text>  
<text x="30" y="154">0.5</text>  
<text x="34" y="44">1</text>  
<text x="156" y="277">2</text>  
<text x="206" y="277">3</text>  
<text x="256" y="277">4</text>  
<text x="356" y="277">6</text>  
<text x="456" y="277">8</text>  
<text x="240" y="297">tf (mentions)</text>  
<text x="150" y="92">A</text>  
<text x="216" y="166">B</text>  
<text x="475" y="60">r = 0.5</text>  
<text x="475" y="76">r = 1</text>  
<text x="475" y="104">r = 3</text>  
</g>  
</svg>

All three curves share the same ceiling of 1. Length changes **how fast** a chunk climbs. The long chunk needs 8 mentions ($8/11 = 0.727$) to match what the short one gets with 2.

#### Faded example: your turn

> [!question] Fill in the missing steps  
> $avgdl = 100$, $k_1 = 1.2$, $b = 0.5$.
>
| Step | C ($dl=200$, $tf=4$) | D ($dl=80$, $tf=2$) |
| --- | --- | --- |
| $r$ | $2$ | ? |
| multiplier | $1.5$ | ? |
| half-way count | ? | ? |
| score | ? | ? |
>
> Which wins? Then predict the winner at $b = 0$ and at $b = 1$ before calculating.

> [!check]- Answer & Why
>
| $b = 0.5$ | C | D |
| --- | --- | --- |
| $r$ | $2$ | $0.8$ |
| multiplier | $1.5$ | $0.9$ |
| half-way count | $1.8$ | $1.08$ |
| score | $4/5.8 = 0.690$ | $2/3.08 = 0.649$ |
>
> **C wins at $b = 0.5$.**
>
> At $b = 0$: C $= 4/5.2 = 0.769$, D $= 2/3.2 = 0.625$. C wins by a wider margin because its length costs nothing.
>
> At $b = 1$: C $= 4/6.4 = 0.625$, D $= 2/2.96 = 0.676$. **D wins**, because D has more mentions per unit of length ($2/0.8 = 2.5$ against $4/2 = 2$).

### First-Principles Mechanism & Misconceptions

#### Why not always correct fully?

A text can be long for two different reasons:

- **It repeats itself.** An email thread quotes the same message again and again. The extra mentions carry no new evidence, which argues for correcting strongly.
- **It covers more ground.** A thorough procedure has more to say about its subject. The extra length is useful, which argues for correcting weakly.

Real corpora mix both, and token counts cannot tell them apart. So $b$ is a compromise you set for a corpus. Lucene, a widely used search library, defaults to $b = 0.75$ and $k_1 = 1.2$. Treat these as starting values and test them against your gold evidence spans.

You may also see $(k_1+1)$ in the top of the formula. It multiplies every chunk's score by the same number, so the order for our term is unchanged.

#### The misconception

> [!question] Predict  
> "A longer chunk contains more, so it deserves a higher score." Test it: take a chunk with $dl = 100$ and $tf = 2$, and paste its text twice. Should the copy-pasted version score higher? What happens at $b = 0$, $0.75$, and $1$? Keep $avgdl$ fixed at 100.

> [!check]- Answer & Why  
> **Refute:** the doubled chunk ($dl=200$, $tf=4$) contains no new information.
>
| $b$ | Original | Pasted twice |
| --- | --- | --- |
| $0$ | $0.625$ | $0.769$ |
| $0.75$ | $0.625$ | $0.656$ |
| $1$ | $0.625$ | $0.625$ |
>
> At $b=0$, copying text is rewarded. At $b=1$, $tf$ and $r$ both double, so their ratio and the score stay the same. At $b = 0.75$, a small reward remains.
>
> **Repair:** more text is more *opportunity* to match, not more evidence. What should count is mentions in relation to length, with $b$ setting how strictly.

#### Boundaries

- **$tf = 0$ scores 0 at every $b$.** Length correction cannot surface a chunk that lacks the term.
- **Keep $b$ between 0 and 1.** Above 1, the multiplier can turn negative for very short chunks.
- **$avgdl$ is derived from the index.** Recompute it when chunks change, or it goes stale.
- **$b$ changes order, never permission.** Access-control filtering still has to happen before top-k.
- **$b$ cannot repair chunking.** A table value cut off from its header stays unusable however it ranks.

### Contrasting Cases

All use $k_1 = 1.2$ and $avgdl = 100$.

| Case | Chunks | What $b$ does | Lesson |
| --- | --- | --- | --- |
| Same $tf$, different length | $tf=2$: $dl=50$ and $dl=300$ | Tie at $b=0$; shorter wins for any $b>0$ | Length breaks the tie |
| Long **and** dense | $dl=200$, $tf=12$ against chunk A, at $b=0.75$ | Long scores $12/14.1 = 0.851$, beating A's $0.727$ | Long chunks can still win |
| **Non-example:** same length | Both $dl=300$; $tf=3$ and $tf=2$ | Scores move, order never does | Length cannot separate equal lengths |

When a gold chunk ranks too low, check in this order. Is the evidence intact in one chunk? If not, look at **chunking**. Does that chunk contain the query term after analysis? If not, $b$ cannot help. If both are true but longer or shorter competitors sit above it, $b$ is a reasonable **ranking** setting to test.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Write the length-aware score. Explain what $b = 0$ and $b = 1$ do, and why $r$ multiplies $k_1$.

> [!check]- Answer & Why
>
> $$
> s = \frac{tf}{tf + k_1(1-b+b\cdot dl/avgdl)}
> $$
>
> At $b=0$ the multiplier is 1, so length is ignored. At $b=1$ it is $dl/avgdl$, so the correction is full. The multiplier sits on $k_1$ because that sets the half-way count: longer chunks must show more mentions to earn the same score.

> [!question] 2. Discrimination  
> Which claims are true?  
> (a) Raising $b$ lowers every chunk's score.  
> (b) An average-length chunk's score does not depend on $b$.  
> (c) Because its score does not change, its rank cannot change either.

> [!check]- Answer & Why  
> **(a) False.** Raising $b$ lowers scores for chunks longer than average and *raises* them for shorter ones.
>
> **(b) True.** With $r=1$, the multiplier is $1-b+b = 1$.
>
> **(c) False.** Rank depends on the other chunks too. Competitors can move above or below it.

> [!question] 3. Transfer  
> For chunks A and B from the Entry Prediction, at what value of $b$ do they tie? What does the answer tell you?

> [!check]- Answer & Why  
> Set the scores equal:
>
> $$
> \frac{2}{2 + 1.2(1-0.5b)} = \frac{3}{3 + 1.2(1+2b)}
> $$
>
> Cross-multiply: $2(4.2 + 2.4b) = 3(3.2 - 0.6b)$, so $8.4 + 4.8b = 9.6 - 1.8b$. This gives $b = 1.2/6.6 \approx 0.18$.
>
> Below about 0.18, B wins. Above it, A wins. Even a mild correction fixes this failure. One pair does not justify a setting, though: check the whole query workload.

> [!question] 4. Spiral link: comparing chunkers (ch02.it07)  
> You switch from chunker X to chunker Y. One chunk is identical under both ($dl=100$, $tf=2$), but $avgdl$ rises from 100 to 200. With $b=0.75$, what happens to its score? What does this mean for your comparison?

> [!check]- Answer & Why  
> Under X: $r=1$, so $s = 2/3.2 = 0.625$. Under Y: $r=0.5$, the half-way count is $0.75$, and $s = 2/2.75 = 0.727$.
>
> The text did not change, but its score did, because it is now short *relative to the others*. Do not compare raw scores across the two indexes. Hold $k_1$, $b$, and the analyzer fixed, recompute $avgdl$ for each, and compare evidence-intact rate and Recall@k. Heading-path prefixes and repeated table headers also count toward $dl$ if they are indexed.

### Retention Anchors

**Primitives**

- $dl$: tokens in this chunk. $avgdl$: mean over the index. $r = dl/avgdl$.
- $b$: strength of length correction, from 0 (off) to 1 (full).
- Half-way count: $k_1(1-b+b\cdot r)$.

**Causal edges**

- Longer than average → larger half-way count → slower climb → lower score for the same $tf$.
- Higher $b$ → stronger effect of length, in both directions.
- Changing the chunker → changes $avgdl$ → can change scores of unchanged chunks.

**Refuted**

- "Longer chunks deserve higher scores because they contain more." More text gives more chances to match, which is not the same as better evidence.

**Next:** in ch03.it06 you will build BM25 top-k search yourself, unaided.
