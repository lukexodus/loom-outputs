## The Last Defense: Load Shedding and Generator Trips

### Advance Organizer

**Where you are:** You are in *Balance Every Second*, where supply and demand must match at every instant.

**Refresher:** Reserves come in layers that act over seconds, minutes and hours to replace lost generation.

**The problem this unit solves:** Sometimes the loss is bigger or faster than the reserves can cover. There is no tank of spare electricity in the wires to draw down, and even a battery has a limited rate and a limited amount of energy. Once supply cannot rise fast enough, the remaining quick option is to **make demand smaller**.

> [!question] Entry Prediction  
> A grid is supplying 30,000 MW when it suddenly loses 2,000 MW of generation. Reserves can replace only 1,000 MW. Which choice is likely to keep **more** people powered ten minutes later?
>
> - **A.** Disconnect nobody.
> - **B.** Deliberately disconnect about 1,000 MW of customers.
>
> Write down your choice and the chain of events you expect.

> [!check]- Answer & Why  
> **B**, if the remaining gap would push frequency far enough, or hold it low long enough, for more generators to disconnect. Under A everyone is on at first, but the 1,000 MW gap remains. If another generator then drops off, the gap grows and many more customers are at risk. Under B some people lose power for certain, so that the machines supplying everyone else stay connected.

### Concrete-to-Abstract Model

#### Concrete: Great Britain, 9 August 2019

Britain's grid normally runs at 50 Hz (cycles per second). Late on a Friday afternoon, after a lightning strike on a transmission line, several sources of power were lost in quick succession. The running total of lost generation built up like this: [neso](https://www.neso.energy/document/152346/download)

| Order | What was lost | MW | Running total (MW) |
| --- | --- | --- | --- |
| 1 | Hornsea offshore wind farm | 737 | 737 |
| 2 | Little Barford power station, steam turbine | 244 | 981 |
| 3 | Small generators on local networks | 500 | 1,481 |
| 4 | Little Barford, first gas turbine | 210 | 1,691 |
| 5 | Little Barford, second gas turbine | 187 | 1,878 |

Frequency dropped to 48.8 Hz. At that setting, automatic switches disconnected roughly 1 GW of demand, about 5% of the total. About 1.1 million customers were without power for between 15 and 45 minutes. The rest of the country's grid kept running. [ofgem](https://www.ofgem.gov.uk/sites/default/files/docs/2020/07/national_grid_eso_report_lfdd_9_august_2019.pdf)[neso](https://www.neso.energy/document/152346/download)

#### Three terms for what you just saw

**Load shedding** means disconnecting customers on purpose to reduce demand. It comes in two forms:

- **Automatic:** A *relay* (a device that watches a measurement and opens a switch at a preset value) cuts a block of customers when frequency falls to its setting. No phone call is needed. Every relay reads the same shared signal, the frequency.
- **Operator-ordered:** People in the control room tell local network companies to disconnect a stated number of MW. When the cuts are passed from one group of customers to another, they are called *rotating* or *rolling* blackouts.

A **generator self-protection trip** is a generator disconnecting *itself* to avoid damage. Large turbines are built to spin close to one speed, and running too far from it can harm them. Generators can also trip for other reasons, such as a fault inside the plant, as happened at Little Barford.

An outage is **controlled** when someone, or a preset plan, chose what to disconnect in order to keep the rest working. It is **uncontrolled** when equipment drops out to protect itself and nobody chooses who is left.

#### Representational: two paths from the same shock

```mermaid
flowchart TD
    A["Generation is lost"] --> B["Frequency falls"]
    B --> C["Reserves respond"]
    C --> D{"Gap closed?"}
    D -->|Yes| E["Everyone stays on"]
    D -->|No| F{"Enough demand shed in time?"}
    F -->|Yes| G["Some customers off on purpose"]
    G --> H["Gap closes and the rest stay on"]
    F -->|No| I["More generators may trip"]
    I -->|"Gap grows"| B
    I --> J["Uncontrolled outage, possibly total collapse"]
```

The loop from "more generators may trip" back to "frequency falls" is **reinforcing feedback**: the result of the problem makes the problem bigger. Load shedding is **balancing** action: it pushes against the fall.

#### Abstract: the invariant

In a simplified snapshot, where $L$ is generation lost and $R$ is the replacement power that reserves have delivered:

$$
\text{Gap} = L - R
$$

To stop the fall, demand removed must be **at least about as large as the gap**, and it must be removed **before** further trips enlarge it.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: why 2019 needed shedding

**Simplification:** assume the reserves deliver everything they were sized for. The operator was required to cover a loss of 1,000 MW. [files.engineering.com](https://files.engineering.com/files/c26e4bb6-a524-4c3c-96dd-cca7e0f33ffa/20190816_NGESO_incident_report_lfdd_-_summary_-_final.pdf)

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Check after the first two losses | $981 < 1{,}000$ | The loss is still within what reserves were sized for. |
| 2. Add the small generators | $1{,}481 > 1{,}000$ | The loss has now outgrown the plan. |
| 3. Find the gap after loss 4 | $1{,}691 - 1{,}000 = 691$ MW | Reserves cannot fill this part. |
| 4. Compare with demand cut | $931 > 691$ MW | The first automatic block was large enough on paper. |
| 5. Test the fifth loss | $1{,}878 - 1{,}000 = 878$ MW | The same block still covers it on paper. |

**A real-world catch:** a disconnected neighbourhood may contain small generators, which are cut off along with the homes. The net relief is then smaller than the 931 MW figure. One academic analysis suggests this removed much of the intended benefit, so treat step 4 as an upper estimate of the help. Control-room actions to add generation also contributed to the recovery. [strathprints.strath.ac.uk](https://strathprints.strath.ac.uk/77056/1/MacIver_etal_EPSR_2021_An_analysis_of_the_August_9th_2019_GB_transmission_system.pdf)

Britain's automatic scheme is a staircase. The 2019 event used only the first of nine stages, with more stages held back for a deeper fall. [publishing.service.gov.uk](https://assets.publishing.service.gov.uk/media/5e0e1fa9e5274a0fa7b4d96a/e3c-gb-power-disruption-9-august-2019-final-report.pdf)

#### Second case: Texas, 15 February 2021

Texas runs at 60 Hz and has very limited links for importing power. In a severe freeze, many generators failed, mainly from frozen equipment and fuel supply problems. The operator, ERCOT, ordered a first 1,000 MW of shedding at 1:20 a.m., then more. Frequency still fell. Look at what was waiting below: [nerc](https://www.nerc.com/globalassets/our-work/reports/event-reports/february_2021_cold_weather_report.pdf)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 390" width="100%" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>Texas frequency ladder (svg_diagram)</title>  
<desc>Generator trips are permitted after nine minutes at 59.4 hertz or below, while automatic load shedding starts lower, at 59.3 hertz.</desc>  
<text x="340" y="20" text-anchor="middle" font-size="15" font-weight="bold">Texas frequency ladder (svg_diagram)</text>  
<text x="320" y="46" text-anchor="end" font-weight="bold">Automatic shedding: demand cut</text>  
<text x="360" y="46" font-weight="bold">Generator may trip: supply lost</text>  
<rect x="60" y="132" width="560" height="12" fill="`#e69500`" opacity="0.35" />  
<line x1="340" y1="60" x2="340" y2="370" stroke="currentColor" stroke-width="2" />  
<circle cx="340" cy="60" r="4" />  
<text x="360" y="65">60.0 Hz: normal</text>  
<text x="320" y="108" text-anchor="end">Orange band: generator clock runs,</text>  
<text x="320" y="124" text-anchor="end">but no automatic cut yet</text>  
<line x1="340" y1="132" x2="620" y2="132" stroke="`#d9534f`" stroke-width="2" />  
<text x="360" y="127">59.4 Hz or below: after 9 minutes</text>  
<line x1="60" y1="144" x2="340" y2="144" stroke="`#2f80ed`" stroke-width="2" />  
<text x="320" y="161" text-anchor="end">59.3 Hz: at least 5% of load</text>  
<line x1="60" y1="192" x2="340" y2="192" stroke="`#2f80ed`" stroke-width="2" />  
<text x="320" y="187" text-anchor="end">58.9 Hz: at least 15% in total</text>  
<line x1="60" y1="240" x2="340" y2="240" stroke="`#2f80ed`" stroke-width="2" />  
<text x="320" y="235" text-anchor="end">58.5 Hz: at least 25% in total</text>  
<line x1="340" y1="252" x2="620" y2="252" stroke="`#d9534f`" stroke-width="2" />  
<text x="360" y="247">58.4 Hz or below: after 30 seconds</text>  
<line x1="340" y1="300" x2="620" y2="300" stroke="`#d9534f`" stroke-width="2" />  
<text x="360" y="295">58.0 Hz or below: after 2 seconds</text>  
<line x1="340" y1="360" x2="620" y2="360" stroke="`#d9534f`" stroke-width="2" />  
<text x="360" y="355">57.5 Hz or below: no delay required</text>  
</svg>

These are the ERCOT settings in force during the event. Frequency fell to 59.302 Hz, just above the first automatic step, while the generator clock was running. **Operators had to order the cuts themselves.** Had the frequency stayed below 59.4 Hz for nine minutes, about 17,000 MW of generation could have tripped, risking a complete blackout. [nerc](https://www.nerc.com/globalassets/our-work/reports/event-reports/february_2021_cold_weather_report.pdf)[sciencedirect](https://www.sciencedirect.com/science/article/am/pii/S0378779623000135)

> [!question] Faded step 1: read the clock  
> Frequency stayed below 59.4 Hz for 4 minutes 23 seconds before recovering above it. How much of the nine-minute allowance remained?

> [!check]- Answer & Why  
> $9{:}00 - 4{:}23 = 4{:}37$, or 4 minutes 37 seconds. This was the margin before those trips were due. It does not mean everything was fine: generators kept failing for other reasons, so operators had to keep cutting demand.

> [!question] Faded step 2: the price of waiting  
> A practice island grid loses 1,500 MW. Reserves deliver 600 MW. Customers can be shed only in 500 MW blocks.
>
> 1. Worked for you: the gap is $1{,}500 - 600 = 900$ MW.
> 2. **You:** How many blocks are needed now?
> 3. **You:** Suppose nobody acts in time and a 1,200 MW generator trips. With no extra reserve, how many blocks are needed then?

> [!check]- Answer & Why  
> **Now:** $900 / 500 = 1.8$, so **2 blocks** (1,000 MW). Round up, because one block leaves a 400 MW gap.
>
> **After the trip:** the gap is $900 + 1{,}200 = 2{,}100$ MW, and $2{,}100 / 500 = 4.2$, so **5 blocks** (2,500 MW). Delay turned a 2-block problem into a 5-block one. In a real grid there might be no time to carry out the larger cut at all.

#### Misconception repair

**"Rotating outages mean the grid has already collapsed."**

No. They are an action taken by a grid that is still running, in order to keep it running. ERCOT's cuts peaked at 20,000 MW while the system as a whole stayed up. [nerc](https://www.nerc.com/globalassets/our-work/reports/event-reports/february_2021_cold_weather_report.pdf)

"Controlled" does **not** mean harmless, fair or brief. In Texas, more than 4.5 million people lost power, some for four days, and at least 210 people died, with most of the deaths connected to the outages. Cuts that were meant to rotate did not reliably do so at that scale. Some also cut power to natural gas facilities that generators depended on for fuel. [nerc](https://www.nerc.com/globalassets/our-work/reports/event-reports/february_2021_cold_weather_report.pdf)

**"Generators stay connected however far frequency falls."**

No. The red lines in the ladder show permitted trip points. A falling frequency can remove supply exactly when supply is most needed.

|  | Controlled outage | Uncontrolled outage |
| --- | --- | --- |
| Who or what selects the cuts | Operator or preset shedding plan | Equipment protecting itself |
| What is preserved | The rest of the running grid | Possibly little or nothing in the affected area |
| Recovery | Reconnect blocks as supply allows | Restart generators and rebuild the grid piece by piece |

**Link to 14 August 2003:** In your earlier blackout timeline, protective disconnections removed equipment one piece after another. Investigators concluded that timely load shedding in the Cleveland–Akron area could have prevented the wider spread. That failure involved overstressed power lines more than a shortage of generation, but the lesson carries over: a smaller chosen cut can prevent a larger unchosen one.

### Exit Check (Production & Transfer)

> [!question] 1. Explain it to a neighbour  
> Your neighbour lost power in a deliberate cut and says, "They failed to keep the lights on, so what was the point?" Explain the point in three or four sentences, using *frequency*, *generator trip* and *controlled*.

> [!check]- Answer & Why  
> A strong answer: "Supply fell below demand and reserves could not close the gap quickly enough, so frequency dropped. If it had stayed low or fallen further, generators could have tripped to protect themselves, making the gap bigger. A controlled cut removed some demand so that the remaining generators could stay connected and serve others."
>
> A complete judgement also admits that your neighbour was harmed, and that *why* the supply ran short is a separate question. Shedding can be the right emergency action and still follow poor preparation.

> [!question] 2. Judge a new proposal  
> A 50 Hz island's generators may trip **immediately** at 47.5 Hz or below. A proposal moves all automatic load shedding from 49.0 Hz down to 47.4 Hz, "so customers are disconnected only when absolutely necessary." Would you approve it?

> [!check]- Answer & Why  
> **Reject it.** At 47.4 Hz, shedding would begin only *after* frequency had passed the level where generators may already have left. The cut would face a much larger gap, or come too late altogether. Automatic shedding needs to act well **above** the trip points, with room for measurement and switching delay, and preferably in several steps so that no more customers are cut than necessary.

> [!question] 3. Read a post-mortem line  
> "Total loss was 1,200 MW. Reserves supplied 800 MW. Shedding disconnected 500 MW of homes, so the grid gained 500 MW of relief." What should you check before accepting the last claim?

> [!check]- Answer & Why  
> Check **what else was on the disconnected circuits**. If they included, say, 150 MW of rooftop solar or other small generators that were producing at the time, and the 500 MW was the customers' total use, the net relief was only $500 - 150 = 350$ MW. The gap was $1{,}200 - 800 = 400$ MW, so 350 MW would not have closed it. Also check whether 500 MW already meant net demand, to avoid subtracting the local generation twice.

### Retention Anchors

**Core primitives**

- **Load shedding:** disconnecting demand on purpose, automatically or on operator orders.
- **Self-protection trip:** a generator disconnecting itself to avoid damage.
- **Controlled vs. uncontrolled:** a chosen partial loss vs. equipment dropping out with no overall choice.

**Causal edges**

- Unfilled supply gap → falling frequency → possible generator trips → larger gap.
- Timely shedding → smaller gap → less risk of further frequency-related trips.

**Boundary conditions**

- Shedding is a last defense, used when reserves are not enough.
- It must be large enough, fast enough and set above the generator trip points.
- Net relief can be smaller than the headline MW if local generators are cut too.
- It restores balance but does not repair the cause of the shortage, and it can do serious harm.
