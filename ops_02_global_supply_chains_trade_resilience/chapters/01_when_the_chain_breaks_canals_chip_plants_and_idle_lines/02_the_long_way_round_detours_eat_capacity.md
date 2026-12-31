## The Long Way Round: Detours Eat Capacity

### Advance Organizer

**Where you are.** In *Six Days in the Suez*, one stuck ship closed a chokepoint (a narrow passage that much traffic depends on), and the delays spread to ports and factories later. You also need to read a simple table and diagram, nothing more.

**The new problem.** What happens when a canal stays open but ships avoid it for months or years?

**The case.** From late 2023, attacks on ships pushed many container lines away from the Red Sea, the southern approach to the Suez Canal. They began **rerouting**: sending ships by a different path to the same destinations. Here the path ran around the Cape of Good Hope at the southern tip of Africa.

As of late December 2026, lines are partly back. In the two weeks to 6 December, half of container ship crossings on the Suez-or-Cape choice used Suez. The security risk has not disappeared. [windward](https://windward.ai/blog/container-ships-return-to-the-suez-now-using-it-as-often-as-the-cape/)

> [!question] Entry Prediction  
> A shipping line sends one ship from Asia to Europe every week. Through Suez, this takes 12 ships. The detour adds 10 days in each direction.
>
> 1. To keep sailing weekly, does the line need 12, 13, or 15 ships?
> 2. Could a company shipping from China to Los Angeles, nowhere near Suez, feel any effect?
>
> Commit to both answers, with a reason, before opening.

> [!check]- Answer & Why
>
> 1. **15 ships.** The round trip grows by 20 days, almost three weeks. Each extra week away needs one more ship to cover the weekly departure.
> 2. **Yes.** Lanes (regular routes between two regions) draw on a shared supply of ships and containers, and some cargo can switch between lanes.
>
> If you chose 12, you pictured the same ships arriving later. They also come *home* later, which leaves gaps in the weekly timetable.

### Concrete-to-Abstract Model

#### The grounded case

A voyage from Shenzhen, China, to Rotterdam, Netherlands, is about 10,000 nautical miles and 31 days through Suez, against 13,000 miles and 41 days around the Cape. A nautical mile is about 1.85 km. [unctad](https://unctad.org/system/files/official-document/rmt2024ch2_en.pdf)

A **weekly service** is a fixed loop of ports with a departure every seven days. A **round trip** is the time one ship takes to complete the loop and be ready to start again.

Picture the first ship leaving. Until it returns, every weekly departure needs a *different* ship.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 330" role="img" aria-label="A 12-week loop holds 12 ships; a 15-week loop holds 15 ships at the same weekly spacing">  
<title>(svg_diagram) Same weekly sailings, longer loop, more ships</title>  
<rect width="660" height="330" fill="`#ffffff`" />  
<text x="330" y="24" text-anchor="middle" font-size="15" fill="`#111111`">(svg_diagram) Each dot is one ship, one week apart</text>  
<circle cx="160" cy="165" r="90" fill="none" stroke="`#888888`" stroke-width="2" />  
<g fill="`#1f5fa8`">  
<circle cx="160" cy="75" r="8" /><circle cx="205" cy="87.1" r="8" /><circle cx="237.9" cy="120" r="8" /><circle cx="250" cy="165" r="8" /><circle cx="237.9" cy="210" r="8" /><circle cx="205" cy="242.9" r="8" /><circle cx="160" cy="255" r="8" /><circle cx="115" cy="242.9" r="8" /><circle cx="82.1" cy="210" r="8" /><circle cx="70" cy="165" r="8" /><circle cx="82.1" cy="120" r="8" /><circle cx="115" cy="87.1" r="8" />  
</g>  
<circle cx="480" cy="165" r="112.5" fill="none" stroke="`#888888`" stroke-width="2" />  
<g fill="`#1f5fa8`">  
<circle cx="480" cy="52.5" r="8" /><circle cx="525.8" cy="62.2" r="8" /><circle cx="563.6" cy="89.7" r="8" /><circle cx="587" cy="130.2" r="8" /><circle cx="591.9" cy="176.8" r="8" /><circle cx="577.4" cy="221.3" r="8" /><circle cx="546.1" cy="256" r="8" /><circle cx="503.4" cy="275" r="8" /><circle cx="456.6" cy="275" r="8" /><circle cx="413.9" cy="256" r="8" /><circle cx="382.6" cy="221.3" r="8" /><circle cx="368.1" cy="176.8" r="8" />  
</g>  
<g fill="`#d9730d`">  
<circle cx="373" cy="130.2" r="8" /><circle cx="396.4" cy="89.7" r="8" /><circle cx="434.2" cy="62.2" r="8" />  
</g>  
<g text-anchor="middle" fill="`#111111`" font-size="15">  
<text x="160" y="160">Via Suez</text><text x="160" y="182">12 ships</text>  
<text x="480" y="160">Via the Cape</text><text x="480" y="182">15 ships</text>  
<text x="160" y="315">12-week loop</text>  
<text x="480" y="315">15-week loop (orange = extra)</text>  
</g>  
</svg>

#### The invariant (the rule that holds on any route)

$$
\text{ships needed} = \frac{\text{round-trip days}}{\text{days between sailings}} \quad \text{(round up to a whole ship)}
$$

For weekly sailings, divide by 7. A longer round trip with the same weekly promise needs more ships.

#### How it reaches other lanes

```mermaid
flowchart TD
    A["Red Sea passage becomes unsafe"] --> B["Rerouting around the Cape"]
    B --> C["Longer round trips"]
    C --> D["More ships needed for weekly sailings"]
    D --> E["Line adds ships from the shared pool"]
    D --> F["Or line keeps the same ships and sails less often"]
    E --> G["Fewer ships free for other lanes"]
    F --> H["Less space on the diverted lane"]
    B --> I["Some cargo switches to other routes"]
    I --> J["More demand on those routes"]
    G --> K["Pressure on space and rates elsewhere"]
    J --> K
    H --> L["Pressure on rates on the diverted lane"]
```

**Freight-rate spillover** means a disruption on one lane pushes up the price of shipping on another. The evidence below uses **spot rates**, the price of space booked now rather than under a longer contract.

From early December 2023 to early February 2024:

- Spot rates from Shanghai to Europe rose 256%. [unctad](https://unctad.org/news/overlapping-disruptions-pose-unprecedented-challenges-global-trade-unctad-warns)
- Rates from Shanghai to the US West Coast rose 162%, although that route does not use Suez. [unctad](https://unctad.org/news/overlapping-disruptions-pose-unprecedented-challenges-global-trade-unctad-warns)

[Inference] Not all of the West Coast jump came from the Red Sea. Drought was also restricting the Panama Canal, and shippers usually rush cargo out before the Lunar New Year factory break.

### Worked → Faded Practice + Misconception Repair

#### Worked example: Asia to North Europe

The sailing days come from the case above. The 22 port days, cargo value, and interest rate are illustrative assumptions.

**Step 1. Find each round trip.** Count both directions, because the ship must come back.

- Suez: $31 + 31 + 22 = 84$ days
- Cape: $41 + 41 + 22 = 104$ days

**Step 2. Count ships.** Divide by the seven days between sailings.

- Suez: $84 / 7 = 12$ ships
- Cape: $104 / 7 = 14.9$, so **15 ships**. Part of a ship cannot sail, and the timetable becomes 105 days with one day spare.

The line needs 3 extra ships, which is $3/12 = 25\%$ more, to deliver the *same* number of weekly sailings.

**Step 3. Ask what happens without extra ships.** Twelve ships on a 105-day loop depart every $105/12 = 8.75$ days. Weekly space is now $7/8.75 = 80\%$ of before, a **20% loss**. (The 25% and 20% differ because their starting bases differ.)

**Step 4. Follow the cargo owner's money.** An importer has paid $73,000 for the goods in one FEU (a forty-foot container). Money costs 10% a year, and the box takes 10 extra days.

$$
\$73{,}000 \times 0.10 \times \frac{10}{365} = \$200
$$

This is the opportunity cost: that cash could not be used elsewhere. Lead time also grows by about 10 days, so orders must be placed earlier.

#### Faded step: Asia to the Mediterranean

> [!question] Your turn  
> An illustrative weekly service has a 70-day round trip through Suez, so it uses 10 ships. The Cape route adds **14 days each way**.
>
> 1. Find the new round trip and the ships needed. *(Worked start: the added time counts twice.)*
> 2. The line can find only 1 extra ship. How often can it sail, and what percentage of weekly space is lost? Assume all ships are the same size.
> 3. A box holds $36,500 of goods, and money costs 12% a year. What does the one-way delay cost its owner?

> [!check]- Answer & Why
>
> 1. $70 + 14 + 14 = 98$ days, and $98/7 = 14$ ships. That is 4 extra ships, or 40% more. The Mediterranean is close to the Suez exit, so going around Africa is an especially large detour.
> 2. $98/11 = 8.9$ days between sailings. Weekly space is $11/14 = 78.6\%$ of before, so about **21.4% is lost**. One added ship helps but does not close the gap.
> 3. $\$36{,}500 \times 0.12 \times 14/365 = \$168$. Only the 14 days of this box's one-way journey count. The ship's return matters for ship numbers, not for this box's money.

#### Misconception repair

**Wrong idea 1: "A detour only costs extra fuel and days for the diverted boxes."**

It does cost fuel and days, and it saves the canal toll. That comparison still leaves out the extra ships and crews, the money tied up in goods, and the space removed from the market. By June 2024, disruption at Suez and Panama had raised demand for container ships, measured by cargo and distance together, by 12% in the Red Sea rerouting estimate. That is smaller than our 25% because many lanes never used Suez. [unctad](https://unctad.org/system/files/official-document/rmt2024ch2_en.pdf)

**Wrong idea 2: "Shipping lanes are independent."**

A ship serving one lane cannot serve another at the same time. Cargo can also switch: some US-bound goods can land on the West Coast and continue east by rail. A lane can therefore be far from the trouble and still lose ships or gain demand.

#### Link back to Six Days in the Suez

| Question | Stuck ship, 2021 | Red Sea diversions, from 2023 |
| --- | --- | --- |
| What changed? | Canal physically blocked | Route judged unsafe by many lines |
| How long? | Six days | Years |
| Main effect | Queue, then a delayed wave of arrivals | Longer loops that keep absorbing ships |

Both spread beyond the chokepoint. The second keeps using up capacity for as long as the detour lasts.

### Exit Check (Production & Transfer)

> [!question] Explain, apply, and reverse  
> Answer all three without looking back.
>
> 1. **Explain.** A colleague imports from Vietnam to Chile across the Pacific and says, "A Red Sea detour cannot affect our freight bill." Give the chain of causes that could prove this wrong.
> 2. **Apply.** A different weekly service uses a canal and has a 42-day round trip. The canal closes, and the new round trip is 56 days. The line finds one spare ship. How many ships does it need, and how much weekly space is lost with what it has? If it takes the missing ship from another lane, what happens there?
> 3. **Reverse.** Lines are now returning to Suez. Predict the pressure on rates, including distant lanes, and name one thing that could upset the prediction.

> [!check]- Answer & Why
>
> 1. Diverted ships take longer to complete their loops, so their lines need more ships. Those ships come partly from a shared pool, which can leave less space on Pacific lanes. If demand there does not fall, rates face upward pressure. This is a possibility, not a certainty: spare or newly built ships can absorb the shock.
> 2. Originally $42/7 = 6$ ships. Now $56/7 = 8$ are needed. With 7, sailings are every $56/7 = 8$ days, so weekly space is $7/8 = 87.5\%$, a **12.5% loss**. Taking a ship from another lane restores this service, but the donor lane must sail less often or find a replacement.
> 3. Shorter loops release ships, adding space and creating **downward** pressure on rates, including on other lanes. The shipping association BIMCO estimated that the diversions raised capacity demand by around 10%, so unwinding them could leave a surplus. Renewed attacks could reverse the return: on 19 December 2026 the Houthis, the Yemeni group behind the attacks, threatened Saudi Red Sea ports. A rush of demand, ships arriving bunched during the switch, or lines parking ships could also hold rates up. [ifstransit](https://www.ifstransit.com/en/blog/mer-rouge-detours)

### Retention Anchors

**Core primitives**

- **Rerouting:** a different path to the same destinations.
- **Ships for a regular service:** round-trip time ÷ time between sailings, rounded up.
- **Freight-rate spillover:** trouble on one lane changes prices on another.

**Causal edges**

- Longer route → longer round trip → more ships for the same sailings.
- Same ships on a longer loop → fewer departures → less space per week.
- Shared ships plus switching cargo → pressure on other lanes.

**Boundary conditions**

- The rule counts ships of similar size and a fixed sailing interval.
- Faster sailing shortens the loop and can save ships, but burns more fuel.
- Spare ships weaken spillover. A tight market strengthens it.
- The model predicts the *direction* of pressure, not the exact rate. Demand and other disruptions also move prices.
