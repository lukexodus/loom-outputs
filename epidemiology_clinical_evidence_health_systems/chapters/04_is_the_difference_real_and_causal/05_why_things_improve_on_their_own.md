## Why Things Improve on Their Own

### Advance Organizer

This chapter asks whether a difference is **real** (more than chance) and **causal** (produced by the thing credited for it). You have already met two threats:

- **Luck:** small groups give averages that wobble a lot (Unit ch00.it05).
- **Confounders:** a third factor, like smoking among coffee drinkers, can create a link that the suspected cause did not produce (Unit ch04.it03).

This unit covers a threat that appears even when you follow **the same people** over time. They felt bad, they tried something, they felt better. The comparison seems airtight, because each person is compared with themselves.

It is not. People usually try things, join programs or get treated **when they are at their worst**, and people at their worst often look better later anyway.

This matters for supplement adverts, clinic success stories, outbreak responses and health-spending proposals that promise savings from your "sickest patients."

> [!question] Entry Prediction  
> A pharmacy holds a screening day and measures the blood pressure of 1,200 people. It flags the 500 with a top number of 150 or higher. (The **top number** is the first figure in a reading such as 150/90.) The flagged people receive **nothing at all** and are measured again a month later.
>
> 1. Will the flagged group's average be higher, lower or the same?
> 2. What about the average of all 1,200?
>
> Write down both answers and one reason before reading on.

> [!check]- Answer & Why  
> **The flagged group will tend to be lower. All 1,200 will average about the same.**
>
> A single reading mixes a person's usual level with the luck of that moment: rushing, stress, a poor night. Picking high readings picks up many people who were having an unusually high moment. That moment does not repeat on schedule. Nothing has happened to the population as a whole.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete booth with invented, simple numbers

Suppose each person has a **usual level**, and each reading adds that day's luck:

- 800 people have a usual level of 130.
- 400 people have a usual level of 150.
- On any day, one quarter read 20 points **low**, half read **at** their usual level, and one quarter read 20 points **high**.

Real blood pressure varies more smoothly than this. The simple version lets you count every person.

#### Step 2: Count who gets through the gate (150 or higher)

| Who is flagged | People | Average first reading | Usual level |
| --- | --- | --- | --- |
| Usual 130, high day | 200 | 150 | 130 |
| Usual 150, ordinary day | 200 | 150 | 150 |
| Usual 150, high day | 100 | 170 | 150 |
| **Whole flagged group** | **500** | **154** | **142** |

On the second visit, luck is dealt **afresh**. Some of the 500 read high, some low, and across the group this cancels out. The group therefore averages its usual level, **142**.

The average fell 12 points, from 154 to 142, with no treatment.

The gate did this. It let in 200 people whose usual level is only 130 because they had a high day. It also left out 100 people with a usual level of 150 who happened to have a low day.

> [!question] Faded Step: the other end of the line  
> Now flag the people who read **130 or lower** on day one. They are:
>
> - 200 people with usual level 130, reading 110
> - 400 people with usual level 130, reading 130
> - 100 people with usual level 150, reading 130
>
> Find this group's average first reading and its expected average next month.

> [!check]- Answer & Why  
> First reading: $(200 \times 110 + 400 \times 130 + 100 \times 130) / 700 \approx 124$.
>
> Next month (usual levels): $(600 \times 130 + 100 \times 150) / 700 \approx 133$.
>
> **This group rises by about 9 points.** The same process runs in reverse, because this gate caught people having low days. The 500 high readers fall, the 700 low readers rise, and the average of all 1,200 stays near 137.

#### Step 3: Name the pattern, then add two more

**Regression to the mean:** when people are picked *because* a measurement was extreme, their next measurement tends to be closer to average. ("Mean" is another word for average, and "regression" here means moving back.) Part of what made the first value extreme was passing luck.

**Natural recovery:** the body or the illness changes for the better over time without the treatment. A common cold clears. Much new back pain eases over several weeks.

These two often act together, but they differ. Regression to the mean comes from **how people were picked** and from luck in the measurement. Natural recovery is a **real change in the illness**.

**Expectation (placebo) response:** people feel or report better because they expect to, or because someone is attending to them. A **placebo** is a dummy treatment, such as a lookalike pill with no active ingredient.

Studies comparing dummy treatment with no treatment have generally found this extra effect to be modest on average. It shows up mainly in things people report, such as pain or nausea, and much less or not at all in directly measured things such as laboratory results. Its size varies between settings and is still debated.

#### Step 4: The invariant rule

As a simplified bookkeeping rule:

$$
\text{change you see} = \text{treatment effect} + \text{regression to the mean} + \text{natural recovery} + \text{expectation} + \text{other changes}
$$

A before-and-after result gives you **one number on the left** and no way to split the right.

The repair is a **concurrent control group**: similar people, picked by the same rule, followed over the **same period** and measured the **same way**, who do not get the treatment being tested. "Concurrent" means at the same time.

```mermaid
flowchart TD
    A["People picked while at their worst"] --> B["Treatment group"]
    A --> C["Concurrent control group"]
    B --> D["Change = drift without treatment + treatment effect"]
    C --> E["Change = drift without treatment"]
    D --> F["Subtract control change from treatment change"]
    E --> F
    F --> G["Estimate of what the treatment added"]
```

In the diagram, **drift without treatment** means everything that would have happened anyway. If both groups share it, subtracting removes it.

$$
\text{estimated effect} = \text{change with treatment} - \text{change in control}
$$

What the control group receives decides what gets subtracted:

| Control group gets | The difference between groups contains |
| --- | --- |
| Nothing extra | Active treatment effect **plus** expectation |
| A lookalike dummy | Active treatment effect beyond expectation |

#### Worked Example: "Knee pain fell 40%!"

A cream is advertised with the claim that users' pain fell 40%. Pain is scored from 0 (none) to 10 (worst). Suppose a study enrolled people during a bad spell and followed three similar groups for four weeks.

| Group | Start | End | Fall |
| --- | --- | --- | --- |
| Real cream | 8.0 | 4.8 | 3.2 |
| Dummy cream | 8.0 | 5.2 | 2.8 |
| No cream | 8.0 | 6.0 | 2.0 |

1. **Check the advert's arithmetic.** $3.2 / 8.0 = 40\%$. The figure is correct, but it describes a change, not an effect.
2. **Find the drift.** The no-cream group fell 2.0 points. *Why it matters:* this is what bad spells did without any cream, through regression to the mean and natural recovery.
3. **Find the expectation response.** $2.8 - 2.0 = 0.8$. *Why:* dummy and no-cream groups differ in whether people thought they might be getting help.
4. **Find what the active ingredient added.** $3.2 - 2.8 = 0.4$. *Why:* both groups rubbed in a cream and expected something.
5. **State the result.** The ingredient added about **0.4 points out of 10**, not 3.2.
6. **Check luck.** You would still want a confidence interval around 0.4, the range of effects reasonably compatible with the data. In a small study, 0.4 could easily be wobble.

Note also that the dummy group's whole 2.8-point fall is **not** the placebo response. Most of it (2.0) happened with no cream at all.

#### Faded Example: an insurer's savings claim

> [!question] Your turn  
> An insurer enrolls its 200 costliest members from last year in a coaching program. Average yearly cost per member falls from $20,000 to $12,000. The program costs $1,500 per member. The vendor claims savings of $8,000 each.
>
> A concurrent group of similarly costly members without coaching went from $20,000 to $13,000.
>
> 1. What did the program plausibly save per member?
> 2. After the fee, what is the net result for all 200?

> [!check]- Answer & Why
>
> 1. Program fall: $8,000. Control fall: $7,000. **Estimated saving: $1,000 per member.** The other $7,000 happened without coaching, because last year's costliest members include many who had a one-off bad year, such as a major operation or accident.
> 2. $1{,}000 - 1{,}500 = -500$ per member, so a **net loss of $100,000** across 200 members.
>
> A proposal that looked like a large saving costs money on this estimate. The health benefit of coaching is a separate question to judge.

### First-Principles Mechanism & Misconceptions

#### Why the drift happens

An extreme reading is usually a somewhat unusual **person** on an unusually bad **day**. The person stays; the day does not.

Regression to the mean is **stronger** when:

- the measurement swings a lot from day to day (pain, mood, blood pressure);
- the entry gate is more extreme ("the worst 5%" rather than "the worse half").

It is **weaker** when people are picked using the average of several readings, because good and bad moments partly cancel before anyone passes the gate.

A **bigger group does not remove it.** Enrolling 50,000 high readers instead of 500 gives a steadier estimate of the fall, but the fall is still there.

It is not a force pushing people toward average. In the booth, nobody's usual level changed.

#### Boundary conditions

- **Not every illness drifts toward better.** Some steadily worsen. There, a treated group that stays level might be benefiting. A control group reveals this too.
- **A before-and-after change does not show the treatment failed.** It may work. That comparison alone cannot say how much.
- **Sometimes the untreated course is very well known.** If a condition almost never improves by itself, and improvement is large and fast after treatment, the case is much stronger. You are still comparing with what happens without treatment.
- **A control group is only as good as its similarity.** If people choose whether to join, motivation or health can differ between groups. That is the confounder problem again.

#### Misconception: "I felt better after trying it, so it worked"

> [!question] Predict  
> A friend has had a sore throat for three days, takes a herbal lozenge on the worst day, and is fine two days later. She says, "It works. I felt it." What can you conclude about the lozenge?

> [!check]- Answer & Why  
> **Refute:** Her improvement is real, but it does not identify the cause. Sore throats commonly clear within about a week without treatment. She also started on her worst day and expected relief.
>
> **Repair:** Ask, "What happens to similar people, starting on a similar day, who do not take it?" One person cannot live both versions of the same week, so her experience cannot answer this.

The same trap affects screening. Someone flagged at a booth, given advice and found lower next month has not shown that the screening helped. A fall in a reading is also far from proof that screening saves lives. That claim needs deaths compared with a similar unscreened group.

### Contrasting Cases

#### The outbreak curve

Officials often act when cases are highest. Outbreaks also tend to peak and fall on their own, as fewer people remain to infect and people change their habits without being told.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" style="width:100%;max-width:640px;height:auto">  
<title>Outbreak curve with a measure introduced at the peak (svg_diagram)</title>  
<line x1="60" y1="280" x2="610" y2="280" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="280" x2="60" y2="45" stroke="currentColor" stroke-width="1.5" />  
<line x1="300" y1="45" x2="300" y2="280" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" />  
<path d="M60,270 C150,262 220,80 300,80 C380,80 440,240 600,258" fill="none" stroke="currentColor" stroke-width="3" />  
<path d="M300,80 C380,50 470,130 600,230" fill="none" stroke="`#d9662b`" stroke-width="2.5" stroke-dasharray="8 6" />  
<text x="300" y="32" text-anchor="middle" font-size="13" fill="currentColor">Measure starts at the peak</text>  
<text x="405" y="72" font-size="13" fill="`#d9662b`">Unseen path if the measure helped</text>  
<text x="310" y="235" font-size="13" fill="currentColor">Observed cases</text>  
<text x="310" y="253" font-size="13" fill="currentColor">(same path if it did nothing)</text>  
<text x="335" y="305" text-anchor="middle" font-size="13" fill="currentColor">Weeks</text>  
<text x="30" y="165" text-anchor="middle" font-size="13" fill="currentColor" transform="rotate(-90 30 165)">New cases per week</text>  
<text x="610" y="322" text-anchor="end" font-size="11" fill="currentColor">Illustrative shapes (svg_diagram)</text>  
</svg>

The solid curve falls after the measure. That fall fits **both** stories: the measure did nothing, or it pulled cases below a higher path you never see. A concurrent control group is a stand-in for that unseen path.

#### Side by side

| Case | What happened | Main rival explanation | What would help settle it |
| --- | --- | --- | --- |
| New back pain, new stretches | Pain eased over weeks | Natural recovery | Similar new back pain without the stretches |
| High booth reading, herbal tea | Next reading lower | Regression to the mean | Similar high readers without the tea |
| Nausea, new wristband | Reports less nausea | Expectation, plus passing nausea | A lookalike dummy band |
| **Non-example:** all 1,200 measured twice, no one picked out | Average stays about the same | No regression to the mean, because no extreme group was picked | Nothing to explain |
| **Contrast:** treated fall 12, concurrent controls fall 4 | Treated improved more | Chance or unlike groups remain possible | The 8-point gap, its confidence interval and a check of group similarity |

#### A real case

In Camden, New Jersey, a program gave intensive care coordination to patients with repeated hospital stays. They were enrolled while in hospital. Their hospital use fell afterward, which looked like success.

Researchers also followed similar patients who did not get the program. The study, published in the *New England Journal of Medicine* in 2020, included 800 patients. Within 180 days, about **62 in 100** were readmitted to hospital **in each group**.

The fall after enrollment was not evidence that the program caused it. This result concerns one program and its measured outcomes, not every form of care coordination.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a group selected for bad scores tends to score better later. Would selecting ten times as many people by the same rule prevent this?

> [!check]- Answer & Why  
> A bad score mixes a person's usual level with passing bad luck. Selecting bad scores collects an above-average share of bad luck, which tends not to repeat, so the next average moves toward the overall average.
>
> **More people would not prevent it.** The same selection rule collects the same kind of bad luck. A larger group only measures the drift more precisely.

> [!question] 2. Discrimination  
> Three similar groups start with a pain score of 6. After a month:
>
> - No treatment: 4.5
> - Dummy pill: 4.0
> - Real pill: 4.0
>
> How much of the real-pill group's improvement is drift, expectation and active ingredient?

> [!check]- Answer & Why
>
> - **Drift** (regression to the mean and natural recovery): $6 - 4.5 = 1.5$ points.
> - **Expectation:** $4.5 - 4.0 = 0.5$ points.
> - **Active ingredient:** $4.0 - 4.0 = 0$ points.
>
> Users of the real pill truly improved by 2 points, yet these results show no added benefit from its ingredient. These data cannot split the 1.5 into its two kinds of drift. A confidence interval would show how large an ingredient effect could still be compatible with the results.

> [!question] 3. Novel transfer  
> A health office sends trainers to 10 clinics that had the most infections last month, 200 in total. This month they have 140. Another 10 similarly bad clinics, not yet visited, went from 200 to 150.
>
> What would a before-and-after report claim, and what is your estimate?

> [!check]- Answer & Why  
> The report would claim 60 fewer infections, a 30% fall. The unvisited clinics fell by 50 without training, so the **estimated training effect is 10 infections**, or 5 percentage points of the starting count (30% minus 25%).
>
> Clinics, like people, can be picked during an unusually bad month. Before trusting even the 10, check how clinics ended up in each set, whether both counted infections the same way, and whether 10 could be chance.

> [!question] 4. Spiral link to luck and small groups  
> A ranking lists clinics by the share of patients who recovered last month. One clinic treats about 5 such patients a month and another about 500. Both have the same true long-run quality. Which is more likely to appear at the very bottom, and what would you expect next month if it does?

> [!check]- Answer & Why  
> **The 5-patient clinic.** One patient shifts its share by 20 percentage points, so its results wobble widely and reach both the top and bottom more often.
>
> If it lands at the bottom, expect a result nearer its long-run level next month, without any change in care. Unit ch00.it05 explains the wobble; regression to the mean is what you see after **selecting** an extreme result from it.

### Retention Anchors

**Primitives**

- **Regression to the mean:** extreme picks tend to look less extreme next time.
- **Natural recovery:** the illness improves without the treatment.
- **Expectation (placebo) response:** expecting help or receiving attention changes how people feel or report.
- **Concurrent control group:** similar people, same entry rule, same period, same measurement, without the tested treatment.

**Causal edges**

- Enrolled at worst → improvement likely even without effective treatment.
- More day-to-day luck or a more extreme gate → more regression to the mean.
- Treatment change minus control change → estimated effect, if the groups are comparable.

**Refuted misconceptions**

- "I felt better, so it worked." Feeling better shows change, not its cause.
- "A big group fixes it." Size reduces wobble, not selection-driven drift.
- "The whole placebo-group improvement is placebo." Much of it may have happened with no treatment.
- "Spending or cases fell after we acted, so we caused it." Ask what happened in a comparable group that was not acted on.

**One question to carry:** *Compared with what would have happened anyway?*
