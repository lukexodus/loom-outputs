## Curtailment: Why Zero-Fuel Energy Is Discarded

### Advance Organizer

In *Code the Duck* (ch05.it02) you computed **net load**: demand minus solar and wind output, which is what the other plants must supply. In the congestion unit (ch04.it03) you saw that a full power line can strand cheap power on one side of it.

This unit joins the two. A solar or wind farm burns no fuel, yet grid operators sometimes tell it to produce less than the sun or wind would allow. That is **curtailment**. It happens for two different reasons, with different remedies, and building the wrong remedy wastes money.

All numbers in the invented examples are illustrative. They assume no line losses and steady output within each hour.

> [!question] Entry Prediction  
> At noon, two solar farms are each told to cut 200 MW.
>
> - **Farm A:** every gas plant in its region is already turned down as far as it can safely go.
> - **Farm B:** gas plants are running hard in a city 300 km away.
>
> Would a bigger power line help A, B, both or neither? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **B, if the full line is the one between the farm and the city.** The city has gas output that solar could replace, but the power cannot get there.
>
> A bigger line inside A's region does nothing, because no user in the region has room for the power. Only a line reaching *outside* the region, to someone who does have room, could help A.

---

### Intuition to Formalism (Concreteness Fading)

#### Noon A: an island with too much sun

An island grid has no lines to anywhere else. Its gas plant has a **minimum stable output** of 300 MW: below that it cannot run steadily. Operators keep it on because it must climb quickly in the evening, and its spinning machinery helps steady frequency. This minimum is the **floor**.

| Hour | Demand (MW) | Solar available (MW) | Net load if all solar is used (MW) | Curtailed (MW) |
| --- | --- | --- | --- | --- |
| 9 | 950 | 500 | 450 | 0 |
| 10 | 970 | 700 | 270 | 30 |
| 11 | 990 | 840 | 150 | 150 |
| 12 | 1,000 | 900 | 100 | 200 |
| 13 | 1,000 | 880 | 120 | 180 |
| 14 | 1,010 | 750 | 260 | 40 |
| 15 | 1,030 | 540 | 490 | 0 |

**Island duck curve: net load falls below the gas floor (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 270" width="100%" role="img" aria-label="Net load dips below the 300 MW gas floor between about 10 and 14 hours; the gap is curtailed">  
<title>Oversupply curtailment (svg_diagram)</title>  
<polygon points="118.3,122 130,132.8 200,176 270,194 340,186.8 410,136.4 422.2,122" fill="orange" fill-opacity="0.45" />  
<line x1="60" y1="230" x2="500" y2="230" stroke="currentColor" />  
<line x1="60" y1="14" x2="60" y2="230" stroke="currentColor" />  
<line x1="60" y1="122" x2="500" y2="122" stroke="currentColor" stroke-dasharray="6 4" />  
<polyline points="60,68 130,132.8 200,176 270,194 340,186.8 410,136.4 480,53.6" fill="none" stroke="currentColor" stroke-width="2.5" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="25" y="126">300</text><text x="40" y="234">0</text><text x="15" y="14">MW</text>  
<text x="56" y="248">9</text><text x="123" y="248">10</text><text x="193" y="248">11</text><text x="263" y="248">12</text><text x="333" y="248">13</text><text x="403" y="248">14</text><text x="473" y="248">15</text>  
<text x="255" y="265">hour</text>  
<text x="200" y="112">gas floor</text>  
<text x="235" y="150">curtailed</text>  
<text x="370" y="65">net load</text>  
</g>  
</svg>

Summing the hourly rectangles: $30+150+200+180+40 = 600$ MWh curtailed. The whole grid has no room for it. This is **oversupply curtailment**.

#### Noon B: enough demand, not enough wire

Now take a different grid. A sunny valley connects to a city by one line that can safely carry 400 MW.

**Valley and city: the line is the limit (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 180" width="100%" role="img" aria-label="Valley solar sends 400 MW over a full line to the city, which still runs 1100 MW of gas">  
<title>Congestion curtailment map (svg_diagram)</title>  
<rect x="5" y="15" width="190" height="150" rx="10" fill="none" stroke="currentColor" />  
<rect x="365" y="15" width="190" height="150" rx="10" fill="none" stroke="currentColor" />  
<line x1="195" y1="90" x2="353" y2="90" stroke="orange" stroke-width="7" />  
<polygon points="365,90 348,80 348,100" fill="orange" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="18" y="38" font-weight="bold">VALLEY</text>  
<text x="18" y="65">Solar available: 900 MW</text>  
<text x="18" y="88">Local demand: 200 MW</text>  
<text x="18" y="111">Solar used: 600 MW</text>  
<text x="18" y="142" font-weight="bold">Curtailed: 300 MW</text>  
<text x="378" y="38" font-weight="bold">CITY</text>  
<text x="378" y="65">Demand: 1,500 MW</text>  
<text x="378" y="88">Imports: 400 MW</text>  
<text x="378" y="111">Gas running: 1,100 MW</text>  
<text x="228" y="70">line FULL</text>  
<text x="235" y="118">400 MW</text>  
</g>  
</svg>

The valley can use 200 MW and send 400 MW, so only 600 of its 900 MW has somewhere to go. Meanwhile the city burns gas to make 1,100 MW. Demand exists; the path does not. This is **congestion curtailment**.

#### The invariant rule

Define the **room** for variable output (solar and wind) in two places:

$$
\text{System room} = \text{all demand} + \text{possible exports} - \text{all must-run output}
$$

$$
\text{Local room} = \text{local demand} + \text{outgoing line limit} - \text{local must-run output}
$$

Let $A$ be the available variable output behind the line. "Positive part" below means: if the subtraction gives a negative number, use zero.

1. **Total curtailed** = positive part of ($A$ − the smaller of the two rooms).
2. **Oversupply part** = positive part of ($A$ − system room). This would be spilled even with unlimited wires inside the system.
3. **Congestion part** = total − oversupply part. This is the extra spill the wires cause.

Splitting in this order is a teaching convention. It applies to this simple layout, where all the variable output sits behind one line.

#### Your turn: both causes at once

> [!question] Faded Example  
> Keep the valley and line from Noon B. City demand is now only 900 MW, and the city's gas plant has a 300 MW floor. There are no exports.
>
> 1. System room = $200 + 900 - 300 =$ ____
> 2. Local room = $200 + 400 - 0 =$ ____
> 3. Total, oversupply and congestion curtailment = ____
> 4. If the line is raised from 400 to 800 MW, how much is rescued?

> [!check]- Answer & Why
>
> 1. System room is **800 MW**.
> 2. Local room is **600 MW**.
> 3. Total is $900-600=$ **300 MW**. Oversupply is $900-800=$ **100 MW**. Congestion is $300-100=$ **200 MW**.
> 4. Only **200 MW**. The new local room is 1,000 MW, but system room is still 800, so the system limit now binds and 100 MW is still spilled.
>
> The line grew by 400 MW and rescued 200. Once one limit is relieved, the next one takes over.

---

### First-Principles Mechanism & Misconceptions

#### Why throw away fuel-free energy?

There is no warehouse (ch03.it01): generation must match consumption plus losses at every instant. If Noon A's extra 200 MW were simply pushed in, frequency would rise. Plants would turn down where they could, and if that were not enough, protective trips could disconnect equipment in an uncontrolled way. Curtailment is the controlled alternative.

Physically, nothing has to be dumped. A solar farm's electronics draw less power from the panels, and a wind turbine can angle its blades to catch less wind.

"Zero fuel cost" means that *making* one more MWh costs almost nothing. It does not mean that *delivering* it somewhere useful is free.

A line can also be "full" below its physical heat limit. Under the **N−1 criterion**, operators hold back room so the grid survives the sudden loss of one element. A map showing a line that is not at its thermal limit does not rule out congestion.

#### System flexibility

**System flexibility** is the ability of the rest of the grid to change what it produces, consumes or moves, fast enough and far enough, to make room. *Where* the flexibility sits matters.

| Remedy | Helps oversupply? | Helps congestion? |
| --- | --- | --- |
| Lower the must-run floor | Yes | Only if the floor is behind the line |
| Move demand into surplus hours | Yes | Only if moved behind the line |
| Export more | Yes, if an export path has room | Only if that path leaves from the sending side |
| Build more line capacity | Only if it reaches new room outside the system | Yes, until another limit binds |
| Storage (examined next unit) | Possibly | Depends on where it sits |
| Keep curtailing | Always available | Always available |

In Noon B, adding 200 MW of noon demand **in the city** rescues nothing: the line is still full. The same demand **in the valley** rescues 200 MW.

#### Diagnosis procedure

```mermaid
flowchart TD
    A["Solar or wind is turned down"] --> B{"With unlimited internal wires, would some still spill?"}
    B -- "Yes" --> C["That amount is oversupply"]
    B -- "No" --> D["Oversupply is zero"]
    C --> E{"Do line limits add more spill?"}
    D --> E
    E -- "Yes" --> F["The extra is congestion"]
    E -- "No" --> G["No congestion part"]
    C --> H["Test: lower floor, shift demand, export, store"]
    F --> I["Test: line capacity, or flexibility behind the line"]
    H --> J{"Yearly benefit above yearly cost?"}
    I --> J
    J -- "Yes" --> K["Adopt the remedy"]
    J -- "No" --> L["Keep curtailing"]
```

#### Reading a real operator report

The California grid operator (CAISO) publishes curtailment counts. It defines curtailment as the difference between actual production and the forecast. For January 1 to May 31, 2025, its report shows 2,189,006 MWh of "local economic" curtailment, 551,380 MWh of "system economic" and a total of 2,741,671 MWh. "Local" refers to dispatch made to mitigate local congestion, and "system" to dispatch made to mitigate system-wide oversupply. [caiso](https://www.caiso.com/documents/wind-solar-real-time-dispatch-curtailment-report-feb-17-2025.pdf)[caiso](https://www.caiso.com/documents/wind-solar-real-time-dispatch-curtailment-report-may-31-2025.pdf)

**Worked reading:**

- **Local share:** $2{,}189{,}006 / 2{,}741{,}671 \approx 80\%$. Divide by the total so the two causes can be compared.
- **System share:** $551{,}380 / 2{,}741{,}671 \approx 20\%$.
- **What it tells you:** in this window, "California has more solar than anyone can use" describes only the smaller category.
- **What it does not tell you:** which lines were full, whether upgrading them pays, or what other seasons or years look like. These are five months of wind and solar combined.

#### Misconception: "The right amount of curtailment is always zero"

> [!question] Predict  
> Noon B's line can be upgraded in three steps of 100 MW each. Each step costs a level yearly payment of $3 million. Each rescued MWh lets a gas plant avoid $40 of marginal cost.
>
| Step | Hours per year the added 100 MW is used to rescue energy |
| --- | --- |
| First | 1,200 |
| Second | 700 |
| Third | 150 |
>
> The three steps together end curtailment. How many should be built if fuel savings are the only benefit counted?

> [!check]- Answer & Why  
> **Refute:** work out each step separately.
>
| Step | Rescued MWh per year | Yearly saving | Yearly payment | Net |
| --- | --- | --- | --- | --- |
| First | 120,000 | $4.8M | $3M | **+$1.8M** |
| Second | 70,000 | $2.8M | $3M | −$0.2M |
| Third | 15,000 | $0.6M | $3M | −$2.4M |
>
> **Build one step.** All three together save $8.2M and cost $9M, a net of −$0.8M. Here, forcing curtailment to zero is worse than building nothing.
>
> **Repair:** the rare, largest surpluses need equipment that sits idle most of the year. Compare the *next* slice of rescue with the *next* slice of cost. Stop when the cost is higher.
>
> **Boundary:** if avoided pollution or better reliability is also worth something, count it. An extra benefit of about $3 per rescued MWh would justify the second step. The right amount depends on the numbers; it is not automatically zero, and it is not automatically large either.

The same logic applies to building solar. A farm that is curtailed at some spring noons may still be worth building for what it delivers in other hours.

---

### Contrasting Cases

| Feature | Sunny spring noon on the island | Windy night behind a full line | **Non-example:** solar at 9 p.m. | **Non-example:** farm offline for repair |
| --- | --- | --- | --- | --- |
| Could it produce now? | Yes | Yes | No | No, equipment is out |
| Why is output missing? | Whole system lacks room | Path out lacks room | No sunlight | Maintenance |
| Label | Oversupply curtailment | Congestion curtailment | Predictable variability | Outage |
| First remedy to test | Flexibility anywhere in the system | Wires, or flexibility behind the line | Another supply source | Repair |

Two lessons: curtailment is not only a solar or noon problem, and low output is not by itself curtailment.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: why might a grid turn down a wind farm while gas plants are still running? Give two distinct causes.

> [!check]- Answer & Why  
> **Oversupply:** the gas plants are at their must-run minimum, and demand plus exports cannot absorb the rest.
>
> **Congestion:** the gas plants that could turn down are on the far side of a limited path, so the wind power cannot replace them.
>
> Both follow from the need to balance supply and demand instantly, within what the wires can safely carry.

> [!question] 2. Discrimination  
> At 3 a.m., a wind region has 700 MW available, 150 MW of local demand, no must-run plant and a 300 MW line to a city. The city has 2,000 MW of demand and a 500 MW gas floor. There are no exports. How much is curtailed, and why?

> [!check]- Answer & Why  
> Local room is $150+300=450$ MW, so $700-450=250$ MW is curtailed. System room is $150+2{,}000-500=1{,}650$ MW, far above 700. **All 250 MW is congestion.** Night-time does not make it oversupply; the two room calculations decide.

> [!question] 3. Novel transfer: a rate case  
> A regulated utility asks its commission to approve a line "to eliminate curtailment". Curtailment is 200,000 MWh a year. The utility's own study shows that 150,000 MWh would still be curtailed with unlimited line capacity. The line needs a level yearly payment of $5M, and avoided gas marginal cost is $50 per MWh. The line reaches no new export market. What should the commission conclude?

> [!check]- Answer & Why  
> The line can rescue **at most** $200{,}000-150{,}000=50{,}000$ MWh, worth $50{,}000 \times 50 = $2.5$M a year. That is half the $5M payment, so fuel savings do not justify it, and "eliminate curtailment" is false.
>
> The commission should ask what other benefits are claimed, with evidence, and what flexibility options could reach the 150,000 MWh of oversupply.
>
> It should also notice the incentive. A regulated utility is often allowed to earn a profit on approved equipment it owns. That can favor building something over a cheaper fix that it does not get to own. Spending more is not proof of doing the job well.

> [!question] 4. Spiral link  
> Return to the chart where solar is switched off at noon (ch01.it03). A friend says, "Just leave it on. The extra can wait in the wires until evening." What is wrong, and what one test would tell you why the solar was switched off?

> [!check]- Answer & Why  
> Wires move power; they do not hold it for the evening. Supply must meet demand instantly (ch03.it01), so unabsorbed output pushes frequency up.
>
> **The test:** ask whether the system could use the energy if its internal wires were unlimited. If not, that amount is oversupply. Spill beyond that amount is congestion. The chart alone may not separate them, so you also need the map and line limits.

---

### Retention Anchors

**Primitives**

- **Curtailment:** output that was available but deliberately not produced.
- **Oversupply curtailment:** the whole system lacks room.
- **Congestion curtailment:** the path to the room is too small.
- **System flexibility:** the ability to change production, consumption or flows to make room, in the right place and time.

**Causal edges**

- Demand low + variable output high + must-run floor → oversupply
- Variable output behind a limited path → congestion
- Relieve one limit → the next limit may bind
- Each further slice of rescue often gets used less → its value falls

**Refuted**

- "Curtailment should always be zero." The last slice of rescue can cost more than it is worth.
- "Curtailed means nobody wants the power." It may be a wire problem.
- "A bigger line fixes curtailment." It cannot by itself fix a system with no room.
