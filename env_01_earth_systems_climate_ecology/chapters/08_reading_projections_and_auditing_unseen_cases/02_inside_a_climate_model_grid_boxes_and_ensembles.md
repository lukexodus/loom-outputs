## Inside a Climate Model: Grid Boxes and Ensembles

### Advance Organizer

You already have three pieces of this:

- A **projection** says what follows *if* a given emissions scenario happens.
- Long-run warming can be estimated as **forcing ÷ restoring strength**, where forcing is the extra push on the energy budget and restoring strength is the extra heat lost per °C of warming.
- A **simulation** can step a stock through time with a `for` loop.

This unit opens the machine that produces projections. It answers two questions you need when auditing a climate claim: **what is the model actually calculating**, and **why do different runs disagree?**

> [!question] Entry Prediction  
> Experts project global average temperature for the 2030s and for the 2090s. Their results differ for three possible reasons:
>
> 1. Natural ups and downs within the climate system
> 2. Differences between models
> 3. Different emissions scenarios
>
> Which reason do you expect to matter most for the 2030s? Which for the 2090s? Write down both answers.

> [!check]- Answer & Why  
> For global average temperature, **model differences and natural variability** matter most in the 2030s, and **the scenario** matters most by the 2090s. Emissions choices need time to add up to very different totals. If you picked "scenario" for both, the mechanism below shows what to revise.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one box of the planet

Picture a block of air sitting over a patch of ocean. Keep two balance sheets for it, one for energy and one for matter.

Here is the matter sheet for water vapour in the air above each square metre, over one day (made-up but realistic sizes):

| Entry | kg of water per m² |
| --- | --- |
| Starting stock | 25 |
| Evaporates up from the ocean | +4 |
| Falls as rain | −6 |
| Blows in from the box next door | +3 |
| **Ending stock** | **26** |

This is your familiar rule: change in stock = inflows − outflows. The new twist is the last entry. The box next door must record **−3**, because that water left it.

Now stack boxes from the ocean depths to the top of the air, and cover the whole globe with such stacks.

<!-- tapestry-visual:start id=ch08.it02.v1 -->
![A gridded globe with one column enlarged, showing stacked air layers above and ocean layers below, arrows exchanging with neighbouring columns, and a mountain and coastline each much smaller than the column's square base.](Attachments/ch08_it02_v1.webp)
*A climate model is a globe of linked boxes (schematic, not to scale; real models have many more layers).*
<!-- tapestry-visual:end id=ch08.it02.v1 -->

In the picture, each **grid column** is divided into **air layers** and, over the sea, **ocean layers**. Every box **exchanges** energy and matter with the boxes beside, above and below it.

Typical recent models use boxes roughly 100 km or so across, though designs range from about 250 km with 26 air layers to about 50 km with 91. [link.springer.com](https://link.springer.com/10.1007/s44195-022-00021-3)

Earth's surface is about $5.1 \times 10^8$ km². With squares 100 km on a side ($10^4$ km² each), that is about 51,000 columns. With 50 layers, it is about 2.5 million boxes.

#### What is smaller than the box

Each box holds **one value** for each quantity, such as one temperature. So a **mountain smaller than the box** cannot appear in its true shape. A **coastline inside the box** cannot be drawn either. At best, the model records what fraction of the floor is land and what fraction is sea.

Many clouds are also far smaller than a box, yet they matter for the energy budget. The model handles such things with **stand-in rules**, which scientists call *parameterisations*. A stand-in rule estimates the overall effect of small features from the box's own values. For example: "when the air in this box is this humid, treat this fraction of it as cloudy."

#### Worked example: stepping two linked boxes

Take two equal-sized air columns. Box A is sunny and warm. Box B is dimmer and cooler. All flows are in W/m², and the numbers are a toy.

```mermaid
flowchart LR
    SunA["Sunlight absorbed 300"] --> A["Box A at 20.0 °C"]
    A --> OutA["Infrared out 230"]
    A -->|"Sideways flow 50"| B["Box B at 10.0 °C"]
    SunB["Sunlight absorbed 160"] --> B
    B --> OutB["Infrared out 220"]
```

**The rules the model follows:**

- Infrared out from A $= 230 + 2 \times (T_A - 20)$. A warmer box emits more.
- Infrared out from B $= 220 + 2 \times (T_B - 10)$.
- Sideways flow from A to B $= 5 \times (T_A - T_B)$. A bigger contrast moves more heat.
- Each column has heat capacity $10^7$ J per m² per °C, roughly that of the whole air column.
- One time step is 100,000 s, a little over a day. Real models use much shorter steps.

So the temperature change in one step is:

$$
\Delta T = \frac{\text{net flow} \times \text{time}}{\text{heat capacity}} = \frac{\text{net} \times 10^5}{10^7} = \frac{\text{net}}{100}
$$

**Step 1**

| Action | Box A | Box B | Why |
| --- | --- | --- | --- |
| Net flow | 300 − 230 − 50 = **+20** | 160 − 220 + 50 = **−10** | The 50 that leaves A enters B |
| Temperature change | +0.20 °C | −0.10 °C | Heat capacity turns energy into °C |
| New temperature | **20.2 °C** | **9.9 °C** | Update the stock |

**Closure check.** Treat both boxes as one system. From sunlight and infrared alone, the net is $(300-230) + (160-220) = +10$. The two box nets give $20 + (-10) = +10$. The sideways flow has cancelled, as an internal transfer must.

> [!question] Your Turn: Step 2  
> Start from $T_A = 20.2$ and $T_B = 9.9$. Recalculate the three rules, find both net flows and new temperatures, then run the closure check.

> [!check]- Answer & Why
>
> - Infrared out: A $= 230.4$, B $= 219.8$.
> - Sideways flow: $5 \times 10.3 = 51.5$.
> - Net A: $300 - 230.4 - 51.5 = 18.1$, so $T_A = 20.381$ °C.
> - Net B: $160 - 219.8 + 51.5 = -8.3$, so $T_B = 9.817$ °C.
> - Closure: $(300-230.4) + (160-219.8) = 9.8$, and $18.1 - 8.3 = 9.8$.
>
> **Why it matters:** the flows were recalculated from the *new* state. Nobody told the model what trend to follow. The path comes out of the rules.

In code, this is your earlier stepping loop with two stocks that talk to each other:

```python
TA, TB = 20.0, 10.0
for step in range(2):
    flow = 5 * (TA - TB)
    netA = 300 - (230 + 2 * (TA - 20)) - flow
    netB = 160 - (220 + 2 * (TB - 10)) + flow
    TA = TA + netA / 100
    TB = TB + netB / 100
```

#### Abstract: the invariant rule

For **every box** and **every time step**:

$$
\text{new stock} = \text{old stock} + (\text{inflows} - \text{outflows}) \times \text{time step}
$$

Whatever leaves one box through a shared face enters its neighbour. This is **grid-cell energy and mass bookkeeping**. A real model does it for energy, air, water and more, across millions of boxes. It also tracks how the air and water move, using laws of motion that our toy replaced with one sideways-flow rule.

#### From one run to many

One complete simulation is a **run**. A set of runs compared side by side is an **ensemble**. There are three things you can change:

| What you change | What the disagreement is called |
| --- | --- |
| Starting conditions, nudged very slightly | **Natural-variability spread** |
| Which model (box size, stand-in rules) | **Model spread** |
| Which emissions scenario | **Scenario spread** |

Here is an invented ensemble: 3 models (P, Q, R) × 2 scenarios × 2 starts. Values are warming in °C above one shared reference period.

**The 2030s**

| Scenario | Model | Start 1 | Start 2 |
| --- | --- | --- | --- |
| Low emissions | P | 1.5 | 1.7 |
| Low emissions | Q | 1.7 | 1.9 |
| Low emissions | R | 1.8 | 2.0 |
| High emissions | P | 1.6 | 1.8 |
| High emissions | Q | 1.8 | 2.0 |
| High emissions | R | 1.9 | 2.1 |

**Worked separation.** To isolate one source, change only that one and hold the other two fixed. The logic resembles comparing a site with a matched control.

- **Natural variability:** low, P, start 1 against start 2 gives 1.7 − 1.5 = **0.2**.
- **Model:** low, start 1, P against R gives 1.8 − 1.5 = **0.3**.
- **Scenario:** P, start 1, low against high gives 1.6 − 1.5 = **0.1**.

Ranking: model > natural variability > scenario.

**The 2090s**

| Scenario | Model | Start 1 | Start 2 |
| --- | --- | --- | --- |
| Low emissions | P | 1.4 | 1.6 |
| Low emissions | Q | 1.8 | 2.0 |
| Low emissions | R | 2.1 | 2.3 |
| High emissions | P | 3.4 | 3.6 |
| High emissions | Q | 4.1 | 4.3 |
| High emissions | R | 4.8 | 5.0 |

> [!question] Your Turn: Rank the 2090s  
> Find the three spreads using start 1, then rank them.

> [!check]- Answer & Why
>
> - **Natural variability:** 0.2, the same as before.
> - **Model:** 0.7 in the low scenario (2.1 − 1.4) and 1.4 in the high one (4.8 − 3.4).
> - **Scenario:** 2.0 for P, 2.3 for Q, 2.7 for R.
>
> Ranking: **scenario > model > natural variability**. Notice that model spread is not one fixed number. It is larger where the forcing is larger.

Researchers use a more refined measure of spread than highest minus lowest, but the reasoning is the same. Studies of real ensembles find the same broad pattern for global temperature: model structure and natural variability dominate roughly the first 50 years, and the emissions scenario dominates after that. [library.noaa.gov](https://repository.library.noaa.gov/view/noaa/49853/noaa_49853_DS1.pdf)

---

### First-Principles Mechanism & Misconceptions

#### Why nudging the start changes the path

In the climate system, tiny differences grow. Two runs that begin almost identically soon have completely different daily weather. They still share the same sunlight, gases and geography, so their **long-run statistics** stay similar.

This is your noisy days on a moving floor. **Weather** is the particular sequence in one run. **Climate** is the statistics over many years or many runs. Averaging many starts cancels much of the wiggle and exposes the forced trend.

So a model cannot say whether it will rain in Manila on a given date in 2090. It can still estimate how often heavy-rain days occur under a stated scenario, within the limits of its resolution and rules.

#### Why the ranking changes with time

| Source | Behaviour over the century | Cause |
| --- | --- | --- |
| Natural variability | Stays about the same size while its share shrinks | The wiggles do not grow just because warming does |
| Model | Widens | Different restoring strengths act on a growing forcing |
| Scenario | Starts small, then widens greatly | Cumulative emissions take decades to diverge, and temperature lags [uio](https://uio.no/studier/emner/matnat/geofag/nedlagte-emner/GEF4220/v15/undervisningsmateriale/RegionalClimate_BAMS2009.pdf) |

For the model row, take two models with restoring strengths of 1.0 and 1.5 W/m² per °C. These are long-run (equilibrium) values, so they show the direction of the effect, not the warming in a particular year.

| Forcing | Model with 1.0 | Model with 1.5 | Gap |
| --- | --- | --- | --- |
| 2 W/m² | 2.0 °C | 1.3 °C | 0.7 °C |
| 6 W/m² | 6.0 °C | 4.0 °C | 2.0 °C |

The same disagreement about feedbacks produces a bigger temperature gap under a bigger push.

**Boundary condition:** an ensemble's spread contains **only what was varied**. A band from one scenario says nothing about scenario spread. If every model shares the same mistake, the spread will not reveal it. "8 of 10 runs exceed 2 °C" is a tally of runs, not automatically an 80% real-world chance.

#### Misconception 1: "A wide range means scientists know nothing"

> [!question] Predict  
> The 2090s table runs from 1.4 to 5.0 °C. A commentator says, "A 3.6 °C range means they have no idea." What in the table argues against this?

> [!check]- Answer & Why  
> **Refute:** every high-emissions run (3.4 °C or more) is warmer than every low-emissions run (2.3 °C or less). The ensemble clearly distinguishes the consequences of the two pathways.
>
> **Repair:** a wide range can mix a **choice not yet made** (scenario), **incomplete knowledge** (model) and **built-in wiggle** (natural variability). Separate them before judging. Model spread is real uncertainty, but it is uncertainty about *how much*, within stated limits.

#### Misconception 2: "A climate model just extends past trends forward"

> [!question] Predict  
> Look back at the two-box model. Where did you feed it a record of past temperatures to continue?

> [!check]- Answer & Why  
> **Refute:** nowhere. It needed a starting state, incoming energy and rules. Change the sunlight from 300 to 280 and the path changes, even if no such change ever happened before. A line drawn through past data cannot respond to that.
>
> **Repair:** a climate model **steps physical ledgers forward**. Observations still matter: they set starting and input values, help tune stand-in rules and test the results. Because the path comes from rules, it can bend or level off. A rule-based lake model can even fail to retrace its path on the way back, which is the hysteresis you met earlier.

---

### Contrasting Cases

| Case | What differs | What it tells you | What it cannot tell you |
| --- | --- | --- | --- |
| Same model and scenario, 40 nudged starts | Starting state | Natural-variability spread | Whether another model would agree |
| Ten models, same scenario | Model design | Model spread (with natural variability mixed in unless each model is averaged over starts) | Effect of different emissions choices |
| One model, three scenarios | Emissions pathway | How outcomes depend on the pathway, according to that model | Which pathway will happen |
| **Non-example:** same program, settings and start, run twice on the same machine | Nothing | That the calculation repeats | Any of the three spreads |
| **Non-example:** straight line fitted to past temperature and extended | No physical ledger | What continuing that line would give | Response to a changed scenario |

---

### Exit Check (Unassisted Production)

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Explain in three or four sentences how a climate model produces a temperature path. Include why sideways flows cannot create or destroy energy.

> [!check]- Answer & Why  
> The model divides air and ocean into linked boxes, each with stocks of energy and matter. At each time step it calculates flows from the current state using physical laws and stand-in rules, then updates every stock. A flow leaving one box is entered as arriving in its neighbour, so such transfers cancel in the total. Repeating this gives a path through time.
>
> **Why this is the test:** if your answer mentions only "past trends", revisit Misconception 2.

> [!question] 2. Discrimination  
> For warming in the 2090s, which source does each band isolate?
>
> - **X:** one model, one scenario, 50 starts
> - **Y:** 20 models, one scenario, each averaged over many starts
> - **Z:** one model, three scenarios, each averaged over many starts
>
> Which would you expect to be narrowest?

> [!check]- Answer & Why  
> X isolates natural variability, Y isolates model spread and Z isolates scenario spread. Expect **X** to be narrowest for late-century global temperature. Averaging over starts in Y and Z removes most of the wiggle, leaving the source being studied. Z's width also depends on how different its three scenarios are.

> [!question] 3. Novel transfer  
> A developer simulates a planted forest 30 times with different random rainfall and temperature. All 30 runs store more than the promised carbon by year 40. One growth model is used, and fire is switched off. The developer says, "Our ensemble proves the removal is guaranteed." Audit the claim.

> [!check]- Answer & Why  
> **Verdict: overstated.** The ensemble varies only the weather. It does not test a different growth model, or reversal through fire, pests or logging. It also cannot by itself establish additionality (what would have happened without the project) or rule out leakage (damage shifted elsewhere).
>
> "30 of 30" is a tally under the developer's assumptions, not a guarantee of net removal. **Request:** runs that include fire and pests, a second growth model, measured carbon from sample plots, a counterfactual baseline and a leakage assessment.

> [!question] 4. Spiral link  
> Weather forecasts lose day-to-day skill after about two weeks. A friend asks how a model can then say anything about the 2090s. Reply using your noisy-floor picture.

> [!check]- Answer & Why  
> A weather forecast tries to name the particular noisy point on a particular day. Small starting differences grow and ruin that. A climate projection asks where the **floor** sits and how often the noise crosses a threshold, under a stated scenario. Changes in the energy budget control the floor, so it can be studied even when individual days cannot be predicted.

---

### Retention Anchors

**Primitives**

- **Grid box:** a piece of air or ocean with one value per quantity.
- **Ledger step:** old stock + (inflows − outflows) × time step.
- **Stand-in rule:** an estimate of effects from features smaller than the box.
- **Ensemble:** runs compared to see what changes the answer.

**Causal edges**

- Box state → calculated flows → updated state → repeat
- Nudged start → different weather path → natural-variability spread
- Different restoring strength + larger forcing → wider model spread
- Cumulative emissions diverge over decades → scenario spread dominates late

**Refuted**

- "Wide range = no knowledge." Split the range by source first.
- "Models extend trend lines." They step physical ledgers forward.
- "All runs agree, so it is guaranteed." Agreement covers only what was varied.

**One audit question to carry forward:** *What was changed between these runs, and what was held fixed?*
