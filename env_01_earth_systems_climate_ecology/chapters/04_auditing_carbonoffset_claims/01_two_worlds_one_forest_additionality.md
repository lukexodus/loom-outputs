## Two Worlds, One Forest: Additionality

### Advance Organizer

You can already track a stock: **change = inflows − outflows**. In *Closing the Budget*, you used that rule to follow emitted CO2 into the air and into the sinks, and checked that the amounts added up.

This unit asks a new question of the same ledger: **when someone says a project made a difference, a difference compared with what?**

Four terms first:

- A **project** is a paid action meant to change what happens, such as paying an owner not to log a forest.
- A **parcel** is one defined piece of land.
- An **offset credit** is a purchased claim that, thanks to a project, one tonne of CO2 that would have been in the air is not.
- A **buyer** uses credits to say that they cancel some of the buyer's own CO2.

Trees hold carbon, not CO2 gas. In this unit, "a forest holding 500,000 t" means its carbon would make 500,000 tonnes of CO2 if it all reached the air (the 44/12 conversion is already done).

> [!question] Entry Prediction  
> A company's factories emit 200,000 t of CO2. It buys 200,000 credits from a project protecting a forest that holds 500,000 t. Twenty years later, the forest is fully standing.
>
> Because of the purchase, how much less CO2 has gone into the air?
>
> (a) 200,000 t (b) 500,000 t (c) 0 t (d) You cannot tell yet
>
> Commit to one, with a reason.

> [!check]- Answer & Why  
> **(d).** A standing forest tells you what happened *with* the project. It does not tell you what would have happened *without* it. The true figure could be 200,000 t, 0 t or something else.
>
> If you chose (a), you trusted the label on the credit. If you chose (b), you counted everything stored in the forest, including carbon that might never have gone anywhere.

### Intuition to Formalism

#### Concrete: one forest, two histories

Take a 1,000-hectare parcel holding 500 t per hectare, so 500,000 t in total.

To keep the ledger clean, assume that without logging, inflows equal outflows, so the stock stays steady. Also assume that all carbon in cleared forest reaches the air within the 20 years. (In reality, some stays in timber for longer.) The project exists only because the company pays for it.

**History A: logging was truly coming.** A road is being built and a logging firm is ready. Without the project, 40% of the forest is cleared. With it, none is.

**History B: logging was never coming.** The slopes are too steep, there is no road, and nobody plans to log. Without the project, nothing is cleared. With it, nothing is cleared.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![Four aerial views in a grid. With the project, both forest parcels are intact. Without it, the road-accessible parcel is partly cleared, while the steep roadless parcel is still intact.](Attachments/ch04_it01_v1.webp)
*The top row looks alike in both columns. Only the comparison with the row below shows whether the project changed anything.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

In the picture, look along the **With project** row: the two forests look alike. Now look down each column. Under **Logging truly imminent**, the panels differ. Under **Never at risk**, they match.

#### Representational: put both worlds in a ledger

| 20-year ledger (t CO2) | A: truly threatened | B: never at risk |
| --- | --- | --- |
| Stock at start | 500,000 | 500,000 |
| Stock at end, **with** project | 500,000 | 500,000 |
| Stock at end, **without** project | 300,000 | 500,000 |
| CO2 sent to air, with | 0 | 0 |
| CO2 sent to air, without | 200,000 | 0 |
| **Difference between worlds** | **200,000** | **0** |

The first two rows are identical in A and B. Everything you could measure inside the parcel looks the same, yet the benefits are completely different.

```mermaid
flowchart LR
    S["Same forest at the start"] --> W["World WITH project<br/>can be observed"]
    S -.-> O["World WITHOUT project<br/>must be estimated"]
    W --> EW["CO2 sent to air<br/>E with"]
    O -.-> EO["CO2 sent to air<br/>E without"]
    EW --> N["Net effect<br/>E without minus E with"]
    EO -.-> N
```

#### Abstract: the invariant rule

Three ideas name what you just did.

- **Counterfactual baseline:** the estimated ledger of the world *without* the project, over the same years. "Counterfactual" means contrary to what actually happened.
- **Net effect:** the difference between the two worlds.
- **Additionality:** the requirement that this difference really exists and is caused by the project. A benefit is *additional* if it would not have happened anyway.

With $E$ for the CO2 sent to the air over the period:

$$
\text{Net effect} = E_{\text{without}} - E_{\text{with}}
$$

The ledger rule shows why this is also the difference in final stocks. In each world, $E = S_{\text{start}} - S_{\text{end}}$, so:

$$
E_{\text{without}} - E_{\text{with}} = S_{\text{end, with}} - S_{\text{end, without}}
$$

The starting stock cancels out. **A large forest is not the same as a large benefit.**

> [!warning] Two different "baselines"  
> A climate **reference (baseline) period** is a stretch of the measured past. A **counterfactual baseline** is an estimate of an alternative world during the project's own years. Nobody can measure it directly.

### First-Principles Mechanism & Misconceptions

#### Why the comparison is necessary

The atmosphere responds only to CO2 that actually flows in or out. A purchase is a flow of **money**, not of CO2. It can matter to the air only through a chain:

**money → changes what someone does → changes a CO2 flow**

If any link breaks, the net effect is zero:

1. **No threat.** Nobody was going to log.
2. **Already protected.** A logging ban that is actually enforced would have stopped the clearing anyway.
3. **Project fails.** The threat is real, but the forest gets cleared just the same.

In all three, $E_{\text{without}} = E_{\text{with}}$.

#### Predict → Refute → Repair

> [!question] Predict  
> "We emitted 200,000 t and bought 200,000 credits, so our CO2 has been taken back out of the air." Is this right in History A? In History B?

> [!check]- Answer & Why  
> **It is wrong in both.** Write out the CO2 sent to the air by the company and the parcel together:
>
|  | Without purchase | With purchase | Change |
| --- | --- | --- | --- |
| History A | 200,000 + 200,000 = 400,000 | 200,000 + 0 = 200,000 | 200,000 less |
| History B | 200,000 + 0 = 200,000 | 200,000 + 0 = 200,000 | none |
>
> **Refute:** the factory CO2 still entered the air. Buying a credit did not reach up and pull it out.
>
> **Repair:** in A, the purchase means 200,000 t less goes into the air *than otherwise would have*. In B, it means nothing changed, although the company holds exactly the same number of credits.

#### Boundary condition: the baseline is an estimate

Additionality is not always all or nothing. In our parcel, with the project stopping all clearing, the answer slides with the baseline:

| Share that would have been cleared | Net effect (t CO2) |
| --- | --- |
| 0% | 0 |
| 10% | 50,000 |
| 40% | 200,000 |
| 70% | 350,000 |

Suppose 200,000 credits are sold assuming 40%, but 10% is the better estimate. Then only 50,000 are backed by a real difference, and 150,000 (75%) are not. The trees are the same; only the estimate of the other world changed.

Useful evidence for a baseline includes clearing on **similar unprotected land** over the same years, road access, legal status and the owner's plans. Past clearing rates help, but can mislead if prices or laws have since changed. When the evidence allows several answers, report a range.

This matters in real projects. A 2023 study in *Science* compared forest-protection offset projects with similar areas and reported that most projects had not significantly reduced deforestation (forest clearing), and that where they had, reductions were substantially lower than claimed. The size of the gap is disputed: other researchers argued that the study's poorly matched and unstable counterfactual scenarios distorted its results. Both sides are arguing about how to estimate the world nobody can see. The study does not show that every forest project fails. [repository.cam.ac.uk](https://www.repository.cam.ac.uk/handle/1810/353666)[arxiv](https://arxiv.org/pdf/2312.06793v1.pdf)

### Contrasting Cases

The same 500,000 t parcel over 20 years:

| Case | Cleared without | Cleared with | Net effect (t CO2) | What it teaches |
| --- | --- | --- | --- | --- |
| 1. Real threat, stopped | 40% | 0% | 200,000 | Fully effective |
| 2. Real threat, slowed | 40% | 30% | 50,000 | Some clearing can still leave a benefit |
| 3. Never at risk | 0% | 0% | 0 | A standing forest proves nothing by itself |
| 4. Real threat, not stopped | 40% | 40% | 0 | Danger alone is not enough |

**Non-example:** "The forest held 500,000 t at the start and 500,000 t at the end, so we saved 500,000 t."

This is a **before-and-after** comparison inside one world. It shows that the stock did not change. It contains no without-project world, so it cannot show what the project did.

A forest with zero additionality can still be valuable for wildlife and water. Zero means only that *this purchase* did not change its carbon ledger.

#### Worked example, then your turn

**Worked:** For Case 2, find the net effect.

1. **Without:** 40% × 500,000 = 200,000 t to air. This is the counterfactual baseline.
2. **With:** 30% × 500,000 = 150,000 t to air. This is what happened.
3. **Subtract:** 200,000 − 150,000 = **50,000 t**. Only the gap can be credited to the project. The 350,000 t still standing includes 300,000 t that would have stood anyway.

> [!question] Faded Example  
> A 2,000-hectare forest holds 400 t CO2 per hectare. The best baseline estimate is 25% cleared. With the project, 5% is cleared. The project sold 500,000 credits.
>
> 1. Stock at start = ______
> 2. $E_{\text{without}}$ = ______
> 3. $E_{\text{with}}$ = ______
> 4. Net effect = ______
> 5. Share of the sold credits backed by a real difference = ______

> [!check]- Answer & Why
>
> 1. 2,000 × 400 = **800,000 t**.
> 2. 25% × 800,000 = **200,000 t**.
> 3. 5% × 800,000 = **40,000 t**.
> 4. 200,000 − 40,000 = **160,000 t**.
> 5. 160,000 ÷ 500,000 = **32%**.
>
> The project did something real, but far less than it sold. "Did it help?" and "Did it help by as much as claimed?" are separate questions.

### Exit Check (Unassisted Production)

> [!question] 1. Recall the mechanism  
> In your own words, why can't measurements of a protected forest alone show how much the project achieved?

> [!check]- Answer & Why  
> The net effect is a difference between two worlds. Measurements of the protected forest describe only the with-project world. The other term, what would have happened otherwise, has to be estimated from outside evidence. Histories A and B gave identical parcel records and different net effects.

> [!question] 2. Discriminate  
> Which is a counterfactual baseline?
>
> - **P:** "The forest held 500,000 t when the project began."
> - **Q:** "Without the project, about 200,000 t would have been released over these 20 years."

> [!check]- Answer & Why  
> **Q.** It describes an alternative world over the project's own years. **P** is a measured starting stock. It is useful for building the ledger, but it does not say where the stock was heading.

> [!question] 3. Transfer to a new claim  
> Peat is waterlogged soil made of partly rotted plants. Draining it lets the carbon escape as CO2. A program pays an owner not to drain a 300-hectare bog holding 2,000 t CO2 per hectare. Its impact report says: "The bog is still intact, so we prevented the release of 600,000 t."
>
> Over the same years, about 10% of similar unpaid bog area nearby was drained. For this exercise, assume drained carbon is all released within the period.
>
> Estimate the net effect, identify the report's error and name one thing you would check.

> [!check]- Answer & Why  
> Stock = 300 × 2,000 = 600,000 t. Baseline release = 10% × 600,000 = 60,000 t. Release with the program = 0. **Net effect ≈ 60,000 t**, so the claim is ten times too large.
>
> The report assumed that without payment the *whole* bog would have been drained, and never justified that baseline.
>
> Worth checking: whether the comparison bogs are truly similar (access, soil, ownership, law) and whether this owner had any plan or ability to drain. A legal ban that is enforced would push the estimate toward zero.
>
> The 10% is an average over many places. It gives an estimate for this bog, not certainty about what this owner would have done.

> [!question] 4. Spiral link: follow it into the air  
> In History A, 200,000 t less CO2 is emitted. Does the atmosphere end up holding exactly 200,000 t less? Use an airborne fraction of about 0.45 as a rough guide.

> [!check]- Answer & Why  
> **No, about 90,000 t less** (0.45 × 200,000). Had the 200,000 t been emitted, sinks would have taken up a bit more than half of it. So "CO2 not emitted" and "CO2 not sitting in the air" are different ledger lines. This is only a rough estimate, since the airborne fraction is an overall figure that can differ with timing and conditions.

### Retention Anchors

**Primitives**

- Counterfactual baseline: the estimated without-project ledger for the same period.
- Net effect = $E_{\text{without}} - E_{\text{with}}$.
- Additionality: the difference would not have happened without the project.

**Causal edges**

- Money → changed action → changed CO2 flow. Break a link and the benefit is zero.
- Higher assumed baseline clearing → larger claimed benefit, with no change in the actual forest.

**Refuted**

- "Buying a credit removes that much CO2 from the air." The purchase itself moves no CO2.
- "The forest is still standing, so the project worked." It might have stood anyway.
- "Carbon stored equals carbon saved." Only the gap between the two worlds counts.

**One question to carry into any claim:** *What would have happened otherwise, and how do we know?*
