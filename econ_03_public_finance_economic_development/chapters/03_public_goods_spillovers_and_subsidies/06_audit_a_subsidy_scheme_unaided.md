## Audit a Subsidy Scheme, Unaided

### Advance Organizer

**Goal:** given a subsidy you have never seen, decide whether to adopt, redesign or reject it, and say what evidence would change your mind.

**Use this when** a government pays, per unit or in total, to get more of something.

**Refreshers**

- **Clubs and Commons:** whether people can be shut out, and whether one person's use reduces another's, tells you what a market may undersupply or overuse.
- **Spillovers and Corrective Prices:** when an activity benefits bystanders, the market tends to produce too little, and a per-unit subsidy is one fix.
- **Did the Subsidy Buy Anything New?:** only activity that would *not* have happened anyway counts as additional.
- **Why Double the Rate Is More Than Double the Harm:** raising an already high tax rate destroys disproportionately more worthwhile activity.

> [!question] Entry Prediction  
> A city offers $1,000 for each home solar system. Each system gives neighbours $900 of cleaner-air benefit over its life, valued in today's money. Yearly sales rise from 10,000 to 12,000.
>
> The benefit to bystanders is real. Does the scheme make society better off?

> [!check]- Answer & Why  
> **Not as designed. It loses about $2.08 million per year of sales.**
>
> Only 2,000 systems create a *new* $900 benefit, but the city pays on all 12,000. Raising that money through taxes also does damage beyond the money collected. A real benefit is a reason to *examine* a subsidy, not proof that it works. The worked example below shows the arithmetic.

### Conceptual Why + Worked Example

#### Why a tax-funded dollar can cost more than a dollar

To hand someone $1, the government must raise it. The tax changes behaviour: some work, hiring or trade that was worth doing no longer happens. Suppose that lost value is 20 cents. Then:

- $1 **moves** from taxpayers to recipients. This is a transfer, not destroyed value.
- $0.20 is **destroyed**. Nobody receives it.

The total burden of raising $1 is $1.20. This multiplier is the **marginal cost of public funds**, written $m$. "Marginal" means the cost of raising one *more* dollar.

<!-- tapestry-visual:start id=ch03.it06.v1 -->
![A leaking bucket carried from taxpayers to recipients, arriving with less water than taxpayers gave up.](Attachments/ch03_it06_v1.jpg)
*The water that arrives is a transfer; the puddle is value destroyed.*
<!-- tapestry-visual:end id=ch03.it06.v1 -->

In the picture, water arriving is the transfer and the puddle is the extra loss. The analogy breaks in one place: no cash actually spills. The "leak" is work and trades that never happen. The leak also tends to grow as tax rates rise.

The size of $m$ is uncertain. Norway's cost–benefit practice has multiplied tax-financed costs by 1.2, while one Statistics Norway model study estimated about 1.05 for income or value-added taxes and about 1.2 for corporate and capital income taxes. Always test whether your verdict survives a different value. [ssb](https://www.ssb.no/en/nasjonalregnskap-og-konjunkturer/artikler-og-publikasjoner/samfunnsokonomiske-kostnader-av-a-kreve-inn-skatteinntekter)

#### Why finding a market failure is not enough

**Government failure** occurs when the government's own action leads to a poor result, possibly worse than doing nothing. Common causes are missing information, badly set rewards, weak checking and officials' own aims.

Northern Ireland's Renewable Heat Incentive aimed to replace fossil-fuel heating with greener fuel such as wood pellets. Cutting pollution is a sound aim. However, design flaws let users of medium-sized biomass boilers claim more in support than the fuel they burned cost. Fuel cost 4.39p per kilowatt-hour, leaving a profit of roughly 1.5p to 2p on each one, under a rate guaranteed for 20 years. The scheme therefore rewarded participants for producing excess heat. [www.niauditoffice.gov.uk +2](https://www.niauditoffice.gov.uk/node/873)

The lesson is to compare an **imperfect market** with the **imperfect government action actually proposed**, not with a flawless one.

#### The six-step audit

```mermaid
flowchart TD
    A["1. Name the failure"] -->|"None found"| T["No efficiency case: judge it as a transfer"]
    A -->|"Spillover or public good"| B["2. Count what is new"]
    B --> C["3. Trace who pays and who keeps"]
    C --> D["4. Weigh, including cost of public funds"]
    D -->|"Net loss"| X["Reject or redesign"]
    D -->|"Net gain"| E["5. Stress-test the government"]
    E -->|"Easy to game or cannot measure"| X
    E -->|"Holds up"| F["6. Rule, and state what would overturn it"]
    X -->|"New design"| B
```

#### The weighing formula

For a per-unit subsidy in an otherwise competitive market, with straight-line supply and demand:

$$
\text{Net gain} = E\,\Delta Q \;-\; \tfrac{1}{2}\,s\,\Delta Q \;-\; (m-1)\,G \;-\; m\,A
$$

| Term | Meaning | Why it is there |
| --- | --- | --- |
| $E\,\Delta Q$ | Outside benefit per unit × extra units | Only new units create new spillovers |
| $\tfrac{1}{2}\,s\,\Delta Q$ | Half the subsidy per unit × extra units | Extra units cost more to make than buyers value them; the gap runs from 0 to $s$ |
| $(m-1)\,G$ | Extra loss on total subsidy spending $G$ | Applies to **every** dollar, including payments for old activity |
| $m\,A$ | Running cost $A$, raised by tax | Staff time and checking use real resources |

The subsidy money itself is not subtracted, because it moves from one group to another. Only the leak is lost.

#### Worked example: the solar rebate

**Facts:** without the rebate, 10,000 systems sell at $4,000. With a $1,000 rebate, sellers raise the price to $4,300, buyers pay $3,300 after the rebate, and 12,000 sell. $E$ = $900, $A$ = $400,000, $m$ = 1.2. A payroll tax billed to employers funds it.

**Step 1: Name the failure.** Cleaner air benefits people who did not buy the system. This is an external benefit. *Without one, the efficiency case would already be gone.*

**Step 2: Count what is new.** $\Delta Q = 12{,}000 - 10{,}000 = 2{,}000$. Only 1 system in 6 is additional. Spending is $G = 1{,}000 \times 12{,}000$, or $12 million. Including running cost, the treasury spends $6,200 per additional system. *This measures budget effectiveness, not yet social gain.*

**Step 3: Trace who pays and who keeps.**

- Buyers' price falls by $700, so buyers keep 70% of the rebate.
- Sellers' price rises by $300, so sellers keep 30%.
- Employers receive the tax bill, but much of a payroll tax is commonly passed to workers through lower wages.

*The name on the rebate form or tax bill does not settle who gains or pays.* About $10 million of the $12 million goes to purchases that would have happened anyway.

**Step 4: Weigh.**

| Item | Calculation | Value |
| --- | --- | --- |
| Outside benefit | 900 × 2,000 | +$1,800,000 |
| Lost-trade triangle | ½ × 1,000 × 2,000 | −$1,000,000 |
| Funding loss | 0.2 × 12,000,000 | −$2,400,000 |
| Running cost | 1.2 × 400,000 | −$480,000 |
| **Net gain** |  | **−$2,080,000** |

*If you wrongly set $m = 1$, the result is +$400,000. Ignoring the funding leak reverses the verdict.* At $m = 1.05$, it is still negative (−$220,000).

**Step 5: Stress-test the government.** Can it verify installations? Can sellers raise prices further? Is total spending capped? Is there a date to review the rate? *A scheme that passed Step 4 could still fail here.*

**Step 6: Rule.** **Reject as designed.** Consider limiting the rebate to households unlikely to buy without it, then audit again, including the cost of identifying them. A much larger outside benefit or far more additional sales could overturn the verdict.

**Link back to corrective prices:** if funding caused no extra loss ($m = 1$), the best rate here would equal $E$, or $900. With $m = 1.2$ and so many existing buyers, no rate of this across-the-board rebate produces a net gain.

### Faded Example

A health ministry offers $10 off each flu vaccine dose. Without it, 100,000 doses sell at $30. With it, the seller's price is $32, the buyer pays $22 and 160,000 doses sell. Each extra dose protects others by $25. Running cost is $100,000 and $m = 1.2$.

**Step 1 (done):** vaccination protects other people, so there is an external benefit.

> [!question] Complete Steps 2 to 6  
> 2. Extra doses = ____; total subsidy spending = ____; treasury cost per extra dose = ____  
> 3. Buyers keep ____%; sellers keep ____%  
> 4. Net gain = ____ − ____ − ____ − ____ = ____  
> 5. Name one way the government could fail here.  
> 6. Verdict = ____, because ____

> [!check]- Answer & Why  
> **Step 2:** 60,000 extra doses; $1,600,000 subsidy spending; $1,700,000 ÷ 60,000 ≈ $28.33 per extra dose.
>
> **Step 3:** buyers keep 80% (price falls $8); sellers keep 20\% (price rises $2).
>
> **Step 4:** $1,500,000 − $300,000 − $320,000 − $120,000 = **+$760,000**.
>
> **Step 5:** for example, clinics claim for doses never given, or the ministry overestimates how many are additional.
>
> **Step 6:** **adopt, with checks on claims**, because the gain survives the triangle, funding loss and running cost.
>
> **Why this matters:** treasury cost per extra dose ($28.33) exceeds the outside benefit ($25), yet the scheme passes. Much of the spending is a transfer, and new buyers also gain some value from their doses. Do not treat every dollar spent as a dollar destroyed.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Extra units are unknown | The result depends on a guess | Compare with similar unsubsidised places; give a range |
| Curved demand or supply | The half-$s$ triangle is only approximate | Treat a result near zero as undecided |
| Public good with no market sales | There is no $\Delta Q$ price formula | Compare everyone's total willingness to pay with $m \times$ total cost |
| Money comes from cutting another programme | The tax multiplier may not be the right cost | Count the value lost from the cut programme |
| Funding tax also reduces a harm | The usual leak may be smaller, or $m$ may fall below 1 | Count the tax's own benefit once |
| Recipients are foreign firms | Their gain may not count in a national audit | Count money leaving the country as a cost |
| The aim is helping poorer households | A total sum ignores who receives the gain | Report fairness separately and state the trade-off |
| Very large scheme | $m$ may rise as taxes rise | Test higher values |
| People adapt to the rules | Early figures stop being reliable | Check whether payment can exceed the cost of claiming it |

A positive sum also does not show that this is the **best** option. Compare it with a corrective tax, a direct rule, a narrower subsidy and doing nothing.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A government offers $200 per e-bike "to help commuters." Without it, 20,000 bikes sell at $1,000. With it, sellers charge $1,150, buyers pay $950 and 21,000 sell. Each extra bike creates $150 of outside benefit. Running cost is $200,000 and $m = 1.2$.
>
> Run the audit. Give a verdict and state one finding that could overturn it.

> [!check]- Answer & Why
>
> 1. **Failure:** an outside benefit is claimed, such as less pollution or congestion.
> 2. **New:** 1,000 bikes, under 5% of subsidised sales. Spending is $4.2 million.
> 3. **Capture:** sellers keep $150 of each $200 (75%), despite the "commuter" label. The funding source is not given, so its burden cannot yet be assigned.
> 4. **Weigh:** $150,000 − $100,000 − $840,000 − $240,000 = **−$1,030,000**.
> 5. **Government:** check false claims and further price increases. These would worsen an already weak case.
> 6. **Rule:** **reject as designed.**
>
> **What could overturn it:** with other figures unchanged, outside benefit would need to reach $1,180 per extra bike to break even. Evidence of far more additional sales would also require a new calculation.

> [!question] Transfer: a new kind of case  
> A province pays firms $120 for each tonne of plastic they *report* shredding. Collecting and shredding real waste costs $110. A firm can instead buy unused low-grade plastic for $90 and shred it for $10. Shredded plastic has no resale value, and reducing waste has a real outside benefit.
>
> Does lowering the payment solve the problem?

> [!check]- Answer & Why  
> **No.** At $120, real recycling earns $10 per tonne, while faking it earns $20. Real recycling requires a payment of at least $110, but faking already pays above $100. Every rate high enough to support real recycling also rewards faking.
>
> **Redesign:** pay only for waste whose source is verified, for example through checked collection records and audits. Include the checking cost in $A$, then repeat the weighing step. This is government failure through weak information and rewards, even though the market failure is real.

### Retention Anchors

**Six words:** Name, Count, Trace, Weigh, Stress, Rule.

**Decision triggers**

- "There is a spillover": ask how many units are **new**.
- "This helps buyers": ask what happened to the **seller's price**.
- "The programme costs $1": ask what raising that dollar **really costs**.
- "Paid per reported unit": ask how someone could **collect without delivering**.

**Invariants**

- A transfer is not destroyed value, but raising it can destroy value.
- Payments for old activity buy no new spillover, yet still carry the funding loss.
- The legal payer or recipient need not be the economic one.

**Error traps**

- "Market failure found, therefore intervene."
- "$1 of tax-funded spending costs the economy exactly $1."
- Subtracting the whole subsidy as destroyed value while ignoring recipients' gains.
- Giving a verdict without saying what evidence would reverse it.

**Next Steps:** audit one new scheme from memory using the six words. The next unit moves from whether a scheme deserves funding to how budgets actually get made.
