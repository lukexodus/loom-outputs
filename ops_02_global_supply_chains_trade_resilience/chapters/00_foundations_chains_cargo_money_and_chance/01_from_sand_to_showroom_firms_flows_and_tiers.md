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
