## Unaided: Write a Blackout Post-Mortem

### Advance Organizer

**Where you are.** This is Chapter 4, *Wires, Voltage and Cascading Failure*. You have the separate parts: frequency, reserves, load shedding, line limits, voltage, the N−1 rule and cascades. Now you assemble them into a verdict on an event you have not seen.

**Two refreshers:**

- **Congestion:** line limits can stop cheap power from reaching demand, so costlier local generators must run.
- **Islands and black start:** a broken grid may survive in self-balancing pieces. Dead areas are restarted in order, beginning with units that can start without outside power.

**Problem solved.** After a blackout, the first public explanation is often the most visible loss. A **post-mortem** (a structured account written after a failure) has to answer three better questions:

1. What *kind* of failure was it?
2. What caused what, in order?
3. Which defense should have stopped it?

A **trace** is a recording of one measurement, such as voltage or frequency, plotted or listed against time. To **trip** means that protective equipment disconnects a line or generator automatically.

> [!question] Entry Prediction  
> Spain and Portugal blacked out on 28 April 2025. Large solar installations disconnected in quantity near the start of the collapse.
>
> Which do you predict the official investigation identified?
>
> - **A.** Too much solar power was being generated.
> - **B.** Voltage was poorly controlled, and disconnection settings let the problem spread.
> - **C.** There was not enough generation to meet demand.
>
> Commit to a letter and one reason.

> [!check]- Answer & Why  
> **B.** The expert panel of the European grid operators' association described a systemic failure of voltage management, not a technology problem.  
> [digitalsubstation](https://digitalsubstation.com/en/article/n25-iberian-blackout-entso-e)  
> **Why A is tempting:** solar was visible in the losses. But knowing *what* disconnected does not tell you *why* it disconnected. **Why C fails:** the collapse began with voltage rising too high, and a generation shortage appeared only after plants had dropped off.

### Concrete-to-Abstract Model

#### Concrete: return to 14 August 2003

| Time (US Eastern) | What happened | Role in the story |
| --- | --- | --- |
| 13:31 | A large generating unit, Eastlake 5, trips | Added stress |
| 14:14 | The utility's alarm system fails | Contributing condition |
| 15:05 onward | High-voltage lines touch trees and trip | Start of the line cascade |
| After each trip | Flow shifts onto the remaining lines | Propagation |
| About 16:06 | A key line trips and the collapse spreads regionally | Consequence |

The generator came first on the clock, yet after its loss, line loadings were higher but still well inside normal limits. Coming first is not enough to make an event the cause. Meanwhile, the alarm failure mattered because operators did not know lines had gone out of service. [nerc](https://www.nerc.com/pa/rrm/ea/2003%20Blackout%20Final%20Report/ch5.pdf)[ferc](https://ferc.gov/sites/default/files/2020-08/blackout-presentation.pdf)

#### Tool 1: Causal chain reconstruction

**Causal chain reconstruction** means linking events so that each one explains the next. Start at the blackout, walk backward, and test every link:

1. **Order:** did the proposed cause happen first?
2. **Mechanism:** can you say physically how it produced the next step?
3. **Removal:** if you delete it, does the next step still happen?

Then label each item. The **trigger** is the event that starts the chain. A **contributing condition** was already true and made the trigger dangerous. **Propagation** is each loss causing the next.

#### Tool 2: Classify the failure

Find the first grid quantity that left its safe range and is not explained by an earlier one.

| Class | What goes wrong first | What the record shows | First defenses to inspect |
| --- | --- | --- | --- |
| **Supply** | Available generation and imports cannot cover demand | Reserves run low, often over hours; operators order outages | Reserves, ordered load shedding |
| **Frequency** | A sudden power imbalance | Frequency moves sharply within seconds | Reserve size, droop response, automatic shedding |
| **Voltage** | Voltage leaves its band | Voltage drifts or collapses; frequency may look normal until late | Reactive power support, N−1 voltage check |
| **Network** | Lines exceed their limits | Lines trip in turn; flows jump to other lines | N−1 margin, limits on transfers, operator action |

One class can hand off to another. A network failure can cut off a region, whose frequency then collapses. Report it as a network failure that *ended* in frequency collapse.

#### Tool 3: Defense-layer audit

A **defense-layer audit** checks each protection in turn and marks it **held**, **failed**, **absent** or **not relevant**. The layers are:

- N−1 security margin (surviving the loss of any one component)
- voltage support
- reserves and frequency response
- operator awareness and action
- automatic load shedding
- correct disconnection settings
- islanding

Black start repairs the outcome afterward, so it does not count as prevention.

#### The structure

```mermaid
flowchart TD
    C["Contributing conditions: already true"] --> A
    T["Trigger: the initiating event"] --> A["First reading out of bounds: sets the class"]
    A --> D1{"Did an early defense stop it?"}
    D1 -- Yes --> N["Near miss or small outage"]
    D1 -- No --> P["Propagation: each loss causes the next"]
    P --> D2{"Did a later defense stop it?"}
    D2 -- Yes --> L["Limited outage or surviving islands"]
    D2 -- No --> B["Blackout"]
```

**The invariant:** a cause is established by *order, mechanism and removal*. The size of a loss establishes none of the three.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the three-line corridor (invented case)

A southern city uses 3,000 MW. Local plants supply 900 MW. Three lines bring 2,100 MW from the north.

| Line | Flow before | Limit |
| --- | --- | --- |
| A | 900 MW | 1,100 MW |
| B | 700 MW | 1,000 MW |
| C | 500 MW | 800 MW |

**Record:**

- **16:00** The operators' alarm screen freezes. Nobody notices.
- **17:02** Line A touches a tree and trips. Its flow moves 60% to B and 40% to C.
- **17:20** Line B overheats, sags and trips.
- **17:20:02** Line C trips.
- **17:20:05** The south's local generators trip on low frequency. The city goes dark.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 350" role="img" aria-label="Line loading rises after each trip, while southern frequency stays normal until the last line is lost" style="width:100%;height:auto;color:inherit" font-family="sans-serif" font-size="12">  
<title>Corridor traces (svg_diagram)</title>  
<text x="70" y="16" fill="currentColor" font-weight="bold">Line loading, % of limit (svg_diagram)</text>  
<path d="M70 30 V160 H640" fill="none" stroke="currentColor" stroke-width="1" />  
<path d="M70 114 H640" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" />  
<text x="62" y="118" fill="currentColor" text-anchor="end">100%</text>  
<path d="M70 127 H230 V103 H430 V160" fill="none" stroke="`#2b7bd6`" stroke-width="3" />  
<path d="M70 132 H230 V110 H430 V38 H500 V160" fill="none" stroke="`#d9730d`" stroke-width="3" stroke-dasharray="8 3" />  
<text x="80" y="102" fill="`#2b7bd6`">B 70% (solid)</text>  
<text x="80" y="152" fill="`#d9730d`">C 63% (dashed)</text>  
<text x="240" y="94" fill="`#2b7bd6`">B 124%</text>  
<text x="240" y="132" fill="`#d9730d`">C 108%</text>  
<text x="440" y="34" fill="`#d9730d`">C 263%</text>  
<text x="70" y="200" fill="currentColor" font-weight="bold">Frequency in the south</text>  
<path d="M70 210 V310 H640" fill="none" stroke="currentColor" stroke-width="1" />  
<path d="M70 230 H500 L570 298" fill="none" stroke="`#c2417a`" stroke-width="3" />  
<text x="80" y="222" fill="currentColor">normal (60 Hz)</text>  
<text x="578" y="290" fill="currentColor">dark</text>  
<path d="M230 30 V310 M430 30 V310 M500 30 V310" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3 5" opacity="0.6" />  
<text x="230" y="328" fill="currentColor" text-anchor="middle">17:02</text>  
<text x="430" y="328" fill="currentColor" text-anchor="middle">17:20</text>  
<text x="515" y="328" fill="currentColor" text-anchor="middle">17:20:02</text>  
<text x="640" y="345" fill="currentColor" text-anchor="end">time not to scale</text>  
</svg>

**Step 1. Find the first out-of-bounds reading.** At 17:02, B reaches 700 + 0.6 × 900 = **1,240 MW**, above its 1,000 MW limit. C reaches 500 + 0.4 × 900 = **860 MW**, above 800 MW. Frequency is still normal.  
*Why it matters:* the class is **network**, even though frequency collapses later.

**Step 2. Build the chain.**

- **Conditions:** trees near the line, frozen alarms, too much flow on the corridor.
- **Trigger:** A trips.
- **Propagation:** B overloads and trips, then C does.
- **Consequence:** the south loses 2,100 MW of imports, its frequency collapses and local plants trip.

*Why it matters:* the loss of local generation is the *last* step. It cannot have caused the line trips before it.

**Step 3. Audit the layers.**

| Layer | Verdict | Evidence |
| --- | --- | --- |
| N−1 margin | **Absent** | Losing A alone overloaded both other lines |
| Operator awareness | **Failed** | 18 minutes passed with no action |
| Automatic shedding | **Failed to save the city** | Assume it can drop 30% of demand; the shortfall was 2,100 ÷ 3,000 = 70% |
| Islanding | **Not available** | The south could not balance itself |

**Step 4. Name the earliest missing defense and size the fix.** Suppose all three flows are scaled by the same fraction $k$. After A trips, B must satisfy

$$
1{,}240 \times k \le 1{,}000 \quad\Rightarrow\quad k \le 0.806
$$

So imports should have been at most about $0.806 \times 2{,}100 \approx 1{,}690$ MW, with about 1,310 MW generated locally. A full N−1 study would also test the loss of B and of C.

**Step 5. Check for a second chance.** Between 17:02 and 17:20, B needed 240 MW of relief. If B kept taking 1,240/2,100 of any change in imports, operators had to cut about **410 MW** of southern demand. That means disconnecting about 14% of the city instead of losing all of it.

#### Faded practice: the island grid (invented case)

An island uses 1,200 MW. Its largest unit is a 300 MW coal generator. Operators hold 200 MW of fast reserve. Frequency is normally 60 Hz.

- **13:00:00** The coal unit trips on an internal fault.
- **13:00:10** All 200 MW of reserve has arrived. Frequency is still falling.
- **13:00:11** Frequency passes 59.0 Hz. A shedding stage should drop 150 MW, but it was left switched off after maintenance.
- **13:00:12** Frequency reaches 58.0 Hz. Solar inverters producing 400 MW disconnect at that setting.
- **13:00:15** The island goes dark.

> [!question] Complete the post-mortem  
> Given: the class is **frequency**, and the trigger is the coal unit trip.
>
> 1. What shortfall remained after the reserve arrived?
> 2. What role did the 400 MW solar disconnection play?
> 3. Had the 150 MW stage worked, what would the balance have been?
> 4. Name the earliest missing defense and the last one that could have saved the island.

> [!check]- Answer & Why
>
> 1. $300 - 200 = 100$ MW. Frequency keeps falling while any shortfall remains.
> 2. **Propagation.** It happened *because* frequency had already reached 58.0 Hz. It then made the shortfall $100 + 400 = 500$ MW.
> 3. $150 - 100 = 50$ MW of surplus. Frequency would stop falling and begin recovering, assuming shedding acted quickly enough. It would not have reached the 58.0 Hz solar setting.
> 4. **Earliest:** reserve smaller than the largest single loss (200 MW against 300 MW). **Last:** the disabled shedding stage.
>
> The solar trip setting also deserves review, since it enlarged the problem. It still did not start it.

#### Misconception repair: "The biggest loser is the culprit"

**The wrong rule:** whichever generator type lost the most output caused the blackout.

On the island, solar lost 400 MW and coal lost 300 MW. The rule blames solar, but removal testing shows the chain begins without it.

**The real case is subtler.** In Spain, over 700 MW of solar plants in the Badajoz region dropped in one event, then nearly 1,000 MW more across five provinces within two seconds. The high-voltage network was rising past its safe range, and the disconnections began to feed themselves. That is a reinforcing loop. [digitalsubstation](https://digitalsubstation.com/en/article/n25-iberian-blackout-entso-e)

The panel's findings show why the voltage was uncontrolled:

- Most Spanish renewable plants ran at a fixed power factor. Their reactive power followed their real output instead of responding to measured voltage. [digitalsubstation](https://digitalsubstation.com/en/article/n25-iberian-blackout-entso-e)
- Several conventional generators also failed to deliver the reactive power asked of them. [digitalsubstation](https://digitalsubstation.com/en/article/n25-iberian-blackout-entso-e)
- Shunt reactors, large coils that pull voltage down, were switched by hand, which was slow. [digitalsubstation](https://digitalsubstation.com/en/article/n25-iberian-blackout-entso-e)
- Some generators had overvoltage trip settings that did not meet requirements. [digitalsubstation](https://digitalsubstation.com/en/article/n25-iberian-blackout-entso-e)

So solar plants were part of the mechanism, and so were conventional plants, operating rules and equipment settings. "Solar did it" and "solar had nothing to do with it" both skip the chain.

**Repair:** ask of every large loss, *"What reading made this disconnect, and what moved that reading?"*

### Exit Check (Production & Transfer)

> [!question] Write the post-mortem unaided (invented case)  
> A district is fed by two identical lines and a local 250 MW gas plant. The safe voltage band is 95% to 105% of normal. A **capacitor bank** is equipment that supplies reactive power and holds voltage up.
>
| Time | District voltage | Line 1 / Line 2, % of limit | Wider-grid frequency | Event |
| --- | --- | --- | --- | --- |
| 08:00 | 98% | 35 / 35 | 60.00 Hz | Capacitor bank removed for maintenance |
| 14:00 | 96% | 48 / 48 | 60.00 Hz | Hot afternoon |
| 14:32 | 93% | out / 96 | 60.00 Hz | Lightning trips Line 1 |
| 14:34 | 92% | out / 96 | 60.00 Hz | Gas plant at maximum reactive output |
| 14:40 | 90% | out / 97 | 60.00 Hz | No operator action yet |
| 14:41:00 | 84% | out / 122 | 60.00 Hz | Gas plant's overheating protection trips it |
| 14:41:10 | 78% | out / 162 | 60.00 Hz | 400 MW of rooftop solar disconnects on low voltage |
| 14:41:20 | 0 | out / out | 60.01 Hz | Line 2 trips; district dark |
>
> A headline reads: **"Solar collapse blacks out district."**
>
> 1. Classify the failure and justify the choice.
> 2. Order the trigger, contributing conditions and propagation.
> 3. Audit the defenses and name the earliest missing one.
> 4. Explain causally why the headline is wrong.
> 5. An official proposes buying 500 MW of extra spinning reserve at a distant plant. Would it prevent a repeat?

> [!check]- Answer & Why  
> **1. Voltage failure.** At 14:32, voltage falls below 95% while Line 2 is still within its limit and frequency is normal. The line overload arrives nine minutes later, so it is an effect.
>
> **2. Chain.**
>
> - **Contributing conditions:** capacitor bank out, high demand.
> - **Trigger:** lightning trips Line 1.
> - **Propagation:** voltage falls; the gas plant reaches its reactive limit and overheats; it trips; voltage falls further and Line 2 overloads; solar disconnects; Line 2 overloads more and trips.
>
> **3. Audit.**
>
> - **N−1 margin: absent for voltage.** The line-loading check would pass at 96%, but losing one line left voltage out of band. Removing the capacitor bank should have prompted a new check. This is the earliest missing defense.
> - **Voltage support: insufficient.** Only the gas plant responded, and it reached its limit.
> - **Operator action: failed.** There were nine minutes to restore support or order load shedding before the gas plant tripped.
>
> **4. The headline.** Solar lost the most generation (400 MW against 250 MW), but it disconnected after voltage was already far outside the band and Line 2 was already overloaded. Its loss made the collapse worse and did not start it. Its disconnection setting can still be reviewed.
>
> **5. No.** Frequency stayed normal, so the wider grid was not short of real power. Extra distant reserve would also have to arrive over the same stressed line, and reactive power travels poorly over loaded lines. Better fixes are local reactive support, a voltage-inclusive N−1 check after equipment is removed, and a clear rule for when operators shed load.
>
> **Self-score:** one point per numbered part, only if your answer includes a *mechanism*, not just a label.

### Retention Anchors

**Core primitives**

- **Four classes:** supply, frequency, voltage, network.
- **Three link tests:** order, mechanism, removal.
- **Two outputs:** an ordered chain and the earliest missing defense.

**Causal edges**

- Line trips → flow shifts → another line overloads
- Sudden generation loss larger than the response → frequency falls → more equipment may trip
- Voltage leaves its band → equipment protects itself → voltage may move further out

**Boundary conditions**

- The final symptom need not be the initiating class.
- The earliest missing defense is not the only one worth fixing.
- Real events may have several necessary causes and no single root cause.
- A verdict depends on timing detail. Events recorded only to the minute may not be safely ordered.
- Passing a line-loading N−1 check does not show that voltage is secure.

Sources:

- [Digital Substation: lessons from the ENTSO-E final report](https://digitalsubstation.com/en/article/n25-iberian-blackout-entso-e)
- [NERC: 2003 Blackout Final Report, chapter 5](https://www.nerc.com:443/pa/rrm/ea/2003%20Blackout%20Final%20Report/ch5.pdf)
- [FERC: 2003 blackout interim findings presentation](https://ferc.gov/sites/default/files/2020-08/blackout-presentation.pdf)
- [CBC: the 2003 blackout explained](https://www.cbc.ca/news2/background/poweroutage/explained.html)
