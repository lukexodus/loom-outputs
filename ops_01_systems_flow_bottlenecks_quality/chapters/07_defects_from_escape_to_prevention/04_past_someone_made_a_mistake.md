## Past 'Someone Made a Mistake'

### Advance Organizer

A customer orders a 2 m charging cable and receives a 1 m cable. The warehouse report says:

> **Cause:** Picker error (Sam). **Action:** Sam retrained.

The report is short, confident and probably not enough. A **picker** is the person who takes items off the shelves to fill an order.

**Goal:** given a report that blames a person, you will extend it into the conditions that made the mistake likely and let it reach the customer.

**What you already have:**

- **Normal wobble or real change:** some ups and downs are ordinary variation (common cause), and others signal that something has changed (special cause).
- **Loops:** a reinforcing loop amplifies a change, while a balancing loop pushes back against it.

**When this procedure applies:** an unwanted result has happened, a defect has **escaped** (passed the point where it should have been caught), and the explanation on offer is "somebody slipped".

> [!question] Entry Prediction  
> Sam is retrained and is now very careful. Next month brings another big sales promotion. What do you expect to happen to wrong-item shipments, and why?

> [!check]- Answer & Why  
> Expect them to rise again, possibly with a different picker's name on the report. Retraining changed one person's knowledge, and nothing in the story says Sam lacked knowledge. The shelves, the deadline and the checking steps are unchanged, so the next rush meets the same setup.

### Conceptual Why + Worked Example

#### First, what an escape costs

| Where the wrong cable is caught | What it takes to put right |
| --- | --- |
| At the shelf | 10 seconds to swap it |
| At the packing table | 3 minutes to reopen and fetch |
| By the customer | About $18 in shipping and handling, plus a new order in the queue |

These figures, like the others in this example, are illustrative. The last row matters twice: it costs money, and it adds work to the same people who were already rushed.

#### Why the mistake is a starting point

Sam's wrong pick is the **trigger**, the last action before things went wrong. Behind it are **latent system conditions**: weaknesses built into the setup that sit quietly, often for months, until a busy day or an ordinary slip exposes them. "Latent" means present but not yet showing.

To find them, use a **branching why-chain**. Ask "why?" repeatedly, and at each step also ask "what else had to be true?" The second question creates the branches.

#### Step 1: Check what kind of problem this is

A run chart (the weekly count plotted over time) shows 2 or 3 wrong items a week for months, then 12 in promotion week. That jump suggests a special cause, so ask what changed.

#### Step 2: State the event without a name

"A customer received a 1 m cable instead of a 2 m cable."

*Why:* starting with "Sam picked wrong" already points every later question at Sam.

#### Step 3: Branch

An escape needs two things: the error **happens**, and nothing **catches** it. Follow both.

```mermaid
flowchart TD
    E["Wrong cable reaches customer"] --> P["Wrong cable picked"]
    E --> C["Wrong pick not caught"]
    P --> P1["1 m and 2 m bins side by side, similar labels"]
    P --> P2["Picker hurrying through a backlog"]
    C --> S["Scan skipped"]
    C --> K["Packer did not notice"]
    S --> S1["Order can be closed without a scan"]
    S --> S2["Truck deadline, scan takes 12 seconds"]
    S --> S3["Pickers scored on orders per hour only"]
    K --> K1["Packing slip shows a code, not the length"]
```

Read downward: each lower box helps explain the box above it.

#### Step 4: See why the rush mattered

With scanning, Sam can pick 60 orders an hour (60 seconds each). From 14:00 to 16:00, orders arrive at 90 an hour, so a backlog of $30 \times 2 = 60$ builds up. From 16:00 to 17:00, another 40 arrive, and the truck leaves at 17:00.

| 16:00 to 17:00 | Pick capacity | Orders left when truck leaves |
| --- | --- | --- |
| Scanning | 60 per hour | $60 + 40 - 60 = 40$ |
| Skipping the 12-second scan | 75 per hour | $60 + 40 - 75 = 25$ |

Skipping the scan really does get 15 more orders onto the truck. You saw earlier that a system running at or above capacity has no room to recover. Here that pressure makes a shortcut look sensible to a reasonable person.

It also feeds a reinforcing loop:

```mermaid
flowchart LR
    A["Time pressure"] -->|"more"| B["Skipped scans"]
    B -->|"more"| C["Escaped errors"]
    C -->|"more"| D["Replacement orders"]
    D -->|"more"| F["Queue backlog"]
    F -->|"more"| A
```

This is also why scoring pickers on orders per hour misleads. It can raise one station's speed while lowering the number of **correct** orders the whole warehouse completes, because wrong ones come back as extra work.

#### Step 5: Look at the defenses as layers

**Layered defenses** are several separate chances to stop an error: here, the shelf layout, then the scan, then the packer's look. Each layer has gaps. James Reason's well-known "Swiss cheese" model pictures them as slices with holes.

<!-- tapestry-visual:start id=ch07.it04.v1 -->
![Three slices with holes in a row. One arrow passes through holes labeled look-alike bins, skipped check and rush to reach the customer, while other arrows are stopped by a later slice.](Attachments/ch07_it04_v1.webp)
*Shelf layout, scan and packing check: the error escapes only where all three gaps align.*
<!-- tapestry-visual:end id=ch07.it04.v1 -->

In the picture, a slice is a defense, a hole is a weakness, and the arrow is one error. The picture breaks down in one important way: real holes do not stay still or keep their size. One condition, such as rush, can widen holes in **every** slice at once.

Suppose a completed scan always catches a wrong item. Then the chance that an order goes out wrong is:

$$
\text{wrong pick} \times \text{scan skipped} \times \text{packer misses it}
$$

| Day | Wrong pick | Scan skipped | Packer misses | Escapes per 10,000 orders |
| --- | --- | --- | --- | --- |
| Calm | 0.01 | 0.05 | 0.50 | 2.5 |
| Rush | 0.03 | 0.40 | 0.80 | 96 |

Wrong picks tripled, but escapes rose about 38 times, because all three layers weakened together. With 10,000 orders in a week and one tenth of them in rush conditions, you would expect about 12 escapes, matching the jump on the run chart.

> [!question] Quick check  
> On rush days, suppose scan skipping returns to 0.05 and nothing else changes. How many escapes per 10,000 rush orders remain?

> [!check]- Answer & Why  
> $0.03 \times 0.05 \times 0.80 = 0.0012$, or **12 per 10,000**. That is far better than 96 but still almost five times the calm figure of 2.5. Repairing one layer helps a great deal, while the other two remain weakened by the rush.

#### Step 6: Check for missing branches

A **cause-category map**, often called a **fishbone** because of its shape, sorts possible causes into families. It was popularized by Kaoru Ishikawa. Four families serve well here: **design, workload, information and incentives**. An empty family is a prompt to look again.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 340" role="img" aria-label="Fishbone cause-category map of the wrong cable (svg_diagram)" style="width:100%;height:auto;font-family:sans-serif;font-size:13px">  
 <title>Fishbone cause-category map of the wrong cable (svg_diagram)</title>  
 <g stroke="currentColor" stroke-width="2" fill="none">  
 <line x1="60" y1="170" x2="520" y2="170" />  
 <line x1="180" y1="48" x2="250" y2="170" />  
 <line x1="380" y1="48" x2="450" y2="170" />  
 <line x1="180" y1="292" x2="250" y2="170" />  
 <line x1="380" y1="292" x2="450" y2="170" />  
 <rect x="520" y="140" width="190" height="60" rx="6" />  
 <rect x="130" y="20" width="100" height="28" rx="4" />  
 <rect x="330" y="20" width="100" height="28" rx="4" />  
 <rect x="130" y="292" width="100" height="28" rx="4" />  
 <rect x="330" y="292" width="100" height="28" rx="4" />  
 </g>  
 <g fill="currentColor" text-anchor="middle" font-weight="bold">  
 <text x="615" y="166">Wrong cable</text>  
 <text x="615" y="185">reaches customer</text>  
 <text x="180" y="39">Design</text>  
 <text x="380" y="39">Workload</text>  
 <text x="180" y="311">Information</text>  
 <text x="380" y="311">Incentives</text>  
 </g>  
 <g fill="currentColor" text-anchor="end">  
 <text x="192" y="89">Look-alike adjacent bins</text>  
 <text x="216" y="129">Order closes unscanned</text>  
 <text x="392" y="89">Order backlog</text>  
 <text x="416" y="129">Truck deadline</text>  
 <text x="216" y="219">Slip hides cable length</text>  
 <text x="192" y="259">Pickers never see returns</text>  
 <text x="416" y="219">Scored on orders/hour</text>  
 <text x="392" y="259">Errors not in score</text>  
 </g>  
</svg>

The map turned up one condition the tree missed: returns go to another team, so pickers never hear which errors escaped. That is a missing feedback path.

#### Step 7: Run the removal test

For each condition, ask: **"If only this were removed, would this escape still be likely?"**

| Change imagined | Would it still be likely? | Verdict |
| --- | --- | --- |
| Replace Sam with another picker | Yes, same shelves and rush | Sam is not the explanation |
| Separate the look-alike bins | Much less likely | Contributing cause |
| Order cannot close without a scan | No, the scan catches it | Contributing cause |
| Slip shows "2 m" in large type | Less likely | Contributing cause |
| Spread the promotion orders out | Much less likely | Contributing cause |

Several changes pass the test, so **this incident does not have exactly one root cause**. A better report reads:

> A wrong cable escaped during a promotion rush. Look-alike bins made a wrong pick likely. An optional scan, a speed-only score and a truck deadline encouraged skipping the check. The packing slip made the error hard to see.

### Faded Example

A print shop reprints 500 flyers. The report says: "Designer sent the old file."

**Facts gathered:**

1. The client changed the event date by chat message, and nobody added it to the job ticket (the order sheet).
2. The designer saved the change as `flyer_final2.pdf`, beside `flyer_final.pdf`.
3. The designer had four jobs open at once.
4. The proof step (client approves a sample) was skipped.
5. The team bonus counts jobs shipped the same day.
6. The press operator sees only the file and the job ticket.

The first branch is partly done. Fill in the blanks.

| Branch | Why? | Family |
| --- | --- | --- |
| Old file chosen | Two nearly identical file names | Design |
| Old file chosen | (a) ______ | (b) ______ |
| Not caught at proof | Proof skipped, because (c) ______ | (d) ______ |
| Not caught at press | (e) ______ | Information |

> [!question] Complete (a) to (e). Then apply the removal test to "replace the designer" and to "printing cannot start without client approval".

> [!check]- Answer & Why
>
> - **(a) and (b):** the designer was switching between four jobs, which is **workload**. Switching makes it easier to lose track of which version is current.
> - **(c) and (d):** skipping it helped ship the same day, which earns the bonus. That is an **incentive**.
> - **(e):** the job ticket did not record the new date, so the operator had nothing to compare the file against.
> - **Replace the designer:** another designer faces the same file names, load and bonus, so the error remains likely.
> - **Require approval before printing:** the client would probably see the old date and stop the job. This addresses the catching side.
>
> A complete answer keeps both sides. Requiring approval does nothing to stop the wrong file being chosen, and a client can also miss a date.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| One defect within ordinary wobble | You invent a special story and tamper | Study many cases together and improve the shared process |
| Two causes, each enough on its own | Removing either one alone seems useless | Also test removing them together |
| Endless "why?" | You arrive at "people are imperfect" or "the economy" | Stop at conditions someone can actually change |
| Looking back afterward | The right choice seems obvious | List what the person could see at the time |
| Filled-in fishbone | Possibilities are treated as proven causes | Mark which are supported by facts and which are unchecked |
| Deliberate or reckless acts | "The system did it" excuses everything | Handle personal responsibility separately, and still ask what let the act through |
| Layers that depend on each other | Multiplying calm-day chances understates risk | Look for a shared condition, such as rush |

**Adding protection is not automatically safer.** A second checker can lead each person to rely on the other. A large pile of picked but unpacked orders gives more slack, but errors are then discovered later and many may be made before anyone notices. An extra time-consuming check at an already overloaded step can lengthen the queue and encourage more shortcuts.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: unassisted  
> A support report says: "Agent clicked Refund twice. Customer paid twice. Agent warned."
>
> Facts: the screen can show nothing for 20 seconds after a click. The system accepts an identical second refund. The queue was three times normal after a billing fault. Agents are ranked by tickets closed per hour. Only supervisors can see pending refunds.
>
> Build at least three branches, give each a family, apply the removal test to two of them, and say what is wrong with "agent warned".

> [!check]- Answer & Why  
> **Branches:**
>
> - No response on screen for 20 seconds, so a second click seemed needed (design and information).
> - The system accepts duplicates, so nothing catches the second click (design).
> - Pending refunds are hidden from agents (information).
> - A tripled queue (workload) and a tickets-per-hour ranking (incentive) discourage waiting and checking.
>
> **Removal tests:** if identical refunds were rejected, this double payment would not have happened. If the screen showed "refund pending" at once, the second click would be much less likely. Both pass, so there are several contributing causes.
>
> **Why the warning falls short:** it leaves every condition in place. The next agent facing a silent screen and a long queue is likely to click again. You may recognize the retry pattern: no reply leads to a repeat request, which adds load.

> [!question] Problem 2: transfer  
> A report does not reach a client on Friday. The report blames the intern for mistyping the address. You find that the attachment was also over the email system's size limit, so it would have been rejected even with the right address. A manager says, "Fixing the size limit wouldn't have helped, so the address is the only root cause." Respond.

> [!check]- Answer & Why  
> The manager applied the removal test one cause at a time to two causes that were **each enough on their own** to block delivery. Fix only the address and the size limit still blocks it. Fix only the size and the address still blocks it. By the manager's logic, neither one would count, including the address.
>
> Remove both and the report arrives, so both are real causes. Then continue each branch. Why could a mistyped address go out unnoticed? Why was the size limit unknown until send time? Why was it being sent so close to the deadline? The intern's typing is only where the first branch begins.

### Retention Anchors

**Decision triggers**

- A report ends in a person's name, "careless" or "retrain": extend the chain.
- You have a single straight line of whys: ask "what else had to be true?"
- A defect reached the customer: ask both **why it happened** and **why it was not caught**.

**Invariants**

- Design, workload, information and incentives each get a look.
- Test a cause by imagining it removed, and test blame by imagining a different person in the same setup.
- A shared condition can weaken several defenses at once.

**Error traps**

| Trap | Correction |
| --- | --- |
| "The root cause is human error." | The error is where the questions start. |
| "Every incident has one root cause." | Several conditions often combine. |
| "Keeping everyone maximally busy gets the most done." | Rushed work that comes back consumes capacity. |
| "More checks or buffers always lower risk." | Ask what they add to delay, workload and reliance on others. |
