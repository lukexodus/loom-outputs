## Feathers and Bricks: Chargeable Weight

### Advance Organizer

**Goal.** Given a carton's outer size, its weight and a carrier's pricing rule, you will work out what weight you will be billed for, and predict how repacking changes the freight bill.

**What you already have.**

- *Boxes and Movers:* cargo is measured in **kilograms (kg)** and **cubic meters (m³)**. Here those two measures compete to set the price.
- *Modes, Door to Door:* each mode has its own cost, speed, capacity and emissions profile, and a shipment passes through handoffs on the way.
- *Arithmetic:* multiply, divide and compare.

**When this applies.** Use it when a price is quoted per kg, or per "tonne or cubic meter". This is typical of air cargo, parcel couriers, shared sea containers and some trucking.

### Two Crates, One Space

Picture two crates in an aircraft hold. Each is a cube 50 cm on every side. One is stuffed with pillows and weighs 5 kg. The other is filled with steel bolts and weighs 250 kg.

<!-- tapestry-visual:start id=ch04.it02.v1 -->
![Two equal-sized cutaway crates in an aircraft hold, one full of pillows with a low scale needle and one full of steel bolts with a high scale needle.](Attachments/ch04_it02_v1.jpg)
*Equal space, unequal weight: the carrier has to price both.*
<!-- tapestry-visual:end id=ch04.it02.v1 -->

> [!question] Entry Prediction  
> Air freight costs $5 per kg (an illustrative rate). The pillow shipper expects to pay $5 \times 5 = 25$ dollars. Will the bill be $25? If not, why would a carrier charge differently?

> [!check]- Answer & Why  
> No. Under a common air cargo rule the pillow crate is billed as about **21 kg**, or **$105**. The bolt crate is billed at its 250 kg, or $1,250.
>
> An aircraft can run out of **lifting ability** or out of **space**. Pillows use up very little lifting ability but a real amount of space, and nobody else can use that space. The carrier therefore charges the pillows for the room they take.
>
> The tempting idea that "freight is billed on scale weight" works for the bolts and fails for the pillows.

### Conceptual Why: Turning Space into Kilograms

A carrier wants one number to multiply by its rate. So it converts your carton's space into an equivalent weight, using an exchange rate it chooses.

- **Volume** is the space the carton takes: length × width × height. In centimeters, the result is in cubic centimeters (cm³). One m³ is 1,000,000 cm³.
- The **volume divisor** is the carrier's exchange rate: how many cm³ count as 1 kg.
- **Volumetric weight** (also called *dimensional weight*) is the weight your space "counts as":

$$
\text{volumetric weight (kg)} = \frac{L \times W \times H \ (\text{cm})}{\text{divisor}}
$$

- **Chargeable weight** is the number you pay on. It is the **greater** of actual weight (what the scale shows, packaging included) and volumetric weight.

$$
\text{chargeable weight} = \text{the larger of (actual, volumetric)}
$$

It is the larger of the two, never their sum.

```mermaid
flowchart TD
    A["Packed carton, ready to ship"] --> B["Weigh it: actual weight"]
    A --> C["Measure outer length, width, height"]
    C --> D["Divide volume by the carrier's divisor: volumetric weight"]
    B --> E{"Which is larger?"}
    D --> E
    E -->|"Volumetric"| F["Space sets the bill"]
    E -->|"Actual"| G["Scale sets the bill"]
    F --> H["Chargeable weight x rate = weight-based freight"]
    G --> H
```

### The Density Threshold: Which Side Are You On?

**Density** is how much weight is packed into each unit of space, in kg per m³. The **density threshold** is the density at which actual and volumetric weight are exactly equal.

To find it, set actual weight equal to volume ÷ divisor, then rearrange to get weight ÷ volume. Converting cm³ to m³ gives:

$$
\text{density threshold (kg per m³)} = \frac{1{,}000{,}000}{\text{divisor}}
$$

- **Below** the threshold, the cargo is light for its size, so **space** sets the bill.
- **Above** it, the cargo is heavy for its size, so the **scale** sets the bill.

| Service (common conventions) | Exchange rate | Threshold |
| --- | --- | --- |
| General air cargo | 6,000 cm³ per kg | about 167 kg per m³ |
| Many express couriers | 5,000 cm³ per kg | 200 kg per m³ |
| Shared sea container (LCL) | 1 m³ counts as 1 tonne (1,000 kg) | 1,000 kg per m³ |

These are conventions, not laws of nature. Always read the rule on your own quote.

Notice the direction: a **smaller** divisor produces a **larger** volumetric weight.

### Worked Example: The Cheaper Chip Sensor That Costs More

*Hypothetical case.* A blocked sea chokepoint forces a factory to fly in 1,000 semiconductor sensor modules. Two suppliers offer the same part, 20 modules per carton, so either order is 50 cartons. The air rule uses a 6,000 divisor at $5 per chargeable kg.

|  | Supplier A | Supplier B |
| --- | --- | --- |
| Price per module | $12.00 | $12.60 |
| Carton (cm) | 60 × 50 × 40 | 50 × 40 × 30 |
| Actual weight per carton | 8 kg | 7.5 kg |

**Supplier A, step by step**

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Volume | 60 × 50 × 40 = 120,000 cm³ | Outer size is the space the carton blocks |
| 2. Volumetric weight | 120,000 ÷ 6,000 = 20 kg | Converts space into billable kg |
| 3. Chargeable weight | larger of 8 and 20 = **20 kg** | The scarcer resource here is space |
| 4. Shipment | 50 × 20 = 1,000 kg | Scale up to the whole order |
| 5. Freight | 1,000 × $5 = **$5,000** | Rate applies to chargeable kg |

Billing on scale weight alone would have predicted 400 kg and $2,000, which is $3,000 too low.

**Supplier B, same steps:** 60,000 cm³ ÷ 6,000 = 10 kg volumetric, against 7.5 kg actual. Chargeable weight is **10 kg** per carton, 500 kg in total, so freight is **$2,500**.

**Back to the cost ledger**

| Per module | Supplier A | Supplier B |
| --- | --- | --- |
| Purchase price | $12.00 | $12.60 |
| Air freight | $5.00 | $2.50 |
| **Price plus freight** | **$17.00** | **$15.10** |

The lower unit price loses by $1.90 per module. A full total cost of ownership (TCO) ledger would add duty, insurance and the other lines, which are set aside here to isolate packaging. On these two lines, B's price could rise to $14.50 before the two suppliers tie.

### Predicting What Repacking Will Do

B's carton has a density of $7.5 \div 0.06 = 125$ kg per m³. That is still below 167, so shrinking it further would still cut the bill. The savings stop when volume reaches $7.5 \times 6{,}000 = 45{,}000$ cm³.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Chargeable weight against carton volume for a 7.5 kg carton (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" font-size="15" fill="currentColor">7.5 kg carton, divisor 6,000 (svg_diagram)</text>  
<line x1="70" y1="300" x2="620" y2="300" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="300" x2="70" y2="35" stroke="currentColor" stroke-width="1.5" />  
<line x1="272.5" y1="300" x2="272.5" y2="60" stroke="currentColor" stroke-width="1" stroke-dasharray="5 5" />  
<polyline points="70,202.5 272.5,202.5 610,40" fill="none" stroke="`#2f80ed`" stroke-width="4" />  
<circle cx="340" cy="170" r="6" fill="`#2f80ed`" />  
<text x="352" y="188" font-size="13" fill="currentColor">B's carton: 10 kg</text>  
<text x="170" y="145" text-anchor="middle" font-size="13" fill="currentColor">Scale sets the bill</text>  
<text x="170" y="163" text-anchor="middle" font-size="13" fill="currentColor">(shrinking saves nothing)</text>  
<text x="430" y="90" text-anchor="middle" font-size="13" fill="currentColor">Space sets the bill</text>  
<text x="430" y="108" text-anchor="middle" font-size="13" fill="currentColor">(shrinking saves money)</text>  
<text x="62" y="207" text-anchor="end" font-size="12" fill="currentColor">7.5</text>  
<text x="62" y="44" text-anchor="end" font-size="12" fill="currentColor">20</text>  
<text x="70" y="318" text-anchor="middle" font-size="12" fill="currentColor">0</text>  
<text x="272.5" y="318" text-anchor="middle" font-size="12" fill="currentColor">45,000</text>  
<text x="610" y="318" text-anchor="middle" font-size="12" fill="currentColor">120,000</text>  
<text x="345" y="345" text-anchor="middle" font-size="13" fill="currentColor">Carton volume (cm³)</text>  
<text x="22" y="170" text-anchor="middle" font-size="13" fill="currentColor" transform="rotate(-90 22 170)">Chargeable weight (kg)</text>  
</svg>

The same logic gives a quick prediction table:

| What sets the bill now | Shrink the carton | Make the contents lighter |
| --- | --- | --- |
| Space | Bill falls, until volumetric meets actual | No change |
| Scale | No change | Bill falls, until actual meets volumetric |

### Faded Example

A shipment has 30 identical cartons of machine parts. The rule uses a 6,000 divisor at $4 per kg, and compares **shipment totals**. Now: each carton is 80 × 60 × 50 cm and 22 kg. Proposal: repack to 70 × 50 × 40 cm and 21 kg, for $6 of labor and material per carton.

> [!question] Fill in steps 2 to 5
>
> 1. **Current bill (done for you):** volumetric weight is $80 \times 60 \times 50 \div 6{,}000 = 40$ kg per carton, or 1,200 kg in total. Actual total is 660 kg. Chargeable is 1,200 kg, so freight is $4,800.
> 2. New volumetric total = ______
> 3. New actual total and chargeable weight = ______
> 4. Net saving after repacking cost = ______
> 5. Would shrinking the new carton further still help? At what volume would it stop? ______

> [!check]- Answer & Why  
> 2. $70 \times 50 \times 40 = 140{,}000$ cm³, and $140{,}000 \div 6{,}000 \times 30 = 700$ kg.  
> 3. Actual is $21 \times 30 = 630$ kg. Chargeable is the larger figure, **700 kg**.  
> 4. New freight is $700 \times 4 = 2{,}800$ dollars, a saving of $2,000. Repacking costs $30 \times 6 = 180$ dollars, so the net saving is **$1,820**. The repacking cost belongs in the ledger too.  
> 5. Yes, because volumetric (700 kg) still exceeds actual (630 kg). It stops helping at $21 \times 6{,}000 = 126{,}000$ cm³ per carton. Below that, the scale sets the bill.

### Boundary Conditions & Failure Modes

**Carton by carton, or whole shipment?** This can change the answer.

| Carton | Actual | Volumetric | Billed separately |
| --- | --- | --- | --- |
| Dense | 30 kg | 10 kg | 30 kg |
| Bulky | 5 kg | 25 kg | 25 kg |
| **Totals** | **35 kg** | **35 kg** | **55 kg** |

Compared on totals, the bill is **35 kg**, because the dense carton offsets the bulky one. Compared per carton, it is **55 kg**. General air cargo is commonly compared on totals and many parcel services per package, but the carrier's price rules decide.

**Other places the simple procedure breaks:**

- **Full container (FCL):** you usually pay a price per container, so chargeable weight is not the method. Fitting more units inside still lowers freight per unit.
- **Rounding and minimums:** air cargo weights are commonly rounded up, often to the next half kg. There may also be a minimum charge or cheaper rates for larger weight bands.
- **Pallets and odd shapes:** measure the outermost length, width and height, including the pallet and any bulge. Cargo that cannot be stacked on may be charged for extra space.
- **Too little protection:** a smaller carton that lets parts break moves cost from the freight line to the cost of poor quality.

The idea that "packaging size does not affect transport cost" is false wherever space sets the bill. It can look true for dense cargo, but only until the packaging grows enough to cross the threshold.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: two carriers  
> You ship 40 cartons, each 45 × 40 × 35 cm and 9 kg. Ignore rounding and minimums.
>
> - Carrier 1: divisor 5,000, rate $6 per kg
> - Carrier 2: divisor 6,000, rate $7 per kg
>
> (a) Which is cheaper? (b) You repack each carton to 40 × 40 × 30 cm and 8.8 kg. Which is cheaper now, and why?

> [!check]- Answer & Why  
> **(a)** Each carton is 63,000 cm³.
>
> - Carrier 1: 12.6 kg × 40 = 504 kg, and 504 × $6 = **$3,024**.
> - Carrier 2: 10.5 kg × 40 = 420 kg, and 420 × $7 = **$2,940**.
>
> Carrier 2 is cheaper despite its higher rate, because its divisor turns the same space into fewer kg.
>
> **(b)** Each carton is now 48,000 cm³.
>
> - Carrier 1: volumetric 9.6 kg beats actual 8.8 kg, giving 384 kg and **$2,304**.
> - Carrier 2: actual 8.8 kg beats volumetric 8.0 kg, giving 352 kg and **$2,464**.
>
> The ranking flips. The new density is about 183 kg per m³, above Carrier 2's threshold (167) but below Carrier 1's (200). Carrier 2's generous divisor no longer helps, while its higher rate still hurts.

> [!question] Transfer: flat-pack furniture by sea  
> You ship 40 boxes, each 1.2 × 0.6 × 0.25 m and 30 kg, in a shared container. The price is $90 per tonne or per m³, whichever gives the larger number.
>
> (a) What is the freight? (b) A designer can either make each box 20% lighter or reduce its 0.25 m thickness to 0.20 m. Which saves money? (c) If the original boxes flew under a 6,000 divisor, would the lighter design reduce chargeable weight?

> [!check]- Answer & Why  
> **(a)** Volume is 40 × 0.18 = 7.2 m³ and weight is 1.2 tonnes. The larger number is 7.2, so freight is 7.2 × $90 = **$648**.
>
> **(b)** Only the thinner box saves money. Volume falls to 5.76 m³ and freight to **$518.40**, a saving of $129.60. A lighter box changes nothing because space already sets the bill.
>
> **(c)** **No.** By air, volumetric weight is $7{,}200{,}000 \div 6{,}000 = 1{,}200$ kg, exactly equal to the actual 1,200 kg. The boxes sit on the threshold. Making them 20% lighter drops actual weight to 960 kg, but volumetric weight stays at 1,200 kg, so you still pay for 1,200 kg.

### Retention Anchors

**Decision triggers**

- A quote per kg, or per "tonne or m³": calculate **both** weights before estimating the bill.
- A repacking or supplier proposal: ask what sets the bill now, space or scale.
- Comparing carriers: compare **chargeable weight × rate**, not rate alone.

**Invariants**

- Chargeable weight is the larger of actual and volumetric.
- Density threshold in kg per m³ is 1,000,000 ÷ divisor.
- Changing the side that does **not** set the bill saves nothing, unless the change is big enough to make it set the bill.

**Error traps**

- Using scale weight alone.
- Adding the two weights together.
- Thinking a smaller divisor helps the shipper. It raises volumetric weight.
- Measuring the product instead of the packed carton or pallet.
- Picking the lowest unit price without checking how it is packed.
