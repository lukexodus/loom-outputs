## Saturating Term Frequency

### Advance Organizer

You are building the keyword half of a search pipeline. **BM25** is the keyword-scoring formula this chapter assembles piece by piece. You already have two pieces:

- **An index with counts and lengths:** for each word, the index lists the chunks containing it, how many times each one contains it, and each chunk's length in tokens.
- **A rarity weight (IDF):** a word found in few chunks gets a larger weight than a word found in many.

This unit answers the next question: **how much should repeating a word count?** The number of times a term occurs in one chunk is its **term frequency**, written $tf$.

The obvious rule is score = weight × $tf$. It fails when a chunk repeats a word for reasons unrelated to answering the question, such as an inventory list, a menu, a log, or a table that repeats a column name on every row.

```mermaid
flowchart LR
    A["Index entry: chunk ID and tf"] --> B["Saturation: tf / (tf + k1)"]
    K["k1: a number you choose"] --> B
    C["Rarity weight of the term (IDF)"] --> D["Multiply"]
    B --> D
    D --> E["This term's score for this chunk"]
```

All chunks in this unit have the same length, so chunk size plays no part. The next unit removes that assumption.

> [!question] Entry Prediction  
> Chunk P uses the word "refund" once. Chunk Q uses it 20 times. A good keyword scorer should give Q a term-count score about how many times higher than P's?
>
> (a) 20 times (b) 10 times (c) about 2 times (d) exactly the same
>
> Commit to one, and write down your reason.

> [!check]- Answer & Why  
> **(c)**, under the usual setting built below. Q probably is more about refunds than P, so the scores should not be equal. But the first mention already tells you most of what you need: this chunk involves refunds. Mentions 2 through 20 add a little confidence each, not 19 more units of relevance.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a failure you can see

A help-desk search receives the query **"printer E4012"**. Two chunks matter:

| Chunk | What it is | Query word it contains | $tf$ | Rarity weight |
| --- | --- | --- | --- | --- |
| A | The paragraph that explains how to fix error E4012 | "E4012" only | 1 | 5.20 |
| B | An asset list with "printer" on every row | "printer" only | 20 | 2.30 |

Each chunk contains exactly one of the two query words, so each chunk's score comes from that one word.

With weight × raw count:

- A scores $5.20 \times 1 = 5.20$
- B scores $2.30 \times 20 = 46.0$

The asset list beats the fix by almost 9 times, even though "E4012" is the much rarer and more telling word. Repetition has swamped rarity.

#### Representational: build a curve that levels off

Replace the raw count with this fraction, using $1.2$ as the added number for now:

$$
\frac{tf}{tf + 1.2}
$$

| $tf$ | Calculation | Value | Gain from this occurrence | Gap left below 1 |
| --- | --- | --- | --- | --- |
| 0 | 0 / 1.2 | 0.000 | none | 1.000 |
| 1 | 1 / 2.2 | 0.455 | **0.455** | 0.545 |
| 2 | 2 / 3.2 | 0.625 | 0.170 | 0.375 |
| 3 | 3 / 4.2 | 0.714 | 0.089 | 0.286 |
| 9 | 9 / 10.2 | 0.882 | (compare next row) | 0.118 |
| 10 | 10 / 11.2 | 0.893 | **0.011** | 0.107 |
| 20 | 20 / 21.2 | 0.943 | very small | 0.057 |

The first occurrence adds 0.455. The tenth adds about 0.011, roughly **43 times less**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Saturation curves for k1 = 1.2 and k1 = 8" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Saturation curves (svg_diagram)</title>  
<text x="60" y="20" font-weight="bold">tf / (tf + k1) (svg_diagram)</text>  
<line x1="60" y1="300" x2="610" y2="300" stroke="currentColor" />  
<line x1="60" y1="300" x2="60" y2="35" stroke="currentColor" />  
<line x1="60" y1="40" x2="600" y2="40" stroke="currentColor" stroke-dasharray="6 4" opacity="0.6" />  
<line x1="60" y1="170" x2="600" y2="170" stroke="currentColor" stroke-dasharray="2 4" opacity="0.6" />  
<text x="52" y="44" text-anchor="end">1.0</text>  
<text x="52" y="174" text-anchor="end">0.5</text>  
<text x="52" y="304" text-anchor="end">0</text>  
<text x="600" y="34" text-anchor="end">ceiling = 1</text>  
<text x="60" y="318" text-anchor="middle">0</text>  
<text x="195" y="318" text-anchor="middle">5</text>  
<text x="330" y="318" text-anchor="middle">10</text>  
<text x="465" y="318" text-anchor="middle">15</text>  
<text x="600" y="318" text-anchor="middle">20</text>  
<text x="330" y="345" text-anchor="middle">tf (occurrences of the term in one chunk)</text>  
<polyline fill="none" stroke="`#2563eb`" stroke-width="3" points="60,300 66.8,255.2 73.5,223.6 87,181.8 114,137.5 141,114.3 168,100 195,90.3 249,78 330,67.9 465,59.3 600,54.7" />  
<polyline fill="none" stroke="`#d97706`" stroke-width="3" points="60,300 87,271.1 114,248 141,229.1 168,213.3 195,200 249,178.7 276,170 330,155.6 384,144 465,130.4 600,114.3" />  
<circle cx="92.4" cy="170" r="5" fill="`#2563eb`" />  
<circle cx="276" cy="170" r="5" fill="`#d97706`" />  
<text x="100" y="188">half height at tf = 1.2</text>  
<text x="284" y="188">half height at tf = 8</text>  
<text x="465" y="80" fill="`#2563eb`">k1 = 1.2</text>  
<text x="500" y="145" fill="`#d97706`">k1 = 8</text>  
</svg>

The blue curve climbs steeply and then flattens. The orange curve, with a larger added number, climbs more slowly and keeps responding to extra occurrences for longer.

#### Abstract: the rule

$$
\text{saturation}(tf) = \frac{tf}{tf + k_1}
$$

**Saturation** means the value levels off toward a ceiling. $k_1$ is the **saturation parameter**: a number you choose before searching, which sets how quickly the leveling off happens.

For any $k_1 > 0$:

1. No occurrences gives 0.
2. More occurrences never lowers the value.
3. Each extra occurrence adds less than the one before it.
4. The value stays below 1, however large $tf$ becomes.
5. At $tf = k_1$, the value is exactly 0.5. So $k_1$ is **the count that earns half the maximum**.

The term's score for a chunk is then:

$$
\text{rarity weight} \times \frac{tf}{tf + k_1}
$$

```python
def saturation(tf, k1):
    if tf == 0:          # also avoids 0 / 0 when k1 is 0
        return 0.0
    return tf / (tf + k1)
```

### First-Principles Mechanism & Misconceptions

#### Why the gains shrink

The amount still missing below the ceiling is

$$
1 - \frac{tf}{tf + k_1} = \frac{k_1}{tf + k_1}
$$

The top of this fraction stays fixed while the bottom grows, so the gap keeps shrinking. A new occurrence can only claim part of the gap that remains. Less gap means less to gain.

Subtracting the value at $n-1$ occurrences from the value at $n$ gives the gain of the $n$-th occurrence:

$$
\text{gain}(n) = \frac{k_1}{(n + k_1)(n - 1 + k_1)}
$$

Both factors on the bottom grow with $n$. For $k_1 = 1.2$ and $n = 10$, this is $1.2 / (11.2 \times 10.2) \approx 0.011$, matching the table.

#### Worked example: rescore the printer query with $k_1 = 1.2$

**Step 1: compute each saturation value.** This turns raw repetition into a bounded number.

- A: $1 / 2.2 = 0.455$
- B: $20 / 21.2 = 0.943$

**Step 2: multiply by the rarity weight.** Rarity still decides how much the word is worth.

- A: $5.20 \times 0.455 = 2.36$
- B: $2.30 \times 0.943 = 2.17$

**Step 3: rank.** A comes first. B's 20 occurrences earned only about 2.1 times the saturation value of A's single one, and that is not enough to overcome A's rarity weight, which is about 2.3 times larger.

**Step 4: raise $k_1$ to 2.0 and repeat.**

- A: $5.20 \times 1/3 = 1.73$
- B: $2.30 \times 20/22 = 2.09$

Now B comes first. A larger $k_1$ lets repetition count for more.

**Step 5: find where the order flips.** Set the two scores equal and solve for $k_1$:

$$
\frac{5.20}{1 + k_1} = \frac{2.30 \times 20}{20 + k_1}
$$

$$
104 + 5.20\,k_1 = 46 + 46\,k_1
$$

$$
k_1 \approx 1.42
$$

Below about 1.42 the fix ranks first. Above it, the asset list does.

> [!question] Faded Example  
> Chunk C contains a rare word (weight 4.0) once. Chunk D contains a common word (weight 2.0) 6 times. Each matches only that one query word.
>
> - Step 1, done for you: at $k_1 = 1.2$, C's saturation is $1/2.2 = 0.455$ and D's is $6/7.2 = 0.833$.
> - Step 2: compute both scores and rank them.
> - Step 3: rank them again at $k_1 = 3$.
> - Step 4: find the $k_1$ where they tie.

> [!check]- Answer & Why  
> **Step 2:** C = $4.0 \times 0.455 = 1.82$ and D = $2.0 \times 0.833 = 1.67$. **C first**, because rarity outweighs D's repetition.
>
> **Step 3:** C = $4.0 \times 1/4 = 1.00$ and D = $2.0 \times 6/9 = 1.33$. **D first.** Raising $k_1$ cut the value of a single occurrence much more sharply than the value of six.
>
> **Step 4:** $4/(1+k_1) = 12/(6+k_1)$, so $24 + 4k_1 = 12 + 12k_1$, giving $k_1 = 1.5$.

#### Boundary conditions

| Setting | What happens | What it means |
| --- | --- | --- |
| $k_1 = 0$ | Every $tf \ge 1$ gives 1 | Only presence matters; repetition is ignored |
| Small $k_1$ (0.5) | Levels off very fast | The second occurrence adds little |
| Larger $k_1$ (8) | Levels off slowly | Repetition keeps mattering |
| Very large $k_1$ | Approximately $tf / k_1$ for modest counts | Rankings behave almost like raw counts |

**Changing $k_1$ cannot reorder chunks that match the same single word.** More occurrences always gives an equal or higher value, so 20 occurrences still beats 2 for every $k_1$. What $k_1$ changes is the *size* of that lead, which matters when the competitor earned its score from a word with a different rarity weight.

**About other versions of the formula.** Many books write $\frac{tf\,(k_1+1)}{tf + k_1}$. For a fixed $k_1$, the extra $(k_1+1)$ multiplies every term's value by the same number, so the ranking is unchanged; the ceiling becomes $k_1+1$ instead of 1. Apache Lucene, a widely used search library, dropped that factor in version 8 and uses $k_1 = 1.2$ by default.

**Choosing $k_1$.** 1.2 is a starting point, not a law. Change only $k_1$, rerun your test queries, and compare Recall@k (the share of the gold evidence that appears in the top k results).

#### Misconception: "20 uses means 20 times as relevant"

**Predict.** With $k_1 = 1.2$, how many times larger is the value at $tf = 20$ than at $tf = 1$?

> [!question] Predict before reading on  
> Estimate the ratio, then say whether the 20-use chunk still ranks above the 1-use chunk for that same word.

> [!check]- Answer & Why  
> $0.943 / 0.455 \approx 2.1$. It **still ranks higher**, because the curve never goes down. Its lead is about 2.1 times, not 20 times.

**Refute.** Occurrences are not independent pieces of evidence. After a chunk has said "printer" five times, the sixth tells you almost nothing new about its topic. And an asset list can say it 20 times without explaining anything about printers.

**Repair.** Read $tf$ as **evidence that the chunk involves this term, with shrinking returns**. Saturation limits the damage from repetition. It does not detect whether the chunk actually answers the question.

### Contrasting Cases

The same counts under different rules:

| Rule | $tf{=}1$ | $tf{=}2$ | $tf{=}10$ | $tf{=}20$ | $tf{=}100$ | Ceiling? |
| --- | --- | --- | --- | --- | --- | --- |
| Raw count | 1 | 2 | 10 | 20 | 100 | No |
| Presence only ($k_1 = 0$) | 1 | 1 | 1 | 1 | 1 | Flat at 1 |
| Saturation, $k_1 = 1.2$ | 0.455 | 0.625 | 0.893 | 0.943 | 0.988 | 1 |
| Saturation, $k_1 = 8$ | 0.111 | 0.200 | 0.556 | 0.714 | 0.926 | 1 |
| Non-example: $\ln(1 + tf)$ | 0.69 | 1.10 | 2.40 | 3.04 | 4.62 | No |

**Case 1: a table chunk.** Suppose you turn each table row into a sentence, and 12 rows each repeat "warranty". The chunk has $tf = 12$ largely because of how you wrote it out. At $k_1 = 1.2$ its value is 0.909, compared with 0.625 for a two-mention policy paragraph.

**Case 2: a code chunk.** A function uses a variable named `retry_count` 8 times, while a settings note names it once. The values are 0.870 and 0.455. The function still leads on this word, by less than 2 times instead of 8 times.

**Non-example: the logarithm.** $\ln(1+tf)$ also has shrinking gains, but it has no ceiling. Enough repetition can raise it past any value. Shrinking gains alone do not make a curve saturate in this sense.

### Exit Check (Unassisted Production)

Answer on paper before opening each block.

> [!question] 1. Mechanism recall  
> With $k_1 = 2$, how much do the 1st and 10th occurrences each add? Explain the difference without just quoting the numbers.

> [!check]- Answer & Why  
> **1st:** $1/3 = 0.333$. **10th:** $10/12 - 9/11 = 0.833 - 0.818 = 0.015$. The first adds about 22 times more.
>
> **Why:** the value can never reach 1, and each occurrence only claims part of the remaining gap, $k_1/(tf+k_1)$. Before the first occurrence the whole gap is open. Before the tenth, only $2/11$ of it is left.

> [!question] 2. Discrimination  
> Which rule below is $tf/(tf+k_1)$, and what is its $k_1$?
>
| Rule | $tf{=}1$ | $tf{=}4$ | $tf{=}9$ |
| --- | --- | --- | --- |
| X | 0.10 | 0.40 | 0.90 |
| Y | 0.69 | 1.61 | 2.30 |
| Z | 0.25 | 0.57 | 0.75 |

> [!check]- Answer & Why  
> **Z, with $k_1 = 3$.** From $1/(1+k_1) = 0.25$ you get $k_1 = 3$. The other points agree: $4/7 = 0.57$ and $9/12 = 0.75$.
>
> X rises by the same amount per occurrence, so it has no diminishing returns. Y has shrinking gains but climbs past 1; it is $\ln(1+tf)$.

> [!question] 3. Novel transfer  
> A product search gets the query "recall warranty". Chunk E contains only "recall" (weight 3.0) twice. Chunk F contains only "warranty" (weight 1.8) 18 times.
>
> (a) Which ranks first at $k_1 = 1$, and at $k_1 = 4$?  
> (b) A teammate has a third chunk G, with "warranty" twice. They want to tune $k_1$ so G outranks F. What do you tell them?

> [!check]- Answer & Why  
> **(a)** At $k_1 = 1$: E = $3.0 \times 2/3 = 2.00$ and F = $1.8 \times 18/19 = 1.71$, so **E first**. At $k_1 = 4$: E = $3.0 \times 2/6 = 1.00$ and F = $1.8 \times 18/22 = 1.47$, so **F first**.
>
> **(b)** It cannot be done with $k_1 > 0$. F and G match the same word with the same rarity weight, and the curve always puts 18 occurrences above 2. A smaller $k_1$ narrows the gap; $k_1 = 0$ only ties them. If G is the better evidence, something other than $k_1$ has to tell them apart.

> [!question] 4. Spiral link: ratios, sigma notation, logarithms  
> (a) With $k_1 = 1.2$, write the value at $tf = 3$ as a sum of gains, $\sum_{n=1}^{3} \text{gain}(n)$.  
> (b) The rarity weight uses a logarithm and this curve uses a ratio. What limit does the ratio give that $\ln(1+tf)$ does not?

> [!check]- Answer & Why  
> **(a)** $0.455 + 0.170 + 0.089 = 0.714$, which equals $3/4.2$. Read the sum as a loop that adds one gain per occurrence.
>
> **(b)** The ratio is a part of a whole: $tf$ parts out of $tf + k_1$. The part is always smaller than the whole when $k_1 > 0$, so the value stays below 1. A logarithm slows down but keeps growing without a ceiling.

### Retention Anchors

**Primitives**

- $tf$: occurrences of one term in one chunk.
- Saturation value: $tf/(tf+k_1)$.
- $k_1$: the count that earns half the maximum.

**Causal edges**

- More occurrences → smaller remaining gap → each new occurrence adds less.
- Larger $k_1$ → slower leveling off → repetition counts for more.
- Smaller $k_1$ → faster leveling off → the rarity weight has relatively more influence.
- Same word, more occurrences → equal or higher score, whatever $k_1$ is.

**Refuted**

- ~~20 uses means 20 times as relevant.~~ At $k_1 = 1.2$ it is about 2.1 times the value of one use.
- ~~Saturation lets fewer occurrences beat more occurrences of the same word.~~ It only shrinks the lead.
- ~~Any curve with shrinking gains has a ceiling.~~ The logarithm does not.
