## Who Was Sampled, Who Was Assigned

### Advance Organizer

Your intervals and tests tell you how much a number could move **by chance**. This unit asks what the number is **about**:

| Question | Settled by |
| --- | --- |
| Who does the result apply to? | How people got **into** the study |
| Did the thing we compared **cause** the difference? | How people got **into each group** |

No formula applied afterwards can settle either one on its own. Both depend on how the data were collected.

**Refreshers**

- A **population** is the whole group you care about and a **sample** is the part you observe. A **parameter** is a number describing the population, and a **statistic** is the matching number from the sample.
- A **permutation test** shuffles group labels to see what gaps chance labelling produces.
- Events A and B are **independent** when knowing B leaves the probability of A unchanged: $P(A \mid B) = P(A)$.

**New everyday words**

- **Treatment:** the thing whose effect you want to know (here, using a review app).
- **Outcome:** what you measure afterwards (passing an exam).
- **Control group:** the comparison group without the treatment.
- **Observational study:** you record who did what, without deciding it.
- **Experiment:** you decide who gets the treatment.
- **Association:** two things tend to occur together.

### Entry Prediction

> [!question] Commit before reading on  
> A school system logs 1,000,000 students. Those who chose to use an optional review app passed at 68%. Those who did not passed at 52%. The 95% interval for the gap is about 15.8 to 16.2 percentage points.
>
> Which statement is justified?
>
> - **A.** The app raises pass rates by about 16 points.
> - **B.** The app raises pass rates, though perhaps by less than 16 points.
> - **C.** These data could arise even if the app did nothing.
>
> Write down your letter and how sure you are.

> [!check]- Answer & Why  
> **C.** The narrow interval says the *gap between these two kinds of students* is measured precisely. It does not say the app made the gap. The students chose their own group, so the groups may have differed before anyone opened the app. The app might help, do nothing, or even hurt.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a made-up world where the app does nothing

We write the rules ourselves, so we know the truth:

1. Half of all students have a **strong start** (they already knew the material well).
2. Strong-start students pass with probability 0.80, and others with probability 0.40. **The app changes neither number.**
3. Students choose for themselves. 70% of strong-start students use the app, but only 30% of the others do.

**Worked example with 1,000 students (expected counts)**

| Group | Strong start (passes) | Others (passes) | Total | Passes | Pass rate |
| --- | --- | --- | --- | --- | --- |
| App users | 350 (280) | 150 (60) | 500 | 340 | **68%** |
| Non-users | 150 (120) | 350 (140) | 500 | 260 | **52%** |

- **Step 1, fill the groups.** There are 500 strong-start students, and 70% of them (350) become users. The other 500 students contribute 30% (150). This step matters because it fixes each group's makeup.
- **Step 2, count passes.** Apply 0.80 and 0.40 to each cell. The app appears nowhere.
- **Step 3, compare.** $68\% - 52\% = 16$ points.
- **Step 4, explain.** The user group is 70% strong-start and the non-user group is 30%. The gap is the difference in makeup.

In this world the gap can be written as

$$
\underbrace{(0.80 - 0.40)}_{\text{how much the trait matters}} \times \underbrace{(0.70 - 0.30)}_{\text{how unequal the groups are}} = 0.16
$$

If either factor is zero, the false gap vanishes.

#### Same world, but chance assigns the app

Now put 500 "app" slips and 500 "no app" slips in a hat, and each student draws one. The slip cannot know who had a strong start, so each group is expected to hold 250 strong-start students and 250 others. Both pass rates are expected to be 60%, and the gap is expected to be 0.

In the language of events:

| Design | $P(\text{strong} \mid \text{app})$ | $P(\text{strong})$ | Independent? |
| --- | --- | --- | --- |
| Student chooses | 0.70 | 0.50 | No |
| Hat decides | 0.50 | 0.50 | Yes |

#### Representational: what influences what

Each arrow means "influences".

```mermaid
flowchart LR
    subgraph S["Student chooses"]
        T1["Strong start"] --> A1["Uses app"]
        T1 --> Y1["Passes"]
        A1 -. "effect? (none here)" .-> Y1
    end
    subgraph R["Chance assigns"]
        H["Draw from hat"] --> A2["Uses app"]
        T2["Strong start"] --> Y2["Passes"]
        A2 -. "effect?" .-> Y2
    end
```

Random assignment **removes the arrow from the trait to the treatment**. The trait still affects passing, but it no longer steers who gets the app.

#### Abstract: four ideas

- **Confounding:** the treatment's effect is mixed up with the effect of something else. That something else, a **confounder**, is settled before the treatment, differs between the groups, and affects the outcome on its own.
- **Random assignment:** a chance device decides each unit's group. It supports a **cause-and-effect** claim about the units in the experiment. (A *unit* is one thing studied, such as one student.)
- **Random sampling:** a chance device, such as a simple random sample, picks who is studied from a list of the population. It supports **generalization**, meaning carrying the result over to the population on that list.
- **Selection bias:** the route into your data favors some kinds of units, in a way connected to what you are measuring. The data you analyze are then tilted.

Some books also call self-chosen groups "selection bias". Here that problem is filed under confounding.

#### The sampled-by-assigned grid

|  | **Randomly assigned** | **Not randomly assigned** |
| --- | --- | --- |
| **Randomly sampled** | Cause and effect, for the population | Association, in the population |
| **Not randomly sampled** | Cause and effect, for these units | Association, among these units |

Read it as two separate lotteries buying two separate claims. Every cell also assumes nothing went wrong afterwards, as explained below.

### First-Principles Mechanism & Misconceptions

#### Why randomizing works

A hat cannot respond to strong starts, motivation, sleep, or traits nobody thought to measure. So, averaged over all possible draws, **every pre-existing trait is balanced**.

That is a promise about the procedure, not about your one draw. One draw can put more strong-start students in one group by luck. This luck is chance variation, which your standard errors, intervals and tests are built to describe. The label shuffle in a permutation test replays the hat.

#### Run it: simulate both designs

How to read the script:

- `[... for i in range(n)]` builds a list by looping.
- `zip` walks through two lists side by side.
- `True` counts as 1 when summed.
- `random.shuffle` is the hat.
- In the output, "coin-flip" means chance assignment, here an exact half-and-half shuffle.

```python
import random

def one_study(n, coin_flip):
    strong = [random.random() < 0.5 for i in range(n)]      # fixed BEFORE the study
    if coin_flip:
        uses_app = [True] * (n // 2) + [False] * (n // 2)
        random.shuffle(uses_app)                            # chance decides
    else:
        uses_app = [random.random() < (0.7 if s else 0.3) for s in strong]  # student decides
    # The app never appears in the next line: its true effect is zero.
    passed = [random.random() < (0.8 if s else 0.4) for s in strong]

    n_app = sum(uses_app)
    n_no = n - n_app
    pass_app = sum(p for p, a in zip(passed, uses_app) if a) / n_app
    pass_no = sum(p for p, a in zip(passed, uses_app) if not a) / n_no
    strong_app = sum(s for s, a in zip(strong, uses_app) if a) / n_app
    strong_no = sum(s for s, a in zip(strong, uses_app) if not a) / n_no
    return pass_app - pass_no, strong_app - strong_no

random.seed(1)
print("PART 1: the gap in pass rates over 1000 repeated studies (truth = 0)")
print("n      design        mean gap   SD of gap   MSE")
for n in [100, 1000, 10000]:
    for coin_flip, name in [(False, "self-select"), (True, "coin-flip")]:
        gaps = [one_study(n, coin_flip)[0] for r in range(1000)]
        mean = sum(gaps) / len(gaps)
        sd = (sum((g - mean) ** 2 for g in gaps) / len(gaps)) ** 0.5
        mse = sum(g ** 2 for g in gaps) / len(gaps)
        print(f"{n:<6} {name:<12} {mean:+.3f}      {sd:.3f}       {mse:.4f}")

print()
print("PART 2: coin-flip design, how often do the groups differ by 20+ points in share of strong students?")
for n in [20, 200, 2000]:
    diffs = [one_study(n, True)[1] for r in range(5000)]
    big = sum(abs(d) >= 0.2 - 1e-9 for d in diffs) / len(diffs)
    print(f"n={n:<5} average difference {sum(diffs)/len(diffs):+.3f}   runs off by 20+ points: {big:.1%}")
```

Printed output:

```
PART 1: the gap in pass rates over 1000 repeated studies (truth = 0)
n      design        mean gap   SD of gap   MSE
100    self-select  +0.160      0.093       0.0342
100    coin-flip    -0.001      0.099       0.0098
1000   self-select  +0.159      0.030       0.0261
1000   coin-flip    -0.001      0.032       0.0010
10000  self-select  +0.160      0.010       0.0257
10000  coin-flip    -0.000      0.009       0.0001

PART 2: coin-flip design, how often do the groups differ by 20+ points in share of strong students?
n=20    average difference -0.001   runs off by 20+ points: 50.0%
n=200   average difference -0.001   runs off by 20+ points: 0.6%
n=2000  average difference -0.000   runs off by 20+ points: 0.0%
```

**Reading Part 1** with $\text{MSE} = \text{bias}^2 + \text{variance}$:

- Self-selection keeps a bias of 0.16 at every size. Only the spread shrinks. At $n = 10{,}000$, $0.16^2 + 0.010^2 = 0.0257$.
- Chance assignment has bias near 0, so its MSE is almost all variance and heads toward 0.

**Reading Part 2:** the average imbalance is about zero at every size. Yet with 20 students, half of all draws leave the groups at least 20 points apart.

#### Misconception 1: "A huge observational dataset proves causation"

> [!question] Predict  
> In the self-chosen design with 500,000 students per group, what will the standard error, the interval and a permutation test say about the 16-point gap?

> [!check]- Answer & Why  
> **Refute.** The standard error of the difference is
>
> $$
> \sqrt{\frac{0.68 \times 0.32}{500{,}000} + \frac{0.52 \times 0.48}{500{,}000}} \approx 0.00097
> $$
>
> The 95% interval is about 0.158 to 0.162. A permutation test would give a p-value at or near the smallest value its number of shuffles allows. All of this is confident, and the true effect is still **zero**.
>
> **Why.** The formula and the shuffle both ask whether chance alone could produce the gap. It could not. The gap is real, but it comes from who chose the app. A bootstrap does not help either, because it resamples the same tilted data.
>
> **Repair.** More data sharpens the answer to the question your design asks. Here that question is "how do users differ from non-users?", not "what does the app do?"
>
> **Boundary.** Observational data can contribute to causal conclusions, given extra assumptions and several independent lines of evidence. The link between smoking and lung cancer is the classic case. Size alone does not do that work.

#### Misconception 2: "Random sampling and random assignment are the same thing"

> [!question] Predict  
> A researcher takes a simple random sample of 2,000 students from a complete regional list, then records who already uses the app. Users pass more often. Can she say the app causes passing, since the study was "random"?

> [!check]- Answer & Why  
> **Refute.** No. Chance decided **who was studied**, not **who used the app**. Strong-start students can still choose the app more often.
>
> **Repair.** Ask what the chance device decided. Sampling connects the sample to the population. Assignment makes the groups comparable with each other. She has the first and lacks the second, so she may report an association in the region.

#### Selection bias: two places it gets in

```mermaid
flowchart TD
    P["Population"] -->|"Who gets in? Random sampling protects here"| S["Units studied"]
    S -->|"Who gets treatment? Random assignment protects here"| G["Treatment and control groups"]
    G -->|"Who stays? Neither lottery protects here"| D["Units analyzed"]
```

**At the entrance.** In 1936 the *Literary Digest* collected about 2.4 million mailed replies and forecast a win for Alf Landon. Franklin Roosevelt won with about 61% of the vote. The mailing lists and the choice to reply both tilted who was heard. The huge count did not remove the tilt.

**After assignment (selective dropout).** The app does nothing, and chance assigns 500 students to each group, each with 250 strong-start students. Then half of the *other* students in the app group quit and never sit the exam.

| Group | Strong start | Others | Analyzed | Passes | Pass rate |
| --- | --- | --- | --- | --- | --- |
| App, finished | 250 | 125 | 375 | $200 + 50 = 250$ | **66.7%** |
| Control | 250 | 250 | 500 | $200 + 100 = 300$ | **60.0%** |

A useless app now appears to add 6.7 points. The groups were comparable at the start and stopped being comparable later.

Dropout that is pure luck costs precision but does not tilt the comparison. Equal dropout **percentages** are no guarantee, because each group may lose different kinds of people.

#### Faded examples

> [!question] Faded 1: stronger self-selection  
> Keep pass rates at 0.80 and 0.40, with a useless app. Now 90% of strong-start students use it and 10% of others do. There are 1,000 students, half with a strong start.
>
> 1. App users: ___ strong + ___ others, pass rate ___
> 2. Non-users: ___ strong + ___ others, pass rate ___
> 3. Gap: ___

> [!check]- Answer & Why
>
> 1. 450 + 50, with $360 + 20 = 380$ passes, so 76%.
> 2. 50 + 450, with $40 + 180 = 220$ passes, so 44%.
> 3. 32 points, which equals $0.40 \times 0.80$.
>
> The trait matters as much as before, but the groups are twice as unequal, so the false gap doubles.

> [!question] Faded 2: different dropout  
> Use the dropout setup, but 100 of the 250 other students quit the app group. What gap appears?

> [!check]- Answer & Why  
> The app group finishes with 250 strong + 150 others = 400. Passes are $200 + 60 = 260$, so the rate is 65%. Against 60%, the false gap is **5 points**. Fewer weaker students left than before, so the tilt is smaller.

#### Boundary conditions for a causal claim

| Needed | What goes wrong otherwise |
| --- | --- |
| Dropout does not tilt the groups | The starting balance is lost |
| Units are compared by the group they were **assigned** | Regrouping by actual use lets self-choice back in |
| Only the treatment differs between groups | If app users also get extra tutoring, you measure both together |
| One unit's treatment does not affect another's outcome | If users share app notes with controls, the gap misstates the effect |

If some students ignore their assignment, comparing assigned groups tells you the effect of being **offered** the app. And any effect found is an **average**: it does not show that every student benefits.

### Contrasting Cases

| Study | Sampled at random? | Assigned at random? | Supports |
| --- | --- | --- | --- |
| Poll of 1,500 voters drawn by lottery from a complete voter list, nearly all answering | Yes | No | A description of those voters' population |
| 80 headache volunteers, shuffled to a drug or a look-alike dummy pill | No | Yes | The drug's effect in these volunteers |
| 400 staff drawn by lottery from a company list, shuffled to standing or sitting desks, all taking part to the end | Yes | Yes | The desk's effect across that company |
| Website visitors who choose to report their coffee use and sleep | No | No | An association among those who replied |

**Non-example of random assignment:** morning arrivals get the new teaching method and afternoon arrivals get the old one. No one hand-picked individuals, but no chance device decided either. Arrival time may go with work schedules or alertness, which can confound the result. "Not deliberately chosen" is not the same as random.

### Exit Check (Unassisted Production)

Answer each in writing before opening its key.

> [!question] 1. Mechanism recall  
> Why can random assignment deal with a confounder that nobody measured? Name two things it does **not** promise.

> [!check]- Answer & Why  
> The chance device takes no input from the units, so group membership is independent of every pre-existing trait, measured or not.
>
> It does not promise (any two): exact balance in one draw, protection from selective dropout, generalization beyond the units studied, separation of the treatment from other things delivered with it, or the same effect for every individual.

> [!question] 2. Discrimination  
> A well-answered survey of a simple random sample of 10,000 households finds that homes with more books have children with higher reading scores. A headline says, "Across the country, buying books will raise scores." Which part is supported?

> [!check]- Answer & Why  
> "Across the country" fits the **association**, if the sampling list covered the country. "Buying books will raise scores" is causal and unsupported, because nobody assigned books. Parents' education is a plausible confounder: it may affect both the number of books at home and children's reading.

> [!question] 3. Novel transfer  
> 200 volunteer office workers are shuffled into an exercise program or a waiting list, 100 each. 40 quit the program, mostly the most tired ones. 2 leave the waiting list. Among those remaining, the program group reports much less tiredness, with $p = 0.001$. Place the study in the grid and state what it supports.

> [!check]- Answer & Why  
> It is **assigned but not sampled**, so at best it could show an effect in these volunteers. Selective dropout undermines even that. Removing the most tired people from one group makes that group look less tired even if exercise does nothing.
>
> The small p-value says random labelling would rarely produce such a gap. It cannot say whether exercise or quitting produced it. To do better, collect tiredness scores from everyone, including quitters, and compare the groups **as assigned**.

> [!question] 4. Spiral link: bias, variance and MSE  
> Estimator A is observational with 40,000 units, bias 0.05 and standard deviation 0.005. Estimator B is randomized with 400 units, bias 0 and standard deviation 0.04. Which has the lower MSE? What would another million units do for A?

> [!check]- Answer & Why  
> A: $0.05^2 + 0.005^2 = 0.002525$. B: $0 + 0.04^2 = 0.0016$. **B wins** with one hundredth of the data.
>
> More units of the same kind shrink A's variance, but its MSE cannot fall below $0.05^2 = 0.0025$. In real studies the bias is usually unknown, and the reported standard error does not include it.

### Retention Anchors

**Primitives**

- Random **sampling** decides who is studied and buys **generalization**.
- Random **assignment** decides who gets the treatment and buys **cause and effect**.
- **Confounder:** differs between groups and affects the outcome on its own.
- **Selection bias:** the route into the data tilts what you see.

**Causal edges**

- Trait → treatment choice, together with trait → outcome, produces a gap even with no treatment effect.
- Chance assignment → no trait steers the treatment → balance on average.
- Selective dropout → balance broken after assignment.
- More data → less variance, with the same design bias.

**Refuted**

- ~~Huge observational data prove causation.~~ They can give a very precise answer to a different question.
- ~~Random sampling is random assignment.~~ They are separate lotteries with separate payoffs.
- ~~A randomized study has identical groups.~~ Balance holds on average, and one small draw can be far off.

**Next:** Part 2 showed how uneven a single small draw can be. The next unit shows how to design some of that noise away.
