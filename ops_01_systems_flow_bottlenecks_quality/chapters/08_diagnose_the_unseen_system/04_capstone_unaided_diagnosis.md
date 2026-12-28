## Capstone: Unaided Diagnosis

### Advance Organizer

**Goal.** You will take raw notes, counts and graphs from an operation you have never seen and write up what limits it, what feeds the problem, and what to do first.

**What you bring.** The last unit, *Mixed Cases*, showed that one symptom, such as a growing pile, can come from different structures, so you test rival explanations before choosing a fix.

**When to use this procedure.** Use it when something keeps going wrong (long waits, late projects, swelling stock, repeat defects) and the cause is not obvious. All cases here use invented practice numbers.

<!-- tapestry-visual:start id=ch08.it04.v1 -->
> [!info]- Visual Pending (`ch08.it04.v1` — failed)
> *Walk-in clinic, late morning. Where does work pile up, and where does capacity sit idle?*
> Run `loom weave visuals ops_01_systems_flow_bottlenecks_quality` to retry rendering. (Visual render timed out after 240.0s)
<!-- tapestry-visual:end id=ch08.it04.v1 -->

> [!question] Entry Prediction  
> Look at the packed waiting area, the empty exam rooms, the chart stack and the patient redoing a form. The manager offers three fixes:
>
> - (A) Hire another clinician.
> - (B) Add ten waiting chairs.
> - (C) Tell the nurse to work faster.
>
> Predict what each one does to the number of patients finished per hour.

> [!check]- Answer & Why  
> **None is likely to help much.**
>
> - (A) The exam rooms are already empty. More capacity *after* the pile just creates more idle time.
> - (B) Chairs hold more waiting people but finish none of them. If waiting people interrupt the nurse, a bigger crowd could even slow things down.
> - (C) "Work faster" leaves the bad forms and the interruptions in place.
>
> The naive move is to fix what looks most upsetting (the crowd) or most expensive (the doctors). The useful move is to find which step holds everything else back, and why.

---

### Conceptual Why + Worked Example

#### Patterns you have already watched

| What happens on the ground | What it teaches | Name you know it by |
| --- | --- | --- |
| A website slows, people click again, and it slows even more | A queue can create its own extra work | Retry amplification, congestion collapse |
| A small rise in shop sales becomes a huge swing in orders upstream | Slow feedback causes overshoot | Bullwhip effect |
| A wrong measurement takes minutes to fix on paper and half a day after installation | The later you find it, the more it costs | Cost escalation |
| Patients pile up at one desk while rooms downstream sit empty | One step sets the pace of the whole | Theory of Constraints |

The other tools fit on the same ground:

- **Little's Law** ties the pile to the wait: work-in-progress = throughput × flow time.
- **Lean** asks which activity the customer actually values. Redoing a form is not one.
- **FMEA** (failure mode and effects analysis) lists how a step can fail, what follows, and why, so you can rank which failures to prevent.

#### Two new ideas

**1. A coupled constraint-and-loop problem** is one where the constraint and a feedback loop make each other worse. To test for it, ask whether the pile at the constraint does any of these:

- takes away the constraint's time,
- sends it extra work, or
- stretches a delay that someone's decision depends on.

If yes, adding up step capacities once is not enough, because the numbers change as the pile changes.

**2. A defensible diagnosis brief** is a short write-up that a skeptic could check. Each line has a job:

| Line | What you write | Why it is there |
| --- | --- | --- |
| 1. Symptom | What, where, how much, since when | Stops the problem drifting |
| 2. Constraint | The limiting step and its evidence | Tells you where effort counts |
| 3. Loop and delay | What feeds back, and how late | Explains why it grows or swings |
| 4. Variance driver | The main source of unevenness | Explains why queues form or spike |
| 5. Rivals | Other explanations and what rules them out | Guards against your first guess |
| 6. Fix | The highest-leverage change and its side effects | Turns diagnosis into action |
| 7. Prediction | A number, a date, and the likely next constraint | Makes the claim testable |
| 8. Falsification check | The result that would prove you wrong | Decided *before* you look |

#### Worked example: the walk-in clinic

**Raw notes.** Each patient signs in and fills out a form at the front desk (about 3 minutes of clerk time). One nurse does *intake*, meaning checking the form and preparing the chart. Two clinicians then see patients, about 10 minutes each.

A complete form takes the nurse 4 minutes. A form with gaps takes 10 minutes, including the redo. Each "how long?" question costs her about 1.5 minutes.

| Hour | Arrivals | Forms with gaps | Intakes finished | Waiting for nurse at hour's end | "How long?" questions |
| --- | --- | --- | --- | --- | --- |
| 8–9 | 10 | 3 | 9 | 1 | 2 |
| 9–10 | 10 | 3 | 9 | 2 | 5 |
| 10–11 | 10 | 3 | 8 | 4 | 8 |
| 11–12 | 10 | 3 | 7 | 7 | 12 |

**Step 1: Frame the symptom.** The line for the nurse grows from 1 to 7 over one morning.  
*Why:* "The clinic is slow" cannot be tested. "This line grows by this much" can.

**Step 2: Compare capacities.** Average intake time is

$$
0.7 \times 4 + 0.3 \times 10 = 5.8 \text{ minutes}
$$

Even with no questions, the nurse can do $60 / 5.8 \approx 10.3$ per hour. The clinicians can do $2 \times 6 = 12$, and the front desk 20.  
*Why:* Capacity comes from time per item. Looking busy tells you nothing about it.

**Step 3: Name the constraint and test rivals.** As in *Hunting the Constraint in Messy Evidence*, look for a pile in front and idle time behind.

| Rival explanation | It would predict | Observed | Verdict |
| --- | --- | --- | --- |
| Clinicians are too few | Full rooms, pile outside them | Empty rooms | Ruled out |
| A rush of patients | Arrivals climbing | Flat at 10 | Ruled out |
| Nurse intake limits flow | Pile at her desk, idle rooms | Both | Kept |

Notice the trap in local utilization. Keeping both clinicians "fully booked" by accepting more walk-ins would lengthen the nurse's line without finishing one extra patient.

#### The clue that does not fit

**Step 4: Do not explain it away.** A tempting first diagnosis is "bad forms overload the nurse." But gaps are steady at 3 per hour, while finished intakes *fall* from 9 to 7. Forms explain why she has little spare capacity. They do not explain why things get worse.

It is easy to say "she was probably tired." Instead, check the last column. Questions rise with the line:

$$
\text{intakes per hour} \approx \frac{60 - 1.5 \times \text{questions}}{5.8}
$$

With 12 questions, that is $42 / 5.8 \approx 7.2$, which matches the 7 observed.

```mermaid
flowchart LR
    A["Walk-ins<br/>10 per hour"] --> D["Front desk<br/>20 per hour"]
    D --> Q["Line for nurse"]
    Q --> N["Nurse intake<br/>CONSTRAINT"]
    N --> E["Exam rooms<br/>12 per hour, often idle"]
    Q -->|"more people ask how long"| I["Interruptions"]
    I -->|"less time for intake"| N
    F["Confusing form"] -->|"30 percent need a redo"| N
```

This is a **reinforcing loop**: longer line, more questions, less intake time, longer line.

**Step 5: Find the delay and the variance driver.** A note says a patient at 11:30 was sent back to fix a form she filled in at 10:40. That is a **50-minute detection delay**, and it grows as the line grows.

The variance driver is incomplete forms, which make intake swing between 4 and 10 minutes.

Do not stop at "patients are careless" (recall *Past "Someone Made a Mistake"*). Of the 12 bad forms, 10 lacked the insurance number. Ask why, along more than one branch:

- The number's box is on the back of the page.
- The clerk does not check the form at sign-in.
- Nobody tells the form's owner what gets rejected.

The last two are **latent conditions**: weaknesses built into the system that wait for someone to trip on them.

#### Choosing the fix

**Step 6: Compare fixes with numbers.** Two candidates:

- **Form fix:** move the box to the front and have the clerk check it at sign-in. Assume gaps fall to 5%, so average intake is 4.3 minutes.
- **Wait board:** post expected waits and send questions to the clerk. Assume the nurse gets only 2 per hour.

| Situation | Nurse minutes free per hour | Minutes per intake | Intakes per hour (10 arrive) |
| --- | --- | --- | --- |
| Now, late morning | 42 | 5.8 | 7.2 |
| Wait board only | 57 | 5.8 | 9.8 |
| Form fix only, 8 questions | 48 | 4.3 | 11.2 |
| Both | 57 | 4.3 | 13.3 |

The **form fix has the most leverage**. It removes work at its source and protects the constraint's time. The wait board is cheap and can start today, but alone it leaves no spare capacity.

*Side effect to check:* an extra clerk minute per patient makes sign-in 4 minutes, or 15 per hour. That is still enough.

**Step 7: Predict, and say what would prove you wrong.**

- **Wait board first:** 9 to 10 intakes every hour, with no late-morning slide. *If questions drop to 2 and intakes still slide, the loop explanation is wrong.*
- **Then the form:** gaps near 5%, and the nurse's line mostly at 0 to 2. *If gaps stay near 30%, the box position was not the cause.*
- **Next constraint:** with both fixes, the nurse can do 13.3 and the clinicians 12. **The constraint moves to the clinicians.**

Introducing the changes one at a time lets you tell which one did what.

---

### Faded Example

A shop sells a popular water bottle. Customer sales rose once, from 100 to 140 per week, and then stayed there.

**Raw notes**

- The buyer's weekly rule: order = last week's sales + (150 − bottles on the shelf).
- The supplier packs at most 150 per week, oldest orders first.
- Normally an order is packed the next week and arrives 2 weeks after packing, 3 weeks in all.
- At the end of week 6, 300 packed bottles are on the road.

| Week | Sales | Shelf at week's end | Buyer ordered | Supplier packed | Not yet packed |
| --- | --- | --- | --- | --- | --- |
| 0 | 100 | 150 | 100 | 100 | 0 |
| 1 | 140 | 110 | 180 | 100 | 0 |
| 2 | 140 | 70 | 220 | 150 | 30 |
| 3 | 140 | 30 | 260 | 150 | 100 |
| 4 | 140 | 40 | 250 | 150 | 210 |
| 6 | 140 | 60 | 230 | 150 | 400 |
| 10 | 140 | 100 | 190 | 150 | 660 |
| 15 | 140 | 150 | 140 | 150 | 760 |

**Filled in for you**

- **Symptom:** the shelf stays low for weeks while orders far exceed sales.
- **Constraint:** supplier packing. It ships a flat 150 while unpacked orders pile up.
- **Little's Law check:** near week 15 the pile is roughly steady, so the wait to be packed is about $760 / 150 \approx 5$ weeks. This is the item-time tally from *Counting Item-Minutes Two Ways*, now in bottle-weeks.

> [!question] Your turn: complete the brief
>
> 1. **Loop and delay:** What does the buyer's rule ignore, and what happens to the delay as orders pile up?
> 2. **Variance driver:** Is it the change in customer sales or something else?
> 3. **Fix:** Using shelf + everything on order, with a target of $150 + 3 \times 140 = 570$, what should the buyer order at the end of week 6?
> 4. **Prediction and falsification:** What should the shelf do next, and what would show you are wrong?

> [!check]- Answer & Why
>
> 1. **The rule ignores stock on order.** Each week it reorders bottles already on the way. Those orders lengthen the unpacked pile, which stretches the delay from 3 weeks to about 7 (5 waiting plus 2 on the road). This is a coupled problem: the ordering loop loads the constraint, and the constraint slows the loop's feedback.
> 2. **The ordering rule amplifies the change.** Sales moved once, by 40. Orders swung up by as much as 160. The sales step was the trigger.
> 3. **Order zero.** The inventory position (shelf + on order) is $60 + 400 + 300 = 760$, already above 570. The old rule ordered 230.
> 4. **Prediction:** with the new rule applied from week 6, orders pause and then settle near 140. The unpacked pile clears around week 13, and the shelf climbs about 10 per week, leveling near 150 around week 15. Under the old rule it would keep climbing to about 280. **Falsification:** if the supplier packs well under 150 while orders are still waiting, the assumed capacity is wrong and something else is going on at the supplier.
>
> Raising the shelf target to "be safe" during the shortage would add orders to an overloaded supplier. A bigger buffer here adds risk.

---

### Boundary Conditions & Failure Modes

| Situation | How the procedure can fail | What to do |
| --- | --- | --- |
| Pile still growing fast | Little's Law applied to averages from unfinished items misleads | Track arrivals, finishes and the pile over time |
| Demand is below every step's capacity | You hunt for an internal bottleneck that is not there | Consider a demand constraint |
| A rule keeps people or machines idle | You buy capacity you already have | Look for a policy constraint |
| One odd day | You react to ordinary variation (tampering) | Use a run chart over more days |
| Evidence contradicts your diagnosis | You invent an excuse for it | Write it down, then revise or name a test that settles it |
| Fix succeeds | You keep managing the old constraint | Measure again and find the new one |
| Safety is involved | Speed gains remove a needed check | Keep safety checks and urgent-case screening, and move them earlier if possible |

Three shortcuts deserve a firm "no":

- **"Keep everyone busy."** Extra output from a non-constraint becomes more pile.
- **"Add a buffer to reduce risk."** Stock, chairs and padding can cost money, hide problems, slow feedback or feed a loop.
- **"Root cause: human error."** Ask what made the error easy and why it was caught late.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Exit Problem: the cabinet shop  
> A shop builds custom kitchens. Weekly capacities are: design 32, saw 24, assembly 30, installation 28.
>
> **Notes**
>
> - Designs are released to the saw the week they are ordered.
> - A second measurement check catches most mistakes. Checked jobs go wrong about 1 time in 10, unchecked jobs about 1 time in 2.
> - Mistakes surface at installation 3 weeks after release. Each remake uses one saw slot.
> - Week 2 included a trade show. Since week 3, designers have skipped checks to rush late jobs out.
>
| Week | New orders | Remakes found | Saw jobs done | Waiting at saw | Designs checked |
| --- | --- | --- | --- | --- | --- |
| 1 | 20 | 2 | 22 | 0 | 100% |
| 2 | 30 | 2 | 24 | 8 | 100% |
| 3 | 20 | 2 | 24 | 6 | 60% |
| 4 | 20 | 2 | 24 | 4 | 50% |
| 5 | 20 | 3 | 24 | 3 | 50% |
| 6 | 20 | 5 | 24 | 4 | 40% |
| 7 | 20 | 6 | 24 | 6 | 40% |
| 8 | 20 | 6 | 24 | 8 | 40% |
>
> The owner says, "The trade show is over. It will clear, or we buy a second saw."
>
> **Write all eight lines of the brief.** Include what happens in weeks 9 to 12 if full checking resumes at the start of week 9.

> [!check]- Answer & Why
>
> 1. **Symptom:** the saw's line fell from 8 to 3, then climbed back to 8, although orders are at normal levels.
> 2. **Constraint:** the saw, at 24 per week. It now faces 20 new jobs plus 6 remakes.
> 3. **Loop and delay:** late jobs → rushing → skipped checks → remakes → more saw load → later jobs. The delay is 3 weeks.
> 4. **Variance driver:** skipped checks, which raise remakes. The trade show was a one-time (special-cause) trigger.
> 5. **Rivals:** "The surge is still clearing" fits weeks 2 to 5 but not weeks 6 to 8. "Installers are being picky" does not explain why remakes follow the checking rate 3 weeks later.
> 6. **Fix:** require a recorded second measurement before the saw will accept any job, and stop releasing unchecked rush work. Design has spare capacity for this, though you should confirm the time it takes. Temporary saw overtime can help drain the line. A second saw would absorb remakes while leaving their cause running.
> 7. **Prediction:**
>
| Week | Remakes | Waiting at saw |
| --- | --- | --- |
| 9 | 7 | 11 |
| 10 | 7 | 14 |
| 11 | 7 | 17 |
| 12 | 2 | 15 |
>
> Things get **worse for three weeks** because unchecked jobs are already on their way to installation. Then the line drains by 2 per week without overtime. The saw remains the constraint while the line drains. Afterward its load is 22 of 24, so watch it.
>
> 8. **Falsification:** if week 12 still shows 5 or more remakes with every design checked, skipped checks are not the main driver. Examine measuring tools, templates and order details.
>
> Abandoning the fix in week 10 because "it isn't working" would mistake the delay for failure.

> [!question] Transfer: the museum exhibit  
> An exhibit opens in 6 weeks. A curator has 2 hours a day to approve wall labels, at 15 minutes each. Designers submit 7 per day. The curator also gets about 20 "Is mine done?" messages a day, at 3 minutes each. In 4 days the approval line grew from 0 to 12.
>
> The project is 40% through its critical chain and has used 70% of its shared buffer.
>
> The lead proposes adding 2 days of padding to every task and having designers start the next gallery while they wait.
>
> Diagnose it. Which earlier case has the same structure? What do you do, what do you predict, and what would change your mind?

> [!check]- Answer & Why  
> **Structure:** the clinic. The line at the constraint produces interruptions that shrink the constraint's capacity. Reviews now run at $(120 - 60) / 15 = 4$ per day against 7 submitted.
>
> **Reject the proposals.** Padding each task hides delay without adding a single review. Starting more work adds to the line and probably to the messages. Using 70% of the buffer at 40% progress calls for action now.
>
> **Fix:** a shared status board and a protected review block cut messages. With 2 messages a day, capacity is $(120 - 6) / 15 = 7.6$, barely above 7, so the 12 waiting labels would take about 20 working days to clear. Also make each submission complete the first time. *If* that cuts reviews to 12 minutes, capacity is 9.5 per day and the line clears in about 5 working days. Extra curator time is another option.
>
> **Prediction:** the line shrinks by about 2.5 per day. Once approvals flow, check whether printing or installation becomes the constraint.
>
> **Change your mind if:** messages fall to 2 but completed reviews stay near 4 per day. Something else is then consuming the curator's time, such as other duties or slow back-and-forth on each label.

---

### Retention Anchors

**Decision triggers**

- A pile in front and idle time behind → suspect that step is the constraint.
- The pile makes the constraint slower or busier → look for a coupled loop.
- Orders or output swing far more than demand → look for delay and ignored stock on order.
- Demand returned to normal but the problem did not → look for a loop keeping it alive.

**Invariants**

- Time lost at the constraint is lost to the whole system.
- A fix upstream of a delay cannot recall work already on its way.
- Every diagnosis needs a result that could prove it wrong.
- Every successful fix calls for a fresh look at where the constraint is now.

**Common traps**

- Fixing the loudest symptom.
- Explaining away the one clue that does not fit.
- Treating a bigger buffer as automatically safer.
- Stopping at "someone made a mistake."

**One line to carry with you:** *Find the limit, trace what feeds back into it, predict a number, and decide in advance what would prove you wrong.*
