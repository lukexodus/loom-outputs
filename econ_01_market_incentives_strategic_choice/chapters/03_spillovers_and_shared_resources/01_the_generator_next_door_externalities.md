## The Generator Next Door: Externalities

### Advance Organizer

So far you have scored a deal by what the **buyer** and **seller** get from it. This unit adds a person the scorecard left out: someone who feels the effects of the deal but had no say in it. Call that person a **bystander**.

This opens Chapter 3, on spillovers (effects that spill onto others). It answers one question: **when everyone in a deal is happy, can the deal still make people worse off overall, and which way will the quantity be wrong?**

Two refreshers:

- **Deciding at the margin (ch01.it03):** keep doing "one more" while its extra benefit covers its extra cost.
- **Surplus (ch01.it07):** the gain from a sale is the buyer's value minus the seller's cost, and the price only splits that gain between them.

> [!question] Entry Prediction  
> A food stall runs on a smoky generator. A buyer values one plate at $8. It costs the vendor $6 to make. They trade at $7. The smoke from making that plate does $4 of damage to a neighbor's drying laundry.
>
> Did this sale make the three people, taken together, better or worse off? By how much? Commit to a number.

> [!check]- Answer & Why  
> **Worse off by $2.** The buyer gains $8 − $7 = $1. The vendor gains $7 − $6 = $1. The neighbor loses $4. The total is 1 + 1 − 4 = −2.
>
> Both people who agreed to the sale gained, which is why it happens. The loss sits with the person who was never asked.

---

### Intuition to Formalism

#### The concrete scene

The **buyer** hands over money and the **vendor** hands over a plate. That is **the deal**. Meanwhile **generator smoke** drifts over the fence onto the **neighbor's laundry**, and she has to wash it again. She is **not in the deal**: she neither pays nor gets paid.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![A buyer and vendor exchange a plate at a food stall while smoke from the stall's generator drifts over a fence onto a neighbor's drying laundry.](Attachments/ch03_it01_v1.jpg)
*The deal has two parties. The damage lands on a third.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

The damage to the neighbor is an **external cost**: a cost that lands on someone other than the people making the decision. We measure it in money as the smallest payment that would leave her just as well off as without the smoke (her willingness to accept).

#### Worked example: how many plates?

These are toy numbers. Each line is one more plate, and each plate's smoke costs the neighbor $4.

| Plate | Buyer's value | Vendor's cost | Gain to the two traders | Neighbor's harm | Gain to all three |
| --- | --- | --- | --- | --- | --- |
| 1st | $14 | $3 | +$11 | $4 | +$7 |
| 2nd | $12 | $4 | +$8 | $4 | +$4 |
| 3rd | $10 | $5 | +$5 | $4 | +$1 |
| 4th | $8 | $6 | +$2 | $4 | **−$2** |
| 5th | $6 | $7 | −$1 | $4 | −$5 |

1. **What happens?** Traders look at their own gain. It stays positive through plate 4, so **4 plates** are sold. Plate 5 fails because it isn't worth it even to them.
2. **What would be best for all three?** Count the neighbor too. The gain stays positive only through plate 3, so **3 plates** is best.
3. **Why the gap?** Plate 4 is worth $2 to the traders but costs the neighbor $4. It passes their test and fails the wider one.
4. **What is lost?** At 3 plates the total gain is 7 + 4 + 1 = $12. At 4 plates it is $10. The missing $2 is **deadweight loss**: value destroyed, which nobody receives.

#### The invariant rule

Now name the two margins.

- The **private margin** counts only what reaches the decider. It predicts what *will* happen.
- The **social margin** counts what reaches anyone, decider included. It tells you what *would be best* for total surplus.

"Social" here just means "everybody affected." Writing MPC for marginal private cost, MEC for marginal external cost and MSC for marginal social cost:

$$
MSC = MPC + MEC
$$

The same move works for benefits. An **external benefit** is a gain that lands on a bystander. With MPB, MEB and MSB for the private, external and social marginal benefits:

$$
MSB = MPB + MEB
$$

> **Rule:** People continue while $MPB \ge MPC$. Total surplus is largest if they continue while $MSB \ge MSC$. Wherever those two tests disagree, the quantity is wrong.

#### The same idea as a picture

When there are many stalls and buyers, the steps in the table smooth into lines.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 340" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Private versus social cost (svg_diagram)</title>  
<line x1="60" y1="290" x2="490" y2="290" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="290" x2="60" y2="20" stroke="currentColor" stroke-width="1.5" />  
<polygon points="180,122 220,98 220,146" fill="`#f0a030`" fill-opacity="0.55" />  
<line x1="60" y1="50" x2="420" y2="266" stroke="`#2b7bd6`" stroke-width="2.5" />  
<line x1="60" y1="242" x2="420" y2="26" stroke="`#2e9e5b`" stroke-width="2.5" />  
<line x1="60" y1="194" x2="340" y2="26" stroke="`#d9534f`" stroke-width="2.5" />  
<line x1="180" y1="122" x2="180" y2="290" stroke="currentColor" stroke-dasharray="4 4" />  
<line x1="220" y1="98" x2="220" y2="290" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="180" y="307" text-anchor="middle" fill="currentColor">best</text>  
<text x="232" y="307" text-anchor="middle" fill="currentColor">market</text>  
<text x="425" y="270" fill="currentColor">Buyers' value</text>  
<text x="420" y="45" fill="currentColor">Sellers' own cost</text>  
<text x="235" y="22" fill="currentColor">Social cost</text>  
<text x="245" y="122" fill="currentColor">Deadweight loss</text>  
<line x1="242" y1="119" x2="212" y2="121" stroke="currentColor" />  
<text x="275" y="330" text-anchor="middle" fill="currentColor">Quantity (plates)</text>  
<text x="20" y="160" text-anchor="middle" fill="currentColor" transform="rotate(-90 20 160)">Price or cost per plate (svg_diagram)</text>  
</svg>

The vertical gap between the two cost lines is the neighbors' harm per plate. The shaded triangle is the value destroyed by plates whose social cost is higher than their value to buyers.

#### Faded example: your turn

> [!question] Fill in steps 2 to 4  
> Buyers' willingness to pay follows $P = 20 - Q$. Sellers' own marginal cost follows $P = 4 + Q$. Each plate also does $4 of harm to neighbors.
>
> 1. *(Done for you)* Market: $20 - Q = 4 + Q$, so $Q = 8$ and $P = 12$.
> 2. Social marginal cost rule: $P = $ ____
> 3. Best quantity: ____
> 4. Deadweight loss (a triangle): ____

> [!check]- Answer & Why  
> 2. $P = 4 + Q + 4 = 8 + Q$. You add the external cost on top of the sellers' own cost because both are real costs of the plate.  
> 3. $20 - Q = 8 + Q$, so $Q = 6$. The market makes 2 plates too many.  
> 4. At $Q = 8$, social cost is 16 and buyers' value is 12, a gap of 4. The excess quantity is 2. The area is $\frac{1}{2} \times 2 \times 4 = 4$, so **$4**.
>
> The loss is not the whole $32 of harm (8 plates × $4). Much of that harm comes with plates that are worth more than their full cost.

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

A decider responds to the costs and benefits that **reach** them. Fuel reaches the vendor because he pays for it. The smoke damage does not, so it never enters his "one more plate?" test. The price can't carry it either: buyers and sellers settle the price from their own values and costs.

```mermaid
flowchart LR
    B["Buyer's value"] --> D{"One more plate?"}
    C["Vendor's own cost"] --> D
    D -- "yes" --> G["Generator runs"]
    G --> S["Smoke"]
    S --> N["Neighbor's cost"]
    N -. "does not feed back" .-> D
```

Competition does not repair this. More stalls competing can push the price toward the sellers' **own** cost, and the neighbor's cost is still missing from it.

#### Boundary conditions

- **Who bears it matters.** Smoke that stings the vendor's own eyes is a private cost. He already weighs it.
- **Harm through prices is different.** If a cheaper stall takes your customers, you are hurt, but what you lose shows up as gains to the buyers and the new seller. That is mainly a transfer (plus any new gains), and it is not an external cost.
- **A small spillover may change nothing.** In the table, if the harm were $1 per plate, plate 4 would still give +$1 overall. The market's 4 plates would be best, although the neighbor is still hurt.

So the precise prediction is: an external cost leads to **too much or just right**, and an external benefit leads to **too little or just right**.

#### Misconception 1

> [!question] Predict  
> "Both sides agreed freely, so the trade can't harm anyone." True or false? What exactly does agreement prove?

> [!check]- Answer & Why  
> **Refute:** False. Plate 4 was freely traded and cost the neighbor $4.
>
> **Repair:** Free agreement is good evidence that *the people agreeing* expect to gain. It says nothing about people who were never asked. Trade is not a fixed pie where one side's gain is the other's loss, but a gain for both traders can still come with a loss for a third person.

#### Misconception 2

> [!question] Predict  
> "Smoke is harmful, so the right number of plates is zero." Use the table to test this.

> [!check]- Answer & Why  
> **Refute:** At 0 plates the total gain is $0. At 3 plates it is $12, even after subtracting all the smoke damage. Banning the activity would throw that away.
>
> **Repair:** Ask whether the **next unit's** benefit covers its **full** cost. Zero is right only if even the first unit fails that test. Here, a harm of $12 per plate would do it: 14 − 3 − 12 = −1.

---

### Contrasting Cases

#### Worked example: a benefit that spills over

A shop owner chooses how many hours to leave a bright lamp on after closing. Electricity costs $3 an hour. The lamp also lights a dark bus stop, worth $2 an hour to the people waiting there.

| Hour | Owner's benefit | Cost | Benefit to people at the stop | Social benefit |
| --- | --- | --- | --- | --- |
| 1st | $6 | $3 | $2 | $8 |
| 2nd | $4 | $3 | $2 | $6 |
| 3rd | $2 | $3 | $2 | $4 |
| 4th | $0 | $3 | $2 | $2 |

1. The owner compares her own benefit with $3, so she stops after **2 hours**.
2. Counting the bus stop, hour 3 is worth $4 and costs $3. Hour 4 is worth only $2. So **3 hours** is best.
3. The lamp is **under-used**, and $1 of possible gain is lost. The cause is the same as with smoke: an effect missing from the decider's margin, this time a good one.

#### Side by side

| Case | Who decides | Effect outside the decision | Prediction |
| --- | --- | --- | --- |
| Generator smoke | Buyer and vendor | Cost to neighbor | Possibly too much |
| Lamp at the bus stop | Shop owner | Benefit to people waiting | Possibly too little |
| Flu shot | Person choosing the shot | Can lower others' chance of catching flu | Possibly too little |
| **Non-example:** cheaper rival stall opens | Rival and buyers | Old vendor loses sales through the market | Not an externality |

**The test:** name the decider, then name anyone affected *directly* (not just through prices) whose gain or loss the decider does not feel.

---

### Exit Check

Answer from memory before opening each one.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain *why* an external cost can lead to too much of an activity. Use the words "private" and "social."

> [!check]- Answer & Why  
> The decider continues while private benefit covers private cost. Social cost is higher because it also includes the harm to bystanders. So some units pass the private test while failing the social one, and those units destroy value.
>
> If your answer was "because people are selfish," sharpen it. The key is which costs enter the comparison. Even a kind vendor who doesn't know about the laundry would make the same choice.

> [!question] 2. Discrimination  
> Which are externalities, and in which direction?  
> (a) A drummer practices late beside a light sleeper.  
> (b) Another bidder outbids you at an auction.  
> (c) A homeowner plants a front garden that passers-by enjoy.

> [!check]- Answer & Why  
> (a) **External cost.** The sleeper bears it and doesn't choose it, so practice may run too long.  
> (b) **Not an externality.** Your disappointment comes through the price. The item goes to someone who bid more for it, which is how the auction is meant to sort buyers.  
> (c) **External benefit.** The homeowner may plant less than would be best.

> [!question] 3. Novel transfer  
> A delivery app offers a rider a $2 bonus to rush one trip. Assume the faster arrival is also worth $2 to the customer. Rushing gives the rider a 1-in-1,000 chance of a $1,000 injury to herself, and a 1-in-1,000 chance of a $3,000 injury to a pedestrian. Assume she judges these risks accurately and pays nothing for the pedestrian's injury.
>
> Will she rush? Should she, by total surplus? Would your answer change if speed were worth $6 to the customer and the bonus were $6?

> [!check]- Answer & Why  
> Use chance-weighted averages. Her own expected cost is $\frac{1}{1000} \times 1000 = 1$ dollar. The pedestrian's is $\frac{1}{1000} \times 3000 = 3$ dollars.
>
> **Will she?** Yes: $2 bonus is more than $1 private cost.  
> **Should she?** No: $2 value is less than $1 + $3 = $4 social cost. This is over-doing.  
> **At $6:** she still rushes, and now it is also best, since $6 is more than $4. The risk to the pedestrian is still real, but the benefit covers the full cost.
>
> The bonus itself is money moving to the rider. What rushing *creates* is the value of speed to the customer.

> [!question] 4. Spiral link (ch01.it03 and ch01.it04)  
> On plate 4 (value $8, vendor's cost $6, harm $4), could a different price between $6 and $8 make the sale good for all three together?

> [!check]- Answer & Why  
> **No.** Any price in that range lets both traders gain, and it only moves their combined $2 between them. The neighbor still loses $4, so the total stays −$2. The problem is that this extra plate is made at all, not how its gain is split.

---

### Retention Anchors

**Primitives**

- **External cost:** harm to a bystander, missing from the decider's margin.
- **External benefit:** gain to a bystander, also missing from it.
- **Private margin** predicts behavior. **Social margin** judges it.

**Causal edges**

- Cost escapes the decider → activity can be over-done → deadweight loss.
- Benefit escapes the decider → activity can be under-done → gains left unclaimed.

**Refuted**

- "Voluntary means harmless." Voluntary speaks only for those who agreed.
- "Harmful means the right amount is zero." Compare the next unit's full cost with its benefit.

**Next (ch03.it02):** how to get the decider to take the harm into account, by pricing it or capping it.
