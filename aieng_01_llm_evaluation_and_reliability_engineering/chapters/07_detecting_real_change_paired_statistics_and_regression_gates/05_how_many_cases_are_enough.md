## How many cases are enough?

### Advance Organizer

You can already compare a baseline and a candidate on the same cases, put an interval on the change, and turn that interval into Pass, Fail or Inconclusive. You also know from your spot-check work that a few clean results can easily happen when real failures exist.

This unit asks what your **suite** (your set of test cases) is able to see:

1. If the candidate really is a little worse, how often will the suite notice?
2. If the suite shows no failures at all, how high could the true failure rate still be?

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> **A.** A candidate breaks 5% of the inputs that the baseline handled, and fixes none. You run 50 paired cases. How often will the whole 95% interval for the change sit below zero? About **95%, 75%, 50% or 25%** of the time?
>
> **B.** A system passes 50 out of 50 cases. Which is the highest true failure rate still reasonably compatible with that: **0%, 0.5%, 2% or 6%**?

> [!check]- Answer & Why  
> **A: about 25%.** A 5% break rate means only 2.5 broken cases in 50 on average, which is usually too few to push the whole interval below zero.
>
> **B: about 6%.** A system that fails 6% of the time still produces 50 straight passes about 4.5% of the time. Both results are derived below.

### Concrete-to-Abstract Model

#### The case: a clean run, then a bad answer

A shop's support assistant gets a new prompt. The team runs old and new prompts on 50 cases. The log is messy:

```text
case_id,slice,baseline,candidate
R01,returns,pass,PASS
R02,returns ,Pass,pass 
R03,shipping,PASS,pass
...
R50,account,pass,Pass
```

After trimming spaces and lowercasing, all 100 verdicts are `pass`. Every per-case difference is 0, so the bootstrap interval for the change is **[0, 0]**. The gate says Pass.

After release, this trace arrives:

```text
input:     "I opened the earbuds yesterday. Can I send them back?"
context:   "Opened in-ear products cannot be returned unless faulty."
expected:  says they cannot be returned unless faulty
observed:  "Sure! You have 30 days to return them."
```

#### Why the interval had zero width

The bootstrap resamples **only the outcomes you observed**. If all 50 differences are 0, every resample is 50 zeros, and every replicate is 0. No number of replicates can produce a failure that never appeared in the data.

So [0, 0] means "resampling found no variation in these 50 results". It does **not** mean the true failure rate is zero.

#### Ask the question the other way round

Instead of resampling what you saw, ask: *which true failure rates could easily have produced it?*

If the true failure rate is $p$ and cases are independent, the chance of $n$ straight passes is $(1-p)^n$. For $n = 50$:

| True failure rate | Chance of 50 straight passes |
| --- | --- |
| 1% | 60.5% |
| 2% | 36.4% |
| 5% | 7.7% |
| 6% | 4.5% |
| 10% | 0.5% |

A clean run is unsurprising at 2% and very surprising at 10%.

#### Failure ceiling after zero failures

The **failure ceiling** is the failure rate at which a clean run would happen only 5% of the time. Higher rates make the clean run rarer still. The 5% cut-off is a convention that matches 95% confidence.

$$
(1-p)^n = 0.05 \quad\Rightarrow\quad p = 1 - 0.05^{1/n}
$$

Here $0.05^{1/n}$ is the $n$th root: the number that gives 0.05 when multiplied by itself $n$ times. In Python it is `0.05 ** (1/n)`. For 50 cases the ceiling is **5.8%**.

The **rule of three** is the shortcut: with zero failures in $n$ cases, the ceiling is about $3/n$. It works because $(1 - 3/n)^n$ is close to 0.05 (it approaches 0.0498 as $n$ grows).

| Cases, all passing | Exact ceiling | $3/n$ |
| --- | --- | --- |
| 20 | 13.9% | 15% |
| 50 | 5.8% | 6% |
| 100 | 3.0% | 3% |
| 300 | 1.0% | 1% |

The same logic applies to pairs. Zero broken cases in 50 still allows a break rate near 6%, so that [0, 0] interval cannot rule out a 5-point drop.

#### Detection power: rehearse the experiment

**Detection power** is the chance that your suite and decision rule catch a drop of a stated size, assuming the drop is real. You estimate it by simulation: invent a truth, run the whole evaluation on imagined cases many times, and count the catches.

```mermaid
flowchart TD
    A["Set the truth: break rate and fix rate"] --> B["Draw 50 imagined per-case differences"]
    B --> C["Bootstrap them: 95% interval for the change"]
    C --> D{"Upper end below 0?"}
    D -- yes --> E["Add one catch"]
    D -- no --> F["Add nothing"]
    E --> G{"2,000 imagined runs done?"}
    F --> G
    G -- no --> B
    G -- yes --> H["Power = catches / 2,000"]
```

**The invariant:** a suite can only show a change through the cases that actually change. With a small suite and a small change, there are often too few of them.

### Worked → Faded Practice + Misconception Repair

#### Worked example: can 50 cases catch a 5-point drop?

**Step 1. Set the truth.** Each case has a 5% chance of being broken (difference −1) and no chance of being fixed (+1). *Why:* power is always power to detect a particular drop, so you must name one.

**Step 2. Define "caught".** The whole interval is below zero. *Why:* this is a lenient bar. A gate that requires the interval to clear a margin below zero before saying Fail will fail the candidate no more often than this.

**Step 3. Code it**, using only the standard library.

```python
import random

def interval(diffs, reps, rng):
    n = len(diffs)
    means = sorted(sum(rng.choices(diffs, k=n)) / n for _ in range(reps))
    return means[int(0.025 * reps)], means[int(0.975 * reps) - 1]

def detection_power(n, p_broken, p_fixed, trials=2000, reps=1000, seed=1):
    rng = random.Random(seed)
    weights = [p_broken, p_fixed, 1 - p_broken - p_fixed]
    caught = 0
    for _ in range(trials):
        diffs = rng.choices([-1, 1, 0], weights=weights, k=n)  # new cases
        low, high = interval(diffs, reps, rng)                 # resample them
        if high < 0:
            caught += 1
    return caught / trials

print(detection_power(50, 0.05, 0.00))
```

*Why two loops:* the outer one asks "which 50 cases might I have drawn?" The inner one is the bootstrap you would run on that particular draw.

**Step 4. Read the result.** Expect a value near **0.24**, with small differences from simulation noise.

**Step 5. Explain it.** The upper end stays at 0 if more than 2.5% of resamples contain no broken case. With $k$ broken cases out of 50, that share is $(1 - k/50)^{50}$:

| Broken cases observed | Resamples with none broken | Interval below zero? |
| --- | --- | --- |
| 1 | 36% | No |
| 2 | 13% | No |
| 3 | 4.5% | No |
| 4 | 1.5% | **Yes** |

So this suite needs at least **4** broken cases. Calculating the chances exactly, which your simulation approximates:

| What the 50 cases contain | Chance | Result |
| --- | --- | --- |
| 0 broken | 7.7% | [0, 0], so Pass |
| 1 to 3 broken | 68.3% | Not caught |
| 4 or more broken | 24.0% | Caught |

The candidate really is worse, yet the suite catches it about **1 time in 4**.

#### Smallest detectable drop

The **smallest detectable drop** is the smallest true drop your suite catches with a power you choose in advance. Here we choose 80%, a common convention. Repeat the calculation for several drops, with no fixes:

| True drop (points) | Power with 50 cases |
| --- | --- |
| 2 | 2% |
| 5 | 24% |
| 10 | 75% |
| 11 | 81% |
| 15 | 95% |

This 50-case suite's smallest detectable drop is about **11 points**. If the candidate also fixes some cases while breaking others (say 8% broken and 3% fixed, still a net 5 points), the differences vary more and power falls below 24%.

#### Faded practice: 200 cases

> [!question] Complete the missing steps  
> Keep the truth at 5% broken, 0% fixed, but use 200 cases.
>
> 1. What call do you make?
> 2. Is 4 broken cases still enough? Evaluate `(1 - 4/200) ** 200`.
> 3. How many broken cases do you expect on average?
> 4. Predict the power, then run it.

> [!check]- Answer & Why
>
> 1. `detection_power(200, 0.05, 0.00)`
> 2. $0.98^{200} \approx 0.018$, which is below 0.025, so yes.
> 3. $200 \times 0.05 = 10$.
> 4. About **99%**.
>
> **Why:** the number of broken cases needed stays at about 4, while the number you expect to see rises from 2.5 to 10. Seeing fewer than 4 becomes rare. At 100 cases, power is about 74%.

#### Misconception repair

**"Zero failures and a zero-width interval mean a zero failure rate."** The zero width comes from having only one kind of outcome to resample. Report it as "0 failures in 50; failure ceiling about 6%".

**"A 50-case suite reliably detects small regressions."** It caught a real 5-point drop only about 24% of the time, even with no fixes to mask the damage. A Pass or Inconclusive from such a suite is weak evidence that nothing got worse.

The ceiling also depends on what went into the count:

- **Slices are smaller suites.** If 8 of the 50 cases concern opened products, 8 passes allow a failure rate of up to about 31% in that slice. A clean or improved overall score says little about it.
- **Cases must represent your inputs.** Hand-picked spot checks or a public leaderboard score do not give you this ceiling for your application.
- **Verdicts must be right.** If an LLM judge misses some real failures, "0 judged failures" is not "0 true failures". Check the judge against human labels.
- **Reruns are not new cases.** Running the same 50 inputs five times does not give you $n = 250$.

### Exit Check (Production & Transfer)

> [!question] A travel-booking assistant  
> A deterministic check compares each quoted cancellation deadline with the booking record. All 120 randomly sampled cases pass, including 30 in Tagalog. A colleague says: "The bootstrap interval is [0, 0], so it never quotes a wrong deadline, in any language."
>
> 1. Explain causally why the interval is [0, 0] and why the conclusion does not follow.
> 2. Give the approximate failure ceiling overall and for Tagalog.
> 3. The team must show that the overall failure rate is below 0.5%. About how many clean cases are needed?
> 4. What would one failure in that larger run change?

> [!check]- Answer & Why
>
> 1. Every observed outcome is a pass, so every resample contains only passes. The bootstrap cannot show outcomes that are absent from the sample. A system with a small nonzero failure rate can easily produce this run.
> 2. Overall: $3/120 = 2.5\%$. Tagalog: $3/30 = 10\%$ (exact value about 9.5%). At 10,000 deadline quotes a day, a 2.5% rate would be 250 wrong quotes, so the ceiling matters.
> 3. $3/n = 0.005$ gives $n = 600$ (the exact formula gives 598). These must be fresh, representative, independent cases, and the 120 already clean ones can count if they qualify and the system is unchanged.
> 4. The rule of three no longer applies, because it is only for zero failures. Report the observed rate with an interval, and inspect the failing trace.

### Retention Anchors

**Core primitives**

- **Failure ceiling:** zero failures in $n$ cases leaves a ceiling of about $3/n$.
- **Detection power:** the share of simulated evaluations that catch a stated true drop.
- **Smallest detectable drop:** the smallest drop caught with your chosen power.

**Causal edges**

- Only one kind of outcome observed → every resample is identical → zero-width interval.
- Fewer cases or a smaller drop → fewer changed cases → lower power.
- More fixes and breaks for the same net drop → noisier differences → lower power.

**Boundary conditions**

- The ceiling is a limit, not an estimate of the failure rate.
- It assumes independent, representative cases and correct verdicts.
- The figures 24% and 11 points belong to this setup: 50 paired cases, no fixes, a 95% interval, "caught" meaning wholly below zero, and an 80% power target for the 11 points. Simulate your own.
