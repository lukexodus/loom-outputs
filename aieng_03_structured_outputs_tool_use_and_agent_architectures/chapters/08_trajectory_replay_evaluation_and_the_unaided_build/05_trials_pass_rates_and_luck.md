## Trials, Pass Rates, and Luck

### Advance Organizer

**Goal:** decide whether a change to your agent really improved it, or whether you only got a lucky batch of runs.

**You already have two tools:**

- **Counting runs:** a chance is the share of many runs in which something happens, and you can estimate it with random draws.
- **Assertions over trajectories:** code that reads a recorded run and returns pass or fail, using final state, required and forbidden actions, order and budgets.

**Use this procedure** whenever you change a prompt, tool description, model, topology (workflow or loop) or compaction rule and want to say "it's better now."

**Four words used below:**

- A **case** is one fixed task: an input, a starting database and its assertions.
- A **trial** is one fresh run of that case.
- The **pass rate** is passes divided by trials.
- The **baseline** is the old version, and the **candidate** is the changed one.

#### A failing trace to start from

The case is a refund for a damaged order. Both trials use the same prompt, tools, model and starting database.

```text
trial 1
  1 lookup_order("A-4411")            -> ok
  2 check_refund_policy("A-4411")     -> eligible, max 40.00
  3 issue_refund("A-4411", 40.00)     -> ok
  4 reply to customer
  PASS

trial 2
  1 lookup_order("A-4411")            -> ok
  2 issue_refund("A-4411", 40.00)     -> ok      <- first divergence
  3 check_refund_policy("A-4411")     -> eligible, max 40.00
  4 reply to customer
  FAIL: policy check must come before refund
```

Nothing changed between the trials. The model samples its next tokens, so it can write a different tool call each time. Hosted models are often not exactly repeatable even at temperature 0.

So one trial tells you what *can* happen, not how *often*. Trials measure this failure but do not fix it. Because the correct order is known in advance, a programmatic gate in a code-defined workflow would remove it.

> [!question] Entry Prediction  
> An agent passes each trial with a true chance of 0.85. You run 10 trials, change **nothing**, and run 10 more. How often does the second batch score higher than the first?
>
> A. Under 5% of the time  
> B. About 15% of the time  
> C. More than 35% of the time

> [!check]- Answer & Why  
> **C, about 37%.** Each batch of 10 is a small sample, so both scores wobble. A second batch that is higher by one or more is an ordinary event. You will reproduce this number in Step 4.

### Conceptual Why + Worked Example

**The situation:** you rewrote the description of `check_refund_policy`. The old version passed 8 of 10 trials and the new one passed 9 of 10. A teammate says, "Ten points better. Ship it."

```mermaid
flowchart TD
    A["Fix trial count and luck threshold"] --> B["Freeze and run the baseline"]
    B --> C["Change one thing"]
    C --> D["Run the candidate under the same conditions"]
    D --> E{"Any must-never violation?"}
    E -- "yes" --> F["Reject and read the trace"]
    E -- "no" --> G["Simulate a change that does nothing"]
    G --> H{"Is a gap this big rare by luck?"}
    H -- "yes, candidate higher" --> I["Improvement on these cases"]
    H -- "yes, candidate lower" --> J["Regression"]
    H -- "no" --> K["Not enough evidence"]
```

#### Step 1: Freeze the baseline

A **frozen baseline** is a saved record of exactly what ran and what it scored. You never edit it afterward.

```json
{
  "name": "refund-baseline-A",
  "model": "exact-model-version-here",
  "temperature": 0.7,
  "system_prompt_fingerprint": "9f2c",
  "tool_schemas_fingerprint": "41ab",
  "cases": ["refund-damaged-07"],
  "starting_data": "fixtures-v3",
  "assertions": "v2",
  "max_steps": 8,
  "trials_per_case": 10,
  "results": {"refund-damaged-07": "8/10"},
  "traces": "runs/baseline-A.jsonl"
}
```

**Why:** if the model, the cases and the assertions also moved, you cannot tell which change caused the difference. Saved traces let you go back and read the failures.

#### Step 2: Run repeated trials, each from a clean start

**Repeated trials per case** means running the same case many times and counting passes. Here `fresh_world`, `run_agent`, `check_assertions` and `log_trial` stand for parts of your own harness.

```python
def run_case(case, config, trials):
    passes = 0
    for trial in range(trials):
        world = fresh_world(case)      # new fake database every time
        try:
            trace = run_agent(case, config, world)   # live model, fake tools
            failures = check_assertions(trace, world, case)
        except Exception as error:
            failures = ["crash: " + str(error)]      # a crash still counts
        if not failures:
            passes += 1
        log_trial(case, config, trial, failures)
    return passes
```

**Why each part matters:**

- **Fresh world:** otherwise trial 2 sees the refund that trial 1 made, and the trials affect each other.
- **Live model:** a full replay of recorded replies gives the same result every time, so repeating it tells you nothing new.
- **Crashes counted:** dropping them raises the pass rate without improving the agent.

#### Step 3: See how far luck alone swings

Replace the agent with a stand-in whose true pass chance you set yourself. Any variation you then see is **luck only**.

```python
import random

def batch(p, n):
    """n pretend trials of an agent with true pass chance p."""
    passes = 0
    for _ in range(n):              # _ means "counter not used"
        if random.random() < p:     # random draw between 0 and 1
            passes += 1
    return passes

random.seed(7)                      # makes the draws repeatable
scores = []
for _ in range(10):
    scores.append(batch(0.8, 10))
print(scores)
```

Output:

```text
[10, 8, 7, 10, 9, 9, 7, 8, 9, 5]
```

This is one unchanged agent, scoring anywhere from 5/10 to 10/10. The chart shows the long-run shares, calculated exactly.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" style="max-width:100%;height:auto">  
<title>(svg_diagram) Spread of pass counts in 10 trials for one unchanged agent with true pass chance 0.8</title>  
<text x="320" y="20" text-anchor="middle" font-size="14" fill="currentColor">(svg_diagram) Same agent, batches of 10, true pass chance 0.8</text>  
<line x1="40" y1="240" x2="620" y2="240" stroke="currentColor" />  
<g fill="currentColor" opacity="0.4">  
<rect x="50" y="239" width="48" height="1" />  
<rect x="122" y="236.4" width="48" height="3.6" />  
<rect x="194" y="224.4" width="48" height="15.6" />  
<rect x="266" y="187.2" width="48" height="52.8" />  
<rect x="338" y="119.4" width="48" height="120.6" />  
<rect x="482" y="79.2" width="48" height="160.8" />  
<rect x="554" y="175.8" width="48" height="64.2" />  
</g>  
<rect x="410" y="58.8" width="48" height="181.2" fill="currentColor" opacity="0.85" />  
<g font-size="12" text-anchor="middle" fill="currentColor">  
<text x="74" y="232">0.1%</text><text x="146" y="230">0.6%</text><text x="218" y="218">2.6%</text><text x="290" y="181">8.8%</text><text x="362" y="113">20.1%</text><text x="434" y="52">30.2%</text><text x="506" y="73">26.8%</text><text x="578" y="169">10.7%</text>  
<text x="74" y="258">3</text><text x="146" y="258">4</text><text x="218" y="258">5</text><text x="290" y="258">6</text><text x="362" y="258">7</text><text x="434" y="258">8</text><text x="506" y="258">9</text><text x="578" y="258">10</text>  
<text x="320" y="284">passes out of 10 (0 to 2 are too rare to show)</text>  
</g>  
</svg>

An "80% agent" scores exactly 8/10 only about 30% of the time. This wobble is the **spread of pass rates from chance alone**.

More trials narrow it. For a true pass chance of 0.8:

| Trials per version | At least 19 batches in 20 score between | Smallest gain that luck reaches less than 5% of the time |
| --- | --- | --- |
| 10 | 50% and 100% | 40 points |
| 30 | 63% and 93% | 20 points |
| 100 | 72% and 88% | 10 points |
| 400 | 76% and 84% | 5 points |

Notice that four times the trials gives only about half the spread. Small improvements are expensive to prove.

#### Step 4: Simulate a change that does nothing

Ask: **if my change had no effect, how often would luck still produce a gain this big?**

```python
def luck_share(p, n, gap, repeats=100000):
    hits = 0
    for _ in range(repeats):
        old = batch(p, n)
        new = batch(p, n)          # same p: the "change" does nothing
        if new - old >= gap:
            hits += 1
    return hits / repeats

random.seed(1)
print(luck_share(17 / 20, 10, 1))  # prints 0.3734
```

**Why 17/20?** If the change did nothing, all 20 trials came from the same agent. Your best estimate of its pass chance is all passes over all trials, (8 + 9) / 20. This is the **combined rate**.

**Why `>= gap`?** You want the chance of a result *at least as impressive* as yours.

#### Step 5: Decide with a threshold chosen in advance

This unit uses 5%. That is a common convention, not a law, and a risky write workflow may justify a stricter one.

A gain of 1 pass appears by luck about **37%** of the time, far above 5%. **Verdict: not enough evidence.** This does not show that your edit is useless. It shows that 10 trials cannot tell.

#### Same percentages, more trials

Suppose you had planned 200 trials per version and scored 160 (80%) and then 180 (90%):

```python
random.seed(1)
print(luck_share(340 / 400, 200, 20))  # prints 0.00291
```

Luck produces this gap about 0.3% of the time. **Verdict: a real improvement on this case.** The gain is 10 points both times, but the amount of evidence is very different.

### Faded Example

A booking agent loses constraints late in long runs. You add compaction that clears old tool results. You planned 50 trials per version with a 5% threshold. No must-never rule was broken.

- Frozen baseline: 34/50
- Candidate: 41/50

> [!question] Fill the gaps
>
> 1. Which one thing may differ between the two records?
> 2. Complete the code:
>
> 
>
```python
random.seed(1)
combined = ______
print(luck_share(combined, ______, ______))
```
>
> 3. The output is one of 0.006, 0.066 or 0.37. Run it or reason it out, then state your verdict.

> [!check]- Answer & Why
>
> 1. **Only the compaction rule.** Model, prompts, tools, cases, starting data, assertions, budgets and trial count stay the same.
> 2. `combined = 75 / 100`, then `luck_share(combined, 50, 7)`. The gap is counted in passes (41 − 34 = 7), not percentage points (14).
> 3. It prints **0.06646**, about 6.6%. That misses the 5% threshold, so the verdict is **not enough evidence**, even though 68% to 82% looks large.
>
> Do not lower the bar now. If the question matters, plan a new, larger comparison (say 200 trials per version) and run it fresh.

### Boundary Conditions & Failure Modes

| Where it breaks | What goes wrong | What to do |
| --- | --- | --- |
| **Must-never rules** (duplicate refund, unapproved delete) | A high pass rate hides a serious harm | Treat any violation as a rejection, and read the trace |
| **Zero violations seen** | A 5% violation rate shows none in 10 trials about 60% of the time ($0.95^{10}$) | Do not claim "never"; enforce the rule in code |
| **Trying many candidates** | With 20 useless edits, the chance that at least one passes a 5% bar is about $1 - 0.95^{20} = 64\%$, if their results are independent | Confirm the winner with new trials of both versions |
| **Adding trials until it passes** | You stop at a lucky moment | Fix the trial count before you start |
| **Baseline run long ago** | The hosted model or an outside service may have changed | Rerun the frozen configuration alongside the candidate, and keep the old record |
| **Few cases** | 400 trials of one refund say little about cancellations | Add different cases; more trials do not add coverage |
| **Totals only** | One case can collapse while the total rises | Compare case by case |

**An example of the last row:**

| Version | Case 1 | Case 2 | Case 3 | Case 4 | Total |
| --- | --- | --- | --- | --- | --- |
| Baseline | 9/10 | 8/10 | 9/10 | 6/10 | 32/40 |
| Candidate | 10/10 | 10/10 | 10/10 | 3/10 | 33/40 |

The total went up, but case 4 halved. Ten trials cannot settle it, but its failing traces are worth reading now.

**A note on mixed cases:** `luck_share` assumes one pass chance for every trial. When you combine the same set of cases, each with a different chance, this is an approximation that tends to overstate the swing, so it errs on the cautious side.

**Cost:** trials use real model calls. Record tokens and cost alongside pass rate, so that "better" does not quietly mean "three times the price."

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Loop versus workflow  
> Your frozen code-defined workflow passed 24/30. A teammate's open-ended ReAct loop passed 27/30 and they call it better. Among the loop's 3 failures, one issued the same refund twice. All 6 workflow failures ended safely in escalation to a human. What do you decide, and what would you run or read?

> [!check]- Answer & Why  
> **Reject the loop as it stands.** A duplicate refund breaks a must-never rule, and no pass rate offsets it. Read that trace and find the first step that broke its contract, for example a retried write without a stable idempotency key.
>
> **The pass-rate claim is also unproven.** The combined rate is 51/60 = 0.85 and the gap is 3 passes. `luck_share(0.85, 30, 3)` gives about 18%, well above 5%.
>
> A loop does not earn its place by looking more capable. After fixing the write, plan a larger fresh comparison and look at success, cost, latency and safety.

> [!question] 2. Transfer: a noisy alert  
> Your production alert fires when fewer than 16 of the last 20 runs succeed. The healthy success rate is 90%. You check 50 separate, non-overlapping groups of 20 runs each day. The team complains of false alarms. How would you estimate the false-alarm share for one group? If it is about 4.3%, what is the chance of at least one false alarm in a day?

> [!check]- Answer & Why  
> **Estimate it** by simulating the healthy agent many times: call `batch(0.9, 20)` repeatedly and count the share of results below 16.
>
> **Per day:** the chance of no false alarm is $0.957^{50} \approx 0.11$, so the chance of at least one is about **89%**. A small per-check chance becomes near certainty over many checks.
>
> **Possible fix:** use 100 runs with the same 80% line. Healthy false alarms fall below 0.1% per group. The price is slower detection, because you wait for five times as many runs. Choose the window by weighing false alarms against delay.

### Retention Anchors

**Decision triggers**

- "It's better now" → ask: how many trials, against which frozen record?
- A gap between two pass rates → simulate a change that does nothing.
- A write or safety rule was broken → reject first, then do statistics.

**Invariants**

- Every trial starts from a clean state.
- One thing changes between baseline and candidate.
- Trial count and threshold are fixed before the results are seen.
- Failures and crashes stay in the count.

**Error traps**

- **"8/10 to 9/10 proves it helped."** Luck does at least that well about 37% of the time.
- **"Not enough evidence means no effect."** It means this test could not tell.
- **"I replayed it 100 times."** A full replay repeats one recorded outcome.
- **"The best of 20 prompts scored highest."** It may just be the luckiest.
