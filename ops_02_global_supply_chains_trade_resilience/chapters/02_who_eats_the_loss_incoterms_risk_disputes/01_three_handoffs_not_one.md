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
