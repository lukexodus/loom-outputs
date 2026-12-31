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
