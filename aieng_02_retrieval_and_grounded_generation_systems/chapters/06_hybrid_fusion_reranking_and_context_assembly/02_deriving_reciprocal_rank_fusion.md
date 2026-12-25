## Deriving Reciprocal Rank Fusion

### Advance Organizer

**Goal.** Derive a rule that combines several ranked lists into one, compute it by hand, and implement it in plain Python.

**What you already have**

- **Ratios and sigma notation:** a ratio compares two numbers by division, and $\sum$ is a loop that adds.
- **Why scores cannot simply be added:** BM25 and cosine scores live on different, query-dependent scales, but a **rank** (position in a list, with 1 as best) means the same kind of thing in both.

**When the procedure applies.** You have two or more retrievers that each return chunk IDs ordered from best to worst, and you need one order. Combining lists this way is called **fusion**.

> [!question] Entry Prediction  
> A user asks about error `E-4012`. Two chunks compete:
>
> - Chunk X is **1st** in BM25 (score 14.2) and is missing from the dense list.
> - Chunk Y is **3rd** in BM25 (score 5.8) and **3rd** in the dense list (cosine 0.79).
>
> A first attempt gives each appearance $1/\text{rank}$ points and adds them. Which chunk leads? Is that what you want?

> [!check]- Answer & Why  
> X gets $1/1 = 1.0$. Y gets $1/3 + 1/3 \approx 0.67$. **X leads.**
>
> One retriever's first place overrules two retrievers that both placed Y near the top. If you want agreement between retrievers to count, this rule drops off too steeply. Note also that 14.2 and 0.79 never entered the calculation.

---

### Conceptual Why + Worked Example

#### Deriving the rule from four wishes

| Wish | Reason |
| --- | --- |
| 1. Use ranks only | Raw scores are on incompatible scales |
| 2. An earlier rank earns more | Each retriever's order carries information |
| 3. One first place must not decide everything | Any retriever can be confidently wrong |
| 4. Support from several lists adds up | Agreement is extra evidence |

Now test candidate rules for the points earned at rank $r$.

| Candidate | What happens | Verdict |
| --- | --- | --- |
| $n - r + 1$, where $n$ is the list length | The step from rank 1 to 2 equals the step from 50 to 51, and points change when $n$ changes | Weak on wish 2 |
| $1/r$ (the **reciprocal** of $r$, meaning 1 divided by it) | Rank 1 earns twice as much as rank 2 | Fails wish 3 |
| $1/(k + r)$ | Early ranks still earn more, and $k$ controls how much more | Meets all four when summed |

The third row is the **contribution**: what one appearance in one list is worth. The number $k$ is the **damping constant**. To damp means to soften, and here it softens the advantage of the top ranks. It is unrelated to the $k$ in "top-k".

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" role="img" width="100%">  
<title>Effect of the damping constant k (svg_diagram)</title>  
<desc>Weight of ranks 1 to 10 relative to rank 1. With k = 0 the weight falls to 0.10 by rank 10, with k = 10 to 0.55, and with k = 60 to 0.87.</desc>  
<line x1="60" y1="250" x2="460" y2="250" stroke="currentColor" />  
<line x1="60" y1="20" x2="60" y2="250" stroke="currentColor" />  
<polyline fill="none" stroke="`#2f80ed`" stroke-width="2.5" points="60,30 104,34 149,37 193,40 238,44 282,47 327,50 371,53 416,56 460,58" />  
<polyline fill="none" stroke="`#e0771b`" stroke-width="2.5" stroke-dasharray="7 4" points="60,30 104,48 149,64 193,77 238,89 282,99 327,108 371,116 416,123 460,129" />  
<polyline fill="none" stroke="`#2e9e5b`" stroke-width="2.5" stroke-dasharray="2 4" points="60,30 104,140 149,177 193,195 238,206 282,213 327,219 371,223 416,226 460,228" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="468" y="62">k = 60</text>  
<text x="468" y="133">k = 10</text>  
<text x="468" y="232">k = 0</text>  
<text x="34" y="34">1.0</text>  
<text x="34" y="144">0.5</text>  
<text x="44" y="254">0</text>  
<text x="57" y="268">1</text>  
<text x="235" y="268">5</text>  
<text x="452" y="268">10</text>  
<text x="215" y="290">rank in one list</text>  
<text x="68" y="16">weight relative to rank 1</text>  
</g>  
</svg>

#### The full rule

**Summation across ranked lists** means a chunk collects one contribution from every list that contains it. This is **Reciprocal Rank Fusion (RRF)**:

$$
\text{RRF}(c) = \sum_{L \,\text{containing}\, c} \frac{1}{k + \text{rank}_L(c)}
$$

Read it as a loop: for each list $L$ that holds chunk $c$, add $1/(k + \text{its rank there})$. A list that does not hold $c$ adds nothing.

#### How much does k damp?

Find the rank $r$ at which a chunk placed $r$-th in **both** of two lists exactly ties a chunk placed 1st in **only one**:

$$
\frac{2}{k + r} = \frac{1}{k + 1} \;\Rightarrow\; 2(k+1) = k + r \;\Rightarrow\; r = k + 2
$$

Any shared rank smaller than $k+2$ beats the lone first place.

| $k$ | Tie rank | Meaning |
| --- | --- | --- |
| 0 | 2 | Only 1st in both lists beats a lone 1st |
| 10 | 12 | 11th or better in both beats it |
| 60 | 62 | 61st or better in both beats it |

The value $k = 60$ comes from the 2009 paper by Cormack, Clarke, and Büttcher that introduced RRF. It was set in a preliminary experiment. Treat it as a sensible default, not a law.

#### Worked example

The query is *"How do I fix error E-4012?"*

| ID | Chunk content |
| --- | --- |
| A | Error table row for `E-4012`, with its column headers. **This is the gold chunk** (it holds the correct evidence) |
| B | Error table row for `E-4021`, a look-alike code |
| C | General guide to sync errors |
| D | Release note that mentions `E-4012` |
| E | Page on retry settings |
| F | Network timeout questions |

**Step 1. Write each list with its ranks.** *Why:* rank is the only input. The scores are shown so you can watch them being ignored.

| Rank | BM25 (score) | Dense (cosine) |
| --- | --- | --- |
| 1 | A (14.2) | B (0.83) |
| 2 | C (6.1) | C (0.82) |
| 3 | B (5.8) | E (0.79) |
| 4 | D (3.0) | F (0.78) |

The dense list misses A entirely, the familiar exact-identifier blur.

**Step 2. Give every appearance $1/(60 + \text{rank})$.** *Why:* both retrievers now speak the same unit.

**Step 3. Add by chunk ID.** *Why:* this is where agreement gets rewarded.

**Step 4. Sort from high to low, breaking ties by ID.** *Why:* the same input must always give the same output.

| Fused position | ID | Calculation | Total |
| --- | --- | --- | --- |
| 1 | B | $1/63 + 1/61$ | 0.032266 |
| 2 | C | $1/62 + 1/62$ | 0.032258 |
| 3 | **A** | $1/61$ | 0.016393 |
| 4 | E | $1/63$ | 0.015873 |
| 5 | D | $1/64$ | 0.015625 |
| 6 | F | $1/64$ | 0.015625 |

```mermaid
flowchart LR
    L1["BM25 order: A, C, B, D"] --> S["Each appearance earns 1 / (60 + rank)"]
    L2["Dense order: B, C, E, F"] --> S
    S --> T["Add contributions by chunk ID"]
    T --> O["Fused order: B, C, A, E, D, F"]
```

#### Read the result honestly

- **A was 1st in BM25 and finished 3rd.** A first place in one list does not guarantee the lead.
- **The wrong chunk B leads.** Both retrievers returned it, and RRF cannot tell agreement on a right chunk from agreement on a wrong one.
- **B (ranks 1 and 3) edges out C (ranks 2 and 2).** The curve bends: the drop from rank 1 to 2 is slightly larger than from 2 to 3.

In Recall@1, BM25 alone scores 1 on this query and the fused list scores 0. In Recall@3, both score 1. Fusion has to earn its place on your per-query-type scoreboard.

#### Implementation

```python
def rrf(ranked_lists, k=60):
    totals = {}                                   # chunk ID -> running total
    for ranked in ranked_lists:                   # one list per retriever
        # enumerate(..., start=1) numbers the items 1, 2, 3, ...
        for rank, chunk_id in enumerate(ranked, start=1):
            # .get returns the total so far, or 0.0 for a new ID
            totals[chunk_id] = totals.get(chunk_id, 0.0) + 1.0 / (k + rank)
    # sort key: larger total first (hence the minus), then smaller ID
    return sorted(totals.items(), key=lambda item: (-item[1], item[0]))

bm25 = ["A", "C", "B", "D"]
dense = ["B", "C", "E", "F"]
for chunk_id, score in rrf([bm25, dense]):
    print(chunk_id, round(score, 6))
```

A `lambda` is a short unnamed function. Here it tells `sorted` what to compare. The function accepts only ordered IDs, so raw scores cannot slip in.

---

### Faded Example

Use $k = 10$. BM25 returns `P, Q, R`. Dense returns `S, Q, R`.

> [!question] Fill the missing steps
>
| ID | Calculation | Total |
| --- | --- | --- |
| P | $1/11$ | 0.0909 |
| S | $1/11$ | 0.0909 |
| Q | **(1)** | **(2)** |
| R | **(3)** | **(4)** |
>
> **(5)** Write the fused order.
>
> **(6)** Complete the line of code:  
> `totals[chunk_id] = ______`

> [!check]- Answer & Why  
> **(1)** $1/12 + 1/12$ and **(2)** 0.1667. Q is 2nd in both lists, so it collects two contributions.
>
> **(3)** $1/13 + 1/13$ and **(4)** 0.1538. R is 3rd in both.
>
> **(5)** `Q, R, P, S`. R was never better than 3rd, yet it beats two first places because it has support from both lists. P and S tie, so the ID decides.
>
> **(6)** `totals.get(chunk_id, 0.0) + 1.0 / (k + rank)`. Writing only `1.0 / (k + rank)` would overwrite the earlier contribution, leaving each chunk with just its last list's points.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| One retriever wins by a huge margin | A's 14.2 against 6.1 is discarded, because rank 1 looks the same whatever the gap | Check the exact-identifier query slice separately |
| Two lists come from near-identical retrievers | The same opinion is counted twice | Add a list only if it finds things the others miss |
| The two indexes use different chunk IDs | Nothing ever sums, and no error is raised | Use one stable ID in both. With $k=60$, a shared chunk can exceed $1/61$, while an unshared one cannot |
| One ID repeats within a list (for example, two children mapped to one parent) | That chunk collects extra points | Keep only its best rank before fusing |
| The corpus holds no answer | The top chunk still gets an ordinary-looking score | Never use the RRF score as your signal to abstain (decline to answer) |

#### Permissions

RRF knows nothing about tenants or access-control lists. Each retriever must enforce both **before** it hands over its ranks. Filtering after you take the fused top results can leave too few chunks, or none. It also lets restricted documents occupy ranks and so shift the scores of permitted ones. If restricted text reaches a later stage, removing it from the display afterwards does not undo the exposure.

#### Locating a failure

Record each chunk's rank in every list and in the fused list in your per-stage trace. Then follow the gold evidence.

| What the trace shows | Likely failing stage |
| --- | --- |
| No chunk keeps the evidence intact (for example, a table value cut from its header) | Chunking |
| An intact gold chunk exists but appears in neither list | Retrieval recall |
| Gold is in a list but too low after fusion to be used | Ranking |
| Gold reaches the prompt but the answer is wrong or unsupported | Generation |

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Unassisted Problem
>
> 1. With $k = 60$, fuse BM25 = `M, N, P, Q` and dense = `R, P, N, M`. Give the order.
> 2. With $k = 20$ and two lists, what shared rank ties a lone first place?
> 3. From a blank file, write `rrf(ranked_lists, k)`.

> [!check]- Answer & Why  
> **1.** `M, N, P, R, Q`
>
| ID | Calculation | Total |
| --- | --- | --- |
| M | $1/61 + 1/64$ | 0.032018 |
| N | $1/62 + 1/63$ | 0.032002 |
| P | $1/63 + 1/62$ | 0.032002 |
| R | $1/61$ | 0.016393 |
| Q | $1/64$ | 0.015625 |
>
> N and P hold the same two ranks in swapped lists, so they tie and the ID decides. R is 1st in dense but has only one contribution.
>
> **2.** Rank 22, since $r = k + 2$. Check: $2/42 = 1/21$.
>
> **3.** Your function needs these five things: an empty dictionary, a loop over lists, ranks starting at **1**, addition onto the previous total, and a sort by descending total with an ID tie-break. Starting ranks at 0 silently changes $k$ by one, and with $k=0$ it divides by zero.

> [!question] Transfer: a third retriever  
> Your hybrid uses BM25 = `A, X, Y` and dense = `X, Y, Z`, keeps the top 3, and uses $k=60$. A is the gold chunk for an exact product code. A teammate adds a second, very similar embedding model, which also returns `X, Y, Z`.
>
> 1. What happens to A?
> 2. Which stage has failed?
> 3. The teammate proposes multiplying all the new model's cosine scores by 10 to "give it more weight". What changes?

> [!check]- Answer & Why  
> **1.** A drops out of the top 3.
>
| Setup | Fused order |
| --- | --- |
| One dense list | X, Y, **A**, Z |
| Two similar dense lists | X, Y, Z, **A** |
>
> With the copy, Z collects $2/63 \approx 0.0317$, well above A's $1/61 \approx 0.0164$. The new list brought no new chunks, only a repeated opinion.
>
> **2.** Ranking. A was retrieved, so this is not a recall failure. It was ordered too low to survive. Remove the redundant list and measure Recall@3 again on the exact-identifier slice. Changing only $k$ cannot put A above X, because X has a 1st place of its own plus further contributions.
>
> **3.** Nothing changes. Multiplying every score by 10 leaves the order within that list the same, and RRF reads only the order.

---

### Retention Anchors

**Decision triggers**

- Several ranked lists with incompatible scores: reach for RRF.
- A correct chunk that one retriever ranked 1st sits low after fusion: inspect which competitors appear in multiple lists.
- Before adding a list or changing $k$: change one thing and compare Recall@k by query type.

**Invariants**

- Input is ordered chunk IDs. Ranks start at 1.
- Each appearance earns $1/(k + \text{rank})$, and absence earns 0.
- A larger $k$ flattens the advantage of top ranks, so appearing in several lists matters more.
- Permission filtering happens before ranks are assigned.

**Error traps**

| Trap | Correction |
| --- | --- |
| "RRF blends BM25 and cosine scores" | It reads each list's order and never the scores |
| "A 1st place is sure to lead" | Chunks supported by several lists can pass it |
| "Fusion always beats the best single retriever" | It can push a correct exact-ID hit down |
| "Dense retrieval makes BM25 unnecessary" | In the worked example, only BM25 found the gold chunk |
| "A high RRF score means relevant" | It means well placed in the lists, nothing more |
