# Ops 02 - Global Supply Chains & Trade Resilience

## Syllabus

### Foundations: Chains, Cargo, Money, and Chance
- From Sand to Showroom: Firms, Flows, and Tiers
- Boxes and Movers
- Crossing the Border
- Percentages, Time, and Tied-Up Money
- Fixed, Variable, and Sunk Costs
- Chance as Counting

### When the Chain Breaks: Canals, Chip Plants, and Idle Lines
- Six Days in the Suez
- The Long Way Round: Detours Eat Capacity
- A Ten-Minute Fire: Nokia and Ericsson
- The Missing Chip That Stopped the Car

### Who Eats the Loss? Incoterms Risk Disputes
- Three Handoffs, Not One
- The Container Trap: FOB vs. FCA
- Paid Freight, Not Paid Risk: The C-Rules
- Insurance, Carrier Caps, and General Average
- Arrival Rules, Extremes, and Choosing a Term

### Beyond Unit Price: Total Cost of Ownership
- Making Quotes Comparable: Landed Cost
- Money on the Water
- Hidden Lines: Defects, Delay Fees, and Setup
- Currency and Cash Timing
- The Showdown: Cheapest Price, Costliest Supplier

### Sea, Air, Rail, Road: Buying Time by the Kilogram
- Modes, Door to Door
- Feathers and Bricks: Chargeable Weight
- Air vs. Sea: The Break-Even Value per Kilogram
- Reliability Beats Average Speed
- Shock Response: Wait, Reroute, or Air-Bridge

### Make, Buy, or Partner
- Dreamliner: Delegating Too Much, Too Far
- The Cost Case: Relevant Cost and Break-Even Volume
- Locked In: Specific Assets, Switching, and Holdup
- Make, Buy, or Ally

### See the Network: Concentration and Chokepoints
- Mapping Past Tier 1
- Measuring Concentration
- The Diamond: Two Suppliers That Are Really One
- Floods, Straits, and Export Controls
- Criticality Is Not Spend

### Survive the Shock: Recovery Time and the Price of Protection
- Time-to-Survive vs. Time-to-Recover
- Stress Tests Without a Crystal Ball
- The Resilience Toolkit
- Pricing the Protection
- The First 72 Hours

### Reshore, Nearshore, or Stay: Judging Unseen Plans
- Location TCO and the Break-Even Tariff
- Where Is It From? Rules of Origin
- Reshoring Is Not a Risk Eraser
- Capstone: Audit a Global Sourcing Plan
- Capstone: Command a Freight Disruption
- Capstone: Judge a Reshoring Proposal

---

# Foundations: Chains, Cargo, Money, and Chance

## From Sand to Showroom: Firms, Flows, and Tiers

## From Sand to Showroom: Firms, Flows, and Tiers

### Advance Organizer

This is the first building block of the course. Later, you will judge sourcing plans, freight disruptions and proposals to bring production home. Each judgment starts with one question: **who depends on whom?**

Start with a real case. On 19 March 2021, a fire damaged a chip factory in Naka, Japan, owned by Renesas, a major maker of chips for cars. A *chip* is a tiny electronic circuit built on a small piece of silicon. Many carmakers did not buy these chips themselves. They bought electronic parts from other companies, and the chips were inside. A carmaker could therefore depend on a factory it had never paid.

You already know the basic move from everyday buying and receiving deliveries: you order, you pay, and something arrives. A supply chain repeats that exchange many times, one business behind another.

You will learn three ideas:

| Idea | Question it answers |
| --- | --- |
| Linked transformations and handoffs | What happens to the material on its way to you? |
| Flows of goods, money and information | What travels between businesses, and which way? |
| Supplier tiers | How many deals away is each supplier? |

> [!question] Entry Prediction  
> A phone company designs a phone and pays one factory to build it. The phone company pays nobody else for the building work.
>
> 1. Can trouble at a chip factory it has never paid stop its phones from being made?
> 2. Do the money and the phone travel in the same direction?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **Yes.** The assembly factory cannot finish a phone without its parts, and some other business has to make the chip inside those parts.
> 2. **No, not as a rule.** In a sale, the goods go to the buyer and the money goes back to the seller.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: Ana buys a phone

Ana buys a phone at a shop. The name on it is **Lumo**. The companies in this example are invented, and the chain is simplified: a real phone has many more parts and steps.

Follow one chip backward:

- A **quartz mine** digs up quartz, a mineral made of silicon and oxygen. It is the same mineral found in much sand, although chip makers' silicon generally starts from high-purity quartz rock.
- A **silicon refiner** turns quartz into extremely pure silicon.
- A **wafer maker** turns that silicon into thin, polished discs called *wafers*.
- A **chip maker** builds circuits on the wafers and cuts them into chips.
- A **board builder** mounts chips on a *circuit board*, the flat card that connects the electronics.
- An **assembler** called BuildCo puts the board, screen and battery together into a phone.
- **Lumo** buys the finished phone and sells it to the **shop**.
- The shop sells it to **Ana**.

Some steps are **transformations**: they change what the thing is (quartz into silicon, parts into a phone). Between them are **handoffs**: the thing passes from one business or step to the next. A truck or ship may carry out a handoff, but the truck is only one piece of the picture.

#### Worked example: numbering Lumo's suppliers

A **supplier** is a business that sells something to another business. To number suppliers, first choose the company whose viewpoint you are taking. This is the **focal firm** (*firm* means a business).

| Step | Question and answer | Why this step |
| --- | --- | --- |
| 1 | Whose viewpoint? **Lumo's.** | A tier number has meaning only when counted from somewhere. |
| 2 | Who sells directly to Lumo? **BuildCo: tier 1.** | One deal separates BuildCo from Lumo. |
| 3 | Who sells directly to BuildCo? **The board, screen and battery makers: tier 2.** | Two deals separate them from Lumo. |
| 4 | Who sells chips to the board builder? **The chip maker: tier 3.** | Add one for each further deal back. |
| 5 | Continue backward: **wafer maker tier 4, silicon refiner tier 5, quartz mine tier 6.** | The same rule repeats until you reach raw material. |
| 6 | What about the shop and Ana? **They are customers.** | They buy what Lumo sells, so they get no supplier tier here. |

#### Representational: the map

In this diagram, the arrows show **goods only**.

```mermaid
flowchart LR
  Q["Quartz mine<br/>Tier 6"] --> R["Silicon refiner<br/>Tier 5"]
  R --> W["Wafer maker<br/>Tier 4"]
  W --> C["Chip maker<br/>Tier 3"]
  C --> BB["Board builder<br/>Tier 2"]
  BB --> A["BuildCo assembler<br/>Tier 1"]
  SC["Screen maker<br/>Tier 2"] --> A
  BT["Battery maker<br/>Tier 2"] --> A
  A --> L["Lumo<br/>Focal firm"]
  L --> S["Shop<br/>Customer"]
  S --> AN["Ana<br/>Final customer"]
```

**Upstream** means toward the raw materials. **Downstream** means toward the final customer. From BuildCo, the board builder is upstream and Lumo is downstream.

Now zoom in on any single link. Three things travel across it.

```mermaid
flowchart LR
  S["Supplier<br/>(upstream)"] -->|"goods"| B["Buyer<br/>(downstream)"]
  B -.->|"orders"| S
  B -.->|"money"| S
  S -.->|"bills and shipping news"| B
```

| Flow | Usual direction | Example | Also happens |
| --- | --- | --- | --- |
| Goods | Downstream | BuildCo sends phones to Lumo | Faulty phones are returned upstream |
| Money | Upstream | Lumo pays BuildCo | Refunds go downstream |
| Information | **Both ways** | Lumo sends an order upstream | BuildCo sends a shipping notice downstream |

#### Faded example: your turn

> [!question] Complete the screen branch  
> The screen maker is Lumo's tier 2 supplier. It buys glass from a **glass maker**, which buys sand from a **sand supplier**.
>
> 1. What tier is the glass maker?
> 2. What tier is the sand supplier?
> 3. Between the screen maker and the glass maker, which way do the order, the money and the glass travel?

> [!check]- Answer & Why
>
> 1. **Tier 3.** It sells to a tier 2 supplier, so it is one deal further back.
> 2. **Tier 4.** It sells to the tier 3 glass maker.
> 3. The **order** and **money** go from the screen maker to the glass maker (upstream). The **glass** goes from the glass maker to the screen maker (downstream). The buyer asks and pays; the seller delivers.

#### Abstract: the rules that stay true

A **supply chain** is the set of linked transformations and handoffs that turns materials into a product in a customer's hands, along with the goods, money and information that move between those involved.

For any focal firm:

$$
\text{supplier's tier} = \text{number of direct sales from that supplier to the focal firm}
$$

So a tier 1 supplier sells to the focal firm, a tier 2 supplier sells to a tier 1 supplier, and so on. Across each sale, goods (or services) go to the buyer, payment goes to the seller, and information moves both ways.

### First-Principles Mechanism & Misconceptions

#### Why the chain takes this shape

No single step here does the whole job. BuildCo needs a board before it can build a phone, the board builder needs a chip, and the chip maker needs a wafer. Each need creates another link.

Lumo makes a deal with BuildCo. BuildCo and its suppliers make their own deals. Lumo may therefore know its tier 1 supplier well and know little or nothing about who sits at tier 4. **Dependence reaches farther than the list of companies Lumo pays.**

#### Where the simple rule needs care

| Situation | How to read it |
| --- | --- |
| You change viewpoint | From the board builder's viewpoint, the chip maker is tier 1. |
| Lumo orders and pays a box maker, which delivers straight to BuildCo | The box maker is Lumo's **tier 1**. The tier follows the sale, not the truck. |
| The chip maker sells one chip directly to Lumo and another to the board builder | It is tier 1 for the first and tier 3 for the second. |
| Lumo chooses the chip maker, but the board builder orders and pays | Under this unit's rule it stays tier 3. Note Lumo's influence separately. |

The word *chain* suggests one straight line. Most real products need many branches that meet and split, so the map is closer to a web.

#### Misconception 1: "A supply chain is just the ships and trucks"

> [!question] Predict  
> Every ship and truck is running normally. Can a supply chain still fail to deliver?

> [!check]- Answer & Why: Refute and Repair  
> **Refute:** Yes. A transport company cannot deliver a part that was never made. Compare two events from March 2021. A very large cargo ship, the *Ever Given*, got stuck and blocked the Suez Canal: a problem with a handoff. The Renesas fire days earlier damaged a factory: a problem with a transformation.
>
> **Repair:** Ships and trucks perform some of the handoffs. The supply chain also includes the makers, their deals, and the flows of money and information.

#### Misconception 2: "A company buys directly from everyone its product depends on"

> [!question] Predict  
> Lumo's payment records show BuildCo but no chip maker. Does Lumo's phone depend on a chip maker?

> [!check]- Answer & Why: Refute and Repair  
> **Refute:** Yes. The phone contains a chip. Its absence from Lumo's payments shows only that Lumo does not buy it directly.
>
> **Repair:** Keep two lists. "Who do we pay?" finds tier 1. "Who must do their work for our product to exist?" reaches every upstream tier.

### Contrasting Cases

#### Two chains and one non-example

| Feature | Phone | Bread | Non-example: a ship's route map |
| --- | --- | --- | --- |
| Focal firm | Lumo | A bakery | None chosen |
| Transformations | Many, including chip making | Wheat to flour to bread | None shown |
| Tier 1 | BuildCo | Flour mill | Cannot tell |
| Tier 2 | Board, screen, battery makers | Wheat farm selling to the mill | Cannot tell |
| What you learn | Who supplies whom | Who supplies whom | Only where a ship travels |

The bread chain is shorter, but it works by the same rule. The route map may describe one handoff inside a chain. It does not show the chain.

#### Plan A: hire a second assembler

Lumo adds another assembler so that it has two tier 1 suppliers. Suppose the map behind them looks like this:

```mermaid
flowchart LR
  C["One chip maker<br/>Tier 3"] --> B1["Board builder A<br/>Tier 2"]
  C --> B2["Board builder B<br/>Tier 2"]
  B1 --> A1["Assembler A<br/>Tier 1"]
  B2 --> A2["Assembler B<br/>Tier 1"]
  A1 --> L["Lumo"]
  A2 --> L
```

There are two choices at tiers 1 and 2, but only **one at tier 3**. If that chip maker cannot supply and neither board builder has another source or spare chips, both branches lack chips. Counting direct suppliers does not tell you how many separate businesses stand behind them.

#### Plan B: move assembly home

Lumo moves phone assembly into its home country. The assembly step has moved. The chip maker, wafer maker, refiner and mine have not moved just because assembly did.

So "we make it at home now" may describe only one link. You need the upstream map before claiming that the whole product is made at home, or that the change makes supply safer.

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> For one sale between a supplier and a buyer, state which way goods, orders, money and information travel. Why do goods and money go opposite ways?

> [!check]- Answer & Why  
> Goods usually go downstream to the buyer. Orders and money go upstream to the supplier. Information goes both ways: orders upstream, bills and shipping news downstream. Goods and money go opposite ways because a sale is an exchange: the buyer gives money and receives goods. Paying early or late changes the timing, not the direction.

> [!question] 2. Discrimination  
> A café buys roasted beans from a roaster. The roaster buys raw beans from a trader, who buys them from a farm. The café also buys its coffee machine directly from a machine maker, which buys a pump from a pump maker.
>
> Taking the café's viewpoint, give each supplier's tier. Where does a person buying a cup of coffee fit?

> [!check]- Answer & Why
>
> - **Tier 1:** roaster and machine maker, because both sell directly to the café.
> - **Tier 2:** trader and pump maker, because each sells to a tier 1 supplier.
> - **Tier 3:** farm, because it sells to the trader.
> - **Coffee drinker:** a customer, downstream of the café.
>
> Tier depends on the number of sales back from the café, not on how important the item is or how far it travels.

> [!question] 3. Novel transfer  
> An electric bicycle company buys battery packs from two businesses, PackOne and PackTwo. Both buy the small *cells* inside their packs from a single business, CellCo. CellCo is their only source.
>
> A manager says: "We have two battery suppliers and never pay CellCo, so no single business can cut off both sources." Evaluate the claim. Give CellCo's tier and trace the money.

> [!check]- Answer & Why  
> **The claim is false.** PackOne and PackTwo are tier 1, and CellCo is tier 2. Money goes from the bicycle company to the pack makers, which separately pay CellCo for cells. Orders also go upstream, while cells and then packs go downstream.
>
> Having no direct payment to CellCo does not remove the dependence. If CellCo stops supplying, both pack makers lose their only source. Stored cells might let them continue for a while, but the two tier 1 suppliers still share one tier 2 source.

> [!question] 4. Link to everyday experience  
> You order a shirt online, pay the shop, receive a tracking message, and a rider brings the shirt. Name the three flows. Why is the rider's trip not the whole supply chain?

> [!check]- Answer & Why
>
> - **Goods:** the shirt goes from the shop to you.
> - **Money:** your payment goes to the shop.
> - **Information:** your order goes to the shop, and tracking news comes back to you.
>
> The rider's trip is one handoff near the end. Before it, others had to grow or make the fiber, turn it into cloth, sew the shirt and sell it onward.

### Retention Anchors

**Primitives**

- **Supply chain:** linked transformations and handoffs, with flows of goods, money and information.
- **Focal firm:** the business whose viewpoint you are taking.
- **Tier:** the number of direct sales back from the focal firm to the supplier.
- **Upstream / downstream:** toward raw materials / toward the final customer.

**Causal edges**

- Buyer's need → order goes upstream → goods come downstream.
- Sale → payment goes upstream.
- Each supplier has needs of its own → the chain extends to further tiers.
- Two branches rely on one source → trouble there can affect both.

**Refuted beliefs**

- "It is just ships and trucks." Making things is part of the chain.
- "We buy directly from everyone we depend on." Dependence reaches past tier 1.
- "Two direct suppliers means two sources all the way back." Check upstream.
- "Moving assembly home moves the chain home." It moves one link unless others move too.



Added to memoryCourse Blueprints

## Boxes and Movers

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

## Crossing the Border

## Crossing the Border

Picture a container of circuit-board controllers standing at the destination port. The ship has arrived, customs has approved the goods, and the duty is paid. The buyer's truck is turned away anyway, because one document is still in a courier bag on the other side of the world. By the end of this unit you can explain why.

### Advance Organizer

- **From ch00.it01:** a supply chain is linked handoffs, with goods, money and information each flowing between firms.
- **From ch00.it02:** a *carrier* moves the box (for example, on its ship), while a *freight forwarder* arranges the movement for you.

A border adds government checkpoints to those handoffs. Follow four stages: **Leave → Carry → Enter → Collect**.

Unless stated otherwise, examples assume a full container moving by sea. All prices, fees and duty charges are invented for practice.

> [!question] Entry Prediction  
> A seller in one country ships a container to a buyer in another.
>
> 1. The importing country charges duty. Who do you expect to get the bill?
> 2. The carrier issues a document for the box. Is it just a "we got it" slip?

> [!check]- Answer & Why
>
> 1. Normally the **importer**, the party bringing the goods in. The duty is owed to the importing country's government. A sales contract can make the seller bear it, but that still does not make the exporting *country* pay.
> 2. No. This document, the **bill of lading**, can control who is allowed to collect the goods.

### Chunked Structure & Dual Coding

#### The journey

**Customs** is the government authority that checks goods crossing its border. **Customs clearance** means meeting its requirements so the goods may proceed.

| Stage | What must happen | Why |
| --- | --- | --- |
| **Leave** | Seller usually completes **export clearance** | The exporting country checks what is leaving, including any permit needed (some advanced chips need one) |
| **Carry** | Carrier loads the box and issues a bill of lading | Records the shipment and the terms of carriage |
| **Enter** | Importer completes **import clearance** | The importing country checks the goods and collects what is owed |
| **Collect** | Carrier and terminal (the port's cargo yard) release the box | Ensures the right party gets it and charges are settled |

An import declaration typically states what the goods are (using a product code), how many there are, what they are worth and where they were made. It is often filed before the ship arrives. A **customs broker**, a specialist in this paperwork, or a forwarder may file it for the importer. Customs may inspect the box.

```mermaid
flowchart TD
    subgraph L["1. LEAVE: exporting country"]
        A["Seller packs and seals box"] --> B["Export clearance"]
    end
    subgraph C["2. CARRY"]
        D["Carrier loads box and issues bill of lading"] --> E["Ship sails"]
    end
    subgraph N["3. ENTER: importing country"]
        F["Import declaration"] --> G["Duty assessed and paid"] --> H["Customs release"]
    end
    subgraph P["4. COLLECT"]
        I["Carrier release"]
        K["Box leaves terminal"]
    end
    B --> D
    E --> F
    H -->|"lock 1 opens"| K
    D -.->|"bill travels separately"| I
    I -->|"lock 2 opens"| K
```

**Core model: two locks.** Customs release and carrier release are separate. Opening one does not open the other. Other checks or port charges can also hold a box.

#### Who is billed the duty?

**Import duty** is a government charge on goods entering a country. The party legally responsible for the import is often called the **importer of record**.

- **Usual arrangement:** the buyer is the importer and pays the duty, sometimes through a broker who then bills the buyer.
- **Delivered Duty Paid (DDP):** a standard sales-contract term under which the seller handles import clearance and bears the duty.
- **Export charges:** some countries tax certain exports. That is a separate charge and does not pay the other country's import duty.

Being billed also differs from ultimately absorbing the cost. A buyer may pay customs, then persuade the seller to lower its price or charge its own customers more.

Some duties are charged per item or per kilogram, and others depend on the goods' value. This unit uses a charge per item. Real charges depend on the product, its origin and the importing country, and many semiconductor goods enter many countries duty-free.

#### What the bill of lading does

The **shipper** is the party sending the goods. The **consignee** is the party named or designated to receive them. A bill of lading (B/L) has three jobs:

| Job | What it records or controls |
| --- | --- |
| **Receipt** | Goods described, package count, visible condition, container and seal numbers, loading date |
| **Evidence of the carriage contract** | Shipper, carrier, ports, and terms for moving the goods |
| **Control of delivery** | With a *negotiable* bill, the right to claim the goods can be passed to another party |

A negotiable bill is often made out "to order." Its holder can sign it over, called **endorsing** it, and the carrier should release the goods only when an original is properly surrendered. Electronic versions can serve this purpose where law and the parties allow.

The receipt has limits. A carrier usually cannot check inside a sealed container, so the bill may say the contents are as declared by the shipper.

**A real dispute.** In *Sze Hai Tong Bank v Rambler Cycle* (1959), bicycle parts sent to Singapore were released without the bill of lading, against a bank's promise to cover any loss. The seller had not been paid. The carrier was held liable to the seller: arriving at the right port did not entitle the buyer to the goods.

#### Worked example 1: narrate the crossing and total the bill

Harbor Circuits sells 4,000 controllers to Northline at $20 each. Northline pays the freight, broker and import duty. Duty is $3 per controller, freight $4,000 and the broker's fee $200. Harbor keeps the negotiable bill until Northline pays for the goods.

1. **Leave:** Harbor clears the box for export, because it needs permission to proceed out of the country.
2. **Carry:** the carrier loads it and issues the bill to Harbor, giving Harbor control of the delivery document.
3. **Pay the seller:** Northline pays $80,000, so Harbor endorses and sends the original bill (in practice, often through banks).
4. **Enter:** the broker files the import declaration. Northline, as importer, owes the duty:

$$
4{,}000 \times \$3 = \$12{,}000
$$

5. **Collect:** after customs release, Northline surrenders the bill and settles the carrier and port charges due.
6. **Total:** add every amount Northline pays, because the goods price is only one of them:

$$
\$80{,}000 + \$4{,}000 + \$12{,}000 + \$200 = \$96{,}200
$$

That is $96,200 ÷ 4,000 = **$24.05 per controller**, compared with a quoted price of $20.

#### Worked example 2: the lower quote can cost more

Northline compares two suppliers. Freight and broker fees are the same for both, so they cannot change which is cheaper.

| Per controller | Supplier X | Supplier Y |
| --- | --- | --- |
| Quoted price | $20.00 | $21.50 |
| Duty for goods of that origin | $3.00 | $0.00 |
| **Price plus duty** | **$23.00** | **$21.50** |

Y saves $1.50 per controller, or $6,000 on 4,000. **The lowest unit price is not necessarily the lowest total cost.** Trade agreements are one reason origin can change the duty.

#### Faded example: your turn

> [!question] Compare the offers  
> You need 100 machines.
>
> - **Offer P:** $600 each, DDP to your warehouse. The price covers freight, import clearance and duty.
> - **Offer Q:** $540 each. You also pay $45 duty per machine, $3,000 freight and a $500 broker fee.
>
> Complete: P totals ___. Q totals ___. The cheaper offer is ___. Under P, ___ pays the duty; under Q, ___ pays it.

> [!check]- Answer & Why
>
> - **P:** 100 × $600 = **$60,000**.
> - **Q:** $54,000 + $4,500 + $3,000 + $500 = **$62,000**.
> - **P is cheaper by $2,000**, despite its higher unit price.
> - Under P the **seller** pays; under Q **you** pay. In both, the money goes to the **importing government**.
>
> Do not add duty or freight to P again, because its price already covers them.

### Discriminative Contrast

| Confusable pair | First | Second |
| --- | --- | --- |
| Export vs import clearance | Permission to proceed **out** | Permission to come **in** |
| Exporter vs exporting country | A firm, which may pay duty under DDP | A government, which does not pay your import duty for you |
| Customs vs carrier release | Government requirements are met | Carrier agrees to hand over the goods |

A **delivery receipt** records that goods were handed over. A **sea waybill** is a shipping document that acts as a receipt and evidence of the carriage contract, but does not have to be surrendered to collect.

| Document | Main use | Controls collection by possession? |
| --- | --- | --- |
| Delivery receipt | Confirms a handover | No |
| Sea waybill | Ships to a named receiver | No |
| Negotiable bill of lading | Records shipment and controls delivery | **Yes** |

The trade-off is control versus ease. A negotiable bill can protect an unpaid seller, but a late original can leave a box waiting and collecting storage charges. A sea waybill avoids that document chase but gives up this form of control.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Correct the claim  
> "We buy from an overseas factory, so that factory's country pays our import duty." What is wrong?

> [!check]- Answer & Why  
> Import duty is owed to **our** government, normally by the importer. Under DDP the overseas **seller** may bear it, but the seller is a firm, not its country.

> [!question] 2. Can the truck collect?  
> Customs has released a box and the buyer has a signed purchase invoice. The carriage uses a negotiable bill, and the original is still with the seller.

> [!check]- Answer & Why  
> **No, not in the normal course.** Only the customs lock is open. An invoice shows a sale and its price; it does not replace the bill. The original must be properly surrendered, or the carrier must accept another authorised release arrangement.

> [!question] 3. Narrate from memory  
> Explain how a sealed container gets from a seller to a buyer in another country. Include both clearances, the duty payer and the bill of lading. Assume the buyer is the importer.

> [!check]- Answer & Why  
> The seller clears the goods for export. The carrier loads them and issues a bill recording the shipment. The bill passes to the buyer on the agreed conditions. The buyer or its broker files the import declaration, and the buyer pays the duty to the importing government. After customs release, the buyer surrenders the bill and settles charges due, and the box can leave.
>
> The key is that permission from customs and entitlement from the carrier are separate.

> [!question] 4. Choose the document  
> A firm ships regularly between two of its own branches. It does not need to hold back the goods for payment, but boxes keep waiting for paper originals. Which document fits better, and what changes for a new customer who has not paid?

> [!check]- Answer & Why  
> A **sea waybill** fits the branch shipments: the named receiver need not present an original. For the unpaid new customer, a **negotiable bill** may be better because the seller can keep control until payment. Switching documents does not remove either customs clearance.

### Retention Anchors

- **Leave → Carry → Enter → Collect.**
- **Two locks:** customs release ≠ carrier release.
- **Duty:** owed to the importing government, not paid by the exporting country.
- **DDP:** seller bears import duty.
- **Bill of lading:** receipt, contract evidence, and control when negotiable.
- **Sea waybill:** receipt and contract evidence, with no original to surrender.
- **Quoted price ≠ total cost.**

## Percentages, Time, and Tied-Up Money

## Percentages, Time, and Tied-Up Money

### Advance Organizer

**Goal:** work out what it costs to have a sum locked in goods for any number of days, and name what every percentage is taken *of*.

**Prerequisites**

- **Arithmetic:** add, subtract, multiply, divide, and rearrange one equation for one unknown.
- **Chains and flows:** firms hand goods forward through supplier tiers, while money and information also move between them.

**When the procedure applies:** your money has gone out for goods and has not yet come back. The goods may be on a ship, in customs, or on a shelf.

| Term | Plain meaning |
| --- | --- |
| **Percent (%)** | Parts per hundred |
| **Base** | The amount a percentage is taken *of* |
| **Tied-up money** | Money paid out and not yet recovered |
| **Annual rate** | A percentage of an amount, per year |
| **Opportunity cost** | What you give up by not putting money to its best other use |

All amounts are in US dollars and hypothetical. A year counts as 365 days.

> [!question] Entry Prediction  
> A distributor can use spare money to repay a loan charging 12% per year.
>
> 1. It has already paid $200,000 for chips. Their ship waits 6 extra days, with no fee and no damage, so the sale money comes back 6 days later. What does the wait cost?
> 2. Supplier A charges $196,000, and the money stays tied up for 120 days. Supplier B charges $200,000, tied up for 30 days. Which is cheaper?

> [!check]- Answer & Why
>
> 1. **$394.52**, not zero. The $200,000 could have been reducing the loan during those 6 days: $200{,}000 \times 0.12 \times 6/365 = 394.52$.
> 2. **Supplier B**, by $1,760.
>
|  | A | B |
| --- | --- | --- |
| Price | $196,000.00 | $200,000.00 |
| Cost of tied-up money | $7,732.60 | $1,972.60 |
| **Total** | **$203,732.60** | **$201,972.60** |
>
> A saves $4,000 on price but adds $5,760 in tied-up money. The lowest price is not automatically the lowest total.

### Conceptual Why + Worked Example

#### Idea 1: A percentage needs a base

$$
\text{part} = \text{base} \times \frac{p}{100}
$$

Here $p$ is the number before the % sign. The same 10% gives different amounts on different bases:

| 10% of… | Base | Amount |
| --- | --- | --- |
| one chip's price | $4 | $0.40 |
| a freight bill | $3,000 | $300 |
| a container of chips | $200,000 | $20,000 |

A **percentage change** uses the starting value as its base. Suppose a chip rises from $4 to $5 during a shortage, then falls back to $4:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 215" width="100%" role="img" aria-label="(svg_diagram) Price bars: 4 rises to 5 then falls to 4; the same one dollar is 25 percent of 4 and 20 percent of 5">  
 <title>(svg_diagram) Same dollar, two bases</title>  
 <line x1="40" y1="180" x2="560" y2="180" stroke="currentColor" />  
 <rect x="80" y="60" width="80" height="120" fill="currentColor" fill-opacity="0.2" stroke="currentColor" />  
 <rect x="260" y="60" width="80" height="120" fill="currentColor" fill-opacity="0.2" stroke="currentColor" />  
 <rect x="260" y="30" width="80" height="30" fill="currentColor" fill-opacity="0.6" stroke="currentColor" />  
 <rect x="440" y="60" width="80" height="120" fill="currentColor" fill-opacity="0.2" stroke="currentColor" />  
 <rect x="440" y="30" width="80" height="30" fill="none" stroke="currentColor" stroke-dasharray="5 4" />  
 <g fill="currentColor" font-size="13" text-anchor="middle">  
 <text x="300" y="20">+1 = 25% of 4</text>  
 <text x="480" y="20">−1 = 20% of 5</text>  
 <text x="120" y="200">Start: USD 4</text>  
 <text x="300" y="200">After rise: USD 5</text>  
 <text x="480" y="200">After fall: USD 4</text>  
 </g>  
</svg>

The dollar movement is identical. The percentages differ because the base moved from 4 to 5.

**Rearrangements:** $p = \dfrac{\text{part}}{\text{base}} \times 100$ and $\text{base} = \dfrac{\text{part}}{p/100}$.

**Customs link:** an import duty rate also needs a stated base. The United States generally leaves international freight and insurance out of the value that duty is charged on. The European Union and the Philippines include them.

#### Idea 2: An annual rate accrues by the day

**Concrete:** 10% per year on $36,500 is $3,650 per year, or $10 for each day.

**Representational:**

| Days | 1 | 6 | 30 | 365 |
| --- | --- | --- | --- | --- |
| Cost on $36,500 at 10\% | $10 | $60 | $300 | $3,650 |

**Abstract:**

$$
C = V \times r \times \frac{d}{365}
$$

- $C$ is the cost of the tied-up money.
- $V$ is the amount tied up, which is the base.
- $r$ is the annual rate as a decimal (10% = 0.10).
- $d$ is the number of days.

#### Idea 3: Paid-for goods still cost money while they wait

Paying the supplier does not end the cost. It **starts the clock**. Until a customer's money arrives, the same sum cannot repay a loan, buy another order, or earn a return. That forgone benefit is the opportunity cost. No invoice need arrive for it to be real.

This extends the flow picture from the first unit: the gap in time between money going out and money coming back is what you pay for.

```mermaid
flowchart LR
    A["Money out: pay supplier"] --> B["Goods at sea"]
    B --> C["Customs clearance"]
    C --> D["Goods in warehouse"]
    D --> E["Money back: customer pays"]
    A -. "clock runs on this sum" .-> E
```

#### The procedure

1. **Amount:** find each sum of your own money that leaves.
2. **Days:** count from the day that sum leaves to the day it comes back.
3. **Rate:** take the annual rate of the best other use you could really choose.
4. **Scale:** apply $V \times r \times d/365$ to each sum, then add the results.

#### Worked example: chips by sea or by air

A buyer pays $500,000 for chips. The rate is 10%. Price and freight are both paid on day 0.

|  | Sea | Air |
| --- | --- | --- |
| Freight | $3,000 | $12,000 |
| Days until money returns | 75 | 45 |

| Step | Sea | Air | Why |
| --- | --- | --- | --- |
| Amount $V$ | $503,000 | $512,000 | Freight is money out too |
| Days $d$ | 75 | 45 | Money out to money back |
| Cost $C$ | $10,335.62 | $6,312.33 | $V \times 0.10 \times d/365$ |
| **Price + freight + $C$** | **$513,335.62** | **$518,312.33** | Same items compared |

**Sea wins by $4,976.71.** Air saves about $4,000 of tied-up money but costs $9,000 more in freight.

**Change only the value.** Suppose chips in the same size and weight of shipment are worth $2,000,000:

|  | Sea | Air |
| --- | --- | --- |
| Cost $C$ | $41,157.53 | $24,805.48 |
| **Total** | **$2,044,157.53** | **$2,036,805.48** |

**Air now wins by $7,352.05.** Freight charges stayed put while the base for the money cost grew. This is one reason valuable chips often fly.

**Where the choice flips:** set the two totals equal and solve for the chip price $P$:

$$
(P+3{,}000)\left(1+\tfrac{0.10 \times 75}{365}\right) = (P+12{,}000)\left(1+\tfrac{0.10 \times 45}{365}\right) \quad\Rightarrow\quad P = 1{,}105{,}500
$$

Above $1,105,500, air is cheaper on these figures.

### Faded Example

In March 2021 the container ship *Ever Given* blocked the Suez Canal for six days. It was then held in Egypt until July during a compensation dispute. The cargo aboard waited with it.

The importer below is hypothetical:

- Goods cost $400,000, plus $20,000 freight and insurance, all paid on day 0.
- Duty is 5% of goods plus freight and insurance, paid at customs clearance.
- The customer's money arrives 30 days after clearance.
- Planned clearance is day 60. The hold-up moves it to day 160.
- The rate is 10%.

> [!question] Fill the missing steps
>
> 1. Duty = 5% of ______ = ______
> 2. Days tied up for the $420,000: planned ______, held up ______
> 3. Days tied up for the duty money: planned ______, held up ______
> 4. Total cost of tied-up money: planned ______, held up ______
> 5. Extra cost caused by the hold-up: ______

> [!check]- Answer & Why
>
> 1. 5% of **$420,000** = **$21,000**. The base includes freight and insurance because this rule says so.
> 2. **90** and **190**. This money left on day 0 and returns 30 days after clearance.
> 3. **30** and **30**. Duty leaves only at clearance, so the earlier wait does not touch it.
> 4. Planned: $10{,}356.16 + 172.60 = $ **$10,528.77** (rounded after adding). Held up: $21{,}863.01 + 172.60 = $ **$22,035.62** (rounded after adding).
> 5. **$11,506.85**, which is $420{,}000 \times 0.10 \times 100/365$.
>
> Each sum has its own clock. This figure covers only tied-up money, not other charges or lost sales from the hold-up.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Supplier lets you pay later | Counting from shipment overstates the cost | Start the clock when your money leaves |
| Customer pays a deposit early | Full purchase amount overstates your tie-up | Subtract their money from the day it arrives |
| Money is borrowed | Adding loan interest *and* opportunity cost on the same sum counts twice | Count one charge for that sum |
| Rate is uncertain | One precise-looking answer hides a judgment | Recalculate with a low and a high rate |
| Contract uses a 360-day year | Dividing by 365 gives a different charge | Use the contract's day count for actual interest |
| Several years, with earnings added back to the balance | Simple day scaling understates growth | Use a method that earns on past earnings |
| Storage, insurance, damage, goods losing value | $C$ omits them | Add them as separate items |

**Percent versus percentage points.** A duty rate moving from 5% to 7% rises by 2 **percentage points**, the simple gap between two rates. On an unchanged goods value, the duty *bill* rises by 40%, because $2/5 = 0.40$.

**Percentages on different bases** cannot simply be added or subtracted. Convert each to money first.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> The rate is 15%. Freight is equal for both offers.
>
> - **Supplier X:** $250,000, all paid 100 days before your money returns.
> - **Supplier Y:** $254,000. You pay 30% of it 100 days before your money returns, and the rest 40 days before.
>
> Which is cheaper? By what percentage is Y's price higher than X's, and what is the base?

> [!check]- Answer & Why
>
> - **X:** $250{,}000 \times 0.15 \times 100/365 = 10{,}273.97$. Total **$260,273.97**.
> - **Y deposit:** $76{,}200 \times 0.15 \times 100/365 = 3{,}131.51$.
> - **Y balance:** $177{,}800 \times 0.15 \times 40/365 = 2{,}922.74$.
> - **Y total:** **$260,054.25**.
>
> **Y is cheaper by about $220.** Its price is **1.6\% higher**, with X's $250,000 as the base: $4{,}000/250{,}000$. Paying most of the money later more than offsets the higher price.

> [!question] Transfer: a move-it-closer proposal  
> A manager proposes replacing an overseas circuit-board supplier with a nearby one. The rate is 12%.
>
|  | Overseas | Nearby |
| --- | --- | --- |
| Price, delivered | $1,000,000 | $1,060,000 |
| Days money is tied up | 120 | 45 |
>
> 1. Which is cheaper on price plus tied-up money?
> 2. What annual rate would make them equal?
> 3. The manager says, "Nearby also means safer." What must be checked?

> [!check]- Answer & Why
>
> 1. Overseas totals **$1,039,452.05** and nearby totals **$1,075,682.19**. **Overseas is cheaper by $36,230.14**: the shorter tie-up does not recover the $60,000 price gap.
> 2. Solve $1{,}000{,}000(1+120r/365) = 1{,}060{,}000(1+45r/365)$. This gives $r \approx 0.303$, or **30.3% per year**.
> 3. Check the supplier tiers behind the nearby firm. If it buys chips or board material from the same upstream source as the overseas firm, one stoppage there can hit both. Distance and days tied up do not show this. The nearby option may reduce some dangers, keep others, and add new ones.

### Retention Anchors

**Decision triggers**

- You see "%": ask **"of what?"**
- You see "per year" with a number of days: multiply by $d/365$.
- You see "already paid" and "waiting": the clock is running.
- You see a cheaper quote: compare payment dates and the date money returns.

**Invariants**

- $C = V \times r \times d/365$
- $V$ is your money actually out, not the selling price.
- Sums paid on different days get separate clocks.
- With the amount and rate unchanged, doubling the days doubles $C$.

**Error traps**

| Trap | Correction |
| --- | --- |
| "+25% then −25% returns to the start" | The second base is larger, so the result is lower |
| "Paid-for stock is free to hold" | The money still has another possible use |
| Using 12 instead of 0.12 | Convert the percent to a decimal |
| "Lowest price means lowest total" | Include freight, tied-up money, and other applicable costs |
| "Nearer supplier means lower risk" | Trace its upstream suppliers before judging |

## Fixed, Variable, and Sunk Costs

## Fixed, Variable, and Sunk Costs

### Advance Organizer

You can already trace goods, money, and information along a supply chain. This unit is about the **money** side: what happens to a plan's cost when the quantity changes, and which amounts should count when you choose what to do next. You only need basic arithmetic: add the separate charges, multiply a charge per item by the number of items, and divide a total by the number of items to get a cost for each one.

These ideas help with three common questions:

- **Make or buy:** should a firm produce a part itself or pay a supplier for it?
- **Reshoring:** should it move production from abroad back to its home country?
- **Disruption response:** after a shipping plan breaks, which way forward is cheaper?

All companies and numbers below are invented for practice. "Volume" means the number of units made or bought in a stated period, here one year.

> [!question] Entry Prediction  
> Harbor Sensors needs a small electronic module built around a semiconductor chip (the tiny electronic part that controls the device). An engineer reports: "If we build it ourselves, it costs $11.20 per module." That figure assumed 100,000 modules a year.
>
> If the firm needs only 20,000, is the cost per module (a) still $11.20, (b) a little higher, or (c) more than double? Write down your choice and your reason.

> [!check]- Answer & Why  
> **(c).** With the numbers below, it is $28.00 per module. Some costs stay the same size when volume drops, so each remaining module has to carry a larger share of them. The $11.20 described the module *at one volume*.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two ways to get a module

Harbor Sensors compares two plans.

| Plan | Paid each year, however many modules | Added by each module |
| --- | --- | --- |
| **Buy** from an overseas supplier | $20,000 to inspect and approve the supplier | $11.00: price $10.00, freight $0.50, import duty $0.50 |
| **Make** in its own assembly line | $420,000 for line rental and engineers' salaries | $7.00: chip, other parts, power, hourly labor |

For this example, duty is 5% of the $10.00 price (real customs rules differ on what the percentage applies to), and freight averages $0.50 per module.

The left column holds **fixed costs**: amounts whose total does not change when volume changes, within some range and time period. The right column holds **variable cost per unit**: the extra amount caused by each additional unit.

#### Worked example: 20,000 modules

1. **Keep the fixed amount whole.** Make has $420,000. You pay it whether the line is busy or nearly idle.
2. **Scale only the per-unit amount.** $20{,}000 \times \$7 = \$140{,}000$. Each module needs its own chip and parts.
3. **Add them for the total.** $\$420{,}000 + \$140{,}000 = \$560{,}000$.
4. **Divide by volume for the cost per unit.** $\$560{,}000 \div 20{,}000 = \$28.00$. This spreads the whole bill over the modules that share it.

The same steps for Buy give $\$20{,}000 + 20{,}000 \times \$11 = \$240{,}000$, or $12.00 per module.

#### Representational: the same steps at three volumes

| Volume | Buy total | Buy per unit | Make total | Make per unit | Cheaper |
| --- | --- | --- | --- | --- | --- |
| 20,000 | $240,000 | $12.00 | $560,000 | $28.00 | Buy |
| 100,000 | $1,120,000 | $11.20 | $1,120,000 | $11.20 | Tie |
| 200,000 | $2,220,000 | $11.10 | $1,820,000 | $9.10 | Make |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 320" width="100%" role="img" aria-label="Total and per-unit cost for Buy and Make (svg_diagram)">  
<title>Total and per-unit cost for Buy and Make (svg_diagram)</title>  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="195" y="18" text-anchor="middle" font-weight="bold">Total cost per year, USD</text>  
<text x="560" y="18" text-anchor="middle" font-weight="bold">Cost per module, USD</text>  
<path d="M60 40V260H330 M430 40V260H690" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="258.2" x2="330" y2="56.5" stroke="`#2563eb`" stroke-width="3" />  
<line x1="60" y1="221.5" x2="330" y2="93.2" stroke="`#d97706`" stroke-width="3" stroke-dasharray="8 4" />  
<circle cx="195" cy="157.3" r="4" />  
<text x="185" y="148" text-anchor="end">tie at 100k</text>  
<text x="55" y="225" text-anchor="end">420k</text>  
<text x="55" y="262" text-anchor="end">20k</text>  
<text x="335" y="58" fill="`#2563eb`">Buy</text>  
<text x="335" y="96" fill="`#d97706`">Make</text>  
<polyline points="456,172 482,175.7 560,177.9 690,178.6" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<polyline points="456,54.7 469,106 482,131.7 508,157.3 534,170.2 560,177.9 612,186.7 690,193.3" fill="none" stroke="`#d97706`" stroke-width="3" stroke-dasharray="8 4" />  
<circle cx="560" cy="177.9" r="4" />  
<text x="425" y="58" text-anchor="end">28</text>  
<text x="425" y="182" text-anchor="end">11.2</text>  
<text x="470" y="58" fill="`#d97706`">Make</text>  
<text x="640" y="170" fill="`#2563eb`">Buy</text>  
<text x="655" y="209" fill="`#d97706`">Make</text>  
<text x="195" y="278" text-anchor="middle">100k</text>  
<text x="330" y="278" text-anchor="middle">200k</text>  
<text x="560" y="278" text-anchor="middle">100k</text>  
<text x="690" y="278" text-anchor="middle">200k</text>  
<text x="195" y="302" text-anchor="middle">Modules per year</text>  
<text x="560" y="302" text-anchor="middle">Modules per year</text>  
</g>  
</svg>

On the left, each line's **starting height** is its fixed cost and its **steepness** is its variable cost per unit. Make starts higher but climbs more slowly. On the right, Make's cost per module falls sharply as the fixed amount is shared among more modules.

#### Abstract: the invariant rule

Let $F$ be fixed cost, $v$ variable cost per unit, and $Q$ volume (greater than zero).

$$
\text{Total cost} = F + vQ \qquad \text{Cost per unit} = \frac{F}{Q} + v
$$

To find the volume where two plans tie, set their totals equal and solve for $Q$:

$$
20{,}000 + 11Q = 420{,}000 + 7Q \;\Rightarrow\; 4Q = 400{,}000 \;\Rightarrow\; Q = 100{,}000
$$

The reason: Make has $400,000 more in fixed cost and saves $4 on every module. It takes 100,000 savings of $4 to recover the extra amount. These formulas assume $F$ and $v$ stay the same across the volumes being compared.

#### Faded example: testing chips

> [!question] Finish the calculation  
> Each chip must be tested. An outside firm charges $10,000 a year plus $2.50 per chip. Testing in-house costs $130,000 a year plus $1.00 per chip.
>
> Step 1 (done for you): outside total $= 10{,}000 + 2.5Q$.
>
> 2. Write the in-house total.
> 3. Find the volume where they tie.
> 4. Choose a plan for 40,000 chips, and give its cost per chip.

> [!check]- Answer & Why  
> 2. $130{,}000 + 1.0Q$.  
> 3. $10{,}000 + 2.5Q = 130{,}000 + Q$, so $1.5Q = 120{,}000$ and $Q = 80{,}000$.  
> 4. Outside testing: $\$10{,}000 + \$100{,}000 = \$110{,}000$, or $2.75 per chip. In-house would be $170,000.
>
> **Why:** 40,000 chips is below the tie volume. Saving $1.50 per chip recovers only $60,000 of the extra $120,000 in fixed cost.

### First-Principles Mechanism & Misconceptions

#### Why cost per unit moves

A fixed cost is caused by **having the arrangement**, such as renting a line. A variable cost is caused by **each unit**, such as using one more chip. Dividing the total by volume mixes the two. The fixed share $F/Q$ shrinks as volume grows, while $v$ remains.

> [!question] Predict  
> Make costs $11.20 per module at 100,000. If volume doubles to 200,000, does the cost per module halve to $5.60?

> [!check]- Answer & Why  
> **Refute:** no, it is $9.10. **Repair:** only the fixed share halves, from $4.20 to $2.10. The $7.00 for each module's parts, power, and labor is unchanged, so $\$2.10 + \$7.00 = \$9.10$.

**Where the simple rule stops.** "Fixed" means fixed *over a range*. If one line can build at most 250,000 modules, module 250,001 needs a second line and $F$ jumps. A charge for a whole shipping container behaves similarly: it stays the same while the cargo fits in one container, then jumps when you need two. A supplier's bulk discount can also change $v$. A fixed cost can change for other reasons, such as a rent increase.

#### Does the lowest unit price give the lowest total cost?

> [!question] Predict  
> You need 20,000 plastic module housings. Supplier X charges $9 each plus a $50,000 one-time fee for custom molds. Supplier Y charges $10 each plus $5,000 for molds. Which costs less for this order?

> [!check]- Answer & Why  
> **Refute "the lower price wins":** X costs $\$50{,}000 + \$180{,}000 = \$230{,}000$. Y costs $\$5{,}000 + \$200{,}000 = \$205{,}000$. Y is $25,000 cheaper.
>
> **Repair:** compare every cost the choice causes over the relevant volume. X's $1 saving per housing repays its extra $45,000 only after 45,000 housings.

#### Sunk cost: money the choice cannot change

A **sunk cost** is money already spent, or irreversibly committed, that no remaining choice can recover or avoid.

> [!question] Predict  
> Harbor paid a non-refundable $6,000 deposit to a freight forwarder (the firm arranging its shipment) for an ocean booking. A storm then shuts the loading port.
>
> - **Wait for the port:** $4,000 remaining freight, $3,000 storage, and a $2,000 late-delivery penalty.
> - **Fly the modules now:** $8,000 in total, with no storage or penalty.
>
> A manager says, "Flying throws away our $6,000, so we should wait." Which is cheaper?

> [!check]- Answer & Why  
> **Flying, by $1,000.**
>
|  | Wait | Fly |
| --- | --- | --- |
| Deposit already paid | $6,000 | $6,000 |
| Still to pay | $9,000 | $8,000 |
| Whole cost | $15,000 | $14,000 |
>
> **Refute:** waiting does not get the $6,000 back. **Repair:** the deposit appears in both columns, so it cannot change which is cheaper. Compare the $9,000 and $8,000 that are still open.

If cancelling returned $2,000 of the deposit, only $4,000 would be sunk. The refundable $2,000 would still matter, making the net new cost of flying $6,000. Past spending can still teach you something, such as how often a fee is non-refundable, but it is not a future cost.

#### Two separate questions

**Fixed or variable** asks what happens when volume changes. **Sunk or not** asks whether a choice can still affect the money. A fixed cost is not automatically sunk: an unsigned line rental is fixed, yet you can still refuse it.

```mermaid
flowchart TD
    A["One cost, or one part of a cost"] --> B{"Can a choice still avoid or recover it?"}
    B -- No --> S["Sunk: it does not steer the choice"]
    B -- Yes --> C{"Does its total change with volume?"}
    C -- Yes --> V["Variable: count it for each unit"]
    C -- No --> F["Fixed: count the lump once per period"]
```

#### A make-or-buy failure

Harbor chooses Make, expecting 200,000 modules at $9.10 each. It signs a one-year, non-cancellable line rental and staff contracts totaling the $420,000. Orders then reach only 40,000.

> [!question] What now, for this year?  
> Making now works out to $17.50 per module. Buying works out to $11.50. Should Harbor switch to buying for this contract year?

> [!check]- Answer & Why  
> **No.** The $420,000 is owed either way.
>
> - Keep making: $\$420{,}000 + 40{,}000 \times \$7 = \$700{,}000$.
> - Switch: $\$420{,}000 + \$20{,}000 + 40{,}000 \times \$11 = \$880{,}000$.
>
> **Why:** the $17.50 includes money the choice can no longer change. Going forward, making adds $7 per module, while buying adds $11 plus the approval fee.
>
> The original decision still turned out badly: buying from the start would have cost $460,000, which is $240,000 less. At renewal, the $420,000 becomes avoidable again, and at 40,000 modules Buy wins.

### Contrasting Cases

| Case | Tempting reading | Better reading | Why |
| --- | --- | --- | --- |
| **Example:** bringing assembly home with a large new rental | "Production is closer, so the plan is safer." | A high fixed cost makes the firm more exposed if orders fall. | The rent does not shrink with sales. |
| **Example:** low price with a large mold fee | "Cheapest per item means cheapest." | It depends on volume. | The price saving must repay the fee. |
| **Non-example** of fixed cost: duty at 5% of each module's price | "The rate is fixed, so this is a fixed cost." | It is variable. | Each extra imported module adds more duty. |
| **Non-example** of sunk cost: a fully cancellable order, not yet paid | "We approved it, so we are stuck." | It is not sunk. | Cancelling still avoids the payment. |

Moving production home can change many things besides cost per unit. The first row shows only that it does not automatically remove every exposure.

### Exit Check (Unassisted Production)

Answer each before opening its explanation.

> [!question] 1. Mechanism recall  
> Why does cost per unit usually fall as volume rises in this model? Can it fall below $v$?

> [!check]- Answer & Why  
> The same fixed amount $F$ is divided among more units, so $F/Q$ gets smaller. With $F$ above zero and $v$ constant, cost per unit approaches $v$ but stays above it, because $F/Q$ remains positive and every unit still causes $v$.

> [!question] 2. Discrimination  
> Classify each for a decision made today:
>
> - (a) $30,000 paid last year for a non-returnable chip-testing fixture with no resale value
> - (b) Packaging bought new for each module shipped
> - (c) An unsigned annual warehouse rental
> - (d) One container's flat freight charge, as volume moves from 8,000 to 9,500 units and one container holds 10,000
> - (e) A $5,000 deposit, of which $2,000 is returned if you cancel today

> [!check]- Answer & Why
>
> - (a) **Sunk:** nothing can recover it.
> - (b) **Variable:** each unit adds packaging.
> - (c) **Fixed and still avoidable:** it does not depend on volume within its range, but you can decline it.
> - (d) **Fixed over this range:** the same container is paid for. It is avoidable if not yet committed.
> - (e) **Split:** $3,000 is sunk and $2,000 can still be affected by your choice.

> [!question] 3. Novel transfer: a reshoring proposal  
> Importing costs $50,000 a year plus $20 per unit. Assembling at home would cost $650,000 a year plus $16 per unit. Harbor has already paid $90,000 for a non-refundable study of the move.
>
> Compare the plans at 100,000 and 200,000 units, find the tie volume, and state what happens to the study fee.

> [!check]- Answer & Why
>
| Volume | Import | Home | Cheaper |
| --- | --- | --- | --- |
| 100,000 | $2,050,000 ($20.50 each) | $2,250,000 ($22.50 each) | Import |
| 200,000 | $4,050,000 ($20.25 each) | $3,850,000 ($19.25 each) | Home |
>
> Tie: $50{,}000 + 20Q = 650{,}000 + 16Q$, so $Q = 150{,}000$.
>
> **Why:** home assembly adds $600,000 of fixed cost and saves $4 per unit. The $90,000 is sunk, so leave it out. A sound recommendation states the expected volume and what happens if orders fall below 150,000. This calculation alone does not show which plan copes better with disruptions.

> [!question] 4. Spiral link: money tied up in goods  
> Return to the original Buy and Make plans. Suppose each bought module (price $10) sits in stock 90 days longer than a self-made one. The opportunity cost of money (what it could have earned elsewhere) is 12% a year. Use a 365-day year. What happens to the tie volume?

> [!check]- Answer & Why  
> Extra cost per bought module: $\$10 \times 0.12 \times 90/365 \approx \$0.30$. It is variable, since each extra module ties up more money.
>
> Buy's $v$ becomes $11.30. Then $20{,}000 + 11.30Q = 420{,}000 + 7Q$, giving $Q \approx 93{,}000$.
>
> **Why:** buying now costs more per unit, so Make recovers its extra fixed cost at a lower volume.

### Retention Anchors

**Primitives**

- **Fixed cost:** total stays the same as volume changes, within a range and period.
- **Variable cost per unit:** what each additional unit adds.
- **Sunk cost:** money no remaining choice can recover or avoid.

**Causal edges**

- Volume up → fixed share per unit down → cost per unit down.
- Higher fixed cost with lower variable cost → pays off only above the tie volume.
- Volume falls while fixed cost stays → cost per unit rises.
- Money becomes unrecoverable → it stops affecting which option is cheaper.

**Refuted misconceptions**

- "A product has one cost per unit." It depends on volume and the plan.
- "The lowest unit price means the lowest total cost." Fixed charges can reverse the ranking.
- "We already paid, so we should continue." Compare only what your choice can still change.
- "Bringing production home automatically makes it safer." Larger fixed costs can deepen the damage from falling orders.

## Chance as Counting

## Chance as Counting

### Advance Organizer

**Where you are:** Chapter 0, Foundations, unit 6 of 45.

**What you bring:** You can add, subtract, multiply and divide. From ch00.it04, you can also take a percentage of a stated base and work out the yearly cost of money tied up in goods.

**The problem this solves:** Some costs are certain, such as the price on an invoice. Others may or may not happen, such as a flood that shuts a chip factory. To compare choices, you need a way to put a number on the uncertain ones, and you need to know what that number cannot tell you.

> [!question] Entry Prediction  
> Kestrel Audio, an invented speaker maker, buys its chips from a factory beside a river. Each year there is a 1-in-20 chance that a flood shuts the factory. A flood year costs Kestrel $2,000,000.
>
> The factory flooded **last year**. Commit to two answers:
>
> 1. Is the chance of a flood this year lower than, equal to, or higher than 1 in 20?
> 2. What single dollar amount will Kestrel lose to floods this year?

> [!check]- Answer & Why
>
> 1. **Equal, if flood conditions are unchanged.** "1-in-20" describes each year on its own. The river has no schedule and no memory of owing 19 quiet years.
> 2. **No single amount can be promised.** The loss will be $0 or $2,000,000. You may have thought of $100,000. That is a useful average, built below, but it is not an amount this year can produce.

### Concrete-to-Abstract Model

#### Step 1: The concrete case

All figures in this unit are illustrative. To understand "1 in 20," imagine living through the same kind of year 100 times, with the river and factory unchanged.

A **frequency** is a count of how often something happens. A 1-in-20 chance means that over very many years, about 5 in every 100 are flood years. As a percentage of all years, that is 5%, or 0.05.

The word "about" matters. One particular century might contain 3 flood years, or 8.

#### Step 2: See the count

Read the squares left to right, top to bottom. This is one possible century, chosen to have exactly 5 flood years.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="One hundred years with five flood years (svg_diagram)">  
<title>100 years at the riverside factory (svg_diagram)</title>  
<rect width="640" height="330" fill="`#ffffff`" />  
<g font-family="sans-serif" fill="`#1d2733`">  
<text x="20" y="24" font-size="15" font-weight="bold">100 years, one square each (svg_diagram)</text>  
<rect x="20" y="40" width="270" height="270" fill="url(#yr)" />  
<g fill="`#b3261e`"><rect x="182" y="40" width="24" height="24" /><rect x="209" y="40" width="24" height="24" /><rect x="20" y="148" width="24" height="24" /><rect x="155" y="202" width="24" height="24" /><rect x="74" y="283" width="24" height="24" /></g>  
<g fill="`#ffffff`" font-size="11" text-anchor="middle"><text x="194" y="56">7</text><text x="221" y="56">8</text><text x="32" y="164">41</text><text x="167" y="218">66</text><text x="86" y="299">93</text></g>  
<g font-size="13">  
<text x="320" y="60">Grey: quiet year, loss 0</text>  
<text x="320" y="84">Red: flood year, loss 2,000,000 USD</text>  
<text x="320" y="128">5 floods x 2,000,000 = 10,000,000</text>  
<text x="320" y="152">10,000,000 / 100 years = 100,000</text>  
<text x="320" y="176" font-weight="bold">No square loses 100,000.</text>  
<text x="320" y="226">Years 7 and 8: back to back</text>  
<text x="320" y="250">Years 9 to 40: no flood at all</text>  
</g>  
</g>  
</svg>

#### Step 3: The rule

The **expected cost** is the average yearly loss over very many years. You can get it without drawing the squares:

$$
\text{expected cost per year} = \text{chance per year} \times \text{loss if it happens}
$$

$$
0.05 \times \$2{,}000{,}000 = \$100{,}000
$$

"Expected" is a technical label here. It does **not** mean "the amount you should expect to see this year."

```mermaid
flowchart TD
    A["Chance each year: 1 in 20"] --> C["Expected cost: USD 100,000 per year"]
    B["Loss if it happens: USD 2,000,000"] --> C
    A --> D["Any one year: loss is 0 or USD 2,000,000"]
    B --> D
    C --> E["Use it to compare choices over the long run"]
    D --> F["Use it to test whether the firm survives a bad year"]
```

#### Step 4: Same average, very different bad year

Suppose Kestrel also faces storm damage to its sea cargo. It has $500,000 in cash available to absorb a shock.

| Event | Chance each year | Loss if it happens | Expected cost per year | Can $500,000 cover one event? |
| --- | --- | --- | --- | --- |
| Storm damages cargo | 1 in 2 | $200,000 | $100,000 | Yes |
| Flood shuts chip factory | 1 in 20 | $2,000,000 | $100,000 | No, $1,500,000 short |

A **rare but severe event** happens in few years but does great damage when it does. The two averages match, yet only the flood exceeds the cash available. An average hides how the loss is packaged: many modest hits or a few huge ones.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: is the cheaper chip the cheaper choice?

Kestrel buys 500,000 chips a year and compares two factories. In either case, a shutdown year costs it $2,000,000.

|  | Riverside factory | Hillside factory |
| --- | --- | --- |
| Price per chip | $4.00 | $4.10 |
| Chance of a shutdown each year | 1 in 20 | 1 in 100 |

**1. Find the certain yearly purchase cost.** You pay this in quiet and bad years alike.

- Riverside: $500{,}000 \times \$4.00 = \$2{,}000{,}000$
- Hillside: $500{,}000 \times \$4.10 = \$2{,}050{,}000$

**2. Find the expected loss.** This turns an uncertain event into a yearly average.

- Riverside: $0.05 \times \$2{,}000{,}000 = \$100{,}000$
- Hillside: $0.01 \times \$2{,}000{,}000 = \$20{,}000$

**3. Add them.** Both are now amounts per year.

- Riverside: **$2,100,000**
- Hillside: **$2,070,000**

**4. Interpret.** Hillside costs $30,000 less on average, despite its higher price. The lowest unit price did not give the lowest total here.

**5. Check the individual years.** In a quiet year, Riverside is $50,000 cheaper. In a shutdown year, Riverside costs $4,000,000 and Hillside $4,050,000. Hillside's advantage comes from having bad years less often, not from making them smaller.

#### Faded practice: should Kestrel keep spare chips?

Kestrel stays with Riverside and considers keeping spare chips in a warehouse away from the river.

- The spares are worth $400,000.
- Money tied up in them has an opportunity cost (what it could have earned elsewhere) of 12% a year.
- Storage costs $7,000 a year.
- With spares, a flood year's loss falls from $2,000,000 to $500,000, including the cost of replacing the chips used.

> [!question] Complete the steps
>
> 1. Yearly cost of the tied-up money: $\$400{,}000 \times \_\_\_ = \_\_\_$
> 2. Certain yearly cost of holding spares: $\_\_\_ + \$7{,}000 = \_\_\_$
> 3. Expected flood loss with spares: $\_\_\_ \times \_\_\_ = \_\_\_$
> 4. Yearly total with spares, compared with $100,000 without them: $\_\_\_$
> 5. In a quiet year, which choice cost less?

> [!check]- Answer & Why
>
> 1. $\$400{,}000 \times 0.12 = \$48{,}000$. The base of the percentage is the money tied up.
> 2. $\$48{,}000 + \$7{,}000 = \$55{,}000$. You pay this whether or not the river floods.
> 3. $0.05 \times \$500{,}000 = \$25{,}000$. The spares shrink the loss but do not change the chance of a flood.
> 4. $\$55{,}000 + \$25{,}000 = \$80{,}000$, which is $20,000 a year less than without spares.
> 5. **Going without spares.** It saved $55,000 that year. The spares still win on average, and they cut the flood-year cost from $2,000,000 to $555,000. That is still above Kestrel's $500,000 cash, so the gap is much smaller but not closed.

#### Misconception repair 1: "It flooded, so we are safe for 19 years"

**Wrong.** Count over 10,000 imagined years with unchanged conditions:

- About 500 are flood years.
- Look at the year after each of those 500.
- About 1 in 20 of those following years also floods, which is about **25 back-to-back pairs**.

The reverse is also true: 20 years do not guarantee a flood. Start with 100 separate 20-year periods. About 95 get through the first year dry, then 95% of those get through the second, and so on. After 20 years, only about **36 of the 100** have had no flood. The other 64 have had at least one.

#### Misconception repair 2: "Budget $100,000 and the flood is covered"

**Wrong.** Expected cost is not a yearly bill. Kestrel pays nothing for floods in a quiet year and $2,000,000 in a flood year. Saving $100,000 a year would take 20 years to reach that amount (ignoring interest), and the flood can arrive in year 1.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A manager says: "Our expected flood cost is only $100,000, and we have $500,000 in cash. We can easily handle a flood." In two or three sentences, explain the error.

> [!check]- Answer & Why  
> The $100,000 is an average that spreads rare flood losses across many mostly quiet years. When a flood actually happens, the loss arrives as $2,000,000, not as one twentieth of it. The $500,000 must be compared with the bad-year loss, so Kestrel is $1,500,000 short.

> [!question] 2. Apply it to a new proposal  
> A different firm is considering moving its chip purchases from an overseas factory to one in its home country. A director says the move "obviously lowers risk."
>
|  | Overseas | Home country |
| --- | --- | --- |
| Yearly purchase cost | $1,500,000 | $1,650,000 |
| Damaging event | Fire | Storm flooding |
| Chance each year | 1 in 50 | 1 in 10 |
| Loss if it happens | $3,000,000 | $1,200,000 |
>
> Compare the average yearly totals and the bad-year totals. Then judge the director's claim.

> [!check]- Answer & Why
>
|  | Overseas | Home country |
| --- | --- | --- |
| Expected loss | $0.02 \times \$3{,}000{,}000 = \$60{,}000$ | $0.10 \times \$1{,}200{,}000 = \$120{,}000$ |
| Average yearly total | $1,560,000 | $1,770,000 |
| Total in a year with the event | $4,500,000 | $2,850,000 |
>
> The claim is **too simple**. The home factory makes a bad year much less severe, but it has bad years more often, has twice the expected loss and costs $210,000 more per year on average. Whether to pay that depends on whether the firm could survive the overseas fire year. Being closer to home does not by itself tell you the chance or the size of a loss.

### Retention Anchors

**Core primitives**

- **Chance as frequency:** 1 in 20 means about 5 flood years per 100 over the very long run.
- **Expected cost:** chance per year × loss if it happens.
- **Rare but severe event:** low frequency, large loss.

**Causal edges**

- Lowering the chance of an event lowers expected cost.
- Lowering the loss per event lowers both expected cost and the damage in a bad year.
- Protection adds a certain cost, which you must add to the remaining expected loss.

**Boundary conditions**

- "Same chance every year, whatever happened last year" is an assumption. A damaged river wall could raise next year's chance, and a higher wall could lower it.
- Chances of rare events are hard to estimate because there are few examples to count. Try a higher and a lower figure and see whether your decision changes.
- Expected cost helps compare choices. It does not show whether you can survive the worst year, so check both.

**Next:** *Six Days in the Suez* moves from counting possible losses to examining what happens when an important sea route is blocked.

## Chapter 0 Synthesis: Foundations: Chains, Cargo, Money, and Chance

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Buyer's need"] --> B["Orders go upstream, tier by tier"]
    B --> C["Goods are made and move downstream"]
    B --> S["Branches may share a deeper source"]

    C --> D["Size the cargo: kg and m³"]
    D --> E["Choose boxes and movers"]
    E --> F["Leave, Carry, Enter, Collect"]
    F --> G["Customs release AND carrier release"]
    G --> H["Sale"]
    H --> P["Payment goes upstream"]

    E --> I["Freight"]
    F --> J["Duty"]
    F --> K["Days waiting"]
    K --> L["Cost of tied-up money"]
    M["Fixed and variable costs at this volume"] --> N["Total cost of each option"]
    I --> N
    J --> N
    L --> N

    S --> Q["Chance × loss = expected cost"]
    R["Protection: a certain cost"] -->|"lowers chance or loss"| Q
    R --> N
    N --> T["Compare options"]
    Q --> T
    T --> U["Check: can we survive the worst year?"]
    V["Sunk cost"] -.->|"leave out"| T
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask… | Use B when you ask… | Failure if mixed up |
| --- | --- | --- | --- |
| **A:** Tier 1 / **B:** deeper tiers | "Who sells to us directly?" | "Who do our suppliers depend on?" | You miss a shared source |
| **A:** Upstream / **B:** downstream | "Which way is raw material?" | "Which way is the final customer?" | You trace a problem the wrong way |
| **A:** Weight (kg) / **B:** room (m³) | "Is it too heavy?" | "Is it too bulky?" | You book too few boxes |
| **A:** Carrier / **B:** forwarder | "Who moves the cargo?" | "Who arranges the movement?" | You chase the wrong party |
| **A:** Customs release / **B:** carrier release | "Has the government let it through?" | "Will the carrier hand it over?" | Cargo sits although one step is done |
| **A:** Negotiable bill of lading / **B:** sea waybill | Control of the goods must pass through a document | No original needs to be surrendered | Delivery stalls, or control is given up too early |
| **A:** Quoted price / **B:** total cost | "What does the seller charge?" | "What do we bear altogether?" | The cheap quote turns out dearer |
| **A:** Fixed / **B:** variable cost | The total stays put as volume changes, within a range | Each extra unit adds to it | You reuse a unit cost at the wrong volume |
| **A:** Sunk / **B:** avoidable cost | No remaining choice can change it | A choice can still change it | Past spending steers the decision |
| **A:** Lower chance / **B:** lower loss | You want the bad event less often | You want it to hurt less | You buy protection that misses the real weakness |
| **A:** Expected cost / **B:** worst-year loss | "Which is cheaper on average over the long run?" | "Can we get through a bad year?" | You pick a cheap option that could ruin you |
| **A:** Booked / **B:** owned | Space or service is reserved | Ownership has passed to you | You assume rights you don't have |

### Interleaved Practice Set

> [!question] 1. The cheaper quote  
> A shop is choosing between two suppliers. Money costs 12% per year. Duty is 5% of the goods price. Each "days" figure counts from that payment until the sales money comes back.
>
|  | Supplier A (far) | Supplier B (near) |
| --- | --- | --- |
| Goods | $40,000, 120 days | $43,000, 30 days |
| Freight | $4,400, 90 days | $2,000, 30 days |
| Duty paid | 30 days | 30 days |
>
> (a) Which has the lower total cost?  
> (b) A colleague says, "B is nearer, so it's also safer." What would you check?

> [!check]- Answer & Why  
> **(a)** Duty is $2,000 for A and $2,150 for B. Each payment gets its own clock, using $C = V \times r \times d/365$.
>
|  | A | B |
| --- | --- | --- |
| Goods, freight, duty | $46,400.00 | $47,150.00 |
| Tied-up money on goods | $1,578.08 | $424.11 |
| Tied-up money on freight | $130.19 | $19.73 |
| Tied-up money on duty | $19.73 | $21.21 |
| **Total** | **$48,128.00** | **$47,615.05** |
>
> **B is cheaper by $512.95**, although A looks cheaper before you count time.
>
> **(b)** Trace B's upstream suppliers. A nearby supplier may rely on the same distant source as A.

> [!question] 2. Stuck at the port  
> Your cargo has cleared customs and the duty is paid. The carrier will not release it: a negotiable bill of lading was issued, and your supplier still holds the original while waiting for your final payment.
>
> You booked Trucker X and paid a $300 non-refundable deposit, with $500 still due if you use them. Trucker Y offers the same job for $450 in total. Both can come on whatever day the cargo is released.
>
> (a) Why can't you collect, and what must happen?  
> (b) Which trucker should you use?

> [!check]- Answer & Why  
> **(a)** There are two locks. Customs has opened one, but the carrier's is still closed. Settle payment with the supplier so the original is surrendered to the carrier in the proper way. Paying duty does not do this. Waiting also keeps your money tied up.
>
> **(b)** Use **Trucker Y**. The remaining choice is $500 for X against $450 for Y. The $300 is sunk under both, so the totals are $800 and $750. You save $50.

> [!question] 3. Bring assembly home?
>
|  | Home assembly | Overseas assembly |
| --- | --- | --- |
| Fixed cost per year | $60,000 | $10,000 |
| Variable cost per unit | $14 | $19 |
| Disruption chance per year | Flood: 1 in 50 | Port closure: 1 in 10 |
| Loss if it happens | $100,000 | $30,000 |
>
> (a) At 12,000 units a year, which has the lower expected total cost?  
> (b) What about 8,000 units?  
> (c) You learn that home assembly imports its motors through **the same port**. A closure would cost the home plant $20,000. Does your answer to (a) change?

> [!check]- Answer & Why  
> **(a)** **Home**, by $11,000.
>
> - Home: 60,000 + (14 × 12,000) + (1/50 × 100,000) = **$230,000**
> - Overseas: 10,000 + (19 × 12,000) + (1/10 × 30,000) = **$241,000**
>
> **(b)** **Overseas**, by $9,000.
>
> - Home: 60,000 + 112,000 + 2,000 = **$174,000**
> - Overseas: 10,000 + 152,000 + 3,000 = **$165,000**
>
> Lower volume spreads home's larger fixed cost over fewer units.
>
> **(c)** Home's expected cost rises by 1/10 × 20,000 = $2,000, to **$232,000**. It still wins at 12,000 units, but one port closure now hurts both options. Moving assembly did not move the whole chain.

> [!question] 4. How many boxes, and which quote?  
> An order is 50 m³ and 30,000 kg. Use these planning limits.
>
| Box | Room | Weight limit | Freight each |
| --- | --- | --- | --- |
| 20-foot | 28 m³ | 21,000 kg | $1,500 |
| 40-foot | 58 m³ | 21,000 kg | $2,200 |
>
> (a) Which box size gives the cheaper freight, and how many TEU is that?  
> (b) Your forwarder says, "It's booked." Do you now own that ship space?

> [!check]- Answer & Why  
> **(a)**
>
> - **20-foot:** by room, 50/28 rounds up to 2. By weight, 30,000/21,000 rounds up to 2. You need **2 boxes, $3,000, 2 TEU**.
> - **40-foot:** by room, 1. By weight, 2. You need **2 boxes, $4,400, 4 TEU**.
>
> Choose the **20-foot boxes** and save $1,400. Weight rules out using a single 40-foot box.
>
> **(b)** No. Booked is not owned. The forwarder has arranged movement, and the carrier moves the cargo.

### Novel Transfer Challenge

> [!question] The clinic with "two suppliers"  
> A dialysis clinic buys filters from two distributors. It discovers that both get the fibre inside the filters from **one factory**. A fibre stoppage has an assumed chance of 1 in 20 per year.
>
| Plan | Yearly protection cost | Loss if stoppage happens |
| --- | --- | --- |
| Do nothing | None | $400,000 |
| Hold extra stock | $50,000 of paid-for filters (money costs 10\% per year), plus $2,000 storage | $100,000 |
| Add a different fibre source | $1.50 extra on each of 12,000 filters, plus $6,000 fixed | $40,000 |
>
> The clinic can absorb at most **$120,000** in one year, counting protection cost and loss together. It has also already paid $3,000, non-refundable, to audit its current distributors.
>
> (a) Which plan would you choose at 1 in 20?  
> (b) Test chances of 1 in 100 and 1 in 3. Does your choice change?  
> (c) What does the money calculation leave out?

> [!check]- Answer & Why  
> **Set up the costs.** The clinic has two direct suppliers but only one fibre source. Extra stock costs (50,000 × 0.10) + 2,000 = **$7,000** a year. The second source costs (1.50 × 12,000) + 6,000 = **$24,000** a year. The $3,000 audit is sunk, so leave it out.
>
> **(a) and (b)** Expected yearly cost is protection cost + (chance × loss).
>
| Plan | 1 in 100 | 1 in 20 | 1 in 3 | Bad-year total |
| --- | --- | --- | --- | --- |
| Do nothing | $4,000 | $20,000 | $133,333 | $400,000 |
| Extra stock | $8,000 | **$12,000** | $40,333 | $107,000 |
| Second source | $24,400 | $26,000 | **$37,333** | $64,000 |
>
> - **At 1 in 20:** choose extra stock. It has the lowest expected cost and stays within $120,000.
> - **At 1 in 100:** doing nothing has the lowest expected cost, but its bad year exceeds the limit. Extra stock is the cheapest plan that passes.
> - **At 1 in 3:** choose the second source. It now has the lowest expected cost.
>
> So the choice depends on whether the chance could be as high as 1 in 3. Gather evidence on that before committing. The table also assumes the stated losses still hold, for example that the stock lasts through the stoppage and the second source is truly independent further upstream.
>
> **(c)** A missed treatment can harm a patient, and a dollar figure does not capture that fully. The clinic might reasonably pay more for stronger protection, or combine stock with a second source after pricing that plan.


# When the Chain Breaks: Canals, Chip Plants, and Idle Lines

## Six Days in the Suez

## Six Days in the Suez

### Advance Organizer

You have already traced a supply chain as linked transformations and handoffs, and followed the boxes and movers that connect them. This unit asks what happens when one of those links suddenly stops.

The problem it solves is one of **timing**. When a waterway is blocked, who is hurt, where, and on what date? A planner who can answer that can warn a factory weeks before its parts fail to arrive.

Three ideas do the work: **lead time**, **chokepoint**, and **delayed, propagating disruption**.

> [!question] Entry Prediction  
> A giant ship blocks the Suez Canal for six days. A bicycle factory in the Netherlands has parts on a *different* ship, due to reach the canal two days after the blockage starts.
>
> Commit to an answer before reading on. Will the parts reach the factory (a) on time, (b) up to 6 days late, or (c) more than 6 days late? And when will the Dutch port be most crowded: during the blockage or after it?

> [!check]- Answer & Why  
> In the worked case below the answer is **(c)**, and the port is most crowded **after** the canal reopens. The parts wait at the canal, then wait again at a port where many delayed ships arrive close together. (c) is not guaranteed in every case. It depends on how long each of those two queues is.

### Intuition to Formalism (Concreteness Fading)

#### The concrete event

On 23 March 2021 the *Ever Given*, a container ship about 400 m long, ran aground (stuck its hull on the bottom and banks) in the Suez Canal. It came to rest diagonally across a channel much narrower than the ship is long. The canal is the short sea link between Asia and Europe, and is commonly estimated to carry about 12% of world trade.

In the scene below, follow the **grounded ship** to both **canal banks**, then look at the **queue from the north** and the **queue from the south**. Neither side can pass.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![A very long container ship lies diagonally across a much narrower canal, touching the banks, while lines of cargo ships wait on both sides of it.](Attachments/ch01_it01_v1.jpg)
*Schematic: one hull fills a passage that both directions must share. Real waiting ships mostly anchored at the canal's ends and lakes.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

The ship was refloated (freed and floating again) on 29 March. By then hundreds of vessels were waiting. The canal authority reported the queue cleared on 3 April, after more than 400 ships had passed.

That gives three different dates: **cause starts** (23 March), **cause removed** (29 March), and **queue at the cause cleared** (3 April). The effects farther away run later still.

#### Two new words

- **Lead time** is the time from placing an order until the goods are in your hands, ready to use.
- A **chokepoint** is a narrow spot that a large share of a flow must pass through, with no quick substitute. It can be a waterway, a bridge, a port, or a factory.

#### Worked Example 1: one order, step by step

The factory, the parts and the day counts here are invented for illustration. Only the canal dates are real. Day 0 is 23 March.

The factory's normal lead time for brake parts from China is 60 days:

| Stage | Normal days |
| --- | --- |
| Supplier makes the order | 20 |
| Waiting for the sailing and loading | 5 |
| Sea voyage to Rotterdam | 30 |
| Port, customs clearance, truck to factory | 5 |
| **Lead time** | **60** |

The box is due at the canal on Day 2. From there it is normally 9 days to Rotterdam.

| Step | Normal plan | With blockage | Why |
| --- | --- | --- | --- |
| Reach canal | Day 2 | Day 2 | The voyage up to here was unaffected |
| Get through canal | Day 2 | Day 9 | Canal reopens Day 6, then the ship waits its turn |
| Reach Rotterdam | Day 11 | Day 18 | The 9 days of sailing still have to happen |
| Start unloading | Day 11 | Day 21 | Many delayed ships arrived together: 3 days of waiting |
| Parts at factory | Day 16 (8 April) | Day 26 (18 April) | 5 days for port, customs and truck |

(The small canal and unloading times are folded into the other figures.)

The extra waiting is $7 + 3 = 10$ days, so this order's lead time becomes $60 + 10 = 70$ days. The canal was closed for 6 days, yet the parts are 10 days late, and they arrive **20 days after the canal reopened**.

#### Representation: how the disruption travels

```mermaid
flowchart LR
    A["Canal blocked<br/>Days 0 to 6"] --> B["Ships queue<br/>at the canal"]
    A --> C["Rotterdam sees a gap<br/>Days 9 to 15"]
    B --> D["Queue released<br/>from Day 6"]
    D --> E["Bunched arrivals<br/>from Day 15"]
    E --> F["Second queue<br/>at the port"]
    F --> G["Boxes reach<br/>factories late"]
```

Look at the gap. Ships that had already passed the canal before Day 0 keep arriving in Rotterdam until Day 9, so at first the port notices nothing. The first released ships leave the canal on Day 6 and arrive on Day 15.

#### Worked Example 2: why bunched arrivals make a second queue

A **berth** is a parking place for a ship at the quayside. Take an invented port terminal (the part of a port where one operator unloads ships) that serves only this route. Normally 2 ships arrive per day, and it can unload at most 3 per day. That unused 1 ship per day is its **spare capacity**.

The 6-day gap holds back $6 \times 2 = 12$ ships. Suppose they arrive over 4 days, on top of the 8 normally due, making 5 per day.

| Period | Arriving per day | Unloaded per day | Ships left waiting |
| --- | --- | --- | --- |
| Days 9 to 15 (gap) | 0 | 0 | 0, cranes idle |
| Days 15 to 19 (wave) | 5 | 3 | grows 2, 4, 6, 8 |
| Days 19 to 27 (catch-up) | 2 | 3 | shrinks 7, 6, … 0 |

The idle crane time during the gap cannot be saved up and used later. The 12 held-back ships can only be absorbed through spare capacity:

$$
\text{catch-up time} = \frac{\text{delayed ships}}{\text{capacity per day} - \text{normal arrivals per day}} = \frac{12}{3 - 2} = 12 \text{ days}
$$

The clock starts when the wave arrives (Day 15) and stops on Day 27. A 6-day blockage leaves this port busy above normal for 12 days, ending three weeks after the canal reopened. This formula assumes ships arrive at least as fast as the port can unload them until the queue is gone or the wave ends, so that no spare time is wasted while catching up.

#### Faded Example: your turn at the canal

> [!question] Complete steps 2 and 3  
> An invented canal normally handles 50 ships a day. It is blocked from Day 0 to Day 4. After reopening it can handle 70 a day, while new ships keep arriving at 50 a day.
>
> 1. Ships waiting at reopening: $4 \times 50 = 200$.
> 2. Spare capacity per day: ?
> 3. Day on which the queue is gone: ?

> [!check]- Answer & Why  
> 2. Spare capacity is $70 - 50 = 20$ ships per day. Only this part of the 70 shrinks the old queue, because the other 50 are used up by new arrivals.  
> 3. Catch-up time is $200 / 20 = 10$ days after reopening, so the queue is gone on **Day 14**.
>
> A common slip is $200 / 70 \approx 3$ days, which pretends that new ships stop arriving.

#### The abstract rule

For a place downstream of a full blockage, with an onward travel time of $T$:

$$
\text{gap begins} = \text{block day} + T \qquad \text{late arrivals begin} = \text{reopening day} + T
$$

For Rotterdam that is $0 + 9 = 9$ and $6 + 9 = 15$.

A **delayed, propagating disruption** is one whose effects show up later than the cause, and in places away from it, as the gap and the backlog are passed along the chain. **A disruption is over at a given place only when the backlog there is cleared, not when the original cause is removed.**

### First-Principles Mechanism & Misconceptions

#### Why it behaves this way

1. **Goods take time to move.** Cargo already past the chokepoint keeps arriving, so distant places feel nothing at first.
2. **Held cargo still exists.** It waits, then moves on, and still has the rest of its journey to do.
3. **Capacity is limited.** A released queue presses on the next narrow point: berths, cranes, customs processing, trucks.
4. **Unused capacity is lost.** An idle crane on Tuesday cannot unload two boxes at once on Friday.

#### Where the rule has limits

- With **no spare capacity** (capacity equals normal arrivals), the queue does not shrink until capacity is added or arrivals fall.
- With **large spare capacity**, or arrivals that stay spread out, the second queue is small or never forms.
- A late box does **not** always stop production. If the factory already holds enough of the part to last until the box lands, its line keeps running.

#### Misconception 1: "It ends when the ship is refloated"

> [!question] Predict  
> On 29 March the *Ever Given* floats free. A Rotterdam warehouse manager says, "Good, crisis over. No need for extra staff in April." What happens at her dock?

> [!check]- Answer & Why  
> **Refute:** her busiest days are likely still ahead. On 29 March the delayed ships are only starting to move, and they have days of sailing left.
>
> **Repair:** replace "Is the canal open?" with "Has the backlog reached me, and has it cleared?" She should expect a quiet spell and then a surge, and plan staff for the surge.

#### Misconception 2: "Only cargo aboard the stuck ship is affected"

> [!question] Predict  
> Your boxes are not on the *Ever Given*. Name two different ways the blockage could still delay them.

> [!check]- Answer & Why  
> **Refute:** the *Ever Given* was one ship, and hundreds of others were held up behind the blockage.
>
> **Repair:** any of these counts.
>
> - Your ship is waiting in one of the canal queues.
> - Your ship never used the canal but reaches a port crowded by the bunched arrivals.
> - You are an exporter in Asia waiting for empty containers that are stuck or late on their way back.
> - You are a factory waiting on a supplier whose own inputs are late.
>
> The stuck ship's cargo was an extreme case: the ship was held in Egypt until July over a compensation dispute and reached Rotterdam in late July.

### Contrasting Cases

|  | Suez, 2021 | Panama Canal, 2023 | Renesas chip plant, 2021 | Non-example |
| --- | --- | --- | --- | --- |
| What happened | Ship blocks the channel | Drought lowers the water that feeds the locks | Fire at a Japanese plant making car chips | One ship's engine fails in open ocean |
| Type of stop | Total and sudden | Partial and slow to build | One facility, sudden | One vessel only |
| Shared narrow point? | Yes | Yes | Yes, for the chips made there | No |
| Cause removed vs. flow restored | 6 days, then queues | Daily crossings limited for months | Line restarted in about a month; full output took about three | Others sail past; only that cargo is late |

**Panama** shows that a chokepoint need not be shut. Cutting daily crossings from the mid-30s to the low 20s leaves less capacity than demand, so waiting builds.

**Renesas** shows that a chokepoint need not be water. Carmakers relied on *microcontrollers* (small computer chips that control car functions) from that plant, and matching supply could not be set up quickly elsewhere. Putting out the fire did not restore the flow of chips.

**The open-ocean breakdown** is delay without a chokepoint. Here "only the cargo aboard is affected" is roughly right, because the ship is not occupying anything that others must share.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain why a port can stay congested for longer than the canal was closed.

> [!check]- Answer & Why  
> Delayed ships arrive bunched together with the normally scheduled ones, faster than the port can unload. Only spare capacity (capacity minus normal arrivals) works off the backlog, and idle time during the earlier gap cannot be recovered. If spare capacity is small, catching up takes much longer than the closure.

> [!question] 2. Discrimination  
> Which is a chokepoint disruption?  
> (a) One of twenty similar truck depots in a region floods, and the others can absorb its work the same day.  
> (b) The only road bridge to a busy port closes.  
> (c) One parcel van breaks down on a wide highway.

> [!check]- Answer & Why  
> **(b).** A large flow depends on that one passage, and there is no quick substitute. In (a) a substitute is ready at once. In (c) one vehicle's load is late and other traffic keeps moving. The test is not how dramatic the event looks but whether others depend on the thing that stopped.

> [!question] 3. Novel transfer  
> A rail tunnel closes from Day 0 to Day 5. Normally 12 freight trains a day use it, and after reopening it can pass 16 a day while new trains keep arriving at 12 a day. A depot lies 3 days beyond the tunnel.
>
> When does the depot first miss trains? When do late trains start arriving? When does the last of the surge reach it?

> [!check]- Answer & Why
>
> - **Gap begins:** $0 + 3 =$ **Day 3**. Trains already through the tunnel keep arriving until then.
> - **Late arrivals begin:** $5 + 3 =$ **Day 8**.
> - **Tunnel backlog:** $5 \times 12 = 60$ trains, with spare capacity $16 - 12 = 4$ a day, takes $60 / 4 = 15$ days, so it clears on Day 20.
> - **Last of the surge at depot:** $20 + 3 =$ **Day 23**.
>
> A 5-day closure affects the depot from Day 3 to Day 23. This assumes the depot itself adds no further queue. If it cannot unload 16 trains a day, the effect may last longer.

> [!question] 4. Spiral link: Boxes and Movers  
> Your freight forwarder says, "Your 2 FEU are not on the blocked ship, so you're fine." What is 2 FEU in TEU, which document tells you the vessel your boxes are on, and what would you ask next?

> [!check]- Answer & Why
>
> - 2 FEU (forty-foot equivalent units) $= 4$ TEU (twenty-foot equivalent units).
> - The **bill of lading** names the vessel and the loading and discharge ports.
> - Ask where that vessel is now relative to the canal, and what its revised arrival date and the port's congestion look like. The forwarder arranges your shipment, while the carrier operates the ship, so the forwarder may need to get the position and new arrival estimate from the carrier.
>
> "Not on the blocked ship" rules out only one of the ways to be delayed.

### Retention Anchors

**Primitives**

- **Lead time:** order placed to goods ready to use.
- **Chokepoint:** a shared narrow point with no quick substitute.
- **Delayed, propagating disruption:** effects arrive later and elsewhere.
- **Spare capacity:** capacity minus normal arrivals. It is what clears a backlog.

**Causal edges**

- Blockage → queue at the chokepoint and, after the onward travel time, a gap downstream.
- Reopening → bunched arrivals → second queue if arrivals exceed capacity.
- Extra waits along the path → longer lead time → a stopped line if parts on hand run out first.

**Refuted**

- "Refloated means finished." The backlog still has to travel and clear.
- "Only the stuck cargo suffers." Queued ships, crowded ports and waiting factories suffer too.

## The Long Way Round: Detours Eat Capacity

## The Long Way Round: Detours Eat Capacity

### Advance Organizer

**Where you are.** In *Six Days in the Suez*, one stuck ship closed a chokepoint (a narrow passage that much traffic depends on), and the delays spread to ports and factories later. You also need to read a simple table and diagram, nothing more.

**The new problem.** What happens when a canal stays open but ships avoid it for months or years?

**The case.** From late 2023, attacks on ships pushed many container lines away from the Red Sea, the southern approach to the Suez Canal. They began **rerouting**: sending ships by a different path to the same destinations. Here the path ran around the Cape of Good Hope at the southern tip of Africa.

As of late December 2026, lines are partly back. In the two weeks to 6 December, half of container ship crossings on the Suez-or-Cape choice used Suez. The security risk has not disappeared. [windward](https://windward.ai/blog/container-ships-return-to-the-suez-now-using-it-as-often-as-the-cape/)

> [!question] Entry Prediction  
> A shipping line sends one ship from Asia to Europe every week. Through Suez, this takes 12 ships. The detour adds 10 days in each direction.
>
> 1. To keep sailing weekly, does the line need 12, 13, or 15 ships?
> 2. Could a company shipping from China to Los Angeles, nowhere near Suez, feel any effect?
>
> Commit to both answers, with a reason, before opening.

> [!check]- Answer & Why
>
> 1. **15 ships.** The round trip grows by 20 days, almost three weeks. Each extra week away needs one more ship to cover the weekly departure.
> 2. **Yes.** Lanes (regular routes between two regions) draw on a shared supply of ships and containers, and some cargo can switch between lanes.
>
> If you chose 12, you pictured the same ships arriving later. They also come *home* later, which leaves gaps in the weekly timetable.

### Concrete-to-Abstract Model

#### The grounded case

A voyage from Shenzhen, China, to Rotterdam, Netherlands, is about 10,000 nautical miles and 31 days through Suez, against 13,000 miles and 41 days around the Cape. A nautical mile is about 1.85 km. [unctad](https://unctad.org/system/files/official-document/rmt2024ch2_en.pdf)

A **weekly service** is a fixed loop of ports with a departure every seven days. A **round trip** is the time one ship takes to complete the loop and be ready to start again.

Picture the first ship leaving. Until it returns, every weekly departure needs a *different* ship.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 330" role="img" aria-label="A 12-week loop holds 12 ships; a 15-week loop holds 15 ships at the same weekly spacing">  
<title>(svg_diagram) Same weekly sailings, longer loop, more ships</title>  
<rect width="660" height="330" fill="`#ffffff`" />  
<text x="330" y="24" text-anchor="middle" font-size="15" fill="`#111111`">(svg_diagram) Each dot is one ship, one week apart</text>  
<circle cx="160" cy="165" r="90" fill="none" stroke="`#888888`" stroke-width="2" />  
<g fill="`#1f5fa8`">  
<circle cx="160" cy="75" r="8" /><circle cx="205" cy="87.1" r="8" /><circle cx="237.9" cy="120" r="8" /><circle cx="250" cy="165" r="8" /><circle cx="237.9" cy="210" r="8" /><circle cx="205" cy="242.9" r="8" /><circle cx="160" cy="255" r="8" /><circle cx="115" cy="242.9" r="8" /><circle cx="82.1" cy="210" r="8" /><circle cx="70" cy="165" r="8" /><circle cx="82.1" cy="120" r="8" /><circle cx="115" cy="87.1" r="8" />  
</g>  
<circle cx="480" cy="165" r="112.5" fill="none" stroke="`#888888`" stroke-width="2" />  
<g fill="`#1f5fa8`">  
<circle cx="480" cy="52.5" r="8" /><circle cx="525.8" cy="62.2" r="8" /><circle cx="563.6" cy="89.7" r="8" /><circle cx="587" cy="130.2" r="8" /><circle cx="591.9" cy="176.8" r="8" /><circle cx="577.4" cy="221.3" r="8" /><circle cx="546.1" cy="256" r="8" /><circle cx="503.4" cy="275" r="8" /><circle cx="456.6" cy="275" r="8" /><circle cx="413.9" cy="256" r="8" /><circle cx="382.6" cy="221.3" r="8" /><circle cx="368.1" cy="176.8" r="8" />  
</g>  
<g fill="`#d9730d`">  
<circle cx="373" cy="130.2" r="8" /><circle cx="396.4" cy="89.7" r="8" /><circle cx="434.2" cy="62.2" r="8" />  
</g>  
<g text-anchor="middle" fill="`#111111`" font-size="15">  
<text x="160" y="160">Via Suez</text><text x="160" y="182">12 ships</text>  
<text x="480" y="160">Via the Cape</text><text x="480" y="182">15 ships</text>  
<text x="160" y="315">12-week loop</text>  
<text x="480" y="315">15-week loop (orange = extra)</text>  
</g>  
</svg>

#### The invariant (the rule that holds on any route)

$$
\text{ships needed} = \frac{\text{round-trip days}}{\text{days between sailings}} \quad \text{(round up to a whole ship)}
$$

For weekly sailings, divide by 7. A longer round trip with the same weekly promise needs more ships.

#### How it reaches other lanes

```mermaid
flowchart TD
    A["Red Sea passage becomes unsafe"] --> B["Rerouting around the Cape"]
    B --> C["Longer round trips"]
    C --> D["More ships needed for weekly sailings"]
    D --> E["Line adds ships from the shared pool"]
    D --> F["Or line keeps the same ships and sails less often"]
    E --> G["Fewer ships free for other lanes"]
    F --> H["Less space on the diverted lane"]
    B --> I["Some cargo switches to other routes"]
    I --> J["More demand on those routes"]
    G --> K["Pressure on space and rates elsewhere"]
    J --> K
    H --> L["Pressure on rates on the diverted lane"]
```

**Freight-rate spillover** means a disruption on one lane pushes up the price of shipping on another. The evidence below uses **spot rates**, the price of space booked now rather than under a longer contract.

From early December 2023 to early February 2024:

- Spot rates from Shanghai to Europe rose 256%. [unctad](https://unctad.org/news/overlapping-disruptions-pose-unprecedented-challenges-global-trade-unctad-warns)
- Rates from Shanghai to the US West Coast rose 162%, although that route does not use Suez. [unctad](https://unctad.org/news/overlapping-disruptions-pose-unprecedented-challenges-global-trade-unctad-warns)

[Inference] Not all of the West Coast jump came from the Red Sea. Drought was also restricting the Panama Canal, and shippers usually rush cargo out before the Lunar New Year factory break.

### Worked → Faded Practice + Misconception Repair

#### Worked example: Asia to North Europe

The sailing days come from the case above. The 22 port days, cargo value, and interest rate are illustrative assumptions.

**Step 1. Find each round trip.** Count both directions, because the ship must come back.

- Suez: $31 + 31 + 22 = 84$ days
- Cape: $41 + 41 + 22 = 104$ days

**Step 2. Count ships.** Divide by the seven days between sailings.

- Suez: $84 / 7 = 12$ ships
- Cape: $104 / 7 = 14.9$, so **15 ships**. Part of a ship cannot sail, and the timetable becomes 105 days with one day spare.

The line needs 3 extra ships, which is $3/12 = 25\%$ more, to deliver the *same* number of weekly sailings.

**Step 3. Ask what happens without extra ships.** Twelve ships on a 105-day loop depart every $105/12 = 8.75$ days. Weekly space is now $7/8.75 = 80\%$ of before, a **20% loss**. (The 25% and 20% differ because their starting bases differ.)

**Step 4. Follow the cargo owner's money.** An importer has paid $73,000 for the goods in one FEU (a forty-foot container). Money costs 10% a year, and the box takes 10 extra days.

$$
\$73{,}000 \times 0.10 \times \frac{10}{365} = \$200
$$

This is the opportunity cost: that cash could not be used elsewhere. Lead time also grows by about 10 days, so orders must be placed earlier.

#### Faded step: Asia to the Mediterranean

> [!question] Your turn  
> An illustrative weekly service has a 70-day round trip through Suez, so it uses 10 ships. The Cape route adds **14 days each way**.
>
> 1. Find the new round trip and the ships needed. *(Worked start: the added time counts twice.)*
> 2. The line can find only 1 extra ship. How often can it sail, and what percentage of weekly space is lost? Assume all ships are the same size.
> 3. A box holds $36,500 of goods, and money costs 12% a year. What does the one-way delay cost its owner?

> [!check]- Answer & Why
>
> 1. $70 + 14 + 14 = 98$ days, and $98/7 = 14$ ships. That is 4 extra ships, or 40% more. The Mediterranean is close to the Suez exit, so going around Africa is an especially large detour.
> 2. $98/11 = 8.9$ days between sailings. Weekly space is $11/14 = 78.6\%$ of before, so about **21.4% is lost**. One added ship helps but does not close the gap.
> 3. $\$36{,}500 \times 0.12 \times 14/365 = \$168$. Only the 14 days of this box's one-way journey count. The ship's return matters for ship numbers, not for this box's money.

#### Misconception repair

**Wrong idea 1: "A detour only costs extra fuel and days for the diverted boxes."**

It does cost fuel and days, and it saves the canal toll. That comparison still leaves out the extra ships and crews, the money tied up in goods, and the space removed from the market. By June 2024, disruption at Suez and Panama had raised demand for container ships, measured by cargo and distance together, by 12% in the Red Sea rerouting estimate. That is smaller than our 25% because many lanes never used Suez. [unctad](https://unctad.org/system/files/official-document/rmt2024ch2_en.pdf)

**Wrong idea 2: "Shipping lanes are independent."**

A ship serving one lane cannot serve another at the same time. Cargo can also switch: some US-bound goods can land on the West Coast and continue east by rail. A lane can therefore be far from the trouble and still lose ships or gain demand.

#### Link back to Six Days in the Suez

| Question | Stuck ship, 2021 | Red Sea diversions, from 2023 |
| --- | --- | --- |
| What changed? | Canal physically blocked | Route judged unsafe by many lines |
| How long? | Six days | Years |
| Main effect | Queue, then a delayed wave of arrivals | Longer loops that keep absorbing ships |

Both spread beyond the chokepoint. The second keeps using up capacity for as long as the detour lasts.

### Exit Check (Production & Transfer)

> [!question] Explain, apply, and reverse  
> Answer all three without looking back.
>
> 1. **Explain.** A colleague imports from Vietnam to Chile across the Pacific and says, "A Red Sea detour cannot affect our freight bill." Give the chain of causes that could prove this wrong.
> 2. **Apply.** A different weekly service uses a canal and has a 42-day round trip. The canal closes, and the new round trip is 56 days. The line finds one spare ship. How many ships does it need, and how much weekly space is lost with what it has? If it takes the missing ship from another lane, what happens there?
> 3. **Reverse.** Lines are now returning to Suez. Predict the pressure on rates, including distant lanes, and name one thing that could upset the prediction.

> [!check]- Answer & Why
>
> 1. Diverted ships take longer to complete their loops, so their lines need more ships. Those ships come partly from a shared pool, which can leave less space on Pacific lanes. If demand there does not fall, rates face upward pressure. This is a possibility, not a certainty: spare or newly built ships can absorb the shock.
> 2. Originally $42/7 = 6$ ships. Now $56/7 = 8$ are needed. With 7, sailings are every $56/7 = 8$ days, so weekly space is $7/8 = 87.5\%$, a **12.5% loss**. Taking a ship from another lane restores this service, but the donor lane must sail less often or find a replacement.
> 3. Shorter loops release ships, adding space and creating **downward** pressure on rates, including on other lanes. The shipping association BIMCO estimated that the diversions raised capacity demand by around 10%, so unwinding them could leave a surplus. Renewed attacks could reverse the return: on 19 December 2026 the Houthis, the Yemeni group behind the attacks, threatened Saudi Red Sea ports. A rush of demand, ships arriving bunched during the switch, or lines parking ships could also hold rates up. [ifstransit](https://www.ifstransit.com/en/blog/mer-rouge-detours)

### Retention Anchors

**Core primitives**

- **Rerouting:** a different path to the same destinations.
- **Ships for a regular service:** round-trip time ÷ time between sailings, rounded up.
- **Freight-rate spillover:** trouble on one lane changes prices on another.

**Causal edges**

- Longer route → longer round trip → more ships for the same sailings.
- Same ships on a longer loop → fewer departures → less space per week.
- Shared ships plus switching cargo → pressure on other lanes.

**Boundary conditions**

- The rule counts ships of similar size and a fixed sailing interval.
- Faster sailing shortens the loop and can save ships, but burns more fuel.
- Spare ships weaken spillover. A tight market strengthens it.
- The model predicts the *direction* of pressure, not the exact rate. Demand and other disruptions also move prices.

## A Ten-Minute Fire: Nokia and Ericsson

## A Ten-Minute Fire: Nokia and Ericsson

### Advance Organizer

In *From Sand to Showroom* you saw a supply chain as firms linked in **tiers** (your direct suppliers are tier 1, their suppliers are tier 2), with goods, money and information moving between them. In *Six Days in the Suez* a ship blocked a canal for six days, and the delays spread well beyond those six days.

This unit moves the shock from a waterway to a factory. It answers one question: **when a supplier suddenly stops delivering, which buyers stop too, and for how long?**

> [!question] Entry Prediction  
> A fire at a chip factory is put out in about ten minutes. The supplier tells two phone makers to expect a delay of roughly one week.
>
> 1. Will the factory's output be disrupted for about a day, about a week, or months?
> 2. Will the two phone makers lose about the same amount?

> [!check]- Answer & Why  
> In the real case, output was disrupted for **months**, and the two buyers had very **different** outcomes. The length of a fire tells you little about how long it takes to make good products again. A buyer's loss depends on the shock and also on what that buyer does, and already holds, when it arrives.

### Intuition to Formalism (Concreteness Fading)

#### The concrete case

In March 2000, lightning led to a small fire at a Philips chip plant in Albuquerque, New Mexico. It was out within minutes. Two large customers were the Finnish phone maker **Nokia** and the Swedish phone maker **Ericsson**.

Chips are built many at a time on thin round slices of silicon called **wafers**. This happens in **clean rooms**, which are kept almost free of dust because a tiny particle can ruin a chip. The fire destroyed wafers in progress, and smoke and water contaminated the clean rooms.

According to the best-known accounts (Almar Latour, *The Wall Street Journal*, January 2001; Yossi Sheffi, *The Resilient Enterprise*, 2005):

- **Nokia** spotted trouble within days, treated it as serious and checked on the parts daily. It bought what it could from other suppliers, pressed Philips to use its other factories, and changed some designs so the parts could be made elsewhere. It largely kept producing.
- **Ericsson** got the news too, but it looked like a minor delay, and senior managers did not grasp the problem for weeks. By then spare capacity elsewhere was hard to find, and Ericsson depended on this plant for key chips. Its lost sales were widely estimated at about $400 million.

The fire was one of several causes of Ericsson's phone troubles that year.

#### Three ideas that explain the gap

**Single sourcing** means buying a particular part from only one supplier. If that supplier stops, no second stream of parts is already flowing.

**Days of cover** measures your buffer (the stock you hold in reserve) in time:

$$
\text{days of cover} = \frac{\text{stock on hand}}{\text{daily use}}
$$

A storeroom with 40,000 chips, used at 4,000 a day, holds $40{,}000 \div 4{,}000 = 10$ days of cover.

**Detection and response lag** is the time between the disruption and the arrival of replacement parts. It has two pieces:

- **Detection lag:** from the event until the people who can act know it is serious. Receiving an email does not end this lag if nobody acts on it.
- **Response lag:** from that moment until replacement parts actually reach your factory.

Picture the storeroom as a water tank.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![A water tank with its main inlet closed, draining into a factory, while a second inlet is being connected and a person watches the level gauge.](Attachments/ch01_it03_v1.webp)
*The factory runs while water remains. The race is between the tank emptying and the second pipe opening.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

In the picture, water is stock, the drain is daily use, and each inlet is a supplier. **Where the analogy breaks:** water is all alike, but parts are not. Each part has its own "tank", and one empty tank can stop the whole product.

#### Worked example: same shock, same stock

These numbers are **illustrative**, not Nokia's or Ericsson's actual figures. Two buyers each hold 40,000 chips and use 4,000 a day. Their only deliveries stop on day 0, and the supplier will be out for 60 days. All days are factory working days.

|  | Buyer A | Buyer B |
| --- | --- | --- |
| Detection lag | 3 days | 21 days |
| Response lag | 6 days | 30 days |

**Step 1: find days of cover.** Both have $40{,}000 \div 4{,}000 = 10$ days. *Why:* this is how long each can survive with no new parts.

**Step 2: find when parts arrive again.** A: $3 + 6 = 9$. B: $21 + 30 = 51$. *Why:* response cannot start until detection ends, so the two add. Both are earlier than day 60, so each buyer's alternative arrives before the old supplier recovers.

**Step 3: compare with cover.** A needs 9 days and has 10, so it never stops. B needs 51 and has 10.

**Step 4: count stopped days.** B stands idle for $51 - 10 = 41$ days. *Why:* only the part of the wait that stock cannot cover hurts.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 260" role="img" aria-label="Timeline of two buyers facing the same shock (svg_diagram)" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Same shock, same stock, different lag (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="260" fill="`#ffffff`" />  
<text x="10" y="22" font-size="14" font-weight="bold" fill="#222">Same shock, same stock, different lag (svg_diagram)</text>  
<text x="10" y="56" font-size="13" font-weight="bold" fill="#222">Buyer A</text>  
<text x="10" y="74" font-size="12" fill="#222">Stock cover</text>  
<text x="10" y="94" font-size="12" fill="#222">Notice + respond</text>  
<rect x="130" y="62" width="90" height="15" fill="`#4c78a8`" />  
<rect x="130" y="82" width="27" height="15" fill="`#f2a93b`" />  
<rect x="157" y="82" width="54" height="15" fill="`#8e6bbf`" />  
<text x="228" y="94" font-size="12" fill="#222">parts arrive day 9: no stop</text>  
<text x="10" y="122" font-size="13" font-weight="bold" fill="#222">Buyer B</text>  
<text x="10" y="140" font-size="12" fill="#222">Stock cover</text>  
<text x="10" y="160" font-size="12" fill="#222">Notice + respond</text>  
<text x="10" y="180" font-size="12" fill="#222">Line stopped</text>  
<rect x="130" y="128" width="90" height="15" fill="`#4c78a8`" />  
<rect x="130" y="148" width="189" height="15" fill="`#f2a93b`" />  
<rect x="319" y="148" width="270" height="15" fill="`#8e6bbf`" />  
<rect x="220" y="168" width="369" height="15" fill="`#d9534f`" />  
<text x="360" y="180" font-size="12" fill="`#ffffff`">41 idle days (day 10 to day 51)</text>  
<line x1="130" y1="200" x2="670" y2="200" stroke="#222" />  
<g stroke="#222"><line x1="130" y1="196" x2="130" y2="204" /><line x1="220" y1="196" x2="220" y2="204" /><line x1="310" y1="196" x2="310" y2="204" /><line x1="400" y1="196" x2="400" y2="204" /><line x1="490" y1="196" x2="490" y2="204" /><line x1="580" y1="196" x2="580" y2="204" /><line x1="670" y1="196" x2="670" y2="204" /></g>  
<g font-size="11" fill="#222" text-anchor="middle"><text x="130" y="217">0</text><text x="220" y="217">10</text><text x="310" y="217">20</text><text x="400" y="217">30</text><text x="490" y="217">40</text><text x="580" y="217">50</text><text x="670" y="217">day 60</text></g>  
<rect x="130" y="232" width="12" height="12" fill="`#4c78a8`" /><text x="147" y="243" font-size="12" fill="#222">stock</text>  
<rect x="210" y="232" width="12" height="12" fill="`#f2a93b`" /><text x="227" y="243" font-size="12" fill="#222">detection lag</text>  
<rect x="340" y="232" width="12" height="12" fill="`#8e6bbf`" /><text x="357" y="243" font-size="12" fill="#222">response lag</text>  
<rect x="470" y="232" width="12" height="12" fill="`#d9534f`" /><text x="487" y="243" font-size="12" fill="#222">idle</text>  
</svg>

#### Faded example: you finish it

> [!question] Buyer C  
> Buyer C holds 18,000 chips and uses 1,500 a day. Detection takes 5 days and response takes 14. The supplier is out for 60 days.
>
> 1. Days of cover = ____
> 2. Day replacement parts arrive = ____
> 3. Days stopped = ____
> 4. Could faster detection **alone** have prevented the stop?

> [!check]- Answer & Why
>
> 1. $18{,}000 \div 1{,}500 = 12$ days.
> 2. $5 + 14 = 19$, which is before the supplier recovers on day 60.
> 3. $19 - 12 = 7$ days.
> 4. **No.** Even with zero detection lag, response takes 14 days against 12 days of cover, leaving 2 idle days. C also needs a faster response or more stock.

#### The general rule

Let $C$ be days of cover, $D$ detection lag, $R$ response lag and $O$ the days the usual supplier's deliveries are cut off.

Parts start arriving again at whichever comes first: your alternative ($D + R$) or the old supplier's recovery ($O$). Then:

$$
\text{days stopped} = (\text{the smaller of } O \text{ and } D+R) - C
$$

If the result is zero or negative, the line does not stop.

This simple version assumes deliveries stop completely, nothing is already on the way, and the replacement covers all of daily use.

### First-Principles Mechanism & Misconceptions

#### Why ten minutes became months

The fire is the **trigger**. The disruption lasts as long as it takes to get good parts flowing again.

```mermaid
flowchart TD
    A["Small fire, out in minutes"] --> B["Smoke and water contaminate clean rooms"]
    A --> C["Wafers in progress are ruined"]
    B --> D["Clean and re-test rooms and equipment"]
    C --> E["Restart wafers from the beginning"]
    D --> E
    E --> F["Wait out the lead time: weeks per batch"]
    F --> G["Supplier output stays short for months"]
    G --> H{"Buyer: does stock outlast the wait for parts?"}
    H -- "Yes" --> I["Line keeps running"]
    H -- "No" --> J["Line stops"]
```

Recovery happens in sequence. The rooms must be fit to use before good wafers can be made, and each new wafer then needs its full **lead time** (the wait from starting an order to receiving it).

#### Misconception 1: "A small fire means a short disruption"

- **Predict:** ten minutes of flames should cost a few days.
- **Refute:** the plant's recovery took months, although the supplier's early estimate was about a week.
- **Repair:** ask what was damaged and how long it takes to **restore good output**. Treat a supplier's first estimate as uncertain, and check it again and again.

#### Misconception 2: "The same shock means the same loss"

- **Predict:** Nokia and Ericsson lost the same supplier, so they should suffer alike.
- **Refute:** their outcomes differed sharply.
- **Repair:** the shock sets $O$. Each buyer's stock, attention and alternatives shape $C$, $D$ and $R$. Alternatives can also run out, so a late buyer may find that an early one has already taken the spare capacity.

#### Three tempting shortcuts

**"The lowest unit price is the cheapest choice."** Suppose you buy 1,000,000 chips a year. One supplier charges $4.00 each. Splitting the order between two costs $4.10 each plus $50,000 a year to keep the second one approved. A severe fire happens once in 20 years and would cost $6 million with one supplier or $1 million with two.

| Average cost per year | One supplier | Two suppliers |
| --- | --- | --- |
| Purchases and upkeep | $4,000,000 | $4,150,000 |
| Expected loss | $6,000,000 ÷ 20 = $300,000 | $1,000,000 ÷ 20 = $50,000 |
| **Total** | **$4,300,000** | **$4,200,000** |

Here the higher price is cheaper overall. At once in 100 years, the totals become $4,060,000 and $4,160,000, so one supplier is cheaper on average. The answer depends on the numbers, including whether the firm could survive the severe year at all.

**"Two suppliers remove the danger."** If both of your tier-1 suppliers buy from the same tier-2 plant, one fire there can stop both. That plant is a **chokepoint**, a narrow point that much of the flow must pass through.

**"Bringing production home removes the danger."** Moving production back to your own country is called *reshoring*. The Albuquerque plant would have counted as home production for a US buyer, and it still burned. A shorter distance may cut $R$, but one plant at home is still one plant.

### Contrasting Cases

| Case | What happened | Stops? | What it teaches |
| --- | --- | --- | --- |
| Fast buyer (Nokia pattern) | Notices early, secures other supply | Largely avoided | Attention and options can offset a dependence |
| Slow buyer (Ericsson pattern) | Recognizes the problem late, few options | Yes, seriously | Lag can turn a supplier's problem into yours |
| Well-stocked slow buyer *(illustrative)* | 60 days of cover, $D = 21$, $R = 30$ | No: $51 < 60$ | A large buffer can hide a slow response |
| **Non-example:** ten-minute fire in the plant's office wing | Production and deliveries continue, so $O = 0$ | No | A fire matters only if it interrupts supply |

The third buyer survived this shock, but its habits are still slow. A response 10 days longer would push $D+R$ to 61. With a 60-day outage, it would then stand idle only if stock ran out first: the smaller of 60 and 61 is 60, and $60 - 60 = 0$. It is exactly at the edge, so a slightly longer outage and response would stop it.

### Exit Check (Unassisted Production)

Answer each before opening its block.

> [!question] 1. Mechanism recall  
> Without looking back, explain why a fire that lasted minutes could cut a chip plant's output for months. Give at least three causal links.

> [!check]- Answer & Why  
> A strong answer links: smoke and water contaminated the clean rooms; wafers in progress were lost; rooms and equipment had to be restored; new wafers then had to go through the full production lead time. The key idea is that flame duration and **recovery duration** are different quantities.

> [!question] 2. Discrimination  
> A supplier is out for 90 days. Both firms use 1,000 parts a day.
>
> - Firm P holds 30,000 parts, notices on day 2 and needs 35 more days to get replacements.
> - Firm Q holds 8,000 parts, notices on day 1 and needs 5 more days.
>
> Which firm stops, and for how long?

> [!check]- Answer & Why  
> **P stops for 7 days:** cover is 30 days, but $D+R = 37$. **Q does not stop:** cover is 8 days and $D+R = 6$. P holds almost four times as much stock and still fails, because a buffer only means something when compared with the wait it has to cover.

> [!question] 3. Novel transfer: a reshoring proposal  
> A drinks bottler uses 20,000 bottle caps a day and holds 240,000. Its one cap supplier is overseas. A manager proposes switching to one domestic supplier, saying this "removes the risk."
>
> Assume a fire at the domestic plant would cut supply for 40 days, detection would take 2 days and finding another source would take 25. A stopped day costs $50,000, and such a fire happens once in 25 years. Caps cost $0.02 each, and tied-up money could earn 10% a year.
>
> Judge the claim. Is it worth holding enough extra stock to ride out this fire?

> [!check]- Answer & Why  
> **The claim fails.** Cover is $240{,}000 \div 20{,}000 = 12$ days and $D+R = 27$, so the line stops for 15 days. The new supplier is still a single source.
>
> **Expected loss:** $15 \times 50{,}000 = 750{,}000$ dollars per fire, or $30,000 a year on average.
>
> **Extra stock:** $15 \times 20{,}000 = 300{,}000$ caps, worth $6,000. The opportunity cost of that money is $600 a year.
>
> On these figures the extra stock is clearly worthwhile. Storage and spoilage costs are not given and should be checked. The stock protects against this 15-day gap, not against every longer one.

> [!question] 4. Spiral link: the canal and the flows  
> A rerouted ship means you receive no parts for 12 days. You hold 10 days of cover.
>
> 1. If you do nothing, how long do you stop?
> 2. If you learn of the delay on day 1 and an air shipment takes 4 more days, what changes?
> 3. Which of the three flows (goods, money, information) most directly controls detection lag?

> [!check]- Answer & Why
>
> 1. $12 - 10 = 2$ days.
> 2. Parts arrive on day $1 + 4 = 5$, before stock runs out, so there is no stop (assuming the air shipment covers your use until the ship arrives). Air freight costs more, so compare that cost with the cost of 2 idle days.
> 3. **Information.** Goods can be delayed for days before the right person knows. As in the Suez case, the effect on your factory can arrive well after the event itself.

### Retention Anchors

**Primitives**

- **Single sourcing:** one supplier for a part.
- **Days of cover:** stock ÷ daily use.
- **Detection lag:** event until decision makers know it is serious.
- **Response lag:** that moment until replacement parts arrive.

**Causal edges**

- Damage → recovery work and production lead time → long supply gap.
- Wait for parts longer than cover → idle line.
- Late detection → later response, and possibly fewer alternatives left.

**Refuted**

- Small fire ≠ short disruption.
- Same shock ≠ same loss.
- Lowest price ≠ necessarily lowest overall cost.
- Two suppliers ≠ safety if they share a chokepoint.
- Reshoring ≠ automatically lower risk.

## The Missing Chip That Stopped the Car

## The Missing Chip That Stopped the Car

### Advance Organizer

**Where this fits.** In the Suez blockage, finished goods existed but could not move. In the Nokia and Ericsson fire, one plant stopped making chips. This unit covers a harder case: a shortage that continued **even after buyers started ordering again**.

**Prerequisite refreshers**

- *Firms, flows, and tiers:* a tier-1 supplier sells directly to the carmaker, a tier-2 sells to the tier-1, and so on upstream.
- *Nokia and Ericsson:* after a small chip-plant fire, Nokia noticed quickly and secured other supply, while Ericsson reacted too late.

**Five terms before we start**

| Term | Plain meaning |
| --- | --- |
| Microcontroller | A tiny, cheap computer on a chip that runs one job, such as a window motor |
| Wafer | A thin disc of silicon on which many chips are built at once |
| Foundry | A factory that makes chips for other companies |
| Assembly and test | Cutting the wafer into chips, sealing each in a case, and checking it |
| Capacity | The most a factory can produce in a given period |

> [!question] Entry Prediction  
> In spring 2020, carmakers cancelled chip orders while their plants were shut. Later that year car demand recovered and they reordered. A common order-to-delivery time for these chips had been 12–16 weeks.
>
> When would normal supply return? **(A)** Within a few weeks. **(B)** In about 12–16 weeks. **(C)** Much later than 16 weeks.
>
> Write down your choice and one reason.

> [!check]- Answer & Why  
> **C.** The 12–16 weeks applied while the carmakers' place in production was still being kept. Once they cancelled, other customers took that place. The new order had to wait for room and *then* pass through every production step.

---

### Intuition to Formalism

#### Concrete: what happened

Plants closed and carmakers cancelled chip orders during a shutdown of roughly eight weeks. Demand for electronics that also use chips was rising. When car demand came back sooner than expected, chipmakers had already moved production to other uses. [semiengineering](https://semiengineering.com/automotive-ic-shortage-drags-on/)[mckinsey](https://www.mckinsey.com/br/en/our-insights/coping-with-the-auto-semiconductor-shortage-strategies-for-success)

This is **capacity reallocation after cancelled orders**: a factory gives the freed production time to someone else, and you do not get it back just by asking.

Think of cancelling a restaurant table on a busy night. When you call again, another party is sitting there. The analogy stops there: a table frees up in an hour, while chip production can stay booked for months.

#### Representational: the clock that restarts

A chip passes through several firms, one after another. The times below are **illustrative**.

```mermaid
flowchart LR
    Q["Wait for a foundry slot<br/>10 weeks"] --> W["Foundry makes wafer<br/>14 weeks"]
    W --> P["Assembly and test<br/>5 weeks"]
    P --> S["Ship to tier-1<br/>1 week"]
    S --> M["Tier-1 builds module<br/>2 weeks"]
    M --> C["Ship to car plant<br/>1 week"]
```

A **module** here is the boxed electronic unit that holds the chip and gets bolted into the car.

This is **lead times stacked across tiers**: when each step needs the output of the step before, their times add. Here the total is $10+14+5+1+2+1 = 33$ weeks.

The real figures were long too. Lead times for these chips rose from 12–16 weeks to more than 26. [ey](https://www.ey.com/en_ao/automotive-transportation/how-suppliers-can-build-a-robust-supply-chain-to-overcome-future-shortages)

#### Abstract: the invariant rule

Read every shortage as four links.

| Link | Question to ask | Auto chips, 2020–2022 |
| --- | --- | --- |
| **Trigger** | What broke the match between supply and need? | Cancellations, then a demand rebound |
| **Delay** | How long until a new order becomes a usable part? | Queue plus stacked production times |
| **Buffer** | How long can we run on what we hold? | Usually thin |
| **Recovery** | Can supply exceed need, and by how much? | Little spare capacity |

If nothing is already on the way and there is no other source:

$$
\text{idle weeks} = \max(0,\; W + t_1 + t_2 + \dots + t_n - B)
$$

- $W$ is the weeks waiting for a production slot.
- $t_1 \dots t_n$ are the step times that happen one after another.
- $B$ is the buffer, in weeks of cover (days of cover divided by 7).
- $\max(0, \ldots)$ means a negative result counts as zero, because spare stock cannot create negative downtime.

---

### First-Principles Mechanism & Misconceptions

#### Worked example: Meridian Motors

Meridian is a made-up carmaker. It builds 1,000 cars a week, and each needs one $2 microcontroller. Each car sold brings in $6,000 more than its variable cost, money that goes toward fixed costs and profit. At the moment it reorders, it holds 6 weeks of chips. The step times are those in the diagram.

**Step 1. Find the delay.** $10+23 = 33$ weeks.  
*Why:* the 10 weeks of waiting and the 23 weeks of work and shipping happen in sequence.

**Step 2. Subtract the buffer.** $33 - 6 = 27$ idle weeks.  
*Why:* stock covers only the first 6 weeks of the wait.

**Step 3. Count the lost output.** $27 \times 1{,}000 = 27{,}000$ cars.  
*Why:* a car missing one required part cannot be finished and sold as designed.

**Step 4. Price the loss.** $27{,}000 \times \$6{,}000 = \$162$ million.  
*Why:* fixed costs continue while the money to cover them stops arriving. This assumes those sales are never made up later.

**Step 5. Compare with the part.** The missing chips are worth $27{,}000 \times \$2 = \$54{,}000$.  
*Why it matters:* the loss is 3,000 times the value of the missing parts.

#### Restored flow is not recovery

Suppose chips start arriving again, but only 600 a week for 20 weeks. The shortfall grows by $400 \times 20 = 8{,}000$ cars.

Even a return to 1,000 a week only stops the gap from growing. To shrink it, supply must **exceed** normal need. At 1,100 a week, and if Meridian can also build the extra cars:

$$
\text{weeks to clear} = \frac{\text{backlog}}{\text{supply} - \text{need}} = \frac{8{,}000}{1{,}100 - 1{,}000} = 80
$$

You saw the same shape at Suez: reopening the canal did not instantly clear the queue.

#### Why the real shortage lasted

- **Production is slow.** Even for established products, chip production lead times can exceed four months, and switching manufacturers takes a year or more. [mckinsey](https://www.mckinsey.com/industries/automotive-and-assembly/our-insights/coping-with-the-auto-semiconductor-shortage-strategies-for-success)
- **New shocks hit a stretched system.** A Texas ice storm, a major fire at a Japanese plant, and a drought in Taiwan disrupted chip production in 2021. COVID outbreaks also closed plants in Asia. [NBC News](https://www.nbcnews.com/business/autos/chip-shortage-could-cost-automakers-110-billion-n1267342)
- **Buyers may have over-ordered.** [Inference] Firms fearing shortage probably ordered more than they needed, lengthening queues. Analysts warned of this risk early on. [autotechinsight.spglobal.com](https://autotechinsight.spglobal.com/news/5258648/semiconductor-supply-constraints-expected-to-resolve-by-second-half-of-fiscal-year-2021)

As of September 2021, the consulting firm AlixPartners forecast that 7.7 million vehicles of production would be lost that year. [alixpartners](https://www.alixpartners.com/media-center/press-releases/press-release-shortages-related-to-semiconductors-to-cost-the-auto-industry-210-billion-in-revenues-this-year-says-new-alixpartners-forecast/?view=amp)

#### Misconception 1: "Restart the orders and supply restarts within weeks"

> [!question] Predict  
> Meridian offers to pay double and marks its order "urgent." Does the 33-week delay shrink to 3 weeks?

> [!check]- Answer & Why  
> **Refute:** No. Paying more might move Meridian forward in the queue, reducing the 10-week wait. It does little to the 14 weeks a wafer spends being made.
>
> **Repair:** Split the delay into *waiting for a slot* (sometimes negotiable) and *doing the work* (much harder to compress). An order starts the clock; it does not deliver the part.

#### Misconception 2: "A $2 part cannot stop an expensive product"

> [!question] Predict  
> A buyer switches to a supplier that saves 10 cents per chip but raises the yearly chance of one idle week by 1 in 100. Is this a saving for Meridian?

> [!check]- Answer & Why  
> **Refute:** No. The price saving is $1{,}000 \times 52 \times \$0.10 = \$5{,}200$ a year. The added expected loss is $\frac{1}{100} \times \$6{,}000{,}000 = \$60{,}000$ a year.
>
> **Repair:** A part's importance depends on **what stops without it** and **how fast it can be replaced**, not on its price. The lowest price per part need not give the lowest total cost of ownership, meaning everything the choice costs you, including disruption.

For one chip, a buffer is cheap. Meridian's extra 27 weeks is $54,000 of stock. At a 10\% yearly opportunity cost, the tied-up money costs $5,400 a year, though holding stock has other costs too.

But a car can contain as many as 1,400 chips. A firm has to know which ones are critical and slow to replace. [Yahoo News](https://news.yahoo.com/chip-shortage-could-cost-automakers-130343671.html)

#### Limited sub-tier visibility

**Limited sub-tier visibility** means a firm knows its direct suppliers but not reliably who supplies *them*. Most carmakers generally lacked insight into their suppliers' suppliers. [jalopnik](https://jalopnik.com/toyota-prepared-for-the-chip-shortage-years-ago-why-di-1846641653)

```mermaid
flowchart LR
    subgraph H["Often hidden from the carmaker"]
        F["Foundry F<br/>tier 3"]
        X["Chip firm X<br/>tier 2"]
        Y["Chip firm Y<br/>tier 2"]
    end
    F --> X
    F --> Y
    X --> A["Module maker A<br/>tier 1"]
    Y --> B["Module maker B<br/>tier 1"]
    A --> C["Carmaker"]
    B --> C
```

The carmaker sees two suppliers, A and B, and feels protected. Both depend on foundry F. Buying from two suppliers (**dual sourcing**) does not help if both fail for the same upstream reason.

#### Boundary conditions

The simple idle-weeks rule overstates the stoppage when:

- orders are already in the pipeline,
- someone upstream holds partly finished stock,
- another approved part can be substituted, or
- supply is rationed, so the line slows instead of stopping.

It understates the stoppage if new shocks lengthen the delay. When a product needs several different parts at once, the slowest one sets the restart date.

---

### Contrasting Cases

| Case | Trigger | Delay | Buffer and response | Recovery pattern |
| --- | --- | --- | --- | --- |
| **Auto chips** | Cancellations and demand swing | Long: queue plus stacked steps | Usually thin | Slow, with rationing |
| **Toyota** | Same shortage | Same kind of chips | Much larger chip stock | Hit later, not immune |
| **Nokia vs. Ericsson** | Plant fire | Plant restart time | Speed of detection differed | Early mover secured other supply |
| **Non-example: stock screws** | Order cancelled, then renewed | Days | Sellers have stock on shelves | Quick restart |

**Toyota in detail.** After Japan's 2011 earthquake, it listed about 1,500 parts to stockpile or find alternatives for. It also asked chip partners to hold two to six months of supply. This helped early in 2021, but Toyota still announced deep production cuts later that year, as stocks thinned and COVID outbreaks hit suppliers. A buffer buys time. It does not create capacity. [Bloomberg](https://brp-prod-bcc.bloomberg.com/news/articles/2021-04-07/how-toyota-s-supply-chain-helped-it-weather-the-chip-shortage)[thedrive](https://www.thedrive.com/news/39697/toyota-unhurt-by-global-chip-shortage-after-learning-from-fukushima-nuclear-disaster)

**Why the screws are a non-example.** Orders were cancelled there too, but no scarce production slot was lost and finished stock exists. Cancellation alone does not cause a long shortage.

#### Faded example: your turn

> [!question] Complete the chain  
> A washing-machine maker builds 500 machines a week. Each sale brings in $120 above variable cost. It holds 8 weeks of a control chip. After reordering:
>
| Step | Weeks |
| --- | --- |
| Wait for foundry slot | 6 |
| Wafer production | 12 |
| Assembly and test | 4 |
| Shipping, all legs combined | 2 |
| Module building | 2 |
>
> 1. What is the total delay?
> 2. How many weeks is the line idle?
> 3. What money is lost if sales are not made up?
> 4. The chip firm has stored finished, uncut wafers. How many weeks' worth would prevent any stoppage, if assembly and test can start at once?

> [!check]- Answer & Why
>
> 1. $6+12+4+2+2 = 26$ weeks, because the steps run in sequence.
> 2. $26 - 8 = 18$ idle weeks.
> 3. $18 \times 500 \times \$120 = \$1{,}080{,}000$.
> 4. **18 weeks' worth.** Stored wafers skip the queue and wafer production, so their chips arrive after $4+2+2 = 8$ weeks, just as the plant's own stock runs out. They must then last until newly made wafers deliver at week 26. Where a buffer sits matters, not only how large it is.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> A colleague says, "Carmakers reordered in late 2020, so the shortage should have ended by early 2021." Explain why it did not. Use trigger, delay, buffer, and recovery.

> [!check]- Answer & Why
>
> - **Trigger:** cancellations, followed by a faster rebound than expected, after capacity had moved to other buyers.
> - **Delay:** a wait for capacity on top of production times stacked across tiers.
> - **Buffer:** most carmakers held too little to cover that delay.
> - **Recovery:** factories had little spare capacity, new shocks arrived, and clearing a gap needs supply *above* normal need.
>
> An answer that says only "chips take a long time" misses why the usual lead time no longer applied.

> [!question] 2. Discrimination  
> Which shortage is likely to last longer?
>
> - **P:** A port closure holds finished chips for 10 days.
> - **Q:** A foundry running full has given your production slot to another buyer.

> [!check]- Answer & Why  
> **Q, in most cases.** In P the goods already exist, so supply resumes when they move, plus time to clear the queue. In Q the goods have not been made: you must regain a slot and then wait through production. P could still hurt a firm with almost no buffer, but its source of delay is much shorter.

> [!question] 3. Novel transfer  
> A disease outbreak removes many egg-laying hens. A bakery holds 2 weeks of eggs. Replacement chicks have a 4-week wait at the hatchery, take 3 weeks to hatch, and need about 19 more weeks before laying.
>
> Trace the four links. Estimate the gap for this supply route, and name one reason the real stoppage could be smaller.

> [!check]- Answer & Why
>
> - **Trigger:** loss of production capacity (hens).
> - **Delay:** $4+3+19 = 26$ weeks, ignoring delivery time.
> - **Buffer:** 2 weeks.
> - **Recovery:** gradual as new flocks start laying. Closing the backlog, if buyers still want it, needs output above normal need.
>
> The gap on this route is $26-2 = 24$ weeks. The real stoppage could be smaller because unaffected farms may still supply some eggs, the bakery may change recipes, or young hens may already be growing. The calculation applies to the lost supply only when nothing replaces it.

> [!question] 4. Spot the flaw  
> After the chip shortage, a manager proposes: "Move module building to our home country. We already have two module suppliers, so we will be safe." What is wrong?

> [!check]- Answer & Why  
> Moving production home (**reshoring**) relocates only the step that is moved. If both module suppliers still depend on one foundry, the shared chokepoint remains. A new home site could also carry its own local risks. First trace each critical part upstream, then decide whether to add stock, qualify (test and approve) another source, or reserve capacity.

> [!question] 5. Spiral link  
> What would a Nokia-style response have looked like for a carmaker in mid-2020, and why would timing matter?

> [!check]- Answer & Why  
> Watch for warning signs such as rising lead times, ask suppliers where each critical chip is made, and secure capacity early with firm orders. Timing matters because the queue and the production steps cannot be recovered afterward. Early action carries a cost: a firm order may leave you with unwanted chips if demand stays low.

---

### Retention Anchors

**Primitives**

- **Stacked lead time:** times for steps done in sequence add up.
- **Capacity reallocation:** a cancelled slot can go to someone else.
- **Sub-tier visibility:** knowing who supplies your suppliers.

**Causal edges**

- Cancel → slot reassigned → reorder waits in a queue.
- Queue + stacked steps longer than buffer → line stops or slows.
- Supply equals need → the backlog stops growing but does not shrink.
- Shared upstream source → two direct suppliers can fail together.

**Refuted**

- "Reordering restarts supply quickly." The order only starts the clock.
- "Cheap parts have small consequences." Consequences depend on what stops and how quickly you can replace the part.
- "Two suppliers means two independent routes." Only if their upstream dependencies differ.

**One line to carry forward:** *Trigger, delay, buffer, recovery: find how long the gap is, then what it takes to close it.*

## Chapter 1 Synthesis: When the Chain Breaks: Canals, Chip Plants, and Idle Lines

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Canal blockage"] --> Q["Queue at the chokepoint"]
    Q --> B["Reopening: bunched arrivals"]
    B --> SC{"Enough spare capacity?"}
    SC -->|"Little or none"| BL["Backlog lingers or a new queue forms"]
    SC -->|"Plenty"| CL["Backlog clears quickly"]

    A --> R["Reroute the long way"]
    R --> RT["Longer round trip"]
    RT --> SH["More ships needed, or fewer departures"]
    SH --> FR["Pressure on freight rates and other lanes"]

    F["Fire at a sole or shared supplier"] --> RL["Recovery time plus stacked lead time"]
    C["Cancelled chip order"] --> CR["Slot reassigned, reorder joins a queue"]
    CR --> RL

    Q --> W["Longer wait for parts"]
    BL --> W
    RT --> W
    SH --> W
    RL --> W

    V["Sub-tier visibility"] --> D["Shorter detection lag"]
    D --> E["Earlier response, more alternatives"]
    E -->|"can shorten"| W

    W --> X{"Wait longer than days of cover?"}
    X -->|"Yes"| STOP["Line slows or stops"]
    X -->|"No"| OK["Buffer absorbs the shock"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask... | Use B when you ask... | Failure mode if mixed up |
| --- | --- | --- | --- |
| **A: Lead time** vs **B: Days of cover** | "How long until new goods are ready to use?" | "How long can we keep going on current stock?" | Reordering only when stock is nearly gone |
| **A: Detection lag** vs **B: Response lag** | "How long until we knew it was serious?" | "Once we knew, how long until parts arrived?" | Buying better alerts when the real delay is production |
| **A: Chokepoint** vs **B: Single sourcing** | "Do many flows share one narrow point?" | "Does one part come from one supplier?" | Adding suppliers who all use the same route or upstream plant |
| **A: Backlog stops growing** vs **B: Backlog shrinks** | Capacity equals new demand | Capacity exceeds new demand | Declaring recovery while the queue is unchanged |
| **A: More ships** vs **B: Fewer departures** | A longer loop, and extra ships are available to keep the schedule | A longer loop with the same fleet | Assuming a detour only adds transit time |
| **A: Downstream disruption** vs **B: Freight-rate spillover** | "Who is waiting for the delayed cargo?" | "Who pays more because ships and cargo shifted?" | Thinking an unaffected lane is fully insulated |

### Interleaved Practice Set

> [!question] 1. Wait or go around?  
> A factory uses 200 motors a day and has 3,600 in stock. Its next shipment is due in 12 days, and nothing else is coming. A canal on the route closes. Waiting is estimated to add 9 days (closure plus queue). Diverting now adds 10 days. Which is better, and does either keep the line running?

> [!check]- Answer & Why
>
> - Days of cover: 3,600 ÷ 200 = **18 days**.
> - Wait: arrival on day 21, leaving a **3-day gap** (600 motors).
> - Divert: arrival on day 22, leaving a **4-day gap** (800 motors).
>
> Waiting is slightly better **on this estimate**, but neither keeps the line running at full rate. The factory should look for at least 600 motors elsewhere or slow production early. If the closure and queue could add more than 10 days, diverting becomes the better choice.

> [!question] 2. The missing ships  
> A weekly service has a 70-day round trip. A detour raises it to 91 days, and the operator has only 11 ships of similar size. What happens to the schedule? Why might a shipper on a different lane care?

> [!check]- Answer & Why
>
> - Before: 70 ÷ 7 = **10 ships**.
> - Needed now: 91 ÷ 7 = **13 ships**.
> - With 11 ships: 91 ÷ 11 ≈ **one sailing every 8.3 days**, or about 15% less space per week at the same speed.
>
> Importers may face longer waits and need more cover. If the operator pulls ships from another lane, or cargo switches routes, that other lane can face upward price pressure. The model gives the direction, not the exact rate.

> [!question] 3. Two suppliers, one fire  
> A carmaker buys a controller from two suppliers. Both rely on the same chip plant, which burns. The carmaker has 30 days of cover and learns the fire is serious on day 10. A replacement route needs 14 days in a queue, 40 days of chip production, 10 days of assembly and testing, and 6 days of shipping, all in sequence. How long is the gap? What if detection had taken only 1 day?

> [!check]- Answer & Why
>
> - Response lag: 14 + 40 + 10 + 6 = **70 days**.
> - Replacement arrives on day 10 + 70 = **day 80**, so the gap is **50 days**.
> - With 1-day detection, it arrives on day 71, so the gap is **41 days** (assuming the same queue).
>
> Earlier detection helps, but it cannot remove the stacked production time. The two direct suppliers were not independent because they shared an upstream source.

> [!question] 4. Same math, different queue  
> After a reopening, a port has 60 ships waiting. It can handle 25 a day while 20 new ships arrive daily. Separately, a chip maker has a 60,000-chip backlog, makes 100,000 a week, and receives 100,000 in new orders a week. When does each backlog clear?

> [!check]- Answer & Why
>
> - Port: spare capacity is 25 − 20 = 5 ships a day, so 60 ÷ 5 = **12 days**.
> - Chip maker: spare capacity is zero, so the backlog **never clears** under these conditions.
>
> To clear it in 12 weeks, the chip maker would need 5,000 chips a week of spare capacity, through more output or fewer new orders. Total capacity alone does not tell you the recovery time.

### Novel Transfer Challenge

> [!question] The hospital's saline  
> A hospital uses 400 bags of saline a day and has 4,800 bags. It buys from two distributors. On day 0, a flood shuts the one factory that fills bags for both. The hospital learns this is serious on day 4 and immediately does three things:
>
> - Cuts use to 300 bags a day.
> - Orders from an overseas maker **by air**: 7 days in a queue, 10 days of production, 3 days of transport. This supplies only 150 bags a day.
> - Orders from the same maker **by sea**: 7 days in a queue, 10 days of production, 30 days of transport. This restores the full 300 bags a day.
>
> Assume nothing else is in transit.
>
> 1. When does the stock run out?
> 2. How many bags is the hospital short before the sea supply arrives?
> 3. A canal blockage then forces the sea cargo onto a detour that adds 12 days. What changes?

> [!check]- Answer & Why  
> **1. Stock runs out around day 15.**  
> By day 4 it has used 1,600 bags, leaving 3,200. At 300 a day, that lasts about 10.7 more days.
>
> **2. It is short 6,850 bags.**
>
> - Air supply starts on day 4 + 20 = **day 24**.
> - Sea supply starts on day 4 + 47 = **day 51**.
> - Days 4 to 24: need 6,000, have 3,200, so short **2,800**.
> - Days 24 to 51: short 150 a day for 27 days, or **4,050**.
>
> **3. The shortfall grows by 1,800 bags, to 8,650.**  
> Sea supply moves to day 63, adding 12 days × 150 bags. The hospital should seek more air volume, another independent source, or further safe conservation. Air space may also become tighter or costlier as cargo switches from sea.
>
> **Why it matters:** the hospital had two distributors but one shared source. Air bought time without closing the whole gap. Follow the same chain each time: **trigger, delay, buffer, recovery**.


# Who Eats the Loss? Incoterms Risk Disputes

## Three Handoffs, Not One

## Three Handoffs, Not One

### Advance Organizer

A typhoon floods a port in Taiwan, and a container of pumps bound for a German chip factory is ruined. The seller says, "Your loss." The buyer says, "You still own them."

This chapter asks **who eats the loss**. This unit separates three things that people often merge: who **pays** to move the goods, who **bears the risk** of damage, and who **owns** them.

Two quick refreshers:

- **Boxes and Movers:** a *carrier* moves the goods, a *freight forwarder* arranges the movement, and one TEU is one twenty-foot container.
- **Crossing the Border:** goods must clear customs when they leave one country and again when they enter another, and import duty may be charged on entry.

> [!question] Entry Prediction  
> A seller in Hsinchu, Taiwan, sells pumps to a buyer in Stuttgart, Germany. Their contract says:
>
> - The seller pays for transport as far as Hamburg port.
> - Risk passes to the buyer once the container is set down in the yard at Kaohsiung port, in Taiwan.
> - The seller owns the pumps until the buyer has paid in full.
>
> The unpaid-for pumps are flooded in the Kaohsiung yard. **Who bears the loss?** Name the fact you relied on.

> [!check]- Answer & Why  
> **The buyer.** The container had already reached the point where risk passes. The seller still owns the pumps and is paying for the voyage, but neither fact answers the damage question. If you chose "seller," note which of those two facts pulled you there.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one sale, one route

The goods are one TEU of vacuum pumps for a chip factory, sold for $200,000. A *terminal yard* is the fenced area at a port where containers wait to be loaded.

The route is: **seller dock → truck → Kaohsiung terminal yard → ship deck → Hamburg port → truck → buyer door**.

The contract contains these lines:

- **Delivery:** "Rule K, Hamburg port, Incoterms 2020"
- **Ownership:** passes to the buyer when the price is paid in full
- **Payment:** due 60 days after the invoice date

**Incoterms** are standard trade rules published by the International Chamber of Commerce (ICC). Each real rule has a three-letter code. **"Rule K" is an invented stand-in** so that you can learn how to read a rule before learning the codes. The firms and prices are invented too.

Here is what Rule K says in this example:

- Risk passes when the container is set down in the Kaohsiung yard.
- The seller pays transport up to Hamburg port, and the buyer pays from there.
- The seller clears the goods for export, and the buyer clears them for import and pays the duty.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![A route runs from a seller's dock by truck to a terminal yard, then by ship to an arrival port and on to the buyer's door. A risk flag stands in the origin terminal yard, a cost flag stands at the arrival port, and a title flag is attached to a separate sales contract.](Attachments/ch02_it01_v1.webp)
*Rule K example: risk shifts in the origin yard, transport cost shifts at the arrival port, and ownership follows the sales contract.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

In the picture, look at the gap between **Risk shifts here** and **Costs shift here**. For the whole sea voyage, the seller is paying for transport while the buyer carries the risk.

#### Representational: read one column at a time

| Stretch of the route | Pays for transport | Bears accidental damage | Owns (if still unpaid) |
| --- | --- | --- | --- |
| Seller dock to being set down in Kaohsiung yard | Seller | Seller | Seller |
| Kaohsiung yard, then the sea voyage, to Hamburg port | Seller | **Buyer** | Seller |
| Hamburg port to buyer door | **Buyer** | Buyer | Seller |

The ownership column changes when the buyer pays. That could happen while the ship is still at sea, or weeks after the pumps reach Stuttgart.

#### Abstract: the invariant rule

Four ideas do all the work:

1. **Incoterms rule with a named place:** a rule code plus an exact location (and the edition), written into the sales contract. The rule tells you what that place means. Do not assume that both cost and risk shift there.
2. **Cost-transfer point:** where paying for the movement of the goods switches from seller to buyer.
3. **Risk-transfer point:** where bearing accidental loss or damage switches from seller to buyer.
4. **Title** (legal ownership) **is a separate contract question:** the sales contract and the law that governs it decide it. Incoterms do not.

> **Read each handoff from its own source. Knowing one does not tell you the others.**

### Worked Example: the flooded yard

The typhoon floods the Kaohsiung yard after the pumps have been set down there. The buyer has not paid. The seller packed the pumps properly and met its other duties.

| Step | Reasoning | Why this step matters |
| --- | --- | --- |
| 1. Locate the damage | Kaohsiung yard, after set-down | Risk depends on where the goods were in the route when harmed. |
| 2. Read the delivery line | Rule K, Hamburg port | The rule tells you where the flags go. |
| 3. Mark the risk point | Set-down in the Kaohsiung yard | "Hamburg port" appears in the contract, but under Rule K it is not the risk point. |
| 4. Compare | The damage came after the risk point | **The buyer bears the loss and still owes $200,000.** |
| 5. Mark the cost point separately | Hamburg port | The seller's payment for the voyage does not move the risk back. |
| 6. Check title separately | Unpaid, so the seller owns | This is true, but it does not change step 4. |

> [!question] Faded Example  
> Same contract. The pumps arrive safely in Hamburg, and are then crushed in a road accident on the way to Stuttgart. The buyer still has not paid.
>
> 1. Damage location: the Hamburg to Stuttgart truck.
> 2. Risk-transfer point: set-down in the Kaohsiung yard.
> 3. Who bears the loss, and why?
> 4. Who is paying for this truck leg?
> 5. Who owns the pumps?

> [!check]- Answer & Why  
> 3. **The buyer**, because the accident happened after the risk-transfer point.  
> 4. **The buyer**, because this leg is beyond the cost-transfer point at Hamburg port.  
> 5. **The seller**, because the ownership clause waits for full payment.
>
> Cost and risk both sit with the buyer here, while ownership does not. Matching answers in two columns do not force the third to match.

### First-Principles Mechanism & Misconceptions

#### Why keep the three apart?

Each one solves a different problem.

- **Cost** settles who receives and pays the transport bills. A seller may agree to arrange and pay for a long journey and include it in the price.
- **Risk** settles accidents in advance. A clear physical point, backed by a record such as the yard's receipt, means the parties need not negotiate after the damage.
- **Title** can protect payment. A seller may want to remain owner until paid, even though the goods are already travelling to the buyer and the buyer has agreed to carry the accident risk.

The exact place matters because a container can sit in a yard for days before it is loaded. "Risk passes in the yard" and "risk passes later" can give opposite answers for the same flood.

```mermaid
flowchart TD
    A["Goods damaged at a known place"] --> B{"Caused by the seller's own failure, such as bad packing?"}
    B -- Yes --> C["Seller is responsible, even if damage appears later"]
    B -- No --> D{"Had goods passed the risk-transfer point?"}
    D -- No --> E["Seller bears the loss"]
    D -- Yes --> F["Buyer bears the loss and still owes the price"]
    G["Sales contract and governing law"] --> H["Who holds title: answered separately"]
```

#### Boundary conditions

- **Risk transfer is about accidents.** It does not excuse a seller who packed badly or shipped defective pumps.
- **The rule must be agreed.** Without one, the governing law (the national or international law that applies to the contract) fills the gap. In business sales under England's Sale of Goods Act, for example, the default is that risk travels with ownership unless the parties agree otherwise. That is one reason the two get confused.
- **The cost point does not settle every charge.** Customs tasks and duty have their own allocation within the rule.

#### Misconception 1: "The owner automatically bears the risk"

> [!question] Predict, then test  
> The pumps are lost from the ship deck in a storm. The seller still owns them. Under Rule K, can the buyer refuse to pay because "they were never mine"?

> [!check]- Answer & Why  
> **Refute:** No. The loss happened after the risk-transfer point, so the buyer bears it and still owes the price, despite not yet owning the pumps.
>
> **Repair:** Ask "Where was the damage compared with the risk-transfer point?" Ownership is not the test under this agreed rule.

#### Misconception 2: "Incoterms transfer ownership and set payment terms"

> [!question] Predict, then test  
> Two sales both say "Rule K, Hamburg port, Incoterms 2020." One requires payment in advance, with ownership passing on payment. The other allows 60 days to pay, with ownership passing on payment. Must the two buyers become owners at the same moment?

> [!check]- Answer & Why  
> **Refute:** No. The delivery line is identical, but the payment and ownership clauses can produce different owners on the same day of the voyage.
>
> **Repair:** An Incoterms rule allocates delivery duties, costs, and risk. Look elsewhere in the contract for price, payment timing, ownership, and what happens if someone breaks the deal.

### Contrasting Cases

Apply **the same Kaohsiung yard flood** to three contracts. In each, the flood is not the seller's fault. "Rule M" is a second invented stand-in, under which both cost and risk shift at the buyer's door.

|  | Case A | Case B | Non-example |
| --- | --- | --- | --- |
| Delivery line | Rule K, Hamburg port | Rule M, buyer's door in Stuttgart | None |
| Ownership and payment | Owner changes on payment; not yet paid | Paid in advance; buyer already owns | "Buyer owns once paid" |
| Cost-transfer point | Hamburg port | Buyer's door | Not given |
| Risk-transfer point | Kaohsiung yard | Buyer's door | Not given |
| Flood loss | **Buyer**, though seller owns | **Seller**, though buyer owns | Cannot be decided from these facts |

Cases A and B reverse both the owner and the risk bearer. The non-example has an ownership clause but no delivery rule. You would need the rest of the contract and the governing law to place the risk.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain how a buyer can bear the loss of goods it does not own. What determines each of the two facts?

> [!check]- Answer & Why  
> The agreed Incoterms rule, read with its named place, sets the risk-transfer point. The sales contract and governing law set title. They are separate decisions, so goods can pass the risk point while the seller is still the owner.

> [!question] 2. Discrimination  
> Which of these can the Incoterms rule answer?  
> (a) Who pays for the sea voyage?  
> (b) Who bears accidental water damage in the yard?  
> (c) Who is the legal owner during the voyage?  
> (d) When is payment due?

> [!check]- Answer & Why  
> **(a) and (b).** They concern the allocation of cost and risk. **(c) and (d)** need the other contract clauses and, for ownership, the governing law.

> [!question] 3. Novel transfer  
> A seller in Penang, Malaysia, sells chip-testing machines to a buyer in Mexico under "Rule J, Manzanillo port, Incoterms 2020" (another invented rule). Under it, risk passes on set-down in the Penang terminal yard, and the seller pays transport to Manzanillo. The buyer paid in advance, and the contract made it owner on payment.
>
> Decide who bears each loss, assuming sound packing unless stated:  
> (a) The truck crashes before reaching the Penang yard.  
> (b) The container goes overboard in mid-Pacific.  
> (c) Water enters because the seller failed to seal the machine's packing, and this is discovered in Mexico.

> [!check]- Answer & Why  
> (a) **The seller.** The goods had not reached the risk-transfer point, even though the buyer already owned them.
>
> (b) **The buyer.** The goods had passed the risk point. The seller paying for the voyage does not change that.
>
> (c) **The seller.** The damage comes from the seller's own failure. Discovering it after the risk point does not shift responsibility.

> [!question] 4. Spiral link: Crossing the Border  
> In the original Rule K sale, the pumps reach Hamburg unpaid. A colleague says, "The seller still owns them, so the seller must pay the German import duty." Is that sound?

> [!check]- Answer & Why  
> **No.** Rule K, as defined here, gives import clearance and duty to the buyer. Ownership does not decide that split between the two firms. Separately, customs law determines whom the authorities can hold liable, and a private contract does not by itself rewrite that law.

### Retention Anchors

**Primitives**

- **Rule + named place + edition:** the delivery line to read.
- **Cost-transfer point:** where the transport bill switches.
- **Risk-transfer point:** where accidental loss switches.
- **Title:** ownership, decided by the contract and governing law.

**Causal edges**

- Damage before the risk point → seller bears it.
- Accidental damage after the risk point → buyer bears it and still owes the price.
- Damage caused by the seller's failure → seller remains responsible.
- Meeting an ownership condition, such as full payment → title passes.

**Refuted**

- ~~The owner always bears the risk.~~
- ~~Whoever pays for transport bears the risk during it.~~
- ~~Incoterms transfer ownership or set payment terms.~~

## The Container Trap: FOB vs. FCA

## The Container Trap: FOB vs. FCA

### Advance Organizer

**Where this sits.** In **Three Handoffs, Not One**, you separated three questions: where *cost* passes, where *risk* passes, and who holds *title* (ownership), which the contract settles separately.

**The problem now.** A container is wrecked somewhere between a factory and a ship. The seller says "that was yours," and the buyer says "you never delivered it." This unit settles that argument for two Incoterms rules (standard trade shorthand, here the 2020 edition):

- **FOB**, "Free On Board"
- **FCA**, "Free Carrier"

Two terms before the case:

- **Risk passes** means that from this moment, accidental damage is the buyer's problem. The buyer must still pay the price, even for wrecked goods.
- A **container terminal** is the fenced port yard where containers wait, often for days, before cranes load them onto a ship.

> [!question] Entry Prediction  
> A chip packager in Penang sells a container of car microcontrollers to a buyer in Hamburg. The seller trucks it to the Penang terminal. Three days before loading, a yard vehicle crushes it.
>
> 1. Under **FOB Penang**, who bears the loss?
> 2. Under **FCA Penang container terminal**, is the answer the same?
>
> Commit to both answers and one reason before opening.

> [!check]- Answer & Why
>
> 1. **The seller.** The goods were not yet on board, so risk had not passed.
> 2. **No, the buyer bears it.** The seller had already handed the goods over at the named terminal to the side the buyer chose.
>
> The accident is identical. The contract places the finish line of the seller's delivery at two different points.

---

### Concrete-to-Abstract Model

#### The case

This is an illustrative case. The chips are worth $400,000. After the crush, 25% are still usable.

$$
\text{Loss} = \$400{,}000 - (0.25 \times \$400{,}000) = \$300{,}000
$$

The buyer booked the ocean voyage. The seller drove the container to the terminal, where it was received for the buyer's **carrier** (the company that will transport it). From then on, the seller no longer controlled how it was stacked or moved.

The picture below shows the stretch where the two rules disagree.

<!-- tapestry-visual:start id=ch02.it02.v1 -->
![Container port side view with a truck at the terminal, a crushed container in the yard, a crane and a ship. One marker at the truck shows where FCA passes risk, and one on the ship deck shows where FOB passes risk.](Attachments/ch02_it02_v1.jpg)
*Between terminal handover and on board, FCA puts the risk on the buyer while FOB leaves it on the seller.*
<!-- tapestry-visual:end id=ch02.it02.v1 -->

#### The structure

```mermaid
flowchart LR
    A["Factory"] --> B["Seller's truck on road"]
    B --> C["At named terminal, ready to unload"]
    C --> D["Waiting in yard: CRUSH"]
    D --> E["Crane lift"]
    E --> F["On board ship"]
    X["FCA terminal: risk passes here"] -.-> C
    Y["FOB: risk passes here"] -.-> F
```

#### The two rules

| Question | FOB | FCA |
| --- | --- | --- |
| When does risk pass? | When goods are **on board** the buyer's chosen ship | When goods are **handed over** to the buyer's carrier or other chosen receiver |
| Named place | A port of shipment | The seller's premises or another place, such as a terminal |
| Who arranges the main voyage? | Buyer | Buyer |
| Which transport? | **Sea and inland waterway only** | **Any mode**: truck, rail, air, sea, or a mix |

Under FCA, the named place decides what "handed over" means:

- **At the seller's premises:** delivery happens once the goods are **loaded onto the buyer's vehicle**.
- **Anywhere else:** delivery happens when the goods arrive **on the seller's vehicle, ready to be unloaded**, and are made available to the buyer's carrier or chosen receiver.

Under both rules, the cost-transfer point follows the same delivery event. Title does not.

#### The invariant

> **Find the delivery event named by the rule and place. Damage before it falls on the seller. Damage after it falls on the buyer.**

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the crane drop

**Contract:** FOB Kaohsiung, Incoterms 2020. A container of power chips worth $240,000 is dropped by the crane onto the quay (the dockside) before it reaches the ship. One third of the value is recovered.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Read rule and place | FOB, port of Kaohsiung | The rule sets the type of delivery event, and the place says where |
| 2. Name the delivery event | Goods placed on board | This is the only point where FOB moves risk |
| 3. Locate the accident | During the lift, **before** on board | Being near the ship, or hanging from the crane, is not on board |
| 4. Assign and calculate | Seller bears $\$240{,}000 - \$80{,}000 = \$160{,}000$ | Delivery had not happened |

**Consequence:** the seller has not yet delivered. It cannot demand the price as though it had, and it must deal with the damaged goods and its promise to supply.

> [!question] Faded Step: the highway rollover  
> **Contract:** FCA Tainan container terminal, Incoterms 2020. The seller's own truck overturns 20 km before the terminal. Goods worth $90,000 are a total loss.
>
> - Step 1 (given): FCA, named place is a terminal, not the seller's premises.
> - Step 2: The delivery event is ______.
> - Step 3: The accident happened ______ that event.
> - Step 4: ______ bears $______.
>
> Then change one thing: the contract says **FCA seller's factory**, and the *buyer's* truck overturns at the same spot. Who bears the loss?

> [!check]- Answer & Why
>
> - **Step 2:** arrival at the Tainan terminal, on the seller's truck, ready for unloading and available to the buyer's carrier.
> - **Step 3:** before.
> - **Step 4:** the **seller** bears **$90,000**. Leaving the factory did not count, because the contract put delivery at the terminal.
>
> **Changed contract:** the **buyer** bears it. Delivery was completed when the goods were loaded onto the buyer's truck at the factory, so the whole road journey came after it.

#### Repair 1: "FOB is the natural default for any export"

It is not, and containers show why.

- **Control and risk come apart.** The seller gives up the box at the terminal, but FOB leaves the seller carrying its risk until it is on board.
- **The dividing line is hard to prove.** A sealed container may not be opened until Hamburg. Showing whether the chips broke before or after loading can be very difficult.
- **The rule's own guidance says so.** The International Chamber of Commerce, which publishes Incoterms, points to FCA when containers are handed over at a terminal.

FOB still fits cargo the seller really does deliver onto the ship, such as grain poured into the hold.

Note the two separate tests. A container voyage passes the **transport test** for FOB (it goes by sea) but can fail the **handover test** (the seller lets go before loading).

A seller may want FOB because it needs a bill of lading showing the goods are on board. FCA 2020 lets the parties agree that the buyer will instruct its carrier to issue one to the seller. That document does not move the FCA risk point.

#### Repair 2: "Risk always passes when goods leave the seller's gate"

The gate has no special status. The contract's delivery event does.

| Contract | Truck crashes just outside the factory gate | Why |
| --- | --- | --- |
| FOB port | Seller's loss | Not on board |
| FCA named terminal, seller's truck | Seller's loss | Not yet at the terminal |
| FCA seller's premises, buyer's truck | Buyer's loss | Already loaded onto the buyer's vehicle |

The third row may *look* like a gate rule. The risk actually passed at loading, moments before the truck reached the gate.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using the words "because the rule says so," explain to a new buyer why one yard crush lands on the seller under FOB and on the buyer under FCA terminal.

> [!check]- Answer & Why  
> A strong answer has this chain: **each rule defines when the seller has finished delivering → risk moves at that moment → the crush happened in the yard.**
>
> Under FCA terminal, the seller finished when it handed the container to the buyer's side, so the yard wait is the buyer's risk. Under FOB, the seller finishes only when the goods are on board, so the yard wait is still the seller's risk, even though the seller no longer controls the box.
>
> If your answer relied on who owned the chips or whose employee caused the crush, revisit it. Neither one moves the risk point.

> [!question] 2. A rerouted sourcing plan  
> A sea chokepoint closes, so a buyer moves urgent sensors from ship to air freight. The purchase order still reads **FOB Singapore**. The sensors are damaged in the airport cargo warehouse. What is wrong, and what should the order have said?

> [!check]- Answer & Why  
> **What is wrong:** FOB is a sea and inland waterway rule. It moves risk when goods are on board a ship, and this shipment has no ship. The order gives no workable delivery point, which invites a dispute with an uncertain outcome.
>
> **Better wording:** **FCA [named Singapore air cargo terminal], Incoterms 2020**. Risk then passes at a real handover. For damage after that handover, the buyer bears the loss.
>
> When a disruption changes the transport mode, recheck the trade term along with the route and lead time.

> [!question] 3. The cheaper quote  
> A buyer will take 24 containers a year, each carrying $200,000 of chips. Supplier A quotes FOB. Supplier B quotes FCA terminal, $100 cheaper per container. Assume a yard or loading accident destroys 1 container in 1,000 over the long run, and everything else is equal.
>
> Which quote costs the buyer less on average? Does choosing A make the accident less likely?

> [!check]- Answer & Why  
> Under B, the buyer takes on the yard and loading risk:
>
> $$
> \text{Expected loss per container} = \frac{1}{1{,}000} \times \$200{,}000 = \$200
> $$
>
> B saves $100 but adds $200 of expected loss, so **B costs $100 more per container**, or $24 \times \$100 = \$2{,}400$ a year. The lowest quoted price is not the lowest total cost.
>
> **A does not make the accident less likely.** It only changes who pays. The buyer's production may still stop while replacement chips are made. Also, $200 is a long-run average: the buyer under B loses $0 on most containers and $200,000 on a bad one.
>
> "Everything else is equal" is a simplification made to isolate the risk effect.

---

### Retention Anchors

**Core primitives**

- **FOB:** risk passes when goods are **on board**. Sea and inland waterway only.
- **FCA:** risk passes on **handover to the buyer's carrier or chosen receiver** at the named place. Any mode.

**Causal edges**

- Rule + named place → delivery event → risk transfer
- Accident before delivery → seller's loss. Accident after delivery → buyer's loss.
- Container surrendered at a terminal + FOB → seller holds risk without control
- Changing the term → moves who bears the loss, not how often accidents happen

**Boundary conditions**

- These rules apply because the contract adopts them. Read any clause that changes them.
- Write the full form: **rule + exact place + "Incoterms 2020."** A phrase such as "FOB factory" may follow a different national usage or cause a dispute.
- The examples assume the buyer arranges its carrier and that carrier performs on time.
- Risk passing does not tell you who holds title.
- Who bears the loss between seller and buyer is separate from whether money can be recovered from whoever caused the damage.

**One-line recall:** *Ask where delivery happened, then ask whether the damage came before or after.*

## Paid Freight, Not Paid Risk: The C-Rules

## Paid Freight, Not Paid Risk: The C-Rules

### Advance Organizer

**Where you are:** Chapter 2, *Who Eats the Loss?* You already have two tools:

- **Three Handoffs, Not One:** who pays, who bears the risk of loss, and who owns the goods are separate questions.
- **The Container Trap:** under FOB, risk passes when goods are on board the ship. Under FCA, it passes when they are handed to the buyer's carrier.

**The new problem:** under four Incoterms rules, the *seller* pays to ship the goods to your destination, but *you* carry the risk for most of the journey.

| Rule | Plain meaning |
| --- | --- |
| **CFR** (Cost and Freight) | Seller pays sea freight |
| **CIF** (Cost, Insurance and Freight) | Seller pays sea freight and buys insurance |
| **CPT** (Carriage Paid To) | Seller pays transport by any mode |
| **CIP** (Carriage and Insurance Paid To) | Seller pays transport by any mode and buys insurance |

> [!question] Entry Prediction  
> A California electronics assembler buys $200,000 of chip substrates (the small boards that chips are mounted on) from a seller in Kaohsiung, Taiwan. The terms are **CIF Long Beach**. The seller pays freight and insurance. Mid-Pacific, a storm throws the container overboard.
>
> Commit to two answers: **(a)** Who holds the loss? **(b)** How much will the required insurance pay?

> [!check]- Answer & Why  
> **(a)** The buyer. Risk passed when the container was loaded on the ship in Kaohsiung.
>
> **(b)** Possibly nothing. The *minimum* insurance that CIF requires does not list being washed overboard as a covered event.
>
> If you said "the seller, because it paid to get the goods to Long Beach," you merged the freight bill with the risk of loss.

### Concrete-to-Abstract Model

#### The grounded case

Containers really do go overboard. In November 2020 the ship *ONE Apus*, sailing from China to Long Beach, lost over 1,800 containers during a Pacific storm. Our $200,000 contract is invented, but picture its box on a voyage like that one. [gcaptain](https://gcaptain.com/its-been-one-year-since-one-apus-epic-cargo-loss/)

The seller booked the ship and paid the bill all the way to Long Beach. Yet its **delivery** duty, meaning the point where it has handed over the goods as the rule requires, was completed back in Taiwan.

#### Two critical points

```mermaid
flowchart TB
  subgraph COST["Who pays the main transport"]
    direction LR
    A1["Origin"] -->|"Seller pays"| A2["COST POINT: named destination"]
  end
  subgraph RISK["Who bears loss or damage"]
    direction LR
    B1["Origin"] -->|"Seller's risk"| B2["RISK POINT: delivery at origin"]
    B2 -->|"Buyer's risk"| B3["Mid-ocean loss"]
    B3 -->|"Still buyer's risk"| B4["Destination"]
  end
```

**The invariant (true under all four rules): carriage is paid to the destination, but risk transfers at the origin.**

In "CIF Long Beach," **Long Beach is where the seller's freight payment reaches, not where risk changes hands.**

| Rules | Transport | Risk passes to buyer when goods are... |
| --- | --- | --- |
| CFR, CIF | Sea and inland waterway only | on board the ship at the origin port |
| CPT, CIP | Any mode, including containers | handed to the carrier the seller hired |

If several carriers are used under CPT or CIP and the contract names no other handover point, risk passes at the **first** carrier.

This repeats the container lesson. A container is usually handed over at a terminal or yard before loading, so CPT or CIP fits containers better than CFR or CIF. [pillsburylaw](https://www.pillsburylaw.com/images/content/1/5/157214/An-Inkling-of-Incoterms.pdf)

#### Insurance: who must buy it, and how much

An insurance **policy** is a contract that pays for certain losses. Its price is the **premium**.

| Rule | Must the seller insure for the buyer? | Default level |
| --- | --- | --- |
| CFR, CPT | **No** | None |
| CIF | Yes | Clauses (C): narrow |
| CIP | Yes | Clauses (A): broad |

"Clauses (A)" and "(C)" refer to the **Institute Cargo Clauses**, which are standard sets of insurance wording. Under Incoterms 2020, CIF and CIP sellers must insure for 110% of the contract price, in the contract's currency. The parties can agree a different level of cover. [pillsburylaw](https://www.pillsburylaw.com/images/content/1/5/157214/An-Inkling-of-Incoterms.pdf)

- **(C) pays only for listed events.** Examples are fire, explosion, the ship sinking, grounding or colliding, a truck overturning, and **jettison** (cargo deliberately thrown overboard to save the ship).
- **(A) pays for physical loss or damage from any cause unless the policy excludes it.** An **exclusion** is a stated event or cause the policy will not pay for.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the box in the Pacific

**Facts:** $200,000, CIF Long Beach, container washed overboard mid-ocean.

| Step | Finding | Why this step matters |
| --- | --- | --- |
| 1. Read rule and place | CIF; Long Beach is the cost point | Stops you treating the named port as the risk point |
| 2. Find the risk point | On board in Kaohsiung | CIF uses the same risk point as FOB |
| 3. Place the loss | After the risk point, so it is the buyer's | Timing decides who holds the loss |
| 4. Find the insurance duty | Seller buys at least (C), for $200,000 × 1.10 = $220,000 | The buyer may have a policy to claim on |
| 5. Match the event to the cover | Washing overboard is not listed in (C) | A large insured amount is useless if the event is not covered |

**Result:** on minimum wording, the buyer recovers $0 from this policy and still owes the seller the $200,000 price (or does not get it back if already paid). The exception would be if the seller's own act or failure caused the loss, such as bad packing.

**Change one fact:** make it **CIP Long Beach** with default (A) cover. Risk is still the buyer's. However, washing overboard is now covered unless an exclusion applies, with up to $220,000 insured. CIP would also suit the container better.

**Change the event instead:** keep CIF, but suppose the crew *jettisoned* the box to save the ship. Jettison is listed in (C), so the policy can respond.

#### Faded example: your turn

> [!question] Complete steps 2 to 4  
> A seller in Hsinchu, Taiwan, sells containerized power-chip parts on **CPT Hamburg**. The seller's hired truck overturns on the way to Kaohsiung port. The contract names no other handover point.
>
> 1. **Rule and place:** CPT; Hamburg is the cost point.
> 2. **Risk point:** ______
> 3. **Who holds the loss:** ______
> 4. **Required insurance:** ______

> [!check]- Answer & Why  
> 2. **Handover to the first carrier**, here the trucker in Hsinchu. CPT does not wait for the ship.  
> 3. **The buyer**, even though the goods never left Taiwan. The accident happened after handover.  
> 4. **None.** CPT puts no insurance duty on the seller. Unless the buyer arranged its own cover, no policy pays the buyer under this sale.
>
> **Contrast:** if the parties had wrongly written CIF, the goods would not yet be on board, so the risk would still be the seller's.

#### Misconception repair

**"The seller pays freight to my port, so the seller carries the risk until arrival."**  
False for CFR, CIF, CPT and CIP. Paying for transport is a **cost duty**. Delivering the goods is what moves the **risk**. The seller can book and pay for a voyage during which the goods travel at the buyer's risk. These rules also do not decide who owns the goods.

**"CIF comes with insurance, so I'm covered."**  
The default is narrow. Compared with (C), the middle level, Clauses (B), adds events including washing overboard and water entering the ship or container. Clauses (A) is broader still, and can cover theft. Even (A) is not "everything": [cargolinked](https://cargolinked.com/guides/institute-cargo-clauses-a-b-c)

- **Delay** is excluded. [libertyinsurance](https://libertyinsurance.in/Docx/2_IRDAN150CP0002V01201415_Marine%20Delay%20in%20Start%20Up.pdf)
- **War and strikes** are bought separately. [cargolinked](https://cargolinked.com/guides/institute-cargo-clauses-a-b-c)
- **Poor packing** and damage from the goods' own nature are excluded.

Always ask two questions: **What event happened?** Does **this actual policy** cover it?

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says, "We can't lose money on that cargo. The supplier is paying to ship it here." Explain in two or three sentences why this is wrong.

> [!check]- Answer & Why  
> Under a C-rule, the seller pays carriage to the destination but completes delivery at the origin. Risk passes there, so a later loss is the buyer's. The paid freight tells you who bought the transport, not who bears the loss.

> [!question] 2. A new disruption  
> You buy under **CIP Rotterdam** with Clauses (A). Fighting near a chokepoint forces the ship to reroute. Your parts arrive undamaged but three weeks late, and your production line stops. Does the required policy pay for the stoppage?

> [!check]- Answer & Why  
> **No.** The goods suffered no physical damage, and delay is excluded. "Broad" cover protects against far more causes of damage to cargo, but it does not protect your production schedule. Days of cover, or another source of supply, would address that exposure.

> [!question] 3. Compare two quotes  
> A supplier offers **CIF at $200,000** (C cover) or **CIP at $200,700** (A cover). Assume, for illustration only, that 1 in 200 shipments suffers a total loss that (A) pays and (C) does not. You would buy no extra insurance yourself. Count only the recovery of the $200,000 price. Which quote costs less on average?

> [!check]- Answer & Why  
> Expected uncovered loss under the CIF quote is $\$200{,}000 \div 200 = \$1{,}000$ per shipment.
>
> - CIF: $\$200{,}000 + \$1{,}000 = \$201{,}000$
> - CIP: $\$200{,}700$
>
> **CIP costs $300 less on average**, despite the higher quoted price. It also protects against a rare but severe $200,000 hit. A different loss frequency or premium could reverse the average result: the break-even frequency here is $700 ÷ $200,000, or 1 in about 286 shipments.

### Retention Anchors

**Core primitives**

- **CFR / CPT:** seller pays carriage; no insurance duty.
- **CIF / CIP:** seller pays carriage and buys insurance; the default is (C) for CIF and (A) for CIP.

**Causal edges**

- Delivery at origin → risk passes → a mid-ocean loss is the buyer's.
- Event is covered by the policy → a claim is possible. Event is not covered → the buyer absorbs the loss.

**Boundary conditions**

- CFR and CIF are for sea and inland waterway transport, with risk passing on board.
- CPT and CIP work for any mode, with risk passing on handover to the carrier.
- The named destination marks the cost point, not the risk point.
- Parties can agree different cover, so read the contract and the policy.

**One-line recall:** *Freight paid to there, risk passed back here, and the policy pays only for what it covers.*

## Insurance, Carrier Caps, and General Average

## Insurance, Carrier Caps, and General Average

### Advance Organizer

In **Paid Freight, Not Paid Risk**, you found the point where risk passes from seller to buyer. That tells you **who suffers the loss first**. This unit asks who pays that party back, and who can send them a bill.

| Money question after a casualty | Who is involved |
| --- | --- |
| Does the shipping company owe me? | **Carrier**, up to a legal ceiling |
| Does my policy pay me? | **Cargo insurer** |
| Do I owe others for saving the voyage? | **Everyone with property saved** |

A *casualty* is a serious accident to the ship, such as a fire or grounding. In **Six Days in the Suez**, the visible damage was delay. There was also a bill: the *Ever Given*'s owner declared *general average*, and cargo owners were asked for financial security even though their boxes were not damaged. You will see why below.

Rare events (**Chance as Counting**) are where insurance matters: you pay a small, known *premium* (the price of the policy) to avoid an occasional very large loss.

> [!question] Entry Prediction  
> Your firm has bought semiconductor test boards FOB, so it bears the risk once they are on board. The goods weigh 1,000 kg and are worth $200,000.
>
> 1. Fire destroys them. Roughly how much will the shipping line pay?
> 2. Instead, they arrive untouched, but the crew spent heavily to save the ship. Do you owe anything?

> [!check]- Answer & Why
>
> 1. **Often nothing, and even when the line is liable, only a few thousand dollars.** Its duty has legal defences and a ceiling that usually ignores what the goods are worth.
> 2. **Quite possibly yes.** The spending saved your property, so you can be required to pay a share of it.

### Chunked Structure & Dual Coding

#### 1. Carrier liability limits: a ceiling, not a promise

The *bill of lading* is evidence of your contract with the carrier. International rules written into law or into that contract **limit** what the carrier must pay.

The limits are often counted in **SDRs** (Special Drawing Rights), a unit the International Monetary Fund builds from a basket of major currencies. On 24 December 2026, one SDR was worth about US$1.33. This unit uses 1.33. [imf](https://www.imf.org/external/np/fin/data/rms_sdrv.aspx?mod=article_inline)

| Regime | Ceiling |
| --- | --- |
| Sea, Hague-Visby Rules | The greater of 666.67 SDR per package or unit, or 2 SDR per kg of gross weight lost or damaged [judiciary](https://www.judiciary.uk/wp-content/uploads/2017/03/kyokuyo-v-maersk-line-20170329.pdf) |
| Sea, US law (COGSA) | US$500 per package or customary freight unit |
| Air, Montreal Convention | 26 SDR per kg [icao](https://www.icao.int/news/international-air-travel-liability-limits-set-increase-enhancing-customer-compensation-0) |

Which regime applies depends on the route and the contract. Test a claim in this order:

1. **Is the carrier liable at all?** Under Hague-Visby, it can escape liability for a crew's error in navigating or managing the ship. It can also escape for fire, unless the carrier itself was at fault.
2. **What is the ceiling?** Apply the table.
3. **Pay the smaller** of the actual loss and the ceiling.

A shipper can raise the ceiling by declaring the value on the bill of lading before shipment, usually for a higher charge. In rare cases of intentional or knowingly reckless conduct, the ceiling is lost.

**Worked example.** The bill of lading lists 4 pallets of test boards, 1,000 kg, worth $200,000. Assume the carrier is liable and Hague-Visby applies.

| Step | Calculation | Why |
| --- | --- | --- |
| Package test | 4 × 666.67 = 2,666.68 SDR | Pallets listed on the bill count as packages |
| Weight test | 1,000 × 2 = 2,000 SDR | The rule requires both tests |
| Take the greater | 2,666.68 SDR × 1.33 = **$3,547** | The cargo owner gets the higher ceiling |
| Find the gap | $200,000 − $3,547 = **$196,453** | This is not recovered from the carrier |

If the bill had listed only "1 container", with no count of what was inside, the container would be the one package. The weight test would then win, at $2,660.

> [!question] Faded example  
> The carrier is liable under Hague-Visby. The bill lists 2 pallets, 5,000 kg, worth $90,000, all destroyed. Package test: 2 × 666.67 = 1,333.34 SDR. Finish the calculation.

> [!check]- Answer & Why  
> Weight test: 5,000 × 2 = **10,000 SDR**, which is greater. Ceiling: 10,000 × 1.33 = **$13,300**. The gap is $76,700. Heavy goods in few packages are usually capped by weight.

> [!warning] Misconception: "The shipping line reimburses the full value"  
> It may owe nothing, and when it does owe, the ceiling depends on packages or weight. In the worked example it covered under 2% of the loss.

#### 2. Cargo insurance and insurable interest

**Cargo insurance** is a separate contract on the goods themselves. It pays for covered loss up to the insured value, even when the carrier owes nothing. After paying, the insurer takes over your claim against the carrier (called *subrogation*), still subject to the carrier's ceiling.

To collect, you need an **insurable interest**: you must stand to lose money if the goods are harmed. Standard cargo clauses require that interest at the time of the loss. Paying the premium is not enough. [static.aviva.io](https://static.aviva.io/content/dam/document-library/broker/bcomm13256.pdf)

| Sale | Loss happens after goods are on board | Insurance position |
| --- | --- | --- |
| CIF or CIP | Buyer bears the risk and claims | Seller must buy it and passes the buyer the right to claim |
| FOB or FCA | Buyer bears the risk | Neither side is required by the rule to insure; the buyer should arrange it |

CIP applies here once the goods have passed to the carrier, which happens at or before loading.

Cover also differs in width. *Institute Cargo Clauses* are widely used standard policy wordings. **(A)** covers all risks except listed exclusions. **(C)** covers only a short list of major events, including fire. CIF requires at least (C); CIP requires (A). Delay by itself is normally not covered.

#### 3. General average: sharing the cost of saving the voyage

Here "average" is an old maritime word for **loss**. General average applies when:

- the ship and cargo face a **common danger**,
- someone **deliberately and reasonably** sacrifices property or spends money,
- in order to **save them all**.

Examples are throwing cargo overboard, flooding a hold to fight a fire, or paying for emergency towing. *Salvage*, the reward claimed by rescuers, may be handled within general average or demanded alongside it. The usual rulebook is the **York-Antwerp Rules**; your contract says which edition applies.

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![Ship cutaway with a burned container, a water-soaked container and a dry container, each labelled with how its loss is treated.](Attachments/ch02_it04_v1.jpg)
*One fire, three positions: flame damage stays with its owner, firefighting damage is shared, and saved cargo helps pay.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

The share is proportional to the value saved:

$$
\text{your contribution} = \text{your contributing value} \times \frac{\text{total general average}}{\text{total contributing value}}
$$

"Contributing value" covers the ship and cargo saved. It also includes the amount credited back for sacrificed property, so that its owner carries a share too. (Freight money still at risk can also count; the examples leave it out.)

**Worked example.** General average totals $30 million. Total contributing value is $200 million. Your untouched boards are worth $200,000.

1. Find the rate: 30 ÷ 200 = **15%**. Everyone shares at the same rate.
2. Apply it to your value: $200,000 × 0.15 = **$30,000**. Your lack of damage does not matter, because your goods were saved.
3. Get the goods released: the carrier can hold them until you give security. An insured owner signs a promise to pay and the insurer adds a guarantee. An uninsured owner normally pays a cash deposit.

A specialist called an *average adjuster* calculates the final shares, which can take years. Deposits can be large. After the 2018 *Maersk Honam* fire, cargo owners faced salvage security of 42.5% of cargo value plus a general average deposit of 11.5%. [gcaptain](https://gcaptain.com/shippers-with-cargo-on-maersk-honam-face-hefty-bill-to-get-it-released)

Both (A) and (C) policies cover general average and salvage charges, subject to their exclusions. [i-law](https://www.i-law.com/ilaw/doc/view.htm?id=436180)

> [!question] Faded example  
> General average is $12 million and total contributing value is $150 million. Your untouched cargo is worth $50,000. Another owner's cargo, worth $1 million, was thrown overboard and is included in both totals. What does each party contribute, and what does the other owner net?

> [!check]- Answer & Why  
> Rate: 12 ÷ 150 = **8%**. You pay $50,000 × 0.08 = **$4,000**. The other owner's share is **$80,000**, so they net $1,000,000 − $80,000 = **$920,000**. Without their share, the sacrificed owner would do better than everyone whose cargo was saved.

The two tracks run separately, so one shipment can be on both:

```mermaid
flowchart TD
    C[Casualty at sea] --> D{Your cargo damaged?}
    C --> G{General average declared?}
    D -- Yes, and insured --> I[Insurer pays covered loss]
    I --> R[Insurer pursues carrier]
    D -- Yes, uninsured --> O[You pursue carrier]
    R --> L{Carrier liable?}
    O --> L
    L -- No --> Z[Carrier pays nothing]
    L -- Yes --> K[Carrier pays up to ceiling]
    G -- Yes --> S[Saved property contributes]
    S --> Q{Insured?}
    Q -- Yes --> T[Insurer guarantees and pays]
    Q -- No --> U[Cash deposit before release]
```

> [!warning] Misconception: "Undamaged cargo owes nothing"  
> In general average, being saved is what creates the duty to contribute.

### Discriminative Contrast

| Pair | First | Second |
| --- | --- | --- |
| **Carrier liability vs cargo insurance** | Carrier's legal duty: defences and ceiling | Insurer's promise: covered perils and insured value |
| **General vs particular average** | Deliberate act for all: shared | Accidental damage: stays with that property's owner or insurer |
| **Firefighting water vs flames** | Water damage counts as general average | Smoke and fire heat damage do not [regjeringen](https://www.regjeringen.no/contentassets/dea35ba0c18145edb901009dabdb9334/york-antwerp-rules-2016.pdf) |
| **Risk transfer vs insurable interest** | Sale rule saying who bears transit loss | Financial stake needed to claim on a policy |

One limit on the sharing rule: if the danger arose from the carrier's legally actionable fault, such as failing to take proper care to make the ship seaworthy, cargo owners may be able to resist or recover their contribution.

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Sort the losses  
> A fire breaks out. Box A is burned by flames. Box B is ruined by water used to fight the fire. Box C stays dry. Which loss is particular average, which is general average, and what is C's position?

> [!check]- Answer & Why  
> **A is particular average:** accidental damage that stays with its owner or insurer, subject to any carrier claim. **B is a general average sacrifice:** the damage was a result of a deliberate act to save everyone, so it is shared. **C suffered no damage but still contributes**, because it was saved.

> [!question] 2. Trace the whole casualty  
> A buyer purchases chips CIF. Lot 1 has 2 listed crates, 800 kg, worth $120,000, insured for $132,000 under (C). Flames destroy it after loading. Lot 2, worth $80,000 and also insured, is saved. The general average rate is 15%. The carrier was not at fault for the fire, and Hague-Visby applies. What happens to each lot? Assume the policy pays from the first dollar and both values are the contributing values.

> [!check]- Answer & Why
>
> - **Who claims:** the buyer, who bore the risk after loading and so had an insurable interest.
> - **Carrier:** pays nothing, because the fire defence applies.
> - **Lot 1:** the insurer pays the $132,000 insured value, since fire is covered under (C). Nothing from this lot was saved, so it has no contribution.
> - **Lot 2:** it owes $80,000 × 0.15 = **$12,000**, which the insurer covers.

> [!question] 3. Challenge the claim  
> A colleague says: "Our 40 kg of processors, worth $300,000, is going by air. Airlines are responsible for cargo, so insurance is a waste." Test this assuming the airline is liable and no higher value is declared.

> [!check]- Answer & Why  
> Ceiling: 40 × 26 = 1,040 SDR, and 1,040 × 1.33 = **about $1,383**. That leaves about $298,617 unrecovered from the airline. Responsibility is not full reimbursement, and high-value, light goods such as chips have an especially large gap. The claim that insurance is a waste does not follow.

### Retention Anchors

- **Carrier:** liable at all? Then the ceiling. Then the smaller of loss and ceiling.
- **Hague-Visby:** 666.67 SDR per package **or** 2 SDR per kg, whichever is greater.
- **Air:** 26 SDR per kg.
- **Insurance:** follows your stake in the goods, not who paid the premium.
- **General average:** deliberate, reasonable, for the common safety.
- **Saved means you may pay.** Untouched is not exempt.
- **Flames stay; firefighting water is shared.**

Sources:

- [Kyokuyo v Maersk Line (UK judgment on package limits)](https://www.judiciary.uk/wp-content/uploads/2017/03/kyokuyo-v-maersk-line-20170329.pdf)
- [IMF: SDR valuation](https://www.imf.org/external/np/fin/data/rms_sdrv.aspx?mod=article_inline)
- [ICAO: Montreal Convention limits](https://www.icao.int/news/international-air-travel-liability-limits-set-increase-enhancing-customer-compensation-0)
- [York-Antwerp Rules 2016](https://www.regjeringen.no/contentassets/dea35ba0c18145edb901009dabdb9334/york-antwerp-rules-2016.pdf)
- [Institute Cargo Clauses, insurable interest](https://static.aviva.io/content/dam/document-library/broker/bcomm13256.pdf)
- [Institute Cargo Clauses, general average clause](https://www.i-law.com/ilaw/doc/view.htm?id=436180)
- [gCaptain: Maersk Honam securities](https://gcaptain.com/shippers-with-cargo-on-maersk-honam-face-hefty-bill-to-get-it-released)

## Arrival Rules, Extremes, and Choosing a Term

## Arrival Rules, Extremes, and Choosing a Term

### Advance Organizer

**Goal.** Given a new deal, you will pick an Incoterms rule and an exact place, justify the choice, and predict the argument a poor choice would invite.

**Refreshers.**

- **FOB versus FCA:** FOB passes risk when goods are on board the ship, while FCA passes it at handover to the buyer's carrier, which usually suits containers dropped at a terminal.
- **C-rules:** Under CFR, CIF, CPT and CIP, the seller pays carriage to the destination, but risk passes back at the origin.
- **Insurance:** Only CIF and CIP require the seller to buy it, and a carrier's liability limit can leave much of a loss unpaid.

**Three handoffs, again.** The point where *cost* passes, the point where *risk* passes, and the transfer of *title* (ownership) are separate questions. An Incoterms rule answers the first two, not the third.

**When to use this procedure.** Use it before you accept a quote for physical goods, while the term can still be negotiated.

> [!question] Entry Prediction  
> **A.** A buyer accepts a chip supplier's cheapest quote, "EXW supplier's factory" (EXW means *Ex Works*). The supplier's own forklift driver drops a crate while loading the buyer's truck. Who bears the loss under the rule?
>
> **B.** Another buyer purchases on DDP (*Delivered Duty Paid*) "to be completely safe." The ship is rerouted around a blocked sea passage, the chips arrive three weeks late, and the assembly line stops. Has DDP protected the buyer?

> [!check]- Answer & Why  
> **A. The buyer, as far as the rule is concerned.** EXW delivery happens when the goods are placed at the buyer's disposal, *before* loading. A seller that helps load does so at the buyer's risk. The buyer might have a separate legal claim for carelessness, but the Incoterms rule will not give it one.
>
> **B. Only partly.** Damage or loss on the way is the seller's risk, and the seller pays for carriage. DDP does not make chips appear on time. Compensation for a stopped line depends on the delivery date, damages and *force majeure* clauses (excuses for events outside a party's control) and on the governing law.

---

### Conceptual Why + Worked Example

#### The two ends of the scale

A **named place** is the exact spot written after the three letters. **Clearance** means completing the customs formalities that let goods leave or enter a country.

| Rule | Seller has delivered when goods are... | Export clearance | Unloading at destination | Import clearance and duty |
| --- | --- | --- | --- | --- |
| **EXW**, Ex Works | set out for the buyer at the named place, not loaded | **Buyer** | Buyer | Buyer |
| **DAP**, Delivered at Place | at the named destination, **still on the vehicle**, ready to unload | Seller | **Buyer's risk** | **Buyer** |
| **DPU**, Delivered at Place Unloaded | **unloaded** at the named destination | Seller | **Seller's risk** | **Buyer** |
| **DDP**, Delivered Duty Paid | at the named destination, on the vehicle, ready to unload, import cleared | Seller | **Buyer's risk** | **Seller** |

DPU is the only rule that makes the seller unload at the destination. DDP and DAP pass risk at the *same physical point*. What DDP adds is the import job and its bill. [ups](https://www.ups.com/de/en/supplychain/resources/incoterms-2020)

```mermaid
flowchart LR
    A["Seller's works<br/>goods set out"] --> B["Handover to<br/>buyer's carrier"]
    B --> C["On board<br/>the ship"]
    C --> D["At destination<br/>still on vehicle"]
    D --> E["Unloaded at<br/>destination"]
    A -.- R1(["EXW risk passes"])
    B -.- R2(["FCA, CPT, CIP"])
    C -.- R3(["FOB, CFR, CIF"])
    D -.- R4(["DAP, DDP"])
    E -.- R5(["DPU"])
```

*Read left to right: the further right a rule sits, the longer the seller carries the risk of loss or damage.*

#### Why EXW can fail at the first border

EXW asks a buyer, often a foreigner, to clear goods for export. Some places do not allow that. In the European Union, for example, the exporter shown on the export declaration must be established in the EU, so an outside buyer has to find a local party to fill that role. Where this is difficult, guidance from the International Chamber of Commerce (ICC), which publishes the rules, points the buyer to FCA instead. [kvk](https://kvk.nl/en/international/incoterms-2020-everything-you-need-to-know)[academy.iccwbo.org](https://academy.iccwbo.org/incoterms/article/incoterms-2020-exw-or-ddp/)

DDP has the mirror-image problem. It asks the seller to clear goods for *import* in the buyer's country. If the seller cannot legally do that, use DAP or DPU.

#### The five-step procedure: Clear, Control, Cover, Pin, Probe

| Step | Ask | Why it comes here |
| --- | --- | --- |
| 1. **Clear** | Who can legally clear export and import? | It is a veto. A low price cannot repair a job nobody can legally do. |
| 2. **Control** | On each leg, who hires the carrier and handles the goods? | Risk fits best with whoever can prevent the damage or react to disruption. |
| 3. **Cover** | Can the party holding the risk insure it, and show where damage happened? | Unclear handovers and uninsured stretches become disputes. |
| 4. **Pin** | What exact place makes the rule work? | Risk and cost attach to that spot. |
| 5. **Probe** | What happens after damage, delay or a border stop? | It exposes what the contract still needs. |

For step 2, these are the usual starting candidates:

| Desired arrangement | Candidates |
| --- | --- |
| Buyer chooses the main carrier; seller handles export | FCA; FOB for cargo the seller really does put on board |
| Seller chooses the carrier; buyer takes transit risk from origin | CPT or CIP (any mode); CFR or CIF (sea and inland waterway) |
| Seller chooses the carrier and keeps risk to destination | DAP or DPU |
| Same, and the seller can also legally import | DDP |
| Buyer can legally and practically do everything from the seller's door | EXW |

#### Worked example: circuit boards from Malaysia to the Netherlands

A Dutch electronics assembler is buying containers of power-supply boards from a factory in Penang. It has a freight forwarder, ocean contracts, and a cargo insurance policy that can start at a Malaysian terminal. It has no staff in Malaysia and, we assume, cannot file the export declaration itself.

The supplier quotes **EXW factory at $200,000** or **FCA Penang container terminal at $201,500**. It will also quote DDP.

**Step 1, Clear.** The buyer can import into the Netherlands. It cannot comfortably export from Malaysia.  
*Why it matters:* EXW now depends on finding and paying a local agent.

**Step 2, Control.** The seller controls its factory and the local truck. The buyer wants to choose the ocean carrier, so that it can decide whether to reroute around a disrupted sea passage.  
*Why:* This points to FCA. DDP would leave the routing decision with the seller. The trade-off is that under FCA, rerouting costs and freight-rate jumps on the ocean leg become the buyer's concern.

**Step 3, Cover.** The buyer's policy can start when risk passes at the terminal, where an arrival record helps show the condition of the load.  
*Why not FOB?* Containers wait at the terminal before boarding. Under FOB, the seller would still carry risk for boxes it no longer physically controls.

**Check the "cheaper" quote.** Suppose a local agent would charge $2,200 to arrange loading, the local truck and export clearance. Suppose also that loading damage costing $40,000 happens once in 200 shipments.

$$
\text{Expected loading loss}=\frac{1}{200}\times 40{,}000=\$200
$$

$$
\text{EXW}=200{,}000+2{,}200+200=\$202{,}400
$$

EXW comes out **$900 more than the FCA quote**. The lowest quoted price was not the cheapest deal, because it left out jobs and risks that the buyer still had to carry. With other figures EXW could win on money, but it would still need to pass step 1.

**Step 4, Pin.** Write: **"FCA North Butterworth Container Terminal, [gate], Penang, Incoterms 2020."** The ICC format is rule, then named place, then "Incoterms 2020". [cdn.thuvienphapluat.vn](https://cdn.thuvienphapluat.vn//uploads/Hoidapphapluat/2024/TTTT/240914/2020-Incoterms.pdf)

**Step 5, Probe.** If a box is damaged on the factory-to-terminal truck, the seller bears it. If it is damaged in the terminal after handover, the buyer bears it and turns to its insurer.

**Dispute avoided:** "Your forklift dropped it." "Loading was your risk."

---

### Faded Example

A chip-packaging company in Vietnam is buying a heavy, delicate press from a Japanese maker. The facts:

- The buyer is a local company and can import the machine.
- The seller cannot act as importer in Vietnam.
- Unloading needs the maker's special lifting frame and its *riggers* (specialists in lifting heavy equipment).
- The seller will arrange the whole journey and accepts risk through unloading.

> [!question] Fill in the missing steps
>
> 1. **Clear:** Buyer imports. Seller cannot, so **DDP is ruled out**.
> 2. **Control:** Who controls transport and unloading? ______
> 3. **Cover:** Who holds the risk during the lift, and what should be checked about insurance? ______
> 4. **Pin:** Rule and named place: ______
> 5. **Probe:** What dispute would DAP have invited? What does your rule still leave open? ______

> [!check]- Answer & Why  
> 2. **The seller** controls both, using its own frame and riggers.  
> 3. **The seller** holds the risk until the press is unloaded. No D-rule (DAP, DPU, DDP) requires insurance, so the buyer may want the contract to require it. An uninsured seller might be unable to replace a wrecked press.  
> 4. **"DPU, unloading area at Gate [number], buyer's plant, [full address], Incoterms 2020."** DPU matches risk to the party doing the lift.  
> 5. Under **DAP**, the buyer would bear unloading risk although the seller's riggers perform the lift. A dropped press would invite "your crew did it" against "risk had already passed to you."
>
> **Still open:** moving the press from the unloading area into the clean room, installation, and performance testing. Write separate clauses for these.

---

### Boundary Conditions & Failure Modes

**The term is only one part of the contract.** The rules do not settle most consequences of delay or other breaches, the imposition of tariffs, sanctions, or force majeure. Title and payment also need their own clauses. [cdn.thuvienphapluat.vn](https://cdn.thuvienphapluat.vn//uploads/Hoidapphapluat/2024/TTTT/240914/2020-Incoterms.pdf)

**Buyer misses its import job.** Under DAP or DPU, if the goods are held because the buyer failed to complete import clearance, the resulting risk of loss or damage falls on the buyer, even before normal delivery.

**Vague places.** "DAP Rotterdam" does not say which terminal or warehouse. Each possibility moves the risk point.

**Informal edits.** "EXW, seller loads" or "DDP, import tax excluded" must state who pays *and who bears the risk*. Often FCA or DAP already says what the parties mean.

**EXW is not always wrong.** It can work well for a domestic pickup where the buyer has its own truck, people and safe access to load.

**DDP moves some duties, not every supply risk.** The seller may fail to produce, ship late or have goods stopped at the border. In March 2021, a fire at a Renesas chip plant in Japan disrupted supply to carmakers. No delivery term can make a damaged plant produce chips.

**Changing supplier location or number has limits too.** Two DDP suppliers may both depend on the same tier-2 wafer plant (a supplier to your supplier). A nearby supplier may rely on the same distant source. A second source or reshoring (moving production back home) lowers concentration risk only if it actually removes the shared chokepoint.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: sensor modules  
> A Canadian company buys containers of sensor modules from a South Korean maker. The company has a forwarder with ocean contracts from Busan and a cargo policy. It has no presence in Korea. The maker can truck containers to the Busan terminal and clear them for export. It offers a low EXW price or a slightly higher FCA price.
>
> Choose a rule and named place, justify them in terms of clearance, control and cover, and predict the dispute a poor choice invites.

> [!check]- Answer & Why  
> **"FCA [named container terminal and gate], Busan, Incoterms 2020."**
>
> - **Clear:** The maker handles Korean export; the company handles Canadian import.
> - **Control:** The maker controls loading and local trucking; the company controls the ocean leg.
> - **Cover:** The company's policy should start no later than the terminal handover.
> - **EXW dispute:** Damage during factory loading leaves the buyer holding the risk for work done by the seller's people. Export clearance may also stall.
> - **Why not FOB:** A box damaged in the terminal before boarding would still be the seller's risk, inviting an argument about when the damage happened.
>
> The higher quote is not automatically better on money. Compare the price gap with what EXW would require you to arrange and risk.

> [!question] Transfer: a transformer for a remote wind farm  
> A developer buys a large transformer from an overseas factory. The seller will arrange transport to the site but cannot act as importer. Site rules allow only the developer's own crane contractor to unload.
>
> 1. Choose the rule and named place.
> 2. Predict the problems with DDP and with DPU.
> 3. The transformer is held at the port because the developer missed its import filing, and floodwater damages it there. Who bears the risk?

> [!check]- Answer & Why
>
> 1. **"DAP [exact site unloading point and address], Incoterms 2020."** The seller keeps transit risk up to arrival; the developer imports and unloads with the only crew allowed to do so. The developer should arrange cover for the unloading lift.
> 2. **DDP** fails the *Clear* step: the seller cannot import, so the goods may stall while each side says the other should act. **DPU** fails the *Control* step: it makes the seller responsible for a lift it is not allowed to perform.
> 3. **The developer**, to the extent the damage results from its failure to complete import clearance. Without that failure, the port would still be before the DAP delivery point, and the seller would normally bear the risk.

---

### Retention Anchors

**Sequence:** **Clear → Control → Cover → Pin → Probe**

**Decision triggers**

- Buyer cannot clear export: move away from EXW, often to FCA.
- Seller cannot clear import: move away from DDP, to DAP or DPU.
- Seller must unload and carry that risk: consider DPU.
- Buyer must unload: consider DAP, or DDP if the seller can import.
- Buyer wants to steer the main journey: consider FCA, or FOB where loading on board is the real handover.

**Invariants**

- DAP and DDP pass risk at the same physical point.
- A rule without a precise place is unfinished.
- Holding risk and being required to insure are different things.

**Error traps**

- "EXW has the lowest quote, so it is cheapest."
- "DDP means nothing can go wrong for the buyer."
- "The Incoterms rule also settles ownership and late-delivery damages."

**Sources:**

- [ICC Incoterms 2020 text (hosted copy)](https://cdn.thuvienphapluat.vn//uploads/Hoidapphapluat/2024/TTTT/240914/2020-Incoterms.pdf)
- [UPS: Incoterms 2020](https://www.ups.com/de/en/supplychain/resources/incoterms-2020)
- [KVK (Netherlands Chamber of Commerce): Incoterms 2020](https://kvk.nl/en/international/incoterms-2020-everything-you-need-to-know)
- [ICC Academy: EXW or DDP](https://academy.iccwbo.org/incoterms/article/incoterms-2020-exw-or-ddp/)

## Chapter 2 Synthesis: Who Eats the Loss? Incoterms Risk Disputes

Work through any dispute in this order: **where was delivery, when did the damage happen, and can any money come back?**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Choose the term: Clear, Control, Cover, Pin, Probe"] --> B["Rule + exact place + Incoterms 2020"]
    B --> C["Delivery event"]
    B --> D["Cost point: who pays for transport"]
    B --> I["CIF and CIP only: seller must buy insurance"]
    C --> E["Risk point"]
    E --> F{"Accidental damage before or after?"}
    F -->|Before| G["Seller bears the loss"]
    F -->|After| H["Buyer bears the loss and still owes the price"]
    S["Damage caused by seller's failure"] --> G
    G --> R{"Can money be recovered?"}
    H --> R
    R --> J["Insurance: needs a stake and a covered event"]
    R --> K["Carrier claim: liability first, then the cap"]
    I -.-> J
    V["Deliberate sacrifice or expense for common safety"] --> L["General average"]
    L --> M["Saved interests contribute, even if untouched"]
    T["Contract and governing law"] --> U["Title: a separate question"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use or apply the first when | Use or apply the second when | Failure mode |
| --- | --- | --- | --- |
| **FOB vs. FCA** | **FOB:** sea or inland waterway, and loading on board is the real handover | **FCA:** goods go to the buyer's carrier or receiver at a named place, such as a container terminal | Using FOB for containers leaves the seller at risk after losing control |
| **Cost point vs. risk point** | **Cost:** asking who pays the transport bill | **Risk:** asking who bears accidental loss | In C-rules, assuming freight paid to destination means risk stays with the seller until then |
| **Risk vs. title** | **Risk:** read the rule and named place | **Title:** read the contract and governing law | "I haven't paid in full, so the loss isn't mine" |
| **CFR/CPT vs. CIF/CIP** | **CFR/CPT:** seller pays carriage, with no insurance duty | **CIF/CIP:** seller pays carriage and must buy insurance | Assuming paid freight includes insurance |
| **CIF vs. CIP** | **CIF:** sea or inland waterway; default cover (C), which is narrow | **CIP:** any mode; default cover (A), which is broad but has exclusions | Treating "insured" as "everything is covered" |
| **DAP vs. DPU** | **DAP:** delivered ready for unloading | **DPU:** delivered after the seller unloads | Missing who bears a drop during unloading |
| **DAP vs. DDP** | **DAP:** buyer handles import clearance and duty | **DDP:** seller handles import clearance and duty | Thinking DDP moves the risk point further than DAP |
| **EXW vs. FCA** | **EXW:** buyer can really handle collection and export clearance | **FCA:** seller should clear export and hand over to the buyer's carrier | Choosing EXW for the low quote alone |
| **Carrier claim vs. insurance claim** | **Carrier:** it is liable, usually up to a cap | **Insurance:** you have a stake and the policy covers the event | Expecting the carrier to pay the full invoice value |
| **Fire damage vs. firefighting water** | **Flames, heat and smoke:** stay with that cargo's interest | **Water used to fight the fire:** shared in general average | Sharing every loss from the same fire |

### Interleaved Practice Set

> [!question] 1. The missing container  
> A seller in Vietnam sells containerised chairs **CIF Rotterdam, Incoterms 2020**, and buys the default insurance. The container is washed overboard mid-ocean. The buyer says, "You paid the freight and the insurance, so this is your loss."
>
> Who bears the loss, and will the default policy pay?

> [!check]- Answer & Why  
> **The buyer bears it, and the default policy will not pay for washing overboard.**
>
> - Under CIF, risk passed when the goods were on board in Vietnam. Rotterdam marks the cost point.
> - The default cover is Institute Cargo Clauses (C), which does not include washing overboard.
> - The buyer still owes the price. It may recover from the carrier only if the carrier is liable, and a cap may apply.
>
> **Better drafting:** for containers, CIP is usually the better fit. Its default (A) cover is much broader, although risk then passes earlier, on handover to the carrier.

> [!question] 2. Damaged at the airport  
> Sensors are sold **FCA Bengaluru Airport, Incoterms 2020**. After handover, the buyer's airline damages them beyond repair and is liable. They weigh **200 kg** and are worth **USD 30,000**. The contract says title passes on full payment, and the buyer has paid half.
>
> Assume 1 SDR (the IMF unit used for these caps) = USD 1.30, with no higher declared value and no insurance. Who bears the loss, what must the buyer still pay the seller, and how much can the airline be made to pay?

> [!check]- Answer & Why
>
> - **Risk:** the buyer's, because handover had happened.
> - **Price:** the buyer still owes the unpaid half, **USD 15,000**. The seller's retained title does not move the risk back.
> - **Air cap:** 200 kg × 26 SDR = 5,200 SDR, and 5,200 × 1.30 = **USD 6,760**.
> - **Recovery:** the smaller of the loss and the cap, so USD 6,760.
> - **Uncovered:** 30,000 − 6,760 = **USD 23,240**.
>
> FCA required neither side to buy insurance. The buyer held the risk and needed to arrange its own protection.

> [!question] 3. Stuck at the terminal  
> A seller delivers a sealed container to a terminal for the buyer's shipping line. Before loading, a terminal vehicle crushes it. The contract says **FOB Mombasa, Incoterms 2020**.
>
> Who bears the loss? What changes under **FCA [that exact terminal], Incoterms 2020**, if the terminal received it for the buyer's carrier?

> [!check]- Answer & Why
>
> - **FOB:** the seller bears it because the goods were not on board. A policy taken out only to protect the buyer's interest will not automatically protect the seller.
> - **FCA:** the buyer bears it because delivery happened when the terminal received the container for the buyer's carrier.
>
> The accident is the same, but the person bearing it changes. Either side may still have a claim against whoever caused the damage. If the loss came from the seller's own failure, such as inadequate packing, the seller remains responsible.

> [!question] 4. The machine and the crane  
> A seller is shipping a heavy machine to the buyer's factory. The buyer can clear import but cannot unload. The seller can arrange a crane but cannot act as importer.
>
> Which rule fits? If the crane drops the machine during unloading, who bears the loss?

> [!check]- Answer & Why  
> **Use DPU [exact factory unloading point], Incoterms 2020. The seller bears the drop.**
>
> - **Clear:** the buyer handles import, so DDP is a poor fit.
> - **Control:** the seller arranges unloading.
> - **Risk:** under DPU, delivery happens only after unloading.
>
> Under DAP, delivery happens when the machine is ready for unloading, so an accidental drop afterwards would generally be the buyer's risk. If the seller's own failure caused it, the seller could still be responsible.

### Novel Transfer Challenge

> [!question] The wet pianos  
> A seller in Japan sells pianos **CIP Hamburg, Incoterms 2020**. A truck collects them inland, and they continue by sea. The buyer has paid only a deposit, and the seller keeps title until full payment.
>
> A fire breaks out on board. The crew floods the hold to save the ship and cargo. For these pianos:
>
> - Sound value: **USD 100,000**
> - Fire damage: **USD 10,000**
> - Damage from firefighting water: **USD 30,000**
>
> General average is declared. For this simplified exercise, the contribution rate is **10%**, and contributory value is the value after all damage **plus** the amount allowed back for sacrificed value. The full water damage is allowed.
>
> 1. When did risk pass?
> 2. Which damage is shared?
> 3. Without insurance, what is the buyer's final loss?
> 4. How does the default CIP insurance change the result?

> [!check]- Answer & Why  
> **1. Risk passed when the goods were handed to the first carrier, the truck.** Assuming that was the handover under the contract, the buyer held the risk on board. Hamburg is the cost point, and retained title does not change this.
>
> **2. The USD 30,000 water damage is shared.** It resulted from a deliberate, reasonable act for the common safety. The USD 10,000 fire damage is not shared.
>
> **3. The uninsured loss is USD 19,000.**
>
| Step | Calculation | Amount |
| --- | --- | --- |
| Value after all damage | 100,000 − 10,000 − 30,000 | USD 60,000 |
| Contributory value | 60,000 + 30,000 | USD 90,000 |
| Buyer's contribution | 90,000 × 10% | USD 9,000 |
| Final loss | 10,000 + 30,000 − 30,000 + 9,000 | **USD 19,000** |
>
> The allowance and contribution may be settled long after the voyage. The buyer may have to provide security before the cargo is released.
>
> **4. Default (A) cover would normally respond to the fire damage, water damage and general average contribution**, subject to the policy's exclusions, limits and deductible. The buyer cannot collect twice for the water damage: an insurer that pays it takes over the related recovery.
>
> **The trap:** "The seller still owns the pianos and paid for carriage to Hamburg." Neither fact keeps the risk with the seller.


# Beyond Unit Price: Total Cost of Ownership

## Making Quotes Comparable: Landed Cost

## Making Quotes Comparable: Landed Cost

### Advance Organizer

A fire stops the usual heat-sink supplier to a chip-test plant. The plant needs 10,000 units, and three replacement quotes arrive (a **quote** is a seller's offered price and conditions):

| Quote | Term and named place | Price per unit |
| --- | --- | --- |
| A | EXW, supplier's factory | $4.25 |
| B | FOB, Kaohsiung port | $4.30 |
| C | DDP, buyer's plant | $5.15 |

**Goal:** turn quotes on different terms into one comparable number, the delivered cost of each unit.

**Refreshers**

- A percentage means nothing until you name its base, and money tied up in goods has an opportunity cost that grows with time.
- DDP is an arrival rule: the seller carries cost and risk to the named place, handles import clearance and pays duty, leaving unloading to the buyer.

**When to use this:** the quotes cover the same goods and quantity, and you can bring each to the same physical destination.

> [!question] Entry Prediction  
> Which quote is cheapest once the heat sinks are unloaded at the plant? For quote B, what amount do you expect import duty to be charged on?

> [!check]- Answer & Why  
> The three prices alone cannot rank the quotes, because each pays for a different stretch of the journey. With the cost lines in the worked example, the order comes out **C, B, A**, the exact reverse of the price order.
>
> Duty on B depends on the importing country's law. In the worked example it is charged on the goods **plus** ocean freight and insurance, although the supplier's invoice shows neither.

### Conceptual Why + Worked Example

#### Three ideas

**Landed cost per unit** is everything spent to get the goods to your chosen destination, cleared for use, divided by the number of units:

$$
\text{Landed cost per unit}=\frac{(\text{quoted price}\times Q)+\text{lines the term leaves to you}}{Q}
$$

$Q$ is the quantity. **Cost lines the term leaves to the buyer** are the charges not already inside the quoted price. Add each once. Skipping one flatters that quote; adding one the seller already paid penalizes it.

**Customs value** is the amount the importing country's law applies the duty rate to. The **customs value basis** is the rule for what goes into it:

$$
\text{Duty}=\text{duty rate}\times\text{customs value}
$$

It usually starts from the price actually paid for the goods, then adds or removes specified costs. It is not automatically the invoice total.

#### Where each price stops

```mermaid
flowchart TD
    A["Goods ready at factory<br/>EXW price stops here"] --> B["Load truck, haul to port,<br/>clear export, load vessel"]
    B --> C["On board at origin port<br/>FOB price stops here"]
    C --> D["Ocean freight and insurance"]
    D --> E["Port of entry<br/>CIF-type customs value closes here"]
    E --> F["Terminal handling, import clearance,<br/>duty, truck to plant"]
    F --> G["At plant, ready to unload<br/>DDP price stops here"]
    G --> H["Unloading<br/>buyer adds this on all three"]
```

This diagram tracks **cost only**. Risk and title are separate handoffs.

#### Setup

The plant is in **Country K**, an invented importer with an invented 10% duty. K uses a full **CIF-type basis** (cost, insurance, freight): customs value is the goods plus every cost of getting them to K's port of entry, including insurance. Charges incurred after arrival are excluded. All amounts are US dollars per shipment.

| Cost line | $ | A: EXW | B: FOB | C: DDP |
| --- | --- | --- | --- | --- |
| Load truck at factory | 200 | add | in price | in price |
| Truck to origin port | 900 | add | in price | in price |
| Export clearance | 150 | add | in price | in price |
| Port handling, load vessel | 350 | add | in price | in price |
| Ocean freight | 2,800 | add | add | in price |
| Cargo insurance | 200 | add | add | seller's risk |
| Destination terminal handling | 450 | add | add | in price |
| Customs broker (files the import entry) | 300 | add | add | in price |
| Import duty | computed | add | add | in price |
| Truck to plant | 700 | add | add | in price |
| Unload at plant | 200 | add | add | add |

Insurance is not compulsory for the buyer under EXW or FOB. It is included because the buyer carries transit risk there, while the DDP seller carries it. Assume the $200 policy covers the whole journey that the buyer is at risk for.

#### Solve

| Step | A: EXW | B: FOB | Why |
| --- | --- | --- | --- |
| 1. Goods: price × 10,000 | 42,500 | 43,000 | Put prices and fees on a shipment basis |
| 2. Origin lines | 1,600 | 0 | FOB already includes them |
| 3. Freight + insurance | 3,000 | 3,000 | Neither price includes them |
| 4. Customs value (1+2+3) | 47,100 | 46,000 | K counts everything up to entry |
| 5. Duty: 10% of step 4 | 4,710 | 4,600 | Apply the rate to the legal base |
| 6. Other destination lines | 1,650 | 1,650 | 450 + 300 + 700 + 200 |
| 7. Landed total (4+5+6) | 53,460 | 52,250 | All buyer spending |
| 8. **Per unit** | **$5.346** | **$5.225** | Divide by 10,000 |

**C: DDP** is $51,500 + $200 unloading = $51,700, or **$5.170 per unit**. Do not add duty again.

**Ranking: C, then B, then A.** The lowest unit price produced the highest delivered cost.

#### Why the DDP total is not the duty base

The DDP price of $51,500 already contains duty and post-arrival services. Suppose the invoice separately identifies $1,450 of these services (terminal 450, broker 300, truck 700). With $V$ as customs value:

$$
51{,}500 = V + 0.10V + 1{,}450 \quad\Rightarrow\quad V=\frac{50{,}050}{1.10}=45{,}500
$$

Duty is $4,550, not 10\% of $51,500 ($5,150). Philippine valuation rules, for example, exclude post-importation transport and Philippine duties and taxes from dutiable value, provided they are shown apart from the price. [elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/10/50030)[elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/10/38377)

The reverse error happens with B: 10% of the $43,000 FOB invoice gives $4,300, which is $300 too little under K's rule.

### Faded Example

The same plant now buys **8,000 cooling fans**. Country K applies an invented 5% duty.

| Quote | Price per unit |
| --- | --- |
| A: EXW factory | $6.00 |
| B: FOB origin port | $6.20 |
| C: DDP plant | $6.85 |

| Group of lines | Shipment cost |
| --- | --- |
| Factory loading 150, truck 600, export clearance 120, vessel loading 250 | $1,120 |
| Ocean freight 2,000, insurance 240 | $2,240 |
| Terminal 400, broker 280, truck to plant 500 | $1,180 |
| Unloading at plant | $160 |

> [!question] Fill the missing steps  
> **A (done):** goods 48,000; customs value 48,000 + 1,120 + 2,240 = 51,360; duty 2,568; total 51,360 + 2,568 + 1,180 + 160 = 55,268, or **$6.909 per unit**.
>
> **B:** goods = ____; customs value = ____; duty = ____; total = ____; per unit = ____.
>
> **C:** lines to add = ____; total = ____; per unit = ____.
>
> **Ranking:** ____. Why are the origin lines absent from B?

> [!check]- Answer & Why  
> **B:** goods 49,600. Customs value 49,600 + 2,240 = 51,840. Duty 5% × 51,840 = 2,592. Total 51,840 + 2,592 + 1,340 = 55,772, or **$6.972 per unit**.
>
> **C:** add unloading only. Total 54,800 + 160 = 54,960, or **$6.870 per unit**.
>
> **Ranking: C, A, B.** The FOB price already pays the origin lines, so adding $1,120 again would count them twice. They still sit inside B's customs value because they are part of the $6.20 price.

### Boundary Conditions & Failure Modes

#### The valuation basis changes

"CIF-type" is a family resemblance, not a line-by-line rule.

- **Philippines:** the statute adds transport from the port of exportation to the port of entry, related loading, unloading and handling from the exporting country, and insurance. Country K's blanket rule is a simplification. Confirm with a broker how factory-to-port trucking and terminal charges are treated. [lawphil](https://lawphil.net/statutes/repacts/ra2016/ra_10863_2016.html)[ecodalplus](https://www.ecodalplus.com/ecodals/taxation/Customs-Modernization-and-Tariff-Act)
- **United States:** the price paid for imports excludes international freight, insurance and related charges. On a true ex-factory sale, separately paid foreign inland freight is not added to the price. [cbp](https://cbp.gov/sites/default/files/assets/documents/2023-Mar/Produce%20ICP%20%2016%20Mar%202023.pdf)[law.cornell.edu](https://www.law.cornell.edu/cfr/text/19/152.103)

The duty may also be a fixed amount per unit, zero, or carry additional duties. Check the rate for the product's tariff classification and country of origin.

#### The quote does not work as written

| Failure | Consequence | Response |
| --- | --- | --- |
| Buyer cannot clear export under EXW | The goods may not be able to leave | Request an FCA quote |
| Seller cannot complete import clearance under DDP | The delivered price is not executable | Request a DAP quote and add import lines |
| Containers handed over at a terminal but quoted FOB | Risk stays with the seller until loading on board, after the seller has lost physical control | Consider FCA and re-list the lines |
| Named places differ | Some transport is missing from one total | Bring every quote to the same destination |
| Import VAT (a sales-type tax collected at entry) applies | It may or may not be a true cost to you | Exclude it if reclaimable, include it if not; check what a DDP price covers |

#### Freight moves after you calculate

A landed cost is a snapshot. The Red Sea diversions that began in late 2023 showed how quickly ocean rates can jump. If freight in the heat-sink case rises by $3,000 before it is fixed, A becomes $5.676 and B becomes $5.555, because both the freight **and the duty on it** rise. C stays at $5.170 only if the seller is still bound to that price.

#### Cost is not risk

- A cargo dispute turns on the risk-transfer point. A FOB buyer bears loss after the goods are on board, however attractive the landed figure looked.
- Two quoting suppliers may depend on the same tier-2 metal supplier, so having both does not remove that chokepoint.
- A domestic quote has fewer border lines, but that does not show it is safer.
- This figure does not price waiting time, late delivery or defects. It also does not price how long your money is tied up.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Country K buys **4,000 vacuum-valve seal kits** for chip-making equipment. Duty is an invented 8%, using K's basis above.
>
> Quotes per unit: **EXW $20.00**, **FOB $20.50**, **DDP plant $23.15**.
>
> Shipment lines: factory loading $100; truck to port $700; export clearance $200; vessel loading $400; ocean freight $2,400; insurance $200; terminal $500; broker $300; truck to plant $600; unloading $200.
>
> Rank the quotes by landed cost per unit.

> [!check]- Answer & Why
>
|  | EXW | FOB | DDP |
| --- | --- | --- | --- |
| Goods or quoted total | 80,000 | 82,000 | 92,600 |
| Origin lines added | 1,400 | 0 | 0 |
| Freight + insurance added | 2,600 | 2,600 | 0 |
| Duty added | 6,720 | 6,768 | 0 |
| Destination lines added | 1,600 | 1,600 | 200 |
| **Total** | **92,320** | **92,968** | **92,800** |
| **Per unit** | **$23.08** | **$23.24** | **$23.20** |
>
> **Ranking: EXW, DDP, FOB.** DDP is not automatically cheapest, and neither is the lowest price automatically dearest. Only the completed lines settle it.

> [!question] Transfer: import versus domestic  
> A US plant needs 6,000 brackets.
>
> - **Import:** CIF US port, $12.00 per unit. The invoice separately identifies $4,000 of international freight and insurance. Invented duty rate: 15%. Buyer's remaining lines: terminal $600, broker $400, truck $900, unloading $100.
> - **Domestic:** $14.20 per unit delivered to the plant; buyer unloads for $100.
>
> A manager claims: (1) import duty is 15% of $72,000; (2) if the cargo is damaged at sea, the seller bears it because the seller paid freight; (3) buying domestically is automatically lower risk.
>
> Compare landed costs and assess all three claims.

> [!check]- Answer & Why  
> **Import:** customs value is 72,000 − 4,000 = 68,000. Duty is 10,200. Do not add freight or insurance again, since the CIF price includes them. Total is 72,000 + 10,200 + 2,000 = 84,200, or **$14.03 per unit**.
>
> **Domestic:** 85,200 + 100 = 85,300, or **$14.22 per unit**. The import is $1,100 cheaper on this shipment.
>
> 1. **False.** The US basis removes the international freight and insurance, so duty is $10,200, not $10,800.
> 2. **False.** Under CIF, risk passes when the goods are on board at origin, although the seller pays carriage to the destination. The buyer bears the transit loss and may claim on the insurance, within its cover.
> 3. **Unsupported.** A domestic maker may rely on the same imported tier-2 material, or have a single plant. Trace the supply chain before judging risk.

### Retention Anchors

**Decision triggers**

- Quotes carry different three-letter terms or named places: calculate landed cost before ranking.
- Duty appears: ask for the importing country's valuation basis, the rate and the product classification.

**Invariants**

- Same goods, same quantity, same destination.
- Every buyer-paid line appears exactly once.
- The duty base follows the law, which may differ from the invoice total.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Lowest unit price wins" | A low price may stop early in the journey |
| "Duty is rate × invoice" | Build or back out the customs value first |
| "DDP needs duty added" | The seller's price already includes it |
| "DDP leaves nothing to add" | Unloading normally remains |
| "Seller pays freight, so seller bears risk" | Cost and risk can transfer at different points |

## Money on the Water

## Money on the Water

Attacks on shipping in the Red Sea, starting in late 2023, sent most container carriers from Asia to Europe around Africa instead of through the Suez Canal. That detour added roughly 7 to 14 days to a voyage. Since September 2026, major carriers have moved part of their services back to Suez, but the return is partial, and a threat made on 19 December put a new detour back on the table. [zedthree](https://zedthree.io/guides/cape-of-good-hope-rerouting)[ifstransit](https://www.ifstransit.com/en/blog/mer-rouge-detours)

Picture a buyer with a shipment of chips on one of those ships. The goods are paid for, but nobody can use them yet. **What does each extra day on the water cost that buyer?**

*All companies, prices and rates in the practice problems below are invented for teaching.*

### Advance Organizer

**Goal.** You will put a yearly or temporary price on goods that are travelling or waiting, and predict what extra sailing days cost.

**What you already have:**

- **Time and tied-up money:** money locked in goods cannot earn or do anything else (opportunity cost), and an annual rate can be scaled to a number of days.
- **Nokia and Ericsson:** after the same ten-minute supplier fire, the speed of detection and response made a large difference to the outcome.
- **Landed cost:** the cost per unit of getting goods to your door, including the price, freight and import duty.

**When to use this procedure.** Use it when goods you have money in spend time on a ship, truck or plane, or sit in reserve.

**The learning path.** First comes the *rate*, because nothing can be priced without it. Next are goods *in motion*. Last is the *reserve*, because a longer journey is one reason to enlarge it.

> [!question] Entry Prediction  
> A buyer pays $140,000 for control modules on the day they are loaded in Asia. The voyage takes 30 days. The buyer's money could otherwise earn 12% a year. The buyer's warehouse charges rent, but the goods are not there yet.
>
> What does holding these goods cost during the voyage?  
> **A.** Nothing, until they reach the warehouse.  
> **B.** Nothing, because no rent is charged at sea.  
> **C.** More than nothing. Estimate how much.

> [!check]- Answer & Why  
> **C.** The money cost alone is
>
> $$
> \$140{,}000 \times 0.12 \times \frac{30}{365} = \$1{,}380.82
> $$
>
> **A fails** because your money left on loading day, not on arrival day. **B fails** because rent is only one cost of holding goods. The money is tied up whether the box is on a shelf or on a ship.

### Conceptual Why + Worked Example

#### Idea 1: The carrying cost rate

Suppose you hold $1,000 worth of chips for one year. Several things eat at you, not just the shelf they sit on.

| What it costs you | In your warehouse | On the water |
| --- | --- | --- |
| Money tied up (could have been used elsewhere) | 12% = $120 | 12\% = $120 |
| Aging and loss (goods become outdated, damaged or missing) | 6% = $60 | 6\% = $60 |
| Storage rent | 5% = $50 | none |
| Insurance on stored stock | 1% = $10 | counted elsewhere* |
| **Total** | **24% = $240** | **18\% = $180** |

*In these examples, voyage insurance is already inside landed cost, so counting it again would charge it twice.

The **carrying cost rate** is the cost of holding goods for one year, written as a percentage of their value. The percentages above are made-up teaching values. A real company has to set its own.

$$
\text{carrying cost} = \text{value} \times \text{annual rate} \times \frac{\text{days}}{365}
$$

- **Value** is the money you have tied up in the goods.
- **Annual rate** is what each dollar costs you over a year.
- **Days ÷ 365** is the share of the year you hold them.

> [!question] Checkpoint 1  
> A colleague says, "Our warehouse is half empty, so extra stock costs us nothing to carry." What is wrong?

> [!check]- Answer & Why  
> Empty space may make the *extra rent* zero. The money tied up and the risk of goods aging or going missing are still there. Carrying cost is not just storage rent.

#### Idea 2: In-transit (pipeline) stock

Say a supplier loads 500 modules **every day**, and each load sails for 30 days.

On day 1, one load is at sea. On day 2, two are. By day 30 there are 30 loads at sea. From then on, one arrives each day as one departs, so **30 loads are always afloat**: 15,000 modules.

Goods that have left the seller but not yet reached you are **in-transit stock**, also called **pipeline stock**. The ships change, but the pipe stays full.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![A long see-through pipe full of boxes containing banknotes stretches from a factory across an ocean to a buyer. A much shorter pipe of equal width holds far fewer boxes. A small reserve tank sits beside the buyer.](Attachments/ch03_it02_v1.jpg)
*Same flow, longer pipe: more goods and more cash are inside it at any moment.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

**How the picture maps:** pipe length is days in transit, the flow is what you use each day, and the contents are your money in goods form. The buffer tank is the subject of Idea 3.

**Where it breaks:** real cargo moves in ship-sized lumps, not a smooth stream, so the amount afloat steps up and down. The picture also shows nothing about freight prices, so it cannot tell you which route is cheaper overall.

At $40 paid per module, the daily flow is worth $500 \times \$40 = \$20{,}000$. So:

$$
\text{pipeline value} = \text{daily value} \times \text{transit days} = \$20{,}000 \times 30 = \$600{,}000
$$

At 18%, keeping that pipe full costs $\$600{,}000 \times 0.18 = \$108{,}000$ **per year**.

You can check this load by load. One load costs $\$20{,}000 \times 0.18 \times 30/365 = \$295.89$. There are 365 loads a year, giving $108,000. Both routes agree.

#### Idea 3: The extra buffer that long lead times demand

We needed the pipeline first, because now we ask what a *longer* pipe does to your protection.

A **buffer** is reserve stock, measured here in days of cover. Suppose demand suddenly jumps and you order more. The longer the **lead time** (the wait from ordering to receiving), the longer you live on what you already have before the fix arrives. There is also more time for another surprise. Keeping the same protection therefore generally takes a bigger buffer.

In this unit, **the buffer size is given to you**. Do not assume that doubling the lead time doubles the buffer.

A buffer is refilled as it is used, so its level is held all year. Days ÷ 365 equals 1, and yearly cost is simply value × rate. Value it at **landed cost**, since freight and duty have been paid by the time it sits in your warehouse.

#### Worked example: the Cape detour

A European pump maker buys motor-control modules from Asia. Its ships are sent around Africa.

| Given | Suez route | Cape route |
| --- | --- | --- |
| Daily use | 500 modules | 500 modules |
| Days at sea | 30 | 42 |
| Buffer (days of cover) | 20 | 26 |
| Price paid at loading | $40 | $40 |
| Landed cost | $46 | $46 |

The rates are 18% on the water and 24% in the warehouse. We hold prices constant to isolate the effect of time.

**Step 1: Find the daily value afloat.** $500 \times \$40 = \$20{,}000$.  
*Why:* this is what one day of sailing holds.

**Step 2: Find the extra pipeline.** $\$20{,}000 \times 12 = \$240{,}000$.  
*Why:* only the 12 added days change. The first 30 were there already.

**Step 3: Price it for a year.** $\$240{,}000 \times 0.18 = \$43{,}200$.  
*Why:* the pipe stays longer all year. The days are already used in building the $240,000, so do not multiply by days ÷ 365 again.

**Step 4: Find the extra buffer.** $6 \text{ days} \times 500 = 3{,}000$ modules, worth $3{,}000 \times \$46 = \$138{,}000$.  
*Why:* only the added cover is new.

**Step 5: Price the buffer for a year.** $\$138{,}000 \times 0.24 = \$33{,}120$.  
*Why:* this stock is in the warehouse, so it takes the warehouse rate.

**Step 6: Add.** $\$43{,}200 + \$33{,}120 = \$76{,}320$ extra per year.

Keep two numbers apart:

- **Extra cash tied up:** $240,000 + $138,000 = **$378,000**. This is money you must find and leave inside the goods.
- **Extra yearly cost:** **$76,320**. This is the price of leaving it there.

This result excludes any change in the freight bill, which would be a separate line.

```mermaid
flowchart LR
    A["Extra sailing days"] --> B["More goods afloat<br/>(follows from the longer voyage)"]
    A --> C["Longer lead time"]
    C --> D["Bigger buffer<br/>(a choice the buyer makes)"]
    B --> E["Extra cash tied up"]
    D --> E
    E --> F["Apply each annual rate<br/>to get extra cost per year"]
```

### Faded Example

A buyer uses 100 power boards a day (36,500 a year). One supplier is far away and cheaper per board. The other is nearby.

| Given | Far supplier | Near supplier |
| --- | --- | --- |
| Price paid at loading | $20.00 | $24.50 |
| Landed cost | $24.00 | $25.00 |
| Days in transit | 40 | 5 |
| Buffer (days of cover) | 60 | 10 |
| Yearly landed spend | $876,000 | $912,500 |

Use 18% in transit and 24% in the warehouse.

> [!question] Fill in the missing steps  
> **A (done for you).** Far, in transit: $100 \times \$20 \times 40 = \$80{,}000$ afloat, and $\times 0.18 = \$14{,}400$ a year.  
> **B.** Far, buffer cost per year = ?  
> **C.** Near, in-transit cost per year = ?  
> **D.** Near, buffer cost per year = ?  
> **E.** Add each supplier's carrying cost to its landed spend. Which costs less, and by how much?

> [!check]- Answer & Why  
> **B.** $60 \times 100 = 6{,}000$ boards. $6{,}000 \times \$24 = \$144{,}000$. $\times 0.24 = \$34{,}560$.  
> **C.** $100 \times \$24.50 \times 5 = \$12{,}250$. $\times 0.18 = \$2{,}205$.  
> **D.** $10 \times 100 \times \$25 = \$25{,}000$. $\times 0.24 = \$6{,}000$.  
> **E.**
>
> - Far: $876,000 + $14,400 + $34,560 = **$924,960**
> - Near: $912,500 + $2,205 + $6,000 = **$920,705**
>
> **Near costs $4,255 less a year**, although its landed spend is $36,500 higher. The lowest price per unit did not give the lowest cost. This is not a rule that nearby always wins: it is the result of these figures, and it counts only price, delivery and carrying costs.

### Boundary Conditions & Failure Modes

#### A lost shipment and a disputed risk

A lot of modules bought FOB is lost mid-ocean. The buyer says, "We never received them, so the loss is the seller's." Under FOB, risk passed when the goods were on board, so **the buyer bears that loss**. Cargo insurance is what may protect the buyer.

Two lessons follow. Carrying cost does not price the loss of a particular shipment beyond whatever average loss the rate includes. Also, the point where risk transfers does not tell you **when your money left**. The money-tied-up part of the rate counts only from then.

#### Where the formula can mislead

| Failure mode | What goes wrong | What to do |
| --- | --- | --- |
| Double counting | Insurance or freight appears in both landed cost and the rate | Count each cost once |
| The switch itself | A sudden detour opens a one-time gap in arrivals | Check the buffer against the gap |
| Sudden outdating | A chip redesign makes all held units obsolete at once | Treat it as a separate rare, severe event |
| Changing values | Prices or daily use shift during the year | Recalculate each period |

For the pump maker, if ships already at sea are diverted and nothing else changes, 12 days of arrivals are delayed. Its 20-day buffer could fall to 8 days, even though the yearly arithmetic looks tidy.

#### Cost arithmetic is not a risk map

- **Two suppliers** can both depend on one tier-2 chip factory, or both ship through one chokepoint. Two names do not guarantee two independent paths.
- **Reshoring** (moving production closer to home) can shorten one journey while leaving a distant, single-source input in place.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A device maker uses 200 chips a day. It pays $75 per chip at loading, and landed cost is $80. The rates are 20% in transit and 25% in the warehouse. A detour adds 10 sailing days, and the company adds 8 days of buffer. The detour arrangement lasts 73 days.
>
> 1. How much extra cash is tied up while it lasts?
> 2. What is the extra carrying cost for the 73 days?

> [!check]- Answer & Why  
> **1. Cash**
>
> - Afloat: $200 \times \$75 \times 10 = \$150{,}000$
> - Buffer: $200 \times 8 \times \$80 = \$128{,}000$
> - Total: **$278,000**
>
> **2. Cost**
>
> - Yearly rate of cost: $\$150{,}000 \times 0.20 + \$128{,}000 \times 0.25 = \$62{,}000$
> - For 73 days: $\$62{,}000 \times 73/365 =$ **$12,400**
>
> The detour is temporary, so charging $62,000 would overstate it five times. This treats the extra stock as present for 73 days and simplifies the build-up and wind-down.

> [!question] Transfer: the reshoring slide  
> A company buys finished boards from overseas: 200 a day, $30 each at loading, 35 days at sea.
>
> It proposes assembling them at its own nearby plant. The plant would import a chip set ($18 per board) from **the same chip factory** the old supplier used, on **the same 35-day sea route**. Finished boards, valued at $32, would spend 1 day on a truck. Use 18% for all goods in transit.
>
> The slide says, "Transit drops from 35 days to 1, so money in transit nearly vanishes and supply risk goes with it." Test both claims.

> [!check]- Answer & Why  
> **Money**
>
> - Before: $200 \times \$30 \times 35 = \$210{,}000$ afloat, costing **$37,800** a year
> - After, chips: $200 \times \$18 \times 35 = \$126{,}000$
> - After, boards: $200 \times \$32 \times 1 = \$6{,}400$
> - After, total: **$132,400**, costing **$23,832** a year
>
> Tied-up cash falls by $77,600 and yearly cost by $13,968. That is a real gain, but the pipe did not nearly vanish. Much of it **moved upstream** to the chip imports.
>
> **Risk:** the dependence on one chip factory and one sea route remains. The company now also depends on its own plant.
>
> **Verdict:** this is not enough to approve or reject the plan. It leaves out the plant's fixed and variable costs, stock inside the plant, and any change in buffers.

### Retention Anchors

**Decision triggers**

- "The goods haven't arrived yet": ask when the money left.
- "The voyage is getting longer": price the pipeline, then ask whether the buffer changes.
- "This supplier is cheaper": add the cost of goods travelling and waiting.
- "We moved it closer": ask where the inputs still come from.

**Invariants**

- One shipment or one stretch of time: value × annual rate × days ÷ 365.
- A steady pipeline: daily value × transit days gives **cash tied up**. Multiply by the rate for **yearly cost**.
- Each permanent extra sailing day costs daily value × rate per year. For the pump maker, that is $20,000 × 0.18 = $3,600.

**Error traps**

| Trap | Correction |
| --- | --- |
| "At sea, holding is free." | Paid-for goods tie up money wherever they are. |
| "Carrying cost means rent." | It also includes money, aging, loss and insurance. |
| Reporting tied-up cash as the cost | Cost is that cash multiplied by the rate and time. |
| Applying days ÷ 365 twice | A pipeline value already contains the transit days. |
| "A lower unit price means a lower cost." | Compare the other costs too. |
| "Closer or dual-sourced means safe." | Trace shared suppliers and routes. |

## Hidden Lines: Defects, Delay Fees, and Setup

## Hidden Lines: Defects, Delay Fees, and Setup

> **[Unverified] This label covers the whole unit.** The companies, prices, rates, and fees are invented for teaching. Cited statements come from the linked sources. The calculation method and explanations are my own and have not been checked against a source.

### Advance Organizer

**Where you are:** You can already put two quotes on the same footing. This unit adds three costs that the quotes can leave out.

**What you need first:**

- **Landed cost** is the cost per unit to get goods to your door, including the price and applicable freight, insurance, and duty.
- A **fixed cost** stays the same as volume changes, a **variable cost** grows with each unit, and a **sunk cost** is already spent and cannot be recovered.
- **Chance as counting** means that "3 in 10" describes how often something happens over many tries.

**The problem solved:** The offer with the lower price can still cost you more.

> [!question] Entry Prediction  
> You need 10,000 motor controllers, each containing one power chip.
>
|  | Supplier A | Supplier B |
| --- | --- | --- |
| Landed cost per unit | $20 | $22 |
| Units that are defective | 4% | 0.5% |
| One-time setup spending | $36,000 | $15,000 |
>
> Which supplier costs less per unit? Would your answer hold at 100,000 units? Commit before opening.

> [!check]- Answer & Why  
> Under the full assumptions worked out below, B costs less at 10,000 units and A costs slightly less at 100,000. A's large setup bill weighs heavily on a small order and lightly on a large one.

### Concrete-to-Abstract Model

#### The grounded case: bad boards and a stuck container

You buy from Supplier A under **FCA** (risk passes to you when the goods are handed to your carrier at the named place). A container of 1,000 controllers is held at the destination port. After release, 40 controllers fail testing.

You say, "The seller made them badly." The seller replies, "Risk passed to you at origin."

These are two different questions. The delivery term deals with where risk passes. It does not by itself say what happens when goods fail the agreed quality. The International Chamber of Commerce (ICC), which publishes the Incoterms rules, states that title, price, payment and breach of contract fall outside them. [academy.iccwbo.org](https://academy.iccwbo.org/incoterms/article/incoterms-and-contract-of-sale/)

[Inference] Your claim for the 40 bad units therefore depends on the quality and remedy clauses in the sale contract and on the governing law. Until you recover money, plan on bearing the cost.

#### Hidden line 1: cost of poor quality

The **cost of poor quality** is the money you lose because some units are not good. Here we count the extra spending each bad unit triggers. For one of A's controllers:

| Extra action | Cost |
| --- | --- |
| Test, find, and pull out the bad unit | $8 |
| Buy a replacement (landed) | $20 |
| Rush the replacement in | $12 |
| Dispose of the bad one | $2 |
| **Extra cost per defect** | **$42** |

This $42 comes **on top of** the $20 you already paid for the bad unit.

The **defect rate** is the share of units that are bad. At 4%, you expect 4 bad units per 100:

$$
\text{quality cost per good unit} = 0.04 \times 42 = 1.68
$$

So A carries an extra $1.68 on every good unit you need. We assume no refund and that replacements are good.

> [!question] Checkpoint 1  
> A part has a landed cost of $50 and a 2\% defect rate. Each defect needs $10 of testing and a $50 replacement. What is the quality cost per good unit?

> [!check]- Answer & Why  
> $0.02 \times (10+50) = 1.20$, so $1.20. The testing and replacement both happen only because a unit was bad. The original $50 is already in the landed cost, so adding it again would count it twice.

#### Hidden line 2: demurrage and detention

A port **terminal** is the area where containers are unloaded and held. Carriers usually allow some **free time**, meaning days with no charge.

- **Demurrage** is a daily fee when a container stays on the terminal beyond free time. [fmc](https://www.fmc.gov/?p=759)
- **Detention** is a daily fee for keeping the carrier's container too long, typically outside the terminal. [magaya](https://www.magaya.com/how-to-keep-rising-demurrage-and-detention-charges-under-control/)

Check the contract's definitions, because usage differs. In many South American countries the two meanings are swapped. [dhl](https://www.dhl.com/us-en/home/global-forwarding/freight-forwarding-education-center/demurrage-detention-and-storage-charges.html)

```mermaid
flowchart LR
    U["Container unloaded"] --> T["Waits in port terminal"]
    T -->|"Leaves terminal"| W["Trucked and emptied"]
    W --> R["Empty container returned"]
    T -.-> D["Past free time: demurrage"]
    W -.-> E["Past free time: detention"]
```

Suppose 3 in 10 of A's containers are delayed. Each delayed one is charged 6 days of demurrage at $100 and 2 days of detention at $50. These are days **beyond** free time.

| Step | Calculation | Result |
| --- | --- | --- |
| Fee if delayed | $6 \times 100 + 2 \times 50$ | $700 |
| Expected fee per container | $0.3 \times 700$ | $210 |
| Per unit (1,000 per container) | $210 \div 1000$ | $0.21 |

No single container pays $210. It pays either $0 or $700, and $210 is the long-run average.

[Inference] A delivery term alone may not settle who finally bears these fees. Check the contract with the carrier, the sale contract, and what caused the delay.

> [!question] Checkpoint 2  
> A container has cleared the terminal but sits full in your yard past its free time. Which fee applies, using the definitions above?

> [!check]- Answer & Why  
> Detention. The container is outside the terminal and you are still holding the carrier's equipment.

#### Hidden line 3: one-time onboarding cost

**Onboarding** means getting a new supplier ready. It can include **tooling** (molds or fixtures made for your part) and an **audit** (a check of the factory). You pay these to start, so spread them over the units they will serve:

$$
\text{one-time cost per unit} = \frac{\text{one-time spending}}{\text{units it serves}}
$$

A's $36,000 ($30,000 tooling and $6,000 audit) looks very different at different volumes:

| Units | A's setup per unit | A's total per unit | Setup share of total |
| --- | --- | --- | --- |
| 2,000 | $18.00 | $39.89 | about 45% |
| 10,000 | $3.60 | $25.49 | about 14% |
| 100,000 | $0.36 | $22.25 | about 2% |

Each total is $20 + $1.68 + $0.21 + setup. Use the units the tooling will actually serve over its useful program, which may be more or fewer than the first order.

**Sunk-cost link:** Before you pay for tooling, it belongs in the decision. After you pay, any unrecoverable amount is sunk and drops out of later choices.

#### The invariant

```mermaid
flowchart TD
    L["Landed cost per unit"] --> S["Comparable cost per good unit"]
    Q["Defect rate x cost per defect"] --> S
    F["Delay chance x fee, per unit"] --> S
    O["One-time cost / units served"] --> S
```

$$
\text{cost per good unit} = \text{landed} + \text{quality} + \text{delay} + \text{one-time}
$$

The rule to keep: **turn every relevant cost into money per good unit, count it once, and state the volume.** This covers the lines taught so far and is not every possible cost.

### Worked → Faded Practice + Misconception Repair

#### Worked example: A versus B at 10,000 units

B's defect costs are $8 testing, $22 replacement, $12 rush freight, and $2 disposal. B has 1 in 10 containers delayed, with 2 days of demurrage at $100.

| Line | A | B | Why this step |
| --- | --- | --- | --- |
| Landed | $20.00 | $22.00 | Start from comparable quotes |
| Quality | $0.04 \times 42 = 1.68$ | $0.005 \times 44 = 0.22$ | Only some units trigger it |
| Delay | $0.3 \times 700 \div 1000 = 0.21$ | $0.1 \times 200 \div 1000 = 0.02$ | Average it, then share across units |
| One-time | $36000 \div 10000 = 3.60$ | $15000 \div 10000 = 1.50$ | Share setup across volume |
| **Total** | **$25.49** | **$23.74** | Compare the same kind of figure |

B's quote is $2 higher, yet its total is $1.75 lower. At 100,000 units, A is $22.25 and B is $22.39, so volume changes the ranking.

#### Faded example: you finish it

> [!question] Supplier C at 7,000 units
>
> - Landed cost: $18.50
> - Defect rate: 6%. Each defect costs $8 testing, $18.50 replacement, $12 rush freight, and $2 disposal.
> - Delay: 2 in 10 containers pay 5 days of demurrage at $100. Each holds 1,000 units.
> - One-time spending: $28,000
>
> Find C's cost per good unit. Then compare it with B **at the same 7,000 units**.

> [!check]- Answer & Why
>
> - Quality: $0.06 \times 40.50 = 2.43$
> - Delay: $0.2 \times 500 \div 1000 = 0.10$
> - One-time: $28000 \div 7000 = 4.00$
> - C's total: $18.50+2.43+0.10+4.00 = 25.03$
> - B's total: $22+0.22+0.02+2.14 = 24.38$
>
> B is $0.65 cheaper, although C's quote is $3.50 lower. You must recalculate B's setup at 7,000 units, because reusing its 10,000-unit figure would compare different plans.

#### Misconception repair

| Tempting belief | Why it fails |
| --- | --- |
| "A bad unit costs only its price." | A's $20 controller triggers another $42. A failure that reaches your customer could trigger further costs. |
| "Setup is negligible per unit." | It was about 45% of A's total at 2,000 units and 2% at 100,000. Check the volume first. |
| "The lowest unit price is the lowest total cost." | C and A have lower quotes than B, yet B wins at the smaller volumes worked above. |

#### "Two suppliers will make us safe"

Split the 10,000 units equally between A and B. You now pay both setup bills:

$$
\text{one-time per unit} = \frac{36000 + 15000}{10000} = 5.10
$$

With equal shares, average the other lines: $21.00 landed, $0.95 quality, and about $0.12 delay. The total is about **$27.17**, compared with $23.74 for B alone.

That extra money may buy protection if one assembler stops and the other can cover. Now suppose both assemblers get their chip from **the same chip factory**:

```mermaid
flowchart LR
    C["One chip factory (tier 2)"] --> A["Assembler A"]
    C --> B["Assembler B"]
    A --> Y["Your plant"]
    B --> Y
```

If that factory stops, both routes can run short. Two direct suppliers do not remove a **shared tier-2 chokepoint**. Trace who supplies each supplier before counting them as independent.

### Exit Check (Production & Transfer)

> [!question] Part 1: Explain the cause  
> In your own words, why can a cheaper quote lead to a higher total, and why does low volume make this more likely when its setup bill is larger?

> [!check]- Answer & Why  
> A quote can leave out spending caused by defects, delays, and setup. These can exceed the price saving. Setup is fixed, so fewer units means each one carries a larger share. The supplier with the larger setup bill is hit harder.

> [!question] Part 2: A reshoring proposal  
> **Reshoring** means moving production back to the home country. You expect 8,000 more units.
>
> - **Stay with A:** You already use A, and its setup is paid and unrecoverable. Landed cost is $20, quality cost $1.68, delay cost $0.21.
> - **Move to domestic supplier R:** Landed cost is $24 and new setup is $40,000. The defect rate is 1%. Each defect costs $8 testing, $24 replacement, $4 rush freight, and $2 disposal. Assume no delay fees.
> - R buys its chips from the same overseas factory that supplies A.
>
> Calculate both costs. Then judge the claim "Reshoring lowers our risk."

> [!check]- Answer & Why  
> **Stay:** $20+1.68+0.21 = 21.89$. A's past setup is sunk, so it is excluded.
>
> **Move:** quality is $0.01 \times 38 = 0.38$, and setup is $40000 \div 8000 = 5.00$. The total is $24+0.38+0+5.00 = 29.38$.
>
> Moving costs $7.49 more per unit, or $59,920 over 8,000 units.
>
> **Risk:** Under these assumptions, R has fewer defects and avoids port fees on finished controllers. The shared chip chokepoint remains, and imported chips can still be delayed on their way to R. Switching from A to R alone also leaves you with one assembler. The claim is too broad. The useful question is *which* risk falls, which stays, and what the change costs.

### Retention Anchors

**Core primitives**

- **Cost of poor quality:** defect rate × extra cost per defect.
- **Demurrage and detention:** fees for exceeding free time, in the terminal and typically outside it respectively.
- **One-time cost per unit:** setup spending ÷ units it serves.

**Causal edges**

- More defects → more testing and replacement → higher cost per good unit.
- More frequent or longer delays → higher expected fees.
- Lower volume → larger setup share per unit.

**Boundary conditions**

- Testing **every** unit is a cost on every unit, not only on defects.
- Delay averages do not show what one bad shipment will cost.
- Money already spent and unrecoverable is excluded from new decisions.
- A delivery term does not by itself settle a quality dispute.
- A second supplier or a domestic one can still depend on the same upstream source.

## Currency and Cash Timing

## Currency and Cash Timing

### Advance Organizer

**Where you are.** You can already build a landed cost per unit: the price plus the costs of getting one unit to your door. This unit adds two things a price quote can hide: **which money the price is set in** and **when your cash leaves**.

**Two refreshers.**

- *Percentages, Time, and Tied-Up Money:* the cost of money for part of a year is amount × annual rate × days ÷ 365.
- *Money on the Water:* cash locked in goods you cannot yet use or sell has a cost for every day it stays locked.

**Problem solved.** You will be able to say why two orders with the same quoted price can have different true costs.

**Assumptions used throughout.** You are a US buyer counting in US dollars, a year has 365 days, and money costs you 10% a year. All prices and exchange rates are invented to keep the arithmetic clear.

> [!question] Entry Prediction  
> You buy chips priced at €10.00 each. Today €1 costs $1.10, so the price feels like $11.00.
>
> The supplier offers to bill you $11.00 instead, adds a clause allowing "currency adjustments," and asks for 30% of the money with the order. Until now you paid everything after shipment.
>
> Commit to two answers. (a) Is your currency risk gone? (b) If exchange rates never move, is your true cost lower, the same, or higher?

> [!check]- Answer & Why  
> **(a) Not necessarily.** The bill is in dollars, but the clause can change *how many* dollars when the euro moves.
>
> **(b) Higher.** Part of your cash now leaves earlier. Those extra days cost money even though $11.00 never changes.

### Concrete-to-Abstract Model

#### Case: the price stayed still, the cost moved

A maker of ship navigation equipment orders 10,000 controller chips at €10.00 each, a total of €100,000.

- **Day 0:** order placed. €1 = $1.10.
- **Day 60:** chips are loaded on the ship.
- **Day 90:** chips arrive, and payment is due ("30 days after shipment"). €1 = $1.21.

An **exchange rate** is the price of one currency in another. The buyer budgeted $110,000 but needs $121,000 to buy €100,000. The quote never changed, yet each chip went from $11.00 to $12.10.

This is **exchange-rate exposure**: the amount you stand to gain or lose because a rate can move between *agreeing a price* and *converting your money*.

$$
\text{Change in dollar cost} = \text{euros still unconverted} \times (\text{new rate} - \text{old rate})
$$

Here that is $100{,}000 \times (1.21 - 1.10) = 11{,}000$ dollars. If the rate had fallen to 1.045, you would have *saved* $5,500. Exposure cuts both ways.

#### Payment timing is a loan

**Payment terms** say when you must pay. Whoever pays before getting the benefit is financing the other side. This is **payment terms as hidden financing**.

Chip buyers met this sharply during the 2020–2023 shortage, when some chipmakers asked customers to prepay to reserve factory capacity.

Hold the rate at 1.10 and compare:

- **Terms A:** pay 100% on day 90.
- **Terms B:** pay a 30% **deposit** (a part payment in advance) on day 0 and the other 70% on day 60.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" style="max-width:100%;height:auto" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Two payment schedules on one time axis (svg_diagram)</title>  
<text x="10" y="55" font-weight="bold">Terms A</text>  
<circle cx="550" cy="50" r="6" />  
<text x="538" y="55" text-anchor="end">pay USD 110,000 on day 90</text>  
<text x="10" y="120" font-weight="bold">Terms B</text>  
<line x1="150" y1="115" x2="550" y2="115" stroke="currentColor" stroke-width="6" opacity="0.45" />  
<circle cx="150" cy="115" r="6" />  
<text x="158" y="103">USD 33,000 leaves 90 days early</text>  
<line x1="417" y1="150" x2="550" y2="150" stroke="currentColor" stroke-width="6" opacity="0.45" />  
<circle cx="417" cy="150" r="6" />  
<text x="405" y="155" text-anchor="end">USD 77,000 leaves 30 days early</text>  
<line x1="150" y1="185" x2="550" y2="185" stroke="currentColor" stroke-width="1.5" />  
<line x1="150" y1="179" x2="150" y2="191" stroke="currentColor" />  
<line x1="417" y1="179" x2="417" y2="191" stroke="currentColor" />  
<line x1="550" y1="179" x2="550" y2="191" stroke="currentColor" />  
<text x="150" y="210" text-anchor="middle">Day 0: order</text>  
<text x="417" y="210" text-anchor="middle">Day 60: ship</text>  
<text x="550" y="210" text-anchor="middle">Day 90: arrive</text>  
</svg>

To compare fairly, measure both on the same day (day 90) and charge for every day a payment left before it:

$$
33{,}000 \times 0.10 \times \frac{90}{365} = 813.70
$$

$$
77{,}000 \times 0.10 \times \frac{30}{365} = 632.88
$$

Terms B costs **$1,446.58 more**, about $0.14 per chip, at the same quoted price. No invoice line shows it.

#### Payment date and risk are separate

Suppose the sale is FOB and the ship sinks on day 70, under Terms A. You have not paid yet, but risk passed to you when the chips went on board. **You still owe the price.** Your protection is your cargo insurance, plus whatever limited amount the carrier owes. An Incoterms rule moves risk; payment terms move cash.

A delay also matters differently depending on what triggers payment. Say a ship is rerouted and arrives 14 days late:

| Payment is due | What the delay does to you |
| --- | --- |
| 30 days after **shipment** | You still pay on time, so your cash waits longer for the goods |
| 30 days after **arrival** | Payment slides later, so an unpaid foreign-currency bill stays exposed longer |

#### The clause that moves the price

A **price-adjustment clause** is a contract sentence that changes the price when a named outside number moves. That number might be an exchange rate, a metal price, or ship fuel (ocean carriers' fuel surcharges work on this idea).

Example: the chips are billed at $11.00, with a base rate of 1.10. "If the euro rate on the invoice date differs from the base by more than 3%, the price moves by the part *beyond* 3%, up or down."

| Rate on invoice date | Move from 1.10 | Adjustment | Price per chip |
| --- | --- | --- | --- |
| 1.12 | +1.8% | none | $11.00 |
| 1.21 | +10% | +7% | $11.77 |
| 0.99 | −10% | −7% | $10.23 |

To read any clause, find four things: the **named number**, the **base value**, the **trigger**, and the **share passed on** (including whether it works in both directions).

#### The structure underneath

```mermaid
flowchart LR
    Q["Quoted price"] --> B["Amount billed"]
    N["Named outside number moves"] --> C["Price-adjustment clause"]
    C --> B
    B --> H["Dollars paid"]
    R["Rate on conversion day, if billed in foreign currency"] --> H
    H --> T["True cost"]
    H --> M["Cost of money for days paid early"]
    D["Payment dates"] --> M
    M --> T
```

**The invariant** (the rule that holds in every case). For each payment:

$$
\text{cost} = \text{amount billed} \times \text{rate that day} \times \left(1 + 0.10 \times \frac{\text{days early}}{365}\right)
$$

Then add the payments. If the bill is in dollars, the rate is simply 1. This covers the price portion only, so your other landed-cost lines still apply. Count each day of tied-up cash once: do not charge it here and again as money on the water.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the euro rises

Same order of €100,000. Rates are 1.10 on day 0, 1.16 on day 60, and 1.21 on day 90. Which terms turn out cheaper?

**Step 1: Convert each payment on the day it is made.** *Why:* that day's rate fixes the dollars you give up.

- A: $100{,}000 \times 1.21 = 121{,}000$
- B deposit: $30{,}000 \times 1.10 = 33{,}000$
- B balance: $70{,}000 \times 1.16 = 81{,}200$

**Step 2: Charge for early cash, measured to day 90.** *Why:* dollars paid on different days are not equally costly.

- A: zero days early, so no charge.
- B: $813.70 + \left(81{,}200 \times 0.10 \times \frac{30}{365}\right) = 813.70 + 667.40 = 1{,}481.10$

**Step 3: Add.**

- A: **$121,000**
- B: $33{,}000 + 81{,}200 + 1{,}481.10$ = **$115,681.10**

**Step 4: Explain the cause.** B is $5,318.90 cheaper *on this path*. Paying early converted money before the euro climbed. The financing cost was real but smaller than the currency effect.

> [!question] Faded step: the euro falls  
> Rates are now 1.10 on day 0, 1.06 on day 60, and 1.045 on day 90.
>
> Step 1 is started for you: A pays $100{,}000 \times 1.045 = 104{,}500$, and B's deposit is still $33,000.
>
> Finish B's balance, its financing charge, and both totals. Then say why the winner changed.

> [!check]- Answer & Why
>
> - B balance: $70{,}000 \times 1.06 = 74{,}200$
> - Financing: $813.70 + \left(74{,}200 \times 0.10 \times \frac{30}{365}\right) = 813.70 + 609.86 = 1{,}423.56$
> - B total: **$108,623.56**, against A at **$104,500**
>
> A is now $4,123.56 cheaper. B converted early, so it missed the cheaper euro *and* paid to finance the early cash. A deposit narrows exposure on that portion; it does not guarantee a saving. You would not know the direction on day 0.

#### Misconception repair

**"If I am billed in my own currency, I have no currency risk."**

It is tempting because the number on the invoice looks fixed. It can still move in two ways:

- A **clause** can reset it during the contract, as in the $11.77 row above.
- A **new quote** for your next order can reflect the new rate, even with no clause.

A supplier who carries the risk may also build a cushion into the price. The better question is: *Who absorbs a rate move, for how long, and above what trigger?*

This also reaches below your direct supplier. Suppose you use two chip suppliers in different countries, but both buy wafers (the silicon discs chips are cut from) priced in Japanese yen and both pass yen changes to you. A rise in the yen can raise both prices together. Two suppliers have not removed that shared dependence. A domestic supplier can carry the same link through its imported materials, so moving production home does not by itself remove the risk.

**"Payment terms are just an accounting detail."**

It is tempting because the total on the invoice is identical. But cash paid early has to be borrowed or taken from another use, which cost $1,446.58 in the fixed-rate comparison. A deposit can also be lost if the supplier fails before shipping.

So the lower unit price is not automatically the lower true cost. Check currency, clause, and dates before ranking quotes.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Your supplier bills in dollars, has no adjustment clause, and keeps the price unchanged. It now wants a 30% deposit with the order instead of payment after shipment. In two or three sentences, explain what changes and why.

> [!check]- Answer & Why  
> The invoice total is the same, but 30% of your cash leaves earlier. You lose the use of that money, or pay to borrow it, for the extra days, so true cost rises. You also now have money at risk if the supplier fails before delivering.

> [!question] 2. Transfer: a "bring it home" proposal  
> You need 20,000 sensor chips. Both suppliers bill in dollars.
>
|  | Overseas | Domestic |
| --- | --- | --- |
| Quoted price | $5.00 | $5.15 |
| Payment | 100% on day 0 | 100% on day 90 |
| Clause | none | Yen rises above 5%: price rises by the excess |
>
> A manager says, "Domestic costs a bit more, but it removes our currency risk."
>
> Using day 90 as the comparison day and 10% a year:
>
> 1. Which is cheaper if the yen does not move?
> 2. What if the yen rises 9% before the domestic invoice is set?
> 3. Judge the manager's claim, and name one risk your numbers leave out.

> [!check]- Answer & Why  
> **1. Overseas, narrowly.**
>
> - Overseas: $100{,}000 \times \left(1 + 0.10 \times \frac{90}{365}\right) = 102{,}465.75$
> - Domestic: $20{,}000 \times 5.15 = 103{,}000$
>
> Early payment shrinks a $3,000 quoted gap to $534.25.
>
> **2. Overseas, by much more.** The excess over the trigger is 9% − 5% = 4%. The domestic price becomes $5.15 \times 1.04 = 5.356$, a total of **$107,120**. That is $4,654.25 more than overseas.
>
> **3. The claim is false.** Domestic billing in dollars still passes yen risk to you through the clause. The overseas price for *this order* is fixed and paid, though its next quote could change.
>
> **Left out:** losing the $100,000 prepayment if the overseas supplier fails. If that happened in 1 of every 50 such orders with nothing recovered, the expected cost would be $2,000. That would make overseas $104,465.75, dearer than domestic when the yen is flat. Other fair answers include differences in duty, freight, or disruption risk.

### Retention Anchors

**Core primitives**

- **Exchange-rate exposure:** what can change in your cost because a rate moves before money is converted.
- **Payment terms as hidden financing:** whoever pays earlier carries the cost of money.
- **Price-adjustment clause:** a named number, a base, a trigger, and a share passed on.

**Causal edges**

- Foreign-currency bill + rate move before conversion → different home-currency cost.
- Earlier payment → more days of tied-up cash → higher true cost.
- Outside number passes the trigger → billed price changes, even in your own currency.
- Delay → longer cash wait or longer exposure, depending on what triggers payment.

**Boundary conditions**

- Currency moves can help or hurt.
- A deposit can turn out cheaper if the foreign currency later rises enough.
- A fixed home-currency price protects only for the order or period it covers.
- Payment terms do not decide when risk of loss passes.

**Link back to Money on the Water:** the money clock starts when your cash leaves, which may be before the goods exist or after they arrive.

## The Showdown: Cheapest Price, Costliest Supplier

## The Showdown: Cheapest Price, Costliest Supplier

In March 2021 the container ship *Ever Given* blocked the Suez Canal for about six days. The same month, a fire at a Renesas chip factory in Japan deepened an already severe shortage of car chips. From late 2023, attacks in the Red Sea led many shipping lines to sail the much longer way around Africa.

A supplier's price quote shows none of this. It also shows none of the quieter costs: import tax, faulty parts, and cash stuck in goods you cannot use yet.

### Advance Organizer

**Goal.** From a blank page, list every cost of buying from each supplier, rank the suppliers, and find the value of one input at which the winner changes.

**Use this when** two or more sources can supply the same item and they differ in price, distance, quality, trade terms or setup effort.

**You already have these tools:**

- **Landed cost:** price plus every cost of getting a unit to your door, adjusted for what each quote's Incoterms rule (the trade term saying who pays what) already includes.
- **Money on the water:** goods in transit tie up cash, and tied-up cash has a cost.
- **Hidden lines:** defects, delay fees and setup costs belong in the comparison.
- **Currency and cash timing:** exchange rates and payment dates change what you really pay.
- **Rearranging:** you can solve one equation for one unknown.

**Three new ideas:**

1. A **total cost of ownership (TCO) ledger** is an itemised list of what one usable unit from one supplier costs you, beyond its price.
2. The **dominant cost driver** is the ledger line that does the most to put the winner ahead.
3. A **break-even input** is the value of one assumption (such as defect rate) at which two suppliers tie. Cross it and the ranking flips.

### The Case

You buy 100,000 electronic control boards a year. Two suppliers can make them.

| Input | Supplier A (overseas) | Supplier B (nearby) |
| --- | --- | --- |
| Price per board | $20.00 | $23.00 |
| Trade term | FCA origin terminal | FCA supplier's dock |
| Freight and insurance you pay, per board | $1.20 | $0.70 |
| Import duty rate | 10% | 0% (trade agreement) |
| Destination charges per board, including expected delay fees | $0.60 | $0.30 |
| Defect rate | 4% | 1% |
| Days in transit | 40 | 5 |
| Extra buffer stock, in days of use | 30 | 15 |
| One-time onboarding (audits, test equipment) | $60,000 | $30,000 |

**FCA** means the seller hands the goods, cleared for export, to your carrier at the named place. From there you pay the freight and carry the risk.

**Assumptions for both suppliers:**

- Each defective board costs $30 to find and put right.
- Holding stock costs 0.1% of its value per day (36.5% a year).
- You pay for boards when they are handed over, and you value tied-up boards at their price.
- This country charges duty on the goods' value without international freight. Some countries include freight and insurance.
- Onboarding is spread over three years, or 300,000 boards.

> [!question] Entry Prediction  
> A is $3.00 cheaper per board. Before building anything, predict: which supplier is cheaper overall, and roughly by how much? Then name the one line you expect to hurt A most.
>
> > [!check]- Answer & Why  
> > **B is cheaper, by $1.74 per board**, or $174,000 a year. The single biggest thing working against A is import duty ($2.00), followed by tied-up money and defects. The naive method stops at the price, which is only the cost the supplier chooses to show you.

### Conceptual Why + Worked Example

**Why a ledger works.** You are not really buying a board. You are buying a *working* board, *at your plant*, *when you need it*. Every step between the quote and that outcome that costs money gets its own line. Using the same lines for every supplier stops a cost from disappearing just because one quote hides it.

#### Step 1: Build the landed cost

- **Price:** start with the quote.
- **Freight and insurance:** FCA leaves these to you, so add them.
- **Duty:** A pays $10\% \times 20.00 = 2.00$. B pays nothing.
- **Destination charges:** add them because they are paid before the board reaches you.

#### Step 2: Add what happens after arrival, and around it

- **Defects:** spread the cost of bad boards over all boards bought. For A, $4\% \times 30 = 1.20$.
- **Tied-up money:** each board's cash is stuck while it travels and while it waits in the extra buffer. For A, that is $40 + 30 = 70$ days, so $20 \times 0.001 \times 70 = 1.40$. For B it is $23 \times 0.001 \times 20 = 0.46$.
- **Onboarding:** divide the one-time cost by the boards it serves. For A, $60{,}000 / 300{,}000 = 0.20$.

#### Step 3: Total, rank, and compare line by line

| Ledger line ($ per board) | A | B | A minus B |
| --- | --- | --- | --- |
| Price | 20.00 | 23.00 | −3.00 |
| Freight and insurance | 1.20 | 0.70 | +0.50 |
| Duty | 2.00 | 0.00 | **+2.00** |
| Destination charges | 0.60 | 0.30 | +0.30 |
| **Landed cost** | **23.80** | **24.00** | **−0.20** |
| Defects | 1.20 | 0.30 | +0.90 |
| Tied-up money | 1.40 | 0.46 | +0.94 |
| Onboarding | 0.20 | 0.10 | +0.10 |
| **TCO** | **26.60** | **24.86** | **+1.74** |

A wins on price, and still narrowly wins on landed cost. It **loses** on TCO. The dominant cost driver behind B's win is **duty**.

The price line is usually the largest number in a ledger, but the largest number is not what decides. The *differences* between columns decide.

#### A picture of the same ledger

Think of each supplier as an iceberg. **Price (visible)** is the tip above the **Waterline**, and **Hidden costs** are the mass below. **Supplier A** shows the smaller tip but drags far more underneath than **Supplier B**.

<!-- tapestry-visual:start id=ch03.it05.v1 -->
![Two icebergs at one waterline. Supplier A has a smaller tip but a much larger submerged section than Supplier B, and is larger overall.](Attachments/ch03_it05_v1.jpg)
*The cheaper tip sits on the heavier hidden mass.*
<!-- tapestry-visual:end id=ch03.it05.v1 -->

**Where the picture breaks:** most of a real iceberg is underwater, but in this ledger the price is still the biggest part of both totals. The picture shows only that hidden mass can reverse a ranking. Use the table for amounts.

#### Step 4: Find what would flip the winner

**Why this step matters.** A TCO figure is not a measured fact. $26.60 is the result of a defect rate someone estimated, a duty rule that can change, and a holding cost someone chose. So ask how wrong an input must be before your decision changes.

**Method:**

1. Pick one input and call it $x$.
2. Rewrite that supplier's TCO as a fixed part plus the part that moves with $x$.
3. Set it equal to the rival's TCO.
4. Solve for $x$, then check that the answer is physically possible.

**B's defect rate, $d$.** Remove B's current defect line ($24.86 - 0.30 = 24.56$), then add it back as unknown:

$$
24.56 + 30d = 26.60 \quad\Rightarrow\quad d = 0.068 = 6.8\%
$$

B would have to go from 1% defective to more than 6.8% before A won.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Break-even chart for Supplier B's defect rate" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Break-even on B's defect rate (svg_diagram)</title>  
<text x="80" y="22" font-size="15">TCO per board vs. B's defect rate (svg_diagram)</text>  
<line x1="80" y1="300" x2="600" y2="300" stroke="currentColor" />  
<line x1="80" y1="40" x2="80" y2="300" stroke="currentColor" />  
<text x="50" y="304">24</text><text x="50" y="239">25</text><text x="50" y="174">26</text><text x="50" y="109">27</text><text x="50" y="44">28</text>  
<text x="74" y="320">0%</text><text x="176" y="320">2%</text><text x="280" y="320">4%</text><text x="384" y="320">6%</text><text x="488" y="320">8%</text><text x="586" y="320">10%</text>  
<text x="270" y="345">B's defect rate</text>  
<text x="20" y="200" transform="rotate(-90 20 200)">USD per board</text>  
<line x1="80" y1="131" x2="600" y2="131" stroke="`#d9534f`" stroke-width="3" stroke-dasharray="8 5" />  
<text x="90" y="122">Supplier A: 26.60</text>  
<line x1="80" y1="263.6" x2="600" y2="68.6" stroke="`#3b82c4`" stroke-width="3" />  
<text x="520" y="70">Supplier B</text>  
<circle cx="132" cy="244.1" r="5" fill="`#3b82c4`" />  
<text x="140" y="262">B today: 1%, 24.86</text>  
<circle cx="433.6" cy="131" r="6" fill="none" stroke="currentColor" stroke-width="2" />  
<line x1="433.6" y1="131" x2="433.6" y2="300" stroke="currentColor" stroke-dasharray="3 3" />  
<text x="442" y="160">Tie at 6.8%</text>  
<text x="200" y="285">left of tie: B wins</text>  
<text x="465" y="285">right: A wins</text>  
</svg>

**A's duty rate, $t$.** Without duty, A totals 24.60:

$$
24.60 + 20t = 24.86 \quad\Rightarrow\quad t = 1.3\%
$$

If A's duty fell below 1.3%, say under a new trade agreement, **A would win**.

**A's transit time, $T$**, keeping the buffer fixed:

$$
25.80 + 0.02T = 24.86 \quad\Rightarrow\quad T = -47 \text{ days}
$$

A negative number of days is impossible. So **transit time alone cannot flip this ranking**: even instant delivery would not save A. That is a useful result, not an arithmetic mistake.

### Faded Example

**Supplier C** quotes $21.00 **CIP destination port**. Under CIP, the seller pays carriage and insurance to the named destination, but risk passes to you when the goods reach the first carrier at origin.

C's invoice shows that $1.00 of the price is carriage and insurance. Destination charges are $0.60, duty is 5%, defects are 2%, transit is 30 days, extra buffer is 20 days, and onboarding is $90,000. The other assumptions are unchanged.

> [!question] Complete C's ledger
>
| Line ($ per board) | C |
| --- | --- |
| Price | 21.00 |
| Extra freight and insurance | 0.00 |
| Duty | ___ |
| Destination charges | 0.60 |
| **Landed cost** | ___ |
| Defects | ___ |
| Tied-up money | ___ |
| Onboarding | ___ |
| **TCO** | ___ |
>
> 1. Rank A, B and C.
> 2. What is the dominant cost driver in C's lead over B?
> 3. At what defect rate would C tie with B?
> 4. A storm ruins C's container mid-ocean. C paid the freight, so does C bear the loss?
>
> > [!check]- Answer & Why
> >
> > | Line | C | Why |
> > | --- | --- | --- |
> > | Duty | 1.00 | 5% of 20.00, because carriage and insurance are excluded here |
> > | Landed cost | 22.60 | 21.00 + 0 + 1.00 + 0.60 |
> > | Defects | 0.60 | 2% × 30 |
> > | Tied-up money | 1.05 | 21 × 0.001 × (30 + 20) |
> > | Onboarding | 0.30 | 90,000 / 300,000 |
> > | **TCO** | **24.55** |  |
> >
> > 1. **C (24.55), then B (24.86), then A (26.60).** The cheapest quote ranks last and the dearest ranks second.
> > 2. **Price.** C's $2.00 price advantage over B is its largest. Price *can* be the dominant driver; you only know after comparing every line.
> > 3. $23.95 + 30d = 24.86$, so $d \approx 3.0\%$. C's lead disappears if its defect rate is about one point worse than estimated. This is a fragile win, so test C's quality before committing.
> > 4. **No. You bear the risk**, because it passed at origin when the first carrier received the goods. You claim on the insurance C was required to buy. Who pays the freight and who carries the risk are separate questions.

### Boundary Conditions & Failure Modes

#### 1. The inputs are assumptions

| Assumption | How it can be wrong |
| --- | --- |
| Defect rate | A sample run is better than full production |
| Duty rate or basis | Government rules change |
| Price | Exchange rates move, or a price-adjustment clause triggers |
| Volume | Fewer boards make onboarding dearer per board |
| One-at-a-time break-even | Longer transit often forces a bigger buffer too |

Always report a TCO **with its assumptions and its nearest break-even**.

Also leave out **sunk costs**. If you already paid to onboard a current supplier, switching does not refund it, so it should not count in the choice ahead.

#### 2. Rare, severe events are missing

You can add an expected-loss line. Suppose a local flood stops B once in 20 years and costs you $3,000,000 each time. The average is $150,000 a year, or $1.50 per board.

An average still hides the bad year. Write the $3,000,000 beside the ledger and ask whether the business could survive it.

#### 3. Two suppliers can share one weak point

Buying from both A and B is called **dual sourcing**. It protects you from a problem at *one* of them. It does not protect you if both rely on the same supplier one tier further back.

```mermaid
flowchart LR
  F["Tier 2: one chip factory"] --> A["Tier 1: Supplier A, overseas"]
  F --> B["Tier 1: Supplier B, nearby"]
  A -->|ocean leg| P["Your plant"]
  B -->|road leg| P
```

Suppose A and B each fail on their own in 10 years out of 100, with no link between them. Both would fail in the same year about once in 100 years.

Now add a shared chip factory that fails in 5 years out of 100 and stops both. The chance of losing both rises to about **6 years in 100**. Ask suppliers who makes their critical parts, and expect that the answer may be incomplete.

#### 4. Bringing production home is not automatically safer

**Reshoring** means moving supply back to your own country. It can remove an ocean crossing or a border. It can also put production in one exposed site, or still depend on imported parts.

In 2022, a shutdown and recall at one large Abbott plant in Michigan contributed to a nationwide US infant formula shortage. The supply was domestic, and it was also concentrated.

### Exit Check (Unassisted Problem & Transfer)

Close the worked example. Start with a blank page.

> [!question] Unassisted problem  
> You buy 50,000 pump sensors a year. A defective sensor costs $50. Holding stock costs 0.1% of price per day. One-time costs are spread over three years.
>
| Input | X (overseas, current supplier) | Y (proposed domestic supplier) |
| --- | --- | --- |
| Price and term | $40, FCA origin | $46, DAP your plant (delivery included) |
| Freight and insurance you pay | $1.50 | none |
| Import duty | 5%, excluding freight | none |
| Destination charges | $0.50 | none |
| Defect rate | 2% | 1% |
| Transit | 30 days | 2 days |
| Extra buffer | 20 days | 10 days |
| Onboarding | $90,000, paid last year | $150,000, not yet paid |
| You pay | at handover | on delivery |
>
> 1. Build both ledgers, rank them, and give the yearly gap.
> 2. Name the dominant cost driver.
> 3. Holding everything else fixed, find the break-even values for X's duty rate, transit time and defect rate.
>
> > [!check]- Answer & Why
> >
> > | Line ($ per sensor) | X | Y |
> > | --- | --- | --- |
> > | Price | 40.00 | 46.00 |
> > | Freight and insurance | 1.50 | 0 |
> > | Duty | 2.00 | 0 |
> > | Destination charges | 0.50 | 0 |
> > | Defects | 1.00 | 0.50 |
> > | Tied-up money | 2.00 | 0.46 |
> > | Onboarding | 0 | 1.00 |
> > | **TCO** | **47.00** | **47.96** |
> >
> > 1. **X wins** by $0.96, or **$48,000 a year**. X's onboarding is sunk, so it is excluded. Y is paid on delivery, so only its buffer ties up your money.
> > 2. **Price**: X's $6.00 advantage is what keeps it ahead.
> > 3. Duty: $45.00 + 40t = 47.96$, so $t = 7.4\%$. Transit: $45.80 + 0.04T = 47.96$, so $T = 54$ days. Defects: $46.00 + 50d = 47.96$, so $d = 3.92\%$. Above any of these values, Y wins.

> [!question] Transfer: a shipping disruption and a reshoring pitch  
> X's ships are rerouted. Transit rises by 14 days, freight rises by $0.80 per sensor, and you add 10 days of buffer.
>
> A manager says: "Transit is only 44 days, below the 54-day break-even, so nothing changes. And if it does, moving to Y removes our overseas risk."
>
> Y buys its sensing chip from the same overseas factory as X. Evaluate both claims. Then check what happens if the rerouting lasts only one of the next three years, with X back to normal for the other two.
>
> > [!check]- Answer & Why  
> > **First claim: wrong.** The 54-day figure assumed only transit changed. Here three things changed:
> >
> > $$
> > 47.00 + 0.80 + 40 \times 0.001 \times (14+10) = 48.76
> > $$
> >
> > Y now wins by $0.80, or $40,000 a year. Duty is unchanged because this country excludes freight from it.
> >
> > **Second claim: not established.** Y removes the sensor's ocean crossing, but the chip still comes from the same overseas source. A factory fire there could stop both. Ask how the chip travels, how much Y holds in buffer, and whether another chip source has been approved.
> >
> > **One year of disruption:** X's three-year average is $(48.76 + 47.00 + 47.00)/3 \approx 47.59$, which is below Y's 47.96. **X wins again.** How long you assume the disruption lasts decides the answer. State that assumption openly, and consider what evidence would make you revise it.

### Retention Anchors

**Decision triggers**

- "Supplier A is cheaper" → ask, "Cheaper delivered, working, and after holding costs?"
- "The TCO is $X" → ask, "Under which assumptions, and what flips it?"
- "We have two suppliers" or "It's made locally" → trace shared parts and single sites.

**Invariants**

- Same ledger lines and same time span for every supplier.
- Count each cost once. Check what the trade term already includes.
- Leave sunk costs out.
- Differences between columns decide the ranking.

**Break-even move:** remove the line that depends on $x$, add it back with $x$ unknown, set equal to the rival, solve, and check that the answer is possible.

**Common traps**

- Stopping at price or at landed cost.
- Forgetting days in the buffer when counting tied-up money.
- Assuming that whoever pays the freight also carries the risk.
- Using a one-input break-even when several inputs have moved.
- Treating an average loss as if it described the worst year.

## Chapter 3 Synthesis: Beyond Unit Price: Total Cost of Ownership

The chapter comes down to one question: **what will it cost to get good units, when you need them, from each supplier?** The quoted price is only the first line of that answer.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    Q["Supplier quote"] --> T["Trade term and named place"]
    T --> L["Landed cost: every buyer-paid line once"]
    V["Customs value, rate, classification"] --> L
    FX["Exchange rate moves before conversion"] --> P["Home-currency amount paid"]
    C["Price-adjustment clause triggers"] --> P
    P --> L

    PT["Payment timing"] --> D["Days that cash is tied up"]
    TR["Transit days"] --> D
    B["Buffer stock days"] --> D
    D --> H["Carrying cost"]

    DEF["Defect rate"] --> PQ["Cost of poor quality"]
    DEL["Delays beyond free time"] --> F["Demurrage and detention"]
    VOL["Volume"] --> S["Setup cost per unit"]

    L --> TCO["Total cost of ownership"]
    H --> TCO
    PQ --> TCO
    F --> TCO
    S --> TCO

    TCO --> BE["Break-even: what flips the ranking?"]
    U["Shared parts, routes, or sites"] --> W["Bad-year exposure"]
    BE --> DEC["Supplier decision"]
    W --> DEC
===END_MERMAID_DIAGRAM===
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if confused |
| --- | --- | --- | --- |
| **Landed cost** vs **TCO** | You need the cost of getting goods to a named destination | You are choosing a supplier and must include holding, quality, delays and setup | A low delivered price hides expensive problems |
| **Cash tied up** vs **carrying cost** | You ask how much money is stuck | You ask what it costs to have it stuck | The whole stock value gets counted as an expense |
| **One shipment** vs **steady pipeline** | value × rate × days ÷ 365 | daily value × transit days × rate gives yearly cost | Days get divided by 365 twice, or a one-off is treated as yearly |
| **Cost transfer** vs **risk transfer** | You ask who pays a bill | You ask who bears loss or damage at that point | You assume the freight payer is also carrying the risk |
| **Demurrage** vs **detention** | Free time is exceeded in the terminal | Free time is typically exceeded outside the terminal | You fix the wrong bottleneck |
| **Exchange-rate exposure** vs **price-adjustment clause** | A rate can change your cost before conversion | An agreed number can change the billed price | "Priced in my currency" is read as "price cannot change" |
| **Expected cost** vs **bad-year cost** | You compare average outcomes over many orders | You ask whether you can survive one failure | A rare, large loss looks harmless |
| **Sunk cost** vs **one-time future cost** | Money is spent and unrecoverable: leave it out | Money is still to be spent: include it | The past drives the choice, or setup cost is forgotten |

### Interleaved Practice Set

> [!question] 1. The quote that wins too early  
> You need 1,000 units. Customs here values duty on goods plus freight plus insurance.
>
> - **Supplier A:** FOB origin port, $10.00 per unit. You also pay freight $1,200, insurance $100, duty at 5\%, and clearance plus inland delivery $600. You pay for the goods at shipment.
> - **Supplier B:** DDP your warehouse, $12.60 per unit. You pay $100 to unload. You pay for the goods 30 days after arrival.
>
> Transit is 43 days and money costs 18% a year. A's quote already includes unloading in the $600. Ignore timing differences for the smaller bills. Which supplier costs less?

> [!check]- Answer & Why  
> **A's landed cost**
>
> - Goods: $10,000
> - Customs value: $10,000 + $1,200 + $100 = $11,300
> - Duty: $11,300 × 5\% = $565
> - Total: $10,000 + $1,200 + $100 + $565 + $600 = **$12,465**
>
> **B's landed cost:** $12,600 + $100 = **$12,700**. Duty is already in the DDP price.
>
> **Timing:** A takes your $10,000 earlier by 43 + 30 = 73 days.  
> $10,000 × 0.18 × 73 ÷ 365 = **$360**
>
> A costs $12,465 + $360 = **$12,825**, so **B is cheaper by $125**.
>
> **Why:** A wins on landed cost but loses once payment timing is added. Risk also differs: under FOB it passes to you once the goods are on board at origin, while under DDP the seller carries it to the named destination.

> [!question] 2. The voyage gets longer  
> A route change permanently adds 10 sailing days. You buy $5,000 of goods per day, pay at departure, and money costs 20% a year. You also decide to hold 4 more days of buffer stock.
>
> 1. What is the added yearly cost of money?
> 2. A colleague says, "Switch to the local assembler and the problem disappears." What do you check?

> [!check]- Answer & Why  
> **1. Added cost**
>
> - Pipeline: $5,000 × 10 = $50,000 more tied up, costing $50,000 × 0.20 = $10,000 a year
> - Buffer: $5,000 × 4 = $20,000 more tied up, costing $20,000 × 0.20 = $4,000 a year
> - Total: **$14,000 a year**
>
> This covers money only. Storage, aging, loss and insurance could add more.
>
> **2. What to check:** Where do the assembler's parts come from, and by which route? If they cross the same water, the delay has only moved one step upstream. Then compare the assembler's full cost with the $14,000 and the other current costs.
>
> **Why:** Do not apply days ÷ 365 again. The pipeline value already contains the days, and the 20% rate is already yearly.

> [!question] 3. How many defects can the cheaper supplier have?  
> You need 10,000 units this year. Each defect costs $30 extra.
>
| Line | Supplier X | Supplier Y |
| --- | --- | --- |
| Landed cost per unit | $20.00 | $21.50 |
| New setup cost | $8,000 | $0 |
| Expected delay fees | $2,000 | $1,000 |
| Defect rate | unknown, $x$ | 1% |
>
> You also spent $5,000 last year on a trial with X, which cannot be recovered. Other costs are equal.
>
> 1. At what defect rate do X and Y tie?
> 2. What happens if you need only 5,000 units and the setup cost and delay fees stay the same?

> [!check]- Answer & Why  
> **1. At 10,000 units**
>
> - X: $200,000 + $8,000 + $2,000 + (10,000 × $x$ × $30) = $210,000 + $300,000$x$
> - Y: $215,000 + $1,000 + (100 × $30) = $219,000
> - Tie: $x$ = **3%**
>
> X is cheaper below 3% defects.
>
> **2. At 5,000 units**
>
> - X: $100,000 + $8,000 + $2,000 + $150,000$x$ = $110,000 + $150,000$x$
> - Y: $107,500 + $1,000 + $1,500 = $110,000
> - Tie: $x$ = **0%**
>
> X can only tie if it is perfect. Any defects make Y cheaper.
>
> **Why:** The $5,000 trial is sunk. The new $8,000 is not, and it weighs more heavily when spread over fewer units.

> [!question] 4. Which price is really fixed?  
> Two suppliers offer equal goods on the same delivery term.
>
> - **E:** €50,000, with 30% paid now and 70% paid in 73 days. Today €1 = $1.10.
> - **F:** $56,000, paid in full in 73 days. If a steel index rises more than 5% above its base of 200, the price rises by 40% of the index's full percentage rise.
>
> Money costs you 12% a year. In 73 days, the euro will be $1.18 and the index 220. Which is cheaper? What changes if the index stays at 200?

> [!check]- Answer & Why  
> **E**
>
> - Deposit: €15,000 × 1.10 = $16,500
> - Balance: €35,000 × 1.18 = $41,300
> - Cost of paying the deposit early: $16,500 × 0.12 × 73 ÷ 365 = $396
> - Total: **$58,196**
>
> **F with the index at 220:** the index rose 10%, which passes the 5% trigger. The price rises 40% × 10% = 4%, giving **$58,240**. E is cheaper by $44.
>
> **F with the index at 200:** **$56,000**. F is cheaper by $2,196.
>
> **Why:** F is billed in dollars, but its price can still move. A $44 gap is too small to call E safely better, because a tiny rate change could reverse it. These are "what if" values, since you would not know them when choosing.

### Novel Transfer Challenge

> [!question] Medals for race day  
> You organize a charity run and need 4,000 finisher medals by a fixed date.
>
> **Supplier M (overseas)**
>
> - $3.00 per medal, delivered to your local port, duty unpaid
> - Duty is 10%, on a customs value of $12,000
> - Clearance and trucking cost $500
> - A new mold costs $800
> - Medals and mold are paid in full 146 days before you would pay a local supplier
>
> **Supplier N (local)**
>
> - $4.20 per medal, delivered to your door, paid on delivery
>
> Money costs 15% a year. You estimate a 10% chance that M arrives late. Lateness would cost an extra $9,000 for stand-in medals, later mailing and related fees. Treat N as on time for the first calculation. N then mentions that it buys its blank medals from M's factory.
>
> 1. Which is cheaper on average?
> 2. What does M cost if it is late?
> 3. What late probability makes them tie?
> 4. What would you ask before deciding?

> [!check]- Answer & Why  
> **M before any lateness**
>
| Line | Cost |
| --- | --- |
| Medals | $12,000 |
| Duty | $1,200 |
| Clearance and trucking | $500 |
| Mold | $800 |
| Early payment: $12,800 × 0.15 × 146 ÷ 365 | $768 |
| **Total** | **$15,268** |
>
> **N:** 4,000 × $4.20 = **$16,800**
>
> 1. **Average:** M costs $15,268 + (10\% × $9,000) = **$16,168**, which is $632 less than N.
> 2. **If late:** M costs **$24,268**, which is $7,468 more than N.
> 3. **Tie:** $15,268 + $9,000p = $16,800, so p is about **17%**.
> 4. **Ask:**
>    - When will N's blanks arrive? Are they already in local stock? If not, N may share M's delay, and the "on time" assumption fails.
>    - What is the 10% estimate based on?
>    - Can the event absorb a $24,268 outcome?
>    - Would ordering earlier lower the late risk enough to justify the extra cost of holding money and medals?
>
> **Why:** M has the lower average cost under these assumptions, but this is a single event with a fixed date. If N has the blanks in hand, paying $632 more than M's average cost could be a sensible price for avoiding the bad outcome. If N does not, you have two quotes and possibly only one real source.


# Sea, Air, Rail, Road: Buying Time by the Kilogram

## Modes, Door to Door

## Modes, Door to Door

### Advance Organizer

You already have two pieces of this:

- **Boxes and Movers:** cargo is measured in kilograms, cubic metres (cbm) and containers (TEU/FEU), and a carrier moves it while a forwarder arranges the movement.
- **Six Days in the Suez:** one blocked chokepoint caused delays that spread well beyond the canal and pushed some ships to reroute.

This unit zooms out from one canal to the **whole journey**. Every journey alternates between two things:

| Building block | What it is | Example |
| --- | --- | --- |
| **Leg** | Goods are moving | A ship crossing the ocean |
| **Handoff** (node) | Goods stop, change hands or change vehicle | A crane lifting a box off the ship |

Time, cost and damage risk can pile up in both.

> [!question] Entry Prediction  
> Goods are ready at a factory near Shenzhen on day 0. The ocean voyage to Rotterdam takes 32 days. On what day do you expect them at an inland warehouse in Europe? List what fills any extra days.

> [!check]- Answer & Why  
> In the worked example below, **day 42**. The ship is only one leg. Trucks at both ends, customs clearance, waiting for a departure and waiting for pickup add 10 days. If you answered 32, you priced the voyage and missed the journey.

---

### Chunked Structure & Dual Coding

### Group A: One box, door to door

#### 1. Worked example: follow the box

You ship one 40-foot container (1 FEU). All days and prices are illustrative.

```mermaid
flowchart LR
    A["Factory door<br/>goods packed into box"] -->|"Truck: 1 day"| B["Origin port: 4 days<br/>export clearance, wait, lift on"]
    B -->|"Ship: 32 days"| C["Destination port: 4 days<br/>lift off, import clearance, wait"]
    C -->|"Truck: 1 day"| D["Warehouse door<br/>goods unpacked"]
```

| Step | Days | Freight and handling | What can go wrong |
| --- | --- | --- | --- |
| Truck to port | 1 | $300 | Misses the **cut-off** (latest arrival time for a sailing) and waits for the next ship |
| Origin port | 4 | $350 | Customs hold; box damaged during a lift |
| Ocean leg | 32 | $1,800 | Rough seas; chokepoint blocked |
| Destination port | 4 | $550 | Customs hold; demurrage if the box overstays its free time |
| Truck to warehouse | 1 | $600 | No truck available; detention if the box is returned late |
| **Total** | **42** | **$3,600** |  |

Read it step by step:

1. **Add legs and handoffs.** $1+4+32+4+1 = 42$ days.
2. **Find time outside the ship.** $42-32 = 10$ days, about 24% of the journey.
3. **Find cost outside the ocean freight.** $3{,}600-1{,}800 = 1{,}800$ dollars, or 50%.
4. **Ask why handoffs matter.** Each one needs a document, a machine, a person and often a next departure. A problem with any of these stops the box.

The general rule:

$$
\text{Door-to-door time} = \text{time on all legs} + \text{time at all handoffs}
$$

When the same container moves across two or more modes without the goods being repacked, the journey is **intermodal**. A short truck move to or from a port is called **drayage**.

This $3,600 is not the total cost of ownership. It leaves out duty, stock in transit, damage and the other lines of your TCO ledger.

#### 2. The dispute: a box dropped in the yard

A yard crane drops your supplier's sealed container at the Shenzhen port terminal, two days before loading. The carrier that you, the buyer, booked had already accepted it.

> [!question] Who bears the loss?  
> Decide under (a) FOB Shenzhen and (b) FCA Shenzhen terminal.

> [!check]- Answer & Why  
> **(a) The seller.** Under FOB, risk passes only when the goods are on board, and they were not.
>
> **(b) The buyer.** Under FCA, risk passed when the goods were handed to the buyer's carrier.
>
> The accident is the same but the payer differs. This is why FCA suits containers better: FOB leaves the seller carrying risk for a box it no longer controls. Bearing the risk also does not guarantee full recovery, since liability limits and insurance terms still apply.

### Group B: Choosing the mover

#### 3. Four modes, four dials

A **tonne-kilometre** is 1,000 kg moved 1 km. **CO2e** (carbon dioxide equivalent) expresses greenhouse gases as the amount of CO2 with the same warming effect.

| Mode | Cost per kg, long haul | Speed while moving | Capacity per vehicle | Rough g CO2e per tonne-km |
| --- | --- | --- | --- | --- |
| **Sea** | Usually lowest | About 700–900 km per day | Up to about 24,000 TEU | 10–20 |
| **Rail** | Between sea and air | China–Europe: about 2–3 weeks between terminals | About 100 TEU per long China–Europe train | 20–30 |
| **Road** | Often above rail; reaches most doors | About 500–700 km per day with one driver | Usually one 40-foot box | 60–150 |
| **Air** | Highest by far | About 800–900 km per **hour** | About 100–140 tonnes on a large freighter | 500–1,000 |

Emissions figures are orders of magnitude. They change with load, fuel, vehicle and route.

**Emissions example.** Move 10 tonnes from Asia to Europe:

- Sea, 20,000 km at 15 g: $10 \times 20{,}000 \times 15 = 3{,}000{,}000$ g, or **3 tonnes CO2e**.
- Air, 10,000 km at 600 g: $10 \times 10{,}000 \times 600 = 60{,}000{,}000$ g, or **60 tonnes CO2e**.

Air flies half the distance here and still emits 20 times as much.

**Back to Suez.** A 20,000-TEU ship holds as much as about $20{,}000 / 100 = 200$ trains. Rail can rescue some urgent boxes, but it cannot absorb a queue of giant ships.

#### 4. FCL or LCL: rent the box or share it

- **FCL (full container load):** you book the whole container, even if you do not fill it.
- **LCL (less than container load):** you share a container and pay for your space. A warehouse called a **container freight station** combines shipments at origin and separates them at destination.

How often your cartons are loaded or unloaded:

|  | FCL | LCL |
| --- | --- | --- |
| Path | Factory → sealed box → warehouse | Factory → truck → station → shared box → station → truck → warehouse |
| Carton handling events | 2 (into box, out of box) | 6 (into and out of truck, box, truck) |
| Effect | Fewer chances to damage or lose cartons | More handling and extra waiting days |

**Find where the ranking flips.** Your forwarder quotes:

- LCL: $300 fixed per shipment plus $140 per cbm, with a 1 cbm minimum.
- FCL, one 20-foot box: $2,400.

$$
300 + 140v = 2{,}400 \quad\Rightarrow\quad v = 15 \text{ cbm}
$$

Below 15 cbm, LCL has the lower quote. Above it, FCL does, as long as the cargo fits in the box. These quotes do not price damage or delay, so near 15 cbm those can decide it.

#### 5. When air is the economical choice

A chip plant needs 60 kg (0.3 cbm) of **test sockets**, small fittings that hold a chip while it is tested. They go from Penang, Malaysia, to Germany.

**Worked comparison**, using the LCL quote above and an air quote of $100 fixed plus $4.50 per kg:

1. **Sea LCL.** The box is 0.3 cbm, but the minimum is 1 cbm: $300 + 140 \times 1 = \$440$.
2. **Air.** $100 + 4.50 \times 60 = \$370$.
3. **Why air wins.** On a tiny shipment, sea's fixed fee and minimum charge dominate. You pay for space you do not use.

Air is $70 cheaper on this quote **and** much faster. At 500 kg in 2 cbm, the answer reverses: sea costs $580 and air costs $2,350.

**Faded example: now finish the air journey.**

| Step | Days |
| --- | --- |
| Truck to Penang airport | 1 |
| Security screening, export clearance, wait for flight | 1 |
| Flight, including a connection | 1 |
| Unload, import clearance, release | 2 |
| Truck to plant | 1 |

> [!question] Complete the reasoning  
> The plant has 8 days of spare sockets.
>
> 1. What is the door-to-door time, and what share is the flight step?
> 2. Which saves more: a connection that is 0.25 day faster, or filing import documents early to save 1 day?
> 3. Can a 7-week sea LCL journey substitute?

> [!check]- Answer & Why
>
> 1. $1+1+1+2+1 = 6$ days. The flight step is $1/6$, about 17%.
> 2. **Early filing**, which saves four times as much. The largest delay here is at a handoff.
> 3. **No.** Seven weeks is 49 days against 8 days of cover. A cheaper quote that arrives after the stock runs out does not do the same job. So air can make sense even when it costs more than sea.

---

### Discriminative Contrast

| Confusable twins | First | Second | Test question |
| --- | --- | --- | --- |
| **Transit time** vs **door-to-door time** | One leg, such as sailing | All legs and waits | "From which door to which door?" |
| **Physical handoff** vs **risk transfer** | Goods change vehicle or custodian; there can be many | Who bears loss changes, at the point set by the Incoterms rule | "Did it move, or did responsibility move?" |
| **FCL** vs **full container** | A booking of the whole box | A box with no usable space left | "Are you renting it or filling it?" |
| **Lowest freight quote** vs **lowest TCO** | One cost line | The whole ledger | "What have we not counted?" |

The last pair applies to unit price too. A supplier that is cheaper per unit can cost more once freight, duty, pipeline stock, buffer and poor quality are added.

---

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Sketch it  
> Draw a rail journey from a factory in China to a German warehouse via Kazakhstan, Russia, Belarus and Poland. Track widths (**gauges**) differ between China and Kazakhstan, and again between Belarus and Poland. Mark where time and damage risk collect.

> [!check]- Answer & Why  
> Factory → **truck** → China rail terminal *(lift, wait for train)* → **rail** → China–Kazakhstan border *(box moved to other wagons)* → **rail** → Belarus–Poland border *(moved again, EU entry checks)* → **rail** → German terminal *(lift, release)* → **truck** → warehouse.
>
> Starred steps are handoffs, where queues and lifting damage collect. The border crossings are also chokepoints: avoiding the sea does not remove them. Track vibration and temperature can cause damage during the legs too.

> [!question] 2. Choose and defend  
> Using the quotes in chunk 4, how would you ship 14 cbm of fragile sensors?

> [!check]- Answer & Why  
> LCL costs $300 + 140 \times 14 = \$2{,}260$, which is $140 less than FCL at $2,400. **FCL is still a strong choice**: for $140 more, carton handling events fall from 6 to 2 and the station waits disappear. LCL is defensible if the cartons are well protected and the date has slack.

> [!question] 3. Settle the claim  
> Goods are sold CIF Hamburg. A forklift punctures the container while it is being moved between ships at a hub port (**transshipment**). The buyer says, "The seller paid freight to Hamburg, so this is the seller's loss." Is that right?

> [!check]- Answer & Why  
> **No.** Under CIF, risk passed to the buyer when the goods were on board at origin, although the seller pays carriage to Hamburg. The buyer can look to the insurance and the carrier. The minimum insurance CIF requires covers mainly major casualties and may well exclude this damage, and carrier liability is limited. Containerised cargo is usually better sold CIP, which also requires wider cover.

> [!question] 4. Test the proposal  
> A manager says: "We have two chip suppliers in Asia, so we are safe. Or we could reshore to a supplier 900 km away by road, which is automatically safer." Give the question you would ask about each claim.

> [!check]- Answer & Why  
> **Two suppliers:** "What do they share?" If both rely on one tier-2 material source, port, airport or canal, one event can stop both.
>
> **Reshoring:** "Where do the new supplier's inputs come from, and which single handoffs remain?" A short final road leg may sit on top of the same overseas chip source, plus one bridge or tunnel. Reshoring can lower risk, but the distance alone does not show it.

> [!question] 5. Correct the plan  
> "The flight takes one day, so order air freight one day before we run out."

> [!check]- Answer & Why  
> Flight time is not delivery time. In the Penang example the door-to-door time is 6 days, so ordering one day ahead would leave about 5 days without sockets. Order at least 6 days ahead, and earlier if booking or packing takes time.

---

### Retention Anchors

- **Journey = legs + handoffs.** Add both.
- **Sea:** bulk and low cost. **Air:** speed at a high price and high emissions.
- **Rail:** a middle option on long overland routes. **Road:** reaches the door.
- **FCL:** rent the box. **LCL:** share it, with more handling.
- **Small shipment?** Check minimums and fixed fees before rejecting air.
- **Deadline first,** then compare the options that can meet it.
- **Where it broke** and **who pays** are separate questions.
- **Two suppliers** can still share one chokepoint.

## Feathers and Bricks: Chargeable Weight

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

## Air vs. Sea: The Break-Even Value per Kilogram

## Air vs. Sea: The Break-Even Value per Kilogram

### Advance Organizer

From late 2023, many container lines avoided attacks in the Red Sea by sailing around southern Africa, adding roughly 10–14 days to typical Asia–Europe voyages. A European electronics assembler waiting on microcontrollers from Asia then had to ask whether paying for air freight was waste or saving.

**Goal:** calculate the goods' value per kilogram above which air's saved days repay its higher price, and predict how that threshold moves.

**Use this when** the same goods can travel by a faster, dearer mode or a slower, cheaper one, and you are planning routine replenishment.

| Term | Meaning |
| --- | --- |
| **Value density**, $v$ | Value of the goods divided by their **actual** weight ($/kg) |
| **Carrying cost rate**, $r$ | Yearly cost of holding goods, as a percentage of their value (tied-up money, insurance, ageing) |
| **Days saved**, $\Delta d$ | Sea door-to-door days minus air door-to-door days |
| **Freight premium**, $p$ | Air freight bill minus sea freight bill, divided by actual kilograms |
| **Break-even value density**, $v^*$ | The value per kilogram at which both modes cost the same |

**Refreshers**

- *Money on the Water:* goods in transit tie up money, so their carrying cost is value × $r$ × days ÷ 365.
- *Feathers and Bricks:* air bills the greater of actual and volumetric weight, commonly taking 1 m³ as about 167 kg.
- *Rearranging:* to isolate one unknown, apply the same operation to both sides of the equation.

> [!question] Entry Prediction  
> Two orders are each worth **$200,000**: 500 kg of microcontrollers and 40,000 kg of steel fittings. Sea costs $0.50/kg, air $5.00/kg, and air saves 30 days. Which should fly: both, neither, or one? What does a "choose the lowest freight rate" rule get wrong?

> [!check]- Answer & Why  
> Only the microcontrollers should fly (at $r = 25\%$). Both orders save the same carrying cost because they have the same total value and the same days saved. The fittings have 80 times as many kilograms on which to pay the air premium. A lowest-rate rule sends both by sea because it counts freight and ignores the cost of the extra days.

---

### Conceptual Why + Worked Example

#### Why the procedure works

Switching from sea to air changes two cost lines in opposite directions:

1. **Freight rises** by $p$ for every kilogram.
2. **Carrying cost falls** because each kilogram, worth $v$, spends $\Delta d$ fewer days in transit.

$$
\text{saving per kg}=v\times r\times\frac{\Delta d}{365}
$$

At break-even, the saving equals the premium:

$$
v^*\times r\times\frac{\Delta d}{365}=p
$$

Multiply both sides by 365, then divide by $r\times\Delta d$:

$$
\boxed{v^*=\frac{365\,p}{r\,\Delta d}}
$$

- If $v>v^*$, air costs less overall.
- If $v<v^*$, sea costs less overall.
- If $v=v^*$, this ledger is indifferent.

```mermaid
flowchart LR
    W["Actual weight and volume"] --> B["Air and sea freight bills"]
    Q["Freight rates"] --> B
    B --> P["Premium per actual kg"]
    V["Value per kg"] --> S["Carrying cost saved per kg"]
    D["Door-to-door days saved"] --> S
    R["Carrying cost rate"] --> S
    P --> C{"Saving exceeds premium?"}
    S --> C
    C -->|Yes| A["Choose air"]
    C -->|No| O["Choose sea"]
```

#### Complete worked example: microcontrollers

The rates and times are illustrative, not market quotes.

**Given:** 500 kg; value $200,000; chargeable weight equals actual weight; sea $0.50/kg in a shared container and 35 days; air $5.00/kg and 5 days; $r=25\%$.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find value density | $200{,}000/500=\$400/\text{kg}$ | Puts the goods on the same per-kg basis as the premium |
| 2. Find the premium | $5.00-0.50=\$4.50/\text{kg}$ | Only the *extra* freight needs to be repaid |
| 3. Find days saved | $35-5=30$ days | Door-to-door time includes the handoffs at both ends |
| 4. Find the threshold | $v^*=(365\times4.50)/(0.25\times30)=\$219/\text{kg}$ | Gives the value density at which the saving equals the premium |
| 5. Decide | $400>219$, so **air** | Each kg saves more in carrying cost than it adds in freight |

**Ledger check**

| Cost line | Sea | Air |
| --- | --- | --- |
| Freight | $250.00 | $2,500.00 |
| In-transit carrying cost | $4,794.52 | $684.93 |
| **Total of these two lines** | **$5,044.52** | **$3,184.93** |

Sea's rate is one tenth of air's, yet choosing sea costs **$1,859.59 more**. The lowest freight rate is not necessarily the lowest cost, just as the lowest unit price is not necessarily the lowest total cost of ownership.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="Break-even value density (svg_diagram): the carrying saving line crosses the flat freight premium at 219 dollars per kilogram"><title>Break-even value density (svg_diagram)</title><g stroke="currentColor" stroke-width="1.5" fill="none"><path d="M70 30V300H610" /><path d="M306.5 183V300" stroke-dasharray="4 4" /></g><path d="M70 183H610" stroke="`#d97706`" stroke-width="3" fill="none" /><path d="M70 300L595.6 40" stroke="`#2563eb`" stroke-width="3" fill="none" /><circle cx="306.5" cy="183" r="6" fill="currentColor" /><circle cx="502" cy="86.3" r="5" fill="`#2563eb`" /><circle cx="75.4" cy="297" r="5" fill="`#2563eb`" /><g fill="currentColor" font-family="sans-serif" font-size="13"><text x="70" y="20">USD per kg of cargo</text><text x="610" y="175" text-anchor="end">Freight premium 4.50</text><text x="480" y="55" text-anchor="end">Carrying saving</text><text x="306.5" y="320" text-anchor="middle">Break-even 219</text><text x="502" y="320" text-anchor="middle">Chips 400</text><text x="78" y="320" text-anchor="middle">Fittings 5</text><text x="170" y="250" text-anchor="middle">Sea wins</text><text x="500" y="150" text-anchor="middle">Air wins</text><text x="340" y="348" text-anchor="middle">Value density (USD per kg)</text></g></svg>

*The premium stays flat as value density rises; the carrying saving grows in proportion to it.*

#### Why total shipment value does not decide

| Order (both worth $200,000) | Value density | Carrying saved by air | Extra freight for air | Result |
| --- | --- | --- | --- | --- |
| 500 kg microcontrollers | $400/kg | $4,109.59 | $2,250 | Air, ahead by $1,859.59 |
| 40,000 kg steel fittings | $5/kg | $4,109.59 | $180,000 | Sea, ahead by $175,890.41 |

Total value sets the size of the saving, while weight sets the size of the premium. You need both, which is what value per kilogram captures.

#### How the threshold shifts

Start from $p=\$4.50$, $\Delta d=30$, $r=25\%$, and change one input at a time.

| Change | New $v^*$ | Rule |
| --- | --- | --- |
| Premium doubles to $9.00 | $438/kg | Larger premium raises the threshold proportionally |
| Days saved rise to 40 | $164.25/kg | More days saved lower the threshold |
| Carrying rate rises to 40% | about $137/kg | Costlier money lowers the threshold |

---

### Faded Example

**Given:** optical sensor modules; actual weight 300 kg; volume 3.0 m³; value $90,000. Air is $4.80 per **chargeable** kg and takes 6 days. The shared-container sea bill is $360 and the journey takes 38 days. $r=20\%$.

> [!question] Fill in the missing steps
>
> 1. Value density: $90{,}000/300=\$300/\text{kg}$.
> 2. Chargeable air weight: ______
> 3. Air bill: ______
> 4. Premium per **actual** kg: ______
> 5. Days saved: $38-6=32$.
> 6. Break-even value density: ______
> 7. Mode, and what would happen if you had billed air on actual weight: ______

> [!check]- Answer & Why  
> 2. Volumetric weight is $3.0\times167=501$ kg, which exceeds 300 kg, so chargeable weight is **501 kg**.  
> 3. $501\times4.80=\$2{,}404.80$.  
> 4. $(2{,}404.80-360)/300=\$6.816/\text{kg}$. Divide by actual kg because $v$ is also measured per actual kg.  
> 6. $v^*=(365\times6.816)/(0.20\times32)\approx\$389/\text{kg}$.  
> 7. $300<389$, so choose **sea**. It is ahead by $466.72: the $2,044.80 premium minus the $1,578.08 carrying saving.
>
> Billing on actual weight would give $v^*\approx\$205/\text{kg}$ and wrongly select air. Bulky cargo pays for space, which raises its effective premium.

---

### Boundary Conditions & Failure Modes

| Condition | What breaks | Correction |
| --- | --- | --- |
| Customs value includes international freight | Dearer air freight also raises duty | With duty rate $t$ applied to freight, use $p(1+t)$ |
| Longer sea lead time forces a larger buffer | Transit days understate air's saving | If air permits $B$ fewer days of cover in steady replenishment, use $\Delta d+B$ |
| Buyer pays a set time **after arrival** | Faster arrival also brings payment forward, so the buyer may not save the financing cost | Count only the carrying costs that actually change for you; check whose money is tied up |
| Insurance or handling differs by mode | Freight is not the only added line | Include each difference in $p$, per actual kg |
| Minimum charges or price tiers apply | A single per-kg rate misstates the bill | Calculate $p$ from the two quoted bills |
| Port-to-port times are used | Inland legs and handoffs are omitted | Use door-to-door days |
| Cargo is restricted or too large for aircraft | A cheaper answer on paper is not feasible | Confirm carrier acceptance first |
| The source has no goods to ship | Transport speed cannot create supply | Treat it as a supply constraint; in the 2020–2022 chip shortage, factory capacity was a major limit |

A disagreement over *who bears risk* is also different from *whose money is tied up*. The Incoterms rule sets the risk-transfer point; the sales contract's payment terms set when cash moves.

The formula compares costs only. It does not price emissions or the consequences of running out.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: a rerouted chip order  
> An order of power-management chips weighs 800 kg, occupies 2.4 m³, and is worth $128,000. Air costs $3.90 per chargeable kg and takes 4 days. The sea bill is $480 and takes 24 days. $r=30\%$, and volumetric weight uses 167 kg/m³.
>
> **A.** Which mode costs less?  
> **B.** A diversion adds 12 days to sea and the sea bill rises to $960. Air is unchanged. Recalculate and explain the result.

> [!check]- Answer & Why  
> **A.** Volumetric weight is 400.8 kg, so chargeable weight is the actual 800 kg. The air bill is $3,120 and $p=(3{,}120-480)/800=\$3.30$. With $\Delta d=20$:
>
> $$
> v^*=\frac{365\times3.30}{0.30\times20}\approx\$201/\text{kg}
> $$
>
> The goods are worth $160/kg, so choose **sea**. It is ahead by about $535.89.
>
> **B.** Now $\Delta d=32$ and $p=(3{,}120-960)/800=\$2.70$:
>
> $$
> v^*=\frac{365\times2.70}{0.30\times32}\approx\$103/\text{kg}
> $$
>
> Since $160>103$, choose **air**, ahead by about $1,206.58. The diversion lowered the threshold twice: air saved more days, and the dearer sea bill shrank the premium. In a real disruption air rates may rise too, so re-quote both.

> [!question] Transfer: rail versus sea  
> Rail costs $0.35/kg more than sea and saves 16 days; $r=25\%$. You have two separate orders of 2,000 kg each: motors worth $45/kg and brackets worth $20/kg.
>
> **A.** A manager says, "Together they are worth $130,000, so send both by rail." Evaluate.  
> **B.** What carrying cost rate would make rail break even for the brackets?

> [!check]- Answer & Why  
> **A.** The same logic applies to any faster-dearer versus slower-cheaper pair:
>
> $$
> v^*=\frac{365\times0.35}{0.25\times16}\approx\$32/\text{kg}
> $$
>
> Rail the motors ($45>32$) and send the brackets by sea ($20<32$). Combined value is irrelevant. Even the combined average of $32.50/kg hides that one order clears the threshold and the other does not.
>
> **B.** Rearrange for $r$:
>
> $$
> r=\frac{365\,p}{v\,\Delta d}=\frac{365\times0.35}{20\times16}\approx39.9\%
> $$
>
> Rail becomes worthwhile for the brackets only above that rate.

---

### Retention Anchors

**Decision trigger:** someone proposes a mode based on its freight rate or the shipment's total value. Calculate value per actual kilogram and compare it with $v^*$.

$$
v^*=\frac{365\times\text{premium per actual kg}}{\text{carrying rate}\times\text{days saved}}
$$

| Invariant (other inputs fixed) | Common trap |
| --- | --- |
| Bigger premium → higher threshold | Comparing freight rates alone |
| More days saved → lower threshold | Using port-to-port days |
| Higher carrying rate → lower threshold | Entering 25 instead of 0.25 |
| Bulkier cargo can raise air's premium | Billing air on actual weight without checking volume |
| Value **density** decides within this cost ledger | Deciding from total shipment value |

## Reliability Beats Average Speed

## Reliability Beats Average Speed

### Advance Organizer

You can already price a lane by its freight, duty and carrying cost, and you can ask when faster transit is worth paying for. (A **lane** is one route from a named origin to a named destination by a given transport service.) Those comparisons used a single transit time, but real shipments on one lane do not all take the same number of days.

This unit answers one question: **if two lanes take the same time on average, can one still cost much more to live with?**

> [!question] Entry Prediction  
> A chip-packaging plant can buy **lead frames** (the small metal skeletons that chips are mounted on) over either of two sea lanes.
>
> Both average **30 days**. Lane B is *faster* than the usual 30 days on **14 of every 20** shipments.
>
> Which lane forces the plant to hold more spare stock: A, B, or neither? Write down your choice and one reason.

> [!check]- Answer & Why  
> It depends on how late the late shipments are, and the average does not tell you. In the record below, **Lane B needs far more spare stock**. It is usually quicker, but when it is late, it is very late. If you chose "neither, because the averages match", keep that reason in mind and test it against the table.

### Intuition to Formalism

#### Concrete: a box stuck behind a canal

In March 2021 the container ship *Ever Given* blocked the Suez Canal for six days. A box of lead frames waiting in that queue did not care about the lane's yearly average. The plant needed it on a particular day.

Ships could wait, or reroute around Africa. Either way, some cargo arrived well after plan, and the delay spread to ports as bunched-up ships arrived together.

#### Representational: count the arrivals

Here are the last 20 shipments on each lane.

| Lane A: transit days | Shipments | Lane B: transit days | Shipments |
| --- | --- | --- | --- |
| 29 | 5 | 27 | 14 |
| 30 | 10 | 30 | 2 |
| 31 | 5 | 39 | 2 |
|  |  | 42 | 2 |
| **Average: 30** | **20** | **Average: 30** | **20** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 340" role="img" aria-label="Count of shipments by transit days for two lanes with the same average but different late arrivals (svg_diagram)">  
<title>Same average, different late tail (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="340" fill="`#ffffff`" />  
<text x="20" y="20" font-family="sans-serif" font-size="14" font-weight="bold" fill="`#111111`">Same average, different late tail (svg_diagram)</text>  
<line x1="208" y1="36" x2="208" y2="290" stroke="`#666666`" stroke-width="1.5" stroke-dasharray="3 3" />  
<text x="202" y="36" text-anchor="end" font-family="sans-serif" font-size="11" fill="`#444444`">average: day 30</text>  
<line x1="256" y1="55" x2="256" y2="130" stroke="`#b45309`" stroke-width="2.5" />  
<text x="264" y="72" font-family="sans-serif" font-size="12" fill="`#b45309`">covers 18 of 20 by day 31</text>  
<line x1="512" y1="190" x2="512" y2="290" stroke="`#b45309`" stroke-width="2.5" />  
<text x="504" y="205" text-anchor="end" font-family="sans-serif" font-size="12" fill="`#b45309`">covers 18 of 20 by day 39</text>  
<line x1="80" y1="130" x2="624" y2="130" stroke="`#111111`" />  
<line x1="80" y1="290" x2="624" y2="290" stroke="`#111111`" />  
<g fill="`#2563eb`">  
<rect x="165" y="90" width="22" height="40" />  
<rect x="197" y="50" width="22" height="80" />  
<rect x="229" y="90" width="22" height="40" />  
<rect x="101" y="178" width="22" height="112" />  
<rect x="197" y="274" width="22" height="16" />  
<rect x="485" y="274" width="22" height="16" />  
<rect x="581" y="274" width="22" height="16" />  
</g>  
<g font-family="sans-serif" font-size="11" fill="`#111111`" text-anchor="middle">  
<text x="176" y="85">5</text><text x="208" y="46">10</text><text x="240" y="85">5</text>  
<text x="112" y="173">14</text><text x="208" y="269">2</text><text x="496" y="269">2</text><text x="592" y="269">2</text>  
<text x="112" y="306">27</text><text x="176" y="306">29</text><text x="208" y="306">30</text><text x="240" y="306">31</text><text x="368" y="306">35</text><text x="496" y="306">39</text><text x="592" y="306">42</text>  
<text x="352" y="328">transit time (days)</text>  
</g>  
<g font-family="sans-serif" font-size="13" font-weight="bold" fill="`#111111`">  
<text x="500" y="110">Lane A</text>  
<text x="300" y="260">Lane B</text>  
</g>  
</svg>

**Transit-time variability** is how widely the actual transit times on one lane spread from shipment to shipment. The part that hurts is the **late tail**: the few shipments far out on the late side. Lane A's spread is narrow. Lane B has a long late tail.

#### Worked Example 1: how much buffer?

Assume the plant uses lead frames at a steady rate, only transit time varies, and it wants stock to last through **9 in 10** shipments (18 of 20). The 9 in 10 is a business choice, not a law of nature.

| Step | Lane A | Lane B | Why this step |
| --- | --- | --- | --- |
| 1. Line up the 20 transit times from fastest to slowest and take the 18th | 31 days | 39 days | This many days covers 18 of 20 shipments |
| 2. Subtract the average | 31 − 30 = **1 day** | 39 − 30 = **9 days** | These are the extra days of cover you must hold |
| 3. Count shipments later than step 1 | **0 of 20** | **2 of 20** | These still arrive too late and need a rescue |

The rescue is **emergency freight**: paying extra to rush replacement goods, usually by air, because the normal shipment will not arrive in time.

Notice something odd. If you had planned on 30 days, Lane A would have been late 5 times and Lane B only 4. But A's late boxes miss by 1 day, while B's miss by 9 or 12. You need both **how often** and **how late**.

#### Abstract: the invariant rule

**Planning for the late case, not the average,** means timing your orders around the number of days that covers your chosen share of shipments. Call that the **planning days**.

$$
\text{buffer days} = \text{planning days} - \text{average transit days}
$$

Shipments slower than the planning days become rescues or shortages.

If you pay for goods when they leave and order "planning days" ahead, then:

$$
\underbrace{\text{average transit days}}_{\text{in-transit stock}} + \underbrace{\text{buffer days}}_{\text{spare stock}} = \text{planning days}
$$

So the money you tie up follows the late case.

#### Worked Example 2: put it in the TCO ledger

The plant uses $10,000 of lead frames a day and receives 20 shipments a year. Its carrying cost rate is 25\% a year. Lane B's freight is **$600 cheaper per shipment**. Each rescue costs $6,000 extra.

| Yearly ledger line | Lane A | Lane B | Reasoning |
| --- | --- | --- | --- |
| Freight premium over B | $12,000 | $0 | 20 × $600 |
| Carrying in-transit stock | $75,000 | $75,000 | 30 days × $10,000 × 25%, equal because averages match |
| Carrying buffer | $2,500 | $22,500 | 1 or 9 days × $10,000 × 25% |
| Expected rescue freight | $0 | $12,000 | B: 2 per year × $6,000 |
| **Total of these lines** | **$89,500** | **$109,500** |  |

The lane with the **higher** freight price is cheaper overall by $20,000. For B to break even, its saving would have to be $1,600 per shipment, not $600.

Lane A's $0 means no rescues in this record. It does not guarantee there will never be one.

#### Faded Example: you finish it

> [!question] Complete the comparison  
> A plant buys chip **substrates** (the thin boards that connect a chip to a circuit) over one of two lanes. Ten past transit times each, in days:
>
> - Lane C: 20, 20, 21, 21, 21, 22, 22, 23, 29, 31
> - Lane D: 22, 22, 22, 23, 23, 23, 23, 24, 24, 24
>
> Both average 23. The plant covers 9 in 10, uses $20,000 of substrates a day, carries stock at 20\% a year, and receives 30 shipments a year. A rescue costs $4,000.
>
> 1. Planning days for C and D?
> 2. Buffer days for each?
> 3. Yearly buffer carrying cost plus expected rescue cost for each?
> 4. How much cheaper per shipment must C's freight be to break even?

> [!check]- Answer & Why
>
> 1. Take the 9th value in order: **C = 29, D = 24**.
> 2. Subtract the average: **C = 6 days, D = 1 day**.
> 3. C's buffer costs 6 × $20,000 × 20\% = $24,000. One shipment in 10 exceeds 29 days, so expect 3 rescues in 30, or $12,000. **C totals $36,000.** D's buffer costs $4,000 and it has no shipment beyond 24. **D totals $4,000.**
> 4. ($36,000 − $4,000) ÷ 30 = **about $1,067 per shipment**.
>
> In-transit stock drops out because the averages match. The whole gap comes from C's late tail.

### Schedule Reliability: Reading the Carrier's Record

**Schedule reliability** is the share of vessel arrivals that happen on time against the published timetable. Read it together with a second number: how many days late the late ones are.

The research firm Sea-Intelligence reported that global reliability was 48.2% in November 2026. For October, when reliability was 46.6%, late vessels averaged 6.34 days of delay. So in those months, fewer than half of arrivals were on time. These are global figures, and your lane may be much better or worse. [shippingtelegraph](https://shippingtelegraph.com/container-news/schedule-reliability-of-global-shipping-lines-improves-marginally-in-nov/)[container-news](https://container-news.com/sea-intelligence-global-schedule-reliability-drops-3-7-pp-m-m-in-october-2026/)

Three limits apply before you use such a number:

- **It describes ships, not your box.** Kuehne+Nagel, a freight forwarder that publishes its own measure, notes that vessel reliability does not represent overall container lead-time reliability. A missed connection between ships, a port queue or a customs hold can add days. [mykn.kuehne-nagel.com](https://mykn.kuehne-nagel.com/news/article/seaexplorer-schedule-reliability-report-aug26)
- **An average delay is still an average.** Some late ships are much later than it.
- **Measures differ.** Compare two lanes only when "on time" is defined the same way.

> [!question] Quick check  
> Carrier P is on time 60% of the time, and its late ships are all about 1 day late. Carrier Q is on time 85% of the time, and its late ships are all about 12 days late. To cover 19 in 20 arrivals, which needs more buffer?

> [!check]- Answer & Why  
> **Q, by a wide margin.** Q is late 15% of the time. Covering 19 in 20 allows only 5% to miss, so you must plan for some of those 12-day delays, which takes about 12 days of buffer. P is late far more often, but 1 day of buffer covers it. The higher on-time score belongs to the more expensive carrier here.

### First-Principles Mechanism & Misconceptions

#### Why the average fails

The costs of being early and late are lopsided. An early box costs some storage and carrying money. A late box can leave a production line with nothing to assemble. A box that arrives three days early next month cannot feed the line today.

An average adds early and late days together so they cancel on paper. They cancel in the warehouse only if you **already hold stock** to bridge the gap.

```mermaid
flowchart TD
    A["Disruptions and queues on a lane"] --> B["Longer late tail"]
    B --> C["More planning days for the same coverage"]
    C --> D["More buffer stock"]
    D --> E["Higher carrying cost"]
    B --> F["Shipments beyond planning days"]
    F --> G["Emergency freight or shortage"]
    E --> H["Higher total cost of ownership"]
    G --> H
```

#### Misconception 1: "The average transit time is enough to plan supply"

> [!question] Predict  
> A planner orders lead frames on Lane B exactly 30 days before they are needed, with no spare stock. "30 is the average, so it evens out." How often does the line run short?

> [!check]- Refute and Repair  
> **4 times in 20**, by 9 to 12 days each. The 14 early arrivals do not remove any of those shortages unless earlier stock was kept to cover them.
>
> **Repair:** ask for the spread of transit times. Choose a coverage level, then plan from the matching number of days.

#### Misconception 2: "The mode that is faster on average is the safer one"

> [!question] Predict  
> A rail-plus-sea route averages 22 days, 8 days faster than Lane A. Its 20 shipments: 14 took 18 days, 2 took 22, 2 took 34, and 2 took 38. To cover 18 in 20, do you order earlier or later than on Lane A?

> [!check]- Refute and Repair  
> **Earlier.** You need 34 planning days, against 31 for Lane A. The buffer is 34 − 22 = 12 days, against 1 day. Two shipments still miss.
>
> **Repair:** speed describes the middle of the record. Safety against late arrival depends on the late side. A faster mode can be safer, but you have to check.

#### A contract dispute: who pays for the late tail?

The plant bought **CIF Rotterdam**. A canal blockage holds the ship, the plant flies in replacement frames, and it sends the seller the bill.

> [!question] Who is likely to bear the cost?  
> Use what you know about CIF and cargo insurance.

> [!check]- Answer & Why  
> **Usually the buyer**, unless the sales contract says more. Under CIF, risk passes when the goods are on board at origin. The seller pays carriage to Rotterdam, but paying for the journey is not promising an arrival date. Standard cargo insurance clauses also generally exclude loss caused by delay.
>
> A contract can add a delivery date and a penalty. Without such protection, the buyer's buffer is what absorbs the late tail.

#### Where the rule stops

- **Short records miss rare, severe events.** Twenty quiet shipments do not show that a canal closure or port strike cannot happen.
- **Old records can mislead.** A new season, route or carrier can change the spread.
- **Cheap, small parts change the answer.** A large buffer of them may cost little, so a cheaper erratic lane can still win. Run the ledger.

### Contrasting Cases

Each case below covers 18 in 20.

| Case | Average | Planning days | Buffer | What it shows |
| --- | --- | --- | --- | --- |
| Steady sea (Lane A) | 30 | 31 | 1 | Slow but dependable |
| Rail plus sea | 22 | 34 | 12 | Faster on average, worse late case |
| A dependable air service | 5 | 6 | 1 | Faster **and** as dependable |
| **Non-example:** a slow sailing taking 45 days every time | 45 | 45 | 0 | Long is not the same as variable |

The air case matters: the lesson is not "slow is safe". The non-example ties up a lot of money in transit and may need buffer for other reasons, such as having to forecast further ahead. It needs none for transit variability.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, explain why two lanes with equal averages can need different buffers.

> [!check]- Answer & Why  
> Buffer protects against arrivals later than planned. The average lets early and late days cancel, so it hides how far the late shipments stretch. A longer late tail raises the planning days needed for the same coverage, and more shipments or bigger gaps may call for rescue freight. A full answer links **late tail → planning days → buffer and rescues → cost**.

> [!question] 2. Discrimination  
> At the same coverage level: Lane X averages 12 days with 13 planning days. Lane Y averages 10 with 19. Lane Z takes exactly 25 every time.
>
> Which needs the most buffer? Which ties up the most money in goods, if you pay at dispatch?

> [!check]- Answer & Why  
> **Y needs the most buffer:** 9 days, against 1 for X and 0 for Z. **Z ties up the most money:** 25 days of goods, against 19 for Y and 13 for X. Z's cost comes from a long average, not from unreliability. The two problems need different fixes.

> [!question] 3. Novel transfer: a reshoring proposal  
> A manager proposes **reshoring** (moving supply back to the home country). The current overseas lane averages 30 days with 33 planning days. For the domestic supplier, 16 of 20 orders arrived in 4 days and 4 took 24 days, because it waited on an imported resin.
>
> The proposal says: "It averages 8 days, so plan on 8 and drop the buffer." Evaluate this at 18 in 20 coverage.

> [!check]- Answer & Why  
> The average is correct: (16 × 4 + 4 × 24) ÷ 20 = 8. The plan is not. Planning on 8 days leaves **4 orders in 20 late by 16 days**.
>
> Covering 18 in 20 takes **24 planning days**, so the buffer is **16 days**, compared with 3 days overseas. Total committed days still fall from 33 to 24, so reshoring may still help. It has not removed the late tail, which now sits one tier further back, at the resin supplier's import. A fair evaluation also compares unit price, freight and the rest of the TCO ledger.

> [!question] 4. Spiral link: counting and the Suez  
> You buy the same chip material from two suppliers. Each was late in 2 of the last 20 weeks, and it was the **same 2 weeks**, because both ship through one canal. In how many of those late weeks could the second supplier's shipment have covered the first? What should you check before calling dual sourcing safe?

> [!check]- Answer & Why  
> **In none of them.** Counting the weeks shows that both were late together. Two supplier names did not give two independent routes, and one chokepoint supplied both late tails. Check whether they share routes, ports or lower-tier suppliers. As with the Suez blockage, also check for delays that continue after the passage reopens. And 2 in 20 is only a short record, not a fixed true chance.

### Retention Anchors

**Primitives**

- **Transit-time variability:** the spread of actual transit times on one lane.
- **Planning for the late case:** plan from the days that cover your chosen share of shipments.
- **Schedule reliability:** the share of vessel arrivals on time. Pair it with how late the late ones are.

**Causal edges**

- Longer late tail → more planning days → more buffer → higher carrying cost.
- Arrivals beyond planning days → rescue freight or shortage.
- A shared chokepoint → suppliers late at the same time.

**Refuted**

- "The average is enough." Early days on paper do not fill an empty shelf.
- "Faster on average means safer." Check the late side.
- "Cheapest freight means lowest TCO." Add buffer and rescue costs.
- "Two suppliers, or a domestic one, remove the risk." Trace what they depend on.

**One-line test for any lane:** *How late can it plausibly be, how often, and what will that cost me?*

## Shock Response: Wait, Reroute, or Air-Bridge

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

## Chapter 4 Synthesis: Sea, Air, Rail, Road: Buying Time by the Kilogram

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Need date and deadline"] --> B["Modes that can meet it, door to door"]
    C["Packed weight and volume"] --> D["Chargeable weight"]
    D --> E["Freight bill for each mode"]
    E --> F["Air premium per actual kg"]
    B --> G["Door-to-door days saved"]
    F --> H["Break-even value per kg"]
    G --> H
    I["Carrying rate"] --> H
    H --> J["Routine mode choice"]
    K["Goods value per actual kg"] --> J
    B --> L["Transit-time variability"]
    L --> M["Planning days and buffer stock"]
    J --> N["Total cost: freight, carrying, rescue"]
    M --> N
    O["Shared chokepoint"] --> P["Disruption"]
    P --> Q["Gap from stock-out to usable arrival"]
    M --> Q
    Q --> R{"Compare wait, reroute, air-bridge"}
    D --> R
    S["Lost margin and penalties"] --> R
```

Read it as three questions:

1. **What does the move cost?** Space or scale sets the bill.
2. **Is speed or predictability worth paying for?** Compare value per kg, then add the cost of lateness.
3. **What if it breaks?** Size the response to the gap.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if confused |
| --- | --- | --- | --- |
| **Actual vs. volumetric weight** | The cargo is dense, so scale weight is larger | The cargo is bulky, so volumetric weight is larger | Underestimating the bill |
| **Value per kg vs. total shipment value** | Choosing a mode with the break-even test | Judging how much money is at stake | Flying a large but low-density-value order |
| **Break-even value vs. gap test** | Planning a routine mode choice | Responding to a looming stockout | Ignoring lost margin in a crisis |
| **Average transit vs. planning days** | Describing typical performance, or estimating average goods in transit | Deciding when to order and how much buffer to hold | Stock runs out on late shipments |
| **Schedule reliability vs. transit-time variability** | Asking how often vessels arrive on time | Asking how widely your door-to-door times spread | Missing how late the late ones are |
| **Original due date vs. stock-out date** | Tracking the carrier's delay | Sizing the shortage | Flying units for days already covered |
| **FCL vs. LCL** | Volume justifies renting the whole box | A shared box is cheaper and extra handling is acceptable | Paying for empty space, or overlooking handling time and fees |
| **Different suppliers vs. different routes** | Protecting against one factory failing | Protecting against one port or passage closing | Both "backups" stop together |

### Interleaved Practice Set

Assume all figures are illustrative. Try each one before opening the answer.

> [!question] Problem 1: The 21-day shortcut  
> Goods are worth USD 200 per actual kg. The carrying rate is 30% per year. Air costs USD 4 more per actual kg.
>
> Sea takes 2 days for pickup, 4 days waiting at port, 22 days sailing and 5 days for clearance and delivery. Air takes 7 days door to door.
>
> A colleague says, "Flying saves 21 days, so stay with sea." Are they right? Assume both modes meet the deadline.

> [!check]- Answer & Why  
> **No.** They compared 22 sailing days with about 1 flying day.
>
> - Door-to-door sea time is 2 + 4 + 22 + 5 = 33 days.
> - Days saved are 33 − 7 = **26**.
> - The break-even value is (365 × 4) ÷ (0.30 × 26) ≈ **USD 187 per kg**.
>
> The goods are worth USD 200 per kg, so **air wins** in this cost ledger. With 21 days, the threshold would be about USD 232 and the decision would wrongly flip to sea.
>
> The margin is small, so check the estimates and each mode's variability before committing.

> [!question] Problem 2: The expensive cartons  
> A USD 40,000 order weighs 200 kg and fills 1.8 m³. Air costs USD 5 per chargeable kg, using a divisor of 6,000 cm³/kg. Sea LCL costs USD 300 in total.
>
> Both prices are all-in and door to door. Air saves 30 days, the carrying rate is 25%, and both meet the deadline with the same buffer. Which mode do you choose?

> [!check]- Answer & Why  
> **Choose sea.**
>
> - Volumetric weight is 1.8 × 1,000,000 ÷ 6,000 = **300 kg**, which exceeds the 200 kg actual weight.
> - The air bill is 300 × 5 = USD 1,500.
> - The premium is 1,500 − 300 = USD 1,200, or **USD 6 per actual kg**.
> - The break-even value is (365 × 6) ÷ (0.25 × 30) = **USD 292 per kg**.
> - The goods are worth 40,000 ÷ 200 = **USD 200 per kg**.
>
> The value is below the threshold. USD 40,000 sounds large, but the total does not decide the mode here.

> [!question] Problem 3: "Fly a thousand"  
> You hold 600 units and use 50 per day. The delayed sea shipment will be usable in 20 days. Each lost unit of production costs USD 30 in margin, with no recovery.
>
> The supplier can air-ship units that arrive in 5 days. A carton holds 20 units, weighs 16 kg and fills 0.15 m³. The divisor is 6,000. Air costs USD 6 per chargeable kg plus a USD 500 fixed fee. Count freight and fee as the only added costs.
>
> Your manager says, "Fly 1,000." What do you recommend?

> [!check]- Answer & Why  
> **Fly 400 units.**
>
> - Stock lasts 600 ÷ 50 = 12 days, so air arrives in time.
> - The gap is 20 − 12 = 8 days, or **400 units**, which is 20 cartons.
> - Each carton's volumetric weight is 25 kg, which exceeds its 16 kg actual weight.
> - The cost is (20 × 25 × 6) + 500 = **USD 3,500**.
> - The margin protected is 400 × 30 = **USD 12,000**.
> - The net benefit is **USD 8,500**.
>
> The other 600 units would add USD 4,500 in freight and prevent no shortage during this gap.

> [!question] Problem 4: The faster lane  
> You use 20 units per day, each worth USD 50. The carrying rate is 25%.
>
| Lane | Average transit | Days covering 95% of shipments | Extra freight per year |
| --- | --- | --- | --- |
| A | 30 days | 45 days | None |
| B | 33 days | 37 days | USD 1,200 |
>
> Which lane looks cheaper? Assume steady demand, and that the supplier owns the goods until arrival.

> [!check]- Answer & Why  
> **Lane B**, despite being slower on average and charging more freight.
>
> - Planning for A takes 45 − 37 = 8 more days of cover.
> - That is 8 × 20 = 160 extra units, worth USD 8,000.
> - Carrying them costs 8,000 × 0.25 = **USD 2,000 per year**.
> - B costs USD 1,200 more in freight, so it comes out **USD 800 per year ahead**.
>
> Both lanes still have 5% of shipments beyond the planning days. Ask how late those are and what rescuing them costs.

### Novel Transfer Challenge

> [!question] The island solar installer  
> Your crews install 5 home solar systems per day. Each system needs one inverter and one rail set, and earns USD 600 in margin. If work stops, 40% of the affected jobs can be recovered later at no extra cost.
>
> You have 30 inverters and 80 rail sets. A port closure means your sea shipment of both will be usable in 14 days.
>
> - A second inverter supplier offers a sea order, but it passes through the same port.
> - Inverters can be flown in, arriving in 4 days. Each packed inverter weighs 20 kg and fills 0.06 m³.
> - Air uses a divisor of 6,000 and costs USD 7 per chargeable kg, plus a USD 400 fixed fee.
>
> **a)** What do you do now?  
> **b)** What changes if the sea shipment slips to day 20?

> [!check]- Answer & Why  
> **a) Air-bridge 40 inverters, and no rail sets.**
>
> - Inverters last 6 days and rail sets last 16 days.
> - The inverter gap is 14 − 6 = 8 days, or **40 units**.
> - Volumetric weight is 10 kg per inverter, so the **20 kg actual weight** sets the bill.
> - The cost is (40 × 20 × 7) + 400 = **USD 6,000**.
> - Lost margin per stopped day is 5 × 600 × 60% = USD 1,800.
> - The loss avoided is 8 × 1,800 = **USD 14,400**, for a net benefit of **USD 8,400**.
>
> The second supplier is not a dependable fix because it shares the closed port.
>
> **b) Both parts now matter.**
>
> - The inverter gap grows to 14 days, or **70 units**.
> - Rail sets run out after day 16, leaving a 4-day gap, or **20 sets**.
> - Flying inverters for days 17 to 20 is useless without the matching rails.
>
> Price the rail sets' chargeable weight and lead time, then test the extra 4 days using **both** parts' air costs. Also check whether a reroute could deliver sooner or for less.
>
> Set the decision point early enough that rail sets can still arrive before day 16.


# Make, Buy, or Partner

## Dreamliner: Delegating Too Much, Too Far

## Dreamliner: Delegating Too Much, Too Far

### Advance Organizer

This unit opens **Make, Buy, or Partner**. So far you have followed goods through tiers, shipped them, and priced them. Now the question is **which jobs your own firm should do at all**.

The case is Boeing's 787 Dreamliner, a wide-body airliner. By the end, you should be able to look at a plan to hand work to suppliers and say where the delay and rework are likely to appear.

Two refreshers:

- **Firms, flows, and tiers:** a tier 1 supplier sells to you directly, tier 2 sells to tier 1, and goods, money, and information pass between them.
- **The missing chip:** a small part several tiers down can stop a whole car line, often before the carmaker sees the problem coming.

> [!question] Entry Prediction  
> An aircraft maker hires a partner to design and build a whole section of the plane's body. The partner also picks and manages its own suppliers. A small-parts supplier two levels below the partner runs short.
>
> Where is the aircraft maker most likely to feel the full damage?
>
> - **A.** At the small-parts supplier, right away
> - **B.** Inside the partner, which absorbs and fixes it
> - **C.** On the aircraft maker's own assembly line, well after it began

> [!check]- Answer & Why  
> **C.** The shortage starts far down the chain, but the aircraft maker needs the finished section. News passes up through two firms, each of which may hope to recover before reporting it. The section then arrives late or unfinished at the place where everything must fit together.
>
> A is wrong because the aircraft maker has no direct link to that supplier. B is wrong because a partner can absorb its own costs but cannot absorb your missed delivery.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a plane that arrives in pieces

Airbus had never handed outside firms the design or manufacture of its main airframe (the plane's structure). With the 787, Boeing did both. For example, Vought built the rear of the body in South Carolina, Alenia a middle part in Italy, and Spirit AeroSystems the nose in Kansas. [technologyreview](https://www.technologyreview.com/2010/02/23/92173/reinventing-the-commercial-jet/amp/)[technologyreview](https://www.technologyreview.com/2010/02/23/92173/reinventing-the-commercial-jet/)

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![An airliner separated into nose, middle and rear sections. Warning markers sit at each joint, and increasingly faint supplier factories trail behind each section.](Attachments/ch05_it01_v1.jpg)
*Schematic, not the exact 787 work split: each partner owns a section, but the sections must work as one aircraft at the joints.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

In the picture, each **section** has one builder, but each **joint** has at least two. **Hidden sub-suppliers** feed every section, and it all meets at **final assembly**.

A joint is more than rivets. Wires, air ducts, software, and data must also match across it.

#### Representational: who does what, and who sees what

The **make-or-buy boundary of the firm** is the line between jobs you do with your own people and jobs you buy from others. It is drawn job by job, not once for the whole product.

| Job for one body section | Buying a part (simplified) | 787-style work package (simplified) |
| --- | --- | --- |
| Design the details | Mostly buyer | Partner |
| Build the structure | Supplier | Partner |
| Install wiring and ducts | Often buyer | Largely partner |
| Choose and manage lower suppliers | Shared or buyer | Mostly partner |
| Join the sections | Buyer | Buyer |

```mermaid
flowchart LR
    subgraph hidden["Mostly out of the buyer's view"]
        T3["Tier 3: small parts"]
        T2["Tier 2: units and subassemblies"]
    end
    subgraph seen["Buyer deals directly"]
        T1["Tier 1 partner: designs and builds a section"]
        B["Buyer: joins all sections"]
    end
    T3 -->|parts| T2
    T2 -->|units| T1
    T1 -->|section, late or unfinished| B
    T3 -.->|delayed news| T2
    T2 -.->|filtered news| T1
    T1 -.->|late report| B
```

Solid arrows are goods. Dashed arrows are information, which must climb the same ladder.

#### Abstract: the invariant rule

> **Delegating a job moves the work, not all of its consequences. Trouble tends to surface where pieces must join, after a delay, as lateness and rework.**

Three new terms let you apply the rule:

| Term | Plain meaning | Question to ask |
| --- | --- | --- |
| **Interface and integration risk** | Pieces built separately may not fit or work together (an *interface* is where they meet) | What must match, and when is it first tested together? |
| **Supplier capability gap** | The job needs more skill or capacity than the supplier has | Has this supplier done *this exact job* before? |
| **Lost visibility into delegated sub-tiers** | You no longer see who makes what below tier 1, or how well | Who checks tier 2 and tier 3, and how would I know? |

### First-Principles Mechanism & Misconceptions

#### Why the trouble lands on the assembly line

1. **The product needs every section.** Four good sections and one missing section make zero deliverable planes.
2. **Fit is proven only together.** Each partner can check its own piece, but some mismatches appear only when pieces meet.
3. **Unfinished work moves downstream.** Jobs left undone travel with the section (called *traveled work*) to a line that may lack the parts, drawings, or people to do them.
4. **News is slow.** Each tier adds its own detection and response lag.

The 787 showed this pattern. A shortage of fasteners (rivets and bolts) forced partners to fit temporary ones, which then caused trouble in Boeing's final assembly plant in Everett, Washington. [heraldnet](https://www.heraldnet.com/business/boeing-takes-787-supplier-vought-under-its-wing)

The capability gap was visible too. At the South Carolina sites, many workers came from outside aerospace, and poor workmanship led to slow fixes. Partners' design engineers also had not traditionally coordinated designs across several supply tiers. [flightglobal](https://www.flightglobal.com/rude-awakening-for-dream-factories/80099.article)[designnews](https://www.designnews.com/materials-assembly/whats-causing-huge-delays-boeing-787-dreamliner)

The first delivery, in 2011, was more than three years late. Outsourcing was not the only cause: the plane also used new composite materials (carbon fibre set in resin), and the fastener shortage affected the wider industry. [supplychainbrain](https://www.supplychainbrain.com/articles/11414-blame-suppliers-for-delays-in-delivery-of-boeings-nightmareliner)

#### A puzzle: how much was bought?

Boeing said it bought 65 percent of the 787 airframe, comparable to its earlier 777. Other accounts give different figures. Still, the lesson is that **the percentage bought tells you too little**. Check *which jobs* moved: making a part is different from designing it, completing it, and managing everyone beneath it. [NBC News](https://www.nbcnews.com/id/wbna41175764)

#### When delegating works well

Delegation is much safer when the interface is stable and written down, the piece can be fully tested alone, the supplier has done the job before, and you can still check inside its chain. Risk climbs when you change many of these at once: new design, new material, new supplier role, new factory.

#### Misconception 1: "Outsourcing transfers the risk to the supplier"

> [!question] Predict  
> A contract says a partner gets paid only when it delivers, and pays a penalty if late. The partner is six months late. Has the buyer's risk moved to the partner?

> [!check]- Answer & Why  
> **Only part of it.** The partner may lose payments and pay a penalty. The buyer still has an idle line, unhappy customers, and money tied up in the other sections. A penalty moves some money. It does not produce the missing section.

**Refute.** Boeing's partnership did not keep the problem at the partners. Boeing sent its own engineers to work with suppliers, and in 2009 agreed to acquire Vought's South Carolina operation. [supplychainbrain](https://www.supplychainbrain.com/articles/6023-building-boeings-dreamliner-why-all-the-delays)[carlyle](https://www.carlyle.com/media-room/news-release-archive/boeing-announces-agreement-acquire-vought-operations-south-carolina)

**Repair.** Name the risk before saying it moved. You know this from Incoterms: a rule such as FCA moves the risk of **loss or damage to goods** at a stated point. It says nothing about whether a fuselage section was correctly designed or fully wired. A supplier contract likewise moves only the consequences it names, and only as far as the supplier can actually pay.

#### Misconception 2: "A detailed contract replaces technical oversight"

In January 2013, a battery caught fire on a parked 787. The chain of delegation was: Boeing hired Thales to design the electrical power conversion system, and Thales hired GS Yuasa to make the batteries. [CBS News](https://www.cbsnews.com/losangeles/news/ntsb-points-to-battery-defect-in-boeing-787-fire)

> [!question] Predict  
> Boeing gave Thales written requirements. How often do you think Boeing had audited the battery maker before the fire? (An *audit* is a first-hand check of how work is actually done.)

> [!check]- Answer & Why  
> **Not at all.** The US National Transportation Safety Board (NTSB) reported that Boeing had performed no audits of GS Yuasa before the fire and relied on Thales to oversee it. [flightglobal](https://www.flightglobal.com/news/articles/ntsb-787-battery-report-details-quality-concerns-at-406632/)

**Refute.** After the fire, Boeing found 17 cases where GS Yuasa or Thales had not met its requirements. The requirements existed, but meeting them had not been assured. The NTSB also faulted the safety assessment and regulatory oversight, so supplier management was one part of the failure. [flightglobal](https://www.flightglobal.com/news/articles/ntsb-787-battery-report-details-quality-concerns-at-406632/)

**Repair.** A contract states what **should** happen. Tests, audits, and on-site engineers find out what **does** happen. You need both.

### Worked Example: the cheaper bid

A shipyard needs a *deckhouse block*, the section of a ship holding the crew's rooms. All figures are illustrative. A day of yard delay costs $100,000.

- **Option A:** a supplier builds to the yard's own drawings. Price $10.0M, oversight $0.3M. A serious misfit happens in 1 of 10 such projects, costing 20 delay days plus $0.5M rework.
- **Option B:** a partner designs and builds the whole block. Price $9.0M, oversight $0.2M. A serious misfit happens in 4 of 10, costing 40 delay days plus $1.0M rework.

**Step 1: cost one bad event**, because the price tag leaves it out.

- A: $20 \times 0.1 + 0.5 = 2.5$ ($M)
- B: $40 \times 0.1 + 1.0 = 5.0$ ($M)

B is worse when it fails because more unfinished work and design questions arrive at the yard.

**Step 2: weight by frequency**, to get the expected cost.

- A: $0.1 \times 2.5 = 0.25$
- B: $0.4 \times 5.0 = 2.0$

**Step 3: build the TCO (total cost of ownership) ledger.**

| $M per block | A | B |
| --- | --- | --- |
| Price | 10.0 | 9.0 |
| Oversight | 0.3 | 0.2 |
| Expected misfit cost | 0.25 | 2.0 |
| **Total** | **10.55** | **11.2** |

**Step 4: decide.** B's price is $1.0M lower, but its total is $0.65M higher. **The lowest price was not the lowest total cost.** Also check the late case: a bad B project costs 40 days, twice as long as a bad A project.

> [!question] Faded Example: your turn  
> **Option C** is Option B plus yard engineers stationed at the partner. Oversight rises to $0.7M, and misfits fall to 2 of 10. The cost of one bad event stays $5.0M.
>
> 1. What is C's total?
> 2. How low must the misfit frequency be for C to tie with A?

> [!check]- Answer & Why
>
> 1. $9.0 + 0.7 + (0.2 \times 5.0) = 10.7$, so $10.7M. Oversight helps a lot compared with B, but C still costs more than A.
> 2. Set $9.0 + 0.7 + 5.0p = 10.55$. Then $5.0p = 0.85$ and $p = 0.17$, about 17 in 100.
>
> The decision turns on whether on-site engineers can really get misfits below that level. That is a question about the partner's capability, which the price cannot answer.

### Contrasting Cases

| Case | Who does the work | What happens at the interface | Lesson |
| --- | --- | --- | --- |
| **787 sections** | Outside partners, with broad design and supplier duties | Late and unfinished work reaches final assembly | Several jobs delegated at once expose gaps |
| **Airbus A380 wiring** (mid-2000s) | Mostly Airbus's own sites | Sites used incompatible design software versions, and wiring did not fit, causing long delays | Owning the work does **not** remove interface risk |
| **Standard shipping container** (contrast: low integration risk) | Many independent makers | Corner fittings and sizes follow a shared standard, so boxes fit ships and cranes built by others | Buying outside can be low-risk when the interface is settled |
| **787 battery** | Supplier's supplier | A weakness two tiers down was not caught before service | You cannot manage what nobody is checking |

**Bringing work closer is not an automatic fix.** Vought's plant was in the United States, yet Vought had admitted it was among the weakest of the 787 suppliers. Location can shorten travel and ease visits, but it does not give a factory skills it lacks. The same applies to *reshoring*, meaning moving work back to the home country. [heraldnet](https://www.heraldnet.com/business/boeing-takes-787-supplier-vought-under-its-wing)

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, explain why a shortage at tier 3 can show up as rework on the buyer's own assembly line.

> [!check]- Answer & Why  
> The buyer sees tier 3 only through tiers 2 and 1, so news arrives late and may be incomplete. The partner may ship an unfinished section or use temporary parts. Final assembly is where the section is needed and fit is tested, so the missing work must be done there, often with the wrong tools and information.

> [!question] 2. Discrimination  
> A boat builder buys (a) a standard pump with published dimensions, tested by its maker, and (b) a new engine room module that a supplier will design, wire, and fill using suppliers it chooses. Which carries more integration risk? Is price the deciding clue?

> [!check]- Answer & Why  
> **(b).** It has many interfaces (pipes, power, controls, structure), a new design, several delegated jobs, and hidden sub-tiers. The pump has a small, settled interface. Price is not the clue: an expensive standard item can carry less integration risk than a cheap custom one.

> [!question] 3. Novel transfer  
> A medical-scanner maker buys a complete control cabinet from an experienced overseas partner. A manager proposes switching to a domestic firm that has made metal cabinets but never designed the electronics or software. He says, "Closer to home means lower risk." Evaluate, and name two things you would require before agreeing.

> [!check]- Answer & Why  
> The claim does not follow. Shorter transit may cut lead time, pipeline stock, and some disruption exposure. But the new firm has a clear capability gap, the cabinet has interfaces to the rest of the scanner, and its chip suppliers may be unchanged or unknown.
>
> Reasonable requirements include: a tested prototype joined to a real scanner before full orders; named tier 2 suppliers with audit access; your own engineers on site; an interface specification with a named owner; and a TCO ledger including delay and rework. Any two that address capability, interfaces, or visibility are sound.

> [!question] 4. Spiral link: the missing chip  
> What do the missing car chip and the 787 battery or fastener troubles share? What differs?

> [!check]- Answer & Why  
> **Shared:** a problem deep in the chain reached a buyer with limited sight of it, and a low-level item affected something far more valuable.
>
> **Different:** the chip crisis was largely about supply *not being available*, worsened when cancelled orders led capacity to be reallocated. The 787 adds delegated design and completion, so parts could also be *unfinished, mismatched, or poorly checked*. Securing more quantity would not repair a design or workmanship problem.

### Retention Anchors

**Primitives**

- **Make-or-buy boundary:** decided job by job (design, build, complete, manage sub-suppliers, join).
- **Interface and integration risk:** good pieces can still fail to work together.
- **Capability gap:** the job asks for more than the supplier has shown it can do.
- **Lost sub-tier visibility:** delegation can remove your view below tier 1.

**Causal edges**

- More jobs delegated at once → more places for gaps to hide
- Capability gap → unfinished or faulty work → rework at the joining point
- Weak sub-tier visibility → late detection → less time to respond

**Refuted**

- "Outsourcing transfers the risk." Some costs move, but your missed deliveries stay with you.
- "A detailed contract replaces oversight." Requirements must be verified.
- "The lowest price is the lowest cost." Delay, rework, and oversight belong in TCO.
- "In-house or domestic means safe." Interfaces and capability still decide.

The next unit looks more closely at the cost case for making or buying.

Sources:

- [MIT Technology Review: Reinventing the commercial jet](https://www.technologyreview.com/2010/02/23/92173/reinventing-the-commercial-jet/amp/)
- [FlightGlobal: Rude awakening for dream factories](https://www.flightglobal.com/fleets/2008/05/rude-awakening-for-dream-factories/)
- [FlightGlobal: NTSB 787 battery report details quality concerns](https://www.flightglobal.com/news/articles/ntsb-787-battery-report-details-quality-concerns-at-406632/)
- [CBS News: NTSB points to battery defect](https://www.cbsnews.com/losangeles/news/ntsb-points-to-battery-defect-in-boeing-787-fire)
- [NBC News: A wing and a prayer, outsourcing at Boeing](https://www.nbcnews.com/id/wbna41175764)
- [HeraldNet: Boeing takes 787 supplier Vought under its wing](https://www.heraldnet.com/business/boeing-takes-787-supplier-vought-under-its-wing)
- [Boeing announcement of the Vought acquisition](https://www.carlyle.com/media-room/news-release-archive/boeing-announces-agreement-acquire-vought-operations-south-carolina)
- [Design News: What's causing huge delays for the 787](https://www.designnews.com/materials-assembly/whats-causing-huge-delays-boeing-787-dreamliner)
- [SupplyChainBrain: Building Boeing's Dreamliner](https://www.supplychainbrain.com/articles/6023-building-boeings-dreamliner-why-all-the-delays)
- [SupplyChainBrain: Economist summary of 787 delays](https://www.supplychainbrain.com/articles/11414-blame-suppliers-for-delays-in-delivery-of-boeings-nightmareliner)

## The Cost Case: Relevant Cost and Break-Even Volume

## The Cost Case: Relevant Cost and Break-Even Volume

### Advance Organizer

**Goal.** Find the yearly volume at which making a part yourself costs the same as buying it, then say what that number leaves out.

**Use this procedure when** someone proposes to outsource a part, bring one back in-house, or *reshore* it (move production back to the home country), and you can estimate the costs of both options.

**What you bring with you:**

- **Fixed, variable, and sunk:** fixed cost stays level as volume changes, variable cost rises with each unit, and sunk cost is already spent and cannot be recovered.
- **Cheapest price, costliest supplier:** the lowest quote can carry the highest total cost of ownership (TCO) once freight, stock, quality, and other costs are counted.
- **Dreamliner:** Boeing delegated large design-and-build packages for the 787, and integration problems and poor sight of lower tiers contributed to years of delay.
- **One unknown:** you can rearrange an equation to solve for a single missing value.

**The scene.** A company builds monitors for refrigerated shipping containers. Each monitor needs a controller circuit board, which the company assembles itself. A *contract assembler* (a firm that builds products to another company's design) in Penang offers to supply the board for $34. The company's own accounting sheet says each board costs $45 to make.

> [!question] Entry Prediction  
> The company needs 40,000 boards a year. It buys at $34 instead of making at $45. Does its total yearly cost fall by $440,000, fall by less, or rise? Which lines inside the $45 would you want to inspect first?

> [!check]- Answer & Why  
> With the figures below, total cost **rises by $300,000**. Two errors produce the apparent saving. The $45 includes charges that continue even if the company stops making boards. The $34 omits costs that the company starts paying once it buys. The worked example traces both.

### Conceptual Why + Worked Example

#### Why only some costs count

A decision can only change what happens from now on. So a cost belongs in the comparison only if it **differs between the options**.

Such a cost is a **relevant cost**, also called an **avoidable cost** when choosing one option lets you escape it. Apply the test to every line of the accounting sheet.

```mermaid
flowchart TD
    A["Take one cost or benefit"] --> B{"Already spent and<br/>unrecoverable?"}
    B -- Yes --> S["Sunk: leave it out"]
    B -- No --> C{"Different between make<br/>and buy in this period?"}
    C -- No --> U["Unavoidable or shared:<br/>leave it out"]
    C -- Yes --> D{"Rises with each unit?"}
    D -- Yes --> V["Add to per-unit cost v"]
    D -- No --> F["Add to yearly fixed cost F"]
```

Two accounting terms matter here:

- **Overhead** is cost that supports many products at once, such as the building or the plant manager. *Allocating* it means dividing it among products on paper.
- **Depreciation** is a past purchase price spread over several years on the books. It is not a new payment.

#### Step 1: Sort the make side

All figures are illustrative, cover one year, and ignore tax.

| Line on the accounting sheet | Per board | Per year | Sort | Reason |
| --- | --- | --- | --- | --- |
| Chips and bare board | $18 | $720,000 | Per-unit | No boards, no purchase |
| Direct labor | $6 | $240,000 | Per-unit | Assume these hours stop being paid |
| Power and solder | $2 | $80,000 | Per-unit | Used board by board |
| Line lease and dedicated supervisor | $6 | $240,000 | Fixed | Both can be ended if you buy |
| Depreciation on a test station bought 3 years ago | $5 | $200,000 | **Sunk** | Money already spent; assume no resale value |
| Share of factory overhead | $8 | $320,000 | **Unavoidable** | Building and managers remain |
| **Total** | **$45** | **$1,800,000** |  |  |

So the per-unit make cost is $v_m = 18+6+2 = \$26$, and the avoidable fixed cost is $F_m = \$240{,}000$.

**"We invested in that test station, so we should keep using it."** The purchase price is gone under both choices, so it cannot favor either one.

#### Step 2: Build the buy side from landed cost

The quote is **FCA supplier's dock, Penang**. The assembler clears the goods for export and hands them to your carrier. From that point you bear the transit risk and pay the main freight and import costs.

| Buy cost per board | Amount | Reason |
| --- | --- | --- |
| Quoted price | $34.00 | Paid to the assembler |
| Freight and cargo insurance | $1.50 | Yours under FCA |
| Import duty (assumed 2% of price) | $0.68 | Rate and value basis vary by country and product |
| Carrying cost: $34 \times 25\% \times 35/365$ | $0.82 | 35 extra days of in-transit and buffer stock |
| Expected cost of poor quality | $1.00 | Rework and failures |
| **Per-unit buy cost, $v_b$** | **$38.00** |  |

Buying also creates a yearly fixed cost. Supplier management and incoming inspection cost $40,000. A $60,000 one-time onboarding cost spread over three years adds $20,000. So $F_b = \$60{,}000$.

#### Step 3: Set the two totals equal

The **break-even volume**, $Q^*$, is the number of units per year at which both options have the same total relevant cost.

$$
F_m + v_m Q^* = F_b + v_b Q^*
$$

Collect the $Q^*$ terms on one side:

$$
Q^* = \frac{F_m - F_b}{v_b - v_m}
$$

The top is the **extra fixed cost** of making. The bottom is what making **saves on each unit**. Break-even is the number of small savings needed to pay for the extra fixed cost.

$$
Q^* = \frac{240{,}000 - 60{,}000}{38 - 26} = \frac{180{,}000}{12} = 15{,}000 \text{ boards per year}
$$

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" width="100%" role="img" aria-label="Make versus buy break-even chart (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Make versus buy break-even chart (svg_diagram)</title>  
<text x="70" y="16" fill="currentColor" font-weight="bold">Yearly relevant cost, USD (svg_diagram)</text>  
<line x1="70" y1="330" x2="600" y2="330" stroke="currentColor" />  
<line x1="70" y1="330" x2="70" y2="28" stroke="currentColor" />  
<g fill="currentColor" text-anchor="end">  
<text x="62" y="334">0</text>  
<text x="62" y="259">400k</text>  
<text x="62" y="184">800k</text>  
<text x="62" y="109">1.2M</text>  
<text x="62" y="34">1.6M</text>  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="70" y="348">0</text>  
<text x="200" y="348">10,000</text>  
<text x="330" y="348">20,000</text>  
<text x="460" y="348">30,000</text>  
<text x="590" y="348">40,000</text>  
<text x="330" y="384">Boards per year</text>  
<text x="265" y="366" font-weight="bold">Q* = 15,000</text>  
</g>  
<line x1="70" y1="285" x2="590" y2="90" stroke="`#2f7ed8`" stroke-width="3" />  
<line x1="70" y1="318.75" x2="590" y2="33.75" stroke="`#d9741e`" stroke-width="3" stroke-dasharray="9 5" />  
<line x1="265" y1="211.9" x2="265" y2="330" stroke="currentColor" stroke-dasharray="3 4" />  
<circle cx="265" cy="211.9" r="5" fill="currentColor" />  
<text x="520" y="44" text-anchor="end" fill="`#d9741e`" font-weight="bold">Buy: 60k + 38Q (dashed)</text>  
<text x="590" y="160" text-anchor="end" fill="`#2f7ed8`" font-weight="bold">Make: 240k + 26Q (solid)</text>  
<text x="85" y="230" fill="currentColor">Buy is cheaper</text>  
<text x="390" y="245" fill="currentColor">Make is cheaper</text>  
</svg>

Making starts higher because of its fixed cost, but climbs more slowly. The lines cross at 15,000.

#### Step 4: Apply it to real demand, then check

At 40,000 boards:

|  | Keep making | Buy |
| --- | --- | --- |
| Relevant cost | $1,280,000 | $1,580,000 |
| Factory overhead (remains) | $320,000 | $320,000 |
| Test-station depreciation (already spent) | $200,000 | $200,000 |
| **Total on the books** | **$1,800,000** | **$2,100,000** |

Making saves $300,000. The last two rows are identical, so leaving them out changes nothing in the difference.

**"Outsource it and the $8 of overhead disappears."** It does not. The same $320,000 gets reallocated to other products, which then look more expensive. Count only the part of overhead that will actually stop being paid.

**Lowest unit price is not lowest TCO.** Using the $34 quote instead of the $38 landed cost would give $180{,}000/8 = 22{,}500$ boards, overstating the break-even by 7,500.

### Faded Example

A marine equipment maker molds its own sensor housings and needs 50,000 a year. A supplier quotes $6.50, FCA Ningbo.

| Item | Amount |
| --- | --- |
| Resin, labor, and power | $5.00 per unit |
| Molding press lease, cancellable without penalty | $90,000 per year |
| Mold tooling bought last year, no resale value | $20,000 depreciation per year |
| Allocated overhead that will continue | $150,000 per year |
| Rent another firm would pay for the space if vacated | $30,000 per year |
| Freight, insurance, duty, carrying, and quality when buying | $1.50 per unit |
| Supplier management when buying | $20,000 per year |

The rent is an **opportunity cost**: by continuing to make, you give up that income.

> [!question] Fill the missing steps
>
> - Sunk or unavoidable, so excluded: ______
> - $v_m = \$5.00$ and $v_b =$ ______
> - $F_m = 90{,}000 +$ ______, and $F_b = \$20{,}000$
> - $Q^* =$ ______
> - At 50,000 units, the cheaper option is ______ by ______.
> - If demand falls to 28,000, the choice ______.

> [!check]- Answer & Why
>
> - **Excluded:** the $20,000 tooling depreciation (sunk) and the $150,000 overhead (unavoidable).
> - $v_b = 6.50 + 1.50 = \$8.00$, because the comparison uses landed cost.
> - $F_m = 90{,}000 + 30{,}000 = \$120{,}000$. The forgone rent differs between options, so it is relevant even though no invoice shows it.
> - $Q^* = (120{,}000 - 20{,}000)/(8 - 5) \approx 33{,}333$ units.
> - At 50,000, **making** costs $370,000 and buying costs $420,000, so making saves $50,000.
> - At 28,000, the choice **flips to buying**: $244,000 against $260,000. Volume is now too low to pay for the extra fixed cost.
>
> Without the rent, you would get about 23,333 units and wrongly keep making at 28,000.

### Boundary Conditions & Failure Modes

#### When the formula misleads

Check which option has the higher fixed cost and which has the higher per-unit cost before reading the result.

| Make compared with buy | Conclusion |
| --- | --- |
| Higher fixed, lower per-unit | Buy below $Q^*$, make above it |
| Lower fixed, higher per-unit | Make below $Q^*$, buy above it |
| Higher fixed, higher or equal per-unit | Buy at every volume |
| Lower fixed, lower or equal per-unit | Make at every volume |

Also check these:

- **Capacity.** If more volume needs a second line, $F_m$ jumps. Recalculate for each capacity range.
- **Time horizon.** A lease that cannot be cancelled this year is unavoidable this year, but may be avoidable at renewal.
- **Resale value.** The old purchase price is sunk. Money you could get by selling the equipment *today* is relevant.
- **A fragile input.** In the board case, buying wins at 40,000 units if landed cost falls below $30.50. Test price, exchange rate, and demand before trusting one answer.

#### What the break-even number does not capture

**A risk-transfer dispute.** Suppose a container of boards is crushed at sea. The buyer asks the Penang assembler for free replacements. Under FCA, risk passed when the goods were handed to the buyer's carrier, so the buyer still owes for them. It must look to its cargo insurer, or to the carrier within its liability limits. The insurance premium is in $v_b$; weeks of stopped monitor production are not.

**Disruption on both sides.** You can add expected yearly loss to each option. Suppose buying carries a 1-in-10-year loss of $400,000, adding $40,000 a year. Making carries a 1-in-20-year plant loss of $600,000, adding $30,000.

$$
Q^* = \frac{270{,}000 - 100{,}000}{12} \approx 14{,}167
$$

This treats each loss as independent of volume. An average also hides severity: a company may be unable to survive the bad year even when the yearly average looks small.

| Comforting belief | Why it can fail |
| --- | --- |
| "Two assemblers mean we are safe." | If both depend on the same chip plant at tier 2, one fire there can stop both. The March 2021 fire at a Renesas plant in Japan showed how one chip site can disrupt customers further down the chain. |
| "Making it at home removes the risk." | Imported chips may still cross the same chokepoints, and your own single plant can stop. |
| "The cost gap settles it." | It may omit late deliveries, slow detection, integration problems, supplier capability gaps, lost sight of sub-tiers, or a supplier giving your capacity away after you cancel orders. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Pump impellers  
> A pump builder needs 8,000 impellers (the rotating part that pushes water) a year.
>
> **Make:** materials, labor, and power cost $40 per unit. A machining cell would be leased for $180,000 a year, with a dedicated technician at $60,000. The sheet also charges $25 per unit of continuing overhead. The cell would use an old lathe bought for $300,000, with no resale or other use.
>
> **Buy:** the FCA quote is $52. Other per-unit landed costs total $8. Supplier management costs $40,000 a year.
>
> Find $Q^*$, choose an option, and name two things your answer does not capture.

> [!check]- Answer & Why
>
> - Exclude the lathe (sunk) and the $25 overhead (unavoidable).
> - $v_m = 40$, $F_m = 240{,}000$, $v_b = 60$, $F_b = 40{,}000$.
> - $Q^* = 200{,}000/20 = 10{,}000$ units.
> - At 8,000, **buy**: $520,000 against $560,000 for making, a $40,000 saving.
> - Uncaptured risks could include supplier stoppage, late shipments, quality problems beyond the expected amount, exchange-rate movement if the quote is in a foreign currency, or demand rising above 10,000.

> [!question] Transfer: A reshoring proposal  
> A firm needs 80,000 power modules a year and now buys them from overseas. Landed cost is $22 per unit, plus $50,000 a year in supplier management.
>
> A proposal says to make them at home for $17 per unit, with $400,000 a year in new lease and staff costs. It adds: "We already paid $2 million for an empty building, so space is free, and reshoring removes our supply risk." The building could otherwise be rented for $100,000 a year. The home line would use the same imported chip from the same plant.
>
> Evaluate the proposal. What would have to be true for reshoring to be worthwhile despite the cost result?

> [!check]- Answer & Why
>
> - The $2 million is sunk. The $100,000 rent is relevant, so space is not free.
> - $F_m = 400{,}000 + 100{,}000 = 500{,}000$.
> - $Q^* = (500{,}000 - 50{,}000)/(22 - 17) = 90{,}000$ units.
> - At 80,000, **buying is cheaper**: $1,810,000 against $1,860,000. Ignoring rent gives a break-even of 70,000 and reverses the decision.
> - "Removes risk" is unsupported. The same chip chokepoint remains, and a home line adds its own stoppage risk. It may shorten transit for finished modules and change lead time.
> - Reshoring could be justified if it cuts expected yearly disruption cost by **more than $50,000**, or if it prevents a severe loss the firm cannot accept. Either claim needs evidence about which failures the move actually removes.

### Retention Anchors

**Decision triggers**

- "It costs us $X to make": ask which parts of $X would stop if you bought.
- "The supplier only charges $Y": build the landed cost and add the buyer's fixed costs.
- "We already own it": ignore the past price, but count resale or rent you could still get.

**Invariants**

- A relevant cost differs between the options.
- $Q^*$ equals the extra fixed cost divided by the per-unit saving, when one option has higher fixed and lower per-unit cost.
- Break-even volume locates a cost tie. It does not measure safety.

**Error traps**

- Counting depreciation on a past purchase as a cost you can avoid.
- Assuming allocated overhead vanishes with the part.
- Comparing a supplier's quoted price with your full internal cost.
- Reading "make above $Q^*$" without checking which line is steeper.
- Treating two suppliers or a home plant as proof that a chokepoint is gone.

## Locked In: Specific Assets, Switching, and Holdup

## Locked In: Specific Assets, Switching, and Holdup

### Advance Organizer

In the last unit you compared making with buying using relevant cost and break-even volume. That comparison treated the supplier's price as if it would stay put. This unit asks what happens to the price **after you have committed**.

**Quick refreshers**

- **Hidden lines:** the quoted price leaves out costs such as defects, delay fees, and one-time setup.
- **Dreamliner:** delegating large pieces of work can leave the buyer dependent on partners it cannot easily steer or replace.
- **Cost case:** compare only the costs that differ between your options, and leave sunk money out.

**The problem this unit solves:** a deal that looks cheap on signing day can become expensive once leaving it is hard.

> [!question] Entry Prediction  
> You agree to buy a custom chip for $12. A year later your supplier asks for $18. Another supplier would charge $12.50, but moving to it costs $1.3 million and takes 12 months. You need the chip for 4 more years, at 50,000 chips a year.
>
> Do you **(a)** switch, **(b)** pay the $18, or **(c)** expect the first supplier to back down? Commit before reading on.

> [!check]- Answer & Why  
> **(b)**, on cost alone. Staying costs $3.6 million. Switching costs about $4.08 million. The $12.50 quote looks far better than $18, but it is only one line of the cost of getting there. The supplier has little reason to back down.

---

### Intuition to Formalism

#### Step 1: A concrete scene

A company builds navigation units for ships. It asks Supplier A to make a **custom chip**, designed for this unit alone.

To make it, the company pays for:

- a **mask set**, the custom stencils used to print the chip's circuits in a particular chip factory;
- engineering and testing to prove that the finished unit works with this chip.

A different supplier cannot just start shipping. The company would need a new design fit, new masks, and fresh testing and approval. This process of proving that a new source is acceptable is called **requalification**.

#### Step 2: Lay the two choices side by side

Supplier A now asks for $18. Assume A keeps supplying at $18 during the 12-month move, there is no spare stock, and we ignore the timing of payments.

| Cost over 4 years | Stay with A | Move to B |
| --- | --- | --- |
| Year 1 chips (B not yet approved) | 50,000 × $18 = $900,000 | 50,000 × $18 = $900,000 |
| Years 2–4 chips | 150,000 × $18 = $2,700,000 | 150,000 × $12.50 = $1,875,000 |
| New masks, engineering, testing | $0 | $1,300,000 |
| **Total** | **$3,600,000** | **$4,075,000** |

Why each line matters:

1. **Year 1 is the same either way.** You cannot escape A while B is still being approved.
2. **Savings arrive late.** B's lower price applies to only 150,000 of the 200,000 chips.
3. **The move has its own bill.** The $825,000 saved on chips does not repay $1,300,000.

```mermaid
flowchart TD
    A["Before signing: several suppliers compete"] --> B["Buyer designs the product around Supplier A"]
    B --> C["Money spent on custom work is now sunk"]
    C --> D["Leaving needs new tooling, testing and time"]
    D --> E["Buyer's fallback is expensive"]
    E --> F["Supplier A has room to raise the price"]
    S["Safeguards agreed before signing"] -. "make leaving cheaper" .-> D
    S -. "limit price changes" .-> F
```

#### Step 3: Name the three ideas

- **Relationship-specific asset:** something worth much more inside one relationship than outside it. The masks and testing here have little use if A is dropped. (**Tooling** means equipment made to produce a particular part, such as masks or molds.)
- **Switching and requalification cost:** everything it takes to move to another partner, including money, approval work, waiting time, and any lost output.
- **Holdup:** after one side is locked in, the other side uses that dependence to push for better terms for itself.

**Bargaining power** is the ability to get better terms. It tends to go to the side that would lose less if the deal broke down.

#### Step 4: How high can the price go?

Find the price at which staying and moving cost the same. Call it $P$.

$$
200{,}000P = 50{,}000P + (150{,}000 \times 12.50) + 1{,}300{,}000
$$

$$
150{,}000P = 3{,}175{,}000 \quad\Rightarrow\quad P \approx \$21.17
$$

So A could raise the price from $12 to just under $21.17, about **76% higher**, before moving becomes cheaper.

The same result in general form:

$$
P_{max} = p_B + \frac{S}{Q_{after}}
$$

- $p_B$ is the alternative's price ($12.50).
- $S$ is the one-time switching cost ($1,300,000).
- $Q_{after}$ is the number of units you will still need **after** the new source is approved (150,000).

Now change only the requalification time:

| Time to move | Units left afterward | Price ceiling |
| --- | --- | --- |
| 1 year | 150,000 | $21.17 |
| 2 years | 100,000 | $25.50 |
| 3 years | 50,000 | $38.50 |
| 4 years or more | 0 | Switching sets no ceiling |

In the last row, your fallback is to stop or drop the product, so lost margin becomes the thing that limits what you will pay.

**The rule:** the harder and slower it is to leave, the more room the other side has to change the terms.

This is a **ceiling, not a forecast**. It also assumes A charges one price throughout. In practice, A might charge even more during the waiting year, when your only fallback is stopping.

> [!question] Faded Example  
> A shipbuilder's supplier makes a custom seal for $38. You need 5,000 a year for 5 more years. Another source would charge $40, with $600,000 in switching cost and 2 years to approve. The same simplifications apply.
>
> 1. How many units remain after approval?
> 2. What is the price ceiling?
> 3. If the second source were already approved and ready to supply the full volume at $40, what would the ceiling be?

> [!check]- Answer & Why
>
> 1. $3 \times 5{,}000 = 15{,}000$ units. Only these can benefit from the move.
> 2. $40 + 600{,}000 / 15{,}000 = \$80$, about 111\% above $38.
> 3. About $40. The switching cost has already been paid and there is no wait. Preparing the fallback removed most of A's room, although the preparation itself cost money.

---

### First-Principles Mechanism & Misconceptions

#### Why signing changes the balance

Before signing, you have not spent the custom money, and suppliers must compete for your business. After signing and spending, that money is **sunk**. You rightly ignore it when choosing what to do next. But that also means you will accept any terms that are still better than your fallback, even terms you would never have signed at the start.

Holdup can run **in either direction**. Suppose a supplier pays $500,000 for a mold that only fits your product. It expects $12 a unit, its variable cost is $7, and you will buy 120,000 units. After the mold is built, you demand $8.

Accepting still earns $1 a unit above variable cost, or $120,000. Stopping earns nothing. If the mold has no resale value and stopping avoids no other costs, the supplier is better off accepting, even though it now loses $380,000 overall. Here the **buyer** holds up the supplier.

#### When holdup is likely

Three things usually need to line up:

1. One side depends on a specific asset or faces a costly, slow move.
2. Terms can be reopened, or the contract does not cover what has happened.
3. The other side is willing to press.

Hope of future orders and concern for reputation can restrain it. Lock-in creates the opportunity, not the certainty.

#### Misconception 1

> [!question] Predict  
> "If our supplier raises its price, we can simply switch. Three other firms make chips like this." True or false?

> [!check]- Answer & Why  
> **Refute:** Firms that *could* make your part are not the same as firms *approved to ship it now*. In the worked case, switching still loses at $18 even though another supplier exists.
>
> **Repair:** Ask what the move costs, how long it takes, what you buy in the meantime, and how much volume remains afterward.

#### Misconception 2

> [!question] Predict  
> "We signed a 4-year contract at $12, so we are no longer dependent." True or false?

> [!check]- Answer & Why  
> **Refute:** A contract can limit price changes, but it does not approve a second source or create spare parts. You still depend on A to deliver on time, keep quality up, agree to design changes, and stay in business. Going to court may take longer than your stock lasts. When the contract ends, the price is open again.
>
> **Repair:** Treat the contract as **limiting particular risks for a set period**. Check what it covers, what remedy you get, and what your fallback is.

#### Safeguards, arranged before signing

| Safeguard | How it helps | What it leaves open |
| --- | --- | --- |
| Fixed price or price-adjustment formula for the product's life, plus a duty to supply | Narrows room to renegotiate | Unlisted events and supplier failure |
| Buyer owns tooling and design files, with a right to remove and use them | Can lower $S$ and waiting time | Some assets will not work elsewhere |
| Second source approved in advance | Makes the fallback faster and cheaper | Up-front and upkeep cost; spare capacity is still needed |
| Buffer stock | Buys days to negotiate or move | Runs out |
| Make the part yourself | Removes this outside supplier's leverage over the part | Fixed cost, skill gaps, and your own disruptions |

Ownership needs care. **Owning a chip mask set may give little protection**, because masks are built for a particular factory's process.

Also, choosing an Incoterms rule does not solve this. It allocates delivery duties, costs, and risk for goods. Tooling ownership and future supply need their own contract terms.

#### Two traps in sourcing proposals

> [!question] Is the cheapest quote the cheapest choice?  
> At signing, A quotes $12 and B quotes $12.50 for 200,000 chips. Only B offers a binding 4-year price cap at its quote. What should you compare?

> [!check]- Answer & Why  
> A saves $100,000 at quoted prices. Its possible price increase could cost up to about $1.83 million under the assumptions above. If holdup would take that full amount, B's protection pays for itself on an expected-cost basis when the chance exceeds about 5.5%, or 1 in 18. The lowest unit price need not give the lowest total cost of ownership. B's cap still does not cover delivery failure.

> [!question] Does reshoring remove holdup?  
> **Reshoring** means bringing production back to the home country. Does a nearby supplier have less power?

> [!check]- Answer & Why  
> Not necessarily. Distance may fall, along with some shipping risks. But one local supplier with custom tooling and a slow replacement can still hold you up. Reshoring does not automatically lower total risk.

---

### Contrasting Cases

| Case | Specific asset or slow move? | Is dependence used to change terms? | Diagnosis |
| --- | --- | --- | --- |
| Custom chip; supplier asks $18 | Yes | Yes | Holdup of the buyer |
| Custom mold built; buyer demands a price cut | Yes | Yes | Holdup of the supplier |
| Standard bolts from many ready sellers; one raises price | Little | No meaningful leverage | Switch or negotiate |
| Fire stops the only approved chip source | Yes | No | Lock-in exposed by disruption |
| Supplier lacks the skill to meet the design | Possibly | Not shown | Capability gap |

**A real dispute:** in August 2016, two suppliers in the Prevent group stopped delivering seat and gearbox parts to Volkswagen during a contract conflict. Volkswagen had to curb production at German plants until the sides settled. The case shows how much a missing part can matter in bargaining. The two sides disputed who was at fault, so it does not show that either side's claim was justified.

**Shortcut for diagnosis:** ask "Who has the worse fallback?" and then "Is the other side using that to change the deal?"

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why money spent on a custom mold can shift bargaining power even though sunk money should not guide the next decision.

> [!check]- Answer & Why  
> Once spent, the money cannot be recovered by leaving. The investor compares only what happens next under each choice, so it may rationally accept worse terms. The other side can press until staying is no better than the fallback. The specific investment explains why returns and fallback are so much worse outside this relationship.

> [!question] 2. Discrimination  
> Which is holdup?
>
> - **A.** An earthquake halts your sole custom-part supplier.
> - **B.** After a supplier builds a plant useful only to your factory, you demand a lower price.
> - **C.** A freight forwarder raises a quote, and several others can take the booking today at the old rate.

> [!check]- Answer & Why  
> **B.** The buyer is using the supplier's specific investment to change terms. A exposes dependence, but nobody is exploiting it. C has a ready fallback, so the price rise gives little leverage.

> [!question] 3. Novel transfer: a reshoring proposal  
> A marine pump maker plans to move a custom casting to one domestic foundry at $70. The foundry will own the custom patterns used to shape the molds. Demand is 2,000 a year for 6 years.
>
> Once this arrangement starts, another foundry would charge $72, need $120,000 to set up and test, and take 1 year to approve. Assume the first foundry can reopen the price, keeps supplying during the move, and there is no stock.
>
> Who gains power, how much could the price rise, and what two safeguards would you negotiate?

> [!check]- Answer & Why  
> The **first domestic foundry** gains power after commitment. Units after approval are $5 \times 2{,}000 = 10{,}000$.
>
> $$
> P_{max} = 72 + \frac{120{,}000}{10{,}000} = \$84
> $$
>
> That is 20% above $70. Useful safeguards include a price formula with a duty to supply, and buyer ownership of the patterns with a right to move them. Advance approval of the second foundry also works. Each should be weighed against its cost. Moving production home has not removed the dependence.

> [!question] 4. Spiral link: fire and hidden costs  
> How is Ericsson's trouble after the chip-plant fire like holdup, and how is it different? Where does switching cost belong in a total cost of ownership ledger?

> [!check]- Answer & Why  
> **Alike:** a needed chip could not quickly be replaced, so the buyer's fallback was weak. **Different:** the fire disrupted supply; it was not a supplier using dependence to demand better terms.
>
> In the ledger, show switching as a possible future one-time cost, spread over the units that would benefit. Include its chance, the waiting period, and lost output. A safeguard you pay for now is a separate, certain cost.

---

### Retention Anchors

**Primitives**

- **Relationship-specific asset:** loses much of its value outside the relationship.
- **Switching and requalification cost:** money, approval, time, and lost output needed to move.
- **Holdup:** using the other side's dependence to change terms in your favor.

**Causal chain**

- Specific investment → costly fallback → bargaining room → possible holdup.
- Slower requalification → fewer units benefit from switching → higher price ceiling.
- Safeguards agreed early → better fallback or fewer terms open to change.

**Refuted shortcuts**

- "Another supplier exists" does not mean you can switch now.
- A long contract limits some risks but does not end dependence.
- The lowest quote may not have the lowest total cost.
- A nearby supplier can still hold you up.

**Next:** *Make, Buy, or Ally* uses this exposure to help choose how closely to tie yourself to a partner.

## Make, Buy, or Ally

## Make, Buy, or Ally

### Advance Organizer

**Where you are:** Chapter 5 of 9, unit 29 of 45. This unit closes the make-or-buy chapter.

**What you already have:**

- **Dreamliner:** Boeing handed partners far more design work and supplier management than it was used to, lost sight of the lower tiers, and suffered long delays.
- **Cost case:** Compare only the costs that change with the decision, then find the volume at which making and buying cost the same.
- **Lock-in:** Equipment or know-how tailored to one relationship makes switching costly and lets the other side demand better terms (holdup).

**The problem this unit solves:** A correct cost calculation can say "buy", and buying can still give away the part of the business that earns the money.

**Three new ideas:** core capability, value and capability moving to suppliers, and hybrid forms that sit between making and buying.

> [!question] Entry Prediction  
> In 1981 IBM, then the leading computer company, launched a personal computer (PC). To move fast, it bought the **processor** (the chip that does the calculating) from Intel. It licensed the **operating system** (the master software that lets programs run) from Microsoft, which stayed free to license it to other companies.
>
> Suppose PC sales boom. Who ends up earning the most attractive profits, and why? Commit to an answer before reading on.

> [!check]- Answer & Why  
> Intel and Microsoft captured much of it. Other firms could buy a compatible processor and operating system and assemble a rival PC. PC makers then competed with each other on price, while nearly every one of those machines needed the same two suppliers.
>
> If you predicted "IBM, because it was biggest", notice that size does not protect a seller whose product others can assemble from purchasable parts.

### Concrete-to-Abstract Model

#### The concrete case: the IBM PC

Buying worked at first. IBM reached the market in about a year, and its design became the common one. IBM also published technical details so that others could make add-on products.

One key piece that IBM wrote itself was the **BIOS**, a small built-in program that starts the machine and connects the software to the hardware. Other firms, with Compaq prominent among them, wrote compatible versions without copying IBM's code. They could then sell **clones**: machines that ran the same software as IBM's.

The balance then shifted:

- In 1986 Compaq sold a PC with Intel's new 386 processor before IBM did.
- IBM had originally wanted a second manufacturer able to supply the processor. With the 386, Intel kept production to itself.
- In 1987 IBM tried to regain control with a new PC design and a newer operating system. Most of the market stayed with the compatible design.
- IBM agreed in 2004 to sell its PC business to Lenovo.

Buying these parts was one major cause of this outcome, not the only one.

#### The structure

```mermaid
flowchart TD
    A["IBM buys the processor from Intel"] --> C["Rivals can obtain the same key pieces"]
    B["IBM licenses the operating system<br/>Microsoft may license it to others"] --> C
    C --> D["Compatible clones multiply"]
    D --> E["PC makers compete on price"]
    D --> F["Each new PC still needs<br/>the two key suppliers' technology"]
    F --> G["Profit and know-how build up<br/>at Intel and Microsoft"]
```

#### The abstract ideas

**Value moving to suppliers** means the profit shifts toward whoever controls a piece that the product cannot do without and that customers cannot easily get elsewhere.

**Capability moving to suppliers** means the know-how grows wherever the work is done. The firm doing the design learns from every version. The firm only buying it learns much less.

A **core capability** is something your firm does that passes most or all of these three tests:

| Test | Question to ask |
| --- | --- |
| Customer | Do buyers choose us because of it? |
| Control | Would whoever holds it gain power over our product or profit? |
| Recovery | If we stopped doing it, would getting it back be slow and hard? |

A core capability is not simply something expensive, difficult, or familiar.

#### Between make and buy: hybrid forms

| Hybrid | What it is | Main benefit | Main weakness |
| --- | --- | --- | --- |
| **Long-term agreement** | A multi-year contract covering volumes, prices, reserved capacity and rights to designs | Secures supply without owning a factory | A contract cannot foresee everything |
| **Partial in-house** | You make or design part and buy the rest | Keeps your skills alive and shows what the work should cost | You pay to run two arrangements |
| **Joint venture** | Two firms jointly own a new company and share its costs, control and profit | Combines skills neither has alone | Partners can disagree, or one can learn and leave |

One long-running joint venture is CFM International, through which GE and France's Safran (originally Snecma) have made jet engines together since the 1970s.

#### The invariant

**Cost tells you which option is cheaper for the period you calculated. The capability question tells you what you will still be able to do, and charge for, afterwards.** You need both.

```mermaid
flowchart TD
    Q1{"Is it a core capability?"}
    Q1 -- Yes --> Q2{"Can we do it well<br/>enough, soon enough?"}
    Q2 -- Yes --> M["Make"]
    Q2 -- No --> H1["Hybrid: partner,<br/>and secure the right to learn"]
    Q1 -- No --> Q3{"Is buying cheaper on<br/>total cost of ownership?"}
    Q3 -- No --> M2["Make"]
    Q3 -- Yes --> Q4{"Is holdup or supply<br/>risk serious?"}
    Q4 -- Yes --> H2["Hybrid: long-term agreement<br/>or partial in-house"]
    Q4 -- No --> B["Buy"]
```

This is a starting guide. A very large cost gap can force you to reconsider a "make" answer.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a scooter motor controller

An electric scooter company needs a new **motor controller**, the circuit board and software that decide how much power the motor gets. It expects to use 20,000 a year. All figures are illustrative.

**Step 1: Price making and buying on a yearly basis.**

| Cost line | Make | Buy complete |
| --- | --- | --- |
| Fixed cost that exists only if we choose this | $700,000 | $40,000 (onboarding, spread by year) |
| Production cost or supplier price per unit | $40 | $55 |
| Freight, duty, carrying and quality cost per unit | included above | $10 |
| **Total at 20,000 units** | **$1,500,000** | **$1,340,000** |

*Why:* The supplier's quote is $55, but the total cost of ownership is $67 per unit. Money already spent studying prototypes is sunk and stays out.

**Step 2: Find the break-even volume.**

$$
700{,}000 + 40V = 40{,}000 + 65V \quad\Rightarrow\quad V = 26{,}400
$$

*Why:* Below 26,400 units, buying is cheaper. At 20,000, cost alone says **buy**.

**Step 3: Split the component and test each part.**

Customers choose this brand for riding range and battery life, which depend heavily on the control software. The software passes the core tests. Assembling circuit boards does not.

*Why:* "The component" may contain both a core piece and an ordinary one. Deciding them together hides this.

**Step 4: Cost the hybrid.**

Write the software in-house ($200,000 a year) and buy the board for $50 under a long-term agreement, with the company owning the design.

$$
(50+10)\times 20{,}000 + 40{,}000 + 200{,}000 = 1{,}440{,}000
$$

*Why:* The hybrid costs $100,000 a year more than buying complete. That is the visible price of keeping the capability. Management should decide whether it is worth paying, not discover it later.

**Step 5: Recommend, and state what would reverse the call.**

**Recommendation:** hybrid. Reverse it if:

- **Controllers become standard** and riders cannot tell them apart. Then buy complete.
- **Volume stays above 23,000.** Full making then becomes cheaper than the hybrid, from $700{,}000 + 40V = 240{,}000 + 60V$, assuming fixed costs do not rise.
- **The company cannot hire the software skill in time.** Then consider a joint venture or a development agreement that includes learning and design rights.

#### Faded practice: a water-purifier cartridge

A purifier company needs a new filter cartridge and expects to use 100,000 a year.

- **Make:** $400,000 fixed cost a year, plus $5 per unit, for a total of $900,000.
- **Buy:** $20,000 yearly onboarding, plus $8 per unit including all extras, for a total of $820,000.
- The filter material recipe determines how well the purifier works. Households buy replacements repeatedly, and that is where most profit comes from.
- The supplier proposes to design the recipe, own it, and remain free to sell to others.

> [!question] Complete the decision
>
> 1. Find the break-even volume.
> 2. Run the core capability tests.
> 3. Recommend make, buy or a hybrid.
> 4. State one fact that would reverse your call.

> [!check]- Answer & Why
>
> 1. $400{,}000 + 5V = 20{,}000 + 8V$, so $V \approx 126{,}700$. At 100,000, buying is cheaper by $80,000.
> 2. The recipe passes on **customer** (performance) and **control** (repeat profit follows it). It likely passes on **recovery**, since restarting recipe development would take people and testing.
> 3. Do not accept the supplier's proposal as written. A sound hybrid is to own and develop the recipe in-house and buy manufacturing under a long-term agreement. Making is also defensible if the company judges $80,000 a year a fair price for control. Compare any hybrid's cost before committing.
> 4. Any one of these: filter materials become standard and interchangeable, so buying makes sense; volume stays above about 126,700, so making wins on cost too; or no manufacturer will respect your ownership of the recipe, so bring production inside.
>
> **Why:** The proposal repeats the IBM pattern. The supplier would hold the piece that earns repeat money and could sell it to your rivals.

#### Misconception repair: "The cost calculation settles it"

It cannot settle it alone. The scooter table has no line for "who gains power over our product" or "what will our engineers still know in five years". The calculation remains essential, because it tells you what keeping a capability costs.

#### Misconception repair: "We can rebuild it quickly if we need to"

A capability is trained people, practised routines, equipment and working relationships. When the work stops, these scatter. Rebuilding means hiring, buying equipment, requalifying and learning through repeated production, and those lead times stack.

- When carmakers ran short of chips in 2021, building their own chip factories was no quick fix, because such a factory takes years to bring into production.
- On the Dreamliner, Boeing took back some delegated work partly by buying a partner's South Carolina operation. Regaining control took money as well as time.

#### Three more traps

| Belief | Why it fails | Better move |
| --- | --- | --- |
| "The lowest unit price is the cheapest" | A $52 quote with $18 of extras costs $70. A $55 quote with $10 costs $65. | Compare total cost of ownership |
| "Two suppliers means we are safe" | Both board assemblers may buy the same chip from one tier-2 factory. If it stops, both can stop. | Ask each supplier where its critical inputs come from |
| "Reshoring (moving production back home) lowers risk" | It may still need imported chips, rely on a single new factory and have start-up quality problems. | Compare the risks removed with the risks added |

**Buying also does not mean the supplier carries the shipping risk.** Suppose boards sold FCA at the origin port are handed to your carrier and later damaged at sea. You might argue, "They never arrived, so we will not pay." Under FCA, risk had already passed to you at handover, so you generally still owe payment and would look to your cargo insurance or the carrier. Who holds title is a separate contract question.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In three or four sentences, explain how profit moved away from IBM, and why buying could be cheaper and faster yet still carry a large long-term cost. Answer without looking back.

> [!check]- Answer & Why  
> A strong answer links these steps: IBM obtained key pieces from suppliers who could also serve others. Rivals combined compatible pieces into clones, so PC makers competed on price. Profit and know-how built up at the suppliers whose technology those machines still needed. The early gain in speed and cost was real, but it did not account for who would control the product later.
>
> **Why it matters:** "Outsourcing is bad" is not the lesson. The risk comes from *which* piece you hand over and *on what terms*.

> [!question] Apply it to a new case  
> A company selling crop-spraying drones needs two things.
>
> - **Propellers:** Many firms make suitable ones. Supplier P quotes $4 plus $3 of other costs per unit. Supplier Q quotes $5 plus $1.
> - **Spray-targeting system:** A camera and software decide where to spray. Farmers choose the drone for this. The company has software engineers but no camera experts. A camera firm offers to sell the complete system and keep ownership of the software.
>
> A manager says, "Buy the complete system. We can bring it in-house in a few months if it matters."
>
> Recommend an approach for each item, answer the manager, and state what would reverse each call.

> [!check]- Answer & Why  
> **Propellers: buy from Q.** They are not core on these facts, and Q costs $6 against P's $7 despite the higher quote. Reverse toward design control if propeller design becomes a reason farmers choose this drone, or switch supplier if total costs change.
>
> **Targeting system: hybrid.** It is core. Keep the software and field data in-house and obtain the camera through a long-term agreement with clear design rights. A joint venture is defensible if the camera and software must be developed closely together.
>
> **To the manager:** A few months is unlikely. The company would need new expertise, testing across real field conditions and requalification. Meanwhile the camera firm would be the one learning, and it could use that position to demand more.
>
> **Reverse the system call** toward buying complete if targeting becomes a standard feature offered by several suppliers and farmers no longer choose on it. Move toward making the camera if the partner uses holdup, or camera design becomes the main advantage and you can build that skill.
>
> **Check your answer:** It should treat the two items differently, compare total costs, protect the core piece and name an observable reversal condition.

### Retention Anchors

**Core primitives**

- **Core capability:** customers value it, it gives control, and it is hard to recover.
- **Migration:** profit and know-how can move to the supplier that holds the critical piece.
- **Hybrids:** long-term agreement, partial in-house, joint venture.

**Causal chain**

Hand over a differentiating piece → the supplier learns and may serve rivals → your product is easier to copy → profit shifts → getting control back is slow and costly.

**Decision habit**

Price it, split it into parts, test what is core, choose a form, then say what would reverse the choice.

**Boundary conditions**

- Buying an ordinary item with several workable suppliers is often sensible.
- A core capability today can become a standard purchase later, so revisit the call.
- A hybrid has its own costs and does not remove risk automatically.

**Next:** looking past your direct suppliers to see where the lower tiers can stop you.

## Chapter 5 Synthesis: Make, Buy, or Partner

The chapter asks one question in four ways. **Can the work be joined up** (Dreamliner)? **What does each option really cost** (relevant cost)? **How hard is it to leave** (lock-in)? **What must you not give away** (core capability)?

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Split the work into jobs:<br/>design, build, complete,<br/>manage sub-suppliers, join"]

    A --> B["Many jobs delegated at once"]
    B --> C["Capability gaps and<br/>weak sub-tier visibility"]
    C --> D["Late detection and rework<br/>at the joining point"]
    D --> E["Relevant cost, TCO<br/>and break-even volume"]

    A --> F["Relationship-specific investment"]
    F --> G["Costly or slow switching"]
    G --> H["Holdup exposure"]
    H --> E

    A --> I["Is this piece a core capability?"]
    I -->|"Yes, and handed over"| J["Supplier learns,<br/>profit and know-how migrate"]
    J --> G

    E --> K{"Make, buy,<br/>or hybrid?"}
    I --> K
    C --> K

    K --> L["Safeguards and<br/>reversal triggers"]
    L -->|"Conditions change"| A
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Relevant cost** vs **full internal cost** | Choosing between make and buy | Reporting how all costs are spread across products | You count savings from costs that will not stop |
| **Supplier quote** vs **total cost (TCO)** | Recording the price per unit | Comparing options: add freight, oversight, delay and rework | The "cheap" option costs more |
| **Past price** vs **opportunity cost** | Never for this choice: money already spent is sunk | The asset could still be sold or rented | You defend old spending or miss forgone income |
| **Break-even volume** vs **safety** | Finding where two options cost the same | Testing what happens if supply, quality or demand changes | A cost tie is read as a safety cushion |
| **Capability gap** vs **integration risk** | A supplier may be unable to do its job | Good pieces may fail to work *together* | Every part passes, but the product fails |
| **Switching cost** vs **holdup** | Measuring what it takes to leave | The other side uses that burden to change terms | You notice dependence only when the price rises |
| **Supplier exists** vs **can switch now** | Listing possible alternatives | The alternative is qualified, has capacity and can deliver in time | Your fallback exists only on paper |
| **Cost advantage** vs **core capability** | Asking who does it more cheaply | Asking whether it creates value, gives control and is hard to recover | You save today and give away tomorrow's profit |
| **Partial in-house** vs **long-term agreement** | You need to keep know-how and a working fallback | You need agreed terms but not your own production | A contract is mistaken for your own capability |

### Interleaved Practice Set

> [!question] 1. The pump housing  
> A firm makes 10,000 pump housings a year. Its full internal cost is €50 each:
>
> - Materials and direct labor: €32 per unit
> - Supervisor and machine lease: €80,000 a year (stops if it buys)
> - Depreciation on a machine already bought: €40,000 a year (no resale value)
> - Allocated plant overhead: €60,000 a year (continues either way)
>
> A supplier quotes €41. Freight and inspection add €3 per unit, and the firm would need a supplier quality engineer at €30,000 a year. If it buys, it can rent out the freed floor space for €20,000 a year.
>
> A manager says, "Buying saves €90,000." Is that right? Find the break-even volume.

> [!check]- Answer & Why  
> **No. Making is cheaper by €50,000 at 10,000 units.**
>
|  | Make | Buy |
| --- | --- | --- |
| Per-unit cost | €32 × 10,000 = €320,000 | €44 × 10,000 = €440,000 |
| Fixed relevant cost | €80,000 | €30,000 |
| Forgone rent | €20,000 | none |
| **Total** | **€420,000** | **€470,000** |
>
> Depreciation and allocated overhead continue either way, so leave them out.
>
> Making has €70,000 more fixed cost (€100,000 − €30,000) and saves €12 per unit (€44 − €32).
>
> $Q^* = 70{,}000 / 12 \approx 5{,}833$ units
>
> Above this volume, making costs less. This does **not** show that making is safe. You still need to check capability, reliability and the chance that demand falls.

> [!question] 2. The price rise  
> Your supplier raises a custom part's price to €11.80. Another firm offers it at €10.20 landed. Switching costs €60,000 for new tooling and testing, and requalification takes 6 months. You use 5,000 units a month, and the product has 18 months left.
>
> Assume your current supplier keeps delivering at €11.80 during requalification.
>
> 1. Should you switch?
> 2. What if requalification takes 12 months?
> 3. What could have reduced this exposure?

> [!check]- Answer & Why  
> **1. Switch.** Only 12 months of volume (60,000 units) can move.
>
> - Stay: 90,000 × €11.80 = €1,062,000
> - Switch: (30,000 × €11.80) + (60,000 × €10.20) + €60,000 = €1,026,000
> - Saving: €36,000
>
> The highest price at which staying still ties is €10.20 + €60,000 / 60,000 = **€11.20**.
>
> **2. Stay, on cost.** Only 30,000 units can move.
>
> - Switch: (60,000 × €11.80) + (30,000 × €10.20) + €60,000 = €1,074,000
> - Staying saves €12,000
> - The price ceiling rises to **€12.20**
>
> Slower requalification gives the current supplier more bargaining room.
>
> **3. Agree safeguards before investing:** ownership of the tooling, a price-change rule, supply duration and a qualified backup. These reduce exposure but do not remove it.

> [!question] 3. One contract for everything  
> A medical-cart maker gives one low-bid supplier the design, build, sub-supplier management and joining of a new cart. This includes the control software that hospitals value most. The manager says, "The contract is detailed, so the risk is now theirs."
>
> Late in the project, the battery module and frame each pass their own tests but do not fit together. What went wrong, and what would you change?

> [!check]- Answer & Why
>
> - **Integration risk:** two acceptable pieces failed as a system.
> - **Too much delegated at once:** gaps had more places to hide.
> - **Weak oversight:** a contract states requirements, but someone must verify them.
> - **Risk not fully transferred:** the cart maker's customers still miss deliveries.
>
> **Changes:** keep control of the interface specifications, test fit early, require visibility below tier 1 and delegate in stages.
>
> For the software, apply the core test. Customers value it. If it also gives control and would be hard to recover, keep design authority and key know-how in-house. A supplier can still help with defined coding tasks.

> [!question] 4. Screws and a secret finish  
> A furniture maker buys two inputs:
>
> - **Standard screws:** several workable suppliers and easy switching
> - **A distinctive scratch-proof finish:** customers pay extra for it, and the firm developed the formula
>
> The buyer has two screw suppliers and says, "Our chokepoint is solved." A finishing company also offers to take over the formula and process at a lower cost. What do you recommend?

> [!check]- Answer & Why  
> **Screws:** buying is sensible. But two direct suppliers may both depend on the same wire mill. Check the lower tiers before calling the chokepoint solved.
>
> **Finish:** do not hand it over on price alone. It is valued by customers and may give the firm control. Also test how hard it would be to recover.
>
> If it is core, consider **partial in-house**: keep the formula and some production, and buy extra capacity from the finisher. Limit how the finisher can use the know-how.
>
> **Reversal trigger:** if similar finishes become standard and widely available, buying more may make sense.

### Novel Transfer Challenge

> [!question] The chocolate maker's flavor problem  
> A craft chocolate maker sells on a distinctive flavor, which depends on how cacao beans are fermented. It needs 20,000 kg a year and has three options. All figures are relevant costs, including logistics and oversight.
>
| Option | Fixed cost per year | Cost per kg |
| --- | --- | --- |
| **A.** Buy fermented beans from a trader who will not name the farms | €0 | €8.40 |
| **B.** Run its own fermentation station beside a farmer cooperative | €36,000 | €6.00 |
| **C.** Partner: the cooperative runs a station using the maker's equipment and method | €12,000 | €7.00 |
>
> The equipment would be hard to reuse elsewhere. Choose an option, name its biggest dangers, and say what would change your decision.

> [!check]- Answer & Why  
> **1. Price it at 20,000 kg**
>
> - A: €168,000
> - B: €36,000 + €120,000 = €156,000
> - C: €12,000 + €140,000 = **€152,000**
>
> B and C tie at $Q^* = 24{,}000 / 1.00 = 24{,}000$ kg. B is cheaper above that volume.
>
> **2. Split the work.** Sourcing beans, running fermentation, setting the method and checking flavor are separate jobs.
>
> **3. Test what is core.** The flavor method is valued by customers. It is likely core if it gives control and would be hard to recover.
>
> **4. Choose a form.** **C is a defensible choice**, with conditions:
>
> - Keep control of the method and quality testing
> - Keep enough fermentation know-how to train another site
> - Agree on price changes, exclusivity and equipment ownership or removal
> - Develop a backup cooperative before it is urgently needed
> - Track which farms supply the station
>
> **5. Name the dangers**
>
> - **Holdup:** equipment and learned routines make leaving costly
> - **Migration:** the cooperative may learn the method and supply rivals
> - **Capability gap:** it may not produce the flavor consistently
> - **Shared chokepoint:** farms or backup sites in one area may face the same weather or crop disease
>
> **6. Say what would reverse it.** Reconsider B if volume stays above 24,000 kg, quality repeatedly fails, the cooperative reopens terms or the method leaks. Check that B's added control is worth its cost and that you can actually run it.
>
> The common mistake is to stop at "C is cheapest." Its lead over B is only €4,000, so modest changes in cost or volume could reverse the ranking.


# See the Network: Concentration and Chokepoints

## Mapping Past Tier 1

## Mapping Past Tier 1

### Advance Organizer

**Goal.** Starting from a parts list and what suppliers tell you, draw who depends on whom and find every place where one loss would cut off the product.

**What you already have**

- **Tiers (From Sand to Showroom):** your direct supplier is tier 1, its supplier is tier 2, and so on upstream.
- **The missing chip (The Missing Chip That Stopped the Car):** one small absent part can halt a whole expensive product.
- **Delegation (Dreamliner):** handing work to a supplier can also hand it your view of who *that* supplier relies on.

**Four situations to hold in mind**

- **A chip factory fire.** In March 2021, fire stopped part of a Renesas chip factory in Japan. Carmakers could be exposed without ordering from Renesas themselves, because its chips sat inside electronics bought from other firms.
- **A blocked canal.** The same month, the *Ever Given* blocked the Suez Canal. Ships could wait or go round Africa, so cargo was late but still had a way through.
- **One pigment plant.** After Japan's 2011 earthquake and tsunami, the closure of a single Merck plant making a glittery paint pigment left carmakers short of certain colours.
- **An Incoterms dispute (invented).** Chips bought CIF are lost at sea. The buyer demands free replacements because the seller arranged the freight and insurance. But under CIF, risk passed once the goods were on board. The buyer can claim on the insurance, which returns money and delivers no chips.

**Use this procedure when** you assess a sourcing plan, a supplier change, a freight disruption, or a proposal to **reshore** (move production back to your home country).

> [!question] Entry Prediction  
> Your company makes temperature loggers for refrigerated shipping containers. Its **approved-supplier list** (the firms purchasing may order from) shows two circuit-board makers, one battery-pack maker, and two makers of the plastic housing.
>
> From this list alone, which single losses could stop production? What can you *not* tell?

> [!check]- Answer & Why  
> You can flag the battery-pack maker, since there is only one. Your own plant is also a candidate, although it is not on any supplier list.
>
> You cannot clear the boards or the housings. Two names tell you there are two firms you order from. They say nothing about where those firms get their chips or plastic. The list records **who you pay**, while the supply chain is **everything that has to happen** before your product exists.

### Conceptual Why + Worked Example

#### Three ideas

**1. Bill of materials, traced upstream.** A **bill of materials** (BOM) is the parts list for one finished product. Tracing it upstream means asking of each part, "What is needed to make this, and where is that done?" Then ask the same of each answer.

Include things needed to make a part that do not end up inside it, such as a mould (the metal form that shapes plastic), a factory gas, or a cleaning chemical.

**2. Supply network.** A **node** is a physical site that makes, processes, or holds something. A **link** is one way an item moves from one node to another. The nodes and links together form the **supply network**. It is a network rather than a single chain because paths split and join.

**3. Single point of failure.** This is any one node or link whose loss, by itself, means the finished product can no longer be supplied.

#### Why the logic works

One rule drives the whole method:

- **Different items are all required.** A board without a battery is not a logger.
- **Sources of the same item are alternatives.** Either board maker will do, *provided each can cover your whole need*.

So a second supplier helps only if its path stays open when the first one's path closes.

#### Worked example: the container logger

All firms and disclosures below are invented. A **disclosure** is a supplier's statement about where it buys and makes things.

**Step 1. List the parts.** The logger needs a circuit board, a battery pack, and a housing.  
*Why:* these are the items that must all arrive.

**Step 2. Trace each part upstream and record the sites.**

| Part | Tier-1 supplier | What disclosures and follow-up questions reveal |
| --- | --- | --- |
| Board | Alpha or Beta | Alpha buys the control chip from distributor X (a reseller), Beta from distributor Y |
| Chip | X and Y | Both get it from House P, which encloses and tests chips |
| Chip, further up | House P | Circuits are printed onto silicon at one factory, Fab K |
| Battery pack | Cellco | Cells come from plant 1 or plant 2, either enough |
| Housing | Moulder 1 or 2 | Moulder 1 uses resin (raw plastic) from plant R1; Moulder 2 will not say |

*Why:* stopping at Alpha and Beta would have shown two apparently separate paths.

**Step 3. Draw it, with each physical site appearing exactly once.** Arrows follow the goods. A dotted arrow marks an unknown. For this example, each arrow is the only way to move that item between those two sites.

```mermaid
flowchart LR
    FK["Fab K: prints chip"] --> P["House P: encloses and tests chip"]
    P --> X["Distributor X"]
    P --> Y["Distributor Y"]
    X --> A["Alpha: board"]
    Y --> B["Beta: board"]
    A --> U["Our logger plant"]
    B --> U
    C1["Cell plant 1"] --> CC["Cellco: battery pack"]
    C2["Cell plant 2"] --> CC
    CC --> U
    R1["Resin plant R1"] --> M1["Moulder 1: housing"]
    Q["Resin source unknown"] -.-> M2["Moulder 2: housing"]
    M1 --> U
    M2 --> U
```

*Why:* if you draw the same site twice, one site looks like two alternatives.

**Step 4. Cross out one node or link at a time.** Each time, ask: "Can every required part still reach our plant, and can our plant still build?"

| Crossed out | What happens | Single point of failure? |
| --- | --- | --- |
| Our plant | Nothing gets built | **Yes** |
| Alpha, Beta, X, or Y | The other board path still works | No |
| House P | X and Y both run out of chips | **Yes** |
| Fab K | House P has nothing to process | **Yes** |
| Link from Fab K to House P | The same result | **Yes** |
| Cellco, or its link to us | No battery packs arrive | **Yes** |
| Cell plant 1 or 2 | The other supplies Cellco | No |
| Moulder 1 or 2 | The other supplies housings | No |
| Resin plant R1 | Depends on where Moulder 2 buys | **Unconfirmed** |

*Why:* this applies the definition directly, so you do not have to guess which parts "seem important."

**Step 5. Report three groups.** Confirmed single points, unconfirmed ones, and the question that would settle each unknown. Here: "Moulder 2, which plant makes your resin?"

The confirmed sites are our plant, Cellco, House P, and Fab K, plus two links. The approved-supplier list named only one of those four sites.

#### Two beliefs this example breaks

**"The approved-supplier list is the supply chain."** House P and Fab K are on no purchase order of yours, yet losing either stops you.

**"Tier-1 suppliers know and disclose all their own dependencies."** A supplier may not know what sits behind its distributor, or may treat its sources as confidential. An honest answer such as "we buy from distributor X" can stop one step short of the site that matters. Ask where the item is **physically made**, and write "unknown" until you have an answer.

#### What this does to a price comparison

Purchasing compares two plans for 100,000 boards a year:

- **Plan A:** $4.00 per board, with the Fab K dependency above.
- **Plan B:** $4.30 per board. One maker switches to a different chip with a wholly separate path, so the board branch has no single point of failure. Either maker can cover the whole need.

Assume that losing Fab K happens in 1 year out of 20, stops you for 30 days, and costs $50,000 of margin per day. Assume all other costs are equal, including approval costs already in Plan B's price.

$$
\text{Plan A}=100{,}000\times \$4.00+\frac{1}{20}\times(30\times \$50{,}000)=\$475{,}000
$$

$$
\text{Plan B}=100{,}000\times \$4.30=\$430{,}000
$$

The lower unit price gives the higher total cost of ownership here. The ranking flips if the stoppage is rarer than 1 year in 50, because the $30,000 price saving equals $\frac{1}{50}\times\$1{,}500{,}000$. The map tells you **where** the exposure is. It does not tell you how often the loss happens.

### Faded Example

A firm assembles a boat navigation light from a driver board, a lens, and a power cable. All movements have only one way to travel.

- **Boards:** overseas plants H and J, either enough. Each receives the same chip directly from Fab W.
- **Lens:** moulder L only. L buys resin from R1 or R2, either enough.
- **Cable:** maker S1 (wire from mill T) or maker S2 (wire from mill V), either enough.

**The proposal:** replace H and J with one home-country board plant, D, using the same chip from Fab W. Its sponsor says, "Bringing it home removes our risk."

> [!question] Complete the analysis  
> Draw the current network, then fill the blanks.
>
| Crossed out today | Single point of failure? |
| --- | --- |
| Plant H | No, because J still supplies boards |
| Fab W | ___ |
| Link from Fab W to plant H | ___ |
| Moulder L | ___ |
| Link from L to your plant | ___ |
| Resin maker R1 | ___ |
| Cable maker S1 | ___ |
>
> Then redraw with plant D. List **all** single points of failure before and after, and judge the sponsor's claim.

> [!check]- Answer & Why  
> **Blanks, in order:** Fab W yes; W to H no (J is still fed); L yes; L to your plant yes; R1 no; S1 no.
>
|  | Sites | Links |
| --- | --- | --- |
| Today | Your plant, W, L | L to you |
| With D | Your plant, W, L, D | L to you, W to D, D to you |
>
> The claim fails. Fab W is still there, and replacing two board plants with one added a site and two links to the list. Being closer to home does not create a second path.
>
> Reshoring is not automatically riskier either. With **two** home plants, each able to cover the need and both buying from W, the list would match today's. Redraw the proposal and compare.

### Boundary Conditions & Failure Modes

| Where it breaks | What to do |
| --- | --- |
| A source is undisclosed | Report it as unconfirmed. An unknown is not a second source. |
| Each supplier can cover only part of your need | A yes/no answer hides a partial cut. Record that losing one reduces output. |
| The BOM omits moulds, gases, or chemicals | Ask each site what it cannot operate without. |
| Suppliers change their own sources | Date the map and ask again after any supplier change. |
| A blocked link has another route | Do not call it cut off, but do check the longer lead time. |

The method answers one question: "Does this one loss cut us off?" It does not say how likely that loss is, how long it lasts, or what happens when several things are lost.

It also differs from an Incoterms analysis. The named rule tells you **who bears the loss** of goods in transit. Neither the rule nor an insurance policy creates another way to get the goods.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the pump  
> Your plant builds pumps from a motor and a control board.
>
> - Motors come from M1 or M2, either enough.
> - M1 buys magnets directly from magnet plant G.
> - M2 buys magnets from trader Q, which gets all of them from plant G.
> - Boards come only from supplier B, which buys chips from Fab F1 or Fab F2, either enough.
> - Boards reach you on the only ferry service from B's island. Every other movement has a second route.
>
> (a) Draw the network and list every single point of failure.
>
> (b) You buy the boards FOB at B's port. A colleague says, "The sea risk is ours and we insured it, so the ferry is covered." Is that right?

> [!check]- Answer & Why  
> **(a)** Your plant, supplier B, the ferry link, and magnet plant G.
>
> G is easy to miss. M2's trader is a different company, but its magnets come from the same physical plant as M1's. M1, M2, Q, F1, and F2 can each be lost without cutting off a required part.
>
> **(b)** No. Under FOB, risk passes to you once the boards are on board, and insurance may pay for lost boards. It does not restore the ferry service or put boards on your line.

> [!question] Transfer: the sparkling-water bottler  
> Unless a second supplier is listed, there is one way to move each item.
>
> - Water comes from one well on site through one pipe.
> - Carbon dioxide (the fizz) comes from distributor D1 or D2, either enough. Both collect it from one ammonia plant, N, which gives off the gas as a by-product.
> - Bottles come from V1 or V2, either enough. V1 makes them from preforms (small plastic tubes blown into bottles) bought from PF1. V2 will not name its source.
> - Caps come from one local maker, K, which replaced two overseas makers last year.
> - A cleaning chemical comes from supplier S. It never enters the drink, but the line cannot run without it.
>
> List confirmed and unconfirmed single points of failure. Then assess the statement, "Moving caps to a local maker made us safer."

> [!check]- Answer & Why  
> **Confirmed:** the bottling plant, the well, its pipe, ammonia plant N, cap maker K, K's delivery link, supplier S, and S's delivery link.
>
> **Unconfirmed:** PF1. If V2 also buys from PF1, losing it stops both bottle paths. Ask V2 where its preforms are made.
>
> **Not single points:** D1, D2, V1, V2, and the separate links on their paths.
>
> **The traps:** your own well counts; two gas distributors lead to one plant; and the cleaning chemical matters although it is absent from the drink.
>
> **Caps:** the statement is unsupported. There is now one site and one link whose loss stops bottling. A shorter journey may improve lead time, but that is a different benefit. To compare fully, you would also need to know what stood behind the two overseas makers.
>
> The map is also incomplete upstream of N, K, and S. Keep tracing those.

### Retention Anchors

**Decision triggers**

- "We have two suppliers" → ask what stands behind **both**.
- "We are bringing it home" → redraw the whole path before judging it.
- "It is insured" or "the seller carries the risk" → ask separately whether goods can still arrive.
- "It is cheaper per unit" → add the other ownership costs, including expected disruption cost.

**Invariants**

- Different required items must all arrive.
- One physical site appears once, however many companies buy from it.
- Your own sites and the links into them count.
- "Unknown" stays unknown until someone names the site.

**Common error traps**

- Treating the approved-supplier list as the map.
- Stopping at tier 1.
- Counting company names instead of physical sites.
- Checking nodes and forgetting links.
- Listing only what ends up inside the product.

Next, **Measuring Concentration** asks how heavily your purchases lean on particular sources, which a yes/no cross-out cannot show.

## Measuring Concentration

## Measuring Concentration

### Advance Organizer

**Goal.** Given a sourcing plan, you will compute one number for how concentrated it is, turn that number into "how many suppliers is this really like?", and say what the number cannot tell you.

**Three refreshers:**

- **Percentages:** a share is a part divided by its stated total, so 30 out of 120 is 0.25, or 25%.
- **Chance as counting:** a chance is the number of outcomes you care about divided by all equally likely outcomes.
- **Mapping past tier 1:** your direct suppliers are tier 1, their suppliers are tier 2, and your view usually gets poorer the further back you go.

**When to use this.** Use it when a plan splits one item among several sources: chips among suppliers, containers among shipping lines, or output between your own plant and an outside maker.

In the Nokia and Ericsson case, a ten-minute fire in March 2000 hit a Philips chip plant in New Mexico. Ericsson depended on that plant for key chips and was badly hurt. A **source** is one of the places your supply can come from, and for those chips Ericsson effectively had one. The harder question is how to score the cases between "one source" and "evenly spread."

> [!question] Entry Prediction  
> A buyer moves from one chip supplier to two. The old supplier keeps 90% of the volume and a new one gets 10%.
>
> Pick a chip at random from the year's supply, put it back, and pick again. Before the change, both picks *always* come from the same supplier (100%). After the change, how often do they: about 50%, 82%, or 90% of the time?

> [!check]- Answer & Why  
> **82%.** Picture 10 chips, 9 from the old supplier and 1 from the new. There are $10 \times 10 = 100$ possible pairs of picks. Both are "old" in $9 \times 9 = 81$ pairs and both are "new" in $1 \times 1 = 1$ pair.
>
> So 82 of 100 pairs share a supplier. Adding a second supplier cut this figure by 18 points, not by half. Most picks still land on the same company.

### Conceptual Why + Worked Example

#### Start with supply share

A source's **supply share** is the quantity it supplies divided by the total quantity of that item, over the same period. If Supplier A delivers 70,000 of your 100,000 chips this year, its share is 0.70. All the shares together add to 1.

#### Why pairs of units measure concentration

Take 10 chips: 7 from A and 3 from B. Draw one, put it back, and draw another. The grid shows all 100 possible pairs. Each column is a first draw and each row is a second draw.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 410" role="img" aria-label="A ten by ten grid of unit pairs for a 70 to 30 split. The both-A square holds 49 pairs, the both-B square holds 9, and two mixed rectangles hold 21 each." style="max-width:440px;width:100%;height:auto;font-family:sans-serif;">  
<title>Grid of unit pairs for a 70/30 split (svg_diagram)</title>  
<rect x="80" y="60" width="210" height="210" fill="`#4c8dd6`" fill-opacity="0.35" />  
<rect x="290" y="270" width="90" height="90" fill="`#e8913a`" fill-opacity="0.5" />  
<path d="M80 60V360M110 60V360M140 60V360M170 60V360M200 60V360M230 60V360M260 60V360M290 60V360M320 60V360M350 60V360M380 60V360M80 60H380M80 90H380M80 120H380M80 150H380M80 180H380M80 210H380M80 240H380M80 270H380M80 300H380M80 330H380M80 360H380" stroke="currentColor" stroke-opacity="0.2" fill="none" />  
<path d="M290 60V360M80 270H380" stroke="currentColor" stroke-width="2" fill="none" />  
<g fill="currentColor" font-size="14" text-anchor="middle">  
<text x="230" y="20" font-weight="bold">First chip drawn</text>  
<text x="185" y="48">7 chips from A</text>  
<text x="335" y="48">3 from B</text>  
<text transform="translate(28 210) rotate(-90)" font-weight="bold">Second chip drawn</text>  
<text transform="translate(66 165) rotate(-90)">7 from A</text>  
<text transform="translate(66 315) rotate(-90)">3 from B</text>  
<text x="185" y="160">Both A</text>  
<text x="185" y="182">7 × 7 = 49</text>  
<text x="335" y="310">Both B</text>  
<text x="335" y="332">3 × 3 = 9</text>  
<text x="335" y="170">Mixed: 21</text>  
<text x="185" y="320">Mixed: 21</text>  
<text x="230" y="392" font-weight="bold">Same source: 49 + 9 = 58 of 100 pairs</text>  
</g>  
</svg>

Each shaded square has a side equal to one source's share, so its area is that share times itself. A large share makes a disproportionately large square. A small share makes a tiny one.

#### From the picture to the formula

The **Herfindahl–Hirschman Index (HHI)** is the shaded fraction of the grid: square each supply share, then add the squares.

$$
HHI = s_1^2 + s_2^2 + \dots + s_n^2
$$

Here $s_1$ is the first source's share, $s_2$ the second's, and so on. For 70/30, $HHI = 0.49 + 0.09 = 0.58$. A value of 1 means a single source. Lower values mean supply is more spread out.

Now suppose $N$ sources have **equal** shares of $1/N$ each. Then $HHI = N \times (1/N)^2 = 1/N$. Rearranging gives $N = 1/HHI$. Applying this to any split gives the **effective number of sources**:

$$
N_{\text{eff}} = \frac{1}{HHI}
$$

It answers: "How many equal-sized sources would be this concentrated?" The 70/30 split gives $1/0.58 \approx 1.72$. You have two supplier names but less than two equal suppliers' worth of spread.

#### The procedure

```mermaid
flowchart TD
A["Pick one item and one time period"] --> B["Decide what counts as one source"]
B --> C["Compute each supply share"]
C --> D{"Do shares add to 1?"}
D -- "No" --> C
D -- "Yes" --> E["Square each share and add: HHI"]
E --> F["Divide 1 by HHI: effective sources"]
F --> G["Check what the number cannot see"]
```

#### Worked example: the cheap consolidation

A device maker buys 100,000 microcontrollers (small control chips) a year. Procurement proposes moving most volume to Supplier A, which has the lowest unit price. The total cost of ownership (TCO) ledger is already built. Assume its per-unit figures hold at both sets of volumes.

| Supplier | Unit price | TCO per unit | Units now | Units proposed |
| --- | --- | --- | --- | --- |
| A | $4.00 | $4.66 | 50,000 | 90,000 |
| B | $4.30 | $4.58 | 30,000 | 10,000 |
| C | $4.50 | $4.85 | 20,000 | 0 |

**Step 1. Fix the item and period:** this one chip, for one year. *Why:* mixing different parts can hide a part that has only one source.

**Step 2. Define a source:** a supplier company. *Why:* the worry here is a whole company failing to deliver.

**Step 3. Compute shares.** Now: 0.50, 0.30, 0.20. Proposed: 0.90, 0.10. *Why:* shares put plans of any size on the same scale. Both sets add to 1.

**Step 4. Square and add.**

$$
HHI_{\text{now}} = 0.25 + 0.09 + 0.04 = 0.38
$$

$$
HHI_{\text{proposed}} = 0.81 + 0.01 = 0.82
$$

*Why:* squaring gives each source the weight of its square in the grid.

**Step 5. Invert.** Now: $1/0.38 \approx 2.63$. Proposed: $1/0.82 \approx 1.22$. *Why:* "2.63 falling to 1.22 equal suppliers" is easier to judge than two decimals.

**Step 6. Put it beside the money.**

|  | Now | Proposed | Change |
| --- | --- | --- | --- |
| Spend at unit price | $419,000 | $403,000 | saves $16,000 |
| Total cost of ownership | $467,400 | $465,200 | saves $2,200 |
| HHI | 0.38 | 0.82 | much more concentrated |

*Why:* HHI is not a cost, so keep it as a separate line. The lowest unit price is not the lowest TCO: B is cheaper than A on the full ledger. The proposal gives up most of its spread to save $2,200.

### Faded Example

A maritime case shows why carrier shares matter. Hanjin Shipping, then a major container line, filed for court receivership (court-supervised insolvency) in August 2016, and cargo on its ships was stranded. A shipper with every booking on that line had an HHI of 1 for its carriers.

Your firm buys on FCA terms, so you choose the main carrier. You ship 200 TEU a year. A rate offer would change the split:

| Carrier | TEU now | TEU proposed |
| --- | --- | --- |
| P | 120 | 160 |
| Q | 50 | 40 |
| R | 30 | 0 |

> [!question] Fill in steps 2 to 4
>
> 1. Shares (done for you): now 0.60, 0.25, 0.15. Proposed 0.80, 0.20, 0.
> 2. HHI now = ____ and proposed = ____
> 3. Effective number of carriers now = ____ and proposed = ____
> 4. The seller then suggests switching to CIP "so carrier concentration is our problem, not yours." What actually changes?

> [!check]- Answer & Why  
> **2.** Now: $0.36 + 0.0625 + 0.0225 = 0.445$. Proposed: $0.64 + 0.04 = 0.68$. A carrier with zero share adds nothing.
>
> **3.** Now: $1/0.445 \approx 2.25$. Proposed: $1/0.68 \approx 1.47$. The offer takes you from more than two carriers' worth of spread to about one and a half.
>
> **4.** Under CIP the seller contracts and pays for carriage and insurance to the named destination, but risk still passes to you when the goods are handed to the first carrier at origin. You would bear transit risk on carriers you no longer choose, and you might not know their shares. The concentration has not gone away. You have lost direct control of it. The seller's insurance may cover physical loss or damage, but that does not make a stranded shipment arrive on time.

### Boundary Conditions & Failure Modes

The arithmetic is simple. The errors come from what you feed it and what you read into it.

**1. Wrong definition of source.** One company supplies you 60% from one plant and 40% from another. By company, HHI is 1. By plant, it is $0.36 + 0.16 = 0.52$. Match the definition to the event: a plant for a fire, a company for a bankruptcy.

**2. Pooling different items.** You spend $900,000 on casings split evenly among three suppliers, and $10,000 on a chip from a fourth. Pooled by spend, HHI is about 0.33, or three effective suppliers. The chip's own HHI is 1. If the product cannot ship without it, the pooled number misleads. Compute **part by part**.

**3. Ignoring the largest share.** Compare two plans:

| Plan | HHI | Effective sources | Lost if largest source stops |
| --- | --- | --- | --- |
| 50 / 50 | 0.50 | 2.0 | 50% |
| 60 / 10 / 10 / 10 / 10 | 0.40 | 2.5 | 60% |

The second is less concentrated overall but has the bigger single hit. Report the largest share next to HHI.

**4. Reading HHI as a risk of disruption.** The 0.58 in the grid is the chance that two drawn chips share a source. It is **not** a 58% chance of anything failing. HHI says nothing about how often a source fails, what a stopped day costs, or whether another supplier can deliver more.

**5. Stopping at tier 1.** Two suppliers split 50/50 give an HHI of 0.50 whether or not a single point of failure sits further upstream. Dual sourcing at tier 1 does not show that such a point is gone.

**6. Mixing scales and borrowing thresholds.** Some reports use percentages instead of decimals, so 0.38 becomes 3,800 on a 10,000-point scale. The US Justice Department's merger guidelines treat markets above 1,800 as highly concentrated. That threshold is for judging competition among sellers in a market. It is not a safety limit for your own purchases. [justice](https://www.justice.gov/atr/merger-guidelines/applying-merger-guidelines/guideline-1)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the reshoring proposal  
> A sensor chip now comes from two overseas suppliers, split 55/45. A proposal moves 90% to one new domestic supplier and leaves 10% with the larger overseas one. Its sponsor says: "Reshoring lowers our risk, and we still have two suppliers."
>
> Compute HHI and the effective number of sources before and after. Then judge the claim.

> [!check]- Answer & Why  
> **Before:** $0.3025 + 0.2025 = 0.505$, so $N_{\text{eff}} \approx 1.98$.
>
> **After:** $0.81 + 0.01 = 0.82$, so $N_{\text{eff}} \approx 1.22$.
>
> **Judgment:** the claim is not established. The supplier count stays at two, but concentration rises sharply and the largest share goes from 55% to 90%. Bringing supply home may reduce some exposures, such as delays on a long ocean leg, but HHI cannot show that. The sponsor needs evidence on how likely and how costly a failure of the domestic source is, and a TCO ledger. "Domestic" alone supplies neither.

> [!question] Transfer: hospital gloves  
> A hospital buys one type of glove from nine suppliers: one gives 60% and eight give 5% each.
>
> (a) Is this more or less spread out than four suppliers at 25% each?  
> (b) Which lowers HHI more: **Option X**, adding a tenth supplier with 5% taken from the largest, or **Option Y**, moving 15 points from the largest to one existing small supplier?

> [!check]- Answer & Why  
> **(a) Less spread out.** Nine-supplier plan: $0.36 + 8 \times 0.0025 = 0.38$, or 2.63 effective sources. Four equal suppliers: $4 \times 0.0625 = 0.25$, or 4 effective sources. Nine names behave like fewer than three.
>
> **(b) Option Y.**
>
> - X gives shares of 55% plus nine at 5%: $0.3025 + 9 \times 0.0025 = 0.325$, or about 3.08 effective sources.
> - Y gives shares of 45%, 20% and seven at 5%: $0.2025 + 0.04 + 7 \times 0.0025 = 0.26$, or about 3.85 effective sources.
>
> Y shrinks the big square much more while adding no new name. A real decision would also weigh the TCO of each option and whether the small supplier can deliver four times its current volume.

### Retention Anchors

**Decision triggers**

- "We have two (or five) suppliers": ask for the shares.
- "Consolidate for a better price": compute HHI before and after, and compare TCO as well as unit price.
- "Reshore" or "make it in-house": count your own plant or the new source as a share like any other.

**Invariants**

- Shares of one item over one period add to 1.
- HHI is the chance that two random units (first one put back) share a source.
- $N_{\text{eff}} = 1/HHI$. It equals the supplier count only when shares are equal, and is smaller otherwise.
- Moving volume from a larger source to a smaller one, without overshooting into a more uneven split, lowers HHI.

**Error traps**

- Thinking a second supplier halves concentration: that happens only at 50/50.
- Counting names instead of squaring shares.
- Pooling parts and losing the sole-sourced one.
- Treating a low tier-1 HHI as proof of safety.

## The Diamond: Two Suppliers That Are Really One

## The Diamond: Two Suppliers That Are Really One

### Advance Organizer

In **See the Network**, you have traced suppliers past tier 1 and measured how concentrated they are. This unit joins the two skills and answers one question: **can a supply base that looks split in two still fail all at once?**

Quick refreshers:

- **Chance as counting:** imagine many years and count the ones where the event happens.
- **Mapping past tier 1:** tier 1 sells to you, and tier 2 sells to tier 1.
- **Measuring concentration:** square each source's share and add them to get the HHI. With shares as decimals, the effective number of sources is $1/\text{HHI}$.

> [!question] Entry Prediction  
> You buy the same circuit module from Supplier A and Supplier B. Each one is unable to deliver in 19 years out of 100. In how many years out of 100 are **both** unable to deliver?
>
> (a) About 4 (b) 19 (c) You cannot tell from this information
>
> Commit to an answer and a reason before reading on.

> [!check]- Answer & Why  
> **(c).** The figure of about 4 comes from $0.19 \times 0.19$, which is valid only if one supplier's trouble tells you nothing about the other's. The two scorecards cannot show whether that is true. You need to know what sits behind each supplier.

---

### Intuition to Formalism

#### Concrete: the pump maker's second supplier

*The firm and all its numbers are illustrative.*

Harbor Pumps once assembled its own controller modules (small circuit boards that run a pump). It decided to buy them instead, from two separate assemblers: A in one country and B in another. Management reported that the single point of failure was gone.

Buying also moved purchasing decisions out of sight. Harbor no longer chose, or even saw, the materials inside each module. Both assemblers used processors whose base layer contains a thin **insulating film**, and both processors traced back to the same film maker.

The film maker stops. Neither A nor B can ship. Harbor's buyer argues:

> "A sold to us FCA Penang and B sold CIP Rotterdam. Different terms, so different risks."

The terms do not help. FCA and CIP say where the risk of **loss or damage to the goods** passes from seller to buyer. Modules that were never built never reach that point. Whether A or B owes money for failing to deliver depends on the sales contract, and no payment puts a module on Harbor's line.

A real material fits this pattern. **Ajinomoto Build-up Film** is an insulating film used in many high-performance processor packages, and one firm, Ajinomoto, is widely reported to supply the great majority of it. The stoppage in the Harbor story is hypothetical.

#### Representational: see the neck

<!-- tapestry-visual:start id=ch06.it03.v1 -->
![Diamond-shaped network in which a clamp on one narrow channel from a shared film maker leaves the channels through Supplier A and Supplier B empty, starving one assembly line.](Attachments/ch06_it03_v1.jpg)
*Two suppliers, one neck: a single pinch empties both branches.*
<!-- tapestry-visual:end id=ch06.it03.v1 -->

The **shared film maker** feeds both **Supplier A** and **Supplier B** through one **neck**, so **your assembly line** loses both streams together. The picture has one limit: real supply does not run dry instantly, because goods already made or in transit keep arriving for a while.

This shape is a **diamond**: two tier-1 suppliers depend on one **shared sub-tier supplier** (a supplier behind your suppliers). Compare the two wirings:

```mermaid
flowchart LR
    subgraph D["Diamond: shared tier 2"]
        X["Film maker X"] --> A1["Supplier A"]
        X --> B1["Supplier B"]
        A1 --> H1["Your line"]
        B1 --> H1
    end
    subgraph S["Split: separate tier 2"]
        X2["Film maker X"] --> A2["Supplier A"]
        Y2["Film maker Y"] --> B2["Supplier B"]
        A2 --> H2["Your line"]
        B2 --> H2
    end
```

#### Worked Example 1: count the joint failures

**Setup.** Each year:

- A film maker fails in 1 year out of 10.
- Each assembler also fails for its own reasons (fire, breakdown, strike) in 1 year out of 10.
- Either kind of failure stops that assembler.
- "Both down" means their outages overlap that year.
- Apart from the shared film maker, failures are unrelated.

Count 10,000 years.

**Step 1: find each supplier's own scorecard.** A supplier delivers only if its film maker **and** its own plant both work: $0.9 \times 0.9 = 0.81$. So it is down in 19% of years, or 1,900. *Why:* this is identical in both wirings, so any difference later comes from the wiring alone.

**Step 2: split wiring.** A and B have separate film makers. Among A's 1,900 bad years, B is bad at its usual 19% rate, giving **361 joint years**. *Why:* A's trouble tells you nothing about B.

**Step 3: diamond, film fails.** This happens in 1,000 years, and **both** stop in all of them. *Why:* one event reaches two suppliers.

**Step 4: diamond, film works.** In the other 9,000 years, both plants must fail by coincidence: $9{,}000 \times 0.1 \times 0.1 = 90$.

**Step 5: add.** The diamond has $1{,}000 + 90 =$ **1,090 joint years**.

| Out of 10,000 years | Split | Diamond |
| --- | --- | --- |
| A down | 1,900 | 1,900 |
| B down | 1,900 | 1,900 |
| Both down | 361 | 1,090 |
| When A is down, how often is B down too? | 19% | about 57% |

The scorecards match, yet joint failure is about three times as frequent in the diamond.

#### Abstract: the invariant

- **Independent failures:** learning that A is down does not change the chance that B is down. Only then may you multiply the two scorecards.
- **Common-cause failure:** one event takes down several nodes together.

Let $q$ be the chance the shared source fails, and $p_A, p_B$ the chances of each supplier's own unrelated failure:

$$
P(\text{both down}) = q + (1-q)\,p_A\,p_B
$$

So $P(\text{both down}) \ge q$. **If a source's failure stops every branch, joint failure can never be rarer than that source's failure.**

> [!question] Faded Example  
> Now the shared film maker fails in 2 years out of 10. Each plant's own failure rate stays at 1 in 10. Over 10,000 years, Step 1 gives each supplier $0.8 \times 0.9 = 0.72$ working, so 28% down.
>
> Complete the joint-failure counts for (i) split wiring and (ii) the diamond.

> [!check]- Answer & Why  
> **Split:** $10{,}000 \times 0.28 \times 0.28 = 784$. Separate film makers allow multiplication.
>
> **Diamond:** 2,000 film-failure years, plus $8{,}000 \times 0.1 \times 0.1 = 80$, for **2,080**. Multiplying the scorecards would miss that the 2,000 film years hit both at once.

---

### First-Principles Mechanism & Misconceptions

#### Why the second supplier stops protecting you

A second supplier helps only against causes that hit one branch and spare the other. A shared node lies on **both** paths to your line, so it remains a single point of failure, one tier higher than you were looking.

#### Recompute concentration at the deeper tier

**Worked Example 2.** A supplies 60% of your modules and buys all its film from X. B supplies 40% and buys half from X and half from Y.

1. **Tier 1:** $0.6^2 + 0.4^2 = 0.52$, so $1/0.52 = 1.92$ effective sources.
2. **Trace each path** by multiplying shares. A to X is $0.60$. B to X is $0.40 \times 0.5 = 0.20$. B to Y is $0.20$.
3. **Merge by upstream company before squaring.** X is $0.80$ and Y is $0.20$. *Why:* two paths to X are still one X.
4. **Tier 2:** $0.8^2 + 0.2^2 = 0.68$, so $1/0.68 = 1.47$ effective sources.

Squaring the three paths separately would give $1/0.44 = 2.27$, inventing diversity that does not exist.

**Keep going upstream.** If X and Y both buy an essential resin from one maker Z, then at tier 3 Z's share is 1.00 and the effective number is **1**. Compute this separately for each required input at each tier.

> [!question] Faded Example  
> A now supplies 70% and buys only from X. B supplies 30%, split evenly between X and Y. Find the effective number of film sources.

> [!check]- Answer & Why  
> X is $0.70 + 0.15 = 0.85$ and Y is $0.15$. HHI is $0.7225 + 0.0225 = 0.745$, giving about **1.34**. Tier 1 shows about 1.72, but most of both branches converges on X.

#### Where the rule stops

- The floor $q$ assumes a source failure really stops every branch. If a supplier can keep shipping through it, joint failure can be lower.
- Effective sources measure **how shares are spread**. They are not failure probabilities.
- Finding no shared supplier does not prove independence. Unmapped tiers or other common causes may remain.

#### Misconception 1: "Dual sourcing removes correlated tier-2 chokepoints"

**Predict:** you add a third assembler that also uses film maker X. Can joint failure fall below 10 years in 100?

**Refute:** no. In X's failure years, all three stop. With the numbers above, the count approaches 10 in 100 as you add assemblers but cannot go below it.

**Repair:** ask what each new supplier **does not share** with the others.

#### Misconception 2: "Separate companies fail independently"

**Predict:** A and B have different owners, countries, and contracts. Is that enough?

**Refute:** in the diamond, B's chance of being down rises from 19% to about 57% once you know A is down.

**Repair:** independence is a property of the **causes**, so trace the inputs.

#### Misconception 3: "The lowest unit price gives the lowest TCO"

**Predict:** A is fixed and uses film X. You must choose the second supplier for 50,000 modules a year.

- **B1:** $38 per module, uses film X.
- **B2:** $40 per module, uses film Y.

Assume a year with exactly one supplier down costs $200,000, a year with both down costs $2,000,000, and all other cost lines are equal. Expected cost is frequency times loss.

**Refute:**

| Annual ledger | B1 (diamond) | B2 (split) |
| --- | --- | --- |
| Purchases from B | $1,900,000 | $2,000,000 |
| Exactly one down | 16.2% → $32,400 | 30.78\% → $61,560 |
| Both down | 10.9% → $218,000 | 3.61\% → $72,200 |
| **Total** | **$2,150,400** | **$2,133,760** |

B2 wins despite its higher price. It has **more** one-supplier years but far fewer both-down years.

**Repair:** price the joint outage inside TCO. The answer is not automatic: if a both-down year cost only $1,500,000, B1 would be cheaper.

#### Misconception 4: "Reshoring automatically lowers risk"

**Predict:** you move B's work to a domestic plant whose own failure rate is half as high (5 in 100), but it still uses film X.

**Refute:** B's scorecard improves from 19% to 14.5% down. Joint failure only moves from 10.9% to $0.1 + 0.9 \times 0.1 \times 0.05 = 10.45\%$.

**Repair:** reshoring changes **where a node is**. Check whether it also changes **what the node depends on**, and whether the new plant really is more reliable.

---

### Contrasting Cases

| Case | What looks separate | What is shared | Verdict |
| --- | --- | --- | --- |
| **Substrate film** (Harbor story) | Two module assemblers | Film maker behind both | Diamond at a deeper tier |
| **Laser neon** | Many chipmakers | Upstream gas producers | Possible diamond several tiers up |
| **One ship** | Two freight forwarders | The carrier's vessel | Common cause in transport |
| **Non-example:** split film | Two assemblers | No shared source found | No diamond at the traced tiers |

**Laser neon.** Chip factories use neon gas in the lasers that print circuit patterns. In 2022, the war halted two Ukrainian producers, Ingas and Cryoin. Reuters estimated they had supplied roughly 45–54% of the world's chip-grade neon. The feared broad factory stoppages did not materialize, helped by existing stocks and other supply. A shared source shows **exposure**, and the actual damage depends on more than the diagram.

**One ship.** Your two forwarders book containers on the same vessel, and it catches fire. Both shipments can be delayed or damaged together. If general average is declared, cargo owners on both bookings may have to contribute. Two forwarders did not give you two carriers.

---

### Exit Check

Answer each without looking back.

> [!question] 1. Mechanism recall  
> Why can adding more tier-1 suppliers fail to push joint failure below a certain level?

> [!check]- Answer & Why  
> If all of them depend on one source whose failure stops them, every source-failure year is a joint-failure year. More suppliers reduce only the coincidence of their **own** failures. The shared source's frequency $q$ is the floor.

> [!question] 2. Discrimination  
> Which contain a common cause?
>
> (i) Two sensor suppliers in different countries whose chips both require one laser-gas producer.  
> (ii) Two packaging suppliers with separate inputs, each exposed only to fires at its own plant, with unrelated causes.  
> (iii) One company's two plants, both buying an essential resin from one maker.

> [!check]- Answer & Why  
> **(i) and (iii).** In each, one upstream stoppage can reach both branches. It makes no difference whether the branches are separate companies or plants of one company. **(ii)** is independent as described, so two fires in the same year would be coincidence.

> [!question] 3. Novel transfer  
> A bicycle maker splits wheels 50/50 between P and Q. P's rims come from shaper M, and Q's from shaper N. Both M and N buy all their aluminium from smelter S, which fails in 5 years out of 100 and stops both chains when it does.
>
> (a) Find the effective sources at tiers 1, 2, and 3.  
> (b) What is the lowest possible joint-failure frequency for P and Q?  
> (c) A manager says, "We buy FCA from both, so the seller carries this risk until handover." Respond.

> [!check]- Answer & Why  
> **(a)** Tier 1 is 2 and tier 2 is 2, but tier 3 is **1**, because S holds the whole share. Stopping at tier 2 would miss the diamond.
>
> **(b)** At least **5 years in 100**, since every smelter failure stops both.
>
> **(c)** FCA allocates loss or damage to goods around handover. It does not make missing wheels appear. Liability for non-delivery is a sales-contract question, and the buyer's line can stop either way.

> [!question] 4. Spiral link: the missing chip and concentration  
> A carmaker buys modules from three suppliers with shares of 40%, 35%, and 25%. The first two use chips from foundry F (a factory that makes chips for other firms). The third uses foundry G. Compare effective sources at the module and foundry tiers. What does this mean for the earlier missing-chip problem?

> [!check]- Answer & Why  
> Modules: $0.40^2 + 0.35^2 + 0.25^2 = 0.345$, so about **2.9** effective sources.
>
> Foundries: F is $0.75$ and G is $0.25$, so HHI is $0.625$, or **1.6** effective sources.
>
> A capacity shortfall at F could affect suppliers carrying 75% of the carmaker's module volume. Three module contracts can still leave a car waiting on one chip source.

---

### Retention Anchors

**Primitives**

- **Diamond:** separate tier-1 branches share one deeper source.
- **Common cause:** one event, several failures.
- **Independence:** one failure does not change the odds of the other.

**Causal edges**

- Shared source stops → every dependent branch stops → the second supplier cannot cover.
- Trace paths → merge shares by upstream company → square and add → invert.
- Contract two names → still inspect what both names buy.

**Refuted shortcuts**

- Two suppliers do not guarantee two sources.
- Different companies do not guarantee independent failure.
- The lowest price does not guarantee the lowest TCO.
- Reshoring does not guarantee lower risk.

## Floods, Straits, and Export Controls

## Floods, Straits, and Export Controls

### Advance Organizer

**Position:** Chapter 6, *See the Network: Concentration and Chokepoints*.

**What you already have:**

- **The Diamond:** two direct (tier 1) suppliers that buy from one shared tier 2 source are really one source.
- **The Long Way Round:** a detour lengthens each round trip, so keeping a weekly sailing takes more ships.

**Problem solved here:** suppliers can stop together even when they share no owner and no sub-supplier. They only need to share a *condition*: the same ground, the same sea passage, or the same government permission.

> [!question] Entry Prediction  
> You buy a motor part 50/50 from two rival firms. They have different owners and different sub-suppliers, so your supplier list shows two equal sources. Both factories sit in one **industrial estate** (a zoned park where many factories share land, roads and drainage). A river floods the estate. How much of your supply stops, and why?

> [!check]- Answer & Why  
> Potentially **all of it**. Water reaches places, not company names. The two firms are independent in ownership but exposed to a **common cause**: one event that hits both. For flood risk, you have one source.

### Concrete-to-Abstract Model

#### Case 1: Shared ground

In 2011, floods in Thailand swamped industrial estates north of Bangkok. Many makers of hard disk drives and drive parts stopped at about the same time, in a country that then built roughly two-fifths of the world's drives. Buying from a second firm helped little if that firm, or its parts supplier, was under the same water.

In this unit's practice version, rival suppliers **Kestrel** and **Marlin** occupy opposite ends of one estate.

<!-- tapestry-visual:start id=ch06.it04.v1 -->
![Two different factories at opposite ends of one industrial estate, both standing in the same continuous floodwater that also covers their shared road.](Attachments/ch06_it04_v1.jpg)
*Two firms, two factories, one flood: separate ownership does not separate exposure.*
<!-- tapestry-visual:end id=ch06.it04.v1 -->

**Geographic clustering** means that sources sit close enough, or on the same hazard, for one event to hit them together. A *hazard zone* is the area one event can reach: a flood plain, an earthquake fault region, a typhoon path, or one electricity grid.

#### Case 2: Shared passage

A **route or port chokepoint** is a narrow passage or single gateway that many shipments must use.

| Passage event | Is there another sea way? | Main effect |
| --- | --- | --- |
| Suez Canal blocked for six days, 2021 | Yes, around Africa | Delay, queues, longer voyages |
| Strait of Hormuz, 2026 | No, for ports inside the Persian Gulf | Cargo can be trapped |

As of December 2026, UK maritime monitors put Hormuz traffic about 80% below pre-war levels. [turkiyetoday](https://www.turkiyetoday.com/region/strait-of-hormuz-traffic-plunges-80-as-iran-bans-israel-linked-ships-3234359)

A detour still costs capacity. If a round trip grows from 70 to 84 days, one sailing per week needs $84/7 = 12$ ships where it needed $70/7 = 10$.

**The Incoterms dispute.** You buy "CIF Rotterdam". Your containers are loaded in Thailand, then the ship is diverted by a chokepoint. You argue: "The seller paid freight to Rotterdam, so this is the seller's problem."

| Question | Answer under CIF |
| --- | --- |
| Who bought carriage to Rotterdam? | Seller |
| Where did risk of loss or damage pass? | On board at the loading port, so **the buyer** bears it during the voyage |
| Does the seller's minimum insurance cover war damage? | No. War cover must be added at the buyer's request and cost |
| Is lost production from late arrival insured? | Ordinary cargo insurance generally does not cover delay |

Extra charges from a diversion depend on the carriage and sales contracts. Paying the freight does **not** mean carrying the route risk.

#### Case 3: Shared permission

An **export control** is a government rule requiring a licence (official permission) before certain goods or technology may leave, or go to certain users. A **policy chokepoint** is such a rule when many supplies must pass through it.

**A make-or-buy failure in semiconductors.** Nexperia, a Dutch chipmaker with a Chinese owner, sent silicon **wafers** (thin discs carrying many unfinished chips) to its *own* plant in Dongguan, China, to be cut, encased and tested. That plant handled about 70% of the company's packaging and testing capacity. In October 2025, after the Dutch government intervened in the company, China barred Nexperia China and its subcontractors from exporting specified finished components. The Dutch parent later stopped sending wafers to the plant. Carmakers felt it: Honda cut vehicle production in North America. [nexperia halts wafer supply to chinese unit amid deepening spat 102378833 +2](https://www.caixinglobal.com/2025-11-03/nexperia-halts-wafer-supply-to-chinese-unit-amid-deepening-spat-102378833.html)

```mermaid
flowchart LR
    W["Wafers made in Europe"] -->|"later halted by Dutch parent"| D["Nexperia's own plant, Dongguan"]
    G{{"Chinese export rule"}} -.->|"blocks exit"| D
    D -->|"finished chips stopped"| C["Carmakers"]
```

Owning the plant ("make" rather than "buy") did not give the company control over whether its output could leave.

**A policy chokepoint also has a calendar.** China's April 2025 licence controls on seven **rare earths** (metals used in strong magnets and other parts) remained in effect in December 2026. A wider package from October 2025 had been suspended, and on 24 December China announced that the related trade truce agreements will be extended until July 10, 2027. A suspended rule is paused, which is different from gone. [spglobal](https://www.spglobal.com/energy/en/news-research/latest-news/metals/120126-chinas-rare-earth-battery-controls-put-68-trillion-in-global-output-at-risk-iea)[note](https://note.com/cfm_datalab/n/nf6722dadc6d3?hl=en)

**Incoterms link:** under EXW the buyer handles export clearance. Under the other rules, such as FCA, FOB, CIF and DAP, the seller does. That assigns the *task* of getting permission. Who pays if permission is refused depends on the rest of the sales contract.

#### The structural model: Ground, Passage, Permission

Lay three overlays on the same network map.

```mermaid
flowchart LR
    P{{"PERMISSION: one country's export licence"}}
    P -.-> A["Magnet firm 1"]
    P -.-> B["Magnet firm 2"]
    P -.-> C["Magnet firm 3"]
    subgraph GZ["GROUND: one flood-prone estate"]
        K["Kestrel, Thailand, 40%"]
        M["Marlin, Thailand, 35%"]
    end
    O["Osprey, Vietnam, 25%"]
    A --> K
    B --> M
    C --> O
    K --> S{{"PASSAGE: Suez Canal"}}
    M --> S
    O --> S
    S --> R["Buyer, Rotterdam"]
```

**Invariant:** sources can fail together when they all depend on one condition. To find the groups, ask of each hazard zone, passage and rule: *"If this one thing happens, which sources are hit?"* The number of firm names does not answer that question.

### Worked -> Faded Practice + Misconception Repair

#### Worked Example A: Recount the sources

All numbers in the practice examples are invented. Use the network above. HHI is the sum of squared percentage shares, and effective sources $= 10{,}000/\text{HHI}$.

**Step 1: Count by firm.** This is the starting view.

$$
40^2+35^2+25^2=3{,}450 \quad\Rightarrow\quad 10{,}000/3{,}450 \approx 2.9
$$

**Step 2: Overlay ground.** Kestrel and Marlin flood together, so merge them into one 75% group *before* squaring.

$$
75^2+25^2=6{,}250 \quad\Rightarrow\quad 1.6
$$

**Step 3: Overlay passage.** All three use Suez, so 100% is exposed. There is a route around Africa, so record **delay and extra cost**, not an automatic stop.

**Step 4: Overlay permission.** The three magnet firms are different, but all sit under one licensing rule. If licences are refused, the group is 100%.

$$
100^2=10{,}000 \quad\Rightarrow\quad 1.0
$$

**Why this works:** each count answers a separate "what happens?" question. Three suppliers behave like 2.9 sources by ownership, 1.6 under a flood, and 1 under a licence refusal. This assumes magnet stocks do not cover the interruption.

#### Worked Example B: Cheapest price versus total cost

Two plans buy 100,000 units a year, split 50/50:

- **Plan P:** Kestrel + Marlin (same estate), $20.00 per unit.
- **Plan Q:** Kestrel + Falcon (a separate site in Malaysia), $20.60 per unit.

Assumptions: a full stoppage costs $100,000 per day in lost margin, and losing half the supply costs half that. An interruption lasts 60 days. The estate floods in 4 years out of 100. Falcon's site is interrupted in 1 year out of 100. All other costs are equal.

| Annual line | Plan P | Plan Q |
| --- | --- | --- |
| Purchases | $2,000,000 | $2,060,000 |
| Expected cost, estate flood | $0.04\times\$6{,}000{,}000=\$240{,}000$ | $0.04\times\$3{,}000{,}000=\$120{,}000$ |
| Expected cost, Falcon site | $0 | $0.01\times\$3{,}000{,}000=\$30{,}000$ |
| **Compared total** | **$2,240,000** | **$2,210,000** |

Q costs $0.60 more per unit but $30,000 less per year, because one flood no longer takes out both suppliers. "Expected" means an average over many years, not a bill that arrives every year.

**What Q did not fix:** if Falcon's magnets fall under the same licence rule, that exposure remains in both plans.

#### Faded Practice: Your turn

A buyer imports plastic resin (the raw pellets for molded parts) into Singapore.

| Supplier | Loading location | Share |
| --- | --- | --- |
| Red | Port inside the Persian Gulf | 50% |
| Blue (different owner and country) | Another port inside the Gulf | 30% |
| Green | Houston, USA | 20% |

**Step 1 (done):** by firm, $50^2+30^2+20^2=3{,}800$, giving about 2.6 effective sources.

> [!question] Faded Steps 2 and 3  
> **2.** Apply the Hormuz overlay. Recompute HHI and effective sources.  
> **3.** Red sells "CIF Singapore". The resin is on board, and the ship is then damaged by a military attack while leaving the Gulf. Who bears the loss, and does the seller's minimum insurance pay?

> [!check]- Answer & Why  
> **2.** Red and Blue share the passage: $80^2+20^2=6{,}800$, so $10{,}000/6{,}800\approx1.5$. Different owners and countries do not give their cargo different exits.
>
> **3.** The **buyer** bears it, because risk passed when the goods were on board. The minimum CIF cover excludes war risks, so it would not pay unless war cover had been added. Had the goods still been waiting on the quay, they would not yet be on board and the risk would still be the seller's.
>
> **Check the port, not only the country:** a port in a Gulf state that lies *outside* the strait does not share this exit condition.

#### Misconception Repair

| Tempting belief | Why it fails | Repair |
| --- | --- | --- |
| "Different owners means different risks." | Floods, straits and licence rules do not sort by owner. | Group by shared condition. |
| "A chokepoint is always a place on a map." | A licence rule can stop goods while factories, ports and ships all work. It may apply only to some destinations or users. | Draw permissions as their own overlay. |
| "Lowest unit price gives lowest TCO." | Plan P was cheaper per unit and dearer in total. | Add the expected disruption cost to the ledger. |
| "Two suppliers remove the chokepoint." | Both may depend on one tier 2 or tier 3 condition. | Trace upstream, then recount. |
| "Bringing production home lowers risk." | The home site has its own hazards and may still import restricted inputs. | Redraw all three overlays for the *new* network. |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using the word "diamond", explain why adding a supplier owned by another firm, in another country, might leave your risk of a full stoppage unchanged.

> [!check]- Answer & Why  
> A stoppage follows the **conditions supply depends on**. If the new supplier still needs the same input area, passage or permission as the old one, a single event can stop both. A new firm name and country add protection only against events the two do *not* share.

> [!question] 2. Transfer to a new plan  
> A buyer sources LED drivers (the small power units behind lamps):
>
> - **S1**, Penang, 30%
> - **S2**, Shenzhen, 45%, using locally made capacitor film
> - **S3**, Monterrey, 25%
>
> A capacitor stores electric charge, and these use a thin plastic film. S1 and S3 buy capacitors from different firms, but both firms get film from **one plant in a river valley**. Assume any interruption there outlasts the stock on hand.
>
> (a) Compare effective sources by firm with effective sources under a flood in that valley.  
> (b) A manager proposes moving S2's share to a new plant in the buyer's home country, which would use film from the same valley plant. "Production comes home, so risk falls." Judge the claim.

> [!check]- Answer & Why  
> **(a)** By firm: $30^2+45^2+25^2=3{,}550$, giving about **2.8**. Under the valley flood, S1 and S3 form one 55% group: $55^2+45^2=5{,}050$, giving about **2.0**.
>
> **(b)** The claim fails for this hazard. The exposed share rises from 55% to **100%**, so effective sources fall to **1.0**. The move may reduce exposure to sea passages or to Chinese export rules, but the gain cannot be assumed. Check the new plant's own ground hazards, its imported inputs and the permissions they need. Then compare total cost, not unit price or factory address alone.

### Retention Anchors

**Core primitives**

- **Geographic clustering:** shared ground or hazard.
- **Route or port chokepoint:** shared passage or gateway.
- **Policy chokepoint:** shared government permission.

**Causal edges**

- One shared condition → sources are hit together → shares merge → HHI rises → effective sources fall.
- Passage with a detour → longer voyages → delay, cost and more ships needed.
- Lower unit price + greater shared exposure → total cost can be higher.

**Boundary conditions**

- Being in the same country does not prove two sites share a flood. Distant sites can share one river or power grid.
- A passage with no other way out differs from one with a detour.
- HHI by group shows concentration, **not** how likely the event is or how long it lasts.
- Policy rules and suspensions change. Date every permission overlay and recheck it.
- Incoterms allocate delivery tasks, costs and risk. They do not remove a physical or policy chokepoint.

**Three words to run on any sourcing plan:** *Ground, Passage, Permission.*

## Criticality Is Not Spend

## Criticality Is Not Spend

### Advance Organizer

You can now trace a supply network past your direct suppliers, measure how concentrated a purchase is, and spot two suppliers that depend on the same source. That can leave you with a long list of weak points. This unit answers the next question: **which ones matter most?**

A common shortcut is to sort suppliers by how much you pay them each year. That list shows where your money goes. It does not show what stops if a supplier disappears.

Three ideas you already have:

- **Holdup (ch05.it03):** once you depend on assets made specifically for your relationship, such as a custom mold, switching is costly and the other side gains bargaining power.
- **Mapping past tier 1 (ch06.it01):** your suppliers have suppliers, and a loss far upstream can reach you.
- **The diamond (ch06.it03):** two suppliers that buy from the same sub-supplier can fail together.

### Entry Prediction

A plant builds controller modules, which are small computer boxes that run industrial pumps. Every module needs all three inputs below. When the line is fully stopped, the plant loses $200,000 of margin per day. *Margin* is the money sales contribute after variable costs.

To *qualify* a supplier means to test and formally approve it before its parts may go into your product.

| Input | Annual spend | Other sources |
| --- | --- | --- |
| Aluminum housing | $12,000,000 | A second maker, already qualified, can supply everything. Lead time 10 days. |
| Circuit board | $5,000,000 | Several board shops, none yet qualified. Qualifying takes 60 days, then lead time 30 days. |
| Potting gel (sets around the electronics to keep water out) | $90,000 | Another chemical firm sells a similar gel. Qualifying takes 180 days, then lead time 20 days. |

> [!question] Commit before reading on  
> Each supplier is lost, one at a time, and the plant has no stock of that input. Which loss costs the most? Write your ranking and one reason.

> [!check]- Answer & Why  
> **Gel, then board, then housing.** The line stops about 200 days for the gel, 90 for the board and 10 for the housing. The gel is the smallest purchase and the largest loss, because nothing about its price determines how long it takes to replace it.

### Intuition to Formalism

#### Concrete: a cheap part, a stopped car industry

In 1997 a fire hit a plant of Aisin Seiki, a Toyota supplier. It made nearly all of Toyota's brake proportioning valves, small parts that balance braking pressure and cost only a few dollars each. Within days, most of Toyota's assembly lines in Japan had stopped. A car without that valve cannot be sold, however cheap the valve is.

Now return to the pump-controller plant. Suppose the only gel factory you have approved burns down. Another firm sells a similar gel today, but "sells" is not the same as "may go into your module." The new gel might crack in the cold, trap heat or corrode a solder joint. You have to find out, and your customer may have to approve the change.

#### Representational: where the 200 days go

```mermaid
flowchart TD
    F["Day 0: approved gel plant is lost"] --> S["Find a maker of similar gel"]
    S --> T["Test samples inside your module"]
    T --> C["Day 180: change is approved"]
    C --> O["Place the first order"]
    O -->|"20-day lead time"| D["Day 200: usable gel arrives"]
    F -.->|"No stock: line is stopped the whole time"| D
```

**Worked example.** Defaults for this unit: one loss at a time, no stock on hand, every day is a production day, qualifying and the first order happen one after the other, and lost output is never made up.

**Step 1: Ask what stops.** Every module needs all three inputs, so losing any one stops 100% of output. *Why first:* this is set by how the product uses the input, not by what the input costs.

**Step 2: Ask how long until another source is approved.** Housing 0 days, board 60, gel 180. *Why:* an unapproved source cannot supply you, even with a full warehouse.

**Step 3: Add the lead time.** Housing $0+10=10$, board $60+30=90$, gel $180+20=200$ days. *Why:* approval does not put goods on your dock.

**Step 4: Convert to lost margin.** *Why:* money puts a short total stop and a long partial stop on one scale.

| Input | Share stopped | Days stopped | Lost margin | Rank |
| --- | --- | --- | --- | --- |
| Potting gel | 100% | 200 | $200 \times \$200{,}000 = \$40{,}000{,}000$ | 1 |
| Circuit board | 100% | 90 | $90 \times \$200{,}000 = \$18{,}000{,}000$ | 2 |
| Housing | 100% | 10 | $10 \times \$200{,}000 = \$2{,}000{,}000$ | 3 |

The housing costs about 133 times as much per year as the gel. Losing the gel costs 20 times as much as losing the housing.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 205" role="img" width="100%">  
<title>Annual spend compared with days stopped (svg_diagram)</title>  
<text x="0" y="16" font-size="14" font-weight="bold" fill="currentColor">Spend does not predict stoppage (svg_diagram)</text>  
<text x="100" y="44" font-size="13" fill="currentColor">Annual spend (USD)</text>  
<text x="420" y="44" font-size="13" fill="currentColor">Days the line stops</text>  
<g font-size="13" fill="currentColor">  
<text x="0" y="78">Housing</text>  
<text x="0" y="123">Board</text>  
<text x="0" y="168">Gel</text>  
<text x="286" y="78">12,000,000</text>  
<text x="181" y="123">5,000,000</text>  
<text x="108" y="168">90,000</text>  
<text x="435" y="78">10</text>  
<text x="507" y="123">90</text>  
<text x="606" y="168">200</text>  
</g>  
<g fill="`#6b7a8f`">  
<rect x="100" y="60" width="180" height="26" />  
<rect x="100" y="105" width="75" height="26" />  
<rect x="100" y="150" width="1.5" height="26" />  
</g>  
<g fill="`#d9730d`">  
<rect x="420" y="60" width="9" height="26" />  
<rect x="420" y="105" width="81" height="26" />  
<rect x="420" y="150" width="180" height="26" />  
</g>  
<text x="0" y="200" font-size="12" fill="currentColor">Bars are to scale within each panel.</text>  
</svg>

#### Abstract: the rule

A **node** is any point in your network: a supplier, a plant, a port or a route.

- **Substitutability** is how readily something else can do the node's job: another qualified source, a different part or another route. It is a matter of degree, covering how much of the need can be met and after what delay.
- **Time to qualify an alternative** is the time from starting on a replacement until it is approved for use.
- **Node criticality** is how much output stops, and for how long, if the node is lost.

For a full replacement by one new source:

$$
\text{days stopped} = \text{time to qualify} + \text{lead time}
$$

$$
\text{lost margin} = \text{share of output stopped} \times \text{days stopped} \times \text{daily lost margin}
$$

**Invariant:** rank nodes by the consequence of losing them, not by the money you send them.

#### Your turn: a faded example

The same plant buys two more inputs:

| Input | Annual spend | Used in | Other sources |
| --- | --- | --- | --- |
| Connector | $3,000,000 | All modules | Second qualified maker, full volume, 15-day lead time |
| Salt-water coating | $40,000 | Marine model only, 25% of output | 120 days to qualify, then 30-day lead time |

> [!question] Complete steps 2 to 4  
> Step 1 is done: the connector stops 100% of output and the coating stops 25%. Assume each model earns margin in proportion to its share of output. Find the days stopped, the lost margin for each, and which ranks higher.

> [!check]- Answer & Why
>
> - **Connector:** $0+15=15$ days, so $1.00 \times 15 \times \$200{,}000 = \$3{,}000{,}000$.
> - **Coating:** $120+30=150$ days, so $0.25 \times 150 \times \$200{,}000 = \$7{,}500{,}000$.
>
> The coating ranks higher although the connector costs 75 times as much per year. A smaller share of output stopped for ten times as long does more damage. Across all five inputs the order is gel, board, coating, connector, housing.

### First-Principles Mechanism & Misconceptions

#### Why spend and criticality come apart

Spend is price multiplied by quantity. Lost margin depends on output stopped, duration and the margin on **your** product. The input's price appears nowhere in that second calculation.

The reason is that a product needs its parts *jointly*. Having 99.9% of the purchased value on the dock does not let you ship 99.9% of a module. One missing required input holds back every unit that uses it.

#### Why a product on the market is not an available alternative

Between "someone sells it" and "we can ship with it" sits a chain of steps:

- **Proof of performance.** A 1,000-hour humidity test takes about 42 days, and paying more does not shorten the hours.
- **Specific assets.** A custom mold must be built again if the old one is lost or belongs to the old supplier.
- **Redesign.** A chip designed for one foundry (a factory that makes chips designed by others) usually needs substantial rework and retesting to move to another.
- **Outside approval.** Customers or regulators may have to accept the change.
- **Capacity.** An approved maker may be able to supply only part of your need.

#### Misconception 1

> [!question] Predict  
> A manager says, "Our top ten suppliers by spend are 80% of purchases, so reviewing those ten covers our critical suppliers." What could this miss?

> [!check]- Answer & Why  
> **Refute:** the $90,000 gel would not make such a list, yet it was the largest loss in the plant.
>
> **Repair:** start from the bill of materials, the list of everything that goes into the product. For each item ask what stops and for how long. Spend matters for price negotiation and total cost, but it cannot screen out an item from a criticality review.
>
> The same blind spot affects buying on lowest unit price: a quoted price says nothing about what losing that source would cost.

#### Misconception 2

> [!question] Predict  
> "Another firm lists an equivalent gel in its catalogue. We are not really dependent." How many days of output does that catalogue entry protect on day 1?

> [!check]- Answer & Why  
> **Refute:** none. The line still waits for 180 days of qualifying plus 20 days of lead time.
>
> **Repair:** describe an alternative with three facts: *is it approved, how much can it supply, and when would the first usable delivery arrive?*

#### Boundary conditions

- **Qualifying time is an estimate, not a law of nature.** After the Aisin fire, Toyota's supplier network improvised valve production in many other shops, and output was largely restored in about a week. Shared know-how and intense cooperation can compress the time. Do not assume they will without evidence.
- **Two approved sources may still be one node upstream.** If both gel makers buy resin from one plant, losing that plant removes both. Rank the resin plant.
- **Criticality measures consequence, not likelihood.** How often a loss happens is a separate input to expected cost.

### Contrasting Cases

| Case | What stops? | How readily substituted? | Lesson |
| --- | --- | --- | --- |
| **Paint pigment, 2011.** Japan's earthquake and tsunami shut the only plant making Xirallic, a glittering pigment. | Some color options at several carmakers | Poorly in the short term | A stop can be partial. Count the share affected. |
| **Sea route.** From late 2023 many Asia–Europe ships avoided the Suez Canal and sailed around southern Africa. | Arrivals slip by roughly one to two weeks | A known route exists, with no product qualification | A famous chokepoint can have a quicker substitute than an obscure chemical. It still costs time and money. |
| **Nearby gel maker.** You replace the distant gel maker with a local one; lead time falls from 20 days to 5. | All output | Still one approved source; 180 days to qualify another | The stop falls only from 200 to 185 days. Closer does not mean substitutable. |

#### A non-example: the risk-transfer dispute

You buy a container load of gel worth $8,000 on **FCA** terms, so risk passes to you when the seller hands it to your carrier. The container goes overboard. You argue that the seller should replace it free. The seller correctly answers that the risk was already yours.

That dispute decides **who bears the loss of the goods**. Insurance might pay $8,800 (the value plus a customary 10%). It does not decide criticality. With no stock and a 20-day lead time for replacement gel, the line loses:

$$
20 \times \$200{,}000 = \$4{,}000{,}000
$$

An ordinary cargo policy covers the goods, not this lost production. Note also the difference from the factory fire: the supplier survives, so there is nothing new to qualify.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, explain why a $90,000 input can matter more than a $12,000,000 one. Name the quantities that set criticality.

> [!check]- Answer & Why  
> Criticality depends on the share of output that stops and on how long it stays stopped, which you can price using daily lost margin. Duration depends on substitutability, time to qualify, lead time and available capacity. Annual spend determines none of these by itself, and a required cheap input can hold back the whole product.

> [!question] 2. Discrimination  
> Two inputs each have a single supplier (HHI 10,000), and every unit needs both. **Cartons:** $1,500,000 a year, 3 days to approve another box maker, 4-day lead time. **Pressure sensor:** $400,000 a year, similar sensors are on sale, 90 days to qualify, 10-day lead time. Daily lost margin is $200,000. Which is more critical?

> [!check]- Answer & Why  
> **The sensor.** Cartons: $7 \times \$200{,}000 = \$1{,}400{,}000$. Sensor: $100 \times \$200{,}000 = \$20{,}000{,}000$. The concentration figures are identical, so HHI cannot separate them. The sensors on sale do not help until one is qualified and delivered.

> [!question] 3. Novel transfer  
> An e-bike assembler loses $50,000 of margin per fully stopped day. Its original supplier of each item below may be lost for good. Rank the three.
>
> - **Frames** ($4,000,000 a year, all bikes): a qualified second maker can cover only 50%, with a 40-day lead time. A third maker, for the other 50%, needs 90 days to qualify plus 40 days of lead time. Work on both starts on day 0.
> - **Battery-control chip** ($300,000 a year, all bikes): a distributor offers a replacement needing 100 days of testing and certification, then 20 days of lead time.
> - **Special paint** ($60,000 a year, 10% of bikes): 200 days to qualify, then 20 days of lead time.

> [!check]- Answer & Why  
> **Chip, then frames, then paint.**
>
> - **Chip:** $120 \times \$50{,}000 = \$6{,}000{,}000$.
> - **Frames:** all output stops for days 1–40, costing $2,000,000. Half stays stopped for the next 90 days, until day 130, costing $0.5 \times 90 \times \$50{,}000 = \$2{,}250{,}000$. Total $4,250,000.
> - **Paint:** $0.10 \times 220 \times \$50{,}000 = \$1{,}100{,}000$.
>
> A spend list would put frames first by a wide margin. The partial frame source shrinks that loss, while the chip has nothing approved for 100 days.

> [!question] 4. Spiral link  
> A firm outsourced a $2 custom seal, and the supplier owns the only mold. The supplier now demands a 40% price rise. How does criticality explain its leverage, and how is this like a missing chip stopping a car?

> [!check]- Answer & Why  
> A new source needs a new mold and fresh qualification, so walking away would stop output for a long time. The relevant comparison for the firm is the price rise against the cost of that stoppage, not against the $2 price. This is holdup: a relationship-specific asset raises switching cost and time. As with the missing chip, a small required part can hold back a far more valuable product. The difference is that here the supplier can use that fact in a negotiation.

### Retention Anchors

**Primitives**

- **Substitutability:** how much of a node's job something else can do, and how soon.
- **Time to qualify:** the wait before a replacement is approved. Lead time comes on top.
- **Node criticality:** what stops, and for how long, if the node is lost.

**Causal edges**

- Required input lost → the units that use it stop.
- Longer qualifying and lead time → longer stop → more lost margin.
- Custom assets or outside approval → slower switching → higher criticality and more supplier leverage.
- Shared upstream source → "two suppliers" can be lost at once.

**Refuted**

- "Biggest spend means most critical." Spend and consequence are measured by different things.
- "Someone else sells it, so we are covered." Ask whether it is approved, how much it can supply and when it arrives.
- "Two suppliers, or a nearby one, means safe." Check shared sources and time to qualify.

## Chapter 6 Synthesis: See the Network: Concentration and Chokepoints

The chapter in one line: **map what you depend on, find what fails together, then ask what stops and for how long.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Map past tier 1:<br/>required items, sites, links, own sites"] --> B["Find each source's share<br/>of each item"]
    A --> C{"Shared deeper site?<br/>(diamond)"}
    A --> D{"Shared Ground, Passage<br/>or Permission?"}
    B --> E["Group shares that<br/>can fail together"]
    C -->|yes| E
    D -->|yes| E
    E --> F["Recompute HHI and<br/>effective sources"]

    A --> G["What stops if this<br/>site or link is lost?"]
    H["Substitutes, stock, time to qualify,<br/>lead time"] --> I["How long it stops"]
    G --> J["Criticality:<br/>what is lost in total"]
    I --> J

    J --> K["Expected disruption cost"]
    L["Likelihood,<br/>estimated separately"] --> K
    K --> M["Total cost of ownership"]

    F --> N["Choose what to fix first"]
    J --> N
    M --> N
    N -->|"the network changes"| A
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first to ask | Use the second to ask | Failure if you mix them up |
| --- | --- | --- | --- |
| **Supplier list** vs **network map** | Whom do we buy from? | What must work for goods to arrive? | You stop at tier 1 and miss sites, links and your own plants. |
| **Supplier count** vs **effective sources** | How many names are there? | How evenly is volume spread? | A 95/5 split gets treated like a 50/50 split. |
| **Diamond** vs **shared condition** | Do branches depend on the same deeper source? | Can separate sites be hit by the same ground, passage or permission problem? | You find no common supplier and wrongly assume independence. |
| **Passage** vs **Permission** | Can the goods physically get through? | Is the movement or sale allowed? | A new route is offered as the fix for a licence problem. |
| **Spend** vs **criticality** | How much money goes to this item? | What do we lose if it is missing? | A cheap, irreplaceable part gets ignored. |
| **HHI** vs **likelihood** | How concentrated are the sources? | How probable is the disrupting event? | An HHI of 0.50 is misread as a 50% chance of disruption. |
| **Time to qualify** vs **lead time** | How long until a replacement is approved? | How long from order to arrival? | The recovery time is badly understated. |
| **Risk transfer** vs **continuity** | Who pays for the loss? | Can we still get the goods? | Insurance is treated as if it were inventory. |
| **Unit price** vs **TCO** | What does one unit cost to buy? | What does owning this sourcing choice cost, including expected disruption? | A small saving buys a large exposure. |

### Interleaved Practice Set

> [!question] 1. The kettle that looks dual-sourced  
> A kettle maker buys thermostats from A (60%) and B (40%). Both A and B get all their metal discs from plant C. No substitute disc is approved. The company spends far more on cartons, which many firms can supply at once.
>
> What are the effective sources at tier 1 and after tracing upstream? Which deserves attention first, discs or cartons?

> [!check]- Answer & Why  
> **Tier 1:** HHI = 0.6² + 0.4² = 0.52, so effective sources = 1/0.52 ≈ **1.92**.
>
> **After tracing:** 100% depends on C, so HHI = 1 and effective sources = **1**.
>
> **Discs come first.** Losing C stops both thermostat suppliers, and no approved replacement exists. Higher carton spend does not make cartons more critical.

> [!question] 2. The rebalance that looks safer  
> A firm buys a resin from X (50%), Y (30%) and Z (20%). Y and Z are different companies whose plants sit on the same flood plain. A manager proposes a new split of X 30%, Y 30%, Z 40%, saying it is more balanced.
>
> Is the manager right?

> [!check]- Answer & Why
>
|  | By company name | Grouped by flood exposure |
| --- | --- | --- |
| Current HHI | 0.38 | 0.50 (X 50, Y+Z 50) |
| Current effective sources | 2.63 | 2.00 |
| Proposed HHI | 0.34 | 0.58 (X 30, Y+Z 70) |
| Proposed effective sources | 2.94 | 1.72 |
>
> **No, not for flood risk.** The company names look more balanced, but volume moves into the shared hazard. The grouping assumes one flood can stop both Y and Z, which should be checked site by site.

> [!question] 3. Is the backup worth it?  
> A valve costs little per year but has one source. Losing it stops the line, losing USD 100,000 of margin per week. A replacement takes 12 weeks to qualify, then 6 weeks of lead time. There is no stock.
>
> Qualifying a backup in advance costs USD 40,000 per year and would cut the stop to 6 weeks. The estimated chance of losing the main source is 5% per year. Does the backup lower expected TCO?

> [!check]- Answer & Why
>
|  | Without backup | With backup |
| --- | --- | --- |
| Stop length | 18 weeks | 6 weeks |
| Loss if it happens | USD 1,800,000 | USD 600,000 |
| Expected loss per year | USD 90,000 | USD 30,000 |
| Plus backup cost | 0 | USD 40,000 |
| Compared total | USD 90,000 | USD 70,000 |
>
> **Yes, by about USD 20,000 per year.** The break-even probability is 40,000 / 1,200,000 ≈ 3.3%.
>
> This assumes the backup is independent, has enough capacity and costs nothing beyond the USD 40,000. If both sources share an upstream site, the calculated benefit may disappear.

> [!question] 4. "We are insured, and we have two countries"  
> Two suppliers in different countries each provide half of a required part. Both ship through the same strait. The cargo is insured. If the strait closes, the detour delays every arrival by 14 days. You hold 10 days of stock.
>
> What problem remains?

> [!check]- Answer & Why  
> There is a supply gap of about **4 days** (14 − 10). The two countries share one **passage**, so for a closure they behave as one source group.
>
> Insurance may pay for some losses, depending on its terms, but it does not deliver parts. Options include more stock, a supplier on an independent route or a tested faster way to ship. Also check ship capacity, because longer voyages tie up ships for longer.

### Novel Transfer Challenge

> [!question] The city water utility  
> A water utility gets its disinfectant from three places:
>
> - North Co. supplies 45%.
> - South Co. supplies 35%.
> - The utility's own on-site generator makes 20% and is already at full capacity.
>
> North and South both repackage chemical from **one plant**. The generator needs special cells from one foreign maker, shipped under an export licence.
>
> A test reagent costs very little, comes from one supplier and is required before water can be released. Approving another takes 16 weeks, followed by 4 weeks of lead time. The utility holds 6 weeks of reagent.
>
> 1. How concentrated is disinfectant supply?
> 2. Does making it in-house solve the problem?
> 3. What would you do first, and what is still unknown?

> [!check]- Answer & Why  
> **1. Concentration**
>
> - By name: HHI = 0.45² + 0.35² + 0.20² = 0.365, or about **2.74** effective sources.
> - Tracing the shared plant: HHI = 0.80² + 0.20² = 0.68, or about **1.47** effective sources.
>
> If the plant stops, 80% of normal supply is exposed once downstream stock runs out. The generator cannot increase output to cover it.
>
> **2. In-house production**
>
> It helps with the 20% it can supply, but has its own **permission** dependency. A refused or suspended licence could stop it once usable spare cells run out. Owning the generator does not mean owning every input.
>
> **3. First actions**
>
> - **Reagent:** if supply is lost now and approval starts that day, the gap is 16 + 4 − 6 = **14 weeks** with no released water. Start qualifying a second source now, and add stock if shelf life allows.
> - **Disinfectant:** find or approve supply that does not depend on the shared plant, and check how long current stock lasts.
> - **Cells:** check spares, licence status and other approved makers.
>
> **Still unknown:** disinfectant stock, how long a plant outage would last, the cell maker's site and deeper sources, transport routes, whether a new reagent source shares anything with the old one, and the likelihood of each event. Keep these marked unknown until checked.
>
> **Why:** the reagent never becomes part of the disinfectant and barely registers in spend, yet its loss can stop every release.


# Survive the Shock: Recovery Time and the Price of Protection

## Time-to-Survive vs. Time-to-Recover

## Time-to-Survive vs. Time-to-Recover

### Advance Organizer

In March 2021, fire damaged part of a Renesas chip factory in Japan that supplied many carmakers. Production restarted in about four weeks, but full production capacity took about three months. A customer planning around "four weeks" would have planned around the wrong date.

**Goal:** For a failed point in a supply network, work out how long you can keep going, how long it takes for supply to return to you, and what the difference costs.

**Use this when** a supplier, plant, port or route stops delivering, or when you ask what would happen if it did.

**Three refreshers:**

- **A Ten-Minute Fire:** after a small fire at a Philips chip plant in 2000, the first estimate was about a week of delay. The disruption ran for months. Nokia acted quickly; Ericsson was slower to respond.
- **Shock Response:** you compare the cost of waiting with the cost of rerouting or flying goods in (an "air bridge").
- **Criticality Is Not Spend:** a cheap part can stop an expensive product.

> [!question] Entry Prediction  
> Your only chip supplier has a factory fire. You have 30 days of chips, counting your shelf and a shipment already on the way. The supplier says, "Repairs will take 30 days."
>
> How many days will your production line stand still: none, a few, or many? What is your reason?

> [!check]- Answer & Why  
> **Possibly many.** In the worked example below, it is 60 days.
>
> "30 days of stock, 30 days of repair" compares two different finish lines. Your stock is measured at **your line**. The repair estimate is measured at **the supplier's building**. A repaired factory still has to get back to speed, make the chips and ship them to you.

### Conceptual Why + Worked Example

#### Picture it first

A factory draws water from a tank. The pipe that fills the tank breaks. A crew starts repairing it while the tap keeps running. The question is which finishes first: **the water or the repair**.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Two scenes. First, a tank drains to a factory tap while a crew repairs the broken inlet pipe beside a clock. Later, the tank and tap are dry and the factory is idle while repair continues.](Attachments/ch07_it01_v1.jpg)
*The tank empties before the pipe is working again. The dry spell between is the exposure gap.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

The mapping:

| In the picture | In a supply chain | New term |
| --- | --- | --- |
| Water left in the tank | How long you can keep meeting demand using supply that got past the failure | **Time-to-survive (TTS)** |
| Repair clock | How long until enough supply reaches you again | **Time-to-recover (TTR)** |
| Dry spell | Days you have run out but supply is not back | **Exposure gap** |

**Where the picture breaks:** water flows as soon as a pipe is fixed. Parts do not. They must be processed, shipped and cleared through customs after the repair. Parts also are not interchangeable like water, so one missing item can stop the whole line.

#### Worked example (hypothetical numbers)

You build 200 pump controllers a day. Each needs one chip from a single *fab* (a chip factory). A fire stops the fab on Day 0. Each controller you cannot build loses $45 of **margin**: the sale price minus the costs you avoid by not building it. Assume those sales are lost for good.

**Step 1. Fix the failed point and the start time.** The fab, Day 0. *Why:* both clocks must start at the same moment, or subtracting them means nothing.

**Step 2. Find TTS.** Count only usable chips that the fire cannot touch.

| Supply | Chips | Days at 200 a day |
| --- | --- | --- |
| On your shelf | 4,000 | 20 |
| Already shipped, lands Day 12 | 2,000 | 10 |
| **TTS** | **6,000** | **30** |

*Why:* the shipment counts because it has left the fab and lands before your shelf empties.

**Step 3. Find TTR.** Follow the recovery all the way to your dock.

| Stage after the fire | Days | Finishes on |
| --- | --- | --- |
| Repair and restart | 30 | Day 30 |
| Climb back to the needed rate | 15 | Day 45 |
| Make a new batch of chips from start to finish | 40 | Day 85 |
| Fly and clear customs | 5 | Day 90 |

So TTR is **90 days**. *Why:* a restart is not a delivery. To keep this first pass simple, we assume nothing usable arrives before the first full-rate batch.

**Step 4. Find the exposure gap.** $90 - 30 = 60$ days. *Why:* for the first 30 days you are covered, and from Day 90 you are supplied again. Only the stretch between is unserved.

**Step 5. Price it.** Daily margin lost is $200 \times \$45 = \$9{,}000$. Over the gap, $60 \times \$9{,}000 = \$540{,}000$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 230" width="100%" role="img" aria-label="Worked example timeline (svg_diagram): supply lasts 30 days, recovery takes 90 days, leaving a 60 day exposure gap" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Worked example timeline (svg_diagram)</title>  
<text x="8" y="45">Supply left</text>  
<rect x="110" y="25" width="180" height="30" fill="`#3b82f6`" fill-opacity="0.3" stroke="currentColor" />  
<text x="200" y="45" text-anchor="middle">TTS = 30 days</text>  
<text x="8" y="95">Recovery</text>  
<rect x="110" y="75" width="180" height="30" fill="`#f59e0b`" fill-opacity="0.3" stroke="currentColor" />  
<rect x="290" y="75" width="90" height="30" fill="`#f59e0b`" fill-opacity="0.3" stroke="currentColor" />  
<rect x="380" y="75" width="240" height="30" fill="`#f59e0b`" fill-opacity="0.3" stroke="currentColor" />  
<rect x="620" y="75" width="30" height="30" fill="`#f59e0b`" fill-opacity="0.3" stroke="currentColor" />  
<text x="200" y="95" text-anchor="middle">repair 30</text>  
<text x="335" y="95" text-anchor="middle">climb 15</text>  
<text x="500" y="95" text-anchor="middle">make 40</text>  
<text x="635" y="95" text-anchor="middle">5</text>  
<text x="660" y="95">TTR = 90</text>  
<text x="8" y="145">Your line</text>  
<rect x="110" y="125" width="180" height="30" fill="`#22c55e`" fill-opacity="0.25" stroke="currentColor" />  
<rect x="290" y="125" width="360" height="30" fill="`#ef4444`" fill-opacity="0.35" stroke="currentColor" />  
<text x="200" y="145" text-anchor="middle">running</text>  
<text x="470" y="145" text-anchor="middle">exposure gap: 60 days stopped</text>  
<line x1="110" y1="185" x2="650" y2="185" stroke="currentColor" />  
<line x1="290" y1="20" x2="290" y2="190" stroke="currentColor" stroke-dasharray="4 4" />  
<line x1="650" y1="70" x2="650" y2="190" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="110" y="208" text-anchor="middle">Day 0: fire</text>  
<text x="290" y="208" text-anchor="middle">Day 30</text>  
<text x="650" y="208" text-anchor="middle">Day 90</text>  
</svg>

#### The general rule

$$
\text{Exposure gap} = \text{TTR} - \text{TTS} \quad (\text{use } 0 \text{ if the result is negative})
$$

$$
\text{Lost margin} = \text{gap days} \times \text{daily margin lost}
$$

David Simchi-Levi and colleagues developed this pairing and applied it at Ford. Some uses of "time-to-recover" stop when the failed site is working again. **This unit measures it at your line.** If someone hands you a TTR, ask where it was measured.

Two consequences matter:

- **Stock is time, not immunity.** You held 30 days of chips and still lost 60 days.
- **A low quote can hide this.** A unit price, or a cost ledger built on normal months, may show nothing about this $540,000.

The figure also feeds your expedite-versus-wait decision. An action that brought supply back 10 days sooner would recover $10 \times \$9{,}000 = \$90{,}000$ of margin, so compare its cost with that.

### Faded Example

In 2021 the grounded ship *Ever Given* blocked the Suez Canal for about six days, and schedule disruption continued after it was freed. The same logic applies to the hypothetical port closure below.

An e-bike assembler builds 80 bikes a day and loses $150 of margin for each bike not built. Its motors come from one plant through one port. The port closes on Day 0. The plant is undamaged.

- The shelf holds 18 days of motors.
- Motors already at sea cover 30 days of use and land steadily over Days 1 to 30.
- The port stays closed for 25 days.
- Waiting cargo then takes another 10 days to get aboard.
- Sailing and delivery take 30 days.

> [!question] Complete steps 2 to 4
>
> 1. **TTS** (done for you): $18 + 30 = 48$ days. The motors at sea are already past the closed port.
> 2. **TTR** = ____ + ____ + ____ = ____ days
> 3. **Exposure gap** = ____ days
> 4. **Lost margin** = ____

> [!check]- Answer & Why  
> 2. **TTR** $= 25 + 10 + 30 = 65$ days. Reopening only lets cargo start moving.  
> 3. **Gap** $= 65 - 48 = 17$ days. The line stops from Day 48 to Day 65.  
> 4. **Lost margin** $= 17 \times (80 \times \$150) = 17 \times \$12{,}000 = \$204{,}000$.
>
> "The closure is 25 days and we have 48, so we are safe" leaves out the queue and the voyage. "The closure is 25 days and the shelf holds 18, so we lose 7" also leaves out the motors at sea. Each shortcut measures only part of one clock.

### Boundary Conditions & Failure Modes

The simple subtraction assumes that all supply of the item stops, then returns in full. Check these cases before using it.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Only part of supply is lost | TTS is understated if you assume a total stop | Divide stock days by the share lost. Losing a 60% supplier stretches 12 days of stock to $12 / 0.6 = 20$ days, if the other supplier keeps delivering. Daily margin lost is then 60% of the full figure. |
| Two suppliers share a sub-supplier | "We have two sources" hides one common failure | Put the failed point at the shared sub-supplier. Both supplies stop. |
| Supply returns in stages | One restart date misstates the loss | Calculate each stage using the units still short per day. |
| Many parts | An average stock figure hides the shortage | Find TTS for each part affected. The line stops when the first required part runs out. |
| Stock is damaged, unsuitable or behind the failure | TTS is overstated | Count only stock you can actually receive and use. |
| Customers will wait | Not every delayed sale is lost | Count only margin truly lost, then add catch-up costs such as overtime. |
| You notice late | Actions that depend on you start late | Include that delay in TTR. |
| TTR is uncertain | One estimate gives false precision | Calculate a likely case and a late case. |

**Insurance does not make parts appear.** Under CIF (seller pays freight and insurance to the destination port), risk passes to the buyer once goods are on board at origin. If motors are damaged at sea, the buyer may have an insurance claim, but those motors still come out of TTS. Who bears the cargo loss and when you run out are separate questions.

The result is also the loss **if** this failure happens. It does not tell you how often it will happen.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> A device maker builds 100 units a day, each using one $3 sensor. Each unit not built loses $120 of margin. A flood stops the only sensor plant on Day 0.
>
> - 1,200 good sensors are on the device maker's shelf.
> - 900 left the plant before the flood and will land on Day 5.
> - 600 are in the plant's flooded warehouse and are ruined.
> - Repairs take 35 days, climbing back to rate takes 10, making a new batch takes 14, and shipping with customs takes 4. These happen one after another, with no usable output earlier.
>
> Find TTS, TTR, the exposure gap and the lost margin.

> [!check]- Answer & Why
>
> - **TTS** $= (1{,}200 + 900) / 100 = 21$ days. The ruined sensors do not count.
> - **TTR** $= 35 + 10 + 14 + 4 = 63$ days.
> - **Gap** $= 63 - 21 = 42$ days.
> - **Lost margin** $= 42 \times 100 \times \$120 = \$504{,}000$.
>
> The $3 price does not enter the loss, because a missing sensor stops the sale of a whole device. Counting the ruined stock and using only repair time would give an 8-day gap and $96,000, far too low.

> [!question] 2. Transfer  
> A drink bottler buys bottle caps equally from two makers, one of them only 30 km away. Both cap makers buy resin (the raw plastic) from the same single chemical plant. That plant stops on Day 0.
>
> - The bottler holds 8 days of caps.
> - The cap makers' resin can supply another 6 days of the bottler's full demand, with no break in deliveries.
> - The chemical plant needs 20 days for repair and 6 to climb back to rate. Resin delivery then takes 3 days, and making and delivering caps takes 2.
> - Lost margin is $20,000 a day.
>
> A manager says, "We have two suppliers, one nearby, and stock on hand. We are protected." Test the claim.

> [!check]- Answer & Why
>
> - **TTS** $= 8 + 6 = 14$ days.
> - **TTR** $= 20 + 6 + 3 + 2 = 31$ days.
> - **Gap** $= 31 - 14 = 17$ days.
> - **Lost margin** $= 17 \times \$20{,}000 = \$340{,}000$.
>
> **The claim fails.** Both cap makers depend on the failed plant, so they run out together. The nearby maker's short delivery distance does not restore its resin. The stock delays the stoppage by days but does not last until recovery. Adding a third cap maker that used the same plant would leave this shared weakness in place.

### Retention Anchors

**Decision trigger:** when you hear "They will be fixed in X days" or "We have Y days of stock," ask: **Measured from when, and at whose door?**

**Procedure:** failed point → time-to-survive → time-to-recover → exposure gap → lost margin.

**Invariants:**

- Both clocks start at the same failure.
- Both are judged at the same place: your line.
- A negative gap counts as zero.

| Error trap | Correction |
| --- | --- |
| "Their repair time is our downtime." | Add the stages after repair, then subtract TTS. |
| "We hold inventory, so we are protected." | Compare how many days it lasts with TTR. |
| "Two suppliers means two independent sources." | Trace both upstream. |
| "The part is cheap, so the loss is small." | Price the margin on what you cannot sell. |
| "The cargo is insured." | Insurance may pay money, but it adds no days of supply. |

## Stress Tests Without a Crystal Ball

## Stress Tests Without a Crystal Ball

### Advance Organizer

**Where you are:** Chapter 7, on surviving shocks. You can already measure how exposed one weak point is. Now you will search a whole supply network for the weak points that could sink the firm.

**Two refreshers:**

- **Chance as counting:** "1 in 100 per year" means that over many comparable years, the event shows up in about 1 of every 100.
- **Survive vs. recover:** **Time-to-survive (TTS)** is how long you can keep meeting demand after losing something. **Time-to-recover (TTR)** is how long until it, or a replacement, is fully working. When TTR is longer than TTS, the difference is the **exposure gap**.

**Problem solved:** Nobody can reliably say when a fab (a chip factory) will burn or a canal will close. You can still find out which of those losses you could not live through.

> [!question] Entry Prediction  
> A firm can absorb a loss of at most $20 million and keep operating. It faces two threats:
>
> - **X:** port congestion, about 1 year in 4, costing $2 million each time.
> - **Y:** a fire at a chip supplier, perhaps 1 year in 200, costing $60 million.
>
> Which has the larger average yearly loss? Which most needs a flag for action?

> [!check]- Answer & Why  
> X has the larger average: $2/4 = 0.5$ million dollars a year, against $60/200 = 0.3$ million for Y.
>
> **Y needs the flag.** The firm never pays the "average" fire. In the year it happens, it pays $60 million, three times what it can absorb. X hurts, but the firm is still there afterward.

### Concrete-to-Abstract Model

#### Four situations

| Situation | What happened | What a planner should take from it |
| --- | --- | --- |
| **Maritime:** Suez Canal, 2021 | The ship *Ever Given* ran aground and blocked the canal for about six days. | A route can disappear. Delay keeps spreading after the route reopens. |
| **Semiconductor:** Renesas fire, 2021 | A fire hit a Japanese fab making car chips. It restarted in about a month but took about three months to regain full output. | Recovery means full function, not the day the doors reopen. |
| **Make-or-buy:** Boeing 787 | Boeing handed large sections to partners. Trouble among partners and their suppliers contributed to delays of over three years, and Boeing bought some of the work back. | Buying instead of making does not remove your dependence. It can hide it. |
| **Incoterms dispute** (illustrative) | A buyer on CIF terms says a canal delay that stopped its line is the seller's problem, since the seller paid freight and insurance. | Under CIF, risk passed when the goods were on board at origin. Standard cargo cover does not pay for delay losses. |

In the last case, an Incoterms rule divides delivery costs and the risk of loss or damage to goods. It does not keep your factory running. Unless the contract separately promises an arrival date or compensation, the stoppage is likely the buyer's loss.

In all four, the useful question is not "What exactly will cause the next one?" It is **"If this piece were gone, could we last until it came back?"**

#### The structure to test

Here is an illustrative maker of electronic controllers. Each box is a **node**, and each arrow is a supply link.

```mermaid
flowchart LR
  W["Tier 2: wafer foundry W"] --> A["Tier 1: chip supplier A, 50 percent"]
  W --> B["Tier 1: chip supplier B, 50 percent"]
  A --> R["Sea route R through a canal"]
  B --> R
  R --> F["Your controller plant"]
  C["Tier 1: casing supplier C"] --> F
  F --> K["Customers"]
```

A *wafer foundry* makes the thin silicon discs from which chips are cut. W is visible only because the map goes past Tier 1.

#### Three new ideas

**1. Node-removal stress test.** Delete one node on paper. Assume it is gone, without asking why. Work out what follows. Put it back, delete the next, and repeat.

**2. Expected loss versus worst-case loss.**

$$
\text{gap} = \text{TTR} - \text{TTS} \quad (\text{use } 0 \text{ if negative})
$$

$$
\text{worst-case loss} = \text{gap} \times \text{lost margin per week}
$$

$$
\text{expected yearly loss} = \text{frequency per year} \times \text{worst-case loss}
$$

*Worst-case loss* is what you lose **if** this node goes and stays gone for the full TTR you assumed. It is not the worst disaster imaginable. *Expected loss* spreads that amount across many years.

**3. Survival threshold.** This is the largest loss the firm can absorb and still keep operating, for example the cash and credit it could really draw on. Set it **before** running the test, so that an awkward result cannot move the line.

$$
\text{Flag the node if: worst-case loss} > \text{survival threshold}
$$

> **The invariant:** Whether a node is survivable depends on TTR, TTS, weekly loss, and the threshold. **None of these is a probability.**

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the controller maker

**Step 1: Fix the yardsticks.** A full stoppage loses $3 million of margin per week. The survival threshold is $12 million.

*Why first?* It tells you the longest full-stoppage gap you can bear: $12/3 = 4$ weeks.

**Step 2: Remove supplier A.** You hold 4 weeks of chips. B still delivers half of normal use and, we assume, cannot deliver more. Stock therefore drains at half speed, so TTS is 8 weeks. A needs 14 weeks to recover.

*Why calculate it this way?* Only half the output is at risk, so the gap is 6 weeks at $1.5 million, or $9 million. Removing B gives the same result.

**Step 3: Remove foundry W.** A and B both lose their wafers. Assume they hold no spare supply, so your stock lasts 4 weeks. W needs 20 weeks.

*Why go to Tier 2?* A and B look like two sources, but they share one.

**Step 4: Remove C, then route R.** C has a TTS of 2 weeks and a TTR of 5. If R closes, rerouted chips arrive 2 weeks late, well within your 4 weeks of stock.

*Why test a route?* A chokepoint can cut supply even when every factory is running.

**Step 5: Compare each result with the line.**

| Removed | TTS (weeks) | TTR (weeks) | Gap (weeks) | Loss per gap week | Worst-case loss | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| A alone, or B alone | 8 | 14 | 6 | $1.5M | $9M | Survivable |
| **W** | 4 | 20 | 16 | $3M | **$48M** | **FLAG** |
| C | 2 | 5 | 3 | $3M | $9M | Survivable |
| R | 4 | 2 | 0 | none | $0 | Survivable |

**The flag says:** losing W costs four times what the firm can absorb. Someone must now own this problem and find a way to shorten the recovery, lengthen survival, or reduce the loss.

#### Now bring in probability

Suppose C fails about 1 year in 5. Its expected loss is $9/5 = 1.8$ million dollars a year. Nobody knows W's frequency, so try three guesses.

| Guess for losing W | Expected yearly loss | Worst-case loss | Flag? |
| --- | --- | --- | --- |
| 1 in 20 | $2.4M | $48M | Yes |
| 1 in 100 | $0.48M | $48M | Yes |
| 1 in 1,000 | $0.048M | $48M | Yes |

The average changes fifty-fold. The verdict does not change.

#### Misconception repair

| Tempting claim | Why it fails |
| --- | --- |
| "W's average loss is small, so ignore it." | At 1 in 100, W averages far less than C. Yet one W event breaks the firm and one C event does not. |
| "We can't plan until we have a good probability." | The flag used no probability. Frequency can inform how much to spend, but the gap is already known to be unsurvivable *under the stated assumptions*. |
| "We have two chip suppliers, so we're covered." | A and B each pass alone. Removing their shared source W fails badly. |
| "The lowest unit price gives the lowest total cost of ownership." | Price is one line of the ledger. See below. |

Suppose you buy 200,000 units a year:

| Per unit | Offer 1 | Offer 2 |
| --- | --- | --- |
| Price | $10.00 | $11.00 |
| Freight, duty, carrying, and poor quality | $2.40 | $0.90 |
| **Total cost of ownership** | **$12.40** | **$11.90** |

Offer 2 saves $100,000 a year despite its higher price. It must still be stress-tested: **a low total cost in a normal year does not show that you can survive a bad one.**

#### Faded practice: moving production home

A pump maker proposes moving motor production from overseas to a new supplier in its home country. That supplier, H, would buy magnets from the same single overseas maker, M, used today. A full stoppage loses $2 million per week. The survival threshold is $10 million.

| Removed | TTS | TTR | Gap | Worst-case loss | Verdict |
| --- | --- | --- | --- | --- | --- |
| Home supplier H | 3 | 10 | 7 | $14M | FLAG |
| Magnet maker M | 6 | 26 | ? | ? | ? |

> [!question] Complete the Test
>
> 1. Fill in the row for M.
> 2. What is the longest TTR for M that the firm could survive?
> 3. Does moving motor production home make this supply safe?

> [!check]- Answer & Why
>
> 1. The gap is $26 - 6 = 20$ weeks. The loss is $20 \times 2 = 40$ million dollars. **Flag it.**
> 2. The bearable gap is $10/2 = 5$ weeks, so the longest survivable TTR is $6 + 5 = 11$ weeks.
> 3. **No.** The move leaves the shared dependence on M in place, and H itself fails the test. A nearby node is still a node. The move might improve other things, such as transit time, but you have to test the new network instead of assuming it is safer.

### Exit Check (Production & Transfer)

> [!question] A New Network  
> A maker of blood-test kits loses $0.5 million per week in a full stoppage. Its survival threshold is $4 million.
>
> - **Reagent** (test chemical): one supplier. TTS 6 weeks, TTR 30 weeks.
> - **Vials:** two molders in the same flood-prone industrial park, each supplying half. You hold 3 weeks of vials. Neither can deliver extra. A lost molder needs 12 weeks to recover, and so would both after a flood.
> - **Port:** TTS 5 weeks, TTR 2 weeks.
>
> A colleague says: "The reagent supplier hasn't failed in 15 years, and nobody can give odds. We have two vial molders. And we buy CIF, so shipping trouble is the seller's risk."
>
> Run the test. Then explain what is wrong with each of the colleague's three arguments.

> [!check]- Answer & Why
>
| Removed | TTS | Gap | Worst-case loss | Verdict |
| --- | --- | --- | --- | --- |
| Reagent supplier | 6 | 24 | $24 \times 0.5 = 12$, so $12M | **FLAG** |
| One molder | 6 | 6 | $6 \times 0.25 = 1.5$, so $1.5M | Survivable |
| **Both molders** (one flood) | 3 | 9 | $9 \times 0.5 = 4.5$, so $4.5M | **FLAG** |
| Port | 5 | 0 | $0 | Survivable |
>
> **Reagent:** A clean 15-year record does not mean zero frequency. An event that occurs about 1 year in 50 could easily be absent from it. The $12 million loss exceeds the threshold whatever the odds turn out to be.
>
> **Vials:** Removing one molder at a time misses a shared cause. When one event can take out several nodes, remove them together. The result is only just over the line, so check the 12-week estimate and the threshold. Do not round it down to "safe."
>
> **CIF:** Risk for loss or damage passes when the goods are on board at origin, so the voyage is at the buyer's risk even though the seller pays for carriage and insurance. That insurance does not replace margin lost to delay.

### Retention Anchors

**Core primitives**

- **Node-removal stress test:** remove, measure, compare, restore, repeat.
- **Worst-case loss:** the loss if the node is gone for the assumed recovery time.
- **Expected loss:** that loss multiplied by its yearly frequency.
- **Survival threshold:** the largest loss the firm can absorb and keep going.

**Causal chain**

Node removed → stock and remaining supply run for TTS → gap opens until TTR → margin is lost → loss is compared with the threshold → flag if it is greater.

**Boundary conditions**

- A small average can hide a loss that ends the firm.
- Probability is not needed to raise the flag. It can still help with later spending choices.
- Remove nodes one at a time, **then remove groups that share a cause**.
- The test covers only what you mapped. An unknown sub-tier is an open question, not a pass.
- TTR and weekly loss are estimates. Try less favorable values, especially for results near the line.
- "Survivable" does not mean free or unimportant. It means this loss, on these assumptions, stays within the threshold.

## The Resilience Toolkit

## The Resilience Toolkit

### Advance Organizer

You can already find where a supply chain is fragile and measure how long it would take to hurt. This unit covers what you can **do** about it.

Three ideas you will reuse:

- **Lock-in:** when tooling or know-how is specific to one supplier, switching is slow and costly, and that supplier can squeeze you (called *holdup*).
- **The diamond:** two direct (tier-1) suppliers that both buy from one deeper (tier-2) supplier can fail together.
- **Two clocks:** *time-to-survive* (TTS) is how long you can keep going after a supply stops, and *time-to-recover* (TTR) is how long until you again receive what you need.

The **exposure gap** is the stretch where you have run out but supply is not back yet. The four tools here matter only if they change one of those two clocks.

> [!question] Entry Prediction  
> A device maker holds 20 days of a controller chip. It buys from Supplier A, then adds Supplier B, already tested and approved. Both A and B get their silicon wafers (the discs chips are made on) from one foundry, F, which is a chip-making factory. F burns and will be down for 90 days.
>
> How large is the gap with A alone, and how large with A and B?

> [!check]- Answer & Why  
> **70 days in both cases** (90 − 20), assuming A and B have no separate wafer stock or other wafer source. B stops for the same reason A does, so adding it moves neither clock. B could still help if only A's own factory burned. Whether a backup works depends on **which thing fails**.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two disruptions

**A ten-minute fire.** In 2000, a small fire at a Philips chip plant in New Mexico cut supply to both Nokia and Ericsson. Nokia spotted the problem within days, pushed Philips to use capacity at other plants, turned to other suppliers, and redesigned some chips so that more factories could make them. Ericsson reacted much later, when alternatives were largely taken, and reportedly lost about $400 million in sales.

**A stockpile that ran down.** After the 2011 Japan earthquake, Toyota mapped its deeper suppliers and had suppliers hold months of certain chips. In early 2021 this helped it keep building while some rivals cut output. Later that year Toyota also cut production sharply, as chip shortages and pandemic shutdowns at suppliers continued.

These stories contain four tools, often called **levers**:

| Lever | Plain meaning | Seen in |
| --- | --- | --- |
| **Buffer stock that buys time** | Extra stock held to cover an outage, counted in days of use | Toyota's chip stock |
| **Backup or reserved capacity** | A second source ready to produce, or room you pay a supplier to keep free for you | Nokia obtaining capacity elsewhere |
| **Design flexibility that admits substitutes** | A product built so that more than one part can do the job | Nokia's redesigned chips |
| **Early-warning visibility** | Learning of trouble sooner, including knowing which deeper plants your parts come from | Nokia's quick detection, Toyota's supplier map |

#### Representational: a worked example

A tracker maker (invented figures) uses 200 controllers per day. It has 3,000 on hand and 1,000 already on the way that the fire will not affect.

**Step 1: find survival time.** Both lots can be used, so $T_S = (3000 + 1000) \div 200 = 20$ days.

**Step 2: find the two routes back to supply.**

- **Wait for repair.** Normal deliveries resume after $R = 90$ days.
- **Switch.** It takes $D = 10$ days to learn of the problem and decide, then $A = 120$ days to find, approve, and receive a replacement.

**Step 3: take the faster route.** Waiting takes 90 days and switching takes $10 + 120 = 130$, so $T_R = 90$.

**Step 4: subtract.** The gap is $90 - 20 = 70$ days.

Now change one thing at a time. Supplier B below is approved, has reserved capacity, does **not** depend on the failed plant, and can cover all demand with $A = 30$. The redesign lets a second, pre-tested controller from an unaffected maker arrive with $A = 35$.

| Change | $T_S$ | $T_R$ | Gap | Why |
| --- | --- | --- | --- | --- |
| None | 20 | 90 | **70** | Waiting is the fastest route |
| 30 more days of buffer | 50 | 90 | **40** | Survival gets longer |
| Reserved capacity at B | 20 | 40 | **20** | Switching now beats waiting |
| Redesign for a substitute | 20 | 45 | **25** | A faster route exists |
| Warning only ($D = 1$) | 20 | 90 | **70** | Switching takes 121 days, so you still wait |
| Warning plus B | 20 | 31 | **11** | Earlier start on a usable route |
| Buffer plus B | 50 | 40 | **0** | Supply returns before stock runs out |
| B, but B also needs the failed plant | 20 | 90 | **70** | The backup fails too |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 235" role="img" font-family="sans-serif" font-size="12">  
<title>Survival, gap and recovery under four choices (svg_diagram)</title>  
<text x="0" y="16" fill="currentColor" font-size="13">Two clocks and the gap (svg_diagram)</text>  
<text x="0" y="47" fill="currentColor">No lever</text>  
<rect x="120" y="32" width="100" height="22" fill="`#2e7d32`" />  
<rect x="220" y="32" width="350" height="22" fill="`#c62828`" />  
<text x="395" y="47" fill="`#ffffff`" text-anchor="middle">gap 70</text>  
<text x="0" y="83" fill="currentColor">More buffer</text>  
<rect x="120" y="68" width="250" height="22" fill="`#2e7d32`" />  
<rect x="370" y="68" width="200" height="22" fill="`#c62828`" />  
<text x="470" y="83" fill="`#ffffff`" text-anchor="middle">gap 40</text>  
<text x="0" y="119" fill="currentColor">Reserved B</text>  
<rect x="120" y="104" width="100" height="22" fill="`#2e7d32`" />  
<rect x="220" y="104" width="100" height="22" fill="`#c62828`" />  
<rect x="320" y="104" width="250" height="22" fill="`#455a64`" />  
<text x="270" y="119" fill="`#ffffff`" text-anchor="middle">gap 20</text>  
<text x="445" y="119" fill="`#ffffff`" text-anchor="middle">supply back</text>  
<text x="0" y="155" fill="currentColor">Buffer and B</text>  
<rect x="120" y="140" width="200" height="22" fill="`#2e7d32`" />  
<rect x="320" y="140" width="250" height="22" fill="`#455a64`" />  
<text x="445" y="155" fill="`#ffffff`" text-anchor="middle">supply back, no gap</text>  
<line x1="120" y1="180" x2="570" y2="180" stroke="currentColor" />  
<text x="120" y="197" fill="currentColor" text-anchor="middle">0</text>  
<text x="220" y="197" fill="currentColor" text-anchor="middle">20</text>  
<text x="320" y="197" fill="currentColor" text-anchor="middle">40</text>  
<text x="370" y="197" fill="currentColor" text-anchor="middle">50</text>  
<text x="570" y="197" fill="currentColor" text-anchor="middle">90 days</text>  
<text x="120" y="222" fill="currentColor">Green: surviving. Red: gap. Grey: supply restored.</text>  
</svg>

#### Abstract: the rule

$$
T_R = \min(R,\; D + A) \qquad \text{Gap} = \max(0,\; T_R - T_S)
$$

In words: recovery takes whichever route is quicker, and the gap is recovery time minus survival time, never below zero.

```mermaid
flowchart LR
    B["Buffer stock"] -->|raises| TS["Survival time"]
    C["Backup capacity"] -->|shortens switching| TR["Recovery time"]
    F["Flexible design"] -->|opens a faster route| TR
    V["Early warning"] -->|cuts detection delay| TR
    TS --> G["Exposure gap"]
    TR --> G
    X["Shared failed plant"] -.->|can disable| C
    X -.->|can disable| F
```

#### Your turn: a faded example

A pump maker uses 50 castings a day and holds 900. Its port closes, and normal deliveries will not resume until day 40. Shipping through another port takes $D = 4$ days to detect and decide, then $A = 26$ days to arrange and deliver.

> [!question] Faded step 1  
> Survival time is $900 \div 50 = 18$ days. What are the recovery time and the gap?

> [!check]- Answer & Why  
> $T_R = \min(40,\; 4 + 26) = 30$ days, so the gap is $30 - 18 = 12$ days. The other port beats waiting by 10 days, but castings still arrive after the stock is gone.

> [!question] Faded step 2  
> How many extra castings would close the remaining gap? Would a second casting supplier that ships through the closed port help instead?

> [!check]- Answer & Why  
> You need $12 \times 50 = 600$ extra castings, stored where the closure does not block them. The second supplier does not help on its normal route because it is stuck at the same **chokepoint**. What matters is an independent path, not another company name.

### First-Principles Mechanism & Misconceptions

A shortage exists only while you need a part and cannot get it. So in a full stoppage, a lever can shrink the gap by making your stock last longer or by bringing supply back sooner.

| Lever | Works only if | Does little or nothing when |
| --- | --- | --- |
| Buffer | It is the affected part, usable, and out of harm's way | The outage far outlasts it (the remainder stays exposed) |
| Backup or reserved capacity | It is approved, truly available, and independent of the failure | It shares the failed plant, port, region, or export rule |
| Flexible design | The substitute is tested in advance and obtainable | The substitute shares the same source |
| Early warning | You have an action ready to start | Your only choice is still to wait |

**Boundary conditions**

- A backup covering only part of demand does not end the shortage. It shrinks the daily shortfall and makes the buffer drain more slowly.
- Warning that arrives **before** the disruption, such as an announced strike, can also lengthen survival by letting you stock up.
- The simple rule treats one part with a full stop. With several parts, the one with the worst gap can halt the whole product.

#### Misconception 1: "A second supplier fixes concentration risk"

**Predict:** A and B each supply 50%. Using shares as decimals, HHI (the sum of squared supply shares) is $0.5^2 + 0.5^2 = 0.5$, or two effective sources. It looks safer than one.

**Refute:** At tier 2, F supplies 100%. HHI there is $1$, meaning one effective source.

**Repair:** Ask, "For **this** failure, does the second source keep producing?" Trace both suppliers upstream, and check shared locations, routes, and export rules.

#### Misconception 2: "Resilience just means holding more inventory"

**Predict:** More stock always solves it.

**Refute:** To close the 70-day gap by stock alone, the tracker maker needs $70 \times 200 = 14{,}000$ more chips. At $8 each and a 25\% annual carrying cost rate, that ties up $112,000 and costs $28,000 a year. A longer outage would still outrun it.

**Repair:** Stock moves only the survival clock. The other three levers can attack the recovery clock, and a combination may need far less stock.

#### Misconception 3: "The lowest unit price gives the lowest total cost"

**Predict:** For 50,000 chips a year, X at $7.60 beats Y at $8.00.

**Refute:** Suppose X's longer lead time needs 6,000 more chips of buffer than Y, its defect rate is 2% against 0.5%, and each defect costs $20.

| Annual cost line | X | Y |
| --- | --- | --- |
| Purchase | $380,000 | $400,000 |
| Carrying the extra buffer | $11,400 | $0 |
| Defects | $20,000 | $5,000 |
| **Total of these lines** | **$411,400** | **$405,000** |

**Repair:** Compare total cost of ownership (TCO), meaning every cost the choice causes. Y is $6,400 cheaper on these lines, even before disruption losses.

#### Misconception 4: "Bringing production home automatically lowers risk"

**Predict:** A nearby factory removes the danger.

**Refute:** If that factory still needs wafers from F, F's fire stops it too. If it is your only assembler, one local storm can also stop everything.

**Repair:** Moving closer can remove a sea chokepoint or shorten transit. It helps only with failures whose path it actually changes.

### Contrasting Cases

|  | Supplier holdup | Canal blockage | **Non-example:** cargo lost at sea |
| --- | --- | --- | --- |
| **Situation** | Your only molder controls the only mold for your casing and stops shipping in a price dispute | A canal closes on your shipping route, as Suez did in 2021 | Chips sold FCA Kaohsiung terminal go overboard after handover to your carrier |
| **What fails** | A relationship you are locked into | A route | One shipment |
| **Lengthen survival** | Stock of casings | Stock at your own site | Stock you already held |
| **Shorten recovery** | A second mold you own, with an approved molder ready to run it | An air bridge (urgent units by air, the rest by sea) | A ready source for a fast replacement order |
| **Trap** | A second molder with no mold cannot start quickly | A second supplier using the same canal stays blocked | Arguing over who pays restores no chips |

**The risk-transfer dispute, resolved.** You demand free replacement chips, and the seller refuses. Under FCA (Free Carrier), risk passed when the seller handed the goods to your carrier, so the loss is yours unless the seller failed some other duty, such as proper packing. Cargo insurance, if you bought it, can repay money. The Incoterms rule and the insurance decide **who bears the loss**; by themselves they change neither $T_S$ nor $T_R$.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the four levers, say which clock each mainly moves, and give one condition for each to work.

> [!check]- Answer & Why
>
> - **Buffer:** lengthens survival, if the stock is usable and unaffected.
> - **Backup or reserved capacity:** shortens recovery, if it is ready and independent of the failure.
> - **Flexible design:** shortens recovery, if a substitute is pre-tested and obtainable.
> - **Early warning:** shortens the detection delay and so can shorten recovery, if there is an action to start.
>
> Each condition matters because a lever that cannot operate during the failure moves no clock.

> [!question] 2. Discrimination  
> A typhoon will shut your supplier's whole region. Which proposals reduce the gap?  
> (a) A backup supplier next door to the first.  
> (b) Three more weeks of stock in a distant, safe warehouse.  
> (c) A daily status feed, with no alternative source.  
> (d) Moving your final assembly home while still buying from the same supplier.

> [!check]- Answer & Why  
> Only **(b)** clearly reduces it, by up to 21 days of survival. (a) shares the typhoon. (c) tells you sooner but offers no faster route, assuming the feed gives no notice early enough to stock up. (d) leaves the failed supply path in place.

> [!question] 3. Novel transfer  
> A medical device maker has $T_S = 25$, $R = 60$, $D = 12$, and an independent, approved backup with $A = 40$. Proposal P cuts $D$ to 2. Proposal Q adds 20 days of buffer. Find the current gap, the gap under each, and the gap under both.

> [!check]- Answer & Why
>
| Plan | $T_S$ | $T_R$ | Gap |
| --- | --- | --- | --- |
| Current | 25 | 52 | 27 |
| P | 25 | 42 | 17 |
| Q | 45 | 52 | 7 |
| Both | 45 | 42 | 0 |
>
> Q helps more than P on its own, but only the pair closes the gap. P saves 10 days of recovery, while Q adds 20 days of survival.

> [!question] 4. Spiral link  
> Nokia and Ericsson were hit by the same fire. Use $D$ and $A$ to explain how their gaps could differ.

> [!check]- Answer & Why  
> The failed plant was shared, but each firm's response was not. Nokia's quicker detection cut $D$. Its access to other capacity and willingness to redesign gave it routes with a shorter $A$. Ericsson started later and found fewer options, so its recovery took longer. A disruption's cost depends on the response as well as the event.

### Retention Anchors

**Primitives**

- Buffer: stock that buys time.
- Backup capacity: a source ready to take over.
- Flexible design: another part can do the job.
- Early warning: the response starts sooner.

**Causal edges**

- More usable cover → longer $T_S$.
- Ready independent capacity or substitute → shorter switching time.
- Earlier detection plus a ready action → shorter $T_R$.
- Shared failed source → the backup may change nothing.

**Refuted**

- Two suppliers do not guarantee two independent paths.
- Resilience is more than inventory.
- Lowest price is not necessarily lowest TCO.
- A closer factory is not automatically a safer one.

**One question to carry forward:** *For this particular failure, which clock does the lever move, and by how much?* Next, in **Pricing the Protection**, you weigh what moving that clock costs.

## Pricing the Protection

## Pricing the Protection

In March 2021 a fire stopped part of a Renesas chip plant in Japan, and restoring its output took roughly three months. That same month the container ship *Ever Given* blocked the Suez Canal for six days. A stress test can tell you how badly such an event would hurt. This unit asks the next question: **is the protection worth what it costs every year?**

### Advance Organizer

**Goal.** Work out how often a disruption must happen for a protective measure to pay for itself, then check whether you could survive without it.

**What you bring:**

- **Stress test (ch07.it02):** remove one supplier or route, then compare time-to-recover (TTR, days until supply is back) with time-to-survive (TTS, days you can keep operating). The shortfall, TTR − TTS, is the exposure gap.
- **Resilience toolkit (ch07.it03):** buffer stock, backup capacity, flexible design and early warning can each shrink the damage.
- **Rearranging an equation:** do the same operation to both sides until the unknown stands alone.

**When to use this.** Someone proposes spending money every year to guard against something that may not happen for a long time.

> [!question] Entry Prediction  
> Your firm paid $100,000 this year to hold extra chips. Nothing went wrong.
>
> 1. Was the money wasted?
> 2. A $20,000 early-warning service is also on offer. Is it the better buy because it is cheapest?

> [!check]- Answer & Why
>
> 1. **Not necessarily.** The money bought cover for the whole year, whether or not the cover was used. One quiet year cannot show whether the decision was good. You have to judge it across many years.
> 2. **Not on price alone.** A cheap measure may prevent very little. It can leave you facing a loss too large to survive. You need its price **and** what it saves.

### Conceptual Why + Worked Example

#### Three quantities

| Term | Plain meaning | When it happens |
| --- | --- | --- |
| **Annual resilience premium**, $P$ | Extra cost of the protection in an ordinary year | Every year |
| **Avoided loss**, $A$ | Loss without protection minus loss with it | Only when a disruption hits |
| **Break-even disruption frequency**, $f^*$ | How often disruption must occur for average savings to equal the premium | A threshold you calculate |

#### Why the formula works

Let $f$ be the average number of disruptions per year, counted over many years (Chance as Counting, ch00.it06). Let $L_0$ be the loss per event without protection and $L_1$ the loss with it.

- Average yearly cost without protection: $f \times L_0$
- Average yearly cost with protection: $P + f \times L_1$

Set them equal and rearrange:

$$
f L_0 = P + f L_1 \quad\Rightarrow\quad f (L_0 - L_1) = P \quad\Rightarrow\quad f^* = \frac{P}{A}
$$

If the true frequency is **above** $f^*$, the protection saves money on average. If it is below, the protection costs money on average, although you may still want it for survival.

You do not need to predict the date of the next fire. You only need to judge whether fires like it are more or less common than the threshold.

#### Worked example: one chip, one factory

*All figures are invented for teaching.* A firm builds water-pump controllers. It chose to buy, not make, the small chip that runs them, and one chip factory (a "fab") supplies it.

| Fact | Value |
| --- | --- |
| Stress test: fab removed | TTR 100 days, TTS 30 days |
| Margin lost per day of stoppage | $40,000 |
| Chips used per day, and price | 500 chips at $20 |
| Carrying cost rate | 25% per year |
| **Survival threshold** (largest single loss the firm can take and keep operating) | $2,000,000 |

**Step 1: Price the unprotected loss.** The gap is $100 - 30 = 70$ days, so $L_0 = 70 \times \$40{,}000 = \$2{,}800{,}000$.  
*Why first:* this exceeds the survival threshold. An average cannot rescue a firm that does not survive the event.

**Step 2: Price each premium.** Count only what each option adds per year.

- **Monitoring service:** $20,000.
- **40 extra days of chips:** the stock is worth $40 \times 500 \times \$20 = \$400{,}000$. The premium is its carrying cost, $25\% \times \$400{,}000 = \$100{,}000$. *Why not $400,000:* you still own the chips.
- **Reserved capacity at a second fab:** $150,000 reservation fee, plus $300,000 to test and approve the fab, spread over 5 years. That gives $\$150{,}000 + \$60{,}000 = \$210{,}000$.

**Step 3: Find the loss that remains, then the avoided loss.**

- **Monitoring:** earlier warning lets buyers find emergency stock that covers 5 days. $L_1 = 65 \times \$40{,}000 = \$2{,}600{,}000$, so $A = \$200{,}000$.
- **Buffer:** TTS rises to 70 days and the gap falls to 30. $L_1 = \$1{,}200{,}000$, so $A = \$1{,}600{,}000$.
- **Reserved capacity:** full supply arrives on day 45, leaving a 15-day gap. The backup chips also cost $100,000 extra during the event. $L_1 = \$600{,}000 + \$100{,}000 = \$700{,}000$, so $A = \$2{,}100{,}000$.

**Step 4: Divide.**

| Option | $P$ | $A$ | $f^* = P/A$ | About once in | Loss left | Survives? |
| --- | --- | --- | --- | --- | --- | --- |
| Monitoring | $20,000 | $200,000 | 0.10 | 10 years | $2.6M | **No** |
| Buffer | $100,000 | $1.6M | 0.0625 | 16 years | $1.2M | Yes |
| Reserved capacity | $210,000 | $2.1M | 0.10 | 10 years | $0.7M | Yes |

The cheapest option needs disruptions **more often** than the buffer does to pay off, and it still leaves a loss the firm cannot survive.

#### What "break-even" looks like

Picture exactly 16 years containing one disruption. You pay $16 \times \$100{,}000 = \$1.6$ million in premiums and avoid $1.6 million of loss. Fifteen of those years look "wasted", yet the books balance. "Once in 16 years" is an average rate, not a schedule. The event could arrive next month.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Expected annual cost against disruption frequency (svg_diagram)</title>  
<line x1="70" y1="320" x2="540" y2="320" stroke="currentColor" stroke-width="1" />  
<line x1="70" y1="30" x2="70" y2="320" stroke="currentColor" stroke-width="1" />  
<g fill="currentColor" text-anchor="end">  
<text x="62" y="324">0</text>  
<text x="62" y="227">200</text>  
<text x="62" y="131">400</text>  
<text x="62" y="34">600</text>  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="70" y="338">0</text>  
<text x="187" y="338">0.05</text>  
<text x="305" y="338">0.10</text>  
<text x="422" y="338">0.15</text>  
<text x="540" y="338">0.20</text>  
<text x="305" y="362">Disruptions per year (f)</text>  
</g>  
<text x="14" y="175" fill="currentColor" text-anchor="middle" transform="rotate(-90 14 175)">Average yearly cost (thousands of dollars)</text>  
<line x1="70" y1="320" x2="540" y2="49" stroke="`#d9534f`" stroke-width="2.5" />  
<line x1="70" y1="272" x2="540" y2="156" stroke="`#2f80ed`" stroke-width="2.5" />  
<line x1="70" y1="218" x2="540" y2="151" stroke="`#27a06a`" stroke-width="2.5" stroke-dasharray="8 4" />  
<circle cx="217" cy="235" r="5" fill="currentColor" />  
<circle cx="305" cy="185" r="5" fill="currentColor" />  
<line x1="217" y1="235" x2="217" y2="320" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="305" y1="185" x2="305" y2="320" stroke="currentColor" stroke-dasharray="3 3" />  
<text x="222" y="308" fill="currentColor">f* = 0.0625</text>  
<text x="310" y="292" fill="currentColor">f* = 0.10</text>  
<text x="545" y="52" fill="currentColor">No protection</text>  
<text x="545" y="145" fill="currentColor">Reserved</text>  
<text x="545" y="170" fill="currentColor">Buffer</text>  
</svg>

Each dot is where a protection line crosses the "no protection" line. To the right of the dot, that protection is cheaper on average.

**Step 5: Compare with plausible frequency.** Suppose the evidence suggests such a stoppage happens between once in 25 years (0.04) and once in 10 years (0.10).

| Average yearly cost, $P + fL_1$ | $f = 0.04$ | $f = 0.10$ |
| --- | --- | --- |
| No protection | $112,000 | $280,000 |
| Monitoring | $124,000 | $280,000 |
| Buffer | $148,000 | $220,000 |
| Reserved capacity | $238,000 | $280,000 |

**Step 6: Decide.** The buffer's $f^*$ sits inside the plausible range, so averages alone cannot settle it. Survival can: doing nothing risks a $2.8 million loss against a $2 million limit. **Buy the buffer.** It is the cheaper of the two options that pass.

If the threshold were $1 million instead, only reserved capacity would pass.

```mermaid
flowchart TD
    A["Stress test: find exposure gap and unprotected loss"] --> B["For each option: premium P, remaining loss L1"]
    B --> C["Avoided loss A = L0 - L1"]
    C --> D["Break-even frequency = P / A"]
    D --> E{"Is remaining loss within survival threshold?"}
    E -- "No" --> F["Reject, or combine with another measure"]
    E -- "Yes" --> G["Compare average yearly cost across plausible frequencies"]
    G --> H["Choose and state the assumption that matters most"]
```

### Faded Example

A firm buys 250,000 parts a year from one supplier, at the lowest unit price available. A second supplier charges $0.60 more per part and would get 30% of the volume.

- Testing and approving the second supplier costs $45,000 once, spread over 3 years.
- Today: TTS is 20 days and TTR is 80 days. Each stopped day loses $15,000.
- With the second supplier: it has agreed to supply the full volume from day 30.
- Survival threshold: $500,000. Estimated frequency: once in 20 years.

> [!question] Fill the blanks
>
> 1. $P = (\$0.60 \times \_\_\_) + \_\_\_ = \_\_\_$
> 2. $L_0 = \_\_\_$ and $L_1 = \_\_\_$, so $A = \_\_\_$
> 3. $f^* = \_\_\_$
> 4. Does it pay on average? Should the firm buy it? Is the single cheapest supplier the lowest total cost?

> [!check]- Answer & Why
>
> 1. $P = (\$0.60 \times 75{,}000) + \$15{,}000 = \$60{,}000$. Only the 30% share carries the higher price.
> 2. $L_0 = 60 \times \$15{,}000 = \$900{,}000$. $L_1 = 10 \times \$15{,}000 = \$150{,}000$. $A = \$750{,}000$.
> 3. $f^* = 60{,}000 / 750{,}000 = 0.08$, or once in 12.5 years.
> 4. **On average, no:** 0.05 is below 0.08. Yearly cost is $45,000 unprotected and $\$60{,}000 + 0.05 \times \$150{,}000 = \$67{,}500$ protected. **Buy it anyway** if the firm must survive the event, since $900,000 breaks the $500,000 limit and $150,000 does not. The extra $22,500 a year is the known price of removing that danger.
>
> The lowest unit price gives the lowest *purchase* bill. Once disruption frequency exceeds 0.08, it no longer gives the lowest total cost, even on average.

### Boundary Conditions & Failure Modes

| When the simple division misleads | Why | What to do |
| --- | --- | --- |
| The backup shares a tier-2 supplier or an earthquake zone with the main source | Both can fail together, so nothing is avoided in those events | Compare $f^*$ only with the frequency of events the measure actually works against |
| Others are claiming the same backup capacity | Supply may arrive late or short | Raise $L_1$, then recalculate |
| Customers leave for good after a stoppage | Days × daily margin understates the loss | Add the lasting loss to $L_0$ and $L_1$ |
| $A$ is zero or negative | The measure never saves anything | There is no break-even; do not buy it for this risk |
| Frequency is poorly known | A single estimate gives false confidence | Test a low and a high value, and say if the answer changes |
| TTS is at least as long as TTR | That scenario causes no stoppage | It cannot justify the premium by itself |

**An Incoterms dispute to watch for.** Your chips are sold FOB, and the ship is damaged after loading. The seller correctly says that risk passed to you once the goods were on board. Cargo insurance may pay for damaged goods, but it generally excludes losses caused by delay. Count an insurance payment as avoided loss only for the losses the policy actually covers.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the closed canal  
> Your parts sail through a canal. A closure sends ships the long way, leaving a 14-day hole in arrivals. Your stock covers 6 days. Each uncovered day loses $50,000. Your survival threshold is $250,000, and you estimate one closure per 10 years. Freight charges for the longer route are the same under every option.
>
> - **Option X:** hold 8 extra days of stock. Each day of stock is worth $30,000, and the carrying cost rate is 25%.
> - **Option Y:** pay $15,000 a year to reserve air freight. During a closure, spend a further $100,000 flying parts, which cuts uncovered days to 2.
>
> Find $f^*$ for each option and choose.

> [!check]- Answer & Why  
> Unprotected: $L_0 = 8 \times \$50{,}000 = \$400{,}000$, which fails the threshold.
>
|  | X: stock | Y: air reserve |
| --- | --- | --- |
| $P$ | $60,000 | $15,000 |
| $L_1$ | $0 | $\$100{,}000 + \$100{,}000 = \$200{,}000$ |
| $A$ | $400,000 | $200,000 |
| $f^*$ | 0.15 | 0.075 |
| Average yearly cost at 0.10 | $60,000 | $35,000 |
>
> **Choose Y.** It passes the threshold, and 0.10 exceeds its break-even of 0.075. X removes more loss but charges too much for it at this frequency. The route charges are left out because they do not differ between options. The air freight spent during a closure belongs in $L_1$ because only Y incurs it.

> [!question] Transfer: two suppliers, one wafer source  
> You buy a sensor under FOB terms. A stoppage would lose $600,000, and your survival threshold is $500,000. Stoppages specific to your supplier happen about once in 50 years. Stoppages at the wafer maker (your supplier's own supplier) happen about once in 20 years.
>
> - **Second supplier:** $30,000 a year. It uses the same wafer maker. It fully prevents supplier-specific losses.
> - **Sensor buffer:** $40,000 a year. It cuts the loss from either kind of stoppage to $150,000.
>
> 1. A colleague says: "Total frequency is 0.07 and the second supplier breaks even at 0.05, so it pays." Is that right?
> 2. What would you choose?
> 3. Would cargo insurance solve the problem?

> [!check]- Answer & Why
>
> 1. **No.** $f^* = 30{,}000 / 600{,}000 = 0.05$ is correct, but the second supplier works only against the 0.02 events. Its average yearly cost is $\$30{,}000 + 0.05 \times \$600{,}000 = \$60{,}000$, compared with $42,000 for doing nothing. It also leaves the $600,000 wafer stoppage in place.
> 2. **The buffer.** $A = \$450{,}000$ and $f^* = 40{,}000 / 450{,}000 \approx 0.089$. Total frequency of 0.07 is below this, so average yearly cost is $50,500, or $8,500 more than doing nothing. It is still the only option here that keeps the loss within the threshold.
> 3. **No.** FOB tells you who bears loss or damage to goods once they are on board. In a wafer stoppage, the sensors may never be made or shipped, and cargo insurance generally does not pay for your stopped production.

### Retention Anchors

**Decision triggers**

- "We've never needed it" → calculate $f^*$, and ask whether the quiet record is long enough to tell you anything.
- "Take the cheapest protection" → ask what loss remains.
- "We have two suppliers" → trace both upstream for anything they share.

**Invariants**

- $f^* = P / A$, where $A = L_0 - L_1$.
- $P$ is the yearly cost, not the value of stock you still own.
- The frequency you compare with $f^*$ must count only events the measure works against.
- Survival is a separate test from average cost.

**Error traps**

- Treating a quiet year as proof the premium was wasted.
- Forgetting costs incurred only when the backup is used.
- Reading "once in 16 years" as "not for another 15".
- Assuming a new supplier, even a nearby one, lowers risk before checking what it changes in frequency and loss.

## The First 72 Hours

## The First 72 Hours

### Advance Organizer

**Goal.** An early, incomplete warning arrives. You will decide what to check, what to protect first, and what to secure before rivals do.

**When this applies.** Something may cut the supply of a part or a route: a fire, flood, earthquake, ship casualty or blocked waterway. You do not yet know how long it will last.

Three cases show why the first days matter.

- **A chip factory.** In March 2000, a fire at a Philips chip plant in Albuquerque was out in about ten minutes, but smoke and water spoiled its ultra-clean production rooms. Philips expected about a week's delay. Nokia escalated at once, checked daily and pressed for capacity elsewhere. Ericsson treated it as minor. By the time its senior managers engaged, little spare capacity was left.
- **A ship.** A buyer's chips are on a burning vessel, bought on FOB terms. She asks the seller to replace them. The seller can refuse, because under FOB the risk passed when the goods went on board. The insurance claim and the new order are *her* job, starting now.
- **A make-or-buy failure.** On the 787, Boeing delegated large sections to partners, who delegated further. Boeing had a poor view of those lower tiers, and first delivery slipped by more than three years. You cannot check quickly what you never mapped.

**Refreshers.**

- *Wait, reroute or air-bridge:* compare the cost of each response with the cost of the delay it avoids.
- *Time-to-survive (TTS):* how long you can keep going on what you have. *Time-to-recover (TTR):* how long until supply is back. If TTR is longer, the difference is the *exposure gap*.
- *Resilience toolkit:* buffer stock, reserved backup capacity, flexible design and early warning.

> [!question] Entry Prediction  
> Monday, 07:00. Your supplier writes: "Small fire at the chip factory. We expect about one week's delay." You hold two weeks of that chip. A colleague says, "We're covered. Wait for the official damage report." What goes wrong?

> [!check]- Answer & Why  
> "Covered" depends on the one-week figure, which is an early guess made before anyone has finished inspecting. If the real outage is eight weeks, two weeks of stock leaves six weeks empty. The damage report may arrive after other customers have taken the spare chips. Waiting is itself a choice: it gives up options that are cheap today. You do not need certainty to act. You need an action whose cost is small compared with what it could save.

---

### Conceptual Why + Worked Example

#### Three new tools

| Tool | Plain meaning | Why it works |
| --- | --- | --- |
| **Escalation trigger** | A condition written down in advance that starts the response, with a named owner | Nobody has to argue on the day about whether it is "serious enough" |
| **Exposure triage** | Sorting parts and products by how soon and how badly they will be hit | Attention is limited, so it goes to the largest gaps first |
| **Allocation of scarce supply** | Deciding who gets the units when there are not enough for everyone | Each scarce unit should go where losing it would hurt most |

A useful trigger is observable. For example: *"A physical incident at our only source, or on our only route, and no confirmed restart date within 24 hours."*

```mermaid
flowchart TD
    A["Early, incomplete alert"] --> B{"Escalation trigger met?"}
    B -- "No" --> W["Note it and set a time to look again"]
    B -- "Yes: name one owner" --> C["Hours 0 to 24: check what is exposed"]
    C --> D["Hours 24 to 48: triage and hold scarce stock"]
    D --> E["Hours 48 to 72: secure capacity and allocate"]
    E --> F["Daily update: release holds or widen response"]
    F -.-> D
```

The 24-hour blocks are a planning habit, not a law. If an offer expires in six hours, decide in six.

#### Worked case: the fire alert

You make three products that use the same **microcontroller** (a small computer on one chip).

| Product | Chips per unit | Units per week | Lost margin per unit not built |
| --- | --- | --- | --- |
| Factory monitor | 2 | 500 | $300 |
| Vehicle charger | 1 | 1,000 | $200 |
| Smart kettle | 1 | 4,000 | $12 |

Assume a sale you cannot fill is lost for good.

#### Step 1: Pull the trigger (hour 0)

The fire is at your only chip source and there is no confirmed restart date. The trigger is met. Name one owner now.

*Why:* "one week" is a forecast, not a restart date. An unowned alert tends to sit in an inbox.

#### Step 2: Check what is really exposed (hours 0 to 24)

- **Stock.** You have 9,000 chips in the warehouse.
- **Goods already moving.** Another 3,000 left before the fire and are due in five days. You bought them FCA, so risk passed to you when they were handed to your carrier. Track them and confirm your cargo insurance.
- **Lower tiers.** Ask every supplier whether anything it sells you uses material from that factory.
- **Recovery time.** The supplier hopes for 1 week. You also plan for a late case of **8 weeks**, because smoke cleanup in a chip factory can drag on.

Weekly chip use is $500 \times 2 + 1{,}000 + 4{,}000 = 6{,}000$. You have 12,000 chips, so TTS is 2 weeks.

*Why plan on the late case:* if you plan on 8 weeks and it takes 1, you can release your holds. If you plan on 1 and it takes 8, the lost time cannot be bought back.

#### Step 3: Triage (hours 24 to 48)

The check finds something else. You buy the monitor's **power module** from two assemblers, but both use bare silicon pieces made in the burned factory.

| Part | TTS | Planning TTR | Verdict |
| --- | --- | --- | --- |
| Microcontroller | 14 days | 56 days | **Protect now:** 42-day gap |
| Power module (two assemblers, one shared source) | 63 days | 56 days | **Watch:** only 7 days spare |
| Monitor display (source unaffected, shipment slightly late) | 30 days | 10 days | **Stand down** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 230" width="100%" role="img">  
<title>Triage timeline: days of cover against planning recovery time (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="10" y="18" font-weight="bold">Cover vs. recovery time (svg_diagram)</text>  
<text x="10" y="59">Microcontroller</text>  
<rect x="160" y="44" width="98" height="20" fill="`#4c8bf5`" />  
<rect x="258" y="44" width="294" height="20" fill="`#e5534b`" opacity="0.45" />  
<text x="360" y="59">42-day gap</text>  
<line x1="552" y1="38" x2="552" y2="70" stroke="currentColor" stroke-width="3" />  
<text x="10" y="109">Power module</text>  
<rect x="160" y="94" width="441" height="20" fill="`#4c8bf5`" />  
<line x1="552" y1="88" x2="552" y2="120" stroke="currentColor" stroke-width="3" />  
<text x="609" y="109">7 days spare</text>  
<text x="10" y="159">Display</text>  
<rect x="160" y="144" width="210" height="20" fill="`#4c8bf5`" />  
<line x1="230" y1="138" x2="230" y2="170" stroke="currentColor" stroke-width="3" />  
<text x="380" y="159">covered</text>  
<line x1="160" y1="185" x2="650" y2="185" stroke="currentColor" />  
<text x="156" y="200">0</text><text x="250" y="200">14</text><text x="348" y="200">28</text><text x="446" y="200">42</text><text x="544" y="200">56</text><text x="642" y="200">70 days</text>  
<text x="160" y="222">Blue bar: days of cover. Upright line: planning TTR. Red: exposure gap.</text>  
</g>  
</svg>

*Why this matters:* two assemblers looked like two sources. A **shared lower-tier supplier** means one fire can stop both.

#### Step 4: Hold, then allocate the scarce chips

**Hold first.** Stop releasing chips to the kettle line until the next update. A paused line can restart tomorrow, but a chip soldered into a kettle cannot easily be taken back.

If finished kettles in stock can cover orders, the pause costs almost nothing. At worst it loses one week of kettle margin, $4{,}000 \times \$12 = \$48{,}000$. In the long case, those 4,000 chips would instead serve monitors, gaining $4{,}000 \times (\$150 - \$12) = \$552{,}000$. Let $p$ be your estimate of the chance the outage runs long. The pause pays on average if

$$
p \times 552{,}000 > (1-p) \times 48{,}000 \quad\Rightarrow\quad p > 8\%
$$

**Then allocate.**

1. Fill any commitment you must not break (safety, law, contract minimums). This case has none.
2. Rank the rest by **lost margin per scarce chip**.

| Product | Margin per unit | Margin per chip | Rank |
| --- | --- | --- | --- |
| Vehicle charger | $200 | $200 | 1 |
| Factory monitor | $300 | $150 | 2 |
| Smart kettle | $12 | $12 | 3 |

The monitor earns more per *unit*, but the charger earns more per *chip*. The chip is what is scarce.

Over 8 weeks, chargers need 8,000 chips, monitors 8,000 and kettles 32,000. Compare three ways of sharing 12,000.

| Rule | Charger / Monitor / Kettle chips | Margin saved |
| --- | --- | --- |
| Same share of need (25% each) | 2,000 / 2,000 / 8,000 | $796,000 |
| Highest margin per unit first | 4,000 / 8,000 / 0 | $2,000,000 |
| **Highest margin per chip first** | **8,000 / 4,000 / 0** | **$2,200,000** |

"Equal shares" feels fair, but it sends most chips to the product that earns least from each one.

#### Step 5: Secure capacity before rivals do (hours 48 to 72)

A distributor has 6,000 of the identical chip. To hold them you pay **$18,000, non-refundable**. If you then buy, the price is $9 instead of $4. The offer expires at hour 72.

- In the long case, 4,000 chips go to monitors (2,000 units, $600,000) and 2,000 to kettles ($24,000).
- The extra price is $6{,}000 \times \$5 = \$30{,}000$.
- The net gain is $\$624{,}000 - \$30{,}000 = \$594{,}000$.
- In the short case, you do not buy, and you lose only the fee.

Reserving pays on average when $p \times 594{,}000 > 18{,}000$, so

$$
p > \frac{18{,}000}{594{,}000} \approx 3\%
$$

*Why this works:* you are not betting that the outage *will* be long. You are paying a small amount to keep a choice open. Before buying, verify that the chips are genuine and traceable to the maker.

Also ask your supplier, the same day, to reserve output for you at any other factory it has.

---

### Faded Example

Your **freight forwarder** (the firm arranging your shipment) writes: "Fire reported on the vessel carrying your motor controllers. No details yet." You bought them **FCA Kaohsiung**. The shipment holds 4,200 controllers.

You have 2,100 controllers in stock. Replacing the shipment would take 6 weeks.

| Product | Controllers per unit | Units per week | Lost margin per unit |
| --- | --- | --- | --- |
| City e-bike | 1 | 200 | $250 |
| Cargo e-bike | 2 | 100 | $450 |
| Scooter | 1 | 300 | $80 |

The supplier has 1,500 spare controllers, and other shippers on that vessel are calling. A $6,000 non-refundable deposit holds them with air-freight space. If you go ahead, the extra air cost is $22,000 on top. They would arrive within two weeks.

> [!question] Fill the gaps  
> **Given:** The trigger is met: a casualty has hit your incoming supply and its state is unknown.
>
> 1. Who bears the risk of loss, and whom do you contact? ______
> 2. Weekly use = ______ ; TTS = ______ ; exposure gap = ______
> 3. Margin per controller: city ______ , cargo ______ , scooter ______
> 4. Allocation of the 2,100 over 6 weeks: ______ ; margin saved = ______
> 5. Break-even chance for paying the deposit = ______

> [!check]- Answer & Why
>
> 1. **You do.** Under FCA, risk passed on handover to your carrier. Notify your cargo insurer and ask the forwarder for the status of your containers.
> 2. Weekly use is $200 + 200 + 300 = 700$. TTS is $2{,}100 / 700 = 3$ weeks. The planning TTR is 6 weeks, so the gap is 3 weeks.
> 3. City $250, cargo $225, scooter $80. The cargo bike wins per unit but loses per controller.
> 4. City gets 1,200 ($300,000). Cargo gets the other 900, which builds 450 bikes ($202,500). Scooters get none. Total: **$502,500**. Giving every product 50\% of its need would save only $357,000.
> 5. The 1,500 extra units give cargo its missing 300 controllers (150 bikes, $67,500) and scooters 1,200 ($96,000). Net of air cost, that is $163{,}500 - 22{,}000 = 141{,}500$. The break-even chance is $6{,}000 / 141{,}500 \approx 4.2\%$.
>
> **Also check for general average.** This is a sea-law rule: when money or property is sacrificed to save a voyage, cargo owners share the cost. If it is declared, even undamaged cargo is normally held until its owner gives a financial guarantee. After the 2018 *Maersk Honam* fire, "my box did not burn" did not mean "my box is available."

---

### Boundary Conditions & Failure Modes

| Where the simple method breaks | What to do instead |
| --- | --- |
| Customers will **wait** for a late order | Count only the cost of waiting and the sales actually lost |
| Losing one product loses a **whole customer** | Add the margin on their other purchases before ranking |
| A product is short of **two parts** | Do not give it chips it cannot use because the other part is missing |
| Safety, legal or contract duties apply | Fill those minimums first, then rank by margin |
| The break-even chance is high, or the fee is huge | Get better information before committing |
| Triggers fire on every minor delay | Tighten them, or people will start ignoring them |

**Three comforting beliefs to test**

1. **"The lowest unit price is the cheapest choice."** Suppose your single source saves $0.20 a chip over an arrangement with an independent second source. At 312,000 chips a year, that is $62,400. If the second source would avoid the whole $984,000 lost in this case, the extra cost breaks even at one such outage in about 16 years ($984{,}000 / 62{,}400$). Unit price alone cannot tell you which is cheaper in total.
2. **"We have two suppliers, so we are safe."** Not if both depend on the same factory, port or material. Trace below tier 1.
3. **"A supplier close to home is safer."** Distance may shorten the route. It does not remove a shared chip factory, and the nearby site has its own fire, flood or power risks.

**Error trap: the paid fee.** Once paid, the deposit is a *sunk cost*. If good news arrives, do not buy expensive units just to "use" it.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Saturday: news of an earthquake near an image-sensor factory. The factory says only that it is "inspecting."
>
> You buy camera modules from assemblers A and B, in different countries. Both use sensors from that factory. You hold 4,800 modules, and your planning TTR is 10 weeks.
>
| Product | Modules per unit | Units per week | Lost margin per unit |
| --- | --- | --- | --- |
| Dashcam | 1 | 400 | $40 |
| Security camera | 2 | 200 | $70 |
>
> A contract requires at least 100 security cameras a week. Assembler C uses a different sensor factory and is already approved by your engineers. For a $9,000 non-refundable fee it will hold 3,000 modules, each costing $10 more than usual. They would arrive before your stock runs out.
>
> Decide: (a) is this an escalation, (b) what is the gap, (c) how do you allocate, and (d) at what chance of a long outage is C worth reserving?

> [!check]- Answer & Why  
> **(a)** Yes. There is a physical incident at a shared source and no restart date. B is not protection against A, because both need the same sensors.
>
> **(b)** Weekly use is $400 + 400 = 800$ modules. TTS is $4{,}800 / 800 = 6$ weeks, so the gap is $10 - 6 = 4$ weeks.
>
> **(c)** The contract minimum comes first: $100 \times 2 \times 10 = 2{,}000$ modules. Then rank by margin per module: dashcam $40, security camera $35. The other 2,800 go to dashcams. Margin saved is $1{,}000 \times 70 + 2{,}800 \times 40 = \$182{,}000$.
>
> **(d)** C's modules first cover the 1,200 missing dashcam modules, netting $1{,}200 \times (40 - 10) = \$36{,}000$. The other 1,800 build 900 security cameras, netting $900 \times (70 - 20) = \$45{,}000$. The total is $81,000, so reserve if the chance exceeds $9{,}000 / 81{,}000 \approx 11\%$.

> [!question] Transfer: a different kind of scarcity  
> A shipping line warns, without confirming, that space may be cut next week. You might get only 10 **reefers** (refrigerated containers).
>
> - Fresh mango: needs 14 reefers. It spoils, and each one not shipped loses $9,000.
> - Frozen puree: needs 8 reefers. A contract requires 3 this week. The other 5 can wait, at $500 each.
> - Dried mango: needs 3 ordinary, unrefrigerated containers.
>
> A manager proposes 5 reefers for fresh and 5 for puree. What do you do?

> [!check]- Answer & Why  
> Treat the warning as a trigger if you have no other booked route, and start now: ask other carriers for reefer space and get an air quote for fresh fruit.
>
> Allocate **3 to the puree contract and 7 to fresh mango**. The loss is $7 \times 9{,}000 + 5 \times 500 = \$65{,}500$. The 5-and-5 split loses $9 \times 9{,}000 + 3 \times 500 = \$82{,}500$, which is $17,000 more.
>
> Dried mango does not compete for reefers, so leave it out of this ranking and check ordinary container space separately. The key question is always *which resource is scarce, and what does it cost to go without it for each use?*

---

### Retention Anchors

**Decision triggers**

- Incident at an only source or route, and no confirmed restart date → start the response and name an owner.
- Planning TTR longer than TTS → triage that part.
- A cheap, expiring option → compare the fee with the net gain: act if $p > \text{fee} / \text{net gain}$, using your best estimate of $p$.

**Invariants**

- Check stock, goods in transit, who bears their risk, and lower tiers.
- Plan for the late case.
- Meet must-keep commitments, then rank by loss per **scarce unit**.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "Wait until it is confirmed" | Take low-cost, reversible steps while you find out |
| "Share it equally" | Equal shares can protect the least valuable use |
| "Biggest margin per product goes first" | Use margin per scarce chip, module or container |
| "Two suppliers means two sources" | Look for a shared lower tier |
| "We paid the fee, so we must buy" | The fee is sunk; decide on future costs and gains |

## Chapter 7 Synthesis: Survive the Shock: Recovery Time and the Price of Protection

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    MAP["Map the chain, including lower tiers"] --> TEST["Remove one node, then shared-cause groups"]
    TEST --> TTS["TTS: how long your line keeps running"]
    TEST --> TTR["TTR: how long until supply reaches your line"]
    TTS --> GAP["Gap = TTR minus TTS, never below zero"]
    TTR --> GAP
    GAP --> LOSS["Loss = lost margin in the gap + costs of responding"]

    BUF["Buffer"] -->|lengthens| TTS
    ALT["Ready backup or flexible design"] -->|shortens| TTR
    WARN["Early warning with a ready action"] -->|shortens| TTR
    SHARED["Shared upstream source"] -.->|can cancel the benefit of| ALT

    LOSS --> SURV{"Loss greater than survival threshold?"}
    SURV -->|Yes| FLAG["Flag it: protect, even if rare"]
    SURV -->|No| AVG["Judge mainly on average cost"]
    FLAG --> PRICE["Price options: f* = P / (L0 - L1)"]
    AVG --> PRICE
    PRICE --> PLAN["Chosen protection and response plan"]

    PLAN --> HIT["Real incident: first 72 hours"]
    HIT --> ACT["Name owner, check stock and transit, triage"]
    ACT --> OPT["Expiring option: act if p is above fee / net gain"]
    ACT --> ALLOC["Must-keeps first, then loss per scarce unit"]
    HIT -.->|what you learn updates| MAP
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **TTS** vs **TTR** | Asking how long you can keep going | Asking how long until supply is back | Starting the clocks at different moments |
| **Supplier repair time** vs **TTR at your line** | Tracking the supplier's progress | Calculating your exposure gap | Forgetting ramp-up and shipping |
| **Buffer** vs **backup or substitute** | You need time, whatever caused the stop | You need supply during a long outage | Stock runs out, or the backup shares the failed source |
| **Early warning** vs **buffer** | A ready action can start sooner | You need cover already in hand | A warning with no action moves no clock |
| **One-node test** vs **group test** | Finding individual weak points | Nodes share a plant, region, port or system | Passing each supplier while missing the shared one |
| **Worst-case loss** vs **expected loss** | Testing whether the firm survives | Comparing average yearly value | A small average hides a ruinous loss |
| **Survival test** vs **break-even test** | Asking "Can we absorb this?" | Asking "Does this pay on average?" | Treating one answer as the other |
| **Yearly frequency `f`** vs **incident probability `p`** | Pricing protection before anything happens | Deciding on an option during an incident | Using a long-run average when you have live news |
| **Margin per product** vs **margin per scarce unit** | Comparing products when supply is not limited | Allocating a short input | Giving scarce parts to a product that uses too many |

### Interleaved Practice Set

> [!question] 1. The motor line  
> An e-bike maker has one motor supplier and 3 weeks of motor stock. A fire stops the supplier. Repair takes 5 weeks, ramp-up 1 week, and shipping 2 weeks. The firm loses $200,000 of margin per week without motors. Its survival threshold is $800,000.
>
> Two measures are proposed:
>
> - **A:** hold 2 extra weeks of stock.
> - **B:** pre-book air freight, cutting shipping to half a week.
>
> (a) Is the node flagged today? (b) Does A or B remove the flag? (c) What if repair takes 1 week longer?

> [!check]- Answer & Why  
> **(a)** TTR = 5 + 1 + 2 = 8 weeks. Gap = 8 − 3 = 5 weeks. Loss = **$1,000,000**, so it is flagged.
>
| Case | TTS | TTR | Loss | With 1 more week of repair |
| --- | --- | --- | --- | --- |
| A | 5 | 8 | $600,000 | $800,000 |
| B | 3 | 6.5 | $700,000 | $900,000 |
>
> **(b)** Both remove the flag on the base estimate. A moves TTS, while B moves TTR.
>
> **(c)** B is flagged again. A sits exactly on the threshold, so it is not *greater*, but there is no room for error. B's figures also leave out the air freight bill, which would make its loss larger.

> [!question] 2. The morning after  
> A fire stops your only chip supplier, with no confirmed restart date. You have 600 chips for the coming period.
>
| Product | Margin each | Chips each | Demand |
| --- | --- | --- | --- |
| A | $90 | 3 | 150 |
| B | $50 | 1 | 300 |
>
> You must deliver 40 units of A under a key commitment (included in A's demand).
>
> (a) Allocate the chips. (b) A broker will reserve replacement chips for a $2,000 fee, expiring tonight. If the outage is long, using the reservation gains $10,000 after purchase costs, before the fee. You estimate a 30% chance of a long outage. Pay? (c) You pay. Two days later, news shows that buying the chips would cost $8,000 and save only $3,000 of margin. Buy?

> [!check]- Answer & Why  
> **(a)** Keep the commitment first: 40 A uses 120 chips, leaving 480. B earns $50 per chip and A earns $30, so fill B next: 300 chips. The last 180 chips make 60 more A.
>
> Result: **100 A and 300 B, for $24,000 margin**. Putting A first because it earns more per product would give 150 A and 150 B, only $21,000.
>
> **(b)** Break-even `p` = 2,000 / 10,000 = 20%. Your estimate is 30%, so **pay**. The average net value is 0.30 × 10,000 − 2,000 = $1,000.
>
> **(c)** **Do not buy.** Spending $8,000 to save $3,000 loses another $5,000. The fee is gone either way. Paying it can still have been a sound decision on what you knew then.

> [!question] 3. "Both suppliers passed"  
> Two molders each supply half of a part. Neither can raise output. Both buy resin from one plant. You hold 2 weeks of parts at normal use. A complete stoppage costs $100,000 per week, and a half stoppage costs $50,000. If either a molder or the resin plant fails, supply takes 6 weeks to return to your line. The survival threshold is $250,000. The resin plant fails about once in 40 years.
>
> A manager says: "Each molder passes the stress test. A third molder using the same resin will make us even safer." Check both claims.

> [!check]- Answer & Why  
> **Remove one molder:** you are short only half your use, so 2 weeks of stock lasts 4 weeks. Gap = 2 weeks. Loss = 2 × $50,000 = **$100,000**. It passes.
>
> **Remove the resin plant:** both molders stop. TTS = 2 weeks and the gap is 4 weeks. Loss = **$400,000**. It is flagged.
>
> Expected loss is only about $400,000 / 40 = **$10,000 a year**. That small average does not make $400,000 survivable.
>
> The third molder does **nothing for a resin failure**. Look at independent resin, a usable substitute or more stock. At least 1.5 extra weeks of normal use would bring this estimate down to the threshold, with no margin for a longer outage.

> [!question] 4. The backup next door  
> A key site can be stopped by a local fire (about 5% a year) or a regional flood (about 5% a year). Either causes a $2,000,000 loss today. A backup contract costs $90,000 a year, but the backup is in the same flood zone. After a fire, using it leaves $350,000 of lost margin plus $150,000 of extra costs. After a flood, it cannot operate. The survival threshold is $1,000,000.
>
> Does the contract pay on average? Does it solve the survival problem?

> [!check]- Answer & Why  
> For a fire, `L1` = 350,000 + 150,000 = $500,000, so `A` = $1,500,000.
>
> `f*` = 90,000 / 1,500,000 = **6% a year**.
>
> Count only fires, because the backup does not work against floods. Since 5% is below 6%, it **does not pay on average**: it avoids $75,000 a year on average and costs $90,000.
>
> It also **does not fully solve survival**. It makes a fire survivable but leaves the flood loss at $2,000,000. Look for protection outside the flood zone. If an outside backup had the same cost and results for both events, the relevant frequency would be about 10%, and it would pay.

### Novel Transfer Challenge

> [!question] The drinks maker and the missing bubbles  
> A drinks maker needs carbon dioxide (CO₂) to package its products. It buys from two gas distributors, and both get their gas from the same fertiliser plant.
>
> - The on-site tank normally holds 6 days of use.
> - If the plant stops, it needs 18 days to restart, then 3 days to get gas to your tank.
> - Lost margin is $4,000 per day without gas.
> - The survival threshold is $40,000.
> - Such shutdowns happen about once in 12 years.
>
| Option | Yearly cost | Effect |
| --- | --- | --- |
| A: bigger tank | $2,500 | Adds 6 days of cover |
| B: third distributor, same plant | $800 | Another delivery company |
| C: reserved supply from a distillery | $1,500 | Full supply arrives 10 days after the failure; $6,000 extra cost per shutdown |
>
> 1. What is the loss today?
> 2. Which single option would you choose?
> 3. What happens if the plant takes 10 days longer?
> 4. During a shutdown, lager earns $12 per case and uses 0.4 kg of CO₂. Sparkling water earns $6 and uses 0.15 kg. With no must-keep orders, which gets gas first?

> [!check]- Answer & Why  
> **1. Today:** TTS = 6 days and TTR = 21 days. Loss = 15 × $4,000 = **$60,000**, so it is flagged.
>
> **2. Compare the options:**
>
| Option | Loss with option | Survives? | Break-even `f*` |
| --- | --- | --- | --- |
| A | 9 days × $4,000 = $36,000 | Yes | 2,500 / 24,000 ≈ 10.4% |
| B | $60,000 | No | Never pays for this failure |
| C | 4 days × $4,000 + $6,000 = $22,000 | Yes | 1,500 / 38,000 ≈ 3.9% |
>
> The estimated frequency is 1/12, about 8.3%. **Choose C**: it passes the survival test and pays on average. A passes survival but does not pay on average.
>
> **3. Ten days longer:** TTR becomes 31 days without protection.
>
> - A now loses 19 × $4,000 = **$76,000** and fails.
> - C's lost margin stays at $16,000 because its supply still arrives on day 10. Its extra gas cost may rise, so check that. It also has to be able to keep supplying for the whole outage.
>
> **4. Scarce gas:** lager earns $30 per kg of CO₂, while water earns $40 per kg. **Water goes first**, up to its demand.
>
> **Before signing C:** check that the distillery, its transport and its equipment do not depend on the same failed source. A different company name is not enough.


# Reshore, Nearshore, or Stay: Judging Unseen Plans

## Location TCO and the Break-Even Tariff

## Location TCO and the Break-Even Tariff

### Advance Organizer

A chip plant shows why relocating is more than a price comparison. TSMC, a Taiwanese chipmaker, pushed production at its planned Arizona plant from late 2024 to 2025, pointing to a shortage of skilled workers and higher costs than in Taiwan. A new site does not start at full speed on day one, and that gap costs money. [Bloomberg](https://www.bloomberg.com/news/articles/2023-07-20/tsmc-to-delay-us-fab-production-until-2025-over-worker-shortages)

**Goal:** compare distant, nearby and home-country production on one basis, then find the import duty rate that makes two of them cost the same.

**Three location moves**

| Term | Meaning | Watch for |
| --- | --- | --- |
| **Reshoring** | Bringing production back to the home country where you sell | A new plant, new workers, possibly the same imported parts |
| **Nearshoring** | Moving production to a country close to the home market | Shorter transit, but still an import |
| **Friendshoring** | Moving production to a country seen as a trusted political partner | It may be far away, so transit savings may not appear |

Here, **offshore** means made in a distant country and shipped in. A **tariff** is an import duty. In this unit it is a percentage of the **customs value** (the value the customs authority charges duty on).

**What you already know**

- *The cheapest price can be the costliest supplier:* total cost of ownership (TCO) adds every cost that a choice causes.
- *Relevant cost and break-even volume:* count only costs that differ between the choices, and leave out sunk (already spent) money.
- *Break-even reasoning:* set two totals equal and solve for the one unknown.

**Use this procedure** when a plan proposes moving a source and someone claims that a tariff, a wage gap or a disruption settles the question.

> [!question] Entry Prediction  
> A distant supplier charges $40 for a circuit board. Making it at home costs $44 in materials, labor and energy. A manager says: "That is 10% more, so any tariff above 10% makes home production cheaper."
>
> Predict: is the true break-even tariff exactly 10%, higher, lower, or impossible to tell? Name one missing cost on each side.

> [!check]- Answer & Why  
> **It is impossible to tell from these two numbers.** The $40 leaves out freight, clearance, inventory and quality losses, which make offshore dearer. The $44 leaves out the plant's yearly fixed cost and the cost of getting it running, which make home production dearer. In the worked example below, the full answer is 13.75%, and even above that rate home production is still not the cheapest option.

### Conceptual Why + Worked Example

#### Two new ideas

**Ramp-up and transition cost** is the extra money spent to get from the old source to a working new one. It includes qualifying the new source, training workers, scrap while the process is still unreliable, and running old and new sources side by side.

The **break-even tariff rate**, $t^*$, is the duty rate at which two options have equal TCO per unit.

A tariff adds nothing to home production's efficiency. It only raises the cost of the dutied import. So you first need each option's cost **without** duty, then ask how much duty would close the gap.

```mermaid
flowchart TD
    A["1. Fix one basis: unit, delivery point, volume, years"] --> B["2. Build each option's cost before duty"]
    B --> C["3. Spread one-time ramp-up cost over units"]
    C --> D["4. Add duty only where it is actually charged"]
    D --> E["5. Set two totals equal and solve for t*"]
    E --> F["6. Stress-test volume, ramp-up and disruption"]
    F --> G["7. Judge risk separately from average cost"]
```

#### The case

A pump maker buys 100,000 motor-control boards a year and evaluates over 5 years (the **horizon**). Holding stock costs 25% of its value per year.

The offshore quote is **FCA**: the seller hands the goods to the buyer's carrier, and the buyer pays the main freight and import duty. The customs value here is the $40 price. Some customs authorities also add freight and insurance, so check the rule that applies.

#### Steps 1 to 3: one ledger

Every column ends at the same place, the buyer's assembly dock.

| Cost per unit | Offshore | Nearby | Home | Why it is there |
| --- | --- | --- | --- | --- |
| Price, or variable production cost | $40.00 | $46.00 | $44.00 | The visible number |
| Freight and insurance | 3.00 | 1.00 | 0.00 | Distance costs money |
| Clearance and handling | 0.50 | 0.50 | 0.00 | Imports cross a border |
| In-transit stock | 1.10 | 0.22 | 0.00 | 40, 7 and 0 days at sea or on the road |
| Buffer stock | 1.64 | 0.47 | 0.30 | 60, 15 and 10 days of cover |
| Poor quality | 1.20 | 1.00 | 0.80 | Scrap, rework, returns |
| Expected disruption loss | 0.56 | 0.31 | 0.40 | Frequency times loss, per unit |
| Yearly fixed plant cost | 0.00 | 0.00 | 5.00 | $500,000 ÷ 100,000 units |
| Ramp-up and transition | 0.00 | 1.00 | 3.00 | One-time cost ÷ 500,000 units |
| **Total before duty** | **$48.00** | **$50.50** | **$53.50** |  |

Two calculations show the method:

- Offshore in-transit stock is $\$40 \times 0.25 \times 40/365 = \$1.10$.
- Home ramp-up is $\$1{,}500{,}000 \div (100{,}000 \times 5) = \$3.00$. The nearby ramp-up is $500,000, or $1.00 per unit.

Offshore has no transition cost because it is the current source. Home-plant inbound freight is already inside the $44.

#### Steps 4 and 5: add duty and solve

Assume offshore boards pay the tariff and nearby boards enter duty-free. That is an assumption to verify in a real case.

$$
\text{Offshore} = 48 + 40t \qquad \text{Nearby} = 50.50 \qquad \text{Home} = 53.50
$$

**Home against offshore:**

$$
48 + 40t = 53.50 \;\Rightarrow\; t^* = \frac{53.50 - 48}{40} = 13.75\%
$$

The top of the fraction is the cost gap to close. The bottom is the value the duty is charged on. Do not divide by the $48 total, because customs does not charge duty on your inventory or quality costs.

**Nearby against offshore:**

$$
t^* = \frac{50.50 - 48}{40} = 6.25\%
$$

| Tariff on offshore boards | Cheapest option | Why |
| --- | --- | --- |
| Below 6.25% | Offshore | Duty is too small to close either gap |
| Above 6.25% | Nearby | It crosses offshore first |
| Above 13.75% | Still nearby | Home now beats offshore, but not nearby ($53.50 > $50.50) |

So a tariff can push production **away from offshore without bringing it home**.

A real case shows the same pattern. US duties on washing machines from South Korea in 2012 led production to move to China, and US washer prices fell. When 2018 tariffs covered nearly all sources, foreign producers did shift some work to the US, and washer prices rose nearly 12 percent. [The Production Relocation and Price Effects of U.S. Trade Policy: The Case of Washing Machines +2](https://www.nber.org/index%2Ephp/papers/w25767)

#### Step 6a: is it mainly about wages?

Labor is $10 of the home cost and an estimated $4 of the offshore price. Here is the whole home-minus-offshore gap.

| Source of difference | Home minus offshore |
| --- | --- |
| Labor | +$6.00 |
| Other production cost | −2.00 |
| Freight and clearance | −3.50 |
| Inventory | −2.44 |
| Quality and disruption | −0.56 |
| Yearly fixed plant cost | +5.00 |
| Ramp-up and transition | +3.00 |
| **Net gap before duty** | **+$5.50** |

Wages matter, but fixed and ramp-up costs together ($8.00) outweigh them, while distance-related lines pull the other way.

#### Step 6b: move volume and ramp-up

At other volumes, assume the other per-unit lines stay unchanged. Home cost is then $45.50 + 800{,}000/Q$, where $Q$ is annual volume. The $800,000 is the $500,000 yearly fixed cost plus one fifth of the ramp-up.

**Break-even tariff falls as volume rises (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 370" role="img" aria-label="Break-even tariff against annual volume (svg_diagram). The home versus offshore break-even rate falls from 33.75 percent at 50,000 units to zero at 320,000 units. The nearby versus offshore rate falls more gently. The two cross at 175,000 units." width="100%" font-family="sans-serif" font-size="13">  
<title>Break-even tariff against annual volume (svg_diagram)</title>  
<line x1="70" y1="290" x2="620" y2="290" stroke="currentColor" />  
<line x1="70" y1="40" x2="70" y2="290" stroke="currentColor" />  
<g fill="currentColor" text-anchor="end"><text x="62" y="294">0%</text><text x="62" y="234">10%</text><text x="62" y="174">20%</text><text x="62" y="114">30%</text><text x="62" y="54">40%</text></g>  
<g fill="currentColor" text-anchor="middle"><text x="70" y="310">50k</text><text x="160" y="310">100k</text><text x="295" y="310">175k</text><text x="430" y="310">250k</text><text x="556" y="310">320k</text><text x="345" y="338">Annual volume (units)</text></g>  
<polyline fill="none" stroke="`#2563eb`" stroke-width="3" points="70,87.5 92.5,135.5 115,167.5 160,207.5 205,231.5 250,247.5 295,258.9 340,267.5 430,279.5 556,290" />  
<polyline fill="none" stroke="`#d97706`" stroke-width="3" stroke-dasharray="7 5" points="70,237.5 115,247.5 160,252.5 250,257.5 340,260 430,261.5 556,262.8" />  
<circle cx="160" cy="207.5" r="5" fill="`#2563eb`" />  
<circle cx="295" cy="258.9" r="5" fill="currentColor" />  
<g fill="currentColor"><text x="172" y="202">13.75% at 100k</text><text x="105" y="100">Solid: home vs offshore</text><text x="440" y="250">Dashed: nearby vs offshore</text><text x="285" y="228">Curves cross at 175k</text></g>  
<line x1="315" y1="233" x2="297" y2="253" stroke="currentColor" />  
</svg>

- At 50,000 units, home needs a **33.75%** tariff to match offshore.
- Above **175,000** units, home production is cheaper than nearby.
- At **320,000** units, home matches offshore with **no tariff**. This is a break-even volume.

For ramp-up at 100,000 units a year, each extra $500,000 adds $1.00 per unit and raises $t^*$ by 2.5 percentage points. Doubling ramp-up to $3 million gives 21.25\%. Keeping it at $1.5 million but shortening the horizon to 3 years gives 18.75%.

### Faded Example

A sensor maker needs 50,000 units a year over 4 years. Stock costs 20% per year. The tariff applies only to the offshore unit.

| Given, per unit unless stated | Value |
| --- | --- |
| Offshore price and customs value | $30.00 |
| Offshore freight and clearance | $4.00 |
| Offshore in-transit stock (36.5 days) | $0.60 |
| Offshore buffer stock (73 days) | $1.20 |
| Offshore quality and expected disruption | $1.20 |
| Home production, including quality, inventory and disruption | $36.00 |
| Home yearly fixed cost (total) | $200,000 |
| Home one-time ramp-up (total) | $400,000 |

> [!question] Fill the missing steps
>
> 1. Offshore total before duty = ______
> 2. Home fixed cost per unit is $4.00. Ramp-up per unit = ______
> 3. Home total = ______
> 4. $t^*$ = ______. Who is cheaper at a 25% tariff?
> 5. Ships now take a longer route, as when carriers avoided the Red Sea. Transit grows by 14.6 days and freight by $1.50. Hold buffer stock fixed. Find $t^*$ if this lasts all 4 years, and if it lasts only 1 of the 4.

> [!check]- Answer & Why
>
> 1. $30 + 4 + 0.60 + 1.20 + 1.20 = \$37.00$.
> 2. $400{,}000 \div (50{,}000 \times 4) = \$2.00$. Divide by **all units in the horizon**, not one year's units.
> 3. $36 + 4 + 2 = \$42.00$.
> 4. $(42 - 37)/30 = 16.7\%$. At 25%, offshore is $37 + 7.50 = \$44.50$, so home wins by $2.50.
> 5. Extra in-transit cost is $30 \times 0.20 \times 14.6/365 = \$0.24$. With freight, offshore rises by $1.74.
>    - All 4 years: offshore is $38.74, so $t^* = 3.26/30 = 10.9\%$.
>    - 1 year of 4: the average rise is $0.435, so $t^* \approx 15.2\%$.
>
> **Why it matters:** applying a crisis freight rate to every year of a long decision overstates the case for moving.

### Boundary Conditions & Failure Modes

#### When the simple formula breaks

$t^* = \text{cost gap} \div \text{customs value}$ works only when the duty hits **one side**.

| Situation | What goes wrong | Repair |
| --- | --- | --- |
| Home plant imports parts that pay duty | Both totals rise with $t$ | Write both as functions of $t$, then solve |
| Same duty rate hits offshore and nearby | The pricier import pays more duty. Here $50.50 + 46t$ always exceeds $48 + 40t$ | Compare the two equations, not only the totals before duty |
| $t^*$ is negative and only offshore is dutied | Home is already cheaper with no duty | Do not credit the move to the tariff |
| Duty is a fixed amount per unit | A percentage is not needed | Break-even duty equals the cost gap |
| Supplier cuts price, or home rivals raise theirs | Your inputs move when the tariff does | Recalculate with the new prices |

#### Contract trap: who actually pays the new duty?

Suppose the supplier quoted **DDP** (delivered duty paid), and the tariff then rises. The seller owes the duty under DDP, so do not add it to the buyer's TCO a second time. The buyer's price changes only if the contract allows it, for example through a price-adjustment clause, or when the contract is renegotiated. Under FCA, the buyer pays the higher duty.

#### What $t^*$ does not tell you

- **Whether the tariff will last.** A plant may run for many years while a duty changes within months. Test a range of rates.
- **Whether ramp-up will go to plan.** Test a delay and a low-output case.
- **Timing of money.** Ramp-up is paid early and savings arrive later. Spreading it evenly ignores opportunity cost, so it usually makes $t^*$ look **too low**.
- **Whether risk falls.** One home plant can be a single point of failure. Two suppliers that buy from the same tier-2 chip fab (your supplier's supplier) can stop together.
- **Whether the policy is wise.** Arguments about security or jobs need their own evidence. In the washer study, the authors estimated about 1,800 added jobs, at a yearly consumer cost near $815,000 each. [aeaweb](https://www.aeaweb.org/research/washing-machines-2018-tariffs-effect)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A firm buys 80,000 units a year and evaluates over 5 years.
>
> - **Offshore, FCA:** price and customs value $50.00, freight and insurance $5.00, clearance $0.80, inventory $2.20, quality and expected disruption $1.00.
> - **Home:** production including quality, inventory and disruption $54.00, yearly fixed cost $600,000, one-time ramp-up $2,400,000. A $1,000,000 site study has already been paid for.
> - **Nearby:** $62.00 all-in, duty-free.
>
> (a) Find $t^*$ for home against offshore.  
> (b) Which of the three is cheapest at a 25% tariff?  
> (c) Volume doubles to 160,000. Hold nearby at $62.00. Recompute (a) and (b).

> [!check]- Answer & Why  
> **(a)** Offshore is $59.00. Home is $54 + 7.50 + 6.00 = \$67.50$. So $t^* = 8.50/50 = 17\%$. The site study is sunk, so it is left out.
>
> **(b)** Offshore is $59 + 12.50 = \$71.50$, home is $67.50 and nearby is $62.00. **Nearby wins**, although the tariff is well above 17%. Passing one break-even rate only settles that one pair.
>
> **(c)** Home is $54 + 3.75 + 3.00 = \$60.75$, so $t^* = 1.75/50 = 3.5\%$. At 25%, **home now wins**. The fixed and ramp-up costs are shared over twice as many units.

> [!question] Transfer: the imported chip  
> An offshore finished module has a customs value of $60 and costs $68 before duty. Assembling it at home costs $80 before duty, including ramp-up. The home plant still imports a chip with a customs value of $36. The same tariff rate applies to modules and chips. Both routes get the chip from one foundry.
>
> Find $t^*$. Who is cheaper at 25%? Does reshoring remove the chip risk?

> [!check]- Answer & Why  
> **Break-even:**
>
> $$
> 68 + 60t = 80 + 36t \;\Rightarrow\; 24t = 12 \;\Rightarrow\; t^* = 50\%
> $$
>
> Ignoring the duty on the chip would give $12/60 = 20\%$, which is badly wrong. The tariff's net help to home assembly applies only to the $24 difference in dutied value.
>
> **At 25%:** offshore is $83 and home is $89, so offshore is still cheaper.
>
> **Risk:** the chip chokepoint remains. A foundry stoppage can halt both routes, and using two module assemblers that both depend on it would not help. Options that address it include chip buffer stock, reserved capacity, or a design that accepts a substitute chip.
>
> If the imported parts were worth as much as the finished module or more, no positive tariff rate at this equal rate would close the gap.

### Retention Anchors

**Decision triggers**

| When you hear | Do this |
| --- | --- |
| "The tariff makes home production cheaper" | Calculate $t^*$, then check duty on imported parts |
| "It comes down to wages" | Write out every line of the cost gap |
| "Our volume will grow" | Recalculate at low, expected and high volume |
| "Moving home removes the risk" | Trace tier 2 and check for one shared point of failure |

**Invariants**

- Same unit, delivery point, volume and horizon for every option.
- Duty is charged on customs value, not on TCO.
- With one-sided duty: $t^* = (\text{other option's TCO} - \text{dutied option's TCO before duty}) \div \text{customs value}$.
- More ramp-up cost raises the home option's $t^*$. More volume usually lowers it, because fixed costs are shared.
- Check all pairs, including nearby.

**Error traps**

- Comparing a factory price with a delivered cost.
- Dividing ramp-up by one year's volume.
- Adding duty to a DDP price that already includes it.
- Counting sunk money.
- Treating a lower average cost as proof of lower risk.

The duty-free assumption for the nearby option raises the next question: what decides which country a product counts as coming from?

## Where Is It From? Rules of Origin

## Where Is It From? Rules of Origin

[Inference] This label covers the whole unit. The cited rules come from sources, but the screening steps, analogies and judgments are my own teaching synthesis. Countries C, V, W and M, "Agreement G", and all practice prices and rates are invented. None of it is a customs ruling or legal advice.

### Advance Organizer

You already know how to add up what a delivered item costs. This unit tests one line in that total, the **import duty** (the tax charged when goods enter a country).

We need three earlier ideas first:

- **Landed cost** is the full cost of getting one unit to its destination, including price, freight, insurance and duty.
- **Mapping past tier 1** means tracing parts upstream to find who supplies your suppliers.
- **Break-even tariff** is the duty rate at which two location choices cost the same.

A plan can get all of its arithmetic right and still use the wrong duty rate, because it guessed wrong about where the product is "from".

> [!question] Entry Prediction  
> A chip's circuits are fully built in South Korea. The chip is then cut, sealed into its protective package and tested in China, and shipped from China to the United States. For US import purposes, which country do you think it is from? Give your reason.

> [!check]- Answer & Why  
> **South Korea.** A US customs ruling on a chip with this route found that the work done in China did not substantially transform it, since the chip kept its identity and intended use.  
> [rulings.cbp.gov](https://rulings.cbp.gov/ruling/N350711?utm=)  
> The last country to touch or ship a product is not automatically where it is from.

### Chunked Structure & Dual Coding

#### 1. Start with a diverted box

A shipping lane closes. Your container from country C is rerouted, unloaded at a port in country V, loaded onto another ship and sent on with new shipping paperwork. Nothing is done to the goods.

```mermaid
flowchart LR
    A["Country C<br/>product is made"] --> B["Port in V<br/>box changes ships"]
    B --> D["Destination<br/>duty is charged"]
    A -. "origin travels with the goods" .-> D
```

The route, cost and arrival date changed. The product did not, so it is still from C.

**Country of origin** is the country that customs rules treat a product as coming from. In US rules, it is where a foreign article was made, produced or grown, and later work elsewhere changes it only by substantially transforming the article. [app.midpage.ai](https://app.midpage.ai/laws/cbp-cross-rulings/ny/y2020/n313340-a64b63)

Think of a birthplace: changing planes does not change it. The analogy breaks in one place, because enough manufacturing *can* give a product a new origin.

| Place in the story | Question it answers | Does it settle origin by itself? |
| --- | --- | --- |
| Seller's country | Whom do we pay? | No |
| Loading or transfer port | Which way did it travel? | No |
| Final assembly site | Where was it put together? | No |
| Site of the last substantial transformation | Where did it become this product? | Yes, under this test |

> [!question] Checkpoint 1  
> A trader in V buys finished lamps made in C, puts them in new boxes marked with the trader's name, and sells them onward. What is the likely origin?

> [!check]- Answer & Why  
> **C.** New boxes and a new seller change the paperwork and the commercial chain, but the lamp is the same lamp.

#### 2. Substantial transformation: did it become something new?

**Substantial transformation** means processing that turns inputs into a different article. US customs asks whether the result has a name, character or use distinct from the parts. [tariffwolf](https://tariffwolf.com/substantial-transformation-country-of-origin/)

In plain words:

- **Name:** would the trade now call it a different thing?
- **Character:** has its essential nature changed?
- **Use:** can it now do a different job?

These are clues weighed together on the facts, not a checklist where one tick always wins. Simple assembly, packing and labeling generally do not change origin. Complex assembly sometimes does. [shippingsolutionssoftware](https://shippingsolutionssoftware.com/blog/importing-basics-country-of-origin)

For chips, the ruling in your prediction is not alone. In another, wafers (thin discs carrying many finished circuits) made in the US were cut and packaged in China, and the origin remained the United States. An older 1990 ruling, however, did treat turning wafers into packaged chips as a substantial transformation. Check the facts of your own product. [rulings.cbp.gov](https://rulings.cbp.gov/ruling/n336272)[manufacturingmag](https://www.manufacturingmag.com/article/sk-hynix-indiana-hbm-packaging-plant-2029-analysis)

**Worked example: does the move earn a new origin?**

The destination charges an extra 25% duty on goods originating in C, and nothing extra on V. Assume no other duty, and that duty is charged on the price paid. A plan keeps chip-making in C but moves packaging to V.

| Per chip | Today: package in C | Plan's claim | Likely result |
| --- | --- | --- | --- |
| Price paid | $10.00 | $10.40 | $10.40 |
| Freight | $0.20 | $0.30 | $0.30 |
| Extra duty | $2.50 | $0.00 | $2.60 |
| **Landed cost** | **$12.70** | **$10.70** | **$13.30** |

1. **Find where the key part was made.** The circuits are built in C.
2. **Ask what V does.** It packages and tests, which [Inference] is unlikely to create a new article here.
3. **Keep the duty.** 25% of $10.40 is $2.60.
4. **Compare with today.** The plan claims a $2.00 saving but likely loses $0.60 per chip.

At 500,000 chips a year, a promised $1,000,000 gain becomes a $300,000 loss, before the one-time cost of setting up the new packager.

> [!question] Faded example: your turn  
> Now the circuits are built in W and packaged in C. The price paid is $8. A manager adds the 25% C duty "because it ships from C." Complete the steps: (1) key part made in ___; (2) does C's work likely transform it? ___; (3) extra duty = ___.

> [!check]- Answer & Why  
> (1) **W.** (2) **Unlikely.** (3) **$0**, not $2.00.
>
> The same logic works in both directions. Packaging in a low-duty country may not remove a duty, and packaging in a high-duty country may not add one.

#### 3. Regional value content: earning a trade-agreement discount

First, one term. A **trade agreement** can give a lower duty rate to goods that meet its own origin rules. This is called a **preferential rate**.

Some of those rules ask how much of the product's value comes from inside the member countries. That share is the **regional value content (RVC)**. One common method is transaction value minus non-member materials, divided by transaction value, times 100: [lois-laws.justice.gc.ca](https://lois-laws.justice.gc.ca/eng/regulations/SOR-2020-155/page-4.html)

$$
\text{RVC}=\frac{\text{TV}-\text{VNM}}{\text{TV}}\times 100
$$

- **TV** is the transaction value, broadly the price of the good.
- **VNM** is the value of non-originating materials, meaning those that do not count as from the member countries.

There are other methods, and thresholds differ by agreement and product. Some rules also require particular processing steps.

**Worked example.** Invented Agreement G cuts duty from 8% to 0% if RVC is at least 40%. A device sells for $50. It uses a $16 screen and an $18 chip that are both non-originating.

1. **Add the outside materials.** $16 + $18 = $34.
2. **Compute.** (50 − 34) ÷ 50 = **32%**, so it fails.
3. **Find the ceiling.** Rearranged, maximum VNM = 50 × (1 − 0.40) = **$30**. At least $4 of outside content must go.
4. **Test a fix.** A qualifying member-made screen raises the price to $52. Now RVC = (52 − 18) ÷ 52 = **65.4%**.
5. **Compare landed cost, holding freight equal.** Before: $50 + 8\% = $54. After: $52 + $0 duty. The fix saves $2.

The new screen must itself count as originating under G. A member-country address on the invoice is not proof, which is why you map past tier 1.

> [!question] Faded example: your turn  
> TV is $80, non-originating materials are $50, and the threshold is 45%. Find the RVC, the maximum VNM, and how much outside content must be replaced.

> [!check]- Answer & Why  
> RVC = (80 − 50) ÷ 80 = **37.5%**, so it fails.
>
> Maximum VNM = 80 × 0.55 = **$44**, so at least **$6** must be replaced, assuming TV stays at $80. If the new part changes the price, recompute.

#### 4. The screen for an unseen plan

[Inference] Use this order to judge a plan:

```mermaid
flowchart TD
    A["1. Where is each key part made?"] --> B["2. What does each later country do?"]
    B --> C{"New article created?"}
    C -- "Clearly no" --> D["Origin likely stays with the earlier country"]
    C -- "Clearly yes" --> E["Origin likely moves"]
    C -- "Unclear" --> F["Do not bank the saving: get a customs ruling"]
    D --> G["3. Claiming an agreement rate? Test that agreement's rule separately"]
    E --> G
    F --> G
    G --> H["4. Recompute landed cost and TCO"]
```

I cannot verify how customs would rule on a product from a short plan. When unclear, calculate the total both ways, with and without the duty.

Real rates also need a fresh check, since US tariffs changed several times during 2026. [importcostcheck](https://importcostcheck.com/guides/us-tariff-updates/)

### Discriminative Contrast

**Twin 1: assembled versus transformed.** "We screw the finished parts together in V" describes assembly. "Processing in V creates an article with a new character and use" is the claim that has to be shown.

**Twin 2: general origin versus agreement qualification.** These are separate tests. A product can face one test for an agreement rate and another for a country-specific duty; one US example decided the origin of a Canadian-made pump for a special duty by substantial transformation. Passing an RVC test does not by itself remove every duty. [tariffwolf](https://tariffwolf.com/substantial-transformation-country-of-origin/)

For a real agreement such as USMCA (US, Mexico, Canada), check its current text. One tracker reported no legally effective change to its origin rules as of December 20, 2026. [icpainc](https://www.icpainc.org/usmca-joint-review-rules-of-origin/)

**Twin 3: risk transfer versus origin.** Under FCA at a port in V, risk passes when the goods are handed to the buyer's carrier there. If they are later damaged at sea, that point matters to the dispute. It does not make them V-origin.

**Three shortcuts that fail:**

| Shortcut | Why it fails | What to check |
| --- | --- | --- |
| "Lowest unit price wins." | Duty and other costs can reverse the ranking. | Total cost of ownership |
| "Two packagers remove the chokepoint." | Both may rely on one chip plant. | Tier-2 sources |
| "Bringing assembly home removes risk." | Imported parts can still face duty and disruption. | Where each key part is made |

### Exit Check (Retrieval & Discrimination)

> [!question] 1. The diverted shipment  
> Goods made in C are bought FCA at a port in C. Because a sea route closes, they transfer ships in V and arrive late. A colleague says, "Use V's duty rate, and since the risk was the seller's until V, the seller pays for sea damage." Correct both claims.

> [!check]- Answer & Why  
> **Origin stays C**, because changing ships does not transform goods.
>
> **Risk passed in C** when the goods were handed to the buyer's carrier, not in V. The buyer generally bears later transit risk and should look to cargo insurance or a claim against the carrier. Rerouting changes neither the named Incoterms point nor the origin.

> [!question] 2. The kit plan  
> A company will make all major bicycle parts in C and bolt them together in V. Its plan assumes V origin. What is your verdict, and what would you ask for?

> [!check]- Answer & Why  
> **Do not accept the V-origin assumption.** Simple bolting is unlikely to create a new article.
>
> Ask what parts are made where, exactly what V's process does, and for a customs ruling if the savings matter. Price the plan with the C duty included.

> [!question] 3. The agreement claim  
> Assembly moves to member country M. TV is $100, non-originating parts are $70, and the required RVC is 40%. Does it qualify? What is the most outside content allowed at this price?

> [!check]- Answer & Why  
> RVC = (100 − 70) ÷ 100 = **30%**, so it **does not qualify**.
>
> Maximum VNM = 100 × 0.60 = **$60**. Assembling in M is not enough, so at least $10 of outside content must be replaced, or the claim dropped.

> [!question] 4. The unseen plan  
> A firm now buys modules from one assembler in C. It proposes two assemblers, one in V and one at home. Both will use a chip from the same plant in C, and both only do simple assembly. The plan claims: "No C-related duty, and supply risk is halved." Evaluate it.

> [!check]- Answer & Why  
> **Duty claim: not supported.** The V module is likely to keep C origin if the C chip gives it its essential identity and assembly adds no transformation. The home-assembled module is not imported as a finished good, but the imported chip can still face the C duty on its own value.
>
> **Risk claim: not supported.** Two assemblers may protect against one assembly site stopping. The chip still has one source (supply share 100%, HHI 10,000), so a stoppage at that plant hits both.
>
> **Decision:** recompute total cost with the likely duties and setup costs. Then compare the cost of a second chip source or buffer stock with the loss it would avoid.

### Retention Anchors

- **Shipped from is not made in.**
- **Assembled in is not necessarily originating in.**
- **Substantial transformation:** new name, character or use, judged on the facts.
- **RVC:** (value − outside materials) ÷ value, for rules that use this method.
- **Two questions:** general origin and agreement qualification are tested separately.
- **Incoterms moves cost and risk, not birthplace.**
- **Unclear origin:** price it both ways before counting any saving.

## Reshoring Is Not a Risk Eraser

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

## Capstone: Audit a Global Sourcing Plan

## Capstone: Audit a Global Sourcing Plan

### Advance Organizer

A **sourcing plan** says who you will buy from, on what terms, how the goods will travel, and how you will cope when something breaks. You already have the separate tools. This unit uses them together on a plan you have never seen.

| Lens | Question it answers | Answer comes in |
| --- | --- | --- |
| Term risk | Who bears a loss, and where does that change? | A named point |
| Total cost of ownership (TCO), meaning every cost of getting and using a unit | What does a unit really cost? | Money per unit |
| Mode fit | Is sea, air, or another mode worth its price? | Money per kilogram, days |
| Chokepoints | What single thing could stop supply? | Shares, named nodes |
| Recovery gap | How long would we be without supply? | Days, money per event |

You will finish with three tools:

- **Integrated evaluation memo:** a short document with your recommendation, the five findings side by side, and what the call rests on.
- **Assumption register:** a table of every input you had to supply yourself, the value you used, and what happens if it is wrong.
- **Recommendation flip conditions:** the specific values or facts at which your recommendation would change.

> [!question] Entry Prediction  
> Harbor Pump Co. (a fictional firm) buys 20,000 electronic control boards a year. A proposal says: "Switch from Supplier A at $40 to Supplier B at $36 and save $80,000 a year. B's chip modules come from two vendors, so supply is protected."
>
> Which will the audit find? (1) Both claims hold. (2) Only the saving holds. (3) Only the protection holds. (4) Neither holds.

> [!check]- Answer & Why  
> **(4) Neither holds.** The $80,000 compares prices only, leaving out freight, stock, defects, and the cost of approving a new supplier. "Two vendors" counts only the names you can see. If both vendors buy from the same chip factory, one fire stops both. The worked example below shows each step.

### Concrete-to-Abstract Model

#### Four ways a reasonable-looking plan breaks

- **A sea lane fails.** In March 2021 the ship *Ever Given* blocked the Suez Canal for about six days. From late 2023, attacks in the Red Sea led many carriers to sail around southern Africa, adding roughly one to two weeks between Asia and Europe.
- **One chip plant fails.** A March 2021 fire at Renesas's Naka plant in Japan cut supply of chips that carmakers depended on. Restoring production took about three months.
- **A make-or-buy choice fails.** Boeing handed large sections of the 787 to outside partners, who subcontracted further. Integration problems and poor sight of the lower tiers contributed to a first delivery more than three years late.
- **A trade term misfits (illustrative).** A contract says FOB, a rule under which risk passes to the buyer when goods are on board the ship. The seller drops the goods at an inland warehouse, and a forklift crushes them before loading. The seller still bears the risk of goods it no longer physically controls, and the parties argue over when the damage happened.

Each story is invisible on a price list. Each one is caught by asking a different question.

#### The structure of an audit

```mermaid
flowchart TD
    P["Unseen plan"] --> T["1. Term risk"]
    P --> C["2. TCO"]
    P --> M["3. Mode fit"]
    P --> K["4. Chokepoints"]
    K --> R["5. Recovery gap"]
    T --> L{"Passes every must-pass limit?"}
    C --> L
    M --> L
    R --> L
    L -- "No" --> X["Fix the plan or reject it"]
    X --> P
    L -- "Yes" --> E["Compare cost plus expected disruption cost"]
    E --> Memo["Memo: call, assumption register, flip conditions"]
```

A **must-pass limit** is a line the firm will not cross, such as "no single event may cost more than $1,000,000."

#### The recovery arithmetic

**Time-to-survive (TTS)** is how long you can keep going on the stock you hold. **Time-to-recover (TTR)** is how long the broken source takes to resume.

$$
\text{gap days} = \text{TTR} - \text{TTS} \quad (\text{use } 0 \text{ if the result is negative})
$$

$$
\text{loss per event} = \text{gap days} \times \text{daily stoppage cost}
$$

$$
\text{expected loss per year} = \text{loss per event} \times \text{events per year}
$$

**The invariant:** the five lenses answer different questions, so keep their answers visible. Check the limits first, compare money among the plans that pass, and say what would reverse the call.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the plan as received

| Item | Supplier A (current) | Supplier B (proposed) |
| --- | --- | --- |
| Price per board | $40.00 | $36.00 |
| Freight and insurance per board | $1.00 | $1.80 |
| Import duty rate | 5% | 5% |
| Days in transit | 28 | 56 |
| Days of buffer stock | 45 | 90 |
| Defect rate | 0.5% | 2% |
| One-time approval cost | none | $120,000 |

B would sell on FOB terms and ship by sea in shared containers. Each board weighs 0.5 kg. A stoppage costs $11,000 a day in lost margin. Finance's limit is $1,000,000 per event.

#### Step 1: Term risk

Shared-container cargo is handed to a consolidator (a firm that packs several shippers' goods into one box) *before* it reaches the ship. FOB puts the risk handoff later, on board.

**Fix:** use **FCA at the named consolidator warehouse**. FCA passes risk when the goods are handed to the buyer's carrier. **Why:** the risk point now matches a handoff you can observe. The cost is that Harbor takes risk earlier, so its cargo insurance must start at that warehouse. A carrier's own liability is capped and is no substitute.

Remember that risk transfer, cost transfer, and title (ownership) are separate handoffs. FCA does not settle title; the contract must.

#### Step 2: TCO

The plan omits the **carrying cost rate**, the yearly cost of holding stock as a share of its value. Assume 25%. Money is tied up for transit days plus buffer days.

- A: $\$40 \times 0.25 \times 73/365 = \$2.00$
- B: $\$36 \times 0.25 \times 146/365 = \$3.60$

Assume each defect costs $100 to fix, and spread B's approval cost over three years (60,000 boards).

| Cost per board | A | B | B minus A |
| --- | --- | --- | --- |
| Price | $40.00 | $36.00 | −$4.00 |
| Freight and insurance | $1.00 | $1.80 | +$0.80 |
| Duty | $2.00 | $1.80 | −$0.20 |
| Carrying stock | $2.00 | $3.60 | +$1.60 |
| Defects | $0.50 | $2.00 | +$1.50 |
| Approval cost | $0.00 | $2.00 | +$2.00 |
| **TCO** | **$45.50** | **$47.20** | **+$1.70** |

**Why it matters:** the $80,000 "saving" is really an extra cost of $34,000 a year ($\$1.70 \times 20{,}000$) during the approval-cost period.

> **Misconception repair: "The lowest unit price means the lowest total cost."** B's lower price *causes* none of its other costs to fall except duty. Its distance, defects, and newness add $5.90, which is more than the $4.00 saved on price.

#### Step 3: Mode fit

Should B's boards fly? Assume air costs $4.00 more per kg than sea and cuts transit from 56 days to 8.

**Value density** is value per kilogram: $\$36 / 0.5 = \$72$ per kg. The **break-even value density** is where the carrying cost saved equals the extra freight:

$$
\frac{\$4.00}{0.25 \times 48/365} \approx \$122 \text{ per kg}
$$

At $72, sea wins. If faster delivery also cut 30 days of buffer, the break-even would fall to about $75 per kg. Sea would still win, but narrowly. This assumes the boards are dense enough that freight is billed on actual weight.

#### Step 4: Chokepoints

Trace past tier 1 (your direct supplier) to the suppliers behind it. A **fab** is a chip factory.

```mermaid
flowchart LR
    F["Fab F: 100% of chips"] --> M1["Module vendor M1: 50%"]
    F --> M2["Module vendor M2: 50%"]
    M1 --> B["Supplier B: 100% of boards"]
    M2 --> B
    B --> H["Harbor Pump"]
```

The Herfindahl–Hirschman Index (HHI) adds up each source's share squared. A value of 1 means a single source.

- Module level: $0.5^2 + 0.5^2 = 0.50$, which looks like two sources.
- Fab level: $1.0^2 = 1.00$, which is one source.

B's sea lane also crosses a narrow strait. Assume rerouting adds 14 days. B's 90-day buffer absorbs that, although the buffer is thinner until it is rebuilt.

> **Misconception repair: "Dual sourcing removes the chokepoint."** It protects against failures that hit M1 and M2 *independently*, such as one vendor's machine breaking. A fire at Fab F is a **common cause**: it starves both at once. Two suppliers in this diamond shape are really one.

#### Step 5: Recovery gap

The plan gives no fab data. Assume Fab F takes 150 days to recover and such an outage happens once in 20 years. A has not disclosed its fab, so assume it also uses F. That is the choice least favorable to staying with A.

|  | TTS | Gap | Loss per event | Expected loss per board per year of supply | TCO plus expected loss |
| --- | --- | --- | --- | --- | --- |
| B | 90 days | 60 days | $660,000 | $1.65 | $48.85 |
| A as is | 45 days | 105 days | **$1,155,000** | $2.89 | $48.39 |
| A with 60-day buffer | 60 days | 90 days | $990,000 | $2.48 | $48.39 |

The 15 extra days add $0.41 of carrying cost per board, which is included in the last row.

Look at the last two rows. **Their totals are the same, yet one breaks the $1,000,000 limit and the other does not.**

> **Misconception repair: "One composite score can settle the choice."** Even a total in money, the most meaningful single number available, hides the breach because it averages a rare large loss over many years. A points score is weaker still: its weights are chosen by someone, and a high price score can offset a failed survival limit. Show the limit as its own pass or fail line.

#### Step 6: Write the memo

**Recommendation:** Stay with A and raise its buffer from 45 to 60 days. Do not switch to B as proposed.

**Findings**

- **Term:** B's FOB misfits shared containers. Use FCA if B is ever chosen. A's term still needs checking.
- **TCO:** A is $1.70 per board cheaper before disruption costs and extra buffer.
- **Mode:** sea.
- **Chokepoint:** B has one hidden fab. A's fab is undisclosed.
- **Recovery:** A fails the limit today and passes, narrowly, with 60 days.

**Assumption register**

| Assumption | Value used | Why | If wrong |
| --- | --- | --- | --- |
| Carrying cost rate | 25% a year | Working estimate | A higher rate penalizes B's longer pipeline more |
| Defect cost and approval spread | $100; 3 years | Working estimates | Longer contract life helps B |
| Duty base | Goods price, without international freight | Simplification; rules differ by country | Recalculate duty |
| A's fab | Same as B's | Worst case for this call | A different, equally safe fab removes the need for extra buffer |
| Fab recovery and frequency | 150 days; 1 in 20 years | No data; chosen as a severe case | See flip conditions |

**Flip conditions** (changing one input at a time)

- B wins if its price falls below about **$35.60**, only $0.40 less than quoted.
- B wins if its defect rate is shown to be below about **1.5%**.
- If fab recovery exceeds about **151 days**, A's 60-day buffer no longer passes the limit, so it must grow.
- If outages are more frequent than 1 in 20 years, more buffer at A pays for itself. This changes the buffer size, **not** the supplier: A with 90 days has the same gap as B at a lower TCO ($46.73 against $47.20).

> **Misconception repair: "A risk with no data can be left out."** Leaving it out sets its value to zero, which is itself an assumption, and usually the least believable one. Put a stated value in the register and find how far it can move before your call changes.

#### Faded example: a reshoring proposal

**Reshoring** means moving supply back to your home country. A firm buys 50,000 sensors a year. A proposal says a domestic plant will "eliminate our supply risk." That plant would still buy its sensor chip from the same single fab the offshore supplier uses.

| Cost per sensor | Offshore | Domestic |
| --- | --- | --- |
| Price | $16.00 | $22.00 |
| Freight | $1.20 | $0.30 |
| Duty (10% offshore) | $1.60 | $0.00 |
| Carrying at 25% | $1.60 (146 days) | ? (36.5 days) |
| Defects | $0.20 | $0.60 |
| Approval and ramp-up | $0.00 | $1.00 |
| **TCO** | **$20.60** | **?** |

A stoppage costs $20,000 a day.

| Event | TTR | Frequency | Offshore buffer: 90 days | Domestic buffer: 30 days |
| --- | --- | --- | --- | --- |
| Chip fab outage | 120 days | 1 in 20 years | 30-day gap | ? |
| Long port shutdown | 105 days | 1 in 10 years | 15-day gap | No gap |

> [!question] Faded Step
>
> 1. Find the domestic carrying cost and TCO.
> 2. Find the domestic chip gap, its loss per event, and each option's total expected loss per year.
> 3. **Flip condition:** at what offshore duty rate would the two TCOs be equal?
> 4. Write your call in one sentence.

> [!check]- Answer & Why
>
> 1. Carrying: $\$22 \times 0.25 \times 36.5/365 = \$0.55$. TCO: **$24.45**, which is $3.85 more per sensor, or $192,500 a year.
> 2. Gap: $120 - 30 = 90$ days, so **$1,800,000** per event. Domestic expected loss: $\$1{,}800{,}000/20 = \$90{,}000$ a year. Offshore: chip $\$600{,}000/20 = \$30{,}000$ plus port $\$300{,}000/10 = \$30{,}000$, for **$60,000**.
> 3. Offshore TCO without duty is $19.00. Solve $19.00 + 16t = 24.45$, giving $t \approx$ **34%**. This compares TCO only; including expected loss raises it to about 38%.
> 4. **Do not reshore as proposed:** it costs more and raises expected disruption loss.
>
> **Why:** reshoring removes the port risk but inherits the fab dependency, and the smaller buffer leaves less time to survive it. The new domestic site is also a single plant with a ramp-up to get through. An audit should also list plant fire for *both* options. It is not quantified here; if both plants have the same fire risk, the smaller domestic buffer would make reshoring look worse.

> **Misconception repair: "Reshoring automatically lowers risk."** Distance is only one source of risk. Moving the last factory does not move the chip fab behind it.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A colleague writes: "I averaged five lens scores. Plan X got 7.4 and Plan Y got 6.9, so choose X. We had no flood data, so I skipped flood." Explain what can go wrong and what you would send instead.

> [!check]- Answer & Why  
> Averaging lets strength in one lens cancel failure in another, so X could breach a must-pass limit and still score higher. The weights also decide the result without saying why. Skipping flood treats its frequency or loss as zero.
>
> Send a memo with each finding in its own unit, limits checked first, a stated flood assumption in the register, and the value of that assumption at which the call would flip.

> [!question] Audit a new plan  
> A brake maker buys 40,000 castings a year. It now buys offshore from O under **CIF** (the seller pays sea freight and buys insurance to the buyer's port). It holds 60 days of buffer.
>
> A proposal moves everything to nearby supplier N, which has "two plants for safety," both in one river valley. The firm would hold 15 days of buffer.
>
> - TCO per casting: O $12.00, N $12.60
> - A flood stops both N plants for 60 days, about once in 10 years
> - A port closure stops O's arrivals for 45 days
> - Stoppage cost: $8,000 a day
>
> (a) A container from O falls overboard mid-ocean. Who bears the loss?  
> (b) Give your recommendation, one assumption, and one computed flip condition.

> [!check]- Answer & Why  
> **(a) The buyer.** Under CIF, risk passed when the goods were on board at the origin port. The seller paying freight to the destination moves the *cost* point, not the *risk* point. The buyer claims on the insurance the seller bought, which need only be minimum cover, so check what it includes. If containers are handed over before loading, CIP (the any-mode counterpart) fits better.
>
> **(b) Stay with O.**
>
> - **TCO:** N adds $\$0.60 \times 40{,}000 = \$24{,}000$ a year.
> - **Chokepoint:** two plants in one valley share a flood, so they act as one source for this event.
> - **Recovery:** N's gap is $60 - 15 = 45$ days, a $360,000 loss per flood, or $36,000 expected per year. O's 60-day buffer covers the 45-day port closure.
> - **Assumption:** the proposal lists no other O risks, so none are priced. N's term and mode are also unstated and must be confirmed.
> - **Flip condition:** N's total disadvantage is $\$24{,}000 + \$36{,}000 = \$60{,}000$ a year. N would win if it avoided unlisted O risks with an expected loss above that amount.
>
> **Why:** "nearer" and "two plants" sound protective, but the added cost, shared flood, and smaller buffer all work against N.

### Retention Anchors

**Core primitives**

- Five lenses: term risk, TCO, mode fit, chokepoints, recovery gap.
- Integrated evaluation memo, assumption register, flip conditions.

**Causal edges**

- Handoff before the term's risk point → disputes and mismatched insurance.
- Lower price with longer lead time or more defects → TCO can rise.
- Shared sub-tier source → several visible suppliers fail together.
- TTR longer than TTS → stoppage → lost margin.
- Missing input left out → silently treated as zero.

**Boundary conditions**

- Dual sourcing helps against independent failures, not against a shared cause.
- Reshoring removes some route risks and can keep or add others.
- Expected loss does not show whether you survive the single bad event.
- A flip condition holds with the other inputs fixed. If one changes, recompute.
- A call is only as firm as the assumptions that could reverse it, so name them.

## Capstone: Command a Freight Disruption

## Capstone: Command a Freight Disruption

### Advance Organizer

**Goal.** Given a disruption that is still unfolding, you will work out who bears the loss, how large the supply gap could be, and how to move goods to close it. You will then change the plan as new facts arrive.

**What you bring** (one-line refreshers):

- **Insurance, carrier caps, general average:** carriers owe only limited amounts, and cargo owners may have to share the cost of saving a ship.
- **Shock response:** you can wait, reroute, or air-bridge (fly enough goods to last until the slower shipment lands).
- **The first 72 hours:** find out what is hit, how long your stock lasts, and who must act.
- **Sourcing audit:** judge a plan by total cost and weak points, not unit price.

**When this procedure applies:** goods you depend on are delayed, damaged, or cut off, and you must act before all the facts are in.

**Two new tools**

1. **Fact log.** Sort every statement into *known* (confirmed by a named source), *unknown* (a question that matters), or *assumed* (a working guess you will test).
2. **Staged decision with revisit triggers.** Commit now only to what cannot wait. For each later choice, write down what you will watch, the level that changes your plan, the deadline, and the action.

```mermaid
flowchart TD
    A["Disruption news"] --> B["1. Log: known, unknown, assumed"]
    B --> C["2. Place the loss: trade term and named place"]
    C --> D["3. Size the gap: cover vs late arrival"]
    D --> E["4. Choose: wait, reroute, air-bridge, split"]
    E --> F["5. Commit what cannot wait and set triggers"]
    F --> G{"New fact or deadline?"}
    G -- "No" --> H["Keep watching"]
    H --> G
    G -- "Yes" --> B
```

> [!question] Entry Prediction  
> A ship carrying your computer chips catches fire. You have 24 days of stock, the ship was due in 10 days, and the cargo is insured. A colleague says: "The shipping line and the insurer will cover us. Let's wait a week and then decide." What is wrong with this?

> [!check]- Answer & Why  
> There are two errors.
>
> - **Money is not parts.** The carrier's liability is limited and has defences. Standard cargo insurance excludes losses caused by delay. A stopped production line is usually your own loss.
> - **Waiting has a deadline.** Some responses take weeks to deliver. If you wait without knowing the last day each one can still work, options expire unnoticed. Waiting is sound only when you know what you are waiting for and by when.

---

### Conceptual Why + Worked Example

#### The situation

You make motor controllers. Each uses one **power module**, a packaged set of semiconductor switches.

| Fact | Value |
| --- | --- |
| Shipment at sea | 4,000 modules at $50 each, packed 20 per carton |
| Trade term | FCA Penang carrier terminal, Incoterms 2020 |
| Stock on hand | 2,400 modules |
| Use | 100 per day, every day |
| Lost margin if the line stops | $120 per controller |
| Supplier's finished stock | 1,000 modules, can fly now (5 days door to door) |
| New production | 14 days to make, then 5 days by air or 32 by sea |

**Day 0:** the carrier reports an engine-room fire. Your shipment was due on Day 10.

#### Step 1: Start the fact log

*Why first:* early reports mix facts with guesses. If a guess gets treated as a fact, nobody goes back to check it.

| Item | Status | Who can settle it |
| --- | --- | --- |
| Fire on board; our container is on that ship | Known | Carrier notice, bill of lading |
| Condition of our container | **Unknown** | Carrier, salvage crew |
| New arrival date | **Unknown** | Carrier, freight forwarder |
| Cargo arrives between Day 30 and Day 45 if sound | **Assumed** | Test at the next carrier report |
| Supplier's 1,000 modules are really available | Assumed until confirmed in writing | Supplier, today |

#### Step 2: Place the loss

*Why:* the trade term tells you whose goods were at risk. Paying an invoice, holding title, and bearing risk are separate questions.

Under **FCA**, risk passed to you when the seller handed the goods to your carrier in Penang. Damage at sea is your risk, and you still owe the seller under your payment terms.

| Possible cost | Who is likely to absorb it | Why |
| --- | --- | --- |
| Damaged modules | You, then your cargo insurer | Covered subject to policy wording |
| General average share | You, then your cargo insurer | Cargo helps pay for saving the voyage |
| Claim against the carrier | Possibly recovers nothing | Common sea-carriage rules excuse fire unless the carrier itself was at fault |
| Air freight to avoid stoppage | Largely you | It is a response to delay |
| Lost margin | You | Cargo insurance excludes delay; any business-interruption cover is a separate policy with its own conditions |

If **general average** is declared, your cargo will not be released until you give security, usually a guarantee from your insurer. A sound container can therefore still be stuck.

#### Step 3: Size the gap

Let $C$ be the last day your supply covers and $A$ the day replacement goods arrive (usable the next morning). The gap in days is

$$
G = A - C \quad (\text{zero if negative})
$$

Stock covers $C = 2{,}400 / 100 = 24$ days.

- **Best case**, $A = 30$: gap of 6 days, or 600 modules.
- **Late case**, $A = 45$: gap of 21 days, or 2,100 modules.
- **Container lost:** the gap stays open until replacements are made and shipped.

One stopped day costs $100 \times \$120 = \$12{,}000$.

#### Step 4: Choose the first move

Fly the supplier's 1,000 modules now.

Air freight bills the greater of actual and volumetric weight. Each carton weighs 22 kg and fills 0.15 m³. At 167 kg per m³, its volumetric weight is about 25 kg, so you pay for 25 kg.

$$
50 \text{ cartons} \times 25 \text{ kg} \times \$8 = \$10{,}000
$$

*Why commit immediately:* even the best case is 600 modules short, so the move is needed whenever the original arrives. It protects at least 6 days, worth $72,000. It also moves $C$ from 24 to **34**.

#### Step 5: Set the triggers

The **last safe order date** for a response with lead time $L$ is

$$
D_{\text{latest}} = C - L
$$

For new production flown in, $L = 14 + 5 = 19$, so $D_{\text{latest}} = 34 - 19 = \textbf{Day 15}$. Sea takes $14 + 32 = 46$ days and cannot arrive before cover ends.

| Watch | Trigger | Deadline | Action |
| --- | --- | --- | --- |
| Container condition | Damaged or unreachable | Day 7 report | Reorder all 4,000; fly enough to bridge until sea stock lands |
| Arrival estimate | Later than Day 34 | Day 15 at latest | Order the late-case gap by air |
| No usable report | Still unknown on Day 10 | Day 10 | Treat as lost and order |
| Release security | Not accepted | Day 20 | Escalate to insurer and forwarder |

Every "unknown" now has a default action, so silence cannot freeze the plan.

#### Step 6: Revisit when facts arrive

**Day 7:** the container is reported undamaged. General average is declared. Estimated usable arrival is Day 38 to 45.

Update the log: condition moves from unknown to **known (reported)**. Arrival is still **assumed**. Send the insurer's guarantee now.

The late-case gap is $45 - 34 = 11$ days, or 1,100 modules. Place that order today. It arrives about Day 26.

$$
55 \text{ cartons} \times 25 \text{ kg} \times \$8 = \$11{,}000
$$

*Why plan for Day 45:* if the ship arrives on Day 38, you hold 700 extra modules ($35,000). Carrying them for 30 days at 25\% a year costs about $720. One unplanned stopped day costs $12,000.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 230" width="100%" role="img" aria-label="Cover timeline (svg_diagram): stock covers to day 24, first air bridge to day 34, second air order to day 45, original ship expected day 38 to 45" font-family="sans-serif" font-size="12">  
<title>Cover timeline (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="230" fill="`#ffffff`" />  
<text x="10" y="18" fill="`#111111`" font-weight="bold">Cover timeline (svg_diagram)</text>  
<text x="60" y="52" fill="`#111111`">Parts that keep the line running</text>  
<rect x="60" y="60" width="336" height="32" fill="`#bcd4ea`" stroke="`#333333`" />  
<rect x="396" y="60" width="140" height="32" fill="`#f6d59a`" stroke="`#333333`" />  
<rect x="536" y="60" width="154" height="32" fill="`#cfe5c2`" stroke="`#333333`" />  
<text x="228" y="81" text-anchor="middle" fill="`#111111`">Stock on hand (to Day 24)</text>  
<text x="466" y="81" text-anchor="middle" fill="`#111111`">Air 1 (to Day 34)</text>  
<text x="613" y="81" text-anchor="middle" fill="`#111111`">Air 2 (to Day 45)</text>  
<text x="584" y="131" text-anchor="end" fill="`#111111`">Original ship, Day 38 to 45</text>  
<rect x="592" y="116" width="98" height="22" fill="`#e6e6e6`" stroke="`#333333`" stroke-dasharray="4 3" />  
<line x1="60" y1="170" x2="690" y2="170" stroke="`#333333`" stroke-width="2" />  
<line x1="158" y1="100" x2="158" y2="170" stroke="`#333333`" stroke-dasharray="3 3" />  
<line x1="270" y1="100" x2="270" y2="170" stroke="`#b00020`" stroke-width="2" stroke-dasharray="3 3" />  
<text x="158" y="190" text-anchor="middle" fill="`#111111`">Day 7: report</text>  
<text x="270" y="190" text-anchor="middle" fill="`#b00020`">Day 15: last order</text>  
<text x="60" y="190" text-anchor="middle" fill="`#111111`">Day 0</text>  
<text x="536" y="190" text-anchor="middle" fill="`#111111`">Day 34</text>  
<text x="690" y="190" text-anchor="middle" fill="`#111111`">Day 45</text>  
</svg>

#### Why staging beats a single decision

Suppose the original becomes usable after Day 41.

| Approach | Stopped days | Lost margin plus air freight |
| --- | --- | --- |
| Wait for the ship | 17 | $204,000 |
| Fly 1,000 on Day 0, never revisit | 7 | $94,000 |
| Staged plan with triggers | 0 | $21,000 |

The second row made a good first move and still lost, because one decision cannot absorb later facts.

The staged plan still leaves you $21,000 of air freight that you should not expect anyone to repay. Insurance may meet the general average share, but **it does not make the business whole**.

This also extends the Suez lesson: the length of the ship's trouble is not the length of yours. Your gap depends on your cover, release, and replacement times.

---

### Faded Example

> [!question] Complete the missing steps  
> **Case.** You buy 3,000 control boards at $40 each, **CIF Hamburg**, shipped from Shanghai. The seller bought only the minimum cover the term requires. A storm washes your container overboard.
>
> You hold 900 boards, use 60 per day, and lose $5,400 per stopped day. The seller has no finished stock. New boards take 10 days to make, then 6 days by air or 35 by sea. Air costs $4 more per board than sea. You learn all this and order on Day 0.
>
> **Step 1, log (done).** Known: container lost. Assumed: the 10-day production time holds. Unknown: air space available.
>
> **Step 2, place the loss (yours).** Who bore the risk? Does the insurance pay? Must you still pay the seller?
>
> **Step 3, size the gap (started).** Cover is $900/60 = 15$ days. Air replacement arrives on Day ___, leaving a gap of ___ day(s).
>
> **Step 4, split the order (yours).** Sea goods arrive on Day 45. How many boards must fly to cover the wait, and how many can sail?
>
> **Step 5, trigger (yours).** If the sea shipment may be late, what is the last day to order more boards by air?

> [!check]- Answer & Why  
> **Step 2.** You bore the risk from the moment the boards were on board in Shanghai. The seller paying freight to Hamburg did not move that point. CIF requires only limited cover by default (Institute Cargo Clauses C), which **does not include washing overboard**. Unless the contract bought wider cover, expect no payment from that policy. The carrier may also have a sea-peril defence. You still owe the seller for the goods.
>
> **Step 3.** Air arrives Day 16, so the gap is $16 - 15 = 1$ day. No order placed today can prevent it with these options. Look for stock elsewhere.
>
> **Step 4.** Flown boards are usable from Day 17 and must last through Day 45. That is 29 days, or $29 \times 60 = 1{,}740$ boards by air and **1,260 by sea**. The air premium is $1{,}740 \times \$4 = \$6{,}960$. Sending everything by sea would stop the line for 30 days ($162,000). Flying everything would add $5,040 and avoid no extra stopped days.
>
> **Step 5.** Current supply ends on Day 45 and more air stock takes 16 days, so $D_{\text{latest}} = 45 - 16 = $ **Day 29**. Trigger: "If on Day 29 the sea arrival estimate is later than Day 45, order the extra days by air."
>
> **Lesson.** "The seller paid freight and insurance" says nothing about *which point* risk passed or *which events* are covered.

---

### Boundary Conditions & Failure Modes

**The procedure gives wrong answers when its inputs are wrong.**

| Failure | What happens | Repair |
| --- | --- | --- |
| Reading the term without its named place | Risk is assigned to the wrong party | Read the rule, place, version, and contract together |
| Treating an estimate as known | The trigger never fires | Keep it under "assumed" with a test date |
| Using only the average arrival | The line stops in the late case | Size for a credible late case |
| Assuming air space and rates hold | Many firms bridge at once; quotes rise or expire | Confirm capacity, and keep a fallback |
| Stoppage cost is small | Air costs more than the delay | Compare, then wait |

**Three tempting shortcuts after a disruption**

- **"We have two suppliers, so we're safe."** Both may buy from one tier-2 chip plant. A single fire, such as the one at a Renesas chip factory in Japan in 2021, can affect many customers downstream. Trace shared sub-tiers before counting a backup.
- **"The cheapest supplier is still cheapest."** Unit price omits expediting, carrying cost, and stopped days. Compare total cost of ownership.
- **"Bring it home and the risk goes away."** A domestic plant may still need the same imported input. It can also add local concentration and ramp-up fragility.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> You buy sensor chips from Kaohsiung on **DAP your Lyon warehouse**. The ship carrying them runs aground on Day 0, and general average is declared.
>
> - Stock: 1,400 chips. Use: 70 per day. Stoppage cost: $14,000 per day.
> - Original shipment: usable arrival estimated between Day 35 and Day 50.
> - A distributor can deliver 700 chips on Day 3 at $9 extra each.
> - The supplier can make more in 12 days and fly them in 4.
>
> Produce: (a) a three-line fact log, (b) who bears the risk to the shipped goods, (c) the late-case gap with and without the distributor chips, (d) your Day 0 commitments, (e) the last safe order date and two revisit triggers.

> [!check]- Answer & Why  
> **(a)** Known: ship aground, general average declared. Unknown: condition of the chips and whether the seller will replace them. Assumed: usable arrival between Day 35 and Day 50.
>
> **(b)** The **seller** bears the risk until the goods reach Lyon ready for unloading. Raise replacement and general average with the seller at once. Compensation for lateness depends on the sales contract, not the Incoterms rule. Your production gap still needs action while that is discussed.
>
> **(c)** Without the distributor: $50 - 20 = 30$ days. With it: cover becomes 30 days, so the gap is $50 - 30 = 20$ days, or 1,400 chips.
>
> **(d)** Buy the 700 distributor chips for a $6,300 premium. Even with an early arrival, they prevent 10 stopped days ($140,000). The early case remains 5 days short, so also order at least **350** new chips now. Confirm who pays.
>
> **(e)** $D_{\text{latest}} = 30 - 16 = $ **Day 14**. Example triggers:
>
> - "If by Day 14 the estimate is later than Day 35, order enough to cover through that estimate." For Day 50, that is up to 1,050 chips beyond the first 350.
> - "If by Day 7 the chips are reported damaged, or their condition is still unknown, treat them as lost and require or order full replacement."
>
> If lost, replacement must cover demand until it arrives. The Day 50 estimate no longer applies.

> [!question] Transfer: a disruption with no damaged cargo  
> Your two module suppliers both buy a circuit base material from one plant, which has just burned.
>
> - Your module stock lasts 30 days.
> - The plant estimates 10 to 20 weeks to restart.
> - Qualifying another material maker takes 16 weeks.
> - After material is available, making and flying modules takes 19 days.
>
> A director says: "We have two suppliers. If they fail, we should reshore module assembly." What do you do?

> [!check]- Answer & Why  
> **Place the loss.** No goods of yours were damaged in transit. Your trade term does not assign this upstream factory loss, and neither your carrier nor your cargo insurance should be counted on. Check supply contracts and any separate business-interruption policy.
>
> **Size the gap.** Earliest: $10 \times 7 + 19 = 89$ days, a 59-day gap. Late case: use whichever source is ready first, 16 weeks or 20 weeks. That gives $16 \times 7 + 19 = 131$ days, a **101-day gap**. This assumes qualification succeeds on time. If it fails, it is $20 \times 7 + 19 = 159$ days, a 129-day gap.
>
> **Log.** Unknown: stock held by each supplier or distributor, which could extend your cover. Assumed: restart and qualification dates.
>
> **Act now.** Start qualification, since delaying it pushes recovery back. Secure existing stock, allocate scarce modules to the most important orders, and check for design substitutes. Faster freight can shorten only the transport part, not the wait for material.
>
> **Triggers.** For example: "At each weekly report, if restart moves past Day 112, commit fully to the alternative" and "If suppliers' confirmed stock changes, recompute the gap and reallocate."
>
> **The director's claim.** The two suppliers fail together because of a shared tier-2 source. A new assembly plant at home would need the same material, so it does not close this gap.

---

### Retention Anchors

**Decision triggers**

- News of a disruption → open the fact log.
- "Who pays?" → rule, named place, contract, then policy wording.
- "Can we wait?" → compute $C - L$ for each response.
- A move needed in every plausible case → make it now.
- A new fact or a deadline → run the loop again.

**Invariants**

- Gap = arrival day minus cover.
- Paying freight is not the same as bearing risk.
- Compensation money does not replace a missing part.
- Every unknown needs a date and a default action.

**Error traps**

- Deciding once and never revisiting.
- Expecting the carrier or insurer to restore lost margin.
- Counting two suppliers that share one source as independent.
- Calling a cheap or domestic option safe without tracing what it depends on.

## Capstone: Judge a Reshoring Proposal

## Capstone: Judge a Reshoring Proposal

### Advance Organizer

This is the last unit. You will be handed a plan you have not seen and asked to **accept, reject, or restructure** it on your own.

You already have the tools:

- **Location cost:** total cost of ownership (TCO) is every cost of getting usable goods from a source, and the break-even tariff is the import tax rate at which two locations cost the same.
- **Rules of origin:** where goods are "from" for trade purposes depends on a legal test, not only on where the last step happened.
- **Reshoring** (bringing production home) moves some risks and can create new ones.
- **Sourcing audit:** trace costs, suppliers, and weak points before judging a plan.

The problem now is that a proposal can be right about one of these and wrong about the others.

#### Four incidents, four questions

| Incident | What happened | Question to ask any proposal |
| --- | --- | --- |
| **Sea route:** Suez Canal, March 2021 | The ship *Ever Given* blocked the canal for about six days. Cargo from many unrelated sellers stalled together. | Which routes do the goods *and their parts* share? |
| **Chips:** Renesas factory fire, March 2021 | A fire at one chip plant in Japan cut supply to carmakers for months. | What sits two or three supplier tiers back? |
| **Make-or-buy:** Boeing 787 | Large sections were handed to outside partners. Integration problems contributed to first delivery slipping more than three years. | Can the new arrangement actually perform during the changeover? |
| **Delivery terms** (invented case) | A buyer's container arrives water-damaged. The term was FCA (risk passes when the seller hands goods to the buyer's carrier). Finance wants the seller to pay. | Who bears each risk today, and would the move change that? |

In the last case, the damage at sea is normally the buyer's risk, pursued through its cargo insurance or against the carrier, whose liability is limited. A claim against the seller would need a separate fault, such as inadequate packing.

> [!question] Entry Prediction  
> Tidewell Marine buys 100,000 pump controllers a year from an assembler in Country A. Its board receives this proposal:
>
> *"A home assembly line can supply each controller for $48. Today we pay $40, plus $10 duty, plus $3 freight, or $53. Move everything home, save $500,000 a year, and end our supply risk."*
>
> Each controller uses a circuit board from Country A carrying a chip from a single factory. Before reading on, predict: (1) will the saving grow, shrink, or reverse once all costs are counted, and (2) which risk will survive the move?

> [!check]- Answer & Why  
> The saving reverses. The home line still imports boards and pays duty on them, and moving has one-time costs. The single chip factory survives the move, because changing who assembles the controller does not change who makes the chip inside it.

### Concrete-to-Abstract Model

#### See the network before judging the move

```mermaid
flowchart LR
    F["Chip factory F<br/>only source"] --> B["Board maker<br/>Country A"]
    B -->|"today"| AS["Assembler<br/>Country A"]
    AS -->|"finished goods by sea<br/>through a chokepoint"| T["Tidewell warehouse<br/>home"]
    B -.->|"proposal: boards by sea<br/>through same chokepoint"| H["New assembly line<br/>home"]
    H -.-> T
    T --> C["Customers"]
```

Solid arrows show today's path and dashed arrows show the proposed one. The chip factory and board maker appear in both.

**Invariant:** moving one step of a supply chain changes only the costs and risks tied to that step and the links touching it. Upstream dependencies come along unless the plan changes them too.

#### The ledger of risks

A **ledger of risks removed, retained, and added** is a three-way sorting of what a proposal does:

- **Removed:** the exposure no longer exists after the change.
- **Retained:** it still exists, even if it is smaller or now sits in a different place.
- **Added:** the change itself creates it.

It works because "less risk" is a net claim. You cannot check it by listing only what goes away.

#### More than two choices

A **phased relocation** moves in stages, with a test that must be passed before the next stage. A **partial relocation** moves only some volume or some production steps, and may stop there. A plan can be both. Staying and strengthening the current chain is also an option.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Tidewell

All figures are invented for teaching, including the tariff. Carrying cost is 25% a year, applied to the purchase price only to keep the arithmetic simple. Lost margin from a stoppage is $10,000 a day.

**Step 1: Test the cost claim.** Compare the same cost lines on both sides.

| Per controller | Stay | Full reshore |
| --- | --- | --- |
| Purchase price | $40.00 | $48.00 |
| Import duty at 25% | $10.00 (on $40) | $6.00 (on a $24 board) |
| Freight and insurance | $3.00 | $1.00 |
| Carrying cost | $2.00 (73 days) | $1.20 (36.5 days) |
| Cost of poor quality | $1.50 | $1.00 |
| One-time move cost | none | $2.60 |
| **TCO** | **$56.50** | **$59.80** |

The one-time cost is $900,000 for tooling, training, and qualification plus $400,000 of first-year ramp-up losses. Spread over five years, or 500,000 units, that is $2.60 each.

Reshoring costs $3.30 more per unit, or **$330,000 a year**, instead of saving $500,000.

*Why solve for the tariff?* The board may expect the rate to change. Let $t$ be the tariff rate:

$$
\underbrace{46.50+40t}_{\text{Stay}}=\underbrace{53.80+24t}_{\text{Reshore}}\quad\Rightarrow\quad t\approx 45.6\%
$$

The tariff raises the home option's cost too, through the imported board. Leave out that $6 line and you would get a break-even of about 18%, wrongly concluding that 25% already justifies the move.

**Step 2: Test the origin assumption.** The full proposal adds: *"Home assembly also gets us duty-free entry to partner market P."* Suppose P's agreement requires 60% **regional value content**, meaning the share of the product's value that comes from inside the qualifying region. Under this agreement's simplified formula:

$$
\frac{48-24}{48}=50\%
$$

This fails. Strike the benefit. *Why:* "assembled at home" describes an activity, while origin is decided by the rule in the relevant agreement. Other agreements may use other tests, such as whether the product was substantially transformed.

**Step 3: Test the upstream map.** Tidewell has 30 days of cover against a chip stoppage (**time-to-survive**). Restoring supply takes 120 days (**time-to-recover**). The exposure gap is 90 days.

$$
90\times\$10{,}000=\$900{,}000 \text{ per event}
$$

At one event in 20 years, expected loss is $45,000 a year. It is the same before and after reshoring. *Why use both figures:* $45,000 helps compare spending, while $900,000 shows what the firm must be able to survive when the event occurs.

**Step 4: Test the ramp-up exposure.** Suppose the new line starts 60 days late and Tidewell holds 30 days of finished controllers.

- The 30-day gap would lose $300,000.
- An **air bridge** (temporarily flying goods in) from the old assembler needs about 274 units a day for 30 days. At $6 extra per unit, that costs about $49,000.

Flying is far cheaper than stopping, **but only if the old assembler can still build and air space is available**. *Why this matters:* ending the old contract on day one destroys the fallback just when the new line is least proven.

#### Step 5: Write the ledger

| Exposure | Effect of full reshoring | Entry |
| --- | --- | --- |
| Duty on imported finished controllers | Gone | **Removed** |
| Sea delay or damage to finished controllers | No ocean leg | **Removed** |
| Duty and sea delay on boards | Smaller value, same route | **Retained** |
| Single chip factory | Unchanged | **Retained** |
| Single assembly site can fail | Moves from A to home | **Retained** |
| Low yield, missing skills, immature local suppliers | New during ramp-up | **Added** |
| New line beside the warehouse (assumed) | One flood could hit both | **Added** |

#### Step 6: Restructure

The first action targets the retained chip risk. Tidewell buys 90 more days of chips, owns them, and releases them to the board maker when needed. This assumes the chips store well and the board maker keeps operating.

- Stock: $274\times90=24{,}660$ chips at $4 each, or $98,640.
- Annual resilience premium at 25%: $24,660.
- Expected loss avoided: $45,000 a year.

The buffer raises time-to-survive to 120 days and closes the modeled gap. It breaks even if the stoppage occurs about once in 36 years or more often.

```mermaid
flowchart TD
    S0["Now: stay with assembler A<br/>add 90 days of chips"] --> Q{"Tariff near 46%<br/>and expected to last?"}
    Q -->|"No"| R["Hold and review<br/>every six months"]
    R --> Q
    Q -->|"Yes"| P["Pilot: 30% of volume at home<br/>keep A for 70%"]
    P --> G{"Quality, cost and on-time<br/>targets met for 6 months?"}
    G -->|"Yes"| E["Recalculate, then decide<br/>on further transfer"]
    G -->|"No"| K["Pause: fix or withdraw<br/>A remains the fallback"]
```

**A pilot is not free.** Assume its one-time cost is $600,000 over five years, the home per-unit costs still apply, and A keeps its price at lower volume. The last two are uncertain and must be checked.

| At a 25% tariff | Extra cost per year versus Stay |
| --- | --- |
| Full reshore | $330,000 |
| 30% pilot | $141,000 |

The pilot commits less money but has a higher break-even tariff (about 54%), because its fixed cost is spread over fewer units. Starting it near 46% means paying roughly $40,000 a year to learn before committing fully. That is why it waits for a trigger. Once spent, pilot money is sunk and should not by itself justify expansion.

**Verdict: restructure.** Do not approve the full move. Fund the chip buffer and adopt the staged plan. Revisit if the tariff, chip supply, or assembler A's price or capacity changes materially.

#### Your turn: the two-supplier counterproposal

A director says: *"Keep assembly in A, but split board purchases 60/40 between two board makers. Then we cannot be cut off."* Both boards use the chip from factory F. With this plan, time-to-survive for a chip stoppage is 40 days.

The **Herfindahl-Hirschman Index (HHI)** adds the squares of supply shares. Its reciprocal, $1/\text{HHI}$, is the effective number of sources.

> [!question] Complete the steps
>
> 1. Board tier (done for you): $0.6^2+0.4^2=0.52$, or about 1.9 effective sources.
> 2. Calculate the HHI and effective sources at the chip tier.
> 3. With 120 days to recover, $10,000 lost per day, and one event in 20 years, find the gap, event loss, and annual expected loss.
> 4. Enter the second board maker in the ledger: what does it help with, and what does it leave?

> [!check]- Answer & Why  
> 2. HHI is $1^2=1$, so there is **one** effective chip source.  
> 3. The gap is $120-40=80$ days, the event loss is $800,000, and expected loss is $40,000 a year.  
> 4. It can reduce exposure to a failure at one board maker, if the other has enough capacity. The chip stoppage is **retained**. The improvement from $45,000 to $40,000 comes from the extra 10 days of cover, not from having two board makers. The two suppliers form a diamond: separate at tier 1, joined further upstream.

#### Repair the tempting shortcuts

**"The lowest unit price gives the lowest TCO."** A third assembler quotes $37. Add $9.25 duty, $3 freight, $3.70 carrying cost for longer waits, and $4.50 quality cost. TCO is $57.45. It is $3 cheaper on price and $0.95 dearer in total than staying.

**"Once the cost gap closes, the proposal is sound."** At a 50% tariff, full reshoring is cheaper in our model. It still has the same chip gap and still faces ramp-up failure. Cost is one test, not approval.

**"Reshoring automatically lowers risk."** Read the ledger. Reshoring removes some exposures, retains others, and adds new ones. The net result must be shown.

**"A second supplier removes the chokepoint."** It does not when both depend on the same upstream source. Their failures then have a common cause.

**"We must either reshore everything or change nothing."** Tidewell's better answer changes its buffer now and reserves a partial, phased move for stated conditions.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can final assembly move home while the chip exposure stays the same? Name two changes that could reduce that exposure.

> [!check]- Answer & Why  
> The move replaces the assembler, but the controller still needs the same chip from factory F. Both time-to-recover and chip cover can remain unchanged. You could hold more chips (longer survival), qualify a truly independent second chip source (faster or partial recovery), or redesign the board to accept substitutes. Check that any "second source" does not depend on F further upstream.

> [!question] 2. Judge an unseen proposal  
> An e-bike company proposes moving all motor assembly to nearby Country N.
>
> - Current TCO is $212 per motor.
> - The proposal shows $205 in N, excluding one-time cost and assuming duty-free entry.
> - Duty-free entry requires 60% regional value content. Motor value is $150, including $75 of non-regional materials. Use (value minus non-regional materials) divided by value.
> - If it fails, duty is 10% of $150.
> - The move costs $1.2 million once. Volume is 40,000 a year, and the evaluation period is three years.
> - Current and proposed suppliers use magnets from the same single processor.
>
> Give a verdict and state what could change it.

> [!check]- Answer & Why  
> **Cost:** the one-time cost is $\$1{,}200{,}000/120{,}000=\$10$ per motor.
>
> **Origin:** $(150-75)/150=50\%$, which fails the 60% rule. Duty adds $15.
>
> **Total:** $205+15+10=\$230$, or $18 more than staying.
>
> **Ledger:** the magnet chokepoint is retained and ramp-up risk is added. Removed risks need evidence about routes and policies, which the proposal does not give.
>
> **Verdict:** reject it as written and request a restructured plan. To qualify, non-regional materials must be no more than $60. Even then TCO is $215 over three years, assuming the replacement materials cost no more. Over five years it would be $211, only $1 below staying. That result is too thin to trust without testing price, demand, and ramp-up assumptions. Consider strengthening the current chain against the magnet risk, followed by a partial pilot only if its separate costs justify it.

> [!question] 3. Handle a freight disruption  
> Tidewell is still buying from A. A route closure delays needed controllers by 25 days, but only 10 days of cover remain. It can fly units for $6 extra each and uses 274 a day. Should it reshore, wait, or expedite?

> [!check]- Answer & Why  
> **Expedite only the gap.** The shortage is 15 days, so waiting loses $150,000. Flying $15\times274=4{,}110$ units costs $24,660 extra. Leave the rest by sea. This assumes units and air space are available and the flight arrives before the 10 days run out. One delay calls for a response and a review of buffers and routes. By itself it does not establish a case for reshoring.

### Retention Anchors

**Four tests, then the ledger**

1. **Cost:** same TCO lines on each side, including imported parts and one-time costs.
2. **Origin:** apply the actual rule for the product and market.
3. **Upstream:** find shared sources and routes, then compare time-to-survive with time-to-recover.
4. **Ramp-up:** ask what happens if the new source is late or poor, and whether a fallback remains.
5. **Ledger:** sort exposures into removed, retained, and added.

**Causal links**

- Imported parts carry duty into the home option → the break-even tariff can rise.
- Suppliers share an upstream source → they can fail together.
- Old capacity is closed before the new line is proven → fallback disappears.
- A smaller first stage carries its own fixed costs → less money committed, but possibly a higher cost per unit.

**Boundaries**

- A break-even result holds only while its other assumptions hold.
- Expected loss does not show whether the firm can survive one severe event.
- Phasing helps only if it has measurable gates and a fallback that really exists.
- Label facts as **known, assumed, or unknown**, and state what would flip your recommendation.

**Your final move on any proposal:** "I accept, reject, or restructure it because ___. These risks remain: ___. I would change my decision if ___."

## Chapter 8 Synthesis: Reshore, Nearshore, or Stay: Judging Unseen Plans

[Unverified] This applies to the whole sheet: I built it from your unit anchors, and its companies, rules and numbers are invented for practice, not checked against real law or market data.

### Cross-Unit Mental Model Map

**Start with a concrete case.** A kettle maker wants to move production home to avoid a tariff. The move changes the duty it pays, but the heating elements may still be imported, and the new line may start late. So you check cost, origin, dependencies and startup together.

**Terms to secure first**

| Term | Plain meaning |
| --- | --- |
| **Reshore / nearshore / stay** | Move home / move to a nearby country / keep the current location |
| **TCO** (total cost of ownership) | All relevant costs of an option, not only its price |
| **Customs value** | The value on which duty is charged |
| **$t^*$** | The tariff rate at which two options cost the same |
| **Tier 2** | Your supplier's supplier |
| **TTS / TTR** | How long you can keep operating / how long the disrupted source takes to recover |
| **RVC** (regional value content) | The share of value left after subtracting outside materials |
| **FOB / DDP** | Trade terms: the seller delivers on board at the named port of shipment / delivers to the named destination with import duty paid |

```mermaid
flowchart TD
    A["Sourcing proposal: reshore, nearshore or stay"] --> B["Match unit, delivery point, volume and horizon"]
    B --> C["Test origin: which duty applies?"]
    C --> D["TCO per option, including parts duty and one-time costs"]
    D --> E["Break-even tariff and volume scenarios"]
    B --> F["Trace tier 2 and shared routes"]
    B --> G["Test ramp-up and fallback"]
    F --> H["Compare TTS with TTR"]
    G --> H
    H --> I["Ledger: risks removed, retained, added"]
    E --> J["Accept, reject or restructure"]
    I --> J
    J --> K["State what would flip the decision"]
    K --> L["New fact or deadline"]
    L -->|"recompute"| B
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **Unit price** vs **TCO** | Reading what a quote says | Choosing between options | Picking the low price that costs more once delivered |
| **TCO** vs **customs value** | Comparing total cost | Calculating duty | Charging duty on the whole TCO |
| **Shipped from** vs **originating in** | Tracing the route | Deciding origin | Assuming a nearby shipment is duty-free |
| **General origin** vs **agreement qualification** | Asking which country the product counts as coming from | Asking whether it earns an agreement's preference | Passing one test and assuming the other |
| **Incoterms** vs **origin** | Allocating cost and risk between buyer and seller | Determining the product's "birthplace" | Treating DDP as proof of origin |
| **Two suppliers** vs **two independent sources** | Counting contracts | Judging resilience | Both fail because they share one input |
| **TTS** vs **TTR** | Measuring your buffer | Measuring the source's recovery | Overlooking the gap when TTR is longer |
| **Expected loss** vs **survival test** | Weighing average outcomes | Checking one severe event | A low average hides a shortage you cannot survive |

**The three location choices**

| Choice | Worth testing when... | Typical failure mode |
| --- | --- | --- |
| **Reshore** | Its full cost and removed risks justify the move | Imported inputs and ramp-up are left out |
| **Nearshore** | Shorter routes or agreement access may help | Qualification is assumed |
| **Stay** | Moving costs more than the protection is worth | Current risks are accepted without being measured |

### Interleaved Practice Set

For each one, write your answer and your reason before opening the check.

> [!question] 1. The tariff pitch  
> A manager says, "A 35% tariff makes reshoring cheaper."
>
| Per kettle | Stay | Reshore |
| --- | --- | --- |
| TCO before duty | USD 40 | USD 49 |
| Customs value of imports | USD 30 (finished kettle) | USD 10 (parts) |
>
> The same tariff rate applies to both imports, and ramp-up cost is already included. Is the manager right?

> [!check]- Answer & Why  
> **No.** Both options pay some duty, so set their full costs equal:
>
> $40 + 30t = 49 + 10t$, so $t^* = 9 \div 20 = 45\%$
>
> At 35%, staying costs 40 + 10.50 = **USD 50.50**. Reshoring costs 49 + 3.50 = **USD 52.50**.
>
> Ignoring duty on the parts gives a false break-even of 30%. This result covers cost only, so risk still needs its own check.

> [!question] 2. "It ships from next door"  
> A nearby assembler's product has a value of USD 50, including USD 24 of outside materials. The invented agreement requires RVC of at least 60%.
>
> - TCO before duty is USD 44.
> - A product that fails to qualify pays 20% duty.
> - The current offshore option costs USD 50 with duty included.
> - Buying USD 4 of the materials from a qualifying regional source would add USD 1.50 to TCO, with product value unchanged.
>
> What should the buyer do?

> [!check]- Answer & Why  
> **As designed, it fails:** (50 − 24) ÷ 50 = **52%**. Its TCO is 44 + (20% × 50) = **USD 54**, so it loses to staying.
>
> **With the input change:** (50 − 20) ÷ 50 = **60%**. TCO is 44 + 1.50 = **USD 45.50**, so it beats staying.
>
> **Call:** pursue the change, conditional on confirming the actual rule, the new supplier's capacity and its quality. Also check its upstream sources.
>
> **Flip condition:** with other inputs fixed, the advantage disappears if the sourcing change adds USD 6 instead of USD 1.50.

> [!question] 3. Two domestic suppliers, one fire  
> Both of your domestic molders buy resin from one plant, which has just burned. You have 21 days of cover. The plant needs 56 days to recover. Each day without parts loses USD 20,000 in margin.
>
| Response | Lead time | Cost |
| --- | --- | --- |
| A: qualify another resin | 30 days | USD 40,000 |
| B: air-freight finished parts | 12 days | USD 250,000 |
>
> Assume either response fully restores supply once it arrives, and B covers the whole gap. What do you do today?

> [!check]- Answer & Why  
> [Inference] I read your $C - L$ anchor as days of cover minus response lead time, which gives the latest day to start.
>
> - **Waiting:** 35-day gap, losing **USD 700,000**.
> - **A:** $C - L = -9$. Starting today still leaves a 9-day gap, for a total of 180,000 + 40,000 = **USD 220,000**.
> - **B:** $C - L = 9$. Start by day 9 to avoid a gap, for **USD 250,000**.
>
> **Call:** start A today and set a day-9 review of its progress. A is cheaper by USD 30,000, which equals only 1.5 days of lost margin. Switch to B if A is likely to slip by more than that, or if a stoppage would cause serious harm beyond lost margin. If you switch, the money already spent on A is sunk, and any avoidable A cost should be cancelled.
>
> The two molders gave no protection against this shared cause.

> [!question] 4. Three quotes, three traps
>
> - **X:** FOB USD 20, which is also the customs value. Freight and insurance are USD 3, duty is 15%, and inventory cost is USD 1.
> - **Y:** DDP to your warehouse USD 27. Inventory cost is USD 0.40.
> - **Home:** USD 24 per unit plus USD 600,000 of ramp-up, over 3 years.
>
> A manager adds 15% duty to Y. He also argues for Home because USD 90,000 has already been spent studying it. Compare the options at 50,000 and 80,000 units per year. Assume other per-unit costs stay fixed.

> [!check]- Answer & Why
>
| Option | 50,000 per year | 80,000 per year |
| --- | --- | --- |
| X: 20 + 3 + 3 + 1 | USD 27.00 | USD 27.00 |
| Y: 27 + 0.40 | USD 27.40 | USD 27.40 |
| Home: 24 + ramp-up share | USD 28.00 | USD 26.50 |
>
> - Do not add duty to Y again, because DDP already includes it.
> - Ignore the USD 90,000, which is sunk.
> - Divide ramp-up by three years of volume: 150,000 or 240,000 units.
>
> **X is cheapest at the lower volume, and Home at the higher.** Home ties X at 200,000 total units, about 66,700 per year. Y's DDP term still tells you nothing about origin.

### Novel Transfer Challenge

> [!question] The hospital that wants its own IV bags  
> A hospital group uses 1,000,000 IV fluid bags a year. It proposes its own filling plant and will cancel its import contract on opening day, "so shortages end."
>
| Item | Fact |
| --- | --- |
| Imported bags | USD 2.00 each, full TCO |
| Own plant | USD 1.70 per bag, including duty on imported film, plus USD 2,000,000 one-time |
| Horizon | 5 years |
| Stock | 4 weeks |
| Film | One supplier, 12 weeks to recover from a major failure |
| Import route | 6 weeks to recover from a major closure |
>
> A phased alternative makes 400,000 bags a year, with USD 1,200,000 one-time and the same USD 1.70 per bag. It keeps importing 600,000 a year at USD 2.00.
>
> Accept, reject or restructure? Include cost, risks, gates and a flip condition.

> [!check]- Answer & Why  
> **1. Cost**
>
> - Full plant: 1.70 + (2,000,000 ÷ 5,000,000) = **USD 2.10**. This is USD 500,000 more than importing over 5 years.
> - Phased, own bags: 1.70 + (1,200,000 ÷ 2,000,000) = **USD 2.30**. This is USD 600,000 more over 5 years.
>
> Phasing commits less money up front, but costs more in total if it never expands.
>
> **2. Survival**
>
> - Today, a 6-week route closure against 4 weeks of stock leaves a **2-week gap**.
> - Under the full plan, a 12-week film failure leaves an **8-week gap**.
>
> This assumes no other supply arrives and stock is used at the normal rate. These figures show severity, not how likely either event is.
>
> **3. Ledger**
>
| Removed | Retained | Added |
| --- | --- | --- |
| Finished-bag import route (full plan) | Imported film and its route | Ramp-up, plant outage, sterility or quality failure |
>
> **4. Call: reject the full plan as written and restructure it.** Before committing to the phased line:
>
> - Qualify a second film source and check what it shares with the first.
> - Confirm in the contract that imports can surge, and how fast.
> - Set gates for output and quality before reducing imports.
> - Price extra stock as an alternative to building at all.
> - Confirm that the import price holds at the smaller volume.
>
> **Final move:** "I restructure it because full reshoring costs more and creates a single film dependency. Import, film and ramp-up risks remain under the phased plan. I would reject the plant altogether if extra stock or a second importer gave the needed protection for less."
>
> Origin matters if the bags or film cross a border under rules that affect duty, or if the group later exports. "Filled at home" alone does not settle it.

**Exit checkpoint:** without looking back, explain to someone why a domestic option can be both cheaper and riskier. Then apply that explanation to a product you know. If you get stuck on cost, revisit $t^*$. If you get stuck on risk, revisit tier 2, TTS and TTR.

