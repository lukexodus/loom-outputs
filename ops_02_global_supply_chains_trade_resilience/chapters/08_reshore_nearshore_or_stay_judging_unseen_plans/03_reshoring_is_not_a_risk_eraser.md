## Reshoring Is Not a Risk Eraser

### Advance Organizer

**Where this fits:** You can already price a location with total cost of ownership (TCO) and find the tariff at which home and offshore costs tie. This unit asks what that comparison can miss: **what a move does to the chance and size of a supply failure.**

**Three refreshers:**

- **Diamond:** two suppliers that both depend on one source behave like one supplier when that source fails.
- **Chokepoints:** a flood, a blocked strait, or an export control can hit many flows at once.
- **Survive vs. recover:** if time-to-recover exceeds time-to-survive, the difference is your exposure gap.

**New ideas:** domestic concentration, inherited upstream dependencies, and ramp-up fragility.

> [!question] Entry Prediction  
> A firm buys from three overseas assemblers. It proposes one new plant at home instead. Ordinary yearly cost is slightly lower, and delivery falls from weeks to days. Does disruption risk fall, rise, or can you not tell? Name the fact you would ask for first.

> [!check]- Answer & Why  
> **You cannot tell yet.** Cost and delivery speed do not show how many independent paths can still supply you. Ask what happens if the one new plant stops: how long can you keep selling, and how long until it recovers? Then ask which imported inputs it still needs.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: empty shelves, home-made product

In 2021, more than 98 percent of US infant formula consumption was supplied by domestic production. There were only three major domestic producers. [cato](https://www.cato.org/blog/ftc-gets-2/3-infant-formula-crisis-right)[fda](https://fda.gov/media/168059/download)

In February 2022, Abbott recalled products and halted its Sturgis, Michigan plant over contamination concerns. Flooding in the area prolonged the pause, and a widespread shortage followed. Before the shutdowns, Sturgis had produced about one-fifth of US supply. Pandemic strain and panic buying also added pressure. [fda usda and congress should address vulnerabilities in the infant formula market to mitigate future shortages says new report +2](https://www.nationalacademies.org/news/fda-usda-and-congress-should-address-vulnerabilities-in-the-infant-formula-market-to-mitigate-future-shortages-says-new-report)

No ocean crossing had to fail. Imports also could not easily fill the hole, because formula is not widely traded across borders, and US trade and regulatory barriers were part of the reason. [usitc](https://usitc.gov/sites/default/files/publications/332/executive_briefings/ebot_us_infant_formula_shortage_and_supply_and_trade_dynamics.pdf)

#### Worked example: Harbor Pumps

Harbor Pumps (an invented firm) needs about 2,000 pump control boards a week, or 100,000 a year. A week with no boards loses $500,000 of margin. Each board uses one special chip from a single fab (chip factory) in Taiwan.

- **Offshore plan:** assemblers in Vietnam, Malaysia, and Thailand each supply one third. None has spare capacity.
- **Reshored plan:** one plant in Ohio supplies everything.
- **Both plans** hold 4 weeks of finished boards and 4 weeks of chips.

<!-- tapestry-visual:start id=ch08.it03.v1 -->
![Left, three overseas assemblers reach the shelves by several routes. Right, one domestic plant supplies the same shelves alone. Both plans depend on one overseas chip factory.](Attachments/ch08_it03_v1.jpg)
*Harbor Pumps: the reshored plant is closer to the shelves, but it stands alone and still needs the same imported chip.*
<!-- tapestry-visual:end id=ch08.it03.v1 -->

The right-hand picture feels safer because the road to the shelves is short. Test that feeling one step at a time.

#### Step 1: Compare ordinary costs

| Per board | Offshore | Ohio |
| --- | --- | --- |
| Unit price | $41.00 | $48.00 |
| TCO, before disruptions | $52.00 | $51.50 |

The **lowest unit price is not the lowest TCO**. Offshore wins on price, but duty, freight, carrying cost, and other added lines leave Ohio $0.50 cheaper. That is $50,000 a year. These figures describe a fully running Ohio plant.

#### Step 2: Stress each plan

Three invented hazards, with chance per year and time-to-recover:

| Hazard | Chance | Recovery |
| --- | --- | --- |
| Fire or flood stops an assembly site | 0.05 per site | 12 weeks |
| West Coast port shutdown blocks Vietnam and Malaysia arrivals (Thailand lands in the East) | 0.10 | 9 weeks |
| The chip fab stops shipping | 0.02 | 20 weeks |

- **One offshore site stops.** One third of supply is missing. Four weeks of boards cover that gap for $4 \div \tfrac13 = 12$ weeks. No shortage.
- **Port shutdown.** Two thirds is missing. The buffer lasts $4 \div \tfrac23 = 6$ weeks. The remaining 3 weeks cost $3 \times \tfrac23 \times \$500{,}000 = \$1{,}000{,}000$.
- **Ohio plant stops.** All supply is missing. Survival is 4 weeks, so the 8-week gap costs $4,000,000.
- **Chip fab stops.** Either plan survives 8 weeks (finished boards plus chips). The 12-week gap costs $6,000,000.

Multiply each loss by its chance to get the expected yearly loss. We ignore events that overlap, and treat Ohio's many truck routes as a negligible risk for this example.

#### Step 3: Sort what the move did

| Hazard | Offshore per year | Ohio per year | The move... |
| --- | --- | --- | --- |
| Port shutdown on finished boards | $100,000 | $0 | **removes** it |
| Chip fab stops | $120,000 | $120,000 | **keeps** it |
| Loss of an assembly site causes shortage | $0 | $200,000 | **creates** it |
| **Total** | **$220,000** | **$320,000** |  |

#### Step 4: Put it together

- Offshore: $100{,}000 \times \$52 + \$220{,}000 = \$5{,}420{,}000$
- Ohio: $100{,}000 \times \$51.50 + \$320{,}000 = \$5{,}470{,}000$

Ohio saves $50,000 in ordinary cost but adds $100,000 in expected disruption loss. It comes out **$50,000 worse**, even before counting its startup year.

#### Faded example: "Deliveries are short now, so cut stock"

Ohio proposes holding 2 weeks of finished boards instead of 4. Chip stock stays at 4 weeks.

**Given:** survival for a chip cutoff falls to 6 weeks. The gap is 14 weeks, the loss is $7,000,000, and the expected loss rises from $120,000 to **$140,000**.

> [!question] Your turn
>
> 1. Find the new expected yearly loss from an Ohio plant stoppage.
> 2. The cut removes 4,000 boards of stock, worth $48 each, at a 25% yearly carrying rate. Is it worth it?

> [!check]- Answer & Why
>
> 1. The gap is $12 - 2 = 10$ weeks, a $5,000,000 loss. At 0.05, that is **$250,000**, up $50,000.
> 2. Carrying savings are $4{,}000 \times \$48 \times 0.25 = \$48{,}000$. Added expected loss is $\$20{,}000 + \$50{,}000 = \$70{,}000$. The cut is **$22,000 a year worse**.
>
> **Why it matters:** a "kept" risk can still grow. The chip hazard is the same, but less stock makes its consequences larger.

#### Abstract: the invariant rule

> **A move changes only the parts of the network it touches. Sort each hazard into removed, kept, or created (including newly made harmful), then recheck its size in the new network.**

If everything else is equal:

$$
\text{Change in expected loss} = \text{created} - \text{removed} + \text{change in kept}
$$

At equal buffers, Harbor's change is $\$200{,}000 - \$100{,}000 + 0 = +\$100{,}000$.

---

### First-Principles Mechanism & Misconceptions

#### Domestic concentration: "home" is a location, not a count

**Domestic concentration** means supply depends heavily on a few firms, plants, or places inside one country.

At the assembly tier, Harbor's Herfindahl–Hirschman Index (HHI) rises from about 3,333 to 10,000. The effective number of sources falls from 3 to 1. Proximity does not change that arithmetic.

The reason is causal. When independent sites fail separately, one event takes only a slice of supply, and a buffer can stretch across that slice. With one site, one event takes everything.

**Boundary:** three sites count as three only for hazards they do not share. Harbor's two West Coast routes showed that "spread" offshore suppliers can still fail together.

#### Inherited upstream dependencies: the inputs move with you

An **inherited upstream dependency** is a supplier, material, or route that the relocated operation still relies on. Moving assembly moves one node. It does not automatically move the nodes feeding it. Trace the bill of materials upstream to find them.

> [!question] Predict: who bears this loss?  
> Ohio buys chips **FCA Taipei airport, Incoterms 2020**. The supplier clears them for export and hands them to Ohio's carrier at the named place. They are destroyed during a transfer on the way. The plant manager says, "We're a US plant buying for US production. The supplier must replace them." Is that right?

> [!check]- Answer & Why  
> **Not under FCA.** Risk passed to the buyer at handover to its carrier. Ohio bears the loss between the parties, and should look to its cargo insurance or a claim against the carrier (subject to liability limits). Title is a separate contract question.
>
> Reshoring assembly did not bring the input's risk-transfer point home. Its purchase terms did that job, or in this case did not.

#### Misconception: "A domestic chain has no chokepoints"

> [!question] Predict  
> If every supplier, truck, and customer is in one country, can one narrow passage or site still stop the flow?

> [!check]- Answer & Why  
> **Yes.**
>
> - **Refute:** the 2024 collapse of Baltimore's Francis Scott Key Bridge blocked the port's main shipping channel for weeks. A 2021 cyberattack halted the Colonial Pipeline, a major US fuel route. Hurricane Helene destroyed bridges that gave access to Baxter's North Carolina plant.
> - **Repair:** a chokepoint is anything many flows must pass through with no quick substitute. National borders do not define it. Check home roads, ports, pipelines, power, water, software, and sites. [m.washingtontimes.com](https://m.washingtontimes.com/news/2024/oct/7/us-hospitals-high-and-dry-on-iv-fluids-after-major/)

#### Misconception: "Two domestic suppliers solve it"

```mermaid
flowchart LR
  X["One imported chip fab"] --> A["Home assembler A"]
  X --> B["Home assembler B"]
  A --> H["Harbor Pumps"]
  B --> H
```

> [!question] Predict  
> Harbor adds a second Ohio assembler. What happens to its exposure if the chip fab stops?

> [!check]- Answer & Why
>
> - **Refute:** adding the assembler alone changes nothing about this hazard. Both lose chips from the same event.
> - **Repair:** dual sourcing protects against failures the two suppliers do not share. A common chip needs its own answer: a longer chip buffer, a qualified alternative, reserved capacity that is truly independent, or a design that accepts substitutes.

#### Ramp-up fragility: a new plant is not yet a mature plant

**Ramp-up fragility** is the extra chance of shortfall while a new operation is still becoming reliable. Three things must be built:

- **Skills:** people must learn to run, repair, and troubleshoot the process.
- **Yield:** the share of started units that come out usable often begins low and improves as faults are found.
- **Supplier base:** nearby firms for parts, tooling, and repairs may be missing or unqualified.

A real semiconductor case: in 2023, TSMC pushed its first Arizona plant's production back to 2025, having struggled to find enough skilled workers. Money and a building do not instantly create capability. [datacenterdynamics](https://www.datacenterdynamics.com/en/news/tsmc-delays-40bn-chip-fab-in-arizona-due-to-skilled-worker-shortage)

> [!question] Faded example: Ohio's first year  
> Ohio starts 2,100 boards a week. Mature yield is 96%, giving 2,016 good boards. During ramp-up, yield is only 80%.
>
> **Given:** good output is $2{,}100 \times 0.80 = 1{,}680$, so the weekly shortfall against 2,000 is **320 boards**.
>
> Harbor builds 6,400 *extra* boards for ramp-up. Yield stays at 80% for 30 weeks, then jumps to 96%. How many boards are short, and what margin is lost at $250 each?

> [!check]- Answer & Why  
> The stock lasts $6{,}400 \div 320 = 20$ weeks. The shortage lasts 10 weeks: $10 \times 320 = 3{,}200$ boards, or **$800,000** of lost margin.
>
> Using the 4-week disruption buffer instead would leave less protection against a fire or chip cutoff, just when the new plant is weakest. Ramp stock and disruption stock do different jobs.

---

### Contrasting Cases

| Case | What looks reassuring | What matters underneath | Verdict |
| --- | --- | --- | --- |
| **Baxter, 2024 (real)** | Large US plant | It made 60% of the country's IV solutions (fluids given into a vein) and was shut by Helene flooding | Domestic and highly concentrated |
| **Harbor reshoring** | Short delivery route | Three assemblers become one; chip stays imported | Expected disruption risk rises |
| **Reshoring that helps (invented)** | Two home plants replace one plant behind a strait | Separate flood and power zones, spare capacity, independent input sources | Likely lower risk, after checking ramp-up |
| **Non-example: a new US distributor** | US invoice, delivery DDP (seller pays duty and bears risk to destination) | The same overseas factory makes the goods | **Not reshoring:** contract duties changed, production did not move [aha](https://www.aha.org/special-bulletin/supply-chain-updates-following-temporary-closure-baxters-plant-north-carolina-due-hurricane-helene) |

The third row matters. Reshoring is neither automatically safer nor automatically riskier. Its result depends on the **network you end up with**.

Also separate *where* from *who*. Reshoring changes location. Make-or-buy changes whether your firm or a supplier does the work. Doing both at once stacks new-site and new-capability problems.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Why can removing an ocean leg still raise total disruption risk?

> [!check]- Answer & Why  
> Removing one hazard says nothing about the others. The move may keep imported inputs and add a single plant whose failure stops all supply. Ramp-up adds further exposure. Compare what is removed, kept, and created, including any change in the size of kept risks.

> [!question] 2. Discrimination  
> Which move most clearly *reduces* concentration at the final production stage?
>
> - A. One overseas plant → one home plant
> - B. Three separate overseas plants → one home plant
> - C. One overseas plant → two separate home plants with equal shares, both using one imported ingredient
>
> What risk remains in that option?

> [!check]- Answer & Why  
> **C.** Final-stage HHI falls from 10,000 to 5,000. The imported ingredient remains a shared dependency. A leaves the count at one, and B raises concentration. Lower concentration at one tier does not prove lower total risk.

> [!question] 3. Novel transfer  
> A drug maker would replace four independent overseas plants (equal shares, no spare capacity) with one plant in Texas. It holds 6 weeks of tablets in both plans. A site outage has a 0.04 yearly chance per site and lasts 16 weeks. A full week without supply loses $200,000.
>
> The move avoids $30,000 a year of expected shipping loss and saves $40,000 a year in ordinary TCO. The one imported active ingredient is unchanged, with the same stock and risk. Ignoring ramp-up, is the move better?

> [!check]- Answer & Why
>
> - **Offshore outage:** 6 weeks of stock covers a one-quarter gap for 24 weeks, longer than 16. No shortage.
> - **Texas outage:** the gap is $16 - 6 = 10$ weeks, or $2,000,000. Expected loss is **$80,000** a year.
> - **Removed:** $30,000. **Kept:** ingredient risk. **Created:** $80,000.
> - **Net:** $\$40{,}000 + \$30{,}000 - \$80{,}000 = -\$10{,}000$.
>
> The move is **$10,000 a year worse** before ramp-up. Expected value also hides the severity: one Texas outage can cost $2,000,000.

> [!question] 4. Spiral link: the ten-minute fire  
> A manager says, "Ericsson suffered in 2000 because its chip fire happened abroad. Domestic supply would have solved it." Challenge the claim.

> [!check]- Answer & Why  
> The fire was at a Philips chip plant in Albuquerque, New Mexico. To a US buyer, that plant would have been domestic. The contrast with Nokia turned on noticing the problem, responding quickly, and finding other supply. Ericsson had little alternative for key chips. Distance from home was not the protection.

> [!question] 5. Survive vs. recover  
> A new home plant has a 5-week time-to-survive and a 14-week time-to-recover. Name the gap and two different kinds of protection.

> [!check]- Answer & Why  
> The gap is **9 weeks**. A larger buffer lengthens survival. Independent backup or reserved capacity supplies part of demand during recovery. A design that accepts substitute parts may help if the failure is a part shortage. Check that each protection does not depend on the same failed node, and include its yearly cost.

---

### Retention Anchors

**Primitives**

- **Domestic concentration:** few independent sources, even though they are at home.
- **Inherited upstream dependencies:** inputs and routes the moved operation still needs.
- **Ramp-up fragility:** immature skills, yield, and supplier base can cut output.

**Causal edges**

- Fewer independent sites → one event removes more supply → shorter time-to-survive for a given buffer.
- Moving one stage → upstream links remain unless they also change.
- Shorter delivery → temptation to hold less stock → kept risks can grow.
- New plant → learning period → possible shortage even without a disaster.

**Refuted misconceptions**

- "Lowest unit price means lowest TCO." Added costs can reverse the ranking.
- "Reshoring automatically lowers risk." It can remove, keep, and create risks.
- "Domestic chains have no chokepoints." One plant, bridge, or pipeline can be one.
- "Dual sourcing removes correlated risk." Not when both suppliers share a source.

**One-line habit:** before accepting "it's closer," ask **what goes away, what comes along, what is new, and whether you can survive until recovery.**
