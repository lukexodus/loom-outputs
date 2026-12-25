## Rare Terms Matter: Deriving IDF

### Advance Organizer

Your index already records which chunks contain each term and how long each chunk is. It does not yet say **how much a match is worth**.

Here is the failure that forces the question. A user searches `error e4021`:

| Chunk ID | Text | Query term matched |
| --- | --- | --- |
| 07 | "Error handling: log each error, then retry." | `error` (twice) |
| 42 | "E4021: the gateway rejected the token." | `e4021` (once) |

Chunk 42 is the one the user needs, but simple counting gets it wrong:

- **Counting occurrences** gives chunk 07 two and chunk 42 one, so 07 wins.
- **Counting different query terms** gives each chunk one. The tie-break (lower ID first) picks 07.

Chunk 42 was found, so retrieval did not miss it. It was cut correctly, so chunking is fine. This is a **ranking** failure: every term was treated as equally valuable.

Two refreshers:

- **Ratios and logarithms:** a logarithm counts repeated multiplications, so $\log_2 8 = 3$ because $2 \times 2 \times 2 = 8$.
- **Index with counts and lengths:** each term has a posting list with one entry for every chunk that contains it.

Three symbols and names used below:

- $N$ is the number of chunks in the collection being searched.
- $df$ (**document frequency**) is the number of chunks containing the term. Here a "document" means a chunk.
- **IDF** (**inverse document frequency**) is a weight for a term that goes up as $df$ goes down.

> [!question] Entry Prediction  
> A collection has 1,000 chunks. `error` occurs 3,000 times, spread over 400 chunks. `e4021` occurs 6 times, in 2 chunks. Which statement is closest to how their weights should compare?
>
> - (a) `error` should weigh more, since it is all over the collection.
> - (b) `e4021` should weigh about 200 times more.
> - (c) `e4021` should weigh several times more, but under 10 times.

> [!check]- Answer & Why  
> **(c).** `e4021` points to 2 chunks, while `error` leaves you with 400 to sort through, so `e4021` deserves more weight. The chunk counts differ by 200 times, but the standard formula compresses that gap to about 6.5 times. The rest of this unit shows why.

### Intuition to Formalism

#### Concrete: a term is a clue that narrows the search

You are looking for one chunk among 1,000. Someone tells you a single word it contains. How much did that help?

| Clue | Chunks still possible | How much it helped |
| --- | --- | --- |
| `the` | 1,000 of 1,000 | Not at all |
| `error` | 400 of 1,000 | A little |
| `timeout` | 50 of 1,000 | A lot |
| `e4021` | 2 of 1,000 | Almost solved it |

This is the **informativeness of rare terms**: the fewer chunks contain a term, the more a match tells you about which chunk is wanted.

#### Representational: count the halvings

One way to measure narrowing is to ask how many times you must halve 1,000 to get down to $df$.

```mermaid
flowchart LR
    A["1000 chunks<br/>the<br/>0 halvings"] -->|"+1.32"| B["400 chunks<br/>error<br/>1.32 halvings"]
    B -->|"+3.00"| C["50 chunks<br/>timeout<br/>4.32 halvings"]
    C -->|"+4.64"| D["2 chunks<br/>e4021<br/>8.97 halvings"]
```

The diagram compares sizes only. It does not mean the `e4021` chunks are among the `timeout` chunks.

A fractional count means "in between". For example, 1.32 halvings is more than one (500 left) and less than two (250 left).

#### Abstract: state the demands, then find the formula

We want a weight with three properties:

1. A term in **every** chunk is worth zero.
2. A **rarer** term is worth more.
3. Cutting the matching chunks by the **same factor adds the same amount**, wherever you start. Going from 400 chunks to 200 should earn what going from 4 to 2 earns.

The third demand is a design choice. It says that ruling out half of what remains is equally useful at any stage.

Test three candidate formulas with $N = 1000$:

| Candidate | $df=1000$ | $df=2$ | $df=1$ | Verdict |
| --- | --- | --- | --- | --- |
| $1 - df/N$ | 0 | 0.998 | 0.999 | Fails demand 3: rare and fairly rare terms look almost alike |
| $N/df - 1$ | 0 | 499 | 999 | Fails demand 3: one chunk's difference swings the weight by 500 |
| $\log_2(N/df)$ | 0 | 8.97 | 9.97 | Meets all three: halving $df$ adds exactly 1 |

The logarithm is the function that turns "multiply by a factor" into "add a fixed amount". That gives **log(N/df) weighting**:

$$
\text{idf}(t) = \log\frac{N}{df_t}
$$

Here $t$ is the term and $df_t$ is its document frequency.

**About the base:** code usually uses the natural logarithm, written $\ln$, which counts multiplications by about 2.718 instead of by 2. Changing the base multiplies every IDF by the same constant, so which terms outweigh which, and by what ratio, stays the same. In Python, `math.log` is $\ln$.

### From the Plain Formula to BM25's IDF

**BM25** is a widely used formula for lexical ranking, and you are building it one piece at a time. Its IDF piece is **smoothed**, meaning small constants are added to the counts so that extreme cases behave well. The common form, used by the Lucene search library, is:

$$
\text{idf}(t) = \ln\left(1 + \frac{N - df_t + 0.5}{df_t + 0.5}\right)
$$

It looks unfamiliar until you combine the two parts inside the logarithm:

$$
1 + \frac{N - df_t + 0.5}{df_t + 0.5} = \frac{(df_t + 0.5) + (N - df_t + 0.5)}{df_t + 0.5} = \frac{N+1}{df_t + 0.5}
$$

So **BM25 smoothed IDF** is your formula with a little padding:

$$
\boxed{\text{idf}(t) = \ln\frac{N+1}{df_t + 0.5}}
$$

| Term ($N=1000$) | $df$ | Plain $\ln(N/df)$ | BM25 smoothed |
| --- | --- | --- | --- |
| `the` | 1000 | 0 | 0.0005 |
| `error` | 400 | 0.916 | 0.916 |
| `timeout` | 50 | 2.996 | 2.987 |
| `e4021` | 2 | 6.215 | 5.992 |
| a term found nowhere | 0 | undefined (divides by zero) | 7.602 |

Padding barely affects common terms. It matters most for very rare ones, where a count of one or two is thin evidence.

Now return to the failure. Give each chunk the weight of the one term it matches: chunk 07 gets 0.916 and chunk 42 gets 5.992. **Chunk 42 now ranks first.** How repeats inside one chunk should count is the next unit's subject.

### Worked Example: IDF by Hand

| Chunk | Text |
| --- | --- |
| c1 | "error error error: retry the request" |
| c2 | "the request hit a timeout" |
| c3 | "the error log" |
| c4 | "e4021: the token was rejected" |

**Step 1. Count the chunks: $N = 4$.**  
*Why:* a term's rarity only has meaning relative to the size of the collection.

**Step 2. For each term, count the chunks that contain it.**  
`the` has $df = 4$, `error` has $df = 2$, and `e4021` has $df = 1$.  
*Why:* `error` occurs 4 times, but in only 2 chunks. A match can only narrow the search to *chunks*, so repeats inside c1 add nothing to $df$.

**Step 3. Apply $\ln\dfrac{N+1}{df+0.5}$.**

| Term | Calculation | IDF |
| --- | --- | --- |
| `the` | $\ln(5/4.5)$ | 0.105 |
| `error` | $\ln(5/2.5)$ | 0.693 |
| `e4021` | $\ln(5/1.5)$ | 1.204 |

*Why check the order:* IDF must rise as $df$ falls. If it does not, the counts or the division are wrong.

Notice that `the` scores 0.105 here but 0.0005 among 1,000 chunks. In a tiny collection the padding is large compared with the counts.

In code, $df$ is just the length of the posting list:

```python
import math

def bm25_idf(term, postings, n_chunks):
    df = len(postings.get(term, []))  # one entry per chunk, not per occurrence
    return math.log((n_chunks + 1) / (df + 0.5))
```

The `postings` index and the query must use the same analyzer (the steps that turn text into terms). Otherwise a query for `E4021` can look up a term the index never stored.

#### Faded Example

> [!question] Finish the calculation  
> $N = 10{,}000$. The term `invoice` has $df = 5{,}000$. The part number `sku-88-b`, kept as one token, has $df = 4$.
>
> 1. Write $(N+1)/(df+0.5)$ for each term.
> 2. Take $\ln$ of each.
> 3. State how many times heavier the part number is.

> [!check]- Answer & Why
>
> 1. `invoice`: $10001/5000.5 = 2$. `sku-88-b`: $10001/4.5 \approx 2222$.
> 2. $\ln 2 \approx 0.693$ and $\ln 2222 \approx 7.706$.
> 3. About 11 times, although the chunk counts differ by 1,250 times.
>
> *Why:* the logarithm converts large ratios of counts into moderate differences in weight. The rare identifier leads clearly without becoming thousands of times more important.

### First-Principles Mechanism & Misconceptions

#### Misconception: "A word that is frequent across the corpus is therefore important"

The **corpus** is the whole collection of text.

> [!question] Predict  
> Your corpus is 1,000 chunks of invoices, and `invoice` appears in 950 of them. It is clearly the central topic. What IDF does it get?

> [!check]- Answer & Why  
> $\ln(1001/950.5) \approx 0.05$, which is close to nothing. Matching `invoice` rules out only 50 chunks.

**Refute:** "important to what the corpus is about" and "useful for choosing between chunks" are different properties. Ranking needs the second.

**Repair:** keep two counts apart.

| Count | Question it answers | Used for |
| --- | --- | --- |
| Term frequency ($tf$) | How often is the term in **this chunk**? | Evidence about one chunk |
| Document frequency ($df$) | How many chunks have the term **at all**? | The term's IDF |

#### Where exact terms fit beside dense retrieval

It is tempting to think dense retrieval (by vector closeness) makes term weighting unnecessary. It does not: dense retrieval can confuse look-alike identifiers such as `e4021` and `e4012`. Lexical retrieval treats them as two different terms, and IDF gives a rare exact match a large weight.

#### Boundary conditions

- **Rare does not mean meaningful.** A typo such as `timeuot` that occurs in one chunk gets a high IDF. IDF measures how selective a term is, not whether it is correct or relevant.
- **IDF belongs to a term *in a collection*.** Adding or deleting chunks changes $N$ and $df$. Stale counts in the index give stale weights.

#### The permission boundary: whose chunks are counted?

Suppose several tenants share one index and $N$ and $df$ cover all of them. You filter results so each tenant sees only its own chunks. **The other tenants' text still shapes the scores.**

For example, a user in tenant A uploads one chunk containing a secret project name and searches for it. Suppose they can work out that its IDF is 5.992 with $N = 1000$. The operation $e^x$ undoes $\ln$, so they can rearrange:

$$
df = \frac{N+1}{e^{\text{idf}}} - 0.5 \approx \frac{1001}{400} - 0.5 \approx 2
$$

They own one of those two chunks, so **someone else has the other**. Real scores mix in more factors, which makes this harder, but score-based leaks of this kind have been demonstrated (Büttcher and Clarke, 2005).

A sound default is to compute $N$ and $df$ **per tenant**. If users inside one tenant have different access-control lists, tenant-wide counts can still reveal something between them. Closing that gap means computing counts over only what each user may read, which costs more.

### Contrasting Cases

All use $N = 1000$.

| Case | Counts | IDF | What it shows |
| --- | --- | --- | --- |
| `invoice` in an invoice-only corpus | $df = 950$ | 0.05 | A central topic can be a weak clue |
| `invoice` in a mixed company corpus | $df = 20$ | 3.89 | The same word becomes a strong clue |
| `retry`: 100 occurrences, one per chunk | $df = 100$ | 2.30 | Widely spread, so moderate weight |
| `kafka`: 100 occurrences in two log dumps | $df = 2$ | 5.99 | Equal total occurrences, very different IDF |

**Non-example:** $\ln(N / \text{total occurrences})$ is **not** IDF. With 3,000 occurrences of `error` it gives $\ln(1000/3000)$, a negative number, even though 600 chunks do not contain the word. It mixes up repeats with spread.

**A variant to recognize:** some descriptions of BM25 omit the "$1 +$" and use $\ln\frac{N - df + 0.5}{df + 0.5}$. That goes negative when a term is in more than half the chunks. At $df = 900$ it gives $-2.19$, while the boxed formula gives $0.11$. Check which one your implementation uses.

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why use $\log(N/df)$ instead of $N/df - 1$? Both give zero for a term in every chunk, and both reward rarity.

> [!check]- Answer & Why  
> We also want equal narrowing factors to add equal amounts. The logarithm does that: halving $df$ always adds the same step. $N/df - 1$ instead explodes for tiny counts, so going from 2 chunks to 1 changes the weight far more than going from 400 to 200, although both cut the matches in half.

> [!question] 2. Discrimination  
> $N = 1000$. `gateway` occurs 900 times in 15 chunks. `service` occurs 300 times in 300 chunks. Which gets the higher BM25 IDF, and why?

> [!check]- Answer & Why  
> `gateway`: $\ln(1001/15.5) \approx 4.17$. `service`: $\ln(1001/300.5) \approx 1.20$.
>
> `gateway` wins despite occurring more often in total, because it is concentrated in far fewer chunks. The totals of 900 and 300 do not enter IDF.

> [!question] 3. Novel transfer  
> Tenant A has 200 chunks, and `warranty` is in 150 of them. Tenant B has 9,800 chunks, and `warranty` is in 10. A tenant A user searches `warranty`. Compute the IDF with tenant A's counts and with combined counts. Which should you use?

> [!check]- Answer & Why  
> Tenant A only: $\ln(201/150.5) \approx 0.29$. Combined: $\ln(10001/160.5) \approx 4.13$.
>
> Use tenant A's counts. For this user `warranty` barely narrows anything. The combined figure makes it look highly selective only because of chunks the user cannot see. That is wrong for ranking, and it lets another tenant's data influence what this user's scores reveal.

> [!question] 4. Spiral link: logarithms  
> With $N$ fixed, a term's $df$ falls from 80 to 10. By how much does its plain IDF rise, in base 2 and in base $e$?

> [!check]- Answer & Why  
> Going from 80 to 10 is three halvings (80, 40, 20, 10), so base 2 IDF rises by exactly **3**. In base $e$ it rises by $\ln 8 = 3 \ln 2 \approx$ **2.08**. The size of $N$ does not matter for the difference, because it cancels.

### Retention Anchors

**Primitives**

- $df$ is the number of chunks containing a term, which is the length of its posting list.
- Plain IDF is $\log(N/df)$.
- BM25 smoothed IDF is $\ln\frac{N+1}{df+0.5}$.

**Causal edges**

- Fewer matching chunks → a match narrows the search more → higher weight.
- Logarithm → equal narrowing factors add equal amounts → very rare terms do not swamp the scale.
- Shared corpus counts → other tenants' text changes your scores → ranking distortion and possible leakage.

**Refuted misconceptions**

- "Frequent means important." A term found nearly everywhere cannot separate chunks.
- "More total occurrences means lower IDF." Only the number of chunks containing the term counts.
- "Filtering results by permission isolates tenants." Shared statistics still cross the boundary.
