## A Taxonomy of Leakage

### Advance Organizer

**Where this fits.** You can already split data, cross-validate and read a confusion matrix. All of those produce a **score**, a number saying how good a model is. This unit asks whether you can believe that number.

**The problem.** A model is built in one setting (a historical table) and used in another (new cases, answers unknown). The real use is called **deployment**. A **leak** is any route by which the evaluation gets information that deployment will not have. A leaky score describes an easier task than the real one.

**What you need first:**

| Prerequisite | One-line refresher |
| --- | --- |
| Data as matrices (ch01.it01) | Each row of $X$ is one case, each column is one feature, and $y$ holds the answers. |
| Leak-safe scaling (ch03.it03) | The mean and standard deviation used for standardization come from training rows only. |
| Validation and cross-validation (ch04.it02) | Performance is judged on rows that did not help fit the model. |
| Confusion matrix (ch06.it01) | It counts true positives (TP), false positives (FP), false negatives (FN) and true negatives (TN). |

**Five words used throughout:**

- A **graded row** is a row whose prediction counts toward the score (a validation or test row).
- The **prediction moment** is the instant in deployment when the model must give its answer.
- A **schema** is the list of columns and what each one means.
- A **pipeline** is the ordered list of steps from the raw table to the score.
- An **entity** is the real thing a row is about, such as a patient or a machine.

All scenarios and data in this unit are invented for teaching.

> [!question] Entry Prediction  
> A clinic builds a model that predicts, **at the moment a patient is discharged**, whether that patient will be readmitted within 30 days. You check carefully: no row appears in both training and test. The test AUC is 0.99.
>
> Choose one and write down your reason:  
> (a) Excellent model.  
> (b) Leak-free, though surprisingly good.  
> (c) You cannot yet say it is leak-free.

> [!check]- Answer & Why  
> **(c).** You ruled out one leak, a row appearing on both sides. A column might still record something that happened after discharge. The same patient might have other visits in training. A preparation step might have used the test rows. The high AUC is a reason to look harder. The four worked examples below show each route.

---

### Intuition to Formalism (Concreteness Fading)

We start with four small cases you can compute by hand. The general rule comes after them.

#### Worked Example 1: Target leakage (the column knows the answer)

The clinic's table has a column `case_review_flag`, described as "1 if the review team has a file on this stay." You ask how files get opened. The team opens one **when a discharged patient comes back within 30 days**.

The model learned from training rows the rule "predict readmission if the flag is 1." Here are 10 graded stays, 2 of which were readmitted.

| Setting | Flag values | TP | FP | FN | TN | Accuracy | Recall |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Historical test table | 1 for the 2 readmitted | 2 | 0 | 0 | 8 | 10/10 | 2/2 |
| Deployment, at discharge | 0 for everyone | 0 | 0 | 2 | 8 | 8/10 | 0/2 |

**Why the change?** At discharge nobody has come back yet, so no file exists. The model predicts "no" every time. That matches the always-"no" baseline and finds none of the patients you care about.

**Target leakage** means a feature carries information that comes from the answer, or from consequences of the answer, and would not be available at the prediction moment.

**Repair:** drop the column. If the database keeps a history, you may instead use the value exactly as it stood at discharge.

> [!question] Checkpoint 1  
> Another column, `prior_admissions`, counts the patient's admissions **before** this stay. It predicts readmission very well. Is it target leakage?

> [!check]- Answer & Why  
> No. It is known at discharge and does not depend on what happens next. Strong predictive power does not make a column a leak. Availability and origin decide it.

#### Worked Example 2: Preprocessing contamination (the graded rows help prepare themselves)

**Preprocessing** means any computation or choice made on the data before the model is fitted: scaling, filling gaps, choosing which columns to keep.

Suppose you keep **one** of three yes/no columns, whichever agrees most often with the answer, and then predict "answer = that column's value." The three columns are random noise. Rows 1–4 are for training and rows 5–8 are graded.

| Row | 1 | 2 | 3 | 4 | **5** | **6** | **7** | **8** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| answer $y$ | 1 | 0 | 1 | 0 | **1** | **1** | **0** | **0** |
| column c1 | 1 | 0 | 1 | 0 | **0** | **1** | **1** | **0** |
| column c2 | 1 | 0 | 1 | 1 | **1** | **1** | **0** | **0** |
| column c3 | 0 | 0 | 1 | 1 | **1** | **0** | **0** | **1** |

Now count agreements.

| Column | Training rows only | All 8 rows | Accuracy on graded rows |
| --- | --- | --- | --- |
| c1 | **4/4** | 6/8 | 2/4 |
| c2 | 3/4 | **7/8** | 4/4 |
| c3 | 2/4 | 4/8 | 2/4 |

- **Honest procedure:** choose with training rows, so you pick c1. The score is 0.5.
- **Contaminated procedure:** choose with all rows, so you pick c2. The score is 1.0.

The model never "trained on" rows 5–8 in the usual sense. Their answers still decided which column it uses.

**Preprocessing contamination** means a number or choice used to prepare the data was computed with help from graded rows.

**Repair:** set the graded rows aside first. Compute every number and make every choice from training rows only, then apply the results unchanged to the graded rows.

**Why many columns make this worse.** Assume $n$ graded rows and $d$ columns of independent fair coin flips. One column matches all $n$ answers with probability $(1/2)^n$. The chance that **at least one** column does so is

$$
1-\left(1-2^{-n}\right)^{d}
$$

For $n=10$ and $d=1000$ this is about $0.62$. A selection step that sees the graded answers can find such a column. On new rows that column is still a coin flip.

> [!question] Checkpoint 2  
> Training values of a feature are 2, 4, 6, 8. One graded row has value 20. What mean do you get from training rows, and from all rows? What has gone wrong with the second?

> [!check]- Answer & Why  
> Training mean: $20/4=5$. All-row mean: $40/5=8$. In the second case the graded row helped build the ruler used to measure it. It looks 12 above average instead of 15. In deployment a future value cannot move a mean that was computed before it arrived.

#### Worked Example 3: Group leakage (the model recognizes the person)

Four patients each have two visits. The only feature is height in cm. Assume height has no real link to readmission here; it only helps tell patients apart. The model is **1-nearest-neighbor**: it copies the answer of the training row with the closest height ($k=1$).

| Patient | Heights at the two visits | Readmitted |
| --- | --- | --- |
| A | 150, 151 | 1 |
| B | 160, 161 | 0 |
| C | 170, 171 | 1 |
| D | 180, 181 | 0 |

- **Visits mixed:** train on each patient's first visit and grade the second. Height 151 finds 150, which is the same person. This repeats for everyone, giving 4/4.
- **Patients kept apart:** train on A and B, grade C and D. All four graded heights are closest to 161 (patient B, answer 0). C's two visits are wrong and D's two are right, giving 2/4.

```python
rows = [  # (patient, height_cm, readmitted)
    ("A", 150, 1), ("A", 151, 1), ("B", 160, 0), ("B", 161, 0),
    ("C", 170, 1), ("C", 171, 1), ("D", 180, 0), ("D", 181, 0),
]

def nearest_label(train, height):
    best = train[0]
    for row in train:
        if abs(row[1] - height) < abs(best[1] - height):
            best = row
    return best[2]

def accuracy(train, graded):
    correct = 0
    for patient, height, label in graded:
        if nearest_label(train, height) == label:
            correct += 1
    return correct / len(graded)

assert accuracy(rows[0::2], rows[1::2]) == 1.0   # visits mixed (every other row)
assert accuracy(rows[:4], rows[4:]) == 0.5       # patients kept apart
```

The results above are traced by hand; the `assert` lines let you confirm them by running the code.

**Group leakage** means rows from the same entity sit on both the training and graded sides, although deployment will face entities the model has not seen.

**Repair:** put all rows of one entity on the same side.

> [!question] Checkpoint 3  
> The clinic will use a model **only** on long-term patients whose earlier visits are already in its training data. Is sharing patients between training and graded rows still group leakage?

> [!check]- Answer & Why  
> No. Recognizing a known patient is something deployment can really do. Keeping patients apart would measure a different task. You must still ensure that training visits come **before** graded visits, which is the next leak.

#### Worked Example 4: Temporal leakage (the model sees the future)

A clinic wants to forecast next week's visit count. The model averages the counts of the **two training weeks nearest in time** ($k=2$).

| Week | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Visits | 10 | 20 | 30 | 40 | 50 |

| Evaluation | Training weeks | Graded week | Prediction | Absolute error |
| --- | --- | --- | --- | --- |
| Hide a middle week | 1, 2, 4, 5 | 3 | $(20+40)/2=30$ | 0 |
| Forecast the next week | 1, 2, 3, 4 | 5 | $(30+40)/2=35$ | 15 |

Both use four training weeks. The first looks perfect because it has a neighbor on **each side**, including the future. A real forecast only has the past.

**Temporal leakage** means a training row or feature value uses information from later than the prediction moment allows.

**Repair:** for each graded row, everything used to predict it must have existed by its prediction moment. This includes training **answers**. A 30-day readmission "no" is not known until 30 days have passed. A model built on June 30 therefore cannot yet have a confirmed "no" for a patient discharged on June 15.

> [!question] Checkpoint 4  
> A feature is "number of visits by this patient in 2025," computed on December 31, 2025. The prediction moment is a discharge in March 2025. What is wrong?

> [!check]- Answer & Why  
> It counts visits from April to December, which had not happened in March. Those may include the very readmission you are predicting, so it can be target leakage too. Repair it by counting only visits dated before the March discharge.

#### Representation: where each leak enters

Solid arrows are allowed flows of information. Dotted lines are leaks.

```mermaid
flowchart LR
    T["Raw table"] --> TR["Training rows"]
    T --> GR["Graded rows"]
    TR --> P["Preparation numbers and choices"]
    TR --> M["Fitted model"]
    P --> M
    P --> Y["Prediction"]
    M --> Y
    GR -->|"features"| Y
    Y --> S["Score"]
    GR -->|"answers, for grading only"| S
    GR -. "preprocessing contamination" .-> P
    GR -. "group leakage: same entity" .- TR
    F["Facts from the future"] -. "temporal leakage" .-> TR
    F -. "temporal leakage" .-> GR
    A["Answer and its consequences"] -. "target leakage" .-> GR
```

#### The abstract rule

For a graded row $i$, collect two lists:

- $U_i$: everything **used** to produce its prediction (its feature values, the training rows, the preparation numbers and choices).
- $D_i$: everything deployment would legitimately **have** at that prediction moment for such a case.

> **Invariant:** every item in $U_i$ must also be in $D_i$.

| Leak | Diagnostic question | Repair |
| --- | --- | --- |
| Target | Would this value exist, as is, if nobody knew the answer yet? | Drop it or rebuild it as of the prediction moment. |
| Preprocessing contamination | Did any graded row help compute this? | Compute from training rows only. |
| Group | Will deployment have seen this entity before? | If not, keep each entity on one side. |
| Temporal | Had this happened, and was it recorded, by then? | Use only what was already known. |

These are four **lenses**, and they can overlap. One flaw may earn two labels, as in Checkpoint 4.

---

### First-Principles Mechanism & Misconceptions

#### Why leakage distorts a score

You use a held-out score to estimate **expected risk on unseen data**. That estimate relies on two conditions:

1. The graded rows had no part in building the predictor.
2. The graded rows are presented as deployment would present them.

Contamination breaks condition 1. Target leakage breaks condition 2. Group and temporal leaks can break either or both. When a condition fails, your score estimates the risk of an **easier task**, so it is a biased estimator of deployed performance.

**Cross-validation does not automatically help.** Let $R$ be the true deployed score and suppose each of $k$ rounds has expected score $R+b$, where $b$ is the bias from a leak. By linearity of expectation,

$$
E\left[\frac{1}{k}\sum_{j=1}^{k}S_j\right]=\frac{1}{k}\sum_{j=1}^{k}(R+b)=R+b
$$

Here $S_j$ is the score from round $j$. Averaging can reduce random wobble, but the bias $b$ remains. A leaky column is present in every round.

**How big is $b$?** It depends on how much useful information crosses over. It can be large, as in Example 2, or exactly zero. For unpenalized linear regression with an intercept, rescaling a feature does not change the predictions, so computing the scaling numbers on all rows changes nothing there. With an L2 penalty or a multi-feature distance, it can change predictions. Follow the training-only rule in every case, so that safety does not depend on which model you pick later.

#### Misconception 1: "Leakage only means test rows appearing in training"

> [!question] Predict  
> A teammate writes a check confirming that no row is in both sets. It passes. They declare the evaluation leak-free. Which of the four worked examples would this check catch?

> [!check]- Answer & Why  
> **Refute:** none of them as built. In Examples 1, 2, 3 and 4 the training and graded rows are different rows.
>
> **Repair:** track **information**, not only rows. Ask the four diagnostic questions. A copied row is one crude leak among many.

#### Misconception 2: "A surprisingly high score is a success"

> [!question] Predict  
> Model 1 scores AUC 0.99. Model 2 scores AUC 0.70. A teammate says Model 1 should be audited and Model 2 is safe. Are they right?

> [!check]- Answer & Why  
> **Refute:** only half right. A score far above what the problem plausibly allows is a warning, so audit Model 1. A modest score clears nothing: a leak can lift a useless 0.50 to an ordinary-looking 0.70. A high score also does not **prove** a leak, since some tasks are easy.
>
> **Repair:** audit the columns, the pipeline and the collection history **whatever the score**. Treat surprise as a reason to audit first and celebrate later.

#### Boundary: some leaks cannot be seen in code or scores

A column is called `ward`. Consider two possible collection histories.

- **History 1:** `ward` is written at admission and never changed.
- **History 2:** the database overwrites `ward` with the patient's **latest** ward. For returning patients it reflects the readmission.

Both histories could produce the same table, value for value. Run the same code on it and you get the same score. A check that reads only the table and the code therefore gives the same output in both cases. Only one case has a leak, so that check cannot be right in both.

To find such leaks, ask the people who collect the data:

- Who writes each column, and when?
- Can it be overwritten later?
- How were rows chosen for this table?
- Can one entity appear under two IDs?

---

### Faded Example

A factory predicts, **at the start of each shift**, whether a machine will break during that shift. The same fixed set of machines will be used in deployment.

The pipeline is:

1. Fill missing temperatures with the average over the whole table.
2. Set aside a random 20% of rows as the test set.
3. Fit a model and compute the score.

**Step 1 (done for you).** The prediction moment is the start of the shift.

**Step 2 (done for you).** `temperature_at_start` is read when the shift begins, so it is available. The **column** is fine.

> [!question] Step 3 (your turn)  
> Column `repair_minutes` is the total repair time logged during that shift. Name the leak, the distortion and the repair.

> [!check]- Answer & Why  
> **Target leakage**, and also temporal. Repair time is largely a consequence of breaking, and it is logged after the shift starts. The test score can look far better than deployment, where this shift's repair time is not yet known. Drop it. Repair minutes from **earlier** shifts would be legitimate.

> [!question] Step 4 (your turn)  
> Examine pipeline step 1.

> [!check]- Answer & Why  
> **Preprocessing contamination.** Test temperatures help compute the fill value. It also uses later shifts to fill earlier gaps. Compute the average from training readings that existed by then. The size of the effect on the score cannot be told from this description.

> [!question] Step 5 (your turn)  
> Examine pipeline step 2. Is it group leakage, temporal leakage, both or neither?

> [!check]- Answer & Why  
> **Temporal.** A random split lets the model learn from shifts that happen after a graded shift. It is **not** group leakage merely because machines appear on both sides, since deployment uses those same machines. Repair it so that every training shift, with its outcome, finished before the graded shifts began.

---

### Contrasting Cases

Each pair looks similar. The **use** or the **timing** separates them.

| Situation | Verdict | Deciding fact |
| --- | --- | --- |
| Admission count up to discharge | No leak | Known at the prediction moment |
| Admission count for the whole year | Temporal leak | Includes later events |
| Same patient on both sides; deployment serves new patients | Group leak | Deployment cannot recognize them |
| Same patient on both sides; deployment serves returning patients, past to future | No group leak | Recognition is realistic |
| Using weeks 2 and 4 to forecast week 3 | Temporal leak | Week 4 does not exist yet |
| Using weeks 2 and 4 to fill in a lost week 3 record, a month later | No leak | The task is reconstruction, and week 4 is available |

The last two rows use identical arithmetic. You cannot judge a leak without stating the prediction moment.

---

### Exit Check (Unassisted Production)

Answer each on paper before opening the key.

> [!question] 1. Mechanism recall  
> Explain why a held-out score can overstate performance even when no graded row is in training. Then explain why 10-fold cross-validation need not fix it.

> [!check]- Answer & Why  
> The score is trustworthy only if everything used for a prediction would be available in deployment. Answer-derived columns, shared preparation, shared entities or future facts can break this without copying any row. If every round shares the flaw, every round is biased, and the average of equally biased scores keeps that bias.

> [!question] 2. Discrimination  
> Label each: target, contamination, group, temporal, more than one, or no leak.
>
> - A. Before splitting, columns unrelated to the answer across all rows are deleted.
> - B. Several X-rays per patient are split at random. The product is for new patients.
> - C. At the start of each day you predict that day's sales. One feature is average sales over the 7 days centered on that day.
> - D. A credit rating recorded on the application date strongly predicts loan default. The prediction moment is application.

> [!check]- Answer & Why
>
> - **A: contamination.** Graded answers influenced which columns survived.
> - **B: group.** The model can match anatomy to a patient it has already seen.
> - **C: target and temporal.** The window includes the day's own sales (the answer) and three later days.
> - **D: no leak**, as described. It exists at the prediction moment. You should still confirm that the stored value was never overwritten.

> [!question] 3. Novel transfer  
> A support desk predicts, **when a ticket arrives**, whether it will later be escalated (passed to senior staff). The model will serve both new and existing customers.
>
> - `assigned_team`: the team currently holding the ticket, read from today's database export.
> - `customer_ticket_count`: all tickets by that customer in the export.
> - `message_length`: scaled using the mean and standard deviation of the whole table.
> - Rows are split at random. Test AUC is 0.97.
>
> Locate each leak, say how it distorts the score and prescribe a repair.

> [!check]- Answer & Why
>
> - **`assigned_team`: target leakage** if escalation moves a ticket to a senior team, which you should confirm. The model can read the outcome from the team. Use the team recorded at arrival, or drop it.
> - **`customer_ticket_count`: temporal leakage.** It includes tickets filed afterward. Count only earlier tickets.
> - **Scaling: contamination.** Take the mean and standard deviation from training rows. The effect may be small; the description cannot tell you.
> - **Random split: temporal leakage**, since later tickets train the model that grades earlier ones. Make training precede grading.
> - **Customers on both sides:** for **new** customers this is group leakage, so grade them using customers absent from training. For **existing** customers, sharing is realistic if time order holds. Report the two scores separately.
> - **AUC 0.97** is a reason to audit. It does not tell you which leak is responsible.

> [!question] 4. Spiral link: matrices and scaling (ch01.it01, ch03.it03)  
> `X` is a NumPy array with one row per case. `train_idx` and `test_idx` hold row numbers. Assume no column is constant in the training rows. Fix this code and add one self-check. Also say what `axis=0` combines.
>
> 
>
```python
mu = X.mean(axis=0)
sigma = X.std(axis=0)
Z = (X - mu) / sigma
Z_train, Z_test = Z[train_idx], Z[test_idx]
```

> [!check]- Answer & Why
>
> 
>
```python
mu = X[train_idx].mean(axis=0)
sigma = X[train_idx].std(axis=0)
Z_train = (X[train_idx] - mu) / sigma
Z_test = (X[test_idx] - mu) / sigma
assert np.allclose(Z_train.mean(axis=0), 0)
```
>
> `axis=0` combines **down the rows**, giving one number per column. That is why it can carry information between cases: in the faulty code each `mu` entry mixes training and test rows. `Z_test` need not have mean 0, and forcing it to would use test statistics again.

> [!question] 5. Limits  
> Your code review finds nothing and the score is unremarkable. What may you conclude?

> [!check]- Answer & Why  
> Only that these checks found no leak. Overwritten values, hidden duplicate IDs or the way rows were selected may be invisible in code and scores. You need the collection history.

**Ready to move on** when you can answer 1 to 5 unaided and give the prediction moment before judging any column. If group or temporal cases feel shaky, revisit the contrasting cases. The usual missing piece is a clear statement of what deployment looks like.

---

### Retention Anchors

**Primitives**

- **Leak:** the evaluation uses information that deployment will not have.
- **Target leakage:** a feature carries the answer or its consequences.
- **Preprocessing contamination:** graded rows help compute a preparation number or choice.
- **Group leakage:** an entity is on both sides when deployment meets new entities.
- **Temporal leakage:** information arrives from after it could be known.

**Causal edges**

- Define the prediction moment → decide what is legitimately available → audit every input.
- Illegitimate information → the score measures an easier task → deployment can disappoint.
- Same bias in every fold → same bias in the average.

**Refuted misconceptions**

- "No shared rows means no leak." Information travels through columns, preparation numbers, entities and time.
- "A very high score is a success." It is a reason to audit, and an ordinary score still needs one.

**Next:** ch06.it04 turns these repair rules into a working evaluation harness, so that code enforces them instead of memory.
