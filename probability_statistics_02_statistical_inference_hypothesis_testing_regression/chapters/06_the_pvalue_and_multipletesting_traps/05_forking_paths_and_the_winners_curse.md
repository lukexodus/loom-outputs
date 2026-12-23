## Forking Paths and the Winner's Curse

### Advance Organizer

You already have two tools that this unit builds on:

- **Many tests (ch06.it02):** if you run several tests where nothing is going on, the chance of at least one false alarm grows well above $\alpha$.
- **Analysis plan (ch05.it06):** you write down the outcome, sample, exclusions, test and stopping rule before seeing the data.

This unit answers two questions.

1. What if you report only **one** test, but chose it after seeing the data?
2. When a result is significant, can you believe its **size**?

```mermaid
flowchart LR
    A["Data"] --> B["Choices about<br/>the analysis"]
    B --> C["Filter: is it<br/>significant?"]
    C --> D["Problem 1:<br/>false discoveries"]
    C --> E["Problem 2:<br/>inflated sizes"]
```

> [!question] Entry Prediction  
> A study compares 40 students who use a study app with 40 who don't. **The app does nothing at all.** The analyst may choose among 3 outcomes (quiz, homework, exam), 3 groups (everyone, young only, older only), and 2 exclusion rules (keep all rows, or drop students who failed an attention check). That makes 18 analyses. The analyst reports success if **any** of them has $p<0.05$.
>
> In what fraction of such studies can success be reported? **(A)** 5% **(B)** 14% **(C)** 40% **(D)** nearly 100%
>
> Write your choice and one reason before you read on.

> [!check]- Answer & Why  
> **C, about 40%.** You will reproduce this by simulation below. It is far above 5% because there are many chances to cross the line. It is below 100% because the 18 analyses reuse the same students, so they tend to succeed or fail together.

---

### Intuition to Formalism (Concreteness Fading)

#### Part A, worked example: one study, traced step by step

Here is one simulated study where every score is pure **noise** (random variation, with no app effect). Scores are in standard deviation units, so a gap of 0.90 means 0.90 standard deviations. The "gap" is the app group's mean minus the other group's mean.

| Step | What the analyst does | Reason that sounds sensible | Gap | $p$ |
| --- | --- | --- | --- | --- |
| 1 | Quiz, everyone, all rows | The obvious first look | 0.00 | 0.983 |
| 2 | Switches to homework | "Homework reflects study habits better" | 0.33 | 0.146 |
| 3 | Keeps young students only | "Young students actually use apps" | 0.58 | 0.072 |
| 4 | Drops failed attention checks | "Careless students add noise" | 0.90 | 0.016 |

The final report says: *"Among attentive young students, the app raised homework scores by 0.90 standard deviations, $p=0.016$."*

No number was faked. Each step has a believable reason. Yet the true effect is exactly zero.

Two new terms name what happened:

- **Researcher degrees of freedom:** the choices an analyst is still free to make after the data can influence them. (This is unrelated to the "degrees of freedom" of a t distribution.)
- **Selective reporting:** showing results picked because of how they came out, and leaving the others out.

#### The same study as a map of all paths

Each cell shows gap ($p$).

| Rows kept | Group | Quiz | Homework | Exam |
| --- | --- | --- | --- | --- |
| all | everyone | 0.00 (0.98) | 0.33 (0.15) | 0.06 (0.80) |
| all | young | 0.18 (0.57) | 0.58 (0.07) | 0.15 (0.64) |
| all | older | −0.22 (0.48) | 0.06 (0.85) | −0.03 (0.92) |
| passed only | everyone | −0.07 (0.78) | 0.50 (**0.046**) | −0.13 (0.60) |
| passed only | young | 0.25 (0.51) | 0.90 (**0.016**) | −0.08 (0.82) |
| passed only | older | −0.36 (0.30) | 0.15 (0.65) | −0.18 (0.59) |

```mermaid
flowchart TD
    D["One dataset"] --> E{"Exclusion rule<br/>2 choices"}
    E --> G{"Group<br/>3 choices"}
    G --> O{"Outcome<br/>3 choices"}
    O --> M["18 possible p-values"]
    M -->|"keep a small one, hide the rest"| R["Report looks like<br/>a single test"]
    P["Plan written before data"] -->|"fixes one route"| S["1 p-value, reported<br/>whatever it says"]
```

These branching choices are often called **forking paths**.

#### Run it 10,000 times

One study could be a fluke, so repeat it many times. Save this as `forks.py` and run it. Three bits of notation may be new:

- Each person is a record with named fields, so `x["app"]` reads the field called `app`.
- `math.erfc(...)` returns the two-tailed area under the normal curve, which is the p-value.
- `min(..., key=...)` picks the row with the smallest p-value.

To keep the script short, the test is a z test that treats the spread as known to be 1.

```python
import random, math

def p_value(treat, control):
    gap = sum(treat) / len(treat) - sum(control) / len(control)
    se = math.sqrt(1 / len(treat) + 1 / len(control))   # spread is known to be 1
    return gap, math.erfc(abs(gap / se) / math.sqrt(2))  # two-sided p

def make_study(rng):
    people = []
    for i in range(80):
        people.append({"app": i < 40,
                       "young": rng.random() < 0.5,
                       "passed": rng.random() < 0.8,
                       "scores": [rng.gauss(0, 1) for k in range(3)]})  # app does NOTHING
    return people

def all_paths(people):
    results = []
    for keep in ["all rows", "passed only"]:
        for who in ["everyone", "young", "older"]:
            for k in range(3):
                t, c = [], []
                for x in people:
                    if keep == "passed only" and not x["passed"]: continue
                    if who == "young" and not x["young"]: continue
                    if who == "older" and x["young"]: continue
                    (t if x["app"] else c).append(x["scores"][k])
                gap, p = p_value(t, c)
                results.append((keep, who, k, gap, p))
    return results

rng = random.Random(1)
studies = 10000
menus = {"1 planned path": [0],
         "3 outcomes": [0, 1, 2],
         "3 outcomes x 3 samples": list(range(9)),
         "3 x 3 x 2 exclusion rules": list(range(18))}
hits = {name: 0 for name in menus}
win_gaps = []
for s in range(studies):
    r = all_paths(make_study(rng))
    for name, menu in menus.items():
        if min(r[j][4] for j in menu) < 0.05:
            hits[name] += 1
    best = min(r, key=lambda row: row[4])
    if best[4] < 0.05:
        win_gaps.append(abs(best[3]))

for name in menus:
    print(f"{name:28s} {hits[name] / studies:.3f}")
print("average size of the winning gap:", round(sum(win_gaps) / len(win_gaps), 2))

# one test only, but chosen after looking at the three gaps
rng = random.Random(2)
hit = 0
for s in range(studies):
    people = make_study(rng)
    gaps = []
    for k in range(3):
        t = [x["scores"][k] for x in people if x["app"]]
        c = [x["scores"][k] for x in people if not x["app"]]
        gaps.append(abs(sum(t) / 40 - sum(c) / 40))
    k = gaps.index(max(gaps))           # pick by eye
    t = [x["scores"][k] for x in people if x["app"]]
    c = [x["scores"][k] for x in people if not x["app"]]
    if p_value(t, c)[1] < 0.05:         # exactly ONE test is run
        hit += 1
print("peek, then one test:", round(hit / studies, 3))
```

Output:

```plaintext
1 planned path               0.046
3 outcomes                   0.138
3 outcomes x 3 samples       0.301
3 x 3 x 2 exclusion rules    0.399
average size of the winning gap: 0.75
peek, then one test: 0.147
```

The planned path gives a false alarm about 5% of the time, as promised (the small difference is Monte Carlo error). Every added choice raises the rate. The test itself is unchanged. What changed is **how the test was picked**.

#### Faded example: you finish it

An analyst has **4** outcomes whose noise is independent, and will report whichever has the smallest $p$. The app does nothing.

> [!question] Fill in the blanks
>
> 1. Chance one particular outcome does **not** give a false alarm: ____
> 2. Chance that **none** of the 4 does: ____
> 3. Chance the analyst can report success: ____

> [!check]- Answer & Why
>
> 1. $0.95$, because a true null crosses $\alpha=0.05$ with probability 0.05.
> 2. $0.95^4 \approx 0.815$, because independent events multiply.
> 3. $1-0.815 = 0.185$, because "at least one" is the opposite of "none".
>
> This shortcut needs independence. In the script, "3 × 3" gave 0.301, not $1-0.95^9 = 0.37$, because young and older students are pieces of "everyone". Overlap lowers the inflation but does not remove it.

#### Part B, worked example: the size of a "winner"

Now let the app really work, with a true gain of **0.20** standard deviations. Seven labs each study it with 50 students per group. These seven estimates are made up so you can check the arithmetic by hand.

**Step 1. Find the noise level.** Each group mean has variance $1/50$. Variances add for independent groups, so $SE=\sqrt{1/50+1/50}=0.20$.

**Step 2. Find the bar for significance.** A result needs a gap larger than $1.96\times0.20 = 0.392$, in either direction.

**Step 3. Apply the filter.**

| Lab | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Estimate | −0.07 | 0.04 | 0.15 | 0.21 | 0.27 | 0.41 | 0.49 |
| Significant? | no | no | no | no | no | **yes** | **yes** |

**Step 4. Compare averages.**

- All seven labs: $1.50/7 \approx 0.21$, close to the truth.
- Significant labs only: $(0.41+0.49)/2 = 0.45$, more than double the truth.

The cause is in Step 2. The bar (0.392) is higher than the truth (0.20). A lab can pass only if luck pushed its estimate far upward.

This is the **winner's curse**: estimates selected for passing a filter, or for being the biggest, tend to overstate the real effect.

#### Representation: what the filter keeps

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" role="img" style="max-width:100%;height:auto;color:inherit" font-family="sans-serif" font-size="12">  
<title>Which estimates survive a significance filter (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" fill="currentColor" font-size="13">One study's estimate, n = 50 per group (svg_diagram)</text>  
<path d="M387.2,220 L387.2,119.1 L390,123 L425,168.1 L460,198.3 L495,213 L530,218.2 L565,219.6 L600,219.9 L600,220 Z" fill="currentColor" fill-opacity="0.35" />  
<path d="M40,220 L40,219.9 L75,219.6 L110,218.2 L112.8,218 L112.8,220 Z" fill="currentColor" fill-opacity="0.35" />  
<polyline points="40,219.9 75,219.6 110,218.2 145,213 180,198.3 215,168.1 250,123 285,78.8 320,60 355,78.8 390,123 425,168.1 460,198.3 495,213 530,218.2 565,219.6 600,219.9" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="40" y1="220" x2="600" y2="220" stroke="currentColor" />  
<line x1="320" y1="52" x2="320" y2="220" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="112.8" y1="150" x2="112.8" y2="225" stroke="currentColor" />  
<line x1="387.2" y1="90" x2="387.2" y2="225" stroke="currentColor" />  
<line x1="424.3" y1="100" x2="424.3" y2="220" stroke="currentColor" stroke-width="3" />  
<text x="320" y="44" text-anchor="middle" fill="currentColor">truth 0.20</text>  
<text x="431" y="104" fill="currentColor">average of positive winners 0.50</text>  
<text x="250" y="240" text-anchor="middle" fill="currentColor">0</text>  
<line x1="250" y1="220" x2="250" y2="225" stroke="currentColor" />  
<text x="112.8" y="240" text-anchor="middle" fill="currentColor">cutoff −0.39</text>  
<text x="387.2" y="240" text-anchor="middle" fill="currentColor">cutoff +0.39</text>  
<text x="255" y="200" text-anchor="middle" fill="currentColor">not reported</text>  
<text x="500" y="195" text-anchor="middle" fill="currentColor">reported</text>  
<text x="75" y="200" text-anchor="middle" fill="currentColor">wrong sign</text>  
</svg>

Shaded areas are the estimates that survive. The curve is centred on the truth, but the large shaded tail is not.

#### Simulate it across sample sizes

This script uses a shortcut. Instead of creating students, it draws each study's estimate directly from its sampling distribution (a normal curve around the truth with spread $SE$). It is a power simulation that also **saves the winning estimates**.

```python
import random, math

def run(n, truth=0.2, studies=100000, cutoff_z=1.96, seed=3):
    rng = random.Random(seed)
    se = math.sqrt(2 / n)                 # variances add: 1/n + 1/n
    every, winners = [], []
    for s in range(studies):
        est = rng.gauss(truth, se)        # one study's gap in means
        every.append(est)
        if abs(est) > cutoff_z * se:      # "significant"
            winners.append(est)
    pos = [w for w in winners if w > 0]
    neg = len(winners) - len(pos)
    print(f"n={n:4d} cutoff={cutoff_z*se:.3f} power={len(winners)/studies:.3f} "
          f"mean_all={sum(every)/len(every):.3f} mean_sig_pos={sum(pos)/len(pos):.3f} "
          f"ratio={sum(pos)/len(pos)/truth:.2f} wrong_sign_share={neg/len(winners):.3f}")

for n in [20, 50, 100, 400]:
    run(n)
print("Bonferroni-style cutoff, n=50")
run(50, cutoff_z=2.99)
```

| $n$ per group | Power | Mean of all estimates | Mean of positive significant | Times the truth | Significant results with wrong sign |
| --- | --- | --- | --- | --- | --- |
| 20 | 0.10 | 0.199 | 0.768 | 3.8 | 5.0% |
| 50 | 0.17 | 0.200 | 0.498 | 2.5 | 0.9% |
| 100 | 0.29 | 0.200 | 0.366 | 1.8 | 0.1% |
| 400 | 0.81 | 0.200 | 0.224 | 1.1 | about 0% |

**Low power makes the curse worse.** With low power, only extreme luck clears the bar. With high power, most studies clear it, so the filter removes little.

#### The abstract rule

Let $c$ be the cutoff and $\hat d$ the estimate. For a positive true effect $d$:

$$
\text{average of all } \hat d = d \qquad\text{but}\qquad \text{average of } \hat d \text{ among those with } \hat d > c \;>\; d
$$

When $c>d$, every positive winner exceeds $c$, so the inflation is at least $c/d$.

> [!question] Faded example  
> True effect $d=0.10$, with 200 per group. Find $SE$, the cutoff $c$, and the **smallest** factor by which a positive significant estimate overstates the truth.

> [!check]- Answer & Why  
> $SE=\sqrt{2/200}=0.10$. The cutoff is $c=1.96\times0.10=0.196$. The minimum factor is $0.196/0.10 \approx 1.96$.
>
> Every positive winner is at least about twice too big, even with 400 students in total. What matters is sample size **relative to the effect** you are trying to detect.

---

### First-Principles Mechanism & Misconceptions

#### Why both problems are one problem

A p-value's 5% guarantee, and an estimator's unbiasedness, both describe a **rule fixed in advance** and applied over repeated samples. If the data help choose the rule, or decide whether you see the answer, you are now running a different procedure. Its error rate and average are different too.

#### Misconception 1: "Multiplicity counts only the tests that are reported"

> [!question] Predict  
> An analyst looks at the three group gaps by eye, picks the biggest, and runs **exactly one** test. The app does nothing. What is the false-alarm rate?

> [!check]- Refute & Repair  
> **Refute:** it is about **14.7%**, not 5% (last line of `forks.py`). That matches running all three tests, about 14%.
>
> **Why:** looking at the gaps was already a comparison. The two tests never run could not have won anyway, because their gaps were smaller.
>
> **Repair:** count the choices the data **could have steered**, not the p-values printed. Even an analyst who follows one single path has this problem if different data would have sent them down a different one.

#### Misconception 2: "A significant estimate is an unbiased estimate"

> [!question] Predict  
> The difference in means is an unbiased estimator. Your $n=50$ study is significant and positive. Is its estimate unbiased?

> [!check]- Refute & Repair  
> **Refute:** no. Under the rule "report it if significant", the positive reports average 0.498 when the truth is 0.20.
>
> **Why:** unbiasedness comes from high and low misses cancelling. The filter throws away most of the low ones.
>
> **Repair:** "unbiased" belongs to the whole procedure, including the decision to report. Significance tells you the result passed a bar. It does not certify the size.

#### What helps, and what does not

| Action | False alarms | Inflated size |
| --- | --- | --- |
| Plan one primary analysis, report it regardless | Controlled at $\alpha$ | No selection, so no curse |
| Bonferroni or Holm over a fixed list of tests | Controlled | **Not fixed** |
| Report all paths | Reader can see the fragility | Reduced only if the reader does not pick the best one |
| Re-test the winner on **fresh data** | Lucky finds usually fail | New estimate is unbiased if reported regardless |

In the last line of the simulation, a stricter cutoff at $n=50$ **raised** the inflation from 2.5 to 3.4 times. A higher bar demands even more luck.

#### Boundary conditions

- **The curse needs selection.** If every estimate is reported, filtering cannot bias the collection.
- **It shrinks as power approaches 1**, because almost nothing is filtered out.
- **It is about averages.** One particular winner could be close to the truth or even below it. You cannot tell which from that study alone.
- **Forking paths do not prove a finding false.** They mean its p-value no longer carries the advertised guarantee.
- **Exploring is allowed.** Label it exploratory, then confirm on new data.
- **Exclusions are allowed.** A rule fixed before seeing results is not a researcher degree of freedom at analysis time.

---

### Contrasting Cases

| Case | Researcher degrees of freedom used? | Selective reporting? | What to conclude |
| --- | --- | --- | --- |
| **A.** Removes "outliers" (unusual values) after seeing that removal gives $p<0.05$ | Yes | Yes, the earlier result is hidden | $p$ overstates the evidence |
| **B.** Twenty labs run the same planned test, and only significant ones are published | Not within any lab | Yes, across labs | Published sizes are inflated |
| **C.** Tries 18 paths and lists all 18, unadjusted, then headlines the best | Yes | Partly, through emphasis | Headline needs caution |
| **Non-example:** one planned test, result $p=0.40$, published anyway | No | No | Honest, and it may still be a miss (Type II error) |

Case B matters: every researcher can behave perfectly while the published record still misleads.

---

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain how an unbiased estimator can produce biased published numbers.

> [!check]- Answer & Why  
> Across all samples, its high and low misses average out to the truth. Publishing only significant results keeps mostly the samples that missed far from zero. The average of the **kept** estimates therefore differs from the truth.
>
> A complete answer mentions that selection **depends on the estimate itself**. Dropping studies at random would cause no bias.

> [!question] 2. Discrimination  
> Which of these keeps the advertised 5% false-alarm rate?  
> (i) Choose the outcome after plotting all of them, then run one test.  
> (ii) Choose the outcome from last year's separate data, then test it on new data.  
> (iii) Run five outcomes and mention only the one that worked.

> [!check]- Answer & Why  
> **Only (ii)**, provided the new test is otherwise planned and reported. The data used to choose are separate from the data used to test, so the choice cannot follow the new noise.
>
> (i) and (iii) both let the test data pick the winner. Running just one test in (i) does not help.

> [!question] 3. Novel transfer  
> A published study ($n=50$ per group) reports a significant gain of 0.50. A team plans a replication with 63 per group, which would give 80% power **if** the gain were 0.50. The true gain is 0.20. What is the replication's approximate power, and what might the team wrongly conclude?

> [!check]- Answer & Why  
> $SE=\sqrt{2/63}\approx0.178$ and the cutoff is $1.96\times0.178\approx0.35$. The truth, 0.20, sits about $0.15/0.178\approx0.84$ standard errors **below** the cutoff. The area above that point is about **0.20**, so power is about 20%.
>
> The team will probably miss significance and may say "there is no effect". In fact the effect is real but smaller than published. Plan sample size around the **smallest effect worth detecting**, not around an inflated published estimate.

> [!question] 4. Spiral link: bias and MSE (ch01.it03), power (ch05.it02)  
> At $n=50$, the unfiltered estimator has bias 0 and $SE=0.20$. The positive significant reports average 0.498. Compare the unfiltered MSE with the **squared bias alone** of the filtered reports. Then say what $n=400$ changes.

> [!check]- Answer & Why  
> Unfiltered MSE is $0^2+0.20^2=0.040$. Filtered bias is $0.498-0.20\approx0.30$, so its squared bias is about $0.089$.
>
> The squared bias alone is more than twice the whole unfiltered MSE, and MSE adds variance on top of it. At $n=400$, power is 0.81, the positive reports average 0.224, and the bias falls to about 0.02. Higher power reduces noise and also reduces how strongly the filter selects for luck.

> [!question] 5. Produce a defence  
> A colleague says: "We found the app works for older students on the exam, $p=0.03$, effect 0.8. We only ran one test." Write two questions you would ask and one next step.

> [!check]- Answer & Why  
> Good questions:
>
> - Were this group, outcome and exclusion rule written down **before** seeing the data?
> - If the data had looked different, what else might you have tested?
> - How many students are in the subgroup, and what power did it have for a realistic effect?
>
> Next step: preregister (record the plan in advance) that single analysis and run it on **new** students, reporting it however it turns out. Until then, call the finding exploratory, and expect 0.8 to be too large if it was selected from a low-powered search.

---

### Retention Anchors

**Primitives**

- **Researcher degrees of freedom:** analysis choices still open when the data can steer them.
- **Selective reporting:** results shown because of how they came out.
- **Winner's curse:** selected estimates overstate effects on average.

**Causal edges**

- More data-steered choices → more chances to cross $\alpha$ → more false discoveries.
- Significance filter → lucky extremes kept → inflated sizes.
- Lower power → higher bar relative to the truth → worse inflation and more wrong signs.
- Plan first, or confirm on fresh data → selection cut off from the noise being tested.

**Refuted misconceptions**

- ✗ "Only reported tests count." ✓ Every choice the data could have steered counts.
- ✗ "Significant means the estimate is unbiased." ✓ Filtering on significance biases what you see.

**One sentence to keep:** ask not only "what is the p-value?" but also "how did this result get chosen to reach me?"
