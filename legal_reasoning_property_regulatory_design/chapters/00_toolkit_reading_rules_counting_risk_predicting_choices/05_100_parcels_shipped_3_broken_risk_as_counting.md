## 100 Parcels Shipped, 3 Broken: Risk as Counting

### Advance Organizer

Nadia sells ceramic lamps online at $60 each. Her contract with buyers says something about breakage, but the contract cannot stop a box from being dropped. Before you can judge what a clause does, you need to know two things: how much loss there is, and whose pocket it comes out of.

- **Goal:** turn a tally of good and bad outcomes into an average loss per case, then say who absorbs the bad cases.
- **You need:** percentages. "3%" means 3 out of 100, or $3 \div 100 = 0.03$.
- **Use this when:** a bad thing may or may not happen, and a rule affects who is left with the loss if it does.

> [!question] Entry Prediction  
> Nadia's records show that 3 of every 100 parcels arrive with the lamp smashed. Each smashed lamp is a $60 loss. How much will be lost on the **next** parcel she ships?
>
> (a) $1.80 (b) $0 (c) $60 (d) You cannot say which of two amounts it will be

> [!check]- Answer & Why  
> **(d).** The next lamp either arrives whole (loss $0) or smashed (loss $60). No parcel can lose $1.80. You will see that $1.80 is a real and useful number, but it describes many parcels averaged together, not this one.

### Conceptual Why: Count First

**Probability as a frequency** means describing a chance as "how many times out of many similar tries." Nadia's "3 in 100" is such a count. It is an estimate of what happens over the long run. It does not promise exactly 3 breakages in every batch of 100. One batch might have 1 and another 6.

Picture 100 typical parcels. Each square below is one parcel, and the three dark red squares are the smashed ones.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 240" width="100%" role="img" aria-label="(svg_diagram) Grid of 100 parcels with 3 marked broken">  
 <title>(svg_diagram) 100 parcels: 97 intact, 3 broken</title>  
 <rect x="10" y="10" width="200" height="200" fill="url(#parcel)" />  
 <rect x="72" y="32" width="16" height="16" rx="2" fill="`#a4161a`" />  
 <rect x="172" y="112" width="16" height="16" rx="2" fill="`#a4161a`" />  
 <rect x="32" y="172" width="16" height="16" rx="2" fill="`#a4161a`" />  
 <rect x="225" y="60" width="16" height="16" rx="2" fill="`#d9c7a3`" stroke="`#7a6a4a`" />  
 <text x="248" y="73" font-size="13" fill="`#808080`">97 lose $0</text>  
 <rect x="225" y="90" width="16" height="16" rx="2" fill="`#a4161a`" />  
 <text x="248" y="103" font-size="13" fill="`#808080`">3 lose $60</text>  
 <text x="10" y="232" font-size="12" fill="`#808080`">100 parcels (svg_diagram)</text>  
</svg>

Add up all the loss in the picture: $3 \times \$60 = \$180$. Now spread that total evenly over all 100 parcels: $\$180 \div 100 = \$1.80$.

That figure is the **expected loss**: the average loss per case across many cases. "Expected" is a technical label here. It does **not** mean "what you should expect to happen next time."

The shortcut comes straight from the tally:

$$
\frac{3 \times 60}{100} = \frac{3}{100} \times 60 = 0.03 \times 60 = 1.80
$$

$$
\text{expected loss} = \text{chance of the bad event} \times \text{size of the loss}
$$

### Who Is Left Holding It?

The **risk bearer** is the person who ends up out of pocket when the bad event happens, after all the payments the rules call for have actually been made.

The $1.80 tells you how big the risk is on average. It does not tell you whose it is. For that, you read the rule: its trigger, its conditions, and its exceptions.

### Worked Example

**Facts.** 3 in 100 lamps arrive smashed. A smashed lamp is worthless and is not sent back. Ignore postage and replacement costs. The contract says:

> "Seller will refund the price of any lamp that arrives broken."

Assume every buyer with a broken lamp asks for the refund and gets it.

**Step 1. Name the bad event.** A lamp arrives broken.  
*Why:* you cannot count something you have not defined. A scratched box with a whole lamp inside does not count here.

**Step 2. Find the frequency.** 3 per 100 parcels.  
*Why:* it comes from records of similar shipments, not from a hunch.

**Step 3. Find the size of one loss.** $60.  
*Why:* this is what disappears when one lamp breaks, whoever ends up paying.

**Step 4. Build the tally.**

| Outcome | Cases out of 100 | Loss each | Total loss |
| --- | --- | --- | --- |
| Arrives whole | 97 | $0 | $0 |
| Arrives broken | 3 | $60 | $180 |
| **All parcels** | **100** |  | **$180** |

*Why:* including the 97 good cases keeps you from averaging over the bad ones only, which would give $60.

**Step 5. Average.** $\$180 \div 100 = \$1.80$ per parcel.

**Step 6. Apply the rule to the bad cases.** The trigger (arrives broken) is met, so Seller has a duty to refund. The buyer gets $60 back. Nadia has neither the money nor a saleable lamp.  
*Why:* **Nadia is the risk bearer.** Over many parcels, breakage costs her about $1.80 each.

**Change one sentence.** Suppose the contract says instead, "Buyer accepts all risk of damage on the way," and no statute or regulation overrides it. The tally is identical, but now each unlucky buyer is out $60. The expected loss stays at $1.80 and the bearer changes.

That "no statute overrides it" assumption matters. In the United Kingdom, for instance, the Consumer Rights Act 2015 generally keeps goods at the business's risk until the consumer has them, despite contrary small print (sections 29 and 31). A private agreement is only one source of rules.

### Faded Example

Nadia rewrites her terms and uses a courier (a delivery company).

- **Buyer contract:** "Seller will refund a broken lamp **if** Buyer sends a photo within 48 hours of delivery."
- **Courier contract:** "Courier will pay Seller $10 for each lamp broken on the way, **if** Seller claims with a photo."

Out of every 100 parcels, 3 arrive broken. In 2 of those cases the buyer sends a photo in time, and Nadia then claims from the courier and is paid. In the third, the buyer sends nothing.

> [!question] Fill the blanks
>
| Person | Cases per 100 | Loss per case | Total per 100 | Average per parcel |
| --- | --- | --- | --- | --- |
| Nadia | 2 | ___ | ___ | ___ |
| Courier | 2 | ___ | ___ | ___ |
| Silent buyer | 1 | ___ | ___ | ___ |
>
> Then check: what should the last column add up to?

> [!check]- Answer & Why
>
| Person | Cases per 100 | Loss per case | Total per 100 | Average per parcel |
| --- | --- | --- | --- | --- |
| Nadia | 2 | $50 | $100 | $1.00 |
| Courier | 2 | $10 | $20 | $0.20 |
| Silent buyer | 1 | $60 | $60 | $0.60 |
>
> The averages add to **$1.80**, the same as before. Nadia refunds $60 and recovers $10, so she bears $50. The silent buyer did not meet the photo condition, so no refund is owed and the whole $60 stays with that buyer.
>
> These payments **moved** pieces of the loss between people. They did not repair any lamps. If your shares do not add up to the total, you have dropped or double-counted something.

### Boundary Conditions & Failure Modes

**A small chance is not the same as a small risk.** Compare three risks:

| Risk | Tally | Expected loss per case |
| --- | --- | --- |
| X | 30 in 100 lose $20 | $6 |
| Y | 1 in 100 loses $20,000 | $200 |
| Z | 100 in 100 lose $200 | $200 |

Y happens far less often than X, yet its average is more than 33 times larger. So "it hardly ever happens" is no reason to ignore it.

Y and Z have the **same** average but feel nothing alike. Under Z, everyone loses a steady $200. Under Y, most lose nothing and one person must face $20,000. The average hides that difference, so always report the worst case beside it.

**Where the simple procedure needs care:**

- **Thin records.** Two parcels shipped with none broken does not show that the chance is zero.
- **Mixed cases.** Glass lamps and cloth shades should not share one breakage count.
- **Several sizes of loss.** Give each size its own row, total all rows, then divide by all cases.
- **Very rare events.** For 2 in 1,000, tally 1,000 cases instead of 100.
- **Losses that arrive together.** One truck crash can break many lamps on the same day, so a calm-looking average can conceal one very bad day.
- **A duty nobody claims on.** If a refund is owed but the buyer never asks and nobody else acts, the loss stays with the buyer.
- **Two readings of a clause.** Does "delivery" mean the box reaching the doorstep, or the buyer picking it up? A photo sent 50 hours after the first and 30 hours after the second is late under one reading and on time under the other. Tally both, and say which reading each result depends on.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The rented pressure washer  
> A rental shop finds that 4 of every **200** rentals end with a burnt-out motor, costing $150 to repair. The agreement says: "Renter pays for motor damage caused by running the machine without water. Shop bears all other motor failures." Of the 4 failures, 3 came from running dry and 1 did not. Assume the cause is agreed and all required payments are made.
>
> Find the expected loss per rental. Split it between renter and shop. Who is the risk bearer?

> [!check]- Answer & Why  
> Total loss: $4 \times \$150 = \$600$ over 200 rentals, so **$3.00 per rental**.
>
> - Running dry: $3 \times 150 = 450$, and $450 \div 200$ = **$2.25** falls on renters.
> - Other failures: $1 \times 150 = 150$, and $150 \div 200$ = **$0.75** falls on the shop.
>
> The bearer depends on the cause. Divide by 200, the number of cases actually tallied, not by 100 out of habit. The $2.25 is an average over **all** renters. A renter who runs the machine dry and burns it out pays $150, and one who never does so pays nothing under the first sentence.

> [!question] Problem 2 (new setting): The shared driveway  
> Ben owns a strip of land. His neighbor Carla has a written right to drive across it (lawyers call such a right an **easement**). So Ben owns the strip, yet Carla holds a real right to use it.
>
> A drain pipe under the strip serves only Ben's house. Their agreement says: "User repairs damage caused by the User's vehicles." In records of similar properties, 2 in 100 such pipes collapse in a year, costing $9,000 each. Suppose that of those 2, one is crushed by a delivery truck that counts as Carla's vehicle, and one fails from age. Assume no statute or court decision adds another duty.
>
> Find the expected yearly loss and each neighbor's share. Carla says, "Two percent is basically never, so ignore it." Reply.

> [!check]- Answer & Why  
> Total per 100 property-years: $2 \times \$9{,}000 = \$18{,}000$, so the expected loss is **$180 per year**.
>
> - **Truck collapse:** the trigger (damage caused by User's vehicles) is met. Carla bears it: $90 per year on average.
> - **Age collapse:** her vehicles did not cause it, so the clause is not triggered. With no other rule, the loss stays with Ben, whose pipe it is: $90 per year on average.
>
> **Reply to Carla:** rare does not mean negligible. In the bad year she does not pay $90. She faces the full **$9,000**. Ben faces the same if the pipe fails from age.
>
> The procedure carried over from parcels to land because the structure matches: count the cases, size the loss, then apply the rule to each kind of bad case.

### Retention Anchors

**Decision triggers**

- You see "might," "in case of," or "risk of": start a tally.
- You see "if," "unless," or "caused by": the bearer may differ from case to case.

```mermaid
flowchart TD
  A[Name the bad event] --> B[Count cases out of 100 or more]
  B --> C[Size the loss in each case]
  C --> D[Total loss divided by all cases]
  D --> E[Apply the rule to each bad case]
  E --> F[Name who ends up out of pocket]
  F --> G[Check shares add to the total]
  G --> H[Report the worst case too]
```

**Invariants**

- Expected loss = chance × size.
- All bearers' shares add up to the whole loss.

**Error traps**

- "Each parcel loses $1.80." No. Each loses $0 or $60.
- "The chance is tiny, so skip it." Multiply first, and look at the worst case.
- "The clause says Seller refunds, so Seller bears everything." Check the conditions and whether the required claim was made.
