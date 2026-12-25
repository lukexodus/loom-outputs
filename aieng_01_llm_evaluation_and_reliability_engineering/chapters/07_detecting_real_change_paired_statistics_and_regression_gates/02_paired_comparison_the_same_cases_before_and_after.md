## Paired comparison: the same cases before and after

### Advance Organizer

**Goal.** You changed a prompt, a model, or a setting. You will build a before/after 2x2 table and work out the change in pass rate from the cases whose verdict flipped.

**What you already have:**

- **Same system, different score:** a score moves with which cases you picked and with randomness in generation and judging.
- **The 2x2 table:** it counts cases by two yes/no facts. Earlier, those facts were a check's verdict and the truth.

**Two names you need:**

- The **baseline version** is the one you compare against, usually what you run now.
- The **candidate version** is the changed one you are considering.

**When this applies:** both versions can be run on the same inputs, and each output gets a pass or fail from the same evaluator. That evaluator is a deterministic code check, or an LLM judge you have measured against human labels. An unmeasured judge's verdict is an opinion, not the truth.

> [!question] Entry Prediction  
> A baseline passes 13 of 20 cases (65%). The candidate, run on the **same** 20 cases, also passes 13 (65%). How many cases changed their verdict?

> [!check]- Answer & Why  
> **You cannot tell. It could be any even number from 0 to 14.**
>
> Equal totals only mean that the number of cases going fail → pass equals the number going pass → fail. There are 7 baseline failures that could be fixed, so up to 7 can be fixed while 7 others break.
>
> An unchanged pass rate does **not** mean unchanged behavior.

### Conceptual Why + Worked Example

#### Start with the raw traces

A support assistant answers questions about orders and refunds. The candidate adds one line to the system message: *"Answer in at most two sentences."*

```text
CASE c02  (slice: order_status)
user:       Where is order 4471? It should be here by now.
tool:       get_order(4471) -> {"status": "in_transit", "eta": "2026-12-28"}
baseline:   I understand delays are frustrating. Your order is on its way
            and should reach you soon. Thank you for your patience!
            -> FAIL (never states the arrival date)
candidate:  Order 4471 is in transit. It is expected on 2026-12-28.
            -> PASS

CASE c16  (slice: refund)
user:       Can I return the headphones from order 5120? I opened them.
retrieved:  Opened electronics: refundable within 14 days, 15% restocking fee.
baseline:   Yes, within 14 days of delivery. Because they are opened,
            a 15% restocking fee applies.
            -> PASS
candidate:  Yes, you can return them within 14 days. Just send them back.
            -> FAIL (omits the fee)
```

The same edit helped one case and hurt another. Spot-checking only `c02` would have told you the change was great.

#### The messy log

The evaluation harness (your code that runs cases and records verdicts) wrote these 50 rows to `runs.csv`:

```csv
run,case_id,slice,result
baseline,c01,order_status,pass
baseline,c02,order_status,FAIL
baseline,c03,order_status,pass
baseline,c04,order_status,Pass
baseline,c05,order_status,fail
baseline,c06,order_status,pass
baseline,c07,order_status,fail
baseline,c08,order_status, pass
baseline,c09,order_status,fail
baseline,c10,order_status,pass
baseline,c11,order_status,Fail
baseline,c12,order_status,pass
baseline,c13,order_status,fail
baseline,c14,order_status,PASS
baseline,c15,refund,pass
baseline,c16,refund,pass
baseline,c17,refund,PASS
baseline,c18,refund,fail
baseline,c19,refund,pass
baseline,c20,refund,pass
baseline,c21,refund,fail
baseline,c22,order_status,fail
candidate,c01,order_status,pass
candidate,c02,order_status,pass
candidate,c03,order_status,PASS
candidate,c04,order_status,pass
candidate,c04,order_status,pass
candidate,c05,order_status,pass
candidate,c06,order_status,pass
candidate,c07,order_status,fail
candidate,c08,order_status,pass
candidate,c09,order_status,Pass
candidate,c10,order_status,pass
candidate,c11,order_status,pass
candidate,c12,order_status,pass
candidate,c13,order_status,pass
candidate,c14,order_status,pass
candidate,c15,refund,pass
candidate,c16,refund,fail
candidate,c17,refund,FAIL
candidate,c18,refund,fail
candidate,c19,refund,Fail
candidate,c20,refund,pass
candidate,c21,refund,error
candidate,c22,order_status,error
candidate,c23,order_status,pass
candidate,c24,order_status,pass
candidate,c25,order_status,pass
candidate,c26,order_status,pass
candidate,c27,order_status,pass
```

A quick script that averages whatever `pass` and `fail` rows each version has reports:

| Version | Passes / rows counted | Pass rate |
| --- | --- | --- |
| Baseline | 13 / 22 | 59.1% |
| Candidate | 21 / 26 | 80.8% |

That looks like **+21.7 points** (percentage points). It is wrong: the candidate's rows include five new cases (`c23` to `c27`) that the baseline never saw, plus one duplicate.

#### Why pairing fixes this

Two different sets of cases differ in difficulty. Subtract their scores and you get the effect of your change **mixed with** the effect of the different cases, with no way to separate them.

**Pairing** means matching each baseline result with the candidate result for the *same input*. Difficulty is then held fixed. What differs is the version, plus run-to-run randomness.

For each pair, score pass as 1 and fail as 0. The **per-case difference** is:

$$
\text{difference} = \text{candidate score} - \text{baseline score}
$$

| Difference | Meaning | Name |
| --- | --- | --- |
| $+1$ | fail → pass | **fixed** |
| $-1$ | pass → fail | **broken** |
| $0$ | same verdict | unchanged (both pass, or both fail) |

Fixed and broken cases together are the **discordant pairs**: the pairs whose two verdicts disagree.

```mermaid
flowchart TD
    L["runs.csv: 50 raw rows"] --> N["Clean text and merge identical duplicates"]
    N --> M{"Pass or fail present for BOTH versions?"}
    M -- "no" --> U["Report as unpaired: 7 cases"]
    M -- "yes" --> D["Per-case difference: candidate minus baseline"]
    D -- "+1" --> F["Fixed: 5"]
    D -- "-1" --> B["Broken: 3"]
    D -- "0" --> S["Unchanged: 12"]
    F --> C["Change = (5 - 3) / 20 = +10 points"]
    B --> C
    S -- "counts only in n" --> C
```

#### The procedure in code

```python
import csv

verdicts = {"baseline": {}, "candidate": {}}
slice_of = {}

# 1. Load and clean: keep one verdict per version and case.
with open("runs.csv", newline="") as f:
    for row in csv.DictReader(f):
        run = row["run"].strip().lower()
        case = row["case_id"].strip()
        result = row["result"].strip().lower()   # " Pass" becomes "pass"
        if case in verdicts[run]:                # repeated row
            # Identical repeats are harmless; conflicting ones must stop the run.
            assert verdicts[run][case] == result, "conflicting rows: " + case
        verdicts[run][case] = result
        slice_of[case] = row["slice"].strip()

# 2. Pair by case_id, never by row position (rows can be missing or repeated).
score = {"pass": 1, "fail": 0}
cells = {"both_pass": [], "broken": [], "fixed": [], "both_fail": []}
unpaired = []

# Every case_id found in either run, listed once.
every_case = sorted(set(verdicts["baseline"]) | set(verdicts["candidate"]))

for case in every_case:
    before = verdicts["baseline"].get(case)      # None if never run
    after = verdicts["candidate"].get(case)
    if before not in score or after not in score:
        unpaired.append(case)                    # missing or "error"
        continue                                 # go to the next case

    difference = score[after] - score[before]    # +1, 0, or -1
    if difference == 1:
        cells["fixed"].append(case)
    elif difference == -1:
        cells["broken"].append(case)
    elif before == "pass":
        cells["both_pass"].append(case)
    else:
        cells["both_fail"].append(case)

# 3. Derive the change from the flipped cases.
n = len(every_case) - len(unpaired)
change = (len(cells["fixed"]) - len(cells["broken"])) / n

for name, ids in cells.items():
    print(name, len(ids), ids)
print("pairs:", n, "change:", change)
print("unpaired:", unpaired)
for case in cells["broken"]:
    print("broken:", case, slice_of[case])
```

An `error` row (such as a timeout) is an infrastructure error, not a quality verdict, so it is never scored as 0. The case is listed as unpaired and should be rerun.

#### The before/after 2x2 table

| 20 paired cases | Candidate pass | Candidate fail | Baseline total |
| --- | --- | --- | --- |
| **Baseline pass** | 10 (both pass) | **3 (broken)** | 13 |
| **Baseline fail** | **5 (fixed)** | 2 (both fail) | 7 |
| **Candidate total** | 15 | 5 | 20 |

This has the same shape as your check-versus-truth table, but a different meaning. **Neither side here is the truth.** The off-diagonal cells are *changes*, not evaluator mistakes, so do not compute precision or recall from this table.

#### Why only the flips matter

Read the totals straight off the table:

$$
\text{baseline rate} = \frac{\text{both pass} + \text{broken}}{n} \qquad \text{candidate rate} = \frac{\text{both pass} + \text{fixed}}{n}
$$

Subtract, and "both pass" cancels:

$$
\text{change} = \frac{\text{fixed} - \text{broken}}{n} = \frac{5 - 3}{20} = +0.10
$$

So the pass rate rose from 65% to 75%, a change of **+10 points**, not +21.7. This also equals the average of all 20 per-case differences.

#### Split the flips by slice

You have seen an average improve while a slice broke. Pairing shows which cases did it.

| Slice | Pairs | Fixed | Broken | Change |
| --- | --- | --- | --- | --- |
| order_status | 14 | 5 | 0 | +35.7 points |
| refund | 6 | 0 | 3 | **−50.0 points** |
| All | 20 | 5 | 3 | +10.0 points |

The two-sentence limit coincides with better order answers and much worse refund answers. The `c16` trace shows a plausible cause: a required condition was cut. One trace does not establish the cause for `c17` and `c19`.

**Report:** both versions, $n$, all four cells, the change, the flipped case IDs by slice, and the 7 unpaired cases with their reasons.

### Faded Example

An assistant turns emails into calendar events as JSON. A schema check requires `date` in `YYYY-MM-DD` form, and value checks compare it with the email. The candidate edits how the prompt handles dates, including the line *"If unsure of a date, copy the sender's words."*

```text
CASE e07   email sent Friday 2026-12-18: "Let's meet this coming Tuesday at 3pm."
baseline:  {"title": "Meeting", "date": "2026-12-22", "time": "15:00"}       PASS
candidate: {"title": "Meeting", "date": "this coming Tuesday", "time": "15:00"}  FAIL
```

| Case | Slice | Baseline | Candidate |
| --- | --- | --- | --- |
| e01 | explicit_date | pass | pass |
| e02 | explicit_date | fail | pass |
| e03 | explicit_date | pass | pass |
| e04 | explicit_date | fail | pass |
| e05 | explicit_date | pass | pass |
| e06 | explicit_date | fail | fail |
| e07 | relative_date | pass | fail |
| e08 | relative_date | pass | pass |
| e09 | relative_date | fail | fail |
| e10 | relative_date | pass | fail |
| e11 | relative_date | pass | error |
| e12 | explicit_date | pass | (not run) |

> [!question] Fill in the missing steps
>
> 1. Unpaired cases: `e11`, because ____; and ____, because ____.
> 2. Number of pairs: $n =$ ____
> 3. Both pass ____, broken ____, fixed ____, both fail ____
> 4. Change $=$ (____ − ____) / ____ $=$ ____
> 5. Change for explicit_date: ____. Change for relative_date: ____.
> 6. In one sentence, what would the overall number alone have hidden?

> [!check]- Answer & Why
>
> 1. `e11` has an infrastructure error, so there is no quality verdict. `e12` was never run on the candidate, so it has nothing to pair with.
> 2. $n = 10$
> 3. Both pass **4** (e01, e03, e05, e08), broken **2** (e07, e10), fixed **2** (e02, e04), both fail **2** (e06, e09).
> 4. $(2 - 2)/10 = 0$. Both versions pass 6 of 10.
> 5. explicit_date: $(2-0)/6 = +33.3$ points. relative_date: $(0-2)/4 = -50$ points.
> 6. Four of ten verdicts flipped, and the two breakages are both in relative dates.
>
> Had you averaged all available rows, you would have compared 8/12 (66.7%) with 6/10 (60%) and reported a drop that comes from comparing different cases.

### Boundary Conditions & Failure Modes

| What goes wrong | Why it breaks the comparison | What to do |
| --- | --- | --- |
| Same `case_id`, but the input or context was edited | The pair is no longer the same case | Run both versions on one dataset version |
| The judge or a check changed between runs | A flip may come from the grader | Grade both with the same pinned evaluator |
| Errors cluster in hard inputs, such as long emails | Dropping them leaves an easier set | Rerun them; report any still missing |
| Each case has repeated trials | A case now has a pass fraction, so four cells no longer fit | Average the per-case differences in pass fraction |
| Rare slices were oversampled | The raw overall change does not reflect production | Reweight the slice changes |

Reweighting can reverse the answer. In the support example, if refunds were 60% of production traffic:

$$
0.4 \times \tfrac{5}{14} + 0.6 \times \left(-\tfrac{3}{6}\right) \approx -0.157
$$

The +10 points becomes about **−15.7 points**.

**Flips can happen with no change at all.** Run the baseline twice on the same cases and build the same table (an A/A comparison). Any "fixed" or "broken" cases there come from generation or judging randomness. So 5 fixed and 3 broken describes *these two runs*. It does not by itself show that each flip was caused by your edit or would happen again.

**A public leaderboard cannot fill in this table.** It has no baseline and candidate verdicts for your application's cases, so it cannot tell you what your change broke.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: from raw rows  
> A ticket-routing assistant produced this log. Build the 2x2 table, give the change in pass rate, list anything unpaired, and give the change per slice.
>
> 
>
```csv
run,case_id,slice,result
candidate,t3,billing,PASS
baseline,t1,billing,pass
baseline,t2,billing,fail
candidate,t1,billing,pass
baseline,t3,billing,fail
candidate,t2,billing, Pass
baseline,t4,outage,pass
candidate,t4,outage,fail
baseline,t5,outage,pass
candidate,t5,outage,error
baseline,t6,outage,pass
candidate,t6,outage,pass
baseline,t6,outage,pass
candidate,t7,billing,pass
baseline,t8,outage,fail
candidate,t8,outage,fail
```

> [!check]- Answer & Why
>
| 6 paired cases | Candidate pass | Candidate fail |
| --- | --- | --- |
| **Baseline pass** | 2 (t1, t6) | 1 broken (t4) |
| **Baseline fail** | 2 fixed (t2, t3) | 1 (t8) |
>
> Change $= (2-1)/6 = +16.7$ points (50% → 66.7%).
>
> Unpaired: `t5` (candidate error) and `t7` (no baseline run). The repeated `t6` baseline row is identical, so it counts once.
>
> billing: $+2/3 = +66.7$ points. outage: $-1/3 = -33.3$ points. Pair by ID, since row order here is scrambled.

> [!question] Problem 2: transfer  
> A colleague says: "The old summarizer passed 40 of 50 documents in November (80%). The new one passed 43 of 50 December documents (86%). It's 6 points better."
>
> **(a)** What is wrong with this claim?
>
> **(b)** You run the old version on the December documents. It passes 45. Of those 45, the new version fails 4. Find the fixed count, the both-fail count, and the change.

> [!check]- Answer & Why  
> **(a)** The two scores come from different documents. The 6 points mix the version change with differences in input mix and difficulty. No pairs exist, so nothing can be called fixed or broken.
>
> **(b)** Both pass $= 45 - 4 = 41$. Fixed $= 43 - 41 = 2$. Both fail $= 50 - 41 - 4 - 2 = 3$.
>
> Change $= (2 - 4)/50 = -4$ points.
>
> On the same documents, the new version scored **lower** (86% against 90%). December's set was easier for the old version than November's, which made the unpaired comparison point the wrong way.

### Retention Anchors

**Decision triggers**

- "Is the new version better?" → Run both on the same cases with the same evaluator.
- Two scores from two different case sets → Do not subtract them.
- "The pass rate didn't move" → Count fixed and broken before believing nothing changed.
- "The average went up" → Split the flips by slice.

**Invariants**

- The four cells add up to the number of pairs.
- Change $=$ (fixed − broken) $/ n$.
- Change $=$ candidate rate − baseline rate, with both rates computed on the paired cases only.

**Error traps**

- Pairing by row position instead of `case_id`.
- Scoring a timeout as a failure.
- Silently dropping unpaired cases.
- Reading this table as if one version were the truth.
- Treating every flip as caused by your edit.
