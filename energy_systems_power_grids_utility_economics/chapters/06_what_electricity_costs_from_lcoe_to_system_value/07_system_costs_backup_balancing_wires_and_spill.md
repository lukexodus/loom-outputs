## System Costs: Backup, Balancing, Wires and Spill

### Advance Organizer

You can already price electricity **at the plant** (LCOE, the average cost of each MWh a plant produces over its life) and judge what that output is **worth** by when and where it arrives. This unit asks a third question: **when this plant is added, what else must the system buy?** Here "the system" means everything else on the grid: other plants, reserves, storage and wires.

We need three earlier ideas first, because each one feeds a cost line below:

- **Reserves in layers:** spare capability is held to respond over seconds, minutes and hours.
- **From seconds to seasons:** a storage device is limited in both power (MW) and energy (MWh), so it covers some gaps and not others.
- **Same LCOE, different worth:** two plants with equal LCOE can be worth different amounts because they deliver at different times.

**Kestrel Island and all its numbers are invented for teaching.** The California, Texas and Great Britain cases are real and cited.

> [!question] Entry Prediction  
> Kestrel Island is offered a solar farm with an LCOE of $45/MWh.
>
> 1. Once you count everything else the island must buy, will each MWh it uses cost about $45, about $50, or far more?
> 2. If an identical farm is built later, will the answer be the same?

> [!check]- Answer & Why  
> It depends on what is already on the island. In the example below, the same farm comes out at $48.00 as the first block, $83.00 as the second and $137.50 as the third. The plant stays the same, but the system it joins changes.

### Intuition to Formalism (Concreteness Fading)

#### Three real pictures

**A midday surplus.** California's "duck curve" is the shape of demand left after solar and wind: low at midday, then climbing steeply toward evening. In 2024 the California grid operator curtailed 3.4 million MWh of large-scale wind and solar, 29% more than in 2023, and 93% of it was solar. One reason is that some gas generation must stay on, both for reliability rules and to be ready for the evening ramp. [eia](https://www.eia.gov/todayinenergy/detail.php?id=65364)

**A blackout.** In the February 2021 freeze in Texas and nearby states, freezing and fuel problems caused 75.6% of unplanned generator outages, reductions and failed starts. Gas-fired units made up 58% of the affected units. That is a share of the failures, not each gas unit's chance of failing. It does show that plants with fuel supplies can fail together. [tdworld](https://www.tdworld.com/disaster-response/article/21181510/final-report-on-february-2021-freeze-underscores-winterization-recommendations)

**A regulator's review.** In 2010, Great Britain's regulator, Ofgem, assessed a rule change to admit much larger generating units, including nuclear ones. Bigger units mean a bigger sudden loss to guard against, and the estimated extra reserve-type cost was about £160 million a year. [ofgem](https://www.ofgem.gov.uk/sites/default/files/docs/2010/10/gsr007-ia-final_0.pdf)

#### A bridge: hiring a cook

A new cook's wage is not the restaurant's whole cost. You may need someone to cover busy nights the cook cannot work, last-minute shift changes, a second delivery route, and you may throw out dishes nobody ordered.

These map to **backup, balancing, wires and spill**. The analogy breaks here: a kitchen can let an order wait ten minutes, but a grid must match supply and demand at every instant.

#### The four lines, defined

| Line | Plain meaning | Formal name |
| --- | --- | --- |
| **Backup** | Buying the dependable MW the proposal does not bring to the hardest hours | **Adequacy and firming cost.** *Adequacy* means having enough dependable capability when supply is tightest. *Firming* means filling the gap. |
| **Balancing** | Extra reserves, ramping and start-ups for forecast misses, fast swings or a sudden trip | **Balancing cost** |
| **Wires** | Extra lines, transformers and voltage support needed to move the power safely | **Network cost** |
| **Spill** | Possible output that is thrown away (curtailment) | Raises the cost of each MWh still used |

```mermaid
flowchart LR
  P["New plant"] --> A["Too few dependable MW<br/>in the tight hour"] --> B["Backup cost"]
  P --> C["Forecast misses, swings,<br/>sudden trips"] --> D["Balancing cost"]
  P --> E["Power made far<br/>from where it is needed"] --> F["Wires cost"]
  P --> G["Power that cannot be<br/>used or moved"] --> H["Spill: fewer delivered MWh"]
  M["What is already<br/>on the system"] -.->|"changes size or sign"| A
  M -.->|"changes size or sign"| C
  M -.->|"changes size or sign"| E
  M -.->|"changes size or sign"| G
```

#### Worked example: a solar farm on Kestrel

**Facts (invented):**

- The farm could produce 200,000 MWh a year at an LCOE of $45.
- 10% would be spilled.
- The island needs 40 MW more dependable capability at 7 pm, after sunset.
- A standby gas turbine costs $90 per kW per year to have ready.
- Cloud forecast errors require 9 MW more reserve, at $60 per kW per year.
- A new line costs a level $1,800,000 a year.

For simplicity, the backup line counts only the cost of having the turbine ready, not its fuel.

**Step 1: Count the MWh actually used.** $200{,}000 \times 0.90 = 180{,}000$. Customers can only share costs over energy that arrives.

**Step 2: Price the plant itself.** $45 \times 200{,}000 = \$9{,}000{,}000$. The farm costs this whether or not its output is spilled.

**Step 3: Price the backup.** Solar gives 0 MW at 7 pm, so $40{,}000 \text{ kW} \times \$90 = \$3{,}600{,}000$.

**Step 4: Price the balancing.** $9{,}000 \text{ kW} \times \$60 = \$540{,}000$. These are mainly the minutes-to-hours reserve layers, because a cloud forecast can miss over that span.

**Step 5: Add the wires and divide.**

| Line | $ per year | $ per delivered MWh |
| --- | --- | --- |
| Plant | 9,000,000 | 50.00 (45 LCOE + 5 from spill) |
| Backup | 3,600,000 | 20.00 |
| Balancing | 540,000 | 3.00 |
| Wires | 1,800,000 | 10.00 |
| **Total** | **14,940,000** | **83.00** |

#### The invariant rule

$$
\text{system cost per delivered MWh}=\frac{\text{plant}+\text{backup}+\text{balancing}+\text{wires}}{\text{delivered MWh}}
$$

Spill sits in the bottom of the fraction, so do not also add it on top. Every line means **"extra, compared with what would be bought otherwise."** A line can be positive, zero or negative (a saving).

> [!question] Faded example: your turn  
> Kestrel is instead offered one large 80 MW "firm" unit, meaning one that can normally be run when called on.
>
> - It delivers 560,000 MWh a year at an LCOE of $60, with no spill.
> - It covers the whole 40 MW evening need.
> - The island's largest unit is now 40 MW, so this one requires 40 MW more reserve at $60 per kW per year.
> - Its connection upgrade costs $960,000 a year.
>
> Find the system cost per delivered MWh.

> [!check]- Answer & Why
>
> - Plant: $60 \times 560{,}000 = \$33{,}600{,}000$
> - Backup: $0, because it covers the evening need
> - Balancing: $40{,}000 \times 60 = \$2{,}400{,}000$, because its sudden trip would be a larger loss than any before
> - Wires: $960,000
>
> Total $= \$36{,}960{,}000 \div 560{,}000 = \$66.00$.
>
> The firm unit still adds $6/MWh beyond its LCOE. (In this toy, the reserve line also handles its own failure, so that is counted only once.) The $66 and $83 are costs, not verdicts: the two plants deliver different amounts at different times.

### First-Principles Mechanism & Misconceptions

#### Why the lines exist

Supply must equal demand at every instant, and power must travel over wires with limits. A new plant can leave a shortfall at a hard hour, add surprises, sit in the wrong place, or produce when nothing can take its output.

#### Why the lines move: dependence on the existing mix

**Dependence on the existing mix** means each line depends on the match between the new plant and what is already there.

| Already on the system | Line affected |
| --- | --- |
| Tight hour is sunny midday rather than after dark | Solar needs less backup |
| Fast, flexible hydro or batteries | Balancing and spill can shrink |
| Plants that cannot turn down very far | Spill grows |
| Spare line capacity near the new plant | Wires cost shrinks |
| A small current "largest unit" | A big new unit needs more reserve |

Now rewind Kestrel. Before any solar, air conditioning made **1 pm** the tight hour. The first solar block covered that need and moved the tight hour to **7 pm**. The worked example above was the **second** block.

| Identical 200,000 MWh block | 1st | 2nd | 3rd |
| --- | --- | --- | --- |
| Spill | 0% | 10% | 40% |
| Delivered MWh | 200,000 | 180,000 | 120,000 |
| Plant, $ per year | 9,000,000 | 9,000,000 | 9,000,000 |
| Backup | 0 | 3,600,000 | 3,600,000 |
| Balancing | 200,000 | 540,000 | 900,000 |
| Wires | 400,000 | 1,800,000 | 3,000,000 |
| **$ per delivered MWh** | **48.00** | **83.00** | **137.50** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 350" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Cost per delivered MWh for three identical solar blocks</title>  
<text x="20" y="18" fill="currentColor" font-weight="bold">(svg_diagram) USD per delivered MWh</text>  
<line x1="50" y1="310" x2="460" y2="310" stroke="currentColor" />  
<rect x="80" y="220" width="80" height="90" fill="`#4e79a7`" />  
<rect x="80" y="218" width="80" height="2" fill="`#f28e2b`" />  
<rect x="80" y="214" width="80" height="4" fill="`#59a14f`" />  
<text x="120" y="206" text-anchor="middle" fill="currentColor">48.00</text>  
<rect x="215" y="220" width="80" height="90" fill="`#4e79a7`" />  
<rect x="215" y="210" width="80" height="10" fill="`#bab0ac`" />  
<rect x="215" y="170" width="80" height="40" fill="`#e15759`" />  
<rect x="215" y="164" width="80" height="6" fill="`#f28e2b`" />  
<rect x="215" y="144" width="80" height="20" fill="`#59a14f`" />  
<text x="255" y="136" text-anchor="middle" fill="currentColor">83.00</text>  
<rect x="350" y="220" width="80" height="90" fill="`#4e79a7`" />  
<rect x="350" y="160" width="80" height="60" fill="`#bab0ac`" />  
<rect x="350" y="100" width="80" height="60" fill="`#e15759`" />  
<rect x="350" y="85" width="80" height="15" fill="`#f28e2b`" />  
<rect x="350" y="35" width="80" height="50" fill="`#59a14f`" />  
<text x="390" y="27" text-anchor="middle" fill="currentColor">137.50</text>  
<text x="120" y="330" text-anchor="middle" fill="currentColor">1st block</text>  
<text x="255" y="330" text-anchor="middle" fill="currentColor">2nd block</text>  
<text x="390" y="330" text-anchor="middle" fill="currentColor">3rd block</text>  
<rect x="480" y="90" width="12" height="12" fill="`#59a14f`" /><text x="498" y="101" fill="currentColor">Wires</text>  
<rect x="480" y="112" width="12" height="12" fill="`#f28e2b`" /><text x="498" y="123" fill="currentColor">Balancing</text>  
<rect x="480" y="134" width="12" height="12" fill="`#e15759`" /><text x="498" y="145" fill="currentColor">Backup</text>  
<rect x="480" y="156" width="12" height="12" fill="`#bab0ac`" /><text x="498" y="167" fill="currentColor">Spill effect</text>  
<rect x="480" y="178" width="12" height="12" fill="`#4e79a7`" /><text x="498" y="189" fill="currentColor">LCOE</text>  
</svg>

The three-block average is $41{,}040{,}000 \div 500{,}000 = \$82.08$. That hides the fact that the third block costs $137.50. **For a new proposal, price the next block, not the average.**

A published review of wind and solar studies found the same direction of change. At wind shares of 30–40%, it put integration costs (these extra system costs) at 25–35 €/MWh, as much as half of generation cost. The authors stress that the estimates are specific to each system and quite uncertain. Their definition also includes some losses in value, so it does not match our four lines one for one. [econpapers.repec.org](https://econpapers.repec.org/RePEc:eee:renene:v:74:y:2015:i:c:p:925-939)

#### Boundaries: three ways to get the ledger wrong

1. **Counting a fix twice.** If you pay for a line that removes spill, remove that spill from the ledger.
2. **Counting value twice.** A low capture price (the average price the plant's output actually earns) already reflects poorly timed output. Do not subtract it from worth and also add the same effect as a cost.
3. **Forgetting the comparison.** A line that would be built anyway is not an extra cost of this plant.

#### Misconception 1: "Each technology has one fixed surcharge per MWh"

> [!question] Predict  
> Simplify Ofgem's case: the extra cost is £160 million a year whether one or six 1,650 MW nuclear units connect. Each runs at an 85% capacity factor. What is this cost per MWh with one unit, and with six?

> [!check]- Answer & Why  
> **Refute:** one unit produces $1{,}650 \times 8{,}760 \times 0.85 = 12{,}285{,}900$ MWh, so the cost is about **£13.02/MWh**. Six units give about **£2.17/MWh**.
>
> **Repair:** this cost is triggered mainly by the **size of the largest unit**, not by each MWh. Ofgem noted it was much less sensitive to how many large units connected. This is a 2010 estimate of one cost line, and the division is my arithmetic on it. [ofgem](https://www.ofgem.gov.uk/sites/default/files/docs/2010/10/gsr007-ia-final_0.pdf)

#### Misconception 2: "Only wind and solar impose costs on others"

The Ofgem case and the Kestrel firm unit both refute this. A very large unit raises reserve needs, and fuel-dependent units can fail together. Run the same four lines for **every** proposal.

Also ask who pays. Ofgem's assessment assumed these reserve costs would be spread across all users of the system. A cost caused by one project but paid by everyone gives that developer a weaker incentive to reduce it. [ofgem](https://www.ofgem.gov.uk/sites/default/files/docs/2010/10/gsr007-ia-final_0.pdf)

#### Misconception 3: "LCOE is the full cost"

LCOE is the plant line before spill. On Kestrel's second block it said $45, while the ledger said $83.

Likewise, a utility's filing that lists these items shows what it asks customers to pay. It does not show that the utility chose the cheapest way to buy them, or that its form of regulation rewards doing so. A later chapter examines that incentive.

#### Misconception 4: "Store it like fuel and the problem disappears"

Storage converts electricity into another form and back. It loses energy, costs money, and runs out after a limited duration. California batteries can move midday solar 4 to 8 hours later, but spring can produce more solar than can be used within a day. A battery changes the lines, and its own cost joins the ledger. [eia](https://www.eia.gov/todayinenergy/detail.php?id=65364)

### Contrasting Cases

| Proposal | Backup | Balancing | Wires | Spill | Lesson |
| --- | --- | --- | --- | --- | --- |
| Wind farm far from town, winter-evening peak | Some, since only part is dependable | Forecast misses | Long new line | If line or demand is too small | Location and timing both matter |
| Rooftop solar in a town with a midday peak and a crowded incoming line | Can be a saving | Still has cloud errors | Can be a saving | Small while local demand absorbs it | Lines can be negative |
| One very large firm unit on a small grid | May be low | Large reserve for its trip | Depends on site | If it cannot turn down | Firm plants have system costs too |
| **Non-example:** the plant's own fuel and repairs | No | No | No | No | Already inside LCOE |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the four lines. Give the physical cause of each and one feature of the existing system that changes it.

> [!check]- Answer & Why
>
> - **Backup:** too few dependable MW in the tight hour. It changes with when that hour falls.
> - **Balancing:** forecast misses, swings or trips. It changes with flexible capability and the current largest unit.
> - **Wires:** power must travel within line and voltage limits. It changes with spare network capacity.
> - **Spill:** output cannot be used or moved. It changes with demand, inflexible plants, storage and lines.

> [!question] 2. Discrimination  
> Which are extra system costs of a new plant?  
> (a) its own maintenance  
> (b) a new 20 km line needed only because of it  
> (c) more reserve because it becomes the largest unit  
> (d) a lower midday price for its output  
> (e) a line that would be built anyway for town growth

> [!check]- Answer & Why  
> **(b) and (c).** Maintenance is already in LCOE. The lower price is on the value side. The town line would be bought with or without the plant.

> [!question] 3. Novel transfer: a new proposal  
> A wind farm could make 300,000 MWh a year at an LCOE of $50, with 10\% spilled. The island needs 40 MW more in the tight hour, and the farm reliably brings 10 MW. Backup costs $90 per kW per year. It needs 12 MW more reserve at $60 per kW per year. Its line costs $3,180,000 a year.
>
> (i) Find the cost per delivered MWh.  
> (ii) Spending $900,000 a year more on wires would end all spill. What would you compare to decide?

> [!check]- Answer & Why  
> (i) Plant $15,000,000, backup $2,700,000, balancing $720,000, wires $3,180,000. The total is $21,600,000 over 270,000 MWh, or **$80.00**.
>
> (ii) The upgrade recovers 30,000 MWh for $900,000, or **$30 per recovered MWh**. It pays off if that energy saves the island more than $30/MWh, assuming nothing else changes. The ledger figure falls to $22{,}500{,}000 \div 300{,}000 = \$75.00$.

> [!question] 4. Blackout and storage claim  
> (i) A grid held reserve for a 250 MW loss. A newly added 400 MW unit tripped and customers were cut off. Which ledger line was under-bought?  
> (ii) A seller says, "Add our battery and solar's system costs become zero." What do you ask?

> [!check]- Answer & Why  
> (i) **Balancing.** The largest single loss grew, but reserve did not grow with it. A full post-mortem would still check for other contributing conditions.
>
> (ii) Ask for its MW and MWh, round-trip losses, yearly cost, and performance in the hardest multi-day stretch. Then recalculate all four lines, including what the battery itself costs.

> [!question] 5. Tariff case and spiral link  
> A utility proposes a permanent $3/MWh "integration charge" on all future solar. Using what you know about reserve layers, congestion and curtailment, give two reasons to challenge it.

> [!check]- Answer & Why
>
> - **The share changes the cost.** More solar can move the tight hour and increase curtailment, so a permanent flat figure can become wrong.
> - **Location changes it.** A farm behind a congested line may spill much more than one near demand.
> - **The content is unclear.** $3 might cover only reserves over seconds to hours, leaving out backup and wires.
>
> Ask which lines it includes, compared with what, and at what solar share.

### Retention Anchors

**Primitives**

- Backup: missing dependable MW.
- Balancing: surprises, swings and sudden loss.
- Wires: getting power there safely.
- Spill: fewer delivered MWh.

**Causal edges**

- New plant + existing mix → size and sign of each line.
- More of the same solar → tight hour can move, spill can rise → the next block costs more.
- Bigger largest unit → more reserve.

**Refuted**

- LCOE is not the full system cost.
- There is no permanent per-MWh surcharge for a technology.
- Wind and solar are not the only sources of system costs.
- Storage is not a free, lossless fuel tank.

**Open question for the next unit:** if the island needs a standby plant that rarely runs, how does that plant get paid for being available?
