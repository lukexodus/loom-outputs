## Counting Cost: Operations, Bytes, and Latency

### Advance Organizer

You are building toward a search pipeline that you write yourself. Before judging whether its results are *good*, you need to know whether it can *run*: how much work one search takes, how much memory the data needs, and how long the slower searches take. Later units take up result quality. This one is about cost.

Two refreshers:

- **Records and top-k** (ch00.it02): each record can be looked up by its ID in a dictionary, and *top-k* means sorting by score, with a tie-break, and keeping the first $k$.
- **Vectors** (ch00.it04): a vector is an ordered list of numbers, and the dot product multiplies matching positions and adds up the results.

Four symbols carry the unit:

| Symbol | Meaning |
| --- | --- |
| $N$ | how many vectors are stored |
| $d$ | how many numbers are in each vector |
| $b$ | how many **bytes** one number takes (a byte is the basic unit of computer memory) |
| $k$ | how many results you keep |

**Latency** is the time one query takes, from start to finished answer. It is usually measured in **milliseconds** (ms), or thousandths of a second.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. The stored vectors double from 1,000,000 to 2,000,000, *and* the numbers per vector double from 384 to 768. By what factor does the scoring work for one query grow?
> 2. You time 20 queries. Eighteen take 18 to 30 ms, and two take about 400 ms. Is the average a fair description of what the slow queries feel like?

> [!check]- Answer & Why
>
> 1. **4 times.** There are twice as many vectors, and each one takes twice as much work. The two effects multiply.
> 2. **No.** The average lands near 60 ms. That is about twice as slow as any fast query and more than six times faster than either slow one. No query behaved like the average.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the script that worked yesterday

A teammate writes a script that compares a query vector with every stored vector. On 1,000 test vectors it feels instant. They then point it at 2,000,000 vectors of 768 numbers each, on a laptop with 8 GB of memory. The script crawls, then runs out of memory.

The code did not change. The amount of work and data did, by a factor of 2,000. You can predict both with multiplication before running anything.

#### Representational: a grid you can count

Take a tiny case with $N = 3$ stored vectors and $d = 4$. A **multiply-add** is one multiplication plus adding its result to the running total.

|  | position 1 | position 2 | position 3 | position 4 | work to score it |
| --- | --- | --- | --- | --- | --- |
| query | 1 | 0 | 2 | 1 |  |
| vector A | 2 | 1 | 0 | 1 | 4 multiply-adds |
| vector B | 0 | 3 | 1 | 1 | 4 multiply-adds |
| vector C | 1 | 1 | 1 | 0 | 4 multiply-adds |

The scores are A = 3, B = 3, C = 3. The work was $3 \times 4 = 12$ multiply-adds: one for every stored cell. The three-way tie is why your top-k needs a tie-break.

Memory follows the same grid. If each number takes 4 bytes, the stored cells need $3 \times 4 \times 4 = 48$ bytes.

```mermaid
flowchart LR
    Q["Query vector<br/>d numbers"] --> S["Score every stored vector<br/>N × d multiply-adds"]
    V["Stored vectors<br/>N × d × b bytes"] --> S
    S --> L["N scores"]
    L --> T["Sort and keep top k<br/>about N × log2 N comparisons"]
    T --> R["k best IDs"]
```

#### Abstract: two counting rules

When one query is compared with **every** stored vector:

$$
\text{multiply-adds per query} = N \times d
$$

$$
\text{bytes for the vectors} = N \times d \times b
$$

A very common number format, **float32**, uses $b = 4$ bytes per number. So one vector takes $d \times 4$ bytes. In this unit, 1 GB means 1,000,000,000 bytes.

#### Worked example: the teammate's script

Given $N = 2{,}000{,}000$, $d = 768$, float32, and one 8-byte ID per vector.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Scoring work | $2{,}000{,}000 \times 768 = 1{,}536{,}000{,}000$ | Every vector is visited, and every position in it is multiplied. |
| 2. Bytes per vector | $768 \times 4 = 3{,}072$ | Size one item first, so the total is easy to check. |
| 3. All vectors | $2{,}000{,}000 \times 3{,}072 = 6.144$ GB | Memory grows once per stored vector. |
| 4. Add the IDs | $2{,}000{,}000 \times 8 = 0.016$ GB, total $6.16$ GB | You need to know which record each vector belongs to. |
| 5. Rough time | $1{,}536{,}000{,}000 \div 1{,}000{,}000{,}000 \approx 1.5$ s | A count becomes a time only after dividing by a speed. |

The speed in step 5, one billion multiply-adds per second, is **an assumption for the example**. Measure your own machine before relying on any time estimate.

The conclusion: 6.16 GB on an 8 GB laptop leaves very little for the operating system and everything else, and about 1.5 s per query is slow for interactive use.

#### Faded example: your turn

> [!question] Complete steps 2 to 4  
> Given $N = 500{,}000$, $d = 384$, float32. Assume the same speed of one billion multiply-adds per second.
>
> 1. Scoring work: $500{,}000 \times 384 = 192{,}000{,}000$ multiply-adds.
> 2. Bytes per vector: ?
> 3. Bytes for all vectors: ?
> 4. Rough scoring time: ?

> [!check]- Answer & Why  
> 2. $384 \times 4 = 1{,}536$ bytes, because float32 uses 4 bytes for each of the 384 numbers.  
> 3. $500{,}000 \times 1{,}536 = 768{,}000{,}000$ bytes, or about 0.77 GB.  
> 4. $192{,}000{,}000 \div 1{,}000{,}000{,}000 = 0.192$ s, about 190 ms. This covers scoring only. Sorting and the rest of the script add to it.

### First-Principles Mechanism & Misconceptions

#### Why the work is $N \times d$

The dot product is a loop with a running total, and it runs $d$ times. Your search calls that loop once per stored vector, which is $N$ times. A loop inside a loop multiplies the two counts.

Sorting comes afterwards. It takes roughly $N \times \log_2 N$ comparisons, where $\log_2 N$ is about how many times you can halve $N$ before reaching 1. For 2,000,000 scores that is about $2{,}000{,}000 \times 21 = 42$ million comparisons, small beside 1.5 billion multiply-adds. Changing $k$ changes how many results you keep, but every vector still has to be scored.

#### Where the estimates stop being true

- **A count is not a time.** Speed depends on the machine and on how the code is written. A plain Python loop is far slower than an optimized numeric library doing the same count.
- **Python lists are much bigger than float32.** In the standard 64-bit Python (CPython), each decimal number in a list typically costs about 32 bytes: 24 for the number object and 8 for the list's pointer to it. The teammate's vectors would need about $1{,}536{,}000{,}000 \times 32 \approx 49$ GB, far above the 6.1 GB estimate. Loading vectors from a JSON file gives you exactly these lists. Compact storage, such as a NumPy `float32` array, gets close to 4 bytes per number.
- **File size is not memory size.** In a JSON file, numbers are written as text, one byte or so per character.
- **Fewer comparisons, smaller count.** If a method compares the query with only some vectors, replace $N$ with the number actually compared.

#### Percentiles: reading the slow end

A **percentile** answers this question: "What time were this share of queries at or below?"

- **p50** is the time that at least 50% of queries met or beat. It describes a typical query, and is also called the *median*.
- **p95** is the time that at least 95% of queries met or beat. It describes the edge of the slowest few.

This unit uses the **nearest-rank** rule:

1. Sort the timings from smallest to largest.
2. Compute $p \times n \div 100$, where $n$ is the number of timings, and round **up** to a whole number.
3. Read the timing at that position, counting from 1.

Some libraries blend two neighboring values by default, so their results can differ slightly from this rule. State which rule you used.

#### Worked example: 20 timings

Raw timings in ms, in the order they happened:

`22, 19, 380, 24, 21, 30, 18, 23, 26, 20, 420, 25, 19, 27, 22, 21, 29, 23, 20, 24`

| Step | Result | Why this step |
| --- | --- | --- |
| Sort | 18, 19, 19, 20, 20, 21, 21, 22, 22, **23**, 23, 24, 24, 25, 26, 27, 29, 30, **380**, 420 | A percentile is a position in *sorted* order. |
| p50 position | $50 \times 20 \div 100 = 10$, giving **23 ms** | Half the queries are at or below position 10. |
| p95 position | $95 \times 20 \div 100 = 19$, giving **380 ms** | 19 of the 20 queries are at or below position 19. |
| Mean | $1{,}213 \div 20 = 60.65$ ms | Computed for comparison. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="Bar chart of twenty sorted timings. Eighteen bars are low, between 18 and 30 ms, and the last two are very tall at 380 and 420 ms. The median is 23 ms, the mean is 60.65 ms, and p95 is 380 ms.">  
<title>Twenty sorted query timings (svg_diagram)</title>  
<text x="330" y="18" text-anchor="middle" font-size="14" fill="`#808080`">Sorted query timings, in ms (svg_diagram)</text>  
<g stroke="`#808080`" stroke-width="1"><line x1="46" y1="260" x2="624" y2="260" /><line x1="46" y1="30" x2="46" y2="260" /></g>  
<g font-size="11" fill="`#808080`" text-anchor="end"><text x="40" y="264">0</text><text x="40" y="213">100</text><text x="40" y="162">200</text><text x="40" y="111">300</text><text x="40" y="60">400</text></g>  
<g fill="`#9aa5b1`"><rect x="54.25" y="250.8" width="20" height="9.2" /><rect x="82.75" y="250.3" width="20" height="9.7" /><rect x="111.25" y="250.3" width="20" height="9.7" /><rect x="139.75" y="249.8" width="20" height="10.2" /><rect x="168.25" y="249.8" width="20" height="10.2" /><rect x="196.75" y="249.3" width="20" height="10.7" /><rect x="225.25" y="249.3" width="20" height="10.7" /><rect x="253.75" y="248.8" width="20" height="11.2" /><rect x="282.25" y="248.8" width="20" height="11.2" /><rect x="339.25" y="248.2" width="20" height="11.8" /><rect x="367.75" y="247.7" width="20" height="12.3" /><rect x="396.25" y="247.7" width="20" height="12.3" /><rect x="424.75" y="247.2" width="20" height="12.8" /><rect x="453.25" y="246.7" width="20" height="13.3" /><rect x="481.75" y="246.2" width="20" height="13.8" /><rect x="510.25" y="245.2" width="20" height="14.8" /><rect x="538.75" y="244.7" width="20" height="15.3" /><rect x="595.75" y="45.3" width="20" height="214.7" /></g>  
<rect x="310.75" y="248.2" width="20" height="11.8" fill="`#2b6cb0`" />  
<rect x="567.25" y="65.8" width="20" height="194.2" fill="`#c05621`" />  
<line x1="46" y1="229" x2="624" y2="229" stroke="`#805ad5`" stroke-width="2" stroke-dasharray="6 4" />  
<text x="56" y="221" font-size="12" fill="`#805ad5`">mean = 60.65 ms</text>  
<line x1="320.75" y1="196" x2="320.75" y2="245" stroke="`#2b6cb0`" stroke-width="1" />  
<text x="320.75" y="190" text-anchor="middle" font-size="12" fill="`#2b6cb0`">p50 = 23 ms</text>  
<text x="558" y="80" text-anchor="end" font-size="12" fill="`#c05621`">p95 = 380 ms</text>  
<g font-size="11" fill="`#808080`" text-anchor="middle"><text x="64.25" y="274">1</text><text x="320.75" y="274">10</text><text x="577.25" y="274">19</text><text x="605.75" y="274">20</text><text x="330" y="292">position in sorted list</text></g>  
</svg>

#### Misconception: "The average tells me what slow queries feel like"

> [!question] Predict  
> System A takes exactly 61 ms on all 20 queries. System B produced the 20 timings above, with a mean of 60.65 ms. A colleague says, "Same average, so users get the same experience." Do you agree?

> [!check]- Answer & Why  
> **Refute.** A has p95 = 61 ms. B has p95 = 380 ms. In B, 2 queries in every 20 of this sample took over six times the average.
>
> **Why it happens.** The mean adds every timing together and shares the total out equally. That spreads the cost of a few slow queries across many fast ones, producing a number that may match no real query.
>
> **Repair.** Report p50 for the typical case and p95 for the slow end, together with the number of timings. Keep the mean for questions about total time, since mean × number of queries gives the total.

#### The limits of p95

p95 is not the worst case. It deliberately looks past the slowest 5%. Also, with fewer than 20 timings, the nearest-rank p95 is simply the largest value, so one odd run decides it. Collect many more than 20 before drawing conclusions, and look at the maximum too.

A useful clue: with fixed $N$ and $d$, a full comparison does the same number of multiply-adds for every query. A large gap between p50 and p95 therefore points to something outside that count, such as other programs competing for the machine or memory overflowing to disk. Which cause applies has to be investigated.

#### In code

```python
import math

def scan_cost(n, d, bytes_per_number=4):
    multiply_adds = n * d
    vector_bytes = n * d * bytes_per_number
    return multiply_adds, vector_bytes

def percentile(timings, p):
    if not timings or not 0 < p <= 100:
        raise ValueError("need timings and 0 < p <= 100")
    ordered = sorted(timings)
    position = math.ceil(p * len(ordered) / 100)  # counts from 1
    return ordered[position - 1]                  # Python counts from 0
```

`math.ceil` rounds up. To collect a timing, read `time.perf_counter()` before and after your search function, subtract, and multiply by 1000 to get ms.

### Contrasting Cases

Start from $N = 1{,}000{,}000$, $d = 384$, float32, $k = 10$: 384 million multiply-adds and 1.536 GB.

| One change | Multiply-adds per query | Vector bytes | Lesson |
| --- | --- | --- | --- |
| $N$ doubles | 768 million (×2) | 3.072 GB (×2) | Both grow in step with $N$. |
| $d$ doubles | 768 million (×2) | 3.072 GB (×2) | Both grow in step with $d$. |
| $N$ and $d$ double | 1,536 million (×4) | 6.144 GB (×4) | The factors multiply. |
| 8-byte numbers instead of 4 | 384 million (same) | 3.072 GB (×2) | $b$ affects bytes, not the count. Speed may still change. |
| **Non-example:** $k$ goes from 10 to 100 | 384 million (same) | 1.536 GB (same) | Keeping more results does not add scoring work. |

> [!question] Contrast check: 10 timings  
> Timings in ms: `12, 15, 11, 14, 13, 250, 12, 16, 13, 14`. Find the mean, p50, and p95.

> [!check]- Answer & Why  
> Sorted: 11, 12, 12, 13, 13, 14, 14, 15, 16, 250.
>
> - **Mean** = $370 \div 10 = 37$ ms. The single 250 pulls it above nine of the ten timings.
> - **p50**: position $50 \times 10 \div 100 = 5$, giving **13 ms**.
> - **p95**: position $95 \times 10 \div 100 = 9.5$, rounded up to 10, giving **250 ms**. With only 10 timings, p95 is just the maximum.

### Exit Check (Unassisted Production)

Answer from memory, without scrolling up.

> [!question] 1. Mechanism recall  
> Write the formulas for scoring work and vector bytes. Explain why $k$ appears in neither.

> [!check]- Answer & Why  
> Work is $N \times d$ multiply-adds. Bytes are $N \times d \times b$. Every stored vector must be scored before you can know which ones belong in the top $k$, and storing the vectors does not depend on how many you later keep.

> [!question] 2. Discrimination  
> Out of 20 timings, 19 are 40 ms and one is 5,000 ms. What are p50 and p95? Does p95 show the problem?

> [!check]- Answer & Why  
> Both are **40 ms**, because positions 10 and 19 in the sorted list hold 40. p95 does not show the problem: one query in 20 is exactly the 5% it looks past. The maximum (5,000 ms) reveals it, and so does the mean (288 ms), though the mean does not tell you whether one query or many were slow. This is why you keep the number of timings and the maximum beside p95.

> [!question] 3. Novel transfer  
> A music app stores 10,000,000 song vectors with $d = 256$ in float32. The machine has 16 GB of memory and, as an assumption, does 2 billion multiply-adds per second. The goal is a p95 under 1 second while comparing with every song. Do the vectors fit, and is the goal realistic?

> [!check]- Answer & Why
>
> - **Bytes:** $10{,}000{,}000 \times 256 \times 4 = 10.24$ GB. The vectors fit in 16 GB if stored compactly, with limited room for everything else. As Python lists they would not fit.
> - **Work:** $10{,}000{,}000 \times 256 = 2.56$ billion multiply-adds, or about **1.28 s** of scoring.
> - **Verdict:** under the assumed speed, the goal is not realistic. Scoring alone exceeds 1 s on an ordinary query, so p95 cannot be expected to come in below it. Something has to change: the speed, $d$, or the number of vectors compared.

> [!question] 4. Spiral link to vectors and length  
> You rank by cosine. Plan A computes each stored vector's length during every query. Plan B scales all stored vectors to length 1 ahead of time, and scales the query once. How do the query work and vector bytes compare?

> [!check]- Answer & Why  
> For unit-length vectors, cosine equals the dot product, so Plan B needs about $N \times d$ multiply-adds. Plan A also has to square and add $d$ numbers for every stored vector, then take a square root and divide. That is roughly **twice** the work per query.
>
> Vector bytes are the **same**, $N \times d \times b$, because scaling changes the values and leaves the count of numbers alone. Plan B does the length calculation once per stored vector instead of repeating it on every query.

### Retention Anchors

**Primitives**

- Work per query, comparing with everything: $N \times d$ multiply-adds.
- Vector memory: $N \times d \times b$ bytes, with $b = 4$ for float32.
- Nearest-rank percentile: sort, take $p \times n \div 100$, round up, read that position.

**Causal edges**

- More vectors or longer vectors → proportionally more work and memory. Both together multiply.
- Operation count ÷ measured speed → rough time.
- Storage format → actual memory use. Python lists can cost about 8 times the float32 estimate.
- A few slow queries → the mean shifts, while p50 barely moves.

**Refuted**

- "The average shows what slow queries feel like." It blends fast and slow into a value that may describe neither.
- "p95 is the worst case." The slowest 5% can be far above it.
- "Keeping fewer results makes scoring cheaper." Every vector is still scored.
