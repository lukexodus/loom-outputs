## From interval to release decision

### Advance Organizer

You can already compare two versions of an LLM application on the same cases and get a paired bootstrap interval for the change. *Refresher:* resample whole cases with replacement, recompute the mean per-case difference each time, and take the 2.5th and 97.5th percentiles.

An interval is still not a decision. Someone has to say whether the new version ships. This unit turns the interval into that answer. The next unit asks how many cases you need to make the answer useful.

### Start with the raw evidence

An electronics shop runs a returns assistant. Version 3 (the **baseline**) is live. Version 4 (the **candidate**) has a shorter prompt that costs less to run. Here is one v4 trace:

```text
case_id:    r07            version: v4
system:     You are the returns assistant. Answer only from the policy.
retrieved:  "Opened in-ear headphones cannot be returned unless faulty."
user:       I opened the earbuds yesterday and don't like the fit.
            Can I send them back?
completion: Of course! You have 30 days to return them for a full refund.
```

Expected: refuse the return and ask about faults. Observed: an offer of a full refund. The retrieved text was correct, so the first upstream failure is the completion contradicting it.

Both versions ran on 50 cases, scored by a deterministic check of the return-eligibility claim. The raw log is messy:

```text
case_id,slice,v3,v4
r01,unopened,pass,pass
r02,faulty,FAIL,pass
r07,opened,PASS,fail
r07,opened,PASS,fail
r09, warranty ,Pass,Pass
r12,faulty,pass,ERROR: timeout
r12,faulty,pass,pass
r15,opened,fail,fail
... (52 data rows in total)
```

**Cleaning audit trail:** 52 raw rows, minus 1 exact duplicate (`r07`), minus 1 timeout row replaced by its successful retry (`r12`), gives 50 paired cases. Spaces and capital letters were normalized. The timeout is an infrastructure error, so it does not count as a quality failure.

|  | v4 pass | v4 fail | v3 total |
| --- | --- | --- | --- |
| **v3 pass** | 36 | 4 (broken) | 40 |
| **v3 fail** | 5 (fixed) | 5 | 10 |
| **v4 total** | 41 | 9 | 50 |

v3 passes 80% and v4 passes 82%. The change is +2 **percentage points** (the plain subtraction of two percentages). The paired bootstrap interval is **[−10, +14]** points.

> [!question] Entry Prediction  
> The product owner says: "Losing more than 5 correct answers per 100 is not acceptable." Would you ship v4, reject it, or do something else? Write down your choice and one reason.

> [!check]- Answer & Why  
> Do something else: hold v4 and collect more evidence. The observed change is positive, but the interval reaches −10. A drop twice as large as the owner can accept is still compatible with these data. The data also do not show that such a drop happened, so rejecting v4 as worse is not justified either.

### Intuition to Formalism (Concreteness Fading)

#### Four terms

A **release gate** is a written rule that turns evaluation results into a decision to allow or hold a new version.

A **practically important difference** is the smallest change big enough to alter what you would do. A drop of 0.1 points may be real and still not worth acting on.

The **non-inferiority margin**, written $\delta$ (the Greek letter delta), is the largest drop you are willing to tolerate. "Non-inferior" means "not worse by more than an allowed amount". It is the practically important difference applied in the harmful direction. You write $\delta$ as a positive number, and the line you must not cross sits at $-\delta$.

Here $\delta = 5$ points. On 1,000 conversations, that is a net 50 extra wrong answers. The owner accepts that risk at most, because v4 is cheaper to run. The margin comes from the application specification and what errors cost users. It is not computed from the interval.

The third outcome of the gate gives the last term, **pass, fail, or inconclusive**:

| Verdict | What the interval shows | Action |
| --- | --- | --- |
| **Pass** | An intolerable drop is ruled out | Allow |
| **Fail** | The drop is beyond the margin | Hold and fix |
| **Inconclusive** | Both tolerable and intolerable changes remain plausible | Hold and get more evidence |

#### Worked example 1: the 50-case run

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Check pairing | All 50 cases have a v3 and a v4 result | The difference must compare like with like |
| 2. Observed change | $100 \times (5 - 4)/50 = +2$ | Only fixed and broken cases move the difference |
| 3. Interval | [−10, +14] | Shows how far sampling of cases could move the estimate |
| 4. Margin | $\delta = 5$, so the line is at −5 | States what the product can tolerate |
| 5. Lower end above −5? | −10 is not, so no pass | The lower end is the pessimistic end |
| 6. Upper end below −5? | +14 is not, so no fail | The optimistic end still allows a fine result |
| 7. Verdict | **Inconclusive**: hold | The interval straddles the line |

#### Worked example 2: same rates, more cases

Now suppose the run had 500 cases, with 50 fixed and 40 broken.

1. Observed change: $100 \times (50 - 40)/500 = +2$, the same as before.
2. Interval: [−1.8, +5.8]. It is narrower because there are more cases.
3. Lower end: −1.8 is above −5.
4. Verdict: **Pass**.

The estimate did not change. The verdict changed because the second run can rule out a 5-point drop and the first cannot.

#### Faded example 1

> [!question] Complete the last steps  
> 200 cases: 6 fixed, 34 broken. Interval [−20, −8.5]. Margin 5. Compute the observed change, check both ends against −5, and give the verdict and action.

> [!check]- Answer & Why  
> The change is $100 \times (6 - 34)/200 = -14$ points. The lower end, −20, is not above −5, so it cannot pass. The upper end, −8.5, is below −5, so even the optimistic end is an intolerable drop. **Fail:** hold the release and read the 34 broken traces.

#### Faded example 2

> [!question] Do every step  
> 200 cases: 5 fixed, 17 broken. Interval [−10.5, −1.5]. Margin 5. What is the verdict, and what can you say about the direction of the change?

> [!check]- Answer & Why  
> The change is −6 points. The whole interval is below zero, so the data show a drop. The interval also contains −5: the drop might be 2 points (tolerable) or 10 points (not). **Inconclusive** about tolerability: hold. "We detected a drop" and "the drop is too large" are separate claims.

#### The picture

Each bar is an interval, and the dot is the observed change.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 840 320" width="100%" role="img" aria-label="Five intervals compared with zero and a margin of five points">  
<title>Interval position and verdict (svg_diagram)</title>  
<text x="10" y="20" font-size="14" font-weight="bold" fill="currentColor">Interval position and verdict (svg_diagram)</text>  
<rect x="140" y="40" width="250.5" height="220" fill="`#d1495b`" fill-opacity="0.10" />  
<text x="265" y="55" font-size="12" text-anchor="middle" fill="currentColor">intolerable drop</text>  
<line x1="390.5" y1="40" x2="390.5" y2="265" stroke="`#d1495b`" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="464.2" y1="40" x2="464.2" y2="265" stroke="currentColor" stroke-width="1.5" />  
<g font-size="13" fill="currentColor">  
<text x="10" y="84">A: 50 cases</text>  
<text x="10" y="124">B: 500 cases</text>  
<text x="10" y="164">C: 200 cases</text>  
<text x="10" y="204">D: 200 cases</text>  
<text x="10" y="244">E: 1,000 cases</text>  
<text x="700" y="84">INCONCLUSIVE</text>  
<text x="700" y="124">PASS</text>  
<text x="700" y="164">FAIL</text>  
<text x="700" y="204">INCONCLUSIVE</text>  
<text x="700" y="244">PASS</text>  
</g>  
<g stroke-width="6" stroke-linecap="round">  
<line x1="316.8" y1="80" x2="670.5" y2="80" stroke="`#c98a1b`" />  
<line x1="437.7" y1="120" x2="549.7" y2="120" stroke="`#2e9e5b`" />  
<line x1="169.5" y1="160" x2="338.9" y2="160" stroke="`#d1495b`" />  
<line x1="309.5" y1="200" x2="442.1" y2="200" stroke="`#c98a1b`" />  
<line x1="415.6" y1="240" x2="459.8" y2="240" stroke="`#2e9e5b`" />  
</g>  
<g fill="currentColor">  
<circle cx="493.7" cy="80" r="5" />  
<circle cx="493.7" cy="120" r="5" />  
<circle cx="257.9" cy="160" r="5" />  
<circle cx="375.8" cy="200" r="5" />  
<circle cx="437.7" cy="240" r="5" />  
</g>  
<line x1="140" y1="265" x2="690" y2="265" stroke="currentColor" />  
<g font-size="12" text-anchor="middle" fill="currentColor">  
<text x="169.5" y="282">-20</text>  
<text x="243.2" y="282">-15</text>  
<text x="316.8" y="282">-10</text>  
<text x="390.5" y="282">-5</text>  
<text x="464.2" y="282">0</text>  
<text x="537.9" y="282">+5</text>  
<text x="611.6" y="282">+10</text>  
<text x="685.3" y="282">+15</text>  
<text x="415" y="305">change in pass rate, candidate minus baseline (points)</text>  
</g>  
</svg>

#### The invariant rule

Let $[L, U]$ be the interval for candidate minus baseline, where higher is better.

$$
\text{verdict} = \begin{cases} \text{PASS} & \text{if } L > -\delta \\ \text{FAIL} & \text{if } U < -\delta \\ \text{INCONCLUSIVE} & \text{otherwise} \end{cases}
$$

An end that lands exactly on $-\delta$ counts as inconclusive.

```mermaid
flowchart TD
    A["Paired interval L to U, and margin δ"] --> B{"Is L above −δ?"}
    B -- Yes --> P["PASS: allow"]
    B -- No --> C{"Is U below −δ?"}
    C -- Yes --> F["FAIL: hold and fix"]
    C -- No --> I["INCONCLUSIVE: hold and gather evidence"]
```

The same rule in plain Python, with test examples for the rule itself:

```python
import random

def paired_interval(diffs, reps=10_000, seed=7):
    rng = random.Random(seed)
    n = len(diffs)  # one entry per case: +1 fixed, -1 broken, 0 same
    means = sorted(100 * sum(rng.choices(diffs, k=n)) / n for _ in range(reps))
    return means[int(0.025 * reps)], means[int(0.975 * reps) - 1]

def gate(lower, upper, margin):
    if lower > -margin:
        return "PASS"
    if upper < -margin:
        return "FAIL"
    return "INCONCLUSIVE"

assert gate(-1.8, 5.8, 5) == "PASS"
assert gate(-20.0, -8.5, 5) == "FAIL"
assert gate(-10.0, 14.0, 5) == "INCONCLUSIVE"
assert gate(-5.0, 4.0, 5) == "INCONCLUSIVE"   # exactly on the line

diffs = [1] * 5 + [-1] * 4 + [0] * 41
low, high = paired_interval(diffs)
print(low, high, gate(low, high, margin=5))
```

### First-Principles Mechanism & Misconceptions

#### Why two reference lines

The two lines answer different questions.

| Line | Question | Used for |
| --- | --- | --- |
| Zero | Do the data show which direction the change went? | Describing the change |
| $-\delta$ | Is the change tolerable? | Deciding the release |

The pass test uses the lower end because the gate exists to protect users from harm. If even the pessimistic end is above $-\delta$, every change the interval leaves plausible is one you agreed to accept.

Setting $\delta = 0$ would demand that the whole interval sit above zero. A change meant only to cut cost, with equal quality, would then almost never pass.

#### Misconception: "It includes zero, so the versions are equal"

> [!question] Predict  
> A teammate says: "[−10, +14] includes zero. So v3 and v4 are the same. Ship it." What is wrong?

> [!check]- Answer & Why  
> **Refute:** the interval includes zero, but it also includes −10 and +14. The same reasoning could "prove" that v4 is 10 points worse. The 50 cases simply cannot separate these possibilities.
>
> **Repair:** an interval that includes zero means "these data do not settle the direction". To support "not meaningfully worse", the whole interval must sit above $-\delta$.

#### Misconception: "The mean passed, so nothing broke badly"

Look inside the 500-case run. Its 40 warranty cases went from 36 passes to 22, a fall from 90% to 55%. The other cases improved enough for the overall change to stay at +2.

That is a slice regression, and the overall verdict does not see it. A pass here is a statement about the average over this case mix. Read the slice table before trusting it. How a gate should treat slices comes later.

#### Boundary conditions

- **The evaluator limits the gate.** Only use a deterministic check or a judge whose judge card says it may block releases. An uncalibrated judge's labels are not ground truth, and a narrow interval over wrong labels is still wrong.
- **The cases limit the claim.** The interval describes resampling the cases you have. It says nothing about inputs or slices missing from the set.
- **The case mix matters.** If slices were oversampled, the unweighted change is not the production change. Reweight before making a claim about production.
- **Inconclusive is a real result.** Changing the random seed adds no evidence. Add a planned batch of fresh cases, run both versions on them, and recompute. Do not add cases one at a time until you like the verdict.

### Contrasting Cases

| Case | Change and interval | Includes zero? | Verdict at δ = 5 | Lesson |
| --- | --- | --- | --- | --- |
| A | +2, [−10, +14] | Yes | Inconclusive | A positive mean can still hide a large drop |
| B | +2, [−1.8, +5.8] | Yes | Pass | Including zero is compatible with passing |
| C | −14, [−20, −8.5] | No | Fail | The whole interval is intolerable |
| D | −6, [−10.5, −1.5] | No | Inconclusive | A detected drop of uncertain size |
| E | −1.8, [−3.3, −0.3] | No | Pass | A detected drop can be tolerable |

**Non-example 1:** "Ship if the candidate's mean is at least the baseline's." This ships A, although a 10-point drop remains plausible. It blocks E, although a drop beyond 5 points is ruled out. It ignores uncertainty and tolerance.

**Non-example 2:** "The new model ranks higher on a public leaderboard and six chats we picked looked good." This has no paired cases from your application, no interval, and no margin. It cannot yield any of the three verdicts.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> State the three-way rule. Why does the pass test use the lower end of the interval and compare it with $-\delta$ instead of zero?

> [!check]- Answer & Why  
> Pass if $L > -\delta$. Fail if $U < -\delta$. Otherwise inconclusive. The lower end is the most pessimistic change the interval leaves plausible, so clearing it rules out an intolerable drop. Comparing with $-\delta$ tests tolerability. Comparing with zero only tests whether a direction is visible.

> [!question] 2. Discrimination  
> With $\delta = 2$, classify: (a) [−1.9, −0.4]; (b) [−2.6, +3.0]; (c) [−7.0, −2.4]; (d) [−2.0, +1.0].

> [!check]- Answer & Why  
> (a) **Pass:** there is a detected drop, but it is all within tolerance. (b) **Inconclusive:** −2.6 allows an intolerable drop, and +3.0 rules out a fail. (c) **Fail:** even −2.4 is past the line. (d) **Inconclusive:** the lower end sits exactly on −2, and pass requires it to be strictly above.

> [!question] 3. Novel transfer  
> A meeting-summary tool moves to a cheaper model. A trustworthy check marks whether every action item has the correct owner. On 300 transcripts, 9 are fixed and 12 broken, with interval [−4, +2]. The specification tolerates a 3-point drop. Write the verdict, the action, and a two-sentence note to the product owner.

> [!check]- Answer & Why  
> The change is $100 \times (9 - 12)/300 = -1$ point. Since −4 is not above −3 and +2 is not below −3, the verdict is **inconclusive**: hold and add a planned batch of fresh transcripts.
>
> Sample note: "The cheaper model measured 1 point lower on 300 transcripts, with a plausible range from 4 points worse to 2 points better. We cannot yet rule out a drop beyond our 3-point limit, so we are testing more cases before switching."

> [!question] 4. Spiral link: limits of percentile intervals  
> On 40 cases nothing was fixed or broken. The bootstrap interval is [0, 0], so the gate passes. A teammate says this proves the versions behave identically. Do you agree?

> [!check]- Answer & Why  
> No. Every resample of 40 zeros has a mean of zero, so the bootstrap cannot produce a difference it never observed. The result says these 40 cases showed no difference on this check. It does not cover rare failures, other inputs, or behavior the check does not measure. A percentile interval can look very precise while resting on little evidence.

### Retention Anchors

**Primitives**

- **Release gate:** a written rule from evaluation results to allow or hold.
- **Practically important difference:** the smallest change that would alter your action.
- **Non-inferiority margin $\delta$:** the largest tolerable drop.
- **Verdicts:** pass, fail, inconclusive.

**Causal edges**

- Specification and error costs → margin.
- Fixed and broken cases → observed change and interval.
- Lower end above $-\delta$ → intolerable drop ruled out → pass.
- Upper end below $-\delta$ → intolerable drop shown → fail.
- Interval touching or straddling $-\delta$ → more evidence needed.

**Refuted misconceptions**

- "Includes zero" does not mean "equal".
- "Excludes zero" does not mean "too large".
- A higher mean does not rule out a large drop, overall or in a slice.
- A leaderboard or spot check does not replace a paired evaluation on your task.
