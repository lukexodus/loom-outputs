## Count Deaths, Not Survival

### Advance Organizer

**Where you are:** Chapter 3 asks whether screening (testing people who feel well) saves lives.

**What you already have:**

- Some disease found by screening would never have hurt the person. This is **overdiagnosis**.
- The **number needed to treat** is $1 \div$ the absolute risk reduction.
- **Survival measured from diagnosis** can rise even if nobody lives longer.

**The problem this unit solves:** if survival can mislead, what should you count? You will count deaths in two similar groups, then work out how many people must be screened to prevent one death.

> [!question] Entry Prediction  
> A poster says: "With screening, survival after diagnosis rises from 50% to 80%!"
>
> Out of 1,000 people who get screened, how many are saved from dying of this disease?
>
> A) About 300 B) About 1 C) The poster cannot tell you
>
> Commit to one answer and one reason.

> [!check]- Answer & Why  
> **C.** The 50% and 80% describe only people who were **diagnosed**. Screening changes who gets diagnosed, and when. Your question is about all 1,000 people screened, so you need deaths counted among everyone. The case below shows that B can be true while the poster is also arithmetically correct.

### Concrete-to-Abstract Model

#### The case behind the poster

In this made-up study, a computer "coin flip" sorts 20,000 similar adults into two groups. One group is invited to screening and the other is not. Both are followed for 10 years.

| After 10 years | Invited (10,000) | Not invited (10,000) |
| --- | --- | --- |
| Diagnosed with the disease | 200 | 100 |
| Died of the disease | 40 | 50 |
| Died of any cause | 998 | 1,000 |
| Diagnosed who did **not** die of it | 160 out of 200 = **80%** | 50 out of 100 = **50%** |
| Disease deaths per 1,000 people | **4** | **5** |

The poster's jump from 50% to 80% is in the table. But per 1,000 people, disease deaths fell only from 5 to 4.

#### The structure

```mermaid
flowchart TD
    A["20,000 similar adults"] --> B{"Coin flip"}
    B --> C["Invited: 10,000"]
    B --> D["Not invited: 10,000"]
    C --> E["Count from the flip for 10 years<br/>Disease deaths: 4 per 1,000"]
    D --> F["Count from the flip for 10 years<br/>Disease deaths: 5 per 1,000"]
    E --> G["Difference: 1 per 1,000"]
    F --> G
    G --> H["Screen 1,000 to prevent<br/>1 disease death"]
```

#### Why this comparison holds up

| Distortion | How it fools survival | Why deaths per 1,000 invited resists it |
| --- | --- | --- |
| Lead time | The clock starts earlier for screened cases | Both clocks start at the coin flip |
| Length-time | Screening tends to catch slower disease | Everyone is counted, with fast or slow disease |
| Overdiagnosis | Harmless cases swell the group of "survivors" | The bottom number is everyone invited, so extra diagnoses do not change it |

Keep people in the group they were sorted into, even if they skip the screening. Removing them could make the two groups stop being similar.

#### The three new terms

**Disease-specific mortality** is deaths from **one disease** among everyone in a group, over a stated time.

$$
\text{disease-specific mortality per 1,000} = \frac{\text{deaths from that disease}}{\text{everyone in the group}} \times 1000
$$

**All-cause mortality** is the same calculation using deaths from **any cause**.

**Number needed to screen (NNS)** is how many people must be screened, over a stated time, to prevent one death from the disease.

$$
\text{NNS} = \frac{1000}{\text{disease deaths per 1,000 (not invited)} - \text{disease deaths per 1,000 (invited)}}
$$

It works like the number needed to treat. Here, $1000 \div (5 - 4) = 1000$ over 10 years.

Strictly, when some invited people skip screening, this calculation gives the number needed to **invite**. Always check which one a report means.

**The invariant:** similar groups, the same starting point, everyone counted, and deaths compared.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a real lung screening trial

The US National Lung Screening Trial enrolled people aged 55 to 74 with a heavy smoking history, and screened them yearly for 3 years. It compared low-dose CT (a detailed 3-D X-ray scan) with ordinary chest X-ray, not with no screening. The groups had 26,722 people (CT) and 26,732 people (X-ray). Lung cancer deaths were 356 with CT and 443 with X-ray. Deaths from all causes were 1,877 and 2,000. [publichealthreviews.biomedcentral.com +3](https://publichealthreviews.biomedcentral.com/articles/10.1186/s40985-015-0010-3/tables/1)

| Step | Calculation | Why do this? |
| --- | --- | --- |
| 1. Put lung cancer deaths per 1,000 | CT: $356 \div 26{,}722 \times 1000 = 13.32$. X-ray: $443 \div 26{,}732 \times 1000 = 16.57$ | Gives both groups the same bottom number |
| 2. Subtract | $16.57 - 13.32 = 3.25$ per 1,000 | The absolute benefit |
| 3. Find NNS | $1000 \div 3.25 \approx 308$ | People per one lung cancer death prevented |
| 4. Find the relative reduction | $3.25 \div 16.57 \approx 20\%$ | The figure a headline would likely use |
| 5. Check all causes | CT: $70.24$. X-ray: $74.82$. Difference: about $4.6$ per 1,000 | Tests whether total deaths fell too |

**Reading it:** "20% fewer lung cancer deaths" does **not** mean your chance of dying falls by 20 percentage points. In this high-risk group, it meant about 3 fewer lung cancer deaths per 1,000.

The published NNS was 320. It is slightly different from 308 because it counts only those who had at least one screen. [mdedge](https://www.mdedge.com/node/36236)

Here all-cause deaths fell as well, so screening **can** reduce deaths. The result belongs to this kind of person, this comparison and this follow-up period. People at lower baseline risk would have a larger NNS if the relative reduction stayed the same.

#### Faded example: your turn

A made-up study follows 50,000 invited and 50,000 not-invited adults for 10 years.

|  | Invited | Not invited |
| --- | --- | --- |
| Diagnosed | 900 | 600 |
| Disease deaths | 200 | 300 |
| All deaths | 5,005 | 5,000 |

Already done: disease deaths are **4** per 1,000 invited and **6** per 1,000 not invited. The relative reduction is $2 \div 6$, about 33%.

> [!question] Finish it
>
> 1. What is the NNS?
> 2. What are the all-cause deaths per 1,000 in each group?
> 3. Can you claim that screening made people live longer?

> [!check]- Answer & Why
>
> 1. $1000 \div (6 - 4) = 500$ over 10 years. Use the difference in deaths, not the 33%.
> 2. Invited: $5{,}005 \div 50{,}000 \times 1000 = 100.1$. Not invited: $100.0$.
> 3. **No.** Disease deaths fell by 100, but total deaths did not fall. This study does not show longer life overall. It also does not prove that screening has no effect on total deaths, as the next section explains.

#### Misconception repair: "Fewer deaths from the disease means longer life"

It is tempting to think that each prevented disease death adds one living person to the total. That is not guaranteed.

Imagine this result for 10,000 people in each group:

| Cause of death | Invited | Not invited |
| --- | --- | --- |
| The screened disease | 40 | 50 |
| Everything else | 960 | 950 |
| **All causes** | **1,000** | **1,000** |

There are several possible explanations for a pattern like this:

- **Harm offsets benefit.** A treatment given to someone with harmless disease could cause a fatal complication, counted under another cause.
- **Another cause takes over.** A person spared from this disease may still die of something else within the follow-up period.
- **Causes are labelled wrongly.** A death related to the disease or its treatment may be recorded under the wrong heading.
- **Random variation hides the effect.** With about 1,000 deaths per group, totals can differ by dozens through chance alone. A real difference of 10 is easy to miss.

The table alone cannot say which explanation is right. Disease-specific mortality is the more **focused** measure. All-cause mortality is the more **complete** one, but small effects are hard to see in it. Read both.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A screening test finds many more early cancers, and survival after diagnosis rises sharply. Deaths per 1,000 invited people stay the same. Explain how all three facts can be true.

> [!check]- Answer & Why  
> Earlier diagnosis starts the survival clock sooner (lead time). Screening may also pick up more slow disease (length-time) and disease that would never cause harm (overdiagnosis). Each can raise survival among the diagnosed without preventing a death. Deaths per 1,000 invited uses everyone from the same starting point, so it does not rise or fall just because diagnosis does.

> [!question] 2. Judge a new proposal  
> A city proposes paying $50 per invited person for a new screening test, saying it "cuts deaths by 25%." A study followed 20,000 invited and 20,000 not-invited people for 8 years.
>
|  | Invited | Not invited |
| --- | --- | --- |
| Deaths from the disease | 30 | 40 |
| Deaths from all causes | 1,620 | 1,600 |
>
> Find the absolute reduction, the NNS (here, per person invited) and the invitation cost per disease death prevented. Then rewrite the claim honestly.

> [!check]- Answer & Why
>
> - Disease deaths per 1,000: $1.5$ invited and $2.0$ not invited.
> - Absolute reduction: $0.5$ per 1,000. The relative reduction is $0.5 \div 2.0 = 25\%$.
> - Number needed to invite: $1000 \div 0.5 = 2{,}000$ over 8 years.
> - Invitation cost: $2{,}000 \times \$50 = \$100{,}000$ per disease death prevented. This leaves out costs of further tests and treatment.
> - All-cause deaths: $81$ invited and $80$ not invited per 1,000.
>
> **Honest claim:** "Over 8 years, inviting 2,000 people was linked in this comparison to one fewer death from this disease. The study did not show fewer deaths overall."
>
> The 25% is correct but hides how small the baseline is. The all-cause result does not prove harm, since a gap this size could be random variation.

### Retention Anchors

**Core primitives**

- **Disease-specific mortality:** deaths from one disease among everyone in the group, over a stated time.
- **All-cause mortality:** deaths from any cause among everyone in the group, over a stated time.
- **NNS:** $1000 \div$ the reduction in disease deaths per 1,000.

**Causal edges**

- More screening → more and earlier diagnoses → survival can rise even without fewer deaths.
- Real prevention of death → fewer disease deaths per 1,000 invited.
- Fewer disease deaths → longer life overall is possible, **not guaranteed**.
- Lower baseline risk, same relative effect → smaller absolute benefit → larger NNS.

**Boundary conditions**

- Compare similar groups from the same starting point.
- State the people, the comparison and the time horizon with every NNS.
- Check whether the number is per person invited or per person screened.
- "No visible change in all-cause deaths" is not the same as "proven no effect."

**One line to keep:** ask how many died, out of how many invited, compared with whom, over how long.

Sources:

- [National Lung Screening Trial, main report](https://pmc.ncbi.nlm.nih.gov/articles/PMC4356534)
- [NLST results summary table](https://pmc.ncbi.nlm.nih.gov/articles/PMC4593930/table/T1)
- [NLST design and screening rounds](https://publichealthreviews.biomedcentral.com/articles/10.1186/s40985-015-0010-3/tables/1)
- [MDedge report on the final results](https://www.mdedge.com/node/36236)
