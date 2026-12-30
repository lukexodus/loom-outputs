## Reading an Outbreak Curve

### Advance Organizer

**Where you are.** You can already judge tests, treatments and studies. This chapter turns to **outbreaks**, where more people than usual get the same illness in one place and time.

**What you need.** Adding gives the same step each time (5, 10, 15), while multiplying gives the same ratio each time (5, 10, 20).

**Problem solved.** A chart shows sick people per day, and someone says, "It's nearly over." You will learn to tell how the illness is probably spreading, and whether the newest part of the chart can be trusted.

All outbreaks and numbers below are invented for practice.

> [!question] Entry Prediction  
> Today a town charts its sick people by the day their symptoms began. For the last seven days, oldest first, the chart reads:
>
> **6, 9, 14, 19, 12, 7, 2**
>
> Is the outbreak (A) ending, (B) still growing, or (C) impossible to judge from this alone? Commit to one and say why.

> [!check]- Answer & Why  
> **C.** The shape invites you to say A. But people who fell ill in the last few days may not have seen a doctor, been tested or been written into the records yet. Those bars can still grow. A real decline and late paperwork can produce the same picture today.

### Concrete-to-Abstract Model

#### Two ways to get sick

At a Saturday picnic, many guests eat from **one shared dish** that carries a germ. They are **exposed** (the germ gets into them) at about the same time.

On a nearby street, a different illness goes **house to house**. One person gets sick and passes the germ to neighbours, who later pass it to others.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![Left, many picnic guests take food from one bowl. Right, illness moves from one house to others in a branching chain.](Attachments/ch06_it01_v1.jpg)
*One source reaching many at once, versus an illness that needs a new step for each new group.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

In the picture, **many exposed together** happens in one step. Illness **passed on in steps** needs time between each group.

#### Why people don't fall ill at the same moment

A germ usually needs time to multiply inside the body before you feel anything. The time from exposure to first symptoms is the **incubation period**. It differs from person to person.

The day symptoms start is called **onset**. A **case** is one person who has the illness.

Suppose the picnic germ has an incubation period of 1 to 3 days, most often 2. Saturday is day 0.

| Day symptoms began | Day 1 (Sun) | Day 2 (Mon) | Day 3 (Tue) |
| --- | --- | --- | --- |
| Cases | 7 | 15 | 8 |

One meal therefore gives a **hump**, not a single spike.

#### Turning the list into a curve

An **epidemic curve by onset date** is a bar chart. Across the bottom is the day symptoms began. Bar height is the number of cases who began that day.

For the street, suppose incubation is 3 to 5 days, and each person passes the germ to 2 others on the day their own symptoms start.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Two epidemic curves compared (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>Shared source versus person-to-person curves (svg_diagram)</title>  
<text x="20" y="20" fill="`#888888`" font-size="14" font-weight="bold">A. Picnic: one shared source (svg_diagram)</text>  
<line x1="30" y1="170" x2="630" y2="170" stroke="`#888888`" />  
<g fill="`#e08a1e`"><rect x="75" y="114" width="30" height="56" /><rect x="115" y="50" width="30" height="120" /><rect x="155" y="106" width="30" height="64" /></g>  
<g fill="`#888888`" text-anchor="middle"><text x="90" y="108">7</text><text x="130" y="44">15</text><text x="170" y="100">8</text><text x="50" y="186">0</text><text x="90" y="186">1</text><text x="130" y="186">2</text><text x="170" y="186">3</text><text x="50" y="162">meal</text></g>  
<text x="20" y="225" fill="`#888888`" font-size="14" font-weight="bold">B. Street: person to person</text>  
<line x1="30" y1="290" x2="630" y2="290" stroke="`#888888`" />  
<g fill="`#3b82f6`"><rect x="35" y="282" width="30" height="8" /><rect x="195" y="274" width="30" height="16" /><rect x="315" y="282" width="30" height="8" /><rect x="355" y="274" width="30" height="16" /><rect x="395" y="282" width="30" height="8" /><rect x="435" y="282" width="30" height="8" /><rect x="475" y="274" width="30" height="16" /><rect x="515" y="266" width="30" height="24" /><rect x="555" y="282" width="30" height="8" /><rect x="595" y="282" width="30" height="8" /></g>  
<g fill="`#888888`" text-anchor="middle"><text x="50" y="306">0</text><text x="90" y="306">1</text><text x="130" y="306">2</text><text x="170" y="306">3</text><text x="210" y="306">4</text><text x="250" y="306">5</text><text x="290" y="306">6</text><text x="330" y="306">7</text><text x="370" y="306">8</text><text x="410" y="306">9</text><text x="450" y="306">10</text><text x="490" y="306">11</text><text x="530" y="306">12</text><text x="570" y="306">13</text><text x="610" y="306">14</text><text x="50" y="326">first case</text><text x="210" y="326">wave of 2</text><text x="370" y="326">wave of 4</text><text x="530" y="326">wave of 8</text><text x="330" y="350">Day symptoms began</text></g>  
</svg>

#### Reading the two shapes

| Clue | Shared source (one moment) | Person to person |
| --- | --- | --- |
| Shape | One hump, quick rise, then fall | Successive waves |
| Width | Fits inside the incubation range | Stretches well beyond it |
| Later pattern | Stops unless something else spreads it | Waves roughly an incubation period apart |

The street's waves of 1, 2, 4, 8 show **multiplying**, the pattern you met earlier. Notice that later waves also get wider and start to blur together, because differences in timing pile up from step to step.

The shape is a clue, not proof. A source that stays contaminated, such as a dirty water tank still in use, can give a long run of cases with no person-to-person spread. Real passing-on can also happen before or after onset, which shifts the spacing of waves.

#### Working backward to the exposure

If everyone was exposed at one moment, each case limits when that moment could have been:

$$
\text{last onset} - \text{longest incubation} \;\le\; \text{exposure day} \;\le\; \text{first onset} - \text{shortest incubation}
$$

For the picnic, the earliest possible day is $3 - 3 = 0$ and the latest is $1 - 1 = 0$. Both point to Saturday.

#### Why the newest bars are low

After onset, a person has to seek care, get tested and be recorded. The time from onset until the case appears in the count is the **reporting delay**.

```mermaid
flowchart LR
    E["Germ gets in<br/>(exposure)"] -->|"incubation period"| O["Symptoms start<br/>(onset: the date plotted)"]
    O -->|"reporting delay:<br/>visit, test, record"| C["Case appears<br/>in the count"]
```

Suppose that after 1 day, 20% of cases have been counted; after 2 days, 50%; after 3 days, 80%; and after 4 or more, all of them. Same-day counting is 0%.

Now let exactly 20 people fall ill **every day**, and look on Sunday.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 230" role="img" aria-label="Reporting delay makes a flat outbreak look like it is falling (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>Flat truth, falling picture (svg_diagram)</title>  
<text x="10" y="18" fill="`#888888`" font-size="14" font-weight="bold">A flat outbreak seen on Sunday (svg_diagram)</text>  
<text x="10" y="38" fill="`#888888`">Dashed: really fell ill. Solid: counted so far.</text>  
<g fill="`#3b82f6`"><rect x="30" y="60" width="40" height="120" /><rect x="94" y="60" width="40" height="120" /><rect x="158" y="60" width="40" height="120" /><rect x="222" y="84" width="40" height="96" /><rect x="286" y="120" width="40" height="60" /><rect x="350" y="156" width="40" height="24" /></g>  
<g fill="none" stroke="`#888888`" stroke-dasharray="4 3"><rect x="30" y="60" width="40" height="120" /><rect x="94" y="60" width="40" height="120" /><rect x="158" y="60" width="40" height="120" /><rect x="222" y="60" width="40" height="120" /><rect x="286" y="60" width="40" height="120" /><rect x="350" y="60" width="40" height="120" /><rect x="414" y="60" width="40" height="120" /></g>  
<line x1="20" y1="180" x2="465" y2="180" stroke="`#888888`" />  
<g fill="`#888888`" text-anchor="middle"><text x="50" y="196">Mon</text><text x="114" y="196">Tue</text><text x="178" y="196">Wed</text><text x="242" y="196">Thu</text><text x="306" y="196">Fri</text><text x="370" y="196">Sat</text><text x="434" y="196">Sun</text><text x="50" y="216">20</text><text x="114" y="216">20</text><text x="178" y="216">20</text><text x="242" y="216">16</text><text x="306" y="216">10</text><text x="370" y="216">4</text><text x="434" y="216">0</text></g>  
</svg>

Nothing about the illness changed. The downward slope comes entirely from **how long each bar has had to fill**.

**The rule to keep:** a bar's position shows when people fell ill, but its height today shows only how many of them have been counted so far.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: correcting the recent days

It is Friday. The delay pattern is the one above. A health office has these counts by onset date.

| Onset day | Mon | Tue | Wed | Thu | Fri |
| --- | --- | --- | --- | --- | --- |
| Counted so far | 10 | 16 | 15 | 8 | 0 |

A news report says cases peaked on Tuesday.

**Step 1: Find how old each bar is.** Monday's is 4 days old, then 3, 2, 1 and 0. Age decides how full a bar should be.

**Step 2: Write what you see as part of the whole.** Counted = fraction in so far × true number.

**Step 3: Solve for the true number.** For Thursday, $8 = 0.20 \times T$, so $T = 40$.

| Onset day | Mon | Tue | Wed | Thu | Fri |
| --- | --- | --- | --- | --- | --- |
| Fraction in | 100% | 80% | 50% | 20% | 0% |
| Estimated true cases | 10 | 20 | 30 | 40 | unknown |

**Step 4: Read the corrected shape.** Cases rose by about 10 a day, which is adding rather than multiplying over these four days. The "peak" was produced by the delay.

**Step 5: State the uncertainty.** Thursday's estimate rests on only 20% of its cases. One counted case more or fewer moves it by 5. The delay pattern could also change, for example over a holiday.

#### Faded example: your turn

> [!question] Finish the correction  
> It is Thursday, with the same delay pattern.
>
| Onset day | Sun | Mon | Tue | Wed |
| --- | --- | --- | --- | --- |
| Counted so far | 20 | 24 | 18 | 6 |
| Fraction in | 100% | 80% | 50% | 20% |
| Estimated true | 20 | 30 | ? | ? |
>
> Fill the two gaps. Then judge the claim "cases have dropped from 24 to 6."

> [!check]- Answer & Why  
> Tuesday: $18 / 0.50 = 36$. Wednesday: $6 / 0.20 = 30$.
>
> The claimed drop compares a bar that is 80% full with one that is 20% full. The estimates (20, 30, 36, 30) show a clear rise and then perhaps a levelling. Wednesday's figure is too shaky to establish a turn, since one case either way shifts it by 5.

#### Misconception repair: "Fewer recent cases means it is ending"

**The tempting idea:** the last bars are shorter, so fewer people are falling ill.

**Why it fails:** recent bars are unfinished. Follow one Thursday on which 40 people really fell ill:

| Looked at on | Fri | Sat | Sun | Mon |
| --- | --- | --- | --- | --- |
| Thursday's bar shows | 8 | 20 | 32 | 40 |

The same day's bar grows fivefold while you watch.

**What to do instead:**

1. Check that the chart uses onset date. A chart by the date of the report mixes the delay into its shape.
2. Treat days inside the delay window (here, the last 3 days and today) as incomplete.
3. Compare bars **of the same age**. If last week's 1-day-old bar showed 16 and today's shows 8, that is some evidence of a real fall, provided reporting works the same way.

A recent dip does not show the outbreak is ending, and it does not show the outbreak is continuing. It may really be ending, but you need more complete data to know.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the causes  
> Without looking back, explain (a) why one contaminated meal produces a hump spread over several days, and (b) why a curve can slope down at its right end when daily illness is steady.

> [!check]- Answer & Why  
> (a) Everyone is exposed together, but incubation periods differ, so symptoms start on different days.
>
> (b) Cases take time to reach the count. Newer onset days have had less time, so a smaller fraction of their cases is visible.

> [!question] 2. A new outbreak  
> An illness has an incubation period of 2 to 6 days. Reporting for these dates is complete. Cases at a company, by onset date in March:
>
| 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 3 | 9 | 14 | 8 | 2 | 1 | 4 | 5 | 2 |
>
> What pattern do you suspect, and what date would you investigate?

> [!check]- Answer & Why  
> The large hump from the 9th to the 13th spans 4 days, which fits the incubation range ($6 - 2 = 4$). That suggests a shared source. The exposure window is $13 - 6 = 7$ to $9 - 2 = 7$, so ask about shared food, water or events on **March 7**.
>
> Cases from the 14th onward began at least 7 days after that date, longer than the usual maximum incubation. The smaller second hump suggests person-to-person spread from the first group, although a later second exposure to a source is also possible. Interviews about who ate what and who had contact with whom would help separate these.

> [!question] 3. Judge the headline  
> "Outbreak fading: cases by onset date fell from 30 to 5 over the last three days." What do you say, and what would you ask for?

> [!check]- Answer & Why  
> "Not established yet." The newest days are the least complete. Ask for the usual reporting delay, and compare these bars with what earlier bars showed **at the same age**. Then look again once the days have had time to fill. Without that, the fall from 30 to 5 cannot be split into real decline and missing reports.

### Retention Anchors

**Core primitives**

- **Epidemic curve by onset date:** cases stacked by the day symptoms began.
- **Incubation period:** time from exposure to symptoms; it varies between people.
- **Shared source versus person to person:** one hump from a common exposure, or successive waves as people infect others.
- **Reporting delay:** time from onset until the case is counted.

**Causal edges**

- One exposure moment + varying incubation → one hump.
- Passing from person to person → waves that can grow by multiplying and then blur.
- Reporting delay → recent bars read low.
- Counted so far ÷ fraction expected in → estimated true count.

**Boundary conditions**

- A curve's shape suggests how an illness spreads; it does not prove it.
- A source that stays contaminated can give a long, drawn-out curve.
- A single-moment source should fit the incubation range, allowing for the odd unusual case and dates rounded to whole days.
- Delay corrections are rough when the fraction counted is small or the reporting pattern changes.
