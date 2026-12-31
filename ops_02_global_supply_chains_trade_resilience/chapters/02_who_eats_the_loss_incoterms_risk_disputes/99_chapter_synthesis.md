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
