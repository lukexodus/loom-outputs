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
