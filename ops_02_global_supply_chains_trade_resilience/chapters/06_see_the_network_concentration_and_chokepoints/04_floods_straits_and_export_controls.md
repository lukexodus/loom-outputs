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
