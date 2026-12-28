## Choosing the Highest-Leverage Fix

### Advance Organizer

You can already diagnose. This unit covers the next move: **choosing what to change, predicting what else will change, and deciding in advance how you would know you were wrong.**

```mermaid
flowchart LR
    A["Complaint"] --> B["Hypotheses and evidence"]
    B --> C["Diagnosed mechanism"]
    C --> D["Choose the fix<br/>(this unit)"]
    D --> E["Predict side effects"]
    E --> F["Check whether it failed"]
    F -->|"failed"| B
```

Four ideas you will lean on:

- **From Complaint to Hypotheses:** turn a complaint into competing explanations, then request the evidence that separates them.
- **Shorten the Loop:** shorter lead times and smaller, more frequent orders reduce the delay that makes stocks swing.
- **Shared People and a Shared Buffer:** protect shared specialists by starting less at once and pooling safety time at the end.
- **Fixes That Hold:** changes that make the wrong action hard or impossible outlast reminders and training.

> [!question] Entry Prediction  
> A ticket website's server can handle 100 requests per second, and 90 arrive. A 20-second rush pushes arrivals to 130. Users whose page takes more than 5 seconds press refresh, which sends a new request. The site stays jammed **after the rush ends**.
>
> Which fix gives the most improvement for its cost?  
> A. Buy a second server  
> B. Let the waiting line hold more requests  
> C. Cap the waiting line and turn extra requests away at once  
> D. Post a notice asking users not to refresh
>
> Commit to one, and name one thing that could go wrong with it.

> [!check]- Answer & Why  
> **C** is the strongest first choice. The jam sustains itself: long waits cause refreshes, and refreshes cause longer waits. A cap keeps the wait below the 5 seconds that triggers refreshing, so the cycle cannot start.
>
> Its cost: some users are refused, and a cap set too low refuses people you could have served. A adds room but leaves the cycle in place for a larger rush. B makes waits longer. D relies on frustrated people changing their behavior.

---

### Intuition to Formalism (Concreteness Fading)

#### Case 1: The queue that would not drain

Assume each slow request is resent once, immediately, and the server still works on the abandoned original.

| Moment | Arrivals per second | Requests waiting | Wait for the newest request |
| --- | --- | --- | --- |
| Before the rush | 90 | very few | short |
| End of 20-second rush | 130 | $30 \times 20 = 600$ | $600 / 100 = 6$ s |
| 10 seconds later, with refreshes | $90 + 90 = 180$ | $600 + 80 \times 10 = 1{,}400$ | $14$ s |

The rush is over, yet the line grows by 80 per second. The server stays busy, much of it on pages nobody is waiting for. This is **congestion collapse**: plenty of activity, very little useful output.

```mermaid
flowchart LR
    W["Longer wait"] -->|"passes 5 s"| R["More refreshes"]
    R --> Q["Longer line"]
    Q --> W
    S["Second server:<br/>more capacity"] -.->|"drains faster"| Q
    C["Queue cap:<br/>new rule"] -.->|"holds wait under 5 s"| W
```

Now cap the line at 300 requests. The longest wait is $300/100 = 3$ seconds. In the same rush, the line fills after 10 seconds, 300 requests are refused over the next 10, and the line drains in $300/10 = 30$ seconds. (Also tell refused users' software to wait before trying again, and to try only a limited number of times.)

The arithmetic linking line length, completion rate and wait is the same as in **Little's Law** (work-in-progress = throughput × flow time). Strictly, the law describes long-run averages in a steady system; during a rush, use the plain line-divided-by-rate estimate.

#### Case 2: The orders that would not settle

A shop sells 100 bottles a week, keeps 100 on the shelf, and waits 2 weeks for each order. Sales then rise to a steady 120. Each week the delivery arrives, bottles sell, and the shop orders.

- **Old rule:** order = this week's sales + (100 − shelf stock). It ignores bottles already on the way.
- **New rule:** order = this week's sales + (goal − shelf stock − stock on order). The goal is 100 spare plus one week of sales in transit, so 220 after the rise.

| Week | Old: stock | Old: order | New: stock | New: order |
| --- | --- | --- | --- | --- |
| 1 | 80 | 140 | 80 | 160 |
| 2 | 60 | 160 | 60 | 120 |
| 3 | 80 | 140 | 100 | 120 |
| 4 | 120 | 100 | 100 | 120 |
| 5 | 140 | 80 | 100 | 120 |
| 6 | 120 | 100 | 100 | 120 |

Sales changed once, by 20. Under the old rule, orders swing between 80 and 160, and this simple model repeats that cycle indefinitely. A supplier seeing those orders would think demand was wild. That amplification is the **bullwhip effect**.

The new rule needs no extra space, stock or money for equipment. It uses information the shop already has: what it ordered and has not received.

#### Case 3: The hole in the wrong place

A furniture maker drills cabinet panels. Per 1,000 panels, 20 are drilled wrong. Illustrative repair costs rise with distance from the source: $2 at the drill, $15 at final assembly, $120 at the customer's home.

Today assembly catches 16 and 4 reach customers: $16 \times 15 + 4 \times 120 = 720$, or $720 per 1,000 panels.

| Option | What happens per 1,000 panels | Cost |
| --- | --- | --- |
| Second final inspector | 19 caught, 1 escapes: $405 in repairs | $405 + $300 wages = $705 |
| Locating pin so the panel fits only one way | 1 wrong hole instead of 20; with 80% caught, average repair cost $36 | $36, plus $600 once |

The pin saves about $684 per 1,000 panels, so it repays its $600 within the first 1,000. The inspector improves finding errors; the pin reduces making them.

Teams often rank such failures using **failure mode and effects analysis (FMEA)**, which rates severity (how bad), occurrence (how often) and detection (how likely to slip past). The inspector improves only detection. The pin improves occurrence. The ratings help you sort problems, but they do not prove a fix worked.

#### From cases to a model: the leverage ladder

**Leverage** means how much a change improves the result for the cost and effort spent. The **leverage ladder** sorts fixes by what they change.

```mermaid
flowchart BT
    A["1. More capacity or stock<br/>changes an amount"] --> B["2. Shorter delay<br/>changes how soon things arrive or are known"]
    B --> C["3. Better information<br/>changes what a decision-maker sees"]
    C --> D["4. New rule<br/>changes what a decision-maker does"]
    D --> E["5. New design<br/>changes what can happen at all"]
```

| Rung | Typical fixes | Question to ask |
| --- | --- | --- |
| 1. Capacity or stock | Extra machine, more staff, more inventory | Is there truly too little? |
| 2. Delay | Shorter lead time, earlier defect check | What are we learning too late? |
| 3. Information | Share customer sales, show stock on order | What can the decider not see? |
| 4. Rule | Queue cap, limit on unfinished work, new order rule | What behavior does the current rule produce? |
| 5. Design | Mistake-proofing, shared single line, removed handoff | Can the failure path be removed? |

Higher rungs *usually* offer more leverage. The order is a rule of thumb, inspired by Donella Meadows' "leverage points" and the fix-strength ladder. It is not a law.

#### The other two tools

A **second-order side effect** is what happens because the system, including its people, responds to your fix. Ask:

1. Where will the pile or the constraint move?
2. How will people adapt or work around it?
3. What new cost, delay or blind spot appears?

A **verification measure** is a number chosen *before* the change that could show the fix failed. It has a baseline, a failure line and a review date. Add a **guardrail**: a second number that warns of a side effect.

> **Rule:** Act on the diagnosed mechanism. Compare fixes across rungs. Name the side effects. State what result would mean you were wrong.

#### Worked example: late eyeglasses

**Facts.** Demand is 136 pairs per 8-hour day. Hourly capacities are grinding 30, coating 18 and fitting 25. Coating stops for a 1-hour lunch. Dust spoils 10% of coated lenses, which must be redone. The manager wants a faster grinder.

**Step 1: Find the mechanism.** Coating makes $7 \times 18 = 126$ attempts and about 113 good pairs. Demand is 136, so the backlog grows by about 23 a day. *Why this matters:* coating limits output, so a faster grinder only feeds a longer line.

**Step 2: Compare fixes.**

- Stagger lunches so coating runs 8 hours: 144 attempts a day. This is a rule change.
- Have the grinding operator, who has spare time, clean and check lenses *before* coating. Suppose a trial shows spoilage falling to 2%. This changes the process design.
- Together: $144 \times 0.98 \approx 141$ good pairs a day, above demand of 136.

*Why before buying a second coater:* this is the **Theory of Constraints** order of work: use the constraint fully before paying to enlarge it.

**Step 3: Predict side effects.** Lunch cover needs a second trained person. Load-to-capacity becomes $136/141 \approx 96\%$, leaving only 5 spare pairs a day. A backlog of 100 pairs would take about 20 working days to clear, and any extra rush lengthens that.

**Step 4: Set the check.** After 2 weeks the fix has failed if good output averages below 138 a day while work is waiting, or the backlog is not falling. The guardrail is lenses scratched during cleaning. If demand rises toward 141, plan more coating capacity.

#### Faded example: the shared electrician

A firm starts 5 kitchen jobs together. Each needs 4 days from its one electrician, who rotates daily between them. Jobs finish on days 16 to 20, an average of day 18. The owner wants to hire a second electrician.

**Step 1 (done for you): mechanism.** All five jobs stay unfinished together because work is spread across them. This is multitasking.

> [!question] Step 2: Propose a fix above rung 1  
> What rule would you change, and what finish days result? Ignore switching time.

> [!check]- Answer & Why  
> Finish one job before starting the next. Jobs complete on days 4, 8, 12, 16 and 20, averaging day 12.
>
> The last job still finishes on day 20 because total work and capacity are unchanged. The others finish earlier because the electrician's days are no longer scattered. Real switching time would make daily rotation even worse.

> [!question] Step 3: Predict two side effects

> [!check]- Answer & Why  
> The last customer sees no electrician until day 17 and may complain. If the current job is stuck waiting for parts, a rigid rule would leave the electrician idle, so allow switching when blocked. Other trades may also need rescheduling, because each job now needs its wiring at a particular time.

> [!question] Step 4: Write the verification measure

> [!check]- Answer & Why  
> One good version: across the next 5-job group, the fix fails if the average finish is later than day 14 or the last finish is later than day 20. Guardrail: days the electrician waits while another job is ready.
>
> "The new schedule was posted" is not a check. It shows the change was made, not that it helped.

---

### First-Principles Mechanism & Misconceptions

#### Why changing behavior often beats adding amount

A system's pattern over time comes from how its parts respond to each other: what they see, when they see it, and what they then do. Adding amount often leaves those responses unchanged. The second server still has refreshing users. Extra bottles still feed an order rule that forgets deliveries in transit.

The boundary matters. If demand truly exceeds what the constraint can do, even with no wasted time or rework, no dashboard will create the missing hours. Add capacity or reduce the demand. And during an active collapse, contain the damage first (refuse or clear requests), then make the lasting change.

#### Misconception 1: The best fix is the biggest investment

> [!question] Predict  
> In Case 3, suppose an automated camera inspection system costs $40,000 and catches every wrong hole at final assembly. Does it beat the $600 pin?

> [!check]- Answer & Why  
> **Refute:** With perfect detection, 20 wrong panels still need repair: $20 \times 15 = 300$, or $300 per 1,000. The pin design averages $36 and costs far less.
>
> **Repair:** Price tells you what a fix costs, not where it acts. Ask what part of the mechanism it changes.

#### Misconception 2: When unsure, a buffer is safe

> [!question] Predict  
> In Case 2, the manager keeps the old order rule but raises the shelf goal from 100 to 200 when sales rise. What happens to the swings?

> [!check]- Answer & Why  
> **Refute:** They grow.
>
| Week | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Stock | 80 | 60 | 180 | 320 | 340 | 220 |
| Order | 240 | 260 | 140 | 0 | 0 | 100 |
>
> Raising the goal gives an unstable rule a fresh shove, and ordering still ignores stock in transit. (Orders cannot go below zero.) In Case 1, a longer line likewise means longer waits and more refreshes.
>
> **Repair:** Buffers do protect against variation when sized and placed for a known risk, such as a small stock of work before a constraint. But they carry costs, can age or become obsolete, and can hide problems. "Unsure" is a reason to get evidence.

#### Misconception 3: Keeping everyone busy maximizes output

> [!question] Predict  
> Cutting can do 20 parts an hour, painting 12 and packing 18. Cutting runs flat out for 8 hours. What happens to finished output and waiting parts?

> [!check]- Answer & Why  
> **Refute:** Output remains 12 an hour. Parts waiting for paint rise by 8 an hour, reaching 64. The last of them faces more than 5 hours of waiting.
>
> **Repair:** Release work at the pace of painting. Cutting will then show 60% utilization, and that spare time is not by itself a problem. **Lean** practice calls making work ahead of need *overproduction*.

#### Misconception 4: The cause chain ends at human error

> [!question] Predict  
> The team finds that a worker loaded the panel backwards. Is "retrain the worker" a complete answer?

> [!check]- Answer & Why  
> **Refute:** Ask why a backwards panel was able to fit, and why nothing stopped the drill.
>
> 
>
```mermaid
flowchart TD
    A["Wrong hole"] --> B["Panel loaded backwards"]
    B --> H["Stopping here: blame the worker"]
    B --> C["Table accepts either direction"]
    B --> D["Panel ends look alike"]
    C --> F["Design fix: add locating pin"]
    D --> F
```
>
> **Repair:** Treat a human error as a clue about conditions. Training can help with a real knowledge gap, but it is weak protection against a slip that the design still allows.

---

### Contrasting Cases

|  | Warehouse order swings | Ferry dock backlog | **Non-example** |
| --- | --- | --- | --- |
| Situation | Suppliers see only bulky warehouse orders, not store sales | 50 cars arrive per busy hour; loading handles 40 with no avoidable stops | Labels keep getting swapped |
| Fix | Share store sales and stock on order; agree how to use them | Add loading capacity or limit bookings | "Everyone be more careful" |
| Rung | Information and rule | Capacity, or a demand-limiting rule | No lasting change to the process |
| Side effect | Bad data can spread bad orders | The road or unloading may become the constraint; limits turn travelers away | Errors may go unreported for fear of blame |
| Failure check | Order spread relative to sales spread does not fall over 12 weeks | Waiting cars still build up during comparable busy hours | None stated |

The ferry case is important: **a bottom-rung fix can be the right one** when the evidence shows a true capacity shortfall. The ladder prompts comparison; it does not ban spending.

---

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why can a longer waiting line make an overload worse? Then name the parts of a useful verification measure.

> [!check]- Answer & Why  
> A longer line at the same service rate means a longer wait. Once waits pass the timeout, people or software resend, adding arrivals and lengthening the line again.
>
> A useful check has a measure, baseline, failure line and review date, plus a guardrail for side effects.

> [!question] 2. Discrimination  
> Final inspection finds a crooked bracket hours after it was fitted, after many more have been built. Classify each fix by rung and choose one to try first: (a) hire another final inspector, (b) check each bracket immediately after fitting, (c) use a bracket and frame that can only join straight.

> [!check]- Answer & Why  
> (a) Capacity. (b) Delay and information: the error is learned sooner. (c) Design.
>
> Try (c) if it is affordable and reliable, because it removes the failure path. If redesign will take months, use (b) now. It limits how many bad units are built but does not by itself prevent the first one.

> [!question] 3. Novel transfer: recurring defect  
> A hospital lab keeps receiving blood tubes with the wrong patient's label. Staff print several patients' labels at a desk, then carry them to the ward. Propose a fix, two side effects and a failure check.

> [!check]- Answer & Why  
> **Fix:** At the bedside, scan the patient's wristband and print only that patient's label. This changes the design so that other patients' labels are not in hand.
>
> **Side effects:** Draws may take longer; printer or scanner faults may push staff back to desk printing.
>
> **Check:** Record the current mislabel rate per 10,000 tubes. Set a target reduction with the lab, for example at least half, and review after enough samples to see beyond ordinary variation. The fix fails if that reduction does not appear. Guardrails: draw time and number of desk-printed labels.
>
> Confirm the mechanism first by checking whether errors come from desk-printed batches.

> [!question] 4. Novel transfer: project delay  
> A repair shop has 30 jobs inside and finishes 4 a day. It caps jobs inside at 12; the rest wait at intake. Output stays at 4 a day. What improves, what may not, and what would you measure?

> [!check]- Answer & Why  
> Average time inside falls from $30/4 = 7.5$ days to $12/4 = 3$ days, once the shop settles.
>
> The customer's total wait may not improve: 18 jobs have moved to a line outside. With the same demand and output, the total stays about 7.5 days. It falls if less juggling raises output, or if demand is managed or capacity added.
>
> Measure **request-to-finish** time, not only time inside. Guardrails: jobs waiting at intake and urgent jobs delayed.

> [!question] 5. Spiral link  
> Connect "squeeze before you spend," protective buffers, and fixes that hold. Give the question each one asks about a proposed fix.

> [!check]- Answer & Why
>
> - **Squeeze before you spend:** Is the constraint losing time or capacity that we can recover?
> - **Protective buffers:** Which specific variation does this buffer absorb, and what cost or problem might it hide?
> - **Fixes that hold:** Will the change still work when people are tired, rushed or new?
>
> Together they test need, protection and durability. A verification measure then tests whether the result actually improved.

---

### Retention Anchors

**Primitives**

- **Leverage ladder:** capacity or stock → delay → information → rule → design. Usually increasing leverage, not guaranteed.
- **Second-order side effect:** the system's response to your fix.
- **Verification measure:** baseline, failure line, review date and guardrail.

**Causal edges**

- Long wait → retries → more arrivals → longer wait.
- Forgotten stock on order → repeated ordering → stock and order swings.
- Design permits a slip → defect → higher cost the farther it travels.
- Release faster than the constraint → more unfinished work → longer flow time.

**Refuted misconceptions**

- "Bigger investment means bigger leverage." Look at where the fix acts.
- "A buffer is always safer." It must match a known risk, and it has costs.
- "Busier stations mean more output." The constraint sets the limit.
- "Human error is the root cause." Ask what allowed the error and let it pass.

**Before you choose:** *What mechanism does this change? What happens next? What result would prove it failed?*
