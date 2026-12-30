## 'Cuts Your Risk in Half!' as Head Counts

### Advance Organizer

**Where you are.** You can count "out of 1,000 people," and you can judge what a positive test result means. This chapter, **Half of What?**, turns to claims about treatments and prevention.

**Refresher.** Two numbers can be compared by *subtracting* them (how many fewer?) or by *dividing* (what share?).

**The problem solved.** "Cuts your risk in half!" reports a share and leaves out how many people that share is. By the end of this unit you can turn such a claim into head counts, using the study behind it.

Three plain words come first:

- An **event** is the bad thing being counted, such as a heart attack or a broken hip.
- A **trial** here means a study that splits people by chance into two groups, then counts events in each.
- A **dummy pill** (placebo) looks like the real pill but has no active drug. The group taking it is the **comparison group**.

> [!question] Entry Prediction  
> An advertisement says: "New pill cuts heart attack risk by 50%!" Suppose 1,000 people take it for a year. How many are spared a heart attack because of it?
>
> A. About 500  
> B. It could be 100, or it could be only 1  
> C. About 250
>
> Choose one and say why before opening the answer.

> [!check]- Answer & Why  
> **B.** "50%" means half of the heart attacks *that would have happened* are prevented. It does not say how many would have happened. If 200 of the 1,000 were headed for one, half is 100 people. If only 2 were, half is 1 person. A is the common trap: it takes half of *all the people*, when the claim is about half of the *events*.

### Concrete-to-Abstract Model

#### Start in a shop

A sign says **half off**. On a $1 pencil you save 50 cents. On a $40,000 car you save $20,000. The sign is the same, but the money saved is not. Before you get excited, you ask: **half off what?**

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![A pencil and a car carry identical half-off tags. The saving beside the pencil is one small coin, while the saving beside the car is a tall stack of banknotes.](Attachments/ch02_it01_v1.jpg)
*Same tag, very different savings: the size of the starting amount decides what 'half' is worth.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

**How the picture maps:**

- The **original price** stands for how common the event is without treatment.
- The **half-off tag** stands for the "50% lower" claim.
- The **money saved** stands for the number of people spared.

**Where it breaks:** every shopper who buys the car gets the discount. A risk cut is not handed out as half a benefit to each person. In the simple picture used below, most people get no change in outcome, and a few avoid the event entirely.

#### Two trials, one headline

These numbers are invented for teaching. Two separate trials test two different pills, each for one year.

|  | Trial A: generally healthy adults | Trial B: adults with serious heart disease |
| --- | --- | --- |
| Dummy-pill group | 200 heart attacks among 100,000 | 200 heart attacks among 1,000 |
| Real-pill group | 100 heart attacks among 100,000 | 100 heart attacks among 1,000 |
| Dummy pill, **per 1,000** | 2 | 200 |
| Real pill, **per 1,000** | 1 | 100 |
| Fewer events per 1,000 | **1** | **100** |
| Share of events removed | 1 out of 2 = **50%** | 100 out of 200 = **50%** |

Both pills can honestly be advertised as "cuts risk by 50%." One spares 1 person per 1,000, and the other spares 100.

#### Naming the three quantities

**Baseline risk** is the share of the comparison group that has the event during the study. It is your starting amount, the "price before the discount." (It differs from prevalence, which counts who has a condition *already*.)

**Absolute risk reduction (ARR)** is the plain gap between the two groups:

$$
\text{ARR} = \text{baseline risk} - \text{risk with treatment}
$$

**Relative risk reduction (RRR)** is that gap as a share of the baseline. It is the percent change you already know, measured from the comparison group:

$$
\text{RRR} = \frac{\text{ARR}}{\text{baseline risk}}
$$

A gap between two percentages is measured in **percentage points**. Going from 20% to 10% is a drop of 10 percentage points (ARR), which is a 50% relative drop (RRR).

```mermaid
flowchart TD
    C["Dummy-pill group: events per 1,000<br/>(baseline risk)"]
    T["Real-pill group: events per 1,000"]
    S{"Subtract"}
    A["Absolute risk reduction:<br/>fewer events per 1,000"]
    D{"Divide by baseline risk"}
    R["Relative risk reduction:<br/>share of baseline events removed"]
    C --> S
    T --> S
    S --> A
    A --> D
    C --> D
    D --> R
```

**The invariant:** relative reduction says *what share* of the events disappeared. Absolute reduction says *how many people per 1,000* that share amounts to. Half of a small pile is small.

### Worked → Faded Practice + Misconception Repair

#### Worked example

A leaflet says: "Our medicine cuts hip fractures by 40%." The trial behind it reports:

- Dummy pill: 100 fractures among 4,000 people
- Medicine: 75 fractures among 5,000 people

**Step 1: Put both groups on the same footing.** The groups differ in size, so raw counts cannot be compared directly.

$$
\frac{100}{4000} \times 1000 = 25 \qquad \frac{75}{5000} \times 1000 = 15
$$

**Step 2: Identify the baseline.** It comes from the group *without* the medicine: 25 per 1,000.

**Step 3: Subtract to get head counts.**

$$
\text{ARR} = 25 - 15 = 10 \text{ per 1,000} = 1 \text{ percentage point}
$$

**Step 4: Divide to check the headline.** We divide by 25 because the claim is about how much of the *starting* risk was removed.

$$
\text{RRR} = \frac{10}{25} = 0.40 = 40\%
$$

**Step 5: Rewrite the claim.** "In this trial, 25 of every 1,000 people without the medicine broke a hip, compared with 15 of every 1,000 who took it. That is 10 fewer per 1,000."

#### Faded practice 1: you finish it

> [!question] Stomach ulcers  
> Dummy pill: 60 ulcers among 2,000 people, which is **30 per 1,000**.  
> Medicine: 60 ulcers among 3,000 people, which is **20 per 1,000**.
>
> Both groups had 60 ulcers. Find the ARR and the RRR, then say whether the medicine did anything in this comparison.

> [!check]- Answer & Why  
> ARR = 30 − 20 = **10 per 1,000** (1 percentage point). RRR = 10 ÷ 30 = **about 33%**.
>
> The equal raw counts hide a difference, because the medicine group was larger. The same 60 ulcers spread over more people is a lower risk.
>
> Compare with the hip example: both have an ARR of 10 per 1,000, yet the relative figures are 40% and 33%. The starting amounts differ (25 versus 30).

#### Faded practice 2: all the steps are yours

> [!question] Migraine attacks  
> A leaflet reports on a month-long trial. Dummy pill: 40 of 500 people had a severe attack. Medicine: 15 of 250 people had one. Rewrite the result as head counts and give both reductions.

> [!check]- Answer & Why  
> Per 1,000: dummy pill 40 ÷ 500 × 1,000 = **80**. Medicine 15 ÷ 250 × 1,000 = **60**.
>
> ARR = **20 per 1,000** (2 percentage points). RRR = 20 ÷ 80 = **25%**.
>
> Head counts: 80 of every 1,000 without the medicine had a severe attack, against 60 of every 1,000 with it. The groups here are small, so random variation could account for much of this gap.

#### Misconception repair: "50% lower risk means I have a 50% chance of benefiting"

Sort 1,000 pill-takers from each heart trial by what happens to them. This picture assumes the pill can only prevent heart attacks and never causes one.

| Out of 1,000 who take the pill | Trial A | Trial B |
| --- | --- | --- |
| No heart attack, and would not have had one anyway | 998 | 800 |
| Heart attack despite the pill | 1 | 100 |
| Spared because of the pill | **1** | **100** |
| Chance of being spared | **0.1%** | **10%** |

Neither chance is 50%. The 50% applies only to the **nested subgroup** who would otherwise have had a heart attack: the last two groups of people. In Trial A that is 1 spared out of 2, and in Trial B it is 100 out of 200.

You cannot know in advance whether you are in that subgroup. You also cannot point afterwards to which pill-taker was spared, since the trial only shows the difference between group counts. And 0.1% or 10% is an average for the people studied, so an individual's own risk may be higher or lower.

A small absolute reduction does not by itself make a treatment worthless. Whether it is worth taking also depends on how serious the event is, and on the treatment's harms and cost. That decision belongs with a prescriber who knows the patient.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Ad X says "cuts risk by 60%." Ad Y says "cuts risk by 20%." A friend concludes that X spares more people. Explain why this does not follow, using head counts you invent.

> [!check]- Answer & Why  
> A relative figure is a share, and you also need to know what it is a share *of*.
>
> Example: X lowers events from 5 to 2 per 1,000, which is 60% and **3** fewer. Y lowers events from 300 to 240 per 1,000, which is 20% and **60** fewer. Y spares many more people despite the smaller percentage, because its baseline is far larger.
>
> Any valid example works if each percentage equals the gap divided by its own baseline.

> [!question] 2. Transfer to a new setting  
> A city health office says a handwashing program "cut stomach-bug cases among schoolchildren by 30%." In comparison schools, 900 of 6,000 children got sick during the term. In program schools, 420 of 4,000 did. Assume the two sets of schools are a fair comparison.
>
> Rewrite the claim as head counts. Then respond to a parent who says, "So there's a 30% chance it helps my child."

> [!check]- Answer & Why  
> Comparison: 900 ÷ 6,000 × 1,000 = **150 per 1,000**. Program: 420 ÷ 4,000 × 1,000 = **105 per 1,000**.
>
> ARR = **45 per 1,000** (4.5 percentage points). RRR = 45 ÷ 150 = **30%**, so the headline matches the counts.
>
> To the parent: "Out of 1,000 children like those studied, 150 would get sick without the program and 105 with it. About 45 are spared, roughly a 4.5% chance for a typical child. The 30% is the share of would-be cases that were prevented."
>
> This reading assumes the program only prevents illness. It is also an average, so one child's chance may differ.

### Retention Anchors

**Core primitives**

- **Baseline risk:** events per 1,000 *without* the treatment.
- **Absolute risk reduction:** baseline minus treated, which gives fewer events per 1,000.
- **Relative risk reduction:** that gap divided by the baseline, which gives the share of events removed.

**Causal edges**

- For the same relative cut, a larger baseline means more people spared.
- A rare event leaves few events to prevent, so even a large relative cut spares few people.
- A relative figure alone cannot tell you the head count.

**Boundary conditions**

- Convert each group to per 1,000 *before* subtracting.
- Relative risk reduction is not your personal chance of benefiting.
- The figures describe the people, the event and the study period that were measured.
- Small counts can differ by chance.

**The one question to carry:** *Half of what?*
