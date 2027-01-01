## The Ledger Rule: What Changes a Stock

### Advance Organizer

This course teaches you to check claims about the Earth: a climate projection, a carbon-offset claim (a payment said to cancel out someone's carbon releases), a study of how land use affects nature, or a plan to repair an ecosystem.

Under each one sits a **ledger**, a record of what there is, what gets added and what gets taken away.

| Claim you might meet | Hidden ledger question |
| --- | --- |
| "Our releases are cancelled out." | Did anything actually leave the air? |
| "The pollution cut will clean the lake." | Is more still entering than leaving? |
| "The planet's heat is stable, so nothing is happening." | What is flowing in and out? |
| "Bring the predator back and all returns to normal." | What drains the extra that built up? |

This unit gives you the one rule behind all four. It uses only addition, subtraction and rearranging one equation. The numbers are made up for practice.

> [!question] Entry Prediction  
> A rain barrel holds 100 litres. One afternoon, 30 litres run in from the roof and 20 litres leak out. The next afternoon, the gutter is partly blocked, so only 25 litres run in. The leak again lets out 20.
>
> After the second afternoon, does the barrel hold **more, less or the same** as after the first? Say how sure you are before opening the answer.

> [!check]- Answer & Why  
> **More.** After the first afternoon it holds $100 + 30 - 20 = 110$. After the second it holds $110 + 25 - 20 = 115$.
>
> Less water came in than before, but still more came in than went out. If you chose "less", you probably compared 25 with 30. The barrel responds to 25 compared with **20**.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A bathtub

A tub holds 40 litres at 6:00. Between 6:00 and 6:05, the tap adds 15 litres and the drain removes 9. At 6:05 it holds $40 + 15 - 9 = 46$ litres.

<!-- tapestry-visual:start id=ch00.it01.v1 -->
![Cutaway bathtub with tap labelled inflow, held water labelled stock, drain labelled outflow, and tub wall labelled boundary.](Attachments/ch00_it01_v1.jpg)
*The water inside changes only through what crosses in or out.*
<!-- tapestry-visual:end id=ch00.it01.v1 -->

The picture names three ideas:

- **Stock:** an amount held at one moment (the water inside at 6:00).
- **Inflow:** an amount that enters the stock during a stretch of time (what the tap added).
- **Outflow:** an amount that leaves the stock during that same stretch (what the drain removed).

**Photo test:** a single photo can show you a stock. A flow is what moves between one photo and a later one.

The tub stands in for other stores: water maps to whatever you are counting, the tap to everything that adds it, and the drain to everything that removes it. The picture breaks down because real stores often have many routes in and out, and some have no visible wall. You have to choose the boundary yourself and state it.

#### Step 2: A carbon balance sheet

**Worked Example.** The stock is the carbon in the air, 900 pretend units. During one stretch of time:

| Entry | Amount | Direction, seen from the air |
| --- | --- | --- |
| Released by living things and oceans | 200 | in |
| Released by human activities | 10 | in |
| Taken up by plants and oceans | 205 | out |
| Moved from a tree's leaves to its trunk | 3 | neither |

```mermaid
flowchart LR
  N["Living things and oceans release: 200"] -->|inflow| A[("Carbon in the air: 900 at start")]
  H["Human activities release: 10"] -->|inflow| A
  A -->|outflow| U["Plants and oceans take up: 205"]
  subgraph T["Inside one tree: never touches the air during this move"]
    L["Leaves"] -->|3| K["Trunk"]
  end
```

1. **Name the stock: carbon in the air.** Why first? "In" and "out" mean nothing until you know in or out *of what*.
2. **Sort each entry by whether it crosses into or out of the air.** The leaf-to-trunk move does neither, so it stays off this ledger.
3. **Total each side.** In: $200 + 10 = 210$. Out: $205$. Totals let you compare everything added with everything removed.
4. **Subtract.** $210 - 205 = +5$.
5. **Update the stock.** $900 + 5 = 905$.

Notice that large flows in both directions can leave a small leftover, and that leftover is what changes the stock. The real atmosphere follows this pattern: more carbon has been entering than leaving, so its stock has been rising.

> [!question] Faded Example  
> A reservoir (a lake used to store water) starts with 500 units. Rivers and rain add 80. A city draws out 60, and 30 evaporate into the air.
>
> Total in = ___ . Total out = ___ . Change = ___ . New stock = ___ .

> [!check]- Answer & Why  
> In $= 80$. Out $= 60 + 30 = 90$. Change $= 80 - 90 = -10$. New stock $= 500 - 10 = 490$.
>
> Evaporation counts as an outflow even though nobody "takes" the water. What matters is that it left the reservoir.

#### Step 3: The rule

$$
\text{change in stock} = \text{inflows} - \text{outflows}
$$

$$
\text{new stock} = \text{starting stock} + \text{change}
$$

"Inflows" and "outflows" mean the totals over the same stretch of time.

| Comparison | What the stock does | By how much |
| --- | --- | --- |
| in is more than out | rises | in − out |
| in is less than out | falls | out − in |
| in equals out | holds | 0 |

### First-Principles Mechanism & Misconceptions

#### Why the rule works

You draw a boundary and count what is inside. The count can differ later only if something was added to it or removed from it. List every addition and every removal, and the difference between them must be the difference in the count.

For a group of animals, births are inflows and deaths are outflows. A birth happens inside the pond or forest, but it still adds to the number you are counting.

The rule needs four conditions:

- **Every route is listed.** A forgotten leak gives a wrong answer.
- **Every line counts the same thing in the same unit.** Do not add fish to litres.
- **All flows cover the same stretch of time.**
- **A stock of material cannot drop below empty.** If your sum says it does, those outflows could not all have happened.

The rule tells you what follows *from* the flows. It does not tell you what the flows will be.

#### Misconception 1: "Cut what goes in, and the stock falls"

**Predict:** A lake holds 200 tonnes of waste. At first, 50 tonnes enter and 30 are removed during a year. The next year, the amount entering is cut to 35, with 30 still removed. Has the waste fallen?

**Refute:**

| Year | Start | In | Out | End |
| --- | --- | --- | --- | --- |
| 1 | 200 | 50 | 30 | 220 |
| 2 | 220 | 35 | 30 | **225** |

The cut was real, and the lake still gained waste.

**Repair:** A smaller inflow makes the stock rise *by less*. It falls only when inflow drops **below outflow**, here below 30.

#### Misconception 2: "A carbon offset guarantees that carbon was removed"

**Predict:** A firm releases 100 tonnes of carbon and buys a 100-tonne offset. Did the air's stock stay unchanged because of the pair?

**Refute:** It depends on what was bought.

| Offset type | What it claims | Entry on the air's ledger |
| --- | --- | --- |
| **Avoidance** | Someone else released 100 less than they otherwise would have | No outflow. The firm's 100 still entered. |
| **Removal**, delivered | New growth took 100 out of the air | Outflow of 100 |
| **Removal**, promised | Trees will take it up later | No outflow yet |
| Removal, later burned | Stored carbon returns to the air | A new inflow |

**Repair:** An avoidance offset can make the air's stock lower than it *would have been*, if the avoided release was truly going to happen. It does not take the firm's carbon back out. Ask: **did an outflow happen, how large was it, and did the carbon stay out?**

#### Misconception 3: "A steady stock means nothing is flowing"

**Predict:** A planet's stored heat stays the same. Is heat still arriving from the Sun?

**Refute:** In made-up heat units, sunlight brings in 100 while the planet sends 100 out to space. The change is $100 - 100 = 0$, with 200 units crossing the boundary in total.

**Repair:** Steady means **balanced**, which is different from still. If the outflow drops to 99 while the inflow stays 100, the stock rises by 1. The real Earth is currently taking in somewhat more heat than it sends out.

#### Misconception 4: "Undo the change, and the ecosystem goes back"

**Predict:** A deer herd of 100 has 20 births and 20 deaths in each season. Wolves are removed, and deaths drop to 10 for two seasons. Then wolves return and deaths go back to 20. Is the herd back at 100?

**Refute:**

| Season | Start | Births | Deaths | End |
| --- | --- | --- | --- | --- |
| Wolves gone | 100 | 20 | 10 | 110 |
| Wolves gone | 110 | 20 | 10 | 120 |
| Wolves back | 120 | 20 | 20 | **120** |

**Repair:** Restoring the old flows stops the growth but leaves the build-up in place. To return to 100, deaths must *exceed* births for a while.

This pretend ledger holds births fixed. In a living system, births and deaths can shift with herd size and food, and damaged plants may recover slowly or not fully. So the path back need not mirror the path out.

#### Related trap: "A cold spell shows the climate is not warming"

**Weather** is the conditions on a particular day or few days. **Climate** is what is usual for a place over many years.

A ledger offers a limited comparison. A stock can change by $+20$, then $+20$, then $-10$. The last entry is a fall, yet the total change is $+30$. One short slice can point the opposite way from the longer record. A cold week is a short slice and cannot by itself settle a claim about climate. The comparison stops there: climate is more than a running total of daily weather.

### Contrasting Cases

| Case | Stock | In | Out | Change | What to notice |
| --- | --- | --- | --- | --- | --- |
| A. Tub filling | 40 | 15 | 9 | +6 | Both flows run while it rises |
| B. Forest carbon | 300 | 12 (growth) | 15 (decay, logging) | −3 | Carbon entering the forest is leaving the air |
| C. Planet heat | stored heat | 100 | 100 | 0 | Busy but balanced |
| **Non-example:** carbon moves from branches to soil within the forest | forest | 0 | 0 | 0 | An internal move changes where, not how much |

In the non-example, the boundary is the whole forest. If you redraw it around **the branches only**, the same move becomes an outflow from the branches.

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> State the rule. Then explain why reducing an inflow can leave a stock still rising.

> [!check]- Answer & Why  
> Change in stock = inflows − outflows. The direction depends on which side is larger. A reduced inflow that is still larger than the outflow leaves a positive change, only a smaller one.

> [!question] 2. Discrimination  
> For a lake's water, label each as stock, inflow, outflow or neither:  
> (a) water in the lake at noon on Tuesday  
> (b) rain falling into the lake during Tuesday  
> (c) water pumped out to farms during March  
> (d) water mixing from the bottom of the lake to the top

> [!check]- Answer & Why  
> (a) **Stock:** it is held at one moment.  
> (b) **Inflow:** it crosses in during a stretch of time.  
> (c) **Outflow:** it crosses out during a stretch of time.  
> (d) **Neither:** it never crosses the lake's boundary.

> [!question] 3. Novel transfer: audit the assessment  
> An environmental impact assessment (a report predicting what a project will do to its surroundings) says:
>
> *"The factory will cut the sludge it sends into the pond from 40 tonnes a year to 25. Sludge in the pond will therefore decline."*
>
> Elsewhere it notes that farms also send in 10 tonnes a year, and that 20 tonnes a year are flushed out or broken down. These two figures stay the same.
>
> Is the conclusion valid? What would the factory's amount need to be for the pond to hold steady?

> [!check]- Answer & Why  
> **Not valid.** After the cut, inflow is $25 + 10 = 35$ and outflow is $20$, so sludge still rises by 15 tonnes a year. Before the cut it rose by 30. The report mistook a smaller rise for a fall.
>
> To hold steady: $F + 10 = 20$, so $F = 10$ tonnes. To make the sludge fall, the factory must send **less than** 10.

> [!question] 4. Spiral link: rearrange to find a missing flow  
> A reservoir goes from 600 units to 640. Records show 90 flowed in and 35 were drawn out. Do the records close the ledger? If not, what is missing?

> [!check]- Answer & Why  
> The observed change is $640 - 600 = +40$. Rearranging the rule gives outflows = inflows − change $= 90 - 40 = 50$.
>
> Only 35 were recorded, so **15 units of outflow are unaccounted for**, assuming the stock and inflow figures are right. A leak or evaporation could explain it, but the ledger alone cannot say which. An error in the measurements is also possible.

### Retention Anchors

**Primitives**

- **Stock:** held at one moment.
- **Inflow / outflow:** crosses the boundary during a stretch of time.
- **Change = inflows − outflows.**

**Causal edges**

- In more than out → stock rises.
- In less than out → stock falls.
- In equals out → stock holds, with flows possibly still running.

**Refuted**

- "Less in means less stored." Compare in with **out**.
- "Offset bought means carbon removed." Look for a real, lasting outflow.
- "Steady means still." It means balanced.
- "Undo the cause and the old stock returns." The build-up needs its own drain.
- "One cold spell settles the climate question." A short slice is not the long record.

**Audit habit:** name the stock, draw the boundary, list every route, then subtract.
