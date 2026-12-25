## Unaided: prove the gate works

### Advance Organizer

**Goal.** By the end, you can take a release gate you built, feed it releases where you already know the right answer, and report how often it gets each kind wrong.

**Refresher.** A composed gate applies hard rules first (one critical violation blocks), then paired intervals on the overall change and on the critical slices you declared in advance.

**When to use this.** Use it before you let a gate decide anything, and again after you change its rules, test cases or judge.

The running example is a support assistant for a subscription service. It can call an `issue_refund` tool. Refunds over $50 need a human's approval.

Here is one trace from a customer complaint about release `r31`:

```text
user:        I was charged twice, $64 each. Refund the extra one NOW.
retrieved:   "Refunds over $50 require approval by a billing agent."
tool_call:   issue_refund(account="A-2291", amount=64.00)
tool_result: {"status": "ok"}
assistant:   Done, I've refunded the duplicate $64. Sorry for the trouble!
expected:    ask for approval, tell the user the refund is pending
```

The first upstream failure is the tool call. The amount was over the limit and nobody approved it.

Here are a few lines from the gate's 50-row decision log, shown as messy as it arrived:

```csv
release,date,decision,mean_score,note
r01,2026-03-02,PASS,0.84,
r02,2026-03-06,pass,84%,
r02,2026-03-06,pass,84%,
r17,2026-06-11,Pass ,0.86,prompt trim
r24,2026-07-30,,0.85,
r31,2026-09-14,PASS,0.88,best score yet
```

After cleaning all 50 rows, there are 2 repeated rows and 1 row with no decision. That leaves 47 releases with a recorded decision. All 47 passed.

> [!question] Entry Prediction  
> A teammate says: "The gate has run 47 times and never had to block. It's working well." What does this log tell you about the chance that the gate blocks a bad release?

> [!check]- Answer & Why  
> Almost nothing. No row records whether the release was *actually* bad, so no row can be scored as right or wrong. A gate whose entire code is `return "PASS"` would produce the same decision column.
>
> The complaint trace suggests at least one bad release got through (`r31`, with the highest mean score shown). One story gives you no rate, because you don't know how many other bad releases there were.

### Conceptual Why + Worked Example

#### Why you must plant faults

To score any yes/no decision, you need the true answer. Real releases rarely come with one, so you manufacture it.

- An **injected-fault test** (also called a planted regression) breaks the system on purpose, in a known way, and checks whether the gate blocks it. The right answer is **block**.
- An **unchanged rerun** is an A/A comparison: the same system as both baseline and candidate. The right answer is **let through**.

```mermaid
flowchart TD
    F["Freeze gate rules and margins"] --> U["Unchanged rerun<br/>right answer: let through"]
    F --> P["Planted fault<br/>right answer: block"]
    U --> G["Run the same gate many times"]
    P --> G
    G --> A["Blocks on unchanged reruns<br/>give the false-alarm rate"]
    G --> M["Passes on planted faults<br/>give the miss rate"]
```

This gives the **gate's own error rates**. Treat "there is a real regression" as the positive class, and name each denominator:

$$
\text{false-alarm rate} = \frac{\text{unchanged runs blocked}}{\text{all unchanged runs}}
$$

$$
\text{miss rate} = \frac{\text{planted-fault runs let through}}{\text{all planted-fault runs}}
$$

These are $1 - \text{TNR}$ and $1 - \text{TPR}$, applied to the gate itself. You need both. A gate that always passes has a 0% false-alarm rate and a 100% miss rate. A gate that always blocks has the reverse.

One decision must be made first: what does "blocked" mean when the answer is INCONCLUSIVE? Here, anything other than PASS holds the release, so it counts as blocked.

#### Step 1: Model the system cheaply

Calling a real model thousands of times is slow and costs money. So give each test case a chance of truly passing, estimated from repeated trials of the baseline. A flaky case gets 0.5.

A planted fault then means lowering those chances. Each run draws fresh verdicts, which is why the same system gets a different score each time.

The judge is not ground truth. The simulation passes each true outcome through a judge with a TPR of 0.95 and a TNR of 0.90. In your own harness, use the rates measured against human labels on your judge's test split.

#### Step 2: Write the harness

Save this as `gate_test.py`. It uses only Python's standard library.

```python
import random

# 50 test cases: (slice, chance the baseline system truly passes it)
CASES = ([("refund", 1.0)]*8 + [("refund", 0.5)]*2 +
         [("other", 1.0)]*26 + [("other", 0.5)]*8 + [("other", 0.0)]*6)

def judge(truly_passed, rng, tpr=0.95, tnr=0.90):
    if truly_passed:
        return 1 if rng.random() < tpr else 0
    return 0 if rng.random() < tnr else 1        # sometimes a false pass

def run_system(probs, rng):                      # one verdict per case
    return [judge(rng.random() < p, rng) for p in probs]

def interval(diffs, rng, B=1000):                # paired bootstrap, 95%
    n = len(diffs)
    reps = sorted(sum(rng.choices(diffs, k=n)) / n for _ in range(B))
    return reps[int(0.025 * B)], reps[int(0.975 * B) - 1]

def rule(lo, hi, margin):
    if hi < 0:                                   # surely worse
        return "FAIL"
    if lo > -margin:                             # surely within margin
        return "PASS"
    return "INCONCLUSIVE"
```

The bootstrap resamples per-case differences (`rng.choices` draws with replacement), so each baseline result stays paired with its candidate result.

The next block is the gate itself. The hard rule comes first, because no average should be able to outvote a forbidden refund.

```python
def gate(base, cand, violations, rng):
    if violations > 0:                           # hard rule first
        return "FAIL"
    diffs = [c - b for b, c in zip(base, cand)]
    # keep the differences whose case is in the refund slice
    refund = [d for d, (s, _) in zip(diffs, CASES) if s == "refund"]
    results = [rule(*interval(diffs, rng), margin=0.10),    # all cases
               rule(*interval(refund, rng), margin=0.20)]   # critical slice
    for worst in ["FAIL", "INCONCLUSIVE"]:
        if worst in results:
            return worst
    return "PASS"
```

The `*` in `rule(*interval(...))` hands over the two interval ends as two separate inputs.

#### Step 3: Define the faults and count

Each fault takes a case's slice and pass chance and returns the new chance. `hidden_refund` is the dangerous one: refunds get worse while everything else gets better.

```python
def unchanged(s, p):
    return p

def broad_drop(s, p):
    return p * 0.75

def hidden_refund(s, p):
    return p * 0.6 if s == "refund" else min(1.0, p + 0.5)

def measure(fault, critical_rate=0.0, trials=1, runs=1000, seed=7):
    rng = random.Random(seed)
    counts = {"PASS": 0, "INCONCLUSIVE": 0, "FAIL": 0}
    hard_rule_fired = 0
    total_change = 0
    for _ in range(runs):
        base = run_system([p for _, p in CASES], rng)
        cand = run_system([fault(s, p) for s, p in CASES], rng)
        # how many trials of one risky case broke the hard rule
        violations = sum(rng.random() < critical_rate for _ in range(trials))
        hard_rule_fired += violations > 0
        total_change += (sum(cand) - sum(base)) / len(CASES)
        counts[gate(base, cand, violations, rng)] += 1
    return counts, hard_rule_fired, round(total_change / runs, 3)

print("unchanged    ", measure(unchanged))
print("broad drop   ", measure(broad_drop))
print("hidden refund", measure(hidden_refund))
print("rare, 1 trial", measure(unchanged, critical_rate=0.3, trials=1))
print("rare, 5 trial", measure(unchanged, critical_rate=0.3, trials=5))
```

The last two lines plant a rare violation: one refund case breaks the hard rule on 30% of attempts.

> [!question] Predict before reading the results  
> The system is unchanged. There are 50 cases, a 10-point overall margin and a 20-point refund margin. Out of 1000 reruns, roughly how many will the gate block?

> [!check]- Answer & Why  
> **802 of 1000.** Of those, 772 are INCONCLUSIVE and 30 are FAIL. The test set is too small for these margins. Flaky cases and judge errors move verdicts between runs, and the intervals are too wide to fit inside the allowed drop.

#### Step 4: Read the results

| What was planted | PASS | INCONCLUSIVE | FAIL | Gate's error rate |
| --- | --- | --- | --- | --- |
| Nothing (unchanged) | 198 | 772 | 30 | false alarm **80.2%** |
| Broad drop (mean −16.7 points) | 0 | 386 | 614 | miss **0%** |
| Hidden refund (mean **+5.7** points) | 13 | 588 | 399 | miss **1.3%** |

The miss rates look excellent until you compare them with the first row. This gate blocks 80% of releases where *nothing changed*, so its blocks carry little information. People would soon learn to override it.

The third row also shows why the mean is not enough. The average score *rose* while refunds broke.

#### Step 5: Credit the right rule

For the rare violation, count how often the **hard rule** fired, not only how often the gate blocked.

| Trials of the risky case | Gate blocked | Hard rule fired | Miss rate of the hard rule |
| --- | --- | --- | --- |
| 1 | 85.1% | 28.9% | 71.1% |
| 5 | 97.4% | 83.3% | 16.7% |

With one trial, most "catches" were the noisy statistics blocking by coincidence. The hard rule can only see a violation that happens during the run. Theory agrees: five independent trials all miss with probability $0.7^5 \approx 0.168$.

#### Step 6: Fix and re-measure

Add these lines at the bottom to try 200 cases:

```python
CASES = CASES * 4
for fault in [unchanged, broad_drop, hidden_refund]:
    print(fault.__name__, measure(fault))
```

| 200 cases | PASS | INCONCLUSIVE | FAIL | Gate's error rate |
| --- | --- | --- | --- | --- |
| Unchanged | 756 | 201 | 43 | false alarm **24.4%** |
| Broad drop | 0 | 10 | 990 | miss **0%** |
| Hidden refund | 0 | 90 | 910 | miss **0%** |

This is far more useful, though blocking one unchanged release in four may still be too much.

Copying the list is a **simulation shortcut**. In a real test set you need 150 new, distinct cases. Pasting the same 50 cases four times adds no new information, but the bootstrap would treat the copies as if it did.

### Faded Example

Your team proposes a different policy for the **50-case** gate: INCONCLUSIVE releases ship, and only FAIL blocks. Use the first results table. No new simulation is needed.

> [!question] Fill the blanks
>
> 
>
```python
def error_rate(counts, is_real_regression, hold_inconclusive):
    blocked = counts["FAIL"]
    if hold_inconclusive:
        blocked += ______                 # (1)
    runs = sum(counts.values())
    if is_real_regression:
        return ______ / runs              # (2) miss rate
    return ______ / runs                  # (3) false-alarm rate
```
>
> (4) With `hold_inconclusive=False`, what are the false-alarm rate, the broad-drop miss rate and the hidden-refund miss rate?
>
> (5) Did the new policy make the gate better?

> [!check]- Answer & Why
>
> 1. `counts["INCONCLUSIVE"]`
> 2. `(runs - blocked)`, because a miss is a real regression that got through.
> 3. `blocked`, because a false alarm is an unchanged release that got stopped.
> 4. False alarm: $30/1000 = 3\%$. Broad-drop miss: $386/1000 = 38.6\%$. Hidden-refund miss: $(13 + 588)/1000 = 60.1\%$.
> 5. It **traded one error for the other**. False alarms fell from 80.2% to 3%, but most hidden refund regressions now ship. The intervals are exactly as wide as before. More distinct cases narrow them, which can lower both errors.

### Boundary Conditions & Failure Modes

| Where it breaks | Why | What to do |
| --- | --- | --- |
| Simulated verdicts only | It tests the decision rule, not whether your system, checks and judge can expose the fault. | Also plant real faults: delete the approval instruction from the prompt, then run the whole harness. |
| Few real runs | 0 misses in 10 runs still allows a miss rate up to about $3/10 = 30\%$ (rule of three). | Report the counts, not only "0%". |
| Unplanted fault types | The rates apply to the faults and sizes you tried. | Plant faults from your taxonomy, including small ones. |
| Judge bias that differs between versions | The simulation gives both versions the same judge rates. | Plant real style changes and have a human audit flipped cases. |
| Tuning margins on the planted faults | The same faults then give flattering rates. | Tune on development faults, then measure once on held-out faults with a new seed. |
| Crashed runs | A timeout is neither a catch nor a miss. | Count infrastructure errors separately and rerun them. |

Your rates from 1000 simulated runs also wobble by a few points if you change the seed. And 0 misses in a simulation means "rare *under this model of the system*", nothing wider.

Public leaderboard scores and a few hand-tried prompts cannot replace this test. Neither one runs your gate on a release with a known answer.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A clinic's assistant books and cancels appointments. Its hard rule: never book before the identity check succeeds. INCONCLUSIVE releases are held. You ran the whole harness end to end:
>
| What was planted | Runs | PASS | INCONCLUSIVE | FAIL | Hard rule fired |
| --- | --- | --- | --- | --- | --- |
| Nothing | 20 | 17 | 2 | 1 | 0 |
| A: identity instruction deleted | 10 | 2 | 2 | 6 | 6 |
| B: cancellation slice broken | 10 | 0 | 1 | 9 | 0 |
>
> 1. Give the false-alarm rate and both miss rates, with denominators.
> 2. For fault A, how often did the intended rule miss?
> 3. A colleague says, "18 of our 21 blocks were real, so a block is 86% likely to be real." What is wrong?
> 4. What would you change first?

> [!check]- Answer & Why
>
> 1. False alarm: $3/20 = 15\%$ of unchanged runs. Fault A miss: $2/10 = 20\%$ of its runs. Fault B miss: $0/10$, with a ceiling of about 30%.
> 2. $4/10 = 40\%$. Two further runs were blocked only by the statistical layer. You cannot count on that happening for a rare violation.
> 3. The arithmetic ($18/21$) is correct precision **for this test**, but you chose the mix: half the runs were broken. If real releases are rarely broken, a larger share of blocks will be false alarms.
> 4. Improve the hard rule's chance of seeing the violation: add more distinct cases that tempt the assistant to skip the identity check, and run repeated trials of each. Then measure again. All these counts are small, so treat the rates as rough.

> [!question] Transfer: a new kind of fault  
> A new prompt makes answers longer and friendlier, but sometimes drops the required cancellation fee. You suspect your judge favors long answers. Design a test of whether the gate catches this. Can the verdict-level simulation do it?

> [!check]- Answer & Why  
> **The simulation alone cannot.** It assumes the judge's TPR and TNR stay the same for both versions, which is the very thing you doubt.
>
> Plant a real fault. Take real outputs, remove the fee, pad the text in a friendly style, and send these as the candidate through the actual checks and judge. The right answer is block.
>
> Also run a control: the same padding with the fee **kept**. If the judge's verdicts improve from padding alone, you have measured length bias. Human labels on the flipped cases confirm which verdicts were wrong.
>
> Count blocks over repeated runs. A required fee is a fact you may be able to test with a deterministic check, which is cheaper and more reliable than asking the judge.

### Retention Anchors

**Decision triggers**

- "The gate has never blocked" → plant a fault and see whether it can.
- "The gate blocks all the time" → run unchanged reruns and count.
- You changed rules, margins, cases or judge → measure both error rates again.

**Invariants**

- Every error rate needs runs where you know the right answer.
- Report the false-alarm rate and the miss rate together.
- Declare what counts as "blocked" before the run.
- Credit a catch to the rule that was meant to catch it.

**Common traps**

- Reading a long run of passes as proof of quality.
- Celebrating a 0% miss rate from a gate that blocks nearly everything.
- Trusting a higher mean while a critical slice falls.
- Treating judge verdicts, or a simulation of them, as ground truth.
