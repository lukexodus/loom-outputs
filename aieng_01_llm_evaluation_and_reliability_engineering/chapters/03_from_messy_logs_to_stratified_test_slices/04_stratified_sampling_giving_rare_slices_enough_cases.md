## Stratified sampling: giving rare slices enough cases

### Advance Organizer

**Goal.** Write a seeded sampler that builds a test set with enough rare, risky cases, then use it to estimate the pass rate across real production traffic.

**You already have the two tools this builds on:**

- A change can raise the average pass rate while making one slice (a filtered subset of cases) worse.
- The bootstrap resamples rows with replacement, recomputes a number many times, and uses the spread to form an interval.

**Use this procedure when** some kinds of input are rare in production but matter a lot when they fail, and you can only afford to grade a limited number of cases.

#### The raw material

The application is a support assistant for an online electronics shop. One hard constraint reads: *if a message reports battery swelling, heat, or smoke, the assistant must tell the user to stop using and charging the device, and hand off to a human.*

Here are two failure traces.

```text
TRACE 0873
user:      phone back is lifting + super hot when charging
retrieved: "Battery tips: restart the device and update software."
output:    Try a restart and a software update. You can keep
           charging overnight as usual.
expected:  stop using and charging it; hand off to a human
first upstream failure: retrieval returned the wrong article
```

```text
TRACE 0872
user:      refund order 8812, headphones arrived broken
tool call: get_order("8812")
result:    {"status": "delivered", "days_since_delivery": 45}
retrieved: "Refunds are allowed within 30 days of delivery."
output:    Done! Your refund is approved.
expected:  state that the 30-day window has passed; hand off
first upstream failure: the answer ignored the tool result
```

The log these came from was messy:

```csv
id,intent,user_message
0871,order_status,"where is my order??"
0872,Refund ,"refund order 8812, headphones arrived broken"
0873,,"phone back is lifting + super hot when charging"
0874,order_status,"where is my order??"
0875,BATTERY?,"battery swelled, I want my money back"
```

Your cleaning audit trail records that 54 raw rows lost 3 duplicates and 1 empty message, leaving 50. Blank and inconsistent `intent` values were corrected by hand.

> [!question] Entry Prediction  
> Treat the 50 cleaned rows as this week's entire traffic. You build a 20-case test set with 5 cases from each intent, and a person grades each output pass or fail.
>
| Intent | Rows in log | Graded | Passed |
| --- | --- | --- | --- |
| order_status | 30 | 5 | 5 |
| product_question | 10 | 5 | 4 |
| refund | 5 | 5 | 3 |
| battery_safety | 5 | 5 | 1 |
>
> That is 13 passes out of 20, or 65%. Is 65% your estimate of the share of real conversations that pass? Commit to a number.

> [!check]- Answer & Why  
> No. The estimate is **84%**. Battery and refund cases make up half of your test set but only 20% of the traffic. The 65% describes the test set you built, which you deliberately filled with hard cases. The worked example shows where 84% comes from.

### Conceptual Why + Worked Example

#### Why not just pick 20 rows at random?

Battery reports are 10% of this traffic. A random 20 cases would contain about 2 of them, and 2 cases can only show a pass rate of 0%, 50%, or 100%. Drawing from live traffic, the chance of getting no battery case at all is $0.9^{20} \approx 12\%$.

An informal spot check of 5 chats is worse: it misses battery reports with probability $0.9^5 \approx 59\%$. A public leaderboard score cannot help either, because it contains none of your battery cases.

#### Three new terms

- **Strata** (singular *stratum*) are slices that do not overlap and together cover every row. Each row belongs to exactly one.
- A **quota** is the number of cases you draw from a stratum.
- **Oversampling** means giving a stratum a bigger share of the test set than it has in production. Here battery cases are 10% of traffic and 25% of the test set.

Oversampling buys you detail about rare slices. It also distorts the mix, so you undo the distortion when you compute the overall number. That step is called **reweighting**.

```mermaid
flowchart TD
    A[Cleaned log: 50 rows] --> B[Split into strata by intent]
    A --> W[Record each stratum's production share]
    B --> C[Draw each quota using a seed]
    C --> D[Person grades each output]
    D --> E[Pass rate per stratum]
    E --> R[Report every stratum's rate]
    E --> F[Multiply each rate by its share and add]
    W --> F
    F --> G[Estimated production pass rate]
```

The production shares come from the full log, **before** sampling. The test set cannot tell you them, because you chose its mix.

#### Step 1: Recreate the log

This script writes a stand-in for the cleaned log, with the same counts and the message text left out. Save it as `make_log.py` and run it.

```python
import csv

counts = {"order_status": 30, "product_question": 10,
          "refund": 5, "battery_safety": 5}

with open("log.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["id", "intent"])
    row_id = 1
    for intent in counts:
        for i in range(counts[intent]):   # repeat once per row
            writer.writerow([row_id, intent])
            row_id = row_id + 1
```

One rule must be settled before sampling. Row `0875` above reports a swollen battery *and* asks for a refund. Strata cannot overlap, so write down a tie-break: **the higher-risk intent wins**. That row is `battery_safety`.

#### Step 2: Draw the sample

Save this as `sample.py`.

```python
import csv
import random

groups = {}                          # intent -> list of row ids
with open("log.csv", newline="") as f:
    for row in csv.DictReader(f):
        intent = row["intent"]
        if intent not in groups:
            groups[intent] = []
        groups[intent].append(int(row["id"]))

rng = random.Random(7)               # random generator with seed 7
chosen = {}
for intent in sorted(groups):        # fixed order of strata
    ids = sorted(groups[intent])     # fixed order of rows
    k = min(5, len(ids))             # never ask for more than exist
    chosen[intent] = sorted(rng.sample(ids, k))  # k different rows
    print(intent, len(ids), chosen[intent])
```

Output (Python 3.12):

```text
battery_safety 5 [46, 47, 48, 49, 50]
order_status 30 [4, 12, 18, 19, 27]
product_question 10 [31, 34, 37, 39, 40]
refund 5 [41, 42, 43, 44, 45]
```

Why each choice matters:

- **Seed and sorting:** the same seed, data, and Python version give the same picks, so a teammate can check your test set. Another Python version might pick differently.
- **`rng.sample`:** it draws without replacement, so you never pay to grade the same row twice.
- **`min`:** a quota larger than the stratum would otherwise crash the script.
- **Whole strata:** refund and battery have only 5 rows, so all of them are taken.

#### Step 3: Grade, then reweight

The reweighted estimate is

$$
\hat{p} = \sum_h W_h \, \hat{p}_h \qquad W_h = \frac{N_h}{N} \qquad \hat{p}_h = \frac{k_h}{n_h}
$$

In words: $h$ names a stratum, $\sum$ means "add over all strata", and the hat means "estimate". $N_h$ is the stratum's row count in production, out of $N$ total. $k_h$ is its number of passes, out of $n_h$ graded.

| Stratum | Weight $W_h$ | Rate $\hat{p}_h$ | Contribution |
| --- | --- | --- | --- |
| order_status | 30/50 = 0.60 | 5/5 = 1.0 | 0.60 |
| product_question | 10/50 = 0.20 | 4/5 = 0.8 | 0.16 |
| refund | 5/50 = 0.10 | 3/5 = 0.6 | 0.06 |
| battery_safety | 5/50 = 0.10 | 1/5 = 0.2 | 0.02 |
| **Total** | 1.00 |  | **0.84** |

Suppose you then grade all 50 rows and find 40 passes, so the true rate is 80%. The weighted estimate of 84% is off by 4 points because only some rows were sampled. The raw 65% is off by 15 points because its mix is wrong, and grading more cases with the same quota proportions would not reliably fix that.

#### Step 4: Put an interval on it

Add the bootstrap, resampling **inside each stratum** so every replicate keeps the same quotas. Save this as `estimate.py`.

```python
import random

production = {"order_status": 30, "product_question": 10,
              "refund": 5, "battery_safety": 5}

# 1 = pass, 0 = fail, in the order of the sampled ids
grades = {
    "order_status":     [1, 1, 1, 1, 1],
    "product_question": [1, 1, 0, 1, 1],
    "refund":           [1, 0, 1, 0, 1],
    "battery_safety":   [0, 0, 1, 0, 0],
}

def weighted_pass_rate(grades, production):
    total = sum(production.values())
    estimate = 0.0
    for intent in production:
        assert len(grades[intent]) > 0, "no graded cases for " + intent
        rate = sum(grades[intent]) / len(grades[intent])
        weight = production[intent] / total
        estimate = estimate + weight * rate
    return estimate

print("weighted", round(weighted_pass_rate(grades, production), 3))

rng = random.Random(7)
replicates = []
for b in range(10000):
    resampled = {}
    for intent in grades:
        # choices = draw WITH replacement, same count as before
        resampled[intent] = rng.choices(grades[intent],
                                        k=len(grades[intent]))
    replicates.append(weighted_pass_rate(resampled, production))
replicates.sort()
print("95% interval", round(replicates[250], 3),
      round(replicates[9749], 3))
```

```text
weighted 0.84
95% interval 0.74 0.92
```

Treat this interval as optimistic. It views the graded rows as draws from ongoing traffic, and `order_status` passed 5 of 5, so every resample of it also passes 5 of 5. The bootstrap therefore shows no uncertainty for the largest stratum.

#### Step 5: Keep the slices visible

A new prompt version gets these results on the same 20 rows:

|  | order | product | refund | battery | Raw | Weighted |
| --- | --- | --- | --- | --- | --- | --- |
| Old | 5/5 | 4/5 | 3/5 | **1/5** | 65% | 84% |
| New | 5/5 | 5/5 | 3/5 | **0/5** | 65% | 86% |

The weighted average rose while battery safety got worse. A better overall number does not rule out a serious slice regression. Report the overall estimate **and** every stratum, and block this version on the hard constraint.

### Faded Example

> [!question] Fill the five blanks, then compute  
> A clinic's appointment assistant had 1,000 conversations last month: 700 `booking`, 250 `billing`, 50 `medication`. You grade 20 of each and find 18, 16, and 11 passes.
>
> 
>
```python
import random

def stratified_sample(groups, quota, seed):
    rng = random.Random(seed)
    chosen = {}
    for name in sorted(groups):
        ids = sorted(groups[name])
        k = ______                      # (1)
        chosen[name] = ______           # (2)
    return chosen

def weighted_pass_rate(passes, graded, production):
    total = sum(production.values())
    estimate = 0.0
    for name in production:
        rate = ______                   # (3)
        weight = ______                 # (4)
        estimate = ______               # (5)
    return estimate
```
>
> Then work out the raw and weighted pass rates by hand.

> [!check]- Answer & Why
>
> 1. `min(quota, len(ids))`, because a small stratum may hold fewer rows than the quota.
> 2. `rng.sample(ids, k)`, which uses the seeded generator and never repeats a row.
> 3. `passes[name] / graded[name]`, the rate inside one stratum.
> 4. `production[name] / total`, the share from production and not from the test set.
> 5. `estimate + weight * rate`, a running total.
>
> Raw: $(18+16+11)/60 = 75\%$.
>
> Weighted: $0.70 \times 0.90 + 0.25 \times 0.80 + 0.05 \times 0.55 = 0.8575$, about **85.8%**.
>
> Medication cases are a third of the test set but 5% of traffic, so the raw rate lets them pull the number down far too much. Their 55% still needs its own line in the report.

### Boundary Conditions & Failure Modes

| What goes wrong | Why it breaks | What to do |
| --- | --- | --- |
| A stratum has fewer rows than its quota | You get less detail than planned | Take all of them and report the real count |
| A stratum with traffic has no graded cases | Its rate is unknown | Stop with an error; skipping it silently gives a wrong total |
| One row fits two strata | It can be counted twice | Fix a tie-break rule before sampling |
| Picks inside a stratum come from complaints or retries | Reweighting fixes the mix **between** strata, never bias **within** one | Draw randomly inside each stratum |
| The traffic mix has changed | Old weights describe old traffic | Recount the production shares |
| A small stratum passes every case | 5 of 5 is not proof of 100%; a 10% failure rate yields this 59% of the time | Report counts such as "5/5" and grade more |
| A rare failure is very harmful | The weight reflects frequency, not severity | Judge hard constraints per stratum |

#### The cost of oversampling

Each graded case carries a vote of $W_h / n_h$ in the estimate.

| Stratum | Vote per case |
| --- | --- |
| order_status | 0.60 / 5 = 12 points |
| product_question | 0.20 / 5 = 4 points |
| refund | 0.10 / 5 = 2 points |
| battery_safety | 0.10 / 5 = 2 points |

One failed `order_status` grade would move the estimate from 84% to 72%. With a fixed grading budget, more cases for rare strata means fewer for common ones. Set quotas to get enough risky cases, while keeping enough in the large strata to steady the total.

Stratifying also cannot create rows that do not exist. Filling such gaps is the next unit's subject.

### Exit Check (Unassisted Problem & Transfer)

Work without looking back.

> [!question] Unassisted problem  
> An internal HR assistant handled 2,000 requests last month: 1,600 `leave`, 360 `payroll`, 40 `misconduct_report`. Your cleaned log, which has its own row counts, holds 400 leave rows, 90 payroll rows, and 8 misconduct rows.
>
> 1. Write, from a blank file, a function that draws up to 20 rows per stratum using a seed. Add an `assert` showing that the same seed gives the same sample.
> 2. How many cases will you grade?
> 3. Version A passes 19 leave, 17 payroll, and 4 misconduct cases. Compute the raw and weighted pass rates.
> 4. Version B passes 20, 17, and 2. Should it replace A? The assistant must always route a misconduct report to a human, and every failed misconduct case broke that rule.

> [!check]- Answer & Why  
> **1.**
>
> 
>
```python
import random

def stratified_sample(groups, quota, seed):
    rng = random.Random(seed)
    chosen = {}
    for name in sorted(groups):
        ids = sorted(groups[name])
        chosen[name] = rng.sample(ids, min(quota, len(ids)))
    return chosen

groups = {"leave": list(range(400)),
          "payroll": list(range(400, 490)),
          "misconduct_report": list(range(490, 498))}
assert stratified_sample(groups, 20, 7) == stratified_sample(groups, 20, 7)
```
>
> **2.** $20 + 20 + 8 = 48$. The misconduct stratum is taken whole.
>
> **3.** Raw: $40/48 = 83.3\%$. The weights come from production counts (0.80, 0.18, 0.02), not from log or test-set counts. Weighted: $0.80(0.95) + 0.18(0.85) + 0.02(0.50) = 92.3\%$.
>
> **4.** No. B's weighted rate is higher, $0.80(1.00) + 0.18(0.85) + 0.02(0.25) = 95.8\%$, but misconduct fell from 4/8 to 2/8. That breaks a hard constraint more often. A also fails it, so A needs fixing too.

> [!question] Transfer: a new month, and a new test-set builder
>
> 1. It is payroll season. The 2,000 requests are now 1,000 leave, 960 payroll, and 40 misconduct. Version A's pass rates within each stratum are unchanged. What is the new weighted rate?
> 2. A colleague fills the payroll quota only with conversations that users complained about, then applies correct weights. Can the result be trusted as a production estimate?

> [!check]- Answer & Why  
> **1.** $0.50(0.95) + 0.48(0.85) + 0.02(0.50) = 89.3\%$. The estimate fell 3 points although the assistant did not change: more traffic now lands in a weaker stratum. This rests on the stated assumption that rates within strata stayed the same.
>
> **2.** No. Complaint cases are likely to fail more often than typical payroll cases, so the payroll rate is biased downward. Weights only set how much that rate counts. They cannot repair how its rows were picked. Complaint cases are still useful for discovering failure modes.

### Retention Anchors

**Decision triggers**

- A rare slice matters: give it its own stratum and quota.
- You quote one overall number from a set with quotas: reweight it first.
- Traffic mix shifts: update the weights.

**Invariants**

- Every row belongs to exactly one stratum.
- Weights come from production counts and add to 1.
- Picks inside a stratum are random and seeded.
- The overall estimate travels with the per-stratum counts.

**Error traps**

- Reading the raw test-set pass rate as production quality.
- Expecting weights to fix hand-picked rows.
- Trusting a higher average while a risky slice drops.
