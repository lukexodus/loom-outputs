## Lean: Naming the Waste You Have Seen

### Advance Organizer

**Where you are.** You can already follow one order through a process and measure how little of its time is useful work. This unit gives names to the rest of that time, so you can decide what to do about it.

**What you bring:**

- **Follow One Order:** a value-stream map traces one item through every step and wait, and *flow efficiency* is value-adding time divided by total flow time.
- **The Busy Trap:** keeping a non-bottleneck step busy builds piles without raising system output.
- **Buffers That Protect, Buffers That Bury:** spare stock, capacity or time can absorb surprises, but each has a cost and can hide problems.

**Problem solved.** "This process is wasteful" is a complaint. "This is rework, it uses bottleneck time, and here is why it cannot just be deleted" is a diagnosis.

> [!question] Entry Prediction  
> A phone repair shop does two things. A 5-minute final test changes nothing on the phone. A 5-minute polish of a hidden surface inside the frame does change the phone.
>
> Which is safer to delete? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **The polish is safer to delete.** The customer did not ask for it and cannot see it, and we assume it has no effect on how the phone works.
>
> The test changes nothing, but it stops broken phones from leaving the shop. "Does it change the product?" is therefore the wrong test. You need to ask what the customer wants *and* what happens if the activity stops.

### Concrete-to-Abstract Model

#### Follow one phone

A customer drops off a phone with a cracked screen and collects it three hours later.

| # | What happens to this phone | Minutes |
| --- | --- | --- |
| 1 | Clerk writes the problem on a paper slip | 5 |
| 2 | Phone sits in a tray | 80 |
| 3 | Technician walks to a back room for a screen | 6 |
| 4 | Technician retypes the slip into a computer | 4 |
| 5 | Technician replaces the screen | 30 |
| 6 | Phone sits until the tester is free | 30 |
| 7 | Test finds a loose cable, and the phone is reopened and fixed | 15 |
| 8 | Phone is tested again and passes | 5 |
| 9 | Technician polishes the hidden inside surface | 5 |
|  | **Total flow time** | **180** |

The customer came for a working screen. Only step 5 delivers that for the first time, so flow efficiency is $30/180 \approx 17\%$.

#### Lean and customer-defined value

**Lean** is an approach to improving work that grew out of Toyota's production system. It starts from what the customer values, then reduces the effort, material and time that do not serve it.

**Customer-defined value** means the customer's needs decide what counts as useful. How hard someone worked does not. **Waste** is anything that uses resources without adding that value.

Not every activity without value can be stopped today. So ask two separate questions: *is it value?* and *what happens if we stop it?*

```mermaid
flowchart TD
    A["Observed activity or pile"] --> B{"Does it give the customer<br/>something wanted, for the<br/>first time, no more than needed?"}
    B -- Yes --> V["VALUE<br/>Keep and do it well"]
    B -- No --> C{"If we stop it today and change<br/>nothing else, is there harm?"}
    C -- No --> W["REMOVABLE WASTE<br/>Stop it"]
    C -- Yes --> D{"Why is there harm?"}
    D -- "It patches a flaw<br/>in the process" --> F["TIED-IN WASTE<br/>Fix the cause, then remove"]
    D -- "It guards against<br/>surprises or risk" --> P["PROTECTION<br/>Keep and size it sensibly"]
```

**The invariant:** name value from the customer's side, and decide removal from the whole system's side.

Lean traditionally lists seven kinds of waste. This unit groups the ones you are most likely to see into three families.

#### Family 1: Overproduction and excess inventory

**Overproduction** is making more, or making it sooner, than demand calls for. **Excess inventory** is stock or unfinished work beyond what is needed to protect flow.

In the shop, a technician spends quiet hours preparing screen parts that no one has ordered. The back room holds 40 screens for a model that rarely comes in.

The first is an *action* and the second is the *pile* it can leave behind. The pile ties up money, takes space, can become obsolete and can hide bad parts until much later. Adding stock does not always reduce risk.

Neither appears on one phone's timeline, so look around the workplace as well as following the item.

#### Family 2: Waiting, motion and handoff

- **Waiting** is work or people held up: the phone in the tray (steps 2 and 6).
- **Motion** is avoidable movement by people: the walk to the back room (step 3). Avoidable moving of the item itself, called *transport*, belongs here too.
- **Handoff waste** is loss created when work passes between people or tools: the paper slip that must be retyped (step 4).

A tray of phones is one pile seen two ways. Counting the phones shows inventory, while timing one phone shows waiting. Little's Law links them: WIP = throughput × flow time.

#### Family 3: Rework and over-processing

**Rework** is doing something again because it was not right the first time (step 7). **Over-processing** is doing more than the customer needs (step 9).

The cost of a defect usually grows the further it travels. The loose cable took 15 minutes to fix in the shop. If it reaches the customer's home, and waits are as before, the return visit takes intake (5), waiting (80), repair (15) and test (5). That is 105 minutes, plus travel and lost trust.

Calling this rework does not mean blaming the technician. "Be more careful" leaves the process unchanged. Ask what allows a loose cable to look properly connected.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the uniform shop

A tailor supplies school shirts. Demand is 22 shirts a day. One person cuts 30 a day, and one person sews 20 a day.

**Step 1: Define value.** The school wants correctly sized, sturdy shirts on time.

**Step 2: Find the constraint.** Sewing is the bottleneck because 20 is below both demand (22) and cutting (30). This tells us where lost time hurts output.

**Step 3: Separate the protective stack from the pile.** Three cut shirts wait beside the sewing machine. About 50 more have built up over five days, since $(30-20)\times 5 = 50$.

<!-- tapestry-visual:start id=ch05.it02.v1 -->
![A cutter on the left, a large pile of cut fabric in the middle, and a sewer on the right with a small neat stack ready beside the machine.](Attachments/ch05_it02_v1.jpg)
*The small ready stack keeps the sewer supplied; the excess pile only waits.*
<!-- tapestry-visual:end id=ch05.it02.v1 -->

The *small ready stack* is a constraint buffer: it keeps the *sewing bottleneck* working if cutting is briefly delayed. It is **protection**.

The *excess pile* comes from the *cutting station* overproducing. It also delays feedback. A cutting mistake behind 50 pieces surfaces after $50/20 = 2.5$ days. Behind 3 pieces, it surfaces after about 1.2 hours of an 8-hour day.

**Step 4: Classify the other observations.**

| Observation | Family | Decision and reason |
| --- | --- | --- |
| Sewer walks for thread, 15 trips of 2 minutes | Motion | **Removable** once thread is kept at the machine |
| Collar pieces are checked before sewing | A check | **Protection:** bad pieces never use sewing time |
| Sewer re-stitches crooked buttons | Rework | **Tied-in:** find why buttons go crooked, since returning them unfixed harms the customer |
| Finisher adds unrequested decorative tissue | Over-processing | **Removable:** first confirm the school does not need it |

**Step 5: Choose where to act first.** Start with the thread. The walking costs 30 minutes of bottleneck time. The sewer now makes 20 shirts in 450 working minutes, or 22.5 minutes each. Recovering 30 minutes adds about $30/22.5 \approx 1.3$ shirts a day, at very little cost.

Also pace cutting to sewing, keeping the small stack. This stops the pile from growing. It does not raise output, because cutting was never the limit. The cutter's free time is acceptable.

#### Your turn: the school records office

The office issues certificates to students. The first two observations are done for you.

| Observation | Classification |
| --- | --- |
| Clerk retypes details the student already entered online | Handoff waste. Removable once the details carry over automatically. Until then, stopping the typing would stall the request. |
| Signed requests are ready, but sit 2 days before anyone tells the student | Waiting. Fix the cause by making notification part of signing. |
| 3. Registrar checks identity before releasing a record | ? |
| 4. Office preprints 200 certificates of a type whose wording changes each term, and uses about 30 per term | ? |
| 5. One certificate in ten is reprinted for a misspelled name | ? |

> [!question] Faded Step  
> Classify observations 3, 4 and 5. For each, say what happens if the office simply stops doing it.

> [!check]- Answer & Why  
> **3. Protection.** Stopping it risks giving a private record to the wrong person. The check may be made quicker, but speed must not defeat its purpose.
>
> **4. Overproduction, leaving excess inventory.** About $200 - 30 = 170$ become outdated at the term change. Print closer to need. A few ready copies may be reasonable if printing can be interrupted.
>
> **5. Rework (tied-in waste).** Stopping reprints sends out wrong certificates. Find where spelling goes wrong, such as retyping names, and remove that cause. Observation 1 may be producing observation 5 `[Inference]`, so verify it by tracing some misspelled cases.

#### Misconception repair 1: "Lean means cutting staff until no one is ever idle"

Suppose 9 jobs arrive per hour, and a surge has left 5 extra jobs waiting. Recovery time is backlog divided by spare capacity.

| Capacity per hour | Utilization | Spare per hour | Time to clear 5 extra jobs |
| --- | --- | --- | --- |
| 10 | 90% | 1 | 5 hours |
| 9.5 | about 95% | 0.5 | 10 hours |
| 9 | 100% | 0 | Never, on average |

This is why nearly full systems stop recovering. Removing waste can *free* capacity, but cutting all spare capacity is a different act. It removes the means of recovery. Idle time at a non-bottleneck is also not a reason to make extra output.

#### Misconception repair 2: "If it adds no value, delete it"

Deleting the phone test saves 5 minutes per test. The loose cable then reaches the customer and can become a 105-minute return visit.

A check placed before a bottleneck also protects scarce time from being spent on bad work. Reduce the *need* for a check by preventing defects, and shrink it only when evidence shows the risk has fallen. A check that rarely finds anything may still matter if a miss would be severe.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In the uniform shop, why does keeping the cutter busy all day create waste without delivering more shirts? Use a chain of at least three causal links.

> [!check]- Answer & Why  
> Cutting at 30 while sewing takes 20 → unfinished pieces grow by 10 a day → each piece waits longer before sewing → cutting mistakes are discovered later → more pieces may be cut wrongly before anyone notices.
>
> Shirts delivered remain 20 a day because sewing sets system capacity. Higher utilization at cutting is a local gain that does not reach the customer.

> [!question] Apply it somewhere new  
> A team of 5 technicians prepares laptops for new employees.
>
> - **A.** Each quarter they set up 40 laptops in advance. About 10 employees join each month. The software changes monthly, so stored laptops are set up again.
> - **B.** Requests go from HR to a coordinator, who only forwards them to IT. They sit 2 days in her inbox.
> - **C.** A final security check sometimes finds that protection for the stored data was not turned on.
> - **D.** Technicians are busy 80% of the week. A manager wants to remove one to "eliminate waste."
>
> Classify A to C, say what to do, and test proposal D with a calculation.

> [!check]- Answer & Why  
> **A. Overproduction and excess inventory, causing rework.** Demand is about 30 a quarter, but 40 are prepared. Waiting laptops fall out of date. Prepare them closer to start dates, keeping a small number ready for urgent hires as protection.
>
> **B. Handoff and waiting waste.** Send requests straight to IT, after confirming that the coordinator performs no hidden check or record.
>
> **C. The check is protection; turning the setting on afterward is rework.** Keep the check and fix why setup can finish with the setting off.
>
> **D. Reject it on this evidence.** The work equals $5 \times 0.8 = 4$ fully busy technicians. With 4 people, utilization becomes $4/4 = 100\%$, leaving no spare capacity to recover from a surge or an absence. Removing A to C may lower the workload, but measure the new workload and its swings before making any staffing decision.

### Retention Anchors

**Core primitives**

- **Value:** what the customer wants, delivered right.
- **Too much or too soon:** overproduction and excess inventory.
- **Held up or moved around:** waiting, motion and handoff waste.
- **Done again or overdone:** rework and over-processing.

**Causal edges**

- Output faster than the bottleneck can absorb → growing pile → longer waits and later feedback.
- Defect travels farther → more work to correct it, usually.
- Less spare capacity → slower recovery.

**Boundary conditions**

- No customer value does not automatically mean "delete now."
- A small constraint buffer, a useful check and spare capacity can be protection.
- A waste name is a starting clue. The fix depends on the cause and on whether the constraint is affected.

**One sentence to keep:** ask what the customer values, then ask what breaks if you stop.
