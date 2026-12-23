## What a Significant Result Is Worth

A **hit** here means a significant result, one with $p \le \alpha$. This unit asks: **when you see a hit, how often is there nothing real behind it?**

**Two refreshers**

- **Power and sample size:** power is the long-run share of studies that produce a hit when a real effect of a stated size exists, and larger samples raise it.
- **Conditioning:** "the share of A among B" means you keep only the B cases, then count how many of them are A.

### Advance Organizer

| What you can already do | What it tells you | What is still missing |
| --- | --- | --- |
| Compute a p-value | How unusual the data are **if there is no effect** | Whether there is an effect |
| Set $\alpha$ | How often the rule fires **when there is no effect** | What share of all firings are mistakes |
| Compute power | How often the rule fires **when there is a given effect** | How often you test ideas that have one |

This unit joins the three rows with one new ingredient, the share of tested ideas that are real. The next unit turns to running many tests at once.

> [!question] Entry Prediction  
> A lab tests 1,000 ideas. In truth, 100 have a real effect and 900 do nothing. Each study has 80% power and uses $\alpha = 0.05$.
>
> Among the studies that come out significant, what percentage are about ideas that do nothing? Write down a number before reading on.

> [!check]- Answer & Why  
> About **36%** in the long run. Many people answer 5%. But 5% is the share of the **900 do-nothing ideas** that produce a hit. The question asked about a different group: **the hits**. The table below counts both.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Run the lab

Each idea gets one study comparing two groups. For a real idea, the second group's true average is higher by 0.5 standard deviations. For a do-nothing idea, the two true averages are equal.

To keep the script short, we tell it that the standard deviation is 1 and use the normal-curve formula for $p$.

```python
import random, math

def p_formula(a, b):
    n = len(a)
    diff = sum(b)/n - sum(a)/n
    z = diff / math.sqrt(1/n + 1/n)          # spread is known to be 1
    return math.erfc(abs(z) / math.sqrt(2))  # area in both normal tails

def run_lab(ideas, real, n, seed):
    random.seed(seed)
    true_hits = 0
    false_hits = 0
    for i in range(ideas):
        effect = 0.5 if i < real else 0.0    # the first `real` ideas work
        a = [random.gauss(0, 1) for _ in range(n)]       # n normal draws
        b = [random.gauss(effect, 1) for _ in range(n)]
        if p_formula(a, b) <= 0.05:
            if i < real:
                true_hits += 1
            else:
                false_hits += 1
    hits = true_hits + false_hits
    print(n, "per group:", true_hits, "true hits,", false_hits,
          "false hits, false share", round(false_hits / hits, 3))

run_lab(1000, 100, 64, seed=1)
run_lab(1000, 100, 20, seed=1)
```

Output:

```plaintext
64 per group: 84 true hits, 51 false hits, false share 0.378
20 per group: 38 true hits, 52 false hits, false share 0.578
```

With 64 per group, power is about 80%, and roughly 38% of the hits were false. The script knows which ideas are real because we built them that way. A real lab sees only the hits.

#### Step 2: Draw the counts

Now replace one random run with long-run average counts.

```mermaid
flowchart TD
    A["1,000 ideas tested"] -->|"10% are real"| B["100 real effects"]
    A -->|"90% do nothing"| C["900 no effect"]
    B -->|"power 80%"| D["80 true hits"]
    B -->|"missed 20%"| E["20 misses"]
    C -->|"alpha 5%"| F["45 false hits"]
    C -->|"95%"| G["855 correct non-hits"]
    D --> H["125 hits in total"]
    F --> H
```

#### Step 3: Worked example

|  | Significant | Not significant | Total |
| --- | --- | --- | --- |
| Real effect | 80 | 20 | 100 |
| No effect | 45 | 855 | 900 |
| **Total** | **125** | **875** | **1,000** |

1. **Split by truth first:** $1000 \times 0.10 = 100$ real, leaving 900 with no effect. We start here because power and $\alpha$ each apply to only one of these groups.
2. **Apply power to the real group:** $100 \times 0.80 = 80$ true hits.
3. **Apply $\alpha$ to the no-effect group:** $900 \times 0.05 = 45$ false hits.
4. **Collect every hit:** $80 + 45 = 125$. This is all an observer can see.
5. **Condition on being a hit:** $45 / 125 = 0.36$.

So 36% of the hits are false. This is the **false share among significant results**. The 10% we started with is the **prior share of true effects**: the fraction of tested ideas that are real, fixed before any of these data are seen.

The simulation gave 38% rather than 36% because one batch of 1,000 studies wobbles by chance.

#### Step 4: Faded example

> [!question] Fill in the blanks  
> A team tests 2,000 ideas. The prior share is 25%, power is 80% and $\alpha = 0.05$.
>
> 1. Real effects: $2000 \times 0.25 = 500$. No effect: ____
> 2. True hits: $500 \times 0.80 =$ ____
> 3. False hits: ____
> 4. False share: ____
>
> Then say why it differs from 36%.

> [!check]- Answer & Why
>
> 1. No effect: $2000 - 500 = 1500$.
> 2. True hits: 400.
> 3. False hits: $1500 \times 0.05 = 75$.
> 4. False share: $75 / (400 + 75) = 75/475 \approx 15.8\%$.
>
> Power and $\alpha$ did not change. A larger prior share sends more ideas down the branch that makes true hits and fewer down the branch that makes false ones. The size of the lab (2,000 rather than 1,000) does not matter, because it multiplies the top and bottom of the fraction equally.

#### Step 5: The general rule

Call the prior share $r$ and the power $W$. Per idea tested, false hits occur at rate $\alpha(1-r)$ and true hits at rate $Wr$. Therefore

$$
\text{false share} = \frac{\alpha(1-r)}{\alpha(1-r) + W r}
$$

Check it on the lab:

$$
\frac{0.05 \times 0.9}{0.05 \times 0.9 + 0.8 \times 0.1} = \frac{0.045}{0.125} = 0.36
$$

### First-Principles Mechanism & Misconceptions

#### Why this happens

Hits come from **two separate streams**. Real effects feed one, at a rate set by power. No-effect ideas feed the other, at a rate set by $\alpha$. Once a result is in your hand, you cannot tell which stream it came from. The false share is the size of the false stream relative to both together.

So a small rate applied to a **large group** can produce many cases: 5% of 900 is 45, more than half as many as the 80 true hits.

**Effect of power.** Lower power shrinks the true stream and leaves the false stream alone. In the simulation, cutting from 64 to 20 per group dropped true hits from 84 to 38, while false hits stayed about the same (51 and 52). The false share rose from 38% to 58%.

Long-run false share at $\alpha = 0.05$:

| Prior share $r$ | Power 20% | Power 50% | Power 80% |
| --- | --- | --- | --- |
| 1% | 96.1% | 90.8% | 86.1% |
| 10% | 69.2% | 47.4% | 36.0% |
| 25% | 42.9% | 23.1% | 15.8% |
| 50% | 20.0% | 9.1% | 5.9% |
| 90% | 2.7% | 1.1% | 0.7% |

Power helps, but it cannot do everything. Even with 100% power at $r = 10\%$, the false share is $45/145 \approx 31\%$. A stricter $\alpha$ shrinks the false stream directly, but keeping the same power then requires more data.

#### Misconception 1: "α = 0.05 means 5% of significant findings are false"

> [!question] Predict  
> In the 1,000-idea table, which fraction equals 0.05: $45/900$, $45/125$ or $45/1000$?

> [!check]- Answer & Why  
> **$45/900$.** Its denominator is every idea with no effect.
>
> - **Refute:** the claim is about significant findings, so its denominator must be the 125 hits. That gives $45/125 = 36\%$. The fraction $45/1000 = 4.5\%$ is something else again: the share of all studies that end in a false hit.
> - **Repair:** $\alpha$ is "share of hits **among no-effect ideas**". The false share is "share of no-effect ideas **among hits**". Swapping the two sides of "among" changes the group you are counting within.

#### Misconception 2: "p = 0.04 means a 4% chance the finding is false"

> [!question] Predict  
> Keep only the studies with $p$ between 0.03 and 0.05 (prior share 10%, power 80%). Is the share with no effect near 4%, near 36%, or higher?

> [!check]- Answer & Why  
> **Much higher: about 74%.**
>
> Count per 1,000 ideas.
>
> - **No effect:** a cutoff of 0.05 catches 5% of these ideas and a cutoff of 0.03 catches 3%. The band between holds 2%, so $900 \times 0.02 = 18$ studies.
> - **Real effect:** in this setup about 6.3% of the 100 land in the band (worked out from the normal curve), so about 6 studies. Most real effects here produce p-values below 0.03.
> - **False share in the band:** $18/(18 + 6.3) \approx 74\%$.
>
> A run of 20,000 simulated studies with these settings agreed: 127 real and 378 no-effect studies landed in the band, so 75% had no effect.
>
> - **Refute:** 74% is nowhere near 4%.
> - **Repair:** $p$ is computed **by assuming there is no effect**, so it cannot be the probability of that assumption. With a prior share of 50% and the same power, the same band is about 24% false. Same $p$, different answer.

#### Would shuffling fix this?

No. In one simulated study with 64 per group, the formula gave $p = 0.039$ and 10,000 label shuffles gave $p = 0.043$.

| Method | What it assumes or imitates | What it reports | Uses the prior share? |
| --- | --- | --- | --- |
| Normal formula | A known curve for the difference under no effect | A tail area | No |
| Label shuffling | Labels are exchangeable under no effect | A tail proportion | No |
| Bootstrap interval | Resampling your data imitates new samples | A range for the effect size | No |

Simulation and formulas are different routes to describing sampling variation. None of these calculations is given any information about how often ideas like yours turn out to be real.

#### Boundary conditions

The table arithmetic holds under these conditions:

- **A defined pool.** $r$ belongs to a collection of ideas, such as "drug candidates entering this screen". For one finding, you have to argue which pool it belongs to.
- **Every idea tested once, by the stated rule, with every result counted.**
- **A valid test.** If its assumptions fail, the true false-hit rate may not be $\alpha$.
- **Simplified truth.** We treated each effect as either zero or one fixed size. Real effects come in many sizes, each with its own power.
- **Uncertain inputs.** In real research, $r$ is usually unknown. Report a range of plausible values and show how the answer moves. Do not present one guess as a measurement.

### Contrasting Cases

All cases use $\alpha = 0.05$.

| Case | Prior share | Power | False share | What drives it |
| --- | --- | --- | --- | --- |
| A. Repeat test of a well-supported idea | 50% (assumed) | 80% | 5.9% | Few no-effect ideas, real ones usually caught |
| B. Long-shot screen of random compounds | 1% (assumed) | 80% | 86.1% | The no-effect group is 99 times larger |
| C. Small study of a speculative idea | 10% (assumed) | 20% | 69.2% | The true stream is thin |

All three can report "significant at 0.05". The label is identical, but the trust it earns is not.

**Non-example.** A company shows the *same* web page to both groups in 200 experiments, and 11 come out significant. The fraction $11/200 = 5.5\%$ estimates the false-hit rate, which should be near $\alpha$. It is **not** the false share among hits. Here $r = 0$, so all 11 hits are false: the false share is 100%.

### Exit Check (Unassisted Production)

Answer from memory before opening each key.

> [!question] 1. Mechanism recall  
> $\alpha$ stays at 0.05 and power falls. Explain, without the formula, what happens to the false share and why.

> [!check]- Answer & Why  
> It **rises**. Fewer real effects produce hits, while no-effect ideas produce hits at the same rate as before. The false hits therefore make up a bigger part of all hits. This assumes the prior share is above 0 and below 1.

> [!question] 2. Discrimination  
> Match each statement to the p-value, $\alpha$, or the false share.
>
> - (i) "Of our significant results, 3 in 10 had nothing behind them."
> - (ii) "If there were no effect, data at least this extreme would occur 2% of the time."
> - (iii) "Before collecting data, we chose a rule that fires on 5% of no-effect cases."

> [!check]- Answer & Why
>
> - (i) **False share.** The group counted within is the hits.
> - (ii) **p-value.** It assumes no effect and describes this particular data set's extremeness.
> - (iii) **$\alpha$.** It is a property of the rule, set in advance.

> [!question] 3. Novel transfer  
> A school district trials 400 classroom changes. Suppose 20% truly help, each trial has 50% power and $\alpha = 0.05$.
>
> - (a) Find the false share.
> - (b) Find it again at 80% power.
> - (c) A colleague says the 20% is a guess, so the calculation is worthless. Respond.

> [!check]- Answer & Why  
> There are 80 real effects and 320 with none, giving $320 \times 0.05 = 16$ false hits.
>
> - (a) True hits are 40, so the false share is $16/56 \approx 28.6\%$.
> - (b) True hits are 64, so it is $16/80 = 20\%$. False hits did not move.
> - (c) The exact figure does depend on the guess. The calculation still shows how much. At 80% power, a prior share of 10% gives 36% and 25% gives 15.8%. If the decision is the same across the plausible range, it is robust to the guess. If not, say so and gather more evidence, for instance by repeating the trial.

> [!question] 4. Spiral link: the other column  
> In the 1,000-idea table, among **non-significant** results, what share had a real effect? Why is it not the Type II error rate of 20%? Does a non-significant result show there is no effect?

> [!check]- Answer & Why  
> The share is $20/875 \approx 2.3\%$. The Type II error rate is $20/100$: misses **among real effects**. The 2.3% is real effects **among non-hits**, so the denominators differ, just as with $\alpha$ and the false share.
>
> A non-hit still does not prove zero effect. The 2.3% depends on this prior share and power, and it says nothing certain about any one study. Look at the interval to see which effect sizes remain compatible with the data.

### Retention Anchors

**Primitives**

- Prior share $r$: the fraction of tested ideas that are real.
- True hits per idea: $Wr$. False hits per idea: $\alpha(1-r)$.
- False share: false hits divided by **all** hits.

**Causal edges**

- Lower prior share → larger false stream relative to true → higher false share.
- Lower power → fewer true hits → higher false share.
- Stricter $\alpha$ → fewer false hits, but more data needed to keep the same power.

**Refuted**

- "5% of significant findings are false." $\alpha$ is counted among no-effect ideas, not among hits.
- "$p = 0.04$ means a 4% chance of being false." $p$ already assumes there is no effect.

**One picture to keep:** 1,000 ideas → 100 real and 900 not → 80 true hits and 45 false hits → **45 of 125**.
