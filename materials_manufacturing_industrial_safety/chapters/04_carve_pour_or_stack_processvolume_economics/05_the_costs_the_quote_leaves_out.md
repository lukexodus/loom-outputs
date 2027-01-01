## The Costs the Quote Leaves Out

### Advance Organizer

**Where you are:** Chapter 4 is about choosing whether to carve, pour or stack a part.

- **Crossover volume:** a mold pays for itself once the quantity exceeds the tooling premium divided by the saving per part.
- **3D printing:** its machine time is paid again for every part, and adding printers adds capacity without making each part much cheaper.

**The problem solved here:** a supplier's quote prices *their process*. You are paying for *usable parts, of the right design, by a certain date*. This unit closes that gap with three ideas:

1. **Material utilization:** how much of what you buy ends up in the part.
2. **Secondary finishing operations:** the extra work needed before the part can be used.
3. **Lead time and design-change risk:** how long you wait, and what it costs if the design changes after you commit.

> [!question] Entry Prediction  
> You need 400 aluminium pump covers. A **casting** (metal poured into a mold) is quoted at $6,000 for the mold plus $5 per part. **Machining** (cutting each cover from a solid block) is quoted at $500 setup plus $22 per part.
>
> Which would you order? Name one cost, missing from these quotes, that could reverse your choice.

> [!check]- Answer & Why  
> On the quotes alone, casting wins:
>
> - Casting: $6000/400 + 5 = \$20.00$ per part
> - Machining: $500/400 + 22 = \$23.25$ per part
>
> After the missing costs are added below, **machining** wins. Wasted metal is *not* the reason, since it favors casting. Finishing work narrows casting's lead, and the risk of a design change reverses it.

---

### Concrete-to-Abstract Model

#### Concrete: two routes to the same cover

The finished cover weighs 0.5 kg.

- **Machining** starts with a 2.5 kg block. A cutting tool removes 2.0 kg as shavings, called *chips*.
- **Casting** uses 0.75 kg of metal. The rough part comes out with a stub where the metal flowed in, a face that is not flat enough to seal, and no threaded holes.

<!-- tapestry-visual:start id=ch04.it05.v1 -->
![Two routes to a pump cover. Machining turns a large block into the cover and leaves a large pile of chips. Casting starts near the final shape and leaves only a small amount of trimmed metal, but still needs holes and a flat face cut.](Attachments/ch04_it05_v1.jpg)
*Same finished cover, very different amounts of metal bought and thrown away.*
<!-- tapestry-visual:end id=ch04.it05.v1 -->

#### Representational: what feeds the true cost

```mermaid
flowchart TD
    Q["Quote: setup or tooling, plus price per part"] --> T["Full unit cost"]
    M["Metal or plastic bought, minus scrap resold"] --> T
    S["Finishing steps and their holders"] --> T
    R["Chance of design change x cost to change"] --> T
    T --> D{"Can this route deliver by the date?"}
    D -->|Yes| K["Compare and choose"]
    D -->|No| B["Price a stopgap for early parts, or drop the route"]
    B --> K
```

#### Abstract: the three ideas

**1. Material utilization.** Aerospace manufacturers call the ratio of bought to used material the **buy-to-fly ratio**: kilograms bought for each kilogram that actually flies.

$$
\text{buy-to-fly} = \frac{\text{mass bought}}{\text{finished mass}} \qquad \text{utilization} = \frac{\text{finished mass}}{\text{mass bought}}
$$

Machining the cover has a buy-to-fly of $2.5/0.5 = 5$ (20% utilization). Casting has $0.75/0.5 = 1.5$ (about 67%). Waste can often be resold as scrap, but for much less than you paid.

**2. Secondary finishing operations** are steps after the main shaping process: trimming stubs, drilling holes, cutting threads into them (*tapping*), flattening a sealing face, or shaving off ragged edges (*deburring*). Some need a **fixture**, a custom holder that clamps every part in the same position. A fixture is a fixed cost.

**3. Lead time** is the wait from order to first usable parts. **Design-change risk** is the money you stand to lose if the design changes after you have paid for something specific to it, such as a mold. To budget for it:

$$
\text{allowance} = \text{chance of change} \times \text{cost if it happens}
$$

This allowance is an average over many similar projects. On any one project you pay either nothing or the whole change cost.

#### The invariant

> Compare what it costs to get **N usable parts by the date**, not what it costs to run the process.

$$
\text{full unit cost} = \frac{\text{fixed costs} + \text{change allowance}}{N} + \text{process} + \text{net material} + \text{finishing}
$$

The last three terms are per part. Lead time is checked separately, because a cheap part that arrives too late may be no use at all.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the pump cover, 400 units

All prices are illustrative. Aluminium costs $8/kg and chips or trimmings resell at $2/kg.

| Item | Casting | Machining |
| --- | --- | --- |
| Mold or setup | $6,000 | $500 |
| Process price per part | $5 | $22 |
| Metal bought per part | 0.75 kg | 2.5 kg |
| Finishing per part | $9 | $1 (deburr) |
| Finishing fixture | $900 | none |
| Cost of a design change | $6,000 (new mold) | $250 (new program) |
| Time to first parts | 8 weeks | 2 weeks |

The team judges the chance of a design change to be 40%.

**Step 1: find net material cost.** *Why:* you pay for everything bought and recover only the scrap value of what is removed.

- Casting: $0.75 \times 8 - 0.25 \times 2 = \$5.50$
- Machining: $2.5 \times 8 - 2.0 \times 2 = \$16.00$

**Step 2: add finishing.** *Why:* a cover that leaks or cannot be bolted on is not yet a part.

- Casting: $\$9 + 900/400 = \$11.25$ per part
- Machining: $1 per part, because holes and face are cut during the main machining

**Step 3: add the change allowance.** *Why:* a mold locks the design into hardware, while a machining program is cheap to edit.

- Casting: $0.4 \times 6000 = \$2{,}400$, or $6.00 per part
- Machining: $0.4 \times 250 = \$100$, or $0.25 per part

**Step 4: keep a running total.** *Why:* it shows which hidden cost actually changes the decision.

| Running unit cost | Casting | Machining | Leader |
| --- | --- | --- | --- |
| Quote only | $20.00 | $23.25 | Casting |
| + net material | $25.50 | $39.25 | Casting, by more |
| + finishing | $36.75 | $40.25 | Casting, barely |
| + change allowance | **$42.75** | **$40.50** | **Machining** |

Across 400 parts, machining saves $900 on average.

**Step 5: check the calendar.** If first parts are due in 5 weeks, casting alone cannot meet the date. Both checks point to machining.

**Step 6: test the guess.** *Why:* "40%" is a judgment, not a measurement. Without any change risk, casting is ahead by $3.50 per part, or $1,400. Each unit of probability adds $6000 - 250 = 5750$ dollars of extra risk to casting. So the two tie when:

$$
p = \frac{1400}{5750} \approx 24\%
$$

You do not need to know that the chance is exactly 40%. You need to judge whether it is above or below about 24%.

#### Your turn: the faded step

> [!question] Finish the comparison  
> You need 500 plastic enclosures, each weighing 80 g. Compare 3D printing with **injection molding** (melted plastic forced into a reusable mold). Each route buys 100 g per part, and the waste has no resale value.
>
| Item | 3D print | Injection mold |
| --- | --- | --- |
| Setup or mold | $100 | $6,500 |
| Process price per part | $11 | $1 |
| Material price | $60/kg | $3/kg |
| Finishing per part | $3 (remove supports, the temporary props printed under overhangs) | $0.20 (trim the feed stub) |
| Cost of a design change | $100 | $2,000 |
| Time to first parts | 1 week | 6 weeks |
>
> The chance of a change is 30%. The quotes alone give $11.20 for printing and $14.00 for molding.
>
> **(a)** Find both full unit costs and the quantity at which molding becomes cheaper.  
> **(b)** If 40 units are due in 2 weeks, what would you do?

> [!check]- Answer & Why  
> **(a)** Per-part costs:
>
> - Printing: $11 + (0.1 \times 60) + 3 = \$20.00$
> - Molding: $1 + (0.1 \times 3) + 0.20 = \$1.50$
>
> Fixed cost plus change allowance:
>
> - Printing: $100 + 30 = \$130$
> - Molding: $6500 + 600 = \$7{,}100$
>
> Full unit cost at 500:
>
> - Printing: $130/500 + 20 = \$20.26$
> - Molding: $7100/500 + 1.50 = \$15.70$
>
> Crossover: $(7100 - 130)/(20 - 1.50) \approx 376.8$, so molding is cheaper from **377 units**. The quotes alone put it at 640.
>
> **Why it flipped:** both routes waste the same *fraction* of material, but printing material costs far more per kilogram, and supports must be removed from every printed part. Printing more units does not dilute either cost.
>
> **(b)** Print the first 40, then mold the other 460. This is a **bridge**:
>
> $$
> 130 + 40(20) + 7100 + 460(1.50) = \$8{,}720
> $$
>
> That is $17.44 per part. It costs more than molding everything ($7,850), which misses the date, and less than printing everything ($10,130).

#### Misconception repair

> **"The quoted process price is the whole cost of the part."**

It is tempting because a quote is precise, written down and comparable between suppliers. But it covers only what that supplier agreed to do. Material may be billed separately, finishing may go to another shop, and the price of changing your mind may appear only when you do.

The correction is **not** "tooling is riskier, so avoid molds." In the pump cover, hidden costs moved the choice away from the mold. In the enclosure, they moved it toward the mold. Price every line, then see which way it falls.

---

### Exit Check (Production & Transfer)

> [!question] The hinge bracket  
> You need 1,000 aluminium brackets, each weighing 0.3 kg. **100 are due in week 4** for a field trial that ends in week 6. **The other 900 are due in week 20.**
>
> Aluminium is $8/kg and scrap resells at $2/kg.
>
| Item | Casting | Machining |
| --- | --- | --- |
| Fixed cost | $8,000 (mold and fixture) | $500 |
| Process price per part | $4 | $17 |
| Metal bought per part | 0.4 kg | 1.2 kg |
| Finishing per part | $6 | $1 |
| Cost of a design change | $3,000 | $200 |
| Time to first parts | 10 weeks | 2 weeks |
>
> There is a 60% chance the trial forces a change to the hole positions. The trial brackets would not need remaking.
>
> 1. Give both buy-to-fly ratios.
> 2. Propose the cheapest plan that meets both dates. You may use both processes.
> 3. Explain why *when* you order the mold changes its cost.

> [!check]- Answer & Why  
> **1.** Casting: $0.4/0.3 \approx 1.33$. Machining: $1.2/0.3 = 4$.
>
> **2.** Per-part costs:
>
> - Casting: $4 + (3.20 - 0.20) + 6 = \$13.00$
> - Machining: $17 + (9.60 - 1.80) + 1 = \$25.80$
>
| Plan | Total cost | Meets dates? |
| --- | --- | --- |
| Cast all, ordered now | $22,800 | No, misses week 4 |
| Machine all | $26,420 | Yes |
| Machine 100, order mold now, cast 900 | $24,580 | Yes |
| Machine 100, order mold in week 6, cast 900 | **$22,780** | Yes, parts start week 16 |
>
> Choose the last plan. For it: $500 + 100(25.80) + 8000 + 900(13) = \$22{,}780$.
>
> **3.** Ordering now means cutting the mold before the trial has answered the design question, so you carry $0.6 \times 3000 = \$1{,}800$ of expected rework. Ordering in week 6 means the mold is built to the tested design.
>
> Waiting has a price in time: spare time before week 20 falls from 10 weeks to 4. If mold makers often run more than 4 weeks late, paying the extra $1,800 to order early could be sensible.
>
> **The trap:** the quotes ($12.00 against $17.50) correctly hint that casting suits most of the run, but say nothing about the week-4 date or the trial.

---

### Retention Anchors

**Core primitives**

- **Buy-to-fly** = mass bought ÷ finished mass. Lower means less waste.
- **Net material cost** = money paid for stock − money recovered from scrap.
- **Finishing** = every step between "shaped" and "usable," including its fixtures.
- **Change allowance** = chance of change × cost of change.
- **Lead time** = can this route deliver when needed?

**Causal edges**

- More material removed → more stock bought → higher per-part cost that volume does not dilute.
- Design locked into tooling earlier → more that can still change → higher expected rework.
- Long lead time → possible stopgap process → a second set of fixed costs.
- Higher quantity → fixed costs and change allowance spread thinner.

**Boundary conditions**

- Scrap that is mixed or dirty may be worth little or nothing.
- A change allowance is an average. If you could not afford the bad outcome, weigh that case on its own.
- A guessed probability is safest when you also find the tie point.
- Hidden costs can favor either route, so never assume the direction.
