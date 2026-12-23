## Cutting Noise: Blocking and Pairing

### Advance Organizer

**Where you are.** This is Chapter 5, Study Design (unit 39 of 59). You can already estimate how often a study will detect an effect. This unit shows how to raise that chance by arranging the same number of measurements more cleverly.

**Three refreshers**

- **Power by simulation:** *power* is the fraction of simulated studies that reject the null hypothesis when a real effect of a chosen size exists.
- **Sampled versus assigned:** random *sampling* supports generalizing to a population, while random *assignment* supports a cause-and-effect claim.
- **Paired t-test:** subtract within each pair, then run a one-sample t-test on the differences.

**The problem.** Suppose you compare two treatments, but the things you treat already differ a lot from one another. That background variation can bury a small treatment effect.

**Words used here**

| Word | Plain meaning |
| --- | --- |
| **Unit** | The thing that receives a treatment (a shoe, a plant, a person) |
| **Treatment** | What you deliberately change (sole material, fertilizer) |
| **Nuisance variation** | Differences in the outcome caused by things you are not studying |

> [!question] Entry Prediction  
> Two shoe sole materials, A and B, are tested on four runners. Each runner wears one of each, one per foot. Wear is in millimetres (mm).
>
| Runner | A | B |
| --- | --- | --- |
| Ana | 2.0 | 2.5 |
| Ben | 5.0 | 5.3 |
| Cai | 8.0 | 8.6 |
| Dee | 11.0 | 11.6 |
>
> Commit to answers before reading on.
>
> 1. If you treat these as two unrelated groups of four, will the evidence that B wears more look strong or weak? What if you compare within each runner?
> 2. Will pairing units always make a study better at detecting effects?

> [!check]- Answer & Why
>
> 1. **Weak as two groups, much stronger within runners.** Runners differ by up to 9 mm, which swamps a 0.5 mm gap between group means. Within each runner, B is higher every time, by 0.3 to 0.6 mm.
> 2. **No.** Pairing helps by subtracting away what partners have in common. If they have nothing in common, there is nothing to subtract, and you pay a small price for trying.

### Concrete-to-Abstract Model

#### The concrete picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 300" width="100%" style="max-width:520px" role="img">  
<title>Paired shoe wear (svg_diagram): large gaps between runners, small gaps within each runner</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<line x1="160" y1="220" x2="360" y2="210" />  
<line x1="160" y1="160" x2="360" y2="154" />  
<line x1="160" y1="100" x2="360" y2="88" />  
<line x1="160" y1="40" x2="360" y2="28" />  
<path d="M 80 40 L 70 40 L 70 220 L 80 220" />  
</g>  
<g fill="`#3b82c4`">  
<circle cx="160" cy="220" r="6" /><circle cx="160" cy="160" r="6" /><circle cx="160" cy="100" r="6" /><circle cx="160" cy="40" r="6" />  
</g>  
<g fill="`#d9772b`">  
<circle cx="360" cy="210" r="6" /><circle cx="360" cy="154" r="6" /><circle cx="360" cy="88" r="6" /><circle cx="360" cy="28" r="6" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="115" y="224">Ana</text><text x="115" y="164">Ben</text><text x="115" y="104">Cai</text><text x="115" y="44">Dee</text>  
<text x="375" y="214">+0.5</text><text x="375" y="158">+0.3</text><text x="375" y="92">+0.6</text><text x="375" y="32">+0.6</text>  
<text x="10" y="126">between</text><text x="10" y="142">runners:</text><text x="10" y="158">9 mm</text>  
<text x="135" y="260">Sole A</text><text x="335" y="260">Sole B</text>  
<text x="160" y="285">Higher dot = more wear</text>  
</g>  
</svg>

The height differences between lines are nuisance variation: how hard each person is on shoes. The *tilt* of each line is what you care about.

#### The structure underneath

Think of every measurement as built from pieces:

$$
\text{outcome} = \text{typical level} + s + u + (\text{treatment effect, if treated})
$$

- $s$ is the **shared part**, which both partners have (this runner's weight and running style).
- $u$ is the **own part**, which differs even between partners (this particular foot or shoe).

Subtract one partner from the other and $s$ cancels:

$$
d = B - A = \text{effect} + u_B - u_A
$$

Let $\sigma_s^2$ and $\sigma_u^2$ be the variances of the shared and own parts, and $n$ the number of pairs (or the number per group). Variances of independent pieces add, even when you subtract the pieces.

| Design | What makes the two sides differ by chance | Standard error of the estimated effect |
| --- | --- | --- |
| Two separate groups | Both $s$ and $u$ | $\sqrt{2(\sigma_s^2+\sigma_u^2)/n}$ |
| Pairs | Only $u$ | $\sqrt{2\sigma_u^2/n}$ |

**The invariant:** pairing removes from the noise whatever partners share, and only that.

#### The three ideas

1. **Blocking.** Before assigning treatments, sort units into groups (**blocks**) that are alike on a nuisance trait. Then assign treatments at random *inside each block*.
2. **Matched-pairs design.** A block of size two. The pair can be two similar units, or two parts or occasions of one unit. A coin decides which member gets which treatment.
3. **Analysis that mirrors the design.** Compare units the way you randomized them: inside blocks. Shuffle labels only where the randomization could have swapped them.

```mermaid
flowchart TD
    T["Trait known before treatment"] --> G["Group alike units into blocks"]
    G --> R["Randomize inside each block"]
    R --> M["Measure outcomes"]
    M --> C["Compare inside each block"]
    C --> E["Average the block differences"]
    R -. "same swaps allowed" .-> S["Shuffle labels inside blocks only"]
    S --> N["Null distribution for the average difference"]
    E --> N
```

Blocking handles the nuisance traits you can identify. Randomizing inside blocks protects against confounding from the ones you cannot.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: the four runners

**Step 1. Randomize within pairs.** Flip a coin for each runner to choose which foot gets sole A.  
*Why:* if A always went on the left foot, "sole" and "foot" would be confounded.

**Step 2. Take differences** $d = B - A$: $0.5,\ 0.3,\ 0.6,\ 0.6$, with mean $\bar d = 0.5$.  
*Why:* this cancels each runner's shared part.

**Step 3. Paired t-test.** The deviations are $0, -0.2, 0.1, 0.1$, so

$$
s_d^2 = \frac{0 + 0.04 + 0.01 + 0.01}{3} = 0.02,\qquad SE = \sqrt{\frac{0.02}{4}} \approx 0.0707
$$

$$
t = \frac{0.5}{0.0707} \approx 7.07,\quad \text{3 degrees of freedom},\quad p \approx 0.006
$$

The 95% interval is $0.5 \pm 3.182 \times 0.0707$, about **0.27 to 0.73 mm**. Whether that much extra wear matters is a practical question the p-value cannot answer.

**Step 4. Shuffle within pairs.** If the sole makes no difference to any foot, swapping the A and B labels on one runner changes nothing except the **sign** of that runner's $d$.

```python
import random
rng = random.Random(7)

# Design: one coin per runner
for name in ["Ana", "Ben", "Cai", "Dee"]:
    print(name, rng.choice(["A on left", "A on right"]))

# Analysis: redo the coins many times by flipping signs of d
d = [0.5, 0.3, 0.6, 0.6]
observed = sum(d) / len(d)
reps, hits = 10000, 0
for _ in range(reps):
    fake = [x * rng.choice([1, -1]) for x in d]
    if abs(sum(fake) / len(fake)) >= observed - 1e-9:  # allow rounding
        hits += 1
print("p =", (1 + hits) / (1 + reps))
```

With only 4 pairs you can list all $2^4 = 16$ sign patterns. Just two reach a mean at least as far from zero as 0.5: all plus and all minus. So the exact $p = 2/16 = 0.125$, and the simulation should land close to it.

**Step 5. Reconcile 0.006 with 0.125.** The same data give different answers because the methods rest on different things.

| Method | Leans on | Result |
| --- | --- | --- |
| Paired t | Differences behaving roughly like draws from a Normal curve | $p \approx 0.006$ |
| Within-pair shuffle | The coin flips you actually performed | $p = 0.125$ |
| Bootstrap of whole pairs (percentile) | Four pairs representing the population well | 95% interval about 0.38 to 0.60 |

Four values cannot check the Normal assumption. With 4 pairs, the two-sided shuffle can never go below 0.125. The bootstrap interval is narrower than the t interval because resampling so few values understates the uncertainty.

**Defensible report:** B wore more on all four runners, by 0.5 mm on average. The strength of the evidence depends heavily on a Normal assumption that this small study cannot verify. More pairs are needed.

#### Worked Example 2: when does pairing buy power?

Now simulate thousands of studies. `share` is the fraction of the total variance that partners have in common, $\sigma_s^2 / (\sigma_s^2+\sigma_u^2)$. Total spread stays fixed, so only the resemblance between partners changes.

```python
import random
from math import sqrt
from statistics import mean, variance

def make_data(n, share, effect, rng):
    sd_shared = sqrt(4 * share)          # total variance is 4
    sd_own = sqrt(4 * (1 - share))
    A, B = [], []
    for _ in range(n):
        shared = rng.gauss(0, sd_shared)
        A.append(10 + shared + rng.gauss(0, sd_own))
        B.append(10 + shared + rng.gauss(0, sd_own) + effect)
    return A, B

def paired_t(A, B):
    d = [b - a for a, b in zip(A, B)]
    return mean(d) / sqrt(variance(d) / len(d))

def two_group_t(A, B):                   # Welch t statistic
    se = sqrt(variance(A) / len(A) + variance(B) / len(B))
    return (mean(B) - mean(A)) / se

def reject_rate(test, cutoff, n, share, effect, reps=20000):
    rng = random.Random(1)               # fixed seed: reproducible
    hits = 0
    for _ in range(reps):
        A, B = make_data(n, share, effect, rng)
        if abs(test(A, B)) > cutoff:
            hits += 1
    return hits / reps

# two-sided 5% cutoffs from the t table: (paired df=n-1, two-group df near 2n-2)
CUT = {4: (3.182, 2.447), 10: (2.262, 2.101)}

# Two separate groups share nothing, so they always use share = 0
for n in (10, 4):
    cp, cu = CUT[n]
    print(f"--- n = {n} pairs (or {n} per group), true effect 1.5 ---")
    print("share   paired design   two separate groups")
    for share in (0.0, 0.5, 0.9):
        p = reject_rate(paired_t, cp, n, share, 1.5)
        u = reject_rate(two_group_t, cu, n, 0.0, 1.5)
        print(f"{share:4.1f}    {p:8.3f}        {u:8.3f}")

print("--- PAIRED data, NO true effect, n = 10, share 0.9 ---")
print("paired analysis rejects   :", reject_rate(paired_t, 2.262, 10, 0.9, 0.0))
print("two-group analysis rejects:", reject_rate(two_group_t, 2.101, 10, 0.9, 0.0))
print("--- PAIRED data, effect 1.5, n = 10, share 0.9 ---")
print("paired analysis rejects   :", reject_rate(paired_t, 2.262, 10, 0.9, 1.5))
print("two-group analysis rejects:", reject_rate(two_group_t, 2.101, 10, 0.9, 1.5))
```

Printed output:

```text
--- n = 10 pairs (or 10 per group), true effect 1.5 ---
share   paired design   two separate groups
 0.0       0.324           0.356
 0.5       0.560           0.356
 0.9       0.996           0.356
--- n = 4 pairs (or 4 per group), true effect 1.5 ---
share   paired design   two separate groups
 0.0       0.119           0.146
 0.5       0.186           0.146
 0.9       0.619           0.146
--- PAIRED data, NO true effect, n = 10, share 0.9 ---
paired analysis rejects   : 0.0494
two-group analysis rejects: 0.0
--- PAIRED data, effect 1.5, n = 10, share 0.9 ---
paired analysis rejects   : 0.9964
two-group analysis rejects: 0.25675
```

**Reading it**

- **Alike partners (0.9):** with 10 pairs, power goes from about 36% to nearly 100% with the same number of measurements.
- **Unalike partners (0.0):** pairing is slightly *worse*. The paired test has $n-1$ degrees of freedom instead of about $2n-2$, so its cutoff is higher.

#### Faded practice: blocks bigger than two

Twelve plants sit on three greenhouse benches with very different light. On each bench, 2 plants are chosen at random for fertilizer (T) and 2 are left as controls (C). Heights are in cm.

| Bench (block) | Control | Fertilizer | Mean T − mean C |
| --- | --- | --- | --- |
| Window | 30, 32 | 34, 36 | $35 - 31 = 4$ |
| Middle | 22, 23 | 25, 26 | $25.5 - 22.5 = 3$ |
| Back | 14, 16 | 20, 20 | **you** |

> [!question] Faded step
>
> 1. Finish the Back difference and average the three.
> 2. Each bench has 6 ways to pick which 2 of its 4 plants are labelled T. How many relabelings respect the design?
> 3. How many of them give an average difference at least as far from zero as the observed one? (Hint: within each bench, could any other labelling give a bigger difference?) State the exact p-value.

> [!check]- Answer & Why
>
> 1. $20 - 15 = 5$, and the average is $(4+3+5)/3 = 4$ cm.
> 2. $6 \times 6 \times 6 = 216$, because each bench is relabelled separately.
> 3. **Two.** On every bench the fertilized plants are already the two tallest, so only the observed labelling reaches $+4$. Its exact reverse reaches $-4$. So $p = 2/216 \approx 0.009$.
>
> **Why stay inside benches:** the experiment could never have put all six labels on the sunny side. If you shuffle all 12 plants freely anyway, 334 of 924 relabelings are as extreme, giving $p \approx 0.36$. That null distribution includes bench-to-bench light differences that the design had removed.

#### Misconception repair

**Misconception 1: "Pairing always increases power."**  
*Why it tempts:* the shoe example is dramatic.  
*Refutation:* at share 0.0, power fell from 0.356 to 0.324 (10 pairs) and from 0.146 to 0.119 (4 pairs). Pair on a trait only if you have good reason to think it predicts the outcome. If partners work *against* each other, such as two animals competing for one food bowl, their difference can be even noisier than for strangers.

**Misconception 2: "Paired data can be analyzed as two independent groups; it is just more cautious."**  
*Why it tempts:* both approaches give the same estimate, since the mean of the differences equals the difference of the means.  
*Refutation:* the *noise yardstick* is different. For the runners:

| Analysis | SE | t | p (formula) | p (exact shuffle) |
| --- | --- | --- | --- | --- |
| Two groups (wrong) | 2.77 | 0.18 | 0.86 | 54/70 ≈ 0.77 |
| Paired (matches design) | 0.071 | 7.07 | 0.006 | 2/16 = 0.125 |

In the simulation, the wrong analysis rejected a true null 0% of the time instead of about 5%, and its power fell from 99.6% to 25.7%. A test that does not have its advertised error rate is miscalibrated.

**Two p-value traps here**

- $p = 0.86$ does not show the soles wear equally. It is a failure to reject, produced by a very blunt comparison.
- $p = 0.006$ is not a 0.6% chance that the null is true. It describes how rarely data this extreme would arise *if* the null and the test's assumptions held.

The design decides the analysis before any p-value exists. Do not run both and keep the one you like.

#### Boundary conditions

| Situation | What to do or conclude |
| --- | --- |
| The trait used for pairing was affected by the treatment | Do not use it. Block only on things fixed before assignment. |
| Same person gets both treatments | Randomize the order. Order alone does not fix a first treatment that lingers into the second (**carryover**); leave a gap or use matched people. |
| Data were collected as two separate groups | Do not invent pairs afterwards based on outcomes. |
| Pairs were observed, with no random assignment | Pairing can cut noise, but other differences within pairs may still confound. |
| Units were not randomly sampled | The causal conclusion can hold for these units while generalizing remains unsupported. |

### Exit Check (Production & Transfer)

Answer from memory, in writing, before opening any key.

> [!question] 1. Explain the cause  
> Why does pairing buy a lot of power when partners are alike and little or none when they are not?

> [!check]- Answer & Why  
> Subtracting partners cancels the part they share, so the standard error depends only on their individual parts. A large shared part means much noise is removed, giving a smaller standard error and a larger test statistic for the same effect. With little shared, the standard error barely changes, while the paired test has fewer degrees of freedom and so a higher cutoff.

> [!question] 2. Produce the analysis  
> Five patients each try two sleep aids, A and B, in random order with a gap between. The extra minutes of sleep on B compared with A are $4, 6, -1, 5, 6$. Compute the paired t statistic (the 5% two-sided cutoff for 4 degrees of freedom is 2.776). Then find the exact within-pair shuffle p-value and say what you can conclude.

> [!check]- Answer & Why  
> Mean $= 4$. The deviations are $0, 2, -5, 1, 2$, so $s_d^2 = 34/4 = 8.5$. Then $SE = \sqrt{8.5/5} \approx 1.30$ and $t \approx 3.07$, which exceeds 2.776.
>
> There are $2^5 = 32$ sign patterns. A total of at least $+20$ occurs twice: all five magnitudes positive (22), or only the 1 negative (20). Two mirror patterns reach $-20$ or lower. So $p = 4/32 = 0.125$.
>
> The methods disagree at the 5% level. The t result relies on Normal-like differences, and the value $-1$ sitting apart from the others gives little reassurance with so few points. Report the 4-minute average and call the evidence limited. With 5 pairs, the smallest two-sided shuffle p-value possible is $2/32 \approx 0.063$.

> [!question] 3. Transfer to a new design  
> You want to know whether a new keyboard layout changes typing speed. Typists range from 25 to 100 words per minute. You can recruit 20. Describe what you would group, what you would randomize, and how you would analyze it.

> [!check]- Answer & Why  
> One good design: give each typist a typing test on a neutral task first, rank them, and pair neighbours (10 pairs). Flip a coin in each pair to decide who gets the new layout. Analyze the 10 within-pair differences with a paired t-test, and check it with a within-pair sign-flip shuffle and a plot of the differences.
>
> *Why:* typing skill is large nuisance variation that the pre-test can predict. Having each person use both layouts would remove even more of it, but learning one layout could affect performance on the other. Random order spreads that influence across both sequences but does not erase it.

> [!question] 4. Spot the flaw  
> A researcher randomly assigns 20 people to two groups without pairing. Afterwards she sorts each group's **outcomes** from low to high, pairs equal ranks, and runs a paired t-test. Why is this invalid?

> [!check]- Answer & Why  
> The pairs were built from the outcomes, so partners look alike *because she arranged them that way*. This artificially shrinks the spread of the differences and can make chance gaps look convincing. No coin ever swapped treatments within these pairs, so there is nothing for a within-pair shuffle to mirror. She should use the two-group analysis that matches her randomization.

### Retention Anchors

**Core primitives**

- **Block:** units alike on a pre-treatment trait, with treatments randomized inside.
- **Matched pair:** a block of two.
- **Mirrored analysis:** compare, shuffle and resample in a way that respects how the data were produced.

**Causal edges**

- Shared part cancels → smaller standard error → more power.
- Randomization within blocks → the allowed label swaps → the null distribution.
- Ignoring the pairing → wrong noise yardstick → wrong error rate and, when partners are alike, lost power.

**Boundary conditions**

- Little in common between partners means little or no gain.
- Pairs are fixed before outcomes exist.
- Pairing reduces noise; random assignment is what supports the causal claim.
- With very few pairs, a small formula p-value may rest mostly on assumptions.

**One line to keep:** *block on what you can, randomize the rest, and analyze the way you randomized.*
