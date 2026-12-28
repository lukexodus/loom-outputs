## Pictures of Change Over Time

### Advance Organizer

**Goal.** By the end you can do two things:

- **Sketch** how a pile grows and shrinks, using what flows in and out.
- **Read** that sketch backwards, to find when more was coming in than going out.

**What you bring.** In *Write the Rule, Run the Table* (ch00.it04), you carried an amount from one time step to the next with an update rule:

This builds on *What Piles Up* (ch00.it03). A **stock** is something that accumulates, such as people in a line, and it changes only through what flows in and out.

**When to use this.** Use it whenever something is piling up or draining and you want to know *when* the change happened, as with a growing line, a stockroom filling with boxes, or a list of unfixed faults.

**Three new terms**

| Term | Plain meaning | Line-at-a-counter example |
| --- | --- | --- |
| **Time-series graph** | A graph with time running left to right and a quantity running bottom to top | People waiting, marked every 10 minutes |
| **Level versus rate of change** | *Level* is how much there is at one moment. *Rate of change* is how fast that amount is rising or falling | "14 people waiting" is a level. "6 more people every 10 minutes" is a rate of change |
| **Steepness** | How far the graph's line climbs or drops in one time step | A climb from 8 to 14 is a steepness of +6 per step |

> [!question] Entry Prediction  
> A pharmacy counter has 2 people waiting at 12:00. It can finish **up to 6 people** every 10 minutes. The lunch rush brings these new people:
>
| 10-minute step | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| People joining | 6 | 8 | 10 | 12 | 9 | 7 | 4 | 2 |
>
> Joining is busiest in step 4. **At the end of which step is the line longest?** Commit to an answer before reading on.

> [!check]- Answer & Why  
> **At the end of step 6**, with 18 people, not at the end of step 4.
>
> In steps 5 and 6, fewer people join than in step 4, but still more than the 6 who can be finished. The line therefore keeps growing, only more slowly. If you chose step 4, you found when the line was *growing fastest*, which is a different question from when it was *longest*.

---

### Conceptual Why + Worked Example

#### Why the steepness tells you about the flows

Rearrange the update rule so the two stock values sit together:

The left side is how far the graph climbs or drops in one step, which is its **steepness**. The right side is the **net flow**. They are the same number.

| The line on the stock graph | What it tells you about that step |
| --- | --- |
| Rises | Inflow was greater than outflow |
| Is flat | Inflow equaled outflow |
| Falls | Outflow was greater than inflow |
| Rises more sharply | Inflow exceeded outflow by more |

#### Worked example: the pharmacy line

**Move 1: Find the net flow for each step.** *Why:* the net flow is the only thing that changes the line's length.

**Move 2: Add each net flow to the previous level.** *Why:* the line remembers. Whoever was not served is still there in the next step.

| Step | Ends at | Joined | Served | Net flow | Waiting at end |
| --- | --- | --- | --- | --- | --- |
| Start | 12:00 |  |  |  | **2** |
| 1 | 12:10 | 6 | 6 | 0 | 2 |
| 2 | 12:20 | 8 | 6 | +2 | 4 |
| 3 | 12:30 | 10 | 6 | +4 | 8 |
| 4 | 12:40 | **12** | 6 | +6 | 14 |
| 5 | 12:50 | 9 | 6 | +3 | 17 |
| 6 | 1:00 | 7 | 6 | +1 | **18** |
| 7 | 1:10 | 4 | 6 | −2 | 16 |
| 8 | 1:20 | 2 | 6 | −4 | 12 |

**Move 3: Plot each level at the moment it was counted, then join the points.** *Why:* a level belongs to a moment (12:40), while a flow belongs to a whole step (12:30 to 12:40). In the picture below, flows are bars that fill a step, and levels are dots at the step edges.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 480" width="100%" role="img" aria-label="Flows and waiting line on a shared time axis (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>Flows and waiting line on a shared time axis (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="480" fill="`#ffffff`" />  
<rect x="275" y="40" width="65" height="400" fill="`#fde68a`" opacity="0.45" />  
<g fill="`#111827`">  
<text x="80" y="18" font-weight="bold">Flows per step: blue bars = joined, dashed line = served</text>  
<text x="80" y="236" font-weight="bold">People waiting (level)</text>  
<text x="307" y="222" text-anchor="middle">joining peaks</text>  
<text x="478" y="250">line peaks</text>  
</g>  
<g stroke="`#374151`" stroke-width="1.5" fill="none">  
<path d="M80 40 V200 H600" />  
<path d="M80 255 V440 H600" />  
</g>  
<g fill="`#374151`" text-anchor="end">  
<text x="72" y="44">12</text><text x="72" y="124">6</text><text x="72" y="204">0</text>  
<text x="72" y="264">20</text><text x="72" y="354">10</text><text x="72" y="444">0</text>  
</g>  
<g fill="`#3b82f6`">  
<rect x="84" y="120" width="57" height="80" />  
<rect x="149" y="93.3" width="57" height="106.7" />  
<rect x="214" y="66.7" width="57" height="133.3" />  
<rect x="279" y="40" width="57" height="160" />  
<rect x="344" y="80" width="57" height="120" />  
<rect x="409" y="106.7" width="57" height="93.3" />  
<rect x="474" y="146.7" width="57" height="53.3" />  
<rect x="539" y="173.3" width="57" height="26.7" />  
</g>  
<g fill="`#111827`" text-anchor="middle">  
<text x="112" y="115">6</text><text x="177" y="89">8</text><text x="242" y="62">10</text><text x="307" y="35">12</text>  
<text x="372" y="75">9</text><text x="437" y="102">7</text><text x="502" y="142">4</text><text x="567" y="169">2</text>  
</g>  
<line x1="80" y1="120" x2="600" y2="120" stroke="`#c2410c`" stroke-width="2.5" stroke-dasharray="7 5" />  
<text x="604" y="124" fill="`#c2410c`">served 6</text>  
<line x1="470" y1="120" x2="470" y2="440" stroke="`#6b7280`" stroke-dasharray="3 4" />  
<polyline points="80,422 145,422 210,404 275,368 340,314 405,287 470,278 535,296 600,332" fill="none" stroke="`#047857`" stroke-width="3" />  
<g fill="`#047857`">  
<circle cx="80" cy="422" r="4" /><circle cx="145" cy="422" r="4" /><circle cx="210" cy="404" r="4" /><circle cx="275" cy="368" r="4" /><circle cx="340" cy="314" r="4" /><circle cx="405" cy="287" r="4" /><circle cx="470" cy="278" r="5" /><circle cx="535" cy="296" r="4" /><circle cx="600" cy="332" r="4" />  
</g>  
<g fill="`#111827`" text-anchor="middle">  
<text x="92" y="412">2</text><text x="145" y="412">2</text><text x="206" y="394">4</text><text x="269" y="358">8</text><text x="332" y="306">14</text><text x="398" y="278">17</text><text x="470" y="267">18</text><text x="537" y="286">16</text><text x="600" y="322">12</text>  
<text x="80" y="458">12:00</text><text x="145" y="458">12:10</text><text x="210" y="458">12:20</text><text x="275" y="458">12:30</text><text x="340" y="458">12:40</text><text x="405" y="458">12:50</text><text x="470" y="458">1:00</text><text x="535" y="458">1:10</text><text x="600" y="458">1:20</text>  
</g>  
</svg>

#### Reading the picture

**Move 4: Find the steepest climb.** It is in step 4 (8 to 14), the shaded column. That is where joining beat serving by the most.

**Move 5: Find the peak.** The line turns from rising to falling at 1:00. That is where the blue bars drop **below** the dashed line. *Why:* a stock rises for as long as inflow is above outflow, even if inflow is already shrinking.

> **Trap to discard:** "The line was longest when the most people were arriving." Joining peaked in step 4, but the line kept growing for two more steps.

Notice level and rate of change pulling apart. At 1:10 the line is **long** (16) but **falling**. At 12:20 it is **short** (4) but **rising**.

**Move 6: Work backwards from graph to inflow.** If you know the number served, then:

For step 5, the line went from 14 to 17 with 6 served, so  people joined. This matches the table.

```mermaid
flowchart TB
    subgraph SKETCH["Sketching: from flows to graph"]
        A["Inflow and outflow for one step"] --> B["Net flow = inflow minus outflow"]
        B --> C["New level = old level plus net flow"]
        C --> D["Plot the new point and join it"]
    end
    subgraph READ["Reading: from graph to flows"]
        E["Two neighboring points"] --> F["Change = later level minus earlier level"]
        F --> G{"Which way did the line go?"}
        G -->|Up| H["Inflow exceeded outflow"]
        G -->|Flat| I["Inflow equaled outflow"]
        G -->|Down| J["Outflow exceeded inflow"]
    end
```

---

### Faded Example

A shop counts cartons of drink in its stockroom each week. It placed some large orders, and the deliveries arrived in a wave. It starts with 20 cartons.

| Week | Delivered | Sold | Net flow | Cartons at end |
| --- | --- | --- | --- | --- |
| 1 | 10 | 10 | 0 | 20 |
| 2 | 10 | 15 | −5 | 15 |
| 3 | 30 | 15 | +15 | 30 |
| 4 | 40 | 15 | ___ | ___ |
| 5 | 20 | 15 | ___ | ___ |
| 6 | 5 | 15 | ___ | ___ |

> [!question] Your turn
>
> 1. Fill in the six blanks.
> 2. Sketch the graph on paper, starting at 20. In which week is the climb steepest?
> 3. When do deliveries peak, and when does the stock peak?
> 4. A second shop's graph drops from 40 to 32 cartons in one week, and it sold 15 that week. How many cartons were delivered?

> [!check]- Answer & Why  
> **1.**
>
| Week | Net flow | Cartons at end |
| --- | --- | --- |
| 4 | +25 | 55 |
| 5 | +5 | 60 |
| 6 | −10 | 50 |
>
> **2.** The graph runs 20, 20, 15, 30, 55, 60, 50: flat, down, then up, up, up, and finally down. **Week 4** is steepest (+25) because deliveries exceeded sales by the most.
>
> **3.** Deliveries peak in **week 4**. The stock peaks at the **end of week 5**, because week 5 still brought in more (20) than went out (15).
>
> **4.** The change is , so deliveries were . The line fell, so fewer cartons arrived than were sold.

---

### Boundary Conditions & Failure Modes

The procedure is dependable when you know what each point and flow includes. Check these five things.

**1. Flat does not mean nothing happened.** A flat line can mean 0 in and 0 out, or 500 in and 500 out. Steepness shows only the *difference* between the flows.

**2. The floor at zero hides spare room to serve.** Suppose 3 people are waiting at the pharmacy and 1 more joins. Only 4 can be served, even though the counter could finish 6. The line goes from 3 to 0. Using the *actual* 4 served gives the correct inflow: . Using 6 gives 3, which is wrong.

**3. Lines between points are a guess.** If you count only at 12:00 and 1:00, the line could have grown long and shrunk again in between without your graph showing it.

**4. A missing flow spoils the reading.** If some people give up and walk out, they are part of the outflow too. Leave them out and you will work out too few people joining.

**5. Looks can mislead.** Stretching the vertical axis makes the same change look steeper. Compare numbers, or use graphs drawn with identical axes. If two points are several steps apart, divide the change by the number of steps:

This shares the change evenly across those steps. It does not tell you what any single step did.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: open fault reports  
> A team starts with 5 unfixed fault reports. It can close up to 7 per day.
>
| Day | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| New reports | 4 | 9 | 11 | 8 | 6 | 3 | 1 |
>
> 1. Work out the number open at the end of each day, and sketch it.
> 2. On which days was inflow greater than outflow? Show how the graph tells you.
> 3. A manager says, "The pile was biggest on day 3, when the most reports came in." Correct this.
> 4. How many reports were closed on day 7?

> [!check]- Answer & Why  
> **1.**
>
| Day | Start | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Open at end | 5 | 2 | 4 | 8 | 9 | 8 | 4 | 0 |
>
> **2.** **Days 2, 3 and 4**, the only days where the line rises. A rise means more came in than went out.
>
> **3.** The pile was biggest at the **end of day 4** (9 open). Day 3 had the most new reports and the steepest climb (+4). Day 4 brought 8, still more than the 7 that could be closed, so the pile grew again.
>
> **4.** **5 reports.** There were 4 left over plus 1 new one, so only 5 existed to close. This is the floor at zero.

> [!question] Transfer: reading a stock spike  
> A warehouse starts with 50 boxes and ships exactly 40 every week. It did not record deliveries. Only the end-of-week stock is known:
>
| Week | Start | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Boxes | 50 | 50 | 70 | 110 | 130 | 130 | 100 |
>
> A buyer says, "Stock was highest in weeks 4 and 5, so that is when the supplier sent the most." Is the buyer right? Work out every week's delivery to support your answer.

> [!check]- Answer & Why  
> **The buyer is wrong.** Delivery = 40 shipped + change in stock.
>
| Week | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Change | 0 | +20 | +40 | +20 | 0 | −30 |
| Delivered | 40 | 60 | **80** | 60 | 40 | 10 |
>
> Deliveries were largest in **week 3**, where the graph is steepest, not where it is highest. In week 5 deliveries had already fallen back to 40, the same as shipments, so the stock stayed high without growing. To look into why the stock built up, start with weeks 2 to 4, when it was rising.

---

### Retention Anchors

**Decision triggers**

| You want to know | Look at |
| --- | --- |
| How much there is now | The **height** of the graph |
| Whether more is coming in than going out | Whether the line is **rising** |
| When inflow beat outflow by the most | The **steepest climb** |
| When the pile was biggest | The **highest point** |

**Invariants**

- Change in stock over a step = inflow − outflow.
- A stock keeps rising for as long as inflow exceeds outflow, even while inflow is falling.

**Error traps**

- "Highest inflow means highest stock." Check when inflow drops below outflow instead.
- "A high level means it is still getting worse." A high line may already be falling.
- "Flat means idle." The flows may both be large and equal.
- "Outflow is whatever could have been done." Use what actually left.

**Coming next.** The joining numbers here changed from step to step. The next unit asks what a typical step looks like, how much steps differ, and how often unusual ones turn up.
