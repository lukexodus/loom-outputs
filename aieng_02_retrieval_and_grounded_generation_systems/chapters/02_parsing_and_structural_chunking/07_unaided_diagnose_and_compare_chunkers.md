## Unaided: Diagnose and Compare Chunkers

### Advance Organizer

**Where you are.** You can build typed blocks, pack them into chunks, and give each chunk a stable record. This unit asks the next question: **on documents you have never seen, how do you know which chunker is better, and why does it miss?**

**Four refreshers:**

- **Gold evidence and Recall@k:** gold evidence is the source text a correct answer needs, and Recall@k is the share of that evidence found in the top $k$ results. Here each question has one evidence set, so it is simply the share of questions that succeed.
- **Tables and code:** repeat table headers across row groups, and split code at function boundaries.
- **Lost context:** heading-path prefixes and parent chunks give a small piece back its surroundings.
- **Chunk records:** each chunk carries a stable ID, a document version, and its document's tenant and access-control list (ACL).

**The problem solved.** "The new chunker feels better" cannot be checked. By the end you can replace it with two numbers and a cause for every miss.

> [!question] Entry Prediction  
> You use fixed-size splitting with no overlap. You halve the chunk size from 400 to 200 tokens and change nothing else.
>
> 1. Can the number of questions whose evidence sits whole inside one chunk go **up**?
> 2. Must Recall@5 go up, go down, or neither?

> [!check]- Answer & Why
>
> 1. **No.** Every old cut (400, 800, ...) is still a cut at size 200, and new cuts are added at 200, 600, and so on. Extra cuts can break evidence but cannot repair it. This argument covers fixed splitting only, because other chunkers may move their cuts.
> 2. **Neither is forced.** A smaller chunk may rank higher because it holds less unrelated text. It may also lose part of the evidence. Five small chunks also deliver only half as much text as five large ones.

### Concrete-to-Abstract Model

#### Grounded case: a table cut in two

A fixed-size splitter produces these two chunks:

```text
chunk 41:  | Plan   | First response | Service credit |
| Gold   | 1 hour         | 15%            |
------------------------- cut -------------------------
chunk 42:  | Silver | 4 hours        | 10%            |
| Bronze | 1 business day | 5%             |
```

The question is "What is the service credit for the Silver plan?" The answer needs the header **and** the Silver row. Chunk 42 says `10%`, but not 10% of what.

No single chunk holds what is needed. A better ranking method cannot retrieve a chunk that does not exist.

#### Measure 1: evidence-intact rate

The **evidence-intact rate** is the share of questions for which at least one chunk holds all the required evidence, with its meaning still connected.

$$
\text{intact rate}=\frac{\text{questions with whole evidence in some chunk}}{\text{all questions}}
$$

It is measured **before any search**. It depends on the parser, the chunker, and your gold set, not on the encoder or ranking.

```mermaid
flowchart LR
    D["Source documents"] --> P["Parser: typed blocks"]
    P --> C["Chunker: all chunks"]
    C --> R["Retriever: top k chunks"]
    C -.-> I["Measure intact rate here"]
    R -.-> K["Measure Recall@k here"]
```

**Invariant (a rule that always holds):** if both measures use the same "one chunk holds it all" test, then

$$
\text{Recall@}k \le \text{evidence-intact rate}
$$

The retriever can only return chunks that exist. The intact rate is therefore a **ceiling** on Recall@k.

| What you see | Where to look first |
| --- | --- |
| Low intact rate | Parser, cut placement, or a budget that is too small |
| High intact rate, much lower Recall@k | Ranking: chunks that are too large, or the retriever itself |

#### The size trade-off: fragmentation versus dilution

The **budget** is the maximum number of tokens allowed in a chunk. It can fail in two directions.

- **Fragmentation** means the budget is too small, so evidence that belongs together is split apart.
- **Dilution** means the chunk is so large that unrelated text weakens its match to the question.

Fragmentation is visible in the table above. Dilution happens because dense retrieval gives each chunk **one** vector for all its content.

Here is a toy model. Let the question vector be $(1,0)$, a relevant sentence be $(1,0)$, and each unrelated sentence be $(0,1)$. Suppose the chunk vector is their average.

| Chunk contents | Chunk vector | Cosine with question |
| --- | --- | --- |
| 1 relevant | $(1, 0)$ | 1.00 |
| 1 relevant + 1 unrelated | $(0.5, 0.5)$ | 0.71 |
| 1 relevant + 3 unrelated | $(0.25, 0.75)$ | 0.32 |

The evidence is present in all three, but its score falls. Real encoders do not simply average sentences, so treat this as intuition and measure the effect on your own data.

#### The fair test: one variable at a time

A **one-variable-at-a-time comparison** changes exactly one thing between two runs. If you change the chunker and the encoder together and Recall@k rises, you cannot tell which caused it. The result is **confounded** (the causes are mixed).

| Hold fixed | Why |
| --- | --- |
| Document versions and parser | Both runs must read the same input |
| Questions and gold evidence | Mark gold by **source positions**, because chunk IDs change when chunks change |
| Encoder and retrieval method | Otherwise ranking changes for another reason |
| $k$ | A larger $k$ gets more chances |
| Asking user and ACL filter | Restrict to readable chunks **before** taking the top $k$ |

The last row matters for safety as well as scoring. Post-filtering after top-k can leave fewer than $k$ results, creating misses that no chunker caused. It can also let restricted text reach a later stage.

#### Attribute each miss

A **miss** means no top-$k$ chunk holds all the evidence. Ask these questions in order.

```mermaid
flowchart TD
    M["Miss"] --> P{"Parser output keeps every piece and its links?"}
    P -- No --> PF["PARSING"]
    P -- Yes --> I{"Does any one chunk hold all the pieces?"}
    I -- No --> F{"Could they fit in one chunk within the budget?"}
    F -- Yes --> B["BOUNDARY: cut in the wrong place"]
    F -- No --> S1["SIZE: fragmentation"]
    I -- Yes --> R{"Change only the budget: does whole evidence reach top k?"}
    R -- Yes --> S2["SIZE: ranking depends on budget"]
    R -- No --> N["NOT SHOWN TO BE CHUNKING: inspect retrieval"]
```

The order matters. A damaged parse can look like a bad cut, and tuning cuts will not repair it.

In the last test, improvement at a **smaller** budget points to dilution. Improvement at a **larger** one suggests the chunk had too little context. A few budget changes give evidence, not proof.

### Worked -> Faded Practice + Misconception Repair

#### The scorer, without a framework

Each gold record lists the source ranges it needs. Each chunk lists the source ranges it carries, including any repeated header or heading.

```python
def covers(chunk, piece):
    start, end = piece
    return any(s <= start and end <= e for s, e in chunk["spans"])

def holds_all(chunk, gold):
    return (chunk["doc"] == gold["doc"]
            and all(covers(chunk, p) for p in gold["need"]))

def score(chunks, golds, search, k):
    intact, hits, rows = 0, 0, []
    for g in golds:
        is_intact = any(holds_all(c, g) for c in chunks)
        top = search(g["question"], g["user"], chunks, k)  # ACL filter inside
        is_hit = any(holds_all(c, g) for c in top)
        intact += is_intact          # True counts as 1
        hits += is_hit
        rows.append((g["qid"], is_intact, is_hit))
    n = len(golds)                   # gold set must not be empty
    return intact / n, hits / n, rows
```

The script checks **positions**, not readability. A chunk can cover the right positions and still contain scrambled text, so read the parser output for every miss.

#### Worked example: fixed versus structural, both at 200 tokens

**Setup.** There are 8 questions over mixed documents, with $k=3$. Run A uses fixed splitting. Run B uses structural cuts, repeated table headers, and heading paths. In both, 200 tokens is the maximum.

"Rank" is the position of the first chunk holding all the evidence. A dash means no chunk does.

| Q | Evidence needed (approx. tokens) | A rank | B rank |
| --- | --- | --- | --- |
| q1 | Gold plan table header + row (30) | 1 | 1 |
| q2 | Silver plan table header + row (30) | — | 2 |
| q3 | Laptop rule + its exception (60) | — | 1 |
| q4 | One whole retry function (120) | — | 2 |
| q5 | Key-rotation step list (150) | 2 | 1 |
| q6 | Refund-window sentence (20) | 3 | 2 |
| q7 | Meaning of error `E-4012` (25) | 5 | 5 |
| q8 | Battery warranty in a two-column PDF (25) | — | — |

**Step 1: count the intact questions.** Any numbered rank means intact. A has q1, q5, q6, q7, giving $4/8 = 50\%$. B has q1 to q7, giving $7/8 = 87.5\%$.

**Step 2: count the hits.** Only ranks 1 to 3 count. A scores $3/8 = 37.5\%$ and B scores $6/8 = 75\%$. Both stay under their ceilings, which is a useful check on your script.

**Step 3: attribute the misses.**

| Miss | Observation | Cause |
| --- | --- | --- |
| q2, q3, q4 in A | Parse is correct and each fits in 200 tokens, but a cut separates it | **Boundary** |
| q7 in A and B | Intact; at 100 and 400 tokens it ranks 5 and 6 | **Not shown to be chunking** |
| q8 in A and B | Parser output interleaves the two columns, breaking model-to-period links | **Parsing** |

For q7, the top results describe `E-4021` and similar codes. This is look-alike identifier confusion in dense retrieval. Changing the chunk size did not fix it. Exact term matching is a separate tool, and dense retrieval does not automatically replace it.

**Step 4: state a limited conclusion.** On this set, B recovers q2, q3, and q4 and loses nothing. Check wins and losses per question, because two equal totals can hide swaps. "B is better" applies to this corpus, encoder, and 8 questions. The test does not show **which** feature inside B helped. For that, switch features one at a time.

#### Faded practice: change only the size

All three runs use the structural chunker. Only the budget changes.

| Q (tokens needed) | B: 200 | C: 800 | D: 50 |
| --- | --- | --- | --- |
| q1 (30) | 1 | 2 | 1 |
| q2 (30) | 2 | 3 | 1 |
| q3 (60) | 1 | 6 | — |
| q4 (120) | 2 | 1 | — |
| q5 (150) | 1 | 2 | — |
| q6 (20) | 2 | 4 | 1 |
| q7 (25) | 5 | 7 | 5 |
| q8 (25) | — | — | — |

> [!question] Your Turn  
> One value is done for you: C's intact rate is $7/8$.
>
> 1. Find C's Recall@3, then D's intact rate and Recall@3.
> 2. Attribute q3 in C, q5 in D, and q7 in D.
> 3. Which budget would you choose, and what may you **not** claim?

> [!check]- Answer & Why
>
> 1. C's Recall@3 is $4/8 = 50\%$ (q1, q2, q4, q5). D's intact rate is $4/8 = 50\%$ (q1, q2, q6, q7). D's Recall@3 is $3/8 = 37.5\%$ (q1, q2, q6).
> 2. **q3 in C: size, dilution.** It is intact, and reducing only the budget to 200 moves it from rank 6 to rank 1.  
>    **q5 in D: size, fragmentation.** It needs 150 tokens and the budget is 50, so no cut placement can keep it whole.  
>    **q7 in D: not shown to be chunking.** It is intact and misses at all three budgets.
> 3. Choose **200** among these three. You may not claim 200 is the best possible size or that it will win on another corpus. Only three sizes were tested, and one question is worth 12.5 percentage points.

#### Misconception repair

**"Smaller chunks always retrieve better."** False. D ranks q1, q2, and q6 first, yet has the lowest Recall@3 because it destroys the evidence for q3, q4, and q5. A higher rank for some chunks does not compensate for evidence that no longer exists in one piece.

**"One chunk size is best for every corpus."** False. The right size depends on how much text the evidence needs. These illustrative results show the reversal:

| Corpus | Typical evidence | Recall@3 at 200 | Recall@3 at 800 |
| --- | --- | --- | --- |
| Help-desk answers | One answer of about 40 tokens | 18/20 | 13/20 |
| Supplier contracts | Clause and exception spanning about 450 tokens | 7/20 | 15/20 |

A mixed corpus may justify different rules for different document types. Test that as you would any other change.

**"Fixed-token splitting is a safe default."** It is a useful **baseline** (the simple run you compare against), but its safety is not given. In the worked example, the same budget produced a 50% ceiling with fixed cuts and 87.5% with the structural chunker.

### Exit Check (Production & Transfer)

Answer both without looking back.

> [!question] 1. Explain the cause  
> Why can Recall@k not exceed the evidence-intact rate? Under what scoring choice would this stop being guaranteed?

> [!check]- Answer & Why  
> A hit requires a retrieved chunk that holds all the evidence. Retrieved chunks come from the full set, so every hit is also an intact question. There cannot be more hits than intact questions.
>
> The guarantee breaks if the two measures use different tests. An example is counting a Recall@k hit when two top-$k$ chunks hold the evidence **between them**, while the intact rate requires one chunk.

> [!question] 2. Transfer to an unseen corpus  
> A teammate works with laboratory equipment manuals and reports: "I replaced 600-token fixed splitting with a 150-token structural chunker and a new encoder. Recall@5 rose from 55% to 70%. Smaller is better, so use 150 everywhere."
>
> **(a)** What is wrong with this conclusion, and which runs would you do?
>
> **(b)** Attribute these misses in the new 150-token setup:
>
> - M1: the parser turned a torque table into a list of numbers with no column links.
> - M2: a warning and its procedure must appear together and need 220 tokens.
> - M3: a correctly parsed 90-token warning and step are split across two chunks.
> - M4: a whole calibration sentence ranks 12th. It still ranks 12th at 80 and 300 tokens.

> [!check]- Answer & Why  
> **(a)** Three things changed: cut placement, budget, and encoder. The gain cannot be assigned to size, and one corpus cannot justify "everywhere." Keep the questions, parser, $k$, and ACL filter fixed, then run:
>
| Run | Chunker | Budget | Encoder |
| --- | --- | --- | --- |
| 1 | Fixed | 600 | Old |
| 2 | Structural | 600 | Old |
| 3 | Structural | 150 | Old |
| 4 | Structural | 150 | New |
>
> Each neighboring pair differs in one thing. Each difference is the effect **given the settings in that pair**, so it might not be the same under other settings.
>
> **(b)**
>
> - **M1: parsing.** The links were lost before chunking began.
> - **M2: size, fragmentation.** A 220-token unit cannot fit in a 150-token budget.
> - **M3: boundary.** The 90 tokens could fit, but the cut separated them.
> - **M4: not shown to be chunking.** The evidence is intact and budget changes did not move it. Inspect retrieval.

### Retention Anchors

**Core primitives**

- **Evidence-intact rate:** can the chunks hold the answer's evidence at all?
- **Recall@k:** did the retriever bring that evidence into the top $k$?
- **Size trade-off:** too small fragments, too large can dilute.
- **Fair comparison:** change one variable.

**Causal edges**

- Parser loses text or links → evidence is damaged before chunking.
- A cut separates pieces that could fit together → boundary miss.
- The required unit exceeds the budget → fragmentation.
- A large chunk mixes in unrelated text → its vector can match less well.

**Boundary conditions**

- **Check order:** parsing, then intactness, then the budget test.
- **Equal $k$ is not equal text:** three 800-token chunks can deliver four times as much as three 200-token chunks. Report delivered tokens beside Recall@k.
- **Encoder input limit:** some encoders or their libraries cut off long input. A chunk can pass the intact test while its vector never saw the evidence.
- **Parent-child chunking:** ranking uses the child, but the model reads the parent. Score the text the model receives, using the same rule in every run.
- **After retrieval:** a high Recall@k does not show that the answer is grounded. If the evidence reached the model and the answer is still unsupported, inspect prompt assembly and generation.
