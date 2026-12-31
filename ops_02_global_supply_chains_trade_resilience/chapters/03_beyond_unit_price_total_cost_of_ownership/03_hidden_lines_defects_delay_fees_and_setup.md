## Hidden Lines: Defects, Delay Fees, and Setup

> **[Unverified] This label covers the whole unit.** The companies, prices, rates, and fees are invented for teaching. Cited statements come from the linked sources. The calculation method and explanations are my own and have not been checked against a source.

### Advance Organizer

**Where you are:** You can already put two quotes on the same footing. This unit adds three costs that the quotes can leave out.

**What you need first:**

- **Landed cost** is the cost per unit to get goods to your door, including the price and applicable freight, insurance, and duty.
- A **fixed cost** stays the same as volume changes, a **variable cost** grows with each unit, and a **sunk cost** is already spent and cannot be recovered.
- **Chance as counting** means that "3 in 10" describes how often something happens over many tries.

**The problem solved:** The offer with the lower price can still cost you more.

> [!question] Entry Prediction  
> You need 10,000 motor controllers, each containing one power chip.
>
|  | Supplier A | Supplier B |
| --- | --- | --- |
| Landed cost per unit | $20 | $22 |
| Units that are defective | 4% | 0.5% |
| One-time setup spending | $36,000 | $15,000 |
>
> Which supplier costs less per unit? Would your answer hold at 100,000 units? Commit before opening.

> [!check]- Answer & Why  
> Under the full assumptions worked out below, B costs less at 10,000 units and A costs slightly less at 100,000. A's large setup bill weighs heavily on a small order and lightly on a large one.

### Concrete-to-Abstract Model

#### The grounded case: bad boards and a stuck container

You buy from Supplier A under **FCA** (risk passes to you when the goods are handed to your carrier at the named place). A container of 1,000 controllers is held at the destination port. After release, 40 controllers fail testing.

You say, "The seller made them badly." The seller replies, "Risk passed to you at origin."

These are two different questions. The delivery term deals with where risk passes. It does not by itself say what happens when goods fail the agreed quality. The International Chamber of Commerce (ICC), which publishes the Incoterms rules, states that title, price, payment and breach of contract fall outside them. [academy.iccwbo.org](https://academy.iccwbo.org/incoterms/article/incoterms-and-contract-of-sale/)

[Inference] Your claim for the 40 bad units therefore depends on the quality and remedy clauses in the sale contract and on the governing law. Until you recover money, plan on bearing the cost.

#### Hidden line 1: cost of poor quality

The **cost of poor quality** is the money you lose because some units are not good. Here we count the extra spending each bad unit triggers. For one of A's controllers:

| Extra action | Cost |
| --- | --- |
| Test, find, and pull out the bad unit | $8 |
| Buy a replacement (landed) | $20 |
| Rush the replacement in | $12 |
| Dispose of the bad one | $2 |
| **Extra cost per defect** | **$42** |

This $42 comes **on top of** the $20 you already paid for the bad unit.

The **defect rate** is the share of units that are bad. At 4%, you expect 4 bad units per 100:

$$
\text{quality cost per good unit} = 0.04 \times 42 = 1.68
$$

So A carries an extra $1.68 on every good unit you need. We assume no refund and that replacements are good.

> [!question] Checkpoint 1  
> A part has a landed cost of $50 and a 2\% defect rate. Each defect needs $10 of testing and a $50 replacement. What is the quality cost per good unit?

> [!check]- Answer & Why  
> $0.02 \times (10+50) = 1.20$, so $1.20. The testing and replacement both happen only because a unit was bad. The original $50 is already in the landed cost, so adding it again would count it twice.

#### Hidden line 2: demurrage and detention

A port **terminal** is the area where containers are unloaded and held. Carriers usually allow some **free time**, meaning days with no charge.

- **Demurrage** is a daily fee when a container stays on the terminal beyond free time. [fmc](https://www.fmc.gov/?p=759)
- **Detention** is a daily fee for keeping the carrier's container too long, typically outside the terminal. [magaya](https://www.magaya.com/how-to-keep-rising-demurrage-and-detention-charges-under-control/)

Check the contract's definitions, because usage differs. In many South American countries the two meanings are swapped. [dhl](https://www.dhl.com/us-en/home/global-forwarding/freight-forwarding-education-center/demurrage-detention-and-storage-charges.html)

```mermaid
flowchart LR
    U["Container unloaded"] --> T["Waits in port terminal"]
    T -->|"Leaves terminal"| W["Trucked and emptied"]
    W --> R["Empty container returned"]
    T -.-> D["Past free time: demurrage"]
    W -.-> E["Past free time: detention"]
```

Suppose 3 in 10 of A's containers are delayed. Each delayed one is charged 6 days of demurrage at $100 and 2 days of detention at $50. These are days **beyond** free time.

| Step | Calculation | Result |
| --- | --- | --- |
| Fee if delayed | $6 \times 100 + 2 \times 50$ | $700 |
| Expected fee per container | $0.3 \times 700$ | $210 |
| Per unit (1,000 per container) | $210 \div 1000$ | $0.21 |

No single container pays $210. It pays either $0 or $700, and $210 is the long-run average.

[Inference] A delivery term alone may not settle who finally bears these fees. Check the contract with the carrier, the sale contract, and what caused the delay.

> [!question] Checkpoint 2  
> A container has cleared the terminal but sits full in your yard past its free time. Which fee applies, using the definitions above?

> [!check]- Answer & Why  
> Detention. The container is outside the terminal and you are still holding the carrier's equipment.

#### Hidden line 3: one-time onboarding cost

**Onboarding** means getting a new supplier ready. It can include **tooling** (molds or fixtures made for your part) and an **audit** (a check of the factory). You pay these to start, so spread them over the units they will serve:

$$
\text{one-time cost per unit} = \frac{\text{one-time spending}}{\text{units it serves}}
$$

A's $36,000 ($30,000 tooling and $6,000 audit) looks very different at different volumes:

| Units | A's setup per unit | A's total per unit | Setup share of total |
| --- | --- | --- | --- |
| 2,000 | $18.00 | $39.89 | about 45% |
| 10,000 | $3.60 | $25.49 | about 14% |
| 100,000 | $0.36 | $22.25 | about 2% |

Each total is $20 + $1.68 + $0.21 + setup. Use the units the tooling will actually serve over its useful program, which may be more or fewer than the first order.

**Sunk-cost link:** Before you pay for tooling, it belongs in the decision. After you pay, any unrecoverable amount is sunk and drops out of later choices.

#### The invariant

```mermaid
flowchart TD
    L["Landed cost per unit"] --> S["Comparable cost per good unit"]
    Q["Defect rate x cost per defect"] --> S
    F["Delay chance x fee, per unit"] --> S
    O["One-time cost / units served"] --> S
```

$$
\text{cost per good unit} = \text{landed} + \text{quality} + \text{delay} + \text{one-time}
$$

The rule to keep: **turn every relevant cost into money per good unit, count it once, and state the volume.** This covers the lines taught so far and is not every possible cost.

### Worked → Faded Practice + Misconception Repair

#### Worked example: A versus B at 10,000 units

B's defect costs are $8 testing, $22 replacement, $12 rush freight, and $2 disposal. B has 1 in 10 containers delayed, with 2 days of demurrage at $100.

| Line | A | B | Why this step |
| --- | --- | --- | --- |
| Landed | $20.00 | $22.00 | Start from comparable quotes |
| Quality | $0.04 \times 42 = 1.68$ | $0.005 \times 44 = 0.22$ | Only some units trigger it |
| Delay | $0.3 \times 700 \div 1000 = 0.21$ | $0.1 \times 200 \div 1000 = 0.02$ | Average it, then share across units |
| One-time | $36000 \div 10000 = 3.60$ | $15000 \div 10000 = 1.50$ | Share setup across volume |
| **Total** | **$25.49** | **$23.74** | Compare the same kind of figure |

B's quote is $2 higher, yet its total is $1.75 lower. At 100,000 units, A is $22.25 and B is $22.39, so volume changes the ranking.

#### Faded example: you finish it

> [!question] Supplier C at 7,000 units
>
> - Landed cost: $18.50
> - Defect rate: 6%. Each defect costs $8 testing, $18.50 replacement, $12 rush freight, and $2 disposal.
> - Delay: 2 in 10 containers pay 5 days of demurrage at $100. Each holds 1,000 units.
> - One-time spending: $28,000
>
> Find C's cost per good unit. Then compare it with B **at the same 7,000 units**.

> [!check]- Answer & Why
>
> - Quality: $0.06 \times 40.50 = 2.43$
> - Delay: $0.2 \times 500 \div 1000 = 0.10$
> - One-time: $28000 \div 7000 = 4.00$
> - C's total: $18.50+2.43+0.10+4.00 = 25.03$
> - B's total: $22+0.22+0.02+2.14 = 24.38$
>
> B is $0.65 cheaper, although C's quote is $3.50 lower. You must recalculate B's setup at 7,000 units, because reusing its 10,000-unit figure would compare different plans.

#### Misconception repair

| Tempting belief | Why it fails |
| --- | --- |
| "A bad unit costs only its price." | A's $20 controller triggers another $42. A failure that reaches your customer could trigger further costs. |
| "Setup is negligible per unit." | It was about 45% of A's total at 2,000 units and 2% at 100,000. Check the volume first. |
| "The lowest unit price is the lowest total cost." | C and A have lower quotes than B, yet B wins at the smaller volumes worked above. |

#### "Two suppliers will make us safe"

Split the 10,000 units equally between A and B. You now pay both setup bills:

$$
\text{one-time per unit} = \frac{36000 + 15000}{10000} = 5.10
$$

With equal shares, average the other lines: $21.00 landed, $0.95 quality, and about $0.12 delay. The total is about **$27.17**, compared with $23.74 for B alone.

That extra money may buy protection if one assembler stops and the other can cover. Now suppose both assemblers get their chip from **the same chip factory**:

```mermaid
flowchart LR
    C["One chip factory (tier 2)"] --> A["Assembler A"]
    C --> B["Assembler B"]
    A --> Y["Your plant"]
    B --> Y
```

If that factory stops, both routes can run short. Two direct suppliers do not remove a **shared tier-2 chokepoint**. Trace who supplies each supplier before counting them as independent.

### Exit Check (Production & Transfer)

> [!question] Part 1: Explain the cause  
> In your own words, why can a cheaper quote lead to a higher total, and why does low volume make this more likely when its setup bill is larger?

> [!check]- Answer & Why  
> A quote can leave out spending caused by defects, delays, and setup. These can exceed the price saving. Setup is fixed, so fewer units means each one carries a larger share. The supplier with the larger setup bill is hit harder.

> [!question] Part 2: A reshoring proposal  
> **Reshoring** means moving production back to the home country. You expect 8,000 more units.
>
> - **Stay with A:** You already use A, and its setup is paid and unrecoverable. Landed cost is $20, quality cost $1.68, delay cost $0.21.
> - **Move to domestic supplier R:** Landed cost is $24 and new setup is $40,000. The defect rate is 1%. Each defect costs $8 testing, $24 replacement, $4 rush freight, and $2 disposal. Assume no delay fees.
> - R buys its chips from the same overseas factory that supplies A.
>
> Calculate both costs. Then judge the claim "Reshoring lowers our risk."

> [!check]- Answer & Why  
> **Stay:** $20+1.68+0.21 = 21.89$. A's past setup is sunk, so it is excluded.
>
> **Move:** quality is $0.01 \times 38 = 0.38$, and setup is $40000 \div 8000 = 5.00$. The total is $24+0.38+0+5.00 = 29.38$.
>
> Moving costs $7.49 more per unit, or $59,920 over 8,000 units.
>
> **Risk:** Under these assumptions, R has fewer defects and avoids port fees on finished controllers. The shared chip chokepoint remains, and imported chips can still be delayed on their way to R. Switching from A to R alone also leaves you with one assembler. The claim is too broad. The useful question is *which* risk falls, which stays, and what the change costs.

### Retention Anchors

**Core primitives**

- **Cost of poor quality:** defect rate × extra cost per defect.
- **Demurrage and detention:** fees for exceeding free time, in the terminal and typically outside it respectively.
- **One-time cost per unit:** setup spending ÷ units it serves.

**Causal edges**

- More defects → more testing and replacement → higher cost per good unit.
- More frequent or longer delays → higher expected fees.
- Lower volume → larger setup share per unit.

**Boundary conditions**

- Testing **every** unit is a cost on every unit, not only on defects.
- Delay averages do not show what one bad shipment will cost.
- Money already spent and unrecoverable is excluded from new decisions.
- A delivery term does not by itself settle a quality dispute.
- A second supplier or a domestic one can still depend on the same upstream source.
