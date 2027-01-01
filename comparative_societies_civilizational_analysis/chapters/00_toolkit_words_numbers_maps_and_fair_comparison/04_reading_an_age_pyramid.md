## Reading an Age Pyramid

### Advance Organizer

**Where you are:** Chapter 0, the Toolkit, unit 4 of 42.

**What you need:** From the unit on fair comparisons, a *total* counts everything, while a *rate* or *per-person figure* divides by a base so that places of different sizes can be compared.

**The problem this solves:** Two countries can report the same total population and contain very different people. One may be full of children who need schools, the other full of retirees who need care. An age pyramid shows which at a glance.

> [!question] Entry Prediction  
> Two towns each have 1,000 people. Women in both have the same number of children over their lives, on average. Town A is full of young adults. Town B is mostly retirees. Will they record the same number of births this year? Commit to an answer and a reason.

> [!check]- Answer & Why  
> No. Town A will record more births because more of its 1,000 people are women of an age to have children. "Children per woman" and "births per 1,000 people" answer different questions. You will calculate the gap below.

### Concrete-to-Abstract Model

#### Start with 100 people

Picture 100 people and ask them to line up by age group. These are rounded teaching figures, modelled on Nigeria and Germany.

| Age group | Nigeria-like | Germany-like |
| --- | --- | --- |
| 75 and over | 1 | 11 |
| 60–74 | 4 | 20 |
| 45–59 | 9 | 21 |
| 30–44 | 16 | 19 |
| 15–29 | 28 | 15 |
| 0–14 | 42 | 14 |
| **Total** | **100** | **100** |

Now turn each queue into a horizontal bar and stack the bars, youngest at the bottom. That is a **population pyramid**: a chart of how many people, or what share of people, fall in each age group. A full one shows males on the left and females on the right.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 265" role="img" style="width:100%;max-width:640px;height:auto">  
<title>Two age pyramids compared (svg_diagram)</title>  
<desc>The Nigeria-like pyramid is widest at ages 0 to 14 and narrows steadily upward. The Germany-like pyramid is narrow at the bottom and widest at ages 45 to 59.</desc>  
<g font-family="sans-serif" font-size="12" fill="currentColor">  
<text x="170" y="25" text-anchor="middle" font-weight="bold">Nigeria-like (%)</text>  
<text x="470" y="25" text-anchor="middle" font-weight="bold">Germany-like (%)</text>  
<text x="320" y="68" text-anchor="middle">75+</text>  
<text x="320" y="98" text-anchor="middle">60–74</text>  
<text x="320" y="128" text-anchor="middle">45–59</text>  
<text x="320" y="158" text-anchor="middle">30–44</text>  
<text x="320" y="188" text-anchor="middle">15–29</text>  
<text x="320" y="218" text-anchor="middle">0–14</text>  
<text x="34" y="68" text-anchor="end">1</text>  
<text x="34" y="98" text-anchor="end">4</text>  
<text x="34" y="128" text-anchor="end">9</text>  
<text x="34" y="158" text-anchor="end">16</text>  
<text x="34" y="188" text-anchor="end">28</text>  
<text x="34" y="218" text-anchor="end">42</text>  
<text x="630" y="68" text-anchor="end">11</text>  
<text x="630" y="98" text-anchor="end">20</text>  
<text x="630" y="128" text-anchor="end">21</text>  
<text x="630" y="158" text-anchor="end">19</text>  
<text x="630" y="188" text-anchor="end">15</text>  
<text x="630" y="218" text-anchor="end">14</text>  
<text x="320" y="255" text-anchor="middle">Dashed line: males left, females right (split evenly for this sketch)</text>  
</g>  
<g fill="`#4c8fbf`">  
<rect x="167" y="50" width="6" height="28" />  
<rect x="158" y="80" width="24" height="28" />  
<rect x="143" y="110" width="54" height="28" />  
<rect x="122" y="140" width="96" height="28" />  
<rect x="86" y="170" width="168" height="28" />  
<rect x="44" y="200" width="252" height="28" />  
</g>  
<g fill="`#c9833f`">  
<rect x="437" y="50" width="66" height="28" />  
<rect x="410" y="80" width="120" height="28" />  
<rect x="407" y="110" width="126" height="28" />  
<rect x="413" y="140" width="114" height="28" />  
<rect x="425" y="170" width="90" height="28" />  
<rect x="428" y="200" width="84" height="28" />  
</g>  
<g stroke="currentColor" stroke-dasharray="4 3">  
<line x1="170" y1="45" x2="170" y2="232" />  
<line x1="470" y1="45" x2="470" y2="232" />  
</g>  
</svg>

**Sketching by hand:** use age groups of equal width, pick one scale (say 1 cm for 10 people in 100), put half of each bar on either side of a centre line, and stack upward. The "75 and over" bar is the exception to equal width because it has no upper limit.

**First reading move:** compare the bottom bar with the ones above it. Nigeria-like: 42 is *larger* than 28. Germany-like: 14 is slightly *smaller* than 15, and far smaller than 21.

#### Two numbers that add to the picture

**Median age** is the age that splits a population into halves: half are younger, half older. It compresses the whole pyramid into one number.

**Total fertility rate (TFR)** is the number of children a woman would have over her life if, at each age, she had births at this year's rates for that age. It is a summary of *this year*, not a count of any real woman's children. As a benchmark, about 2.1 keeps one generation roughly the same size as the last, where few children die and ignoring migration.

The **birth rate** is something else: births in a year per 1,000 people of *all* ages and both sexes.

```mermaid
flowchart TD
    A["Children per woman<br/>(total fertility rate)"] --> C["Births per 1,000 people<br/>(birth rate)"]
    B["Share of people who are women<br/>of childbearing age"] --> C
    C -->|"year after year"| D["Bottom of the pyramid"]
    E["Deaths, and people moving<br/>in or out"] --> F["Every bar, at any height"]
    D --> G["Pyramid shape"]
    F --> G
    G --> H["Median age<br/>(one-number summary)"]
```

**The invariant (what always holds):** the pyramid shows *who is here now*, median age says *where the middle is*, and TFR says *how many births per woman the current rates imply*.

#### Check against real figures

Estimates built on United Nations data put Nigeria's median age at 19.0 years in 2024, with 41.0% aged 0–14. Germany's median age was 46.3, with 13.9% aged 0–14. Germany's TFR is about 1.39, and Nigeria's was 4.38 in 2024. [populationpyramid +2](https://www.populationpyramid.net/nigeria/2024/)

Treat decimals with care. Nigeria's figures are projections based on the 2006 Population Census, and other sources differ somewhat. [Wikipedia](https://en.wikipedia.org/wiki/Demographics_of_Nigeria)

### Worked → Faded Practice + Misconception Repair

#### Worked example: the Nigeria-like column

| Step | Action | Why |
| --- | --- | --- |
| 1. Check the base | The shares add to 100 | Shares are rates per 100, so countries of any size can be compared. They hide the total. |
| 2. Sketch | Widest bar (42) at the bottom, narrowing to 1 at the top | Height means age, width means share. |
| 3. Compare the bottom | 42 > 28: the youngest group is larger | Children are numerous relative to the adults above them. |
| 4. Find the middle group | 0–14 holds 42. Adding 15–29 reaches 70, so the 50th person is in 15–29 | The median is where the running total passes 50. |
| 5. Estimate within the group | See below | This assumes people are spread evenly across the group. |

$$
\text{median} \approx L + \frac{50 - B}{S} \times w
$$

Here $L$ is the age where the middle group starts, $B$ is the percentage below it, $S$ is that group's percentage and $w$ is its width in years.

$$
15 + \frac{50-42}{28}\times 15 \approx 19.3
$$

**Step 6, add TFR.** A value above 4 says current birth rates per woman are well above 2.1. The pyramid alone cannot separate "many children per woman" from "many women of childbearing age."

> [!question] Faded step: Country M  
> Shares from youngest to oldest are 20, 23, 24, 19, 11, 3. TFR is 1.6.
>
> 1. Is the youngest group larger or smaller than the one above?
> 2. Estimate the median age.
> 3. What does the TFR add?

> [!check]- Answer & Why
>
> 1. **Smaller** (20 < 23). The base has narrowed.
> 2. The running total is 20, then 43, then 67, so the middle is in 30–44: $30 + \frac{50-43}{24}\times 15 \approx 34.4$.
> 3. At 1.6, current fertility is below 2.1. This supports reading the narrow base as partly due to fewer children per woman. The base alone could not show that.

#### Misconception 1: "TFR and birth rate are the same measure"

Take two invented towns of 1,000 people. To keep the arithmetic simple, each woman aged 15–49 has a 0.06 chance of giving birth each year. Over those 35 years, TFR is $0.06 \times 35 = 2.1$.

| Town | Women aged 15–49 | Births this year | Birth rate per 1,000 | TFR |
| --- | --- | --- | --- | --- |
| A (young) | 280 | $280 \times 0.06 = 16.8$ | 16.8 | 2.1 |
| B (old) | 200 | $200 \times 0.06 = 12$ | 12.0 | 2.1 |

Same TFR, different birth rates.

> [!question] Your turn  
> In Town C, there are 280 women aged 15–49, and each has a 0.05 yearly chance of giving birth. Compare C with B on both measures.

> [!check]- Answer & Why  
> TFR is $0.05 \times 35 = 1.75$, lower than B's 2.1. The birth rate is $280 \times 0.05 = 14$ per 1,000, **higher** than B's 12. C's women have fewer children each, but C has many more potential mothers. So a ranking by birth rate can reverse a ranking by TFR.

#### Misconception 2: "A wide base means a country is overcrowded"

Crowding is about people per area. A pyramid contains no area at all.

|  | Niger | Japan |
| --- | --- | --- |
| Shape | Very wide base | Narrow base |
| People per km² | about 21 | about 328 |

Niger had 20.7 people per km² and a TFR of 6.06 in 2023. Japan has 328 per km² and a median age of 50.8. A wide base means *young relative to its own adults*. [ourworldindata +2](https://ourworldindata.org/profile/population-demography/niger)

#### From shape to questions about state and society

A shape tells you where to look. It does not give the verdict.

| Shape | Ask about |
| --- | --- |
| Wide base | Are there enough school places, clinics and first jobs? Do young people believe the rules give them a fair chance? |
| Narrow base, heavy top | Who pays for pensions and care? Do workers and retirees accept the bargain? |

**Why copying institutions can fail.** Suppose today's workers pay today's pensions. The Germany-like column has $55$ people aged 15–59 and $31$ aged 60 or over, under 2 to 1. The Nigeria-like column has $86$ and $5$, about 17 to 1. Copying Germany's system into the younger country might look easy. But being of working age is not the same as holding a recorded payroll job that can be taxed. Where much work is informal, the same formal rule may collect far less.

**Fertility is not fixed by culture.** Nigeria's TFR fell from 6.32 in 1994 to 4.38 in 2024. Iran's fell from above 6 in the mid-1980s to about 2 roughly two decades later. [un](https://www.un.org/development/desa/pd/sites/www.un.org.development.desa.pd/files/undesa_pd_2025_wfr_2024_final.pdf)

**Link to per-person figures.** GDP per capita divides by everyone, children included, so age mix affects it. Neither it nor a pyramid tells you how much people trust one another. You need separate evidence for that.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says, "Place X has a higher birth rate than Place Y, so women in X must have more children." Explain why this does not follow, and what you would check.

> [!check]- Answer & Why  
> The birth rate divides births by *all* people. It depends both on how many children women have and on what share of people are women of childbearing age. X might simply have more such women. Check the TFR, which is built from births per woman at each age and so is not driven by the age mix in the same way.

> [!question] 2. Diagnose an unseen country  
> Country Q is small, dry and exports oil. For decades it has recruited foreign workers, mostly men, on temporary contracts. Its state provides generous benefits to citizens only. Shares from youngest to oldest are 15, 22, 40, 18, 4, 1. TFR is 1.6.
>
> Sketch it. Compare the bottom with the group above. Estimate the median. Say what TFR adds. Name one likely state–society tension and one thing you *cannot* conclude.

> [!check]- Answer & Why  
> **Sketch:** narrow base, a large swelling at 30–44 and a very thin top. An even male–female split would be misleading here. With mostly male workers arriving, the left side of the working ages should be much wider.
>
> **Bottom:** smaller (15 < 22).
>
> **Median:** the running total is 15, then 37, then 77, so $30 + \frac{50-37}{40}\times 15 \approx 34.9$.
>
> **TFR:** 1.6 is below 2.1. But the small share of children also reflects the many adult workers who enlarge the total. TFR and migration are separate influences on the shape.
>
> **Possible tension:** many residents work and live there without the benefits or standing that citizens get. Tension could arise over residency, labour rights and what citizens owe newcomers. This is an inference to test, since the pyramid does not show it.
>
> **Cannot conclude:** that the country is overcrowded (no area figure), that trust is high or low, or that the state is unstable. A median near 35 also does not mean citizens and foreign workers have similar age mixes.

### Retention Anchors

**Core primitives**

- **Population pyramid:** age groups stacked, youngest at the bottom, width showing number or share.
- **Median age:** half the people are younger, half older.
- **Total fertility rate:** births per woman over a lifetime at this year's age-by-age rates.

**Causal edges**

- Children per woman + share of women of childbearing age → birth rate.
- Births, deaths and migration → pyramid shape.
- Pyramid shape → pressures on schools, jobs, pensions and care.

**Boundary conditions**

- Shares hide total size.
- A narrow base does not always mean an old population, as Country Q shows.
- Age shape says nothing by itself about crowding, trust or cohesion.
- Median age can match in two countries whose pyramids differ.

**Sources:** [UN World Fertility 2024](https://www.un.org/development/desa/pd/sites/www.un.org.development.desa.pd/files/undesa_pd_2025_wfr_2024_final.pdf) · [Nigeria pyramid 2024](https://www.populationpyramid.net/nigeria/2024/) · [Germany and Nigeria comparison](https://georank.org/demographics/germany/nigeria) · [Demographics of Nigeria](https://en.wikipedia.org/wiki/Demographics_of_Nigeria) · [Niger profile, Our World in Data](https://ourworldindata.org/profile/population-demography/niger) · [Japan and Niger area and density](https://worldstats.io/compare/jp-vs-ne) · [Japan and Niger demographics](https://georank.org/demographics/japan/niger)
