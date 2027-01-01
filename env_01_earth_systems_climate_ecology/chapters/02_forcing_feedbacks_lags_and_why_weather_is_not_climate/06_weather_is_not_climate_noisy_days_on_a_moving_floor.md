## Weather Is Not Climate: Noisy Days on a Moving Floor

**Chapter 2 · Unit 21 of 65**

### Advance Organizer

You can already take an extra forcing (a change in the planet's energy budget, in W/m²), divide by the restoring strength, and get an expected warming. You also know the slow ocean delays it.

A fair objection remains: *"If the planet is warming, why was last week so cold? And if nobody can forecast next month, why believe anything about 2060?"* This unit answers both. You will separate a slow rise driven by the energy budget from the jumpy day-to-day changes riding on top of it.

**Refreshers**

- **Slope and trend:** slope is change in value divided by change in time, and a trend is the overall direction across many points.
- **Average, spread and tally:** these describe the middle of a set of values, its range, and how many values pass a chosen line.
- **Lag:** the ocean needs a lot of energy to warm, so temperature keeps catching up for years after a forcing is applied.

---

> [!question] Entry Prediction  
> It is early January in a city far north of the equator. Which of these could someone state with confidence? Commit to an answer and a reason.
>
> **A.** The afternoon high exactly 40 days from now, to within 1 °C.  
> **B.** This coming July will average warmer than this January.  
> **C.** If extra forcing keeps growing, the average of the 2050s will be warmer than the average of the 2000s.

> [!check]- Answer & Why  
> **B and C. Not A.**
>
> A asks which exact path the air will take on one day. Small errors in measuring today's air grow as time passes, and day-by-day forecasts lose most of their usefulness after about one to two weeks.
>
> B and C do not ask for a path. They ask where the *average* sits when the energy supply changes. In B, the city receives much more sunlight in July. In C, the planet keeps more heat. You can know the direction of an average without knowing any single day.
>
> C is weaker in one respect: it is an **if-then** statement. It depends on the forcing actually growing.

---

### Intuition to Formalism

#### Step 1: A flawed impact study (concrete)

A developer's environmental impact study (a report on what a project will affect, and what will affect it) says:

> "Average yearly temperature at the site fell from 15.6 °C in Year 6 to 15.2 °C in Year 10. The design therefore need not allow for warming."

Both numbers are correct. The conclusion does not follow. To see why, picture a person walking a dog uphill.

<!-- tapestry-visual:start id=ch02.it06.v1 -->
![A walker climbs a hill on a smooth path while a leashed dog zigzags around that path, sometimes heading downhill.](Attachments/ch02_it06_v1.webp)
*The dog can run downhill for a while even as the walk goes uphill.*
<!-- tapestry-visual:end id=ch02.it06.v1 -->

**How the picture maps:** the dog's position at one instant is the weather. The general route is the climate. The uphill slope is the change driven by the energy budget. The study watched the dog during one downhill dash and reported that the walk was going downhill.

**Where the picture breaks:** the walker and dog are two separate things, but climate is not a separate object. It is *calculated from* the weather. A real leash also has a fixed length, while weather has no hard limit, so unusually large swings can happen.

#### Step 2: The balance sheet (representational)

How can one place turn cold while the planet gains heat? Split the planet into two equal halves and keep accounts for one week. The values are illustrative, in W/m².

| Line item | North half | South half | Whole planet (average) |
| --- | --- | --- | --- |
| Net from space (absorbed sunlight − outgoing heat radiation) | +1 | +1 | **+1** |
| Heat moved by winds and ocean currents | −30 | +30 | **0** |
| Left to warm or cool that half | **−29** | **+31** | **+1** |

The north has a sharp cold spell. The planet as a whole still gains energy. The large entries are **transfers**: what one half loses, the other receives, so they cancel in the total. The small entry does not cancel.

Heat can also move between the air and the ocean. The air can cool for a few years while the ocean takes in heat and the planet's total keeps rising.

```mermaid
flowchart LR
    F["Added infrared-absorbing gases:<br/>extra forcing"] --> I["Planet takes in more<br/>than it sends out"]
    I --> T["Forced trend:<br/>the floor slowly rises"]
    S["Winds and currents<br/>move heat around"] --> V["Internal variability:<br/>ups and downs"]
    T --> W["Weather on a given day"]
    V --> W
    W -->|"collected over decades"| C["Climate: average,<br/>spread, tallies"]
```

#### Step 3: The rule (abstract)

Three terms name what you just saw.

- **Weather** is the condition of the air at a particular place and time: today's temperature, rain and wind.
- **Climate** is the long-run statistics of weather: its averages, spread and tallies. About 30 years is a common length to use. That is a convention, not a law of nature.
- A **forced trend** is change driven by a shift in the energy budget. **Internal variability** is the ups and downs the system produces by rearranging its own heat, with no change in the outside push.

For any year, treat the measured temperature $T$ as a floor $F$ (forced) plus a wobble $V$ (internal):

$$
T = F + V
$$

Averaged over many years:

$$
\text{average}(T) = \text{average}(F) + \text{average}(V)
$$

Positive and negative wobbles tend to cancel, so $\text{average}(V)$ usually shrinks toward zero as the window gets longer. A rising floor does not cancel, because it keeps moving in one direction.

**Invariant:** a longer window usually weakens the wobble and leaves the forced trend visible.

---

### Worked Example: Audit the study

Here is the site's full record, in °C.

| Years | Yearly values | Block average |
| --- | --- | --- |
| 1–5 | 14.9, 15.3, 14.8, 15.1, 15.1 | 15.04 |
| 6–10 | 15.6, 15.2, 15.0, 15.3, 15.2 | 15.26 |
| 11–15 | 15.6, 15.1, 15.4, 15.2, 15.7 | 15.40 |
| 16–20 | 15.3, 15.8, 15.5, 15.3, 15.6 | 15.50 |

**Step 1: Reproduce the claim.** $(15.2 - 15.6) \div 4 \text{ years} = -0.1$ °C per year.  
*Why:* check the arithmetic before judging the reasoning. It is correct.

**Step 2: Measure the wobble.** In Years 1–10 the values run from 14.8 to 15.6, a spread of 0.8 °C.  
*Why:* this shows how far two single years can differ without telling you much about direction.

**Step 3: Average over longer windows.** Years 1–10 average 15.15 °C. Years 11–20 average 15.45 °C.  
*Why:* averaging lets warm and cool wobbles offset each other.

**Step 4: Find the rate.** The middles of the two decades are 10 years apart.

$$
\frac{15.45 - 15.15}{10 \text{ years}} = 0.03 \text{ °C per year}
$$

**Step 5: Choose an adequate window.** At this rate, the floor needs $0.8 \div 0.03 \approx 27$ years to rise as much as the spread of single years.  
*Why:* over 4 years the floor moves only about 0.12 °C, which the wobble easily hides.

**Step 6: Check that the answer does not depend on a lucky cut.** All four 5-year averages rise in order: 15.04, 15.26, 15.40, 15.50.

**Verdict:** the study's conclusion is unsupported. It chose a short window with a high starting point. The full record shows a warming trend. The record alone does not show *what caused* the trend; that needs energy-budget evidence.

### Faded Example

> [!question] Your turn  
> A harbour study says: "Year 11 (26.3 °C) was cooler than Year 5 (26.6 °C), so warming here has stopped."
>
| Years | Yearly water temperatures (°C) | Block average |
| --- | --- | --- |
| 1–4 | 26.1, 26.5, 25.9, 26.3 | 26.2 |
| 5–8 | 26.6, 26.2, 26.4, 26.4 | ? |
| 9–12 | 26.9, 26.5, 26.3, 26.7 | ? |
>
> Fill in the averages, estimate the rate, compare it with the spread, and give a verdict.

> [!check]- Answer & Why  
> **Averages:** 26.4 and 26.6 °C.
>
> **Rate:** the first and last block middles are 8 years apart, so $(26.6 - 26.2) \div 8 = 0.05$ °C per year.
>
> **Spread:** $26.9 - 25.9 = 1.0$ °C. The floor needs about $1.0 \div 0.05 = 20$ years to rise that far.
>
> **Verdict:** "Warming has stopped" is unsupported, since it rests on two single years. The block averages keep rising. The record is only 12 years long, so treat 0.05 °C per year as a rough estimate, not a settled rate.

---

### First-Principles Mechanism & Misconceptions

**Why a particular day is hard.** A day-by-day forecast starts from today's air and steps forward. No measurement is perfect, and small differences grow. After enough steps, two nearly identical starting points produce quite different days.

**Why a long average can still be projected.** The average is held in place by the energy budget. A warmer surface sends out more heat, which pushes back against any large, lasting departure. Wobbles can change *when* heat shows up, but they cannot create or destroy energy. Change the budget steadily and the level that the wobbles move around changes too.

**Limits of this argument**

- It projects statistics, not dates. No one can say from it which year of the 2050s will be warmest.
- It is conditional. A wrong assumption about future forcing gives a wrong projection.
- Small areas and short windows are noisier than the whole planet over decades.
- Some internal swings last years or longer. El Niño, a natural warming of parts of the tropical Pacific every few years, is one example. Even a 10-year average can still carry some wobble.
- "Forced" does not mean "human-caused." Seasons, volcanic eruptions and changes in the Sun are forcings too.

#### Misconception 1: one cold week

> [!question] Predict  
> A region has its coldest week ever recorded. Does this disprove long-term warming?

> [!check]- Answer & Why  
> **Refute:** no. One week in one region is a single weather value. The balance sheet showed a half-planet cooling sharply while the total still gained energy.
>
> **Repair:** the cold week is real and belongs in the record. To test a warming claim, look at long-window averages over a wide area, and at the energy budget.

#### Misconception 2: "you can't even forecast next month"

> [!question] Predict  
> Does the failure of daily forecasts beyond a few weeks make decade-scale projections impossible?

> [!check]- Answer & Why  
> **Refute:** no. The two answer different questions. You cannot name the July high for a particular date months ahead, yet you can say a far-northern city's July will be warmer than its January.
>
> **Repair:** ask what is being predicted. A specific day depends heavily on the starting condition of the air. A long average depends mainly on the energy budget. Seasons are a familiar, repeatedly tested case. Long-term projections rest on the same budget logic but still have to be checked against physics and measurements.

---

### Contrasting Cases

| Case | What varies | Best reading | Deciding feature |
| --- | --- | --- | --- |
| A record cold week | One place, 7 days | Weather | Too short and too small to show a trend |
| July warmer than January | Every year, same direction | Forced **cycle** | Sunlight supply changes with the season |
| Three decade averages, each higher than the last | Decades | Evidence of a trend | Survives averaging |
| Two hot years in a row, called "warming has sped up" | 2 values | **Non-example** of a trend | Variability can easily produce this |
| A 30-year average | One long window | A climate statistic | Describes the level, but one window alone shows no change |

The last row matters. To see change, you need at least two windows to compare, or a long series.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In three sentences or fewer, explain why a multi-decade average can be projected when a particular day cannot.

> [!check]- Answer & Why  
> A particular day depends on the exact path of the air, and small errors in the starting condition grow until that path is lost. A long average lets many ups and downs offset one another. Its level is set largely by the energy budget, so a known change in forcing gives an expected change in the average.
>
> A complete answer needs both parts: *why the path is lost* and *what still constrains the average*.

> [!question] 2. Discrimination  
> Label each as weather, a climate statistic, or a claim about a trend.  
> (a) "It rained 80 mm here yesterday."  
> (b) "Over 30 years, this town averaged 12 days per year above 33 °C."  
> (c) "Each of the last four decade averages was higher than the one before."

> [!check]- Answer & Why  
> (a) **Weather:** one place, one day.  
> (b) **Climate statistic:** a long-run tally. Climate is more than average temperature.  
> (c) **Trend claim:** it compares several long windows. By itself it does not identify the cause.

> [!question] 3. Novel transfer  
> A planning report says: "If greenhouse forcing keeps rising, this district's 2050s average will be about 1 °C above its 2020s average. Also, 2053 will be the hottest year of that decade." A critic replies: "Your weather app can't get next month right, so discard the whole report." Judge all three statements.

> [!check]- Answer & Why  
> **Decade average:** the right *kind* of claim, since it is a long-window, if-then statement. Its size still needs checking: the assumed forcing, the warming expected from it, the lag, and how noisy a district-sized area is.
>
> **2053:** unsupported. Which single year comes out hottest depends heavily on internal variability.
>
> **Critic:** wrong to reject everything. Daily forecast limits do not apply in the same way to long averages. The sensible response is to keep the first claim for testing and strike the second.

> [!question] 4. Spiral link: the bank statement  
> Net intake from space is +1 W/m² in both halves. Winds and currents now move 40 W/m² from the south half to the north half. Give each half's balance and the planet average. What does the average show that neither half shows alone?

> [!check]- Answer & Why  
> North: $1 + 40 = +41$ W/m². South: $1 - 40 = -39$ W/m². Average: $(41 - 39) \div 2 = +1$ W/m².
>
> The transfers cancel, leaving the planet's net gain. This is why you must draw the accounting boundary before judging a claim. A boundary around one region counts heat that merely moved in or out, while a boundary around the planet isolates what crossed to or from space.

---

### Retention Anchors

**Primitives**

- **Weather:** a particular time and place.
- **Climate:** long-run averages, spread and tallies of weather.
- **Measured value** = forced part + internal wobble.

**Causal edges**

- Changed forcing → energy imbalance → shifting floor.
- Heat moved within the system → ups and downs around the floor.
- Longer window → wobbles usually offset more → trend easier to see.
- Short window with a hand-picked start → can reverse the apparent direction.

**Refuted**

- "A record cold week disproves warming." One weather value cannot overturn a long-run statistic.
- "No forecast next month means no projection for 2050." A path and an average are different questions.

**Audit question:** *How long is the window, how large is the wobble, who chose the start point, and what does the energy budget say?*
