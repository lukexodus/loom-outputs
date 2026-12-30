## The Coffee Drinkers Who Also Smoke

### Advance Organizer

This chapter asks whether a difference is **real** and **causal**. You can already test "could random variation produce this?" using p-values and confidence intervals. This unit asks the next question: **if the gap is not just luck, what produced it?**

Three tools you will reuse:

- **The "Of Those" move:** name the group you are counting inside, such as "of those who smoke, how many are ill?"
- **Head counts:** turn "2.5 times the risk" back into people per 1,000.
- **Incentives and feedback loops:** people respond to rewards and circumstances, and an effect can circle back to feed its own cause.

> [!question] Entry Prediction  
> In a made-up town, a health headline says **"Coffee drinkers have 2.5 times the risk of lung disease."** It is based on these counts:
>
| Group | Have lung disease |
| --- | --- |
| 1,000 coffee drinkers | 100 |
| 1,000 people who don't drink coffee | 40 |
>
> Could these numbers appear if coffee did **nothing at all** to anyone's lungs? Write down yes or no, and how, before opening the answer.

> [!check]- Answer & Why  
> **Yes.** If coffee drinkers differ from the others in some other way that harms lungs, such as smoking more, the coffee group will contain more ill people. The counts are accurate. The mistake would be in the story told about them.

### Intuition to Formalism

#### Concrete: ask who is in each group

The headline compares two groups as if coffee were the only difference between them. So check what else differs. In this town:

- **800** of the 1,000 coffee drinkers smoke.
- **200** of the 1,000 other people smoke.

Now put everyone who smokes in one room and everyone who doesn't in another. Inside each room, compare coffee drinkers with the others.

| Room | Coffee drinkers ill | Others ill |
| --- | --- | --- |
| **Smoking room** | 96 of 800 = **120 per 1,000** | 24 of 200 = **120 per 1,000** |
| **Non-smoking room** | 4 of 200 = **20 per 1,000** | 16 of 800 = **20 per 1,000** |
| **Everyone mixed** | 100 of 1,000 = **100 per 1,000** | 40 of 1,000 = **40 per 1,000** |

In each room the coffee gap is **zero**. It appears only when the rooms are mixed. Nobody was added, removed or cured; you only changed who is compared with whom.

#### Representational: the same move with 20 people

The picture below is a separate miniature with exaggerated illness rates, so that you can count each person. A cup means "drinks coffee" and an orange shirt means "ill".

| Compare | With cup | Without cup |
| --- | --- | --- |
| Mixed crowd | 4 of 10 ill | 1 of 10 ill |
| Smoking room | 4 of 8 ill (half) | 1 of 2 ill (half) |
| Non-smoking room | 0 of 2 ill | 0 of 8 ill |

<!-- tapestry-visual:start id=ch04.it03.v1 -->
![Left, a mixed crowd where 4 of 10 cup holders and 1 of 10 others are ill. Right, the same people sorted: in the smoking room half of cup holders and half of others are ill; in the non-smoking room nobody is ill in either group.](Attachments/ch04_it03_v1.jpg)
*A 20-person miniature: in the mixed crowd, illness travels with cups; inside each room, it does not.*
<!-- tapestry-visual:end id=ch04.it03.v1 -->

#### Abstract: name the parts

- **Association:** two things turn up together more (or less) often than they would if they were unrelated. Coffee and lung disease are associated here.
- **Causation:** changing one thing, while leaving the rest alone, would change the other. In this town, taking away someone's coffee changes nothing.
- **Confounder:** a third thing that is mixed into the comparison and distorts it. Here it is smoking.
- **Stratification:** sorting people into groups ("rooms") that share the same value of the third thing, then comparing inside each group.

> **Invariant rule:** An association is an observation. A causal arrow is an explanation of it, and there is always more than one candidate explanation to rule out.

### First-Principles Mechanism & Misconceptions

#### Worked Example: from headline to verdict

**Step 1. Restate the headline as head counts.** 100 versus 40 per 1,000 gives a risk ratio of $100/40 = 2.5$ and an absolute difference of 60 per 1,000.  
*Why:* you need to know exactly what gap requires explaining. If coffee caused all of it, there would be one extra case for about every 17 coffee drinkers.

**Step 2. Look for an uneven third thing.** Smoking: 80% of coffee drinkers versus 20% of others.  
*Why:* a third thing cannot create a gap between two groups if it is spread equally across them.

**Step 3. Check that it affects illness by itself.** Among people who don't drink coffee, smokers have 120 per 1,000 and non-smokers 20 per 1,000.  
*Why:* an unevenly spread thing that is harmless (say, mug colour) distorts nothing.

**Step 4. Stratify and compare inside each room.** 120 versus 120, and 20 versus 20. Both risk ratios are 1.0.  
*Why:* everyone in a room has the same smoking status, so smoking cannot explain any gap found inside it.

**Step 5. Rebuild the totals to see the machinery.**

$$
\text{overall rate} = (\text{share who smoke} \times \text{smoker rate}) + (\text{share who don't} \times \text{non-smoker rate})
$$

$$
\text{Coffee: } 0.8 \times 120 + 0.2 \times 20 = 100 \qquad \text{No coffee: } 0.2 \times 120 + 0.8 \times 20 = 40
$$

*Why:* the two groups have identical room rates. Only the **mix** differs, and the mix alone produces 2.5.

#### Faded Example: your turn

> [!question] Reading glasses and heart attacks  
> A made-up ten-year count:
>
| Age room | Glasses: heart attacks / people | No glasses: heart attacks / people |
| --- | --- | --- |
| 60 and over | 70 / 700 | 10 / 100 |
| Under 60 | 6 / 300 | 18 / 900 |
>
> **Step 1 (done for you):** Mixed together, glasses wearers have 76 per 1,000 and others 28 per 1,000, a ratio of about 2.7.
>
> **Step 2:** Find the four room rates per 1,000.  
> **Step 3:** State your verdict.  
> **Step 4:** Name the two links that let age distort the comparison.

> [!check]- Answer & Why  
> **Step 2:** 60 and over: 100 versus 100 per 1,000. Under 60: 20 versus 20.  
> **Step 3:** The link disappears within age rooms, so these counts give no sign that glasses affect heart attacks.  
> **Step 4:** Age is tied to glasses (70% of wearers are 60 or over, against 10% of others) **and** to heart attacks (100 versus 20 per 1,000). A confounder needs both ties.

#### The arrows you must consider

Smoking is not the only way to get a link without the obvious cause. The arrow can also run backwards. Suppose early lung disease makes people tired, so they drink more coffee. That is **reverse causation**: the supposed effect is producing the supposed cause.

```mermaid
flowchart LR
  subgraph A["Direct cause"]
    A1[Coffee] --> A2[Lung disease]
  end
  subgraph B["Reverse causation"]
    B1[Lung disease] --> B2[Coffee]
  end
  subgraph C["Confounder"]
    K[Smoking] --> C1[Coffee]
    K --> C2[Lung disease]
    C1 -. "seen together" .- C2
  end
```

Add **chance** (random variation) and you have four rivals. More than one can be true at once. When two arrows point both ways, for example illness reducing activity and inactivity worsening illness, you have a reinforcing loop.

#### Boundary conditions

- **A step in the chain is not a confounder.** If exercise lowers blood pressure, and lower blood pressure prevents strokes, then comparing only people with equal blood pressure would hide a real benefit of exercise.
- **Sorting can do several things.** A link may vanish, shrink, stay the same or even reverse.
- **Small rooms wobble.** Each split leaves fewer people per room, so confidence intervals widen. Real data rarely come out as neatly as 1.0.
- **Stratification does not settle direction.** Ask which came first. Even then be careful: a disease can be developing silently, inside its detectable window, long before anyone records it.

#### Misconception 1: "Strong association + huge study = causal"

> [!question] Predict  
> Multiply every count in the coffee town by 1,000, giving 2 million people. What happens to the risk ratio of 2.5, to its confidence interval, and to the confounding?

> [!check]- Answer & Why  
> The ratio stays **2.5**. The interval becomes very narrow and the p-value tiny. The confounding is **unchanged**, because smoking is still unevenly mixed.

**Refute:** Size reduces random wobble. It does not repair an unfair comparison; it gives you a very precise estimate of the mixed-up number. A strong ratio is also no guarantee: you just saw 2.5 produced by a coffee effect of nothing.

A real case shows this. A study followed about 400,000 US adults aged 50 to 71. Comparing people of similar age, coffee drinkers had a higher risk of death. But they were also more likely to smoke, and after accounting for smoking and other factors, the link reversed: coffee drinking went with lower mortality. Even then, the lead researcher said a causal relationship could not be inferred. [## ORIGINAL ARTICLE +2](https://typeset.io/pdf/association-of-coffee-drinking-with-total-and-cause-specific-1uemak99jt.pdf)

**Repair:** Ask "what else differs between these groups, and which way could the arrow run?" before asking how big the study was. Note also that a relative risk is not your personal benefit. In the coffee town, quitting coffee would lower your risk by zero, however much a seller of "coffee detox" gains from repeating "2.5 times".

#### Misconception 2: "Adjusted for confounders, so none remain"

**Adjusted** means the researchers used statistics to do something like sorting into rooms. It can only use what they recorded, at the level of detail they recorded it.

> [!question] Predict  
> In a second town, researchers sort by "smoker: yes or no". Among smokers, coffee drinkers tend to smoke **heavily**. Will the yes/no sorting remove all of smoking's distortion?

> [!check]- Answer & Why  
> **No.** The smoking room still mixes heavy and light smokers in unequal shares, so part of the confounding survives inside it.

Here is that second town's smoking room:

| Inside the smoking room | Coffee drinkers ill | Others ill |
| --- | --- | --- |
| All smokers | 100 / 800 = **125 per 1,000** | 14 / 200 = **70 per 1,000** |
| Heavy smokers only | 90 / 600 = 150 per 1,000 | 6 / 40 = 150 per 1,000 |
| Light smokers only | 10 / 200 = 50 per 1,000 | 8 / 160 = 50 per 1,000 |

**Refute:** After "adjusting for smoking", the ratio is still about $125/70 = 1.8$. Sorting more finely brings it to 1.0.

**Repair:** Read "adjusted" as "adjusted for **these items, measured this way**". Then ask what is missing or measured crudely. Anything never recorded could not be sorted on.

### Contrasting Cases

| Case | What you see | Best explanation in this example | The check that reveals it |
| --- | --- | --- | --- |
| **A. Coffee** | Drinkers have more lung disease | Smoking drives both | Gap vanishes within smoking rooms |
| **B. Health insurance** | People with generous plans have more hospital stays | At least partly reverse: expecting an operation leads people to buy the generous plan | Ask whether the need was known before the purchase |
| **C. Smoking** | Smokers have more lung disease | Smoking is not explained away by coffee | Gap stays within coffee rooms |

**Case B** is why healthcare does not behave like ordinary shopping. Your expected need can change what cover you buy. The cover also lowers the price you pay at the hospital, which can raise use. Both arrows may operate, so the raw gap cannot tell you the size of either.

**Case C** uses the coffee town's own data, sorted the other way:

| Coffee room | Smokers ill | Non-smokers ill | Risk ratio |
| --- | --- | --- | --- |
| Drinks coffee | 120 per 1,000 | 20 per 1,000 | 6 |
| No coffee | 120 per 1,000 | 20 per 1,000 | 6 |

Surviving the sort strengthens the case for causation. It does not prove it, since other third things remain to be checked.

**Non-examples of a confounder:**

- Coffee drinkers own more blue mugs, but mug colour does not affect lungs.
- Blood pressure in the exercise example is part of how the cause works.

### Exit Check

> [!question] 1. Mechanism recall  
> Without looking back, explain why a link can exist in a mixed crowd yet be absent inside every room.

> [!check]- Answer & Why  
> Each group's overall rate is an average of the room rates, weighted by how many of its members are in each room. If one group has more people in the high-risk room, its average is higher even when the two groups have identical rates inside every room.

> [!question] 2. Discrimination  
> Name the most plausible explanation for each.  
> a) Districts that did more mosquito fogging this month had more dengue cases.  
> b) Schoolchildren with bigger feet read better.  
> c) Among smokers, and separately among non-smokers, workers exposed to asbestos have more lung disease.

> [!check]- Answer & Why  
> a) **Reverse causation:** cases trigger fogging. Check the timing of cases against the timing of spraying.  
> b) **Confounder:** age affects both foot size and reading. Compare children of the same age.  
> c) **Direct cause** is the leading candidate, because smoking has been sorted out. Other third things and chance still need checking.

> [!question] 3. Novel transfer  
> A study of 500,000 people reports that those taking a daily heartburn pill get stomach cancer at 6 per 10,000 per year, against 3 per 10,000 for others. It is "adjusted for age". State the two effect sizes, list the rival explanations, and give one check for each of the non-chance ones.

> [!check]- Answer & Why  
> **Effect sizes:** risk ratio 2.0; absolute difference 3 extra cases per 10,000 per year.  
> **Chance:** look at the confidence interval. The large study helps only with this rival.  
> **Pill causes cancer:** check whether the link remains after the other rivals are tested, and whether it was there for pills started long before diagnosis.  
> **Reverse causation:** an early, undiagnosed tumour may cause heartburn, leading to the pill. Ignore cancers found soon after the pill was started and see whether the link fades.  
> **Confounder:** smoking or body weight might affect both. Stratify on them, in fine detail. Adjusting for age handles neither.

> [!question] 4. Spiral link: the "Of Those" move  
> In the first coffee town, compute: (a) of the **ill coffee drinkers**, what percentage smoke? (b) of the **smoking coffee drinkers**, what percentage are ill? Which one do you compare with other smokers to test coffee?

> [!check]- Answer & Why  
> (a) $96/100 = 96\%$. (b) $96/800 = 12\%$.  
> Use **(b)**. It matches the 12% among smokers who don't drink coffee ($24/200$). Statement (a) describes who the ill people are, with a different denominator, so it is not a risk.

### Retention Anchors

**Primitives**

- Association: seen together. Causation: changing one would change the other.
- Confounder: tied to the supposed cause, affects the outcome itself, and is not a step between them.
- Stratify: sort into like rooms, then compare inside each.

**Causal edges to test for any link between A and B**

- Chance?
- A → B?
- B → A?
- C → A and C → B?

**Refuted**

- ~~Big and strong means causal.~~ Size cuts random wobble, not confounding.
- ~~"Adjusted" means clean.~~ Only measured things, in the measured detail, were handled.

**Coming next:** *Who Got Counted, and How?* examines how the way people end up in your numbers can also shape a link.
