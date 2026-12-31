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
