## Validity Threats and Error Analysis

### Advance Organizer

You can already version a test set, log every example, compute F1, bootstrap a confidence interval and run a permutation test. All of these take the test results at face value. This unit asks whether the results deserve that.

A **validity threat** is any reason a number may not mean what you say it means. "Our bot scores 90%" is meant to say "it will get about 90% of *new* questions right." Two things can break that claim:

| Threat | Plain meaning | Tool in this unit |
| --- | --- | --- |
| The score is inflated | Information about the test questions reached the system | Leak audit and dev/test discipline |
| The score hides something | One group of users is served badly inside a good average | Slice-based error analysis |

**Two refreshers**

- **The learning problem (ch00.it13):** training lowers a loss on training data, but what you care about is *generalization*, meaning performance on new data, which a held-out test set estimates.
- **Hypothesis tests (ch09.it04):** a permutation test asks how often random swapping of system labels would give a difference as large as the one observed, and a decision rule fixed in advance says what result would change your action.

**Words used throughout**

- **Prompt:** the text instructions given to a language model.
- **Example pairs:** sample questions with answers pasted into the prompt to show the model what you want.
- **Dev set** (development set, the validation set by another name): data you may look at as often as you like while making choices.
- **Test set:** data kept aside to judge the finished system.
- **Leak:** any route by which the test set influences the system it is judging.

> [!question] Entry Prediction  
> You write 20 prompts for a support bot and score each on the same 50 test questions. Unknown to you, all 20 prompts are equally good: each has a 70% chance of answering any new question correctly. You report the best of the 20 scores.
>
> Commit to two numbers: (a) roughly what will you report, and (b) what will that winning prompt score on 50 brand-new questions?

> [!check]- Answer & Why  
> (a) About **82%**. (b) About **70%**.
>
> Each score is true quality plus luck. Taking the maximum picks the prompt with the most luck on *these* 50 questions, and that luck does not carry over to new ones. You will reproduce this in Worked Example B.

---

### Intuition to Formalism (Concreteness Fading)

#### The scenario

A team fine-tunes a small model to answer a shop's customer questions. They report **90% on the test set**. You are asked to audit the number before the bot ships. You find that:

1. Some test questions look almost the same as training rows.
2. The prompt was chosen by trying many versions on the test set.
3. Nobody has checked which kinds of question fail.

Take them one at a time.

#### Worked Example A: finding near-duplicates

**Train-test contamination** means that test items, or close copies of them, appear in something that shaped the system: training rows, fine-tuning rows or example pairs in the prompt. A **near-duplicate** is a close copy that is not character-for-character identical.

**Step 1: normalize.** Lowercase the text and remove punctuation, so that trivial differences cannot hide a copy.

**Step 2: measure word overlap.** Treat the set of distinct words in one sentence as "predictions" and the set in the other as "truth", then take F1. With word sets $A$ and $B$, this simplifies to:

$$
\text{overlap F1}=\frac{2\,|A\cap B|}{|A|+|B|}
$$

Here $|A|$ is the number of words in $A$, and $A\cap B$ is the words found in both.

**Step 3: trace it by hand.** The training row is *"How do I return a damaged item?"* (7 distinct words).

| Test question | Words | Shared | Overlap F1 | What it really is |
| --- | --- | --- | --- | --- |
| T1: "how do i return a damaged item" | 7 | 7 | 14/14 = **1.00** | Exact copy after normalizing |
| T2: "How do I return an item that is damaged?" | 9 | 6 | 12/16 = **0.75** | Reworded copy |
| T3: "How do I return an unopened item?" | 7 | 5 | 10/14 = **0.71** | Different case, answer may differ |
| T4: "Can I get my money back for a broken product?" | 10 | 2 | 4/17 = **0.24** | Paraphrase (same meaning, other words) |

**Step 4: flag, then judge.** As a starting default, flag anything at 0.70 or higher for a human to read. This catches T1 and T2. It also flags T3, a possible false alarm. It **misses T4**. Word overlap sees shared spelling, not shared meaning, so a low score never proves that a test item is clean.

**Step 5: run it.**

```python
import string

def words(text):
    # keep every character that is not punctuation, then split on spaces
    kept = "".join(ch for ch in text.lower() if ch not in string.punctuation)
    return kept.split()

def overlap_f1(a, b):
    A, B = set(words(a)), set(words(b))     # set = distinct words only
    if len(A) + len(B) == 0:
        return 0.0
    return 2 * len(A & B) / (len(A) + len(B))   # & = words in both

def audit(train_rows, test_rows, threshold=0.7):
    flags = []
    for t in test_rows:
        for r in train_rows:                # every test item against every row
            s = overlap_f1(t, r)
            if words(t) == words(r):
                flags.append(("exact", t, r, s))
            elif s >= threshold:
                flags.append(("near", t, r, s))
    return flags

train = ["How do I return a damaged item?"]
test = ["how do i return a damaged item",
        "How do I return an item that is damaged?",
        "How do I return an unopened item?",
        "Can I get my money back for a broken product?"]
assert [f[0] for f in audit(train, test)] == ["exact", "near", "near"]
```

Run the same audit against the example pairs in the prompt and against the dev set.

**Step 6: repair.** Put each *family* of related items (all rewordings of one question, all messages from one customer case) entirely on one side of the split. Then retrain, and give the cleaned test set a new version number. A human or a source record must assign families where word overlap fails, as with T4.

> [!question] Faded Example A  
> Training row: *"What is the warranty period for blenders?"*  
> Test item: *"What is the warranty period for toasters?"*  
> Compute the overlap F1. Is it flagged at 0.70? What must you check before calling it a leak?

> [!check]- Answer & Why  
> Each has 7 words and they share 6, so F1 = 12/14 ≈ **0.86**. It is flagged.
>
> Check whether the **answers** differ and what the test is meant to measure. If blenders and toasters have different warranties, the training row does not hand over the answer, but the two share a template. If the claim is "handles new kinds of question", keep the whole template family on one side. The score only raises a candidate; the judgment is yours.

#### Worked Example B: choosing on the test set

No test question has to be copied for a leak to happen. Choosing by test score is enough.

Take the smallest case: **2 prompts**, **2 test questions**, and each prompt truly has a 1/2 chance on each question, all independent.

One prompt scores 0, 0.5 or 1 with probabilities 1/4, 1/2 and 1/4. Now keep the better of two prompts:

| Best score | How it happens | Probability |
| --- | --- | --- |
| 0 | Both score 0: $(1/4)^2$ | 1/16 |
| 0.5 | Neither scores 1, $(3/4)^2=9/16$, minus the row above | 8/16 |
| 1 | Everything else: $1-9/16$ | 7/16 |

$$
E[\text{best}]=0\cdot\tfrac{1}{16}+0.5\cdot\tfrac{8}{16}+1\cdot\tfrac{7}{16}=\tfrac{11}{16}\approx 0.69
$$

The true accuracy is 0.50. The reported number averages 0.69, although neither prompt is any better than the other.

Now scale up to the Entry Prediction by simulation:

```python
import random

def score(rng, n, p):
    right = 0
    for _ in range(n):
        if rng.random() < p:      # "correct" with probability p
            right += 1
    return right / n

def experiment(k, n=50, p=0.70, trials=2000, seed=0):
    rng = random.Random(seed)     # fixed seed = repeatable run
    sum_best = sum_fresh = 0.0
    for _ in range(trials):
        best = 0.0
        for _ in range(k):        # try k equally good prompts
            best = max(best, score(rng, n, p))
        sum_best += best
        sum_fresh += score(rng, n, p)   # winner on new questions
    return sum_best / trials, sum_fresh / trials

for k in (1, 5, 20, 100):
    best, fresh = experiment(k)
    print(k, round(best, 3), round(fresh, 3))
```

| Prompts tried | Average reported (best) | Average on new questions |
| --- | --- | --- |
| 1 | 0.700 | 0.698 |
| 5 | 0.775 | 0.700 |
| 20 | 0.816 | 0.699 |
| 100 | 0.852 | 0.699 |

The more you try, the larger the gap, while real quality never moves. This simulation is idealized. Real prompts tend to succeed and fail on the same questions, which usually shrinks the gap without removing it, and some prompts really are better than others.

> [!question] Faded Example B  
> Three equally good prompts, **one** test question, each with a 1/2 chance. What is the expected best score?

> [!check]- Answer & Why  
> The best is 0 only if all three fail: $(1/2)^3=1/8$. So it is 1 with probability **7/8**, and the expected best score is 0.875 against a true 0.50.
>
> More candidates and fewer questions give luck more room.

#### Representation: where information is allowed to flow

```mermaid
flowchart LR
    DEV[("Dev set")] -->|"allowed: look and iterate"| CH["Choices: prompt, settings, checkpoint"]
    TR["Training rows"] --> SYS["Frozen system"]
    EX["Example pairs in prompt"] --> SYS
    CH --> SYS
    SYS -->|"evaluate"| SC["Test score"]
    TE[("Test set")] --> SC
    TE -.->|"LEAK: copies"| TR
    TE -.->|"LEAK: copies"| EX
    TE -.->|"LEAK: choosing by score"| CH
```

Solid arrows are legitimate. Every dashed arrow lets the test set shape what it is judging.

#### The abstract rule

> **A test score estimates performance on new data only if nothing about the system depended on that test data.** Not weights, not prompt text, not settings, not which checkpoint or model you kept.

**Dev/test discipline for prompts** puts that rule into practice:

1. **Split first**, keeping each family on one side.
2. **Freeze the test set**, give it a version, and audit it for copies.
3. **Iterate on dev only.** Read failures, edit prompts, compare as often as you like.
4. **Write down** the final prompt, model, settings and decision rule in the run manifest.
5. **Run the test** and report what you get.
6. **If you then change anything because of what you saw**, that test set has become dev data. Get a fresh test set for the next claim.

#### Worked Example C: slicing before fixing

A **slice** is a group of examples that share a property, such as topic, language or question length. **Slice-based error analysis** scores each group separately and then reads the failures in the weak ones. Because you will act on what you read, do it on **dev**.

The team's dev set has 200 questions:

| Slice | Size $n_s$ | Correct | Accuracy | Weight $n_s/N$ | Contribution |
| --- | --- | --- | --- | --- | --- |
| Shipping | 80 | 76 | 0.95 | 0.40 | 0.38 |
| Returns | 100 | 90 | 0.90 | 0.50 | 0.45 |
| Warranty | 20 | 8 | **0.40** | 0.10 | 0.04 |
| **All** | 200 | 174 | **0.87** | 1.00 | **0.87** |

The overall score is a weighted mean of the slice scores:

$$
\text{accuracy}=\sum_s \frac{n_s}{N}\,\text{accuracy}_s
$$

A small weight lets a terrible slice barely move the total. Warranty customers get a wrong answer 60% of the time, behind a headline of 87%.

**Check the noise.** The standard error of a proportion $p$ from $n$ independent items is $\sqrt{p(1-p)/n}$. For warranty it is $\sqrt{0.4\times0.6/20}\approx0.11$. A rough range of two standard errors each side is 0.18 to 0.62. That is crude for 20 items, but even the top of it is far below 0.87.

**Read the failures before proposing a fix.** Tag each of the 12 warranty failures with an observed cause:

| Observed cause | Count | What it calls for |
| --- | --- | --- |
| Gives the return window instead of the warranty period | 7 | Change the prompt or add training data |
| Correct fact, but exact match rejects the wording | 3 | Fix the **scorer** |
| The reference answer itself is wrong | 2 | Fix the **data** |

Five of the 12 "model failures" are problems with the evaluation. Retraining first would have aimed at the wrong target for those five.

> [!question] Faded Example C  
> A dev set has: Billing 45/50 correct, Login 36/40, Data export 3/10.
>
> 1. Compute the overall accuracy from weights and slice scores.
> 2. Compute the standard error of the export slice.
> 3. If export alone rose to 0.90, what would the overall score be?
> 4. What do you do before proposing a fix?

> [!check]- Answer & Why
>
> 1. $0.5(0.90)+0.4(0.90)+0.1(0.30)=0.45+0.36+0.03=$ **0.84**.
> 2. $\sqrt{0.3\times0.7/10}\approx$ **0.145**. The estimate is very rough, so collect more export examples.
> 3. $0.84+0.1\times(0.90-0.30)=$ **0.90**. The headline moves only 6 points although export users' experience changes completely.
> 4. **Read the 7 export failures** and tag causes, because the scorer or the reference answers may be at fault.

---

### First-Principles Mechanism & Misconceptions

#### Why selection leaks

Each observed score can be pictured as:

$$
\text{observed score}=\text{true quality}+\text{luck on these particular items}
$$

For one system chosen *without* seeing the items, luck is as likely to help as to hurt, and it averages out. The estimator is unbiased. Once you keep whichever candidate scored highest, you favor positive luck, and the estimator is biased upward. Gradient descent is one way of fitting a system to data. Trying options and keeping the winner is another.

> [!question] Predict → Refute → Repair (1)  
> A colleague says: "Tuning the prompt on the test set is fine. No weights changed, so the model learned nothing from the test data." **Predict:** is the reported score still trustworthy? Why or why not?

> [!check]- Answer & Why  
> **Refute:** No. The model's weights learned nothing, but the **system** did, and the system is weights *plus* prompt plus settings. You were the optimizer, the prompt was the parameter and test accuracy was the objective. The simulation showed about 12 points of inflation with no weight anywhere in it.
>
> **Repair:** Tune on dev, freeze, then test. If the test set already guided the prompt, there is no reliable correction to subtract. Collect a fresh test set.

> [!question] Predict → Refute → Repair (2)  
> Version 2 of the bot scores 0.885 on the same 200 dev questions, up from 0.87. A colleague says: "The average went up, so every group of customers is better off." **Predict** whether that follows.

> [!check]- Answer & Why  
> **Refute:** It does not. Here is what happened:
>
| Slice | v1 | v2 |
| --- | --- | --- |
| Shipping (80) | 0.95 | 0.975 |
| Returns (100) | 0.90 | 0.95 |
| Warranty (20) | 0.40 | **0.20** |
| All (200) | 0.87 | **0.885** |
>
> Gains in the two large slices outweigh a halving in the small one.
>
> **Repair:** Report slice sizes and slice scores beside the average. Compare v1 and v2 item by item within warranty, and collect more warranty items, since 8 versus 4 correct is thin evidence. Put any minimum per-slice requirement into the decision rule **before** the test run.

#### Boundary conditions

- **Pretraining contamination may be impossible to rule out.** *Pretraining* is the large initial training a model received before you got it. If its data is undisclosed, you cannot search it. A model that completes a test item word for word is a warning sign, but failing to do so proves nothing. Newly written private questions, or questions about events after the model's training ended, lower the risk without removing it. State this limit in your report.
- **More test data does not cure a leak.** It shrinks the standard error, which measures noise, and leaves bias in place. You can get a very narrow confidence interval around the wrong number.
- **Some repetition is real use.** If customers will ask the very same questions that appear in training, the overlap reflects deployment. Report "seen before" and "new" as two slices, and do not call the first one generalization.
- **Many slices produce false alarms.** Check 40 slices and some will look bad by luck (the multiple comparisons problem). A slice discovered by browsing is a hypothesis to confirm on fresh items.
- **Slices need labels.** You cannot report a group you never recorded, so save properties in the per-example log.

---

### Contrasting Cases

| Situation | Leak? | Deciding reason |
| --- | --- | --- |
| Try 30 prompts on dev, freeze one, run test | No | The test set influenced no choice |
| Try 30 prompts on test, report the best | **Yes** | Chosen by test score |
| A test question is pasted in as an example pair | **Yes** | The answer is handed to the model |
| Rerun the identical frozen setup on test after a crash | No | Nothing changed because of results |
| Read test failures, edit the prompt, rerun on the same test | **Yes** | That set is now dev data |
| Train and test both cover returns, with different questions and answers | Not by itself (non-example) | A shared topic is normal; a copied item or answer is not |

The test for every row is the same: **did something about these test items reach the system or the choice of system?**

---

### Exit Check (Unassisted Production)

Answer from memory before opening any block.

> [!question] 1. Mechanism recall  
> In three sentences or fewer, explain why picking the best of many prompts on a test set inflates its score even if all weights are frozen.

> [!check]- Answer & Why  
> Each score mixes true quality with luck specific to those items. Keeping the maximum preferentially keeps good luck, which will not repeat on new data. The choice depended on the test set, so its score is no longer an unbiased estimate.
>
> A complete answer names **luck**, **selection** and **failure to carry over**.

> [!question] 2. Discrimination  
> Which of these threaten validity, and how?  
> (a) The dev score is higher than the test score after 50 rounds of prompt edits on dev.  
> (b) Three checkpoints are compared on test and the best is shipped with that score.  
> (c) A test set has 500 items, 12 of which are reworded training rows.  
> (d) Overall accuracy is 0.93, and no property was logged for any item.

> [!check]- Answer & Why
>
> - (a) **Not a test leak.** A dev score is expected to be optimistic because you chose with it, which is why the test set exists.
> - (b) **Leak by selection.** Choose the checkpoint on dev.
> - (c) **Contamination.** Remove the family overlap, preferably from training followed by retraining, and re-version. Dropping test items instead changes what the test covers, so say so.
> - (d) **Hidden weakness**, not a leak. Without properties you cannot tell whether some group fails.

> [!question] 3. Novel transfer  
> A CNN detects a lung condition from X-rays. There are 5,000 images from 800 patients, split at random **by image**. Training stops at whichever epoch scores best on test. Accuracy is 0.97. List the problems, the fixes, and two slices you would examine.

> [!check]- Answer & Why
>
> - **Patient leakage:** images of one patient land on both sides, so the network can recognize the person's anatomy instead of the disease. Exact-match checks miss this. **Split by patient.**
> - **Selection leakage:** the epoch was chosen on test. **Use dev for early stopping.**
> - **Slices:** for example scanner or hospital, age group, or mild versus severe cases, each reported with its size.
>
> Expect the honest score to be lower, though you cannot say by how much without rerunning.

> [!question] 4. Implement it  
> Write `slice_report(rows)`, where `rows` is a list of `(slice_name, correct)` pairs and `correct` is 0 or 1. Return the overall accuracy and a dictionary mapping each slice to `(accuracy, size)`. Add at least two `assert` checks.

> [!check]- Answer & Why
>
> 
>
```python
def slice_report(rows):
    total, right = {}, {}
    for name, correct in rows:
        total[name] = total.get(name, 0) + 1      # get(name, 0): start at 0
        right[name] = right.get(name, 0) + correct
    report = {}
    for name in total:
        report[name] = (right[name] / total[name], total[name])
    overall = sum(right.values()) / sum(total.values())
    return overall, report

rows = [("a", 1)] * 9 + [("a", 0)] + [("b", 0)] * 2
overall, report = slice_report(rows)
assert report["a"] == (0.9, 10)
assert report["b"] == (0.0, 2)
assert overall == 9 / 12
```
>
> Returning **size** with accuracy matters because 0.0 on 2 items and 0.0 on 2,000 items justify very different conclusions. Averaging the two slice accuracies would give 0.45 instead of the true 0.75.

> [!question] 5. Spiral link (ch00.it13 and ch04.it04)  
> A fine-tuned model scores 0.99 on train and 0.98 on a test set later found to be full of near-duplicates. A permutation test against the old model gives p = 0.001. What can you conclude about the generalization gap and about the improvement?

> [!check]- Answer & Why  
> **The small gap is uninformative.** A generalization gap compares seen data with unseen data, and much of this "unseen" data had been seen. Memorization alone could produce it.
>
> **The p-value does not rescue the claim.** It indicates that the difference on *these items* is unlikely to come from random label swapping. It says nothing about why the difference exists, and recall of copied items is one possible reason.
>
> Clean the split, retrain and evaluate again. The same logic applies to early stopping: the data that decides when to stop is dev data, whatever its file is called.

---

### Retention Anchors

**Primitives**

- **Train-test contamination:** test items or close copies shaped the system.
- **Dev/test discipline:** choose on dev, freeze, then test.
- **Slice-based error analysis:** score groups, show sizes, read failures, then fix.

**Causal edges**

- Choose by a score → favor its luck → that score is inflated.
- Related items split across train and test → recall looks like generalization.
- Small slice → small weight → a serious failure barely moves the average.
- Test results change a choice → the test set becomes dev data.

**Refuted**

- ✗ "No weights changed, so tuning on test is fine." Prompts are fitted too.
- ✗ "A high average means everyone is served well." An average is a weighted mix and can rise while a slice falls.

**Limit to remember:** an audit can find contamination, but it cannot certify its absence, especially for undisclosed pretraining data.
