## When the Bell Curve Fails

### Advance Organizer

**Refresher (ch01.it07):** the central limit theorem says that if draws are independent, come from the same source, and that source has a finite variance, the sampling distribution of the mean approaches a normal curve, centred at $\mu$ with standard error $\sigma/\sqrt{n}$, as $n$ grows.

That sentence has conditions, and it never says how large $n$ must be. This unit tests three ways it can let you down.

```mermaid
flowchart TD
    A["Sample mean of n readings"] --> B{"Does the source have a mean and finite variance?"}
    B -- "No" --> C["Heavy tails: the bell curve may never arrive"]
    B -- "Yes" --> D{"Are the readings independent?"}
    D -- "No, positively dependent" --> E["Spread is larger than sigma / root n"]
    D -- "Yes" --> F{"Is n large enough for this shape?"}
    F -- "Not yet" --> G["Strong skew: slow convergence"]
    F -- "Yes" --> H["Normal curve is a good approximation"]
```

Three terms, in plain words:

| Term | Meaning |
| --- | --- |
| **Strong skew** | The source is very lopsided, with a long stretch of rare values on one side |
| **Heavy tail** | Extremely large values stay surprisingly likely |
| **Dependence** | Knowing one reading changes the probabilities for another |

> [!question] Entry Prediction  
> Commit to an answer for each before reading on.
>
> 1. A source gives 0 with probability 0.99 and 100 with probability 0.01. You average 30 independent draws. Does the histogram of many such averages look like a bell?
> 2. For a certain wild source, is an average of 1,000,000 draws always steadier than a single draw?
> 3. A sensor logs 10,000 readings, and each usually repeats the one before. Is that as good as 10,000 independent readings?

> [!check]- Answer & Why
>
> 1. **No.** About 74% of the averages are exactly 0, because 30 draws usually contain no 100 at all.
> 2. **No.** Some sources have no mean. For one of them, the average of a million draws is exactly as spread out as one draw.
> 3. **No.** Repeats add rows without adding much information. With a 90% chance of repeating, 10,000 readings are worth about 526 independent ones.

---

### Intuition to Formalism (Concreteness Fading)

#### A. Slow convergence under strong skew

**Concrete.** A shop's refund is usually 0, but 1 sale in 100 costs 100. The true mean is $\mu = 100 \times 0.01 = 1$.

The variance of the source is

$$
\sigma^2 = 0.99(0-1)^2 + 0.01(100-1)^2 = 99,\qquad \sigma \approx 9.95
$$

**Worked example: average 30 sales.**

1. The chance that all 30 are zero is $0.99^{30} \approx 0.740$. *Why it matters:* all of those samples give the same mean, 0.
2. One refund among 30 gives a mean of $100/30 = 3.33$. Two give 6.67. *Why:* the mean can only jump in steps of 3.33.
3. The standard error is $9.95/\sqrt{30} = 1.82$.
4. A normal curve with centre 1 and spread 1.82 puts 0 at $z = (0-1)/1.82 = -0.55$, so it claims about 29% of sample means are **below zero**.
5. No refund is negative, so the true share below zero is 0%. The approximation is badly wrong.

**Representation.**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 260" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
 <title>Actual sample means versus the normal approximation, n = 30 (svg_diagram)</title>  
 <text x="10" y="18" font-size="13" fill="currentColor">n = 30: actual (bars) vs normal curve (line) (svg_diagram)</text>  
 <polygon points="40,210 40,209 112,196 184,122 220,72 220,210" fill="`#d9534f`" fill-opacity="0.35" />  
 <line x1="30" y1="210" x2="600" y2="210" stroke="currentColor" />  
 <rect x="212" y="47" width="16" height="163" fill="`#4a7fc1`" />  
 <rect x="332" y="161" width="16" height="49" fill="`#4a7fc1`" />  
 <rect x="452" y="203" width="16" height="7" fill="`#4a7fc1`" />  
 <polyline points="40,209 112,196 184,122 220,72 256,49 292,72 328,122 400,196 472,209" fill="none" stroke="`#d9534f`" stroke-width="2.5" />  
 <text x="220" y="228" font-size="12" text-anchor="middle" fill="currentColor">0</text>  
 <text x="340" y="228" font-size="12" text-anchor="middle" fill="currentColor">3.33</text>  
 <text x="460" y="228" font-size="12" text-anchor="middle" fill="currentColor">6.67</text>  
 <text x="232" y="44" font-size="12" fill="currentColor">74%</text>  
 <text x="352" y="158" font-size="12" fill="currentColor">22%</text>  
 <text x="472" y="200" font-size="12" fill="currentColor">3%</text>  
 <text x="40" y="250" font-size="12" fill="currentColor">Shaded: probability the curve places on impossible negative means</text>  
</svg>

**Now grow $n$.** These are exact binomial calculations (script below). A normal curve predicts about 2.3% of sample means beyond $z=-2$ and 2.3% beyond $z=+2$.

| $n$ | Expected refunds $np$ | Share below $z=-2$ | Share above $z=+2$ |
| --- | --- | --- | --- |
| 30 | 0.3 | 0.0% | 3.6% |
| 100 | 1 | 0.0% | 7.9% |
| 1,000 | 10 | 1.0% | 2.6% |
| 10,000 | 100 | 2.2% | 2.8% |

**Abstract rule.** The central limit theorem still holds here, but slowly. For a rare-value source, the useful question is "how many **rare events** does my sample expect?", which is $np$. It is not only "how big is $n$?"

> [!question] Faded Example  
> A new source gives 1,000 with probability 0.001, else 0. The mean is still 1.  
> (a) At $n=100$, $np = \_\_$ and the chance of seeing no rare value is $0.999^{100} \approx __$.  
> (b) At $n=3000$, $np = \_\_$. (Given: $0.999^{3000} \approx 0.050$.)  
> (c) Roughly what $n$ matches the shape that the first source had at $n=1000$?

> [!check]- Answer & Why  
> (a) $np = 0.1$, and the chance is about 0.905. Nine samples in ten report a mean of 0.  
> (b) $np = 3$. Even 3,000 draws expect only three rare values, so the sampling distribution is still lumpy and lopsided.  
> (c) The first source had $np=10$ there, so you need $0.001n = 10$, giving $n = 10{,}000$. A rare value that is ten times rarer needs about ten times the sample.

#### B. Heavy tails with no mean

**Concrete.** A lamp sits 1 metre from a very long wall. It spins to a random angle, with every angle between $-90^\circ$ and $+90^\circ$ equally likely, and flashes once. You record how far along the wall the spot lands, measured from the point straight ahead.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 200" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
 <title>Lamp and wall construction of the Cauchy distribution (svg_diagram)</title>  
 <text x="10" y="15" font-size="13" fill="currentColor">Random angle, spot on the wall (svg_diagram)</text>  
 <line x1="20" y1="40" x2="600" y2="40" stroke="currentColor" stroke-width="3" />  
 <line x1="200" y1="160" x2="200" y2="40" stroke="currentColor" stroke-dasharray="4 4" />  
 <line x1="200" y1="160" x2="269" y2="40" stroke="`#e0a100`" stroke-width="2" />  
 <line x1="200" y1="160" x2="408" y2="40" stroke="`#e0a100`" stroke-width="2" />  
 <line x1="200" y1="160" x2="600" y2="89" stroke="`#d9534f`" stroke-width="2" />  
 <circle cx="200" cy="160" r="8" fill="`#e0a100`" />  
 <text x="192" y="185" font-size="12" text-anchor="end" fill="currentColor">lamp</text>  
 <text x="160" y="105" font-size="12" fill="currentColor">1 m</text>  
 <text x="269" y="32" font-size="12" text-anchor="middle" fill="currentColor">30°: 0.58 m</text>  
 <text x="408" y="32" font-size="12" text-anchor="middle" fill="currentColor">60°: 1.7 m</text>  
 <text x="600" y="110" font-size="12" text-anchor="end" fill="currentColor">80°: hits 5.7 m away, off the picture</text>  
 <text x="600" y="130" font-size="12" text-anchor="end" fill="currentColor">89°: 57 m away</text>  
</svg>

Angles near $90^\circ$ send the spot enormously far. The resulting spot positions follow the **Cauchy distribution**. In code, `math.tan(angle)` is the calculator's name for "where the spot lands".

The chance of landing farther than $t$ metres (either side) is about $0.64/t$ when $t$ is large. So 100 m is only ten times rarer than 10 m.

**Worked example: try to compute the mean.** A mean adds up value × probability. Split the right-hand side of the wall into bands, each ten times wider than the last:

| Band (metres) | Chance of landing there | Contribution to the mean |
| --- | --- | --- |
| 10 to 100 | 0.0285 | 0.73 |
| 100 to 1,000 | 0.00286 | 0.73 |
| 1,000 to 10,000 | 0.000286 | 0.73 |

1. Each band is ten times less likely. *Why:* the tail shrinks like $1/t$.
2. Its values are ten times bigger. The two effects cancel.
3. So every new band adds about 0.73 again, without end. The right side sums to infinity.
4. The left side sums to negative infinity. "Infinity minus infinity" has no value, so **the mean does not exist**.

The picture is symmetric, and its **median** is 0. Symmetry alone does not give you a mean.

**Representation: running averages** (three seeds, from the script):

| Draws so far | Seed 1 | Seed 2 | Seed 3 |
| --- | --- | --- | --- |
| 10 | −1.31 | 0.73 | −2.98 |
| 100 | −1.72 | 3.41 | 3.45 |
| 1,000 | −0.18 | 0.67 | −0.11 |
| 10,000 | −0.23 | −0.39 | −0.13 |
| 100,000 | 1.03 | 0.13 | −0.32 |
| 1,000,000 | 0.25 | 0.04 | 0.70 |

Seed 1 moves from −0.23 to 1.03 after 10,000 draws. Seed 2 looks calm near the end, but one calm run proves nothing. Look at many runs: in 4,000 repeats, how often is the average more than 1 away from 0?

| $n$ per average | 1 | 11 | 101 | 1,001 |
| --- | --- | --- | --- | --- |
| Sample **mean** beyond ±1 | 51% | 50% | 50% | 49% |
| Sample **median** beyond ±1 | 51% | 7% | 0% | 0% |

**Abstract rule.** A proved result (not derived here): the mean of $n$ independent standard Cauchy draws has **exactly the same distribution as one draw**, for every $n$. The law of large numbers needs a mean to settle on. With none, it does not apply.

> [!question] Faded Example  
> After 1,000 draws, a running average is 0.50. Draw number 1,001 is −3,000.  
> New total $= (1000 \times 0.50) + (\_\_) = \_\_$. New average $\approx \_\_$.

> [!check]- Answer & Why  
> New total $= 500 + (-3000) = -2500$. New average $= -2500/1001 \approx -2.50$.  
> One draw out of 1,001 moved the average by 3 units. In a heavy-tailed source, draws this large keep arriving often enough to undo the apparent settling.

#### C. Effective sample size under dependence

**Concrete.** You ask 100 people a question and type each answer into 100 rows. You now have 10,000 rows, but only 100 pieces of information. The average of the rows equals the average of the 100 people, so its standard error is $\sigma/\sqrt{100}$, not $\sigma/\sqrt{10000}$.

**Why "variances add" breaks.** Let a coin score $+1$ or $-1$, so its variance is 1.

| Average of two scores | Possible results | Variance |
| --- | --- | --- |
| Two independent flips | −1 (¼), 0 (½), +1 (¼) | 0.5 |
| One flip copied twice | −1 (½), +1 (½) | 1 |

Independent errors can cancel each other. A copy can never cancel the original.

**Abstract definition.** The **effective sample size** $n_{\text{eff}}$ is the number of independent readings that would give the same standard error you actually have:

$$
\text{SE}_{\text{actual}} = \frac{\sigma}{\sqrt{n_{\text{eff}}}} \quad\Longrightarrow\quad n_{\text{eff}} = \frac{\sigma^2}{\text{SE}_{\text{actual}}^2}
$$

**A sticky sensor.** At each step, with probability $r$ the sensor repeats its previous reading. Otherwise it takes a fresh one. An illustrative trace with $r=0.9$:

`51.3, 51.3, 51.3, 51.3, 51.3, 48.2, 48.2, 48.2, 50.9, 50.9, …`

For **this model**, when $n$ is much longer than a typical run of repeats:

$$
n_{\text{eff}} \approx n \times \frac{1-r}{1+r}
$$

We use this formula without deriving it, and check it by simulation.

**Worked example** ($n=10{,}000$, $\sigma=2$, $r=0.9$):

1. $n_{\text{eff}} \approx 10000 \times 0.1/1.9 \approx 526$. *Why:* long runs of one value act like copied rows.
2. Naive standard error: $2/\sqrt{10000} = 0.020$.
3. Actual standard error: $2/\sqrt{526} \approx 0.087$, over four times larger.

| $r$ | Formula $n_{\text{eff}}$ | Formula SE | Simulated spread of 2,000 means | Simulated $n_{\text{eff}}$ |
| --- | --- | --- | --- | --- |
| 0 | 10,000 | 0.020 | 0.020 | 9,999 |
| 0.9 | 526 | 0.087 | 0.085 | 553 |
| 0.98 | 101 | 0.199 | 0.204 | 96 |

The simulation and formula agree closely. They are not identical because 2,000 repeats is a finite experiment.

> [!question] Faded Example  
> $n = 900$, $\sigma = 3$, $r = 0.8$.  
> $n_{\text{eff}} \approx 900 \times \_\_/\_\_ = \_\_$. Naive SE $= \_\_$. Actual SE $\approx \_\_$.

> [!check]- Answer & Why  
> $n_{\text{eff}} \approx 900 \times 0.2/1.8 = 100$. Naive SE $= 3/30 = 0.1$. Actual SE $\approx 3/10 = 0.3$.  
> Treating the rows as independent would make your estimate look three times more precise than it is.

#### Run it yourself

This script produces every simulated or exact-binomial number above. It took about 9 seconds in the environment where it was run.

```python
import math
import random

# Part A: exact tail areas for the rare-value source (no random draws)
def tail_areas(n, p=0.01, big=100):
    mu = big * p
    sigma = big * math.sqrt(p * (1 - p))
    se = sigma / math.sqrt(n)
    low = high = 0.0
    for k in range(n + 1):                      # k = number of rare values
        # log of the binomial probability (lgamma handles the large factorials)
        logprob = (math.lgamma(n + 1) - math.lgamma(k + 1) - math.lgamma(n - k + 1)
                   + k * math.log(p) + (n - k) * math.log(1 - p))
        z = (big * k / n - mu) / se
        if z < -2:
            low += math.exp(logprob)
        if z > 2:
            high += math.exp(logprob)
    return low, high

# Part B: Cauchy draws (random angle, spot on the wall)
def cauchy():
    return math.tan(math.pi * (random.random() - 0.5))

def running_averages(seed):
    random.seed(seed)
    total = 0.0
    out = []
    for i in range(1, 1000001):
        total += cauchy()
        if i in (10, 100, 1000, 10000, 100000, 1000000):
            out.append((i, total / i))
    return out

def far_fraction(n, reps):
    random.seed(7)
    means_far = medians_far = 0
    for _ in range(reps):
        xs = [cauchy() for _ in range(n)]
        if abs(sum(xs) / n) > 1:
            means_far += 1
        if abs(sorted(xs)[n // 2]) > 1:         # middle value (n is odd)
            medians_far += 1
    return means_far / reps, medians_far / reps

# Part C: sticky sensor
def sticky_mean(n, r):
    x = random.gauss(50, 2)
    total = x
    for _ in range(n - 1):
        if random.random() >= r:                # fresh value with chance 1 - r
            x = random.gauss(50, 2)
        total += x
    return total / n

def spread_of_means(n, r, reps):
    random.seed(11)
    means = [sticky_mean(n, r) for _ in range(reps)]
    centre = sum(means) / reps
    return math.sqrt(sum((m - centre) ** 2 for m in means) / reps)

print("A: n, share below z=-2, share above z=+2")
for n in (30, 100, 1000, 10000):
    low, high = tail_areas(n)
    print(n, round(low, 4), round(high, 4))

print("B: running averages")
for seed in (1, 2, 3):
    print(seed, [(i, round(a, 2)) for i, a in running_averages(seed)])
print("B: n, share of means beyond 1, share of medians beyond 1")
for n in (1, 11, 101, 1001):
    print(n, far_fraction(n, 4000))

print("C: r, spread of 2000 sample means (n=10000)")
for r in (0.0, 0.9, 0.98):
    s = spread_of_means(10000, r, 2000)
    print(r, round(s, 4), "effective n:", round(4 / s ** 2))
```

---

### First-Principles Mechanism & Misconceptions

**The causal picture.** A bell shape forms when a total is built from many independent pieces, none of which dominates. Each failure breaks one part of that sentence.

| Failure | Broken part | Consequence |
| --- | --- | --- |
| Strong skew | Not yet "many" of the pieces that matter | Lopsided and lumpy until rare values are common enough in each sample |
| No mean | "None dominates" | Single draws keep overpowering the total |
| Positive dependence | "Independent" | Errors move together and cancel poorly |

For Cauchy draws there is a concrete reason the average stays jumpy. Draw number $i$ shifts the average by about (its size)$/i$. The chance its size exceeds $i$ is about $0.64/i$. Adding those chances from draw $n$ to draw $10n$ gives about 1.5 expected jumps of at least 1 unit, **in every tenfold stretch**, however large $n$ is.

#### Misconception 1: "Enough data rescues the normal approximation for any source"

> [!question] Predict  
> You raise the Cauchy sample size from 1 to 1,001. How much narrower is the distribution of the sample mean?

> [!check]- Answer & Why  
> **Refute:** it is not narrower at all. The share beyond ±1 stays about one half.  
> **Repair:** check the conditions first. A finite variance lets the classical central limit theorem work, although possibly slowly. Without a mean, more data does not steady the average.

#### Misconception 2: "10,000 dependent readings are as informative as 10,000 independent ones"

> [!question] Predict  
> Sensor A gives independent readings. Sensor B has $r=0.98$. Their histograms of 10,000,000 readings look essentially the same. Are their averages of 10,000 readings equally precise?

> [!check]- Answer & Why  
> **Refute:** no. A has SE 0.020, while B has SE about 0.2, roughly ten times larger.  
> **Repair:** a histogram ignores the **order** of readings, so it cannot reveal stickiness. Ask how the data were collected, and look at the readings in sequence.

#### Boundary conditions

| Situation | What holds |
| --- | --- |
| Finite variance, independent draws | The bell arrives eventually; the needed $n$ depends on the source's shape |
| A mean exists but the variance is infinite | The law of large numbers holds for independent draws, but $\sigma/\sqrt{n}$ is unusable |
| Dependence that fades quickly | A bell can still form, with a wider spread |
| Every reading shares one calibration error | Averaging never removes that error, however large $n$ is |
| **Negative** dependence | Errors can cancel better than independent ones, so $n_{\text{eff}}$ can exceed $n$ |

Real measurements cannot be infinitely large, so a real quantity may technically have a mean. If it behaves like a heavy tail over the sample sizes you can afford, that technicality will not help you. `[Inference]`

---

### Contrasting Cases

|  | Fair die (non-example) | Rare refund | Lamp on wall | Sticky sensor |
| --- | --- | --- | --- | --- |
| Shape of source | Symmetric, bounded | Strongly skewed | Symmetric, heavy-tailed | Bell-shaped |
| Mean and variance | Both finite | Both finite | Neither exists | Both finite |
| Independent? | Yes | Yes | Yes | No |
| Mean of 30 looks normal? | Closely | No | No | No bell to trust when $r$ is high, since 30 readings span only a few runs |
| Does raising $n$ help? | Yes | Yes, slowly | No | Yes, but each row is worth less |

Two pairs deserve attention. The die and the lamp are **both symmetric**, yet only one behaves. The sensor has a perfectly **bell-shaped source**, yet its naive standard error is still wrong.

---

### Exit Check (Unassisted Production)

Answer on paper before opening each key.

> [!question] 1. Mechanism recall  
> Explain in your own words why averages of 30 refunds (1% chance of 100) do not form a bell, even though the central limit theorem applies to this source.

> [!check]- Answer & Why  
> About 74% of samples contain no refund, so their means pile up at exactly 0. The rest jump in steps of 3.33 to one side only. The theorem describes what happens as $n$ grows. It does not promise that $n=30$ is enough. Here a sample of 30 expects only 0.3 rare values.

> [!question] 2. Discrimination  
> Name the main problem in each.  
> (a) A log records one room's temperature every second for an hour.  
> (b) Independent insurance claims are mostly small, very rarely huge, with a fixed maximum. You average 50.  
> (c) Independent draws come from the lamp-and-wall source. You average a million.

> [!check]- Answer & Why  
> (a) **Dependence:** neighbouring seconds are nearly the same, so $n_{\text{eff}}$ is far below 3,600.  
> (b) **Slow convergence from skew:** the maximum guarantees finite variance, but 50 draws may contain no huge claim.  
> (c) **No mean:** the average is as spread out as a single draw.

> [!question] 3. Novel transfer  
> A logger records 3,600 readings in an hour, one per second. It behaves like the sticky model with $r=0.95$ and $\sigma = 1$.  
> (a) Find $n_{\text{eff}}$ and the actual SE.  
> (b) An engineer logs ten times per second instead, giving 36,000 readings with $r \approx 0.9949$ per step. Does precision improve much?

> [!check]- Answer & Why  
> (a) $n_{\text{eff}} \approx 3600 \times 0.05/1.95 \approx 92$. SE $\approx 1/\sqrt{92} \approx 0.10$, not the naive $1/60 \approx 0.017$.  
> (b) $n_{\text{eff}} \approx 36000 \times 0.0051/1.9949 \approx 92$. There is essentially **no gain**. Faster logging slices the same hour of behaviour more finely. A longer recording would add fresh information.

> [!question] 4. Spiral link (ch01.it06 and ch01.it07)  
> The $\sigma/\sqrt{n}$ rule came from "variances add for independent draws". Which step fails for the copied-survey rows? And why does the lamp source fail both that rule and the central limit theorem?

> [!check]- Answer & Why  
> For copied rows, the draws are not independent, so the variance of their total is not the sum of the separate variances. Copies move together and make it larger.  
> The lamp source has no finite variance (it does not even have a mean), so there is no $\sigma$ to put into $\sigma/\sqrt{n}$, and the theorem's condition is not met, even with perfect independence.

---

### Retention Anchors

**Primitives**

- **Slow convergence:** a finite variance brings the bell eventually, not at any particular $n$.
- **No mean:** there is no balance point for averages to settle on.
- **Effective sample size:** $n_{\text{eff}} = \sigma^2/\text{SE}_{\text{actual}}^2$.

**Causal edges**

- Rarer important values → fewer of them per sample → larger $n$ needed.
- Tail shrinking like $1/t$ → huge draws keep arriving → Cauchy means never settle.
- Positive dependence → errors cancel poorly → larger SE → smaller $n_{\text{eff}}$.

**Refuted**

- ✗ "Enough data makes any average normal." Check that the conditions hold, then ask how much is enough.
- ✗ "More rows always means proportionally more information." Ask how the rows depend on each other.

**One habit:** before using $\sigma/\sqrt{n}$ with a bell curve, ask three things: *How wild is the source? How lopsided? Are the readings independent?*
