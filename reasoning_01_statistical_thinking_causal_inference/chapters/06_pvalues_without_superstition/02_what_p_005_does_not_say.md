## What p < 0.05 Does Not Say

### Advance Organizer

In the shuffle test unit you built a **p-value**: the share of random label shuffles that give a gap at least as extreme as the real one. It answers one question: *if nothing is going on, how often would luck alone do this well?*

This unit asks what you may **believe** once that share is small. It joins two tools you already have:

| Tool you have | What it handles | Its job here |
| --- | --- | --- |
| Shuffle test and p-value | Noise | Flags results that luck rarely produces |
| Frequency tree | Base rates | Counts how many flagged results are real |

Two new terms:

- A **significance threshold** is the line you compare p against, by convention 0.05. A result below the line gets the label "statistically significant."
- A **false positive** is a result that clears the line although nothing is going on.

> [!question] Entry Prediction  
> A headline says: "Humming before an exam raises scores (p = 0.03)." Commit to one answer. The chance that humming really raises scores is:
>
> A) 97% B) 95% C) 3% D) Cannot be worked out from p alone

> [!check]- Answer & Why  
> **D.** The p-value was calculated entirely inside a pretend world where humming does nothing. It says how rarely that world produces a gap this big. It does not say how likely you are to be living in that world. For that you also need to know how believable the idea was before the study, and the tree below shows why.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one detector, two fields

Sweep a metal detector over two fields. It has the same habits in both: it beeps at most gold, and now and then it beeps at worthless scrap.

In the **gold-rich field**, there is plenty of gold to find, so most **beep flags** mark gold. In the **nearly barren field**, there is so much **scrap** and so little **gold** that even occasional false beeps can outnumber the real finds. The detector did not get worse. The ground changed.

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![Two field cross-sections. In the gold-rich field, eight flags sit over gold and one over scrap. In the nearly barren field, one flag sits over gold and two over scrap.](Attachments/ch06_it02_v1.jpg)
*Same detector habits, different ground: most flags on the left mark gold, most on the right mark scrap. Illustrative counts, not a 5% false-beep rate.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

The mapping is: a beep is a significant result, gold is a true idea, scrap is an idea with nothing going on, and the richness of the field is how often ideas of this kind are true.

The analogy breaks in one important place. With a detector you can dig and check straight away. With a study, the beep is often all you have.

#### Representational: push 1,000 ideas through a tree

Imagine 1,000 separate studies, each testing one idea once. Assume:

- **100** ideas are true and **900** have nothing going on.
- The test catches **80 of every 100** true ideas (its detection rate, an assumed round number).
- The threshold is 0.05, so **5 of every 100** nothing-ideas clear the line by luck. This is the test's false-alarm rate.

```mermaid
flowchart TD
    A["1,000 tested ideas"] --> T["100 true"]
    A --> N["900 nothing going on"]
    T --> TS["80 significant: real finds"]
    T --> TN["20 not significant: missed"]
    N --> NS["45 significant: false positives"]
    N --> NN["855 not significant"]
    TS --> S["125 significant results"]
    NS --> S
    S --> F["45 of 125 are false = 36%"]
```

The same counts as a two-way table:

|  | p below 0.05 | p not below 0.05 | Total |
| --- | --- | --- | --- |
| Idea true | 80 | 20 | 100 |
| Nothing going on | **45** | 855 | 900 |
| Total | 125 | 875 | 1,000 |

The number 45 gives two very different shares:

- **Row share:** of the 900 nothing-ideas, $45 / 900 = 5\%$ came out significant. The threshold controls this.
- **Column share:** of the 125 significant results, $45 / 125 = 36\%$ are nothing. A reader of headlines needs this.

Same top number, different denominator.

#### Change only the field

Keep the test identical and change how many of the 1,000 ideas are true.

| True ideas out of 1,000 | Real finds | False positives | All significant | False share |
| --- | --- | --- | --- | --- |
| 500 (plausible field) | 400 | 25 | 425 | about 6% |
| 100 | 80 | 45 | 125 | 36% |
| 20 (long shots) | 16 | 49 | 65 | about 75% |
| 0 (all wrong) | 0 | 50 | 50 | 100% |

#### Abstract: the invariant rule

Call the share of tested ideas that are true the **plausibility** of the field. It is a base rate.

$$
\text{False share of significant findings} = \frac{\text{false positives}}{\text{false positives} + \text{real finds}}
$$

With the detector held fixed, **the rarer true ideas are, the larger the false share**. The threshold stays at 5% while the false share can sit far below it or far above it.

### First-Principles Mechanism & Misconceptions

#### Why the threshold cannot tell you the false share

Suppose nothing is going on. Then your real result is just one more shuffle. A result gets p below 0.05 only by landing among the most extreme 5% of shuffles, so this happens to nothing-ideas about 5 times in 100.

That reasoning never asks how many ideas are true. It looks only at the bottom branch of the tree (the 900). The false share depends on **both** branches.

#### Worked example: the humming headline

"Humming before an exam raises scores (p = 0.03)."

| Step | What you do | Why |
| --- | --- | --- |
| 1. Judge plausibility | Assume about 40 in 1,000 ideas like this are true | Humming is a long shot. This is a judgement, so state it openly |
| 2. Count real finds | $40 \times 80\% = 32$ | Only true ideas can produce real finds |
| 3. Count false positives | $960 \times 5\% = 48$ | Nothing-ideas still clear the line by luck |
| 4. Find the false share | $48 / (32 + 48) = 60\%$ | The headline is one of the 80 significant results, so they form the denominator |
| 5. State a verdict | "Interesting, but I would not believe it yet" | Among claims like this, more significant results are false than real |

> [!question] Faded example: you finish it  
> A team tests menu changes. Out of 1,000 ideas like theirs, assume **200** are true. Detection rate is 80% and the threshold is 0.05. Real finds are $200 \times 80\% = 160$.
>
> What are the false positives, and what is the false share of significant results?

> [!check]- Answer & Why  
> False positives: $800 \times 5\% = 40$. The 5% applies to the **800 nothing-ideas**, not to all 1,000.
>
> False share: $40 / (160 + 40) = 20\%$. The denominator is every result that cleared the line. So about 1 in 5 of this team's "wins" is luck, four times the 5% many people expect.

#### Boundaries of the tree

- **It describes a batch.** The false share is for all results below the line taken together. A result at p = 0.049 is weaker evidence than that batch average, and one at p = 0.001 is stronger.
- **Plausibility is a judgement.** No study hands it to you. Try a generous value and a stingy one, and see whether your verdict changes.
- **It counts only luck.** It assumes chance is the only way a nothing-idea gets through, and that the shuffles fit how the data arose. Confounding and selection open other doors.
- **"Not significant" does not mean "nothing."** In the first tree, 20 true ideas were missed.

#### Refutation 1: "p < 0.05 means 95% likely to be true"

> [!question] Predict  
> A result has p below 0.05. Using the long-shot row (20 true ideas per 1,000), are 95 in 100 such results real?

> [!check]- Answer & Why  
> **Refute:** Only 16 of 65 are real, about 25 in 100.
>
> **Why the mistake happens:** "5% of nothing-ideas look significant" gets flipped into "5% of significant results are nothing." This is the flipped conditional again.
>
> **Repair:** Read p < 0.05 as "luck alone would rarely do this." Then ask, "How often are claims like this true?"

#### Refutation 2: "A significant association shows cause"

> [!question] Predict  
> Phone owners who use a step-counter app have lower blood pressure than those who do not (p = 0.001). Does the app lower blood pressure?

> [!check]- Answer & Why  
> **Refute:** Not shown. People already keen on their health may both install the app and have lower blood pressure (healthy-user bias, a common cause). Low p makes luck a weak explanation and leaves that fork untouched.
>
> **Repair:** A small p addresses noise only. Check common causes, reverse causation and selection separately.

#### Refutation 3: "A much larger sample would remove the bias"

> [!question] Predict  
> The app study grows from 2,000 people to 200,000, recruited the same way. What happens to the noise, and to the bias?

> [!check]- Answer & Why  
> **Refute:** Noise shrinks, roughly as $1/\sqrt{n}$. Bias stays, because health-keen people are still the ones installing the app.
>
> **Repair:** More data gives a more precise answer to the comparison you set up. If that comparison is unfair, you get a precise wrong answer, often with a tiny p.

### Contrasting Cases

|  | Case A: long shot | Case B: plausible idea | Non-example: unfair comparison |
| --- | --- | --- | --- |
| Claim | Humming raises scores | Appointment reminders reduce no-shows | A physio programme harms recovery |
| p | 0.01 | 0.04 | below 0.001 |
| Main doubt | True ideas of this kind are rare | Less doubt from the base rate | Severe injuries crowd into the programme |
| Verdict | Wait for more evidence | More believable than A, if the comparison is fair | Claim fails |

A has the smaller p, yet B can easily be the safer bet. A p-value cannot rank claims whose starting plausibility differs widely.

#### Inside the non-example

| Recovered | Programme | No programme |
| --- | --- | --- |
| Mild injury | 180 of 200 (90%) | 680 of 800 (85%) |
| Severe injury | 480 of 800 (60%) | 110 of 200 (55%) |
| **Pooled** | **660 of 1,000 (66%)** | **790 of 1,000 (79%)** |

```mermaid
flowchart LR
    S["Injury severity"] --> J["Joins programme"]
    S --> R["Recovery"]
    J --> R
```

The pooled gap is 13 points **against** the programme, far too large for shuffling to produce. Yet within each severity slice, the programme does 5 points **better**. This is Simpson's paradox. The small p correctly says the pooled gap is not luck. It cannot say the gap was caused by the programme.

The within-slice result favours the programme, though unmeasured differences could still remain.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory: the 5% threshold and the false share of significant findings have different denominators. Name each, and say which one changes with plausibility.

> [!check]- Answer & Why  
> The 5% is out of **ideas with nothing going on**. The false share is out of **all significant results**, which mixes real finds with false positives. The false share changes with plausibility because plausibility sets how many real finds enter that mix.

> [!question] 2. Discrimination  
> A study reports p = 0.02. Which statement is justified?
>
> A) There is a 2% chance that nothing is going on.  
> B) If nothing were going on, a gap at least this extreme would arise about 2% of the time.  
> C) There is a 98% chance the treatment caused the gap.

> [!check]- Answer & Why  
> **B.** It starts by assuming nothing is going on and describes the data. A reverses the direction, turning "data, given nothing" into "nothing, given data." C makes the same reversal and also adds a causal claim that no p-value can supply.

> [!question] 3. Transfer: count it  
> A company tries 2,000 website ideas, each in its own A/B test. About 5% of such ideas truly work. Detection rate is 80% and the threshold is 0.05. A manager says, "Our winners are 95% reliable." Judge this.

> [!check]- Answer & Why  
> True ideas: 100, giving 80 real finds. Nothing-ideas: 1,900, giving 95 false positives. False share: $95 / 175$, about **54%**.
>
> The manager is wrong: more than half of the "winners" are luck. The 95% describes how nothing-ideas are screened out, not how reliable the winners are.

> [!question] 4. Transfer: judge a headline  
> "In 120,000 app users, those who switched on dark mode slept longer (p < 0.001). Dark mode improves sleep." Does the causal claim hold?

> [!check]- Answer & Why  
> **Not established.** Luck is an unlikely explanation, but users chose dark mode themselves. People who care about sleep may turn it on and also go to bed earlier (common cause). People with regular evening routines might be more likely to use it (another possible common cause). The large sample shrinks noise and does nothing to make the two groups comparable.

> [!question] 5. Spiral link: the flipped question  
> In court, "a 1 in 10,000 chance of a match if innocent" gets misread as "a 1 in 10,000 chance of innocence." Write the matching pair of statements for p < 0.05, and say what missing ingredient connects them.

> [!check]- Answer & Why  
> What the threshold gives: "If nothing is going on, p falls below 0.05 about 5% of the time."
>
> The misreading: "If p falls below 0.05, there is a 5% chance nothing is going on."
>
> The missing ingredient is the **base rate**: how common true ideas are, just as the court needs to know how many people could have been the source. A frequency tree turns the first statement into an answer to the second question, using that base rate and the detection rate.

### Retention Anchors

**Primitives**

- **Significance threshold:** the line for p, conventionally 0.05.
- **False positive:** clears the line although nothing is going on.
- **Plausibility:** how often ideas of this kind are true.

**Causal edges**

- Rarer true ideas → fewer real finds → larger false share.
- Larger sample → less noise. It does not remove bias.

**Refuted**

- p < 0.05 does **not** mean true, or 95% likely to be true.
- Significant association does **not** mean causation.
- A huge sample does **not** repair an unfair comparison.

**Three questions for any "significant" headline**

1. How believable was this before the study?
2. Could a fork, reverse arrow or filter have made the gap?
3. Which denominator is the speaker using?
