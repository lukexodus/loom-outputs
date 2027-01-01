## Changing What Gets Rewarded

### Advance Organizer

A regulated utility is a company with a protected service area, whose revenue is set by a public commission. In a **rate case**, the utility files its costs and asks for a revenue level. Its **rate base** is the value of the long-lived equipment on which it may earn a return.

You have already seen two distortions:

- **Capital bias (ch07.it06):** if the allowed return exceeds what money really costs the utility, building earns profit and paying for a service does not.
- **Lag and the sales incentive (ch07.it07):** between rate cases the utility keeps what it saves, and with a fixed price per kilowatt-hour, selling more can raise profit.

So ordinary rate-of-return regulation does **not** reward using capital efficiently. It can reward using more of it.

This unit adds three repair tools and asks the same question of each: **what will the utility do next?**

| Tool | Plain meaning |
| --- | --- |
| Revenue or price cap with productivity factor | A formula sets revenue or price for several years and demands some savings |
| Total-expenditure (**totex**) treatment | Building and buying services are paid for under the same rule |
| Performance incentive metric | A measured outcome earns a reward or a penalty |

> [!question] Entry Prediction  
> A commission fixes a utility's revenue formula for five years. The utility keeps whatever it saves. In year 2, managers find they can save money by trimming trees near power lines less often.
>
> Does the new rule discourage this or encourage it? Write down your answer and one reason.

> [!check]- Answer & Why  
> **It encourages it, unless something else stands in the way.** Revenue no longer depends on the trimming bill, so each dollar not spent is a dollar kept. The harm arrives later, when the trees have grown. The rule that rewards cutting waste cannot tell waste from necessary work.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a filing and a hot evening

Riverbend Power is an invented utility with illustrative numbers. Its filing says one neighborhood substation will be overloaded on hot evenings, when rooftop solar fades and homes switch on air conditioners.

| Hour beginning | 17:00 | 18:00 | 19:00 | 20:00 | 21:00 |
| --- | --- | --- | --- | --- | --- |
| Load (MW) | 49 | 53 | 56 | 54 | 49 |
| Safe limit (MW) | 50 | 50 | 50 | 50 | 50 |
| Excess (MWh in that hour) | 0 | 3 | 6 | 4 | 0 |

The fix must supply at least **6 MW** of power and **13 MWh** of energy.

- **Option A:** a $20 million substation upgrade, which enters the rate base.
- **Option B:** pay an outside firm $1.2 million a year for 20 years to run a battery that covers the excess. This is a non-wires alternative.

Assume both meet the need for all 20 years. The battery is not a pile of fuel. It has a power limit and an energy limit, and it must be recharged after use. At 85% round-trip efficiency, delivering 13 MWh takes about $13 / 0.85 = 15.3$ MWh of charging.

#### Representational: who gains what

Customers' money is discounted at 7% a year, equal to the allowed return. Riverbend's true cost of money is 6%.

|  | Option A: build | Option B: buy service |
| --- | --- | --- |
| Present cost to customers | $20.0M | $1.2M × 10.59 = $12.7M |
| Added to rate base today | $20M | $0 |
| Utility's first-year gain above its cost of money | 1% of $20M = $200,000 | $0 |

Customers prefer B by about $7.3 million. The utility prefers A.

#### Abstract: the invariant

Every reform in this unit changes a term in one line:

$$
\text{Utility gain} = \underbrace{R}_{\text{revenue the rule allows}} + \underbrace{P}_{\text{performance payment}} - \underbrace{C}_{\text{what it actually spends}}
$$

> **A reform does not switch incentives off. It moves them. Expect the utility to pursue whatever now raises $R$ or $P$, or lowers $C$, including routes the designer did not intend.**

Here $C$ includes the cost of the money the utility raises.

---

### First-Principles Mechanism & Misconceptions

#### Tool 1: a cap with a productivity factor

Under a **revenue cap**, a starting revenue is set once and then moves by formula:

$$
R_{\text{this year}} = R_{\text{last year}} \times (1 + I - X)
$$

- $I$ is inflation, the general rise in prices.
- $X$ is the **productivity factor**, the yearly efficiency gain the commission demands in advance.

A **price cap** applies the same formula to the price per kilowatt-hour instead of total revenue.

**Why it works:** revenue stops following the utility's own spending, so a saved dollar stays with the utility. This is regulatory lag, deliberately lengthened and written down.

**The crucial difference:** a price cap still pays more when sales rise. A revenue cap corrects later for over- or under-collection, so extra sales add no allowed revenue. That is revenue decoupling.

**Worked example.** Start at $500M, with $I = 3\%$ and $X = 1\%$. The multiplier is $1 + 0.03 - 0.01 = 1.02$. The starting $500M already covers costs and a normal return. Costs then grow only 1% a year.

| Year ($M) | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Allowed revenue | 510.00 | 520.20 | 530.60 | 541.22 | 552.04 |
| Actual cost | 505.00 | 510.05 | 515.15 | 520.30 | 525.51 |
| Extra gain | 5.00 | 10.15 | 15.45 | 20.92 | 26.53 |

The five-year extra gain is about **$78M**. At the next rate case (the "reset"), the commission can set the new starting revenue near the lower cost, passing savings to customers.

**What it can provoke:**

- **Quality cuts**, because savings show up now and damage shows up later.
- **Timing games.** A $1M yearly saving begun in year 1 is kept five times ($5M). Begun in year 5, it is kept once ($1M). The utility may wait until after the reset to start.
- **A high starting point.** Spending that is inflated in the year used to set revenue raises every later year.

#### When the delay bites: a short post-mortem

Suppose Riverbend, under a cap, stretches tree trimming from every 4 years to every 7.

```mermaid
flowchart LR
    A["Revenue cap"] --> B["Trimming stretched: 4 to 7 years"]
    B --> C["Savings kept now"]
    B -->|"delay: trees grow"| D["Less clearance under lines"]
    E["Hot evening: line heats and sags"] --> F["Line touches tree"]
    D --> F
    F --> G["Protection disconnects line"]
    G --> H["Customers lose power"]
```

The **trigger** is the line touching the tree. The stretched trimming cycle is a **contributing condition**. Lines contacting untrimmed trees were among the causes of the 2003 Northeast blackout. That fact shows the physical hazard, not that a cap caused that event.

#### Tool 2: total-expenditure (totex) treatment

Totex treatment adds building costs and service payments into one total. A share fixed in advance, say 70%, goes into the rate base whichever kind of spending it was. The rest is recovered in the year it is spent.

**Why it helps:** a dollar of battery service and a dollar of substation now each add 70 cents to rate base.

**What it leaves behind:** $20M of spending still puts more into rate base than $12.7M. Equal treatment removes the preference for a *type* of spending, not the reward for spending *more*.

So totex is usually paired with **sharing**. The commission sets a budget, and the utility keeps part of any underspend and bears part of any overspend. Britain's RIIO framework, in use since 2013, takes this general approach. For its electricity transmission owners, the second round set the utility's sharing fraction between 33% and 49%. [ofgem](https://www.ofgem.gov.uk/sites/default/files/docs/2018/07/riio-2_july_decision_document_final_300718.pdf)[ofgem](https://www.ofgem.gov.uk/sites/default/files/docs/2021/02/final_determinations_et_annex_revised.pdf)

**Worked example.** Riverbend's budget is $20M in present value, and it keeps 40% of any underspend.

1. Choosing B costs $12.7M, so the underspend is $20 - 12.7 = 7.3$.
2. The utility keeps $0.40 \times 7.3 = 2.9$, or $2.9M.
3. Customers get the other $4.4M.
4. By choosing B, the utility gives up some return on the larger rate base, under $1M in present value here.
5. Since $2.9M exceeds that loss, B now wins for the utility too.

**What it can provoke:** Riverbend files only Option A, gets a $20M budget, then "discovers" the battery and collects $2.9M. It may also postpone needed work and call the underspend efficiency.

#### Tool 3: a performance incentive metric

A **performance incentive metric** ties money to a measured result. It needs a definition, a target, a payment rate and usually a maximum.

**Worked example.** Riverbend earns $0.1M for each minute that average yearly outage time per customer falls below 100. It serves 90,000 city customers and 10,000 rural customers.

| Outage minutes | City (weight 0.9) | Rural (weight 0.1) | Weighted average | Reward |
| --- | --- | --- | --- | --- |
| Before | 60 | 400 | $54 + 40 = 94$ | $0.6M |
| After | 50 | 450 | $45 + 45 = 90$ | $1.0M |

The reward rises by $0.4M while rural customers lose **50 more minutes**. Moving repair crews to the city does exactly this.

#### Misconception: "Performance-based regulation removes perverse incentives"

**Predict.**

> [!question] Before reading on  
> A utility is paid bonuses for high customer-satisfaction scores and good employee-safety numbers. The utility itself collects much of that information. What could go wrong?

> [!check]- Answer & Why  
> The cheapest way to improve a score may be to **change the record instead of the service**: choose who gets surveyed, leave incidents unreported, or falsify entries. The payment follows the number, so the number itself becomes a target.

**Refute.** This has happened. A 2008 California ruling found that Southern California Edison's health and safety figures were false and misleading, as were its customer survey data, across seven years of bonus calculations. Regulators attached a $30 million fine on top of ordering refunds, for a penalty package of $146 million. [cpuc.ca.gov +2](https://docs.cpuc.ca.gov/PUBLISHED/AGENDA_DECISION/90952.htm)

**Repair.** Performance-based regulation can weaken a specific distortion. It creates new targets that need definitions, independent checks and revision. Ask of every metric:

1. Can the number improve while the service does not?
2. What valuable thing is left unmeasured?
3. Who records the data, and who verifies it?
4. Could bad luck or weather swamp the utility's own effort?

**Boundary conditions.** A cap depends on a sensible $X$: too low hands the utility easy gains, and too high can starve maintenance. A metric works poorly when the outcome is rare or slow to appear. If the allowed return matches the true cost of money, capital bias is weak to begin with.

#### Faded Example

> [!question] Step 1: apply a cap  
> Starting revenue is $200M, $I = 2\%$ and $X = 1.5\%$. Actual cost is $199M in year 1 and $198M in year 2. Find allowed revenue and extra gain for both years.

> [!check]- Answer & Why  
> The multiplier is $1 + 0.02 - 0.015 = 1.005$.  
> Year 1: $200 \times 1.005 = 201.0$, so the gain is $2.0M.  
> Year 2: $201.0 \times 1.005 = 202.0$, so the gain is $4.0M.  
> Revenue follows the formula, not the utility's costs, so lower cost widens the gap.

> [!question] Step 2: apply sharing  
> A totex budget is $30M and the sharing fraction is 40\%. What does the utility gain or bear if it spends $24M? If it spends $35M?

> [!check]- Answer & Why  
> Spending $24M: it keeps $0.40 \times 6 = 2.4$, or $2.4M.  
> Spending $35M: it bears $0.40 \times 5 = 2.0$, or $2.0M.  
> Sharing gives it a stake in cost in both directions. This step leaves out any return on rate base.

> [!question] Step 3: predict  
> Before the Step 2 budget is set, what would you expect the utility to tell the commission about likely costs?

> [!check]- Answer & Why  
> Expect a **high** forecast. A larger budget makes underspending easier without any real efficiency. The commission can check the forecast against independent engineering estimates or comparable utilities.

---

### Contrasting Cases

Start from the distortion, then choose the tool.

| Case | Distortion | Reform | Likely new behavior | Guard |
| --- | --- | --- | --- | --- |
| Every cost is reimbursed and costs drift upward | Weak reason to save | Revenue cap with $X$ | Quality cuts, timing games | Quality metric, maintenance audit |
| Utility rejects a cheaper battery service | Building beats buying | Totex with sharing | Padded budgets, deferred work | Budget scrutiny, delivery checks |
| Outage restoration is slow and nothing depends on it | Outcome not rewarded | Restoration-time metric | Early "restored" records, easy areas first | Meter data, worst-area measure |

**A metric that looks right and fails.** At noon, available solar is 900 MW but the grid can accept only 700 MW. Curtailment is $200 / 900 = 22\%$. The commission rewards a lower curtailment percentage.

The utility stalls new solar connections, so that only 700 MW is ever available. Reported curtailment drops to **0%**, yet customers receive no additional solar energy. Pairing the metric with clean energy actually delivered and connection waiting time would expose this.

**Non-example:** a commission cuts the allowed return from 9.8% to 9.2% and changes nothing else. This may weaken capital bias, but it adds no cap formula, no totex rule and no performance metric. It changes the **size** of a reward, not **what** is rewarded.

```mermaid
flowchart TD
    Q{"What is going wrong?"}
    Q -->|"costs drift up"| C["Cap with productivity factor"]
    Q -->|"building favored"| T["Totex with sharing"]
    Q -->|"outcome neglected"| P["Performance metric"]
    C --> C2["Watch: quality and timing"]
    T --> T2["Watch: forecasts and deferrals"]
    P --> P2["Watch: data and unmeasured harm"]
    C2 --> R["Verify, then revise at reset"]
    T2 --> R
    P2 --> R
```

---

### Exit Check (Unassisted Production)

> [!question] Exit 1: mechanism  
> Without looking back, explain why a cap encourages savings and why that same mechanism can endanger reliability.

> [!check]- Answer & Why  
> Allowed revenue is set by formula, so reducing spending raises the utility's gain. The formula does not distinguish removing waste from skipping necessary work. Because damage from skipped work is delayed, the utility may collect savings well before outages appear.

> [!question] Exit 2: discrimination  
> A utility sells an extra 100 GWh. The price is $150 per MWh and the added cost of serving it is $50 per MWh. Assume no cost is passed through separately. Compare the effect on profit under a price cap and a fully corrected revenue cap. Which one invites the utility to resist energy-saving programs?

> [!check]- Answer & Why  
> 100 GWh is 100,000 MWh.  
> **Price cap:** $100{,}000 \times (150 - 50) =$ **$10M more profit**.  
> **Revenue cap:** the extra collection is returned later, while the added cost of $100{,}000 \times 50 =$ $5M remains, so profit falls by **$5M**.  
> The price cap invites resistance to energy saving because lost sales mean lost profit. The revenue cap removes that motive, though it may give a reason to discourage new useful uses of electricity.

> [!question] Exit 3: novel proposal  
> A grid has midday solar curtailment and tight supply at 19:00. A commission proposes a bonus for signing new power contracts with the lowest average levelized cost per MWh. Predict the behavior, name what the metric misses and propose a better measure.

> [!check]- Answer & Why  
> Expect the utility to favor whatever is cheapest per MWh on its own, possibly more midday solar that will often be curtailed. Levelized cost does not by itself capture **when** energy arrives, its value in tight hours, or firming and network costs. A contract price can look cheap while the system still lacks evening supply.
>
> A better design measures total system cost, subject to an evening adequacy requirement. Total system cost rests on modeled estimates, so its assumptions need independent review.

> [!question] Exit 4: storage claim  
> A utility will earn a bonus for each MWh of battery capacity installed. It says, "Stored electricity is like a fuel reserve, so more capacity guarantees reliability." Evaluate the claim and predict one unwanted behavior.

> [!check]- Answer & Why  
> The claim fails. A battery helps only if it is charged, has enough **power** (MW) for the peak and enough **energy** (MWh) for the duration. It loses energy in each cycle, and a multi-day shortage can exhaust it with no surplus to recharge it.
>
> The metric rewards installation, so the utility may build batteries that are poorly located, seldom charged when needed or larger than useful. Better: reward verified delivery during tight hours, and check for new gaming such as holding charge only for hours that are scored.

> [!question] Exit 5: spiral link  
> A commission says, "We adopted a five-year cap, so capital bias and regulatory lag no longer matter." Respond.

> [!check]- Answer & Why  
> **Lag now matters more by design**: it is the source of the efficiency reward. **Capital bias can return** at the reset if new equipment is added to rate base at a return above the cost of money. It can also operate during the period if capital spending gets separate recovery outside the cap. The utility may then classify work as capital to escape the capped budget. Check the reset rule and every item excluded from the formula.

---

### Retention Anchors

**Primitives**

- **Cap with productivity factor:** next revenue or price = last × $(1 + I - X)$.
- **Totex treatment:** building and service spending share one recovery rule.
- **Performance incentive metric:** measured result, target, payment rate, limit and verification.

**Causal edges**

- Revenue separated from own cost → saving raises gain → waste **or needed work** may be cut.
- Fixed reset date → early savings are kept longer → timing games.
- Same rate-base share for all spending → weaker build-over-buy preference.
- Budget sharing → underspending pays → forecast padding and deferral become attractive.
- Money on a measure → effort follows the measure → unmeasured harm and data gaming.

**Refuted misconceptions**

- Rate-of-return regulation does not automatically reward capital efficiency.
- Performance-based regulation does not remove perverse incentives.
- Levelized cost alone does not give full system cost.
- A battery is not a fuel reserve: power, duration, losses and recharging all bind.

**One habit:** name the distortion, pick the tool, then ask, **"What is now the easiest way to get paid?"**
