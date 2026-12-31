## Boxes and Movers

### Advance Organizer

In March 2021 the container ship *Ever Given* ran aground and blocked Egypt's Suez Canal. It could carry about 20,000 container units. A Japanese company, Shoei Kisen, owned it, while the Taiwanese shipping line Evergreen rented ("chartered") and operated it. A business with goods aboard could have booked that space through yet another firm, one that neither owned nor operated the ship.

**Refresher:** a supply chain links transformations and handoffs across supplier tiers, with goods, money and information flowing between them.

This unit zooms in on **one handoff** and asks two questions.

| Question | What you will be able to state |
| --- | --- |
| **How big is the shipment?** | Weight, volume and container count |
| **Who handles the movement?** | Who physically moves it and who arranges it |

> [!question] Entry Prediction  
> A factory has two loads, each weighing 10,000 kg: one of steel bolts and one of empty plastic bottles.
>
> 1. Will they need the same number of shipping containers?
> 2. If the factory hires a "freight forwarder" to send them by sea, whose ship do you expect them to ride on?

> [!check]- Answer & Why
>
> 1. **No.** The bottles are mostly air, so they take far more room. With the planning figures used below, the bolts fit in one large container, while bottles weighing 50 kg per cubic meter need four.
> 2. **Usually a shipping line's ship**, not the forwarder's. The forwarder arranges space on it.

### Chunked Structure & Dual Coding

#### 1. Three ways to size a shipment

| Measure | What it tells you | How to get it |
| --- | --- | --- |
| **Kilograms (kg)** | How heavy | Weight per carton × number of cartons |
| **Cubic meters (m³)** | How much room | Length × width × height (in meters) × number of cartons |
| **Container count** | How many steel boxes | Compare both totals with what one box can take |

A **shipping container** is a standard steel box that can move between ships, trains and trucks without unpacking the goods inside. The two basic lengths are 20 feet (about 6 m) and 40 feet (about 12 m).

- **TEU** (twenty-foot equivalent unit): one 20-foot box counts as 1 TEU.
- **FEU** (forty-foot equivalent unit): one 40-foot box counts as 1 FEU, which equals 2 TEU.

| Box | Count | Approximate inside room | Planning room used here | Approximate cargo weight limit |
| --- | --- | --- | --- | --- |
| **20-foot** | 1 TEU | 33 m³ | **28 m³** | **28,000 kg** |
| **40-foot** | 2 TEU = 1 FEU | 67 m³ | **58 m³** | **26,500 kg** |

These are round figures for standard dry boxes. "Planning room" is smaller than inside room because cartons leave gaps. Actual limits vary by container, and road rules can impose a lower weight limit.

Notice that the 40-foot box has about **twice the room** but **no extra weight allowance**.

#### 2. Picture the two limits

**Figure: two limits, one 40-foot box (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 205" width="100%" role="img" aria-label="Two identical 40-foot containers. Steel bolts hit the weight limit while filling only a shallow layer. Empty bottles fill the planning room while weighing little.">  
<title>Two limits, one box (svg_diagram)</title>  
<text x="150" y="20" text-anchor="middle" font-size="15" font-weight="bold" fill="currentColor">Steel bolts</text>  
<rect x="30" y="35" width="240" height="120" fill="none" stroke="currentColor" stroke-width="2" />  
<rect x="30" y="134" width="240" height="21" fill="`#d97706`" fill-opacity="0.8" />  
<text x="150" y="90" text-anchor="middle" font-size="13" fill="currentColor">room left, but no weight left</text>  
<text x="150" y="175" text-anchor="middle" font-size="13" fill="currentColor">10 of 58 cubic meters used</text>  
<text x="150" y="195" text-anchor="middle" font-size="13" font-weight="bold" fill="currentColor">26,500 kg: WEIGHT limit hit</text>  
<text x="450" y="20" text-anchor="middle" font-size="15" font-weight="bold" fill="currentColor">Empty bottles</text>  
<rect x="330" y="35" width="240" height="120" fill="`#2563eb`" fill-opacity="0.3" stroke="currentColor" stroke-width="2" />  
<text x="450" y="100" text-anchor="middle" font-size="13" fill="currentColor">no room left</text>  
<text x="450" y="175" text-anchor="middle" font-size="13" fill="currentColor">58 of 58 cubic meters used</text>  
<text x="450" y="195" text-anchor="middle" font-size="13" font-weight="bold" fill="currentColor">2,900 kg: ROOM limit hit</text>  
</svg>

**The general rule** for one type of cargo that can be split between boxes:

1. Divide total m³ by the planning room per box, then round up.
2. Divide total kg by the weight limit per box, then round up.
3. Take the **larger** answer, because the load must satisfy both limits.

This gives an estimate. Carton shapes and safe weight placement still need a loading check.

#### 3. Worked example: room runs out first

A supplier sends 750 cartons of power adapters. Each carton measures 0.6 × 0.5 × 0.4 m and weighs 12 kg. How many 40-foot boxes are needed?

| Step | Calculation | Why this step |
| --- | --- | --- |
| Total weight | $750 \times 12 = 9{,}000$ kg | Tests the weight limit |
| Total volume | $750 \times (0.6 \times 0.5 \times 0.4) = 90$ m³ | Tests the room limit |
| Boxes by weight | $9{,}000 \div 26{,}500 = 0.34$, so **1** | A part box still needs a whole box |
| Boxes by room | $90 \div 58 = 1.55$, so **2** | Same rounding reason |
| Choose | Larger of 1 and 2 is **2** | One box would be light enough but too small |

**Shipment description:** 9,000 kg, 90 m³, two 40-foot containers (4 TEU, or 2 FEU).

#### 4. Faded example: you finish it

A supplier sends 1,600 cartons of steel bolts. Each carton is 0.012 m³ and weighs 30 kg.

> [!question] Complete the plan
>
> - Total weight = $1{,}600 \times 30 =$ ____ kg
> - Total volume = $1{,}600 \times 0.012 =$ ____ m³
> - How many **20-foot** boxes are needed by room? By weight?
> - State the box count and TEU. Would 40-foot boxes reduce the number of boxes?

> [!check]- Answer & Why
>
> - Weight is **48,000 kg** and volume is **19.2 m³**.
> - By room: $19.2 \div 28 = 0.69$, so 1 box. By weight: $48{,}000 \div 28{,}000 = 1.71$, so 2 boxes.
> - Use **two 20-foot boxes (2 TEU)**, because weight is the tighter limit.
> - **No.** $48{,}000 \div 26{,}500 = 1.81$, so you would still need two boxes. That would be 4 TEU of space for cargo that fits within 2 TEU.

#### 5. Who moves it and who arranges it?

The **shipper** here is the business sending the goods.

| Role | Core job | Typical equipment |
| --- | --- | --- |
| **Carrier** | **Physically moves** the goods | Operates ships, planes, trains or trucks, whether owned or rented |
| **Freight forwarder** | **Arranges** the movement for a customer: books space and coordinates handoffs | Usually operates no ocean ships or cargo planes |

```mermaid
flowchart LR
    S["Shipper<br/>sends the goods"]
    F["Freight forwarder<br/>arranges"]
    T["Trucking company<br/>carrier for road leg"]
    O["Shipping line<br/>carrier for sea leg"]
    B["Buyer<br/>receives the goods"]
    S ==>|goods| T
    T ==>|goods| O
    O ==>|goods, later legs omitted| B
    S -.->|request and payment| F
    F -.->|booking and payment| T
    F -.->|booking and payment| O
```

**Read the arrows:** thick arrows show the goods. Dotted arrows show arrangements and payments. A **leg** is one stretch of the journey.

This is one common setup. A shipper can also book directly with a carrier, and the buyer may be the one who hires the forwarder.

#### 6. Worked example, then your turn

**Worked:** Mika Electronics asks BlueDesk to send one box overseas. BlueDesk reserves space with North Star Line, which sails the ship.

1. **Who operates the vehicle?** North Star Line, so it is the carrier.
2. **Who organizes the service for the customer?** BlueDesk, so it is the forwarder.
3. **Whose goods are being sent?** Mika's, and Mika is the shipper.

> [!question] Faded example  
> Coral Foods phones PortPal to organize an air shipment. PortPal reserves space on a SkyFreight plane. RoadRunner's driver takes the cartons to the airport in a RoadRunner truck. Name every carrier and the forwarder.

> [!check]- Answer & Why  
> **Carriers:** SkyFreight (air leg) and RoadRunner (road leg), because each physically moves the cartons. **Forwarder:** PortPal, because it organizes the movement. Coral Foods is the shipper. One journey can have several carriers.

### Discriminative Contrast

| Confusable pair | First | Second | Test to apply |
| --- | --- | --- | --- |
| **kg vs m³** | Heaviness | Room taken | Which container limit is reached first? |
| **Box count vs TEU** | Number of physical boxes | Size-adjusted count | Count each 40-foot box as 2 TEU |
| **Carrier vs forwarder** | Moves | Arranges | Who operates the vehicle on this leg? |

**"The forwarder booked the ship, so it must own it."** Booking space does not transfer ownership, just as a travel agent can book your flight without owning the plane.

Company names do not settle the role. Some business groups both operate vehicles and offer forwarding, and some forwarders run their own trucks. Classify the **job being done on that shipment and leg**. Legal contracts can also give a forwarder a carrier's responsibilities; "carrier" in this unit means the physical mover.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Size an unfamiliar load  
> You have 1,000 cartons of foam packaging. Each measures 0.6 × 0.5 × 0.4 m and weighs 4 kg. Give the weight, volume, number of 40-foot boxes, TEU and FEU.

> [!check]- Answer & Why
>
> - Weight: $1{,}000 \times 4 = 4{,}000$ kg.
> - Volume: $1{,}000 \times 0.12 = 120$ m³.
> - By room: $120 \div 58 = 2.07$, so **3 boxes**. By weight: 1 box.
> - Result: **three 40-foot boxes = 6 TEU = 3 FEU**.
>
> Two boxes give only 116 m³ of planning room, so you must round up even though 2.07 is close to 2.

> [!question] 2. Translate a container plan  
> A plan lists six 20-foot boxes and eight 40-foot boxes. How many physical boxes, TEU and FEU is that?

> [!check]- Answer & Why  
> There are **14 physical boxes**. TEU are $6 + (8 \times 2) = 22$. FEU are $22 \div 2 = 11$. TEU and FEU adjust for box length, so they need not match the number of boxes.

> [!question] 3. Challenge a claim  
> "Our forwarder ships to 90 ports, so it must have a large fleet. Our cargo weighs only 5,000 kg, so it will easily fit in one 20-foot box." Find both errors.

> [!check]- Answer & Why
>
> - **Reach does not show ownership or operation.** A forwarder can serve many ports by booking with many carriers.
> - **Weight does not show volume.** At 50 kg per m³, 5,000 kg takes 100 m³, far beyond the 28 m³ planning room of one 20-foot box.

> [!question] 4. Describe a handoff from memory  
> A chip-equipment supplier sends one 20-foot box holding 6,000 kg and 18 m³ of parts. It hires AxisCargo to organize the trip, and Meridian Line sails the box. Describe the shipment and both roles in two sentences.

> [!check]- Answer & Why  
> "The shipment is 6,000 kg and 18 m³ in one 20-foot container (1 TEU). AxisCargo is the freight forwarder that arranges the movement, and Meridian Line is the carrier that physically moves it by sea."
>
> A complete description keeps size and roles separate. Note that the 18 m³ is the cargo's volume, while 1 TEU counts the box used.

### Retention Anchors

- **kg = heavy. m³ = roomy.** Check both.
- **Box count:** calculate by room and by weight, round each up, take the larger.
- **20-foot = 1 TEU. 40-foot = 2 TEU = 1 FEU.**
- **A 40-foot box gives more room, not more weight allowance.**
- **Carrier moves. Forwarder arranges.**
- **Booked is not owned.**
