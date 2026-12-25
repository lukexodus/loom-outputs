## Choosing the Abstention Threshold

### Advance Organizer

You already have a pipeline that retrieves, reranks, generates with citations, and can abstain. This unit settles **when** it should abstain before generating.

- **Retrieve-then-rerank:** a fast first stage picks candidates and a cross-encoder reorders them, so the reranker can never recover evidence the first stage missed.
- **Abstention:** when the evidence is insufficient, the correct output is a refusal, not a guess.

The problem is turning "insufficient" into a rule a program can run. A **threshold** $t$ is a cutoff number: if a query's score is at least $t$, the system answers, and otherwise it abstains.

> [!question] Entry Prediction  
> Two queries reach your pipeline. The reranker scores the best chunk for each.
>
| Query | Best chunk says | Score |
| --- | --- | --- |
| "How long is the X200 pump warranty?" | The X200 warranty length | 0.62 |
| "What is the reset delay for error E-4012?" | The reset delay for error **E-4021** | 0.91 |
>
> Is there a single value of $t$ that answers the first and refuses the second? Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **No.** Answering the warranty query needs $t \le 0.62$. Refusing E-4012 needs $t > 0.91$. No number satisfies both. The higher-scoring chunk is about a look-alike identifier and does not contain the answer.

### Concrete-to-Abstract Model

#### The signal

An **evidence-sufficiency signal** is a number computed for each query that you use to guess whether the context holds enough to answer. It is a stand-in: it does not read the evidence the way a careful person would.

This unit uses the **top reranker score**, because the reranker reads the query and chunk together. Other scores you already know are poor choices:

| Candidate signal | Why it misleads as a fixed cutoff |
| --- | --- |
| Raw BM25 score | It is a sum over query terms, so its scale changes from query to query. |
| Min-max normalized score | The top chunk always becomes 1.0, even if every chunk is useless. |
| Rank fusion (RRF) score | It depends only on ranks. With $k = 60$, a chunk ranked first in both lists gets $2/61 \approx 0.033$ whether or not it answers anything. |

This is the same trap you met when BM25 and cosine scores could not simply be added: a score's size has no universal meaning.

#### Where the gate sits

```mermaid
flowchart TD
    Q["Query plus verified user"] --> F["Retrieve only authorized chunks"]
    F --> R["Rerank each query-chunk pair"]
    R --> S["Signal s = top reranker score"]
    S --> G{"Is s at least t?"}
    G -- No --> A["Abstain with a neutral message"]
    G -- Yes --> M["Generate with citations"]
    M --> C["Claim support checks: answer, partial answer, or abstain"]
```

If no authorized chunk comes back, there is no score, and the system abstains.

#### The two ways to be wrong

|  | Context holds the answer | Context does not hold the answer |
| --- | --- | --- |
| **System answers** ($s \ge t$) | Intended behavior | **False answer (FA)** |
| **System abstains** ($s < t$) | **False refusal (FR)** | Intended behavior |

Raising $t$ can only remove false answers and add false refusals. Lowering it does the reverse. You choose between them by giving each error a **cost**:

$$
\text{cost}(t) = C_{FA} \times FA(t) + C_{FR} \times FR(t)
$$

Here $FA(t)$ and $FR(t)$ are counts of each error at threshold $t$. The costs $C_{FA}$ and $C_{FR}$ come from what the errors do to people, not from the model. A wrong dosage is far worse than "I can't answer that." A search helper that refuses constantly may simply go unused.

**Invariant:** the threshold is chosen on one set of labeled queries, measured on a different set, and computed only from chunks the user is allowed to read.

### Worked → Faded Practice + Misconception Repair

#### Step 1: Label each query

Label a query **answerable** if the context your pipeline would send to the model contains the answer. Check this against the gold evidence span.

*Why label the context, not the whole corpus?* The gate decides about what the model will actually see. If the answer exists in a permitted document but retrieval lost it, label the query unanswerable here **and** log a retrieval failure to fix.

#### Step 2: Split before looking at results

A **tune and test query split** divides the labeled queries into two groups:

- **Tuning queries** are used to choose $t$.
- **Test queries** are held out (set aside and not consulted) until $t$ is fixed.

*Why?* You pick $t$ to fit the tuning queries, so their cost tends to look better than what new queries will get. Put both answerable and unanswerable queries in each group, and keep rewordings of one question in the same group.

#### Step 3: Sweep the threshold

To **sweep** is to try each useful value of $t$ and count the errors. Here are ten tuning queries, with illustrative scores.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 200" role="img" aria-label="Answerable and unanswerable tuning scores overlap; a threshold line at 0.70 leaves one unanswerable query on the answer side and two answerable queries on the abstain side." font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Tuning scores on a number line (svg_diagram)</title>  
<text x="340" y="16" text-anchor="middle" font-size="13">Tuning scores (svg_diagram)</text>  
<text x="10" y="64">● answerable</text>  
<text x="10" y="114">□ unanswerable</text>  
<g><circle cx="286" cy="60" r="6" /><circle cx="412" cy="60" r="6" /><circle cx="484" cy="60" r="6" /><circle cx="526" cy="60" r="6" /><circle cx="568" cy="60" r="6" /><circle cx="610" cy="60" r="6" /></g>  
<g text-anchor="middle"><text x="286" y="46">.41</text><text x="412" y="46">.62</text><text x="484" y="46">.74</text><text x="526" y="46">.81</text><text x="568" y="46">.88</text><text x="610" y="46">.95</text></g>  
<g fill="none" stroke="currentColor" stroke-width="2"><rect x="172" y="104" width="12" height="12" /><rect x="316" y="104" width="12" height="12" /><rect x="430" y="104" width="12" height="12" /><rect x="580" y="104" width="12" height="12" /></g>  
<g text-anchor="middle"><text x="178" y="134">.23</text><text x="322" y="134">.47</text><text x="436" y="134">.66</text><text x="586" y="134">.91</text><text x="586" y="94">E-4012</text></g>  
<line x1="460" y1="26" x2="460" y2="172" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="40" y1="148" x2="640" y2="148" stroke="currentColor" />  
<g text-anchor="middle"><text x="40" y="164">0</text><text x="340" y="164">0.5</text><text x="640" y="164">1.0</text><text x="460" y="188">t = 0.70</text></g>  
<text x="410" y="188" text-anchor="end">← abstain</text>  
<text x="510" y="188">answer →</text>  
</svg>

The counts change only when $t$ crosses a score, so one trial value per gap is enough. Include one value below all scores (answer everything) and one above all (refuse everything).

Suppose this is a policy helpdesk where a false answer costs 2 and a false refusal costs 1.

| Trial $t$ | FA | FR | Cost $= 2 \times FA + FR$ |
| --- | --- | --- | --- |
| 0.22 | 4 | 0 | 8 |
| 0.32 | 3 | 0 | 6 |
| 0.44 | 3 | 1 | 7 |
| 0.55 | 2 | 1 | 5 |
| 0.64 | 2 | 2 | 6 |
| **0.70** | **1** | **2** | **4** |
| 0.78 | 1 | 3 | 5 |
| 0.85 | 1 | 4 | 6 |
| 0.90 | 1 | 5 | 7 |
| 0.93 | 0 | 5 | 5 |
| 0.96 | 0 | 6 | 6 |

#### Step 4: Pick the operating point

The **operating point** is the threshold you deploy, together with the errors it produces. Here it is $t = 0.70$: one false answer, two false refusals, cost 4, or $4/10 = 0.4$ per query.

*Why check every row?* The cost rises and falls more than once, so stopping at the first increase would give the wrong answer. *Why 0.70?* Any value above 0.66 and up to 0.74 gives the same tuning counts, and the middle leaves room on both sides.

#### Step 5: Confirm on test queries

Freeze $t = 0.70$ and score the held-out queries once.

| Test group | Scores | Errors at 0.70 |
| --- | --- | --- |
| Answerable (6) | .93, .90, .86, .76, .71, .58 | 1 FR (.58) |
| Unanswerable (4) | .79, .72, .52, .35 | 2 FA (.79, .72) |

The cost is $2 \times 2 + 1 = 5$, or $0.5$ per query. This is worse than the tuning value of 0.4, and **0.5 is the number to report**.

Compare it with the two trivial systems on the same test queries. Answering everything costs $8/10 = 0.8$, and refusing everything costs $6/10 = 0.6$. The gate helps, but only modestly. With ten queries, one extra false answer moves the average by 0.2, so a real decision needs many more.

#### The same procedure in code

Each query is a dictionary such as `{"score": 0.62, "answerable": True}`.

```python
def count_errors(queries, t):
    fa = 0
    fr = 0
    for q in queries:
        answers = q["score"] >= t
        if answers and not q["answerable"]:
            fa += 1
        if not answers and q["answerable"]:
            fr += 1
    return fa, fr

def pick_threshold(tune, cost_fa, cost_fr):
    scores = []
    for q in tune:
        scores.append(q["score"])
    scores.sort()
    trials = [scores[0] - 0.01]               # answer everything
    for i in range(len(scores) - 1):
        trials.append((scores[i] + scores[i + 1]) / 2)
    trials.append(scores[-1] + 0.01)          # refuse everything
    best_t, best_cost = None, None
    for t in trials:                          # lowest to highest
        fa, fr = count_errors(tune, t)
        cost = cost_fa * fa + cost_fr * fr
        if best_cost is None or cost <= best_cost:  # tie: keep higher t
            best_t, best_cost = t, cost
    return best_t, best_cost
```

#### Faded step: your turn

> [!question] A safety manual  
> Use the same ten tuning queries, but now $C_{FA} = 5$ and $C_{FR} = 1$. Reuse the FA and FR columns above.
>
> 1. Which $t$ has the lowest cost?
> 2. How many of the six answerable tuning queries still get answered?
> 3. What does this tell you about the signal?

> [!check]- Answer & Why
>
> 1. $t = 0.93$, with cost $5 \times 0 + 5 = 5$. The next best is 0.96 at cost 6, while 0.70 now costs 7.
> 2. Only **one** (score 0.95).
> 3. The unanswerable query at 0.91 forces the cutoff above almost every good query. The system is close to refusing everything. A better threshold cannot fix this; you need a signal that separates the two groups better, or an extra check for identifiers.

#### Misconception repair: "A score above a fixed number means the answer is present"

The tuning data contradicts this in both directions. An unanswerable query scored 0.91, and an answerable one scored 0.41.

A reranker score estimates how **relevant** a chunk looks to a query. Relevant is not the same as **sufficient**. A chunk can discuss the right product but omit the number asked for, describe a look-alike code, or hold a table row severed from its header.

A threshold also belongs to the setup that produced its scores. Changing the reranker, chunking, or corpus can shift them, so sweep again and test again.

#### When the gate errs, look upstream

| What you see in the trace | What to repair |
| --- | --- |
| Gold evidence never entered the candidates | First-stage retrieval. For exact IDs, check the BM25 side and its tokenizer; dense search does not replace it. |
| Gold was a candidate but missed the final context | Reranking, cutoff, or packing. |
| The retrieved chunk lost its header or was cut apart | Structural chunking; fixed-size splitting is not a safe default. |
| Context was sufficient, score was below $t$ | The signal or threshold. |
| Context was sufficient and passed, but the answer was wrong | Generation. |

**Permissions come first.** Suppose the only answer sits in another tenant's document. For this user, the query is unanswerable. Filter before reranking so that restricted text never produces the signal. Filtering after top-k can lose permitted results and lets restricted text reach later stages. The refusal message should not hint that a hidden document exists.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A teammate proposes: "Abstain when the top RRF score is below 0.03. A high score means the answer is there." With $k = 60$, explain what goes wrong.

> [!check]- Answer & Why  
> RRF adds $1/(k + \text{rank})$ across lists. A chunk ranked first by both BM25 and dense search gets $2/61 \approx 0.033$, which passes 0.03. Some chunk is always ranked first, even when the corpus has no answer. The score reports **agreement about ordering**, not whether the text contains the answer.

> [!question] Apply it to a new system  
> An HR assistant uses a different reranker whose scores can be negative. A false answer costs 4 and a false refusal costs 1.
>
| Set | Answerable scores | Unanswerable scores |
| --- | --- | --- |
| Tune | 6.1, 3.4, 1.2, −0.5 | 2.0, −1.8, −3.0 |
| Test | 5.5, 4.0, 2.2 | 3.0, 0.4, −2.0 |
>
> 1. Choose $t$ from the tuning set.
> 2. Compute the test cost.
> 3. A teammate then lowers $t$ to 2.1 and reports the improved test cost. What is wrong with that?

> [!check]- Answer & Why
>
> 1. A trial value of $t = 2.7$ (between 2.0 and 3.4) gives 0 FA and 2 FR, so the cost is **2**. This is the lowest of all the gaps. The earlier 0.70 is meaningless here because the score scale is different.
> 2. The score 3.0 is a false answer and 2.2 is a false refusal, so the cost is $4 + 1 = 5$, or about 0.83 per query. Refusing all six would cost only 3, so this gate has **not** shown that it helps.
> 3. The new value was chosen by looking at test results, so the test set has become a tuning set. The improved cost of 4 no longer estimates performance on unseen queries. Report 5, improve the signal or collect more tuning queries, and confirm on fresh test queries.

### Retention Anchors

**Core primitives**

- **Evidence-sufficiency signal:** a per-query number that stands in for "is there enough to answer?"
- **False answer / false refusal:** answering without sufficient context / abstaining despite having it.
- **Tune and test split:** choose on one set, measure on the other.

**Causal edges**

- Higher $t$ → the same or fewer false answers, and the same or more false refusals.
- Higher $C_{FA}$ relative to $C_{FR}$ → the chosen $t$ stays put or moves up.
- Overlapping scores → no threshold removes both errors.
- Choosing $t$ to fit a set → that set's cost is an optimistic estimate.

**Boundary conditions**

- A threshold cannot recover evidence lost before the recall ceiling.
- A top score does not show that **every** part of a multi-part question is supported, so keep the claim-level checks.
- Re-tune after changing the reranker, chunking, or corpus.
- Compute the signal only from authorized chunks.
