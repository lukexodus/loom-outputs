## Dreamliner: Delegating Too Much, Too Far

### Advance Organizer

This unit opens **Make, Buy, or Partner**. So far you have followed goods through tiers, shipped them, and priced them. Now the question is **which jobs your own firm should do at all**.

The case is Boeing's 787 Dreamliner, a wide-body airliner. By the end, you should be able to look at a plan to hand work to suppliers and say where the delay and rework are likely to appear.

Two refreshers:

- **Firms, flows, and tiers:** a tier 1 supplier sells to you directly, tier 2 sells to tier 1, and goods, money, and information pass between them.
- **The missing chip:** a small part several tiers down can stop a whole car line, often before the carmaker sees the problem coming.

> [!question] Entry Prediction  
> An aircraft maker hires a partner to design and build a whole section of the plane's body. The partner also picks and manages its own suppliers. A small-parts supplier two levels below the partner runs short.
>
> Where is the aircraft maker most likely to feel the full damage?
>
> - **A.** At the small-parts supplier, right away
> - **B.** Inside the partner, which absorbs and fixes it
> - **C.** On the aircraft maker's own assembly line, well after it began

> [!check]- Answer & Why  
> **C.** The shortage starts far down the chain, but the aircraft maker needs the finished section. News passes up through two firms, each of which may hope to recover before reporting it. The section then arrives late or unfinished at the place where everything must fit together.
>
> A is wrong because the aircraft maker has no direct link to that supplier. B is wrong because a partner can absorb its own costs but cannot absorb your missed delivery.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a plane that arrives in pieces

Airbus had never handed outside firms the design or manufacture of its main airframe (the plane's structure). With the 787, Boeing did both. For example, Vought built the rear of the body in South Carolina, Alenia a middle part in Italy, and Spirit AeroSystems the nose in Kansas. [technologyreview](https://www.technologyreview.com/2010/02/23/92173/reinventing-the-commercial-jet/amp/)[technologyreview](https://www.technologyreview.com/2010/02/23/92173/reinventing-the-commercial-jet/)

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![An airliner separated into nose, middle and rear sections. Warning markers sit at each joint, and increasingly faint supplier factories trail behind each section.](Attachments/ch05_it01_v1.jpg)
*Schematic, not the exact 787 work split: each partner owns a section, but the sections must work as one aircraft at the joints.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

In the picture, each **section** has one builder, but each **joint** has at least two. **Hidden sub-suppliers** feed every section, and it all meets at **final assembly**.

A joint is more than rivets. Wires, air ducts, software, and data must also match across it.

#### Representational: who does what, and who sees what

The **make-or-buy boundary of the firm** is the line between jobs you do with your own people and jobs you buy from others. It is drawn job by job, not once for the whole product.

| Job for one body section | Buying a part (simplified) | 787-style work package (simplified) |
| --- | --- | --- |
| Design the details | Mostly buyer | Partner |
| Build the structure | Supplier | Partner |
| Install wiring and ducts | Often buyer | Largely partner |
| Choose and manage lower suppliers | Shared or buyer | Mostly partner |
| Join the sections | Buyer | Buyer |

```mermaid
flowchart LR
    subgraph hidden["Mostly out of the buyer's view"]
        T3["Tier 3: small parts"]
        T2["Tier 2: units and subassemblies"]
    end
    subgraph seen["Buyer deals directly"]
        T1["Tier 1 partner: designs and builds a section"]
        B["Buyer: joins all sections"]
    end
    T3 -->|parts| T2
    T2 -->|units| T1
    T1 -->|section, late or unfinished| B
    T3 -.->|delayed news| T2
    T2 -.->|filtered news| T1
    T1 -.->|late report| B
```

Solid arrows are goods. Dashed arrows are information, which must climb the same ladder.

#### Abstract: the invariant rule

> **Delegating a job moves the work, not all of its consequences. Trouble tends to surface where pieces must join, after a delay, as lateness and rework.**

Three new terms let you apply the rule:

| Term | Plain meaning | Question to ask |
| --- | --- | --- |
| **Interface and integration risk** | Pieces built separately may not fit or work together (an *interface* is where they meet) | What must match, and when is it first tested together? |
| **Supplier capability gap** | The job needs more skill or capacity than the supplier has | Has this supplier done *this exact job* before? |
| **Lost visibility into delegated sub-tiers** | You no longer see who makes what below tier 1, or how well | Who checks tier 2 and tier 3, and how would I know? |

### First-Principles Mechanism & Misconceptions

#### Why the trouble lands on the assembly line

1. **The product needs every section.** Four good sections and one missing section make zero deliverable planes.
2. **Fit is proven only together.** Each partner can check its own piece, but some mismatches appear only when pieces meet.
3. **Unfinished work moves downstream.** Jobs left undone travel with the section (called *traveled work*) to a line that may lack the parts, drawings, or people to do them.
4. **News is slow.** Each tier adds its own detection and response lag.

The 787 showed this pattern. A shortage of fasteners (rivets and bolts) forced partners to fit temporary ones, which then caused trouble in Boeing's final assembly plant in Everett, Washington. [heraldnet](https://www.heraldnet.com/business/boeing-takes-787-supplier-vought-under-its-wing)

The capability gap was visible too. At the South Carolina sites, many workers came from outside aerospace, and poor workmanship led to slow fixes. Partners' design engineers also had not traditionally coordinated designs across several supply tiers. [flightglobal](https://www.flightglobal.com/rude-awakening-for-dream-factories/80099.article)[designnews](https://www.designnews.com/materials-assembly/whats-causing-huge-delays-boeing-787-dreamliner)

The first delivery, in 2011, was more than three years late. Outsourcing was not the only cause: the plane also used new composite materials (carbon fibre set in resin), and the fastener shortage affected the wider industry. [supplychainbrain](https://www.supplychainbrain.com/articles/11414-blame-suppliers-for-delays-in-delivery-of-boeings-nightmareliner)

#### A puzzle: how much was bought?

Boeing said it bought 65 percent of the 787 airframe, comparable to its earlier 777. Other accounts give different figures. Still, the lesson is that **the percentage bought tells you too little**. Check *which jobs* moved: making a part is different from designing it, completing it, and managing everyone beneath it. [NBC News](https://www.nbcnews.com/id/wbna41175764)

#### When delegating works well

Delegation is much safer when the interface is stable and written down, the piece can be fully tested alone, the supplier has done the job before, and you can still check inside its chain. Risk climbs when you change many of these at once: new design, new material, new supplier role, new factory.

#### Misconception 1: "Outsourcing transfers the risk to the supplier"

> [!question] Predict  
> A contract says a partner gets paid only when it delivers, and pays a penalty if late. The partner is six months late. Has the buyer's risk moved to the partner?

> [!check]- Answer & Why  
> **Only part of it.** The partner may lose payments and pay a penalty. The buyer still has an idle line, unhappy customers, and money tied up in the other sections. A penalty moves some money. It does not produce the missing section.

**Refute.** Boeing's partnership did not keep the problem at the partners. Boeing sent its own engineers to work with suppliers, and in 2009 agreed to acquire Vought's South Carolina operation. [supplychainbrain](https://www.supplychainbrain.com/articles/6023-building-boeings-dreamliner-why-all-the-delays)[carlyle](https://www.carlyle.com/media-room/news-release-archive/boeing-announces-agreement-acquire-vought-operations-south-carolina)

**Repair.** Name the risk before saying it moved. You know this from Incoterms: a rule such as FCA moves the risk of **loss or damage to goods** at a stated point. It says nothing about whether a fuselage section was correctly designed or fully wired. A supplier contract likewise moves only the consequences it names, and only as far as the supplier can actually pay.

#### Misconception 2: "A detailed contract replaces technical oversight"

In January 2013, a battery caught fire on a parked 787. The chain of delegation was: Boeing hired Thales to design the electrical power conversion system, and Thales hired GS Yuasa to make the batteries. [CBS News](https://www.cbsnews.com/losangeles/news/ntsb-points-to-battery-defect-in-boeing-787-fire)

> [!question] Predict  
> Boeing gave Thales written requirements. How often do you think Boeing had audited the battery maker before the fire? (An *audit* is a first-hand check of how work is actually done.)

> [!check]- Answer & Why  
> **Not at all.** The US National Transportation Safety Board (NTSB) reported that Boeing had performed no audits of GS Yuasa before the fire and relied on Thales to oversee it. [flightglobal](https://www.flightglobal.com/news/articles/ntsb-787-battery-report-details-quality-concerns-at-406632/)

**Refute.** After the fire, Boeing found 17 cases where GS Yuasa or Thales had not met its requirements. The requirements existed, but meeting them had not been assured. The NTSB also faulted the safety assessment and regulatory oversight, so supplier management was one part of the failure. [flightglobal](https://www.flightglobal.com/news/articles/ntsb-787-battery-report-details-quality-concerns-at-406632/)

**Repair.** A contract states what **should** happen. Tests, audits, and on-site engineers find out what **does** happen. You need both.

### Worked Example: the cheaper bid

A shipyard needs a *deckhouse block*, the section of a ship holding the crew's rooms. All figures are illustrative. A day of yard delay costs $100,000.

- **Option A:** a supplier builds to the yard's own drawings. Price $10.0M, oversight $0.3M. A serious misfit happens in 1 of 10 such projects, costing 20 delay days plus $0.5M rework.
- **Option B:** a partner designs and builds the whole block. Price $9.0M, oversight $0.2M. A serious misfit happens in 4 of 10, costing 40 delay days plus $1.0M rework.

**Step 1: cost one bad event**, because the price tag leaves it out.

- A: $20 \times 0.1 + 0.5 = 2.5$ ($M)
- B: $40 \times 0.1 + 1.0 = 5.0$ ($M)

B is worse when it fails because more unfinished work and design questions arrive at the yard.

**Step 2: weight by frequency**, to get the expected cost.

- A: $0.1 \times 2.5 = 0.25$
- B: $0.4 \times 5.0 = 2.0$

**Step 3: build the TCO (total cost of ownership) ledger.**

| $M per block | A | B |
| --- | --- | --- |
| Price | 10.0 | 9.0 |
| Oversight | 0.3 | 0.2 |
| Expected misfit cost | 0.25 | 2.0 |
| **Total** | **10.55** | **11.2** |

**Step 4: decide.** B's price is $1.0M lower, but its total is $0.65M higher. **The lowest price was not the lowest total cost.** Also check the late case: a bad B project costs 40 days, twice as long as a bad A project.

> [!question] Faded Example: your turn  
> **Option C** is Option B plus yard engineers stationed at the partner. Oversight rises to $0.7M, and misfits fall to 2 of 10. The cost of one bad event stays $5.0M.
>
> 1. What is C's total?
> 2. How low must the misfit frequency be for C to tie with A?

> [!check]- Answer & Why
>
> 1. $9.0 + 0.7 + (0.2 \times 5.0) = 10.7$, so $10.7M. Oversight helps a lot compared with B, but C still costs more than A.
> 2. Set $9.0 + 0.7 + 5.0p = 10.55$. Then $5.0p = 0.85$ and $p = 0.17$, about 17 in 100.
>
> The decision turns on whether on-site engineers can really get misfits below that level. That is a question about the partner's capability, which the price cannot answer.

### Contrasting Cases

| Case | Who does the work | What happens at the interface | Lesson |
| --- | --- | --- | --- |
| **787 sections** | Outside partners, with broad design and supplier duties | Late and unfinished work reaches final assembly | Several jobs delegated at once expose gaps |
| **Airbus A380 wiring** (mid-2000s) | Mostly Airbus's own sites | Sites used incompatible design software versions, and wiring did not fit, causing long delays | Owning the work does **not** remove interface risk |
| **Standard shipping container** (contrast: low integration risk) | Many independent makers | Corner fittings and sizes follow a shared standard, so boxes fit ships and cranes built by others | Buying outside can be low-risk when the interface is settled |
| **787 battery** | Supplier's supplier | A weakness two tiers down was not caught before service | You cannot manage what nobody is checking |

**Bringing work closer is not an automatic fix.** Vought's plant was in the United States, yet Vought had admitted it was among the weakest of the 787 suppliers. Location can shorten travel and ease visits, but it does not give a factory skills it lacks. The same applies to *reshoring*, meaning moving work back to the home country. [heraldnet](https://www.heraldnet.com/business/boeing-takes-787-supplier-vought-under-its-wing)

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, explain why a shortage at tier 3 can show up as rework on the buyer's own assembly line.

> [!check]- Answer & Why  
> The buyer sees tier 3 only through tiers 2 and 1, so news arrives late and may be incomplete. The partner may ship an unfinished section or use temporary parts. Final assembly is where the section is needed and fit is tested, so the missing work must be done there, often with the wrong tools and information.

> [!question] 2. Discrimination  
> A boat builder buys (a) a standard pump with published dimensions, tested by its maker, and (b) a new engine room module that a supplier will design, wire, and fill using suppliers it chooses. Which carries more integration risk? Is price the deciding clue?

> [!check]- Answer & Why  
> **(b).** It has many interfaces (pipes, power, controls, structure), a new design, several delegated jobs, and hidden sub-tiers. The pump has a small, settled interface. Price is not the clue: an expensive standard item can carry less integration risk than a cheap custom one.

> [!question] 3. Novel transfer  
> A medical-scanner maker buys a complete control cabinet from an experienced overseas partner. A manager proposes switching to a domestic firm that has made metal cabinets but never designed the electronics or software. He says, "Closer to home means lower risk." Evaluate, and name two things you would require before agreeing.

> [!check]- Answer & Why  
> The claim does not follow. Shorter transit may cut lead time, pipeline stock, and some disruption exposure. But the new firm has a clear capability gap, the cabinet has interfaces to the rest of the scanner, and its chip suppliers may be unchanged or unknown.
>
> Reasonable requirements include: a tested prototype joined to a real scanner before full orders; named tier 2 suppliers with audit access; your own engineers on site; an interface specification with a named owner; and a TCO ledger including delay and rework. Any two that address capability, interfaces, or visibility are sound.

> [!question] 4. Spiral link: the missing chip  
> What do the missing car chip and the 787 battery or fastener troubles share? What differs?

> [!check]- Answer & Why  
> **Shared:** a problem deep in the chain reached a buyer with limited sight of it, and a low-level item affected something far more valuable.
>
> **Different:** the chip crisis was largely about supply *not being available*, worsened when cancelled orders led capacity to be reallocated. The 787 adds delegated design and completion, so parts could also be *unfinished, mismatched, or poorly checked*. Securing more quantity would not repair a design or workmanship problem.

### Retention Anchors

**Primitives**

- **Make-or-buy boundary:** decided job by job (design, build, complete, manage sub-suppliers, join).
- **Interface and integration risk:** good pieces can still fail to work together.
- **Capability gap:** the job asks for more than the supplier has shown it can do.
- **Lost sub-tier visibility:** delegation can remove your view below tier 1.

**Causal edges**

- More jobs delegated at once → more places for gaps to hide
- Capability gap → unfinished or faulty work → rework at the joining point
- Weak sub-tier visibility → late detection → less time to respond

**Refuted**

- "Outsourcing transfers the risk." Some costs move, but your missed deliveries stay with you.
- "A detailed contract replaces oversight." Requirements must be verified.
- "The lowest price is the lowest cost." Delay, rework, and oversight belong in TCO.
- "In-house or domestic means safe." Interfaces and capability still decide.

The next unit looks more closely at the cost case for making or buying.

Sources:

- [MIT Technology Review: Reinventing the commercial jet](https://www.technologyreview.com/2010/02/23/92173/reinventing-the-commercial-jet/amp/)
- [FlightGlobal: Rude awakening for dream factories](https://www.flightglobal.com/fleets/2008/05/rude-awakening-for-dream-factories/)
- [FlightGlobal: NTSB 787 battery report details quality concerns](https://www.flightglobal.com/news/articles/ntsb-787-battery-report-details-quality-concerns-at-406632/)
- [CBS News: NTSB points to battery defect](https://www.cbsnews.com/losangeles/news/ntsb-points-to-battery-defect-in-boeing-787-fire)
- [NBC News: A wing and a prayer, outsourcing at Boeing](https://www.nbcnews.com/id/wbna41175764)
- [HeraldNet: Boeing takes 787 supplier Vought under its wing](https://www.heraldnet.com/business/boeing-takes-787-supplier-vought-under-its-wing)
- [Boeing announcement of the Vought acquisition](https://www.carlyle.com/media-room/news-release-archive/boeing-announces-agreement-acquire-vought-operations-south-carolina)
- [Design News: What's causing huge delays for the 787](https://www.designnews.com/materials-assembly/whats-causing-huge-delays-boeing-787-dreamliner)
- [SupplyChainBrain: Building Boeing's Dreamliner](https://www.supplychainbrain.com/articles/6023-building-boeings-dreamliner-why-all-the-delays)
- [SupplyChainBrain: Economist summary of 787 delays](https://www.supplychainbrain.com/articles/11414-blame-suppliers-for-delays-in-delivery-of-boeings-nightmareliner)
