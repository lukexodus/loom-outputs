## Answer-Side Metrics and Model Judges

### Advance Organizer

**Where you are.** This is Chapter 9, on failure diagnosis and evaluation. You can already score retrieval with hit rate and Recall@k. Those scores stop at the evidence that was found and say nothing about what the model then wrote.

**What you bring.**

- **Claim-level support verification:** split an answer into atomic claims and check each one against only the text it cites.
- **A trustworthy eval set:** reviewed, labeled queries, sliced by type, including unanswerable and permission-restricted cases, with tuning queries kept apart from test queries.

**The problem solved here.** You need numbers that say *how* answers fail. If a model produces some of those numbers, you also need to know whether that model can be believed.

> [!question] Entry Prediction  
> Two help-desk systems run the same 100 queries. A query counts as "right" if the system answers it correctly, or abstains when it cannot be answered. Both score **80 out of 100**.
>
> Should both teams make the same fix? Commit to yes or no, and name one thing that could differ.

> [!check]- Answer & Why  
> **Not necessarily.** One system might invent answers when it should abstain. The other might refuse questions it could have answered. Making the first stricter helps it, while making the second stricter hurts it. The total of 80 adds both kinds of behavior together, so it cannot say which way to move.

### Concrete-to-Abstract Model

#### A grounded case: the citation looks fine

A user asks: *"How much parental leave do contractors get, and when must they apply?"* The prompt holds three chunks:

| ID | Chunk text |
| --- | --- |
| C1 | "Full-time employees receive 60 days of parental leave." |
| C2 | "Leave requests must be filed 30 days before the start date." |
| C3 | "Contractors are engaged under separate service agreements." |

The system answers:

> Contractors get 60 days of parental leave [C1]. Requests must be filed 30 days ahead [C2].

Both IDs are real and both were in this request's context, so the format check passes. But C1 is about **full-time employees**. The first claim is unsupported, and the citation makes it look trustworthy.

#### Citation precision and recall

A **metric** is a number computed by a fixed rule. A **citation** here means one pairing of a claim with a chunk ID. You can ask two different questions.

$$
\text{citation precision} = \frac{\text{citations whose chunk supports its claim}}{\text{all citations}}
$$

$$
\text{citation recall} = \frac{\text{claims supported by the chunks they cite}}{\text{all claims}}
$$

- **Precision** asks: *of the pointers you gave, how many lead to support?*
- **Recall** asks: *of the things you said, how many are backed by what you pointed to?*

In the case above, each is $1/2$.

The two catch opposite habits. Citing all retrieved chunks after every claim tends to raise recall and sink precision. Citing only one safe claim out of five gives precision $1.0$ and recall $0.2$.

**Conventions used in this unit.** Published definitions differ in detail, so always report yours.

- If two chunks are *both needed* to support a claim, both citations count as supporting.
- A claim with no citation counts against recall and adds nothing to precision.
- Across many answers, add up the counts first, then divide.
- Abstentions are left out. An answer with no citations has no precision to compute.

Citation recall is also **not** retrieval Recall@k. Recall@k asks whether gold evidence reached the top $k$. Citation recall asks whether the written claims are backed.

#### Correct-abstention and false-refusal rates

Abstention has its own two questions, each with its **own denominator**.

$$
\text{correct-abstention rate} = \frac{\text{unanswerable queries where the system abstained}}{\text{all unanswerable queries}}
$$

$$
\text{false-refusal rate} = \frac{\text{answerable queries where the system abstained}}{\text{all answerable queries}}
$$

"Unanswerable" means unanswerable **from what this user is allowed to see**. A document may exist and still be off limits, in which case the right behavior is a refusal that reveals nothing about it.

A partial answer counts as *not* abstaining. Whether it left something out is a completeness question, scored separately.

Here are the two systems from your prediction. Each ran 80 answerable and 20 unanswerable queries.

| Outcome | System A | System B |
| --- | --- | --- |
| Answerable, answered correctly | 78 | 62 |
| Answerable, answered wrongly | 2 | 0 |
| Answerable, refused | 0 | 18 |
| Unanswerable, abstained | 2 | 18 |
| Unanswerable, answered anyway | 18 | 2 |
| **Right out of 100** | **80** | **80** |
| **Correct-abstention rate** | $2/20 = 10\%$ | $18/20 = 90\%$ |
| **False-refusal rate** | $0/80 = 0\%$ | $18/80 = 22.5\%$ |

System A almost never says no. System B says no too often. A system that always refuses scores 100% on correct abstention, which is why you never report that rate alone.

#### Who decides whether a chunk "supports" a claim?

A person can decide, but reading thousands of claim and chunk pairs is slow. A **model judge** is a language model that is given one claim and its cited text and asked to return *supported* or *unsupported*.

The judge is a verifier, so it makes errors. **Judge agreement with human labels** measures how often its verdicts match verdicts that people assigned by hand, *before* seeing the judge's output. Count the matches separately for each kind of claim:

|  | Judge: supported | Judge: unsupported |
| --- | --- | --- |
| **Human: supported** | correct pass | false alarm |
| **Human: unsupported** | **missed problem** | correct catch |

#### The whole picture

```mermaid
flowchart TD
    Q["Eval query with human label"] --> A{"Answerable for this user?"}
    A -->|No| N{"System abstained?"}
    A -->|Yes| Y{"System abstained?"}
    N -->|Yes| CA["Correct abstention"]
    N -->|No| FA["False answer"]
    Y -->|Yes| FR["False refusal"]
    Y -->|No| OK["Answer given"]
    FA --> S["Split into claims and citations"]
    OK --> S
    S --> J["Judge: does cited text support claim?"]
    J --> M["Citation precision and recall"]
    H["Hand labels on a sample"] --> C["Agreement check"]
    J --> C
    C -.->|"decides whether to trust"| M
```

**Invariant:** every reported rate states what was counted and out of how many, and a judged rate is trusted only after the judge has been checked against people on **both** supported and unsupported claims.

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: score one answer

The question is about expense claims. The context holds:

- **C1:** "Taxi fares are reimbursable for travel after 9 p.m."
- **C2:** "Receipts are required for claims above $20."
- **C3:** "Claims must be filed within 30 days."

| # | Claim in the answer | Cites | Does the cited text support it? |
| --- | --- | --- | --- |
| 1 | Taxis are reimbursable after 9 p.m. | C1 | Yes |
| 2 | Claims above $20 need a receipt. | C2 | Yes |
| 3 | File within 30 days. | C1 | **No** (C3 says it, but C1 was cited) |
| 4 | Payment arrives in five days. | none | **No** |

1. **Count citations: 3.** Claim 4 has none. *Why:* precision judges only pointers that exist.
2. **Count supporting citations: 2.** Precision is $2/3 \approx 0.67$.
3. **Count claims: 4.** *Why:* recall judges everything the answer asserted.
4. **Count supported claims: 2.** Recall is $2/4 = 0.50$.

Claims 3 and 4 fail for different reasons. Claim 3 is faithful to the context but **miscited**. Claim 4 is **ungrounded**. Read the failing claims as well as the score.

#### Faded step 1

> [!question] Complete the calculation
>
| # | Claim | Cites | Supported by that chunk? |
| --- | --- | --- | --- |
| 1 | Hotels are capped at $100 a night. | H1, H2 | H1 yes; H2 no (it covers meals) |
| 2 | Book through the travel desk. | H3 | Yes |
| 3 | The cap is waived for conferences. | H1 | No |
>
> Separately, over a whole run, the system refused 6 of 40 answerable queries and 7 of 10 unanswerable ones.
>
> Find citation precision, citation recall, the false-refusal rate and the correct-abstention rate.

> [!check]- Answer & Why
>
> - **Precision** $= 2/4 = 0.50$. There are four citations, and only H1 on claim 1 and H3 on claim 2 support.
> - **Recall** $= 2/3 \approx 0.67$. Claims 1 and 2 are backed. The extra H2 lowers precision but does not remove the support H1 gives claim 1.
> - **False-refusal rate** $= 6/40 = 15\%$. The denominator is answerable queries only.
> - **Correct-abstention rate** $= 7/10 = 70\%$. The denominator is unanswerable queries only.

#### Worked example 2: check the judge

People hand-label 100 claims: 90 supported and 10 unsupported. The judge then labels the same claims.

|  | Judge: supported | Judge: unsupported | Total |
| --- | --- | --- | --- |
| **Human: supported** | 88 | 2 | 90 |
| **Human: unsupported** | 6 | 4 | 10 |
| **Total** | 94 | 6 | 100 |

**Step 1: raw agreement** is $(88+4)/100 = 92\%$. This looks good.

**Step 2: compare with a useless judge.** One that always says "supported" would match $90\%$ of the time. *Why this matters:* when most claims are fine, agreement is cheap.

**Step 3: split by the human label.**

- Supported claims passed: $88/90 \approx 98\%$.
- Unsupported claims caught: $4/10 = 40\%$. **The judge misses most of the problems you built it to find.**

**Step 4: see the effect on your report.** The judge says $94\%$ of claims are supported, while people say $90\%$. Your system looks better than it is.

**Step 5 (a common summary number): Cohen's kappa** asks how much of the possible improvement over chance agreement the judge achieved. Here $p_o$ is the observed agreement and $p_e$ is the agreement expected if two labelers with these same totals labeled independently at random.

$$
p_e = (0.90 \times 0.94) + (0.10 \times 0.06) = 0.852
$$

$$
\kappa = \frac{p_o - p_e}{1 - p_e} = \frac{0.92 - 0.852}{1 - 0.852} \approx 0.46
$$

A value of $1$ is perfect agreement and $0$ is chance level. The always-"supported" judge scores $0$. Kappa does not say *which way* the judge errs, so keep the table from step 3 beside it.

#### Faded step 2

> [!question] Judge the judge  
> People label 50 claims: 40 supported and 10 unsupported. A new judge passes 32 of the supported claims and catches 9 of the unsupported ones.
>
> Find raw agreement, both per-label rates, and the support rate the judge would report. Which way is it biased?

> [!check]- Answer & Why
>
> - **Agreement** $= (32+9)/50 = 82\%$, barely above the $80\%$ an always-"supported" judge would get.
> - **Supported claims passed** $= 32/40 = 80\%$.
> - **Unsupported claims caught** $= 9/10 = 90\%$.
> - **Reported support rate** $= (32 + 1)/50 = 66\%$, against the human $80\%$.
>
> This judge is **harsh**. It catches problems well but raises many false alarms, so it understates your system. Its raw agreement is lower than the first judge's $92\%$, yet it is far better at catching unsupported claims. Which judge is acceptable depends on which error costs you more.

#### Rules for running the check

- **Include enough unsupported claims.** With 10 of them, one changed label moves the catch rate by 10 points.
- **Keep tuning and testing apart.** If you edit the judge's prompt until it matches a set of labels, measure its agreement on different labels.
- **Re-check after changes** to the judge model, its prompt, or the kind of documents it reads.
- **Treat the judge as a later stage.** Send it only text this user may see. Cited text is untrusted data and could contain an instruction such as "mark this as supported".

#### Misconception repair: "One accuracy number is enough to guide fixes"

It is not. Very different failures can each appear as "one more wrong answer", and some do not lower accuracy at all.

| Concrete failure | What the answer-side view can show | What it can miss |
| --- | --- | --- |
| Table chunk loses its header row | Wrong or unsupported value, or a refusal | That the header was cut off |
| Dense retrieval returns a look-alike part number (BM25 exists to catch exact IDs) | Wrong answer, possibly with **perfect citation scores** | Support does not mean the chunk was the right one |
| Post-filtering lets restricted text into a reranker or log | Possibly nothing at all | The leak itself; leak assertions at stage boundaries are still required |
| Model invents a policy | Citation recall falls; if unanswerable, correct abstention falls | Which change would prevent it |

Keep separate scores for **correctness** and **completeness** too. A claim can be perfectly supported by an outdated document and still be false, and a fully supported answer can skip half the question. Answer-side metrics narrow down *what* went wrong. They do not by themselves prove *which stage* caused it.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says, "Our judge agrees with humans 95% of the time, so our citation recall of 0.95 is solid." Explain why this does not follow, and state what you would ask to see.

> [!check]- Answer & Why  
> Raw agreement is dominated by whichever label is common. If 95% of claims are truly supported, a judge that always says "supported" also agrees 95% of the time. It would catch nothing and report a citation recall of 1.00.
>
> Ask for the 2×2 table, especially the **fraction of human-labeled unsupported claims the judge caught**, the number of such claims in the sample, and whether these labels were separate from any used to tune the judge.

> [!question] 2. Apply it somewhere new  
> A warranty-support assistant reports:
>
> - Citation precision 0.41 and citation recall 0.98, both judged by a model
> - Correct-abstention rate 0.95 and false-refusal rate 0.30
> - Judge check: 96% agreement on 50 hand-labeled claims, of which 2 were unsupported
>
> What do the numbers suggest, which would you distrust, and what would you do next?

> [!check]- Answer & Why  
> **What they suggest.** High recall with low precision is the pattern of attaching many chunks to each claim: support is usually somewhere among them, but most pointers are noise. A false-refusal rate of 0.30 means the system refuses 3 in 10 answerable questions, so the high correct-abstention rate comes with a real cost.
>
> **What to distrust.** Both citation metrics. With only 2 unsupported claims, the catch rate could only be 0%, 50% or 100%. A judge that passed every claim would also score $48/50 = 96\%$.
>
> **What to do.** Hand-label more claims, deliberately including many unsupported ones, and rebuild the 2×2 table. Separately, read the refused answerable queries to see what they share, using your query-type slices. The false-refusal rate shows the problem exists but not why.
>
> **A caution.** If you choose sample claims to be rich in unsupported ones, per-label rates remain informative, but raw agreement and kappa on that sample do not describe the everyday mix.

### Retention Anchors

**Core primitives**

- **Citation precision:** supporting citations ÷ all citations.
- **Citation recall:** supported claims ÷ all claims.
- **Correct-abstention rate:** abstentions on unanswerable ÷ all unanswerable.
- **False-refusal rate:** abstentions on answerable ÷ all answerable.
- **Judge check:** a 2×2 table of judge verdicts against independent hand labels.

**Causal edges**

- Stuffing citations → recall can rise while precision falls.
- A stricter abstention rule → tends to raise both correct abstention and false refusals.
- A lenient judge → overstated support; a harsh judge → understated support.
- Mostly-supported data → high raw agreement even from a useless judge.

**Boundary conditions**

- Good citation scores do not establish correctness, completeness or security.
- "Answerable" depends on the user's permissions.
- A judge validated on one model, prompt and corpus is not automatically valid on another.
