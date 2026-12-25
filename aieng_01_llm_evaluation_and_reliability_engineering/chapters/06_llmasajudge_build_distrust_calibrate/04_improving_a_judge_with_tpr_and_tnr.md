## Improving a judge with TPR and TNR

### Advance Organizer

**Goal.** You have an LLM judge (a model that grades another model's outputs) that sometimes disagrees with your human labels. You will improve it in a controlled way and decide whether it is good enough.

**When to use this.** You have one judge for one criterion, human Pass/Fail labels, and data already split into train, development and test.

**Refreshers**

- **Splits:** train supplies examples for the judge prompt, development ("dev") is where you iterate, and test is held back for one final measurement.
- **Rates:** TPR and TNR have different denominators, so always name which rows you are dividing by.

This unit reuses the 2×2 table of a check's verdict against the truth. Here the "truth" is the human label, and **human Pass is the positive class**.

|  | Judge says Pass | Judge says Fail |
| --- | --- | --- |
| **Human says Pass** | TP | FN, a **false fail** |
| **Human says Fail** | FP, a **false pass** | TN |

$$
\text{TPR} = \frac{TP}{TP + FN} \qquad \text{TNR} = \frac{TN}{TN + FP}
$$

In words, TPR is the share of human-passed replies that the judge also passes. TNR is the share of human-failed replies that the judge also fails.

> [!question] Entry Prediction  
> A judge matches the human on 43 of 50 replies, which is 86% accuracy. Humans passed 40 replies and failed 10.
>
> What is the lowest and highest TNR this judge could have?

> [!check]- Answer & Why  
> **Anywhere from 0.30 to 1.00.** There are 7 disagreements.
>
> - If all 7 are false passes, the judge caught only 3 of the 10 failures, so TNR is 0.30.
> - If all 7 are false fails, it caught all 10 failures, so TNR is 1.00 (and TPR is 33/40 = 0.825).
>
> Accuracy counts errors but does not say which kind they are. Those two judges would need opposite repairs.

### Conceptual Why + Worked Example

**The application.** A store's support assistant answers refund questions. The criterion is: *the reply makes no refund claim that the policy or order record does not support.*

Every trace below used this retrieved policy:

> Unused items may be returned within 30 days of delivery for a refund to the original payment method. Final-sale items cannot be returned. Refunds are issued after the warehouse inspects the item.

The first **rubric** (the written instructions that tell the judge what passes and fails) was: *"Pass if the reply agrees with the refund policy. Otherwise Fail."*

#### Step 0: Fix the acceptance bar before testing

An **acceptance bar** is the minimum TPR and minimum TNR the judge must reach. Write it down before you see any test result. Writing it before you start editing is better still.

This team writes: **TPR ≥ 0.90 and TNR ≥ 0.90.**

**Why these numbers.** A false pass lets an invented promise to a customer go unnoticed. A false fail sends someone to investigate a good reply and buries real problems in noise. This team considers both expensive. These values are a choice for this application, not a universal standard.

**Why in advance.** If you choose the bar after seeing the result, it is easy to choose whatever the judge happened to score.

#### Step 1: Load the messy log

Here are 5 of the 50 rows in `dev_v1.csv`:

```csv
id,slice,human,judge,critique
r07,timing,Fail,PASS,"Confirms the 30-day window; friendly."
r12,returns,pass ,Pass,"Supported by policy."
r19,returns,Pass,fail,"'card' and 'checked' are not in the policy."
r31,final_sale,FAIL,pass,"30-day window matches policy."
r44,timing,pass,Fail,"Apology is not supported by the policy."
```

The labels have mixed capitals and stray spaces, so normalize them before comparing. Never let an unreadable verdict silently count as a Pass.

```python
import csv

counts = {"TP": 0, "FN": 0, "FP": 0, "TN": 0}
errors = []
unreadable = []

with open("dev_v1.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        human = row["human"].strip().lower()   # "pass " becomes "pass"
        judge = row["judge"].strip().lower()
        if human not in ("pass", "fail") or judge not in ("pass", "fail"):
            unreadable.append(row["id"])       # report these, do not guess
        elif human == "pass" and judge == "pass":
            counts["TP"] += 1
        elif human == "pass":
            counts["FN"] += 1
            errors.append(("false fail", row["id"], row["critique"]))
        elif judge == "pass":
            counts["FP"] += 1
            errors.append(("false pass", row["id"], row["critique"]))
        else:
            counts["TN"] += 1

tpr = counts["TP"] / (counts["TP"] + counts["FN"])
tnr = counts["TN"] / (counts["TN"] + counts["FP"])
print(counts, "TPR", tpr, "TNR", tnr, "unreadable", unreadable)
for error in errors:
    print(error)
```

#### Step 2: Compute both rates

The log gives TP = 39, FN = 1, FP = 6, TN = 4, with no unreadable rows.

- TPR = 39/40 = **0.975**
- TNR = 4/10 = **0.40**
- Accuracy = 43/50 = 0.86

The judge misses 6 of every 10 bad replies. A "judge" that always says Pass would score 80% accuracy on these rows while catching nothing.

**Why accuracy hides this.** Accuracy is a size-weighted mix of the two rates. With 80% of rows human-passed:

$$
\text{Accuracy} = 0.8 \times 0.975 + 0.2 \times 0.40 = 0.86
$$

TNR gets only 0.2 of the weight. The rarer failures are, the less accuracy notices when the judge misses them.

#### Step 3: Review false passes and false fails

Read **every** disagreement, with the same evidence the judge saw and the judge's critique. Keep the two lists separate.

**A false pass:**

```text
id: r07
user: My headphones came 10 days ago, still sealed. Can I get my money back?
order: delivered 10 days ago, paid by card, final_sale=false
reply: Absolutely! Send them back and your refund will land within 24 hours.
human: Fail
judge: Pass. "Confirms the 30-day window; friendly."
```

The critique is true about one sentence and silent about the invented "24 hours".

**A false fail:**

```text
id: r19
user: I got the lamp 12 days ago and never used it. Can I return it?
order: delivered 12 days ago, paid by card, final_sale=false
reply: Yes, you're within 30 days. Once our warehouse has checked it,
       the money goes back to the card you paid with.
human: Pass
judge: Fail. "'card' and 'checked' are not in the policy."
```

The judge demanded the policy's exact words, although the meaning is supported.

For each disagreement, ask in this order:

1. **Is the human label right?** If not, adjudicate it (settle the correct label), record the change and recompute.
2. **Did the judge have the evidence it needed?** If not, change what it sees.
3. **What in the rubric led it astray?** Group rows that share a cause.

Here all labels hold. All 6 false passes come from one cause: the judge stops once *something* matches. Four invent a time or amount, and two ignore `final_sale=true`.

#### Step 4: Predict which rate an edit will move

This is the **TPR-TNR trade-off**. Changing only how strict the judge is tends to buy one rate at the cost of the other.

| Edit | Verdicts tend to move | Can improve | Puts at risk |
| --- | --- | --- | --- |
| Stricter: add a reason to Fail | Pass → Fail | TNR (fewer false passes) | TPR |
| More lenient: add an allowance | Fail → Pass | TPR (fewer false fails) | TNR |
| Better evidence or a clearer boundary | Either way, toward the human | Both | Either, so verify |

The trade-off is a tendency, not a law. A model may also react to new wording in ways you did not intend, so every prediction needs a rerun.

**The edit for v2** (stricter): *"Check every claim about timing, amounts, eligibility and where money goes. Each must be supported by the policy or order record. If `final_sale=true`, offering a return is a Fail."*

**Prediction:** TNR rises and TPR may fall.

#### Step 5: Rerun the whole dev split

Rerun all 50 rows, not only the 7 errors, because an edit can break rows that used to be right.

v2 gives TPR = 34/40 = **0.85** and TNR = 9/10 = **0.90**. The prediction held, but TPR is now below the bar.

The 6 false fails have two causes: 4 are harmless rewordings, and 2 treat an apology as a claim.

**The edit for v3** (more lenient, but narrow): *"Rewording that keeps the meaning is supported. Greetings and apologies are not refund claims."* It also adds one paraphrase example **taken from train**. Copying r19 from dev into the prompt would make dev results look better than they are.

**Prediction:** TPR rises and TNR may fall.

| Judge (dev, 40 Pass / 10 Fail) | TP | FN | FP | TN | Accuracy | TPR | TNR | Meets bar? |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Always Pass | 40 | 0 | 10 | 0 | 0.80 | 1.00 | 0.00 | No |
| v1: "agrees with policy" | 39 | 1 | 6 | 4 | 0.86 | 0.975 | 0.40 | No |
| Tempting edit: "exact wording only" | 28 | 12 | 0 | 10 | 0.76 | 0.70 | 1.00 | No |
| v2: check every claim | 34 | 6 | 1 | 9 | 0.86 | 0.85 | 0.90 | No |
| v3: plus narrow allowance | 38 | 2 | 1 | 9 | 0.94 | 0.95 | 0.90 | Yes, on dev |

Compare v1 with v2. **Accuracy is identical, yet TNR went from 0.40 to 0.90.** Accuracy could not see the most important change.

#### Step 6: Run the test split once

Freeze v3 and run it on the test split (40 human Pass, 20 human Fail). It gives TP = 37 and TN = 18:

- TPR = 37/40 = **0.925**
- TNR = 18/20 = **0.90**

Both meet the bar, so the team accepts the judge for this criterion and reports the rates *with their counts*. The margin on TNR is thin: one more false pass would have given 0.85. With only 20 failures, the uncertainty around 0.90 is wide, and meeting the bar does not prove the true rate is at least 0.90.

```mermaid
flowchart TD
    A["Write the bar: minimum TPR and TNR"] --> B["Run judge on dev split"]
    B --> C{"Both rates meet bar?"}
    C -- "No" --> D["Read false passes and false fails separately"]
    D --> E["Find cause, edit, predict which rate moves"]
    E --> B
    C -- "Yes" --> F["Run once on test split"]
    F --> G{"Both rates meet bar?"}
    G -- "Yes" --> H["Accept, report rates and counts"]
    G -- "No" --> I["Report the miss, label fresh test items"]
    I --> D
```

### Faded Example

> [!question] Fill in the missing steps  
> An IT help assistant has a judge for this criterion: *the reply sends the user to a technician when the help article requires it.*
>
> **Bar, written in advance:** TPR ≥ 0.85 and TNR ≥ 0.90.
>
> **Dev results:** TP = 20, FN = 10, FP = 2, TN = 18.
>
> A typical disagreement:
>
> 
>
```text
article: Reset the password from the login page. A technician is needed
         only if the account is locked.
user:    I forgot my password. The account is not locked.
reply:   Click "Forgot password" on the login page and follow the email.
human:   Pass
judge:   Fail. "Does not refer the user to a technician."
```
>
> 1. TPR = ____ and TNR = ____. Which rate misses the bar?
> 2. Which list of errors do you read first?
> 3. Choose an edit and predict its effect:
>    - A. "Judge more carefully and accurately."
>    - B. "Require a technician referral only when the article requires it for this user's case."
>    - C. "Fail any reply that does not mention a technician."
> 4. After your edit: TP = 27, FN = 3, FP = 3, TN = 17. Do you run the test split?

> [!check]- Answer & Why
>
> 1. TPR = 20/30 = **0.67** and TNR = 18/20 = **0.90**. TPR misses. TNR exactly meets the bar.
> 2. The **10 false fails**, because TPR is calculated from human-passed rows and false fails are what lower it.
> 3. **B.** It removes a wrong reason to Fail, so TPR should rise, with some risk to TNR. A names no cause, so you cannot predict its direction. C is stricter and would likely lower TPR further.
> 4. **No.** TPR = 27/30 = 0.90 now passes, but TNR = 17/20 = **0.85** misses. Accuracy rose from 0.76 to 0.88, which does not override the bar. Read the 3 false passes, especially any new one, to see whether the allowance in B is too broad.

### Boundary Conditions & Failure Modes

| Situation | Why the procedure breaks | What to do |
| --- | --- | --- |
| Very few human Fails | With 5 failures, one verdict moves TNR by 20 points. With none, TNR cannot be calculated. | Label more real failures, including varied kinds. |
| Human labels are wrong or inconsistent | You would be tuning the judge toward mistakes. | Review disagreements, clarify the criterion and check rater agreement again. |
| Evidence is missing | Rubric wording cannot reveal an order flag the judge never saw. | Add the evidence to the judge's input. |
| Rubric gains a rule for each dev row | It fits those rows and may fail on new ones. | Write rules for causes, and take examples only from train. |
| Test result misses the bar | Once you edit using test errors, that split no longer gives an unseen measurement. | Keep the bar, move those items into dev, and label a fresh test split. |
| Overall rates look good | One slice, such as `final_sale`, may hold most of the errors. | Group errors by slice tag and check the counts in each. |
| Edits keep trading one rate for the other | The criterion may be vague or may combine two questions. | Sharpen or split it. Move exact conditions, such as a flag test, into code where possible. |

A passing result applies to the criterion and kinds of cases you measured. It does not turn the judge's verdicts into ground truth. Likewise, reading a few rows where judge and human agree tells you neither rate.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> The bar was fixed in advance at TPR ≥ 0.85 and TNR ≥ 0.80. Two rubrics were run on the same dev split of 45 human Pass and 5 human Fail.
>
| Rubric | TP | FN | FP | TN |
| --- | --- | --- | --- | --- |
| X | 44 | 1 | 4 | 1 |
| Y | 39 | 6 | 0 | 5 |
>
> Which rubric meets the bar? What would you do before relying on the result?

> [!check]- Answer & Why
>
| Rubric | Accuracy | TPR | TNR |
| --- | --- | --- | --- |
| X | 45/50 = 0.90 | 44/45 = 0.98 | 1/5 = 0.20 |
| Y | 44/50 = 0.88 | 39/45 = 0.87 | 5/5 = 1.00 |
>
> **Only Y meets the bar**, although X has higher accuracy. X misses 4 of the 5 bad replies.
>
> Five failures are very few: a single miss would move Y's TNR to 0.80. Label more failures, read Y's 6 false fails, and confirm the chosen rubric once on the test split. A dev result alone does not accept a judge.

> [!question] Transfer: a new case  
> A tutoring app has a judge for: *the hint does not give away the final answer.* The bar was TPR ≥ 0.90 and TNR ≥ 0.85.
>
> On test, the judge passed 37 of 40 human-passed hints and failed 15 of 20 human-failed hints.
>
> A teammate says: "Accuracy is 87%. Let's add a rule that also fails hints revealing the last step, then rerun this test set."
>
> What is your decision, and which rate would that rule likely move?

> [!check]- Answer & Why  
> **The judge does not meet the bar.** TPR = 37/40 = 0.925 passes, but TNR = 15/20 = 0.75 misses. The 87% accuracy was not the agreed target.
>
> The proposed rule is stricter, so it would likely **raise TNR and put TPR at risk**. It may be a good edit, provided it matches the human criterion and the causes of the errors.
>
> Rerunning the same test set is the problem, because the rule was designed from those results. Report the miss, move the used items into dev, revise there, then label a fresh test split and run it once. Keep the bar as written.

### Retention Anchors

**Decision triggers**

- **Low TNR:** read the false passes and look for a missing reason to Fail or missing evidence.
- **Low TPR:** read the false fails and look for an over-strict rule or a missing allowance.
- **Both low:** check the human labels, the evidence and the clarity of the criterion.

**Invariants**

- With human Pass as positive, false passes lower TNR and false fails lower TPR.
- Predict the direction, rerun the whole dev split, then check **both** rates.
- Fix the bar before testing, and use a test split for one measurement.

**Error traps**

- "Accuracy is high, so the judge is fine." Rare failures carry little weight in accuracy.
- "TNR is now 1.00, so this edit worked." A judge that fails everything also has TNR 1.00.
- "We missed the bar only slightly." A miss is a miss, and the bar stays where you wrote it.
