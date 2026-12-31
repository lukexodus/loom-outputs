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
