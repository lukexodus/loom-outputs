## Reading Loop Fingerprints on a Graph

### Advance Organizer

**Goal.** You will take an unfamiliar graph of something changing over time and:

- propose which feedback loop is probably driving it,
- estimate the loop's lag (the delay between a change and the response to it), and
- name an observation that could show you are wrong.

**What you already have.**

- **Slow shower:** when feedback arrives late, you keep correcting for a situation that has already changed, so you overshoot.
- **Call-backs and retries:** slowness can create extra arrivals, which create more slowness.
- **Pictures of change over time:** the *height* of a line is the level, and its *steepness* is the change per step.

**When to use this.** Use it when you have several readings of the same quantity, evenly spaced in time, and someone is asking why it moves that way.

> [!question] Entry Prediction  
> Three queues are recorded once an hour. All three are rising.
>
| Hour | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Queue A | 20 | 26 | 32 | 38 | 44 |
| Queue B | 20 | 26 | 34 | 44 | 57 |
| Queue C | 20 | 50 | 65 | 72.5 | 76.25 |
>
> Which of them looks like it is feeding on itself? Decide before opening the answer.

> [!check]- Answer & Why  
> **Only B is a good candidate.** Look at the change each hour, not just the direction.
>
> - **A** adds 6, 6, 6, 6. A steady gap between arrivals and completions does this. If 50 items arrive and 44 are finished every hour, the queue grows by 6 with no loop at all.
> - **B** adds 6, 8, 10, 13. Each step is about 30% of the current level, so a bigger queue produces a bigger rise.
> - **C** adds 30, 15, 7.5, 3.75. It is rising, but it is settling toward 80, and each step closes half of the remaining gap.
>
> "It's going up, so it's a vicious circle" would be wrong for two of the three.

### Conceptual Why + Worked Example

#### Why loops leave shapes

A loop decides what the *next* change will be based on the *current* (or an earlier) level. That rule leaves a recognisable pattern in the step sizes. The **dominant loop** is the one whose push is setting the shape right now, even if other loops are also present.

- **Runaway-growth shape:** steps in one direction get bigger and bigger. A reinforcing loop is suspected, because each change adds to the thing that causes more change. It can also run downward, as a collapse.
- **Goal-seeking shape:** steps shrink as the line approaches some value. A balancing loop is suspected, because a smaller gap calls for a smaller correction. Its lag is short, or its correction gentle enough, that it doesn't noticeably overshoot.
- **Delayed-oscillation shape:** the line passes a goal, turns back, and passes it again. A balancing loop with a significant lag is suspected, because the correction is still responding to old news.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 260" role="img" style="max-width:100%;height:auto">  
<title>Three loop fingerprints (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="260" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#222222`" text-anchor="middle">  
<text x="120" y="24" font-weight="bold">Runaway growth</text>  
<text x="360" y="24" font-weight="bold">Goal-seeking</text>  
<text x="601" y="24" font-weight="bold">Delayed oscillation</text>  
<text x="120" y="228">steps get bigger</text>  
<text x="360" y="228">steps shrink near the goal</text>  
<text x="601" y="228">overshoots and swings back</text>  
<text x="360" y="251" font-size="12">Time runs left to right. Dashed line = goal.</text>  
</g>  
<g stroke="`#999999`" stroke-width="1" fill="none">  
<path d="M30 45 V200 H215" />  
<path d="M270 45 V200 H455" />  
<path d="M510 45 V200 H695" />  
</g>  
<g stroke="`#666666`" stroke-width="1.5" stroke-dasharray="6 4">  
<line x1="270" y1="144" x2="455" y2="144" />  
<line x1="510" y1="144" x2="695" y2="144" />  
</g>  
<g stroke="`#1f5fbf`" stroke-width="3" fill="none">  
<polyline points="30,170 60,161 90,149 120,134 150,114 180,89 210,56" />  
<polyline points="270,60 300,94 330,113 360,126 390,133 420,137 450,140" />  
<polyline points="510,60 523,94 536,127 549,161 562,180 575,187 588,180 601,166 614,149 627,134 640,125 653,123 666,127 679,135 692,143" />  
</g>  
</svg>

#### The five moves

1. **Identify** what the line measures: a level (such as items waiting) or a rate (such as items finished per day).
2. **Difference** it: write down the change at each step, then match the shape.
3. **Loop:** state the chain of cause and effect, with the direction of each link.
4. **Lag:** estimate the delay.
5. **Rival:** name another explanation, and an observation where the two predict different things.

```mermaid
flowchart TD
    A["Level or rate? Write the step changes"] --> B{"Crosses a goal and swings back?"}
    B -->|Yes| O["Delayed oscillation: suspect balancing loop with lag"]
    B -->|No| C{"What are the step sizes doing?"}
    C -->|Growing| R["Runaway: suspect reinforcing loop"]
    C -->|Shrinking toward a value| G["Goal-seeking: suspect balancing loop"]
    C -->|About equal| S["Straight: steady net flow can explain it"]
    O --> T["Test against a rival explanation"]
    R --> T
    G --> T
    S --> T
```

A shape gives you a **suspect**. The observation in move 5 is what tests it.

#### Worked example: the packing backlog

A packing area's backlog (parcels waiting) has been stuck at 100. On Day 0 the supervisor starts moving helpers in or out to bring it to a goal of 40. Incoming parcels are reported as steady.

| Day | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Backlog | 100 | 76 | 52 | 28 | 14 | 9 | 14 | 24 |

| Day | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Backlog | 37 | 47 | 54 | 55 | 52 | 47 | 41 |

The log says a new label printer was installed on Day 4. A manager says, "The backlog started climbing right after that. The printer is slowing us down."

**Move 1: Identify.** Backlog is a level. *Why it matters:* it changes only through parcels flowing in and out, so ask what changed either flow.

**Move 2: Difference.** The changes are −24, −24, −24, −14, −5, +5, +10, +13, +10, +7, +1, −3, −5, −6. The line drops through 40, reaches 9, climbs to 55, then falls again. This is a delayed oscillation. *Why not just "it rose after Day 5"?* Looking only at the rise hides the repeating pattern around the goal.

**Move 3: Loop.** *Why write it out:* each link is something you can go and check.

```mermaid
flowchart LR
    I["Incoming parcels"] -->|"same direction"| B["Actual backlog"]
    B -->|"same direction, DELAYED"| S["Count the supervisor sees"]
    S -->|"same direction"| H["Helpers assigned"]
    H -->|"opposite direction"| B
```

It is a balancing loop: more backlog leads to more helpers, which leads to less backlog.

**Move 4: Lag.** The supervisor stops draining the backlog only when the count *he sees* reaches the goal. So the line keeps moving for about one lag after it has really crossed.

$$
\text{lag} \approx t_{\text{turn}} - t_{\text{goal crossing}}
$$

- The line crosses 40 going down at about Day 2.5 and bottoms at Day 5, giving about 2.5 days.
- It crosses 40 going up at about Day 8.3 and peaks at Day 11, giving about 2.7 days.

The estimate is **about 2 to 3 days**. This is a rough rule that assumes late information is what turns the line. Note that the lag is *not* the length of a full swing, which here is about 12 days.

**Move 5: Rival.** The two explanations predict different records.

| Record to check | If the delayed loop is right | If the printer is the cause |
| --- | --- | --- |
| Helper roster | Helper changes follow the backlog of about 2 days earlier | No matching pattern is needed |
| Packing time per parcel | Unchanged after Day 4 | Longer after Day 4 |

Suppose the records show unchanged packing times, a 2-day-old report, and helpers pulled out because Day 3's count was 28. The climb then traces to a decision based on a reading taken **before the printer arrived**. Being the latest event before a turn does not make something the cause.

**The fix.** Do not stop at "the supervisor overreacted." He responded to what the report showed him, so shorten the report's delay. With a same-day count and the same staffing rule, the model gives 100, 76, 62, 53, 48, 45, 43: the goal-seeking shape.

### Faded Example

During a power cut, a utility offers "we'll call you back" requests. Some customers who wait too long phone again and create a second request. A supervisor says, "The cut must be spreading."

| Minute | 0 | 10 | 20 | 30 | 40 |
| --- | --- | --- | --- | --- | --- |
| Requests waiting | 8 | 12 | 18 | 27 | 40 |

> [!question] Complete the missing moves
>
> - **Move 1 (done):** requests waiting is a level.
> - **Move 2:** write the changes and name the shape.
> - **Move 3:** fill the gap: longer wait → ______ → more requests waiting → longer wait.
> - **Move 4:** what would you measure to get the lag?
> - **Move 5:** name an observation that separates your loop from "the cut is spreading."

> [!check]- Answer & Why
>
> - **Move 2:** the changes are 4, 6, 9, 13. Each is about half the current level, which is the runaway-growth shape.
> - **Move 3:** *more customers phone again and add duplicate requests*. This reinforces, because the duplicates lengthen the very wait that produced them.
> - **Move 4:** measure the time from a customer's first request to their second. This graph has no goal crossing, so it cannot reveal the lag reliably.
> - **Move 5:** count *different addresses or phone numbers* among new requests, and compare them with total requests. A rising share of repeats supports the loop. A rise driven by first-time callers, with more homes on the outage map, supports spreading.
>
> Both can be true at once. The counts tell you how much each contributes, which matters because merging duplicates will not help new households.

### Boundary Conditions & Failure Modes

| Situation | How it misleads | What to do |
| --- | --- | --- |
| Very few readings | The start of a runaway curve can look straight, and half a swing can look like steady growth | Collect more before naming a shape |
| Random variation | Jagged ups and downs look like swings | Look for repeated, sustained passes across a level, bigger than the usual jitter |
| Calendar patterns | Monday peaks look like a loop | Check whether demand from outside follows the same calendar |
| One sudden jump, then flat | A story about loops gets invented | Look first for a one-off event |
| Loops taking turns | Runaway growth levels off when a limit bites, such as callers giving up | Diagnose each stretch of the graph separately |
| Shrinking steps toward an unwanted value | It looks "stable," so nobody acts | Ask what the loop is actually aiming at |

Also remember that different causes can draw the same line. If outside demand itself grows faster each week, a queue can bend upward with no reinforcing loop in your process. If demand itself swings, your backlog may swing with it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: open defect reports  
> A support team wants 50 open defect reports and adjusts how many people work on fixes. A new testing tool went live in Week 8, and a manager says it caused the climb that followed.
>
| Week | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Open | 90 | 80 | 70 | 60 | 50 | 42 | 38 | 35 | 35 | 37 |
>
| Week | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Open | 40 | 44 | 48 | 51 | 53 | 55 | 55 | 55 | 54 |
>
> Name the shape, propose the loop, estimate the lag and give an observation that tests the manager's claim.

> [!check]- Answer & Why
>
> - **Shape:** delayed oscillation. The count falls through 50, bottoms near 35, rises through 50 and starts to turn down.
> - **Loop:** more open reports → (delay) → team sees a higher count → more people fixing → fewer open reports. It is a balancing loop with late information or a late response.
> - **Lag:** about **3 to 4 weeks** from the first crossing (Week 4) to the bottom (Weeks 7 to 8). About **3 weeks** from the second crossing (near Week 13) to the peak (near Week 16). "About 3 weeks" is a sound estimate.
> - **Test:** compare *new reports per week* and *fixing hours* around Week 8. If the tool is the cause, new reports jump while fixing hours hold steady. If the loop is the cause, new reports stay level and fixing hours were cut after the team saw counts below 50.
>
> The tool's timing makes it worth checking, but timing alone cannot settle it.

> [!question] Problem 2: transfer to a new setting  
> Average daily riders on a bus route, month by month: 400, 380, 350, 305, 238. The operator reviews the timetable regularly and trims trips on quiet routes. Diagnose it, including how you would get the lag and rule out a rival.

> [!check]- Answer & Why
>
> - **Shape:** the changes are −20, −30, −45, −67. The steps grow, so this is the runaway shape running **downward**. A falling line can come from a reinforcing loop.
> - **Loop:** fewer riders → trips trimmed → longer waits → fewer riders.
> - **Lag:** check the dates. Measure the time from a low rider count to the timetable cut, and from the cut to the next drop in riders. The graph alone cannot separate these.
> - **Rival:** something outside is pushing riders away faster each month, such as a large employer moving out in stages.
> - **Test:** under the loop, each further drop follows a trim, and a similar nearby route without trims holds up better. Under the rival, riders leave even before trims, and other routes serving that employer fall too.
>
> The decline also cannot continue forever, since riders cannot go below zero and riders with no other option may stay.

### Retention Anchors

**Decision triggers**

- "It keeps getting worse, faster": test for a reinforcing loop.
- "It is levelling off": find what value it is heading toward, and ask whether that is the one you want.
- "It keeps swinging": look for old information or slow responses before blaming the latest event or person.

**Invariants**

- Direction alone never identifies a loop. **Step sizes and turning points** carry the clues.
- For an overshooting line, the lag is roughly the time from the goal crossing to the turning point.
- A diagnosis is incomplete until you can say what observation would count against it.

**Error traps**

- Calling every rising line a reinforcing loop.
- Assuming every reinforcing loop goes up.
- Blaming whatever happened just before the turn.
- Mistaking the length of a full swing for the lag.
