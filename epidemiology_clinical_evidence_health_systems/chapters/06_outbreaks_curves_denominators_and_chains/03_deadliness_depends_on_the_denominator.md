## Deadliness Depends on the Denominator

### Advance Organizer

**Where you are.** In Chapter 6 you are reading outbreaks. This unit asks how deadly an outbreak is. The next one asks how many people each case infects.

**What you need from before.**

- **ch06.it02:** an attack rate is the share of a defined group who became cases during an outbreak.
- **ch04.it04:** who ends up in your data, and how they got there, can tilt the answer.

**Three plain-English terms.**

- An **infection** is any time the germ gets into someone, with or without symptoms.
- A **confirmed case** is an infection that a test has verified and someone has recorded.
- **Onset** is the day a person's symptoms start.

**The problem solved.** "This disease kills 1 in 100" sounds like one fact. It is a fraction, and you have to ask who was counted on top, who was counted underneath, and whether their stories have finished.

> [!question] Entry Prediction  
> A town of 55,000 is in an outbreak. By the end of week 4 it has **1,500 confirmed cases** and **15 deaths**, which is 1%. Deaths usually come about two weeks after onset, and many mild infections are never tested.
>
> 1. Once every case has recovered or died, will deaths ÷ confirmed cases be higher than, lower than, or about 1%?
> 2. Will deaths ÷ *everyone infected* be higher or lower than your answer to question 1?
>
> Write one reason for each before opening.

> [!check]- Answer & Why
>
> 1. **Higher.** Many of the 1,500 became ill too recently to have died yet. They are already underneath the fraction, but their deaths are not yet on top.
> 2. **Lower.** Untested infections belong underneath. Adding them makes the denominator bigger.
>
> These are two separate problems pushing in opposite directions. The worked example puts numbers on both.

### Concrete-to-Abstract Model

#### Case 1: same germ, different people counted

Two towns each have 1,000 infections and 10 deaths. All who died had been tested.

|  | Town A | Town B |
| --- | --- | --- |
| Who gets tested | Mainly people sick enough for hospital | Many people with milder illness too |
| Confirmed cases | 100 | 500 |
| Deaths | 10 | 10 |
| Deaths ÷ confirmed cases | **10%** | **2%** |
| Deaths ÷ all infections | **1%** | **1%** |

The germ did the same thing in both towns. Only the counting differed. This echoes **ch01.it04 (Same Test, Different Crowd)**: change who is in the crowd, and a number that seemed to belong to the test, or here to the germ, changes too.

Now the names:

- **Case fatality ratio (CFR):** deaths from the disease ÷ *confirmed cases*. It is often called the "case fatality rate", but it is a share, not a rate per unit of time.
- **Infection fatality ratio (IFR):** deaths from the disease ÷ *all infections*.
- **Under-ascertainment:** real events that never make it into the count. To *ascertain* means to find out.

```mermaid
flowchart TD
    A["All infections"] -->|"tested and recorded"| B["Confirmed cases"]
    A -->|"never tested or recorded"| C["Missed infections"]
    B --> D["Died"]
    B --> E["Recovered"]
    B --> F["Outcome not yet known"]
    B -. "bottom of CFR" .-> G["CFR"]
    D -. "top of CFR" .-> G
    A -. "bottom of IFR" .-> H["IFR"]
    D -. "top of IFR" .-> H
    C -. "any deaths here also belong on top of IFR" .-> H
```

#### Case 2: the deaths that have not happened yet

**Death lag** is the delay between becoming a case (here, onset) and dying. It differs from reporting delay, which is the time it takes an event that *has happened* to show up in the data. Death lag is time the illness itself takes.

The picture below assumes every death comes exactly two weeks after onset, a simplification.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="(svg_diagram) Weekly cases and deaths, with deaths trailing by two weeks" font-family="sans-serif" font-size="12">  
 <title>(svg_diagram) Deaths trail cases by two weeks</title>  
 <rect x="0" y="0" width="640" height="360" fill="`#ffffff`" />  
 <text x="20" y="20" font-size="14" font-weight="bold" fill="`#222222`">(svg_diagram) Deaths trail cases by two weeks</text>  
 <text x="20" y="44" fill="`#222222`">Confirmed cases, by week of onset</text>  
 <rect x="62" y="156" width="36" height="14" fill="`#4a78b5`" />  
 <rect x="124" y="142" width="36" height="28" fill="`#4a78b5`" />  
 <rect x="186" y="115" width="36" height="55" fill="`#d9822b`" />  
 <rect x="248" y="60" width="36" height="110" fill="`#d9822b`" />  
 <rect x="310" y="115" width="36" height="55" fill="`#4a78b5`" opacity="0.35" />  
 <rect x="372" y="142" width="36" height="28" fill="`#4a78b5`" opacity="0.35" />  
 <rect x="434" y="156" width="36" height="14" fill="`#4a78b5`" opacity="0.35" />  
 <g text-anchor="middle" fill="`#222222`">  
 <text x="80" y="151">100</text>  
 <text x="142" y="137">200</text>  
 <text x="204" y="110">400</text>  
 <text x="266" y="55">800</text>  
 <text x="328" y="110">400</text>  
 <text x="390" y="137">200</text>  
 <text x="452" y="151">100</text>  
 </g>  
 <text x="20" y="196" fill="`#222222`">Deaths, by week of death (own scale)</text>  
 <rect x="186" y="299" width="36" height="11" fill="`#7a1f1f`" />  
 <rect x="248" y="287" width="36" height="23" fill="`#7a1f1f`" />  
 <rect x="310" y="265" width="36" height="45" fill="`#7a1f1f`" opacity="0.35" />  
 <rect x="372" y="220" width="36" height="90" fill="`#7a1f1f`" opacity="0.35" />  
 <rect x="434" y="265" width="36" height="45" fill="`#7a1f1f`" opacity="0.35" />  
 <rect x="496" y="287" width="36" height="23" fill="`#7a1f1f`" opacity="0.35" />  
 <rect x="558" y="299" width="36" height="11" fill="`#7a1f1f`" opacity="0.35" />  
 <g text-anchor="middle" fill="`#222222`">  
 <text x="204" y="294">5</text>  
 <text x="266" y="282">10</text>  
 <text x="328" y="260">20</text>  
 <text x="390" y="215">40</text>  
 <text x="452" y="260">20</text>  
 <text x="514" y="282">10</text>  
 <text x="576" y="294">5</text>  
 <text x="80" y="328">W1</text>  
 <text x="142" y="328">W2</text>  
 <text x="204" y="328">W3</text>  
 <text x="266" y="328">W4</text>  
 <text x="328" y="328">W5</text>  
 <text x="390" y="328">W6</text>  
 <text x="452" y="328">W7</text>  
 <text x="514" y="328">W8</text>  
 <text x="576" y="328">W9</text>  
 </g>  
 <path d="M266 173 L266 186 L390 186 L390 201" fill="none" stroke="`#222222`" stroke-width="1.5" />  
 <polygon points="386,198 394,198 390,205" fill="`#222222`" />  
 <text x="345" y="182" text-anchor="middle" fill="`#222222`">2 weeks later</text>  
 <line x1="297" y1="48" x2="297" y2="316" stroke="`#222222`" stroke-width="1.5" stroke-dasharray="5 4" />  
 <text x="303" y="62" fill="`#222222`">"today": end of week 4</text>  
 <text x="20" y="348" fill="`#222222`">Orange: cases whose deaths are still to come. Faded: not yet happened.</text>  
</svg>

#### The rule underneath

> **Invariant:** a clean fatality figure follows **one group of people** until **every story has finished**. Deaths on top must come from the same people counted underneath.

| What is wrong with the count | Short on | Which way the figure is off |
| --- | --- | --- |
| Mild infections never tested | Bottom | **Too high** as a guide to risk per infection |
| Recent cases not yet resolved | Top | Running-total CFR is **too low** |
| Deaths from the disease never identified | Top | **Too low** |

### Worked → Faded Practice + Misconception Repair

#### Worked example: the town of 55,000

**Step 1. Compute the headline figure.**

$$
\frac{15 \text{ deaths}}{1{,}500 \text{ cases}} = 1\%
$$

*Why check it:* 1,200 of those cases began in weeks 3 and 4. With a two-week lag, none of their deaths can be in the count yet.

**Step 2. Match the deaths to the people they came from.** Deaths by the end of week 4 came from weeks 1 and 2, which had $100 + 200 = 300$ cases.

$$
\text{CFR} = \frac{15}{300} = 5\%
$$

*Why:* top and bottom now describe the same people, and their outcomes are known. With only 15 deaths, random variation is large, so treat 5% as an early estimate. Real lags vary from person to person, so analysts follow each onset group until its outcomes are in.

**Step 3. Check after the outbreak ends.** There were 2,200 cases and 110 deaths, so CFR $= 110 / 2{,}200 = 5\%$.

**Step 4. Watch the headline move while the germ stays the same.**

| End of week | Running cases | Running deaths | Deaths ÷ cases | *That week's* deaths ÷ *that week's* cases |
| --- | --- | --- | --- | --- |
| 4 | 1,500 | 15 | 1.0% | 1.25% |
| 5 | 1,900 | 35 | 1.8% | 5% |
| 6 | 2,100 | 75 | 3.6% | 20% |
| 7 | 2,200 | 95 | 4.3% | 20% |
| 9 | 2,200 | 110 | 5.0% | no new cases |

*Why it matters:* the running total starts too low and climbs toward 5%. The one-week version is too low while cases rise and **too high while they fall**, because this week's deaths come from an earlier, larger group.

**Step 5. Estimate the IFR.** Afterwards, researchers test a random sample of 1,000 residents for antibodies (traces in the blood left by a past infection). Of these, 200 are positive, or 20%. Applied to 55,000 residents, that is 11,000 infections.

$$
\text{IFR} = \frac{110}{11{,}000} = 1\%
$$

*Why a random sample:* it can find people who never visited a clinic. This assumes the antibody test is accurate and all deaths from the disease were identified.

**Step 6. Name all three denominators.**

| Question | Calculation | Answer |
| --- | --- | --- |
| Of confirmed cases, what share died? | 110 ÷ 2,200 | 5% |
| Of infected people, what share died? | 110 ÷ 11,000 | 1% |
| Of all residents, what share died? | 110 ÷ 55,000 | 0.2% |

Notice that the week-4 headline (1%) happens to equal the IFR. It was **not** a correct IFR. Unfinished cases pulled it down by a factor of five, and missed infections separately put the 5% CFR five times above the IFR. Two different gaps happened to cancel.

#### Your turn: faded practice

> [!question] Fill in steps 2 and 3  
> In a port district, deaths come about **3 weeks** after onset. By the end of week 5 there are **3,000 confirmed cases** and **36 deaths**. Weeks 1 and 2 together had **600 cases**. A sound survey finds **4 infections for every confirmed case**.
>
> - **Step 1 (done):** headline figure $= 36 / 3{,}000 = 1.2\%$
> - **Step 2:** lag-matched CFR $= \;?$
> - **Step 3:** IFR for that same group $= \;?$

> [!check]- Answer & Why  
> **Step 2:** $36 / 600 = 6\%$. With a 3-week lag, deaths seen by the end of week 5 can only come from weeks 1 and 2.
>
> **Step 3:** infections in that group $= 4 \times 600 = 2{,}400$, so IFR $= 36 / 2{,}400 = 1.5\%$.
>
> **The trap:** using all 3,000 cases gives $36 / 12{,}000 = 0.3\%$. That repairs the missed infections but leaves the unfinished cases underneath.

#### Misconception repair

**"The case fatality ratio is my chance of dying if I get infected."** It is not, for three reasons.

1. **Wrong group.** CFR describes confirmed cases, who are often sicker than the typical infected person. In the town, it was 5% against an IFR of 1%.
2. **It may be unfinished.** At week 4, the running figure was still climbing.
3. **Even the IFR is an average.** Suppose the town's 11,000 infections split like this:

| Group | Infections | Deaths | IFR |
| --- | --- | --- | --- |
| Older residents | 2,200 | 88 | 4% |
| Younger residents | 8,800 | 22 | 0.25% |
| **Everyone** | **11,000** | **110** | **1%** |

The older group's risk is 16 times the younger group's, and "1%" describes neither. Your own risk depends on your baseline: age, health, and access to care.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Weekly cases have been falling for two weeks, yet the running-total CFR keeps rising. A neighbor says, "The germ is getting deadlier." Give another explanation in two or three sentences.

> [!check]- Answer & Why  
> Deaths from the earlier, larger wave of cases are still arriving, while few new cases are being added underneath. The top of the fraction is catching up with the bottom. This pattern is expected from death lag alone, so the rise by itself does not show that the germ changed.

> [!question] 2. Apply it to a new claim  
> A headline says: **"New virus kills 8%!"** The data: 500 hospital-confirmed patients, of whom 40 have died, 310 have recovered and 150 are still in hospital. People with mild illness are not tested.
>
> (a) How might 8% be wrong about these 500 patients?  
> (b) How might it be wrong about an infected person in general?  
> (c) Can you say whether the two errors cancel?

> [!check]- Answer & Why  
> First check the arithmetic: $40 + 310 + 150 = 500$, and $40 / 500 = 8\%$.
>
> **(a) Too low, or at best a floor.** The 150 unresolved patients are underneath, and any who die will be added on top. The final figure for these 500 lies between $40/500 = 8\%$ and $190/500 = 38\%$. Using only finished cases gives $40/350 \approx 11\%$, but that can mislead if deaths tend to happen sooner or later than recoveries.
>
> **(b) Probably much too high.** Hospital patients are a severe slice of all infections. Mild infections are missing from the bottom.
>
> **(c) No.** The errors concern different gaps and have no reason to be equal. You would need the 150 outcomes *and* an estimate of total infections.

### Retention Anchors

**Core primitives**

- **CFR:** deaths ÷ confirmed cases.
- **IFR:** deaths ÷ all infections.
- **Under-ascertainment:** real events missing from the count.
- **Death lag:** deaths arrive after the cases they belong to.

**Causal edges**

- Missed mild infections → denominator too small → fatality looks **higher** than the risk per infection.
- Unfinished recent cases → deaths missing → running-total CFR looks **lower** than it will end up.
- Falling outbreak + one-week ratio → old deaths over new cases → looks **too high**.
- Missed deaths → numerator too small → looks **lower**.

**Boundary conditions**

- CFR and IFR are close only when nearly every infection gets confirmed.
- The running-total CFR settles once cases have had time to resolve, but it still describes only confirmed cases.
- IFR is an estimate. If an antibody survey misses past infections (false negatives), IFR comes out too high. If it counts false positives, IFR comes out too low.
- A figure from one place, period, or age mix may not carry to another.

**One question to ask of any fatality claim:** *"Deaths out of whom, and have all their outcomes happened yet?"*
