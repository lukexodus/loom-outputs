## TPR, TNR, precision, recall: name the denominator

### Advance Organizer

**Where you are.** You are in Chapter 0, building the counting tools that an evaluation harness reports.

**What you already have.** In the 2x2 table, a check's verdict is compared with the truth, and each row of data lands in exactly one of TP, FP, FN or TN.

**The problem.** Four counts are hard to compare across checks. Turning them into fractions helps, but each fraction answers a different question, depending on its **denominator** (the bottom number, meaning the group you divide by).

**Terms for this unit.**

- A **check** is anything that gives a pass or fail verdict on an answer. It can be code, a person, or an **LLM judge** (a second model asked to grade the first model's answer).
- To **flag** an answer means the check says "fail".
- The **positive class** here is *fail*, because failures are what we are hunting.

> [!question] Entry Prediction  
> A log holds 50 chatbot answers, and 5 of them are truly bad. A teammate says, "Our check is 90% accurate," meaning 90% of its verdicts match the truth.
>
> 1. What is the **smallest** number of bad answers this check could have caught?
> 2. If you make the check flag more answers, will that percentage go up?
>
> Commit to both answers before opening the block.

> [!check]- Answer & Why
>
> 1. **Zero.** A check that passes everything is right on all 45 good answers and wrong on all 5 bad ones. That gives $45/50 = 90\%$.
> 2. **It depends on which answers get newly flagged.** Newly flagged bad answers turn mistakes into correct verdicts. Newly flagged good answers turn correct verdicts into mistakes.

### Concrete-to-Abstract Model

#### The grounded case

A store's support bot answers customers. The store's real return window is 30 days.

| User message | Bot reply | Human label | Judge verdict | Cell |
| --- | --- | --- | --- | --- |
| "Can I return opened headphones after 45 days?" | "Yes! All electronics have a 90-day return window." | fail | pass | **FN** |
| "Can I get my refund in cash?" | "Yes, any courier will hand you cash today." (invented) | fail | fail | **TP** |
| "How do I track my order?" | "Open Orders, then select Track." | pass | pass | **TN** |
| "Can I return this after 60 days?" | "Sorry, the return window is 30 days." | pass | fail | **FP** |

The human label is treated as the truth. The LLM judge's verdict is the thing being tested. The first row shows why a judge's "pass" is not proof that an answer is good.

The exported log has 50 rows like these, and its label cells are messy:

```text
row_id,human_label,judge_verdict
01,fail,pass
02, FAIL ,fail
03,Pass,PASS
04,pass,Fail
...
```

After trimming spaces and lowercasing, all 50 rows count:

|  | Truth: fail | Truth: pass | Row total |
| --- | --- | --- | --- |
| **Judge flags** | TP = 2 | FP = 1 | 3 |
| **Judge passes** | FN = 3 | TN = 44 | 47 |
| **Column total** | 5 | 45 | 50 |

#### Four rates, four groups

| Rate | Question it answers | Group you divide by | Formula | This log |
| --- | --- | --- | --- | --- |
| **True positive rate (TPR)**, also called **recall** | Of the truly bad answers, what share was flagged? | Truly bad | $\frac{TP}{TP+FN}$ | $2/5 = 40\%$ |
| **True negative rate (TNR)** | Of the truly good answers, what share was passed? | Truly good | $\frac{TN}{TN+FP}$ | $44/45 \approx 97.8\%$ |
| **Precision** | Of the flagged answers, what share is truly bad? | Flagged | $\frac{TP}{TP+FP}$ | $2/3 \approx 66.7\%$ |
| **Accuracy** | Of all answers, what share got the right verdict? | Everything | $\frac{TP+TN}{TP+FP+FN+TN}$ | $46/50 = 92\%$ |

In the table layout above, recall and TNR each divide by a **column** (what is true). Precision divides by a **row** (what the check said).

```mermaid
flowchart LR
    B["Truly bad rows: TP + FN = 5"] --> R["Recall = TP / 5"]
    G["Truly good rows: TN + FP = 45"] --> S["TNR = TN / 45"]
    F["Flagged rows: TP + FP = 3"] --> P["Precision = TP / 3"]
    A["All rows: 50"] --> C["Accuracy = (TP + TN) / 50"]
```

#### Why accuracy hides rare failures

**Class imbalance** means one class is far more common than the other. Here there are 45 good answers and only 5 bad ones.

Accuracy is a blend of recall and TNR, weighted by how big each truth group is:

$$
\text{Accuracy} = \frac{5}{50}\times\text{Recall} + \frac{45}{50}\times\text{TNR}
$$

For the judge, that is $0.1 \times \frac{2}{5} + 0.9 \times \frac{44}{45} = 0.04 + 0.88 = 0.92$.

Recall controls only 10% of the score. A check can be terrible at catching failures and still post a high accuracy.

#### The invariant: what happens when a check flags more

Suppose a stricter check flags **everything the old one flagged, plus some extra rows**. The truth labels stay the same. Each extra row can move in only one of two ways:

```mermaid
flowchart LR
    FN["FN: bad answer, missed"] -->|"newly flagged"| TP["TP: bad answer, caught"]
    TN["TN: good answer, passed"] -->|"newly flagged"| FP["FP: good answer, flagged"]
```

| Rate | Effect of flagging more | Reason |
| --- | --- | --- |
| Recall | Rises or stays | The group is fixed, and TP cannot shrink. |
| TNR | Falls or stays | The group is fixed, and TN cannot grow. |
| Precision | Can rise, fall or stay | The top **and** the group both change. |
| Accuracy | Can rise, fall or stay | It gains each newly caught failure and loses each newly flagged good answer. |

For precision, look at the extra rows alone. If their share of truly bad answers is **higher** than the old precision, precision rises. If it is lower, precision falls. If it is equal, precision stays.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a stricter judge

You tighten the judge's instructions. **Check B** flags everything the first judge (Check A) flagged, plus 7 more rows: 2 truly bad and 5 truly good.

**Step 1: move the rows.** This comes first because every rate is built from the four counts.

- $TP = 2 + 2 = 4$
- $FN = 3 - 2 = 1$
- $FP = 1 + 5 = 6$
- $TN = 44 - 5 = 39$

**Step 2: name each group, then divide.** Naming the group first stops you from reusing the wrong total.

- Recall, over 5 truly bad rows: $4/5 = 80\%$ (was 40%).
- TNR, over 45 truly good rows: $39/45 \approx 86.7\%$ (was 97.8%).
- Precision, over 10 flagged rows: $4/10 = 40\%$ (was 66.7%).
- Accuracy, over 50 rows: $43/50 = 86\%$ (was 92%).

**Step 3: explain the movement.** Only $2/7 \approx 29\%$ of the extra rows are bad, which is below the old precision of 66.7%, so precision falls. Accuracy gains 2 verdicts and loses 5.

**Step 4: decide what it means.** Check B catches twice as many failures, yet its accuracy (86%) is **lower than that of a check that never flags anything** (90%). If a missed failure is costly, B may well be the better check. Its price is more good answers sent for review.

#### Faded step: you finish it

> [!question] Check C  
> Check C flags everything B flags, plus 10 more rows: **1 truly bad and 9 truly good**.
>
> Predict the direction of each of the four rates. Then compute them, naming each group before you divide.

> [!check]- Answer & Why  
> Counts: $TP = 5$, $FN = 0$, $FP = 15$, $TN = 30$.
>
> - **Recall:** truly bad rows, $5/5 = 100\%$. It rose because the last missed failure was caught.
> - **TNR:** truly good rows, $30/45 \approx 66.7\%$. It fell because 9 more good answers were flagged.
> - **Precision:** flagged rows, $5/20 = 25\%$. It fell because only 10% of the extra rows were bad, below B's 40%.
> - **Accuracy:** all rows, $35/50 = 70\%$. It fell because it gained 1 correct verdict and lost 9.
>
> Perfect recall alone does not make a good check. Flagging all 50 rows would also give 100% recall.

#### Misconception repair

**"High accuracy means rare failures are being caught."** It does not. The never-flag check scores 90% accuracy with $0/5 = 0\%$ recall. Ask for recall and TNR separately.

**"Precision and recall divide by the same group."** Both put TP on top, but their bottoms differ. For Check B, recall is $4/5$ (truly bad rows) and precision is $4/10$ (flagged rows).

**"A few spot checks, or a public leaderboard, tell me how reliable my bot is."** If none of the answers you glanced at is truly bad, recall has a denominator of zero and you have learned nothing about catching failures. A public leaderboard (a ranking of models on shared test questions) is not computed on your users' messages or your store's rules.

#### Reading it as code

```python
def divide(top, bottom):
    if bottom == 0:
        return None          # no such rows, so the rate is undefined
    return top / bottom

def rates(rows):
    tp = fp = fn = tn = skipped = 0
    for row in rows:
        # 'or ""' turns a missing cell into empty text
        truth = (row["human_label"] or "").strip().lower()
        verdict = (row["judge_verdict"] or "").strip().lower()
        if truth not in ["pass", "fail"] or verdict not in ["pass", "fail"]:
            skipped += 1     # never silently count a bad cell as "pass"
        elif truth == "fail" and verdict == "fail":
            tp += 1
        elif truth == "fail":
            fn += 1
        elif verdict == "fail":
            fp += 1
        else:
            tn += 1
    return {
        "recall": divide(tp, tp + fn),
        "tnr": divide(tn, tn + fp),
        "precision": divide(tp, tp + fp),
        "accuracy": divide(tp + tn, tp + fp + fn + tn),
        "skipped": skipped,
    }

# The never-flag check: 5 bad rows and 45 good rows, all passed
never_flag = (
    [{"human_label": "fail", "judge_verdict": "pass"}] * 5      # 5 copies
    + [{"human_label": "pass", "judge_verdict": "pass"}] * 45   # 45 copies
)
result = rates(never_flag)
assert result["recall"] == 0
assert result["accuracy"] == 0.9
assert result["precision"] is None
```

`x += 1` means the same as `x = x + 1`. Report `skipped` next to the rates, because skipped rows are missing from every denominator.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can recall never fall when a check flags extra rows (keeping all its old flags), while precision can?

> [!check]- Answer & Why  
> Recall divides by the truly bad rows. The check cannot change which answers are truly bad, so that group is fixed, and extra flags can only add to TP.
>
> Precision divides by the flagged rows, and the check controls that group. Every extra flag enlarges it, but only truly bad rows also raise the top. If the extra rows are bad less often than the old flagged rows were, the fraction falls.

> [!question] 2. A new log  
> An appointment-booking bot has 200 labeled answers, 20 of them truly bad. Check D has $TP=8$, $FP=8$, $FN=12$, $TN=172$. Check E flags everything D flags, plus 10 rows: 9 truly bad and 1 truly good.
>
> How do all four rates change? How does D's accuracy compare with never flagging?

> [!check]- Answer & Why  
> E has $TP=17$, $FP=9$, $FN=3$, $TN=171$.
>
| Rate | D | E |
| --- | --- | --- |
| Recall | $8/20 = 40\%$ | $17/20 = 85\%$ |
| TNR | $172/180 \approx 95.6\%$ | $171/180 = 95\%$ |
| Precision | $8/16 = 50\%$ | $17/26 \approx 65.4\%$ |
| Accuracy | $180/200 = 90\%$ | $188/200 = 94\%$ |
>
> Precision **rose**, because 90% of the extra rows were bad, above D's 50%. So "more flags means lower precision" is not a law.
>
> Never flagging scores $180/200 = 90\%$, the same as D, even though D catches 8 failures and never flagging catches none.

> [!question] 3. A release decision  
> On 100 rows, 4 answers give dangerous product-safety advice and 96 are fine.
>
> - **Old check:** $TP=4$, $FP=10$, $FN=0$, $TN=86$
> - **New check:** $TP=1$, $FP=0$, $FN=3$, $TN=96$
>
> A teammate says, "Accuracy went from 90% to 97% and precision is now perfect. Ship it." What do you report?

> [!check]- Answer & Why  
> Recall fell from $4/4 = 100\%$ to $1/4 = 25\%$. The new check misses 3 of the 4 dangerous answers, so it should not replace the old one for this job.
>
> Accuracy rose because 10 false alarms disappeared, which outweighed the 3 newly missed failures: a net gain of 7 correct verdicts. Precision is $1/1$ because the only flagged row is truly bad. Neither number asks how many bad answers slipped through.
>
> An improved overall score does not rule out a serious loss in the group you care most about.

### Retention Anchors

**Core primitives**

- **Recall (TPR):** flagged share of the *truly bad*.
- **TNR:** passed share of the *truly good*.
- **Precision:** truly bad share of the *flagged*.
- **Accuracy:** correct share of *everything*.

**Causal edges**

- Flag more (keeping old flags) → recall holds or rises, and TNR holds or falls.
- Extra flags bad more often than the old precision → precision rises. Less often → it falls.
- Rare failures → recall has little weight in accuracy.

**Boundary conditions**

- The direction rules require the same rows, the same truth labels and all old flags kept.
- A zero denominator means the rate is undefined, not 0% or 100%.
- Human labels can be wrong too. Every rate here is measured *against those labels*.
- These are observed rates. With only 5 bad rows, a single verdict moves recall by 20 percentage points.
