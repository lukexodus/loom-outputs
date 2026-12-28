## The Gap Between Order and Action

### Advance Organizer

**Domain position.** Earlier chapters asked whether a decision can be **made** (veto players) and what happens when results are **scored** (Goodhart's Law). This chapter asks what happens after a decision is made and handed to someone else.

**Refreshers**

- **Who Actually Delivers:** a decision on paper changes nothing until particular people carry it out.
- **What You Don't Measure Withers:** when a job has several tasks and only some are scored, effort tends to move to the scored ones.

**Problem solved.** "They ordered it, so why didn't it happen?" You will answer by filling four slots: **who hands over the task, who acts, what each wants, and what the one giving the task cannot see.**

> [!question] Entry Prediction  
> A large public hospital system orders its facilities to see new patients within **14 days**. Meeting the target affects how staff performance is judged. Many facilities do not have enough appointment slots to meet it.
>
> What will headquarters most likely see some months later?
>
> - **A.** Reports showing long waits, accurately
> - **B.** Reports showing waits much shorter than patients actually face
> - **C.** Facilities openly refusing the order
>
> Commit to one answer and write one reason.

> [!check]- Answer & Why  
> **B** is what investigators found in the case below. Open refusal (C) is visible and risky for staff. Honest bad numbers (A) are possible, but they make the reporter look like a failure. When the real work is hard to see and the report is easy to shape, pressure can move into the report. B is not automatic: it depends on what staff want and what headquarters can check.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the appointment desk

The U.S. Department of Veterans Affairs (VA) runs health care for military veterans. It set the 14-day goal, and its Inspector General (an internal investigator that works independently) reported that the goal encouraged employees to "game" the appointment system to earn performance bonuses. [csmonitor](https://csmonitor.com/USA/Latest-News-Wires/2014/0528/Veterans-watchdog-Phoenix-VA-missed-care-for-1-700-vets)

In 2014, at the Phoenix, Arizona facility:

- Investigators found an average wait of 115 days for a first appointment, against the 24 days the hospital had reported. That is a 91-day gap, and the real wait was almost five times the reported one. [washingtontimes](https://www.washingtontimes.com/news/2014/may/28/watchdog-115-day-appointment-wait-at-phoenix-va/)
- About 1,700 veterans who needed care had been left off the official electronic waiting list. [csmonitor](https://www.csmonitor.com/USA/Latest-News-Wires/2014/0609/VA-investigation-finds-120-000-vets-are-waiting-for-their-first-medical-visits)
- The problem was wider than one site: the investigator called improper scheduling practices systemic across VA health facilities. [csmonitor](https://csmonitor.com/USA/Latest-News-Wires/2014/0528/Veterans-watchdog-Phoenix-VA-missed-care-for-1-700-vets)

Leaders gave a clear order. The order did not produce 14-day waits. It did produce, in many places, numbers that looked closer to 14 days than reality was.

#### Picture it: what the office can see

The drawing below is an illustration, not a floor plan of any real facility. The person who gave the order sits upstairs with **one small window**. Through it they see the **reported wait number**. The **off-list patients** and most of the daily work sit in the **blind spot**.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![Cutaway clinic in which an upstairs office window reveals only a wait-time board, while the booking desk and a queue of unlisted patients lie outside the line of sight.](Attachments/ch04_it01_v1.webp)
*The order travels down easily; only a narrow view comes back up.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

**Where the picture misleads:** a real blind spot is not a fixed wall. The people downstairs can sometimes change what appears in the window.

#### Representational: the flow

```mermaid
flowchart LR
    P["PRINCIPAL: VA leadership<br/>Wants veterans seen quickly"]
    A["AGENT: facility staff<br/>Face a 14-day score with limited slots"]
    W["Actual waits"]
    R["Reported waits"]
    P -->|"Order: within 14 days"| A
    A --> W
    A --> R
    R -->|"Seen by principal"| P
    W -.-x|"Not directly seen"| P
```

#### Abstract: name the parts

| Term | Plain meaning | In the VA case |
| --- | --- | --- |
| **Principal** | The one who hands a task to someone else and relies on them (unrelated to a school principal) | VA leadership |
| **Agent** | The one who carries out the task for the principal (unrelated to a secret agent) | Facility managers and schedulers |
| **Goal divergence** | What the agent is pushed or inclined to aim at differs from what the principal wants | Leadership wants short real waits; staff face pressure to show a passing number |
| **Information asymmetry** | One side knows something that matters and the other cannot easily find it out ("asymmetry" means lopsidedness) | The desk knows who is really waiting; headquarters sees the report |

**Invariant rule**

> Handing over a task does not hand over your goal, and it does not give you sight of the work. A lasting, unnoticed gap between instruction and action becomes likely when the agent's aims **differ** and the principal **cannot see** enough to tell.

---

### First-Principles Mechanism & Misconceptions

#### Why the gap appears

1. A principal delegates because they cannot do all the work personally.
2. For the same reason, they cannot watch all of it. Watching every step could cost nearly as much as doing the job.
3. The agent has their own priorities, workload and limits.
4. The principal receives a partial view: a report, a count, a visit, a complaint.
5. Where aims differ, action can tilt toward what the agent wants while the partial view still looks acceptable.

#### Worked Example: the four slots

| Step | Question | VA answer | Why this step matters |
| --- | --- | --- | --- |
| 1 | Who delegates? | VA leadership | Fixes whose intention you are comparing against |
| 2 | Who acts? | Schedulers and their local managers | Finds where the order turns into conduct |
| 3 | What does each want? | Leadership: timely care. Staff: among other things, to avoid a failing score | Shows which way conduct may be pulled |
| 4 | What can't the principal see? | How dates were entered and who was left off the list | Shows why the pull could go unnoticed |

**Diagnosis:** both ingredients are present. A speed target that many sites could not meet met a reporting system that staff could shape. VA's own audit concluded that the 14-day target was not attainable given rising demand and weak planning. [csmonitor](https://www.csmonitor.com/USA/Latest-News-Wires/2014/0609/VA-investigation-finds-120-000-vets-are-waiting-for-their-first-medical-visits)

#### Misconception 1

> [!question] Predict  
> "If an agency ends up doing something other than what it was told, its staff must be corrupt or disloyal." True or false? Give a case that would test it.

> [!check]- Answer & Why  
> **Refute:** False as a general rule. Imagine nurses told to screen healthy adults for diabetes while sick patients fill the waiting room. Treating the sick first departs from the order with no lying, theft or disloyalty.
>
> **Repair:** Goal divergence only means the aims differ. The cause may be workload, professional judgment or a competing duty. Some VA staff did falsify records, and the pressure does not excuse that. But "bad people" alone does not explain why similar practices appeared across many sites. **[Inference]** A shared target and shared reporting system are a better explanation of the spread.

#### Misconception 2

> [!question] Predict  
> A leader has clear legal authority and issues a clear written order. What else must be true before the result follows?

> [!check]- Answer & Why  
> **Refute:** "Giving an order is the same as getting it done" fails in the VA case: the 14-day rule existed, while actual waits were far longer.
>
> **Repair:** The agent needs the **means** to do it and reasons to do it, and the principal needs some way to learn whether it happened. An order can fail through lack of means alone, even with no disagreement and nothing hidden.

#### Three wider shortcuts to reject

| Shortcut | Better diagnosis |
| --- | --- |
| "Bad results mainly come from ignorance." | Run the information test. The VA investigator's office had issued 18 reports on these problems since 2005, so general ignorance is a weak explanation. Leaders could know a problem existed and still not see what happened at each desk. |
| "The constitution or organization chart shows where power really lies." | Formal rules say who **may** order. Practical control also depends on who knows what and who wants what. |
| "Run an agency like a private firm: set a target and reward it." | Firms have principal-agent gaps too. Public work often lacks one dependable score, so rewarding a single number can invite gaming. [csmonitor](https://csmonitor.com/USA/Latest-News-Wires/2014/0528/Veterans-watchdog-Phoenix-VA-missed-care-for-1-700-vets) |

#### Boundary conditions

| Agent's aims | Principal can see enough | Principal cannot see enough |
| --- | --- | --- |
| **Aligned** | Good prospects, if the means exist | Agent is trying; honest mistakes may go unnoticed |
| **Divergent** | Conflict is visible, though correcting it may still be hard | **Core danger:** the gap can persist unnoticed |

- A departure from the order is not automatically bad for the public. The agent's aim may be better than the principal's.
- Perfect obedience can still produce failure if the order itself is badly designed.
- "Principal" and "agent" describe roles in a particular task, not ranks or personality types.

---

### Contrasting Cases

**Case A, the Rat-Tail Bounty revisited.** In 1902, French colonial officials in Hanoi paid for rat tails as proof of dead rats. Some residents cut off tails and released the rats to breed, and investigators later found rat farms. [h-france](https://h-france.net/fffh/reviews/confessions-of-a-rogue-historian-why-i-wrote-a-graphic-history-of-colonial-hanoi)

**Case B, national and city government (constructed).** A national environment ministry tells city governments to separate household waste. City officials want low collection costs and few resident complaints. The ministry receives only a form on which each city marks itself compliant.

**Non-example, the missing asphalt (constructed).** A mayor orders a road repaved. The crew wants to do it. The mayor visits daily. No asphalt can be delivered because the only supply road has washed out.

| Slot | A: Rat tails | B: Waste sorting | Non-example: asphalt |
| --- | --- | --- | --- |
| Principal | Colonial officials | National ministry | Mayor |
| Agent | Residents paid to kill rats | City governments | Road crew |
| Aims | Fewer rats vs. more payments | National recycling vs. low local cost and complaints | Same |
| Unseen | Whether the rat died | What happens to the waste | Nothing important |
| Diagnosis | Principal-agent gap | Risk of a principal-agent gap | Delivery failure from a constraint |

**Discriminating feature:** an unfinished order is not enough to show a principal-agent gap. Check for differing aims **and** limited sight.

#### Faded Example: the screening drive

A health ministry asks clinic nurses to screen adults over 40 for diabetes, especially people who rarely visit. Nurses face full waiting rooms. They screen people already at the clinic and report a total number screened. Every entry is truthful.

| Slot | Your answer |
| --- | --- |
| Principal | Health ministry |
| Agent | Clinic nurses |
| Principal wants | ? |
| Agent wants | ? |
| Principal cannot see | ? |

> [!question] Complete the three blanks  
> Then decide whether this gap requires dishonesty.

> [!check]- Answer & Why
>
> - **Principal wants:** undetected cases found among people who rarely visit.
> - **Agent wants:** to care for the patients in front of them while still doing some screening.
> - **Cannot see:** who was screened and who was missed, because a total count hides this.
>
> **No dishonesty is required.** A truthful report can leave out the fact that matters. The nurses' effort goes to the reachable part of the job, which the count cannot distinguish from the harder part.

---

### Exit Check (Unassisted Production)

Answer each item before opening it.

> [!question] 1. Mechanism recall  
> Explain why delegating a task can open a gap between instruction and action. Use all four slots.

> [!check]- Answer & Why  
> A principal hands a task to an agent. Their aims may differ, and the principal cannot see all of what the agent knows or does. The agent can then act on their own priorities while the principal's partial view gives no clear warning. Aim differences supply the **pull**; limited sight lets it **go unnoticed**.

> [!question] 2. Discrimination  
> Which is the clearest principal-agent gap?
>
> - **A.** Two legislative chambers disagree, so no tax bill passes.
> - **B.** Tax officers are told to pursue large evaders. They pursue small shops because those cases close faster. Headquarters sees only the number of cases closed.
> - **C.** An ambulance crew is ready to go but has no fuel, and everyone knows it.

> [!check]- Answer & Why  
> **B.** The principal wants large evasion addressed, the officers gain from quick closures, and the total hides which targets were chosen.
>
> **A** is deadlock between veto players: no decision has yet been handed over. **C** is a delivery failure from missing means, with no sign of differing aims or hidden facts.

> [!question] 3. Novel transfer  
> A legislature orders a forestry department to stop illegal logging. Rangers live in villages where many families earn money from logging. Patrol areas are remote, and the department receives rangers' written reports. Diagnose the case and state one fact that would weaken your diagnosis.

> [!check]- Answer & Why
>
> - **Principal:** the legislature. **Agent:** the forestry department, acting through its rangers.
> - **Aims:** the legislature wants logging stopped. Rangers may want to avoid conflict with neighbors.
> - **Unseen:** what rangers encounter and ignore in remote areas.
>
> This is a **risk** of a gap, not proof that one exists. Living nearby does not show that any ranger is looking away. Evidence that weakens the diagnosis: independent satellite images or random audits showing little illegal logging in patrol areas. If logging continues because rangers lack vehicles, a constraint is a rival explanation.

> [!question] 4. Spiral link: What You Don't Measure Withers  
> The legislature now judges rangers only by the **number of patrols logged**. Predict what may happen, and identify what remains unseen.

> [!check]- Answer & Why  
> Rangers may favor short, easy patrols and give less effort to investigating networks or visiting dangerous areas. Patrol count is a **proxy** for protecting forests. The legislature can now see activity more clearly while still not seeing whether logging was prevented. More reported numbers do not necessarily remove the information asymmetry.

---

### Retention Anchors

**Primitives**

- **Principal:** hands over the task.
- **Agent:** carries it out.
- **Goal divergence:** their aims differ.
- **Information asymmetry:** one side can see or know what the other cannot easily find out.

**Causal edges**

- Delegation → reliance on someone else's action
- Different aims → pull away from the principal's intention
- Limited sight → the gap may go unnoticed
- Shapeable proxy + pressure → reports can improve without matching real results

**Refuted**

- Departure from an order does **not** prove corruption or disloyalty.
- An order is **not** its execution.
- A clear rule or chart does **not** guarantee practical control.

**Four-slot recall:** **Who delegates? Who acts? What does each want? What can't the principal see?**
