## Fixed, Variable, and Sunk Costs

### Advance Organizer

You can already trace goods, money, and information along a supply chain. This unit is about the **money** side: what happens to a plan's cost when the quantity changes, and which amounts should count when you choose what to do next. You only need basic arithmetic: add the separate charges, multiply a charge per item by the number of items, and divide a total by the number of items to get a cost for each one.

These ideas help with three common questions:

- **Make or buy:** should a firm produce a part itself or pay a supplier for it?
- **Reshoring:** should it move production from abroad back to its home country?
- **Disruption response:** after a shipping plan breaks, which way forward is cheaper?

All companies and numbers below are invented for practice. "Volume" means the number of units made or bought in a stated period, here one year.

> [!question] Entry Prediction  
> Harbor Sensors needs a small electronic module built around a semiconductor chip (the tiny electronic part that controls the device). An engineer reports: "If we build it ourselves, it costs $11.20 per module." That figure assumed 100,000 modules a year.
>
> If the firm needs only 20,000, is the cost per module (a) still $11.20, (b) a little higher, or (c) more than double? Write down your choice and your reason.

> [!check]- Answer & Why  
> **(c).** With the numbers below, it is $28.00 per module. Some costs stay the same size when volume drops, so each remaining module has to carry a larger share of them. The $11.20 described the module *at one volume*.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two ways to get a module

Harbor Sensors compares two plans.

| Plan | Paid each year, however many modules | Added by each module |
| --- | --- | --- |
| **Buy** from an overseas supplier | $20,000 to inspect and approve the supplier | $11.00: price $10.00, freight $0.50, import duty $0.50 |
| **Make** in its own assembly line | $420,000 for line rental and engineers' salaries | $7.00: chip, other parts, power, hourly labor |

For this example, duty is 5% of the $10.00 price (real customs rules differ on what the percentage applies to), and freight averages $0.50 per module.

The left column holds **fixed costs**: amounts whose total does not change when volume changes, within some range and time period. The right column holds **variable cost per unit**: the extra amount caused by each additional unit.

#### Worked example: 20,000 modules

1. **Keep the fixed amount whole.** Make has $420,000. You pay it whether the line is busy or nearly idle.
2. **Scale only the per-unit amount.** $20{,}000 \times \$7 = \$140{,}000$. Each module needs its own chip and parts.
3. **Add them for the total.** $\$420{,}000 + \$140{,}000 = \$560{,}000$.
4. **Divide by volume for the cost per unit.** $\$560{,}000 \div 20{,}000 = \$28.00$. This spreads the whole bill over the modules that share it.

The same steps for Buy give $\$20{,}000 + 20{,}000 \times \$11 = \$240{,}000$, or $12.00 per module.

#### Representational: the same steps at three volumes

| Volume | Buy total | Buy per unit | Make total | Make per unit | Cheaper |
| --- | --- | --- | --- | --- | --- |
| 20,000 | $240,000 | $12.00 | $560,000 | $28.00 | Buy |
| 100,000 | $1,120,000 | $11.20 | $1,120,000 | $11.20 | Tie |
| 200,000 | $2,220,000 | $11.10 | $1,820,000 | $9.10 | Make |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 320" width="100%" role="img" aria-label="Total and per-unit cost for Buy and Make (svg_diagram)">  
<title>Total and per-unit cost for Buy and Make (svg_diagram)</title>  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="195" y="18" text-anchor="middle" font-weight="bold">Total cost per year, USD</text>  
<text x="560" y="18" text-anchor="middle" font-weight="bold">Cost per module, USD</text>  
<path d="M60 40V260H330 M430 40V260H690" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="258.2" x2="330" y2="56.5" stroke="`#2563eb`" stroke-width="3" />  
<line x1="60" y1="221.5" x2="330" y2="93.2" stroke="`#d97706`" stroke-width="3" stroke-dasharray="8 4" />  
<circle cx="195" cy="157.3" r="4" />  
<text x="185" y="148" text-anchor="end">tie at 100k</text>  
<text x="55" y="225" text-anchor="end">420k</text>  
<text x="55" y="262" text-anchor="end">20k</text>  
<text x="335" y="58" fill="`#2563eb`">Buy</text>  
<text x="335" y="96" fill="`#d97706`">Make</text>  
<polyline points="456,172 482,175.7 560,177.9 690,178.6" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<polyline points="456,54.7 469,106 482,131.7 508,157.3 534,170.2 560,177.9 612,186.7 690,193.3" fill="none" stroke="`#d97706`" stroke-width="3" stroke-dasharray="8 4" />  
<circle cx="560" cy="177.9" r="4" />  
<text x="425" y="58" text-anchor="end">28</text>  
<text x="425" y="182" text-anchor="end">11.2</text>  
<text x="470" y="58" fill="`#d97706`">Make</text>  
<text x="640" y="170" fill="`#2563eb`">Buy</text>  
<text x="655" y="209" fill="`#d97706`">Make</text>  
<text x="195" y="278" text-anchor="middle">100k</text>  
<text x="330" y="278" text-anchor="middle">200k</text>  
<text x="560" y="278" text-anchor="middle">100k</text>  
<text x="690" y="278" text-anchor="middle">200k</text>  
<text x="195" y="302" text-anchor="middle">Modules per year</text>  
<text x="560" y="302" text-anchor="middle">Modules per year</text>  
</g>  
</svg>

On the left, each line's **starting height** is its fixed cost and its **steepness** is its variable cost per unit. Make starts higher but climbs more slowly. On the right, Make's cost per module falls sharply as the fixed amount is shared among more modules.

#### Abstract: the invariant rule

Let $F$ be fixed cost, $v$ variable cost per unit, and $Q$ volume (greater than zero).

$$
\text{Total cost} = F + vQ \qquad \text{Cost per unit} = \frac{F}{Q} + v
$$

To find the volume where two plans tie, set their totals equal and solve for $Q$:

$$
20{,}000 + 11Q = 420{,}000 + 7Q \;\Rightarrow\; 4Q = 400{,}000 \;\Rightarrow\; Q = 100{,}000
$$

The reason: Make has $400,000 more in fixed cost and saves $4 on every module. It takes 100,000 savings of $4 to recover the extra amount. These formulas assume $F$ and $v$ stay the same across the volumes being compared.

#### Faded example: testing chips

> [!question] Finish the calculation  
> Each chip must be tested. An outside firm charges $10,000 a year plus $2.50 per chip. Testing in-house costs $130,000 a year plus $1.00 per chip.
>
> Step 1 (done for you): outside total $= 10{,}000 + 2.5Q$.
>
> 2. Write the in-house total.
> 3. Find the volume where they tie.
> 4. Choose a plan for 40,000 chips, and give its cost per chip.

> [!check]- Answer & Why  
> 2. $130{,}000 + 1.0Q$.  
> 3. $10{,}000 + 2.5Q = 130{,}000 + Q$, so $1.5Q = 120{,}000$ and $Q = 80{,}000$.  
> 4. Outside testing: $\$10{,}000 + \$100{,}000 = \$110{,}000$, or $2.75 per chip. In-house would be $170,000.
>
> **Why:** 40,000 chips is below the tie volume. Saving $1.50 per chip recovers only $60,000 of the extra $120,000 in fixed cost.

### First-Principles Mechanism & Misconceptions

#### Why cost per unit moves

A fixed cost is caused by **having the arrangement**, such as renting a line. A variable cost is caused by **each unit**, such as using one more chip. Dividing the total by volume mixes the two. The fixed share $F/Q$ shrinks as volume grows, while $v$ remains.

> [!question] Predict  
> Make costs $11.20 per module at 100,000. If volume doubles to 200,000, does the cost per module halve to $5.60?

> [!check]- Answer & Why  
> **Refute:** no, it is $9.10. **Repair:** only the fixed share halves, from $4.20 to $2.10. The $7.00 for each module's parts, power, and labor is unchanged, so $\$2.10 + \$7.00 = \$9.10$.

**Where the simple rule stops.** "Fixed" means fixed *over a range*. If one line can build at most 250,000 modules, module 250,001 needs a second line and $F$ jumps. A charge for a whole shipping container behaves similarly: it stays the same while the cargo fits in one container, then jumps when you need two. A supplier's bulk discount can also change $v$. A fixed cost can change for other reasons, such as a rent increase.

#### Does the lowest unit price give the lowest total cost?

> [!question] Predict  
> You need 20,000 plastic module housings. Supplier X charges $9 each plus a $50,000 one-time fee for custom molds. Supplier Y charges $10 each plus $5,000 for molds. Which costs less for this order?

> [!check]- Answer & Why  
> **Refute "the lower price wins":** X costs $\$50{,}000 + \$180{,}000 = \$230{,}000$. Y costs $\$5{,}000 + \$200{,}000 = \$205{,}000$. Y is $25,000 cheaper.
>
> **Repair:** compare every cost the choice causes over the relevant volume. X's $1 saving per housing repays its extra $45,000 only after 45,000 housings.

#### Sunk cost: money the choice cannot change

A **sunk cost** is money already spent, or irreversibly committed, that no remaining choice can recover or avoid.

> [!question] Predict  
> Harbor paid a non-refundable $6,000 deposit to a freight forwarder (the firm arranging its shipment) for an ocean booking. A storm then shuts the loading port.
>
> - **Wait for the port:** $4,000 remaining freight, $3,000 storage, and a $2,000 late-delivery penalty.
> - **Fly the modules now:** $8,000 in total, with no storage or penalty.
>
> A manager says, "Flying throws away our $6,000, so we should wait." Which is cheaper?

> [!check]- Answer & Why  
> **Flying, by $1,000.**
>
|  | Wait | Fly |
| --- | --- | --- |
| Deposit already paid | $6,000 | $6,000 |
| Still to pay | $9,000 | $8,000 |
| Whole cost | $15,000 | $14,000 |
>
> **Refute:** waiting does not get the $6,000 back. **Repair:** the deposit appears in both columns, so it cannot change which is cheaper. Compare the $9,000 and $8,000 that are still open.

If cancelling returned $2,000 of the deposit, only $4,000 would be sunk. The refundable $2,000 would still matter, making the net new cost of flying $6,000. Past spending can still teach you something, such as how often a fee is non-refundable, but it is not a future cost.

#### Two separate questions

**Fixed or variable** asks what happens when volume changes. **Sunk or not** asks whether a choice can still affect the money. A fixed cost is not automatically sunk: an unsigned line rental is fixed, yet you can still refuse it.

```mermaid
flowchart TD
    A["One cost, or one part of a cost"] --> B{"Can a choice still avoid or recover it?"}
    B -- No --> S["Sunk: it does not steer the choice"]
    B -- Yes --> C{"Does its total change with volume?"}
    C -- Yes --> V["Variable: count it for each unit"]
    C -- No --> F["Fixed: count the lump once per period"]
```

#### A make-or-buy failure

Harbor chooses Make, expecting 200,000 modules at $9.10 each. It signs a one-year, non-cancellable line rental and staff contracts totaling the $420,000. Orders then reach only 40,000.

> [!question] What now, for this year?  
> Making now works out to $17.50 per module. Buying works out to $11.50. Should Harbor switch to buying for this contract year?

> [!check]- Answer & Why  
> **No.** The $420,000 is owed either way.
>
> - Keep making: $\$420{,}000 + 40{,}000 \times \$7 = \$700{,}000$.
> - Switch: $\$420{,}000 + \$20{,}000 + 40{,}000 \times \$11 = \$880{,}000$.
>
> **Why:** the $17.50 includes money the choice can no longer change. Going forward, making adds $7 per module, while buying adds $11 plus the approval fee.
>
> The original decision still turned out badly: buying from the start would have cost $460,000, which is $240,000 less. At renewal, the $420,000 becomes avoidable again, and at 40,000 modules Buy wins.

### Contrasting Cases

| Case | Tempting reading | Better reading | Why |
| --- | --- | --- | --- |
| **Example:** bringing assembly home with a large new rental | "Production is closer, so the plan is safer." | A high fixed cost makes the firm more exposed if orders fall. | The rent does not shrink with sales. |
| **Example:** low price with a large mold fee | "Cheapest per item means cheapest." | It depends on volume. | The price saving must repay the fee. |
| **Non-example** of fixed cost: duty at 5% of each module's price | "The rate is fixed, so this is a fixed cost." | It is variable. | Each extra imported module adds more duty. |
| **Non-example** of sunk cost: a fully cancellable order, not yet paid | "We approved it, so we are stuck." | It is not sunk. | Cancelling still avoids the payment. |

Moving production home can change many things besides cost per unit. The first row shows only that it does not automatically remove every exposure.

### Exit Check (Unassisted Production)

Answer each before opening its explanation.

> [!question] 1. Mechanism recall  
> Why does cost per unit usually fall as volume rises in this model? Can it fall below $v$?

> [!check]- Answer & Why  
> The same fixed amount $F$ is divided among more units, so $F/Q$ gets smaller. With $F$ above zero and $v$ constant, cost per unit approaches $v$ but stays above it, because $F/Q$ remains positive and every unit still causes $v$.

> [!question] 2. Discrimination  
> Classify each for a decision made today:
>
> - (a) $30,000 paid last year for a non-returnable chip-testing fixture with no resale value
> - (b) Packaging bought new for each module shipped
> - (c) An unsigned annual warehouse rental
> - (d) One container's flat freight charge, as volume moves from 8,000 to 9,500 units and one container holds 10,000
> - (e) A $5,000 deposit, of which $2,000 is returned if you cancel today

> [!check]- Answer & Why
>
> - (a) **Sunk:** nothing can recover it.
> - (b) **Variable:** each unit adds packaging.
> - (c) **Fixed and still avoidable:** it does not depend on volume within its range, but you can decline it.
> - (d) **Fixed over this range:** the same container is paid for. It is avoidable if not yet committed.
> - (e) **Split:** $3,000 is sunk and $2,000 can still be affected by your choice.

> [!question] 3. Novel transfer: a reshoring proposal  
> Importing costs $50,000 a year plus $20 per unit. Assembling at home would cost $650,000 a year plus $16 per unit. Harbor has already paid $90,000 for a non-refundable study of the move.
>
> Compare the plans at 100,000 and 200,000 units, find the tie volume, and state what happens to the study fee.

> [!check]- Answer & Why
>
| Volume | Import | Home | Cheaper |
| --- | --- | --- | --- |
| 100,000 | $2,050,000 ($20.50 each) | $2,250,000 ($22.50 each) | Import |
| 200,000 | $4,050,000 ($20.25 each) | $3,850,000 ($19.25 each) | Home |
>
> Tie: $50{,}000 + 20Q = 650{,}000 + 16Q$, so $Q = 150{,}000$.
>
> **Why:** home assembly adds $600,000 of fixed cost and saves $4 per unit. The $90,000 is sunk, so leave it out. A sound recommendation states the expected volume and what happens if orders fall below 150,000. This calculation alone does not show which plan copes better with disruptions.

> [!question] 4. Spiral link: money tied up in goods  
> Return to the original Buy and Make plans. Suppose each bought module (price $10) sits in stock 90 days longer than a self-made one. The opportunity cost of money (what it could have earned elsewhere) is 12% a year. Use a 365-day year. What happens to the tie volume?

> [!check]- Answer & Why  
> Extra cost per bought module: $\$10 \times 0.12 \times 90/365 \approx \$0.30$. It is variable, since each extra module ties up more money.
>
> Buy's $v$ becomes $11.30. Then $20{,}000 + 11.30Q = 420{,}000 + 7Q$, giving $Q \approx 93{,}000$.
>
> **Why:** buying now costs more per unit, so Make recovers its extra fixed cost at a lower volume.

### Retention Anchors

**Primitives**

- **Fixed cost:** total stays the same as volume changes, within a range and period.
- **Variable cost per unit:** what each additional unit adds.
- **Sunk cost:** money no remaining choice can recover or avoid.

**Causal edges**

- Volume up → fixed share per unit down → cost per unit down.
- Higher fixed cost with lower variable cost → pays off only above the tie volume.
- Volume falls while fixed cost stays → cost per unit rises.
- Money becomes unrecoverable → it stops affecting which option is cheaper.

**Refuted misconceptions**

- "A product has one cost per unit." It depends on volume and the plan.
- "The lowest unit price means the lowest total cost." Fixed charges can reverse the ranking.
- "We already paid, so we should continue." Compare only what your choice can still change.
- "Bringing production home automatically makes it safer." Larger fixed costs can deepen the damage from falling orders.
