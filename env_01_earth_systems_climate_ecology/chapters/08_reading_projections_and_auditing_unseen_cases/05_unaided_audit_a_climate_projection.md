## Unaided Audit: A Climate Projection

### Advance Organizer

**Goal.** You will be handed a climate headline you have never seen. You will test it with simple arithmetic, then rewrite it so that it says only what the evidence supports.

**You already have the tools:**

- **Regional baselines (ch08.it03):** a change means nothing until you know what it is measured *against* and *where*.
- **What the curve may leave out (ch08.it04):** a smooth line can omit poorly modelled processes and sudden shifts.
- **The warming ledger (ch02.it04):** equilibrium warming = forcing ÷ restoring strength.
- **The emissions ledger (ch03.it05):** warming rises roughly in step with cumulative CO2 emissions.

**Three new ideas:**

| Idea | Plain meaning |
| --- | --- |
| **Back-of-envelope budget cross-check** | A rough, independent calculation that shows whether a number is the right size |
| **Scenario–claim match** | Checking that the headline's words promise no more than its assumed future allows |
| **Calibrated uncertainty statement** | A sentence whose strength matches the evidence: its conditions, range and gaps |

**Words used below.** A **projection** says what would happen *if* a particular future unfolds. An **ensemble** is a set of model runs, and its spread shows how much those runs disagree. **GtCO2** means billion tonnes of CO2. **Aerosols** are tiny airborne particles, many of which reflect sunlight and cool the surface.

**When to use this procedure:** for any claim about how much warming a future brings, whether it comes from a report, a news story or a company plan.

> [!question] Entry Prediction  
> A headline reads: "Top climate model: planet locked in for 4.4 °C." You have no supercomputer. Can you check anything at all, and if so, what?

> [!check]- Answer & Why  
> Yes. You can check whether 4.4 °C is the right size for the emissions the study assumed, and whether "locked in" follows from an assumed future. Neither needs a supercomputer.
>
> An expert-sounding number still needs this check. A sound model result can lose its conditions, baseline or time period on the way to a headline.

### Conceptual Why + Worked Example

#### Why a rough check works

A climate model tracks energy and mass in many grid cells. Its global answer still has to agree with two whole-planet ledgers:

1. **Mass ledger:** more cumulative CO2 goes with more warming, at about **0.45 °C per 1000 GtCO2** (likely range 0.27 to 0.63; IPCC AR6, 2021). "Likely" here means at least a 66% chance.
2. **Energy ledger:** for a given forcing $F$, equilibrium warming is $F / \lambda$, where $\lambda$ is the restoring strength. AR6 gives about 3.9 W/m² of forcing per CO2 doubling and a best sensitivity of 3 °C, so $\lambda = 3.9/3 = 1.3$ W/m² per °C.

The ledgers are much simpler than the model. A large disagreement therefore tells you to look for an error or a missing condition.

For the mass ledger, this unit starts the count in 2020, when warming was about 1.2 °C above the 1850–1900 average (a rounded approximation):

$$
T \approx 1.2 + 0.45 \times \frac{\text{CO2 emitted since 2020, in GtCO2}}{1000}
$$

```mermaid
flowchart TD
    A["Headline number"] --> B["1. Unpack: what, where, when, baseline, pathway, spread"]
    B --> C["2. Do the words fit the pathway?"]
    C --> D["3a. Mass ledger: 1.2 + 0.45 per 1000 Gt"]
    C --> E["3b. Energy ledger: forcing / 1.3"]
    D --> F["4. List what is left out"]
    E --> F
    F --> G["5. Verdict and restated headline"]
```

#### Worked example (the study is invented for practice)

> **Headline:** "Planet locked in for 4.4 °C of warming, top model finds."
>
> **Report page:** CO2 emissions rise steadily from 40 GtCO2 per year in 2020 to 140 in 2090. Forcing in 2090 is about 8 W/m². Global warming averaged over 2081–2100, relative to 1850–1900, is 4.4 °C (ensemble range 3.5 to 5.6). Ice-sheet collapse processes are not fully represented.

**Step 1: Unpack the claim.** *Why: you cannot check a number until you know what it measures.*

| Item | Value |
| --- | --- |
| Quantity and place | Temperature, global average |
| Period | 2081–2100 average |
| Baseline | 1850–1900 |
| Pathway (assumed future) | Emissions rise to 3.5 times the 2020 rate |
| Spread | 3.5 to 5.6 °C across model runs |

**Step 2: Scenario–claim match.** "Locked in" means it happens whatever we do. The report only says it happens *if* emissions follow this pathway. **Mismatch.**

**Step 3a: Mass ledger.** A straight-line rise has an average rate halfway between its ends. The middle of 2081–2100 is about 2090, so count from 2020 to 2090. *Why: the periods must match.*

$$
\text{Emitted} = \frac{40 + 140}{2} \times 70 = 6300\ \text{GtCO2}
$$

$$
T \approx 1.2 + 0.45 \times 6.3 = 4.0\ °\text{C}
$$

Using 0.27 and 0.63 instead gives **2.9 to 5.2 °C**. The reported 4.4 sits inside.

This ledger counts only CO2, so it often reads low when other warming gases stay high or cooling aerosols decline. As a working rule for this unit (not a published standard), a gap of up to about 0.5 °C is not by itself a warning sign. Here the gap is 0.4.

**Step 3b: Energy ledger.**

$$
\frac{8}{1.3} \approx 6.2\ °\text{C}
$$

This is a **ceiling check**, not a target. While forcing is still rising, the ocean is still absorbing heat, so warming at that moment should be *below* the equilibrium value (thermal lag). Since 4.4 is below 6.2, it passes. Even with stronger restoring (λ = 1.56), the ceiling is 5.1 °C.

**Step 4: What is left out.** Ice-sheet collapse is incompletely represented. That matters most for sea level and for abrupt or long-term change. Do not treat the temperature range as covering those risks.

**Step 5: Verdict and restatement.**

- **The number: supported** as a conditional projection. Both rough ledgers are compatible with it.
- **The headline: overstated**, because "locked in" removes the condition.

> **Calibrated restatement:** "*If* CO2 emissions rose to 3.5 times their 2020 rate by 2090, this study projects about 4.4 °C of global average warming for 2081–2100 relative to 1850–1900 (model runs: 3.5 to 5.6 °C). It does not fully include ice-sheet collapse, and it does not say how likely this emissions pathway is."

Note the wording. "Model runs: 3.5 to 5.6" reports a spread. It does **not** claim a probability that the real world lands inside it.

### Faded Example

> [!question] Fill the missing steps  
> **Headline (invented):** "Net zero by 2060 guarantees warming stays at 1.5 °C."
>
> **Report page:** CO2 emissions hold at 40 GtCO2 per year from 2020 to 2030, then fall in a straight line to zero in 2060. No forcing value or ensemble range is given.
>
> 1. **Unpack:** global temperature; baseline presumably 1850–1900, though you should confirm it.
> 2. **Scenario–claim match:** which word claims too much? ______
> 3. **Mass ledger:** flat part ______ + falling part ______ = ______ GtCO2. Central warming ______ °C; range ______ to ______ °C.
> 4. **Energy ledger:** can you run it? ______
> 5. **Verdict:** ______
> 6. **Restatement:** ______

> [!check]- Answer & Why  
> 2. **"Guarantees."** Warming per tonne is a range, so one pathway cannot guarantee one temperature.  
> 3. Flat: $40 \times 10 = 400$. Falling: $\frac{40+0}{2} \times 30 = 600$. Total **1000 GtCO2**. Central: $1.2 + 0.45 \times 1.0 = 1.65$ °C. Range: **1.47 to 1.83 °C**.  
> 4. **No.** There is no forcing value, so request it as evidence. Do not invent one.  
> 5. **Overstated.** The central estimate is above 1.5, and only the low end of the range reaches it.  
> 6. "If emissions follow this path to net zero in 2060, a rough CO2-only check suggests about 1.65 °C (roughly 1.5 to 1.8). Staying at 1.5 °C is possible but far from assured."
>
> **Second cross-check (ch03.it05):** AR6 put the remaining budget for a 50% chance of 1.5 °C at about 500 GtCO2 from the start of 2020. This path emits twice that. Both checks point the same way.

### Boundary Conditions & Failure Modes

Passing a rough check means "not obviously wrong". It does not prove the claim.

| Situation | Why the procedure weakens | What to do |
| --- | --- | --- |
| Other gases or aerosols change strongly | The CO2-only ledger can miss by several tenths of a degree | Ask for total forcing |
| Claim about one town or region | Regions can differ from the global average, and downscaling (estimating local detail from coarse grids) has limits | Ask for regional runs and their baseline |
| Claim about one year or one storm | **Weather is not climate.** A 2081–2100 average says nothing about one particular year | Ask for long-run statistics or threshold frequencies |
| Path relies on **carbon offsets** (credits bought to cancel emissions) | A credit does not guarantee removal; it may be only promised, non-additional or reversible | Ask what has been measured, against which counterfactual, and for how long it lasts |
| Temperature overshoots, then falls | **Ecosystems need not return along the same route** | Treat temperature and ecological recovery as separate claims |
| Possible tipping or poorly modelled process | A smooth curve can hide an abrupt change | State it as a low-likelihood, high-impact storyline if the evidence supports that |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted  
> **Press release (invented):** "Middle-of-the-road future still brings 4.0 °C by 2081–2100."
>
> **Report page:** CO2 emissions hold at 40 GtCO2 per year from 2020 to 2050, then fall steadily to 10 in 2090. Forcing in 2090 is about 4.5 W/m². Baseline is 1850–1900. Ice-sheet processes are incomplete.
>
> Audit it and restate it.

> [!check]- Answer & Why  
> **Mass ledger:** $40 \times 30 = 1200$, plus $\frac{40+10}{2} \times 40 = 1000$, gives 2200 GtCO2. Then $T \approx 1.2 + 0.45 \times 2.2 = 2.2$ °C (range 1.8 to 2.6).
>
> **Energy ledger:** $4.5 / 1.3 \approx 3.5$ °C at equilibrium. A still-warming world should sit below that central ceiling.
>
> **Verdict: overstated.** The gap of 1.8 °C is far more than the usual allowance for other gases, and 4.0 exceeds the central ceiling. One possible explanation is that a number from a higher pathway was copied over, but that is a hypothesis to check.
>
> **Evidence request:** the report's table of warming for each pathway, with baselines and periods.
>
> **Restatement:** "For this pathway, rough checks suggest about 2.2 °C (roughly 1.8 to 2.6, CO2 only, likely somewhat higher with other gases) for around 2090. The 4.0 °C figure is not supported by the report page."

> [!question] Problem 2: Transfer to a new case  
> **Claim (invented):** "Warming will peak at 1.8 °C and be brought back to 1.5 °C by 2100, so coral reefs lost along the way will be restored."
>
> How much net CO2 removal does the temperature part imply? Does the reef part follow?

> [!check]- Answer & Why  
> **Removal needed:** $(1.8 - 1.5) / 0.45 \times 1000 \approx 670$ GtCO2, net, *after* the peak. Over 40 years that is about 17 GtCO2 every year. Treating removal as the mirror image of emission is a simplification, and it is less certain than the warming-per-tonne rule for emissions.
>
> **Temperature part: conditional.** It depends on that removal actually happening, durably and additionally. Promised credits are not measured removal.
>
> **Reef part: unverifiable, and worded far too strongly.** Restoring a temperature does not restore an ecosystem. Reefs may have crossed a tipping threshold, show hysteresis, or recover very slowly.
>
> **Evidence request:** the removal plan, and reef recovery data under cooling or after comparable stress.
>
> **Restatement:** "Returning to 1.5 °C would require very large net removal that is not yet demonstrated. Even if temperature returns, recovery of lost reefs is not assured."

### Retention Anchors

**Decision triggers**

- "Will" or "locked in" → find the **pathway** behind it.
- A temperature → find its **baseline, period and place**.
- An impressive number → run a **ledger** before accepting or rejecting it.
- "Returns to normal" → ask whether **recovery is reversible**, not just temperature.

**Invariants**

- $T \approx 1.2 + 0.45 \times$ (thousands of GtCO2 emitted since 2020)
- Equilibrium warming $\approx F / 1.3$
- A calibrated statement carries its **condition, baseline, period, range and omissions**.

**Error traps**

- Treating expert wording as a substitute for a sanity check.
- Calling a claim false over a small gap that other gases could explain.
- Reading a model spread as a guaranteed range.
- Comparing numbers with different baselines or periods.
- Assuming a rough check that passes has proved the claim.
