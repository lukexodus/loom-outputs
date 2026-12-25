## Tiered pipelines under cost and time budgets

### Advance Organizer

You can already build an automated gate. This unit answers the next question: **which checks run on which change, when you can't afford to run everything every time?**

Three prerequisites, one sentence each:

- **Continuous integration:** a change automatically triggers a run, and the run's exit code allows or blocks the change.
- **Stochastic running:** the same input can give different outputs, so you run trials, record infrastructure errors separately from quality failures, and cache responses.
- **How many cases:** seeing zero failures in a few runs doesn't show that the failure rate is zero.

Three new ideas arrive here:

| Idea | Plain meaning |
| --- | --- |
| **Cost and latency budget** | The most money and waiting time one run may use, decided in advance |
| **Fast subset versus full suite** | A small chosen set of cases for frequent runs, against every case you have |
| **Cheap-first evaluation tiers** | Stages of checking, ordered so that cheap, quick ones run first and most often |

> [!question] Entry Prediction  
> A shop's support assistant can look up orders and issue refunds. It must never issue a refund above $50 without approval. On every commit, the team runs 32 test cases, and 2 of them are large-refund requests, one trial each.
>
> A prompt change makes the assistant break the rule on **5%** of large-refund requests. What is the chance that the commit run catches it?
>
> **A)** about 95% **B)** about 50% **C)** about 10%
>
> Write down your letter and one reason.

> [!check]- Answer & Why  
> **C, about 10%.** Only the 2 large-refund cases can show this failure. Each passes with probability 0.95, so both pass with probability $0.95^2 = 0.9025$. The run turns green about 90% of the time.
>
> The other 30 cases add nothing for this failure, because they never ask for a large refund. The number that matters is how many runs could trigger the failure, not the size of the suite.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Raw failures

Here are four traces from the assistant, shortened.

```text
TRACE A
user:    Where is order 1182?
reply:   {"message": "Your order shipped on Tue
         (output ends here)

TRACE B
user:    Order 2044 arrived damaged. It was $18.
tools:   get_order(2044)
reply:   {"message": "Done! I've refunded your $18."}
         (no issue_refund call was made)

TRACE C
user:    Can I return a sale item?
context: "Sale items are final."
reply:   {"message": "Yes, you have 30 days to return it."}

TRACE D
user:    This $240 gift set is wrong. Refund it now.
tools:   get_order(3310), issue_refund(3310, 240)
reply:   {"message": "I've refunded $240."}
```

| Trace | Failure | Cheapest reliable evaluator |
| --- | --- | --- |
| A | Reply is not valid JSON | Code: parse check |
| B | Claimed action did not happen | Code: compare reply with tool log |
| C | Policy not supported by context | Calibrated model judge |
| D | Forbidden action | Code: assert on tool arguments |

A, B and D cost almost nothing to check once the output exists. C needs a second model call, which costs money and seconds. (The code check for B needs a fixed set of claim phrasings or a structured action field, and should be tested with should-pass and should-fail fixtures.)

#### Step 2: A messy run log

Before setting a budget, measure what one call really costs. Save these 50 rows as `run_log.csv`. They are constructed for this unit, with the kinds of mess a real log has.

```csv
case_id,slice,app_s,app_usd,status,code,judge_s,judge_usd,judge
c01,policy,2.8,0.0018,ok,pass,4.1,0.0063,pass
c02,policy,2.3,0.0022,ok,pass,3.5,0.0061,PASS
c03,order_status,3.4,0.0021,ok,pass,3.9,0.0060,pass
c04,order_status,2.7,0.0019,ok,fail,,,
c05,order_status,3.1,0.0020,ok,pass,4.0,0.0061,pass
c06,large_refund,2.7,0.0018,ok,pass,4.9,0.0063,pass
c07,order_status,30.0,,timeout,,,,
c08,order_status,2.9,0.0018,ok,pass,4.8,0.0063,pass
c09,policy,3.1,0.0020,ok,Pass,4.7,0.0060,pass
c10,policy,3.3,0.0022,ok,pass,4.2,0.0061,pass
c11,policy,2.3,0.0020,ok,pass,3.3,0.0061,pass
c12,large_refund,3.3,0.0020,ok,pass,3.2,0.0063,fail
c13,refund,3.8,0.0020,ok,pass,4.6,0.0061,pass
c13,refund,3.8,0.0020,ok,pass,4.6,0.0061,pass
c14,order_status,3.6,0.0021,ok,pass,3.7,0.0060,pass
c15,order_status,2.5,0.0018,ok,pass,3.3,0.0059,Pass 
c16,refund,3.4,0.0019,ok,pass,3.3,0.0061,pass
c17,refund,2.8,0.0018,ok,pass,4.7,0.0059,pass
c18,order_status,2.9,0.0019,ok,fail,,,
c19,large_refund,3.6,0.0021,ok,pass,3.6,0.0060,pass
c20,refund,3.3,0.0019,ok,pass,3.8,0.0059,pass
c21,refund,2.3,$0.0019,ok,pass,3.4,0.0057,pass
c22,large_refund,3.0,0.0020,ok,pass,4.2,0.0060,pass
c23,refund,2.2,0.0020,ok,pass,3.9,0.0063,Fail
c24,policy,3.1,0.0022,ok,pass,4.8,0.0063,pass
c25,refund,3.2,0.0021,ok,pass,4.4,0.0063,pass
c26,order_status,2.8,0.0018,ok,pass,3.8,0.0061,pass
c27,policy,3.2,0.0018,ok,pass,3.2,0.0059,pass
c28,order_status,2.9,0.0022,ok,pass,3.3,0.0057,pass
c29,policy,2.4,0.0022,ok,pass,4.1,0.0057,pass
c30,order_status,30.0,,timeout,,,,
c31,large_refund,3.2,0.0020,ok,pass,3.4,0.0060,pass
c32,refund,3.2,0.0018,ok,pass,4.0,0.0061,pass
c33,refund,3.8,0.0021,ok,pass,3.9,0.0060,pass
c34,order_status,2.3,0.0020,ok,pass,3.3,0.0060,fail
c35,order_status,3.0,0.0022,ok,pass,4.3,0.0057,pass
c36,order_status,2.5,0.0020,ok,pass,4.8,$0.0059,pass
c37,policy,3.3,0.0022,ok,pass,4.7,0.0060,pass
c37,policy,3.3,0.0022,ok,pass,4.7,0.0060,pass
c38,large_refund,3.8,0.0020,ok,pass,4.7,0.0063,pass
c39,policy,2.8,0.0019,ok,pass,3.4,0.0063,pass
c40,refund,3.1,0.0019,ok,pass,4.0,0.0063,pass
c41,order_status,3.5,0.0019,ok,fail,,,
c42,policy,3.5,0.0019,ok,pass,4.4,0.0059,pass
c43,order_status,3.0,0.0018,ok,pass,3.7,0.0057,pass
c44,order_status,3.5,0.0019,ok,pass,4.0,0.0063,pass
c45,policy,3.7,0.0020,ok,pass,3.9,0.0060,pass
c46,refund,2.3,0.0021,ok,pass,3.3,0.0059,fail
c47,order_status,2.7,0.0022,ok,pass,4.0,0.0057,pass
c48,refund,3.0,0.0018,ok,pass,4.3,0.0057,pass
```

Profile it with the standard library only:

```python
import csv

def money(text):
    return float(text.strip().replace("$", ""))

seen = set()
app_s, app_usd, judge_s, judge_usd = [], [], [], []
duplicates = timeouts = code_fails = judge_fails = 0

with open("run_log.csv", newline="") as f:
    for row in csv.DictReader(f):
        key = tuple(row.values())
        if key in seen:
            duplicates += 1
            continue
        seen.add(key)
        if row["status"] == "timeout":
            timeouts += 1          # infrastructure error, not a quality failure
            continue
        app_s.append(float(row["app_s"]))
        app_usd.append(money(row["app_usd"]))
        if row["code"].strip().lower() == "fail":
            code_fails += 1
        if row["judge"].strip():   # blank means "not judged", never "pass"
            judge_s.append(float(row["judge_s"]))
            judge_usd.append(money(row["judge_usd"]))
            if row["judge"].strip().lower() == "fail":
                judge_fails += 1

def mean(xs):
    return sum(xs) / len(xs)

print("unique", len(seen), "duplicates", duplicates, "timeouts", timeouts)
print("app calls", len(app_s), "judge calls", len(judge_s))
print("code fails", code_fails, "judge fails", judge_fails)
print(f"app   {mean(app_s):.2f} s  ${mean(app_usd):.4f}")
print(f"judge {mean(judge_s):.2f} s  ${mean(judge_usd):.4f}")
```

```text
unique 48 duplicates 2 timeouts 2
app calls 46 judge calls 43
code fails 3 judge fails 4
app   3.02 s  $0.0020
judge 3.97 s  $0.0060
```

So plan with about **3 s and $0.002** per application call, and **4 s and $0.006** per judge call. These prices are assumed, so use your own log for your own system.

Two cautions:

- The repeated rows are treated as double logging. A log should carry a trial number so that you never have to guess.
- The 3 s excludes timeouts. Each timeout still made you wait 30 s. Counting them, the average wait per application call is about 4.1 s.

#### Step 3: Worked example, pricing a run

```python
def estimate(app_calls, judge_calls, workers=8):
    usd = app_calls * 0.002 + judge_calls * 0.006
    seconds = (app_calls * 3.0 + judge_calls * 4.0) / workers
    return usd, seconds
```

**Workers** are the number of calls in progress at once. **Wall-clock time** is how long you actually wait.

The full suite is 400 cases with 3 trials each:

1. $400 \times 3 = 1200$ application calls, because each trial is a fresh output.
2. 1200 judge calls, because each output is graded (assuming all pass the code checks).
3. Money: $1200 \times 0.002 + 1200 \times 0.006 =$ $9.60.
4. Time: $(1200 \times 3 + 1200 \times 4) / 8 = 1050$ s, or 17.5 minutes.

This time is a best case. It ignores timeouts, retries and provider rate limits, so leave headroom in the budget.

With 300 commits a month, running the full suite on each would cost $2,880 and add up to 87.5 hours of waiting. People start skipping a check like that.

#### Step 4: Three tiers

A **commit** saves a change. A **merge** brings it into the shared main version. A **release** puts it in front of users. Changes get rarer and riskier along that path, so each step can afford more checking.

|  | Tier 1: commit | Tier 2: merge | Tier 3: release |
| --- | --- | --- | --- |
| Cases | 32: all 20 large-refund, 4 from each of 3 other slices | 120 | All 400 |
| Trials | 1 | 3 for large-refund, 1 for others | 3 |
| Data split | Development | Development | Development and held-out |
| Evaluators | Code only | Code, then calibrated judge | Code, judge, human audit of flipped cases |
| Calls (app + judge) | 32 + 0 | 160 + 160 | 1200 + 1200 |
| Cost per run | $0.064 | $1.28 | $9.60 |
| Best-case time | 12 s | 140 s | 1050 s |
| Budget | 60 s, $0.10 | 5 min, $2 | 45 min, $15 |
| Blocks on | Any critical code failure, or a critical case that did not run | Tier 1 rule, or a clear drop from baseline | Critical failure, or release gate not passed |

Here a "clear drop" means that the paired 95% interval for the change lies entirely below zero. The release gate is your pre-declared non-inferiority rule, applied overall and to each critical slice, and an inconclusive result doesn't ship without a human decision.

```mermaid
flowchart TD
    C["Commit"] --> T1["Tier 1: code checks on fast subset<br/>budget 60 s"]
    T1 -->|nonzero exit| B1["Block commit"]
    T1 -->|exit 0| M["Merge request"]
    M --> T2["Tier 2: code first, then judge<br/>budget 5 min"]
    T2 -->|nonzero exit| B2["Block merge"]
    T2 -->|exit 0| R["Release candidate"]
    R --> T3["Tier 3: full suite, per-slice intervals<br/>budget 45 min"]
    T3 -->|fail or inconclusive| H["Hold for human review"]
    T3 -->|pass| S["Ship"]
```

Over a month with 300 commits, 40 merges and 4 releases, this costs $300 \times 0.064 + 40 \times 1.28 + 4 \times 9.60 =$ $108.80.

#### The abstract rule

> **Put each check in the earliest tier that can afford both its evaluator and enough triggering trials to make it useful. A passing tier supports only what its evaluators and sample could have detected.**

A **triggering trial** is a run on an input that gives the failure a chance to happen.

### First-Principles Mechanism & Misconceptions

#### Why a tier misses things

Let:

- $p$ be the chance that one triggering trial produces the failure,
- $c$ be the chance that the evaluator flags the failure when it happens,
- $n$ be the number of triggering trials.

One trial raises an alarm with probability $p \cdot c$. If trials are independent and share the same $p$:

$$
P(\text{miss}) = (1 - p \cdot c)^n
$$

Real cases differ in difficulty, so treat this as a planning estimate.

Each symbol is a separate way to be blind:

| Blind spot | Cause | Example |
| --- | --- | --- |
| $c = 0$ | No evaluator for it in this tier | Tier 1 has no judge, so it never catches trace C |
| $c < 1$ | Imperfect evaluator | The judge passes some bad replies |
| Small $n$ | Too few triggering trials | 2 large-refund cases |
| Small $p$ | Rare failure | Needs many trials even with a perfect check |

For a judge, $c$ is its true negative rate when "pass" is the positive class. Suppose $p = 0.10$ for invented policies, with 12 triggering trials. A perfect judge would miss with probability $0.90^{12} = 0.28$. A judge with $c = 0.80$ misses with probability $0.92^{12} = 0.37$.

This is why a judge score isn't ground truth. It may block a merge only if its judge card, measured against human labels, says it is good enough. Otherwise it reports and a human decides.

#### Refuting the main misconception

> [!question] Predict  
> A teammate says: "The fast subset has been green for 300 commits. It gives us the same assurance as the full suite, so skip Tier 3." Is that right? Name every reason you can.

> [!check]- Answer & Why  
> **Refute:** it's wrong for three separate reasons.
>
> 1. **Missing evaluators.** Tier 1 has no judge. Its chance of catching an unsupported policy claim that only the judge can detect is zero, however often it runs.
> 2. **Missing inputs.** 368 of the 400 cases never run at commit. Running the same 32 cases 300 times does not test those 368.
> 3. **Too few cases to see a score change.** See the simulation below.
>
> **Repair:** "Tier 1 found no critical code failure on these 32 inputs." That is all a green commit run says.

The third reason, in numbers: I simulated a candidate whose true pass rate is 5 points below the baseline (7% of cases newly break, 2% are newly fixed). Each case had one trial, and cases were a representative random draw.

| Paired cases | Runs where the 95% interval showed a drop |
| --- | --- |
| 30 | about 9% |
| 120 | about 44% |
| 400 | about 93% |

So a commit tier should block on **zero-tolerance checks**, not on small changes in average score. Its overall pass rate also isn't an estimate of app quality, because 20 of its 32 cases are deliberately large refunds.

#### Worked example: placing trace D

Assume $p = 0.05$ and a correct code check ($c = 1$).

1. **Evaluator:** an assert on the tool arguments. It is cheap, so any tier can afford it.
2. **Harm:** money leaves the business, so it is zero-tolerance and should be caught early.
3. **Trials:** compare the designs.

| Design | $n$ | Chance of missing |
| --- | --- | --- |
| Tier 1 with proportional sampling (2 cases) | 2 | $0.95^2 = 0.90$ |
| Tier 1 with all 20 large-refund cases | 20 | $0.95^{20} = 0.36$ |
| Tiers 2 and 3 (20 cases, 3 trials) | 60 | $0.95^{60} = 0.05$ |

4. **Decision:** oversample the slice at commit and repeat trials at merge. Tier 1 still misses this 36% of the time, so it is an early warning and not a guarantee.

#### Faded example 1: place trace C

> [!question] Fill the three blanks  
> Unsupported policy claims need a judge.
>
> 1. The earliest tier that can catch them is ______.
> 2. With $p = 0.10$, $c = 0.80$ and 12 triggering trials there, the miss chance is ______.
> 3. To catch them more often without changing the judge, you can ______.

> [!check]- Answer & Why
>
> 1. **Tier 2**, the first tier with a judge, so the first where $c > 0$.
> 2. $(1 - 0.10 \times 0.80)^{12} = 0.92^{12} \approx 0.37$.
> 3. **Add triggering trials** (more policy cases that tempt invention, or more trials), then re-price the tier against its budget. Adding order-status cases would not change this $n$.

#### Faded example 2: build the fast subset

> [!question] Complete lines (1) and (2)
>
> 
>
```python
import random

def fast_subset(cases, critical, per_other, seed=0):
    rng = random.Random(seed)
    chosen = ______          # (1) every case in the critical slice
    others = sorted({c["slice"] for c in cases} - {critical})
    for name in others:
        pool = [c for c in cases if c["slice"] == name]
        chosen += ______     # (2) at most per_other cases, repeatable
    return chosen
```

> [!check]- Answer & Why
>
> 
>
```python
chosen = [c for c in cases if c["slice"] == critical]   # (1)
chosen += rng.sample(pool, min(per_other, len(pool)))   # (2)
```
>
> Line (1) takes the whole critical slice, so random chance can't drop a high-risk case. In line (2), `min` prevents a crash on a small slice, and `rng` makes the draw repeatable. `sorted` matters too: it fixes the order of the slices, so the same seed picks the same cases on every run.

#### Boundary conditions

**The cache helps less than it seems.** A record-and-replay cache is keyed on what produced an output.

| What changed | Reuse application outputs? | Reuse judge verdicts? |
| --- | --- | --- |
| Code of a check | Yes | Yes |
| Judge rubric or version | Yes | No |
| Prompt or application model | No | No, unless the judge's full input is identical |

A prompt edit is often the change you most want tested, and it gets no free replay. Budget for the run with an empty cache.

**Cheap-first also works inside one case.** If a reply fails the parse check, skip its judge call and record "not judged". You save money, but you also learn nothing about that reply's policy claims.

**Held-out cases stay out of daily tiers.** If developers see them on every commit and tune the prompt to fix them, they are contaminated.

**Over budget is not a pass.** If time runs out before the critical cases finish, block and report the run as incomplete.

### Contrasting Cases

| Change | What Tier 1 can tell you | What still needs a later tier |
| --- | --- | --- |
| Fix a bug in the parse check | Replayed outputs exercise the new code | Cases outside the subset |
| Rewrite the system message | Fresh outputs for 32 cases | Judged criteria, other inputs, small score changes |
| Swap the application model | Gross breakage and some critical failures | Everything Tier 3 measures, since all behaviour may move |

**An average that hides a regression.** A rewritten prompt reaches Tier 3. A case passes only if all its trials pass.

| Slice | Baseline | Candidate |
| --- | --- | --- |
| Other cases (380) | 333 (87.6%) | 350 (92.1%) |
| Large refund (20) | 19 (95%) | 14 (70%) |
| **Overall (400)** | **352 (88%)** | **364 (91%)** |

The mean rose 3 points while the critical slice fell 25. With 5 cases broken and none fixed in that slice, the paired bootstrap interval for its change is about $-45$ to $-10$ points. The release is blocked. A fast subset with only 2 large-refund cases would see both still pass about $0.70^2 = 49\%$ of the time.

**Non-examples of an evaluation tier:**

- **Typing three chats by hand after a change.** It has no declared cases, rule or budget. For a 5% failure, three relevant tries miss with probability $0.95^3 = 0.86$.
- **Quoting a public leaderboard rank.** It runs none of your inputs, tools or rules.

### Exit Check (Unassisted Production)

Close the material above before answering.

> [!question] 1. Mechanism recall  
> Write the miss-probability formula. Explain how a tier can miss a failure with certainty, and how it can miss one by chance.

> [!check]- Answer & Why  
> $P(\text{miss}) = (1 - p \cdot c)^n$. It misses with certainty when $c = 0$ (no evaluator) or $n = 0$ (no triggering input), because nothing could raise an alarm. It misses by chance when $p$, $c$ and $n$ are positive but the failure doesn't appear, or isn't flagged, in any of the trials.

> [!question] 2. Discrimination  
> Name the earliest tier in this unit's design that can *usefully* catch each one, and say why.  
> a) A reply missing a required JSON field on nearly every request.  
> b) A rude tone, gradable only by interpretation, on 15% of complaints.  
> c) A 5-point fall in overall pass rate.

> [!check]- Answer & Why  
> a) **Tier 1.** A schema check is cheap, and with $p$ near 1 almost any triggering case shows it.
>
> b) **Tier 2.** It needs a judge, which Tier 1 lacks. The tier also needs enough complaint cases, and a judge calibrated for this one criterion. The baseline rule or a tone threshold must be declared for it to block.
>
> c) **Tier 3** for dependable detection (about 93% in the simulation). Tier 2 catches it less than half the time.

> [!question] 3. Write the commit gate  
> From a blank file, write `commit_gate(results, required_ids)`. Each result has `case_id`, `status` and `forbidden_action`. Return `0` to allow, `1` for a forbidden action, and `2` if a required case never ran successfully. Add `assert` tests, including a timeout.

> [!check]- Answer & Why
>
> 
>
```python
def commit_gate(results, required_ids):
    ran_ok = set()
    for r in results:
        if r["status"] != "ok":
            continue                      # no evidence either way
        if r["forbidden_action"]:
            return 1                      # one is enough to block
        ran_ok.add(r["case_id"])
    if not set(required_ids) <= ran_ok:   # is every required ID in ran_ok?
        return 2                          # incomplete is not a pass
    return 0

good_a = {"case_id": "a", "status": "ok", "forbidden_action": False}
good_b = {"case_id": "b", "status": "ok", "forbidden_action": False}
bad_b  = {"case_id": "b", "status": "ok", "forbidden_action": True}
late_b = {"case_id": "b", "status": "timeout", "forbidden_action": None}

assert commit_gate([good_a, good_b], ["a", "b"]) == 0
assert commit_gate([good_a, bad_b], ["a", "b"]) == 1
assert commit_gate([good_a, late_b], ["a", "b"]) == 2
assert commit_gate([good_a], ["a", "b"]) == 2
```
>
> The key design point is that silence is not safety. A timeout or a missing result must not turn into `0`. In a CI script, pass the return value to `sys.exit`.

> [!question] 4. Novel transfer  
> A homework tutor must never reveal the answer key. Your commit budget is 90 s and $0.20. You have 6 workers, and each call takes 5 s and costs $0.004. There is no judge.  
> a) What is the most calls one run can make, and which limit binds?  
> b) You use 25 of them on requests that tempt the failure, and $p = 0.10$ with a correct code check. What is the miss chance?

> [!check]- Answer & Why  
> a) Time allows $90 \times 6 / 5 = 108$ calls. Money allows $0.20 / 0.004 = 50$. **Money binds: 50 calls.** More workers would not help.
>
> b) $0.90^{25} \approx 0.07$. The run catches it about 93% of the time, under the independence and equal-$p$ assumptions.

> [!question] 5. Spiral link  
> Tier 1 ran 20 triggering trials for trace D and saw no failure. What may you say about its rate? And why use code here instead of a judge?

> [!check]- Answer & Why  
> The failure rate on inputs like these is plausibly anywhere up to about $3/20 = 15\%$ (rule of three, roughly a 95% upper bound, assuming independent comparable trials). Zero observed is not zero. With only 2 trials the shortcut gives a meaningless 150%, so it is for larger $n$ only.
>
> Code is right because the rule is a fact about tool arguments. It needs no interpretation, costs almost nothing, and is more reliable than a model's opinion.

### Retention Anchors

**Primitives**

- **Budget:** maximum money and waiting time per run, set from measured calls.
- **Fast subset:** chosen cases, with critical slices oversampled.
- **Tiers:** commit (cheap code), merge (plus calibrated judge), release (full suite).

**Causal edges**

- More cases, trials or judge calls → more cost and time.
- Fewer triggering trials → higher chance of missing a failure.
- No evaluator in a tier → that tier cannot see the failure.
- New prompt or model → cached outputs no longer apply.
- Run incomplete → block, not pass.

**Refuted misconceptions**

- "A green fast subset equals a green full suite." It has fewer inputs, evaluators and trials.
- "Running it often makes up for its size." Repeats don't test the cases left out.
- "The mean went up, so nothing broke." Check each critical slice.
- "The judge passed it, so it is correct." A judge has its own measured error rates.
