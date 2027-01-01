## Wide Base vs. Narrow Base: Nigeria and Germany

**[Inference] [Unverified] This label covers the whole unit.** It mixes cited figures, invented teaching numbers and my own reasoning. The two practice pyramids are rounded teaching versions shaped like Nigeria and Germany, not official counts.

### Advance Organizer

In this chapter, Young, Old, and Moving, you ask what a country's ages will demand from its government. This unit gives you one tool: **take today's age picture and push it 20 years forward by hand.**

You need three things first:

- **Age pyramid** (from Reading an Age Pyramid): a stack of bars, youngest at the bottom, where a wider bar means more people of that age.
- **Count vs. share:** a count is *how many*. A share is *how many out of every 100*.
- **Cohort:** a group of people born in the same span of years, such as everyone now aged 0–19.

### Entry Prediction

Here are two countries with their names removed. Count each as having 100 people today.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 280" width="100%" role="img" aria-label="Two age pyramids. A is widest at the bottom. B is widest in the middle.">  
<title>Pyramid A and Pyramid B today (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="200" y="22" text-anchor="middle" font-weight="bold">Pyramid A (svg_diagram)</text>  
<text x="500" y="22" text-anchor="middle" font-weight="bold">Pyramid B</text>  
<text x="20" y="62">80+</text><text x="20" y="102">60–79</text><text x="20" y="142">40–59</text><text x="20" y="182">20–39</text><text x="20" y="222">0–19</text>  
<text x="209" y="62">0.5</text><text x="217" y="102">4.5</text><text x="236" y="142">14</text><text x="270" y="182">31</text><text x="308" y="222">50</text>  
<text x="522" y="62">7</text><text x="554" y="102">23</text><text x="562" y="142">27</text><text x="556" y="182">24</text><text x="546" y="222">19</text>  
<text x="340" y="264" text-anchor="middle">People per 100 today, both sexes combined. Same scale on both sides.</text>  
</g>  
<g fill="`#4f86d9`">  
<rect x="199" y="42" width="2" height="30" /><rect x="191" y="82" width="18" height="30" /><rect x="172" y="122" width="56" height="30" /><rect x="138" y="162" width="124" height="30" /><rect x="100" y="202" width="200" height="30" />  
</g>  
<g fill="`#d9853b`">  
<rect x="486" y="42" width="28" height="30" /><rect x="454" y="82" width="92" height="30" /><rect x="446" y="122" width="108" height="30" /><rect x="452" y="162" width="96" height="30" /><rect x="462" y="202" width="76" height="30" />  
</g>  
</svg>

> [!question] Entry Prediction  
> Over the next 20 years, which country will be pressed mainly for **schools and jobs**, and which for **pensions and care**? Will B's group aged 20–59 grow, shrink or stay the same? Commit to an answer before opening.

> [!check]- Answer & Why  
> [Inference] A will be pressed mainly for schools and jobs, and B for pensions and care. B's 20–59 group shrinks, because the people who will replace today's older workers are already born, and there are fewer of them. You will prove this by hand below. A is shaped like Nigeria and B like Germany.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a building with floors

Picture a building where each floor holds one 20-year age group. Every 20 years, everyone climbs one floor. Some do not survive the climb, some people move in or out, and newborns fill the ground floor.

So you already know a lot about the upper floors in 20 years: **look one floor down today.**

Where the picture breaks: a real building has fixed floors and doors. Real people die at any age and migrate, and today's picture cannot tell you how many babies will arrive.

#### Representational: the move

```mermaid
flowchart LR
    B["Births not yet happened"] --> N0["0–19 in 20 years: schools"]
    A0["0–19 today"] -->|"up 20 years"| A1["20–39: first jobs"]
    A1T["20–39 today"] -->|"up 20 years"| A2["40–59: jobs"]
    A2T["40–59 today"] -->|"up 20 years"| A3["60–79: pensions and care"]
    A3T["60–79 today"] -->|"up 20 years"| A4["80+: heavy care"]
```

#### Worked example: Pyramid A

For now, assume nobody migrates. The survival numbers are invented for practice.

| Today | Survival assumed | Arithmetic | In 20 years |
| --- | --- | --- | --- |
| 0–19: 50 | 9 in 10 | 50 × 0.9 | 20–39: **45** |
| 20–39: 31 | 8 in 10 | 31 × 0.8 | 40–59: **24.8** |
| 40–59: 14 | 6 in 10 | 14 × 0.6 | 60–79: **8.4** |
| 60–79: 4.5 | 2 in 10 | 4.5 × 0.2 | 80+: **0.9** |

Step by step, with the reason for each:

1. **Shift every bar up one band**, because everyone gets 20 years older.
2. **Shrink each bar by its survival number**, because not everyone lives 20 more years.
3. **Drop today's 80+**, because very few will be alive at 100 or more.
4. **Leave the new 0–19 bar blank**, because those people are not born yet.
5. **Compare the same ages, then and now.** Ages 20–59 go from 31 + 14 = 45 to 45 + 24.8 = **69.8**, up about 55%. Ages 60 and over go from 5 to **9.3**.

[Inference] State A must school a huge group now and then find room for far more working-age adults. Its older group nearly doubles too, but stays small beside the working-age group.

#### Faded example: your turn on Pyramid B

> [!question] Move Pyramid B forward 20 years  
> Today: 0–19 = 19, 20–39 = 24, 40–59 = 27, 60–79 = 23.  
> Survival, in the same order: 10 in 10, 9.5 in 10, 9 in 10, 4 in 10.  
> Find the four new bars, the change in ages 20–59, and the change in ages 60+ (today 23 + 7 = 30). Then name the pressure.

> [!check]- Answer & Why
>
> - 20–39: 19 × 1.0 = **19** (today 24)
> - 40–59: 24 × 0.95 = **22.8** (today 27)
> - 60–79: 27 × 0.9 = **24.3** (today 23)
> - 80+: 23 × 0.4 = **9.2** (today 7)
>
> Ages 20–59 fall from 51 to **41.8**, about 18% fewer. Ages 60+ rise from 30 to **33.5**.
>
> [Inference] State B is pressed for pensions and care, with fewer working-age people available to pay for and provide them. The cause is visible in today's picture: each younger bar is smaller than the one it will replace.

#### Abstract: the invariant rule

This move is called **cohort aging forward**:

$$
\text{size 20 years from now, one band up} = \text{size today} \times s + m
$$

Here $s$ is the share who survive, and $m$ is the number who move in minus the number who move out, counted among those still alive at the end.

Two patterns now have names:

- **Youth bulge:** an unusually large share of young people compared with older adults, especially as they reach adulthood. A very wide base is a bulge on its way.
- **Population aging:** the *share* of older people rises over time, so the middle age (median age) tends to rise too.

#### The real countries

- **Nigeria:** One listing based on United Nations data gives, for 2024, a median age of 19.0, with 41.0% under 15 and 3.0% aged 65 or older. Another puts the median at 17.9 and births per woman at 4.4. Treat exact values with care: some published age figures are projections from the 2006 census. [Nigeria Population Pyramid 2024 +2](https://www.populationpyramid.net/nigeria/2024/)
- **Germany:** A listing drawing on the federal statistics office gives 13.9% under 15, 24.2% aged 65 or older, and a median age of 45.7. Births per woman were 1.32 in 2025. [populationpyramids](https://www.populationpyramids.org/germany)[Wikipedia](https://en.wikipedia.org/wiki/Demographics_of_Germany)
- **Germany's outlook:** The statistics office projects that one person in four will be 67 or older in 2035. It also reports that even high immigration cannot stop the working-age group from shrinking. [destatis](https://www.destatis.de/EN/Press/2025/12/PE25_446_12.html?nn=263424)[destatis](https://www.destatis.de/EN/Press/2025/12/PE25_446_12.html)

### First-Principles Mechanism & Misconceptions

**Why the tool works:** nobody can skip an age. A country's 40-year-olds in 20 years must be today's 20-year-olds who survived and stayed, plus newcomers. Needs also arrive by age: school in childhood, work in adulthood, more care in old age. [Inference] A large cohort therefore sends its government a bill whose rough date can be seen in advance.

**Where it can fail:** war, disease or famine can change $s$. Large movements of people can change $m$. Not everyone aged 20–59 has paid work, and many people past 60 still do.

#### Misconception 1: "A young population is automatically good (or automatically dangerous)"

> [!question] Predict  
> Countries C and D both have Pyramid A. C adds school places and jobs keep pace. D adds university places, but jobs barely grow. Does the pyramid tell you they will turn out the same?

> [!check]- Answer & Why  
> **Refute:** No. The pyramid is identical, so it cannot by itself explain a difference between them. Research by Henrik Urdal found that youth bulges raise the expected risk of political violence, yet he also stressed that most countries with large youth bulges avoid conflict most of the time.  
> [prio](https://prio.org/publications/357)[csis-website-prod.s3.amazonaws.com](https://csis-website-prod.s3.amazonaws.com/s3fs-public/legacy_files/files/attachments/071005_gai_presentation.pdf)  
> **Repair:** A bulge is *pressure and possibility*. [Inference] The outcome depends on schooling, jobs and how the government responds.

#### Misconception 2: "If births drop, the workforce shrinks right away"

> [!question] Predict  
> Births in a country suddenly halve this year. What does this do to the number of people aged 20–59 over the next 10 years?

> [!check]- Answer & Why  
> **Refute:** Nothing, directly. Everyone who will be 20–59 during those years is already born. The smaller cohort is at most 10 years old at the end.
>
> **Repair:** A birth drop reaches schools within several years, but takes about 20 years to reach the 20–59 group. The reverse also matters. [Inference] In Pyramid A, the 20–39 group grows from 31 to 45, so total births could stay high for a while even if each woman has fewer children.

#### Two more traps

- **"Culture fixes the pyramid forever."** One data table shows Nigeria's births per woman falling from about 6.1 in 2005 to about 4.4 in 2024. A pyramid records past behavior, which can change. [demographer](https://demographer.org/countries/nigeria-demographics/)
- **"Copy the rich country's system."** [Inference] A pension paid for by deductions from today's recorded paychecks assumes enough workers have such paychecks. Check that before moving Germany's design elsewhere. Income per person (GDP per capita) alone will not tell you this, or which ages are crowded.

### Contrasting Cases

| Case | What you see | 20-year move shows | Verdict |
| --- | --- | --- | --- |
| **A** (Nigeria-like) | Widest at the bottom | Many more working-age adults | Youth bulge pressure: schools, jobs |
| **B** (Germany-like) | Widest in the middle, narrow base | Fewer working-age, more older people | Population aging: pensions, care |
| **Non-example 1** | Huge country, all bars roughly equal up to old age | No unusual young share | Many young people, but **no youth bulge** |
| **Non-example 2** | Every age band doubles | Twice as many old people, same share | **Not population aging** |

[Inference] The two non-examples teach the same habit: check the share to name the pattern, then check the count to size the bill.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: why can you estimate the number of 40–59-year-olds in 20 years, but not the number of 0–19-year-olds with the same confidence?

> [!check]- Answer & Why  
> The future 40–59 group is alive today as the 20–39 group, so you only adjust for deaths and migration. Most of the future 0–19 group is not born yet, and births cannot be read off today's bars with certainty.

> [!question] 2. Discrimination  
> Country E's number of people over 60 rises from 8 million to 12 million. Its total population rises from 80 million to 120 million. Is this population aging?

> [!check]- Answer & Why  
> Not on this measure. The share was 8 ÷ 80 = 10% and is 12 ÷ 120 = 10%. More older people still means more care to provide, but the age mix among old and everyone else has not tilted toward the old.

> [!question] 3. Novel transfer  
> Pyramid F per 100 people today: 0–19 = 22, 20–39 = 38, 40–59 = 26, 60–79 = 12, 80+ = 2. Survival from the four lower bands: 0.95, 0.9, 0.8, 0.25. Assume no migration. Move it forward 20 years. What presses the government now, and what later?

> [!check]- Answer & Why
>
> - 20–39: 22 × 0.95 = **20.9**
> - 40–59: 38 × 0.9 = **34.2**
> - 60–79: 26 × 0.8 = **20.8**
> - 80+: 12 × 0.25 = **3.0**
>
> Ages 20–59 fall from 64 to **55.1**. Ages 60+ rise from 14 to **23.8**.
>
> [Inference] **Now:** jobs, because the 20–39 bulge is large. **In 20 years:** rising pension and care demand. **After that:** still more, as the bulge (then 34.2) moves past 60. F shows that one cohort can press for jobs first and pensions later.

> [!question] 4. Spiral link: reading a pyramid  
> A pyramid's bottom bar is clearly narrower than the two bars above it. What does this suggest about the past, and what does it warn about the future?

> [!check]- Answer & Why  
> [Inference] It suggests recent years produced fewer children than earlier cohorts, often because of fewer births, though migration or child deaths could play a part. It warns that the smaller group will later take over the places of larger ones, unless newcomers fill the gap.

### Retention Anchors

**Primitives**

- **Cohort aging forward:** shift up, adjust for survival, adjust for migration, leave unborn ages open.
- **Youth bulge:** an unusually large share of young people.
- **Population aging:** a rising share of older people.

**Causal links**

- Large young cohort → school demand → job demand about 20 years on.
- Large middle cohort with a smaller one below → more retirees and fewer replacements.
- Fewer births → schools feel it first → the working-age group feels it about 20 years later.

**Refuted**

- A young population does not guarantee either prosperity or unrest.
- A birth drop does not shrink the workforce right away.
- A pyramid is not fixed destiny, and one country's remedy may not fit another.
