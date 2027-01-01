## Building Your Diagnostic Routine

### Advance Organizer

**Goal.** Take a dilemma you have never seen and work out, without help, what is in dispute, which values pull against each other, what the institution's incentives will do, and what you would choose.

**What you bring**

- **Judging When the Lenses Disagree:** when ways of moral reasoning give different verdicts, find the exact point where they split and weigh it openly instead of counting votes.
- **Safeguards That Survive Incentives:** a protection counts only if it still works when the people running it are under pressure to get around it.

**Two new terms**

- A **diagnostic routine** is a set order of questions for an unfamiliar case, with paths back when a later question exposes a gap in an earlier answer.
- A **conditional verdict** is a judgment that says what you choose, why, what it costs, and *what finding would change your mind*.

**When to use it.** Use it when a decision affects people, at least two things worth protecting pull apart, and no rule plainly settles the matter. All cases below are invented for practice.

> [!question] Entry Prediction  
> A hospital has one free breathing machine. Ana arrived first and would survive with it with a chance of 40 out of 100. Ben arrived 20 minutes later, with a chance of 70 out of 100.
>
> A student writes: "Facts: done. Stakeholders: Ana and Ben. Trade-off: arrival order against saving lives. Lenses: the maximizing rule says Ben, the queue says Ana, a third view says Ben. Verdict: Ben, two to one."
>
> Every box is filled. Predict at least two ways this judgment could still be unsound.

> [!check]- Answer & Why
>
> - **The facts were accepted, not examined.** Who estimated 40 and 70, and how reliably? Is Ana already connected to the machine? Removing it from her raises the question of doing versus allowing harm, and of her claim on it.
> - **The option set is missing.** Transfer, sharing staff effort, or a time-limited trial on the machine were never considered.
> - **Lenses were counted like votes.** Two weak reasons do not automatically beat one strong one.
> - **The institution is absent.** A hospital rated on survival figures has a reason to prefer patients who improve its numbers.
>
> A checklist can confirm that you wrote *something* at each step. It cannot confirm that what you wrote is true, complete, or weighed well.

### Conceptual Why + Worked Example

#### The routine and why each step is there

| Step | Ask | Error it blocks | Done when |
| --- | --- | --- | --- |
| 1. **Map** | Who decides? What options, including nothing? Who is affected, including the absent? What is known? | Solving the wrong problem | Facts, value claims and unknowns are separated |
| 2. **Trade-off** | What does each option protect and give up? | Pretending one option is free | Every option has a gain and a loss |
| 3. **Lenses** | What reasons do different moral frameworks see? | Missing a whole kind of reason | Each lens has a verdict and a blind spot |
| 4. **Crux** | Exactly where do the verdicts split? | Arguing past each other | One sentence states the split |
| 5. **Incentives** | What will people here be rewarded for doing? | Assuming good intentions are enough | You can say how the plan could go wrong and who can stop it |
| 6. **Verdict** | What do I choose, and what would change it? | False certainty | Choice, reason, remainder and change condition are stated |

The order matters because each step feeds the next. You cannot weigh a loss for a person you never put on the map. But later steps often reveal missing people or options, so the routine **loops**.

```mermaid
flowchart TD
    M["Step 1: Map the case"] --> T["Step 2: Name the trade-off"]
    T --> L["Step 3: Apply the lenses"]
    L --> C["Step 4: Find the crux"]
    C --> I["Step 5: Test the incentives"]
    I --> V["Step 6: Give a conditional verdict"]
    T -. "an option seems to cost nothing" .-> M
    L -. "a reason points to someone not mapped" .-> M
    C -. "cannot state the split" .-> L
    I -. "new option or new victim appears" .-> M
    V -. "cannot say what would change it" .-> C
```

#### Worked example: cameras on the ward

A hospital manager proposes AI cameras in elderly patients' rooms to detect falls. Video is kept for 30 days. Out of 1,000 patient stays, 40 now end in a serious fall injury. The seller says cameras would reduce this to 25. Many patients have dementia (memory loss that can prevent meaningful consent). The hospital is publicly rated on its number of falls.

**Step 1: Map**

- **Decision-maker:** the manager.
- **Options:** (A) change nothing; (B) cameras in every room, on by default, video stored; (C) alerts only, no stored video, for high-risk patients, with consent from the patient or a representative; (D) more night staff.
- **Stakeholders:** patients, including those who cannot speak for themselves; families; nurses, who would also be filmed; future patients; the hospital; the seller.
- **Claims:** "40 per 1,000" is a factual claim from records. "25 per 1,000" is a factual claim from a party with a conflict of interest. "Safety system" and "surveillance" are loaded words for the same equipment.

*Why:* writing C and D breaks the false choice between "cameras" and "no cameras."

**Step 2: Trade-off**  
B may prevent up to 15 injuries per 1,000 stays ($40 - 25 = 15$), but sends footage of people undressing to whoever can open the archive. C keeps more privacy but may miss falls in patients judged low-risk. A protects privacy and leaves the injuries. D adds human help at a higher cost, money that cannot then be spent elsewhere.

*Why:* privacy here means appropriate information flow. An alert to a nurse and a video to a manager are different flows.

**Step 3: Lenses.** State the reason first, then name the tradition it comes from.

| Plain reason | Tradition | Leans toward | Blind spot |
| --- | --- | --- | --- |
| Fewer injuries is better for everyone affected | Consequentialism | B or C, if the figures hold | Privacy loss is easy to leave unmeasured |
| Patients may not be recorded without proper consent | Deontology (duties and rights) | Against B | Struggles when someone cannot consent and may be hurt |
| A dependent person needs someone who comes and helps | Care ethics | C or D | Can slide into paternalism |
| Could a patient reasonably reject this arrangement? | Contractualism | Rejects stored video, can accept C | Needs a representative for those who cannot take part |

*Why:* the manager has a rule to protect patients and a rule to respect privacy. Both are sound, and neither says which gives way. **Rules alone do not rank themselves.**

**Step 4: Crux.** Use the stipulation test from *Same Facts, Different Verdicts*.

- Stipulate that the seller's figure is certainly true. People still disagree about storing footage of patients who never agreed. That part is a **value disagreement**.
- Now stipulate that no video is ever stored. Much of the objection disappears.

**Crux:** whether preventing injuries justifies *keeping and reusing* footage of people who cannot meaningfully consent. A separate factual question remains: does alert-only detection reduce injuries at all? The seller's figure was not stated to apply to it.

*Why:* better data can settle the factual question but not the value one. Ethical disagreement is not always a factual mistake.

**Step 5: Incentives.** The manager sincerely wants fewer injuries. That does not protect anyone from these:

- A rating based on falls rewards keeping patients in bed, even when walking is good for them (Goodhart's law: a measure used as a target stops measuring well).
- Stored footage can later be used to discipline nurses (function creep).

Safeguards: build the system so it cannot store video; have someone independent check fall records *and* how often patients are confined to bed; let patients or representatives switch it off. The **safeguard cost** is that nobody can replay a fall to learn how it happened.

**Step 6: Conditional verdict**

- **Choice:** trial C with those safeguards.
- **Reason:** it pursues fewer injuries without creating a footage archive.
- **Moral remainder:** some people who decline will be hurt, and those who accept still give up some privacy.
- **What would change my mind:** if serious injuries stay near 40 per 1,000, or nurses start ignoring frequent false alarms, stop the trial and fund D. If storage cannot be disabled, do not install.

### Faded Example

**Loyalty and the water samples.** Jun tests water at a small utility. Tess, who trained him and once defended him when he made a costly error, supervises him. Three times he has seen her retest a failed sample until it passed and record only the pass. The utility's managers are praised for high pass rates.

**Step 1 (filled).** Jun decides what Jun does. Options: stay silent; ask Tess; tell the quality manager; tell the outside regulator. Affected: households, Tess, Jun, coworkers, the utility. Known: three retests seen. Unknown: whether the written procedure allows retests, and whether reasons are logged elsewhere.

**Step 2 (filled).** Reporting protects households and honest records but risks Tess's job, their trust and Jun's own position. Silence protects the relationship and leaves a possible danger hidden.

**Step 3 (half filled).** *Consequences:* unsafe water could make many people ill, so act. Blind spot: may treat Tess as merely a cause of risk.

> [!question] Faded Steps  
> Complete these:
>
> 1. **Step 3:** add two more lenses, each with a verdict and a blind spot.
> 2. **Step 4:** state the crux, separating the factual part from the value part.
> 3. **Step 5:** name one incentive problem and one safeguard.
> 4. **Step 6:** give a conditional verdict.

> [!check]- Answer & Why  
> **Lenses (other choices can be equally good)**
>
> - *Care:* Jun owes Tess a chance to explain, and also owes something to households who depend on the test. Blind spot: the person nearby can crowd out distant strangers.
> - *Contractualism:* households could reasonably reject a practice in which failed results vanish. Blind spot: it does not by itself say which reporting step comes first.
>
> **Crux**
>
> - *Factual:* is this a permitted retest with a recorded reason, or erasing failures?
> - *Value:* if it is erasing, how far may loyalty to a person delay loyalty to the purpose of the job, which is safe water?
>
> *Why separate them:* seeing three retests does not yet show wrongdoing. The threshold of evidence for asking a question is lower than for accusing someone.
>
> **Incentives:** praise for pass rates rewards making failures disappear, so the problem may be structural rather than only Tess's. The quality manager may face the same pressure. Safeguard: every result, pass or fail, is logged automatically and reviewed by someone not rewarded for pass rates.
>
> **Verdict:** Jun writes down dates and what he saw, checks the procedure, and climbs the escalation ladder (smaller steps before larger ones). He can ask Tess the same day if that is unlikely to lead to lost records or retaliation. If current water may be unsafe, he goes to the quality manager at once. He goes to the regulator if the inside channel fails or is part of the problem.
>
> **What would change it:** a procedure that permits these retests, with logged reasons, ends the accusation. Evidence that managers order the retests moves Jun outside sooner.
>
> **Remainder:** even a correct report may cost Tess and damage trust. Staying silent would risk making Jun complicit.

### Boundary Conditions & Failure Modes

#### Completing the steps does not guarantee a sound judgment

Two people can finish all six steps on the ward case. One copies the seller's figure, lists only patients and the hospital, and writes "safety outweighs privacy." The other checks the figure, notices the filmed nurses and states what would reverse the choice. Both have full checklists. The routine **directs your attention**. It does not supply true facts, good weights or honesty.

#### Where to go back when stuck

| What you notice | Return to | Try |
| --- | --- | --- |
| Both options feel unbearable | **Map** | Look for a third option or a time-limited trial |
| One option looks costless | **Map**, then **Trade-off** | Ask who pays, including later and absent people |
| All lenses agree but you feel uneasy | **Map** | Treat the intuition as evidence; look for a missed person or fact |
| "It's just a clash of values" | **Crux** | Change one feature of the case and see whether your verdict moves |
| The argument keeps circling | **Lenses** | Rebuild each side charitably and find the unstated premise |
| The plan works only if everyone behaves well | **Incentives** | Add an independent check or a way to contest |
| Nothing could change your mind | **Verdict**, then **Crux** | Check for motivated reasoning |

#### Limits

- **Incommensurable values** (values with no common unit) cannot be added up. You still choose, and you record what was lost.
- **Deep uncertainty** means you cannot fill in the odds. Do not invent them; ask whether the worst case can be reversed.
- **Time pressure** may force a short pass: options, who bears the worst outcome, what can be undone. Do the full review afterwards.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: the waste pit  
> A town council can put industrial waste in a cheap lined pit or a sealed facility costing $40 million more. The cheap pit has a chance of 5 in 100 of leaking about 60 years from now, causing $1,000 million of damage to drinking water. Assume the sealed facility will not leak. A consultant says: "Discounted at 5% a year, the expected damage is worth under $3 million today. Choose the pit."
>
> Run all six steps from memory.

> [!check]- Answer & Why  
> **Map.** The council decides. Options include the pit, the sealed facility, paying to send waste elsewhere, delaying production, or a pit with a cleanup fund. Affected: today's taxpayers and workers, neighbors, and future residents who have no voice now. The 5 in 100 and $1,000 million are estimates to check.
>
> **Trade-off.** $40 million for present needs against a risk to later water.
>
> **Lenses.**
>
> - *Expected total:* undiscounted expected damage is $\frac{5}{100} \times 1000 = 50$ million, more than 40. The consultant's discounting reverses the result.
> - *Duties and contractualism:* a future resident could reasonably reject bearing a serious risk so that others can save money.
> - *Priority to the worst off:* if the 40 million would meet urgent needs today, that counts for the pit.
>
> **Crux.** Does harm count for much less *because it happens later*? A discount rate can bundle factual matters (such as what the money might earn) with pure time preference, which is a value claim. Make the consultant separate them.
>
> **Incentives.** Council members get credit for savings now and may be gone before any leak. Benefits now, risks later is an accountability gap. Safeguards: independent monitoring wells with public results and cleanup money locked in a separate account.
>
> **Verdict (one defensible answer).** Choose the sealed facility, because the harm is severe, hard to reverse and placed on people who cannot object. The remainder is whatever the $40 million would have done today. I would change my mind if strong evidence put the leak chance near 1 in 1,000 (expected damage $1 million) and cleanup were feasible, or if the extra cost meant cutting something that protects lives now.
>
> *Why this is delicate:* the undiscounted break-even chance is $40 \div 1000 = 4$ in 100. An estimate of 5 barely exceeds it, so expected totals alone are fragile here.

> [!question] Transfer: the essay flag  
> A principal plans to give an automatic zero whenever software flags an essay as machine-written. Suppose that of 1,000 essays, 100 are machine-written. The software flags 90 of those 100, and also wrongly flags 10 of every 100 honest essays. Teachers are overloaded.
>
> 1. How many flagged essays are honest?
> 2. Diagnose the case and give a conditional verdict.
> 3. You reject the automatic zero but cannot say what to do instead. Which step do you revisit?

> [!check]- Answer & Why  
> **1. Count.** There are 900 honest essays, so $900 \times \frac{10}{100} = 90$ are wrongly flagged. With 90 correct flags, that is 180 flags, and **half are honest students**. *Why:* the base rate matters. Catching 90 of 100 does not mean a flagged student is 90 out of 100 likely to have used a machine.
>
> **2. Diagnosis**
>
> - **Map:** the principal decides; options include no tool, automatic zero, or a flag that starts a review. Honest students, classmates, teachers and future students are affected.
> - **Trade-off:** fairness to students who did their own work against the burden of false accusation and the cost of teachers' time.
> - **Lenses:** consequences weigh deterrence against wrongful zeros; duties demand that punishment rest on adequate evidence; care asks what an accusation does to a student's trust; contractualism asks whether a student could reasonably reject a penalty with no hearing.
> - **Crux:** may a school knowingly punish some honest students to deter cheating without overloading teachers?
> - **Incentives:** busy teachers may accept every flag, turning "review" into a rubber stamp. Require evidence beyond the flag, record how often appeals succeed, and check whether false flags fall more heavily on some groups.
> - **Verdict:** a flag may start a conversation but is never sole proof, and students can contest. The remainder is that some cheating goes unpunished and teachers lose time. I would give flags more weight if testing on this school's students showed only about 1 false flag per 1,000 honest essays, though I would keep the right to contest. I would drop the tool if reviews became automatic approval.
>
> **3. Return to Map.** Rejecting one option is not choosing one. Widen the option set, for example with drafts submitted in stages or a short talk about the essay.

### Retention Anchors

**Recall line:** **Map → Trade-off → Lenses → Crux → Incentives → Verdict**, with loops back.

**Decision triggers**

- "Obviously we should..." → map the options and absent people.
- "We just need more data" → run the stipulation test.
- "The policy covers it" → look for a rule conflict or rule gap.
- "Our people mean well" → test the incentives.

**Invariants**

- Doing nothing is an option.
- A lens gives reasons, not votes.
- Every verdict carries a remainder and a change condition.

**Error traps**

- Treating a filled checklist as proof of a good judgment.
- Treating every disagreement as a factual error.
- Expecting a rule to settle its own conflict with another rule.
- Trusting good intentions to prevent systemic harm.
- Writing "it depends" without saying *on what* and *which way*.

**Next:** *Cold Case: Technology*, where you run the routine with less support.
