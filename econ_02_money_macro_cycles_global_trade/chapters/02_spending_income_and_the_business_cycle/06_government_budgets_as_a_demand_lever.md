## Government Budgets as a Demand Lever

### Advance Organizer

**Where this fits:** You can trace how one change in spending ripples through the economy (the multiplier) and draw it as a shift in aggregate demand. This unit adds a major source of those shifts: the government's budget.

**The problem it solves:** A headline says "Deficit soars!" You need to know whether the government *decided* something or the economy *did* it, and whether the budget is pushing total demand up or dragging it down.

**Quick refreshers:**

- **Multiplier and paradox of thrift:** One person's spending is another's income, so a change in spending can add up to a larger change in total output, and everyone trying to save more can shrink total income.
- **Tubs and taps:** A flow (water through a tap, per year) changes a stock (water in the tub), so a yearly deficit is a flow that adds to the stock of government debt.

> [!question] Entry Prediction  
> The US government's budget year is called its *fiscal year*. Between fiscal 2007 and 2009, a period with a deep recession and a large new stimulus law, the federal deficit went from $161 billion to $1,413 billion.  
> [cbo](https://www.cbo.gov/sites/default/files/113th-congress-2013-2014/reports/43977_AutomaticStablilizers_one-column.pdf)  
> How much of that increase would have happened **with no new decision at all**?  
> (a) Almost none  
> (b) A substantial minority, roughly a quarter to a third  
> (c) All of it

> [!check]- Answer & Why  
> **(b).** The Congressional Budget Office (CBO), which analyzes the budget for the US Congress, estimated the part due to the economy's ups and downs. In 2007 that part *shrank* the deficit by $22 billion. In 2009 it *added* $350 billion. The swing is $22 + 350 = 372$ billion dollars, about 30% of the increase of 1,252 billion.  
> [cbo](https://www.cbo.gov/sites/default/files/113th-congress-2013-2014/reports/43977_AutomaticStablilizers_one-column.pdf)  
> The other 70% or so includes deliberate measures, but not only those. Other items, such as the cost of rescuing financial firms, sit there too. A wider deficit is a mixture, and you have to separate it.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: An island in recession, with no new law

A **budget deficit** is the amount by which government spending exceeds government revenue (mostly taxes) over a period. A **budget surplus** is the reverse.

The island of Sela has these rules already written into law:

- Tax revenue is 20% of GDP.
- The government **purchases** 170 of goods and services (roads, teachers' work).
- It pays 40 in unemployment and income support when GDP is at its potential of 1,000. These payments rise by 6 for every 50 that GDP falls below potential.

Payments like these, where the government gets no good or service in return, are called **transfers**. They are not part of government purchases in $C + I + G$. They affect demand when recipients spend them.

Now private spending slumps and GDP falls to 950.

|  | Normal year | Recession, no new law | Why it moved |
| --- | --- | --- | --- |
| GDP | 1,000 | 950 | Private spending fell |
| Revenue (20% of GDP) | 200 | 190 | Less income to tax |
| Purchases | 170 | 170 | Nobody changed them |
| Transfers | 40 | 46 | More people qualify |
| Total spending | 210 | 216 | $170 + 46$ |
| **Deficit** | **10** | **26** | $216 - 190$ |

The deficit more than doubled and **no one voted for anything**.

Look at what this did for households and firms. Their income before tax fell by 50. They also paid 10 less tax and received 6 more in transfers, so their income *after tax and transfers* fell by only 34. They therefore cut spending by less than they otherwise would.

This is an **automatic stabilizer**: a tax or payment that changes with the economy under existing rules and so softens the swing in demand.

#### Step 2: Now the government acts

A deliberate change to tax or spending rules is called **discretionary** (someone used their discretion):

- **Discretionary stimulus:** spend more or tax less, which raises demand.
- **Austerity:** spend less or tax more, usually to shrink a deficit, which lowers demand.

Sela considers changing purchases by 10 either way. For this example, *assume* that each 1 of purchases changes GDP by 1.5 in total, after all the ripple effects.

|  | No new law | Stimulus (+10) | Austerity (−10) |
| --- | --- | --- | --- |
| Purchases | 170 | 180 | 160 |
| GDP | 950 | 965 | 935 |
| Revenue | 190 | 193 | 187 |
| Transfers | 46 | 44.2 | 47.8 |
| **Deficit** | **26** | **31.2** | **20.8** |

Read the last row carefully:

- **Stimulus** of 10 widened the deficit by only 5.2, because higher GDP brought in more tax and reduced transfers.
- **Austerity** of 10 narrowed it by only 5.2, because lower GDP did the opposite.
- **Even after cutting**, the deficit (20.8) is about double the normal year's (10).

#### Step 3: Split the change into two parts

Use this two-step recipe, always comparing with the normal year:

1. **Cycle part:** Apply the *old* rules to the *new* GDP. How much did the deficit change?
2. **Choice part:** Compare the actual deficit with that figure.

|  | Total change from 10 | Cycle part | Choice part |
| --- | --- | --- | --- |
| No new law | +16 | +16 | 0 |
| Stimulus | +21.2 | +11.2 | +10 |
| Austerity | +10.8 | +20.8 | −10 |

In the austerity column, the government chose to cut by 10, yet the deficit still rose by 10.8, because the slump added 20.8.

#### The picture

```mermaid
flowchart TD
    S["Private spending falls"] --> Y["GDP drops below potential"]
    Y --> R["Tax revenue falls"]
    Y --> T["Transfers rise"]
    R --> D["Deficit widens: cycle part"]
    T --> D
    R --> H["After-tax income falls by less"]
    T --> H
    H -->|"cushions the drop"| Y
    L["New law: stimulus or austerity"] --> C["Deficit changes: choice part"]
    L --> A["Total demand pushed up or down"]
    A --> Y
```

#### The invariant rule

$$
\text{Deficit} = \text{Spending} - \text{Revenue}
$$

$$
\Delta\text{Deficit} = \Delta_{\text{cycle}} + \Delta_{\text{choice}} + \Delta_{\text{other}}
$$

Here $\Delta$ means "change in". "Other" covers things like one-off costs or a change in the interest the government pays on its debt. The island has none.

| Part | When it widens the deficit | When it narrows the deficit |
| --- | --- | --- |
| Cycle (automatic) | Slump: cushions the fall in demand | Boom: restrains the rise in demand |
| Choice (discretionary) | Stimulus: pushes demand up | Austerity: drags demand down |

> [!question] Faded Example: your turn  
> Another economy has potential GDP of 1,000. In a normal year, revenue is 250 (25% of GDP), purchases are 220 and transfers are 50, so the deficit is 20.
>
> A boom lifts GDP to 1,040. Transfers fall to 46. The government also passes a tax cut worth 18. GDP of 1,040 already includes all effects.
>
> 1. What would the deficit be under the old rules?
> 2. Find the cycle part and the choice part.
> 3. Is each part pushing demand up or holding it back?

> [!check]- Answer & Why
>
> 1. Revenue would be $0.25 \times 1040 = 260$. Spending would be $220 + 46 = 266$. The deficit would be **6**.
> 2. Cycle part: $6 - 20 = -14$. The actual deficit is $266 - (260 - 18) = 24$, so the choice part is $24 - 6 = +18$.
> 3. The automatic part is **restraining** demand, since people pay more tax and receive fewer transfers. The tax cut is **stimulus** added during a boom.
>
> The deficit only moved from 20 to 24. That small change hides a deliberate push of 18, largely offset in the accounts by the boom.

---

### First-Principles Mechanism & Misconceptions

#### Why the budget moves demand

- **Purchases** are spending on output, so they add to demand directly.
- **Transfers and tax cuts** raise after-tax income, and demand rises only when people spend some of it.

Suppose the marginal propensity to consume is 0.8. An extra 10 of purchases adds 10 in the first round. An extra 10 of transfers adds only $0.8 \times 10 = 8$, because 2 is saved. In this simple model, a unit of purchases therefore pushes harder than a unit of tax cut or transfer.

#### Seeing it on the demand and supply diagram

Earlier you drew episodes as shifts of aggregate demand (AD) against short-run aggregate supply (SRAS). The budget changes how far AD ends up shifting.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 345" width="100%" role="img" aria-label="Aggregate demand shifts with stabilizers and stimulus (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>Aggregate demand shifts with stabilizers and stimulus (svg_diagram)</title>  
<line x1="60" y1="300" x2="500" y2="300" stroke="#888" stroke-width="1.5" />  
<line x1="60" y1="300" x2="60" y2="30" stroke="#888" stroke-width="1.5" />  
<line x1="90" y1="270" x2="450" y2="90" stroke="`#d97706`" stroke-width="2.5" />  
<text x="452" y="88" fill="`#d97706`">SRAS</text>  
<line x1="250" y1="73" x2="430" y2="217" stroke="`#2563eb`" stroke-width="2.5" />  
<text x="434" y="222" fill="`#2563eb`">AD normal</text>  
<line x1="200" y1="98" x2="380" y2="242" stroke="`#059669`" stroke-width="2.5" />  
<text x="384" y="248" fill="`#059669`">+ stimulus</text>  
<line x1="160" y1="118" x2="340" y2="262" stroke="`#7c3aed`" stroke-width="2" stroke-dasharray="8,4" />  
<text x="344" y="270" fill="`#7c3aed`">with stabilizers</text>  
<line x1="110" y1="143" x2="290" y2="287" stroke="`#dc2626`" stroke-width="2" stroke-dasharray="3,4" />  
<text x="294" y="292" fill="`#dc2626`">no stabilizers</text>  
<circle cx="340" cy="145" r="4" fill="`#2563eb`" />  
<circle cx="290" cy="170" r="4" fill="`#059669`" />  
<circle cx="250" cy="190" r="4" fill="`#7c3aed`" />  
<circle cx="200" cy="215" r="4" fill="`#dc2626`" />  
<line x1="340" y1="145" x2="340" y2="300" stroke="#888" stroke-dasharray="4,4" />  
<text x="340" y="316" text-anchor="middle" fill="#888">potential output</text>  
<text x="500" y="336" text-anchor="end" fill="#888">Real GDP</text>  
<text x="35" y="165" text-anchor="middle" transform="rotate(-90 35 165)" fill="#888">Price level</text>  
</svg>

*(svg_diagram) Positions are schematic. Read right to left: the slump without stabilizers is deepest, stabilizers soften it, and stimulus recovers more of the gap.*

#### Misconception 1: the wider deficit

> [!question] Predict  
> "The deficit widened during the recession, so the government must have chosen to spend more." Does the conclusion follow?

> [!check]- Answer & Why  
> **Refute:** No. Sela's deficit went from 10 to 26 with no new law. It was still wider than normal after a spending *cut*.
>
> **Repair:** Ask, "What would the deficit have been under the old rules?" Only the gap between that figure and the actual deficit, after setting aside "other" items, is evidence of choice.

#### Misconception 2: one economy, one direction

> [!question] Predict  
> A central bank has just raised its policy interest rate to restrain spending. Must the government's budget be restraining spending too?

> [!check]- Answer & Why  
> **Refute:** No. In September 2022 the Bank of England lifted its policy rate by half a percentage point, to 2.25%, while prices were rising fast. The next day the UK government unveiled tax cuts of about £45 billion, financed by borrowing. One lever leaned against demand and the other toward it. Parts of the package were soon reversed.  
> [bankofengland](https://www.bankofengland.co.uk/monetary-policy-summary-and-minutes/2022/september-2022?sf170719938=1)[aa](https://aa.com.tr/en/europe/uk-announces-49b-in-tax-cuts-sending-pound-crashing/2693488)  
> **Repair:** The government sets the budget and the central bank sets its policy rate. Judge each separately, then compare their likely strengths.

#### A car with two sets of pedals

<!-- tapestry-visual:start id=ch02.it06.v1 -->
![A cutaway car hitting a bump, with shock absorbers compressing and two people operating separate pedals in opposite ways.](Attachments/ch02_it06_v1.jpg)
*Shock absorbers work without a decision; each set of pedals is someone's choice.*
<!-- tapestry-visual:end id=ch02.it06.v1 -->

The bump is a demand shock, the shock absorbers are automatic stabilizers, and the two sets of pedals are the government and the central bank. **Where the analogy breaks:** pedals act almost at once with a predictable force. Budget and interest-rate changes work with delays and uncertain strength. Stabilizers also change the amount of spending itself, not just how rough the ride feels.

#### Boundary conditions

- **Cushion, not cure.** Stabilizers respond to a fall in income and replace only part of it (16 of the 50 on Sela).
- **The level is not the new push.** A deficit that stays large because of the same old rules adds no *new* stimulus compared with last year.
- **The split is an estimate.** It depends on judging potential output, which nobody observes directly.
- **The 1.5 is not a law of nature.** Saving, taxes, imports and the central bank's response all affect the real multiplier. IMF research on Europe in the early 2010s found that forecasters had generally assumed multipliers that were too small.
- **A government is not just a big household.** One family cutting its spending barely affects its own pay. A government cutting spending can shrink the national income it taxes. This does not mean it can borrow without limit.
- **Push or drag is not good or bad.** Stimulus supports demand but adds more to debt. Austerity slows the build-up of debt but costs demand in the near term.

---

### Contrasting Cases

| Case | What changed in the budget | Budget's effect on demand | Central bank |
| --- | --- | --- | --- |
| **US, 2009** | Stabilizers widened the deficit; a new law added tax cuts and spending | Cushion plus stimulus | Policy rate near zero: **same direction** |
| **UK, 2022** | Tax cuts announced | Stimulus | Raising its rate: **opposite** |
| **UK, 2010** | Spending cuts and tax rises announced | Austerity | Policy rate held at 0.5%, supporting demand: **opposite** |

**Look-alikes to separate:**

| Event | Looks like | Actually is | Why |
| --- | --- | --- | --- |
| Unemployment payments rise because more people lose jobs | New government generosity | **Automatic stabilizer** | Same rules, more people qualify |
| Lawmakers vote to pay benefits for extra months | Automatic stabilizer | **Discretionary stimulus** | The rule itself changed |
| Deficit shrinks as a boom lifts tax receipts | Austerity | **Automatic stabilizer** | Nobody chose to cut or raise anything |

The test is never the name of the program or the direction of the deficit. It is **whether the rule changed**.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain why a recession widens a deficit with no new law, and why this cushions demand.

> [!check]- Answer & Why  
> Lower incomes mean lower tax revenue, and more people qualify for transfers. Both widen the deficit. The same two changes leave households and firms with a smaller fall in after-tax income, so their spending falls by less. The wider deficit and the cushion are two sides of one set of payments.

> [!question] 2. Discrimination  
> Classify each as automatic or discretionary, and say whether it supports or restrains demand.
>
> - (a) Company tax receipts collapse as profits fall.
> - (b) Parliament votes a one-time cash payment to every household.
> - (c) Income tax receipts surge during a boom.
> - (d) The government raises sales tax during a slump to reduce its deficit.

> [!check]- Answer & Why
>
> - (a) **Automatic, supports.** Firms keep money they would have paid in tax under higher profits.
> - (b) **Discretionary, supports.** It needed a new decision, and it raises after-tax income.
> - (c) **Automatic, restrains.** Existing tax rules take more out as incomes rise.
> - (d) **Discretionary, restrains.** This is austerity. The deficit may still widen if the slump deepens enough.

> [!question] 3. Novel transfer  
> In Kestria's recession, the deficit rises from 3% to 6% of GDP. Analysts estimate it would have reached 8% under the old rules, and there are no "other" items. Meanwhile the central bank cuts its policy rate. A commentator says, "Both are stimulating. Look at that deficit." Evaluate the claim.

> [!check]- Answer & Why  
> Cycle part: $8 - 3 = +5$ percentage points. Choice part: $6 - 8 = -2$ percentage points. The government is pursuing **austerity**, even though the deficit doubled.
>
> So the claim is wrong about the budget. The stabilizers are still cushioning, but the new decisions drag demand down. The central bank's cut pushes the other way. You cannot tell which is stronger without estimates of their sizes.

> [!question] 4. Spiral link: draw the episode  
> Start from AD and SRAS. Private spending slumps, stabilizers operate, and then the government adopts austerity. What happens to AD at each stage, and to output and the price level? Then use the paradox of thrift to explain why the deficit may fall by less than the size of the cut.

> [!check]- Answer & Why  
> The slump shifts AD left. Stabilizers make that shift *smaller* than it would have been. Austerity then shifts AD further left. Along an upward-sloping SRAS, both output and the price level end up lower than without the cut.
>
> As with the paradox of thrift, one party's reduced spending is others' reduced income. Lower income means less tax revenue and more transfers, which claw back part of the saving.

---

### Retention Anchors

**Primitives**

- **Deficit:** spending minus revenue over a period (a flow that adds to debt).
- **Automatic stabilizer:** same rules, different economy.
- **Discretionary stimulus or austerity:** different rules.

**Causal edges**

- GDP falls → revenue falls and transfers rise → deficit widens and demand is cushioned.
- Stimulus → AD shifts right. Austerity → AD shifts left.
- Budget change → GDP changes → revenue and transfers change → the final deficit moves by a different amount from the initial measure.

**Refuted**

- ✗ "A wider deficit proves a choice to spend more." → ✓ First remove the cycle part.
- ✗ "The budget and the central bank push the same way." → ✓ Check each lever separately.
