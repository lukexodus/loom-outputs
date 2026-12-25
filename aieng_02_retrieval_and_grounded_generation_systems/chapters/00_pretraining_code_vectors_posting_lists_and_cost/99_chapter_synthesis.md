## Chapter 0 Synthesis: Pre-Training: Code, Vectors, Posting Lists, and Cost

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    SRC["Source of truth: records and files"]
    Q["Query plus user"]

    SRC -->|"same tokenizer for docs and queries"| IDX["Inverted index: term to sorted IDs"]
    SRC -->|"encoder reads text"| VEC["Vectors of fixed length d"]

    Q -->|"tokenize, then merge posting lists"| IDX
    Q -->|"encode with the same encoder"| VEC

    IDX -->|"candidate IDs"| PERM["Permission check: set overlap"]
    VEC -->|"all document vectors"| PERM

    PERM -->|"permitted only"| SCORE["Score: loops, running sums, or dot and cosine"]
    SCORE -->|"sort by score, then ID"| TOPK["Top-k"]
    TOPK -->|"your code places text in prompt"| GEN["Generator: can use it, may still err"]

    SRC -.->|"changes, copies lag until rebuilt"| IDX
    SRC -.->|"changes, copies lag until rebuilt"| VEC
    VEC -.->|"N x d work, N x d x b bytes"| COST["Cost: memory, time, p50 and p95"]
    SCORE -.->|"measured latency"| COST
```

The keyword path and the vector path are two ways to score. Both depend on the same things: a permission check before scoring, a fixed tie-break, and copies that are only as fresh as their last rebuild.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if confused |
| --- | --- | --- | --- |
| `print` vs `return` | A person needs to see a value | The program needs to use it | The caller receives `None` |
| List position vs stable ID | Order itself is what you mean | You must find the same record again | Reordering silently points you at another record |
| Dictionary vs sorted list | You look up or accumulate by key | You need the best `k` | Insertion order is mistaken for ranking |
| Filter before vs after top-k | Always before, for permissions | After is unsafe for permissions | Permitted results are lost and restricted records travel further |
| Posting-list AND vs OR | Every term is required | Any term is enough | AND drops partial matches. OR lets in weaker ones |
| Scanning vs inverted index | One-off search, or a very small set | Many exact-word searches over the same documents | Rereading everything each time, or keeping an index that goes stale |
| Dot vs cosine | Vector length should count | Only direction should count | Long vectors win unfairly, or useful size is erased |
| Similarity vs distance | Larger means closer | Smaller means closer | Sorting the wrong way returns the worst matches |
| Mean vs p50 vs p95 | Mean: total time per request | p50: the typical request. p95: the slow tail | A few slow requests are hidden or exaggerated |
| Generator vs encoder | You need text out | You need a vector out | Expecting an answer from a vector, or a ranking from free text |
| Source of truth vs derived copy | You need the correct current value | You need speed and can accept age | A stale value is treated as current |
| Timeout vs failure | A timeout means the outcome is unknown | A failure reply says it did not succeed | A blind resend does the action twice |

### Interleaved Practice Set

> [!question] Problem 1: Who gets which results?
>
| ID | Text | Allowed groups |
| --- | --- | --- |
| d1 | leave request form | hr, staff |
| d2 | travel request approval | finance |
| d3 | leave policy for staff | staff |
| d4 | sick leave request | hr |
>
> The tokenizer lowercases and splits on spaces. A user in `{"staff"}` searches `Leave request`. A document scores 1 point per query term it contains. Ties go to the smaller ID.
>
> 1. Write both posting lists, then the OR and AND merges.
> 2. What is the permitted top 2 under OR?
> 3. A teammate takes the top 2 first and filters afterwards. What changes?

> [!check]- Answer & Why
>
> 1. `leave` → [d1, d3, d4]. `request` → [d1, d2, d4]. OR gives [d1, d2, d3, d4]. AND gives [d1, d4].
> 2. Only d1 and d3 share a group with the user. d1 scores 2 and d3 scores 1, so the result is **[d1, d3]**.
> 3. Unfiltered, the order is d1 (2), d4 (2), d2 (1), d3 (1). The top 2 is [d1, d4], and filtering leaves only **[d1]**. The permitted d3 is lost, and the restricted d4 took its place during ranking.
>
> The query works with a capital `L` only because queries and documents go through the same tokenizer.

> [!question] Problem 2: Which vector wins, and what does it cost?  
> A query is $q = (3, 4)$. Document A is $(4, 3)$ and document B is $(12, 0)$.
>
> 1. Which wins by dot product? By cosine?
> 2. After normalizing all three, what are the squared distances from the query to A and B?
> 3. A collection has 100,000 float32 vectors with $d = 500$. Estimate raw vector memory and the multiply-adds per query. At $10^9$ multiply-adds per second, roughly how long does scoring take?
> 4. Does returning 3 results instead of 10 reduce that work?

> [!check]- Answer & Why
>
> 1. $q \cdot A = 24$ and $q \cdot B = 36$, so **B wins by dot**. The lengths are 5, 5 and 12, giving cosines of $24/25 = 0.96$ and $36/60 = 0.60$, so **A wins by cosine**.
> 2. On unit vectors, squared distance is $2 - 2(\text{dot})$. A gives 0.08 and B gives 0.80, so A is closer, matching cosine.
> 3. Memory is $100{,}000 \times 500 \times 4 = 200{,}000{,}000$ bytes, about 200 MB. Work is 50,000,000 multiply-adds, about **0.05 s**. Real storage and speed can differ, especially with Python lists.
> 4. No. Every vector is still scored before you know which are best.

> [!question] Problem 3: Is it stale, or is it broken?  
> A permit fee is changed in the source document at 10:00, and the save is confirmed. The search index and vectors refresh every 10 minutes. A rebuild takes 2 minutes. Answers are cached for 5 minutes. The new fee was added as the **last paragraph** of a very long document, and the encoder silently reads only the first part.
>
> 1. At 10:14 a user sees the old fee. Is that within the design?
> 2. At 10:40, keyword search finds a word from the new paragraph, but vector search does not reflect it. Why?

> [!check]- Answer & Why
>
> 1. Yes. The worst-case delay is $R + B + L = 10 + 2 + 5 = 17$ minutes, so old answers are possible until about 10:17.
> 2. This is **truncation, not staleness**. The vector was rebuilt, but the encoder never read the new paragraph, so waiting will not help. The keyword index can still find the word, assuming its tokenizer reads the whole text. Check the input length and split or shorten the text to fit the limit.
>
> Ask both questions: *which copy did I read*, and *what did that copy actually include?*

> [!question] Problem 4: The passing test and the slow request
>
> 
>
```python
def slowest(times):
    best = times[0]
    for t in times:
        if t > best:
            best = t
        return best

assert slowest([900, 40, 42]) == 900   # passes
```
>
> Measured latencies in ms are `[40, 42, 45, 41, 43, 44, 40, 42, 900, 43]`.
>
> 1. What does `slowest` return for these, and why did the test pass?
> 2. After fixing it, find the mean, the nearest-rank p50 and the p95.

> [!check]- Answer & Why
>
> 1. It returns **40**. `return` is inside the loop, so the function ends after the first item. The test put the largest value first. A test such as `slowest([40, 900, 42])` exposes the bug. Move `return` out to the loop's own indentation level.
> 2. The total is 1280, so the mean is **128 ms**. Sorted: 40, 40, 41, 42, 42, 43, 43, 44, 45, 900. p50 is position 5, which is **42 ms**. p95 is position 9.5 rounded up to 10, which is **900 ms**.
>
> The mean of 128 ms describes neither the typical request nor the slow one.

### Novel Transfer Challenge

> [!question] The museum catalogue  
> A museum has $N = 1{,}000$ object records. Its search adds a rarity weight for each query word a record contains: $\log_{10}(N / df)$, where $df$ is the number of records containing the word.
>
> For the query `bronze bell`, $df$ is 100 for `bronze` and 10 for `bell`. Only these four records matter here:
>
| ID | Contains | Visibility |
| --- | --- | --- |
| O-07 | bronze | public |
| O-12 | bronze, bell | public |
| O-30 | bronze | public |
| O-41 | bell | staff only |
>
> 1. What is a visitor's top 2, with scores?
> 2. At 12:00 a curator adds `bell` to O-30. The save request times out. What should the curator's program do?
> 3. The save did succeed. The index rebuilds nightly at 01:00 and takes 10 minutes. Results are cached for 30 minutes. By when must visitors see the change?
> 4. After the rebuild, what is the visitor's top 2?
> 5. A volunteer suggests putting every matching record in a generator's prompt and writing "do not mention staff-only items". What is your answer?

> [!check]- Answer & Why
>
> 1. The weights are $\log_{10}(10) = 1$ for `bronze` and $\log_{10}(100) = 2$ for `bell`. After removing O-41, the result is **O-12 (3)**, then **O-07 (1)**. O-07 beats O-30 on the ID tie-break.
> 2. A timeout means the outcome is unknown. Read the source record first. Resend only if repeating is safe: "set the description to this text" is safe, while "append `bell`" could add it twice.
> 3. The next rebuild starts at 01:00 and finishes at 01:10. A result cached just before then can last until **01:40 the next day**, assuming the rebuild and cache work as described.
> 4. Now $df(\text{bell}) = 11$, so its weight is $\log_{10}(1000/11) \approx 1.96$. O-12 and O-30 both score about **2.96**, so the order is **O-12, O-30**. Editing one record also changed the weight of `bell` for every record that has it.
> 5. Refuse. Apply the permission check **before** scoring and before building the prompt. An instruction to the model is not an access control, because text in the prompt is available to it and correct behavior is not guaranteed.
