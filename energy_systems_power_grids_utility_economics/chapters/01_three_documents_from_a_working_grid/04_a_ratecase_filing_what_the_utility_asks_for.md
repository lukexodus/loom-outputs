## A Rate-Case Filing: What the Utility Asks For

### Advance Organizer

A notice arrives with your electricity bill: your power company wants to collect more money. This unit teaches you to find three things in such a document:

1. **How much more** money is requested.
2. **What** it is said to be for.
3. What a **typical bill** would become.

**What you already have:**

- From *Costs, Choices and Incentives*: some costs stay put as output changes (fixed), others move with it (variable). Choosing one use of money gives up another (opportunity cost), and rules change what people want to do (incentive).
- From *From Power Plant to Wall Socket*: generation makes electricity, transmission and distribution lines carry it, and your appliances are the load.

**New in this unit:** regulated utility and commission, rate case, and requested revenue and bill impact.

> [!question] Entry Prediction  
> A power company asks to collect $80 million more per year, which is 10% more than now. Commit to an answer for each, with one reason:
>
> 1. Who decides whether prices change?
> 2. How much of the $80 million is meant as profit for investors: all of it, about half, or less than a quarter?

> [!check]- Answer & Why
>
> 1. For a regulated utility, a public **commission** decides. The company can only ask.
> 2. In the case below, **less than a quarter** (22.5%). The money requested is money *collected*, and much of it is meant to pay for equipment, interest, taxes, repairs and wages. The share differs from case to case, so read the lines each time.

### Concrete-to-Abstract Model

#### The notice

*Harbor Valley Electric is a made-up company, with round numbers chosen for practice.*

> **Notice to customers.** Harbor Valley Electric asks the commission to let it collect **$880 million** per year. Current prices collect **$800 million** per year.

| What the added money is for | Added per year |
| --- | --- |
| New poles and wires: paying back their cost, a slice each year | $14 M |
| New poles and wires: interest to lenders | $8 M |
| New poles and wires: return to investors | $10 M |
| Higher return on money investors already put in | $8 M |
| Income tax on the added return | $5 M |
| Storm repair and tree trimming | $22 M |
| Wages and materials | $13 M |
| **Total added** | **$80 M** |

| Household price list (also called a **tariff**) | Now | Proposed |
| --- | --- | --- |
| Fixed charge per month | $12 | $18 |
| Price per kilowatt-hour (kWh) used | $0.14 | $0.15 |
| Typical household use per month | 600 kWh | 600 kWh |

#### Why someone has to approve this

Running a second set of poles and wires down every street would repeat a very large fixed cost. So one company is usually given an area to serve, and households there cannot take their wire service elsewhere. A seller whose customers cannot leave has an incentive to charge more.

- A **regulated utility** is a company that supplies an essential service in its area and needs official approval for its prices.
- The **commission** is the public body that gives or refuses that approval. Its name differs by place, such as Public Utilities Commission or Energy Regulatory Commission.

Which parts of the electricity business are price-regulated also differs by place. This unit is about the parts that are.

#### The process

A **rate case** is the formal proceeding in which a utility asks to change its prices and must support the request with evidence. A *rate* is simply a price, such as $0.14 per kWh.

```mermaid
flowchart TD
    A["Utility files request: amount, reasons, prices"] --> B["Commission staff and other parties question the evidence"]
    C["Customers comment"] --> B
    B --> D{"Commission decides"}
    D -->|"approve all or part"| E["New prices appear on bills"]
    D -->|"reject"| F["Old prices stay"]
```

#### The pattern in every filing

**Requested revenue** is the total money per year the utility asks to be allowed to collect. *Revenue* means all money coming in, before any costs are paid. **Bill impact** is how a particular customer's bill would change.

$$
\text{requested increase} = \text{requested revenue} - \text{current revenue}
$$

$$
\text{monthly bill} = \text{fixed charge} + (\text{price per kWh} \times \text{kWh used})
$$

The second formula fits this simple price list. Real bills often have more lines, but the method is the same: price every line before and after.

### Worked → Faded Practice + Misconception Repair

#### Worked example: Harbor Valley

**Step 1. How much more?**

$$
\$880\text{ M} - \$800\text{ M} = \$80\text{ M per year}, \qquad \frac{80}{800} = 10\%
$$

*Why:* divide by the **current** amount, because the question is how much bigger the total becomes than it is today.

**Step 2. What for?**

- Check that the lines add up: $14+8+10+8+5+22+13 = 80$.
- New poles and wires: $14+8+10 = \$32$ M.
- Return to investors: $10+8 = \$18$ M, and $18/80 = 22.5\%$.

*Why:* a heading such as "grid improvements" can bundle several kinds of money. Splitting them shows who is meant to receive each part.

**Step 3. What happens to a typical bill?**

- Now: $\$12 + (\$0.14 \times 600) = \$12 + \$84 = \$96$
- Proposed: $\$18 + (\$0.15 \times 600) = \$18 + \$90 = \$108$
- Change: $\$12$ per month, and $12/96 = 12.5\%$

*Why the answer is not 10%:* the 10% describes all money from all customers. Households, shops and factories can be assigned different shares of the increase, and each price list can change in a different way.

**Step 4. Say it in one sentence.**

Harbor Valley *asks* for $80 M more per year (10\%), with $18 M of it as investor return, and a household using 600 kWh would pay $108 instead of $96.

#### Faded step: your turn

> [!question] The same notice, two other households  
> Fill in the blanks. Then explain why the percentages differ.
>
| Monthly use | Bill now | Proposed bill | Percent change |
| --- | --- | --- | --- |
| 200 kWh | 12 + (0.14 × 200) = ___ | ___ | ___ |
| 1,200 kWh | ___ | ___ | ___ |

> [!check]- Answer & Why
>
| Monthly use | Bill now | Proposed bill | Percent change |
| --- | --- | --- | --- |
| 200 kWh | $40 | $48 | +20% |
| 1,200 kWh | $180 | $198 | +10% |
>
> **Why:** the fixed charge rises $6 however little you use. On a small bill that $6 weighs heavily; on a large bill it weighs less. A "typical bill" describes **one level of use**, so compare it with your own kWh before assuming it applies to you.

#### Misconception 1: "A regulated utility sets its own prices."

It **proposes** prices. The commission decides. A real case from Colorado: Black Hills, an electric utility, filed in June 2024 for about $37 million more per year. It later cut its own figure to about $25 million, and the commission's March 2025 decision allowed about $17 million, less than half of the first request. [puc.colorado.gov](https://puc.colorado.gov/black-hills-electric-rate-case)

Do not swing to the opposite error. The utility still chooses when to file and what to propose, and it usually knows its own costs better than anyone reviewing them. In many places, some costs (often fuel) can also move bills between rate cases, using formulas approved in advance.

#### Misconception 2: "The whole increase is extra profit."

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 245" role="img" aria-label="The 80 million dollar increase sits on top of 800 million dollars of current revenue. Of the 80 million, 18 million is investor return." font-family="sans-serif" font-size="12">  
 <title>Where Harbor Valley's requested increase would go (svg_diagram)</title>  
 <rect x="0" y="0" width="680" height="245" fill="`#ffffff`" />  
 <text x="40" y="24" fill="`#111111`" font-size="14" font-weight="bold">Where the requested increase would go (svg_diagram)</text>  
 <rect x="40" y="40" width="545.5" height="28" fill="`#d1d5db`" stroke="`#374151`" />  
 <rect x="585.5" y="40" width="54.5" height="28" fill="`#fbbf24`" stroke="`#374151`" />  
 <text x="312" y="59" text-anchor="middle" fill="`#111111`">$800 M collected now</text>  
 <text x="612" y="59" text-anchor="middle" fill="`#111111`">+$80 M</text>  
 <line x1="585.5" y1="68" x2="40" y2="170" stroke="`#9ca3af`" stroke-dasharray="4 3" />  
 <line x1="640" y1="68" x2="640" y2="170" stroke="`#9ca3af`" stroke-dasharray="4 3" />  
 <g stroke="`#374151`">  
 <rect x="40" y="170" width="105" height="30" fill="`#bfdbfe`" />  
 <rect x="145" y="170" width="60" height="30" fill="`#ddd6fe`" />  
 <rect x="205" y="170" width="75" height="30" fill="`#f87171`" />  
 <rect x="280" y="170" width="60" height="30" fill="`#f87171`" />  
 <rect x="340" y="170" width="37.5" height="30" fill="`#e5e7eb`" />  
 <rect x="377.5" y="170" width="165" height="30" fill="`#bbf7d0`" />  
 <rect x="542.5" y="170" width="97.5" height="30" fill="`#fde68a`" />  
 </g>  
 <g text-anchor="middle" fill="`#111111`">  
 <text x="92" y="190">$14 M</text>  
 <text x="175" y="190">$8 M</text>  
 <text x="242" y="190">$10 M</text>  
 <text x="310" y="190">$8 M</text>  
 <text x="359" y="190">$5 M</text>  
 <text x="460" y="190">$22 M</text>  
 <text x="591" y="190">$13 M</text>  
 <text x="92" y="217">payback</text>  
 <text x="175" y="217">interest</text>  
 <text x="242" y="217">return</text>  
 <text x="242" y="232">(new)</text>  
 <text x="310" y="217">return</text>  
 <text x="310" y="232">(old)</text>  
 <text x="359" y="217">tax</text>  
 <text x="460" y="217">storms, trees</text>  
 <text x="591" y="217">wages, etc.</text>  
 <text x="272" y="154" font-weight="bold">investor return: $18 M (22.5%)</text>  
 </g>  
 <path d="M205 167 L205 161 L340 161 L340 167" fill="none" stroke="`#111111`" stroke-width="1.5" />  
</svg>

Only the red blocks are intended as investors' profit. It exists because investors could have put their money somewhere else. That is their opportunity cost, and without a return they would have little reason to supply it.

"Intended" matters. If actual costs or sales differ from what was expected, actual profit will differ too.

**A warning to carry forward.** A return on invested money does not by itself reward spending that money carefully. If the allowed return is higher than what investors require, a utility earns more by getting approval for more equipment, even where a cheaper fix might work. That is an incentive the commission has to watch, and a later unit examines it.

### Exit Check (Production & Transfer)

> [!question] A filing you have not seen  
> *Made-up company.* Cedar Plains Power collects $500 M per year and asks for $540 M.
>
| Added money is for | Per year |
| --- | --- |
| New equipment: paying back its cost | $9 M |
| New equipment: interest | $6 M |
| New equipment: return to investors | $7 M |
| Income tax on that return | $2 M |
| Storm repair | $10 M |
| Wages and materials | $6 M |
>
> The household fixed charge stays at $10. The price rises from $0.12 to $0.13 per kWh. Typical use is 750 kWh a month.
>
> 1. State the requested increase in dollars and percent.
> 2. How much is investor return, and what share of the increase is it?
> 3. What does the typical bill become?
> 4. A neighbor says, "They just raised our bills 8% to pocket $40 million." Correct this.
> 5. In two or three sentences, explain *why* a commission is involved at all.

> [!check]- Answer & Why
>
> 1. $540 - 500 = \$40$ M per year, and $40/500 = 8\%$.
> 2. $7 M, which is $7/40 = 17.5\%$. The $2 M of tax goes to the government, not to investors.
> 3. Now: $10 + (0.12 \times 750) = \$100$. Proposed: $10 + (0.13 \times 750) = \$107.50$. That is $7.50 more, or 7.5%.
> 4. There are three errors. **"Raised":** this is a request, and the commission may cut or reject it. **"Pocket $40 million":** $40 M is added revenue, of which $7 M is intended as investor return. **"Our bills 8%":** 8% is the overall figure; a 750 kWh household would see 7.5%, and other levels of use would see other percentages.
> 5. A strong answer links these causes: duplicate wires would be very costly → one company serves the area → customers cannot switch → the company has an incentive to overcharge → a public body checks the price while still allowing enough money to run and pay for the system.

### Retention Anchors

**Core primitives**

- **Regulated utility:** supplies an essential service and needs approval for its prices.
- **Commission:** the public body that approves, reduces or rejects them.
- **Rate case:** the formal, evidence-based request and decision.
- **Requested revenue:** total money per year asked for, not profit.
- **Bill impact:** the change for a stated customer at a stated level of use.

**Causal edges**

- Customers cannot switch → outside approval of prices is needed.
- Utility files → others examine → commission decides → bills change (or do not).
- Higher fixed charge → larger percentage rise for low-use households.

**Boundary conditions**

- Requested is not approved.
- Overall percent is not your percent.
- "Return to investors" is one part of the increase, and may appear on more than one line.
- Some costs can change bills between rate cases.

**Your three-question habit:** *How much more? For what? What happens to a bill, and at what level of use?*

**Next:** who does what on a working grid.
