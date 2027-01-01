## Megawatts Versus Megawatt-Hours of Storage

### Advance Organizer

On August 14, 2020, California ran short of power on a hot evening. At 6:38 p.m. the grid operator declared its most serious emergency level and ordered utilities to shed a total of 1,000 MW. "Shedding" means deliberately switching some customers off so that the whole grid does not fail. [aquarius.riversideca.gov](https://aquarius.riversideca.gov/clerkdb/0/doc/325087/Page1.aspx)

California also has the opposite problem. In 2024 its main grid operator curtailed 3.4 million MWh of large-scale wind and solar output. Curtailed means the power could have been produced but was deliberately turned down. [eia](https://www.eia.gov/todayinEnergy/detail.php?id=65364)

A surplus at some hours and a shortage at others makes storage sound like the obvious fix. To judge any storage proposal, you need to know **how fast** it can deliver and **how much** it can deliver.

**Two refreshers:**

- Power (MW) is a rate, energy (MWh) is an amount, and energy equals power times time.
- Electricity cannot sit in a tank. A storage device converts it into another form and later converts it back, losing some on the way.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. A utility proposes a "100 MW battery." The evening shortfall is 100 MW from 6 p.m. to 10 p.m. Does the battery cover it: yes, no, or can't tell?
> 2. Battery A is rated 100 MW and holds 400 MWh. Battery B is rated 200 MW and holds 400 MWh. Each starts full and feeds a steady 50 MW load. Which lasts longer?

> [!check]- Answer & Why
>
> 1. **Can't tell.** "100 MW" says how fast the battery can deliver, not for how long. Covering this shortfall takes 400 MWh, and the proposal does not say how many MWh there are.
> 2. **They last the same time: 8 hours.** Both hold 400 MWh and both are drained at 50 MW. Battery B could be drained faster, but this load does not ask it to.

### Intuition to Formalism

#### Concrete: two water tanks

Picture a huge tank with a thin spout beside a small tank with a wide spout. The huge tank holds a lot of water but releases it slowly. The small tank can gush, but it is soon empty.

<!-- tapestry-visual:start id=ch05.it05.v1 -->
![A large water tank with a thin spout releasing a trickle, beside a small tank with a wide spout releasing a heavy gush.](Attachments/ch05_it05_v1.webp)
*Tank size stands for energy (MWh); spout width stands for the fastest rate of delivery (MW).*
<!-- tapestry-visual:end id=ch05.it05.v1 -->

**The mapping:** tank size stands for MWh, and spout width stands for MW. A wider spout adds no water.

**Where the picture breaks:**

- A water tank holds the very thing it releases. A battery does not hold electricity. It holds a changed chemical state that must be converted back.
- A draining tank flows more weakly as the water level falls. Do not assume a battery's output fades that way.
- Refilling a battery takes more energy than you later get out.

#### The three terms

| Term | Plain meaning | Unit | Tank picture |
| --- | --- | --- | --- |
| **Power rating** | The fastest rate at which the device can deliver energy (or absorb it) | MW | Spout width |
| **Energy capacity** | The most energy it can deliver, starting full | MWh | Tank size |
| **Duration** | How long it can run at its full power rating, starting full | hours | Time to empty with the tap fully open |

A label such as **100 MW / 400 MWh** gives the first two, and the third follows: $400 \div 100 = 4$ hours.

**Conventions used here:** the device starts full when discharging, and MWh means energy that actually reaches the grid. In a real filing, check this, because a quoted figure may include energy the owner cannot or will not use.

#### Representational: height is MW, area is MWh

Here is an invented evening shortfall, meaning demand that other sources cannot meet. Each value is the average for that hour.

| Hour starting | 6 p.m. | 7 p.m. | 8 p.m. | 9 p.m. |
| --- | --- | --- | --- | --- |
| Shortfall (MW) | 60 | 100 | 100 | 80 |
| Energy in that hour (MWh) | 60 | 100 | 100 | 80 |

The total is **340 MWh**, and the peak is **100 MW**. Now try a 100 MW / 200 MWh battery.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 310" role="img" aria-label="Bar graph of an evening shortfall. A 100 MW, 200 MWh battery covers the first 200 MWh and runs out at 8:24 p.m., leaving 140 MWh uncovered.">   
<title>(svg_diagram) Evening shortfall: height is MW, area is MWh</title>   
<rect x="0" y="0" width="520" height="310" fill="`#ffffff`" />   
<text x="260" y="20" font-size="14" text-anchor="middle" fill="`#111111`">(svg_diagram) Height = MW, area = MWh</text>   
<rect x="60" y="132" width="100" height="108" fill="`#8ec1ee`" stroke="`#1f4e79`" />   
<rect x="160" y="60" width="100" height="180" fill="`#8ec1ee`" stroke="`#1f4e79`" />   
<rect x="260" y="60" width="40" height="180" fill="`#8ec1ee`" stroke="`#1f4e79`" />   
<rect x="300" y="60" width="60" height="180" fill="`#fbd3ae`" stroke="`#a0522d`" stroke-dasharray="5 3" />   
<rect x="360" y="96" width="100" height="144" fill="`#fbd3ae`" stroke="`#a0522d`" stroke-dasharray="5 3" />   
<line x1="60" y1="240" x2="470" y2="240" stroke="`#111111`" />   
<line x1="60" y1="45" x2="60" y2="240" stroke="`#111111`" />   
<line x1="60" y1="60" x2="470" y2="60" stroke="`#111111`" stroke-dasharray="2 4" />   
<text x="465" y="54" font-size="11" text-anchor="end" fill="`#111111`">power rating 100 MW</text>   
<text x="52" y="64" font-size="11" text-anchor="end" fill="`#111111`">100</text>   
<text x="52" y="100" font-size="11" text-anchor="end" fill="`#111111`">80</text>   
<text x="52" y="136" font-size="11" text-anchor="end" fill="`#111111`">60</text>   
<text x="52" y="244" font-size="11" text-anchor="end" fill="`#111111`">0</text>   
<text x="30" y="40" font-size="11" fill="`#111111`">MW</text>   
<text x="110" y="190" font-size="12" text-anchor="middle" fill="`#111111`">60 MWh</text>   
<text x="210" y="155" font-size="12" text-anchor="middle" fill="`#111111`">100 MWh</text>   
<text x="280" y="155" font-size="12" text-anchor="middle" fill="`#111111`">40</text>   
<text x="330" y="155" font-size="12" text-anchor="middle" fill="`#111111`">60</text>   
<text x="410" y="172" font-size="12" text-anchor="middle" fill="`#111111`">80 MWh</text>   
<text x="60" y="256" font-size="11" text-anchor="middle" fill="`#111111`">6 pm</text>   
<text x="160" y="256" font-size="11" text-anchor="middle" fill="`#111111`">7 pm</text>   
<text x="260" y="256" font-size="11" text-anchor="middle" fill="`#111111`">8 pm</text>   
<text x="360" y="256" font-size="11" text-anchor="middle" fill="`#111111`">9 pm</text>   
<text x="460" y="256" font-size="11" text-anchor="middle" fill="`#111111`">10 pm</text>   
<rect x="100" y="278" width="14" height="14" fill="`#8ec1ee`" stroke="`#1f4e79`" />   
<text x="120" y="289" font-size="12" fill="`#111111`">covered: 200 MWh</text>   
<rect x="300" y="278" width="14" height="14" fill="`#fbd3ae`" stroke="`#a0522d`" stroke-dasharray="5 3" />   
<text x="320" y="289" font-size="12" fill="`#111111`">uncovered: 140 MWh</text>   
</svg>

The battery is fast enough, since no bar rises above 100 MW. It does not hold enough. After 160 MWh by 8 p.m., only 40 MWh remain, which at 100 MW lasts 0.4 h. It runs out at **8:24 p.m.**

#### Abstract: one equation, two questions

$$
E = P \times t \qquad t = \frac{E}{P} \qquad P = \frac{E}{t}
$$

Here $E$ is energy, $P$ is power and $t$ is time. Given any two, you can find the third. To say what a system can cover, ask both questions below.

#### Worked example 1: find the duration

The Hornsdale battery in South Australia opened in 2017 at 100MW/129MWh (power rating and energy capacity). These are headline ratings, and the arithmetic below ignores any share held back for particular services. [caradvice](https://www.caradvice.com.au/news/tesla-battery-south-australia/)

1. **Duration at full power:** $129 \div 100 = 1.29$ h, about 1 hour 17 minutes. *Why divide:* each hour at 100 MW uses up 100 MWh.
2. **Run time at 50 MW:** $129 \div 50 = 2.58$ h, about 2 hours 35 minutes. *Why it is longer:* the same amount is being drained at half the rate.
3. **A 150 MW load:** the battery can supply at most 100 MW, so 50 MW is uncovered from the first second. *Why:* stored energy cannot raise the power rating.

#### Worked example 2: find the energy

California's top-level emergency on August 14, 2020 ran from 6:38 to 8:38 p.m. As a simplification, suppose storage had to supply a steady 1,000 MW for those two hours. [ferc](https://www.ferc.gov/sites/default/files/2020-12/California%20Heat%20Events%20Inquiry%20Presentation%2C%20December%2017%2C%202020%20--%20Slides_0.pdf)

1. **Energy needed:** $1{,}000 \times 2 = 2{,}000$ MWh. *Why multiply:* a rate held for a time gives an amount.
2. **A 1,000 MW / 1,000 MWh fleet:** it is fast enough, but lasts only $1{,}000 \div 1{,}000 = 1$ hour.
3. **A 500 MW / 4,000 MWh fleet:** it holds twice the energy needed, yet 500 MW stays uncovered. *Why:* it cannot release that energy fast enough.

This is sizing arithmetic only. It does not show that batteries would have prevented the outages. The official review found several contributing factors, spanning extreme weather conditions, resource adequacy and planning processes, and market practices. [caiso](https://www.caiso.com/documents/caiso-cpuc-cec-issue-final-report-on-causes-of-august-2020-rotating-outages.pdf)

#### Worked example 3: find the power

You must deliver the 340 MWh shortfall in the graph above, over four hours.

1. **Average power:** $340 \div 4 = 85$ MW.
2. **Check the peak:** two hours need 100 MW. An 85 MW rating would fall 15 MW short in each.
3. **Minimum device:** 100 MW and 340 MWh. *Why:* $E \div t$ gives only the average. The power rating must meet the highest moment.

#### Your turn: a curtailment chart

This invented midday chart shows solar surplus that will be curtailed unless a battery absorbs it. Ignore conversion losses here.

| Hour starting | 11 a.m. | 12 noon | 1 p.m. | 2 p.m. |
| --- | --- | --- | --- | --- |
| Surplus (MW) | 150 | 300 | 300 | 150 |

The total surplus is 900 MWh.

> [!question] Faded step  
> Each battery starts empty. For each one, how much is absorbed, how much is still curtailed, and which rating holds it back?
>
> - Battery X: 100 MW / 800 MWh
> - Battery Y: 300 MW / 200 MWh

> [!check]- Answer & Why  
> **X absorbs 400 MWh and 500 MWh is curtailed.** It can take in only 100 MW in each of four hours. It ends half empty, so the **power rating** is what holds it back.
>
> **Y absorbs 200 MWh and 700 MWh is curtailed.** It takes all 150 MWh in the first hour, then another 50 MWh, and is full. The **energy capacity** holds it back.
>
> Both questions apply when filling a store as well as when emptying it.

### First-Principles Mechanism & Misconceptions

#### Why there are two numbers

Different physical parts set them.

- **Power rating** comes from the equipment that converts and carries energy. In a battery this includes the inverter (the electronics that link it to the alternating-current grid), transformers and wires. Too much current overheats equipment, so there is a ceiling on the rate.
- **Energy capacity** comes from how much material is available to hold the converted form. In a battery, that is the quantity of cells.

Pumped hydro storage, which pumps water uphill and later lets it fall through turbines, shows the split clearly. A larger upper reservoir adds MWh. Larger turbines and pipes add MW. With the same reservoir, larger turbines empty it *sooner*.

#### Why it is not like a fuel pile

A gas turbine's MW rating is set by the machine. Its running hours depend on fuel arriving from a pipeline or tank outside it. While fuel keeps arriving and nothing breaks, it can keep going.

A battery has no such delivery line for stored energy. Its supply is whatever was converted and saved earlier, within a fixed capacity. Recharging costs time and more energy than you get back. At 80% round-trip efficiency, getting 400 MWh out requires $400 \div 0.8 = 500$ MWh in.

#### Three misconceptions

> [!question] Predict  
> True or false: "A 100 MW battery can supply 100 MW for as long as it is needed."

> [!check]- Answer & Why  
> **Refute:** False. The original Hornsdale rating of 100 MW with 129 MWh supports that output for only about 1 hour 17 minutes.
>
> **Repair:** Read "100 MW" as "no faster than 100 MW." Then ask, "How many MWh?"

> [!question] Predict  
> True or false: "Upgrading to a higher MW rating gives longer backup."

> [!check]- Answer & Why  
> **Refute:** False. If MWh and load stay the same, run time stays the same. At full output, a higher rating drains the store sooner.
>
> **Repair:** More MW lets you carry a **bigger** load. More MWh lets you carry a given load **longer**.

> [!question] Predict  
> True or false: "Surplus solar can be banked like coal in a yard and drawn whenever wanted."

> [!check]- Answer & Why  
> **Refute:** False. It must be converted as it arrives, no faster than the power rating, into a store of limited size. Some is lost in conversion, and some stored energy can drain away while waiting.
>
> **Repair:** Treat storage as a converter with two ratings and losses, not as a pile of electricity.

**Limits of the simple rule:** $E \div P$ is a first screen. It assumes the stated starting condition, working equipment, and capacity that is fully available for this job. Passing both questions shows that the arithmetic works, not that the plan is reliable or worth its price.

### Contrasting Cases

| Case | MW | MWh | Duration | What to notice |
| --- | --- | --- | --- | --- |
| Hornsdale, 2017 | 100 | 129 | 1.29 h | Short duration |
| Hornsdale after expansion | 150 | 193.5 | 1.29 h | Both ratings rose by half, so duration did not change |
| Invented evening battery | 100 | 400 | 4 h | Same MW as the 2017 case, about three times the duration |
| Invented "big tank, thin spout" | 50 | 600 | 12 h | Lasts long, but cannot carry 100 MW |
| **Non-example:** gas turbine | 100 | no built-in figure | set by fuel supply and equipment | A MW rating alone does not imply storage |
| **Non-example:** solar farm's "200,000 MWh last year" | not given | not a capacity | none | A yearly production total, not an amount held ready [caradvice](https://www.caradvice.com.au/news/tesla-battery-south-australia/) |

A short duration is not automatically a flaw. A fast battery can help arrest a sudden fall in grid frequency, a job where quick response matters. It is a poor match for a four-hour shortfall of the same size.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a storage device needs two ratings. What physically sets each?

> [!check]- Answer & Why  
> The rate of delivery and the amount available are separate quantities. Conversion equipment and wiring set the **power rating**. The quantity of storing material, such as battery cells or raised water, sets the **energy capacity**. Changing one does not by itself change the other.

> [!question] 2. Discrimination  
> Which of these statements are properly formed? Fix the others.
>
> - (a) "The plant stores 80 MW."
> - (b) "The battery delivered 120 MWh last night."
> - (c) "This 60 MW / 240 MWh battery lasts 4 MWh."

> [!check]- Answer & Why
>
> - (a) is wrong. A store holds an amount (MWh). "80 MW" could only describe its rate.
> - (b) is properly formed. It reports an amount of energy over a period.
> - (c) is wrong. Duration is a time: $240\ \text{MWh} \div 60\ \text{MW} = 4$ **hours**.

> [!question] 3. Novel transfer: a rate-case filing  
> In an invented case, a utility asks its commission to approve charging customers for new storage. The summary says: "250 MW of storage will replace our retiring 250 MW evening plant." An attachment shows 1,000 MWh. The hot-evening need that the old plant covered is:
>
| Hour starting | 5 p.m. | 6 p.m. | 7 p.m. | 8 p.m. | 9 p.m. | 10 p.m. |
| --- | --- | --- | --- | --- | --- | --- |
| MW needed | 100 | 200 | 250 | 250 | 200 | 150 |
>
> Is "replaces" justified? Say what is covered, what is not, and what you would ask the utility. Assume the battery starts full.

> [!check]- Answer & Why  
> **Not for this evening.**
>
> - **Power:** the peak is 250 MW, which equals the rating, so this passes.
> - **Energy:** the need totals 1,150 MWh against 1,000 MWh, so this fails by 150 MWh.
> - **Timing:** the running total is 100, 300, 550, 800, 1,000. The battery is empty at 10 p.m., and the whole final hour (150 MW) is uncovered.
>
> The matching "250 MW" figures hide the difference: the old plant could keep running while fuel arrived, but the battery stops when its stored energy is gone. Ask whether all 1,000 MWh is deliverable, whether it will be full at 5 p.m., what covers the last hour, and where the recharging energy comes from.

> [!question] 4. Spiral link: rate and amount at home  
> A home battery is rated 5 kW / 10 kWh and starts full.
>
> - (a) How long can it run a 2 kW heater?
> - (b) Can it run that heater, a 2.5 kW kettle and a 1 kW oven at the same time?
> - (c) You need a steady load to last 20 hours. What is the largest load allowed?

> [!check]- Answer & Why
>
> - (a) $10 \div 2 = 5$ hours.
> - (b) No. Together they draw 5.5 kW, above the 5 kW rating. The amount stored is irrelevant to this test.
> - (c) $10 \div 20 = 0.5$ kW.
>
> This is the same rate-and-amount logic as at grid scale, with kilo in place of mega. These answers ignore standing losses.

### Retention Anchors

**Primitives**

- **Power rating (MW):** how fast.
- **Energy capacity (MWh):** how much.
- **Duration (h):** energy capacity ÷ power rating.

**Causal edges**

- Conversion equipment → sets MW → limits how big a load can be carried.
- Amount of storing material → sets MWh → limits how long a load can be carried.
- Same MWh with more MW → shorter duration at full power.
- Lighter load → longer run time.

**Refuted**

- "100 MW means 100 MW forever." It lasts only while the MWh last.
- "More MW means longer backup." Longer backup at a given load needs more MWh.
- "Electricity is banked like fuel." It is converted, capped in rate and amount, and partly lost.

**The habit:** when you see a MW figure for storage, ask for the MWh, then test both the peak and the total.

<!-- Repairs: removed the trailing visual marker (P8). Also removed stray backticks around SVG color values and moved the Exit Check Q3 table inside its callout. -->
