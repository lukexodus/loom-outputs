## Spillovers and Corrective Prices

### Advance Organizer

**Where this fits.** In *The Flood Wall Nobody Wants to Fund* (ch03.it01), a wall protected people whether or not they paid, so each person had a reason to wait for someone else to fund it.

This unit covers a wider family of cases. Something is bought and sold normally, but part of its cost or benefit lands on **someone outside the decision**. That leftover part is a **spillover**.

**The problem it solves.** A buyer compares *their own* benefit with *their own* cost. If other people are also affected, the market can produce too much of one thing and too little of another. You will learn to spot the spillover, put a number on it, and judge a tax or subsidy meant to fix it.

> [!question] Entry Prediction  
> A town has a crowded bridge. Cars crossing in the morning delay bus riders. The town charges each car ₱30, and some drivers stop crossing.
>
> Compared with no charge, is the town as a whole (drivers, bus riders, and government together) **better off, worse off, or unchanged**? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **It can be better off**, if the trips that stop were worth less to their drivers than what they cost everyone, and the charge is about the right size. The money paid only changes hands. The gain comes from *which trips no longer happen*. The numbers below show when this holds and when it fails.

### Intuition to Formalism (Concreteness Fading)

#### A real city first

Stockholm charged cars for crossing into its centre, first as a trial in 2006. The goal was to cut traffic across the boundary by 10–15%. Traffic fell 21% during the trial and was still down 20% five years later. [progress](https://www.progress.org/wiki/eliasson-stockholm-trial-2006/)[thecityfix](https://thecityfix.com/blog/toward-car-free-cities-stockholm-shows-the-sometimes-bumpy-road-to-congestion-charges/)

New York began a similar charge in January 2025. Its state government reports 27 million fewer vehicles entering the zone in the first year, an 11% drop. [governor.ny.gov](https://www.governor.ny.gov/news/less-traffic-better-transit-its-first-anniversary-governor-hochul-celebrates-transformational)

These results show that **a price changes how many trips happen**. They do not by themselves show that the price was the *right size*. For that we need to count value.

#### A small bridge with made-up numbers

Six drivers, A to F, might cross. Each has a different **willingness to pay** for the trip.

- The driver's own cost (fuel and time) is **₱40**.
- Each car also causes **₱30** of delay to bus riders, who have no say in the trip.

That ₱30 is an **external cost**: a cost that falls on people outside the decision, with nobody paying them for it.

The **full cost** of a trip is therefore ₱40 + ₱30 = **₱70**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" style="max-width:100%;height:auto">  
<title>Bridge trips: value against own cost and full cost (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" font-size="14" fill="currentColor">Value of each trip vs. its cost (svg_diagram)</text>  
<g fill="`#6b8fb5`" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.4">  
<rect x="78" y="50" width="74" height="260" />  
<rect x="168" y="76" width="74" height="234" />  
<rect x="258" y="102" width="74" height="208" />  
<rect x="348" y="141" width="74" height="169" />  
<rect x="438" y="167" width="74" height="143" />  
<rect x="528" y="193" width="74" height="117" />  
</g>  
<g fill="`#2e9e5b`" fill-opacity="0.55">  
<rect x="78" y="50" width="74" height="78" />  
<rect x="168" y="76" width="74" height="52" />  
<rect x="258" y="102" width="74" height="26" />  
</g>  
<g fill="`#d9534f`" fill-opacity="0.55">  
<rect x="348" y="128" width="74" height="13" />  
<rect x="438" y="128" width="74" height="39" />  
<rect x="528" y="128" width="74" height="65" />  
</g>  
<line x1="70" y1="310" x2="610" y2="310" stroke="currentColor" />  
<line x1="70" y1="40" x2="70" y2="310" stroke="currentColor" />  
<line x1="70" y1="128" x2="610" y2="128" stroke="currentColor" stroke-width="2" stroke-dasharray="7 4" />  
<line x1="70" y1="206" x2="610" y2="206" stroke="currentColor" stroke-width="2" />  
<g font-size="12" fill="currentColor" text-anchor="end">  
<text x="64" y="125">full</text>  
<text x="64" y="139">₱70</text>  
<text x="64" y="203">own</text>  
<text x="64" y="217">₱40</text>  
</g>  
<g font-size="13" fill="currentColor" text-anchor="middle">  
<text x="115" y="44">+30</text>  
<text x="205" y="70">+20</text>  
<text x="295" y="96">+10</text>  
<text x="385" y="121">−5</text>  
<text x="475" y="121">−15</text>  
<text x="565" y="121">−25</text>  
<text x="115" y="298">₱100</text>  
<text x="205" y="298">₱90</text>  
<text x="295" y="298">₱80</text>  
<text x="385" y="298">₱65</text>  
<text x="475" y="298">₱55</text>  
<text x="565" y="298">₱45</text>  
<text x="115" y="330">A</text>  
<text x="205" y="330">B</text>  
<text x="295" y="330">C</text>  
<text x="385" y="330">D</text>  
<text x="475" y="330">E</text>  
<text x="565" y="330">F</text>  
<text x="320" y="356">Green: value above full cost. Red: full cost above value.</text>  
</g>  
</svg>

#### Worked example 1: the external cost

**Step 1. What happens with no charge?** Each driver crosses if the trip is worth at least ₱40. All six cross.  
*Why:* drivers weigh only the cost they themselves pay.

**Step 2. Count total value.** For each trip, take value minus full cost.

$$
30+20+10-5-15-25=15
$$

*Why:* the bus riders' delay is real even though no driver pays it.

**Step 3. Charge ₱30 per trip.** A driver now faces 40 + 30 = 70. Only A, B, and C cross.

**Step 4. Count again.**

$$
30+20+10=60
$$

**Step 5. Explain the change.** Total value rose by 45, exactly the three red pieces (5 + 15 + 25). Trips D, E, and F were worth something to their drivers, but less than they cost everyone.

A charge like this is a **corrective tax**: a tax set to make the decider face a cost they were pushing onto others. (You may also see it called a *Pigouvian* tax, after the economist Arthur Pigou.)

#### Who gains and who loses

| Group | No charge | ₱30 charge | Change |
| --- | --- | --- | --- |
| Drivers (value − own cost − charge) | 195 | 60 | −135 |
| Bus riders (delay harm) | −180 | −90 | +90 |
| Government (charge collected) | 0 | 90 | +90 |
| **Total** | **15** | **60** | **+45** |

The ₱90 collected is a **transfer**: drivers lose it and government gains it. It does not add to or subtract from the total.

A higher total **does not mean everyone gains**. Drivers are worse off unless the revenue comes back to them in some form. That is a fairness question, separate from the efficiency result.

#### The mirror image: external benefit

When a household gets vaccinated, it also lowers the chance that neighbours get sick. That is an **external benefit**: a benefit to people outside the decision, which they do not pay for.

#### Worked example 2: vaccination

A shot costs ₱350 to provide. Each shot gives neighbours ₱200 of protection. Five households value their own protection differently.

| Household | Own value | Full value (own + 200) | Buys at ₱350? | Full value ≥ ₱350? | Buys at ₱150? |
| --- | --- | --- | --- | --- | --- |
| 1 | 500 | 700 | Yes | Yes | Yes |
| 2 | 400 | 600 | Yes | Yes | Yes |
| 3 | 300 | 500 | No | Yes | Yes |
| 4 | 200 | 400 | No | Yes | Yes |
| 5 | 100 | 300 | No | No | No |

**Step 1. Without help,** households 1 and 2 buy. *Why:* they ignore the ₱200 their neighbours receive.

**Step 2. Find the best number.** Households 1 to 4 have full value above cost. Household 5 does not.

**Step 3. Pay ₱200 per shot.** The household price becomes ₱150, and exactly households 1 to 4 buy.

**Step 4. Count the gain.** Households 3 and 4 add (500 − 350) + (400 − 350) = **200** of total value.

This payment is a **corrective subsidy**: government money that lets the decider "feel" the benefit they give others.

#### The abstract rule

$$
\text{full cost}=\text{own cost}+\text{external cost}
$$

$$
\text{full value}=\text{own value}+\text{external benefit}
$$

> **One more unit is worth having only if its full value is at least its full cost.**  
> A corrective tax per unit equals the external cost. A corrective subsidy per unit equals the external benefit. Both are measured at the best quantity.

```mermaid
flowchart TD
    A["Someone decides using own value and own cost"] --> B{"Does it spill onto outsiders?"}
    B -->|No| C["No corrective price needed for this"]
    B -->|"Harms them"| D["Too much happens"]
    B -->|"Helps them"| E["Too little happens"]
    D --> F["Tax each unit by the external cost"]
    E --> G["Subsidise each unit by the external benefit"]
    F --> H["Decision now reflects full cost or full value"]
    G --> H
```

### First-Principles Mechanism & Misconceptions

#### How to size the fix

Use three factors: **how many outsiders × effect on each × peso value of that effect**.

| Case | Calculation (illustrative) | Size |
| --- | --- | --- |
| Congestion | 400 bus riders × 0.05 extra minutes × ₱1.50 per minute | ₱30 per car |
| Vaccination | 0.04 infections prevented in others × ₱5,000 per infection | ₱200 per shot |

Three limits apply:

1. **The spillover changes with quantity.** One more car on a jammed bridge does more harm than on a quiet one. Size the charge at the level you are aiming for.
2. **The inputs are estimates.** The value of a minute or of an avoided illness is debatable, so give a range.
3. **Tax the thing that causes the harm.** A yearly car registration fee does not change whether someone crosses at 8 a.m.

Our bridge also simplifies real congestion, where drivers delay *each other* as well as buses.

#### Who really pays a corrective tax?

As in your incidence audit, **the person who hands over the money need not bear it**. A delivery firm charged at the bridge may pass some of the ₱30 to customers, depending on how strongly each side can respond. The corrective effect works because the price of the harmful activity rises, wherever the bill is first sent.

#### Misconception 1: "The right amount of pollution is always zero"

> [!question] Predict  
> Treat bus delay like pollution. The town could remove all of it by banning cars in the morning. Is the total higher or lower than with the ₱30 charge?

> [!check]- Answer & Why  
> **Lower.** A ban gives a total of 0, against 60 with the charge. The ban removes the harm, and also removes trips A, B, and C, which were worth more than their full cost.

**Refute.** Harm usually comes attached to something useful: transport, food, electricity. Removing all the harm can mean giving up more than you save.

**Repair.** Ask of each unit: *is it worth its full cost?* The best amount of a spillover is often above zero. It **can** be zero, or close to it, when the harm exceeds the value from the first unit, or a cheap clean substitute exists. Phasing out lead in petrol is a good example of aiming for none.

#### Misconception 2: "Every tax creates deadweight loss"

In *Bricked-Up Windows* (ch02.it01), taxing windows led people to block them up. Light and air were lost, and no revenue came from a blocked window.

> [!question] Predict  
> Now suppose the bridge had **no** bus riders and no spillover at all. The town still charges ₱30. What happens to total value?

> [!check]- Answer & Why  
> **It falls by 45.** Without the charge, the total is value minus ₱40 across all six trips: 60 + 50 + 40 + 25 + 15 + 5 = 195. With the charge, only A, B, and C cross: 150. The lost trips D, E, and F were worth 25 + 15 + 5 = 45 more than they cost.

**Refute.** The charge and the drivers' response are identical in both towns. In one, total value rises by 45. In the other, it falls by 45.

**Repair.** A tax destroys value when it stops trades that were **worth more than their full cost**. A well-sized corrective tax stops trades that were worth **less**, so it *removes* a loss that was already there.

"Corrective" is not a free pass. Too large a charge brings the loss back:

| Charge | Who crosses | Total value |
| --- | --- | --- |
| ₱0 | A to F | 15 |
| ₱30 | A, B, C | **60** |
| ₱55 | A | 30 |
| ₱70 | nobody | 0 |

### Contrasting Cases

| Case | Who is outside the decision? | Verdict | Fitting price |
| --- | --- | --- | --- |
| Factory smoke drifting over homes | Residents | External cost | Tax on the emissions |
| A shot that reduces spread of disease | Neighbours | External benefit | Subsidy per shot |
| Morning driving on a jammed road | Other road users | External cost that varies by hour | Charge higher at peak |
| **Non-example:** a new bakery draws customers from an old one | The old baker | Loss passes through ordinary competition | No corrective tax |

The non-example matters. The old baker is hurt, but mainly because customers **chose** to buy elsewhere and their gain comes with that choice. Being affected by other people's purchases and prices is not, on its own, an external cost.

#### Faded example: you finish it

A laundry's wastewater affects 200 households downstream, by ₱0.10 each per batch. The laundry's own cost is ₱50 per batch. Four possible batches are worth ₱90, ₱75, ₱65, and ₱55 to customers.

> [!question] Complete the steps
>
> 1. External cost per batch = ?
> 2. Which batches happen with no tax, and what is total value?
> 3. Which happen with the right tax, and what is total value?

> [!check]- Answer & Why
>
> 1. 200 × 0.10 = **₱20**, so full cost is ₱70.
> 2. All four are worth at least ₱50, so all happen. Total = 20 + 5 − 5 − 15 = **5**. The last two cost more in full than they are worth.
> 3. With a ₱20 tax, only the ₱90 and ₱75 batches happen. Total = 20 + 5 = **25**.
>
> A tax on each *batch* cuts batches but gives no reward for cleaning the water. A tax per unit of pollution would reward both, if it can be measured.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, explain why a corrective tax can raise total value even though buyers pay more.

> [!check]- Answer & Why  
> Buyers ignore the external cost, so some units happen that are worth less than their full cost. The tax makes the decider face that cost, and those units stop. The payment itself is a transfer. The gain comes from no longer producing loss-making units.

> [!question] 2. Discrimination  
> Classify each as external cost, external benefit, or neither:  
> (a) a neighbour burns rubbish and smoke enters your house;  
> (b) you buy a more comfortable chair for your own room;  
> (c) a farmer's flowering trees feed a neighbour's bees, unpaid;  
> (d) many people start buying eggs and the price rises for you.

> [!check]- Answer & Why
>
> - (a) **External cost:** you bear harm from a decision you had no part in.
> - (b) **Neither:** in this description, the buyer gets the benefit and pays the cost.
> - (c) **External benefit:** the neighbour gains without paying.
> - (d) **Neither, in this unit's sense:** the effect travels through the market price. Buyers pay more and sellers receive more.

> [!question] 3. Novel transfer  
> A province proposes a ₱500 tax per gravel-truck trip. Dust harms 60 households by ₱2 each per trip, and road wear not paid for by the hauler is ₱80 per trip. An official says, "Only haulers will pay." Judge the proposal.

> [!check]- Answer & Why
>
> - **Size:** external cost is 60 × 2 + 80 = **₱200**. A ₱500 tax is ₱300 too high. For example, a trip worth ₱350 above the hauler's own cost adds ₱150 after the harm, yet the tax would stop it.
> - **Incidence:** haulers remit it, but builders and their customers may bear part through higher gravel prices. That depends on who has fewer alternatives.
> - **Target:** a per-trip tax may push haulers toward heavier loads, which could increase road wear. A charge linked to load and route may fit better.
> - **Verdict:** a corrective tax is justified, but this one is poorly sized. Start near ₱200 and check the estimates.

> [!question] 4. Spiral link  
> How is the flood wall from ch03.it01 related to an external benefit? Why might a small subsidy to each household be a weak fix there?

> [!check]- Answer & Why  
> Anyone who pays for part of the wall protects neighbours too, so it is a very strong external benefit. Because nobody can be excluded and one person's protection does not use up another's, each household gains little from its *own* payment relative to what everyone gains, and may free-ride. A large shared project usually needs joint funding or community organisation, not just a small price change for each buyer.

### Retention Anchors

**Primitives**

- **External cost:** harm to outsiders that the decider does not pay.
- **External benefit:** gain to outsiders that the decider is not paid for.
- **Corrective tax or subsidy:** a per-unit price set equal to that spillover.

**Causal edges**

- Ignored external cost → too much of the activity.
- Ignored external benefit → too little of it.
- Right-sized price → decisions reflect full cost or value → higher total value.
- Oversized price → worthwhile units are lost.
- Who sends the money → does not settle who bears it.

**Refuted**

- ✗ "Zero pollution is always best." Compare the value of each unit with its full cost.
- ✗ "Every tax destroys value." A well-sized tax on a harmful spillover can add value.

**Audit questions for any proposal:** Who is outside the decision? How large is the effect? Does the price hit the cause? Who finally pays?
