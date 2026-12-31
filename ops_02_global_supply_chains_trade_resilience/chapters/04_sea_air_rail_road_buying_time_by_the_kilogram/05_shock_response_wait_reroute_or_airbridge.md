## Shock Response: Wait, Reroute, or Air-Bridge

### Advance Organizer

**Goal:** when a shipment is blocked or late, you will find how many days you will run short, then compare waiting, rerouting and flying in *only as much as you need*.

**Use this when** goods you depend on will arrive after your stock runs out.

**Quick refreshers**

- A **fixed cost** stays the same as output changes, a **variable cost** rises with each unit, and a **sunk cost** is already spent whatever you choose next.
- A detour lengthens each voyage, so the same ships carry less per month and freight space gets tighter.
- A ten-minute fire at a Philips chip plant in 2000 hurt Ericsson far more than Nokia, largely because Nokia noticed and acted sooner.
- Air freight tends to suit goods with high **value density** (value per kilogram), because faster transit saves more carrying cost on them.
- Plan for the **late case** arrival date, because an average date will often be missed.

**Two new terms**

- **Expediting** means paying extra to get goods sooner.
- An **air bridge** is a limited batch flown in to keep you running until the slower shipment arrives.

> [!question] Entry Prediction  
> A washing machine plant has 9 days of circuit boards left. The ship carrying 8,000 more will not deliver until day 21. Waiting costs nothing in extra freight. Flying costs a lot.
>
> Which is likely cheapest: **wait**, **fly all 8,000**, or **something else**? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Something else: fly only enough to cover the days you would otherwise be stopped.**
>
> Waiting produces no freight invoice, but an idle line loses money every day. Flying all 8,000 pays a premium on many boards that are not needed until after the ship has arrived.

### Conceptual Why + Worked Example

#### The situation

A plant builds 200 washing machines a day. Each needs one motor control board, a circuit assembly carrying semiconductor chips, bought from one supplier and normally shipped by sea.

- Stock on hand: 1,800 boards.
- A canal closure sends the ship the long way round. The carrier says "about day 19, possibly day 21."
- Today is day 0.

#### Step 1: Find the supply gap in days

Days of cover: $1{,}800 \div 200 = 9$ days.

Use the late case, day 21.

$$
\text{Gap} = 21 - 9 = 12 \text{ days}
$$

**Why:** the delay matters only after your stock is gone. The ship may be much more than 2 days late against its plan, but the number that drives your decision is the 12 days without boards.

#### Step 2: Price one stopped day

Each machine sells for $300 and has $230 of variable cost. The $70 difference is the **margin** it contributes.

The **daily cost of a stoppage** is the margin you lose for each day you cannot produce:

$$
200 \times 70 = 14{,}000 \text{ dollars per day}
$$

**Why margin and not sales revenue:** if you do not build a machine, you also do not spend its $230 of variable cost. Fixed costs such as rent are paid in every option, so they do not change the comparison.

So **waiting** costs $12 \times 14{,}000 = 168{,}000$ dollars. It is far from free.

#### Step 3: Find when flown boards could arrive

The supplier can pull finished boards from your next order. Packing, booking, flying and customs clearance mean they are usable on **day 11**.

(svg_diagram) Gap timeline

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 180" role="img" aria-label="(svg_diagram) Stock covers days 0 to 9, the line stops from day 9 to day 11, the air bridge covers day 11 to day 21, and ship cargo is usable on day 21">  
 <title>(svg_diagram) Gap timeline</title>  
 <rect x="0" y="0" width="720" height="180" fill="`#ffffff`" />  
 <g font-family="sans-serif" font-size="14" fill="`#111111`">  
 <text x="510" y="28" text-anchor="middle">Supply gap: day 9 to day 21 = 12 days</text>  
 <path d="M330 52 L330 40 L690 40 L690 52" fill="none" stroke="`#111111`" stroke-width="2" />  
 <rect x="60" y="62" width="270" height="44" fill="`#b7e1b0`" stroke="`#111111`" />  
 <rect x="330" y="62" width="60" height="44" fill="`#f4a6a0`" stroke="`#111111`" />  
 <rect x="390" y="62" width="300" height="44" fill="`#a9cdf2`" stroke="`#111111`" />  
 <text x="195" y="89" text-anchor="middle">Stock on hand</text>  
 <text x="360" y="89" text-anchor="middle">Stop</text>  
 <text x="540" y="89" text-anchor="middle">Air bridge</text>  
 <text x="60" y="130" text-anchor="middle">Day 0</text>  
 <text x="330" y="130" text-anchor="middle">Day 9</text>  
 <text x="390" y="130" text-anchor="middle">Day 11</text>  
 <text x="690" y="130" text-anchor="end">Day 21</text>  
 <text x="690" y="158" text-anchor="end">Ship cargo usable</text>  
 </g>  
</svg>

The gap now has two parts:

- **Days 9 to 11:** 2 stopped days that this air option cannot prevent.
- **Days 11 to 21:** 10 days that it can cover.

#### Step 4: Size the bridge

$$
200 \text{ boards per day} \times 10 \text{ days} = 2{,}000 \text{ boards}
$$

This is a **split shipment**: part of one order goes by air and the rest goes by sea. Here 2,000 boards from the next order fly, and its remainder sails on the normal schedule. You are not buying extra boards, only moving some earlier.

**Why not more:** a flown board needed after day 21 prevents no stoppage, because the delayed ship's boards are there by then.

#### Step 5: Cost the bridge

Air carriers charge on **chargeable weight**, the greater of actual weight and volumetric (space-based) weight. This carrier counts 6,000 cubic centimeters as 1 kg.

| Item per board | Value |
| --- | --- |
| Actual weight | 0.5 kg |
| Volume | 4,800 cubic cm |
| Volumetric weight: $4{,}800 \div 6{,}000$ | 0.8 kg |
| Chargeable weight | 0.8 kg |

Air rates have jumped during the disruption to $8 per kg.

| Bridge cost line | Dollars |
| --- | --- |
| Air freight: $2{,}000 \times 0.8 \times 8$ | 12,800 |
| Less sea freight no longer paid: $2{,}000 \times 0.15$ | −300 |
| Booking, repacking and extra clearance fees | 1,500 |
| **Premium for the bridge** | **14,000** |
| Plus 2 stopped days: $2 \times 14{,}000$ | 28,000 |
| **Total for this option** | **42,000** |

**Why the delayed ship's freight is missing:** that shipment is already committed. Assume its charge is the same in every option, so it cannot change which is best.

#### Step 6: Compare with the other choices

The carrier also offers to unload your boards at a nearer port and truck them in. They would be usable on day 17, for $9,000 extra.

| Option | Stopped days | Stop cost | Extra spend | Total |
| --- | --- | --- | --- | --- |
| Wait | 12 | 168,000 | 0 | 168,000 |
| Reroute | 8 | 112,000 | 9,000 | 121,000 |
| **Air bridge + sea** | **2** | **28,000** | **14,000** | **42,000** |
| Reroute + shorter air bridge | 2 | 28,000 | 18,000 | 46,000 |
| Fly 8,000 boards, if available | 2 | 28,000 | 51,500 | 79,500 |

**Read the last two rows carefully.**

- Adding the reroute cuts the bridge to 6 days and saves $5,000 of air cost, but it costs $9,000.
- Flying 8,000 boards costs $37,500 more than the sized bridge and prevents **zero** additional stopped days.

#### Stress-test the choice

- **What would flip it?** Let $M$ be the lost margin per day. Waiting and bridging tie when $12M = 2M + 14{,}000$, so $M = 1{,}400$. Below $1,400 per day, waiting beats the bridge.
- **Why size for day 21 and not day 19?** The 2 extra days of boards add $2,500 of premium. Being caught 2 days short would cost $28,000. If the ship comes early, you have paid for some protection you did not use.
- **What does this do to total cost of ownership?** If a shock like this happens about once in 10 years, its expected cost is $42{,}000 \div 10 = 4{,}200$ dollars a year. A supplier with the lowest unit price may not have the lowest total cost once such lines are added.

#### The procedure in general

```mermaid
flowchart TD
    A["Count days of cover"] --> B["Get late-case arrival of delayed goods"]
    B --> C{"Arrival later than cover?"}
    C -- No --> D["No gap: monitor the date"]
    C -- Yes --> E["Price one stopped day"]
    E --> F["Find arrival day of each faster option"]
    F --> G["Size only the days each option can cover"]
    G --> H["Total = stop cost + extra spend"]
    H --> I["Pick lowest total, then test what flips it"]
```

For an air bridge, with daily use $u$:

$$
\text{Bridge units} = u \times (\text{delayed arrival day} - \text{bridge start day})
$$

The **bridge start day** is the *later* of the day stock runs out and the day flown goods are usable. If that day is on or after the delayed arrival, the bridge is useless.

### Faded Example

An e-bike maker builds 50 bikes a day, each using one motor controller.

| Fact | Value |
| --- | --- |
| Controllers in stock | 350 |
| Delayed ship cargo usable (late case) | day 18 |
| Flown controllers usable | day 6 |
| Lost margin per bike | $200 |
| Actual weight / volume per controller | 0.9 kg / 3,000 cubic cm |
| Air rate (6,000 cubic cm = 1 kg) | $7 per kg |
| Sea freight avoided per flown controller | $0.30 |
| Fixed expediting fee | $1,200 |
| Reroute alternative | usable day 15, costs $6,000 |

Steps done for you: cover is $350 \div 50 = 7$ days, the gap is $18 - 7 = 11$ days, and a stopped day costs $50 \times 200 = 10{,}000$ dollars.

> [!question] Fill the missing steps
>
> 1. On which day must flown controllers start covering production, and how many are needed?
> 2. What is the chargeable weight of one controller?
> 3. What is the total cost of the air bridge?
> 4. Compare it with waiting, rerouting, and rerouting plus a shorter bridge.

> [!check]- Answer & Why
>
> 1. **Day 7, needing** $50 \times (18 - 7) = 550$ controllers. Air could deliver on day 6, but stock lasts through day 7. There is no unavoidable stop.
> 2. **0.9 kg.** Volumetric weight is $3{,}000 \div 6{,}000 = 0.5$ kg, so actual weight is greater.
> 3. **$4,500.** Each unit's premium is $0.9 \times 7 - 0.30 = 6.00$ dollars. Then $550 \times 6 + 1{,}200 = 4{,}500$.
> 4. **The air bridge alone wins.**
>    - Wait: $11 \times 10{,}000 = 110{,}000$.
>    - Reroute: $8 \times 10{,}000 + 6{,}000 = 86{,}000$.
>    - Reroute plus bridge: 8 days means 400 units, so $400 \times 6 + 1{,}200 + 6{,}000 = 9{,}600$.
>
> The reroute saves only $900 of air cost (150 controllers at $6) while costing $6,000.

### Boundary Conditions & Failure Modes

#### Physical limits

- **Cargo already at sea usually cannot be flown.** A bridge needs units from somewhere else: supplier stock, new production or another warehouse.
- **Air buys transport time, not production.** When chip factories have given their capacity to other customers, a faster plane cannot move chips that have not been made.
- **Space and rules can block you.** Air capacity may be scarce, and some goods, such as many lithium batteries, face tight air restrictions.
- **Slow decisions enlarge the gap.** In the washing machine case, if a day of hesitation pushes the air arrival from day 11 to 12, it costs another $14,000 stopped day, less a small saving in freight.

#### Cost traps

- **Lost output may be recoverable.** If weekend overtime can make up the machines and customers will wait, the true loss is the overtime and related penalties, not the full margin.
- **Lost output may cost more than margin.** Contract penalties or a lost customer add to the daily figure.
- **Duty may rise.** Where customs value includes freight, expensive air freight raises the value on which duty is charged.

#### Who pays? Check before assuming

An **Incoterms rule** states where cost and risk pass between seller and buyer.

- Under **FOB, CFR or CIF**, risk passes once goods are on board at origin. A later delay at sea does not by itself make the seller pay your air bridge, even where the seller paid the ocean freight.
- Under **DAP**, the seller carries risk until arrival at the named place. The contract's delivery date and delay clauses still decide what you can recover.
- **Cargo insurance** commonly covers loss or damage but excludes losses caused by delay. Read the policy.

A later claim does not restart your line. Decide on the operational response first, and preserve the records for any dispute.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the shed kits  
> A plant builds 100 garden sheds a day, each from one steel panel kit. Margin is $15 per shed, and lost sheds cannot be made up.
>
> - Cover: 6 days. Delayed ship cargo usable: day 14.
> - Flown kits usable: day 9. Each weighs 40 kg and fills 50,000 cubic cm.
> - Air: $5 per kg, with 6,000 cubic cm = 1 kg. Sea freight avoided: $4 per kit. Fixed air fee: $2,000.
> - Reroute: cargo usable day 11, costs $3,000.
>
> Choose a response. Then state the daily lost margin at which the air bridge alone would tie with waiting.

> [!check]- Answer & Why  
> **Reroute, at a total of $10,500.**
>
> - Gap: $14 - 6 = 8$ days. A stopped day costs $100 \times 15 = 1{,}500$.
> - Chargeable weight: the greater of 40 kg and 8.3 kg, so 40 kg.
> - Flown premium per kit: $40 \times 5 - 4 = 196$.
>
| Option | Calculation | Total |
| --- | --- | --- |
| Wait | $8 \times 1{,}500$ | 12,000 |
| Air bridge (500 kits) | $3 \times 1{,}500 + 500 \times 196 + 2{,}000$ | 104,500 |
| **Reroute** | $5 \times 1{,}500 + 3{,}000$ | **10,500** |
| Reroute + air (200 kits) | $3 \times 1{,}500 + 3{,}000 + 200 \times 196 + 2{,}000$ | 48,700 |
>
> **Tie point:** $8M = 3M + 100{,}000$, so $M = 20{,}000$ dollars per day.
>
> **Why:** these kits are heavy and earn little margin. Each flown kit costs $196 extra to rescue a $15 sale.

> [!question] Transfer: the school backpacks  
> A retailer sells 100 backpacks a day during a selling season that **ends on day 20**. Margin is $12 per bag. Stock lasts through day 5. The delayed sea shipment is usable on day 25. Assume bags unsold at season's end earn nothing further.
>
> Extra bags can be bought and flown, usable on day 8. Each weighs 0.8 kg and fills 18,000 cubic cm. Air is $6 per kg (6,000 cubic cm = 1 kg), normal sea freight is $1 per bag, and the fixed fee is $1,000. The $12 margin assumes sea freight.
>
> A manager says: "We bought CIF, so the seller must pay for air. If not, fly everything we are short." Evaluate both claims.

> [!check]- Answer & Why  
> **Claim 1 is unsupported.** Under CIF, the seller pays carriage and required insurance to the destination port, but risk passes when goods are on board at origin. Without a contract term making the seller responsible for this delay, do not count on recovery.
>
> **Claim 2 is wrong: waiting is cheaper.**
>
> - The gap ends when demand ends: $20 - 5 = 15$ days, not $25 - 5 = 20$.
> - Waiting loses $15 \times 100 \times 12 = 18{,}000$.
> - Air can cover days 8 to 20, or 1,200 bags.
> - Chargeable weight is 3 kg, because volumetric weight ($18{,}000 \div 6{,}000$) exceeds 0.8 kg.
> - Premium: $1{,}200 \times (3 \times 6 - 1) + 1{,}000 = 21{,}400$.
> - Add 3 stopped selling days, $3{,}600$, for a total of $25{,}000$.
>
> Flying is $7,000 worse. Each flown bag adds $17 of premium to earn $12 of margin, before the fixed fee.
>
> **Why this differs:** waiting still has a large cost, but the cure costs more than the loss. The late shipment may have other value, such as next season's sales, which would need to be assessed separately.

### Retention Anchors

**Decision triggers**

- "The shipment is delayed": ask when stock runs out and when the goods will realistically be usable.
- "Put it on a plane": ask **how many units, for which days**.
- "Just wait": ask what one stopped day loses.

**Invariants**

- The gap starts when stock runs out, not when the shipment was originally due.
- Fly only units that prevent a loss larger than their added cost, and include the fixed fee in the total.
- Compare every option over the same period with the same cost lines.

**Error traps**

| Trap | Correction |
| --- | --- |
| "In a crisis, everything moves by air." | Size the bridge to the days it can cover, and check that it pays. |
| "Waiting costs nothing." | Lost margin is a cost even without an invoice. |
| Using sales revenue as the stoppage cost | Use lost margin, adjusted for recoverable output and penalties. |
| Pricing air on actual weight only | Use chargeable weight. |
| Assuming a faster option starts today | Count its own lead time first. |
