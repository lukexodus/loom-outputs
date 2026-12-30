## Audit an Unseen Study

### Advance Organizer

**Goal.** Given a study summary you have never seen, you will write a five-line verdict on the question asked, the absolute effect, the uncertainty, the main bias threats, and whether it should change a decision for a particular group.

**What you bring:**

- **Better Number, Better Life?** A surrogate endpoint (a stand-in measure, such as a blood reading) can improve while nothing patients care about improves.
- **Weighing a Body of Evidence.** Certainty of evidence is how far you should trust an estimate, given bias, precision, consistency, fit to your situation and possibly missing studies.
- **Rewrite the Headline, Unaided.** A relative claim becomes usable once you restate it per 1,000 people, with a starting risk and a time period.

**When to use this procedure:** whenever someone wants a study, test or programme to change what a person or an organisation does.

All studies in this unit are **invented for practice**. Their numbers say nothing about real treatments.

### The Study on Your Desk

> **Headline:** "New pill cuts heart trouble by 30%!"
>
> 8,000 adults aged 50–70 with high blood pressure and no previous heart attack were randomly assigned to Pill N or an identical-looking placebo, on top of usual care, for 4 years. The maker of Pill N paid for the trial.

> [!question] Entry Prediction  
> One friend says, "The company paid for it, so ignore it." Another says, "It was randomised and shows 30%, so take it." Where does each go wrong?

> [!check]- Answer & Why  
> **The first friend** treats one warning sign as proof that the result is false. Company funding is a conflict of interest, a reason to inspect the design and reporting closely. It does not by itself tell you the pill does nothing.
>
> **The second friend** accepts a number with no baseline, no list of what counts as "heart trouble", and no harms. "30% fewer" could mean 300 fewer people per 1,000 or 3 fewer. Randomisation protects the comparison, but it cannot make the outcome important or the benefit large for you.

### Conceptual Why + Worked Example

#### Why the question comes first

A number answers only the question the study asked. "30% fewer" means different things for different people, compared with different alternatives, counting different events.

**Question framing** means naming four things before reading any result. The initials are often written PICO.

| Part | Ask | Why it matters |
| --- | --- | --- |
| **P**opulation | Who was studied? | Sets the baseline risk and who the result fits |
| **I**ntervention | What exactly was done? | A dose, a test, or a whole programme |
| **C**omparator | Compared with what? | Beating nothing is easier than beating good usual care |
| **O**utcome | What was counted, over how long? | Separates what patients feel from stand-ins |

#### Why the verdict has a fixed shape

A **structured evidence verdict** is a short written judgement with the same five lines every time. The fixed shape stops a vivid detail, such as a big percentage or a suspicious sponsor, from deciding everything.

```mermaid
flowchart TD
    A["1. Question<br/>P, I, C, O and time"] --> B["2. Absolute effect<br/>benefit and harm per 1,000"]
    B --> C["3. Uncertainty<br/>range of compatible effects"]
    C --> D{"4. Each threat:<br/>could it explain<br/>the whole result?"}
    D -- "Yes" --> E["Effect not established<br/>certainty drops sharply"]
    D -- "No" --> F["Note direction and size<br/>adjust trust"]
    E --> G["5. Decision for a named group"]
    F --> G
```

#### The full results

Each person is counted once, by their first event. The main outcome was planned and registered in advance. It was a composite (several events counted as one): heart attack, death from heart disease, or hospital admission for chest pain. All participants were analysed in their assigned group (intention-to-treat). Outcomes were missing for 80 people in each group.

| Outcome over 4 years | Pill N (4,000) | Placebo (4,000) |
| --- | --- | --- |
| **Composite** | **280** | **400** |
| Heart attack | 100 | 120 |
| Death from heart disease | 40 | 40 |
| Chest pain admission | 140 | 240 |
| Harm: dizzy fall needing medical care | 60 | 20 |

#### Line 1: Question

In adults aged 50–70 with high blood pressure and no previous heart attack **(P)**, does daily Pill N **(I)**, compared with placebo plus usual care **(C)**, reduce the three-part heart outcome over 4 years **(O)**?

*Why:* this wording already shows that the study says nothing direct about 35-year-olds, or about Pill N against another medicine.

#### Line 2: Absolute effect

Divide each count by 4 to get a number per 1,000.

| Per 1,000 over 4 years | Pill N | Placebo | Difference |
| --- | --- | --- | --- |
| Composite | 70 | 100 | 30 fewer |
| Heart attack | 25 | 30 | 5 fewer |
| Heart death | 10 | 10 | 0 |
| Chest pain admission | 35 | 60 | 25 fewer |
| Dizzy fall | 15 | 5 | 10 more |

The relative risk reduction is $30/100 = 30\%$, so the headline's arithmetic is correct. The number needed to treat is $1000/30 = 33.3$, rounded up to 34. The number needed to harm is $1000/10 = 100$.

*Why:* 25 of the 30 prevented events are chest pain admissions. The composite is real, but "heart trouble" invites you to picture heart attacks and deaths.

#### Line 3: Uncertainty

A 95% confidence interval gives a range of effects reasonably compatible with the data.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 240" role="img" aria-label="Benefit estimates with confidence intervals (svg_diagram)" width="100%" fill="currentColor" stroke="currentColor" font-family="sans-serif" font-size="13">  
<title>Benefit estimates with 95% confidence intervals (svg_diagram)</title>  
<text x="10" y="22" stroke="none" font-weight="bold">Pill N: benefit and 95% interval (svg_diagram)</text>  
<line x1="280" y1="38" x2="280" y2="190" stroke-dasharray="5 4" stroke-width="1.5" />  
<text x="286" y="44" stroke="none">no effect</text>  
<text x="10" y="70" stroke="none">Composite (18 to 42)</text>  
<line x1="424" y1="66" x2="616" y2="66" stroke-width="3" />  
<circle cx="520" cy="66" r="6" />  
<text x="10" y="115" stroke="none">Heart attack (−2 to 12)</text>  
<line x1="264" y1="111" x2="376" y2="111" stroke-width="3" />  
<circle cx="320" cy="111" r="6" />  
<text x="10" y="160" stroke="none">Heart death (−4 to 4)</text>  
<line x1="248" y1="156" x2="312" y2="156" stroke-width="3" />  
<circle cx="280" cy="156" r="6" />  
<line x1="200" y1="190" x2="640" y2="190" stroke-width="1" />  
<g stroke="none" text-anchor="middle">  
<text x="200" y="208">−10</text><text x="280" y="208">0</text><text x="360" y="208">10</text><text x="440" y="208">20</text><text x="520" y="208">30</text><text x="600" y="208">40</text>  
<text x="420" y="230">Events prevented per 1,000 over 4 years</text>  
</g>  
</svg>

For dizzy falls, the interval is about 6 to 14 **more** per 1,000.

*Why:* the composite benefit and the harm are clearly separated from "no effect". The heart attack and death results are not. That means "not shown", which is different from "shown to be zero".

#### Line 4: Bias threats

For each concern, ask which way it pushes, how much, and whether it could explain the whole result.

| Check | Finding | Effect on trust |
| --- | --- | --- |
| Random, concealed allocation | Done | Known and unknown confounders are balanced on average |
| Blinding | Done, though dizziness might reveal who got the pill | [Inference] A small risk, mainly for admission decisions |
| Missing outcomes | 20 per 1,000 in each group | Cannot erase the composite benefit (see below) |
| Composite outcome | Driven by chest pain | Headline sounds more important than the result is |
| Company funding | Present; main outcome matched registration | Stay alert; independent confirmation would help |

**Stress test for missing data:** suppose all 80 missing Pill N users had an event and none of the 80 missing placebo users did. Pill N would have 360 events, or 90 per 1,000, against 100. The benefit shrinks from 30 to 10 but does not vanish.

**Certainty:** [Inference] moderate for the composite, lower for heart attacks and deaths.

#### Line 5: Decision for a named group

**Adults like those in the trial:** reasonable to offer as an informed choice, not something everyone must take. Per 1,000 over 4 years, expect about 25 fewer chest pain admissions and 10 more dizzy falls. A heart attack benefit is uncertain, and no reduction in heart deaths was shown.

**A lower-risk group** with a composite baseline of 20 per 1,000: if the 30% relative reduction stays constant, the benefit is $20 \times 0.30 = 6$ per 1,000. [Inference] If the harm stays near 10 per 1,000, do not adopt it on this evidence. These people were not studied, so both assumptions are doubtful.

*Why:* the same relative effect produces a different personal benefit at a different baseline risk. A relative risk is not your benefit.

### Faded Example

> [!question] Complete the verdict  
> **Study:** 20,000 adults aged 70+ were followed for 5 years. 5,000 had chosen to take Supplement K and 15,000 had not. Hip fractures occurred in 150 users and 750 non-users. Headline: "Supplement cuts hip fractures by 40%."
>
> Results split by walking ability at the start:
>
| Group | Users: fractures / people | Non-users: fractures / people |
| --- | --- | --- |
| Could walk 1 km | 80 / 4,000 | 165 / 7,500 |
| Could not | 70 / 1,000 | 585 / 7,500 |
>
> After adjusting for walking ability, age and smoking, the authors report a risk ratio of 0.90 (95% interval 0.75 to 1.07).
>
> 1. **Question:** In adults 70+, does choosing to take K, compared with ______, change ______ over ______?
> 2. **Absolute effect:** overall ___ vs ___ per 1,000. Walkers ___ vs ___. Non-walkers ___ vs ___.
> 3. **Uncertainty:** the adjusted interval means ______.
> 4. **Threats:** the main one is ______ because ______. It pushes the result ______.
> 5. **Decision:** ______.

> [!check]- Answer & Why
>
> 1. **Question:** compared with not taking K, does it change hip fractures over 5 years?
> 2. **Absolute effect:** overall 30 vs 50 per 1,000 (20 fewer). Walkers 20 vs 22 (2 fewer). Non-walkers 70 vs 78 (8 fewer). *Why split:* 80% of users could walk 1 km, against 50% of non-users. Walking ability is linked to both taking K and breaking a hip, so it is a confounder.
> 3. **Uncertainty:** the data are compatible with anything from 25% fewer fractures to 7% more. A benefit is not established.
> 4. **Threats:** confounding and the healthy-user effect. They made K look better: the reduction fell from 40% to about 10% after accounting for measured differences. Unmeasured habits could explain the rest. This is the coffee-and-smoking problem again.
> 5. **Decision:** do not recommend K to prevent hip fractures on this study. Certainty is low. Harms were not reported.
>
> The study is still useful. It suggests the 40% claim is far too high and that a randomised trial is needed to test whether any benefit remains.

### Boundary Conditions & Failure Modes

#### When the five lines need adjusting

| Situation | What changes |
| --- | --- |
| No baseline or counts reported | Write "absolute effect cannot be judged". Do not invent a baseline. |
| Test accuracy claim | Work out predictive values at the real pre-test probability. Accuracy alone does not show patients end up better. |
| Screening survival claim | Survival from diagnosis can rise through lead time, length-time bias or overdiagnosis. Ask for deaths. |
| No concurrent control group | Regression to the mean, natural recovery and expectation could produce the change. |
| Subgroup found after the fact | Treat it as an idea to test, since it may be a mirage. |
| Review or meta-analysis | Judge the included studies and look for publication bias. Pooling does not remove their biases. |
| Hazard ratio only | Do not read it as a ratio of total risks. Ask for survival curves or absolute risks at a stated time. |

#### "I found a flaw, so the study is worthless"

This is the most tempting shortcut. Nearly every study has a limitation. Your job is to measure what it does:

- **Direction:** does it make the effect look larger, smaller, or is that unclear?
- **Size:** could it move the result a little or a lot?
- **Reach:** does it affect every outcome equally? Lack of blinding matters more for reported pain than for death.

Some flaws are fatal to a particular claim. Others only lower certainty. State which, and why.

A larger sample narrows the confidence interval, but it does **not** remove bias. A huge confounded study can be very precisely wrong.

Finally, evidence cannot choose values for people. Whether 25 fewer admissions justify 10 more falls depends partly on what those events mean to the person facing them.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the knee injection  
> 200 adults with long-term knee pain were randomly assigned, 100 each, to a new injection or to usual exercise advice. Everyone knew their group. After 6 months, people said whether they had improved.
>
> - Injection: 40 did not return. Of the 60 who did, 45 improved.
> - Advice: 10 did not return. Of the 90 who did, 40 improved.
>
> The advert says: "31 percentage points more patients improved (95% interval 16 to 46)." The clinic selling the injection ran the study.
>
> Write all five lines for an adult with knee pain deciding whether to pay for it.

> [!check]- Answer & Why
>
> 1. **Question:** in adults with long-term knee pain, does the injection, compared with exercise advice, increase self-reported improvement at 6 months?
> 2. **Absolute effect:** the advert compares only those who returned (750 vs 444 per 1,000). Counting everyone randomised, and treating missing people as not improved, gives 450 vs 400, or **50 more per 1,000**. The number needed to treat would be 20. Harms are not reported.
> 3. **Uncertainty:** the advert's interval covers returners only. For the all-randomised figures it is about 90 fewer to 190 more per 1,000, so no benefit is established.
> 4. **Threats:** uneven loss to follow-up (400 vs 100 per 1,000) could account for most of the advertised gap. No blinding plus self-report lets expectation raise the injection result. The seller has a conflict of interest. Counting missing people as not improved is an assumption, but the conclusion's dependence on it is itself a warning.
> 5. **Decision:** low certainty. Do not pay for it on this evidence. A blinded comparison with complete follow-up could change the verdict.

> [!question] Transfer: a financing proposal  
> A health board is asked to pay for yearly cancer scans for **all adults 40+**. The company writing the proposal would be paid for every scan.
>
> - The scan has 90% sensitivity and 92% specificity.
> - "Five-year survival after diagnosis is 80% with screening and 40% without."
> - A trial of 100,000 adults aged 55–74 **with a strong family history** found 4 vs 5 deaths from this cancer per 1,000 over 10 years (interval for the difference: 0.2 to 1.8 fewer). Deaths from all causes were 80 vs 80 per 1,000.
> - At a scan, 5 per 1,000 in the trial group have the cancer. In all adults 40+, it is 1 per 1,000.
> - Without screening, the 10-year risk of dying of this cancer in all adults 40+ is 1 per 1,000.
>
> Give your verdict, including what a positive scan means in each group and any incentive problem.

> [!check]- Answer & Why  
> **Question:** does yearly scanning, compared with no scanning, reduce deaths over 10 years? The trial asked this about a high-risk group, while the proposal covers everyone 40+.
>
> **What a positive scan means**, per 10,000 people scanned once:
>
| Group | True positives | False positives | Chance a positive is cancer |
| --- | --- | --- | --- |
| High risk | 45 | 796 | About 5% |
| All 40+ | 9 | 799 | About 1% |
>
> **Absolute effect:** in the high-risk group, 1 fewer cancer death per 1,000 over 10 years, so the number needed to screen is 1,000. "20% fewer" describes the same result. In all adults 40+, a constant relative effect would give 0.2 fewer per 1,000, or a number needed to screen of 5,000. That is an extrapolation.
>
> **Uncertainty and threats:** the high-risk benefit could be quite small (0.2) or larger (1.8). The survival comparison should not count as evidence of benefit, because lead time, length-time bias and overdiagnosis can all inflate it. Unchanged all-cause deaths neither proves nor disproves a 1 per 1,000 difference against a total of 80. Overdiagnosis and follow-up harms are missing.
>
> **Incentive flaw:** pay per scan rewards more scanning, whether or not people benefit. The person scanned is not the payer and may not know enough to decline. This is unlike an ordinary purchase by an informed buyer who can walk away.
>
> **Decision:** do not fund the proposal as written. Consider offering scans to the high-risk group as an informed choice, after counting harms: about 80 false alarms per 1,000 on each round. Ask for an independent review and payment that does not grow simply with scan numbers. Screening does not always save lives, and finding more disease is not the same as preventing deaths.

### Retention Anchors

**Decision triggers**

- A percentage with no starting risk: ask "Out of how many, over how long?"
- "Survival improved": ask "Did deaths fall?"
- "Patients who chose it did better": ask "How else did they differ?"
- A positive test: ask "What was the chance before testing?"

**Invariants**

- Frame the question before judging the answer.
- Report benefits and harms on the same scale, such as per 1,000 over the same period.
- Random variation and bias are separate problems.
- A verdict is for a named group, because baseline risk changes the benefit.

**Error traps**

- One flaw does not automatically make a study worthless.
- "Not shown" does not mean "shown to have no effect".
- A significant composite does not show that every part improved.

**The five lines to carry:** Question, Absolute effect, Uncertainty, Threats, Decision.
