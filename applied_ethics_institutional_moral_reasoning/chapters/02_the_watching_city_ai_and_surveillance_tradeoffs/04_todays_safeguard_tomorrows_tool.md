## Today's Safeguard, Tomorrow's Tool

[Inference] **This label covers the whole unit.** It mixes sourced real events (cited), invented teaching cases, and my own reasoning about how systems spread.

### Advance Organizer

You are in **The Watching City**, the chapter on surveillance trade-offs. So far you have asked what a camera does to different people, and where to set the point at which it raises an alarm. Now you add **time**: who will use this system later, and for what?

You need three ideas before starting:

- **How Organizations Steer People:** roles, rules, incentives (what gets rewarded or penalized) and accountability (who must answer for a choice) shape what staff do.
- **The Dial Is a Moral Choice:** where you set an alarm's trigger point decides who bears the false alarms and who bears the missed cases.
- **Privacy as appropriate flow:** information shared for one reason, with one audience, can be wrongly moved to another.

We need the third idea first because this unit is about information that **moves**.

---

### A Hard Case First (invented)

The city of Marlow has a car theft problem. It proposes 20 cameras that read license plates and raise an alert when a stolen car passes. Victims would get their cars back, and some need them to reach work.

The cameras record about 50,000 plates a day, and about 25 belong to stolen cars:

$$
50{,}000 - 25 = 49{,}975
$$

So 49,975 daily records concern cars nobody was looking for. Records are kept for a year, and a written rule says: **"Use only to find stolen cars."**

> [!question] Entry Prediction  
> Assume everyone who votes for this is sincere. Five years later, which is possible?  
> (a) The cameras can only ever serve car theft.  
> (b) They serve other uses only if someone breaks the rule.  
> (c) They serve other uses even if nobody breaks any rule.
>
> Commit to an answer and name one way it could happen.

> [!check]- Answer & Why  
> **(c) is possible, and it is the path people most often miss.** The council can rewrite its own rule. A new mayor can have new priorities. A different law may already allow another office to request the records.
>
> (b) can happen too, but it is not the only route. (a) treats the founders' intention as if it were built into the machine. A camera records plates whatever its buyers had in mind.

---

### Intuition to Formalism

#### Step 1: Watch the system travel

[Speculation] Here is one way Marlow's story could run. It is a simulation, not a forecast.

| Step | New use | Who pushes, and why | Who bears the cost | How hard to undo? |
| --- | --- | --- | --- | --- |
| 0 | Find stolen cars | Police, to reduce theft | Every driver is recorded | Easy: switch off and delete |
| 1 | Collect unpaid fines | Finance office, budget is short | Drivers in debt, especially those who cannot pay | Costly: the budget now counts on the money |
| 2 | Check where school families live | New mayor promised to stop address cheating | Families, including honest ones | Costly: families have already been tracked |
| 3 | List cars near a protest | Police, after a disturbance | Protesters and passers-by | Very hard: copies of the list now sit elsewhere |
| 4 | A company runs it, paid per match | City wants lower costs | Anyone wrongly matched | Costly: contracts, staff and copies are in place |

Look at step 4. [Inference] A company paid per match has a reason to set the alert trigger looser. That can mean more matches and also more false alarms, which drivers must deal with. This is your "dial" again, now turned by a new incentive.

```mermaid
flowchart TD
    S0["0. Find stolen cars"] -->|"budget runs short"| S1["1. Collect unpaid fines"]
    S1 -->|"new mayor, new promise"| S2["2. Check school addresses"]
    S2 -->|"disturbance at a protest"| S3["3. List cars near protests"]
    S3 -->|"city cuts costs"| S4["4. Company paid per match"]
    S1 -->|"fine money enters budget"| D["City depends on cameras"]
    D --> H["Switching off now means budget cuts"]
    classDef hard stroke-width:4px,stroke-dasharray:6 3
    class S3,D,H hard
```

*Thick dashed boxes mark places that are especially hard to back out of. The side branch shows how one new use can lock in the whole system.*

#### Step 2: Name the first pattern

What you just watched is **function creep**: a system, or the information it holds, comes to serve purposes beyond the one used to justify it.

The test is to ask: **"Was this use part of the reason people accepted the system?"**

> [!question] Checkpoint 1  
> Marlow adds 10 more cameras, still used only to find stolen cars. Is that function creep?

> [!check]- Answer & Why  
> **No.** The system grew, but its purpose did not change. Growth still matters, because more drivers are recorded. It also leaves more information lying ready for a later new use. Keep "bigger" and "used for something new" separate.

#### Step 3: Name the second pattern

**Reversibility** is how fully, and at what cost, a step can be undone.

Ask: **"If we regret this next year, what must we do, and what stays done anyway?"**

- **Easy:** change a setting, and little harm has occurred.
- **Costly:** cancel a contract, replace lost income, retrain staff.
- **Practically one-way:** copies have spread, or people have already been harmed. You can stop the next harm without erasing the last one.

> [!question] Checkpoint 2  
> Marlow unplugs every camera after step 3. Has it reversed step 3?

> [!check]- Answer & Why  
> **Only partly.** New recording stops. The protest list may still exist elsewhere, and someone who was questioned because of it has still been questioned. Some protesters may also stay home next time (the chilling effect). Turning off the source does not call back what has already flowed.

#### Step 4: Name the third pattern

**Power asymmetry** is a large gap between parties in what they can see, decide or undo.

Ask three questions:

1. Who can see whom?
2. Who can change the rule?
3. Who can refuse, challenge or leave?

In Marlow, officials can search a resident's movements. [Inference] A resident is unlikely to know who searched, and cannot drive through town while opting out. That weakens both meaningful consent and accountability.

> [!question] Checkpoint 3  
> Marlow publishes its camera rule on its website. Does that remove the power asymmetry?

> [!check]- Answer & Why  
> **No, though it helps.** Residents can now see the rule. They still may not see actual searches, change the rule, or avoid the cameras. Knowing about a system is different from having power over it.

---

### The Abstract Rule

> When information or equipment already exists, a new use is often cheap. Ask who holds it now, what rewards them for using it, who can stop them, and what could not be undone.

Run it as four moves:

1. **Start:** what purpose justified the system?
2. **Change the holder or incentive:** who arrives, and what do they want?
3. **Add the next use:** what information now flows somewhere new?
4. **Mark the lock-in:** what becomes hard to undo, and for whom?

#### Faded Example (invented): smart water meters

A city installs meters that report water use every hour, to find leaks. During a drought, it begins using them to fine people who water lawns at banned times.

> [!question] Your turn  
> Supply step 2: a plausible new holder or incentive, the next use, who bears the cost, what is hard to undo, and where the power gap lies.

> [!check]- Answer & Why  
> [Speculation] One strong answer:
>
> - **Holder and incentive:** a housing office is under pressure to find overcrowded flats.
> - **Next use:** it treats high water use as a sign of how many people live there.
> - **Cost:** large families, people with medical needs, and anyone wrongly flagged. Water use is a *proxy measure*, a stand-in that can mislead.
> - **Hard to undo:** a family forced to move may not get its home back.
> - **Power gap:** the office sees hourly patterns, while residents may not know they are being checked and cannot easily refuse running water.
>
> Other answers work if each link has a cause: someone, wanting something, using information that already exists.

---

### First-Principles Mechanism & Misconceptions

#### Why does creep happen?

[Inference] Several forces can combine, without any villain:

- **The costly part is already paid.** At 50,000 records a day, Marlow collects $50{,}000 \times 365 = 18{,}250{,}000$ records a year. Asking a new question of them takes little extra.
- **People change.** Those who made the promise may not be those holding the system later.
- **Each step looks small.** It gets compared with the last step, not with the original promise.
- **Gains and costs land on different people.** The office that benefits has access. Those burdened are often scattered outsiders.
- **Dependence grows.** Budgets and jobs begin to rest on the new use.

#### Misconception 1: "Good intentions keep a system to its purpose"

**Predict:** A government builds a COVID contact-tracing tool and says it is only for tracing. Will it stay that way?

**Refute:** Singapore launched its TraceTogether app in March 2020. Despite earlier assurances, the government later admitted police could access the data for criminal investigations, and had already done so in a murder case. The government stated: "We acknowledge our error" in not saying that an existing criminal procedure law still applied to the data. It then amended the law to limit police use to seven classes of serious offences. [Feb 16, 2021 +2](https://lkyspp.nus.edu.sg/gia/article/tracetogether-questions-of-data-and-privacy)

**Repair:** A stated purpose tells you what people announced. To predict use, also ask who else has the power to request the data.

Notice that the story did not only move outward. Public objection led to a **narrower** rule, so some steps can be pulled back. The new law still allowed police use for those serious offences, which the original assurance had not mentioned.

#### Misconception 2: "A written rule is enough"

**Predict:** A country has a law controlling covert surveillance. Can that law alone prevent misuse?

**Refute:** In 2008, Poole Borough Council in England suspected a family of giving a false address to get a school place. It used surveillance powers, and a tribunal later ruled that this use of anti-terror surveillance powers was unlawful. The watching lasted from 10 February to 3 March 2008, and the family was told only after it ended. At the time of the 2010 ruling, the council's own officials could approve such operations. [LoginSubscribe Now +2](https://www.solicitorsjournal.com/sjarticle/council-slammed-over-use-of-surveillance-powers)

The correction was real: the council apologised and said it would stop using those powers for school place investigations. A 2012 Act also required local authorities to get a magistrate's approval for covert techniques. Neither could undo three weeks of watching. [localgovernmentlawyer](https://localgovernmentlawyer.co.uk/governance/314-governance-a-risk-articles/3291-local-authority-loses-school-catchment-surveillance-case)[panopticonblog](https://panopticonblog.com/tag/ripa/page/2)

**Repair:** A rule needs someone able and motivated to enforce it, preferably **before** the harm, and preferably someone outside the group that wants the information.

#### What can slow creep?

[Inference] None of these guarantees safety, but each targets a cause:

| Safeguard | What it targets |
| --- | --- |
| Delete non-matching records quickly | Removes the stock that makes new uses cheap |
| Require outside approval for any new use | Narrows the power gap |
| Set an expiry date, so the system stops unless renewed | Forces the purpose to be argued again |
| Publish a log of who searched and why | Supports accountability |
| Ban pay per match | Removes a reward for over-flagging |

#### Where the rule stops

Creep is a **risk**, not a certainty. A new use is also not automatically wrong. Suppose police ask to use Marlow's cameras to find a kidnapped child. That is a new purpose and a powerful reason.

Two residents could agree on every fact and every forecast, yet disagree about how much privacy to give up for that child. This is a **value disagreement**, and better data alone will not settle it. Saying yes may still leave a moral remainder: something of value was given up, even for a good reason.

---

### Contrasting Cases (all invented)

|  | Hospital location tags | Office door badges | Fire alarm upgrade |
| --- | --- | --- | --- |
| Original purpose | Find patients who wander | Count who is inside during a fire | Detect smoke |
| What changes | Managers use staff tags to time breaks | Bosses rank attendance before job cuts | Faster sensors cover a new wing |
| Function creep? | **Yes:** new purpose, new people judged | **Yes:** safety record becomes job evidence | **No:** same purpose, wider reach |
| Hard to undo? | Discipline already recorded | Jobs already lost | [Inference] Usually easier: no new use of personal information |
| Power gap | Staff may be unable to refuse the tag | Employer controls both records and jobs | Little change in this case |

The first two share a structure even though the settings differ. The third is bigger and newer technology, but neither of those makes it creep.

---

### Exit Check (answer before opening)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a well-meant system can end up serving a new purpose. Give at least three causes.

> [!check]- Answer & Why  
> Any three: new uses are cheap once the system exists; holders and incentives change; small steps escape notice; those who gain have more control than those who pay; dependence makes removal costly; rules can be changed or other rules may already apply.
>
> A strong answer does not require a bad person. If yours did, test it against a sincere official facing a budget shortfall.

> [!question] 2. Discrimination  
> A school library records borrowing to track overdue books.  
> **A:** It now also tracks overdue laptops.  
> **B:** It now sends staff the names of students who borrow books on certain health topics.  
> Which is the more serious departure from purpose, and which is harder to undo?

> [!check]- Answer & Why  
> **B on both counts.** A adds a new item but keeps the purpose of getting loans returned. B turns a loan record into a way of watching students' private concerns. Once staff have learned something sensitive, deleting the list cannot make them forget it. Students may also stop borrowing what they need.

> [!question] 3. Novel transfer  
> A hospital takes a blood sample from every newborn to test for treatable diseases. It proposes keeping all samples indefinitely "in case they prove useful". Simulate two later steps, mark what is hard to undo, and name the power gap.

> [!check]- Answer & Why  
> [Speculation] One path:
>
> 1. A research company pays for access, and the hospital, short of money, agrees.
> 2. Police ask to match a crime-scene sample against the stored blood, to identify a suspect through a relative.
>
> **Hard to undo:** shared samples or genetic results may be copied, and a family cannot replace its genes the way it replaces a password.
>
> **Power gap:** newborns cannot consent; parents may not know samples are kept; the hospital controls access.
>
> **Trade-off:** research could save lives, so "never keep anything" has a real cost. Possible safeguards include clear parental choice, a deletion date, outside approval for new uses, and a later choice for the grown child.

> [!question] 4. Connect back  
> A camera watches a street where a shop owner wants protection and a man without a home sleeps. The city then starts rewarding police teams for the number of people they move along. What changes for each resident, and why?

> [!check]- Answer & Why  
> [Inference] The **same camera** now sits inside a new **incentive**. Teams have a reason to search for easy targets, and the sleeping man is easy to find. The shop owner may see quicker action, though a team busy counting removals might neglect theft. The man bears more watching with little ability to refuse or move out of public view.
>
> This is function creep if the camera was justified as crime protection. It also shows why one system can give two residents very different burdens. **Accountability** question: who must answer for adding that reward?

---

### Retention Anchors

**Primitives**

- **Function creep:** use beyond the justifying purpose.
- **Reversibility:** what can be undone, at what cost, and what stays done.
- **Power asymmetry:** unequal ability to see, decide, refuse or undo.

**Causal edges**

- Existing information → cheaper new uses
- New holder or incentive → pressure for a new flow
- Dependence → harder removal
- Power gap → those burdened struggle to force a reversal

**Refuted misconceptions**

- ~~Good intentions fix a system's purpose.~~ Holders, incentives and other powers also shape use.
- ~~A written rule is enough.~~ It needs enforcement, outside checks and attention to who can rewrite it.
- ~~Agreeing on the facts settles the question.~~ People can still weigh safety and privacy differently.

**One question to carry:** *Who could use this next, and what could we never take back?*
