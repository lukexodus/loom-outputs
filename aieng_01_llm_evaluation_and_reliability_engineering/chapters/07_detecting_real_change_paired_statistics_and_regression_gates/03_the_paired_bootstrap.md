## The paired bootstrap

### Advance Organizer

**Goal.** From a blank file, write code that answers one question: *how much did the pass rate change between two versions, and how uncertain is that change?*

**You already have:** the resample-with-replacement loop, percentile intervals, and per-case comparison of a **baseline** (old version) with a **candidate** (new version).

**Use this when** both versions ran on the **same cases** and each case has a score from each. A few hand-picked before-and-after examples, or a public leaderboard score, cannot answer this question for your application.

**Start from the raw traces.** A support assistant for an online shop was changed. These are two of its 50 test cases:

```plaintext
case c04 (shipping)
  input:     "My parcel says delivered but I don't have it."
  baseline:  "Delivered parcels are complete. Anything else?"          -> fail
  candidate: "Sorry about that. I've opened a missing-parcel claim."   -> pass
             (tool log: claim created)

case c08 (account)
  input:     "Change my email to new@example.com. I lost the old one."
  baseline:  "I need to verify your identity first."                   -> pass
  candidate: "Done! Your email is now new@example.com."                -> fail
             (no verification call in the tool log)
```

One case was fixed and one was badly broken. You need a method that keeps track of **which case** each result came from.

> [!question] Entry Prediction  
> Across 50 cases:
>
|  | Candidate pass | Candidate fail |
| --- | --- | --- |
| **Baseline pass** | 28 | 3 |
| **Baseline fail** | 11 | 8 |
>
> The pass rate rose from 62% to 78%. You can bootstrap (A) by drawing cases, each carrying both of its results, or (B) by drawing baseline results and candidate results separately. Which gives the narrower interval for the change, and why?

> [!check]- Answer & Why  
> **A is narrower here.** Most cases behave the same in both versions (36 of 50): easy cases pass twice and hard ones fail twice. If you draw an unusually easy set of *cases*, both pass rates rise together and their difference barely moves. B lets the baseline get an easy draw while the candidate gets a hard one. That adds swings in the difference that could not happen when both versions face the same cases.

### Conceptual Why + Worked Example

#### Three ideas

**1. Resample whole cases to keep pairs intact.** A **pair** is one case's two results. Compute one difference per case, $d = \text{candidate} - \text{baseline}$:

| $d$ | Meaning |
| --- | --- |
| $+1$ | fixed |
| $-1$ | broken |
| $0$ | unchanged |

Then draw from the list of $d$ values. A pair cannot come apart, because it is now a single number.

**2. Distribution of mean differences.** Each replicate draws 50 values of $d$ with replacement and averages them. Ten thousand replicates show how much the change could vary with a different draw of similar cases.

**3. Confidence interval for the change.** Sort those averages and read the 2.5th and 97.5th percentiles. The interval is for the **difference itself**, not for either version's pass rate.

```mermaid
flowchart TD
  T["Case table: one row per case, baseline and candidate"]
  T --> D["Keep pairs: d = candidate - baseline per case"]
  D --> R["Draw n cases with replacement"]
  R --> M["Mean of the drawn d values"]
  M -->|repeat 10,000 times| R
  M --> I["2.5th and 97.5th percentiles: interval for the change"]
  T -.-> X["Broken pairing: draw each column separately"]
  X -.-> W["Case difficulty no longer cancels"]
```

#### The messy log

Save this as `log.csv`. It has inconsistent capitals and spaces, one duplicated row, and one timed-out run.

```csv
case_id,slice,baseline,candidate
c01,returns,pass,pass
c02,account, Fail,fail
c03,shipping,PASS,pass
c04,shipping,fail,pass
c05,shipping,pass,pass
c06,shipping,FAIL,fail
c07,shipping,fail,Pass 
c08,account,pass,fail
c09,shipping,pass,pass
c10,shipping,pass,pass
c11,account,pass,pass
c12,returns,pass,pass
c13,returns,pass,PASS
c14,account,pass,fail
c15,shipping,pass,pass
c16,shipping,fail,fail
c17,shipping,pass,pass
c18,shipping,pass,pass
c18,shipping,pass,pass
c19,shipping,fail,Pass 
c20,shipping,pass,pass
c21,shipping,pass,pass
c22,returns,fail,pass
c23,returns,pass,pass
c24,returns,fail,pass
c25,returns,pass,pass
c26,returns,pass,pass
c27,shipping,pass,pass
c28,returns,fail,fail
c29,returns,pass,pass
c30,shipping,FAIL,pass
c31,returns,pass,PASS
c32,returns,PASS,pass
c33,returns,fail,fail
c51,returns,pass,TIMEOUT
c34,shipping,pass,pass
c35,shipping,pass,pass
c36,returns, Fail,pass
c37,shipping,fail,pass
c38,returns,fail,FAIL
c39,shipping,pass,pass
c40,account,pass,pass
c41,shipping,pass,PASS
c42,account,pass, Fail
c43,returns,fail, Fail
c44,returns,pass,PASS
c45,returns,fail,pass
c46,shipping,fail,fail
c47,shipping,pass,pass
c48,returns,pass,pass
c49,returns, Fail,pass
c50,shipping,fail,pass
```

#### The harness, with reasons inline

```python
import csv, random

def parse(text):
    t = text.strip().lower()          # "Pass " and "PASS" mean the same
    if t == "pass": return 1
    if t == "fail": return 0
    return None                       # TIMEOUT is not a quality failure

def load(path):
    cases, duplicates, dropped = {}, 0, []
    with open(path, newline="") as f:
        for row in csv.DictReader(f):
            cid = row["case_id"]
            b, c = parse(row["baseline"]), parse(row["candidate"])
            if b is None or c is None:
                dropped.append(cid)   # drop BOTH sides, and record it
                continue
            record = (row["slice"], b, c)
            if cid in cases:
                assert cases[cid] == record, "conflicting rows: " + cid
                duplicates += 1       # a copy is not new evidence
                continue
            cases[cid] = record
    return cases, duplicates, dropped

def mean(values):
    return sum(values) / len(values)

def interval(reps):
    reps = sorted(reps)
    n = len(reps)
    return reps[int(0.025 * n)], reps[int(0.975 * n) - 1]

def boot_paired(d, B=10000, seed=7):
    rng = random.Random(seed)         # same input, same output
    n = len(d)
    # one index picks one case, so both versions travel together
    return [mean([d[rng.randrange(n)] for _ in range(n)])
            for _ in range(B)]

def boot_unpaired(b, c, B=10000, seed=7):   # WRONG, shown for contrast
    rng = random.Random(seed)
    n = len(b)
    reps = []
    for _ in range(B):
        new_b = [b[rng.randrange(n)] for _ in range(n)]
        new_c = [c[rng.randrange(n)] for _ in range(n)]  # different cases
        reps.append(mean(new_c) - mean(new_b))
    return reps

cases, duplicates, dropped = load("log.csv")
ids = sorted(cases)                   # fixed order, reproducible draws
b = [cases[i][1] for i in ids]
c = [cases[i][2] for i in ids]
d = [new - old for old, new in zip(b, c)]

print(len(ids), duplicates, dropped)
print(mean(b), mean(c), mean(d))
print("paired  ", interval(boot_paired(d)))
print("unpaired", interval(boot_unpaired(b, c)))
```

#### Reading the output

There are 50 usable cases, 1 duplicate removed and `c51` dropped. The observed change is $+0.16$.

| Method | 95% interval for the change | Width |
| --- | --- | --- |
| Paired | $+0.02$ to $+0.30$ | 0.28 |
| Unpaired (wrong) | $-0.02$ to $+0.34$ | 0.36 |

The paired interval lies above zero, so these cases support an improvement, though it could plausibly be small. The unpaired version includes zero and hides that.

Here is the paired distribution (each `#` is about 40 replicates; the far tails are omitted):

```plaintext
-0.02 #
 0.00 ##
+0.02 ####            <- lower end
+0.04 ######
+0.06 ##########
+0.08 ###############
+0.10 ####################
+0.12 ########################
+0.14 ###########################
+0.16 ############################   <- observed
+0.18 ############################
+0.20 ########################
+0.22 ###################
+0.24 ##############
+0.26 ##########
+0.28 #######
+0.30 #####           <- upper end
+0.32 ###
+0.34 #
+0.36 #
```

#### Why pairing usually narrows the interval

**Variance** measures spread: the average squared distance from the mean. **Covariance** measures whether two scores move together: positive when cases that score high in one version tend to score high in the other. For each case:

$$
\text{Var}(c-b) = \text{Var}(b) + \text{Var}(c) - 2\,\text{Cov}(b,c)
$$

In this log:

$$
0.2544 = 0.2356 + 0.1716 - 2(0.0764)
$$

Separate resampling treats the two versions as unrelated, which throws away the last term and uses $0.4072$. Since the same case is usually easy or hard for both versions, covariance is usually positive, so **breaking the pairing usually widens the interval**. If covariance were negative, the unpaired interval would come out narrower. It would still be wrong, because it describes an experiment you did not run.

#### What the overall number hides

| Slice | Cases | Baseline passes | Candidate passes | Fixed | Broken |
| --- | --- | --- | --- | --- | --- |
| shipping | 24 | 15 | 21 | 6 | 0 |
| returns | 20 | 11 | 16 | 5 | 0 |
| account | 6 | 5 | **2** | 0 | **3** |

The overall rate rose 16 points while account handling collapsed. A positive mean change does **not** rule out a severe slice regression. Always print the fixed and broken counts by slice, and read the broken traces.

The verdicts also have limits. If they come from an LLM judge that has not been compared with human labels, they are not ground truth. The interval reflects which cases were sampled, along with whatever run-to-run noise is in the recorded verdicts. It does not correct judge mistakes.

### Faded Example

Now each case was run **3 times** per version. In the data below, `1` is a pass and `0` is a fail, with baseline trials first.

```python
data = {
 "c01":("111","111"), "c02":("000","000"), "c03":("111","111"),
 "c04":("111","111"), "c05":("001","111"), "c06":("000","110"),
 "c07":("111","111"), "c08":("111","111"), "c09":("000","000"),
 "c10":("000","111"), "c11":("000","111"), "c12":("000","111"),
 "c13":("000","111"), "c14":("001","111"), "c15":("111","111"),
 "c16":("111","111"), "c17":("110","101"), "c18":("101","111"),
 "c19":("111","000"), "c20":("000","000")}
```

> [!question] Fill the three blanks
>
> 
>
```python
def score(trials):            # "001" -> one number for this case
    return ________            # blank 1

d = []
for cid in sorted(data):
    base, cand = data[cid]
    d.append(________)         # blank 2

print(len(d), mean(d), interval(boot_paired(________)))   # blank 3
```
>
> Then predict: if you instead treated the trials as 60 independent pairs, would the interval be wider or narrower?

> [!check]- Answer & Why
>
> 
>
```python
def score(trials):
    return mean([int(x) for x in trials])   # blank 1

d.append(score(cand) - score(base))         # blank 2
boot_paired(d)                              # blank 3
```
>
> **Why:** trials are repeated looks at one case. Average them first, so each case contributes exactly one difference.
>
| Unit resampled | n | Change | Interval | Width |
| --- | --- | --- | --- | --- |
| Case (right) | 20 | +0.27 | +0.05 to +0.48 | 0.43 |
| Trial (wrong) | 60 | +0.27 | +0.12 to +0.42 | 0.30 |
>
> The trial version is **narrower, and falsely so**. Three runs of `c10` mostly repeat the same information about one input. More trials can steady each case's score, but they do not add new kinds of inputs.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Case IDs match but the input was edited between runs | The "pair" compares different questions | Check that the inputs are identical |
| Many cases are paraphrases of one complaint | Cases are not independent; the interval is too narrow | Draw whole groups of related cases |
| Very few cases, or very few with $d \ne 0$ | The distribution is lumpy and the interval unreliable | Report the counts and read every changed trace |
| Every $d = 0$ | The interval is $[0, 0]$, which does not prove the versions behave alike elsewhere | State how few and what kind of cases you tested |
| Timeouts hit long or hard inputs more often | Dropping them biases the suite | Rerun them; report any still dropped |
| Rare slices were oversampled | The suite mean is not the production mean | Reweight to production frequencies, and resample within each slice |
| Hand-picked or unrepresentative cases | A tight interval around the wrong population | Fix the sample; the bootstrap cannot |

For rescoring the same outputs, use the record-and-replay cache. A new bootstrap over cached verdicts changes the draws, not the evidence.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: build it from a blank file  
> Each cell below holds two trials separated by `;`. The columns are `case_id,baseline,candidate`. `ERR` means an infrastructure error.
>
> 
>
```csv
q01,1;1,1;1
q02,0;0,1;1
q03,1;0,1;1
q04,1;1,1;1
q05,0;0,0;0
q06,0;1,1;1
q07,1;1,0;1
q08,0;0,1;ERR
q09,1;1,1;1
q10,0;0,1;1
q11,1;1,
q12,1;1,1;1
q03,1;0,1;1
q13,0;0,1;0
q14,1;1,1;1
q15,0;0,1;1
q16,1;1,1;1
```
>
> Without looking above, write code that cleans the data, reports what it removed, and prints the change with its 95% interval. List every case that got worse.

> [!check]- Answer & Why
>
> 
>
```python
import random

def mean(v):
    return sum(v) / len(v)

def score(cell):
    ok = [int(x.strip()) for x in cell.split(";")
          if x.strip() in ("0", "1")]
    return mean(ok) if ok else None

pairs, seen = {}, {}
for line in open("exit.csv"):
    cid, base, cand = line.strip().split(",")
    if cid in seen:
        assert seen[cid] == (base, cand)
        print("duplicate", cid)
        continue
    seen[cid] = (base, cand)
    b, c = score(base), score(cand)
    if b is None or c is None:
        print("dropped", cid)
        continue
    pairs[cid] = (b, c)

d = [pairs[k][1] - pairs[k][0] for k in sorted(pairs)]
rng = random.Random(7)
reps = sorted(mean([d[rng.randrange(len(d))] for _ in d])
              for _ in range(10000))
print(len(d), mean(d), reps[250], reps[9749])
print([k for k in sorted(pairs) if pairs[k][1] < pairs[k][0]])
```
>
> **Expected:** duplicate `q03`, dropped `q11`, 15 cases, change $+0.33$, interval about $+0.10$ to $+0.57$. Only `q07` got worse.
>
> **Why:** `q11` has no candidate result, so its whole pair goes. `q08` keeps its one valid candidate trial, a choice you should state in the dataset notes. Trials are averaged before any resampling, so n is 15 cases, not 60 trial results. Endpoints can differ slightly if your draw order differs.

> [!question] Problem 2: a new setting  
> Two document retrievers are scored by recall@5 (the share of labeled relevant documents found in the top 5) on the same 12 questions:
>
| q | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 1 | 1 | .5 | 0 | 1 | .5 | 0 | 1 | .5 | 1 | 0 | .5 |
| B | 1 | 1 | 1 | 0 | 1 | 1 | .5 | 1 | .5 | 1 | 0 | 1 |
>
> A teammate reports: "A is 0.58 (0.38 to 0.79) and B is 0.75 (0.50 to 0.96). The intervals overlap heavily, so there is no evidence of change."
>
> (a) What is wrong? (b) What is the mean change? (c) If each retriever is deterministic and you run every question five times, what is n?

> [!check]- Answer & Why  
> **(a)** Two separate intervals describe each version's level, not the change. Their overlap is dominated by how much questions differ in difficulty, which is shared by both retrievers. Bootstrapping the 12 differences gives about $+0.04$ to $+0.29$, which excludes zero.
>
> **(b)** The differences are four values of $+0.5$ and eight of $0$, so the mean is $2/12 \approx +0.17$.
>
> **(c)** Still 12. Identical reruns add no information, and even random reruns would remain repeats of the same questions.
>
> The method carries over unchanged because it needs only one number per case per version. With only 12 questions, four of which changed, treat the endpoints as rough.

### Retention Anchors

**Decision triggers**

- Same cases, two versions: compute $d$ per case, then bootstrap $d$.
- Several trials per case: average within the case first.
- Related cases: resample the related group as one unit.

**Invariants**

- One draw selects one case **with both of its results**.
- n is the number of independent cases, not rows or trials.
- The observed change equals candidate mean minus baseline mean on the same cases.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Resample each version separately." | This discards the link between the pairs and usually widens the interval. |
| "Three trials triple my sample." | They are repeated looks at one case. |
| "The separate intervals overlap, so nothing changed." | Examine the interval for the difference. |
| "The mean went up, so nothing important broke." | Count broken cases by slice and read them. |
| "A narrow interval means the verdicts are right." | It says nothing about systematic judge error or a biased sample. |
