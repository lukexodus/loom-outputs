## Sun and Wind: Variable and Uncertain

### Advance Organizer

You have met three tools that this unit joins together:

- **Capacity factor** is the share of its **nameplate** (maximum rated) output that a plant actually averages over a period.
- The **duck curve** showed solar pushing down midday **net load** (demand minus wind and solar).
- The grid must **balance supply and demand at every instant**.

Capacity factor tells you *how much* energy to expect. It does not tell you *when* it arrives or *how sure* you can be. An operator needs both answers, because a change seen coming can be scheduled for, while a surprise must be covered by **reserve**, which is backup capacity already held ready.

This unit adds three ideas:

1. **Predictable variability:** output changes, and you know in advance that it will.
2. **Forecast error:** the gap between what was expected and what happened.
3. **Correlated output:** different sites rising and falling at the same times.

> [!question] Entry Prediction  
> A solar farm has a 1,000 MW nameplate.
>
> - **Tuesday:** output falls from 600 MW to 0 MW between 5 pm and 8 pm, exactly as predicted the day before.
> - **Wednesday noon:** the prediction said 800 MW, but the farm delivers 500 MW.
>
> Which day has the bigger *drop or gap* in megawatts? Which day is more likely to force the operator to use reserve? Commit to both answers.

> [!check]- Answer & Why  
> Tuesday has the bigger number (a 600 MW fall). Wednesday is more likely to call on reserve (a 300 MW gap nobody planned for).
>
> Tuesday's fall still has to be replaced, but other supply can be lined up hours ahead. On Wednesday the plan itself is wrong. The size of a change and the size of a surprise are different quantities.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two Texas days

ERCOT is the organization that operates most of the Texas grid.

**A huge drop that was known ahead.** A solar eclipse crossed Texas on April 8, 2024. ERCOT published its projection on March 7, a month early. It expected solar to dip to about 8% of maximum output in the early afternoon. Gas plants could be lined up, and they replaced about 80% of the lost solar. The same day also had cloud cover that left solar below the previous day's level. The eclipse was astronomy. The clouds were weather. [Solar eclipse Texas +2](https://newsweek.com/solar-eclipse-warning-texas-power-grid-energy-plunge-1880261)

**A fall that caught operations short.** On February 26, 2008, wind output slid from 2,000 MW at 3:00 pm to 360 MW at 6:30 pm, earlier and faster than expected a day ahead. Two other things went wrong in the same hours. Evening demand began climbing 25 minutes before the short-term forecast said it would, and a conventional plant supplying 150 MW tripped (disconnected itself). [library.unt.edu](https://digital.library.unt.edu/ark:/67531/metadc894235/m2/1/high_res_d/935114.pdf)

Frequency sagged to 59.85 Hz at 6:41 pm and ERCOT declared an emergency. It then switched off large customers who were paid to accept this, and frequency was back to 60 Hz by 6:52. Nobody lost power involuntarily. [library.unt.edu](https://digital.library.unt.edu/ark:/67531/metadc894235/m2/1/high_res_d/935114.pdf)

```mermaid
flowchart LR
    W["Wind falls earlier than planned"] --> S["Supply falls behind demand"]
    L["Evening demand climbs early"] --> S
    P["150 MW plant trips"] --> S
    S --> F["Frequency sags to 59.85 Hz"]
    F --> E["Emergency declared"]
    E --> C["Contracted customers switched off"]
    C --> R["Frequency returns to 60 Hz"]
```

The post-mortem lesson is that "wind caused it" is incomplete. There were several contributing conditions. An accurate wind forecast from an outside provider existed but was not yet built into operations. A forecast helps only if the people making decisions use it. [library.unt.edu](https://digital.library.unt.edu/ark:/67531/metadc894235/m2/1/high_res_d/935114.pdf)

#### Representational: split a change into "expected" and "surprise"

A **forecast** is a stated expectation made before the hour arrives. The numbers below are invented for a solar farm.

**Worked example**

| Time | Forecast (MW) | Actual (MW) | Error = actual − forecast (MW) |
| --- | --- | --- | --- |
| 2 pm | 800 | 790 | −10 |
| 4 pm | 500 | 300 | −200 |
| 6 pm | 100 | 90 | −10 |
| 8 pm | 0 | 0 | 0 |

Look at what happened between 2 pm and 4 pm.

1. **Find the actual change:** $300 - 790 = -490$ MW. This is what the grid physically experienced.
2. **Find the expected change:** $500 - 800 = -300$ MW. The sun sinking accounts for this, so it could be scheduled.
3. **Find the change in error:** $(-200) - (-10) = -190$ MW. This is the unplanned part.
4. **Check:** $(-300) + (-190) = -490$ MW. The two parts add up to the whole.

At 8 pm output is zero and the error is zero. Night is one of the most certain facts about solar power.

> [!question] Faded example  
> At 7 pm the forecast said demand would be 5,000 MW and wind 600 MW. Actual demand was 5,100 MW and actual wind was 300 MW. There is no solar.
>
> 1. Forecast net load = ?
> 2. Actual net load = ?
> 3. Net load error (actual − forecast) = ?
> 4. How much of that error came from wind, and how much from demand?

> [!check]- Answer & Why
>
> 1. $5{,}000 - 600 = 4{,}400$ MW
> 2. $5{,}100 - 300 = 4{,}800$ MW
> 3. $4{,}800 - 4{,}400 = +400$ MW
> 4. Wind contributed 300 MW and demand 100 MW.
>
> Less wind and more demand both raise the amount other sources must supply. The operator has to cover the combined 400 MW, so wind error cannot be judged apart from demand error.

#### Abstract: the invariant

$$
\text{actual} = \text{forecast} + \text{error}
$$

- **Variability** asks how much the *actual* value changes from one time to another.
- **Uncertainty** asks how large the *error* tends to be.
- **Predictable variability** is a large change with a small error.

#### Concrete again: does adding sites smooth output?

Three invented wind farms, A, B and C, each have a 100 MW nameplate. A and B are neighbors. C is far away and often has different weather.

| Hour | A | B (near A) | C (far from A) | A + B | A + C |
| --- | --- | --- | --- | --- | --- |
| 1 | 80 | 70 | 20 | 150 | 100 |
| 2 | 70 | 80 | 30 | 150 | 100 |
| 3 | 20 | 10 | 70 | 30 | 90 |
| 4 | 10 | 20 | 80 | 30 | 90 |
| 5 | 40 | 30 | 60 | 70 | 100 |
| 6 | 80 | 90 | 40 | 170 | 120 |
| **Average** | 50 | 50 | 50 | **100** | **100** |

**Worked comparison**

1. **Averages:** both pairs average 100 MW out of 200 MW nameplate, a 50% capacity factor over these hours. The high value just keeps the arithmetic easy.
2. **Near pair:** output swings from 30 to 170 MW. A and B are low in the same hours, so their sum is roughly one bigger copy of A.
3. **Far pair:** output stays between 90 and 120 MW. A's low hours coincide with C's high hours, so they partly cancel.
4. **Cause:** the average energy is the same in both pairs. Only the *timing* between sites differs.

Output is **correlated** when sites tend to be high together and low together. Strong correlation means little smoothing.

> [!question] Faded example  
> Hour 7: a wide calm covers all three farms, and each produces 10 MW. What are A + B and A + C? What did distance achieve in this hour?

> [!check]- Answer & Why  
> Both pairs produce 20 MW, or 10% of their 200 MW nameplate. Distance achieved nothing, because the calm was wider than the gap between A and C. Smoothing needs one site to be windy while another is not.

### First-Principles Mechanism & Misconceptions

#### Why some changes are knowable

Solar output depends on two layers:

- **Where the sun is.** Earth's rotation and orbit set sunrise, sunset, day length and eclipses. These can be calculated years ahead.
- **What is in the way.** Cloud, haze, smoke and snow on panels depend on conditions that are much harder to foresee.

Wind has daily and yearly tendencies in many places, but no timetable as exact as sunset. It is driven by moving air, so most of its timing must come from weather forecasts. Those forecasts are usually better one hour ahead than one day ahead, because they start from newer measurements.

This matters because of the instant balance. An expected change lets the operator arrange supply in advance, including plants that need hours to start. An error discovered late leaves only what can respond in the time remaining: spinning reserve, quick-starting plants, or customers who agreed to switch off. Strong wind at 2 pm is not sitting in a tank for use at 6 pm.

On a duck-curve chart, the usual midday dip and evening climb are largely predictable. Forecast error is how far today's curve departs from the one drawn yesterday.

#### Misconception 1: "Variable means unpredictable"

- **Predict:** If solar swings from full output to zero every day, is it the least predictable thing on the grid?
- **Refute:** No. The nightly zero is known exactly, and the 2024 eclipse drop was projected weeks ahead. Meanwhile, a nuclear plant running perfectly flat can trip without warning.
- **Repair:** Ask two separate questions: *How much does it change?* and *How early and how accurately do we know?*

#### Misconception 2: "Spread wind farms widely and enough will always be producing"

- **Predict:** With farms hundreds of kilometers apart, can we promise a minimum output?
- **Refute:** Hour 7 above breaks the promise. A weather pattern can be large enough to calm distant sites at once.
- **Repair:** Spreading sites usually makes the combined output steadier and its percentage forecast error smaller. It guarantees no particular minimum. Check what all the sites produced **in the same hours**.

(svg_diagram) **Smoothing depends on the size of the weather compared with the distance between farms**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 240" role="img" aria-label="Three maps. One calm patch covers two neighboring farms. A small calm patch covers only one of two distant farms. A very wide calm patch covers both distant farms.">  
<title>Weather size versus farm spacing (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="240" fill="`#ffffff`" />  
<g fill="none" stroke="`#6b7280`">  
<rect x="5" y="5" width="230" height="230" />  
<rect x="245" y="5" width="230" height="230" />  
<rect x="485" y="5" width="230" height="230" />  
</g>  
<g fill="`#d1d5db`" stroke="`#4b5563`" stroke-dasharray="5 4">  
<ellipse cx="120" cy="122" rx="75" ry="50" />  
<ellipse cx="300" cy="122" rx="48" ry="45" />  
<ellipse cx="600" cy="122" rx="108" ry="58" />  
</g>  
<g fill="`#1d4ed8`">  
<circle cx="100" cy="115" r="9" /><circle cx="140" cy="125" r="9" />  
<circle cx="300" cy="115" r="9" /><circle cx="440" cy="125" r="9" />  
<circle cx="530" cy="115" r="9" /><circle cx="670" cy="125" r="9" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="`#111827`" text-anchor="middle">  
<text x="120" y="28" font-weight="bold">Neighbors</text>  
<text x="360" y="28" font-weight="bold">Far apart, small calm</text>  
<text x="600" y="28" font-weight="bold">Far apart, wide calm</text>  
<text x="100" y="144">A</text><text x="140" y="154">B</text>  
<text x="300" y="144">A</text><text x="440" y="154">C</text>  
<text x="530" y="144">A</text><text x="670" y="154">C</text>  
<text x="120" y="215">Both drop together</text>  
<text x="360" y="215">C can offset A</text>  
<text x="600" y="215">Both drop together</text>  
<text x="120" y="55">grey = calm air</text>  
</g>  
</svg>

#### Boundary conditions

- **Time scale:** brief gusts differ from place to place and tend to cancel. Changes lasting hours are shared over much wider areas.
- **Transmission:** C can cover for A only if lines can carry C's power to where it is needed. A transmission constraint can block the benefit.
- **Night:** more solar sites in the same region do not help after dark. Sites far to the east or west shift sunset time, but each sunset remains predictable.
- **Cost claims:** a low average cost per megawatt-hour does not say which hours the energy arrives in, or how surely.

### Contrasting Cases

| Case | Change in output | Surprise? | What it teaches |
| --- | --- | --- | --- |
| Sunset on a clear day | Large | Very little | Predictable variability |
| Cloud bank arrives hours early | Can be large | Yes | Forecast error in *timing* |
| Two neighbor wind farms | Large combined swings | Depends on forecast | Correlation limits smoothing |
| Two distant farms, different weather | Often smaller swings | Errors partly cancel | Diversity of weather helps |
| **Non-example:** nuclear plant trips | Full output to zero | Yes | A sudden equipment failure, not weather-driven variability |

The last row is the "largest single loss" problem you already know. A dependable, dispatchable plant still carries uncertainty. It just takes a different form: a rare, abrupt failure in place of frequent changes that depend on weather.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Sunset and an unforecast cloud bank both reduce solar output. Explain why an operator prepares for them differently.

> [!check]- Answer & Why  
> Sunset is known in advance, so replacement supply can be scheduled, including from plants that need hours to start. An unforecast cloud bank is error: the schedule is wrong, so the gap must be filled by reserve or other resources that can act in the time left. The balance has to hold in both cases.

> [!question] 2. Discrimination  
> Label each as *predictable change*, *forecast error*, or *equipment failure*:  
> a) solar output of zero at midnight  
> b) a wind fleet delivering 40% less than its hour-ahead forecast  
> c) an eclipse dip matching the projection  
> d) a gas plant suddenly disconnecting

> [!check]- Answer & Why  
> a) Predictable change. b) Forecast error. c) Predictable change, however dramatic. d) Equipment failure.
>
> The test is what was known beforehand, not how big the number is. Both b and d are surprises, but only b is a miss in a weather-based forecast.

> [!question] 3. Novel transfer  
> A developer proposes five 100 MW wind farms along one 80 km ridge and states: "With five sites, at least one third of total nameplate is always available." Records show an hour when each site produced 5 MW. Evaluate the claim and name the evidence you would request.

> [!check]- Answer & Why  
> The claim promises about $500 \div 3 \approx 167$ MW. In the recorded hour the total was $5 \times 5 = 25$ MW, only 5% of nameplate. If all five figures are from the **same hour**, the claim is false. If they are from different hours, they do not show the combined output, so you need the simultaneous records.
>
> Request hour-by-hour output for all sites over a long period, then find the lowest combined values and how often they occur. Sites on one short ridge are likely to share weather, so counting five sites says little about independence.

> [!question] 4. Spiral link: capacity factor  
> A 400 MW solar farm has a 25% capacity factor over a year of 8,760 hours. Find its annual energy and average power. Can it be counted on for that average power at midnight?

> [!check]- Answer & Why  
> Energy: $400 \times 8{,}760 \times 0.25 = 876{,}000$ MWh. Average power: $400 \times 0.25 = 100$ MW.
>
> At midnight it produces 0 MW, and you know this in advance. Capacity factor summarizes quantity over time. It describes neither timing nor forecast error.

### Retention Anchors

**Primitives**

- Actual = forecast + error.
- Variability is change. Uncertainty is how far off you may be.
- Correlated sites are high and low together.

**Causal edges**

- Sun position is calculable → much of solar's variation is predictable.
- Weather is harder to foresee → forecast error → reserve or other late action.
- Sites with different weather → highs offset lows → steadier total.
- Weather wider than the spacing → sites drop together → little smoothing.

**Refuted misconceptions**

- ~~Variable means unpredictable.~~ A large change can be known well ahead.
- ~~Enough spread-out farms guarantee enough power.~~ Spreading helps but sets no assured floor; check the same-hour records.
