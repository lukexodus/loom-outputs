## Reserves in Layers: Seconds, Minutes, Hours

### Advance Organizer

On 9 August 2019, Great Britain lost roughly 1,900 MW of supply in about a minute and a half, after a lightning strike set off several losses. The system operator was holding about 1,000 MW of fast-acting backup, sized for the largest single loss it planned for. That was not enough, and roughly a million customers lost power.

A **reserve** is power you are not using now but can call on when supply suddenly disappears. This unit answers two questions:

1. **Which** reserve is acting at each moment after a loss?
2. **How much** must there be?

**Where you are:** you know that spinning mass cushions the first instant and that droop halts the fall in frequency. **Droop refresher:** each participating unit raises output in proportion to how far frequency has dropped, without waiting for orders.

> [!question] Entry Prediction  
> A grid's largest unit is producing 500 MW. The grid owns 800 MW of spare plants, all switched off, each able to reach full output 10 minutes after being called. Is the grid protected against losing the 500 MW unit? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** The missing 500 MW must be replaced from the first instant. Spinning mass and frequency response cannot wait 10 minutes, and switched-off plants give nothing during that wait. Having enough megawatts is only half the test. They must also **arrive in time**.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one loss, followed through time

A 50 Hz grid that holds enough reserve suddenly loses a 500 MW unit. (A **unit** is one generator and its turbine or other drive. A 60 Hz grid follows the same logic.) The numbers below are illustrative.

| Time after loss | Spinning mass | Primary (droop) | Secondary | Replacement | Frequency |
| --- | --- | --- | --- | --- | --- |
| First instant | 500 | 0 | 0 | 0 | 50.00 Hz, starting to fall |
| 30 seconds | 0 | 500 | 0 | 0 | 49.60 Hz, holding |
| 3 minutes | 0 | 300 | 200 | 0 | 49.76 Hz, rising |
| 10 minutes | 0 | 0 | 500 | 0 | 50.00 Hz |
| 60 minutes | 0 | 0 | 0 | 500 | 50.00 Hz |

All power figures are in MW. Every row adds to 500 MW, because the gap must be filled at every moment. Only the source filling it changes.

#### Representational: the handoff

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" role="img" aria-label="Stacked bars showing which layer covers a 500 MW loss at five moments"><title>Who covers the missing 500 MW (svg_diagram)</title><rect x="0" y="0" width="640" height="320" fill="`#ffffff`" /><text x="320" y="26" font-size="15" font-weight="bold" text-anchor="middle" fill="`#111827`">Who covers the missing 500 MW (svg_diagram)</text><line x1="40" y1="60" x2="610" y2="60" stroke="`#9ca3af`" stroke-dasharray="4 4" /><text x="40" y="52" font-size="11" fill="`#374151`">500 MW</text><line x1="40" y1="260" x2="610" y2="260" stroke="`#111827`" /><rect x="50" y="60" width="90" height="200" fill="`#4b5563`" /><rect x="165" y="60" width="90" height="200" fill="`#1d4ed8`" /><rect x="280" y="140" width="90" height="120" fill="`#1d4ed8`" /><rect x="280" y="60" width="90" height="80" fill="`#b45309`" /><rect x="395" y="60" width="90" height="200" fill="`#b45309`" /><rect x="510" y="60" width="90" height="200" fill="`#047857`" /><g font-size="12" fill="`#ffffff`" text-anchor="middle"><text x="95" y="155">spinning</text><text x="95" y="171">mass 500</text><text x="210" y="163">primary 500</text><text x="325" y="204">primary 300</text><text x="325" y="96">secondary</text><text x="325" y="112">200</text><text x="440" y="155">secondary</text><text x="440" y="171">500</text><text x="555" y="155">replacement</text><text x="555" y="171">500</text></g><g font-size="12" fill="`#111827`" text-anchor="middle"><text x="95" y="280">first instant</text><text x="210" y="280">30 seconds</text><text x="325" y="280">3 minutes</text><text x="440" y="280">10 minutes</text><text x="555" y="280">60 minutes</text><text x="320" y="304" font-size="11" fill="`#4b5563`">Time spacing is not to scale</text></g></svg>

```mermaid
flowchart TD
    L["Sudden loss of supply"] --> M["First instant: spinning mass gives up energy<br/>slows the fall, buys time"]
    M --> P["Seconds: primary response<br/>each unit follows droop on its own"]
    P -->|"fall halted, frequency still low"| S["Tens of seconds to minutes: secondary control<br/>one central computer sends new targets"]
    S -->|"frequency restored, primary freed"| R["Minutes to hours: replacement<br/>operator starts and re-plans plants"]
    R -->|"secondary freed, reserve rebuilt"| N["Ready for the next loss"]
```

#### The two new layers of control

**Automatic secondary control** is a central computer at the system operator's control room. It watches frequency and, every few seconds, sends new output targets to selected units. It keeps adjusting **until frequency is back to normal**. You may see it called *automatic generation control (AGC)*.

The **replacement** layer is slower. The operator starts other plants and re-plans output, so that the faster reserves are free again.

#### Where the spare power sits

**Headroom** is the gap between what a unit produces now and the most it can produce.

- **Spinning reserve** is headroom on equipment already connected to the grid. It needs no start-up. A connected battery with room to raise output is usually treated as able to do the same job, though the official label varies between grids.
- **Non-spinning reserve** is capacity not connected now that can be started and connected within a stated time, often 10 or 30 minutes.

These words describe the equipment's **state**. Primary and secondary describe **how it is controlled**. They are separate labels:

|  | Primary (seconds) | Secondary (minutes) | Replacement (longer) |
| --- | --- | --- | --- |
| Spinning | Yes, if set to respond fast enough | Yes, if it can take central targets | Yes |
| Non-spinning | No, still starting | Only if it can start in time | Yes |

#### Abstract: the sizing rule

**Sizing to the largest single loss** means holding at least as much reserve as the biggest amount of supply that one event could plausibly remove right now.

$$
R_{\text{usable by time } t} \ge L_{\text{largest}}
$$

$R$ counts only what **survives the loss** and can **arrive by time $t$**. For each surviving source, take the smaller of its headroom and what it can deliver by then, and add these up. Check each time window separately.

#### Worked example: is there enough 30-second reserve?

A second grid is serving 2,000 MW of demand:

| Source | Producing now | Headroom | Can add in 30 s | Can add in 10 min |
| --- | --- | --- | --- | --- |
| Unit A | 500 | 100 | 50 | 100 |
| Unit B | 400 | 150 | 100 | 150 |
| Unit C | 350 | 150 | 100 | 150 |
| Unit D | 300 | 150 | 50 | 150 |
| Import cable | 450 | 0 | 0 | 0 |
| Battery (holds 100 MWh) | 0 | 200 | 200 | 200 |
| Gas turbine G (off) | 0 | none connected | 0 | 300 |

All figures are in MW unless marked.

**Step 1: find the largest single loss.** The candidates are Unit A at 500 MW and the cable at 450 MW. So $L = 500$ MW.  
*Why:* what can vanish is what a source is delivering now, not its nameplate capacity.

**Step 2: add up connected headroom.** $100+150+150+150+200 = 750$ MW.  
*Why:* this is the tempting first answer, and it is too high.

**Step 3: remove the lost source.** $750 - 100 = 650$ MW.  
*Why:* if A disconnects, its headroom disappears with it.

**Step 4: keep only what arrives in 30 s.** $100+100+50+200 = 450$ MW.  
*Why:* headroom that arrives later cannot stop the fall now.

**Verdict:** $450 < 500$, so the grid is **50 MW short** in the seconds layer, even though 750 MW looked comfortable.

#### Faded example: fix the shortfall

> [!question] Your turn  
> Two fixes are proposed.
>
> 1. Put gas turbine G on 10-minute standby.
> 2. Lower Unit A to 450 MW and raise Unit D to 350 MW.
>
> For each, fill in: largest single loss = ____ MW; usable 30-second reserve after losing A = ____ MW; passes?

> [!check]- Answer & Why  
> **Fix 1:** loss 500, reserve 450, **fails**. G adds nothing in 30 seconds. It helps only the slower layers.
>
> **Fix 2:** loss 450, reserve 450, **passes**, with no margin. A and the cable now tie as the largest loss. D still has 100 MW of headroom, so it can still add its 50 MW in 30 seconds. Losing the cable also passes, because B, C, D and the battery alone give 450 MW.
>
> **Lesson:** you can close a gap by adding fast reserve **or by shrinking the largest loss**.

### First-Principles Mechanism & Misconceptions

#### Why droop needs a second layer

Droop gives extra output **only while frequency is off normal**. In the example, 500 MW of extra output goes with a 0.40 Hz drop. If frequency returned to 50.00 Hz with nothing else changed, that extra output would return to zero and the gap would reopen.

Secondary control supplies output that **does not depend on the error remaining**. It keeps raising targets while frequency is low. As frequency recovers, droop units automatically back off. That is why, at 3 minutes, primary has fallen to 300 MW and the frequency error to 0.24 Hz.

This pairs the two ideas you know: droop is a **shared signal** with local action, while secondary control is **central command**. The first is fast and needs no message. The second can choose which units do the work.

#### Why not hold far more reserve?

Reserve has an opportunity cost. Suppose 100 MW is held back on a unit whose marginal cost is $20/MWh, so a $60/MWh unit must supply that power instead. The extra cost is $100 \times (60-20) = \$4{,}000$ per hour.

This also matters for proposals. A very large new unit can raise the reserve **everyone** must pay for. A plant's own cost per MWh, often quoted as *levelized cost of energy (LCOE)*, typically leaves that system cost out.

#### Misconception 1: "Reserve means a spare plant switched off"

> [!question] Predict  
> Every plant on a grid is connected and running. Can it have any reserve?

> [!check]- Answer & Why  
> **Refute:** yes. Units running below their maximum have headroom, and that is the reserve able to act in seconds.
>
> **Repair:** ask "how much more can it deliver, and how soon?", not "is it switched off?" Switched-off plants can be reserve, but only for windows longer than their start time.

#### Misconception 2: "One good reserve can cover every timescale"

> [!question] Predict  
> The 200 MW battery above responds almost instantly. It holds 100 MWh. Can it cover a 200 MW gap for 4 hours?

> [!check]- Answer & Why  
> **Refute:** no. $100 \text{ MWh} \div 200 \text{ MW} = 0.5$ hour, even starting full. Four hours would need 800 MWh.
>
> **Repair:** each reserve has a **speed** (how soon), a **power** (how many MW) and a **duration** (how long). A battery is not a fuel tank that can simply be topped up from a delivery during the emergency. Its energy must come from the grid or another source. So layers hand off.

#### Boundary condition: losses that stack

> [!question] Predict  
> In the 2019 British event, about 1,900 MW was lost while about 1,000 MW of fast reserve was held. Does this show the sizing rule was not followed?

> [!check]- Answer & Why  
> **No.** The reserve was sized for one large loss. What happened was several losses close together: output from a large offshore wind farm, a gas power station, and many small generators. The rule is a **judgment about what is credible**, balanced against cost. It does not guarantee survival of every combination. What a grid does when reserve runs out is the subject of the next unit.

### Contrasting Cases

|  | Small island grid | Large grid | **Non-example:** evening ramp |
| --- | --- | --- | --- |
| What happens | 80 MW unit lost; demand 200 MW | 1,400 MW unit lost; demand 50,000 MW | Net load climbs 6,000 MW over 3 hours |
| Sudden? | Yes | Yes | No, forecast in advance |
| Response | At least 80 MW of reserve | At least 1,400 MW of reserve | Scheduled plants follow, about 33 MW per minute |
| Loss as share of demand | 40% | 2.8% | Not a loss |

The first two cases show that reserve follows **the size of the biggest lump**, not a fixed percentage of demand.

The evening ramp on a duck curve (net load sagging at midday, then climbing) needs flexible capacity, but it is mainly a **planned** job. Secondary control trims small forecast errors. If the ramp used up the reserve held for sudden losses, a loss at 7 pm would find the cupboard bare.

A second non-example: a plant shut for a month of repairs has nameplate capacity but provides **no reserve**, because it cannot arrive in time.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can primary response halt a fall in frequency but not, by itself, restore normal frequency? What does secondary control do differently?

> [!check]- Answer & Why  
> Droop output is proportional to the frequency error, so it needs an error to keep producing. Secondary control sends new targets and keeps adjusting until the error is gone. Those targets hold after frequency recovers, which lets primary reserve stand down and be ready again.

> [!question] 2. Discrimination  
> For each, say spinning, non-spinning, or no upward reserve:  
> (a) a running hydro unit at 60% of maximum;  
> (b) a switched-off gas turbine with a 10-minute start;  
> (c) a running unit at full output;  
> (d) a wind farm deliberately curtailed below what the wind allows.

> [!check]- Answer & Why  
> (a) **Spinning:** connected, with headroom.  
> (b) **Non-spinning:** useful only after it starts.  
> (c) **No upward reserve:** running is not enough without headroom.  
> (d) **Connected upward reserve**, usually playing the spinning-reserve role if its controls can respond and the wind holds. Its blades turn, but what matters is connected headroom. Grid rules differ on whether it qualifies.

> [!question] 3. New grid  
> The largest unit is producing 600 MW. An import cable delivers 500 MW. Two wind farms produce 350 MW each and share **one** cable to shore. Surviving connected sources can add 400 MW within seconds. Switched-off units can add 500 MW within 10 minutes. What is the largest single loss, and which time window fails?

> [!check]- Answer & Why  
> The largest single loss is **700 MW**: one failure of the shared cable removes both wind farms. The seconds window fails ($400 < 700$, short 300 MW). The 10-minute window passes ($400+500 = 900 \ge 700$). Count what one event can remove, not the largest item on an equipment list.

> [!question] 4. Storage claim  
> "Our 300 MW, 150 MWh battery is all the reserve needed for losing a 300 MW unit." Replacement plants take 4 hours to arrive. Evaluate.

> [!check]- Answer & Why  
> The battery has enough **power** and speed for the start, but lasts at most $150 \div 300 = 0.5$ hour. Covering the full 4 hours alone would need $300 \times 4 = 1{,}200$ MWh. It can serve the early layers if something else takes over within 30 minutes. It also needs recharging before it can cover another loss.

> [!question] 5. Rate case  
> A regulated utility asks its commission to raise bills to build a 600 MW standby plant with a 4-hour start. The filing says it "protects against the loss of our 600 MW unit." What would you challenge?

> [!check]- Answer & Why
>
> - **Timing:** a 4-hour start gives nothing in the seconds or minutes layers. At most it serves late replacement.
> - **Gap:** ask what reserve already exists in each window, and what covers the first 4 hours.
> - **Alternatives:** compare existing headroom, batteries, faster-starting units, or running the large unit lower.
> - **Incentive:** utilities under this kind of regulation often earn a return on approved money they invest. That can favor building. It does not by itself reward meeting the need with less capital.

> [!question] 6. Spiral link to droop  
> In the first 500 MW example, secondary control has now delivered 350 MW. What is primary still supplying, and what is the frequency? Ignore the small, brief power that goes into speeding the spinning mass back up.

> [!check]- Answer & Why  
> Primary supplies $500 - 350 = 150$ MW. Droop is proportional, so the error is $0.40 \times 150/500 = 0.12$ Hz, giving **49.88 Hz**. Primary withdraws because the frequency signal improves, not because someone orders it to.

### Retention Anchors

**Primitives**

- **Secondary control:** central, automatic, restores normal frequency.
- **Spinning / non-spinning:** connected headroom / capacity that must first start.
- **Largest single loss:** the most that one plausible event can remove now.
- **Reserve test:** enough MW, arriving soon enough, lasting long enough, surviving the loss.

**Causal edges**

- Sudden loss → spinning mass cushions → droop halts the fall → secondary restores frequency → replacement frees the faster reserves.
- Bigger single loss → more reserve needed → higher system cost.

**Refuted**

- "Reserve is a switched-off spare." Fast reserve is mostly connected headroom.
- "One reserve fits all timescales." Speed and duration differ, so reserves work in layers.
- "Total headroom is what counts." Subtract what is lost and what arrives too late.
