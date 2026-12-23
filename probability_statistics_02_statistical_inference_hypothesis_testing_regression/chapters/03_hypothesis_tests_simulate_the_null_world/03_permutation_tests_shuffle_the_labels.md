## Permutation Tests: Shuffle the Labels

### Advance Organizer

**Goal.** You will write a two-group shuffle test yourself, report its p-value, and say when the answer can mislead you.

**Two refreshers.**

- A **p-value** is the share of results in the null world that are at least as extreme as the one you observed, in the direction(s) your alternative names.
- A **random seed** fixes the sequence of pseudo-random draws, so a simulation can be replayed exactly.

**When this procedure applies.** You have two groups and one number for each person or object, and you ask: *could a gap this big appear if the group labels meant nothing?*

**The running example.** 16 students were **randomly assigned** (chance alone decided who went where) to study with flashcards or by rereading. These are their quiz scores.

| Group | Scores | Mean |
| --- | --- | --- |
| Flashcards | 78, 85, 69, 91, 83, 74, 88, 80 | 81.000 |
| Rereading | 72, 70, 81, 65, 77, 68, 75, 73 | 72.625 |

The observed gap (flashcards minus rereading) is **8.375 points**.

> [!question] Entry Prediction  
> To get a p-value, a classmate *bootstraps* each group 10,000 times (resamples its own scores with replacement) and counts the share of resampled gaps that are at least 8.375. Will that share be near 0.02, near 0.05, or near 0.50? Write one sentence explaining why.

> [!check]- Answer & Why  
> **Near 0.50** (the run shown later gives 0.52). The bootstrap rebuilds each group from its own scores, so its gaps scatter around the gap you already observed. About half land above it, however large or small it is. A p-value needs a pile of gaps from a world where the **null hypothesis is true**, and the bootstrap did not build that world.

---

### Conceptual Why + Worked Example

#### Step 0: See the whole idea with six students

Suppose a smaller study had a new method scoring **12, 15, 17** and an old method scoring **8, 9, 14**. The gap in means is $44/3 - 31/3 = 13/3 \approx 4.33$.

- **Null hypothesis $H_0$:** the method makes no difference to anyone. Each student would have scored the same in either group.
- **Alternative $H_1$:** the method does make a difference, in either direction (two-sided).

If $H_0$ is true, the six scores were going to be 8, 9, 12, 14, 15, 17 no matter what. The only thing chance decided was which three got the "new" label.

That is **exchangeability under the null**: if $H_0$ is true, you can swap labels among students, in any way the study could have assigned them, and each labeling is just as likely as the real one.

There are exactly 20 ways to choose which three scores get the "new" label. Here are the top of the list:

| "New" gets | "Old" gets | Gap |
| --- | --- | --- |
| 17, 15, 14 | 12, 9, 8 | 5.67 |
| **17, 15, 12** (what happened) | **14, 9, 8** | **4.33** |
| 17, 14, 12 | 15, 9, 8 | 3.67 |

Only **2** of the 20 labelings give a gap of 4.33 or more. Swapping the two groups in those rows gives 2 more gaps of $-4.33$ or lower. The two-sided p-value is $4/20 = 0.20$.

No bell curve or formula for the scores was needed. You listed what else could have happened and counted.

#### Step 1: Too many labelings? Shuffle

With 8 students per group there are 12,870 labelings. Instead of listing them all, draw many at random. **Label shuffling** means pooling all the values into one list, putting the list in random order, calling the first 8 "flashcards" and the rest "rereading", and recomputing the gap. Each value is used exactly once, so this is drawing **without replacement**.

```mermaid
flowchart TD
    A["Assume H0: the labels changed nothing"] --> B["Pool all 16 scores"]
    B --> C["Shuffle the pooled list"]
    C --> D["First 8 = fake flashcards, last 8 = fake rereading"]
    D --> E["Compute the fake gap"]
    E --> F{"At least as extreme as 8.375?"}
    F -->|yes| G["Add 1 to extreme"]
    F -->|no| H["Leave count unchanged"]
    G --> I{"More shuffles to do?"}
    H --> I
    I -->|yes| C
    I -->|no| J["p = (extreme + 1) / (shuffles + 1)"]
```

#### Step 2: Why add one?

The **add-one Monte Carlo p-value** is

$$
p = \frac{\text{extreme} + 1}{\text{shuffles} + 1}
$$

The two "+1"s stand for **the real labeling**. Under $H_0$ it is one more possible labeling, and it is certainly at least as extreme as itself.

Picture just 19 shuffles. If $H_0$ is true, you have 20 gaps from the same source: 1 real and 19 shuffled. The real one has at most a 1 in 20 chance of being strictly the most extreme of the lot. So when it beats all 19, the honest report is $p = 1/20 = 0.05$.

The shortcut $\text{extreme}/\text{shuffles}$ would report $0/19 = 0$, which claims that such a gap is impossible under $H_0$. It is not, because you only looked at 19 labelings.

(When you list **every** labeling, as in Step 0, the real one is already on the list, so you add nothing.)

#### Step 3: The complete procedure in code

`pooled[:8]` means "the first 8 items" and `pooled[8:]` means "everything after the first 8".

```python
import random

def mean(xs):
    return sum(xs) / len(xs)

def shuffle_test(a, b, shuffles=10_000, seed=1):
    rng = random.Random(seed)              # seeded, so the run can be replayed
    observed = mean(a) - mean(b)           # compute once, from the REAL labels
    pooled = a + b                         # new list; a and b stay unchanged
    extreme = 0
    for _ in range(shuffles):
        rng.shuffle(pooled)                # random reorder = re-deal the labels
        fake_a = pooled[:len(a)]           # same group sizes as the real study
        fake_b = pooled[len(a):]
        fake = mean(fake_a) - mean(fake_b) # same statistic, same subtraction order
        if abs(fake) >= abs(observed) - 1e-9:   # two-sided; ties count
            extreme += 1
    p = (extreme + 1) / (shuffles + 1)
    return observed, extreme, p

flash  = [78, 85, 69, 91, 83, 74, 88, 80]
reread = [72, 70, 81, 65, 77, 68, 75, 73]
print(shuffle_test(flash, reread))
```

Output (rounded):

```
(8.375, 238, 0.0239)
```

The `- 1e-9` is a tiny allowance. Computers store decimals with slight rounding, and without it a true tie could be missed.

**Interpretation.** $p = 239/10001 \approx 0.024$. *If the method made no difference to anyone*, only about 2.4% of random assignments would give a gap at least this large in either direction. With $\alpha = 0.05$ chosen beforehand, $p \le \alpha$. Because students were randomly assigned, this is evidence that the study method affected scores.

It is **not** a 2.4% chance that $H_0$ is true. The whole calculation *assumed* $H_0$.

**How much does the shuffling itself wobble?** Listing all 12,870 labelings gives $290/12870 \approx 0.0225$. A shuffle estimate is a proportion, so its Monte Carlo standard error is about $\sqrt{0.0225 \times 0.9775 / 10000} \approx 0.0015$. Seeds 1 to 4 give 0.0239, 0.0234, 0.0238 and 0.0243, all close to the full count.

#### Step 4: Shuffling and bootstrapping answer different questions

Here is your classmate's bootstrap from the Entry Prediction, run on the same scores:

```python
rng = random.Random(1)
boot = []
for _ in range(10_000):
    fake_flash  = rng.choices(flash, k=8)    # WITH replacement, own group only
    fake_reread = rng.choices(reread, k=8)
    boot.append(mean(fake_flash) - mean(fake_reread))
```

The bootstrap gaps average about 8.47, and the 95% percentile interval runs from about 2.9 to 14.0.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 265" role="img" style="max-width:100%;height:auto">  
<title>(svg_diagram) Shuffled gaps pile up around 0; bootstrap gaps pile up around the observed 8.375</title>  
<g fill="`#2f6fbd`" fill-opacity="0.6"><rect x="111.1" y="217.9" width="22.7" height="2.1" /><rect x="134.7" y="214.4" width="22.7" height="5.6" /><rect x="158.4" y="203.5" width="22.7" height="16.5" /><rect x="182.1" y="183.9" width="22.7" height="36.1" /><rect x="205.8" y="158.8" width="22.7" height="61.2" /><rect x="229.5" y="125.6" width="22.7" height="94.4" /><rect x="253.2" y="102.5" width="22.7" height="117.5" /><rect x="276.8" y="87.7" width="22.7" height="132.3" /><rect x="300.5" y="94.5" width="22.7" height="125.5" /><rect x="324.2" y="112" width="22.7" height="108" /><rect x="347.9" y="145.8" width="22.7" height="74.2" /><rect x="371.6" y="175.2" width="22.7" height="44.8" /><rect x="395.3" y="196" width="22.7" height="24" /><rect x="418.9" y="211.4" width="22.7" height="8.6" /><rect x="442.6" y="217.5" width="22.7" height="2.5" /></g>  
<g fill="`#d9822b`" fill-opacity="0.6"><rect x="276.8" y="217.9" width="22.7" height="2.1" /><rect x="300.5" y="212" width="22.7" height="8" /><rect x="324.2" y="195.8" width="22.7" height="24.2" /><rect x="347.9" y="158" width="22.7" height="62" /><rect x="371.6" y="107" width="22.7" height="113" /><rect x="395.3" y="65.5" width="22.7" height="154.5" /><rect x="418.9" y="50" width="22.7" height="170" /><rect x="442.6" y="72.2" width="22.7" height="147.8" /><rect x="466.3" y="120.7" width="22.7" height="99.3" /><rect x="490" y="169.9" width="22.7" height="50.1" /><rect x="513.7" y="202.6" width="22.7" height="17.4" /><rect x="537.4" y="215.8" width="22.7" height="4.2" /></g>  
<g stroke="currentColor" fill="none"><line x1="40" y1="220" x2="640" y2="220" /><line x1="424.9" y1="35" x2="424.9" y2="220" stroke-width="2" /><line x1="160.4" y1="35" x2="160.4" y2="220" stroke-dasharray="5 4" /></g>  
<g fill="currentColor" font-size="13" text-anchor="middle" font-family="sans-serif"><text x="292.6" y="238">0</text><text x="424.9" y="238">8.375</text><text x="160.4" y="238">-8.375</text><text x="424.9" y="28">observed</text><text x="160.4" y="28">mirror image</text><text x="230" y="80" fill="`#2f6fbd`">shuffle (blue)</text><text x="535" y="80" fill="`#d9822b`">bootstrap (orange)</text><text x="340" y="258">gap in mean score</text></g>  
</svg>

|  | Shuffle (permutation) test | Bootstrap |
| --- | --- | --- |
| Question | Could meaningless labels make this gap? | How much would my estimate vary from sample to sample? |
| Draws from | Both groups pooled | Each group separately |
| Replacement | Without | With |
| Pile centered near | 0 | The observed gap |
| Output | p-value | Standard error, interval |

**Compared with formulas.** A formula-based method such as the Wald interval leans on a bell-curve approximation. The shuffle test builds its null distribution from your own values and needs no curve. It still has an assumption, covered below.

---

### Faded Example

A gardener randomly assigns 14 pots: 7 get a new fertilizer and 7 get the old one. **Before** seeing any heights, she sets $H_1$: the new fertilizer gives *taller* plants (one-sided).

> [!question] Fill blanks (1) to (4), then interpret
>
> 
>
```python
new = [23, 27, 31, 26, 29, 33, 28]    # heights in cm, mean 28.14
old = [22, 25, 21, 28, 24, 26, 20]    # mean 23.71

rng = random.Random(7)
observed = mean(new) - mean(old)
pooled = ______(1)______
extreme = 0
for _ in range(1999):
    rng.shuffle(pooled)
    fake = mean(pooled[:7]) - mean(______(2)______)
    if ______(3)______:
        extreme += 1
p = ______(4)______
```
>
> The run ends with `extreme = 34`. What is $p$, and what does it say in one sentence?

> [!check]- Answer & Why
>
> 1. `new + old`. Under $H_0$ all 14 heights come from one pool in which the labels are arbitrary.
> 2. `pooled[7:]`. The other 7 form the fake "old" group, so every pot is used exactly once.
> 3. `fake >= observed - 1e-9`. There is **no `abs`**, because $H_1$ named one direction in advance.
> 4. `(extreme + 1) / (1999 + 1)`, which is $35/2000 = 0.0175$.
>
> **In words:** if the fertilizer made no difference to any pot, about 1.75% of random assignments would favor the new group by 4.43 cm or more.

---

### Boundary Conditions & Failure Modes

#### "A permutation test has no assumptions" is false

Its assumption is exchangeability: **your shuffles must be labelings that could really have happened, and equally plausibly under $H_0$.**

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Whole classrooms (clusters) were assigned | Shuffling students invents assignments that could not happen | Shuffle the labels of whole classrooms |
| Assignment was done separately within each day (each day is a **block**) | Shuffling across days mixes day-to-day differences into the null | Shuffle only within each day |
| Values drift or depend on their neighbors over time | Shuffling destroys that dependence | Do not shuffle single values as if independent |
| People chose their own group | Nothing guarantees exchangeability, and other differences may explain the gap | Do not claim cause from a small p |

#### Unequal spreads with unequal group sizes

Suppose your question is only about **means**. In each simulated study below, both groups have the *same true mean*, so every $p \le 0.05$ is a false alarm. Each row uses 10,000 simulated studies, normal-curve data, and 999 shuffles per study.

| Group A: size, SD | Group B: size, SD | False-alarm rate |
| --- | --- | --- |
| 5, SD 1 | 20, SD 1 | 0.050 |
| **5, SD 5** | 20, SD 1 | **0.336** |
| 5, SD 1 | 20, SD 5 | 0.001 |
| 20, SD 5 | 20, SD 1 | 0.059 |
| 5, SD 5 | 5, SD 1 | 0.077 |

**Why row 2 fails.** In real repeats, the small group is always the noisy one. Variances add for independent draws, so the real gap has SD $\sqrt{25/5 + 1/20} \approx 2.25$. Shuffling spreads the noisy values across both groups, mostly into the big one, and the shuffled gaps have a typical SD of only about 1.2. The null pile is too narrow, so ordinary gaps look rare.

The test is valid for the claim "both groups come from the **same distribution**", which is false here because the spreads differ. A small p cannot tell you that the **means** differ. Equal group sizes reduce the problem but do not guarantee the 5% rate, especially when groups are small.

#### Other traps

- **Tiny samples.** With 3 per group and a two-sided difference in means, the smallest possible p is $2/20 = 0.10$. More shuffles cannot help.
- **Seed shopping.** Choose the seed and number of shuffles beforehand. If p sits close to $\alpha$, say so and use many more shuffles. Do not try seeds until you like the answer.
- **Multiple testing.** Run 20 independent comparisons where nothing is going on, each with a 5% false-alarm chance, and the chance of at least one $p \le 0.05$ is $1 - 0.95^{20} \approx 0.64$. Trying mean, median and maximum on the same data and reporting the best one is the same trap in a smaller form. Fix your statistic and direction first, and report everything you tried.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] 1. By hand  
> Five plots were randomly assigned. Treatment (2 plots): **9, 11**. Control (3 plots): **2, 4, 5**. Find the exact **two-sided** p-value for the difference in means.

> [!check]- Answer & Why  
> Observed gap: $10 - 11/3 \approx 6.33$. There are 10 ways to choose the 2 treated plots. Only the real one (9 and 11) reaches a gap of size 6.33, so $p = 1/10 = 0.10$.
>
> The most extreme opposite labeling (treat 2 and 4) gives $3 - 25/3 \approx -5.33$, which is smaller in size. With unequal group sizes, do not assume that two-sided means "double the one-sided count". You also add no +1, because the full list already contains the real labeling.

> [!question] 2. Write it from a blank page  
> Write a function for a **two-sided** shuffle test of the difference in **medians** (you may use `from statistics import median`). Then give the p-value if 4,999 shuffles produce `extreme = 0`.

> [!check]- Answer & Why
>
> 
>
```python
import random
from statistics import median

def median_shuffle_test(a, b, shuffles, seed):
    rng = random.Random(seed)
    observed = median(a) - median(b)
    pooled = a + b
    extreme = 0
    for _ in range(shuffles):
        rng.shuffle(pooled)
        fake = median(pooled[:len(a)]) - median(pooled[len(a):])
        if abs(fake) >= abs(observed) - 1e-9:
            extreme += 1
    return (extreme + 1) / (shuffles + 1)
```
>
> $p = 1/5000 = 0.0002$, not 0. Only the statistic changed. The logic of pooling, shuffling, recomputing and counting stays the same. Check that your observed and fake gaps use the same statistic and subtraction order.

> [!question] 3. Transfer: a new design  
> A school randomly picks 3 of 6 classrooms for a new reading program. Each room has 25 students. An analyst shuffles the program labels across all 150 students and reports $p = 0.001$. What is wrong, what should be shuffled, and what is the smallest two-sided p this design can give for a difference in means?

> [!check]- Answer & Why  
> Chance assigned **classrooms**, not students. Classmates share a teacher and a room, so shuffling students creates labelings that could never have occurred. The reported p cannot be trusted.
>
> Compute one mean score per room and shuffle the labels of those 6 means. There are only 20 labelings, and with 3 rooms per group each gap has a mirror image, so the smallest two-sided p is $2/20 = 0.10$. This design can never reach $p \le 0.05$ two-sided with this test. It needs more classrooms, and more students per room would not change that limit.

> [!question] 4. Transfer: what can be claimed?  
> Delivery times are compared for 6 orders from a new courier (very erratic) and 60 from the old one (steady). Customers chose their courier. A shuffle test on the difference in means gives $p = 0.02$. A manager says, "There is only a 2% chance the couriers have the same average, and the new one causes the gap." Name every error.

> [!check]- Answer & Why
>
> - **Wrong meaning of p.** It is computed assuming the null, so it is not the probability that the null is true.
> - **Means are not isolated.** A small, noisy group beside a large, steady one is the setting where false alarms about means can be far above 5%. The spread difference alone could produce a small p.
> - **No cause.** Customers chose their courier, so distance, order type or timing could differ between the groups. Exchangeability itself is doubtful.

---

### Retention Anchors

**Decision trigger.** "Could the labels alone explain this gap?" → **shuffle**. "How uncertain is my estimate?" → **bootstrap**.

**The five moves.** Fix the statistic and direction → compute it on the real labels → shuffle as the design assigned → count results at least as extreme → report $(\text{extreme}+1)/(\text{shuffles}+1)$.

**Invariants.**

- Group sizes are the same in every shuffle.
- Every value is used exactly once per shuffle.
- A random-shuffle p-value computed this way is never 0.

**Error traps.**

| Trap | Correction |
| --- | --- |
| Resampling with replacement to get this p-value | A shuffle reorders; it does not repeat values |
| Using `abs` in a one-sided test | Match the comparison to $H_1$ |
| Shuffling individuals when groups were assigned | Shuffle whatever chance actually assigned |
| "No formula, so no assumptions" | Exchangeability is the assumption |
| "p = 0.02 means the means differ" | Check for unequal spreads and group sizes first |
