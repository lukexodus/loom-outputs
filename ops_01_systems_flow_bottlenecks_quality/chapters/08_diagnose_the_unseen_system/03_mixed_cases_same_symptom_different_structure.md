## Mixed Cases: Same Symptom, Different Structure

### Advance Organizer

**Where you are:** Chapter 8, *Diagnose the Unseen System*, unit 43 of 44. So far each problem usually came with a chapter title that hinted at the method. Here the hints are gone.

**What you bring:**

- **Choosing the Highest-Leverage Fix (ch08.it02):** prefer the change that alters what drives the problem, then check its side effects and measure the result.
- **Fail It on Paper First (ch07.it06):** list how a step could fail, what that would cause, and how you would notice, before it happens.

**The problem this unit solves:** "work is piling up," "we are late," "the stockroom is overflowing," and "the same defect is back" are **symptoms**. A symptom is what you see. A **structure** is the arrangement that produces it: what flows, what limits the flow, what information arrives late, and what makes things swing.

You will learn two skills:

- **Cross-domain structural matching:** spotting the same structure in settings that look unrelated.
- **Look-alike symptom discrimination:** telling apart different structures that produce similar symptoms.

All numbers below are invented for practice.

> [!question] Entry Prediction  
> Which **two** cases most likely need the same kind of fix?
>
> - **A. Clinic lab:** samples arrive at 50 per hour. The analyzer handles 45 per hour. The pile grows all day.
> - **B. Clinic pharmacy:** prescriptions average 40 per hour. The counter can fill 50 per hour, but they arrive in bursts after doctors' rounds. The pile jumps, then drains.
> - **C. Print shop:** 22 jobs arrive per day. The cutting machine handles 20 per day. The pile grows week after week.
>
> Commit to an answer and a one-sentence reason.

> [!check]- Answer & Why  
> **A and C.** In both, work arrives faster than one step can finish it (the load-to-capacity ratio is above 1), so the pile cannot drain without less arriving work or more capacity.
>
> B shares a building with A but not a structure. Its average load is $40/50 = 80\%$ of capacity, so it can recover. Its problem is **arrival variability** (uneven arrivals). Smoothing the bursts or adding temporary help after rounds could work there.

### Concrete-to-Abstract Model

#### Scene 1: The queue that stops recovering

A help desk can close 20 tickets per hour. A bad morning leaves 30 extra tickets waiting. How long until they are gone?

| Arrivals per hour | Load compared with capacity | Spare capacity | Time to clear 30 extra |
| --- | --- | --- | --- |
| 16 | 80% | 4 per hour | $30/4 = 7.5$ hours |
| 19 | 95% | 1 per hour | $30/1 = 30$ hours |
| 21 | 105% | none | never; it grows 1 per hour |

This revisits *Why Nearly-Full Systems Stop Recovering* (ch01.it02). The desk at 95% looks efficient, but it has almost nothing left over for catching up.

#### Scene 2: The small ripple that becomes a wave

A shop sells 100 cases a week, then demand steps up to 110 and stays there. An order placed at the end of week 1 arrives at the start of week 4. The manager wants 100 cases on the shelf at each week's end and orders:

> this week's sales + the gap between 100 and the shelf count

The manager **ignores cases already ordered but not yet delivered**.

| Week | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Shelf at week's end | 90 | 80 | 70 | 80 | 100 | 130 | 150 | 150 | 120 | 70 |
| Order placed | 120 | 130 | 140 | 130 | 110 | 80 | 60 | 60 | 90 | 140 |

Demand changed once, by 10. Orders swung from 60 to 140, and by week 12 the shelf is empty.

Now count the cases on the way too. The target becomes 100 on the shelf plus two earlier orders in transit at 110 each, or 320 in total. The week 1 order is 140, every later order is 110, and the shelf returns to 100 in week 4 without swinging.

This is *How a Ripple Becomes a Wave* (ch04.it02). Would a bigger shelf target have fixed the first rule? No. A target of 200 lifts the whole shelf line, but the swing stays the same size. You pay to store more and still have the swing.

#### Scene 3: The defect that gets expensive by travelling

A furniture maker drills 1,000 panels a month, and 40 have a misplaced hole.

| Where the bad hole is found | Cost each | Cost for 40 |
| --- | --- | --- |
| At the drill | $2 | $80 |
| At assembly | $20 | $800 |
| At the customer's home | $200 | $8,000 |

The number of errors is the same in all three rows. The **distance travelled before detection** changes the bill.

#### Now name the lenses

A **lens** is a method that makes one kind of structure visible.

| Lens | What it asks | Reach for it when |
| --- | --- | --- |
| Stock and flow | What goes in, what comes out, what accumulates? | Anything piles up or runs out |
| Theory of Constraints | Which one limit sets the output of the whole system? | Work waits before a step or rule |
| Little's Law: WIP = throughput × flow time | How long does work stay inside, given how much is in progress? | Averages are roughly steady |
| Delay and feedback loops | What action is taken before the last action's effect is visible? | Levels overshoot or swing |
| Dependency network | Which tasks must all finish before the next starts? | A project is late |
| Lean | Which effort or stock adds nothing the customer values? | Waiting, rework, overproduction |
| Run chart | Is this ordinary wobble or a real change? | Results vary over time |
| FMEA (failure mode and effects analysis) | How can this fail, how badly, how often, and would we notice? | A failure must be prevented |

#### The invariant: match the structure, not the setting

An **invariant** is something that stays true when the surface details change. Here it is a routine.

```mermaid
flowchart TD
    A["1. What piles up, runs out, or recurs?"] --> B["2. What shape does it make over time?"]
    B --> C["3. Write at least two rival explanations"]
    C --> D["4. Request evidence that separates them"]
    D --> E["5. Name the constraint, delay, and variance driver"]
    E --> F["6. Choose fix, side effect check, and measure"]
    F --> G{"Did the measure improve?"}
    G -- "No" --> C
    G -- "Yes" --> H["Look for the next limit"]
```

The **variance driver** is whatever makes timings or results swing. In step 5, "none found" is an acceptable entry. Do not invent a delay to fill a blank.

#### Telling look-alikes apart

| Symptom | Rival structures | Evidence that separates them |
| --- | --- | --- |
| Growing queue | Steady overload, or bursts near full capacity | Backlog over time: steady climb, or spikes that partly drain |
| Stock spike | Demand fell, orders ignore the pipeline, or orders come in big batches | Customer sales beside orders and stock, week by week |
| Late project | Paths merging, or one person switching among tasks | Where work waits, and how many open tasks each person has |
| Recurring defect | Ordinary variation, or a specific change | Run chart, plus what changed when the pattern shifted |

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the panel shop

**Report:** "Orders are late. Cut panels are everywhere. The drill operator needs to hurry up."

```mermaid
flowchart LR
    A["Saw: 30 per day"] --> B[("Panel pile")]
    B --> C["Drill: 18 per day"]
    C --> D["Assembly: 25 per day, finds scratches"]
    D --> E["Customers need 22 good per day"]
```

Scratches happen around the saw. Of every 18 drilled panels, 2 are rejected at assembly.

**Step 1: What piles up?** Cut panels, before the drill. The pile grows by $30 - 18 = 12$ per day.  
*Why this step:* the location of a growing pile points to the limit just after it.

**Step 2: Find the constraint.** The drill is the **bottleneck** (the step that limits the whole flow). It runs 9 hours of a 10-hour shift at 2 panels per hour. Only $18 - 2 = 16$ good panels come out each day.  
*Why:* 22 are needed, so the gap is 6 per day.

**Step 3: Find the delay and variance driver.** Scratches are found two steps after they happen, so the saw area learns late. Daily scratch counts wobble with no jump or trend, and they trace to how panels are stacked.  
*Why:* a steady wobble points to the usual process, not one bad day.

**Step 4: Fix in order.**

1. **Inspect before the drill.** Scratched panels no longer use drill time: 18 good per day.
2. **Exploit the constraint** (get more from what you have). Cover lunch so the drill runs all 10 hours: 20 per day.
3. **Pace the saw to the drill.** Stop cutting until the pile shrinks to a small protective buffer.
4. **Elevate the constraint** (add capacity). Two overtime hours give 24 per day, above demand, leaving room to recover.
5. **Prevent scratches** with a separating rack. This is mistake-proofing: the design makes the error hard to commit.

**Step 5: Check.** Track good panels per day, pile size, and overtime cost. Once flow is steady, with 44 panels in progress and 22 finished per day, Little's Law gives $44/22 = 2$ days inside the shop.

#### Two beliefs this case breaks

**"Keeping every machine busy maximizes output."** The saw at 100% makes 30 panels a day, but the shop still finishes only 16 good ones. The extra cutting is **overproduction**: more storage, more handling, longer waits. A non-constraint should sometimes be idle.

**"One case, one mechanism."** This shop has a bottleneck *and* a late quality check. Buying a second drill without moving the check would still spend drill time on bad panels.

#### Faded practice 1: the late exhibit

A museum can install an exhibit only when **three** things are ready: display cases, wall text, and lighting. The target is day 10.

- Cases and wall text each have a 50% chance of being ready by day 10, independently of each other.
- Lighting needs 5 days of one technician's work. She also has two other 5-day jobs and rotates among the three daily.

**Done for you:** the thing waiting is the installation, at the point where three paths join.

> [!question] Complete the diagnosis
>
> 1. When does this lighting job finish with daily rotation, ignoring time lost switching? When would it finish if done first without interruption?
> 2. With lighting fixed, what is the chance that both other items are ready by day 10?
> 3. Name the constraint, delay, variance driver, and fix.

> [!check]- Answer & Why
>
> 1. Rotating gives her work days 1, 4, 7, 10, and 13 to the first job in the cycle, so it finishes between **day 13 and day 15**, depending on its turn. Done first, it finishes on **day 5**. The other jobs would then finish on days 10 and 15, so no job finishes later than it might have before.
> 2. $0.5 \times 0.5 = 0.25$. Fixing multitasking still leaves a 75% chance of missing day 10.
> 3. **Constraint:** the technician for lighting; installation is also exposed to a merge-point delay (it waits for the slowest path). **Delay:** trouble may stay hidden until installation day unless progress is reported earlier. **Variance driver:** uncertain task durations, worsened for lighting by rotation. **Fix:** stop starting and start finishing; put a **pooled buffer** (shared spare time) before the opening, place installation early enough to leave it, and watch how fast it is used.
>
> Adding secret padding to every task is weaker, because early finishes are often not passed on. This is *Good Estimates, Late Finish* (ch06.it02). The shop fix of inspecting before a drill has nothing to act on here.

#### Faded practice 2: "picker error"

A warehouse has shipped the wrong shirt size again. The report says: "Cause: human error. Action: retrain the picker."

Evidence: errors come from four pickers on both shifts. Medium and large shirts sit in neighbouring, identical bins. No one checks the size at packing. Weekly errors have bounced between 2 and 6 for months.

> [!question] Repair the report  
> Give two "why" branches: why the wrong shirt was picked, and why it reached the customer. Then choose fixes, and say which FMEA rating each one improves.

> [!check]- Answer & Why
>
> 
>
```mermaid
flowchart TD
    A["Customer receives wrong size"] --> B["Wrong shirt picked"]
    A --> C["Error not caught"]
    B --> D["Neighbouring bins look identical"]
    D --> E["Layout rule ignores mix-up risk"]
    C --> F["No size check at packing"]
    F --> G["Process relies on memory and sight"]
```
>
> The layout-rule and reliance-on-memory links are **hypotheses** to confirm with the people who set up the process.
>
> - **Separate and clearly mark the bins:** lowers **occurrence** (how often it happens).
> - **Scan the item against the order, and block packing on a mismatch:** improves **detection** (the chance of catching it). On the usual FMEA scale, better detection gets a *lower* number.
> - **Severity** (how bad it is for the customer) stays the same if a wrong shirt still arrives.
>
> **Human error is where the questions start, not where they end.** Several people making the same slip points to conditions they share. The run of 2 to 6 looks like common-cause variation (*Normal Wobble or Real Change?*, ch07.it03), so reacting to each error by blaming its picker would not change the system. Measure wrong-size shipments per 1,000 orders, and watch packing time for side effects.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says, "A hospital problem needs a hospital method, and adding safety stock always lowers risk." Explain what is wrong with both claims, using evidence from this unit.

> [!check]- Answer & Why  
> **Setting does not choose the method.** The clinic lab and print shop share a steady-overload structure, while the clinic lab and clinic pharmacy do not. The arrangement of flows and limits chooses the lens.
>
> **More stock does not always lower risk.** It can cover ordinary uncertainty, but it also costs money to carry, can become obsolete, can hide problems, and can slow feedback. In Scene 2, a higher shelf target left the swing intact. Counting stock on the way changed the structure that produced it.

> [!question] 2. An unseen operations case  
> A solar installer sells 5 jobs a week. Designers can prepare 6 packages a week. One engineer can review 4 a week, spending one of her five workdays on customer calls. One review in four fails because roof photos are missing. Crews can install 7 a week. There are 48 packages awaiting review.
>
> The manager proposes keeping designers fully busy and buying more solar panels as a buffer. Give your diagnosis and fix, including how you would check it.

> [!check]- Answer & Why
>
> - **Constraint:** engineer review. Only $4 \times 3/4 = 3$ packages pass each week, against 5 sold. At 3 approvals a week, 48 packages represent about 16 weeks of work.
> - **Delay:** missing photos are discovered only when the package reaches review.
> - **Variance driver:** incomplete packages cause returns. A run chart of the return share would show whether something has changed.
> - **Fix:** require a photo check before review, giving 4 approvals. Move customer calls away from the engineer, giving 5 days of review and 5 approvals. Because 5 only matches sales, add some review capacity to drain the backlog. Release design work at the review pace.
> - **Side effects and measures:** track approvals per week, packages waiting, return share, and whether customer calls are still answered.
>
> Busier designers enlarge the queue. More panels sit after the limit and cannot create approvals. This matches the panel shop: a bad input consumes the bottleneck's time.

> [!question] 3. A look-alike  
> A distributor's heater stock shoots up every 13 weeks, then falls steadily. Customers buy 100 a week all year. The distributor orders 1,300 once a quarter. Is this the same structure as Scene 2? What would you change?

> [!check]- Answer & Why  
> **No.** The repeating jump and steady fall with flat demand point to **order batching**. Scene 2 was a swing caused by reacting to a shelf gap while ignoring deliveries already coming.
>
> Order smaller amounts more often. Weekly lots of 100 instead of 1,300 would cut the average stock created by the lot itself from about 650 to about 50, not counting safety stock. Check delivery and ordering costs, which may rise, along with stock levels and shortages. Adding warehouse space would hold the spike without reducing it.

### Retention Anchors

**Core primitives**

- **Symptom:** what you see. **Structure:** what produces it.
- **Four things to name:** constraint, delay, variance driver, highest-leverage fix.
- **Matching test:** could you swap the industry labels and keep the same diagram and fix logic?

**Causal edges**

- Arrivals above capacity → backlog grows.
- Load near capacity → little spare capacity → slow recovery.
- Acting on a gap while ignoring what is already on the way → over-ordering → swings.
- Releasing faster than the bottleneck → more work in progress, not more output.
- Several required paths → the next step waits for the slowest.
- Late detection → more work built on a defect → higher cost.

**Boundary conditions**

- A matching structure is a **hypothesis** until evidence separates it from its rivals.
- A case may contain several mechanisms. Check what remains after your first fix.
- Little's Law relates long-run averages; use care while a queue is rapidly growing.
- Multiplying path chances assumes the paths are independent.
- A buffer helps only if it is the right form, in the right place, and worth its cost.
- A "why" chain that ends at a person has not yet asked what made the error likely or let it through.
