## Unaided Offset Audit

*Env 01 · Chapter 4 · Unit 36 of 65. All projects and project numbers here are invented for practice. The two research findings are real and cited.*

### Advance Organizer

**Goal.** Take an offset brochure you have never seen, turn it into a ledger, stress its assumptions, and deliver a verdict that names the evidence that would change it.

**When it applies.** Use this procedure whenever a seller says a project cancels out some amount of emissions. A **credit** is a certificate that stands for one tonne of CO₂, or the warming-equivalent amount of another gas (written tCO₂e).

**What you already have:**

- **Avoided is not removed:** preventing an emission differs from pulling CO₂ out of the air.
- **Permanence:** stored carbon can return through fire, pests or logging.
- **Leakage:** a harmful activity can move outside the project boundary.
- **Planting can warm:** a darker new forest absorbs more sunlight, which works against its cooling from carbon uptake.

**Three new tools:**

| Tool | Plain meaning |
| --- | --- |
| **Risk-discounted net tonnage** | Tonnes left after subtracting leakage, expected carbon return and any darkening penalty from the extra difference the project made |
| **Verdict** | **Supported**, **overstated** or **unverifiable** |
| **Evidence request** | The specific data that would change a ledger line, and the value at which the verdict would flip |

> [!question] Entry Prediction  
> A brochure for a forest protection project says:
>
> *"Certified! 400,000 tonnes of carbon removal over 10 years. We set aside an extra 100,000 tonnes as a safety buffer, so your tonnes are guaranteed."*
>
> Before reading on, predict two things. Does the buffer make the 400,000 safe? Which word in the brochure would you check first?

> [!check]- Answer & Why  
> **The buffer does not make the number safe.** A buffer is insurance against stored carbon coming back. It cannot repair an inflated starting story about how much forest would have been lost, and it does not catch clearing that moved elsewhere.
>
> **Check the word "removal."** Protecting a standing forest mainly *avoids* an emission. That does not show that any extra CO₂ was pulled from the air.
>
> The tempting shortcut is "someone certified it, so I start from 400,000." An audit rebuilds the number from the ground up.

### Conceptual Why + Worked Example

#### Why a ledger works

The atmosphere responds to the CO₂ that actually enters or leaves it. So compare two worlds, with the project and without it, as in *Two Worlds, One Forest*. Then close the books, as you did in *Closing the Budget*: every tonne between the seller's number and yours must appear on a named line.

$$
N = G - L - R - A
$$

| Symbol | Line | How to find it |
| --- | --- | --- |
| $G$ | Gross extra difference | With-project world compared with without-project world |
| $L$ | Leakage | Emissions pushed outside the boundary |
| $R$ | Expected reversal | $r \times G$, where $r$ is the share expected to return |
| $A$ | Albedo penalty | Warming from a darker surface, in tCO₂e |
| $N$ | Risk-discounted net tonnage | What remains |

Compare $N$ with $C$, the number of credits sold. The ratio $N/C$ is the number of defensible tonnes behind each credit.

#### Why "certified" is not the last line

A certificate shows that a project was assessed under a program's rules. It does not measure the atmosphere for you.

- A 2024 review by Probst and colleagues ([Nature Communications](https://doi.org/10.1038/s41467-024-53645-z)) estimated that less than 16% of the credits issued to the projects studied were real emission reductions. For avoided deforestation the figure was 25%. [escholarship](https://escholarship.org/uc/item/6b02g7xn)
- A 2022 study by Badgley and colleagues ([Frontiers](https://doi.org/10.3389/ffgc.2022.930426)) found that in California's forest program, fires used up nearly a fifth of the whole buffer in under ten years. That was at least 95% of the share meant to cover a century of fire risk. [doaj](https://doaj.org/article/f775383a2e7943fdb7c0a84140ebf844)

These results cover particular projects, programs and periods. They do not show that every credit fails. **[Inference]** They do show that a certificate alone cannot guarantee one tonne per credit.

#### The procedure

```mermaid
flowchart TD
    A["Pin the claim: amount, type, years, owner"] --> B["Find G from two worlds"]
    B --> C["Subtract leakage, reversal, albedo"]
    C --> D["Compute net: low, central, high"]
    D --> E{"Credits above the high net?"}
    E -- Yes --> O["Overstated"]
    E -- No --> F{"Every line evidenced and credits at or below low net?"}
    F -- Yes --> S["Supported"]
    F -- No --> U["Unverifiable"]
    O --> Q["Evidence request: what would flip it?"]
    S --> Q
    U --> Q
```

Also check the **type** (removed or avoided) and the **owner** (is anyone else counting the same tonne?). Correct arithmetic cannot fix a failure on either.

#### Worked example: auditing that brochure

**Brochure facts.** The project covers 5,000 ha. Each hectare holds carbon worth 500 tCO₂. The seller says that without protection, 2% of the original area would be cleared each year, and that with protection none would be.

So the seller's gross figure is 2% × 5,000 ha × 10 years = 1,000 ha, and 1,000 × 500 = 500,000 tCO₂. Holding back a 20% buffer leaves 400,000 credits.

**Audit data:**

| Item | Low case value | Central | High case value |
| --- | --- | --- | --- |
| Yearly loss in similar unprotected forests | 0.8% | 1.0% | 1.2% |
| Clearing seen by satellite inside the project, 10 years | 100 ha | 100 ha | 100 ha |
| Leakage, as a share of $G$ | 40% | 30% | 20% |
| Reversal share $r$ | 30% | 20% | 10% |

"Low" and "high" refer to the resulting net tonnage. The albedo penalty is taken as zero. This is a **stated assumption** for a snow-free tropical site where the forest is already standing.

**Central ledger:**

| Step | Calculation | tCO₂ | Why this step |
| --- | --- | --- | --- |
| Without-project clearing | 1.0% × 5,000 × 10 = 500 ha |  | Similar forests are better evidence than the seller's forecast |
| With-project clearing | 100 ha |  | Use what was measured, not the promise of zero |
| $G$ | (500 − 100) × 500 | **200,000** | Only the difference between worlds counts |
| $L$ | 0.30 × 200,000 | −60,000 | Clearing moved outside still reaches the air |
| $R$ | 0.20 × 200,000 | −40,000 | Some protected carbon may still be lost later |
| $A$ | stated assumption | 0 | Written down so it can be challenged |
| $N$ | 200,000 − 60,000 − 40,000 | **100,000** |  |

**Stress test:**

| Case | $G$ | $L$ | $R$ | $N$ |
| --- | --- | --- | --- | --- |
| Low | 150,000 | 60,000 | 45,000 | **45,000** |
| Central | 200,000 | 60,000 | 40,000 | **100,000** |
| High | 250,000 | 50,000 | 25,000 | **175,000** |

The low and high cases push every assumption the same way at once. They are bounds for testing the claim, not equally likely outcomes.

**Close the books** from the seller's 500,000 to your 100,000:

| Correction | tCO₂ |
| --- | --- |
| Baseline lowered from 2% to 1% per year | −250,000 |
| Clearing observed inside the project | −50,000 |
| Leakage | −60,000 |
| Expected reversal | −40,000 |
| **Remaining** | **100,000** |

**Verdicts:**

- **Amount: overstated.** Even the high case, 175,000, is far below 400,000. The central case gives 100,000 / 400,000 = 0.25 t per credit.
- **Type: overstated.** The evidence shows avoided emissions, not removal.

Notice that the 100,000-tonne buffer is *larger* than the central expected reversal of 40,000. The claim still fails, mainly because of the baseline.

**Evidence request.** Ask for satellite records from better-matched comparison forests. With central leakage and reversal, $N = 0.5G$, so reaching 400,000 needs $G = 800{,}000$. That is 1,600 avoided hectares plus the 100 ha cleared, or a without-project loss of **3.4% per year**. Even with the most favourable leakage and reversal values, it needs about **2.5% per year**. Data showing such a rate would reopen the amount verdict. It would not turn avoidance into removal.

### Faded Example

A planting project on former pasture covers **1,000 ha** at a site with winter snow. It says: *"Our trees will remove 300 tCO₂ per hectare over 40 years. Buy today."* It holds back 10% and sells **270,000 removal credits** now.

| Audit data, per hectare over 40 years | Low case value | Central | High case value |
| --- | --- | --- | --- |
| Storage in comparable plantations | 220 | 260 | 300 |
| Storage if the pasture were left alone | 80 | 60 | 40 |
| Leakage from grazing moved elsewhere | 30 | 20 | 10 |
| Reversal share $r$ | 35% | 25% | 15% |
| Albedo penalty | 70 | 50 | 30 |

All values except $r$ are tCO₂ or tCO₂e per hectare.

> [!question] Fill the missing steps  
> The first line is done: central $G = (260 - 60) \times 1{,}000 = 200{,}000$ tCO₂.
>
> 1. Find central $L$, $R$, $A$ and $N$.
> 2. Find the low and high values of $N$.
> 3. Give a verdict on the amount.
> 4. Judge the claim that these are removals you can buy today.
> 5. Write an evidence request.

> [!check]- Answer & Why  
> **1. Central:** $L = 20{,}000$; $R = 0.25 \times 200{,}000 = 50{,}000$; $A = 50{,}000$; so $N = 80{,}000$.
>
> **2. Range:**
>
| Case | $G$ | $L$ | $R$ | $A$ | $N$ |
| --- | --- | --- | --- | --- | --- |
| Low | 140,000 | 30,000 | 49,000 | 70,000 | −9,000 |
| High | 260,000 | 10,000 | 39,000 | 30,000 | 181,000 |
>
> A negative result means that, under those assumptions, the project warms on balance.
>
> **3. Overstated.** The high case, 181,000, is below 270,000. Even with every deduction set to zero, the highest $G$ is only 260,000.
>
> **4. Not supported today.** The trees are promised growth. No removal has been measured at the time of sale, so the "buy today" removal claim is overstated.
>
> **5. Request** repeated sample-plot measurements and matching measurements on unplanted pasture. With central deductions, $N = 0.75G - 70{,}000$. Reaching 270,000 needs $G$ of about 453,000, or plantation storage of about **513 t per hectare**. That is far above comparable sites. Plot data could support a smaller claim for tonnes already grown.

### Boundary Conditions & Failure Modes

| Where it breaks | What goes wrong | What to do |
| --- | --- | --- |
| Buffer treated as a full safety net | It addresses reversal only, and may be too small even for that | Compare it with $R$; audit the other lines separately |
| Same loss deducted twice | Clearing already counted in the with-project world is subtracted again as reversal | Use $R$ only for *future* losses of the credited difference |
| A missing line treated as zero | The claim looks supported because nobody looked | Zero gives an upper bound only; without evidence, do not rule "supported" |
| No evidence for $G$ | There is no defensible starting quantity | Rule the amount unverifiable unless another firm limit already defeats it |
| A few calm years used as the risk | Weather is mistaken for climate | Use long-run records and ask how the frequency is trending |
| Recovery assumed after damage | A burned forest may not regain its old stock on a steady, straight path | Require repeated measurements of regrowth |
| Lines that move together | A drier climate could slow growth and raise fire losses at once | Stress those lines together |
| "Supported" read as permanent | Forest storage can end while part of a fossil CO₂ addition lasts far longer | State the number of years the verdict covers |
| Albedo copied between sites | Snow, latitude and evaporative cooling change the result | Ask for a site-specific estimate |

**Unverifiable** does not mean false. It means the available evidence cannot settle the claim.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the mangrove brochure  
> *"We have removed 60,000 tonnes of CO₂ in 10 years by restoring 1,000 ha of mangroves (coastal trees). No storm damage in the past two years, so reversal risk is zero."* It sells 60,000 credits.
>
> Audit data:
>
> - Sample plots show the restored land gained 90 tCO₂ per hectare more than similar unrestored land (plausible range 70 to 110).
> - Leakage is 0 to 10% of $G$, with a central value of 5%.
> - A 40-year storm record suggests $r$ of 10 to 30%, with a central value of 20%.
> - Take the albedo penalty as zero. Registry records show no other claimant.
>
> Build the ledger, give a verdict and write an evidence request.

> [!check]- Answer & Why
>
| Case | $G$ | $L$ | $R$ | $N$ |
| --- | --- | --- | --- | --- |
| Low | 70,000 | 7,000 | 21,000 | **42,000** |
| Central | 90,000 | 4,500 | 18,000 | **67,500** |
| High | 110,000 | 0 | 11,000 | **99,000** |
>
> **Unverifiable.** The claimed 60,000 falls inside the range. The central value exceeds it, but plausible assumptions can put the result below it.
>
> **The trap:** accepting "zero risk" raises the low case to 63,000 and flips the verdict to supported. Two quiet years describe recent weather, not long-run storm risk.
>
> **Evidence request:** more sample plots and a storm-damage record specific to this coast. At the worst leakage and reversal values, $N = 0.6G$, so support requires a low-end gain of at least **100 t per hectare**. At the best values, $N = 0.9G$, so the claim becomes overstated if the high-end gain falls below about **67 t per hectare**.

> [!question] Transfer: a landfill, no forest  
> A project burns methane leaking from a rubbish dump. It says: *"Certified: 160,000 tonnes of carbon removed this year."*
>
> - Meters confirm that 2,000 t of methane (CH₄) was destroyed.
> - A city law already requires destroying 1,500 t a year here, and it is enforced.
> - The city also counts all 2,000 t toward its own climate target.
> - The seller multiplied by 80, a 20-year **global warming potential** (the factor that converts a gas into CO₂-equivalent over a chosen period). The 100-year factor is 28. Use these rounded exercise values.
> - The methane comes from food and paper waste. Do not add a charge for the CO₂ made by burning it, because that carbon is part of the fast cycle.
> - No leakage has been identified.
>
> Audit the amount, type and owner. What evidence could change your verdict?

> [!check]- Answer & Why  
> **Amount: overstated.** Only 2,000 − 1,500 = 500 t of methane is additional.
>
| Time period | $G$ | $N$ |
| --- | --- | --- |
| 100 years | 500 × 28 = 14,000 | 14,000 |
| 20 years | 500 × 80 = 40,000 | 40,000 |
>
> Here $L = 0$ as an assumption, $R = 0$ because destroyed methane cannot return as that stored methane, and $A = 0$ because no land surface is darkened. Both results are far below 160,000.
>
> **Type: overstated.** Burning methane avoids its release as methane. It does not remove CO₂ from the air.
>
> **Owner: the buyer's sole claim is not supported.** The city is counting the same tonnes.
>
> **Evidence request:** the law's text, start date and enforcement records, plus a written agreement that removes the sold tonnes from the city's count. If nothing would have been burned without the project, $G$ becomes 56,000 over 100 years or 160,000 over 20 years. The amount would then hold only under the 20-year choice, which must be stated openly. The word "removed" would still be wrong.

### Retention Anchors

**Decision triggers**

- "Would have been lost" → test the baseline against comparison sites.
- "Protected" or "captured before release" → check whether it is avoidance being sold as removal.
- "Will store" → separate promised tonnes from measured ones.
- "Buffer" → ask which risk it covers and whether it is large enough.
- "New forest" → check the albedo line.

**Invariants**

- $N = G - L - R - A$, in the same units over the same period.
- Every gap between the seller's figure and yours belongs on a named line.
- Above the high case means **overstated**. At or below the low case, with every line evidenced, means **supported**. Anything else is **unverifiable**.
- A verdict is complete only when it says what evidence would change it.

**Common error:** treating *certified credit* as *one guaranteed tonne of net removal*. Check the amount, the word "removal" and the owner separately.

**Next unit:** *Otters, Urchins, Kelp*.
