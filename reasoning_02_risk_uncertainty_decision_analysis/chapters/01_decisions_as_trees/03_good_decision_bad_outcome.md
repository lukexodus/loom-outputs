## Good Decision, Bad Outcome

### Advance Organizer

You can now name **choices, chances and consequences** and draw them as a tree. This unit uses that tree for a new job: **judging a call that has already been made**.

The problem it solves is common. After a storm, a product launch or a policy, people look at what happened and decide whether the person in charge chose well. That shortcut can punish careful people and reward lucky ones.

**Refresher (ch01.it02):** a decision tree has a decision node where someone chooses, chance nodes where events outside their control happen, and a consequence at the end of each path, with the branches at each node covering every case exactly once.

> [!question] Entry Prediction  
> A storm is coming. Two village captains, in two similar riverside villages, get the same warning: in past storms like this, the river flooded the streets 3 times out of 10.
>
> - **Captain A** moves families to the school gym. No flood comes. People complain about the wasted night.
> - **Captain B** tells families to stay home. No flood comes. People praise her calm judgment.
>
> Who made the better decision? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **Captain A**, if we accept that keeping people out of floodwater is worth a rough night.
>
> Both had the same warning and both saw a dry night. The only difference is what they chose. B's families were exposed to a flood that happened to stay away. Her praise came from the chance event, which she did not control.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the wasted night

Captain A evacuated. At dawn the streets are dry, and a councillor says, "That was a bad decision. Nothing happened."

At the time she chose, she knew three things:

- A storm warning had been issued.
- The river was already rising.
- In 3 of 10 past storms like this, the streets flooded.

At midnight, after the families had moved, the rain upstream stopped. Nobody could have known that when she chose.

#### Representational: the tree she could have drawn

In this diagram, the rectangle marked "Decision" is her choice, circles are chance events, and rounded boxes are consequences.

```mermaid
flowchart LR
    I["KNOWN BEFORE CHOOSING<br/>Storm warning<br/>River rising<br/>Flooded in 3 of 10 similar storms"] -.-> D
    D["Decision:<br/>what to do tonight?"]
    D -->|Evacuate| C1(("Flood?"))
    D -->|Stay| C2(("Flood?"))
    C1 -->|"Yes: 3 of 10"| L1(["Families safe,<br/>rough night"])
    C1 -->|"No: 7 of 10"| L2(["Rough night,<br/>no flood"])
    C2 -->|"Yes: 3 of 10"| L3(["Families caught<br/>in floodwater"])
    C2 -->|"No: 7 of 10"| L4(["Normal night<br/>at home"])
```

The midnight change in the rain appears nowhere in the information box. It arrived too late to be part of the decision.

#### Worked example: judging her call in five steps

| Step | What you do | Result here | Why this step matters |
| --- | --- | --- | --- |
| 1 | **Cover the ending.** Set aside what happened. | Ignore the dry streets for now. | Once you know the ending, it pulls your judgment toward it. |
| 2 | **List what was available then.** | Warning, rising river, 3 of 10 record. | She could only choose using these. |
| 3 | **Draw the tree from that list.** | The tree above. | It shows the paths that did not happen next to the one that did. |
| 4 | **Judge the choice against the tree.** | Evacuating was sound. | Staying leaves families in floodwater in 3 of 10 such storms. Evacuating trades that for a rough night. |
| 5 | **Uncover the ending and rate it separately.** | A rough night that turned out unneeded. | The result still matters to the families. It just answers a different question. |

Step 4 contains a **value judgment**: that people caught in floodwater are far worse than a lost night's sleep. State it openly, so others can see it and challenge it.

#### Faded example: your turn

Carlo's laptop has started making clicking noises. A repair technician tells him that of 10 drives making this noise, about 4 fail within a month. His only copy of his thesis is on it. Copying it to another drive would take ten minutes. He skips it. A month later the laptop still works, and he says, "See? Good call."

Steps 1 and 2 are done: set aside the working laptop; he knew about the noise, the 4 in 10 record, the single copy and the ten-minute fix.

> [!question] Faded Step  
> Complete steps 3 to 5. Describe the tree, rate the decision, then rate the outcome.

> [!check]- Answer & Why  
> **Step 3:** One decision node (copy or skip). After each, a chance node (drive fails or survives). The four consequences are: ten minutes spent and thesis safe (copy, fails); ten minutes spent with no failure (copy, survives); thesis lost (skip, fails); nothing spent or lost (skip, survives).
>
> **Step 4:** **Bad decision.** To save ten minutes, he accepted losing his thesis in about 4 of 10 such cases.
>
> **Step 5:** **Good outcome.** He lost nothing.
>
> **Why:** the surviving drive was the chance event's doing. It adds nothing in favor of his choice.

#### Abstract: the rule

| Term | Plain meaning | Question it answers | Settled when? |
| --- | --- | --- | --- |
| **Information available at the time** | What the decider knew, or could reasonably have found out, before choosing | What could go into the tree? | At the moment of choosing |
| **Decision quality** | How well the choice fitted the tree built from that information | Was this a sensible call? | At the moment of choosing |
| **Outcome quality** | How good the consequence actually reached was | Did things turn out well? | After the chance events |

**The invariant:** judge the choice with the tree that could have been drawn then, whichever consequence actually happened.

---

### First-Principles Mechanism & Misconceptions

#### Why the ending cannot settle it

Between your choice and your result sits at least one chance node. That has two effects:

1. **One choice can lead to different results.** Evacuating can end in a night that saved people or a night that was not needed.
2. **Different choices can lead to results that look alike.** Evacuating and staying can both end with everyone unharmed.

So seeing one result does not tell you how good the choice behind it was. It also feels more informative than it is: the path that happened is vivid, while the others leave nothing to look at.

Experiments by Baron and Hershey (1988) found that people tended to rate the same decision, made on the same information, as worse when it was followed by a bad result.

#### Predict → Refute → Repair

> [!question] Predict  
> A patient has serious, lasting pain. A surgeon recommends an operation that, for patients like this one, goes well 99 times out of 100. The patient agrees and suffers the rare serious complication. Someone says, "The complication proves they should not have operated." Do you agree?

> [!check]- Answer & Why  
> **No.** The complication shows that the outcome was bad. It does not show that the decision was.
>
> **Refute:** picture 100 such patients, each with the same information and the same recommendation. If results decided quality, the identical call would be "good" for 99 and "bad" for 1. Nothing about the choosing differed.
>
> **Repair:** treat the bad result as a reason to **review the tree**, not as the verdict. Was the 99 in 100 figure right for this patient? Was there a test that should have been done? Was another treatment open?

#### Where the rule stops

- **"I didn't know" is not always a defense.** If a warning was one phone call away and the stakes justified the call, it counts as available.
- **Later knowledge does not count.** A fact that appeared after the choice cannot be added to the tree.
- **A bad result can expose a bad decision.** A review may find an ignored warning. The decision was then poor from the moment it was made; the result only prompted you to look.
- **Feeling sure is not evidence.** A confident decider with a thin tree has still decided poorly.
- **A sound call offers no promise.** It can suit nights like this one and still leave you worse off on this particular night.

A practical habit: **write down your information and reason before the result arrives.** Memory tends to drift toward the ending.

---

### Contrasting Cases

The two qualities vary separately, so there are four combinations.

|  | **Good outcome** | **Bad outcome** |
| --- | --- | --- |
| **Good decision** | A vendor hears rain is likely, covers her goods, and rain comes. Her stock stays dry. | A team tests an update and prepares a quick way to undo it. A rare fault still takes the site down for ten minutes. |
| **Bad decision** | A rider skips his helmet and arrives unhurt. | A team releases an untested update with no way to undo it. The site is down all weekend. |

Look at the bottom right. The bad result matches the bad decision, but it is not the **reason** the decision was bad. Skipping tests was already poor before anything broke.

#### Example and non-example of a review

| Proper review | Non-example |
| --- | --- |
| "The record showed flooding in 3 of 10 similar storms and the river was rising, so moving families was sound." | "The river never rose, so moving families was a mistake." |
| Uses information from before the choice. | Uses only the ending. |
| Would read the same whether or not it flooded. | Would flip if it had flooded. |

A quick test: **would your verdict on the choice survive a different ending?**

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> In your own words, why can't a single result tell you whether a decision was good?

> [!check]- Answer & Why  
> A chance event sits between the choice and the result. The same choice can produce good or bad results, and different choices can produce similar ones. The quality of the choice depends on what could be known when it was made, which the result does not change.

> [!question] 2. Discrimination  
> A shop ordered holiday stock. For each statement, say what it is judging, or what is wrong with it.
>
> a. "The order lost money."  
> b. "They never asked for the supplier's delivery record, which was one email away."  
> c. "They should have allowed for the port strike, which was announced, with no earlier warning, a week after they ordered."  
> d. "It sold out, so it was a smart order."

> [!check]- Answer & Why  
> a. **Outcome quality.** It reports where things ended up.  
> b. **Decision quality.** Useful information was reasonably available and was not gathered.  
> c. **Invalid.** It adds information that did not exist when they chose.  
> d. **Invalid.** It uses a good outcome as proof of a good decision. You would need to know what they knew when ordering.

> [!question] 3. Novel transfer: a policy risk memo  
> A health officer saw dengue cases rising. Records showed that in 6 of 10 past seasons with a similar rise, an outbreak followed. Ordering supplies after an outbreak began would take three weeks. She ordered ₱2 million of supplies early.
>
> An audit memo says: "No outbreak occurred and the supplies went unused. A mosquito-control drive, announced three weeks after the order, kept cases low. Her judgment was poor."
>
> Evaluate the memo. Describe the tree, give your verdict and name one finding that could change it.

> [!check]- Answer & Why  
> **The memo's errors:** "no outbreak" and "unused" describe the outcome. The control drive is later information, assuming she had no way to learn of it beforehand.
>
> **Tree:** order early or wait; then outbreak (6 of 10) or no outbreak (4 of 10). The consequences are: supplies ready (order, outbreak); money tied up in unused supplies (order, none); patients waiting on late supplies (wait, outbreak); money kept (wait, none).
>
> **Verdict:** ordering early looks **sound**, if delayed supplies would seriously harm patients and that harm outweighs the cost of unused stock. The memo's facts do not show poor judgment.
>
> **What could change it:** she could easily have learned of the planned drive; a smaller or returnable order was open and would have met the need; the rise in cases was a known counting error; or the unused supplies were bound to expire and she had not checked. Each concerns what was available when she chose.

> [!question] 4. Spiral link (ch01.it01)  
> Using **choice**, **chance event** and **consequence**: which do you judge for decision quality, and which for outcome quality? What does each depend on?

> [!check]- Answer & Why  
> **Decision quality** judges the **choice**, set against the possible chance events and consequences that could be foreseen.
>
> **Outcome quality** judges the **consequence actually reached**. It depends on both your choice and the chance event. You control only the first, so the consequence cannot be read as a pure score of your choosing.

---

### Retention Anchors

**Primitives**

- **Information available:** what was known or reasonably findable before choosing.
- **Decision quality:** the fit between the choice and the tree built from that information.
- **Outcome quality:** how good the reached consequence was.

**Causal edges**

- Information available → the tree that can be drawn → the basis for judging the choice.
- Choice + chance event → consequence → outcome quality.
- Bad outcome → reason to review → not proof of a bad decision.

**Refuted misconceptions**

- "It went badly, so the choice was bad." A sound choice can meet an unlucky chance event.
- "It went well, so the choice was good." A poor choice can be rescued by luck.
- "I didn't know, so I'm in the clear." Not if you could reasonably have found out.

**One line to keep:** cover the ending, draw the tree from what could be known then, judge the choice, and only then look at what happened.
