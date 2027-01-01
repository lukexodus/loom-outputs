## What a sellable chip costs

### Advance Organizer

**Goal.** Start from the price of one wafer (the thin round slice that chips are made on) and finish with the cost of one chip you can actually sell. Then predict how extra or switch-off circuits change that cost.

**You need three ideas from earlier units:**

- **Break-even:** a one-time cost is recovered once the number of units times the gain on each unit equals that cost.
- **Gross dies:** the number of whole square dies (individual chips) that fit on a round wafer, after losing the partial ones at the edge.
- **Die yield:** the fraction of dies with no killer defect, modelled as $Y = e^{-AD}$, where $A$ is die area and $D$ is defect density (killer defects per unit area).

**Use this procedure when** someone quotes a chip cost, a yield improvement or a design with spare or switch-off parts, and you want to check the arithmetic yourself.

All prices, areas and defect densities below are made-up teaching numbers.

> [!question] Entry Prediction  
> A wafer costs $10,000 and holds 300 dies. Each die has about a 37% chance of being free of killer defects.
>
> 1. What does one working chip cost?
> 2. A designer wants to add a spare part, making every die 10% bigger, so fewer fit on the wafer. Will the cost per working chip go up or down?

> [!check]- Answer & Why
>
> 1. About **$91**, not $33. Only about 110 of the 300 dies are flawless, and those 110 must pay for the whole wafer: $\$10{,}000 / 110 \approx \$91$.
> 2. **It depends on the defect density.** In the worked example below, the spare brings the cost down from about $91 to $56. In a much cleaner factory, the same idea can raise the cost. The spare always takes area, but it only pays off when there is a defect for it to cover.

### Conceptual Why + Worked Example

#### The bill follows the wafer

The factory charges for the whole wafer, whether its dies work or not. So the money is shared only among the dies you can sell:

$$
\text{cost per good die} = \frac{\text{wafer price}}{\text{gross dies} \times \text{die yield}}
$$

This is the **cost per good die**. The bottom of the fraction is simply the number of good dies you expect, on average, from one wafer.

#### The chip in this example

Our die has an area of 2.0 cm². It contains:

- **8 identical cores**, 0.2 cm² each. A core is one copy of a processing circuit that can do its job on its own.
- **One shared region**, 0.4 cm². It holds the circuits that exist only once and that every core depends on.

The other numbers are: wafer price $10,000, gross dies 300, and $D = 0.5$ killer defects per cm².

**Step 1: Find the dies printed.** There are 300.  
*Why:* this is the most you could ever sell from one wafer. Dividing gives $\$10{,}000 / 300 \approx \$33$, but that is the cost per **printed** die. It would be the chip cost only if every die worked.

**Step 2: Find the flawless fraction.** $Y = e^{-2.0 \times 0.5} = e^{-1} \approx 0.368$.  
*Why:* a flawless die needs its entire 2.0 cm² to escape killer defects.

**Step 3: Find the cost per flawless die.** $300 \times 0.368 \approx 110$ dies, so $\$10{,}000 / 110 \approx \$91$.  
*Why:* the 190 other dies still used up wafer that you paid for.

#### Not every defective die is dead

Where the defect lands matters. A defect in one core may leave the other seven cores working. A defect in the shared region disables the whole die.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 235" role="img" aria-label="Three copies of the same die. No defect: sell as 8-core. Defect in one core: sell as 7-core. Defect in shared region: scrap." style="max-width:100%;height:auto;font-family:sans-serif">  
 <rect x="0" y="0" width="600" height="235" fill="`#ffffff`" />  
 <text x="300" y="22" text-anchor="middle" font-size="15" fill="`#111111`">One die layout, three outcomes (svg_diagram)</text>  
 <g stroke="`#222222`" stroke-width="2" fill="`#dbeafe`">  
 <rect x="20" y="40" width="160" height="32" fill="`#fde68a`" />  
 <rect x="220" y="40" width="160" height="32" fill="`#fde68a`" />  
 <rect x="420" y="40" width="160" height="32" fill="`#fde68a`" />  
 <rect x="20" y="72" width="40" height="64" /><rect x="60" y="72" width="40" height="64" /><rect x="100" y="72" width="40" height="64" /><rect x="140" y="72" width="40" height="64" />  
 <rect x="20" y="136" width="40" height="64" /><rect x="60" y="136" width="40" height="64" /><rect x="100" y="136" width="40" height="64" /><rect x="140" y="136" width="40" height="64" />  
 <rect x="220" y="72" width="40" height="64" /><rect x="260" y="72" width="40" height="64" /><rect x="300" y="72" width="40" height="64" fill="`#9ca3af`" /><rect x="340" y="72" width="40" height="64" />  
 <rect x="220" y="136" width="40" height="64" /><rect x="260" y="136" width="40" height="64" /><rect x="300" y="136" width="40" height="64" /><rect x="340" y="136" width="40" height="64" />  
 <rect x="420" y="72" width="40" height="64" /><rect x="460" y="72" width="40" height="64" /><rect x="500" y="72" width="40" height="64" /><rect x="540" y="72" width="40" height="64" />  
 <rect x="420" y="136" width="40" height="64" /><rect x="460" y="136" width="40" height="64" /><rect x="500" y="136" width="40" height="64" /><rect x="540" y="136" width="40" height="64" />  
 </g>  
 <g stroke="`#b91c1c`" stroke-width="4">  
 <path d="M310 94 L330 114 M330 94 L310 114" />  
 <path d="M490 46 L510 66 M510 46 L490 66" />  
 </g>  
 <g font-size="14" text-anchor="middle" fill="`#111111`">  
 <text x="100" y="61">shared region</text>  
 <text x="100" y="222">No defect: 8-core</text>  
 <text x="300" y="222">Core hit: 7-core</text>  
 <text x="500" y="222">Shared hit: scrap</text>  
 </g>  
</svg>

#### Binning: sell the partly working die

**Binning**, in this unit, means testing each die, sorting it by what still works, and selling partly working dies as a lesser product. Here, a die with one bad core has that core switched off and is sold as a 7-core chip.

```mermaid
flowchart TD
    T["Test each die"] --> S{"Shared region works?"}
    S -- "No" --> X["Scrap"]
    S -- "Yes" --> N{"How many bad cores?"}
    N -- "None" --> F["Sell as 8-core"]
    N -- "Exactly one" --> B["Switch it off and sell as 7-core"]
    N -- "Two or more" --> X
```

**Step 4: Find the chance that each region is clean.**

- One core: $p = e^{-0.2 \times 0.5} = e^{-0.1} \approx 0.905$
- Shared region: $s = e^{-0.4 \times 0.5} = e^{-0.2} \approx 0.819$

*Why:* each region is its own small target, and we treat defects in different regions as independent.

**Step 5: Find the chance of exactly one bad core.**

Suppose core number 1 is the bad one. That needs core 1 to be bad $(1-p)$ **and** the other seven to be clean $(p^7)$. Any of the 8 cores could be the bad one, and these 8 cases cannot happen together, so we add them:

$$
8 \times (1-p) \times p^7 = 8 \times 0.095 \times 0.497 \approx 0.378
$$

The shared region must also be clean: $0.378 \times 0.819 \approx 0.310$.

*Why:* independent requirements multiply, while separate ways of reaching the same result add.

**Step 6: Count the wafer.**

| Outcome | Dies out of 300 (average) |
| --- | --- |
| Sold as 8-core | $300 \times 0.368 \approx 110$ |
| Sold as 7-core | $300 \times 0.310 \approx 93$ |
| Scrap | about 97 |

The average cost per **sellable** die is now $\$10{,}000 / (110 + 93) \approx \$49$.

Look at the 190 dies that had a defect: about 93 of them, nearly half, are still sold.

**Step 7: Check the income, because the two products sell at different prices.** Say an 8-core sells for $120 and a 7-core for $90.

- Without binning: $110 \times \$120 = \$13{,}200$ per wafer.
- With binning: $\$13{,}200 + 93 \times \$90 = \$21{,}570$ per wafer.

*Why:* $49 is an average across both products. The income shows what the salvaged dies are worth, provided someone buys them.

#### Redundancy: build a spare

Now suppose customers will only buy a full 8-core chip. **Redundancy** means building spare circuits so that a working one can take the place of a broken one. We build **9 cores and need any 8**.

The die grows to 2.2 cm², so only 275 fit on the wafer. For simplicity, assume the wiring that swaps in the spare takes no extra area.

**Step 8: A die is sellable with zero or one bad core out of 9.**

$$
\underbrace{p^9}_{\text{none bad}} + \underbrace{9 \times (1-p) \times p^8}_{\text{one bad}} = 0.407 + 0.385 = 0.792
$$

Including the shared region: $0.792 \times 0.819 \approx 0.648$.

**Step 9: Find the cost.** $275 \times 0.648 \approx 178$ good dies, so $\$10{,}000 / 178 \approx \$56$.

*Why it wins here:* you lose 25 printed dies but gain about 68 sellable 8-core chips (178 instead of 110).

A real case: the PlayStation 3 processor was built with eight small helper cores but used only seven, so a die with one faulty helper could still ship. Memory chips commonly include spare rows of storage for the same reason.

|  | Binning | Redundancy |
| --- | --- | --- |
| What happens to a die with one bad core | Sold as a lesser product | Sold as the full product |
| Extra die area | None, if the cores were already there | Yes, for the spare |
| What you give up | Selling price | Some dies per wafer |

#### Back to break-even

Suppose designing the spare-core version costs an extra $2,000,000, paid once. It saves about $\$90.60 - \$56.10 = \$34.50$ per chip, so:

$$
\text{break-even volume} = \frac{\$2{,}000{,}000}{\$34.50} \approx 58{,}000 \text{ chips}
$$

If you expect to sell only 10,000 chips, the cheaper die does not repay the design work.

### Faded Example

> [!question] Fill the missing steps  
> A die has **4 identical cores** (0.5 cm² each) and a **shared region** (0.6 cm²). The wafer costs $8,000, there are 230 gross dies, and $D = 0.4$ per cm². A die with one bad core can be sold as a 3-core product.
>
> **Given:** total area is 2.6 cm². One core is clean with chance $p = e^{-0.2} \approx 0.819$. The shared region is clean with chance $s = e^{-0.24} \approx 0.787$. You may use $e^{-1.04} \approx 0.353$ and $p^3 \approx 0.549$.
>
> - **A.** Cost per printed die = ______
> - **B.** Number of flawless dies, and cost per flawless die = ______
> - **C.** Chance of a sellable 3-core die = ______
> - **D.** Average cost per sellable die with binning = ______

> [!check]- Answer & Why
>
> - **A.** $\$8{,}000 / 230 \approx \$35$. This ignores yield, so it is not the chip cost.
> - **B.** $230 \times 0.353 \approx 81$ dies, so $\$8{,}000 / 81 \approx \$99$. The whole 2.6 cm² must be clean.
> - **C.** $4 \times (1 - 0.819) \times 0.549 \times 0.787 \approx 0.313$. The 4 counts which core is bad, $p^3$ keeps the other three clean, and $s$ keeps the shared region clean. That gives about 72 dies.
> - **D.** $\$8{,}000 / (81 + 72) \approx \$52$. Both kinds of sellable die share the wafer bill.

### Boundary Conditions & Failure Modes

- **The shared region sets a ceiling.** Sparing or switching off cores cannot rescue a die whose shared region is broken. Sellable yield can never exceed $s$.
- **One spare covers one bad core.** A die with two bad cores is still lost in the designs above.
- **A clean factory makes spares less useful.** When $D$ is very low, there is little to rescue, but you still pay for the spare's area on every die.
- **Binning needs buyers.** A 7-core die that nobody wants earns nothing. If demand for the 7-core product exceeds the supply of damaged dies, a maker may switch off a core on a good die, which lowers its selling price without lowering its cost.
- **The design must support it.** Testing has to find the bad core, and the chip needs a way to disconnect or replace it.
- **This is not the finished-product cost.** Testing, cutting out the dies and packaging them (enclosing each in a protective case with connections) add more.
- **The estimate is only as good as the yield curve.** The next unit examines where the simple curve breaks.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Should you add the spare?  
> A product needs **6 working cores**. The wafer costs $12,000. The shared region is 0.3 cm² and each core is 0.2 cm².
>
| Design | Die area | Gross dies |
| --- | --- | --- |
| A: 6 cores | 1.5 cm² | 415 |
| B: 7 cores, any 6 needed | 1.7 cm² | 365 |
>
> **(a)** Find the cost per good die for each design when $D = 0.5$ per cm².  
> **(b)** Repeat for a cleaner factory with $D = 0.05$ per cm². Does your choice change?
>
> Values you may use:
>
|  | Whole die A | Shared region | One core | 6 cores all clean | 7 cores all clean |
| --- | --- | --- | --- | --- | --- |
| $D = 0.5$ | 0.472 | 0.861 | 0.905 | 0.549 | 0.497 |
| $D = 0.05$ | 0.928 | 0.985 | 0.990 | 0.942 | 0.932 |

> [!check]- Answer & Why  
> **(a) $D = 0.5$**
>
> - A: $415 \times 0.472 \approx 196$ good dies, so about **$61**.
> - B: $(0.497 + 7 \times 0.095 \times 0.549) \times 0.861 \approx 0.742$. Then $365 \times 0.742 \approx 271$ good dies, so about **$44**.
>
> **(b) $D = 0.05$**
>
> - A: $415 \times 0.928 \approx 385$ good dies, so about **$31**.
> - B: $(0.932 + 7 \times 0.010 \times 0.942) \times 0.985 \approx 0.983$. Then $365 \times 0.983 \approx 359$ good dies, so about **$33**.
>
> **The choice flips.** At high defect density, the spare rescues enough dies to repay its area. In the cleaner factory, A already yields about 93%, so there is little left to rescue and losing 50 printed dies costs more. A saving from redundancy holds only for a stated defect density.

> [!question] 2. Transfer: check the pitch  
> A company makes a chip for factory cameras. The die is 2.0 cm². Of this, 1.2 cm² is circuitry that exists only once, and 0.8 cm² is repeated blocks. $D = 0.5$ per cm². The pitch says: "Our switch-off blocks will lift sellable yield from 37% to 90%."
>
> Is this possible? Use $e^{-0.6} \approx 0.549$.

> [!check]- Answer & Why  
> **No, not with these numbers.** The single-copy circuitry is clean with chance $e^{-1.2 \times 0.5} = e^{-0.6} \approx 0.549$. Even if **every** defect in the repeated blocks could be tolerated, at most about 55% of dies could be sold.
>
> The 37% starting figure is consistent with $e^{-1}$, but the 90% target is above the ceiling. To reach it, the company would need something else to change, such as a lower defect density, less single-copy area, or spares for some of that circuitry.

### Retention Anchors

**Decision triggers**

- You hear "cost per chip": ask whether it means per printed die, per flawless die or per sellable die.
- You hear "spare" or "redundant": count the extra area and the lost gross dies, then count the rescued dies.
- You hear "switch off" or "cut-down version": ask what the lesser product sells for and who buys it.

**Invariants**

- Cost per sellable die = wafer price ÷ sellable dies per wafer.
- Sellable yield cannot exceed the chance that the unprotected region is clean.
- A one-time design cost is repaid only with enough volume.

**Error traps**

| Trap | Correction |
| --- | --- |
| Wafer price ÷ all printed dies | Divide by the dies you can sell |
| "Any defect means scrap" | Location matters, and spares or binning can save the die |
| "A spare always lowers cost" | It can raise cost when defects are rare |
| Treating the binned average as the value of each chip | Work out income separately for each product |
