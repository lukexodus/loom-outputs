## Risk Over Time: Survival Curves and Hazard Ratios

### Advance Organizer

You can already turn "cuts your risk in half" into head counts: how many per 100 had the event with and without treatment, over a stated time. But many studies watch people for years, and the head counts **change depending on when you look**. Their reports often give one summary number, the **hazard ratio**.

This unit answers three questions:

1. How do you count fairly when people were watched for different lengths of time?
2. How do you read two falling curves as head counts and as time?
3. What does a hazard ratio say, and what does it not say?

**Refresher:** adding takes away the same *amount* each step. Multiplying takes away the same *share* of what is left.

All trials in this unit are **invented for teaching**. Their numbers illustrate the arithmetic and are not evidence about any real treatment.

> [!question] Entry Prediction  
> A headline says: "New heart drug: hazard ratio for death 0.75."
>
> 1. Will a person taking it live 25% longer?
> 2. Out of 100 people taking it, are 25 deaths prevented?
>
> Commit to yes, no, or "can't tell" for each.

> [!check]- Answer & Why  
> **Neither follows.** A hazard ratio compares how *fast* deaths happen among people who are still alive. It is not an amount of extra lifetime, and it is not a count of people saved. You will see both failures with numbers below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: People are watched for different lengths of time

A trial follows five people for up to 5 years.

| Person | What happened | Years watched |
| --- | --- | --- |
| Ana | Alive when the study ended | 5 |
| Ben | Died at year 2 | 2 |
| Carla | Moved away at year 3, alive when last seen | 3 |
| Dan | Died at year 4 | 4 |
| Ella | Joined late, alive when the study ended | 1 |

"2 of 5 died" treats Ella's 1 year like Ana's 5. Instead, count **all the time people were watched while the event could still happen to them**.

- **Add the time:** $5+2+3+4+1 = 15$ **person-years**. One person-year is one person watched for one year.
- **Count the events:** 2 deaths.
- **Divide:** $2 \div 15 = 0.133$, or about **13 deaths per 100 person-years**.

This is a **person-time rate**:

$$
\text{person-time rate}=\frac{\text{number of events}}{\text{total time watched while at risk}}
$$

Carla still contributes her 3 years. We know she was alive for them, so throwing her away would waste real information.

**Limit:** 100 people watched for 1 year and 10 people watched for 10 years both give 100 person-years. Pooling them is fair only if the speed of events is similar across that time.

> [!question] Faded Example  
> The drug group had 18 deaths in 480 person-years. The comparison group had 30 deaths in 600 person-years. Find both rates per 100 person-years, then divide drug by comparison. Why not just divide 18 by 30?

> [!check]- Answer & Why  
> Drug: $18/480 \times 100 = 3.75$. Comparison: $30/600 \times 100 = 5.0$. Ratio: $3.75/5.0 = 0.75$.
>
> Dividing 18 by 30 gives 0.60, which makes the drug look better than it is. The drug group was also watched for less time, so it had less time in which to collect deaths.

#### Step 2: Draw who is still left

**Trial A** puts 1,000 seriously ill people in each group, assigned by chance. One group gets a new drug and the other a dummy pill (the comparison group).

Each year, **20% of those still alive** die in the comparison group and **15%** in the drug group. Nobody leaves early.

| End of year | Alive, comparison | Alive, drug | Extra alive with drug (per 1,000) |
| --- | --- | --- | --- |
| 0 | 1,000 | 1,000 | 0 |
| 1 | 800 | 850 | 50 |
| 2 | 640 | 723 | 83 |
| 3 | 512 | 614 | 102 |
| 4 | 410 | 522 | 112 |
| 5 | 328 | 444 | 116 |
| 10 | 107 | 197 | 90 |
| 20 | 12 | 39 | 27 |

A **survival curve** plots the share still free of the event at each moment. "Survival" is the usual name even when the event is not death, such as a first asthma attack.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Trial A survival curves (svg_diagram)</title>  
<text x="70" y="20" fill="currentColor" font-size="15" font-weight="bold">Trial A: percent still alive (svg_diagram)</text>  
<path d="M70 40 V340 H590" fill="none" stroke="currentColor" stroke-width="1.5" />  
<g fill="currentColor" text-anchor="end"><text x="62" y="44">100</text><text x="62" y="119">75</text><text x="62" y="194">50</text><text x="62" y="269">25</text><text x="62" y="344">0</text></g>  
<g fill="currentColor" text-anchor="middle"><text x="70" y="358">0</text><text x="174" y="358">2</text><text x="278" y="358">4</text><text x="382" y="358">6</text><text x="486" y="358">8</text><text x="590" y="358">10</text><text x="330" y="380">Years since joining the trial</text></g>  
<path d="M70 190 H232" stroke="currentColor" stroke-dasharray="2 4" fill="none" />  
<polyline points="70,40 122,85 174,123 226,156 278,183 330,207 382,227 434,244 486,258 538,270 590,281" fill="none" stroke="`#1c7ed6`" stroke-width="3" />  
<polyline points="70,40 122,100 174,148 226,186 278,217 330,242 382,261 434,277 486,290 538,300 590,308" fill="none" stroke="`#e8590c`" stroke-width="3" stroke-dasharray="8 4" />  
<path d="M226 156 V186 M220 156 H232 M220 186 H232" stroke="currentColor" stroke-width="2" fill="none" />  
<path d="M232 190 H293 M232 184 V196 M293 184 V196" stroke="currentColor" stroke-width="2" fill="none" />  
<path d="M298 112 L229 166" stroke="currentColor" fill="none" />  
<text x="302" y="100" fill="currentColor">Vertical gap at year 3:</text>  
<text x="302" y="117" fill="currentColor">102 more alive per 1,000</text>  
<path d="M190 252 L260 194" stroke="currentColor" fill="none" />  
<text x="82" y="268" fill="currentColor">Horizontal gap at 50%:</text>  
<text x="82" y="285" fill="currentColor">about 1.2 years</text>  
<path d="M420 160 H450" stroke="`#1c7ed6`" stroke-width="3" /><text x="458" y="164" fill="currentColor">Drug</text>  
<path d="M420 182 H450" stroke="`#e8590c`" stroke-width="3" stroke-dasharray="8 4" /><text x="458" y="186" fill="currentColor">Comparison</text>  
</svg>

Read the picture in two directions.

| Direction | Question it answers | In Trial A |
| --- | --- | --- |
| **Vertical** (pick a time) | How many more people are event-free by then? | At 3 years: $614-512=102$ per 1,000 |
| **Horizontal** (pick a share) | How much later does the group fall to that share? | At 50%: about 3.1 vs 4.3 years |

**Worked example, vertical reading at 3 years**

1. Read both curves at the same time: 614 and 512 alive.
2. Subtract: 102 per 1,000. This is the absolute risk reduction, about 10 per 100.
3. Find the number needed to treat: $1{,}000 \div 102 \approx 10$. About 10 people take the drug **for 3 years** for one more to be alive at year 3.

The time must be stated, because a different year gives a different answer.

**Horizontal reading:** the time when a curve reaches 50% is the **median** time. Half the group has had the event by then. It describes the group, not what any one person will gain.

> [!question] Faded Example: read year 5  
> Using the table, find the extra number alive per 1,000, the number needed to treat, and the ratio of 5-year death risks (drug ÷ comparison).

> [!check]- Answer & Why  
> Extra alive: $444-328=116$ per 1,000. Number needed to treat: $1{,}000/116 = 8.6$, rounded up to **9 over 5 years**. Deaths are $1{,}000-444=556$ and $1{,}000-328=672$, so the risk ratio is $556/672 = 0.83$.
>
> Notice that 0.83 is not 0.75. The yearly speeds differ by a factor of 0.75, but the *total* who have died by year 5 does not.

#### When people leave early

Suppose year 2 begins with 800 alive, but 100 of them have moved away. They are **censored**: we lost sight of them before any event. If 140 of the remaining 700 die, the share dying is $140/700 = 20\%$, and the curve steps from 80% to $80 \times 0.80 = 64\%$.

This is fair only if those who left were much like those who stayed. If the sickest people drop out, the curve looks better than the truth.

#### Step 3: The abstract rule

The **hazard** is the speed of events *right now*: the share of those still event-free who have the event in the next short slice of time.

A person-time rate is like your average speed over a trip. A hazard is like the speedometer reading at one moment.

$$
\text{hazard ratio (HR)}=\frac{\text{hazard in the treated group}}{\text{hazard in the comparison group}}
$$

$$
\text{share event-free after a slice}=\text{share before}\times(1-\text{share having the event in that slice})
$$

In Trial A, $15\% \div 20\% = 0.75$ in every year. We use one-year slices to keep the arithmetic small. Real analyses use very short slices and software to estimate one overall hazard ratio, so their arithmetic is not this exact.

| Hazard ratio for an event | Meaning |
| --- | --- |
| Below 1 | Events arrive more slowly in the treated group |
| 1 | Events arrive at the same speed |
| Above 1 | Events arrive faster in the treated group |

Check what the event is. For death, below 1 is good. For *recovery*, above 1 is good.

---

### First-Principles Mechanism & Misconceptions

#### Why the gap grows and then shrinks

```mermaid
flowchart LR
    A["Alive at start of year"] -->|"more alive, more deaths"| D["Deaths this year"]
    D -->|"fewer alive next year"| A
    H["Hazard: share of the living who die"] -->|"sets the share"| D
    R["Drug: hazard times 0.75"] -->|"lowers"| H
```

This is a **balancing loop**: deaths shrink the pool, so later there are fewer people who can die. Survivors are *multiplied* by a share each year, so the curve drops steeply at first and then flattens.

The drug keeps more people alive, so its smaller hazard applies to a larger pool. In year 6 of Trial A, about **66** comparison patients die and about **67** drug patients die. The drug is still working, with 15% dying against 20%. It simply has more people left.

This is why a hazard divides by those **still at risk**, not by everyone who started. It is also why the gap must eventually shrink when the event is death: the drug delays it but does not remove it.

#### Misconception 1: "HR 0.75 means people live 25% longer"

> [!question] Predict  
> **Trial B** also has a hazard ratio of 0.75 in every year, but the illness gets much more dangerous as time passes. Will the median time gained match Trial A?

> [!check]- Answer & Why  
> No. It is far smaller, as the table below shows. The hazard ratio fixes the *comparison of speeds*, while the time gained also depends on how the underlying hazard behaves over time.

**Refute**

| Year | Comparison: share dying | Alive per 1,000 | Drug: share dying | Alive per 1,000 |
| --- | --- | --- | --- | --- |
| 1 | 4% | 960 | 3% | 970 |
| 2 | 12% | 845 | 9% | 883 |
| 3 | 30% | 591 | 22.5% | 684 |
| 4 | 60% | 237 | 45% | 376 |

|  | Median time, comparison | Median time, drug | Gain |
| --- | --- | --- | --- |
| Trial A | about 3.1 years | about 4.3 years | about 14 months (37% longer) |
| Trial B | about 3.3 years | about 3.6 years | about 4 months (10% longer) |

Median times are estimated by drawing straight lines between the yearly points. Neither trial gives "25% longer".

In Trial B, the danger climbs so steeply that slowing it by a quarter only postpones the halfway point a little.

**Repair:** to learn about time gained, read the curves horizontally or look for reported median times. Never compute it as $1 - HR$.

#### Misconception 2: "HR 0.75 means 25 fewer events per 100 people"

> [!question] Predict  
> In Trial A, is there any year when the drug group has 250 more people alive per 1,000?

> [!check]- Answer & Why  
> No. The largest gap in the table is 116 per 1,000, and at year 1 it is only 50. The "25%" in $1-0.75$ is a proportional drop in *speed among those still at risk*. It is not 25 people out of every 100 who started.

**Refute:** one hazard ratio goes with many head-count gaps.

| Trial A time | Gap per 100 | Ratio of total death risks |
| --- | --- | --- |
| 1 year | 5 | 0.75 |
| 5 years | 12 | 0.83 |
| 10 years | 9 | 0.90 |

**Repair:** to get people, read the two curves at a named time and subtract. A relative number on its own is not your benefit.

#### Where curves mislead

- **The far right end** often rests on very few people still being watched, so random variation is large. Look for the "number at risk" printed under the graph.
- **One hazard ratio summarizes the whole follow-up.** If the speeds compare differently early and late, one number can hide it, as the next section shows.

---

### Contrasting Cases

**Trial C** compares surgery with medicine. The figures are the number alive per 100.

| Year | Medicine | Surgery | Hazard ratio within that year (surgery ÷ medicine) |
| --- | --- | --- | --- |
| 0 | 100 | 100 | (start) |
| 1 | 90 | 84 | 1.60 |
| 2 | 80 | 79 | 0.54 |
| 3 | 70 | 74 | 0.51 |
| 4 | 60 | 69 | 0.47 |
| 5 | 50 | 64 | 0.43 |

The curves **cross**. Surgery kills faster in year 1 and more slowly afterwards. A single overall hazard ratio would blur an early harm into a later benefit. Someone expecting to care most about the next year needs the curve, not the summary.

| Case | What the ratio is | Head counts | Time | Lesson |
| --- | --- | --- | --- | --- |
| Trial A | HR 0.75 each year | +102 per 1,000 at year 3 | +14 months at median | Steady hazard, gap changes with time |
| Trial B | HR 0.75 each year | +139 per 1,000 at year 4 | +4 months at median | Same HR, much less time |
| Trial C | Yearly ratios from 1.60 to 0.43 | −6 per 100 at year 1, +14 at year 5 | Surgery has not reached 50% by year 5 | One number hides a reversal |
| **Non-example:** "At 5 years, 30 of 100 vs 40 of 100 had died" | $30/40=0.75$ is a **risk ratio** | +10 per 100 alive at year 5 | Unknown | One snapshot is not a curve and gives no hazard ratio |

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain why the head-count gap between two groups can change while the hazard ratio stays at 0.75.

> [!check]- Answer & Why  
> Each hazard applies to whoever is **still event-free**, and that pool shrinks at different speeds in the two groups. The gap starts at zero and grows as the comparison group loses people faster. Later the drug group has more people left to have the event, so when the event is death the gap narrows again.

> [!question] 2. Discrimination  
> A paper reports an HR for death of 0.75. Which statement does it support?
>
> - A. Among those still alive, deaths happen about 25% more slowly with the drug, as an overall summary.
> - B. 25 of every 100 people treated are saved.
> - C. Treated people live 25% longer.
> - D. The 5-year risk of death is 25% lower.

> [!check]- Answer & Why  
> **Only A.** B turns a ratio into a head count. C turns a ratio of speeds into a length of time. D confuses a hazard ratio with a risk ratio at one time: in Trial A, the 5-year risk is only 17% lower.

> [!question] 3. Discrimination: person-time  
> Ward X had 12 infections in 400 patient-days. Ward Y had 15 infections in 750 patient-days. Which had the higher infection rate?

> [!check]- Answer & Why  
> **Ward X.** It had $12/400 = 3$ per 100 patient-days, while Ward Y had $15/750 = 2$. Ward Y counted more infections only because it had much more time at risk.

> [!question] 4. Novel transfer  
> A new inhaler is compared with an old one. The event is a first asthma attack, and the HR is 0.70.
>
| Attack-free per 100 | 6 months | 12 months | 24 months |
| --- | --- | --- | --- |
| Old | 72 | 52 | 27 |
| New | 79 | 63 | 40 |
>
> The median time to a first attack is 13 months with the old inhaler and 18 with the new one. An advert says "30% fewer patients have attacks."
>
> (a) Give the benefit at 12 months in head counts and as a number needed to treat. (b) What can you say about time gained? (c) Judge the advert.

> [!check]- Answer & Why  
> **(a)** $63-52 = 11$ more per 100 are attack-free at 12 months. $100/11 = 9.1$, so the number needed to treat is 10 (rounded up) over 12 months.
>
> **(b)** The median first attack comes about 5 months later, roughly 38% later. This comes from the median times, not from the 0.70. It concerns the *first* attack in a group, not lifespan or any one person's gain.
>
> **(c)** The advert is wrong. At 12 months, 37 versus 48 per 100 had an attack, which is $37/48 = 0.77$, or 23% fewer. At 24 months it is $60/73 = 0.82$, or 18% fewer. The advert treated a hazard ratio as a drop in the number of patients.

> [!question] 5. Spiral link: adding versus multiplying  
> A group loses 20% of its remaining survivors each year. A classmate says, "After 5 years, $5 \times 20\% = 100\%$ have died." What is wrong?

> [!check]- Answer & Why  
> The 20% applies to the people **left**, so the shares multiply: $0.8 \times 0.8 \times 0.8 \times 0.8 \times 0.8 = 0.33$. About 33 per 100 are still alive. Adding would assume the same *number* dies each year, but the number falls as the pool shrinks.

---

### Retention Anchors

**Primitives**

- **Person-time rate:** events ÷ total time watched while at risk.
- **Survival curve:** share still event-free at each moment.
- **Hazard ratio:** speed of events among those still at risk, treated ÷ comparison.

**Causal edges**

- Event happens → pool at risk shrinks → later event counts depend on who is left.
- Lower hazard → curve falls more slowly → head-count gap depends on the time you choose.
- Time gained → depends on the hazard ratio **and** the shape of the underlying curve.

**Reading routine**

1. Name the event.
2. Pick a time and subtract the curves to get people.
3. Pick a share, often 50%, and compare times.
4. Check for crossing curves and a thinly populated right end.

**Refuted**

- ✗ HR 0.75 = 25% longer life.
- ✗ HR 0.75 = 25 fewer events per 100.
- ✗ HR = risk ratio at any time you like.
