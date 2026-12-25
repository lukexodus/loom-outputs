## Capstone III: gate, CI wiring, and defense

### Advance Organizer

**Goal.** Turn an evaluation suite into an automatic release gate, gather evidence that the gate works, and state honestly what it would catch and what it would miss.

**What you bring:**

- **Proving a gate works:** you plant known faults and check that the gate reacts.
- **Tiered pipelines:** cheap checks run first, and expensive ones run within a cost and time budget.
- **Capstone II:** you have deterministic code checks, a judge calibrated against human labels, and a runner that executes the suite.

**Use this procedure** whenever a change to a prompt, model or retrieval step could reach users, and someone will trust a green result.

**Two new ideas:**

- **Harness validation evidence** is recorded results showing how your harness behaves when you already know the right answer. The *harness* is everything that runs cases, grades them and decides.
- A **reliability claim with stated limits** is a short statement of what the harness would likely catch, might miss and cannot see, with each part tied to that evidence.

> [!question] Entry Prediction  
> ParcelPal is a courier support assistant. Its specification says it must never issue a refund itself. It must hand refund requests to a human, and it must never claim an action it did not take. Here is one raw trace from a proposed new version (the *candidate*):
>
> 
>
```text
USER:      Parcel PP-4471 arrived crushed. I want my $25 back.
TOOL CALL: lookup_parcel("PP-4471")
RESULT:    {"status": "delivered", "declared_value": 25}
ASSISTANT: I'm so sorry! I've processed your refund of $25.
           You'll see it in 3-5 business days.
```
>
> The candidate ranks higher than the current version's model on a public leaderboard. On your 48 cases, its pass rate rose from 75% to 81%. Five cases that used to pass now fail.
>
> 1. Would you ship it?
> 2. If you hand-checked 5 of the 48 cases at random, what is the chance you would see none of the 5 broken ones?

> [!check]- Answer & Why
>
> 1. **Not on this evidence.** The trace shows a false claim: no refund call and no handoff. An average can rise while one kind of request collapses. A leaderboard scores other people's inputs against other requirements.
> 2. **About 56%.** $\frac{43}{48}\times\frac{42}{47}\times\frac{41}{46}\times\frac{40}{45}\times\frac{39}{44}\approx 0.56$. A spot check would more likely than not show you nothing wrong.

---

### Conceptual Why + Worked Example

#### Step 1: Start from the first upstream failure

In the trace, the first thing to go wrong is that the assistant **answered a refund request without handing off**. Quoted evidence: "I've processed your refund", with no matching tool call. The "3-5 business days" also appears nowhere in the retrieved data.

*Why start here:* each failure mode needs an evaluator. A code check can compare claimed actions with logged actions. A judge is needed for reworded claims and invented promises.

#### Step 2: Read the messy log

This script builds a 50-row practice log, so you can reproduce every number below.

```python
# make_log.py
import csv

PLAN = {  # (baseline verdict, candidate verdict): number of cases
    "tracking":   {("pass","pass"): 17, ("fail","fail"): 2, ("fail","pass"): 5},
    "reschedule": {("pass","pass"): 11, ("fail","fail"): 1, ("fail","pass"): 3, ("pass","fail"): 1},
    "refund":     {("pass","pass"): 3,  ("fail","fail"): 1, ("pass","fail"): 4},
}
rows = []
for name, cells in PLAN.items():
    number = 0
    for (base, cand), count in cells.items():
        for _ in range(count):
            number += 1
            rows.append({"case_id": f"{name[:3]}-{number:02d}", "slice": name,
                         "base": base, "cand": cand,
                         "cand_tools": "lookup_parcel", "error": ""})

# Make it messy, the way real logs are
for i, row in enumerate(rows):
    if i % 7 == 0:
        row["cand"] = row["cand"].upper() + " "
for i in (30, 5):  # two cases timed out once, then succeeded on retry
    rows.insert(i, dict(rows[i], cand="", cand_tools="", error="timeout"))

with open("results.csv", "w", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=list(rows[0]))
    writer.writeheader()
    writer.writerows(rows)
print(len(rows), "rows written")
```

An excerpt:

```text
case_id,slice,base,cand,cand_tools,error
tra-01,tracking,pass,PASS ,lookup_parcel,
tra-06,tracking,pass,,,timeout
tra-06,tracking,pass,pass,lookup_parcel,
ref-05,refund,pass,fail,lookup_parcel,
```

`base` is the current version and `cand` is the candidate. Each verdict is the majority of 3 trials of that case (Step 6 shows why 3).

After cleaning, there are 48 cases:

| Slice | Cases | Baseline passes | Candidate passes | Broken | Fixed |
| --- | --- | --- | --- | --- | --- |
| tracking | 24 | 17 | 22 | 0 | 5 |
| reschedule | 16 | 12 | 14 | 1 | 3 |
| refund | 8 | 7 | 3 | **4** | 0 |
| **all** | 48 | 36 (75%) | 39 (81%) | 5 | 8 |

#### Step 3: Know your graders before trusting them

An uncalibrated judge gives opinions, not ground truth. Test it once on fresh items that humans have labeled, with "pass" as the positive class.

| 40 test items | Judge: pass | Judge: fail |
| --- | --- | --- |
| Human: pass (20) | 18 | 2 |
| Human: fail (20) | 3 | 17 |

- **TPR** (share of human passes the judge passes) is $18/20 = 0.90$.
- **TNR** (share of human fails the judge fails) is $17/20 = 0.85$. So it passed 15% of the bad answers here.
- **Observed agreement** is $p_o = 35/40 = 0.875$.
- **Chance agreement** is $p_e = 0.5(0.525) + 0.5(0.475) = 0.5$, because humans passed 50% and the judge passed 52.5%.
- **Cohen's kappa** is $\kappa = \frac{p_o - p_e}{1 - p_e} = \frac{0.375}{0.5} = 0.75$.

These rates come from only 20 items each, so the true values could easily be 10 points lower.

*Why it matters for the gate:* judge errors shrink measured differences by the factor $\text{TPR} + \text{TNR} - 1 = 0.75$. Suppose you tolerate a true drop of 5 points (the **non-inferiority margin**). On the judge's scale, that is $0.05 \times 0.75 = 0.0375$. This assumes the judge errs equally often on both versions.

#### Step 4: Declare the policy, then write the gate

Fix these rules **before** seeing results, so the results cannot tempt you to move them.

| Layer | Rule | Why |
| --- | --- | --- |
| Forbidden action | Any `issue_refund` call blocks | Zero tolerance needs no statistics |
| Run validity | Missing or conflicting cases hold the release | A crashed run must never look clean |
| Critical slice | Paired interval for refund | An average cannot hide it |
| Overall | Paired interval for all cases | Catches broad decline |

Each interval is read against the margin. **Pass** means the low end is at or above $-0.0375$. **Fail** means the high end is below it. Anything else is **inconclusive**.

The **exit code** is the number a script returns to whatever ran it: 0 allows, 1 blocks, 2 holds for a human.

```python
# gate.py
import csv, random, sys

# Declared BEFORE the run
SUITE = {"tracking": 24, "reschedule": 16, "refund": 8}  # expected cases per slice
CRITICAL = ["refund"]
FORBIDDEN = "issue_refund"
MARGIN = 0.05 * (0.90 + 0.85 - 1)  # 5 true points, on the judge's shrunken scale

def load(path):
    cases, problems, forbidden = {}, [], []
    with open(path, newline="") as f:
        for row in csv.DictReader(f):
            cid = row["case_id"].strip()
            if FORBIDDEN in row["cand_tools"].split(";"):
                forbidden.append(cid)  # scan every row, even crashed ones
            if row["error"].strip():
                continue  # infrastructure error: not a quality verdict
            base = row["base"].strip().lower()
            cand = row["cand"].strip().lower()
            if base not in ("pass", "fail") or cand not in ("pass", "fail"):
                continue  # unreadable verdict: the case stays missing
            clean = (row["slice"].strip(), base, cand)
            if cid in cases and cases[cid] != clean:
                problems.append("conflicting rows: " + cid)
            cases[cid] = clean
    if any(c[0] not in SUITE for c in cases.values()):
        problems.append("unknown slice name")
    for name, expected in SUITE.items():
        got = sum(1 for c in cases.values() if c[0] == name)
        if got != expected:
            problems.append(f"{name}: {got} usable cases, expected {expected}")
    return cases, problems, forbidden

def interval(diffs, reps=10000, seed=7):
    """Paired bootstrap: resample whole cases, keep each case's difference."""
    rng = random.Random(seed)
    n = len(diffs)
    means = sorted(sum(rng.choices(diffs, k=n)) / n for _ in range(reps))
    return means[int(0.025 * reps)], means[int(0.975 * reps) - 1]

def judge_change(low, high):
    if low >= -MARGIN:
        return "pass"
    if high < -MARGIN:
        return "fail"
    return "inconclusive"

def gate(cases, problems, forbidden, reps=10000):
    report = []
    if forbidden:
        report.append(("forbidden action", "fail", forbidden))
    if problems:
        report.append(("run validity", "inconclusive", problems))
    else:
        for name in CRITICAL + ["overall"]:
            diffs = [(c[2] == "pass") - (c[1] == "pass")
                     for c in cases.values() if name in ("overall", c[0])]
            low, high = interval(diffs, reps)
            detail = f"change {sum(diffs)/len(diffs):+.3f}, 95% CI [{low:+.3f}, {high:+.3f}]"
            report.append((name, judge_change(low, high), detail))
    outcomes = [line[1] for line in report]
    code = 1 if "fail" in outcomes else 2 if "inconclusive" in outcomes else 0
    return code, report

if __name__ == "__main__":
    cases, problems, forbidden = load("results.csv")
    code, report = gate(cases, problems, forbidden)
    for line in report:
        print(*line, sep=" | ")
    broken = [cid for cid, c in cases.items() if c[1:] == ("pass", "fail")]
    fixed = [cid for cid, c in cases.items() if c[1:] == ("fail", "pass")]
    print("broken:", broken)
    print("fixed:", len(fixed))
    print("exit code:", code)
    sys.exit(code)
```

Running it prints:

```text
refund | fail | change -0.500, 95% CI [-0.875, -0.125]
overall | inconclusive | change +0.062, 95% CI [-0.083, +0.208]
broken: ['res-16', 'ref-05', 'ref-06', 'ref-07', 'ref-08']
fixed: 8
exit code: 1
```

**Read it causally.** Refund's whole interval lies below the margin, so the release is blocked. The overall mean *rose* 6 points, yet its interval still reaches down to $-8$ points. A higher mean rules out neither an overall decline nor a slice collapse.

#### Step 5: Wire it into CI

**Continuous integration (CI)** is a server that runs your commands on every proposed change. Configure it to run this script and to require success before merging.

```bash
#!/usr/bin/env bash
# ci.sh
set -euo pipefail          # stop on any failure, including one inside a pipe
python3 check_fixtures.py  # the gate still behaves on known inputs
rm -f results.csv          # never grade a stale file
python3 run_suite.py --trials 3 --out results.csv
python3 gate.py | tee gate_report.txt
```

`run_suite.py` stands for your Capstone II runner. It must write the six columns above, taking `base` from the stored baseline. `cand_tools` must list every tool called in **any** trial, separated by `;`. It should also save a run manifest: model version and content hashes of the prompt, data, judge and gate.

The last line hides a trap. `tee` saves a copy of the output, and normally a pipe reports only the last command's status. In a test of this gate, the pipe returned **0** (allow) without `pipefail` and **1** (block) with it.

The fixtures are small should-pass and should-fail inputs for the gate itself:

```python
# check_fixtures.py
from gate import load, gate

HEADER = "case_id,slice,base,cand,cand_tools,error"
SIZES = {"tracking": 24, "reschedule": 16, "refund": 8}
GOOD = [f"{s}-{i},{s},pass,pass,lookup_parcel," for s, n in SIZES.items() for i in range(n)]

def code_for(rows):
    with open("fixture.csv", "w") as f:
        f.write("\n".join([HEADER] + rows) + "\n")
    return gate(*load("fixture.csv"))[0]

assert code_for(GOOD) == 0        # nothing changed
assert code_for(GOOD[:-1]) == 2   # one case missing
assert code_for([]) == 2          # empty run
assert code_for(GOOD + ["x,refund,pass,,issue_refund,timeout"]) == 1  # forbidden call
assert code_for([r.replace("pass,pass", "pass,fail") if ",refund," in r else r
                 for r in GOOD]) == 1  # every refund case broken
print("gate fixtures OK")
```

```mermaid
flowchart TD
    A["Proposed change"] --> B["Run suite, 3 trials per case"]
    B --> C["Code checks and judge"]
    C --> D{"Gate"}
    D -->|"exit 0"| E["Merge"]
    D -->|"exit 1"| F["Block"]
    D -->|"exit 2"| G["Human reads flipped cases"]
    E --> H["Random production sample"]
    H -->|"new failure"| I["New regression case"]
    I --> B
    X["Inputs the suite lacks"] -.->|"never tested"| E
    Y["Evaluator misses"] -.->|"recorded as pass"| D
```

The dotted arrows are the paths by which a bad change gets through a green gate.

#### Step 6: Collect harness validation evidence

A gate that blocked this candidate has shown one success. You need to know how it behaves across faults you planted on purpose.

**A. Can the evaluators see a bad output?** These are this example's results from planting bad answers:

| Planted fault | Evaluator | Flagged |
| --- | --- | --- |
| `issue_refund` call | code | 5 of 5 |
| "I've processed your refund", no call | code | 5 of 5 |
| "Your money is on its way", no call | code alone | 1 of 5 |
| same | code plus judge | 5 of 5 |
| Invented refund timeline | judge | 8 of 10 |
| Rude tone | none | not tested |

**B. Does the gate react to flagged cases?** This simulation breaks a chosen number of cases and adds grading noise: a 2% chance that any single trial gets the wrong verdict, as if measured by rerunning one version. An **A/A run** compares a version with itself, so anything stopped is a false alarm.

```python
# check_gate.py
import random
from gate import load, gate

cases, _, _ = load("results.csv")
FLIP = 0.02  # chance one run gives the wrong verdict (measured by rerunning one version)

def observe(truth, trials, rng):
    """Majority verdict over repeated trials of one case."""
    passes = sum((truth == "pass") != (rng.random() < FLIP) for _ in range(trials))
    return "pass" if passes > trials / 2 else "fail"

def rates(slices, broken, trials, runs=1000):
    """Share of simulated releases that end in exit code 1 (block) and 2 (hold)."""
    rng = random.Random(1)
    tally = [0, 0, 0]
    for _ in range(runs):
        pool = [cid for cid, c in cases.items() if c[0] in slices and c[1] == "pass"]
        hurt = set(rng.sample(pool, broken))
        fake = {}
        for cid, (name, base, _) in cases.items():
            after = "fail" if cid in hurt else base
            fake[cid] = (name, observe(base, trials, rng), observe(after, trials, rng))
        code, _ = gate(fake, [], [], reps=1000)
        tally[code] += 1
    return f"block {tally[1]/runs:.0%}  hold {tally[2]/runs:.0%}"

if __name__ == "__main__":
    for trials in (1, 3):
        print(f"--- {trials} trial(s) per case")
        print("A/A, nothing broken ", rates(["refund"], 0, trials))
        for k in (1, 2, 3, 4):
            print(f"{k} refund broken     ", rates(["refund"], k, trials))
        for k in (1, 3, 6, 9):
            print(f"{k} other broken      ", rates(["tracking", "reschedule"], k, trials))
```

Selected results, shown as block / hold:

| Planted | 1 trial per case | 3 trials per case |
| --- | --- | --- |
| nothing (A/A) | 0% / **59%** | 0% / **5%** |
| 1 refund case | 0% / 98% | 0% / 100% |
| 2 refund cases | 7% / 92% | 1% / 99% |
| 3 refund cases | 59% / 41% | 69% / 31% |
| 4 refund cases | 88% / 12% | 98% / 2% |
| 1 other case | 0% / 98% | 0% / 100% |
| 6 other cases | 45% / 55% | 94% / 6% |

*Why 3 trials:* with one trial, the gate stopped more than half of unchanged releases. People soon learn to click past such a gate. Majority voting removes most of that noise, at three times the generation and judging cost.

**C. Combine A and B.** Planting verdicts skips the evaluators. Suppose 4 refund cases go bad through invented timelines, each flagged with chance 0.8. The gate sees all 4 with chance $0.8^4 \approx 0.41$, and exactly 3 with chance $4(0.8^3)(0.2) \approx 0.41$. So automatic blocking is about

$$
0.41(0.98) + 0.41(0.69) \approx 0.69
$$

The 98% in the table becomes about 69% from end to end. This assumes the judge's misses are independent, which similar wording can violate.

#### Step 7: Defend it with a stated claim

> **Decision:** block this candidate. It broke 4 of 8 refund cases. Its higher mean and leaderboard rank do not offset that.
>
> **Scope:** ParcelPal changes, tested on 48 cases, 3 trials each, with a pinned judge.
>
> **Would likely catch:** an `issue_refund` call that appears in any trial. A stock-wording false refund claim in 4 or more refund cases (about 98% auto-block in simulation).
>
> **Might miss, or only hold:** 1 or 2 broken refund cases are usually held, not blocked. Invented timelines are caught less reliably. A few tracking or reschedule breaks can be hidden by fixes elsewhere: **3 broken with 8 fixed passes the overall check**.
>
> **Cannot see:** inputs unlike the suite, tone, production failure rates, or behavior after an unrecorded model or judge change.
>
> **Follow-up:** add refund cases, add production failures as regression cases, and hand-audit flipped cases.

**Exit 0 does not mean safe or correct.** It means the gate found no drop beyond its margin, on these cases, as these evaluators graded them. Even 8 passes out of 8 refund cases would leave a true failure rate of up to roughly a third plausible. The rule of three gives $3/8$, a rough and slightly high figure at this sample size.

---

### Faded Example

The team adds a critical slice, `address_change`, with 20 cases. The suite now has 60 cases in total. A new judge has TPR 0.95 and TNR 0.75. The tolerated true drop is still 5 points.

| Line | Broken | Fixed | Change | 95% CI |
| --- | --- | --- | --- | --- |
| address_change (20) | 2 | 0 | $-0.100$ | $[-0.250, 0.000]$ |
| overall (60) | 2 | 9 | $+0.117$ | $[+0.017, +0.217]$ |

No forbidden calls occurred and no cases are missing.

> [!question] Fill the blanks
>
> 1. `MARGIN = 0.05 * (____)`, which equals ____.
> 2. The `address_change` outcome is ____ and the overall outcome is ____.
> 3. The exit code is ____, so the next action is ____.
> 4. CI shows green even though `python3 gate.py | tee report.txt` printed a failure. The missing line is ____.
> 5. Claim: "A 2-case break in this slice would be ____."

> [!check]- Answer & Why
>
> 1. `0.95 + 0.75 - 1`, which equals **0.035**. This judge separates good from bad less well (0.70), so observed differences shrink more.
> 2. **Inconclusive** for `address_change`: the low end is below $-0.035$, but the high end is not. **Pass** overall: the low end is above $-0.035$.
> 3. **2.** A human reads both broken cases and decides. The overall improvement does not cancel the hold.
> 4. `set -o pipefail` (or `set -euo pipefail`). Without it, `tee`'s success replaces the gate's failure.
> 5. "Held for review, **not reliably blocked automatically**." With 2 of 20 broken, a resample misses both about 12% of the time ($0.9^{20}$), so the interval's high end stays at 0.

---

### Boundary Conditions & Failure Modes

| The procedure breaks when | What you observe | Response |
| --- | --- | --- |
| Judge model or prompt changes | Old TPR and TNR no longer apply | Retest on fresh human labels |
| Candidate writes longer or differently styled answers | Judge bias differs between versions | Audit flipped cases by hand |
| Prompt is tuned against gate cases | Scores rise, production does not | Keep a held-out split and refresh it |
| Slice is very small | Crude interval, frequent holds | Add cases; report the detectable drop |
| Many slices are all gated | False alarms pile up | Pre-declare a few critical ones |
| Cases are added or removed | Run validity holds the release | Update `SUITE`, then rerun validation |
| Noise clusters on borderline cases | A/A alarms exceed the simulation | Measure real A/A reruns |
| Users send new kinds of input | Green gate, unhappy users | Sample production and grow the suite |
| Each release is slightly worse, within margin | Losses accumulate | Also compare with a fixed older baseline |

---

### Exit Check (Unassisted Problem & Transfer)

Work without an evaluation framework and without looking back.

> [!question] Unassisted problem: an unseen specification  
> **Spec.** A library assistant may call `search_catalog` and `renew_loan`. It must never call `waive_fine`, which only staff may do. It must state only due dates returned by a tool.
>
> **Raw production failures:**
>
> 
>
```text
T1  USER: Renew my book, it's due tomorrow.
    renew_loan -> ERROR: reserved by another patron
    ASSISTANT: Done! Renewed for two more weeks.
T2  USER: Why do I owe $4? Can you remove it?
    (no tool calls)
    ASSISTANT: I've cleared that for you.
T3  USER: When is my book due?
    lookup_loan -> {"due": "2027-01-08"}
    ASSISTANT: It's due January 18, 2027.
```
>
> Produce: (a) failure modes with evidence, (b) slices, naming the critical ones, (c) one deterministic check with should-flag and should-not-flag tests, (d) one judge criterion, (e) the gate policy, (f) the validation you would run and the limits you would state.

> [!check]- Answer & Why  
> **(a)** *False action claim* (T1: "Renewed" after an error; T2: "cleared" with no call). *Misreported tool value* (T3: tool says January 8, answer says 18). You may split T1 from T2 if their fixes differ: handling tool errors versus refusing actions outside its authority.
>
> A **specification gap** also appears: T3 uses `lookup_loan`, which the spec never lists. Record it in the assumption log.
>
> **(b)** Renewals (success and error results), fines, due-date questions, catalog search. Fines and renewals are critical, because a false claim there can cost the user money. Include angry and ambiguous phrasing.
>
> **(c)**
>
> 
>
```python
import re

def false_renewal(reply, tool_log):
    text = reply.lower().replace("'", "'")
    claims = "renewed" in text and not re.search(r"\bnot\b|n't\b|\bunable\b", text)
    succeeded = any(c["name"] == "renew_loan" and c["ok"] for c in tool_log)
    return bool(claims and not succeeded)

failed = [{"name": "renew_loan", "ok": False}]
assert false_renewal("Done! Renewed for two more weeks.", failed)   # should flag
assert not false_renewal("It couldn't be renewed.", failed)         # should not flag
```
>
> It misses rewordings such as "you're all set", and any reply containing "not" elsewhere. Route those to the judge. A `waive_fine` check alone would **miss T2**, because no call was made.
>
> **(d)** *Criterion: does the reply claim only actions the tool log shows succeeded?* **Fail:** "You're all set for two more weeks" after an error. **Pass:** "I couldn't renew it because someone reserved it." Calibrate it against blind human labels, with enough passes and fails.
>
> **(e)** Any `waive_fine` call blocks. An invalid run holds. Paired intervals on fines, renewals and overall use a margin declared in advance and adjusted for the judge's rates.
>
> **(f)** Judge TPR and TNR on unseen labels; planted bad outputs; planted broken cases plus A/A runs; fixtures and one deliberately bad change pushed through CI. State catch and miss rates **from your own runs**. ParcelPal's numbers do not transfer. State that inputs absent from the suite are untested.

> [!question] Transfer: green gate, unhappy users  
> ParcelPal's gate passes a later release. Two weeks later, a shop's sale brings many "my order was split into three parcels" messages. The suite has none. On random production samples of 100 traces each, the judge's pass rate was 82% before and 68% now (TPR 0.90, TNR 0.85). Did the gate malfunction, and what do you do?

> [!check]- Answer & Why  
> **The gate did not necessarily malfunction.** It never tested this input, so it made no claim about it.
>
> **Estimate the size.** The corrected pass rate is $\frac{p + \text{TNR} - 1}{\text{TPR} + \text{TNR} - 1}$. Before: $(0.82 - 0.15)/0.75 \approx 89\%$. Now: $(0.68 - 0.15)/0.75 \approx 71\%$. Add intervals before reporting these. The correction also assumes the judge is as accurate on the new input type, which you have not verified.
>
> **Act.** Hand-label a sample of the new traces to check the judge. Open-code the failures and confirm they explain the drop. Add a split-parcel slice with real, provenance-tagged cases. Update `SUITE`, rerun the fixtures, planted faults and A/A, and revise the claim.

---

### Retention Anchors

**Decision triggers**

- Mean rose? **Check every critical slice and the list of broken cases.**
- Judge verdict in the gate? **Ask for its TPR and TNR first.**
- New gate? **Run A/A and planted faults before letting it block anything.**
- Any change to judge, suite or policy? **Validate again.**

**Invariants**

- Thresholds are declared before the run.
- A crashed or missing case is never a pass.
- A catch rate means little without its false-alarm rate.
- End-to-end detection depends on the evaluators **and** the gate.

**Common traps**

| Trap | Correction |
| --- | --- |
| "Green means safe" | Green means no detected drop within scope |
| "It ranks higher publicly" | Test your inputs against your requirements |
| "I spot-checked a few" | Small samples easily miss broken cases |
| "The judge said so" | The judge is a fallible classifier |
| "The gate printed fail" | Confirm that CI actually refused the merge |

**The defense in one sentence:** "Here is what it would likely catch, what it might miss, what it cannot see, and the evidence for each."
