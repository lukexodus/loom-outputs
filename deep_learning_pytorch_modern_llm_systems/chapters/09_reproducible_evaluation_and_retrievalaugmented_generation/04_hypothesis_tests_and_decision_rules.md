## Hypothesis Tests and Decision Rules

### Advance Organizer

You have a versioned evaluation set, per-example logs, paired differences and a bootstrap confidence interval. This unit turns them into a decision: **should model B replace model A?**

That decision needs two separate answers.

| Question | Tool |
| --- | --- |
| Could a gap this big easily appear if the A/B labels meant nothing? | Permutation test, which gives a p-value |
| Is the gap big enough to matter? | Practical significance |

A third issue can spoil the first answer: if you try many things, one of them will often look good by luck (**multiple comparisons**).

**Refreshers**

- A **bootstrap confidence interval** resamples your examples with replacement to show how uncertain the measured gain is.
- A **conditional probability** $P(X \mid Y)$ is the chance of $X$, counted only among cases where $Y$ holds.

> [!question] Entry Prediction
>
> 1. Model B beats model A on **all 4** test examples, by huge margins. Can the test in this unit report a p-value below 0.05?
> 2. You try 20 new prompts, and none truly differs from the old one. Each test raises a false alarm 5% of the time, independently. Is the chance of at least one false alarm closest to 5%, 25% or 65%?
>
> Write both answers down before opening.

> [!check]- Answer & Why
>
> 1. **No.** With 4 examples the smallest possible two-sided p-value is $2/16 = 0.125$, however huge the margins are. There are too few ways to relabel the data.
> 2. **About 65%** (more precisely, 64%). Each prompt is another chance for luck to succeed.
>
> You will derive both numbers below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete scenario

A grader scores four answers from each model from 1 to 10. Both models answer the **same** four questions.

| Example | A | B | Difference $d = B - A$ |
| --- | --- | --- | --- |
| 1 | 5 | 8 | +3 |
| 2 | 6 | 7 | +1 |
| 3 | 4 | 6 | +2 |
| 4 | 8 | 7 | −1 |
| **Total** | 23 | 28 | **+5** (mean +1.25) |

B looks better. But would you be surprised to see this if "A" and "B" were just random name tags?

#### Step 2: Imagine the name tags mean nothing

A **null hypothesis**, written $H_0$, is a specific "nothing is going on" assumption that is precise enough to calculate with. Here it is:

> $H_0$: on each example, the two scores could just as easily have received each other's labels.

Swapping the labels on one example turns $d$ into $-d$. So under $H_0$, each difference is equally likely to carry a plus or a minus sign.

A **permutation test** relabels the data in every way that $H_0$ allows, and checks where the real result falls among them. With paired data, this is called a **sign-flip test**.

The one number we compare across relabelings is the **test statistic**. We use the total difference, which ranks results the same way as the mean.

#### Step 3: Enumerate every relabeling

Four examples give $2^4 = 16$ sign patterns. We list the 8 that keep example 1 positive. The other 8 are their mirror images, with every sign flipped and therefore the total negated.

| Signs on (3, 1, 2, 1) | Total | Mirror total | At least as far from 0 as 5? |
| --- | --- | --- | --- |
| + + + + | +7 | −7 | **yes, both** |
| + + + − (observed) | +5 | −5 | **yes, both** |
| + + − + | +3 | −3 | no |
| + + − − | +1 | −1 | no |
| + − + + | +5 | −5 | **yes, both** |
| + − + − | +3 | −3 | no |
| + − − + | +1 | −1 | no |
| + − − − | −1 | +1 | no |

Three rows qualify, and each counts twice: **6 of 16**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" role="img" aria-label="Dot plot of the 16 sign-flip totals (svg_diagram)" width="100%" fill="currentColor" font-family="sans-serif" font-size="14" text-anchor="middle">  
<title>Dot plot of the 16 sign-flip totals (svg_diagram)</title>  
<text x="320" y="24" font-size="16">All 16 sign-flip totals (svg_diagram)</text>  
<text x="97" y="60">tail: −5 or lower</text>  
<text x="319" y="60">less extreme: 10 dots</text>  
<text x="541" y="60">tail: +5 or higher</text>  
<line x1="171" y1="70" x2="171" y2="205" stroke="currentColor" stroke-dasharray="5 5" />  
<line x1="467" y1="70" x2="467" y2="205" stroke="currentColor" stroke-dasharray="5 5" />  
<line x1="30" y1="205" x2="610" y2="205" stroke="currentColor" />  
<circle cx="60" cy="187" r="11" />  
<circle cx="134" cy="187" r="11" /><circle cx="134" cy="159" r="11" />  
<circle cx="208" cy="187" r="11" fill="none" stroke="currentColor" /><circle cx="208" cy="159" r="11" fill="none" stroke="currentColor" />  
<circle cx="282" cy="187" r="11" fill="none" stroke="currentColor" /><circle cx="282" cy="159" r="11" fill="none" stroke="currentColor" /><circle cx="282" cy="131" r="11" fill="none" stroke="currentColor" />  
<circle cx="356" cy="187" r="11" fill="none" stroke="currentColor" /><circle cx="356" cy="159" r="11" fill="none" stroke="currentColor" /><circle cx="356" cy="131" r="11" fill="none" stroke="currentColor" />  
<circle cx="430" cy="187" r="11" fill="none" stroke="currentColor" /><circle cx="430" cy="159" r="11" fill="none" stroke="currentColor" />  
<circle cx="504" cy="187" r="11" /><circle cx="504" cy="159" r="11" />  
<circle cx="578" cy="187" r="11" />  
<text x="504" y="108">observed +5</text>  
<line x1="504" y1="115" x2="504" y2="143" stroke="currentColor" stroke-width="2" />  
<text x="60" y="224">−7</text><text x="134" y="224">−5</text><text x="208" y="224">−3</text><text x="282" y="224">−1</text><text x="356" y="224">+1</text><text x="430" y="224">+3</text><text x="504" y="224">+5</text><text x="578" y="224">+7</text>  
<text x="320" y="248">total of the four signed differences</text>  
</svg>

#### Step 4: The abstract rule

The **p-value** is the probability, **calculated assuming $H_0$**, of a statistic at least as extreme as the one observed.

$$
p = \frac{\#\{\text{sign patterns with } |\sum_i s_i d_i| \ge |\sum_i d_i|\}}{2^n}, \qquad s_i \in \{-1, +1\}
$$

Here $p = 6/16 = 0.375$. Relabelings produce a gap this large quite often, so these four examples are weak evidence.

- **Two-sided** means the absolute value counts surprises in both directions: B much better *or* much worse.
- The symbol $\ge$ includes ties, and the observed pattern itself.
- To make a yes/no call, compare $p$ with a cutoff $\alpha$, commonly 0.05. If $p \le \alpha$, the result is called **statistically significant**.

The same rule in Python (`product` lists every combination of signs):

```python
from itertools import product

def sign_flip_p(diffs):                      # integer diffs: exact comparisons
    observed = abs(sum(diffs))
    extreme = total = 0
    for signs in product([+1, -1], repeat=len(diffs)):
        flipped = sum(s * d for s, d in zip(signs, diffs))
        extreme += abs(flipped) >= observed  # True counts as 1
        total += 1
    return extreme / total

assert sign_flip_p([3, 1, 2, -1]) == 6 / 16
assert sign_flip_p([3, 1, 2, 1]) == 2 / 16
```

For large $n$, listing $2^n$ patterns is too slow ($n = 30$ gives over a billion). Instead, draw $R$ random sign patterns and report $(1 + \text{number extreme}) / (1 + R)$.

#### Faded example: your turn

> [!question] Complete the trace for $d = (+4, -1, +2, +2)$
>
> - Step 1. Observed total = ____
> - Step 2. Largest possible total (all signs positive) = ____
> - Step 3. List every total that is at least as far from 0 as the observed one: ____
> - Step 4. $p$ = ____ / 16

> [!check]- Answer & Why
>
> 1. $4 - 1 + 2 + 2 = +7$.
> 2. $4 + 1 + 2 + 2 = 9$.
> 3. $+9, +7, -7, -9$. Flipping a magnitude of size $k$ from positive lowers the total by $2k$. Only "flip nothing" (+9) and "flip the 1" (+7) stay at 7 or above. Their mirrors give −9 and −7.
> 4. $p = 4/16 = 0.25$.

---

### First-Principles Mechanism & Misconceptions

#### Why flipping signs is legitimate, and when it breaks

The test keeps the **sizes** of the differences and randomizes only their **direction**. That is exactly the freedom $H_0$ grants, so all 16 patterns are equally likely under it.

| Condition | What goes wrong without it |
| --- | --- |
| Both models scored on the same examples | There is no within-pair label to swap |
| Examples are independent units | Four rewordings of one question are not four separate pieces of evidence |
| $H_0$ is label swappability | A lopsided set of differences with mean zero is not covered by this assumption |
| Examples represent real use | A small p-value on unrepresentative questions says little about real traffic |

The test also speaks only about the outputs you logged. It does not cover seed-to-seed variation from retraining or from sampling new answers.

#### The floor: why four examples can never reach 0.05

The observed pattern always counts as "at least as extreme" as itself. Its mirror has the same absolute total, so it always counts too. If the total is not zero, these are two different patterns. If the total is zero, all patterns count and $p = 1$.

So $p \ge 2/2^n$.

| Examples $n$ | Smallest two-sided $p$ | Can reach 0.05? |
| --- | --- | --- |
| 4 | 2/16 = 0.125 | no |
| 5 | 2/32 = 0.0625 | no |
| 6 | 2/64 = 0.031 | yes |
| 10 | 2/1024 = 0.002 | yes |

A large p-value therefore **does not show that the models are equal**. With $n = 4$, even a spectacular improvement cannot be "significant".

#### Misconception 1: "p is the probability that the two models are equal"

> [!question] Predict  
> 1000 prompt tweaks are tested at $\alpha = 0.05$. Suppose 900 truly do nothing and 100 truly help. Suppose also that the test flags 80 of the 100 helpful ones. Among the flagged tweaks, what fraction do nothing: 5%, or something else?

> [!check]- Answer & Why  
> **Refute.**
>
| Truth | Tweaks | Flagged significant |
| --- | --- | --- |
| does nothing | 900 | 5% of 900 = 45 |
| truly helps | 100 | 80 |
>
> Among 125 flagged tweaks, 45 do nothing: **36%**, not 5%.
>
> **Why.** The 5% is $P(\text{flagged} \mid \text{nothing})$. The 36% is $P(\text{nothing} \mid \text{flagged})$. Swapping the two sides of the bar changes the question. The second also depends on how many tweaks were useless to begin with, which the sign-flip test never sees.
>
> **Repair.** Say: "If the labels were swappable, a gap at least this large would arise with probability $p$." In the 16-row table we *assumed* $H_0$ to build every row, so that count cannot tell us how likely $H_0$ is.

#### Misconception 2: "A significant gain is automatically worth shipping"

**Practical significance** asks whether the gain is large enough to justify its costs: money, latency, memory and migration work. Name the smallest worthwhile gain $\delta$. It comes from those costs, not from the p-value.

> [!question] Predict  
> On 10,000 examples, B alone is correct on 120 and A alone on 80. The rest tie. The sign-flip test gives $p \approx 0.006$. B costs 4 times as much to run, and the team needs a gain of at least $\delta = 2$ percentage points. Ship it?

> [!check]- Answer & Why  
> **Refute.** The gain is $(120 - 80)/10{,}000 = 0.4$ points. The 95% bootstrap interval is roughly $[+0.1, +0.7]$ points. It lies above 0 and far below 2.
>
> **Why.** Averaging many examples shrinks the noise, so even a tiny real gap becomes detectable. Detectable is a statement about evidence. Worthwhile is a statement about size and cost.
>
> **Repair.** Report the gain, its interval and $\delta$ next to $p$. Here: do not ship.

#### Multiple comparisons: twenty tries, many chances

Start with one test that has a 5% false-alarm rate. It stays quiet with probability 0.95. If $m$ tests are independent, all stay quiet with probability $0.95^m$. So:

$$
P(\text{at least one false alarm}) = 1 - 0.95^m
$$

| Things tried $m$ | Chance of at least one false alarm | Expected number of false alarms |
| --- | --- | --- |
| 1 | 0.05 | 0.05 |
| 5 | 0.23 | 0.25 |
| 20 | **0.64** | 1.0 |

A two-sided alarm can point either way. A false **win** (significant *and* favoring the new prompt) happens in 2.5% of null tests, so for 20 tries it is $1 - 0.975^{20} \approx 0.40$.

Real prompts scored on the same examples are not independent, so their exact rate differs. The mechanism remains: picking the best of many rewards luck. For the same reason, the winner's measured gain tends to overstate its true gain.

**Runnable check.** Here $H_0$ is true by construction, because the random differences are symmetric around zero.

```python
import torch
from itertools import product

torch.manual_seed(0)
n, m, trials = 10, 20, 1000   # examples, prompts tried, repeated experiments
signs = torch.tensor(list(product([1.0, -1.0], repeat=n)),
                     dtype=torch.float64)                    # [1024, 10]
d = torch.randn(trials, m, n, dtype=torch.float64)           # [1000, 20, 10]

totals = torch.einsum("tmn,kn->tmk", d, signs).abs()         # [1000, 20, 1024]
observed = totals[..., :1]                  # first sign row is all +1
p = (totals >= observed - 1e-9).double().mean(dim=-1)        # [1000, 20]

alarm = p <= 0.05
win = alarm & (d.sum(dim=-1) > 0)
print(alarm.double().mean().item())             # one test: near 0.049
print(alarm.any(dim=1).double().mean().item())  # any of 20: near 0.63
print(win.any(dim=1).double().mean().item())    # any false win: near 0.39
```

The results sit slightly below 0.05, 0.64 and 0.40 because p-values from 10 examples move in steps of $2/1024$.

**A simple repair (Bonferroni correction):** with $m$ comparisons, require $p \le \alpha/m$. The chance of at least one false alarm is at most the sum of the individual chances, $m \times \alpha/m = \alpha$. This holds even when the tests are dependent. The price is that real gains become harder to detect.

Count **every** try, including the ones you discarded. Testing again each time you add a few examples, and stopping once $p$ looks good, is also multiple trying.

> [!question] Faded example: you try $m = 10$ prompts with $\alpha = 0.05$
>
> - Uncorrected chance of at least one false alarm, if independent: $1 - $ ____ = ____
> - Corrected cutoff: ____
> - Fewest examples $n$ for which the sign-flip test can reach that cutoff: ____

> [!check]- Answer & Why
>
> - $1 - 0.95^{10} \approx 0.40$.
> - $0.05 / 10 = 0.005$.
> - $n = 9$. The floor is $2/2^n$. At $n = 8$ it is 0.0078, which is too high. At $n = 9$ it is 0.0039. Stricter cutoffs demand more examples.

#### The decision rule

```mermaid
flowchart TD
    A["Paired differences on the same examples"] --> B{"Is p at most alpha / m?"}
    B -- no --> C["Unresolved: do not claim a difference"]
    B -- yes --> D{"Is the gain positive?"}
    D -- no --> E["New model is worse: do not ship"]
    D -- yes --> F{"Where is the interval relative to delta?"}
    F -- "entirely above" --> G["Ship"]
    F -- "entirely below" --> H["Real but too small: do not ship"]
    F -- "straddles delta" --> I["Size unclear: run a larger evaluation"]
```

This is a practical working rule, not a law. The p-value and the bootstrap interval are different calculations and can disagree in borderline cases. An ordinary 95% interval is also not corrected for having tried $m$ things.

If the result is unresolved, the interval still helps. If even its upper end is below $\delta$, there is little reason to pursue the change. If it reaches above $\delta$, a larger evaluation may be worth running. Choose its size before you start.

---

### Contrasting Cases

Use $\delta = 2$ points for the accuracy cases.

| Case | Evidence | Gain large enough? | Verdict |
| --- | --- | --- | --- |
| **Big but thin:** 4 examples, B wins all by wide margins | $p = 0.125$ | Looks large, very uncertain | Unresolved |
| **Precise but tiny:** 10,000 examples, +0.4 points, interval [+0.1, +0.7] | $p \approx 0.006$ | No | Do not ship |
| **Clear and useful:** 1,000 examples, +6 points, interval about [+4, +8], one comparison | $p < 0.001$ | Yes | Ship |
| **Best of 20:** winner has $p = 0.03$ | Cutoff is 0.0025 | Not yet relevant | Unresolved |
| **Non-example:** A scored on 100 questions, B on 100 *different* questions | No pairs exist | Cannot be judged by this test | Re-run both on the same questions |

The non-example matters: flipping a sign means "swap the two labels on this question". Without a shared question, that operation has no meaning.

---

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Why does $H_0$ allow you to flip signs? Why can four examples never give a two-sided p-value below 0.05?

> [!check]- Answer & Why  
> $H_0$ says the two labels on each example are swappable, and swapping them turns $d$ into $-d$. The observed pattern and its mirror always count as extreme, so $p \ge 2/16 = 0.125$. The limit comes from the number of possible relabelings, not from the size of the differences.

> [!question] 2. Hand enumeration with a twist  
> Compute the two-sided p-value for $d = (+5, +3, 0, +2)$.

> [!check]- Answer & Why  
> The observed total is 10, the largest possible. To reach an absolute total of 10, the three nonzero differences must all be positive or all negative (2 ways). The sign on the zero is free (2 ways). So $p = 4/16 = 0.25$. A tied example adds no information about direction.

> [!question] 3. Discrimination  
> A test reports $p = 0.03$. Which statement is correct?  
> (a) There is a 3% chance the models are equal.  
> (b) There is a 97% chance B is better.  
> (c) If labels were swappable, a gap at least this large, in either direction, would occur about 3% of the time.  
> (d) The gain is large.

> [!check]- Answer & Why  
> **(c).** It states the assumption first and then the probability of the data. (a) and (b) assign probabilities to hypotheses, which this calculation does not do. (d) confuses evidence with size: a tiny gain can have a small $p$ when $n$ is large.

> [!question] 4. Novel transfer  
> You train 8 low-rank adapters and compare each with the base model on the same 500 examples. The best one gains 1.1 points, with interval [+0.2, +2.0] and $p = 0.02$. You need at least 2 points. What do you conclude?

> [!check]- Answer & Why  
> The corrected cutoff is $0.05/8 = 0.00625$, and $0.02$ exceeds it, so the result is **unresolved** after accounting for 8 tries. If all 8 were useless and independent, the chance of at least one result with $p \le 0.05$ would be about $1 - 0.95^8 = 0.34$. The measured gain is also below $\delta$, and picking the best of 8 tends to inflate it. Do not ship on this evidence.

> [!question] 5. Tensor shapes  
> In the simulation, `p` has shape `[trials, m]`. What question would `alarm.any(dim=0)` answer, and why is it the wrong one?

> [!check]- Answer & Why  
> It collapses the trials and returns shape `[m]`: "did prompt slot $j$ *ever* raise an alarm across all repeated experiments?" With 1000 trials, almost every entry would be true. We need "did *any prompt within one experiment* raise an alarm?", which reduces `dim=1` and then averages over trials.

> [!question] 6. Spiral link  
> Both the bootstrap and the sign-flip test create many artificial datasets. How do their questions differ? Which conditional probability is a p-value?

> [!check]- Answer & Why  
> The **bootstrap** resamples examples with replacement, and its results center near the observed gain. It asks how uncertain the size of the gain is. The **sign-flip test** randomizes directions, and its totals center at zero. It asks how unusual the observed gap would be if labels did not matter. The p-value is $P(\text{statistic at least this extreme} \mid H_0)$, not $P(H_0 \mid \text{data})$.

---

### Retention Anchors

**Primitives**

- **Null hypothesis (paired):** the A/B labels are swappable within each example.
- **Sign-flip permutation test:** try all $2^n$ sign patterns and count those at least as extreme as the observed one.
- **p-value:** probability of data this extreme, assuming $H_0$.
- **Multiple comparisons:** $m$ tries give $m$ chances for luck. Bonferroni uses $\alpha/m$.
- **Practical significance:** compare the gain and its interval with the smallest worthwhile gain $\delta$.

**Causal edges**

- Fewer examples → fewer relabelings → higher floor on $p$ ($2/2^n$).
- More examples → less noise → tiny gains become detectable.
- More tries → more false alarms → a stricter cutoff is needed.

**Refuted misconceptions**

- ✗ "$p$ is the probability the models are equal." It is calculated *assuming* the null hypothesis.
- ✗ "Significant means ship it." Size and cost decide whether it is worth it.
- ✗ "Not significant means equal." The evidence may simply be too thin.

A small p-value still cannot tell you whether the evaluation measured the right thing. The next unit examines that.
