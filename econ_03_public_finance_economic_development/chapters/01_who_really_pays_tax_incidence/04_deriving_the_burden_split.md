## Deriving the Burden Split

### Advance Organizer

A city announces a $1.00 levy on every bag of charcoal. The ordinance says **sellers must pay it**. A councillor says buyers are therefore protected. A vendor says the fair guess is half each. You will be able to settle this with a calculation.

**Goal:** starting from "quantity wanted equals quantity offered," derive how a small per-unit tax splits between buyers and sellers, check the result, and rebuild it from a blank page.

**What you already have**

- **The tax wedge:** a per-unit tax  opens a gap between the price buyers pay () and the price sellers keep (), so .
- **Elasticity and outside options:** the side that can more easily walk away reacts more strongly to a price change.
- **Reading formulas:** ask what each symbol stands for, then what happens when one gets bigger or smaller.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Pass-through rate** (, "rho") | The rise in the buyers' price divided by the tax. A rate of 0.75 means a $1.00 tax raises what buyers pay by $0.75. |
| **Burden-share formula** | A rule that predicts each side's share from the two elasticities |
| **Limiting cases** | Extreme inputs used to test whether a formula behaves sensibly |

**Two elasticities, both written as positive numbers**

- : the percentage **fall** in quantity wanted when the buyers' price rises 1%.
- : the percentage **rise** in quantity offered when the sellers' price rises 1%.

**When this procedure applies:** a small tax on each unit, many buyers and many competing sellers, and a price that is free to move until the market clears.

> [!question] Entry Prediction  
> Before the levy, charcoal costs $10 a bag and 2,000 bags sell each day. For buyers, . For sellers, . Sellers must hand the $1.00 to the city.
>
> How much will the price buyers pay rise: $0, $0.25, $0.50 or $0.75? Write down your choice and one reason.

> [!check]- Answer & Why  
> **$0.75.** The law names sellers, but that only says who sends the money. Buyers react less strongly to price (0.5) than sellers do (1.5), so buyers have the weaker exit and take the larger share.
>
> If you chose $0, you followed the legal label. If you chose $0.50, you assumed an even split. If you chose $0.25, you gave the larger share to the side that reacts more. The next section tests these guesses.

### Conceptual Why + Worked Example

#### Concrete: try every split and see which one works

The wedge fixes the **total** at $1.00. It does not say how to divide it. The market does that: the quantity buyers want must again equal the quantity sellers offer. (All numbers here are invented for teaching.)

| Buyers' price rises | Sellers' price falls | Bags wanted | Bags offered | Wanted minus offered |
| --- | --- | --- | --- | --- |
| $0.00 | $1.00 | 2,000 | 1,700 | 300 short |
| $0.25 | $0.75 | 1,975 | 1,775 | 200 short |
| $0.50 | $0.50 | 1,950 | 1,850 | **100 short** |
| $0.75 | $0.25 | 1,925 | 1,925 | **0, market clears** |
| $1.00 | $0.00 | 1,900 | 2,000 | 100 unsold |

To check one row, take the 50/50 split. A $0.50 rise is 5\% of $10, so bags wanted fall by , to 1,950. A $0.50 fall is also 5%, so bags offered fall by , to 1,850. Buyers want 100 more bags than sellers will bring, which pushes the price up further. **An even split does not clear this market.**

#### Representational: the wedge, cut unevenly

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 280" width="100%" role="img" aria-label="A 1.00 tax wedge: buyers' price rises from 10.00 to 10.75 and sellers' price falls from 10.00 to 9.75">  
<title>The 1.00 wedge, split (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="280" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="15" fill="`#1a1a1a`">  
<text x="320" y="26" text-anchor="middle" font-weight="bold">The 1.00 wedge, split (svg_diagram)</text>  
<rect x="260" y="55" width="100" height="135" fill="`#f4c7a1`" />  
<rect x="260" y="190" width="100" height="45" fill="`#b7d3f2`" />  
<line x1="245" y1="55" x2="375" y2="55" stroke="`#1a1a1a`" stroke-width="2" />  
<line x1="245" y1="190" x2="375" y2="190" stroke="`#1a1a1a`" stroke-width="2" stroke-dasharray="6 4" />  
<line x1="245" y1="235" x2="375" y2="235" stroke="`#1a1a1a`" stroke-width="2" />  
<text x="235" y="60" text-anchor="end">Buyers now pay 10.75</text>  
<text x="235" y="195" text-anchor="end">Old price 10.00</text>  
<text x="235" y="240" text-anchor="end">Sellers now keep 9.75</text>  
<text x="390" y="127">Buyers bear 0.75</text>  
<text x="390" y="218">Sellers bear 0.25</text>  
<text x="320" y="265" text-anchor="middle">Buyer elasticity 0.5, seller elasticity 1.5</text>  
</g>  
</svg>

#### The causal chain

```mermaid
flowchart TD
    A["Tax opens a wedge: pB - pS = t"] --> B["Buyers react to pB: quantity wanted falls"]
    A --> C["Sellers react to pS: quantity offered falls"]
    B --> D["Market clears: the two quantity changes are equal"]
    C --> D
    D --> E["Solve for the change in pB"]
    E --> F["Pass-through = eS / (eS + eD)"]
    F --> G["Check with numbers, then with extremes"]
```

#### Abstract: the full derivation beside the numbers

Start with no tax, one price  and quantity . The symbol  means "change in."

**Step 1. Write the wedge as changes.**

*Why:* both prices started at , so the gap between their changes is the new gap between the prices. With the numbers: .

**Step 2. Write how each side's quantity changes, as a share of .**

*Why:* elasticity times the percentage price change gives the percentage quantity change. The minus sign says that buyers want less when their price rises.

**Step 3. Require the market to clear.**

*Why:* the two quantities started equal and must end equal, so they must change by the same share. Multiply both sides by :

**Step 4. Substitute and solve.**

From Step 1, . So:

*Why:* we had two unknown price changes and two facts (the wedge and market clearing), which is enough to pin down both.

The sellers take the rest:

**Step 5. Plug in and check.**

Buyers pay $10.75 and sellers keep $9.75. Wanted: . Offered: . They match, at 1,925 bags.

#### Read the formula: your share uses the *other* side's elasticity

The buyers' share has  on top. The sellers' share has  on top. Step 3 shows why:

The two products must be equal. The side with the **larger** elasticity must therefore have the **smaller** price change. A small price move is enough to change its quantity by as much as the other side's.

This rules out two tempting rules:

- **"It is 50/50 unless the law says otherwise."** An even split happens when . The law's choice of who remits does not enter the formula.
- **"The more elastic side bears more."** The more elastic side bears **less**, because it has the better way out.

#### Limiting cases: test the extremes

| Extreme | What  becomes | Does it make sense? |
| --- | --- | --- |
| : buyers purchase the same amount despite a price change |  | Buyers cannot walk away, so they pay it all |
| : sellers offer the same amount despite a price change |  | Sellers cannot walk away, so they absorb it all |
| extremely large | Close to 1 | Sellers withdraw if their price drops much at all, so buyers pay |
| extremely large | Close to 0 | Buyers leave if their price rises much at all, so sellers pay |
| , above zero |  | Equal exits give equal shares |

Each of the first two rows assumes the other side's elasticity is above zero.

### Faded Example

A $2.00 levy is placed on each delivery of drinking water. This time **buyers** must pay it to the city, on top of the seller's listed price. Before the levy, the price is $20, there are 600 deliveries a week,  and .

**Step 1 (done):** . Here  is everything the buyer pays, **including the levy**.

**Step 2 (done):** wanted changes by . Offered changes by .

> [!question] Fill in Steps 3 to 5  
> 3. Write the market-clearing equation.  
> 4. Find , then  and .  
> 5. Check both quantity changes. What price will the seller **list**?

> [!check]- Answer & Why  
> **Step 3:** , because both quantities must change by the same share.
>
> **Step 4:** . So , and .
>
> **Step 5:** wanted: . Offered: . Both give 582 deliveries.
>
> **Listed price: $18.50.** The buyer adds $2.00 and pays $20.50 in total.
>
> **The trap:** the listed price *fell* by $1.50, which can look as if the levy made water cheaper. Always measure pass-through with the buyer's all-in price. Buyers remit the whole $2.00 but bear only $0.50.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Large tax and curved demand or supply | Elasticity can change as price moves | Treat the formula as an approximation. With straight-line demand and supply, using elasticities at the starting point, it is exact. |
| A tax already exists | and  start at different values, so Step 3 cannot cancel a shared | Redo Step 2 using each side's own starting price |
| The price is not free to move to where the market clears | Step 3 may be false | Do not apply the formula |
| Sellers can set prices with little competition | The model of competing sellers does not describe them | This derivation does not cover the case |
| Elasticities describe a different market | Leaving one district's sellers is easier than leaving all sellers in a country | Match the elasticities to exactly what is taxed |
| Both elasticities are zero | : many price splits clear the market | The model alone cannot predict the split |

**A sign error to catch:** if you enter  as  in this version of the formula, you get , or 150% pass-through. Here both elasticities go in as positive numbers. In this competitive model, with those signs,  must lie between 0 and 1.

**What the formula leaves open:** it says who bears the price burden. It does not say whether the tax is a good idea.

### Exit Check (Unassisted Problem & Transfer)

Cover everything above before you begin.

> [!question] Unassisted problem: rebuild, then calculate  
> A per-unit levy of $5 applies to a good priced at $50, with 500 units sold. Buyers' elasticity is 0.9 and sellers' is 0.6.
>
> First derive  in symbols, starting from the wedge and market clearing. Then find both new prices and the new quantity.

> [!check]- Answer & Why  
> **Derivation:**  and . Substituting gives , so .
>
> **Numbers:** . Buyers pay $52 and sellers keep $47.
>
> **Check:** wanted: . Offered: . The new quantity is 482.
>
> Sellers bear 60% because they react less than buyers here.

> [!question] Transfer: a subsidy  
> A government offers households $4 for each water filter they buy and says the money "goes to households." Before the subsidy, a filter costs $40 and 1,000 are sold. Buyers' elasticity is 2.0 and sellers' is 0.5. A subsidy makes the sellers' price exceed the buyers' net price: .
>
> (a) How much of the $4 do households gain?  
> (b) In a different market, a study finds that a $4 subsidy lowered the buyers' net price by $3 compared with what it would otherwise have been. What does this imply about ?

> [!check]- Answer & Why  
> **(a)** The wedge flips: . Market clearing is unchanged: . Solving:
>
> Households pay $39.20 net and sellers receive $43.20. Households gain only **$0.80, or 20\%**. Sellers gain $3.20. Quantity rises 4%, to 1,040. Paying households does not ensure that households keep the benefit.
>
> **(b)** . Since , the ratio is . Sellers react three times as strongly as buyers. This gives the ratio only, not either elasticity by itself. It also depends on a sound counterfactual baseline, meaning other causes of price changes have been separated out.

### Retention Anchors

**Decision triggers**

- "Sellers will pay this tax" or "this subsidy goes to households": ask who can more easily walk away.
- You see a new listed price: ask whether it includes the tax or subsidy.

**Rebuild it in five words**

| Word | Action |
| --- | --- |
| **Wedge** |  |
| **React** | Elasticity × percentage price change, for each side |
| **Match** | The quantity changes are equal |
| **Solve** |  |
| **Check** | Plug in numbers and test the extremes |

**Invariants (facts that stay true within this model)**

- Buyer share plus seller share equals 1.
- buyers' price change  sellers' price change, ignoring signs.
- Changing who remits does not change the split.

**Common traps**

- Assuming 50/50.
- Giving the more elastic side the larger share.
- Reading the legal taxpayer as the person who bears the burden.
- Using the listed price when it excludes the tax.
