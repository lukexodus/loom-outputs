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
