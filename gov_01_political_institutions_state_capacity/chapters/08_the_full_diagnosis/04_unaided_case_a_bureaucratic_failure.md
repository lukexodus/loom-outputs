## Unaided Case: A Bureaucratic Failure

**[Inference] Label for this whole unit:** it includes my own diagnoses and invented practice cases. Facts about the real case carry source citations, and invented cases are marked [Unverified].

### Advance Organizer

**Goal:** take a failure you haven't seen, rebuild how it happened, and test whether replacing one official would prevent a repeat.

**Use this procedure when** something was adopted but went wrong in the doing: a delivery failure or a backfire. If nothing was adopted, start with the blocker question and your veto players (those whose agreement is needed for change).

**What you need first, and why**

| You need | Because | One-line refresher |
| --- | --- | --- |
| Choosing lenses and ranking causes (ch08.it01) | Not every idea matters equally in every case | Pick the lenses that fit, then find the binding constraint, the limit that most holds results back. |
| Tracing a delegation chain (ch04.it06) | Failures can hide between links | A principal hands a task to an agent, who may want something else and know more. |
| Auditing a rollout (ch05.it07) | A plan on paper isn't a service delivered | Check each step needed on launch day and find the weakest one. |

**Start with a kitchen.** A manager promises every meal in 10 minutes, but there is only one stove. Cooks start marking orders "served" before they are. The manager sees good numbers and buys no second stove. A new manager who inherits the same promise, stove and order slips faces the same trouble.

The analogy breaks in an important place. Unhappy diners can leave, and lost sales warn the owner. A public agency often has a captive clientele (people with few other options), no profit signal, several goals at once and fairness rules it must follow. Running it "like a business" does not remove those limits.

> [!question] Entry Prediction  
> In 2014, staff in the US veterans' health system (the VA) were found to be recording waits for medical appointments that looked far shorter than the real ones. The head of the department, the Secretary, then resigned. **Predict:** would that resignation alone prevent a repeat? Name what you would need to know.

> [!check]- Answer & Why  
> [Inference] Not by itself. You need to know what made staff record false waits, and whether the resignation changed it. If the target, the number of appointment times and the reporting chain stay the same, the next person inherits the same pressures. A naive diagnosis stops at the most senior name.

### Conceptual Why + Worked Example

#### Two new ideas

**System diagnosis vs. blame.** Blame asks, "Who did wrong, and what should happen to them?" System diagnosis asks, "What conditions would lead the next person to do the same?" Both can be worth asking. An answer to one does not answer the other.

**Layered failure.** A failure with two or more separate weaknesses that feed one another. Fix only one and the others remain.

#### The four layers to check

| Layer | Question | Why it comes in |
| --- | --- | --- |
| Metric | What number was rewarded, and how could it be gamed? | A proxy measure (a stand-in for the real goal) can improve while the goal does not. |
| Delegation | Who handed the task to whom, and who could see what? | Hidden action lets the gap persist. |
| Capacity | Were there enough people, skills, time and tools? | Orders cannot create appointment times that don't exist. |
| Clearances | How many approvals stood between a fix and its delivery? | Small delays at each step compound. |

Then **link** the layers, run the **replacement test**, and **match** a remedy to each gap.

> [!question] Checkpoint  
> A clerk typed a false date. Write one blame question and one system question.

> [!check]- Answer & Why  
> Blame: "Did this clerk break a rule, and what is the consequence?" System: "Why would a different clerk in this seat feel pushed to type the same thing?" The second looks for causes that stay when the person leaves.

#### Worked example: VA scheduling, 2014

**The failure.** An interim review by the VA's Inspector General (its internal watchdog) studied 226 Phoenix veterans. It found an average wait of 115 days for a first appointment, 91 days more than the hospital had reported. [csmonitor](https://csmonitor.com/USA/Latest-News-Wires/2014/0528/Veterans-watchdog-Phoenix-VA-missed-care-for-1-700-vets)

**Step 1, metric.** There was a 14-day target. The Inspector General said it encouraged staff to game the system to earn performance bonuses. A national audit found that 13 percent of scheduling staff interviewed said they were told to enter a "desired date" other than the one the veteran asked for. The audit also warned that some such changes could be legitimate, and that its findings could not by themselves establish deliberate deception. [csmonitor](https://csmonitor.com/USA/Latest-News-Wires/2014/0528/Veterans-watchdog-Phoenix-VA-missed-care-for-1-700-vets)[va](https://www.va.gov/health/docs/vaaccessauditfindingsreport.pdf)

*Why this step:* [Inference] where dates were altered to shorten the recorded wait, this is **record falsification**, one of your four ways to game a number.

**Step 2, delegation.** [Inference] A simplified chain runs: Congress → Secretary → health administration → medical center leaders → supervisors → schedulers. The scheduler knows what the veteran asked for. People at the top mostly see what was typed.

*Why this step:* it locates the information asymmetry (one side knows more). The problem was not wholly unknown, though. The Inspector General had published 20 reports on VA wait times since July 2005. [Inference] So "leaders simply never heard of it" fails the information test. Warnings existed but did not produce a lasting fix. [vaoig](https://www.vaoig.gov/sites/default/files/document/2023-08/VAOIG-statement-20140917-griffin.pdf)

**Step 3, capacity.** The audit concluded that the 14-day target could not be met, given the shortage of appointment slots and growing demand. Staff rated lack of slots as the biggest of the listed barriers, with the target itself close behind. [va](https://www.va.gov/health/docs/vaaccessauditfindingsreport.pdf)

*Why this step:* it separates "won't" from "can't." [Inference] Here capacity looks like the binding constraint, and the metric turned that shortage into a reason to hide it.

**Step 4, clearances.** The sources I checked do not set out how many approvals it took to add clinicians or slots. **I cannot verify this layer**, so it stays open. To fill it, you would list each approval needed to hire a clinician and how often each finishes on time.

*Why this step:* an empty box is better than an invented cause.

**Step 5, link the layers.** [Inference] The arrows below are my reconstruction.

```mermaid
flowchart TD
    C["Capacity: too few appointment slots"] --> M["Metric: 14-day target with rewards attached"]
    M --> G["Gaming: recorded dates make waits look short"]
    G --> H["Delegation: the top sees distorted numbers"]
    H --> W["Weaker pressure to add capacity"]
    W --> C
    K["Clearances: not established"] -.-> C
```

**Step 6, replacement test.** This is a counterfactual question: swap in a capable, honest Secretary and change **nothing else**. The slots, the target and the reporting chain remain. [Inference] The pressure on schedulers therefore remains, and a repeat is likely.

The real sequence fits the worry that leadership change is not enough. Secretary Eric Shinseki resigned on May 30, 2014. The Government Accountability Office (GAO, Congress's audit office) added VA health care to its list of high-risk programs in 2015, where it has remained. [Inference] That listing covers broader problems, so it does not show that the 2014 falsification continued. [commonwealthfund](https://commonwealthfund.org/publications/newsletter-article/2014/jun/shinseki-resigns-over-va-health-treatment-delays)[files.gao.gov](https://files.gao.gov/assets/gao-26-109213.pdf)

A successor might well change the target or add staff. Then those **changes** do the repair, and you should name them.

**Step 7, match remedies to gaps.**

| Gap | Matching remedy | Why |
| --- | --- | --- |
| Harmful stakes on a target | Remove or redesign the stakes | Lowers the reward for faking |
| Too few slots | More clinicians or outside care | Attacks the shortage itself |
| Top cannot see real waits | Random audits and patient reports | Checks numbers from a second source |

On the first gap, the VA reported that it removed the 14-day measure from all employee performance plans, amending more than 13,000 of them. [Inference] That treats one layer. It does not by itself create appointment slots. [news.va.gov](https://news.va.gov/press-room/va-outlines-actions-taken-to-improve-access-to-care-implement-recommendations-from-the-office-of-inspector-general-2/)

### Faded Example

**[Unverified] Invented practice case.** A city promises building-permit decisions within 30 days. Managers are rated on the share that meet it. When a file is about to run late, reviewers relabel it a "new application," which restarts the clock. Each month 200 applications arrive. Five reviewers can each properly finish 32. Every permit also needs four sign-offs (zoning, fire, water, environment), each on time 90% of the time, independently. After a news story, the director is fired.

The chain is: council → mayor → director → supervisor → reviewer. The council sees only the on-time share.

> [!question] Fill the missing steps
>
> 1. **Metric:** which of the four gaming methods is this?
> 2. **Delegation:** given above. The council cannot see restarted clocks.
> 3. **Capacity:** what is the monthly shortfall, and the added backlog after 6 months?
> 4. **Clearances:** what share of permits gets all four sign-offs on time?
> 5. **Replacement test:** does firing the director prevent a repeat?

> [!check]- Answer & Why
>
> 1. **Reclassification.** The same late file gets a new category, so the delay disappears from the count.
> 2. Capacity is $5 \times 32 = 160$. The shortfall is $200 - 160 = 40$ a month, or $40 \times 6 = 240$ after six months.
> 3. $0.9 \times 0.9 \times 0.9 \times 0.9 = 0.6561$, about **66%**. You multiply because a permit must pass every step, as in Oakland's chain of clearances.
> 4. [Inference] No. The shortfall, the clock rule, the blind spot and the four sign-offs all survive. More reviewers would not by itself fix sign-off delays, and faster sign-offs would not by itself fix the reviewer shortfall. That is a layered failure.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| One person really is the cause, such as a lone thief whom normal checks then catch | You invent a system failure | Run the replacement test honestly. It can come out "yes." |
| A layer has no evidence | You fill it with a guess | Mark it unknown and say what would settle it. |
| Clearance steps affect each other | Simple multiplication misleads | Multiply only as a rough model, and state the independence assumption. |
| Nothing was ever adopted | Four delivery layers miss the block | Start with veto players, agenda setter and acceptance ranges. |
| You remove a gamed target | Leaders may lose information | Add paired measures, random audits or qualitative review. |

**System diagnosis does not excuse anyone.** A person who ordered falsification can be responsible **and** the conditions can still need repair.

**A visible firing can answer a different question.** [Inference] It may help a political leader show action, which concerns the leader's survival. It does not settle the delivery question. I cannot verify anyone's motive in the VA case.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **[Unverified] Invented case.** A city rates its ambulance chief on the share of "urgent" calls reached within 8 minutes. Dispatchers begin labeling distant calls "non-urgent." The council sees only the percentage. There are 90 truly urgent calls a day, and current crews can reach 75 in time. Adding a crew needs five approvals, each on time 90% of the time, independently. The council plans to replace the chief.
>
> Diagnose all four layers, link them, run the replacement test and propose matched remedies.

> [!check]- Answer & Why  
> [Inference]
>
> - **Metric:** reclassification. Changing the label removes slow calls from the measured group.
> - **Delegation:** council → city management → chief → supervisors → dispatchers. The council cannot see how labels are chosen.
> - **Capacity:** $90 - 75 = 15$ urgent calls a day cannot be reached in time.
> - **Clearances:** $0.9^5 \approx 0.59$, so only about a 59% chance that every approval for a new crew is on time.
> - **Link:** the shortage makes the target hard, the target rewards relabeling, relabeling hides the shortage, and approvals slow the repair.
> - **Replacement:** a new chief alone leaves all of this in place.
> - **Remedies:** add crews, give one person responsibility for moving the approvals through, audit a random sample of labels, and report response times for all calls whatever their label.

> [!question] Transfer: a different regime  
> **[Unverified] Invented case.** A ruler stays in power through a small group of army commanders and party officials. Each province gets a grain quota. Governors who miss it are dismissed. Poor weather cuts the harvest, but governors report success, and the state collects grain based on those reports. Villages run short. The press is controlled. The ruler can change the quota by decree. One governor is dismissed for lying.
>
> Will it recur? What differs most from the permit office?

> [!check]- Answer & Why  
> [Inference] It is likely to recur.
>
> - **Metric:** a high-stakes quota invites record falsification.
> - **Delegation:** governors know the true harvest, and a controlled press weakens fire-alarm oversight (warnings from affected people).
> - **Capacity:** the harvest cannot meet the quota.
> - **Clearances:** a single decree could change the rule, so a long approval chain is not the obstacle.
> - **Replacement:** the next governor faces the same choice between reporting failure and lying.
>
> The key difference is **selectorate incentives**, meaning what the leader must do for those who choose and keep leaders in power. This ruler depends on a small winning coalition, not on villagers. Power to change the rule quickly does not create a reason to change it. A threat to the coalition's rewards, elite defection or a mass uprising could alter that calculation. The case does not say which, if any, will happen.

### Retention Anchors

**Decision triggers**

- "An official resigned" → run the replacement test.
- "The numbers improved" → ask how the number was produced.
- "They didn't know" → check what warnings existed.
- "Just order them to do it" → check capacity and clearances.

**Invariants**

- Change one person and hold everything else fixed.
- Give each proposed remedy a named gap.
- Trace how the layers feed one another. A list of four problems is not yet a diagnosis.
- Keep responsibility and cause as separate questions.

**Common traps**

- Stopping at the most visible name.
- Filling all four layers when the evidence supports only three.
- Removing a bad metric and assuming capacity has appeared.
- Treating a public agency as a private firm with a weak manager.
