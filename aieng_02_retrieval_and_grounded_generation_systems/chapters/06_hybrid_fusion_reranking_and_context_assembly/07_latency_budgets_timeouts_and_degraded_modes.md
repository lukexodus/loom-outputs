## Latency Budgets, Timeouts, and Degraded Modes

### Advance Organizer

You have built the parts of a hybrid pipeline: two searches, rank fusion, a reranker, and a generator. Each part takes time, and on some requests one of them takes far too long. This unit answers two questions:

1. **How much time may each part use?**
2. **When a part runs out of time, do you carry on without it, or stop?**

Three refreshers:

- **Counting cost:** p95 latency is the time that 95% of requests finish within.
- **Services and copies:** a service you call can be slow or down, and a cached copy of its data can be out of date.
- **Retrieve-then-rerank:** the reranker can only reorder the candidates the first stage found.

Terms used below:

| Term | Plain meaning |
| --- | --- |
| **ms** | millisecond, one thousandth of a second |
| **Stage** | one step of the pipeline |
| **Serial** | stages run one after another, each waiting for the previous one |
| **Parallel** | stages start together and run side by side |
| **Arm** | one of the two parallel searches (BM25 or dense) |
| **Latency budget** | the total time a response is allowed to take |
| **Per-stage budget (cap)** | the share of that total given to one stage |
| **Timeout** | the moment you stop waiting for a stage |
| **Fallback** | what you do instead when that happens |
| **Degraded mode** | a response produced by way of a fallback |

---

> [!question] Entry Prediction  
> The dense arm takes 100 ms and the BM25 arm takes 80 ms. They run in parallel. A 250 ms reranker runs after both.
>
> 1. How long do the searches plus reranking take?
> 2. The permission check is hanging. A teammate says, "Skip it so we stay on time." Do you agree?
>
> Write down both answers before reading on.

> [!check]- Answer & Why
>
> 1. **350 ms**, not 430 ms. The two arms overlap in time, so together they cost as long as the slower one (100 ms). The reranker then adds 250 ms.
> 2. **No.** The reranker improves the order of results. The permission check decides what the user is allowed to see. Skipping the first lowers quality; skipping the second can expose another customer's document.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one slow afternoon

A software company runs a help assistant for many tenants. A user asks, "What does error E-4071 mean?" The answer must arrive within 3000 ms.

The pipeline runs these steps:

1. Search two ways at once. The dense arm encodes the query and then searches the ANN index. The BM25 arm looks up matching terms.
2. Fuse the two ranked lists.
3. Check permissions, so that only chunks this user may read go further.
4. Rerank.
5. Build the prompt and generate an answer.
6. Run a **support check**: a step that verifies each claim in the answer is backed by a retrieved chunk.

This unit assumes the answer is sent only after it is complete and checked.

#### Representational: what parallel looks like on a clock

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" font-family="sans-serif" font-size="12">  
<title>Parallel versus one-after-another search timing (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="230" fill="`#ffffff`" />  
<text x="10" y="18" fill="`#111111`" font-weight="bold">Search timing (svg_diagram)</text>  
<text x="10" y="55" fill="`#111111`">Dense arm</text>  
<rect x="120" y="40" width="107" height="22" fill="`#9ec5fe`" />  
<text x="128" y="55" fill="`#111111`">encode 40</text>  
<rect x="227" y="40" width="160" height="22" fill="`#6ea8fe`" />  
<text x="235" y="55" fill="`#111111`">ANN 60</text>  
<text x="10" y="87" fill="`#111111`">BM25 arm</text>  
<rect x="120" y="72" width="213" height="22" fill="`#ffd8a8`" />  
<text x="128" y="87" fill="`#111111`">BM25 80</text>  
<line x1="387" y1="32" x2="387" y2="112" stroke="`#111111`" stroke-dasharray="4 3" />  
<text x="394" y="108" fill="`#111111`">parallel: done at 100 ms</text>  
<text x="10" y="135" fill="`#111111`" font-weight="bold">If run one after another instead</text>  
<text x="10" y="170" fill="`#111111`">One queue</text>  
<rect x="120" y="155" width="267" height="22" fill="`#6ea8fe`" />  
<text x="128" y="170" fill="`#111111`">dense 100</text>  
<rect x="387" y="155" width="213" height="22" fill="`#ffd8a8`" />  
<text x="395" y="170" fill="`#111111`">BM25 80</text>  
<text x="490" y="198" fill="`#111111`">done at 180 ms</text>  
<line x1="120" y1="210" x2="600" y2="210" stroke="`#111111`" />  
<text x="116" y="225" fill="`#111111`">0</text>  
<text x="375" y="225" fill="`#111111`">100</text>  
<text x="585" y="225" fill="`#111111`">180</text>  
</svg>

Inside the dense arm, encoding and ANN search are serial, because the search needs the query vector. So they add: $40 + 60 = 100$. The two arms are parallel, so you take the larger: $\max(100, 80) = 100$, where $\max$ means "the biggest of these".

#### Worked Example: build the budget

All numbers are invented for teaching. Real ones come from measuring your own stages.

| Step | Stage | Cap (ms) | How it combines |
| --- | --- | --- | --- |
| A | Dense arm (encode + ANN) | 100 | parallel with B |
| B | BM25 arm | 80 | parallel with A |
|  | **Search block** | **100** | larger of A and B |
| C | Fusion | 5 | serial |
| D | Permission check | 45 | serial |
| E | Reranker | 250 | serial |
| F | Prompt assembly | 10 | serial |
| G | Generation | 2000 | serial |
| H | Support check | 400 | serial |
|  | **Total of the longest route** | **2810** |  |
|  | Reserve (network, other unlisted work) | 190 | 3000 − 2810 |

**Step 1: draw what waits for what.** You cannot add or take a maximum until you know which stages overlap.

**Step 2: collapse each parallel block to its largest cap.** The pipeline waits for both arms, so the slower one sets the pace.

**Step 3: add the serial pieces.** $100+5+45+250+10+2000+400 = 2810$.

**Step 4: keep a reserve.** Time is also spent between stages. A plan that uses all 3000 ms on named stages has no room for it.

**Step 5: turn a time cap into a design setting.** Suppose the reranker needs 5 ms per query-chunk pair, scored one at a time. A 250 ms cap allows $250 / 5 = 50$ candidates. The latency budget therefore limits your candidate depth.

#### Faded Example: your turn

> [!question] Fill in the blanks  
> The total budget is 2000 ms. Dense arm: encode 50, then ANN 70. BM25: 90. Fusion 5, permission check 30, prompt assembly 5, generation 1300, support check 300, reserve 100.
>
> 1. Search block = ____ ms
> 2. Reranker cap = ____ ms
> 3. At 4 ms per pair, candidate depth = ____

> [!check]- Answer & Why
>
> 1. $\max(50+70,\ 90) = $ **120 ms**. Add within the dense arm, then take the larger arm.
> 2. $R = 2000 - 100 - (120+5+30+5+1300+300) = $ **140 ms**. The reranker gets what remains after the other stages and the reserve.
> 3. $140 / 4 = $ **35 candidates**. If recall tests show you need more, you must find time elsewhere or use a faster reranker.

#### Abstract: the invariant rules

1. **Serial times add. A parallel block takes the maximum.**
2. **Caps along the longest route, plus a reserve, must fit inside the total budget.**
3. **Every stage that can time out has a fallback chosen in advance.**
4. **A must-block stage guards something. If the stage does not finish and pass, that something is not sent.**

---

### First-Principles Mechanism & Misconceptions

#### Why caps work when percentiles do not add

It is tempting to add each stage's p95 and call the result the pipeline's p95. That is only a rough planning guess. Different requests are slow at different stages, so the p95 of a total must be **measured** on whole requests.

Caps give you something firmer. If you stop waiting at 250 ms, that stage cannot cost the request more than about 250 ms. Cap every slow stage and the total has a ceiling, apart from whatever you left uncapped.

A cap has a price. If you set it at the stage's p95, then about 5% of requests will hit it and take the fallback.

Parallel blocks raise that share. Cap each of two arms at its own p95, and suppose their slowness is unrelated (one being slow tells you nothing about the other):

$$
P(\text{neither times out}) = 0.95 \times 0.95 = 0.9025
$$

So **9.75%** of requests lose at least one arm, nearly double the 5% for a single arm. If both arms slow down for a shared reason, such as running on the same overloaded machine, the figure will differ, so measure it.

#### What a timeout actually does

A timeout means **you stop waiting**. The other service may keep working, and keep using capacity, unless you also cancel the work and it honors the cancel.

A stage's cap is also not the whole story. If earlier stages ran late, a later optional stage should get less time:

$$
\text{allowed} = \min\big(\text{cap},\ \text{total budget} - \text{elapsed} - \text{time held for later work}\big)
$$

Here $\min$ means "the smaller of these". The held time covers the later stages and the reserve. If the result is zero or less, go straight to the fallback.

#### Skippable or must-block?

Ask: **"If this stage silently did nothing, what is the worst thing the user could receive?"**

- "A weaker but legitimate result" means the stage is **skippable**.
- "Something we promised never to send" means the stage is **must-block**.

| Stage times out | Type | Fallback |
| --- | --- | --- |
| One search arm | Skippable | Fuse the list you have |
| **Both** arms | Required | Say search is unavailable |
| Reranker | Skippable | Keep the fused order |
| Permission check | **Must-block** | Send no chunk content; say search is unavailable |
| Generator | Needs a substitute | Show the permission-checked passages |
| Support check | **Must-block** | Withhold the generated answer; show the passages |

Rank fusion handles a missing arm naturally: with one list, the scores $1/(k+\text{rank})$ keep that list's order.

"Search is unavailable" and "no answer was found" are different messages. The first says you could not look. The second says you looked.

```mermaid
flowchart TD
    Q["Query"] --> D["Dense arm: encode + ANN<br/>SKIPPABLE alone, 100 ms"]
    Q --> B["BM25 arm<br/>SKIPPABLE alone, 80 ms"]
    D --> F["Rank fusion"]
    B --> F
    F -->|"both arms timed out"| U["Stop: search unavailable"]
    F -->|"at least one list"| A{"Permission check<br/>MUST-BLOCK, 45 ms"}
    A -->|"timeout or error"| U
    A -->|"allowed chunks only"| R["Reranker<br/>SKIPPABLE, 250 ms"]
    R -->|"reranked order"| G["Prompt and generator"]
    R -->|"timeout: fused order"| G
    G -->|"timeout"| P["Passages only"]
    G -->|"draft answer"| S{"Support check<br/>MUST-BLOCK, 400 ms"}
    S -->|"timeout or unsupported"| P
    S -->|"passes"| OK["Answer with citations"]
```

#### Misconception 1: "Parallel calls take the sum of their latencies"

> [!question] Predict  
> You speed up BM25 from 80 ms to 20 ms. The dense arm stays at 100 ms. How much faster is the response?

> [!check]- Answer & Why  
> **Not faster at all.** The search block was $\max(100, 80) = 100$ and is now $\max(100, 20) = 100$.

**Refute:** if latencies summed, saving 60 ms on either arm would save 60 ms overall. It does not, because the pipeline was already waiting on the dense arm during those 60 ms.

**Repair:** speed up the **slowest** arm, and expect gains only until it drops to the level of the next slowest. Note that the machines still do both searches. Parallel running saves waiting time, not work.

#### Misconception 2: "Any slow stage can safely be skipped"

> [!question] Predict  
> Under heavy load, a developer wraps every stage in "if it times out, pass the input straight through." What goes wrong at the permission check?

> [!check]- Answer & Why  
> "Pass straight through" sends **unchecked chunks** to the reranker and generator. Another tenant's text can end up in the answer. Nothing crashes and the response is on time, so the leak is silent.

**Refute:** a timeout tells you that you did not get a decision. It does not tell you the decision would have been "allowed".

**Repair:** classify each stage by what it guards, not by how slow it is. No fallback may route around the permission check.

The check drawn here filters **after** top-k. That keeps restricted text from later stages only if it actually runs, and it can leave fewer than k chunks, which hurts recall. Removing the check under load is not a fix for either problem.

#### Degraded modes have a measurable price

Run your test queries with each fallback forced on, and score each query type separately. These results are invented for illustration:

| Recall@10 | Exact-ID queries ("E-4071") | Paraphrased queries |
| --- | --- | --- |
| Both arms | 0.96 | 0.91 |
| BM25 timed out (dense only) | 0.58 | 0.88 |
| Dense timed out (BM25 only) | 0.95 | 0.52 |

Dense search does **not** replace BM25. Losing BM25 can hurt exact identifiers badly, while an average over all queries may hide it.

The two kinds of skip also damage different things:

- **Skipping an arm** can lower the recall ceiling, because some gold chunks never become candidates.
- **Skipping the reranker** leaves the candidates unchanged but can push a gold chunk below the final cutoff. Check NDCG and recall at that cutoff.

Record every fallback in the per-stage trace. Without it, a degraded request looks like an unexplained quality bug.

#### Run it: a pretend clock

This script calls no real services. You supply how long each stage "took", and it applies the rules.

```python
BUDGET, RESERVE = 3000, 190   # milliseconds
CAPS = {"dense": 100, "bm25": 80, "acl": 45, "rerank": 250,
        "assemble": 10, "generate": 2000, "support": 400}

def wait(took, allowed):
    """Return (time spent waiting, timed out or not)."""
    allowed = max(0, allowed)
    if took > allowed:
        return allowed, True
    return took, False

def simulate(took):
    log = []
    dense_ms, dense_late = wait(took["dense"], CAPS["dense"])
    bm25_ms, bm25_late = wait(took["bm25"], CAPS["bm25"])
    clock = max(dense_ms, bm25_ms)            # parallel block
    if dense_late:
        log.append("dense timed out")
    if bm25_late:
        log.append("bm25 timed out")
    if dense_late and bm25_late:
        return clock, "search unavailable", log
    clock += took["fuse"]

    ms, late = wait(took["acl"], CAPS["acl"])           # must-block
    clock += ms
    if late:
        return clock, "search unavailable", log + ["acl timed out"]

    held = CAPS["assemble"] + CAPS["generate"] + CAPS["support"] + RESERVE
    allowed = min(CAPS["rerank"], BUDGET - clock - held)
    ms, late = wait(took["rerank"], allowed)            # skippable
    clock += ms
    if late:
        log.append("rerank skipped: fused order")
    clock += took["assemble"]

    ms, late = wait(took["generate"], CAPS["generate"]) # has substitute
    clock += ms
    if late:
        return clock, "passages only", log + ["generate timed out"]

    ms, late = wait(took["support"], CAPS["support"])   # must-block
    clock += ms
    if late:
        return clock, "passages only", log + ["support timed out"]
    return clock, "answer with citations", log

slow_rerank = {"dense": 70, "bm25": 30, "fuse": 3, "acl": 40, "rerank": 400,
               "assemble": 8, "generate": 1500, "support": 300}
print(simulate(slow_rerank))
```

> [!question] Before running it  
> What three things does the last line print for `slow_rerank`?

> [!check]- Answer & Why  
> `(2171, 'answer with citations', ['rerank skipped: fused order'])`
>
> The clock reads 113 ms after the permission check ($70+3+40$). The reranker is allowed $\min(250,\ 3000-113-2600) = 250$ ms and needs 400, so it is cut off at 250. Then $363 + 8 + 1500 + 300 = 2171$.

The script only models a support check that times out or finishes. A real one must also withhold the answer when it finishes and **fails**.

---

### Contrasting Cases

| Case | What happened | Correct action | Why |
| --- | --- | --- | --- |
| **Example 1** | Reranker exceeds its cap | Use fused order; log it | Order may be worse, but the chunks are permitted |
| **Example 2** | BM25 times out on "E-4071" | Continue with dense; log it; keep the support check on | Recall is at risk, and the gold chunk may be missing |
| **Example 3** | Support check times out | Send passages, not the generated answer | The claims were never verified |
| **Non-example** | Both arms time out, so the model answers from its own memory | Say search is unavailable | A closed-book answer is not a degraded grounded answer. It drops the promise of grounding |

In Example 2, the support check can catch claims the chunks do not back. It cannot bring back a chunk that was never retrieved. A look-alike error code, such as E-4017, could support a well-cited but wrong answer.

**A boundary case:** the permission service times out, but you hold a cached copy of permissions. Using it is **not** automatically safe. Access removed since the copy was made would still look allowed. Accepting that staleness window is a security decision to make explicitly and in advance. Without that decision, stop.

---

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why does a parallel block cost the maximum of its arm times, and why can it time out more often than either arm alone?

> [!check]- Answer & Why  
> The arms run during the same stretch of time, and the next stage waits until each has finished or timed out. So the wait ends with the slowest one. A request is degraded if **any** arm times out, so there are more ways for something to go wrong. With two unrelated arms capped at p95, that is $1 - 0.95^2 = 9.75\%$.

> [!question] 2. Discrimination  
> A user reports a wrong answer. The trace says "rerank skipped". The gold chunk was at fused rank 14, and only the top 8 went into the prompt. Is this a failure of chunking, recall, ranking, or generation?

> [!check]- Answer & Why  
> **Ranking**, triggered by a degraded mode. The gold chunk was retrieved, so recall at candidate depth succeeded. It fell outside the final cutoff because nothing reordered the list. Changing the prompt or the generator would not address the cause. To confirm, rerun with the reranker allowed to finish and see whether the chunk reaches the top 8.

> [!question] 3. Novel transfer  
> A contract-search system has a 1500 ms budget: spelling correction 30, then three parallel retrievers (text 150, tables 90, code appendices 200), fusion 5, permission check 40, rerank 180, generation 900, support check 200. Ignore the reserve.
>
> (a) What is the longest route? (b) Does capping the text retriever at 100 help? (c) Propose a fix. (d) If the three retrievers are capped at their p95 and unrelated, how often does at least one time out?

> [!check]- Answer & Why  
> (a) $30+200+5+40+180+900+200 = $ **1555 ms**, which is 55 ms over.
>
> (b) **No.** The block is still set by the 200 ms code retriever.
>
> (c) One option is to cap the reranker at 125 ms. Another is to cap the code retriever at 150 and the reranker at 175. Measure what each costs in quality. Dropping the permission check is not an option.
>
> (d) $1 - 0.95^3 \approx$ **14.3%**. Note that lowering a cap below that retriever's p95 would raise its timeout share above 5%.

> [!question] 4. Spiral link  
> A teammate proposes replacing structural chunking with fixed-size token splitting "to meet the query latency budget." Use the two paths of the pipeline to respond.

> [!check]- Answer & Why  
> Chunking runs in the **offline ingestion path**. The query latency budget is spent in the **online query path**, so changing how documents are cut does not remove any query-time stage. Chunk size can affect reranking or generation time, but that should be measured and controlled directly. Fixed-size splitting can also sever table values from their headers, so it is not a safe default.

---

### Retention Anchors

**Primitives**

- **Per-stage budget:** one stage's share of the total time.
- **Timeout with fallback:** stop waiting, then do the thing chosen in advance.
- **Skippable or must-block:** decided by what the user could receive without the stage.

**Causal edges**

- Serial stages → times add.
- Parallel arms → the slowest sets the wait.
- Tighter cap → more requests take the fallback.
- More reranker time → room for more candidates.
- Skipped arm → possible lower recall ceiling.
- Skipped reranker → gold chunk may miss the final cutoff.
- Unfinished guard → the guarded content is not sent.

**Refuted misconceptions**

- "Parallel latencies add." They overlap.
- "Any slow stage can be skipped." Permission and support checks cannot be passed through.
- "Dense search covers for BM25." Exact identifiers can suffer badly without it.
- "Stage p95s add up to the pipeline p95." Measure whole requests.
