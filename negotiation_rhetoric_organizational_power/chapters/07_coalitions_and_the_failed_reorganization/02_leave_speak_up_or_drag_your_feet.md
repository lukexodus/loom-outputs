## Leave, Speak Up, or Drag Your Feet

### Advance Organizer

You can already map who holds formal authority, who has informal influence, and who depends on whom. The last unit, on the reorganization that moved every box and changed nothing, showed that a new org chart can redraw reporting lines while behaviour stays where it was.

This unit answers the next question: **when a change costs a group something, what will that group do?**

One refresher: your **BATNA** (best alternative to a negotiated agreement) is the best you can do if you don't reach a deal with the other side. An employee facing an unwelcome change has one too, such as another job, a transfer or retirement.

All organizations and figures below are invented for teaching.

> [!question] Entry Prediction  
> Baybridge Medical Supply reorganizes its regional teams into product-line teams. Two weeks later the operations chief writes:
>
> *"Sales has raised many objections. The warehouse leads and regulatory specialists have raised none, so we consider them on board. We will focus our effort on Sales."*
>
| Group | What the change costs them | Other jobs available | Other facts |
| --- | --- | --- | --- |
| Sales reps | Long-held clients | Few | The director holds open Q&As and has revised plans before |
| Warehouse leads | A new scan step that slows every shift | Few | Nobody checks *when* scans happen; two past complaints went nowhere |
| Regulatory specialists | Product managers can now overrule their timing | Many | Leadership has said the design is final |
>
> What will each group do? Which should worry the chief? Commit to an answer before reading on.

> [!check]- Answer & Why  
> Expect Sales to **keep arguing**, the warehouse leads to **quietly skip or fake the new step**, and the specialists to **start leaving**. The two silent groups deserve at least as much worry as Sales. Their silence comes from doubting that speaking will help, which says nothing about whether they accept the change.

### Intuition to Formalism (Concreteness Fading)

#### Three new terms

| Term | Plain meaning | Looks like |
| --- | --- | --- |
| **Exit** | Leaving the relationship | Resigning, transferring out, switching supplier, cancelling |
| **Voice** | Openly trying to change the decision | A complaint, a counterproposal, an open refusal |
| **Quiet noncompliance** | Staying, not objecting openly, and not really doing what the change requires | Delays, workarounds, keeping the old spreadsheet, box-ticking |

"Exit" and "voice" come from the economist Albert Hirschman's *Exit, Voice, and Loyalty* (1970). "Quiet noncompliance" is this course's label for behaviour often called foot-dragging.

#### Worked example: Baybridge

Ask the same questions of every group:

1. **Stake:** what does the change cost them?
2. **Outside option:** can they do better elsewhere, after the trouble of moving?
3. **Speaking:** is it safe, and could it work?
4. **Visibility:** if they didn't cooperate, would anyone notice, and would it cost them?

**Sales reps**

1. They lose clients, so the stake is high.
2. Few jobs elsewhere, so leaving is unattractive.
3. The director has revised plans before, so arguing has a real chance.
4. Prediction: **voice**. They cannot easily go, and speaking may get them something.

**Warehouse leads**

1. Every shift gets slower.
2. Few jobs elsewhere.
3. Two complaints went nowhere, so speaking looks pointless.
4. Scan timing is unchecked, so a shortcut is nearly free.
5. Prediction: **quiet noncompliance**, for example scanning everything in one batch at the end of the shift.

**Regulatory specialists**

1. They lose control over timing, which may also threaten how they see themselves as the safeguard.
2. Many jobs elsewhere.
3. "The design is final" closes the door.
4. Prediction: **exit**. Leaving protects their stake better than arguing or staying.

The new chart gave managers *formal authority* over the warehouse step. The leads still control how it is actually done, and the managers depend on them.

#### The same logic as a picture

```mermaid
flowchart TD
    A{"Does the change cost the group<br/>something it cares about?"}
    A -- No --> B["Goes along<br/>Silence can be real acceptance"]
    A -- Yes --> C{"Is an outside option better<br/>than staying, after moving costs?"}
    C -- Yes --> D{"Is speaking safe<br/>and likely to work?"}
    D -- Yes --> E["Voice, backed by a real option to leave<br/>Exit if it fails"]
    D -- No --> F["Exit"]
    C -- No --> G{"Is speaking safe<br/>and likely to work?"}
    G -- Yes --> H["Voice"]
    G -- No --> I{"Would noncooperation be<br/>noticed and punished?"}
    H -. "voice fails" .-> I
    I -- "Unlikely" --> J["Quiet noncompliance"]
    I -- "Likely" --> K["Grudging compliance<br/>Silent, but not accepting"]
```

#### The abstract rule

**Predict a group's response from its stake, its outside options and the visibility of non-cooperation. Then check whether speaking up is safe and worthwhile.**

Each response rests on a rough comparison.

**Exit** becomes tempting when

$$
B - m > s
$$

where $B$ is the value of the best alternative, $m$ is the cost of moving and $s$ is the value of staying under the change.

**Voice** becomes tempting when

$$
q \times G > R
$$

where $q$ is the chance that speaking changes the outcome, $G$ is the gain if it does and $R$ is the expected cost of speaking.

**Quiet noncompliance** becomes tempting when

$$
L > p \times F
$$

where $L$ is what full cooperation costs the person, $p$ is the chance a lapse is noticed and $F$ is the penalty if it is.

Suppose the scan step costs a warehouse lead 6 value points a day and the penalty for skipping it is 200. If lapses are noticed 1 day in 100, the weighted cost of skipping is $0.01 \times 200 = 2$. Since $6 > 2$, skipping pays. If lapses are noticed 90 days in 100, the cost is $0.9 \times 200 = 180$, and skipping stops paying.

These comparisons are a thinking aid. You will rarely have exact numbers, but you can usually tell which side is larger.

#### Faded example

> [!question] Finish the diagnosis  
> A print shop requires supervisors to enter job times in a new app.
>
> - **Stake (done):** 25 extra minutes per shift, and slow jobs become exposed. High.
> - **Outside option (done):** it is the only print shop in the area. Weak.
> - **Speaking (your turn):** the manager announced, "This is not up for discussion."
> - **Visibility (your turn):** the office checks that a time was entered, never whether it is accurate.
>
> Predict the response, say what management's report will show, and name one change that would alter your prediction.

> [!check]- Answer & Why  
> Speaking looks pointless or risky, and false entries are unlikely to be noticed. Predict **quiet noncompliance**: rounded or invented times.
>
> The report may show every entry completed, because completion is a proxy metric that can be gamed. Spot-checks against machine records would raise $p$ and push toward grudging compliance. A channel that visibly fixes complaints would raise $q$ and make voice more likely. Spot-checks change behaviour without creating acceptance; only reducing the stake addresses the cost itself.

### First-Principles Mechanism & Misconceptions

#### Why the model works

A group that loses something looks for the cheapest way to protect it. Leaving removes the cost, arguing tries to change it, and quietly not cooperating avoids it in practice. Which is cheapest depends on what else the group has, how much is at risk and who is watching.

This is also why a better-argued memo often fails. A clear case for product-line teams does not return a rep's clients or shorten a lead's shift. Where the conclusion threatens someone's identity, motivated reasoning makes them test it much harder. Reasons help when they answer the stake or come with a change to it.

#### Misconception 1: "Silence means acceptance"

> [!question] Predict  
> A new procedure draws no complaints for a month. List the situations that could produce this.

> [!check]- Answer & Why  
> **Refute:** at least four can. The group accepts it; it is complying grudgingly; it is quietly working around it; or its members are arranging to leave.
>
> **Repair:** treat silence as an *observation* and acceptance as an *inference* with rivals. Then look for evidence that separates them.

| Rival explanation | Evidence that helps separate it |
| --- | --- |
| Real acceptance | Work is done the new way, including where nobody checks |
| Grudging compliance | Compliance drops when checks relax; private or anonymous answers are negative |
| Quiet noncompliance | Old tools still in use; sampled records don't match reality |
| Exit | Transfer requests or resignations rise in that group |

#### Misconception 2: "Open complaint is the most damaging response"

> [!question] Predict  
> Rank voice, exit and quiet noncompliance by the harm each does to a reorganization.

> [!check]- Answer & Why  
> **Refute:** there is no fixed ranking, and voice is often the *easiest* to deal with. It arrives early, names the problem and can reveal interests you can trade on. Exit can remove skills that are hard to replace. Quiet noncompliance can hollow out a change while reports look healthy.
>
> **Repair:** judge damage by how much you **depend** on the group, how easily it can be **substituted** and how long the response stays **undetected**. Voice can still be very damaging, for instance when it is public and frightens customers.

#### Boundary conditions

- **Responses move and mix.** Ignored voice can turn into quiet noncompliance or exit. A person can complain while job-hunting.
- **Groups are not uniform.** Those with the best options may leave first. A quieter room afterwards can mean the strongest objectors are gone.
- **A threat to leave needs credibility.** Exit strengthens voice only if the other side believes the alternative is real.
- **Stake is more than money.** Duty, pride and loyalty to colleagues count. A nurse may follow an unchecked safety step because skipping it would violate her own standards.
- **Trades do not erase conflict.** A redesign may create joint value by cutting scan time in exchange for stricter timing. Who absorbs the remaining cost is still contested.

### Contrasting Cases

| Case | Key conditions | Response | What to notice |
| --- | --- | --- | --- |
| **Deadlocked deal:** a supermarket moves a bakery's payment from 30 to 90 days | The bakery has another buyer waiting | Voice ("30 days or we stop"), then exit | The alternative gives the demand its force |
| **Message blunder:** a software firm announces an "exciting update" that raises price and removes a feature | Some customers can switch easily; others have years of data locked in | Easy switchers cancel; locked-in users complain loudly | Loudness may signal being stuck, and upbeat framing leaves the cost unchanged |
| **Franchise rollout:** head office requires a low-margin promotion | Owners are tied by contract, have no say and are rarely inspected | Quiet noncompliance ("sold out today") | Contract authority does not guarantee behaviour |
| **Non-example:** payroll says nothing about a sales territory change | It costs payroll nothing | Acceptance or indifference | Some silence really is harmless |
| **Non-example:** clerks make errors in new software, then improve after training | They were trying but lacked skill | Not quiet noncompliance | *Can't* and *won't* look alike in an error report |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the three main inputs to the prediction and say how each affects the response. What extra condition governs voice?

> [!check]- Answer & Why  
> **Stake** determines whether there is reason to act and how much effort is worth it. **Outside options** determine whether leaving is attractive and whether a threat to leave carries leverage. **Visibility** determines how costly quiet noncompliance is. Voice also requires that speaking be reasonably **safe** and have some chance of **working**.

> [!question] 2. Discrimination  
> Classify each.
>
> - **A.** A team fills the new system with placeholder entries and keeps working from the old paper log, saying nothing.
> - **B.** A lead emails the director: "We will not adopt this until the handover step is fixed."
> - **C.** A designer resigns, leaving a warm farewell note that gives no reason.
> - **D.** Staff ask how to use a new screen and use it correctly once shown.

> [!check]- Answer & Why
>
> - **A: quiet noncompliance.** The required work is avoided and no objection is raised.
> - **B: voice.** It is noncompliance, but openly declared and aimed at changing the decision.
> - **C: exit.** She left. The note does not show *why*, so linking it to the change would need more evidence.
> - **D: none of the three.** This is learning. Nothing suggests an attempt to leave, contest or evade.

> [!question] 3. Novel transfer  
> A clinic chain makes a structured digital note form compulsory. Its executive memo says: *"Nurses have concerns. Specialists and billing clerks are aligned, having raised none."*
>
> - **Specialists:** an extra hour a day; a rival is recruiting them; told the form is final.
> - **Nurses:** 20 extra minutes; the only employer in town for them; charts audited nightly; a nursing committee has changed forms before.
> - **Billing clerks:** must log every missing item in a new register; few other jobs; nobody reads the register; earlier complaints were ignored.
>
> Diagnose each group, identify the memo's error and name one piece of evidence to collect.

> [!check]- Answer & Why
>
> - **Specialists: exit.** The stake is high, a better option exists and speaking is closed off.
> - **Nurses: voice.** Leaving is poor and speaking has worked before. If it fails, nightly audits make grudging compliance likelier than evasion.
> - **Billing clerks: quiet noncompliance.** Leaving is poor, speaking seems useless and skipping the register is unlikely to be noticed.
>
> **Error:** the memo infers alignment from no complaints. **Evidence:** compare a sample of charts with the register to see whether missing items were logged, or track specialist notice and transfer requests. Either can separate the rival explanations. Predictions remain estimates until checked.

> [!question] 4. Spiral link: BATNA and self-serving conclusions  
> The director who designed the reorganization concludes, "No complaints, so my design works." Why might she accept this too easily? Separately, what happens to a group's voice if its BATNA improves?

> [!check]- Answer & Why  
> The conclusion is about her own judgment and it flatters her, so motivated reasoning may lead her to accept it with little testing. She should ask what evidence she would demand if the same silence followed a rival's design.
>
> A better BATNA raises the group's reservation point, the least it will put up with before leaving. If the director knows the alternative is real, the group's voice gains leverage. It also makes exit likelier if voice fails or is never tried.

### Retention Anchors

**Primitives**

- **Exit:** leave.
- **Voice:** openly try to change it.
- **Quiet noncompliance:** stay, don't object openly, don't really do it.

**Causal edges**

- Higher stake → more reason to act.
- Better outside option → exit more attractive, and voice stronger if the option is believed.
- Safe, effective channel → voice more likely.
- Lower visibility → quiet noncompliance cheaper.
- Ignored voice → higher risk of exit or evasion.

**Refuted**

- ~~Silence means acceptance.~~ Silence fits several explanations; test them.
- ~~Open complaint is the most damaging response.~~ Damage depends on dependence, substitutability and time undetected.
- ~~A new chart or a better argument secures behaviour.~~ Check who controls the work and what it costs them.

**One-line model:** *What do they lose, where else can they go, and who would know? Then ask whether speaking is worth it.*

**Next:** *Counting to Enough* asks how much support a change needs when different groups respond differently.
