## Congestion: Cheap Power That Cannot Arrive

### Advance Organizer

Here are three real scenes from California.

- **A blackout.** On January 17, 2001, the grid operator ordered rotating outages in Northern California. A transmission bottleneck called Path 15 limited how much power could be sent north. The wider crisis had several causes, so treat this line as one contributing condition. [power-eng](https://www.power-eng.com/operations-maintenance/northern-california-slips-into-darkness/)
- **A duck-curve curtailment chart.** In 2024, California's grid operator curtailed 3.4 million MWh of large-scale wind and solar output. One cause was power lines lacking the capacity to deliver the energy. [eia](https://www.eia.gov/TodayinEnergy/detail.php?id=65364)
- **A utility commission case.** Regulators later weighed an upgrade of Path 15. The record cites an operator analysis arguing that the $300 million cost could easily be recovered within four years. That was a forecast, not a measured result. [cpuc.ca.gov](https://docs.cpuc.ca.gov/word_pdf/FINAL_DECISION/26709.pdf)

The same physical fact sits under all three: **power has to get from here to there through wires with limits.**

The previous unit showed that power divides across all parallel routes according to the network's physics, whatever a contract says. This unit asks what the operator does when one of those routes is full.

> [!question] Entry Prediction  
> Two regions are joined by one line that can carry at most **400 MW**. Ignore line losses.
>
|  | Ridge (windy, rural) | Harbor (city) |
| --- | --- | --- |
| Demand this hour | 200 MW | 800 MW |
| Generation available | 900 MW wind, running cost $0/MWh | 700 MW gas, running cost $60/MWh |
>
> Total demand is 1,000 MW, and the wind could supply 900 MW of it. **How much will the gas plant produce, and how much wind will be curtailed?** Write down both numbers.

> [!check]- Answer & Why  
> **Gas produces 400 MW and 300 MW of wind is curtailed.** Harbor can receive only 400 MW over the line, so the other 400 MW of its demand must be made in Harbor. Wind then serves Ridge's 200 MW plus 400 MW of exports, for 600 MW of its possible 900 MW.
>
> If you predicted 100 MW of gas, you treated the two regions as one pool.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete, one hour with and without the limit

First pretend the line has no limit. The cheapest plan is to use all the wind: 200 MW stays in Ridge, 700 MW goes to Harbor, and gas fills the last 100 MW.

The line cannot carry 700 MW. Pushing that much current through it would overheat it and make it sag. So the operator changes the plan:

| This hour | No limit | 400 MW limit | Change |
| --- | --- | --- | --- |
| Wind output | 900 MW | 600 MW | down 300 |
| Gas output | 100 MW | 400 MW | up 300 |
| Line flow | 700 MW | 400 MW | down 300 |
| Total generation | 1,000 MW | 1,000 MW | none |
| Gas running cost | $6,000 | $24,000 | **up $18,000** |

The important move is a **swap**. The operator turns the cheap plant down and the costly plant up by the same amount. Generation still equals demand, and the line flow falls to its limit.

The extra cost is

$$
300 \text{ MW} \times 1 \text{ h} \times (\$60 - \$0)/\text{MWh} = \$18{,}000
$$

This is extra running cost. Who pays it, and how it shows up on bills, depends on market and regulatory rules.

#### Step 2: Representational, the same hour as a picture

```mermaid
flowchart LR
    subgraph R["Ridge: cheap side"]
        W["Wind: 600 MW produced<br/>300 MW curtailed"]
        RL["Ridge demand: 200 MW"]
    end
    subgraph H["Harbor: costly side"]
        HL["Harbor demand: 800 MW"]
        G["Gas: 400 MW<br/>60 USD per MWh"]
    end
    W -->|"200 MW"| RL
    W ==>|"LINE FULL: 400 of 400 MW"| HL
    G -->|"400 MW"| HL
```

#### Step 3: Abstract, three names and one rule

- A **transmission constraint** is a limit on how much power a line, or a group of lines, may carry. Here it is the 400 MW thermal (heating) limit.
- **Congestion** is what happens when that limit forces the operator away from the cheapest set of plant outputs.
- A **local generation requirement** is the least output that must come from plants on the receiving side of the constraint. Here it is $800 - 400 = 400$ MW.

For two areas joined by one line, let $D$ be demand on the costly side and $L$ the line limit. Let $F_{\text{want}}$ be the flow that the cheapest plan would send if there were no limit.

$$
\text{actual flow } F = \text{the smaller of } F_{\text{want}} \text{ and } L
$$

$$
\text{power swapped} = F_{\text{want}} - F
$$

$$
\text{extra cost} = \text{power swapped} \times (c_{\text{costly}} - c_{\text{cheap}}) \times \text{hours}
$$

$$
\text{local requirement} = \text{the larger of } 0 \text{ and } D - L
$$

**The invariant rule:** check supply for the whole grid, and then check it again on each side of every limit.

### First-Principles Mechanism & Misconceptions

#### Why the balance signal does not warn you

Grid frequency tells everyone whether **total** generation matches **total** demand. It says nothing about **where** they are.

In the unlimited plan, supply and demand match perfectly and frequency is normal, yet the line is asked to carry 700 MW against a 400 MW limit. The operator therefore has to watch line flows as well as frequency. If nobody acts, the line keeps heating, and it may sag into something or be disconnected by protective equipment.

The swap works because it changes location without changing the total.

#### Misconception: "Enough generation somewhere means enough everywhere"

> [!question] Predict  
> Keep the same hour, but Harbor's gas plant can now make only **300 MW**. The whole system can still produce $900 + 300 = 1{,}200$ MW against 1,000 MW of demand. Does everyone get power?

> [!check]- Answer & Why  
> **No.** Harbor can get at most 400 MW by wire plus 300 MW locally, or 700 MW. It needs 800 MW, so **100 MW of Harbor demand must be shed** (deliberately disconnected). At the same moment, 300 MW of Ridge wind is still curtailed.

**Refute.** The system total of 1,200 MW is correct arithmetic about the wrong area. The spare 300 MW of wind is on the far side of a full line.

This happens on real grids. A California commissioner's opinion on Path 15 noted that some Northern California blackouts occurred while available power sat idle in southern California. [cpuc.ca.gov](https://docs.cpuc.ca.gov/publishedDocs/published/FINAL_DECISION/26709.htm)

**Repair.** For each constrained area, ask: *is local demand no greater than the import limit plus local capability?*

#### A related trap: "The cheapest plant per MWh is the cheapest solution"

A plant's lifetime cost per MWh is often called **LCOE** (levelized cost of energy). It is calculated at the plant and assumes a certain amount of output gets used.

Suppose the wind farm is quoted at $40/MWh with all its output used, and nearly all its cost is fixed. If one third were curtailed all year, the same cost would be spread over 600 units instead of 900:

$$
\$40 \times \frac{900}{600} = \$60 \text{ per delivered MWh}
$$

That figure still includes no new wires and no Harbor backup. **LCOE alone does not capture the full system cost.**

#### Boundary conditions

- **Congestion belongs to a particular time.** The same line can be full at 6 pm and half empty at 3 am. Its direction can reverse too.
- **Parallel paths can cut the usable limit.** Say two routes are each rated 300 MW, and physics puts two thirds of a transfer on route A. A is full when the total transfer is 450 MW, because $\tfrac{2}{3} \times 450 = 300$. Route B then carries only 150 MW. You cannot simply add the ratings to get 600 MW.
- **The simple requirement is a floor.** Real operators usually require more local output than $D - L$, to keep something in hand. Why is a later topic.
- **A new line is only one remedy.** Local generation, local storage, lower local demand, or moving demand to the cheap side can also help.

### Contrasting Cases

All four cases use the same 400 MW line and the same plants. Demand and wind change.

| Case | Ridge wind available | Demand (Ridge / Harbor) | Line flow | Gas | Wind curtailed | Congestion? |
| --- | --- | --- | --- | --- | --- | --- |
| A. Windy, busy | 900 | 200 / 800 | 400 | 400 | 300 | **Yes** |
| B. Calm, busy | 500 | 200 / 800 | 300 | 500 | 0 | **No** |
| C. Windy, quiet | 900 | 100 / 250 | 250 | 0 | 550 | **No** |
| D. Exact fit | 600 | 200 / 800 | 400 | 400 | 0 | **No** |

All values are in MW.

- **B** runs a lot of costly gas, but the line has room. The shortage is of cheap power itself.
- **C** curtails a lot of wind, but there is nowhere for it to go even with a bigger line. This is system-wide oversupply.
- **D** has a full line, but the limit changes nobody's output.

**The test:** *if this line were bigger, would any plant's output change this hour?* Only A answers yes.

California's curtailment reports make the A-versus-C distinction, labelling cuts as local congestion or system-wide oversupply. The U.S. Energy Information Administration has reported that curtailment in California's system is largely a result of congestion. [caiso](https://www.caiso.com/documents/windsolarcurtailmentreport.pdf)[eia](https://www.eia.gov/TodayinEnergy/detail.php?id=60822)

#### Faded example: four hours

A line with a **500 MW** limit links a solar valley to a city. City demand is **900 MW** every hour. City gas costs $80/MWh and solar's running cost is $0. The city has ample gas capacity.

| Hour | Solar available to export | Line flow | Swapped | City gas | Extra cost |
| --- | --- | --- | --- | --- | --- |
| 1 | 300 | 300 | 0 | 600 | $0 |
| 2 | 700 | 500 | 200 | 400 | $16,000 |
| 3 | 800 | ? | ? | ? | ? |
| 4 | 400 | ? | ? | ? | ? |

> [!question] Complete the table  
> Fill in hours 3 and 4. Then find the total extra cost and the city's local generation requirement.

> [!check]- Answer & Why
>
> - **Hour 3:** flow 500, swapped 300, gas 400, extra $300 \times 80 = \$24{,}000$. The limit holds back 300 MW.
> - **Hour 4:** flow 400, swapped 0, gas 500, extra $0. The line has room, so there is no congestion.
> - **Total:** $16{,}000 + 24{,}000 = \$40{,}000$, from 500 MWh swapped.
> - **Local requirement:** $900 - 500 = 400$ MW in every hour. Actual gas output is higher in hours 1 and 4 because less solar is available. A *requirement* is a minimum forced by the wires, which may differ from what the plant produces.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can frequency be perfectly normal while the operator still has to turn a cheap plant down and a costly one up?

> [!check]- Answer & Why  
> Frequency reflects the grid-wide balance of generation and demand, not where they sit. A line can be overloaded while the totals match. Lowering output on the sending side and raising it equally on the receiving side reduces the line flow while keeping the totals matched.

> [!question] 2. Discrimination  
> Which of these is congestion? For the first one, also give the local requirement.
>
> - (i) A city needs 1,200 MW. Its full import line carries 850 MW. Local gas runs while distant low-cost wind is turned down.
> - (ii) At noon, every line has room, all demand is met, and solar is turned down.
> - (iii) The city's import line is 70% loaded. Local gas runs because every distant cheap plant is already at full output.

> [!check]- Answer & Why
>
> - **(i) Congestion.** The limit holds back cheap power and forces local output. The requirement is $1{,}200 - 850 = 350$ MW.
> - **(ii) Not congestion.** It is oversupply, since a bigger line would not create demand.
> - **(iii) Not congestion.** The line has room, so costly generation is running for lack of cheap supply.

> [!question] 3. Transfer: a rate case  
> A regulated utility asks its commission to add 200 MW to a line into a city. The addition would cost customers **$14 million per year**, including repayment of the investment and the utility's return.
>
> The filing shows that for **1,500 hours a year** the line is full while cheap power waits. The addition would avoid an average swap of **150 MW** in those hours, with a running-cost gap of **$50/MWh**. The filing concludes: "The distant wind is our lowest-cost source per MWh, so the line pays for itself."
>
> Evaluate the claim. Why might the utility favor this solution even if a cheaper one exists?

> [!check]- Answer & Why  
> **Savings:** $150 \times 1{,}500 = 225{,}000$ MWh, and $225{,}000 \times \$50 = \$11.25$ million per year. That is **$2.75 million short** of the annual cost.
>
> **The claim:** the wind's cost per MWh cannot settle this. The line saves money only in congested hours, so its annual cost must be compared with the savings in those hours. On this evidence it does not pay for itself. It might still be justified by other benefits, such as avoiding forced outages, but the utility would have to show them. The hours and price gap are also assumptions about future years that should be tested.
>
> **Incentive:** under rate-of-return regulation, the utility earns a percentage on the money it has invested and not yet recovered. A large line adds to that base. A cheaper fix owned by someone else, or a reduction in customer demand, may earn it nothing. **This form of regulation does not by itself reward using capital efficiently**, so the commission should require a comparison with alternatives.

> [!question] 4. Transfer: a storage claim  
> On hot evenings, another city is short by **100 MW for 5 hours** after using its full imports and local plants. A vendor says a **100 MW / 200 MWh** battery inside the city solves the problem, because "it stores electricity for when the line is full."

> [!check]- Answer & Why  
> **It does not.** The shortfall is $100 \times 5 = 500$ MWh and the battery holds 200 MWh. It covers 100 MW for only 2 hours. Its MW rating says how fast it can deliver, and its MWh rating says how long that can last.
>
> Unlike a delivered fuel supply, it must also be refilled, here through the same line during hours with spare room, and some energy is lost on the way in and out. A large enough battery could work if those refill hours exist.

> [!question] 5. Spiral link: the duck curve  
> You saw a chart with solar switched off at noon. Farm X is cut because its line to a gas-served city is full. Farm Y is cut while all lines have room and all demand is met. For which farm would a bigger line help? For which would new noon demand *anywhere* on the grid help?

> [!check]- Answer & Why  
> A bigger line helps **X**, because demand exists on the other side. New demand anywhere helps **Y**, because its problem is too little demand overall. For X, new demand helps only if it sits where it relieves the full line, such as on the farm's side. The same dent in a chart can have two different causes and two different remedies.

### Retention Anchors

**Primitives**

- **Transmission constraint:** a limit on the flow through a line or group of lines.
- **Congestion:** that limit changes which plants run, away from the cheapest plan.
- **Local generation requirement:** the minimum output needed behind the limit, at least $D - L$.

**Causal edges**

- Line at its limit → cheap plant turned down and costly plant turned up → same total generation, higher running cost.
- Import limit plus local capability below local demand → load must be shed, even with idle plants elsewhere.
- Congested hours × power swapped × cost gap → the running-cost savings a fix can claim.

**Refuted**

- "Enough generation somewhere means enough everywhere." Check each side of the limit.
- "LCOE captures the full cost." It can miss curtailment, wires and local backup.
- "Stored electricity is like a fuel supply." A battery has limited MWh and must be refilled.
- "Rate-of-return regulation rewards capital efficiency." It pays a return on invested money, so alternatives need testing.

**Next:** voltage, the other way a grid can go unstable.
