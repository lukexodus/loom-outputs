## Forcing: Sizing the Nudge

### Advance Organizer

You already have the planet's **ledger** (sunlight absorbed in, heat radiated out) and one reason more CO2 still matters. This unit gives any change to that ledger a **sign** (plus or minus) and a **size**.

- **Last unit, in one sentence:** more CO2 makes heat escape to space from higher, colder air, so less heat gets out.
- **Big-numbers unit, in one sentence:** a ratio or percent tells you whether a number is large compared with the right total.

The problem it solves: someone says "this project cools the planet" or "doubling CO2 doubles the greenhouse effect". You need to check which line of the ledger moved, which way, and by how much.

All ledger numbers here are in **W/m²** (joules per second on each square metre), averaged over the whole Earth. **Plus** means the planet is gaining energy. **Minus** means it is losing energy.

> [!question] Entry Prediction  
> A planet absorbs 240 W/m² of sunlight and sends 240 W/m² of heat to space. The CO2 in its air suddenly doubles. No temperature has changed yet.
>
> 1. Does the ledger now show a gain, a loss, or balance?
> 2. Is the size closest to 4, 40 or 240 W/m²?
> 3. If CO2 later doubles again, is the second push bigger, the same, or smaller than the first?

> [!check]- Answer & Why
>
> 1. **A gain.** Sunlight coming in is unchanged, but less heat gets out.
> 2. **About 4 W/m².** CO2 was already blocking much of what it can block, so doubling it changes only part of the outgoing heat.
> 3. **About the same.** Each doubling adds a roughly equal step. The mechanism section shows why.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: freeze the thermometer

Start with a balanced ledger. About 340 W/m² of sunlight arrives, about 100 is reflected, and about 240 is absorbed.

| Ledger line | W/m² |
| --- | --- |
| Absorbed sunlight (in) | 240 |
| Heat escaping to space (out) | 240 |
| **Net = in − out** | **0** |

Now play one game: **change one thing, hold the surface temperature still, and read the ledger again.** Holding the temperature still lets you see the push by itself, before the planet reacts.

#### Representational: three nudges

**Haze** here means tiny particles floating in the air that reflect sunlight.

```mermaid
flowchart LR
    S["Incoming sunlight"] --> H["Haze: more haze bounces more away"]
    H --> G["Ground: darker keeps more, brighter keeps less"]
    G --> A["Absorbed sunlight (in)"]
    C["More CO2: less heat escapes"] --> O["Heat escaping to space (out)"]
    A --> L["Ledger: net = in minus out"]
    O --> L
```

| Change | In | Out | Net | Push toward |
| --- | --- | --- | --- | --- |
| CO2 doubles | 240 | 236.1 | **+3.9** | warming |
| Extra haze reflects 1 more | 239 | 240 | **−1.0** | cooling |
| Some land gets darker | 240.2 | 240 | **+0.2** | warming |

The haze and land sizes are examples chosen for practice. The CO2 value is the accepted estimate.

#### Abstract: the rule

**Radiative forcing** is the change in the net ledger caused by some change to the planet, read before the surface temperature has responded. "Radiative" means it concerns energy carried by radiation: sunlight and infrared heat.

$$
F = \Delta A - \Delta O
$$

Here $F$ is the forcing, $A$ is absorbed sunlight, $O$ is outgoing heat, and $\Delta$ means "change in".

- For doubled CO2: $F = 0 - (-3.9) = +3.9$
- For the extra haze: $F = (-1.0) - 0 = -1.0$

Forcing is read at the **boundary with space**. (In precise work, scientists let the upper air make its quick adjustments first, while the surface is still held.)

> [!question] Quick Check  
> Some CO2 is removed from the air. With temperature unchanged, outgoing heat rises by 0.5 W/m². What is $F$?

> [!check]- Answer & Why  
> $F = 0 - (+0.5) = -0.5$ W/m². More heat leaving is a **loss** to the ledger, so the forcing is negative. The minus sign in front of $\Delta O$ does that work.

#### Reading CO2 forcing from a table

| CO2 in the air (times the starting amount) | Forcing compared with start (W/m²) | Added by this doubling |
| --- | --- | --- |
| 1× | 0 | (start) |
| 2× | +3.9 | +3.9 |
| 4× | +7.8 | +3.9 |
| 8× | +11.7 | +3.9 |

**Equal extra forcing per doubling:** going from 1× to 2× adds about the same push as going from 4× to 8×, although the second jump adds four times as much CO2.

The 3.9 comes from the 2021 assessment of the IPCC (the UN's climate science panel) and is uncertain by about ±0.5. Many textbooks use an older value of 3.7. The equal step is a very good approximation near the amounts relevant to Earth today, not an exact law at every amount.

#### Worked example: three changes at once

**Case:** CO2 doubles, extra haze gives −1.0, and land covering 1% of Earth darkens. Its albedo (fraction reflected) falls from 0.25 to 0.15. Sunlight reaching that ground averages 200 W/m².

| Step | Calculation | Why |
| --- | --- | --- |
| 1. CO2 | $+3.9$ | Read the 2× row. |
| 2. Haze | $-1.0$ | More reflection means less absorbed. |
| 3. Land, locally | $200 \times 0.85 - 200 \times 0.75 = +20$ | Absorbed = incoming × (1 − albedo), after minus before. |
| 4. Land, whole Earth | $20 \times 0.01 = +0.2$ | Only 1% of Earth changed, so spread it over all of Earth. |
| 5. Total | $3.9 - 1.0 + 0.2 = +3.1$ | Same units, same averaging area, so the entries add (approximately). |

**Verdict:** the ledger tips toward gain by about 3.1 W/m², before any temperature has changed. The land step is simplified: it ignores air and clouds catching some reflected light on its way up.

#### Faded example: your turn

> [!question] Fill the ledger  
> CO2 goes to **4×**. Extra haze gives **−1.5**. Land covering **2%** of Earth gets **brighter**: albedo rises from 0.20 to 0.25, with 200 W/m² of sunlight reaching it.
>
> 1. CO2 entry = ?
> 2. Local change in absorbed sunlight = ?
> 3. Whole-Earth land entry = ?
> 4. Total forcing and its direction = ?

> [!check]- Answer & Why
>
> 1. **+7.8**, from the 4× row (two doublings).
> 2. $200 \times 0.75 - 200 \times 0.80 = -10$ W/m². Brighter ground keeps less sunlight.
> 3. $-10 \times 0.02 = -0.2$ W/m². The local value is weighted by the share of Earth affected.
> 4. $7.8 - 1.5 - 0.2 = +6.1$ W/m², a push toward warming. Two cooling entries shrink the gain but do not cancel it.

---

### First-Principles Mechanism & Misconceptions

#### Why each doubling adds about the same step

Infrared heat comes in many "colours" (wavelengths) that our eyes cannot see. CO2 absorbs some colours very strongly and nearby colours more weakly. At the strongest colours, heat already escapes only from high up. Adding CO2 mainly makes **more of the weaker, neighbouring colours** start to matter.

A simplified model shows the pattern. Suppose absorbing strength halves with each step away from the strongest colour, and a colour "matters" once strength × CO2 amount reaches 8.

| Steps from strongest colour | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Strength | 16 | 8 | 4 | 2 |
| Matters at 1× CO2? | yes | yes | no | no |
| Matters at 2× CO2? | yes | yes | **yes** | no |
| Matters at 4× CO2? | yes | yes | yes | **yes** |

Each doubling recruits **one more step**, not twice as many steps. That is where the equal additions come from. This rule is for CO2; do not copy its numbers onto other gases.

#### Misconception 1: "Doubling CO2 doubles the greenhouse effect"

> [!question] Predict  
> Earth's surface emits about 400 W/m², but only about 240 escapes to space. The difference, about 160, measures the greenhouse effect. If doubling CO2 doubled it, how big would the forcing be? Compare that with the table.

> [!check]- Answer & Why  
> **Refute:** doubling the greenhouse effect would need a forcing of about +160 W/m². The actual value is about +3.9, and $3.9 / 160 \approx 2.4\%$.
>
> **Repair:** doubling the *amount of one gas* is not doubling the *total effect*. CO2 is one of several things trapping heat (water vapour and clouds also do), and its strongest colours are already heavily blocked. A 2% or so change can still matter, but it is not a doubling.

#### Misconception 2: "Forcing and warming are the same thing"

> [!question] Predict  
> A report says: "Doubled CO2 has a forcing of 3.9, so the planet is instantly 3.9 degrees warmer." What is wrong?

> [!check]- Answer & Why  
> **Refute:** forcing is in W/m², an energy rate per area. Warming is in °C. At the instant of doubling, the forcing is +3.9 and the warming is **zero**.
>
> **Repair:** forcing is the push. Temperature change is what follows. This unit gives no rule for turning one number into the other.

Follow the ledger through the response. For now, assume warming changes only how much heat Earth emits.

| Moment | In | Out | Current net | Forcing from doubling | Temperature |
| --- | --- | --- | --- | --- | --- |
| Before | 240 | 240 | 0 | 0 | starting value |
| Instant of doubling | 240 | 236.1 | +3.9 | +3.9 | unchanged |
| Partway | 240 | 238 | +2.0 | +3.9 | higher |
| New equilibrium | 240 | 240 | 0 | +3.9 | higher still, now steady |

```mermaid
flowchart TD
    X["CO2 doubles"] --> F["Ledger net jumps to +3.9 (this jump is the forcing)"]
    F --> T["Energy piles up, temperature rises"]
    T --> E["Warmer Earth emits more heat"]
    E --> N{"Is net back to 0?"}
    N -->|"Not yet"| T
    N -->|"Yes"| Q["New equilibrium temperature"]
```

**Boundary to remember:** forcing equals the current energy imbalance only at the first instant. Later the imbalance can shrink to zero while the forcing label, "+3.9 compared with the start", stays.

---

### Contrasting Cases

#### The human ledger so far

These are IPCC estimates for **2019 compared with 1750**, before large-scale industry.

| Entry | Forcing (W/m²) | Lesson |
| --- | --- | --- |
| Added CO2 | +2.2 | Largest single warming push |
| Added methane (CH4) | +0.5 | CO2 is not the only gas |
| Haze particles, including effects on clouds | −1.1 | Cooling push, very uncertain (about −1.7 to −0.4) |
| Land-use change and irrigation | −0.2 | Much cleared land became **brighter** |
| **All human causes** | **+2.7** | Includes entries not listed here |

"Land-use change" has no automatic sign. Ask whether the surface became darker or brighter.

#### Example, example, non-examples

| Case | Forcing? | Reading |
| --- | --- | --- |
| A large volcanic eruption (Pinatubo, 1991) adds reflective haze high up | **Yes, negative** | A few W/m² at its peak, fading as particles fall out over a few years |
| Dark evergreen forest replaces open snowy ground | **Yes, positive** | The darkening part adds absorbed sunlight |
| A warmer ocean sends out more heat | **No** | This is the response to a temperature change |
| Adding extra downward (back) radiation on top of the +3.9 | **No, double count** | That flow is inside the system; forcing is read at the space boundary |

#### Flawed assessment: the "guaranteed cooling" offset

A **carbon offset** is a project someone pays for to make up for their own emissions. An assessment says: *"Our planting removes CO2, so cooling is guaranteed."* The numbers below are illustrative.

| Line | In the assessment? | Forcing (W/m²) |
| --- | --- | --- |
| CO2 removed by the trees | yes | −0.05 |
| Darkening: 0.5% of Earth, albedo 0.35 → 0.20, 150 W/m² of sunlight | **no** | $150 \times 0.15 \times 0.005 \approx +0.11$ |
| **Net** |  | **+0.06** |

The project removes CO2 and still pushes toward **warming**. The flaw is a missing ledger line. Modelling studies find this darkening matters most for planting in snowy, high-latitude regions; tropical planting can come out very differently. "Removes CO2" alone does not settle the net effect.

---

### Exit Check (Unassisted Production)

Write your answers before opening each one.

> [!question] 1. Mechanism recall  
> From memory, explain why added CO2 gives a positive forcing, what has not yet changed, and why a second doubling adds about as much as the first.

> [!check]- Answer & Why  
> Heat escapes from higher, colder air, so less gets out while absorbed sunlight is unchanged: in minus out becomes positive. Surface temperature has not yet moved. A second doubling mainly makes about one more step of weaker infrared colours matter, much like the first did, so the addition is roughly equal.

> [!question] 2. Discrimination  
> For each, say forcing (with sign) or not a forcing.  
> a. Soot lands on snow and darkens it.  
> b. A warmer surface emits 2 W/m² more.  
> c. Factories add reflective haze.  
> d. Average global temperature rose by 1 °C.

> [!check]- Answer & Why  
> a. **Forcing, positive:** more sunlight absorbed.  
> b. **Not a forcing:** the extra emission is caused by temperature change, so it is response.  
> c. **Forcing, negative:** more sunlight reflected.  
> d. **Not a forcing:** it is a temperature result, in °C.

> [!question] 3. Novel transfer  
> A study says: *"Planting dark conifers on snowy land covering 0.2% of Earth removes CO2, giving −0.03 W/m². So Earth will cool by 0.03 °C."* Sunlight reaching the land is 120 W/m², and albedo falls from 0.45 to 0.25. Find two flaws and give the corrected forcing.

> [!check]- Answer & Why  
> **Flaw 1:** darkening is missing. Locally $120 \times (0.45 - 0.25) = 24$. Over Earth, $24 \times 0.002 \approx +0.05$. Net forcing is $-0.03 + 0.048 \approx +0.02$ W/m², a small push toward **warming**.
>
> **Flaw 2:** W/m² was relabelled as °C. A forcing does not tell you the temperature change without a further rule.

> [!question] 4. Table reasoning  
> How much forcing is added going from 2× to 8× CO2? A classmate says going from 2× to 3× must add 3.9. Is that right?

> [!check]- Answer & Why  
> $11.7 - 3.9 = +7.8$ W/m², which is two doublings. The classmate is wrong: doubling 2× means reaching **4×**. Stopping at 3× adds some forcing, but less than 3.9. Equal steps go with equal multiplying, not equal adding.

> [!question] 5. Spiral link: ledger and big numbers  
> Earth's surface area is about $5.1 \times 10^{14}$ m². Turn +2.7 W/m² into a whole-Earth power and a percent of the 240 W/m² absorbed. Recent measured imbalance is only about 1 W/m². Why need that not contradict 2.7?

> [!check]- Answer & Why  
> $2.7 \times 5.1 \times 10^{14} \approx 1.4 \times 10^{15}$ W. As a share, $2.7 / 240 \approx 1.1\%$.
>
> Forcing compares the change with the 1750 starting ledger, before temperature responds. The measured imbalance is what remains **now**, after the planet has already warmed part of the way and changed what it sends back to space.

---

### Retention Anchors

**Primitives**

- **Radiative forcing:** change in (absorbed − outgoing) from a change, before surface temperature responds.
- **Sign:** positive pushes toward warming; negative pushes toward cooling.
- **CO2 step:** each doubling adds about +3.9 W/m².

**Causal edges**

- More CO2 → less heat out → positive forcing.
- More reflective haze → less sunlight in → negative forcing.
- Darker land → more sunlight in → positive forcing; brighter land does the reverse.
- Positive imbalance → warming → more heat out → imbalance shrinks.

**Refuted**

- Doubling CO2 does **not** double the greenhouse effect.
- Forcing is **not** warming.
- A project that removes CO2 does **not** automatically give a net cooling push.
