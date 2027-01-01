## Rating Tipping Risk

### Advance Organizer

**Goal.** Take a system you have never studied and build a **risk table**: what could flip it, what the evidence is, what else it could push over, how much is unknown, and how urgent it is.

**What you bring**

- **Tipping elements:** some large parts of Earth can shift to a different state past a warming threshold, which is known only as a range and plays out over its own response timescale.
- **Early warnings:** slower recovery and rising variability can hint that a tip is near, but they can also raise false alarms or miss a tip.

**Use this procedure when** someone claims that a stress on a system is safe, dangerous, reversible or "too uncertain to count."

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Cascade between tipping systems** | One system tipping changes the conditions for another, making its tip more or less likely |
| **Likelihood–consequence rating** | Judging "how probable?" and "how bad?" separately, then combining them by a stated rule |
| **Reversibility weighting** | Raising the priority of a change that cannot be undone on human timescales |

> [!question] Entry Prediction  
> A town lists two risks.
>
> - **A:** A storm floods the harbour. It is likely this decade, and repairs take one year.
> - **B:** The bay's kelp (large seaweed) forest flips to bare rock covered in sea urchins. The chance is uncertain, perhaps small, and the kelp might not return for decades.
>
> A consultant deletes B as "uncertain and unlikely." What has gone wrong?

> [!check]- Answer & Why  
> The consultant used one question, "how probable?", to answer three. B may also have a **large consequence** (lost fishing grounds) and be **hard to reverse**. "Uncertain" means the chance could be higher or lower than guessed. It does not mean the chance is zero. A can be repaired after it happens, but B may leave no affordable repair, so action has to come before the flip.

---

### Conceptual Why + Worked Example

#### Why each column exists

| Column | Question | Why you need it |
| --- | --- | --- |
| 1. Reinforcing loop | What makes change feed itself? | Without one, expect a gradual response |
| 2. Threshold evidence | Where might it flip, and how do we know? | A number is only as good as its source |
| 3. Links | What can it push, or be pushed by? | Rating systems one at a time misses cascades |
| 4. Likelihood | How probable, over what time window? | "5%" means nothing without a window |
| 5. Consequence | How much is lost? | A rare event can still be very damaging |
| 6. Reversibility | Does removing the stress bring it back? | Recovery may not retrace the decline |
| 7. Unknowns | What evidence would change the rating? | Keeps gaps visible |

#### The rating rule

Likelihood bands within a stated time window: **Low** is under 10%, **Medium** is 10–50%, **High** is over 50%. Start with this grid.

| Consequence ↓ / Likelihood → | Low | Medium | High |
| --- | --- | --- | --- |
| **High** | Medium | High | High |
| **Medium** | Low | Medium | High |
| **Low** | Low | Low | Medium |

Then apply **reversibility weighting**: if recovery is hysteretic (it needs the stress pushed far below where the flip happened) or takes longer than a human lifetime, move **up one step** (Low → Medium → High → Very high).

If the evidence cannot settle a rating, enter a range such as "Low–Medium" and work out the priority at **both ends**.

These bands and steps are a chosen convention, not a law of nature. State your rule so others can challenge it.

#### Worked example: Tern Bay (invented data)

**The data sheet**

- 80 hectares of kelp. Sea otters eat the urchins, and urchins eat kelp.
- Over 6 years, otters fell from 100 to 60, and urchins rose from 2 to 6 per m².
- On similar coasts in this example, bare "barrens" formed above about 10 urchins per m². Kelp returned only below about 1 per m².
- A second kelp bay lies down-current. Urchin young drift between the two.

**Step 1: Find the loops.** Otters eating urchins is the **balancing** feedback holding the forest in place. It is weakening:

$$
\text{otter change}=\frac{60-100}{100}=-40\%
$$

The **reinforcing** loop takes over once kelp thins. Urchins that used to sit in cracks, eating fallen scraps, run short of scraps and roam out to graze living kelp.

```mermaid
flowchart LR
    O["Fewer otters"] -->|"less predation"| U["More grazing urchins"]
    U -->|"eat"| K["Less kelp"]
    K -->|"fewer fallen scraps, urchins roam"| U
    U -->|"young drift down-current (+)"| N["Neighbour kelp bay may tip"]
    H["Ocean heatwaves"] -->|"stress kelp (+)"| K
    H -->|"stress kelp (+)"| N
```

**Step 2: Weigh the threshold evidence.** The average rise in urchins is

$$
\frac{6-2}{6\text{ years}}\approx 0.67\ \text{urchins per m}^2\text{ per year}
$$

If that pace held, reaching 10 would take about $(10-6)/0.67 \approx 6$ years. This is a rough gauge, because the pace may change and the threshold comes from other coasts.

**Step 3: Map the links and give each a sign.** Use **+** for "pushes toward tipping," **−** for "pushes away" and **?** for "direction unknown."

- Tern Bay → neighbour bay: **+**, carried by drifting urchin young. This is a cascade link.
- Heatwaves → both bays: this is a **shared driver**, not a cascade. Both could tip without either affecting the other.
- Tern Bay → nearby seagrass meadow: **?** [Inference] Losing kelp might let stronger waves reach it, but the data sheet has nothing on this.

**Steps 4–7: Rate and record.**

| Column | Entry | Reason |
| --- | --- | --- |
| Likelihood (10 years) | Medium–High | Rising urchins, falling otters; threshold borrowed |
| Consequence | High | Kelp shelters young fish the town catches |
| Reversibility | Hysteretic | Flip near 10, recovery near 1 |
| Priority | **Very high** | Grid gives High at both ends, then up one |
| Unknowns | Local threshold, why otters fell, drift strength, seagrass link | Each could change a rating |

**The trophic-cascade reversal trap.** Bringing otters back reverses the *driver*. It need not reverse the *state*: cutting urchins from 12 to 6 per m² would still leave them far above the recovery level of 1. In the ball-and-valley picture, the ball has rolled into the barren valley, and returning the slope to its earlier tilt does not lift it out.

---

#### From one bay to the planet

The same columns work for Earth's large tipping elements. One 2022 assessment puts the Greenland ice sheet's threshold at 1.5 (0.8–3.0) °C of warming, unfolding over roughly 10,000 years. For the Atlantic overturning circulation (**AMOC**, the ocean current system carrying warm surface water north), it gives 4.0 (1.4–8.0) °C over about 50 years, with low confidence in the threshold. Read the whole range, not just the middle. [pik-potsdam](https://pik-potsdam.de/members/johanro/ArmstrongMcKayetal2022_ClimateTippingPointsReassessment_AcceptedversionwithFigures.pdf)

Links can also run through global temperature. Recall that warming equals forcing divided by restoring strength. Suppose a tipped system released enough carbon to add 0.2 W/m² of forcing (an invented figure), with a restoring strength of 1.3 W/m² per °C:

$$
\Delta T=\frac{0.2}{1.3}\approx 0.15\ ^\circ\text{C}
$$

That extra warming moves every temperature-sensitive system closer to its threshold.

**A link is not automatically a + link.** Greenland meltwater weakening the AMOC is well documented, though its strength is debated: one 2025 study found the meltwater worsened weakening but the changes were neither abrupt nor irreversible. In the other direction from what you might guess, a 2025 analysis of observations indicates that AMOC weakening has had a stabilising effect on the southern Amazon by offsetting part of its dry-season rainfall loss. [nlm.nih.gov +2](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12617517/)

---

### Faded Example

**Sedge Flats (invented data).** Peat is soil built from waterlogged dead plants, and it stores carbon. Ditches have lowered the **water table** (the depth at which the ground is soaked) across 2,000 ha.

An impact study says: *"Severe fire is uncertain, only 5% per decade, so we exclude it. The last two summers were wet, so risk is falling. Filling the ditches later will restore the site."*

**Data**

- Peat holds 500 tonnes of carbon per hectare per metre of depth.
- A severe fire would burn off 0.2 m.
- Peat rebuilds at about 1 mm per year.
- The project claims to save 100,000 t CO₂ over 50 years.

**Filled in for you**

- **Loop:** drier peat burns → fire removes the wet moss cover → the surface dries further → it burns more easily.
- **Threshold evidence:** fires at comparable sites start to spread into the peat when the water table is deep. No local threshold has been measured.
- **Links:** released CO₂ adds to global warming (**+**, but tiny from one site). Ditches draining a neighbouring peatland would be a **+** link.

> [!question] Your turn
>
> 1. How much CO₂ would one severe fire release, and how does that compare with the claimed saving?
> 2. What is the chance of at least one severe fire in 50 years, assuming each decade is independent with the same 5%?
> 3. How long would the burned peat take to rebuild?
> 4. Rate likelihood, consequence, reversibility and priority.
> 5. Name two other faults in the study's statement.

> [!check]- Answer & Why  
> **1.** Carbon: $2{,}000 \times 0.2 \times 500 = 200{,}000$ t C. As CO₂: $200{,}000 \times \tfrac{44}{12} \approx 733{,}000$ t. That is about **7 times** the claimed saving, so leaving it out can reverse the project's conclusion.
>
> **2.** Chance of no fire in five decades is $0.95^5 \approx 0.77$, so the chance of at least one is about **23%**. A small chance per decade accumulates.
>
> **3.** $200\text{ mm} \div 1\text{ mm per year} = 200$ years.
>
> **4.** Likelihood **Medium** (23% in 50 years). Consequence **High**. The grid gives High, and the 200-year rebuild raises it to **Very high**.
>
> **5.** Two wet summers are **weather**, not evidence of a long-run climate trend. Filling ditches may slow further loss, but it does not quickly return carbon already burned, so recovery is not the decline run backwards.

---

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | Repair |
| --- | --- | --- |
| Any reinforcing loop is called a tipping point | A loop can amplify change without producing a flip | Ask for evidence of two states or a hysteresis gap |
| One extreme year is treated as threshold evidence | Weather and internal variability look like a trend | Use long records against a reference period |
| Quiet early warnings are read as "safe" | Warnings can miss tips | Keep other lines of evidence |
| Every link is assumed harmful | Some links stabilise, and some have unknown direction | Give each a sign and a route |
| A shared driver is counted as a cascade | The same warming gets counted twice | Ask: would A tipping change B? |
| Likelihood × consequence is reported as one number | A 23% chance of 733,000 t averages to about 169,000 t, but a fire would release 733,000 t | Keep both columns visible |
| A number is read as measuring something else | Size of a change gets mistaken for its probability | Check exactly what was calculated |

The last trap happened in public discussion in 2026. A study estimating about a 50% *weakening* of the AMOC by 2100 was widely linked to a "more than 50%" chance of collapse, yet the likelihood of collapse (either due to tipping or linear decline) was not calculated in it. Some scientists do argue that the collapse risk is high. That is a separate judgement, to be weighed on its own evidence. [climatetippingpoints](https://climatetippingpoints.info/2026/05/06/news-explainer-is-the-amoc-closer-to-collapse-than-thought/)

The procedure also has limits. It ranks concerns but does not say what action is worth its cost. If you cannot name the system's states or any plausible mechanism, write "not assessable yet" and list the evidence you need. That is different from rating it Low.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Reed Lake (invented data)  
> A clear, plant-filled lake supplies a town's drinking water. It drains to a coastal lagoon that can also turn murky.
>
> - Phosphorus is the limiting nutrient. Inflow is 3 t per year and outflow is 1 t per year.
> - The lake now holds 10 t.
> - Similar lakes turned into algae-choked water at 16–24 t, and cleared only below 8 t.
> - In the murky state, plants die, and the loosened mud releases more phosphorus.
>
> A report says: *"The chance of a flip is uncertain, so we make no entry."* Build the full row over a 10-year window.

> [!check]- Answer & Why  
> **Budget:** $3-1=+2$ t per year. At that rate the lake reaches 16 t in 3 years and 24 t in 7 years.
>
| Column | Entry |
| --- | --- |
| Loop | Algae shade out plants → mud loosens → more phosphorus released → more algae |
| Threshold evidence | 16–24 t, borrowed from similar lakes |
| Link | Lake → lagoon, **+**, by nutrient-rich water; strength unknown |
| Likelihood | **High** if inflow and outflow stay as they are |
| Consequence | **High**: drinking water |
| Reversibility | Hysteretic: recovery needs less than 8 t |
| Priority | **Very high** |
| Unknowns | Local threshold, future outflow, mud release rate, link strength |
>
> **Why the report is wrong:** the threshold is uncertain, but even its upper end arrives within the window. Uncertainty about *when* is not evidence of *no risk*.

> [!question] Problem 2: A forest offset (new case, invented data)  
> A seller offers 500,000 t CO₂ of credits for protecting a forest from clearing, calling it **"guaranteed net removal."**
>
> - The forest is drying. Past a rainfall threshold, it may shift to fire-maintained grassland.
> - Experts put the chance of that shift over the 40-year contract at 5–30%.
> - The buffer reserve (credits held back to cover losses) is 10%.
> - The shift would release carbon equal to half the credits.
> - Trees here return moisture to the air that falls as rain on a neighbouring forest.
>
> Rate the risk and give a verdict on the claim.

> [!check]- Answer & Why  
> **Buffer check:** the reserve is 50,000 t and the loss would be 250,000 t, leaving **200,000 t uncovered**.
>
> **Loop:** fewer trees → less moisture and more flammable grass → more fire → fewer trees.
>
> **Link:** this forest → neighbouring forest, **+**, because tree loss reduces its rain.
>
> **Ratings:** likelihood **Low–Medium** and consequence **High** give Medium–High on the grid. A self-maintaining grassland is hard to reverse, so priority becomes **High to Very high**.
>
> **Verdict: overstated.** Protecting a standing forest is **emission avoidance**, not carbon removal. Nothing guarantees it, and the buffer covers only a fifth of this loss.
>
> **Evidence to request:** the basis for the rainfall threshold, long-term rainfall and fire records, the counterfactual clearing rate (what would happen without the project), leakage (clearing pushed elsewhere) and a justification for the buffer size.

---

### Retention Anchors

**Decision triggers**

- "Too uncertain to include" → enter a range and rate both ends.
- "It will recover when we stop" → look for a hysteresis gap.
- "It only affects this system" → trace water, heat, carbon and species outward.
- "Guaranteed offset" → check avoidance vs. removal, the buffer and reversal risk.

**Invariants**

- Likelihood, consequence and reversibility are three separate judgements.
- Every likelihood needs a time window.
- Every link needs a direction, a route and a sign.
- Unknowns belong in the table.

**The sentence to keep:** *Name the loop, show the evidence, trace the links, rate chance and damage separately, weigh what cannot be undone, and write down what you do not know.*
