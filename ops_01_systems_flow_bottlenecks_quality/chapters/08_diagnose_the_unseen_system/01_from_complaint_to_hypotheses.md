## From Complaint to Hypotheses

### Advance Organizer

**Goal.** Turn a vague complaint such as "we're always late" into four things:

1. Specific symptoms you can count.
2. A map of how work flows.
3. Two or more rival explanations.
4. A short list of records that can tell those explanations apart.

**What you bring** (one-line refreshers):

- **Finding the constraint:** the constraint is the step that limits the whole system's output, so look for where work piles up in front, not for who looks busiest.
- **Reading loop fingerprints:** the shape of a graph over time hints at the structure that produces it.
- **Taming variability:** find where unevenness is *created*, not only where it is felt.
- **When the rescue makes it later:** adding people or pressure to a late project can add coordination work and rework.
- **Past "someone made a mistake":** an error is where the why-questions start, not where they stop.

**When to use this procedure.** Use it when the complaint is fuzzy, work items move through steps again and again, and you can count or time something. This unit ends with tested explanations. Choosing the fix comes next.

> [!question] Entry Prediction  
> A T-shirt print shop ships late. The manager says, "Packing is drowning every afternoon. Hire two more packers."  
> About 40 orders arrive per day. Packing can handle 80 per day, one truck leaves at 5 p.m., and every evening packing has nothing left waiting.  
> **What will two more packers do to late orders?**

> [!check]- Answer & Why  
> Very little. Packing already finishes everything it receives before the truck leaves, so the late orders must be spending their extra time somewhere earlier.  
> The afternoon rush is real, but a rush at one step does not show that the step limits output. You cannot yet say where the cause is, only that "packing is too slow" is a weak explanation.

### Conceptual Why + Worked Example

#### Three scenes where the noise and the cause are apart

The numbers in these scenes are invented for illustration.

| Scene | What people shout | What is happening underneath |
| --- | --- | --- |
| **Queue collapse.** A server handles 100 requests per second and receives 90. It slows to 80 for one minute, leaving 600 requests waiting, or 7.5 seconds of work. Users give up after 5 seconds and retry. | "The server keeps falling over!" | Retries add arrivals just when spare capacity is gone. The retry rule feeds the collapse. |
| **Bullwhip simulation.** Shop sales step from 100 to 110 a week and stay there. Factory orders climb to 180, then drop to 40. | "Demand is wild!" | End demand changed once. Delays and ordering rules upstream made the swings. |
| **Defect-cost escalation.** A wrong size is typed on an order form. Fixing it at entry costs $0.50, after printing $8, and after delivery $30. | "Printing keeps messing up!" | The error began at entry and travelled. The form accepted it, and nothing checked it early. |

In each scene, **the place where the pain shows is not where it starts**. The third scene also does not end at "the typist slipped." A form that accepts a wrong size and a process with no early check are conditions you can examine.

#### No single framework sees all of it

You already know several tools. Each answers a different question.

| Lens | Question it answers well | What it can miss |
| --- | --- | --- |
| Little's Law (work in progress = throughput × flow time) | Do the count, rate and time agree? | *Why* any of them is what it is |
| Theory of Constraints | Which step or rule limits output? | Swings created by delayed reactions |
| Stocks and feedback loops | Why does it surge, swing or run away? | Which single item failed, and how |
| Lean value-stream map | Where do items sit and wait? | Behaviour that changes over weeks |
| FMEA (a rated list of ways things can fail) | Which possible failures deserve worry? | What actually happened. A rating is a judgment, not a record. |

If you pick your favorite lens first, you tend to collect only the evidence it asks for. So start from the symptom.

#### The procedure

```mermaid
flowchart TD
    A["Vague complaint"] --> B["1. Triage into countable symptoms"]
    B --> C["2. Map the flow end to end"]
    C --> D["3. Write rival hypotheses"]
    D --> E["4. Request evidence that splits them"]
    E --> F{"5. What does the evidence contradict?"}
    F -->|"Some rivals"| G["Strike those, keep the rest"]
    F -->|"Nothing"| D
    F -->|"Everything"| C
```

Three new terms drive it:

- **Symptom triage** is the first sorting pass. You split a complaint into separate countable symptoms and note where, since when, and in what shape each one appears. (Emergency rooms use "triage" for sorting patients.)
- **Competing hypotheses** are two or more explanations that could each produce the symptom but predict *different* observations.
- An **evidence request** is a short list of counts and timestamps (records of when something happened), each chosen because it could prove a hypothesis wrong.

#### Worked example: the print shop

> "Orders are always late, packing is drowning, we need two more packers."

**Step 1: Triage.**

|  | Symptom A | Symptom B |
| --- | --- | --- |
| Countable form | Days from order to shipping (promise: 2) | Orders waiting at packing, hour by hour |
| Who sees it | Customers | Packers, in the afternoon |
| Shape | Getting worse over recent weeks | Repeats daily |

*Why:* "late" and "drowning" may have different causes, so each needs its own explanation. "Hire packers" is recorded as a claim to test, not a task to do.

**Step 2: Map the flow.** Follow one order from arrival to truck, including every place it can wait.

```mermaid
flowchart LR
    O["Orders arrive"] --> P["Proof check"]
    P --> R["Print"]
    R --> Q1["Waiting pile"]
    Q1 --> D["Dryer"]
    D --> Q2["Dried-shirt rack"]
    Q2 -->|"moved once, 1 p.m."| K["Pack"]
    K --> T["5 p.m. truck"]
```

*Why:* a map that shows only the departments that complain cannot reveal a cause in a quiet one.

**Step 3: Write rivals**, each with a prediction that could fail.

| Hypothesis | If true, we should see |
| --- | --- |
| H1. Packing is too slow | A pile at packing carried overnight |
| H2. An earlier step is the constraint | A growing pile before it, and that step never waiting for work |
| H3. Promised dates rely on old backlog figures, so sales overreact | Incoming orders rising and falling in waves |
| H4. Reprints are eating capacity | A jump in reprints around when lateness grew |
| H5. Lumpy transfer creates the rush | Work reaching packing in one large load |

*Why:* these cover different causes: a constraint (H1, H2), a feedback delay (H3) and sources of variation (H4, H5).

**Step 4: Request evidence.** Ask for this over 10 working days:

| Record | Splits |
| --- | --- |
| Orders received each day | H3 from the rest |
| Pile in front of every step at 9 a.m. | H1 from H2 |
| Orders each step finishes per day, and any time it waited for work | H1 from H2 |
| Reprints per day, with where each was found | H4 |
| Time each handoff happened, for 20 sample orders | H5, and where flow time goes |

*Why:* "send me all the data" buries you. Each line here has a job.

**Step 5: Read the results.**

- Orders received: 36 to 45 a day, averaging 40, with no wave pattern.
- Pile before the dryer: 20 on day 1, rising by about 4 a day to 56 on day 10.
- Dryer: finished 36 every day and never waited for work.
- Packing: no overnight pile. It can do 80 a day and receives 36, all at 1 p.m.
- Reprints: 0 or 1 a day, with no trend.
- Sample orders: 3.0 days on average, of which 1.1 days is waiting before the dryer and 0.5 is waiting on the dried-shirt rack.

The dryer's load-to-capacity ratio is $40/36 \approx 1.11$. Above 1, the pile must keep growing. Little's Law, rearranged, gives a cross-check on the average pile of 38:

$$
\text{waiting time} \approx \frac{\text{work waiting}}{\text{throughput}} = \frac{38}{36} \approx 1.1 \text{ days}
$$

This agrees with the timestamps.

| Hypothesis | Verdict |
| --- | --- |
| H1 Packing too slow | **Struck.** It has spare capacity. |
| H2 Earlier constraint | **Survives:** the dryer. It explains why lateness keeps worsening. |
| H3 Delayed overreaction | **Struck** for this window. No waves. |
| H4 Reprints | **Struck** as the main driver. Too few, and unchanged. |
| H5 Lumpy transfer | **Survives.** It explains the afternoon rush and adds about half a day of waiting. |

#### Two tempting moves the map rules out

- **"Keep every machine busy."** Printing is rated at 44 a day. Running it flat out would not push more than 36 through the dryer. If printing fed the dryer 44 a day, the pile would grow by 8 instead of 4. Higher local utilization would add work in progress, not output.
- **"Add a bigger waiting rack, to be safe."** A small pile protects the dryer from running out of work. A pile of 72 would mean about $72/36 = 2$ days of waiting at that point alone. More buffer is not automatically less risk.

### Faded Example

A garden supplier's buyer says: "Three weeks ago we were nearly out of potting soil. Now we're buried. Demand is impossible to predict."

**Triage (given):** the symptom is stock on the shelf swinging widely. A swinging shape suggests looking for correction with a delay, though the shape alone proves nothing.

**Map (given):** buyer orders → supplier → delivery 3 weeks later → shelf → sales.

**Rivals (partly given):**

| Hypothesis | If true, we should see |
| --- | --- |
| H1. Customer demand swings | Weekly sales rising and falling about as much as stock does |
| H2. The buyer ignores stock already on order | **Blank 1** |
| H3. The supplier delivers erratically | Deliveries that differ from what was ordered 3 weeks earlier |

> [!question] Fill Blank 1 and Blank 2  
> **Blank 1:** What should you see if H2 is true?  
> **Blank 2:** Write the evidence request. Which weekly records do you need?

> [!check]- Answer & Why  
> **Blank 1:** Large new orders when the shelf is low, *even though large deliveries are already on the way*, followed by a pile-up when they all land.  
> **Blank 2:** For each week: sales (including unmet requests), deliveries received, ending stock, the new order with its date, and the rule the buyer used. Add what was already on order at each decision, which you can work out from order and delivery dates.  
> *Why:* shelf stock alone shows the swing but cannot separate the three rivals.

The records arrive. Before week 1 the shelf held 200, and 100 units were due in each of weeks 1 to 3. The buyer says, "I order what we sold, plus whatever the shelf is short of 200."

| Week | Sales | Delivery | Shelf at week's end | New order |
| --- | --- | --- | --- | --- |
| 1 | 130 | 100 | 170 | 160 |
| 2 | 100 | 100 | 170 | 130 |
| 3 | 100 | 100 | 170 | 130 |
| 4 | 100 | 160 | 230 | 70 |
| 5 | 100 | 130 | 260 | 40 |
| 6 | 100 | 130 | 290 | 10 |
| 7 | 100 | 70 | 260 | 40 |
| 8 | 100 | 40 | 200 | 100 |
| 9 | 100 | 10 | 110 | 190 |
| 10 | 100 | 40 | 50 | 250 |
| 11 | 100 | 100 | 50 | 250 |
| 12 | 100 | 190 | 140 | 160 |
| 13 | 100 | 250 | 290 | 10 |
| 14 | 100 | 250 | 440 | 0 |

> [!question] Fill Blank 3 and Blank 4  
> **Blank 3:** Give a verdict on H1, H2 and H3. For H2, work out how much was already on order when the buyer ordered 250 at the end of week 10.  
> **Blank 4:** The buyer proposes raising the shelf target from 200 to 400. Would that stop the swings?

> [!check]- Answer & Why  
> **Blank 3:**
>
> - **H1 struck.** Sales were 100 every week after week 1. The week 1 bump *started* the disturbance, but demand did not keep driving it.
> - **H3 struck.** Every delivery from week 4 on equals the order placed 3 weeks earlier.
> - **H2 survives.** At the end of week 10, the week 8 and week 9 orders were still coming: $100 + 190 = 290$. With 50 on the shelf, the buyer already had 340.
>
> A rule that counts stock on order would target 500 in total (200 on the shelf plus three weeks of sales on the way) and order $500 - 340 = 160$, not 250.
>
> **Blank 4:** No. With the same rule, the same swings happen around a level 200 units higher, so the week 14 peak becomes 640. The extra stock reduces shortages but raises carrying cost and the risk of spoiled or unsold goods.

### Boundary Conditions & Failure Modes

| When the procedure strains | What to do |
| --- | --- |
| Harm is happening now, as in a retry collapse | Contain it first, for example with an admission limit, then collect evidence. Save the records from before the change. |
| It is a one-off event with no repeating flow | Trace a branching why-chain and ask which layers of defense failed. Daily counts may tell you little. |
| Records are missing or filled in from memory | Collect fresh timestamps for a short period and treat old ones as doubtful. |
| The suspected delay is long compared with your window | Cover several full delay cycles. Ten days could not reveal a slow seasonal wave. |
| A pile is still growing | Little's Law is a relation between long-run averages, so use it only as a rough check. |
| The wobble is ordinary, common-cause variation | Do not invent a story for each high point. Reacting to each one is tampering. |
| All your rivals are struck | Your map is probably missing a step, a rule or a loop. Go back and walk the flow. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem, Part A  
> "Customers keep getting the wrong size of our work gloves. The new packer is careless. Retrain him."  
> Orders are picked from shelf bins, packed and shipped. Do the triage, sketch the flow, write at least three rivals with predictions, and list your evidence request.

> [!check]- Answer & Why  
> **Triage:** count wrong-size returns per number of orders shipped, each week. Ask when it rose, which sizes are involved, and whether the shape is a step, a ramp or ordinary jitter.  
> **Flow:** glove supplier labels → shelf bins → picking → packing → shipping → customer → return.  
> **Rivals:**
>
> - The new packer errs more than others. Prediction: his error *rate* per order is clearly higher, and the rise began when he did.
> - Sizes are easy to confuse. Prediction: all packers make similar swaps, starting after a label or bin change.
> - Gloves are mislabeled or misfiled before picking. Prediction: wrong items are found sitting in bins or incoming cartons.
> - The order is recorded wrongly. Prediction: the pick slip already differs from what the customer asked for.
>
> **Evidence:** weekly returns and shipments; orders and errors by packer; sizes swapped; dates of staff, label, bin and order-form changes; a comparison of customer request, pick slip and returned item; a spot check of bins.  
> *Why:* a raw error count by person is misleading if people pack different volumes.

> [!question] Unassisted Problem, Part B  
> Returns ran at about 4 per 1,000 shipments for months, then about 20 per 1,000 for the last 4 weeks. The new packer started 9 weeks ago. In the last 4 weeks he had 11 errors in 500 orders and a veteran had 9 in 500. Nearly all are M/L swaps. The supplier's labels changed 4 weeks ago, with the size now in tiny print, and M and L bins sit side by side. Pick slips match customer requests. What survives, and how far should the why-chain go?

> [!check]- Answer & Why  
> **Survives:** easy-to-confuse sizes. The step to a new level suggests a special cause. It matches the label change, and both packers have similar rates (2.2% and 1.8%).  
> **Weakened or struck:** the new-packer explanation, since the rate stayed normal for his first 5 weeks and the veteran shows the same jump. Wrong order recording is struck by the matching pick slips.  
> **Still open:** mislabeled or misfiled gloves. Spot check the bins before closing it.  
> **Why-chain:** wrong size picked → the two look alike → tiny print and neighbouring bins → nobody reviewed the new label. A second branch: the error reached the customer → no size check before sealing. "The packer picked wrong" is a link in the chain, not its end.

> [!question] Transfer: a new case  
> "Our app releases are always late because testing is slow. Add testers."  
> Screen work and server work proceed separately and both must finish before testing. One database specialist is shared across three projects. Produce your rivals and evidence request, and say what result would clear testing.

> [!check]- Answer & Why  
> **Triage:** separate "testing *starts* late" from "testing *takes* too long."  
> **Map:** design → screen work and server work in parallel → merge → testing → release, with fixes looping back from testing.  
> **Rivals:**
>
> - Testing is the constraint: ready builds wait for testers, who never run out of work.
> - Merge-point delay: testing waits for whichever branch finishes last.
> - Shared specialist switching between projects: server tasks wait while he has several open.
> - Rework cycle: builds bounce back repeatedly, often for faults created earlier.
>
> **Evidence:** for each task, planned and actual dates for ready, start and finish; who did it; each person's open tasks; how often builds were returned and where each fault originated; time testers spent waiting.  
> **What clears testing:** builds start testing as soon as they are ready, take about the planned time, and testers often wait for them, with little repeat testing. Late arrival then points upstream. More testers would not help it arrive sooner, and newcomers would add coordination and training load.

### Retention Anchors

**Decision triggers**

- A complaint names a person or team: turn it into a count, a place and a start date.
- A fix arrives with the complaint: record it as a hypothesis.
- A graph swings: look for delayed correction, then test it.
- A pile grows steadily: compare arrivals with each step's capacity.

**Invariants**

- Every hypothesis states what you should see if it is true.
- Every evidence item could change your mind.
- A step's daily output shows its capacity only when it had enough work.

**Error traps**

- The loudest spot is not necessarily the cause.
- No favorite framework fits every symptom.
- Busier steps do not mean more system output.
- More buffer can mean longer waits and more cost.
- "Human error" is a place to keep asking why.

**One line to remember:** *count it, map it, rival it, then request what could prove you wrong.*
