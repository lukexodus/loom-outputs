## Fixes That Hold

### Advance Organizer

You can already trace a defect past "someone made a mistake" to the conditions in the system that allowed it. This unit answers the next question: **which change will keep it from coming back?**

Two quick refreshers:

- **Past "Someone Made a Mistake":** a why-chain should continue beyond the person to the conditions that made the slip easy.
- **Naming the waste:** rework and unnecessary processing use time without giving the customer anything extra.

You will meet three ideas: the **fix-strength ladder** (a ranking of fixes), **mistake-proofing** (designing the work so errors are blocked or caught at once) and **stop-and-signal** (raising a problem the moment it appears).

> [!question] Entry Prediction  
> A packer types each customer's address into a label printer. There are 400 parcels a day, and 2 in every 100 labels have a typing error. The manager can choose one of these:
>
> - **A.** A 30-minute retraining session
> - **B.** A large "CHECK THE ADDRESS" sign
> - **C.** A pop-up warning when postcode and city do not match, with a "Print anyway" button
> - **D.** Scanning a barcode on the order slip, so the label prints straight from the order record
>
> Which leaves the fewest typing errors after two months? Could a different choice still look very good in week one? Commit to an answer.

> [!check]- Answer & Why  
> **D** leaves the fewest, because nobody types the address, so a typing error has no place to happen.
>
> **A** can look excellent in week one, since everyone has just been reminded and is paying attention. The work itself has not changed, so the errors can creep back.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the packing desk

Today the desk sends out $400 \times 0.02 = 8$ wrong labels a day. The manager runs a retraining session. These illustrative figures show what can happen next:

| Time | Before | Week 1 | Week 2 | Week 4 | Week 6 | Week 8 |
| --- | --- | --- | --- | --- | --- | --- |
| Wrong labels per day | 8.0 | 2.0 | 3.2 | 5.2 | 6.4 | 7.2 |

A report written in week 1 would call this a success. The time series through week 8 shows the level climbing most of the way back.

#### Representational: where each fix acts

```mermaid
flowchart LR
    O["Address typed by hand"] --> S["Typing slip"]
    S --> L["Wrong label printed"]
    L --> X["Parcel escapes to wrong address"]
    E["Eliminate: scan to print"] -.->|removes the typing step| O
    R["Remind or retrain"] -.->|makes slips rarer for a while| S
    D["Detect: warning pop-up"] -.->|flags it, can be ignored| L
    F["Force: printing blocked"] -.->|cannot continue| L
```

Arranged from strongest to weakest, these form the **fix-strength ladder**:

| Rung | Type of fix | What it asks of the person | At the packing desk |
| --- | --- | --- | --- |
| 4 (strongest) | **Eliminate** the step or the chance of error | Nothing for this error, since the step is gone | Scan to print |
| 3 | **Force**: the wrong action cannot be completed (a *forcing function*) | Correct it before work can continue | Printer refuses a mismatched postcode |
| 2 | **Detect**: flag the error right away | Notice the flag and act on it | Pop-up with "Print anyway" |
| 1 (weakest) | **Remind or retrain** | Remember, every single time | Training, sign |

Rungs 2 to 4 are forms of **mistake-proofing**, also called *poka-yoke* (a Japanese term for avoiding slips, popularised by the engineer Shigeo Shingo). Other sources split the ladder into more or fewer rungs, but the direction is the same.

#### Abstract: the rule

> **Choose the highest rung that is feasible. A fix is stronger when it depends less on someone remembering, noticing and choosing correctly in the moment.**

*Feasible* means you can afford and build it, and it still lets legitimate work get done.

For counting, use:

$$
\text{errors getting through per day} = N \times p \times (1 - c)
$$

- $N$: chances for the error per day
- $p$: long-run fraction of chances where the slip happens
- $c$: fraction of slips stopped before they leave the step

Reminders try to lower $p$. Detection and forcing raise $c$. Elimination removes the chance itself, so that kind of error drops to zero.

#### Worked Example: choosing the address fix

**Step 1. Name the error and the condition behind it.** The error is a mistyped address. Asking "why" leads past "the packer was careless" to "an address already held in the order record is typed again by hand."  
*Why this matters:* the fix should act on that condition. The retyping is also unnecessary processing.

**Step 2. Estimate each option.** Suppose the postcode check can spot 60 in 100 typing errors, and packers click "Print anyway" on 1 in 4 flags. The pop-up then stops $0.60 \times 0.75 = 0.45$ of slips.

| Option | $p$ | $c$ | Typing errors getting through per day |
| --- | --- | --- | --- |
| Today | 0.02 | 0 | 8.0 |
| Retrain, week 1 | 0.005 | 0 | 2.0 |
| Retrain, week 8 | 0.018 | 0 | 7.2 |
| Warning pop-up | 0.02 | 0.45 | 4.4 |
| Printing blocked | 0.02 | 0.60 | 3.2 |
| Scan to print | no typing | not needed | 0 |

*Why this matters:* blocking beats warning only because it cannot be clicked past. Both miss the errors the postcode check cannot see.

**Step 3. Test feasibility.** The orders are already digital, so scanning needs a barcode on each slip and a scanner. If orders arrived as handwritten notes, elimination might be out of reach, and blocking would be the next candidate.

**Step 4. Choose, and state what remains.** Choose scan to print. It does not fix an address the customer entered wrongly, or a correct label stuck on the wrong parcel. Those have different causes and need their own fixes.

#### Faded Example: the missing washer

> [!question] Complete steps 3 to 5  
> Workers pack 200 hardware kits a day and forget the washer in 3 of every 100.
>
> - **Step 1 (done).** Today: $200 \times 0.03 = 6$ incomplete kits a day.
> - **Step 2 (done).** A scale beeps at a wrong weight. It spots 90 in 100 missing washers, but workers ignore 1 beep in 10. So $c = 0.9 \times 0.9 = 0.81$, and $6 \times 0.19 = 1.14$ get through.
> - **Step 3.** A gate holds the bag until the weight is right and cannot be overridden. How many get through?
> - **Step 4.** A supplier offers a bolt with the washer permanently attached. Which rung is this?
> - **Step 5.** Which do you choose, and what would change your choice?

> [!check]- Answer & Why  
> **Step 3:** $6 \times (1 - 0.9) = 0.6$ a day. The gate removes the option to ignore the signal.
>
> **Step 4:** Eliminate. There is no separate washer to forget.
>
> **Step 5:** Choose the attached washer if its price, supply and fit are acceptable. If not, choose the gate. The ladder asks for the strongest *feasible* fix.

---

### First-Principles Mechanism & Misconceptions

#### Why the lowest rung fades

A retraining session changes what is in people's heads. It leaves the task, the tools and the time pressure as they were. Attention drifts, busy periods arrive, new staff join, and a sign seen every day stops being noticed. A scanner keeps doing its job through all of these, as long as it works and is used.

> [!question] Predict  
> "We retrained everyone and put up a sign, so the error is fixed for good." Under what conditions would you expect it to return?

> [!check]- Refute & Repair  
> **Refute:** At the desk, errors fell from 8 to 2 and climbed back to 7.2. The condition that produced slips, hand typing, never left.
>
> **Repair:** Treat reminders as a temporary layer while you build a stronger one. Retraining is a sound fix when the cause really is that people *do not know how*, for example after a new procedure. Even then, ask what the next new hire will see.

#### Stop-and-signal (andon)

**Stop-and-signal**, or *andon* (from the Japanese word for a lantern), means that anyone, or a machine, who detects a problem raises a visible signal at once. Help comes to that spot. If the problem cannot be solved in time, the work stops.

In Toyota's well-known version, pulling a cord calls a team leader. The line stops only if the problem is not solved before the work reaches a set position.

```mermaid
flowchart TD
    P["Problem seen at a station"] --> S["Signal: cord, button or light"]
    S --> H["Helper arrives"]
    H --> Q{"Solved in time?"}
    Q -->|Yes| K["Line keeps moving"]
    Q -->|No| T["Line stops so bad units do not pile up"]
    K --> W["Ask why, then change the process"]
    T --> W
    W -.->|fewer problems later| P
```

The signal **contains** today's problem. The process change, chosen using the ladder, **prevents** the next one.

#### Does stopping lose output?

> [!question] Predict  
> A bottleneck station works on 1 unit per minute for a 480-minute shift. Bad units are scrapped.
>
> - **Keep running:** no stops, 40 bad units every day.
> - **Stop and fix:** for 5 days there are 6 stops of 10 minutes each, with 6 bad units a day. The stops are used to find and remove the cause. From day 6 there are no stops and no bad units.
>
> Which has more total good units after day 1? After day 20?

> [!check]- Refute & Repair  
> **Keep running** makes $480 - 40 = 440$ good units a day. **Stop and fix** makes $480 - 60 - 6 = 414$ on days 1 to 5, then 480.
>
| Total good units after | Keep running | Stop and fix |
| --- | --- | --- |
| Day 1 | 440 | 414 |
| Day 5 | 2,200 | 2,070 |
| Day 8 | 3,520 | 3,510 |
| Day 9 | 3,960 | 3,990 |
| Day 20 | 8,800 | 9,270 |
>
> **Refute:** Stopping costs output at first, then pulls ahead on day 9.
>
> **Repair:** A stop is an investment when it leads to removing the cause. A station kept busy making scrap has high utilization and lower good output.

#### Boundary conditions

- **Stops that teach nothing do cost output.** If the team restarts without removing the cause, this station stays at 414 a day, below 440. Stopping may still be justified when an escaped defect is dangerous or very costly.
- **Location matters.** At a non-bottleneck with spare capacity, a short stop may cost the system nothing, provided the bottleneck does not run out of work.
- **Piles delay the news.** If 90 units wait ahead of an inspector who checks 1 a minute, a new bad unit is found about $90 \div 1 = 90$ minutes later. More may be made meanwhile, so a bigger buffer can *add* risk.
- **Coverage matters too.** The ladder compares *how* fixes work. A forcing function that checks only a small share of errors can let through more than a good detector that covers most of them. Ask both "Which rung?" and "Which errors does it reach?"
- **Forced blocks need a controlled exception.** A real address may fail a postcode check. A supervisor's approval can handle it without giving everyone a "skip" button.

---

### Contrasting Cases

Use one test: **what happens if the person forgets, is rushed or is brand new?**

| Case | What happens | Classification |
| --- | --- | --- |
| Microwave oven with the door open | It will not heat | **Force** |
| Cash machine that returns the card before giving cash | The person must take the card to get to the cash | **Force**, through the order of steps |
| Car with a capless fuel filler | There is no cap to leave behind | **Eliminate** the cap step |
| Seat-belt chime | It sounds, but the car can still be driven | **Detect** |
| **Non-example:** "Remember your card" sticker | The card can still be left behind | **Remind**, not mistake-proofing |

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why the effect of retraining can fade while the effect of scan to print does not fade in the same way.

> [!check]- Answer & Why  
> Retraining relies on memory and attention while the error-prone step stays in place. Scan to print removes that step, so nothing has to be remembered to avoid a typing slip. The scanner still needs to work and be used.

> [!question] 2. Discrimination  
> Boxes are sometimes shipped with a part missing. Name the rung for each:
>
> - **(a)** A required tick box saying "I counted the parts"
> - **(b)** A scale that flashes red while the belt keeps moving
> - **(c)** A gate that will not release a box of the wrong weight
> - **(d)** A redesign that joins the loose parts into one moulded piece

> [!check]- Answer & Why
>
> - **(a) Remind.** It forces the tick, not the counting. A person can tick without counting.
> - **(b) Detect.** It flags the error but allows the box to continue.
> - **(c) Force.** The wrong-weight box cannot proceed.
> - **(d) Eliminate.** There are no loose parts to leave out.

> [!question] 3. Novel transfer  
> A software developer has three times deleted records from the live customer database while meaning to work on the practice copy. The team has already held training and added a red warning banner. One on-call engineer must sometimes delete live records. What is the strongest feasible fix?

> [!check]- Answer & Why  
> Make the live database **refuse delete commands from everyday developer accounts**. Give the on-call engineer a separate, controlled account for real deletions. This is a forcing function for everyday work.
>
> Removing all ability to delete would rank higher for this error, but it blocks legitimate work. An "Are you sure?" box is weaker because people can click through it.

> [!question] 4. Spiral link: protect the bottleneck  
> Station A feeds station B, the bottleneck, which handles 30 units an hour for 8 hours. A produces 5 bad units in every 100 and has spare capacity. Bad units are now found only after B and scrapped. How many good units can a reliable check before B recover per shift? What would be stronger still? Also connect this to *One Wrong Label, Five Price Tags*.

> [!check]- Answer & Why  
> B handles $30 \times 8 = 240$ units, and $240 \times 0.05 = 12$ are bad. A check before B lets those 12 slots go to good units, raising good output from 228 to **240**, assuming A can replace the rejects and B stays supplied.
>
> Stronger still is removing the cause at A, which also stops A's scrap. The link to the label case is that a defect generally costs more the farther it travels, so act at or near its source.

---

### Retention Anchors

**Lean primitives**

- **Fix-strength ladder:** remind < detect < force < eliminate.
- **Mistake-proofing:** design the work so an error is caught at once, blocked or impossible.
- **Stop-and-signal:** show the problem, bring help, stop if needed, then remove the cause.

**Causal edges**

- Fix relies on memory → attention drifts or staff change → errors can return.
- Forcing function → wrong action cannot continue → fewer escapes.
- Step eliminated → that chance of error disappears.
- Signal → help → cause removed → fewer later stops and defects.
- Bigger pile before a check → longer detection delay → more bad units possible.

**Refuted misconceptions**

- "Retraining or a sign fixes it for good." The condition behind the slip may still be there.
- "Stopping always lowers long-run output." It can raise it when stops lead to removing the cause.
- "Busy means productive." A busy station can be making scrap.
