## Is the Gain Real? Noise in Small Eval Sets

### Advance Organizer

You can build a hybrid pipeline and locate the stage where one query fails. Now you change something, rerun your eval set, and the score moves. This unit asks whether that movement means anything.

Two refreshers:

- **Eval set:** labeled queries with gold evidence, tagged by query type (slices) and split into tuning and test portions.
- **MRR and NDCG:** order-sensitive scores. MRR averages $1/\text{rank}$ of the first hit, and NDCG compares your discounted gain with the ideal ordering's.

The problem is that an eval set is a small handful of the queries your system could receive. A different handful would give a different score.

> [!question] Entry Prediction  
> On 50 test queries, system A puts gold evidence in its top 5 for 31 of them. System B does so for 32. A teammate says, "B is two points better. Ship it."
>
> Commit to two answers. Is B better? How many queries could have changed between hit and miss?

> [!check]- Answer & Why  
> **You cannot tell yet.** Two percentage points (62% to 64%) on 50 queries is a net change of **one query**.
>
> The number of queries that changed could be anywhere from **1 to 37**. B might fix one query and break none. It might also fix 19 (every query A missed) and break 18. Both give the same two averages, but they describe very different systems.

### Concrete-to-Abstract Model

#### Compare query by query

Here are five queries, scored by reciprocal rank (RR), which is $1/\text{rank}$ of the first gold chunk, or 0 if it was not retrieved.

| Query | Type | A: rank → RR | B: rank → RR | Difference B − A |
| --- | --- | --- | --- | --- |
| 1 | paraphrase | 2 → 0.50 | 1 → 1.00 | +0.50 |
| 2 | exact ID | 1 → 1.00 | 3 → 0.33 | **−0.67** |
| 3 | general | 1 → 1.00 | 1 → 1.00 | 0 |
| 4 | paraphrase | missed → 0 | 2 → 0.50 | +0.50 |
| 5 | table | 4 → 0.25 | 4 → 0.25 | 0 |

This is a **paired per-query comparison**: both systems answer the same query, and you subtract within that row. The average difference is

$$
\bar d = \frac{1}{n}\sum_{i=1}^{n}(b_i - a_i) = \frac{0.33}{5} \approx +0.067
$$

That equals MRR of B (0.62) minus MRR of A (0.55). Pairing does not change the observed gain. It shows **where the gain came from**, including that query 2 got worse.

#### Redraw the eval set

Suppose your five queries had been a different draw of similar traffic. You cannot collect thousands of new eval sets, but you can imitate doing so. Pick five rows at random from your table, **putting each row back after picking it**, so a row can appear twice or not at all. This is called drawing *with replacement*.

| Redrawn set (row numbers) | Differences | Mean gain |
| --- | --- | --- |
| 2, 2, 5, 3, 1 | −0.67, −0.67, 0, 0, +0.50 | **−0.17** |
| 1, 4, 4, 3, 5 | +0.50, +0.50, +0.50, 0, 0 | **+0.30** |

The same two systems with the same results can show a loss or a large gain, depending on which queries are counted.

**Resampling queries to see the spread** means repeating this thousands of times and looking at the range of gains. The standard name is *bootstrap resampling*.

```mermaid
flowchart TD
    A["Same queries, gold labels, corpus, k"] --> B["Run system A"]
    A --> C["Run system B"]
    B --> D["One difference per query: b minus a"]
    C --> D
    D --> E["Draw n differences with replacement"]
    E --> F["Record their mean"]
    F -->|"repeat 10,000 times"| E
    F --> G["Sort the means and keep the middle 95%"]
    D --> H["List the queries with negative difference"]
```

**Invariant:** one draw is one *query*, and it carries both systems' results with it. Some queries are hard for everyone. Drawing A's and B's results separately would mix that difficulty into the comparison as extra noise.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the 31 versus 32 case

This is constructed data. System A is BM25 plus an older dense encoder, merged with Reciprocal Rank Fusion (RRF). System B is a newer dense encoder **alone**, proposed on the theory that a strong enough encoder makes BM25 unnecessary.

The script uses only the standard library. Each slice is written as four counts so the file is self-contained. With real runs, you would load per-query results from JSON.

```python
import random

# slice: (both hit, only A hits, only B hits, both miss)
COUNTS = {
    "exact_id":   (4, 5, 0, 1),
    "paraphrase": (10, 1, 6, 3),
    "table":      (4, 1, 2, 3),
    "general":    (5, 1, 1, 3),
}
PATTERNS = [(1, 1), (1, 0), (0, 1), (0, 0)]   # (A hit, B hit)

rows = []
for name, counts in COUNTS.items():
    for (a, b), n in zip(PATTERNS, counts):
        for _ in range(n):
            rows.append({"id": f"q{len(rows)+1:02d}", "slice": name, "a": a, "b": b})

def mean(xs):
    return sum(xs) / len(xs)

def resample_means(diffs, trials=10_000, seed=7):
    rng = random.Random(seed)                  # fixed seed: repeatable output
    n = len(diffs)
    out = []
    for _ in range(trials):
        picks = [rng.randrange(n) for _ in range(n)]   # with replacement
        out.append(mean([diffs[i] for i in picks]))
    return sorted(out)

diffs = [r["b"] - r["a"] for r in rows]        # paired: +1, 0, or -1
means = resample_means(diffs)

print(f"A {mean([r['a'] for r in rows]):.2f}  B {mean([r['b'] for r in rows]):.2f}  gain {mean(diffs):+.2f}")
print(f"better {diffs.count(1)}  worse {diffs.count(-1)}  same {diffs.count(0)}")
print(f"middle 95% of resampled gains: {means[250]:+.2f} to {means[9749]:+.2f}")
print(f"resamples with no gain: {sum(m <= 0 for m in means)/len(means):.0%}")
for name in COUNTS:
    group = [r for r in rows if r["slice"] == name]
    lost = [r["id"] for r in group if r["b"] < r["a"]]
    print(f"{name:<11} A {sum(r['a'] for r in group):>2}/{len(group)}  "
          f"B {sum(r['b'] for r in group):>2}/{len(group)}  worse: {lost}")
```

Output:

```text
A 0.62  B 0.64  gain +0.02
better 9  worse 8  same 33
middle 95% of resampled gains: -0.14 to +0.18
resamples with no gain: 46%
exact_id    A  9/10  B  4/10  worse: ['q05', 'q06', 'q07', 'q08', 'q09']
paraphrase  A 11/20  B 16/20  worse: ['q21']
table       A  5/10  B  6/10  worse: ['q35']
general     A  6/10  B  6/10  worse: ['q46']
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="100%" role="img" aria-label="Histogram of resampled gains (svg_diagram)" fill="currentColor" font-size="12">  
<title>Resampled gains, B minus A (svg_diagram)</title>  
<rect x="51" y="209" width="14" height="1" opacity="0.25" /><rect x="87" y="208.3" width="14" height="1.7" opacity="0.25" /><rect x="105" y="208" width="14" height="2" opacity="0.25" /><rect x="123" y="204.8" width="14" height="5.2" opacity="0.25" /><rect x="141" y="201.6" width="14" height="8.4" opacity="0.25" /><rect x="159" y="195.7" width="14" height="14.3" opacity="0.25" />  
<rect x="177" y="182.5" width="14" height="27.5" opacity="0.65" /><rect x="195" y="168.9" width="14" height="41.1" opacity="0.65" /><rect x="213" y="153.7" width="14" height="56.3" opacity="0.65" /><rect x="231" y="128.3" width="14" height="81.7" opacity="0.65" /><rect x="249" y="106.9" width="14" height="103.1" opacity="0.65" /><rect x="267" y="77.9" width="14" height="132.1" opacity="0.65" /><rect x="285" y="68.3" width="14" height="141.7" opacity="0.65" /><rect x="303" y="56.5" width="14" height="153.5" opacity="0.65" /><rect x="321" y="45" width="14" height="165" opacity="0.65" /><rect x="339" y="61" width="14" height="149" opacity="0.65" /><rect x="357" y="65.9" width="14" height="144.1" opacity="0.65" /><rect x="375" y="87.1" width="14" height="122.9" opacity="0.65" /><rect x="393" y="113.1" width="14" height="96.9" opacity="0.65" /><rect x="411" y="129.1" width="14" height="80.9" opacity="0.65" /><rect x="429" y="151.3" width="14" height="58.7" opacity="0.65" /><rect x="447" y="170.7" width="14" height="39.3" opacity="0.65" /><rect x="465" y="184.6" width="14" height="25.4" opacity="0.65" />  
<rect x="483" y="193" width="14" height="17" opacity="0.25" /><rect x="501" y="200.9" width="14" height="9.1" opacity="0.25" /><rect x="519" y="205.8" width="14" height="4.2" opacity="0.25" /><rect x="537" y="208.3" width="14" height="1.7" opacity="0.25" /><rect x="555" y="208.7" width="14" height="1.3" opacity="0.25" /><rect x="573" y="209" width="14" height="1" opacity="0.25" /><rect x="609" y="209" width="14" height="1" opacity="0.25" />  
<line x1="30" y1="210" x2="625" y2="210" stroke="currentColor" />  
<text x="130" y="226" text-anchor="middle">-20</text><text x="220" y="226" text-anchor="middle">-10</text><text x="310" y="226" text-anchor="middle">0</text><text x="400" y="226" text-anchor="middle">+10</text><text x="490" y="226" text-anchor="middle">+20</text><text x="580" y="226" text-anchor="middle">+30</text>  
<line x1="310" y1="22" x2="310" y2="210" stroke="currentColor" stroke-width="2" />  
<line x1="328" y1="22" x2="328" y2="210" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<text x="304" y="18" text-anchor="end">no gain (0)</text><text x="334" y="18">observed (+2)</text>  
<path d="M177 234 v8 H479 v-8" fill="none" stroke="currentColor" />  
<text x="328" y="258" text-anchor="middle">middle 95%: −14 to +18 percentage points</text>  
</svg>

The figure shows the 10,000 resampled gains from this run, in percentage points.

#### Why each step matters

1. **Subtract per query.** This exposes 9 improvements and 8 losses hiding behind a net of +1.
2. **Resample the differences.** The middle 95% runs from −14 to +18 points. The observed +2 is small compared with that spread.
3. **Count resamples with no gain.** In 46% of redrawn sets, B does not beat A. This is *not* "a 46% probability that B is worse". It describes how easily the gain disappears when the query mix is reshuffled. The 95% cut is a convention, not a law.
4. **Break down by slice and list the losses.** This finds what the average concealed. **Regressions hidden by averages** are queries or slices that got worse while the overall number held or rose. Here, exact-ID hits fell from 9 to 4.

Then read the failed queries. Suppose q05 asks about error `E-4012`, and B's top 5 holds chunks about `E-4021` and similar codes. That is look-alike identifier confusion. The paraphrase gain may be real and worth keeping, but replacing BM25 came with a concentrated loss.

#### Misconception repair

**"A two-point gain on 50 queries proves B is better."** It is one net query, and redrawing the set erases it nearly half the time.

**The opposite mistake: "So the systems are the same."** A wide range means this set cannot settle the average. The systems clearly behave differently, since 17 queries changed outcome.

More queries narrow the spread. Quadrupling the set roughly halves the width. With 200 queries in the same proportions, the range for this script is about −6 to +10 points, which still includes zero.

#### Faded step 1: a very clean change

Now B fixes exactly one query and breaks none: `diffs = [1] + [0]*49`.

> [!question] Complete the reasoning  
> The gain is again +2 points. What is the chance that a redrawn set of 50 never picks the fixed query? Can any resample show B as worse? Does this prove B is better?

> [!check]- Answer & Why  
> Each draw misses that query with chance $49/50$, so all 50 draws miss it with chance $(49/50)^{50} \approx 0.36$. The script gives a range of 0.00 to +0.06.
>
> No resample can be negative, because there is no losing query to draw. That is **not** proof. All the evidence is one query. Resampling can only reshuffle what you observed, so it cannot reveal a kind of failure your set never sampled. With very few changed queries, report the count ("1 better, 0 worse") and do not lean on the range.
>
> Compare 9 better and 0 worse: the chance of no gain is $(41/50)^{50}$, below 0.01%, and the range is about +8 to +30 points. That is much stronger evidence.

#### Faded step 2: diagnose a hidden loss

For q05 you collect these results. Candidate depth is 50.

| Probe | Gold chunk result |
| --- | --- |
| New encoder, approximate (ANN) index | not in top 50 |
| New encoder, exact search | rank 64 |
| BM25 alone | rank 1 |

> [!question] Name the verdict  
> Is the cause the ANN index, the reranker, or recall by the new encoder? What would you run next?

> [!check]- Answer & Why  
> It is a **recall failure from the encoder's representation**. Exact search still places the gold chunk beyond depth 50, so removing ANN error would not rescue it. The reranker never receives the chunk, so it cannot be at fault.
>
> Next, run **new encoder + BM25 with RRF** and compare it query by query with both A and B. Moving from A to B changed two things (encoder and BM25 removal). This run separates them.

### Exit Check (Production & Transfer)

> [!question] Explain the mechanism  
> Why must each draw keep a query's A result and B result together?

> [!check]- Answer & Why  
> The question is how much the *difference* varies with the choice of queries. Both systems face the same query, so its difficulty is shared. A hard query that both miss contributes a difference of 0. Drawing the two sides separately would compare A on one mix of queries with B on another, adding variation that the real experiment never had.

> [!question] Apply it to a new case  
> You change only the chunker. Gold evidence is marked as spans in the source documents. On 100 queries, hit@5 rises from 70 to 74, with 8 better and 4 worse. The middle 95% of resampled gains is −0.03 to +0.11. A 12-query table slice falls from 10 hits to 6.
>
> What do you conclude, and what do you inspect?

> [!check]- Answer & Why  
> **Overall:** the range includes zero, so this set does not establish an average gain.
>
> **Slices:** all 4 losses are table queries. The other 88 queries went from 60 to 68 hits. A flat-looking summary combines a possible gain on most queries with a concentrated loss on tables.
>
> **Inspect:** for each of the four queries, check whether one chunk still holds the gold value together with its column headers. Then find the first stage where the evidence disappears. Severed headers are the leading suspect because only the chunker changed, but the trace must confirm it. A likely experiment is the new chunker for prose with header-repeating table chunking for tables, again compared query by query.
>
> Gold spans matter here: chunk IDs change with the chunker, while source spans let you score both systems against the same target.

### Retention Anchors

**Core primitives**

- **Paired difference:** new score minus old score on the same query. It works for hit/miss, reciprocal rank, NDCG, or a per-query faithfulness label.
- **Resample:** draw $n$ queries with replacement, average their differences, and repeat thousands of times.
- **Loss list:** every query with a negative difference, grouped by slice.

**Causal edges**

- Small set → each query carries much weight → the average swings with the query mix.
- Gains in one slice can cancel losses in another → the average hides both.
- More representative queries → narrower spread.

**Boundary conditions**

- Resampling does not fix an unrepresentative set, wrong labels, or tuning on the test queries.
- Picking the best of many configurations on one set flatters the winner. Confirm it on untouched test queries.
- Generated answers can vary between runs of the *same* system. Resampling queries does not measure that, so run A against itself to see it.
- **Do not average away permission leaks.** One restricted chunk reaching a reranker, prompt, log, or answer is a failure whatever the hit rate did. Zero leaks on your probe queries also does not prove that none exist.

**One sentence to keep:** report the gain, its resampled range, and the queries that got worse.
