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
