## 'Controlling for Age': What It Really Does

### Advance Organizer

**Where this fits.** You can already read a fitted line's slope as "how much higher the average outcome is for each one-unit step in X." Headlines often add a reassuring phrase: *"...even after controlling for age."* This unit shows what that phrase does, using only counting and averaging.

**Two refreshers:**

- **The line through the cloud (ch09.it01):** a slope is rise over run, and it describes an association, which may or may not be causal.
- **Rebuilding a fair overall rate (ch02.it05):** you can compare groups fairly by averaging their slice-by-slice results using the same mix of slices for both.

**Vocabulary.** "Controlled for age," "adjusted for age" and "holding age fixed" mean the same thing here. An **age band** is an age range, such as 40 to 59.

> [!question] Entry Prediction  
> In an invented town, researchers study 1,200 adults. The headline says: *"Each daily cup of coffee is linked to 0.85 more doctor visits a year."* A footnote adds: *"After controlling for age, the figure is 0.2."*
>
> Which reading is best? Pick one and write one reason.
>
> - **A.** Coffee causes 0.2 extra visits per cup, because age has been removed.
> - **B.** 0.2 is what remains after comparing people of similar recorded age. Other differences may still be inside it.
> - **C.** 0.85 is better, because it uses everyone without slicing them up.

> [!check]- Answer & Why  
> **B.** Adjustment makes the compared people more alike on the thing that was adjusted for. It does not make them alike on everything else, so A claims too much. C is wrong because 0.85 also uses a comparison in which the coffee drinkers are much older.

---

### Intuition to Formalism

#### Concrete: the broken comparison

Half the town drinks no coffee and half drinks 2 cups a day.

| Group | People | Average visits per year |
| --- | --- | --- |
| 0 cups | 600 | 3.0 |
| 2 cups | 600 | 4.7 |

The slope is the rise divided by the run:

$$
\frac{4.7-3.0}{2-0}=0.85 \text{ visits per cup}
$$

Now look at who is in each group.

| Age band | 0 cups | 2 cups |
| --- | --- | --- |
| Under 40 | 300 | 100 |
| 40 to 59 | 200 | 200 |
| 60 and over | 100 | 300 |

Only 100 of the 600 non-drinkers are 60 or over, compared with 300 of the 600 drinkers. Older people here both drink more coffee and visit doctors more. That is a **fork**: one cause with two effects.

```mermaid
graph LR
    A["Age"] --> C["Cups of coffee"]
    A --> V["Doctor visits"]
    C -. "effect in question" .-> V
```

#### Representational: the sorting tray

Picture a tray with one compartment per age band. Drop each person into the matching compartment. Then, **inside each compartment only**, put coffee drinkers on one side and non-drinkers on the other.

<!-- tapestry-visual:start id=ch09.it02.v1 -->
![Three-compartment tray sorted by age band. Each compartment separates non-drinkers from coffee drinkers, while moon tags for short sleep and coin tags for higher income remain scattered inside, with more moons among drinkers.](Attachments/ch09_it02_v1.webp)
*Sorting by age band leaves everything you did not sort on, such as sleep and income, still mixed inside each compartment.*
<!-- tapestry-visual:end id=ch09.it02.v1 -->

The moon and coin tags stand for short sleep and income. The tray sorts by age band and ignores both. The picture has one limit: you can *see* the tags, but a real researcher who never asked about sleep or income has no tags to look at.

#### Worked example: adjusting by hand

**Step 1. Sort into bands, and find the average visits for each side.**

**Step 2. Find the slope inside each band.** *Why:* both sides are in the same band, so a difference *between bands* cannot create this gap.

| Age band | 0 cups: average | 2 cups: average | Slope per cup |
| --- | --- | --- | --- |
| Under 40 (400 people) | 2.0 | 2.4 | $0.4 \div 2 = 0.2$ |
| 40 to 59 (400 people) | 3.0 | 3.6 | $0.6 \div 2 = 0.3$ |
| 60 and over (400 people) | 6.0 | 6.2 | $0.2 \div 2 = 0.1$ |

**Step 3. Combine the slopes, weighting by band size.** *Why:* a band with more people should count for more.

$$
\frac{400(0.2)+400(0.3)+400(0.1)}{1200}=0.2
$$

**Step 4. Name what no band captured.** Sleep, income, and anything else not sorted on.

#### Abstract: the rule

The **adjusted slope** is found by comparing within slices and then combining those comparisons. With $n$ for the number of people in a band and $s$ for the slope inside it:

$$
\text{adjusted slope}=\frac{n_1s_1+n_2s_2+n_3s_3}{n_1+n_2+n_3}
$$

Regression software (the tool that fits the lines) does the same kind of job with its own weights, giving more say to bands where the coffee groups are closer in size. Here it would report about 0.21 instead of 0.2.

It usually prints **one** slope. If the bands had very different slopes, that single number would hide the difference.

#### Your turn: a faded example

> [!question] Phones and sleep  
> A study compares people using a phone 1 hour or 3 hours each evening. The outcome is poor-sleep nights per month. The unadjusted slope is about 1.6 nights per hour.
>
| Age band | 1 hour | 3 hours |
| --- | --- | --- |
| Under 30 | 100 people, 6 nights | 300 people, 8 nights |
| 30 and over | 300 people, 3 nights | 100 people, 4 nights |
>
> (1) Find each band's slope. (2) Combine them. (3) Name one thing no band captured.

> [!check]- Answer & Why
>
> 1. Under 30: $(8-6)\div 2=1.0$. Aged 30 and over: $(4-3)\div 2=0.5$.
> 2. Each band has 400 people, so $(400 \times 1.0+400\times 0.5)\div 800=0.75$.
> 3. Stress is one example. If stressed people use phones longer and also sleep worse for other reasons, 0.75 is still too high.
>
> The drop from about 1.6 to 0.75 shows that age mix accounted for much of the raw slope. It does not show that the remaining 0.75 is caused by phones.

---

### First-Principles Mechanism & Misconceptions

**Why adjustment works at all.** A confounder creates a false or distorted link because the groups differ on it. Inside a slice where both groups have the same value, that difference is gone. Adjustment therefore works only as far as the slices really do hold the value the same, and only for things that were sliced.

> [!question] Predict before reading on  
> The researchers "controlled for age." Is age confounding now fully gone?

> [!check]- Answer & Why  
> **Not necessarily.** It depends on how finely age was recorded and used. The next section shows the same town giving a different adjusted slope with wider bands.

#### Leak 1: crude measurement

Suppose the researchers had used only two bands, "under 60" and "60 and over." Merging the two younger bands gives this:

| Band | 0 cups | 2 cups | Slope per cup |
| --- | --- | --- | --- |
| Under 60 (800 people) | 500 people, 2.4 | 300 people, 3.2 | 0.4 |
| 60 and over (400 people) | 100 people, 6.0 | 300 people, 6.2 | 0.1 |

$$
\frac{800(0.4)+400(0.1)}{1200}=0.3
$$

The same people now give **0.3** instead of 0.2. Within "under 60," the drinkers are still older: 200 of 300 drinkers are aged 40 to 59, compared with 200 of 500 non-drinkers.

| Method | Slope per cup |
| --- | --- |
| No adjustment | 0.85 |
| Two age bands | 0.3 |
| Three age bands | 0.2 |

This is **leftover confounding from crude measures**: the right variable was adjusted for, but too roughly. Three bands can leak too, since drinkers aged 40 to 59 might lean toward 59. The same applies to recording smoking as just "yes or no," which lumps 2 a day with 30 a day.

Finer bands help with this leak, but each band then holds fewer people, so its slope gets noisier. A band with no non-drinkers at all offers no comparison.

#### Leak 2: the omitted variable

An **omitted variable** is one left out of the adjustment. It distorts the slope when it is tied to coffee amount *within the bands* and also affects doctor visits.

Suppose that in this town, night-shift work causes short sleep, which leads people both to drink more coffee and to visit doctors more. (We assume the coffee is not what causes the short sleep.) Here is the hidden contents of the 40 to 59 compartment:

| 40 to 59 | Short sleep | Enough sleep | Everyone |
| --- | --- | --- | --- |
| 0 cups | 40 people, 3.8 | 160 people, 2.8 | 200 people, 3.0 |
| 2 cups | 100 people, 4.1 | 100 people, 3.1 | 200 people, 3.6 |

Short sleepers make up 40 of 200 non-drinkers but 100 of 200 drinkers. Compare like with like on sleep:

- Short sleep: $(4.1-3.8)\div 2=0.15$
- Enough sleep: $(3.1-2.8)\div 2=0.15$

The band's slope was 0.3, and **half of it was sleep**. The researchers could not draw this table, because they never asked about sleep.

```mermaid
graph LR
    A["Age: recorded"] --> C["Cups of coffee"]
    A --> V["Doctor visits"]
    S["Short sleep: not recorded"] --> C
    S --> V
    C -. "effect in question" .-> V
```

**Which way does it push?**

| The omitted trait goes with more coffee and... | The adjusted slope is... |
| --- | --- |
| more visits | too high |
| fewer visits | too low, possibly hiding or flipping an effect |

#### Refuting the tempting repairs

> [!question] Would more data or a small p-value fix it?  
> A new study has 120,000 people instead of 1,200. It asks the same questions, gets an adjusted slope of 0.2 again, and reports $p<0.05$. Has it shown that coffee causes more visits?

> [!check]- Answer & Why  
> **No.**
>
> - **A larger sample** shrinks the luck margin. It adds no information about sleep, so it can give a very precise estimate that is still biased.
> - **$p<0.05$** means that if nothing were going on, a result at least this extreme would turn up less than 5% of the time. (In a shuffle test, you would shuffle coffee labels *within* each age band.) It does not give the chance that the claim is true, and it does not test for omitted variables.
> - **The adjusted slope** is still a correlation, meaning an association. Adjusting removes some rival explanations, not all of them.
>
> **Repair:** say "Among people in the same age band, each daily cup was associated with about 0.2 more visits a year."

#### Where each approach stops

| Approach | How it handles unrecorded traits | Where it can break |
| --- | --- | --- |
| Regression adjustment | Does not handle them, except as far as they travel with recorded ones | Omitted variables, crude measures, slices with no comparison |
| Randomized experiment | Random assignment balances them on average | Chance imbalance in small groups, dropout, filtering after assignment, spillover; results may not carry to other people or doses |
| Natural experiment | Relies on assignment being "as-if random" | People gaming the rule, a second change at the same time; effect may apply only to those near the cutoff or moved by the nudge |

---

### Contrasting Cases

**Case 1: the link shrinks.** Coffee and visits went from 0.85 to 0.2.

**Case 2: the link flips.** Another invented town compares weekly walking with days of knee ache per month.

| Age band | 0 hours of walking | 4 hours of walking | Slope per hour |
| --- | --- | --- | --- |
| Under 50 | 300 people, 4 days | 100 people, 2 days | −0.5 |
| 50 and over | 100 people, 10 days | 300 people, 8 days | −0.5 |
| **Everyone pooled** | 400 people, 5.5 days | 400 people, 6.5 days | **+0.25** |

Pooled, walkers ache more. Within both bands, walkers ache less. This is **Simpson's paradox**: the walkers are mostly older. The adjusted slope is −0.5. That still does not prove walking helps, since past injuries and body weight were not held fixed.

**Non-example: "weighted to match the national age mix."** A survey counts some age bands more heavily so that the whole sample resembles the country. This addresses *who the sample represents*. By itself it does not compare drinkers with non-drinkers of the same age, so it is not controlling for age in the sense used here.

| Question to ask | Cases 1 and 2 | Non-example |
| --- | --- | --- |
| Are coffee or walking groups compared *inside* age bands? | Yes | No |
| What is being fixed? | An unfair comparison between groups | A mismatch between sample and population |

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain "controlled for age" to a friend in three steps. Then name two ways confounding can survive it.

> [!check]- Answer & Why  
> Sort people into age bands, find the slope inside each, and combine the slopes. Confounding can survive because age was measured or grouped too roughly, or because another confounder was left out. Both happen because adjustment only equalizes what was recorded, as finely as it was used.

> [!question] 2. Discrimination  
> Label each as crude measure, omitted variable, or neither.
>
> - **(a)** A study adjusts for smoking, recorded only as "ever" or "never."
> - **(b)** A study of a pill adjusts for age. Doctors gave the pill to sicker patients, and illness severity was not recorded.
> - **(c)** A "randomized controlled trial" assigns the pill by coin flip.

> [!check]- Answer & Why
>
> - **(a) Crude measure.** Smoking was included, but light and heavy smokers are lumped together.
> - **(b) Omitted variable.** This is confounding by indication. It would tend to make the pill look worse than it is.
> - **(c) Neither.** "Controlled" here means there is a comparison group. Random assignment balances severity and other traits on average, without needing to record them.

> [!question] 3. Novel transfer  
> A headline says: *"Tutoring raises scores, even after controlling for earlier grades."* Scores are compared for 0 or 5 hours of tutoring a week.
>
| Earlier grades | 0 hours | 5 hours |
| --- | --- | --- |
| Weaker | 100 students, score 50 | 300 students, score 60 |
| Stronger | 300 students, score 70 | 100 students, score 75 |
>
> Find the unadjusted and adjusted slopes. Then judge the word "raises."

> [!check]- Answer & Why  
> **Unadjusted:** the 0-hour average is $(100\times50+300\times70)\div400=65$. The 5-hour average is $(300\times60+100\times75)\div400=63.75$. The slope is $(63.75-65)\div5=-0.25$ points per hour.
>
> **Adjusted:** the band slopes are $10\div5=2$ and $5\div5=1$. With 400 students in each, the combined slope is **1.5**.
>
> Tutoring looked harmful because weaker students sought it more often. But **"raises" is not established**:
>
> - Two grade bands are crude. If tutored students were weaker *even within a band*, 1.5 would be too low.
> - Motivation is omitted. If keen students seek tutoring and would score higher anyway, 1.5 would be too high.
>
> These can push in opposite directions, so the net error is unknown from this table. A fair wording is "associated with higher scores among students with similar earlier grades."

> [!question] 4. Spiral link: a common case mix  
> Return to the coffee town. Give **both** coffee groups the same age mix, 400 people in each band, as in ch02.it05. Find each group's adjusted average and the slope.

> [!check]- Answer & Why  
> With equal band sizes, take the plain average of the three band results.
>
> - 0 cups: $(2.0+3.0+6.0)\div3\approx3.67$
> - 2 cups: $(2.4+3.6+6.2)\div3\approx4.07$
>
> The gap is 0.4, so the slope is $0.4\div2=0.2$. It matches the combined band slopes. Splitting into like-with-like slices (ch02.it03) and rebuilding with one shared mix (ch02.it05) is the hand version of adjustment.

---

### Retention Anchors

**Primitives**

- **Adjusted slope:** slope inside each slice, then a weighted combination.
- **Leftover confounding from crude measures:** the variable was included, but too roughly.
- **Omitted variable:** left out of the adjustment; it distorts when tied to both X (within slices) and Y.

**Causal edges**

- Age → coffee and age → visits: slicing by age reduces this distortion.
- Short sleep → coffee and short sleep → visits: slicing by age leaves whatever part of this is not tied to age.

**Refuted misconceptions**

- ~~"Controlled for" means confounding is gone.~~ It is reduced only for what was recorded, as finely as it was used.
- ~~An adjusted link is a causal link.~~ It is still an association.
- ~~A bigger sample removes bias.~~ It mainly shrinks luck.
- ~~$p<0.05$ means the claim is true.~~ It speaks to the "nothing is going on" story, not to omitted variables.

**One line to carry:** *Controlled for what, measured how finely, and what stayed mixed inside the compartments?*
