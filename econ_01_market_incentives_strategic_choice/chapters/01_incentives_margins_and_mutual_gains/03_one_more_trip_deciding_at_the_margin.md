## One More Trip: Deciding at the Margin

### Advance Organizer

**Where you are:** Chapter 1, *Incentives, Margins, and Mutual Gains*. *Four Markets That Surprise Us* raised the puzzle of markets behaving in unexpected ways. This unit gives you one tool for explaining such surprises.

**What you need first:**

- **From *What One More Shift Really Costs*:** the cost of working more includes your **opportunity cost**, the value of the best thing you give up, as well as the cash you pay.
- **Reading a simple table:** find the row you care about, then read across it.

**The problem:** a delivery rider can always take one more trip. Where should she stop, and how can a pay rule move that stopping point?

**Your path:** we price *one* trip first, because a stopping rule needs something to compare. Then we add a bonus, and finally we deal with money already spent. All people and numbers here are invented for teaching.

> [!question] Entry Prediction  
> Mara has finished 6 trips. A $10 bonus arrives if she finishes 7. Trip 7 pays a $7 fare, and it costs her $10 in fuel, time, and tiredness. This morning she also paid a $20 fee that cannot be refunded.
>
> Should she take trip 7? Which of these numbers did you use?

> [!check]- Answer & Why  
> **Take it.** Trip 7 brings $7 + $10 = $17 and costs $10, so she ends up $7 better off than if she stopped. The $20 fee is gone whether she rides or goes home, so it cannot favor either choice.

### Concrete-to-Abstract Model

#### Start with one trip

Mara earns a $7 fare per trip. Each trip costs her more than the one before, because she grows tired and gives up more valuable evening time. The cost figures are the money value *she* puts on fuel, time, and effort.

- **Marginal benefit** is the *extra* benefit from one more unit. Here, it is what one more trip brings in.
- **Marginal cost** is the *extra* cost of one more unit. Here, it is what one more trip takes from her.

"Marginal" simply means "for the next one."

| Trip | Marginal benefit | Marginal cost | This trip adds | Money left over if she stops here |
| --- | --- | --- | --- | --- |
| 1 | $7 | $3 | +$4 | $4 |
| 2 | $7 | $4 | +$3 | $7 |
| 3 | $7 | $5 | +$2 | $9 |
| 4 | $7 | $6 | +$1 | **$10** |
| 5 | $7 | $8 | −$1 | $9 |
| 6 | $7 | $9 | −$2 | $7 |
| 7 | $7 | $10 | −$3 | $4 |
| 8 | $7 | $12 | −$5 | −$1 |

The money left over peaks after **trip 4**. Trips 1 to 4 each add something, and every later trip takes something away.

> [!question] Checkpoint  
> Mara's first 5 trips cost $26 in total. What is the marginal cost of trip 5?

> [!check]- Answer & Why  
> **$8.** The first 4 trips cost $18, and the first 5 cost $26. The difference, $8, is what trip 5 *alone* adds. The $26 is a total, not a marginal cost.

#### From the table to a rule

**Continue while benefit covers cost:** take the next trip if its marginal benefit is at least as large as its marginal cost. If the two are exactly equal, she does equally well either way.

This one-step rule works when the trips after a losing trip are also losers. A bonus can break that pattern, so we add a look ahead.

```mermaid
flowchart TD
    A["Look at the next trip"] --> B{"Does its benefit cover its cost?"}
    B -- Yes --> C["Take it"]
    C --> A
    B -- No --> D{"Is a bonus or other lump payment ahead?"}
    D -- No --> E["Stop"]
    D -- Yes --> F{"Does the whole stretch up to the lump cover its whole cost?"}
    F -- Yes --> G["Ride the whole stretch"]
    G --> A
    F -- No --> E
```

The idea underneath both checks is this: **compare only what changes because of the choice in front of you.**

### Worked → Faded Practice + Misconception Repair

#### Worked example: the 7-trip bonus

The platform now pays an extra $10 for finishing 7 trips. A count you must reach to unlock a payment is called a **threshold**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="100%" role="img" aria-label="Marginal benefit and marginal cost for eight trips. Trip 7 benefit is much taller because it includes the bonus.">  
<title>(svg_diagram) Mara's marginal benefit and marginal cost with a 7-trip bonus</title>  
<text x="320" y="20" text-anchor="middle" font-size="15" fill="currentColor">(svg_diagram) One bonus makes trip 7 stand out</text>  
<line x1="45" y1="280" x2="610" y2="280" stroke="currentColor" />  
<line x1="45" y1="280" x2="45" y2="46" stroke="currentColor" />  
<g font-size="12" fill="currentColor" text-anchor="end">  
<text x="38" y="284">0</text><text x="38" y="206">6</text><text x="38" y="128">12</text><text x="38" y="50">18</text>  
</g>  
<g fill="`#4c8bd6`">  
<rect x="63" y="189" width="34" height="91" /><rect x="133" y="189" width="34" height="91" /><rect x="203" y="189" width="34" height="91" /><rect x="273" y="189" width="34" height="91" /><rect x="343" y="189" width="34" height="91" /><rect x="413" y="189" width="34" height="91" /><rect x="483" y="189" width="34" height="91" /><rect x="553" y="189" width="34" height="91" />  
</g>  
<rect x="483" y="59" width="34" height="130" fill="`#e8a33d`" />  
<polyline points="80,241 150,228 220,215 290,202 360,176 430,163 500,150 570,124" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<g fill="`#d9534f`">  
<circle cx="80" cy="241" r="5" /><circle cx="150" cy="228" r="5" /><circle cx="220" cy="215" r="5" /><circle cx="290" cy="202" r="5" /><circle cx="360" cy="176" r="5" /><circle cx="430" cy="163" r="5" /><circle cx="500" cy="150" r="5" /><circle cx="570" cy="124" r="5" />  
</g>  
<g font-size="12" fill="currentColor" text-anchor="middle">  
<text x="80" y="297">1</text><text x="150" y="297">2</text><text x="220" y="297">3</text><text x="290" y="297">4</text><text x="360" y="297">5</text><text x="430" y="297">6</text><text x="500" y="297">7</text><text x="570" y="297">8</text>  
<text x="320" y="314">Trip number (vertical axis: dollars)</text>  
<text x="500" y="52">17 with bonus</text>  
</g>  
<g font-size="12" fill="currentColor">  
<rect x="150" y="322" width="12" height="12" fill="`#4c8bd6`" /><text x="168" y="333">Fare</text>  
<rect x="250" y="322" width="12" height="12" fill="`#e8a33d`" /><text x="268" y="333">Bonus</text>  
<rect x="350" y="326" width="18" height="4" fill="`#d9534f`" /><text x="374" y="333">Marginal cost</text>  
</g>  
</svg>

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Apply the one-step rule | Trip 5: $7 < $8 | On its own, trip 5 loses $1. |
| 2. Look ahead | Bonus lands on trip 7 | She cannot reach trip 7 without trips 5 and 6. |
| 3. Total the stretch's benefit | $7 + $7 + $17 = $31 | These are the extra receipts from trips 5 to 7. |
| 4. Total the stretch's cost | $8 + $9 + $10 = $27 | These are the extra costs of the same trips. |
| 5. Compare | $31 > $27 | The stretch adds $4, so ride it. |
| 6. Check trip 8 | $7 < $12 | The bonus is already earned, so stop at 7. |

Check with totals: stopping at 4 leaves $10, stopping at 7 leaves **$14**, and stopping at 8 leaves $9.

**Why one trip matters so much:** the whole bonus is attached to the trip that completes the count. With 6 trips done, trip 7 has a marginal benefit of $17, while trips 6 and 8 bring only $7 each.

**Connect the ideas:** the bonus is an **incentive**. Its **first-order effect** is extra pay for reaching 7. A **second-order effect** is that Mara now accepts trips 5 and 6, which lose money when viewed alone. A rider for whom the whole stretch costs too much would not change her stopping point.

#### Faded practice: your turn

> [!question] Finish Jun's decision  
> Jun earns $8 per trip and gets a $9 bonus for finishing 5 trips.
>
| Trip | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Marginal cost | $4 | $5 | $7 | $9 | $11 | $13 |
>
> **Done for you:** trips 1 to 3 each cover their cost. Trip 4 does not ($8 < $9), but a bonus lies ahead.
>
> **You finish:** test the stretch, check trip 6, and say where Jun stops.

> [!check]- Answer & Why  
> **Stretch (trips 4 and 5):** benefit is $8 + ($8 + $9) = $25, and cost is $9 + $11 = $20. The stretch adds $5, so ride it.
>
> **Trip 6:** $8 < $13, with no further bonus. **Jun stops after 5.**
>
> Stopping at 3 leaves $8, while stopping at 5 leaves $13.

#### Misconception 1: "Compare the averages"

The tempting idea is to keep riding while average benefit per trip beats average cost per trip.

| Mara has done | Average benefit | Average cost | What the last trip added |
| --- | --- | --- | --- |
| 7 trips | $59 ÷ 7 ≈ $8.43 | $45 ÷ 7 ≈ $6.43 | +$7 |
| 8 trips | $66 ÷ 8 = $8.25 | $57 ÷ 8 ≈ $7.13 | **−$5** |

The averages still look healthy after trip 8, yet that trip lost $5. Good early trips and the bonus are blended in, which hides the bad one. An average describes the trips *as a group*; your choice is about the trips *still ahead*.

#### Misconception 2: "I've already paid, so I should keep going"

A **sunk cost** is a cost already paid that you cannot recover, whatever you do next. Mara's $20 morning fee is one. Subtract it from the bonus-day totals:

| Stop after | Before the fee | After the $20 fee |
| --- | --- | --- |
| 4 trips | $10 | −$10 |
| 7 trips | $14 | **−$6** (best) |
| 8 trips | $9 | −$11 |

Trip 7 is still the best place to stop. If Mara rides trip 8 to "win back" the fee, her loss grows from $6 to $11.

**Boundary:** *before* she pays, the fee is not sunk, so it belongs in the decision. If she knew these numbers that morning, she should not have paid it: even her best day ends $6 behind not working at all.

> [!question] Checkpoint  
> Mara says, "My first 6 trips are in the past, so they can't matter to trip 7." Is she right?

> [!check]- Answer & Why  
> **Only partly.** The effort already spent is sunk. But those trips put her *one trip from the bonus*, which raises what trip 7 can bring from $7 to $17. Past spending is irrelevant; your present position can still change future benefits and costs.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences: why does Mara take trip 7 with the bonus but not without it, and why does she still refuse trip 8?

> [!check]- Answer & Why  
> Without the bonus, trip 7 brings $7 and costs $10. With the bonus, the stretch from trip 5 to trip 7 brings $31 and costs $27, so reaching trip 7 pays. Trip 8 comes after the bonus is earned, so it brings only $7 against a $12 cost.
>
> A complete answer mentions both the *extra* benefit and the *extra* cost. "The bonus makes her earn more" leaves out the comparison that drives the choice.

> [!question] 2. Apply it somewhere new  
> Dana picks berries for $5 per basket and has filled 10. She gets an $8 bonus for filling 12. She also bought a $15 hat this morning that she cannot return.
>
> Basket 11 will cost her $7 in effort and time, basket 12 will cost $9, and basket 13 will cost $10.
>
> - **A.** How many baskets should she fill?
> - **B.** Suppose that before basket 11, rain raises the cost of basket 12 to $12. What now?
> - **C.** Suppose the rain news arrives *after* she has filled basket 11. What now?

> [!check]- Answer & Why  
> **A. Fill 12.** Baskets 11 and 12 bring $5 + $13 = $18 and cost $7 + $9 = $16, adding $2. Basket 13 brings $5 and costs $10, so she stops. The hat is a sunk cost.
>
> **B. Stop at 10.** The stretch still brings $18, but now costs $7 + $12 = $19, so it would lose $1.
>
> **C. Fill basket 12.** It brings $13 and costs $12, adding $1. The $7 spent on basket 11 is now sunk, and she is one basket from the bonus.
>
> B and C have the same prices and costs but different answers, because Dana is deciding from a different position.

### Retention Anchors

**Core ideas**

- **Marginal benefit:** what one more unit brings.
- **Marginal cost:** what one more unit takes, including opportunity cost.
- **Continue while benefit covers cost:** compare the next step, not the averages.
- **Sunk cost:** already paid and unrecoverable, so it should not steer the next step.

**Cause and effect**

- Rising marginal cost with a flat fare → a later trip stops covering its cost → the rider stops.
- Bonus threshold → a large marginal benefit on the completing trip → the rider may accept earlier trips that lose money on their own.

**Boundary conditions**

- When a lump payment lies ahead, test the **whole stretch** before stopping.
- A fee can matter *before* you pay it and become sunk *after*.
- Past effort does not count as a cost again, but the position it put you in does matter.

**Next:** *Why Both Sides of a Trade Can Gain* applies this benefit-and-cost comparison to two people at once.
