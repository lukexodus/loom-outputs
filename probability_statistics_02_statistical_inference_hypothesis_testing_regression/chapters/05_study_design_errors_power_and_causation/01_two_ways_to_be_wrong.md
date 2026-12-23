## Two Ways to Be Wrong

### Advance Organizer

**Where you are.** You can already compute a p-value and compare it with a significance level α. *Refresher:* a p-value is the proportion of results in a no-effect world that are at least as extreme as yours.

**The new problem.** A p-value describes one dataset. A **decision rule** is an instruction fixed before the data arrive, such as "declare that the treatment works if p ≤ 0.05". A rule can be used again and again, so you can ask how often it gets the answer wrong.

```mermaid
flowchart LR
    A["p-value: one dataset<br/>in a no-effect world"] --> B["Decision rule<br/>fixed in advance"]
    B --> C["Run it in a<br/>no-effect world"]
    B --> D["Run it in a<br/>real-effect world"]
    C --> E["Count false alarms"]
    D --> F["Count misses"]
```

This opens the study design chapter. Before collecting data, you want to know what mistakes your plan is likely to make.

### The scenario and your prediction

A nursery's seeds germinate (sprout) 50% of the time. A supplier says that soaking them first raises that rate. You will plant 20 soaked seeds and use this rule: **declare "the soak works" if 15 or more germinate.**

> [!question] Entry Prediction  
> Imagine 1,000 separate 20-seed studies in each of two worlds. Write down two guesses.
>
> 1. The soak does **nothing** (rate stays 0.5). In how many studies does the rule wrongly declare that it works?
> 2. The soak **really works** (rate becomes 0.7). In how many studies does the rule fail to declare it?

> [!check]- Answer & Why  
> About **21** in the first world and about **584** in the second. The rule rarely raises a false alarm, but it misses this real and sizeable improvement more often than it catches it. A strict rule protects against one mistake and says nothing, by itself, about the other.

### Intuition to Formalism (Concreteness Fading)

#### Worked example: build the rule, then test the rule

**Step 1: State the hypotheses.** The null hypothesis $H_0$ is "the germination rate is 0.5". The alternative is "the rate is above 0.5".

**Step 2: Fix the cutoff.** In the no-effect world the germination count is binomial with $n=20$ and $p=0.5$. We want a p-value of at most $\alpha = 0.05$.

- Seeing 14 or more has probability 0.058, which is above 0.05.
- Seeing 15 or more has probability 0.021, which is below 0.05.

So "p ≤ 0.05" means the same as "15 or more". We fix this before planting so the result cannot influence the rule.

**Step 3: Choose worlds where you know the truth.** In a real study you don't know whether the soak works, so you can't tell whether a verdict is wrong. In a simulation you set the truth yourself. We run one world with rate 0.5 and one with rate 0.7.

**Step 4: Trace the first ten studies in each world.** Each number is how many of 20 seeds germinated. An asterisk means the rule declared "works".

| World | Ten simulated studies | Wrong verdicts |
| --- | --- | --- |
| No effect (0.5) | 11, 15*, 7, 9, 5, 9, 14, 11, 10, 10 | 1 false alarm |
| Real effect (0.7) | 13, 14, 9, 14, 12, 16*, 12, 16*, 17*, 15* | 6 misses |

Notice that a declaration is wrong in the first row, while a *non*-declaration is wrong in the second.

#### Step 5: Repeat many times

Ten studies give rough proportions, so run 100,000 in each world.

```python
import random

def run_world(true_p, cutoff, repeats, seed):
    rng = random.Random(seed)
    rejections = 0
    for r in range(repeats):
        germinated = 0
        for s in range(20):
            if rng.random() < true_p:
                germinated += 1
        if germinated >= cutoff:
            rejections += 1
    return rejections / repeats

print("no-effect world, rejection rate:", run_world(0.5, 15, 100000, 1))
print("real-effect world, rejection rate:", run_world(0.7, 15, 100000, 2))
```

```text
no-effect world, rejection rate: 0.02062
real-effect world, rejection rate: 0.41507
```

"Rejection" means rejecting $H_0$, which here is declaring "works". In the first world that rate *is* the false alarm rate. In the second, the miss rate is what is left over: $1 - 0.415 = 0.585$.

The exact binomial formula gives 0.0207 and 0.5836. The small differences are Monte Carlo error, the wobble from using a finite number of repeats.

#### The same thing as a picture

Bar height is the probability of each germination count. One dashed line, the cutoff, cuts through both worlds.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 380" width="100%" font-family="sans-serif" font-size="12" fill="#222">  
<title>One cutoff, two worlds (svg_diagram)</title>  
<rect width="560" height="380" fill="`#ffffff`" />  
<text x="280" y="18" text-anchor="middle" font-size="14" font-weight="bold">One cutoff, two worlds (svg_diagram)</text>  
<text x="40" y="50" font-weight="bold">No-effect world (true rate 0.5)</text>  
<g fill="`#b0bec5`"><rect x="40" y="169.4" width="22" height="0.6" /><rect x="68" y="167.5" width="22" height="2.5" /><rect x="96" y="162" width="22" height="8" /><rect x="124" y="150" width="22" height="20" /><rect x="152" y="130.1" width="22" height="39.9" /><rect x="180" y="105.1" width="22" height="64.9" /><rect x="208" y="83.5" width="22" height="86.5" /><rect x="236" y="74.9" width="22" height="95.1" /><rect x="264" y="83.5" width="22" height="86.5" /><rect x="292" y="105.1" width="22" height="64.9" /><rect x="320" y="130.1" width="22" height="39.9" /><rect x="348" y="150" width="22" height="20" /></g>  
<g fill="`#c62828`"><rect x="376" y="162" width="22" height="8" /><rect x="404" y="167.5" width="22" height="2.5" /><rect x="432" y="169.4" width="22" height="0.6" /></g>  
<line x1="38" y1="170" x2="540" y2="170" stroke="#222" />  
<g text-anchor="middle"><text x="51" y="184">3</text><text x="79" y="184">4</text><text x="107" y="184">5</text><text x="135" y="184">6</text><text x="163" y="184">7</text><text x="191" y="184">8</text><text x="219" y="184">9</text><text x="247" y="184">10</text><text x="275" y="184">11</text><text x="303" y="184">12</text><text x="331" y="184">13</text><text x="359" y="184">14</text><text x="387" y="184">15</text><text x="415" y="184">16</text><text x="443" y="184">17</text><text x="471" y="184">18</text><text x="499" y="184">19</text><text x="527" y="184">20</text></g>  
<text x="40" y="210" font-weight="bold">Real-effect world (true rate 0.7)</text>  
<g fill="`#ef8f00`"><rect x="152" y="329.5" width="22" height="0.5" /><rect x="180" y="327.9" width="22" height="2.1" /><rect x="208" y="323.5" width="22" height="6.5" /><rect x="236" y="313.4" width="22" height="16.6" /><rect x="264" y="294.7" width="22" height="35.3" /><rect x="292" y="268.2" width="22" height="61.8" /><rect x="320" y="241.3" width="22" height="88.7" /><rect x="348" y="226.5" width="22" height="103.5" /></g>  
<g fill="`#2e7d32`"><rect x="376" y="233.4" width="22" height="96.6" /><rect x="404" y="259.6" width="22" height="70.4" /><rect x="432" y="291.3" width="22" height="38.7" /><rect x="460" y="315" width="22" height="15" /><rect x="488" y="326.3" width="22" height="3.7" /><rect x="516" y="329.6" width="22" height="0.4" /></g>  
<line x1="38" y1="330" x2="540" y2="330" stroke="#222" />  
<g text-anchor="middle"><text x="51" y="344">3</text><text x="79" y="344">4</text><text x="107" y="344">5</text><text x="135" y="344">6</text><text x="163" y="344">7</text><text x="191" y="344">8</text><text x="219" y="344">9</text><text x="247" y="344">10</text><text x="275" y="344">11</text><text x="303" y="344">12</text><text x="331" y="344">13</text><text x="359" y="344">14</text><text x="387" y="344">15</text><text x="415" y="344">16</text><text x="443" y="344">17</text><text x="471" y="344">18</text><text x="499" y="344">19</text><text x="527" y="344">20</text></g>  
<line x1="373" y1="40" x2="373" y2="348" stroke="#222" stroke-width="2" stroke-dasharray="5 4" />  
<text x="381" y="78" fill="`#c62828`">false alarms: 0.021</text>  
<text x="40" y="238" fill="`#8a5000`">misses (orange): 0.584</text>  
<text x="443" y="238" fill="`#2e7d32`">catches (green)</text>  
<text x="280" y="370" text-anchor="middle">seeds germinated out of 20 (declare "works" right of the dashed line)</text>  
</svg>

#### The general rule

| Which world is true | Rule declares an effect | Rule does not declare |
| --- | --- | --- |
| No effect ($H_0$ true) | **Type I error** (false alarm): 0.021 | Correct: 0.979 |
| Real effect (rate 0.7) | Correct: 0.416 | **Type II error** (miss): 0.584 |

Each **row** adds to 1 because each row is its own world. The columns do not add to anything meaningful.

- A **Type I error** is rejecting $H_0$ when $H_0$ is true.
- A **Type II error** is failing to reject $H_0$ when a real effect exists.
- A **long-run error rate of a rule** is the proportion of repeated studies, in one stated world, where the rule makes that error.

$$
\text{Type I rate} = P(\text{reject} \mid \text{no-effect world})
$$

$$
\text{Type II rate} = P(\text{fail to reject} \mid \text{a stated real-effect world})
$$

The Type II rate is often written $\beta$. An **error** happens or doesn't happen in one study. A **rate** belongs to the rule across many studies.

#### Faded example: your turn

> [!question] Make the rule stricter  
> Change the cutoff to **16 or more**. A count of exactly 15 has probability 0.015 in the no-effect world and 0.179 in the 0.7 world.
>
> 1. Recount the errors in the ten-study trace.
> 2. Compute both new long-run error rates.

> [!check]- Answer & Why  
> **Trace:** 0 false alarms (the 15 no longer counts) and 7 misses (the real-world 15 no longer counts).
>
> **Long run:** a count of 15 moves from "declare" to "don't declare" in *both* worlds.
>
> - Type I rate: $0.021 - 0.015 = 0.006$
> - Type II rate: $0.584 + 0.179 = 0.763$
>
> Removing 15 prevents some false alarms and also throws away many correct detections.

### First-Principles Mechanism & Misconceptions

#### Why the two errors pull against each other

The rule sees only the count. It cannot see which world produced it, and both worlds can produce a 14. Whatever you decide to do with a 14, you do it in both worlds.

| Cutoff | Type I rate (world 0.5) | Type II rate (world 0.7) |
| --- | --- | --- |
| 13 or more | 0.132 | 0.228 |
| 14 or more | 0.058 | 0.392 |
| 15 or more | 0.021 | 0.584 |
| 16 or more | 0.006 | 0.763 |

The miss rate also depends on **how large the real effect is**. With cutoff 15, it is 0.874 if the true rate is 0.6, and 0.011 if the true rate is 0.9. There is no single miss rate for a rule until you name the real-effect world.

#### Misconception 1: "A lower α means fewer mistakes of both kinds"

> [!question] Predict  
> A colleague says, "Let's be really careful and use α = 0.001." With 20 seeds this moves the cutoff to 18. What happens to the miss rate in the 0.7 world?

> [!check]- Answer & Why  
> **Refute:** it rises from 0.584 to about **0.965**. The rule now almost never detects this real effect.
>
> **Repair:** with $n$ fixed, lowering α moves the cutoff farther into the tail. That reduces false alarms and increases misses (with counts, a tiny change in α may leave the cutoff, and both rates, unchanged). "Careful" has to say *careful about which mistake*. Reducing both requires changing something else, such as collecting more informative data.

#### Misconception 2: "α is the chance that this significant result is wrong"

> [!question] Predict  
> Two labs both use the 15-seed rule. Every soak Lab A tests does nothing. Every soak Lab B tests raises the rate to 0.7. Each lab announces "this one works". What is the chance that each announcement is wrong?

> [!check]- Answer & Why  
> **Refute:** Lab A's announcement is **certainly wrong**. Lab B's is **certainly right**. Both used α = 0.05 and the same cutoff, so α cannot be the chance that an announced result is wrong.
>
> **Repair:** the condition has been flipped.
>
> - The Type I rate is $P(\text{declare} \mid \text{no effect})$. You *assume* no effect and ask what the rule does.
> - The colleague wants $P(\text{no effect} \mid \text{declared})$. You start from a declaration and ask which world you are in.
>
> The simulation above cannot answer the second question, because you choose the world before any data are generated. A p-value of 0.021 is not that chance either.

#### Boundary conditions: when α stops protecting you

α limits the Type I rate **only if the null model is right and you follow the procedure you calibrated**. In each case below, the soak does nothing.

| What happens | Actual false alarm rate |
| --- | --- |
| Independent seeds, exact rule, one study | 0.021 |
| Seeds share trays | 0.102 |
| Five batches tried, any success announced | 0.099 |
| Normal-curve formula used for the cutoff | 0.058 |

**Shared trays (the null model fails).** Put the seeds in 4 trays of 5. Each tray independently gets a damp spot (germination 0.8) or a dry spot (0.2), with equal chances. The average is still 0.5, but one lucky damp tray lifts five seeds together. The 20 seeds carry less information than 20 independent ones, so extreme counts become more common.

**Five tries (the procedure changes).** You test five independent useless batches and announce success if any reaches 15:

$$
1 - (1 - 0.0207)^5 \approx 0.099
$$

This is a **multiple-testing trap**. Each p-value may be computed correctly, but the rule you really ran was "declare if *any of five* crosses".

**Formula shortcut (an approximation fails).** A smooth normal curve would use $z = (\text{count} - 10)/\sqrt{5}$ and reject when $z \ge 1.645$. A count of 14 gives $z = 1.79$, so this rule rejects at 14. Its true false alarm rate is 0.058, not 0.05.

The first row also shows that the actual rate can be **below** α. Counts jump in whole steps, so no cutoff here gives exactly 0.05.

### Contrasting Cases

#### Case 1: Formula versus simulation-based rules

Now compare the heights of two groups of 10 plants. Heights follow a normal curve with standard deviation 2 cm. In the real-effect world, treatment adds 2 cm on average. All three rules are two-sided at the 0.05 level:

- **Welch formula:** reject if the Welch t-test gives p ≤ 0.05.
- **Label shuffling:** reject if the shuffle p-value is ≤ 0.05.
- **Bootstrap interval:** reject if the 95% percentile interval for the difference in means excludes 0.

In the tray world, each group sits in two trays of 5, and each tray shifts all its plants by a shared random amount (standard deviation 1 cm). Each entry comes from 20,000 simulated studies.

| Rule | No effect: false alarms | Real effect: misses | No effect, shared trays: false alarms |
| --- | --- | --- | --- |
| Welch formula | 0.047 | 0.441 | 0.151 |
| Label shuffling | 0.048 | 0.436 | 0.153 |
| Bootstrap interval | 0.077 | 0.344 | 0.205 |

- When their conditions hold, Welch and shuffling behave almost the same.
- Shuffling does not rescue clustered data. Plants sharing a tray are not freely exchangeable with plants in other trays.
- The bootstrap rule misses less, but it **pays with more false alarms**. With groups this small, its intervals tend to be too narrow. "Simulation-based" does not guarantee a 5% rate.

#### Case 2: Naming the mistake

| Situation | What happened | Classification |
| --- | --- | --- |
| Factory monitor, $H_0$: machine is fine | Stops a machine that was fine | Type I |
| Same monitor | Keeps a faulty machine running | Type II |
| Email test, $H_0$: new subject line is no better | Adopts a line that does nothing | Type I |
| **Non-example:** someone types 51 instead of 15 | Bad data entered | A recording mistake, not a defined error of the test |
| **Non-example:** one study reports p = 0.03 | Describes one dataset | Not a long-run error rate |

The labels depend on how $H_0$ is written, so write it down first.

### Exit Check (Unassisted Production)

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> Name both errors and the world in which each can occur. Why does raising a cutoff move their rates in opposite directions when $n$ is fixed?

> [!check]- Answer & Why  
> A Type I error is a false alarm and can occur only when there is no effect. A Type II error is a miss and can occur only when there is a real effect. Raising the cutoff turns some "declare" outcomes into "don't declare" outcomes in every world. That removes false alarms in one and removes correct detections in the other.

> [!question] 2. Discrimination  
> A study using the 15-seed rule sees 16 germinate. Which statements are correct?
>
> - (a) There is a 2.1% chance that declaring "works" is wrong.
> - (b) If the soak does nothing and the model holds, this rule declares "works" in about 2.1% of studies.
> - (c) This study might be a Type II error.
> - (d) The rule's miss rate is $1 - 0.021 = 0.979$.

> [!check]- Answer & Why  
> Only **(b)** is correct.
>
> - (a) flips the condition. 0.021 is computed by assuming no effect.
> - (c) is impossible: a Type II error requires *not* declaring, and this study declared.
> - (d) 0.979 is the rate of correct non-declaration in the no-effect world. A miss rate has to be computed in a real-effect world.

> [!question] 3. Novel transfer  
> Ten tasters each try to pick the new recipe from two cups. $H_0$: they are guessing ($p = 0.5$). The real-effect world has $p = 0.8$.
>
| Probability | if $p=0.5$ | if $p=0.8$ |
| --- | --- | --- |
| exactly 8 correct | 0.044 | 0.302 |
| 9 or more correct | 0.011 | 0.376 |
>
> (a) Can a cutoff of 8 or 9 give a false alarm rate of at most 0.05 **and** a miss rate of at most 0.40?  
> (b) The team runs three separate panels and announces success if any gets 9 or more. What is the false alarm rate?

> [!check]- Answer & Why  
> **(a) No.**
>
> - Cutoff 8: false alarms $0.044 + 0.011 = 0.055$ (too high); misses $1 - (0.302 + 0.376) = 0.322$.
> - Cutoff 9: false alarms $0.011$; misses $1 - 0.376 = 0.624$ (too high).
>
> **(b)** $1 - (1 - 0.011)^3 \approx 0.033$, assuming independent panels. It is about three times 0.011 because there are three chances to raise a false alarm. The rate must describe the whole procedure. This plan also uses 30 tasters, so it is no longer a fixed-$n$ comparison with one panel.

> [!question] 4. Spiral link: coverage and p-values  
> In a coverage experiment the true difference is 0. A "95%" interval procedure contains 0 in 4,610 of 5,000 repeats. The rule is "declare an effect if the interval excludes 0".
>
> 1. What is its estimated Type I rate?
> 2. How would you estimate the Type I rate of a "p ≤ α" rule by simulation, and how does this differ from one p-value?

> [!check]- Answer & Why
>
> 1. The interval excludes 0 in 390 repeats, so the rate is $390/5000 = 0.078$. In this world, false alarm rate = 1 − coverage. The "95%" label did not deliver 95%.
> 2. Generate many datasets from the no-effect world, compute a p-value for **each**, and find the proportion that are ≤ α. One p-value is a tail proportion for one observed dataset. The Type I rate is how often the whole rule rejects across many null datasets.

### Retention Anchors

**Primitives**

- **Type I error:** false alarm, rejecting a true $H_0$.
- **Type II error:** miss, failing to reject when there is a real effect.
- **Long-run error rate:** how often a rule errs across repeats in a stated world.

**Causal edges**

- Stricter cutoff, fixed $n$ → fewer false alarms → more misses.
- Larger real effect, same rule → fewer misses.
- Broken null model or changed procedure → the advertised α may no longer hold.

**Refuted misconceptions**

- α is **not** the chance that this significant result is wrong.
- Lowering α at fixed $n$ does **not** reduce both errors.
- Using simulation does **not** by itself make a test trustworthy.

**One line to keep:** to judge a rule, run it where there is nothing to find and count false alarms, then run it where there is something to find and count misses.
