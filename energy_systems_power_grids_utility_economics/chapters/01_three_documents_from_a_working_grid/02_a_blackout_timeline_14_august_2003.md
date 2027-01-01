## A Blackout Timeline: 14 August 2003

### Advance Organizer

- **Where this sits:** This is the first of the three documents from a working grid: an account of a failure, written after the fact.
- **Stocks and feedback refresher:** A stock is an amount that builds up or drains, and a reinforcing loop is a change that pushes itself further in the same direction.
- **Power path refresher:** Generation makes power, transmission lines carry it long distances, distribution delivers it locally, and load is what uses it.
- **Problem solved:** A timed outage report lists many events. You will learn to tell which one started a chain, which circumstances let it spread, and which equipment switched itself off.

A **post-mortem timeline** is a time-stamped list of what happened, assembled after a failure in order to explain it. The times tell you the order. They do not, by themselves, tell you the cause.

> [!question] Entry Prediction  
> On a warm August afternoon in 2003, about 50 million people in the United States and Canada lost power. Commit to one explanation before reading on.
>
> - **A.** People used more power than the power plants could make.
> - **B.** One large failure knocked everything out at once.
> - **C.** Several problems stacked up, each leaving less room for the next.

> [!check]- Answer & Why  
> **C.** Demand was normal for August, and no single early event took the grid down. Losses of equipment and of information built up over hours, until the remaining lines could not absorb one more shift of power. If you chose A or B, the worked example below shows exactly where that picture fails.

### Concrete-to-Abstract Model

#### Words you need first

| Term | Plain meaning |
| --- | --- |
| Line | A set of wires carrying power between two points |
| kV (kilovolt) | A measure of the electrical "push" on a line. In this account, 345 kV lines are the major routes and 138 kV lines are smaller ones |
| Rating | The most a line is meant to carry. An **emergency rating** is a limit that applies for unusual, short-term conditions |
| Fault | Current escaping where it should not, such as from a wire into a tree |
| Relay and breaker | The relay is the sensor that decides; the breaker is the switch that opens |
| Trip | To switch off or disconnect automatically |
| Cascade | A chain reaction in which each disconnection helps cause more |
| FE | FirstEnergy, an electricity company in Ohio |
| MISO | A second organisation that monitored the wider region, including FE's area |

#### The concrete case

All times are US Eastern Daylight Time on 14 August.

| Time | Entry |
| --- | --- |
| 12:15 | A MISO computer model of the regional grid stops giving usable results (until 16:04) |
| 13:31 | Eastlake 5, a power-making unit in northern Ohio, shuts down |
| 14:02 | The Stuart–Atlanta 345 kV line in southwestern Ohio touches a tree and disconnects |
| 14:14 | Shortly after this, FE's alarm software fails without the control room realising |
| 15:05 | FE's Harding–Chamberlin 345 kV line hits a tree and disconnects |
| 15:32 | FE's Hanna–Juniper 345 kV line hits a tree and disconnects |
| 15:39 onward | FE's smaller 138 kV lines begin failing one after another |
| 15:41 | FE's Star–South Canton 345 kV line disconnects after tree contact |
| 16:05:57 | FE's Sammis–Star 345 kV line disconnects |
| 16:06 to about 16:13 | Lines and power units drop out across a wide region |

#### What the investigators measured

The first three FE line losses did not need an overload. When they disconnected, Harding–Chamberlin was at only 44% of its rating, Hanna–Juniper at 88%, and Star–South Canton at 93% of its emergency rating. The trees had grown close enough that the lines failed while still inside their limits. [energy](https://www.energy.gov/sites/prod/files/oeprod/DocumentsandMedia/BlackoutFinal-Web.pdf)

Sammis–Star was different. It was loaded beyond 120% of its rating and had no fault at all. Its relay saw the very heavy flow, read it as a fault farther away, and opened the line. [energy](https://www.energy.gov/sites/prod/files/oeprod/DocumentsandMedia/BlackoutFinal-Web.pdf)

By the end, more than 508 generating units at 265 power plants had dropped out. The lost load was 61,800 MW, which is 61.8 GW. [energy](https://www.energy.gov/sites/prod/files/oeprod/DocumentsandMedia/BlackoutFinal-Web.pdf)[emp.lbl.gov](https://emp.lbl.gov/publications/final-report-august-14-2003-blackout)

#### Protective disconnection

A **protective disconnection** is equipment switching itself, or a part of the grid, off to prevent damage or to stop a fault. A household breaker does the same thing.

Two points matter:

1. It acts on what its own sensor measures. It does not first ask whether the rest of the grid can cope. This is the network of independent parts again: local signals, no central command for each decision.
2. It can work as designed and still make things worse elsewhere. The power that line was carrying immediately shifts to other paths. It does not wait in the broken line the way petrol waits in a tank.

The picture below shows one tree-contact trip.

<!-- tapestry-visual:start id=ch01.it02.v1 -->
![A sagging power line touches a tree, a substation switch opens that line, and two neighbouring lines carry increased power.](Attachments/ch01_it02_v1.jpg)
*The line protects itself by disconnecting, and its neighbours inherit the flow. Schematic, not to scale.*
<!-- tapestry-visual:end id=ch01.it02.v1 -->

A wire also behaves like the bathtub. Heat in the wire is a stock: current adds heat, and the surrounding air removes it. More current raises the temperature, the metal lengthens, and the wire hangs lower.

#### The structural diagram

```mermaid
flowchart TD
  H["15:05 Harding-Chamberlin disconnects: starts the line chain"]
  S["Its flow shifts to other lines"]
  L["Those lines carry more"]
  N["Another line disconnects"]
  X["16:05:57 Sammis-Star disconnects: starts the wide cascade"]
  W["Wide blackout"]
  T["Condition: trees too close"]
  E["Condition: Eastlake 5 out"]
  A["Condition: alarms dead, staff unaware"]
  M["Condition: regional model unreliable"]
  H --> S --> L --> N
  N -->|"reinforcing loop"| S
  N --> X --> W
  T -.-> H
  T -.-> N
  E -.->|"less spare room"| L
  A -.->|"delays action"| L
  M -.->|"delays action"| L
```

Solid arrows show one event pushing the next. Dotted arrows show circumstances that made a push more likely, larger or harder to stop.

#### The invariant

- A **trigger** is the event that sets a particular chain moving. Always say which chain.
- A **contributing condition** is a circumstance already in place while the chain runs, which makes it more likely, bigger or harder to stop.
- A **protective disconnection** is a piece of equipment taking itself or a part of the grid out of service.

These labels can overlap. Sammis–Star's trip was a protective disconnection **and** the trigger of the wide cascade.

### Worked → Faded Practice + Misconception Repair

#### Worked part 1: why one trip can cause the next

These numbers are invented. Three identical lines, each rated 500 MW, share 900 MW equally. Real grids do not split flow this evenly.

| Stage | Lines in service | Flow on each | Percent of rating | What happens |
| --- | --- | --- | --- | --- |
| Start | 3 | $900/3 = 300$ MW | 60% | Normal |
| One line hits a tree | 2 | $900/2 = 450$ MW | 90% | Still within limits, little spare room |
| A second line hits a tree | 1 | $900/1 = 900$ MW | 180% | Far over its limit |
| The last line protects itself | 0 | 0 MW | n/a | The load is cut off |

**Why each step matters:**

- The first loss is survivable because the grid has **redundancy**: other parts can cover for a failed one.
- The second loss uses up that cover.
- The third follows from the first two.
- Generation could still make 900 MW, and the load still wanted 900 MW. The **path** between them failed.

#### Worked part 2: labelling the 2003 account

Use this procedure:

1. Name the outcome you are explaining.
2. Mark every automatic disconnection.
3. Find the trigger: the event after which each step pushes the next.
4. Test each remaining item: "Without this, would the chain be less likely, smaller or easier to stop?"

| Entry | Label | Reason |
| --- | --- | --- |
| Eastlake 5 shuts down | Contributing condition | It did not start the line chain, but line loadings ran notably higher without it [tika.apache.org](https://corpora.tika.apache.org/base/docs/govdocs1/394/394515.pdf) |
| Stuart–Atlanta trips | Protective disconnection that fed a condition | It had no direct electrical effect on FE's system, but it added to MISO's monitoring problem [tika.apache.org](https://corpora.tika.apache.org/base/docs/govdocs1/394/394515.pdf) |
| Alarm software fails | Contributing condition | Staff lost the warning that should have prompted action |
| Trees too close | Contributing condition | It let lines fail below their limits. It has a duration, not a single timestamp |
| Harding–Chamberlin trips | Protective disconnection and trigger of the line chain | Its flow moved onto other lines, and the losses mounted from here |
| Sammis–Star trips | Protective disconnection and trigger of the wide cascade | After it, the spread ran far beyond northern Ohio |

The earliest entry, at 12:15, is a monitoring problem. It moved no power and tripped no line. **First in the list is not the same as trigger.**

#### Faded practice: a storm in Harbor Town

This account is invented. Three lines feed the town, each rated 250 MW. Assume lines in service share the flow equally.

| Time | Entry |
| --- | --- |
| 13:00 | Line B is switched off for planned repair. Line A carries 200 MW and Line C carries 150 MW |
| 13:20 | The control-room screen freezes and no one notices |
| 15:10 | Line A touches a branch and its breaker opens |
| 15:11 | All the flow moves to Line C |
| 15:14 | Line C's relay opens it, and the town goes dark |

The outcome is the town blackout. The automatic disconnections are A at 15:10 and C at 15:14.

> [!question] Complete steps 3 and 4  
> Name the trigger. Name the contributing conditions. Then calculate Line C's loading as a percentage of its rating after 15:11, and say what it would have been with Line B in service.

> [!check]- Answer & Why
>
> - **Trigger:** Line A's trip at 15:10, because it starts the shift of flow that takes out Line C.
> - **Contributing conditions:** Line B being out, and the frozen screen.
> - **Loading with B out:** $(200+150)/250 = 350/250 = 140\%$.
> - **Loading with B in:** B and C would share 350 MW, giving 175 MW each, or $175/250 = 70\%$.
>
> **Why:** Removing the B outage stops the chain, so it matters greatly even though it broke nothing and was planned. The frozen screen removed a chance to act. Four minutes is short, so the account alone does not show that staff would have succeeded.

#### Misconception repair

**"The first thing that broke is the whole cause."**  
An early failure can be survivable on its own. In 2003 the grid kept running after Eastlake 5 shut down. The investigators described several families of causes, including tree control, the company's awareness of its own system, and weak support from regional monitoring. They concluded that the blackout could have been prevented. [energy](https://www.energy.gov/sites/prod/files/oeprod/DocumentsandMedia/BlackoutFinal-Web.pdf)

**"Blackouts happen only when there is too little generation."**  
Shortage can cause blackouts, but it is not the only route. The report found that 14 August was not a capacity or energy emergency. The emergency was overloaded transmission lines. Your three-line table showed the same thing: enough power available, and no working path to deliver it. [energy](https://www.energy.gov/sites/prod/files/oeprod/DocumentsandMedia/BlackoutFinal-Web.pdf)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the mechanism  
> In three or four sentences, explain how a disconnection that protects one line can endanger the whole grid. Use the words **reinforcing loop**.

> [!check]- Answer & Why  
> A line that trips is protected from damage or stops feeding a fault. Its flow shifts to the remaining lines, which now carry more. That raises the chance that another line sags, overloads or trips, which shifts still more flow onto fewer lines. This is a reinforcing loop, and it keeps running until there is enough spare room to absorb the shift, something intervenes, or the affected area is cut off.
>
> **Why it matters:** A device can do its own job correctly while the network as a whole gets worse.

> [!question] 2. A new account  
> A city uses 110 MW. A distant plant can make 200 MW and sends power over two cables, each rated 90 MW and sharing flow equally. A generator inside the city normally supplies 40 MW of the demand.
>
| Time | Entry |
| --- | --- |
| 08:00 | A streetlamp circuit fails in one neighbourhood |
| 10:00 | The city generator is shut down for maintenance |
| 11:30 | A software update leaves the control-room display showing old readings |
| 12:05 | Lightning strikes the North cable and protection opens it |
| 12:09 | Protection opens the South cable and the city loses power |
>
> A resident says: "The streetlamp failed first, so it started this. Anyway, blackouts mean we ran out of generation." Assess both claims. Then identify the trigger, the contributing conditions and the protective disconnections, using numbers.

> [!check]- Answer & Why
>
> - **Streetlamp:** Unrelated on this evidence. Coming first does not connect it to the chain.
> - **Shortage:** Not supported. The distant plant could make 200 MW against 110 MW of demand.
> - **Trigger:** The lightning strike on the North cable at 12:05.
> - **Protective disconnections:** North at 12:05 and South at 12:09.
> - **City generator off:** A contributing condition. Before the strike, each cable carries $110/2 = 55$ MW. After it, South carries 110 MW, or $110/90 \approx 122\%$.
> - **The counterfactual:** With the city generator supplying 40 MW, South would carry only $110 - 40 = 70$ MW, within its rating.
> - **Old readings:** A contributing condition if accurate readings would have allowed some action within four minutes. The account does not establish that.
>
> **Why:** The cause is a combination. Lightning started the chain, and the missing local generator turned a survivable cable loss into a blackout. Total generating ability was sufficient, but it could not all reach the city.

### Retention Anchors

**Core primitives**

| Primitive | Question to ask |
| --- | --- |
| Post-mortem timeline | What happened, and in what order? |
| Trigger | Which event set *this* chain moving? |
| Contributing condition | What was already true that made it likelier, bigger or harder to stop? |
| Protective disconnection | What equipment took itself or part of the grid out of service? |

**Causal edges**

- A line disconnects → its flow shifts → other lines carry more → further trips become more likely.
- Less spare equipment → less room to absorb the next loss.
- Lost information → delayed action → the loop runs longer.
- More current → hotter wire → more sag → higher chance of touching something.

**Boundary conditions**

- Order in time does not prove cause.
- Not every disconnection spreads, because redundancy often absorbs it.
- "Trigger" depends on the chain you name. The line chain and the wide cascade started at different entries.
- Equal sharing of flow is a teaching simplification.
- Too little generation can cause an outage, but an outage does not prove there was too little.
