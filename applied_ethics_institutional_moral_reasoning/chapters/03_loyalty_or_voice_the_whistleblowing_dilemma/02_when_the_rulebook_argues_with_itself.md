## When the Rulebook Argues With Itself

### Advance Organizer

This unit sits in Chapter 3, on loyalty and voice. When someone learns of something troubling at work, a tempting answer is "just follow the code of conduct." A **code of conduct** is an organization's written list of rules for its members. This unit tests how far that answer can carry you.

**The problem it solves:** a code can demand two things you cannot both do, or say nothing when something important is at stake. You need to spot both cases and say what judgment is still left to make.

**Two quick refreshers**

- *Stress-Testing Triage Rules* (ch01.it04): you test a rule by changing one feature of a case at a time and hunting for a counterexample, which is a case where the rule gives an answer you have strong reason to reject.
- *The Buried Test Result* (ch03.it01): loyalty to people can pull against loyalty to the purpose of the work, and staying silent can sometimes make a person complicit (partly responsible for a wrong).

> [!question] Entry Prediction  
> A hospital spends five years writing a 300-rule code. The writers mean well, and every rule is sensible on its own. Which do you predict?
>
> **A.** A code this thorough will settle every case.  
> **B.** Some cases will still make it contradict itself or fall silent.
>
> Commit to one and write one sentence saying why.

> [!check]- Answer & Why  
> **B.** Each rule can be sensible alone and still collide with another in a case nobody pictured. Thorough writing can remove many problems, but it cannot list every combination of facts in advance. It also cannot make two protected values stop competing when a case sets them against each other. If you chose A, keep your reason in mind and test it against the case below.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the van driver

Liza is a nurse. Her patient, Ramon, has a condition that causes sudden blackouts. He drives a school van carrying 12 children.

Stipulate these facts (accept them as settled, so we can focus on the values):

- The doctors are sure a blackout can come without warning.
- Liza has twice urged Ramon to stop driving or tell the school. He has refused.
- His next run is tomorrow morning.

Her hospital code contains two rules:

- **Rule 1:** Do not share a patient's information without the patient's permission.
- **Rule 2:** Warn anyone facing serious danger that you learn about through your work.

#### Representational: check every option against every rule

| Liza's option | Rule 1 (keep private) | Rule 2 (warn) |
| --- | --- | --- |
| Tell the school today | **Broken** | Kept |
| Do nothing | Kept | **Broken** |
| Urge Ramon a third time, tell no one else | Kept | **Broken** |

No row keeps both. Also notice that nobody here disagrees about the medical facts, because we fixed them. The difficulty remains, so it is not merely a factual disagreement.

What remains is a value judgment: *Is the children's claim to be protected from serious danger weighty enough to override Ramon's claim to control his medical information?* Many people would say yes, and tell only what the school needs to know. Even then, Ramon's trust has been broken. That leftover is the **moral remainder**.

#### A second case: the silent code

The same hospital installs a tool that listens on the wards and drafts nurses' notes. The aim is kind: less typing, more time with patients.

The microphone also picks up visitors arguing about family debts. The code has rules on patient records and on photographing patients. It has **no rule** about recording what visitors say.

Liza has not been told to do anything, or to avoid anything. Yet privacy is at stake, because talk meant for a bedside is now flowing into a company system.

#### Naming the three ideas

- A **rule conflict** is a case where two or more rules apply and *every* available option, including doing nothing, breaks at least one. Liza and Ramon are an example.
- A **rule gap** is a case where something morally important is at stake and no rule decides it. The listening tool is an example.
- **Legal versus ethical** is the difference between what the law requires, forbids or permits, and what a person has good moral reason to do.

The last two often agree, but they can come apart:

|  | Ethically defensible | Ethically wrong |
| --- | --- | --- |
| **Legal** | A shop charges the price on the label. | An app pre-ticks a box that shares your location (stipulate no law forbids it). |
| **Illegal** | You break a locked window to pull a child from a smoke-filled room (stipulate the law has no emergency exception). | A manager forges a safety certificate. |

Law still counts. It is often a strong moral reason, since it supports accountability and applies to everyone. It is one reason to weigh, and it does not automatically finish the question. The same applies to "permitted by company policy."

```mermaid
flowchart TD
    A["A case on the table"] --> B{"Does any rule speak to the question that matters?"}
    B -->|"No, and something important is at stake"| G["RULE GAP"]
    B -->|"No, and nothing important is at stake"| T["Simply choose"]
    B -->|"Yes"| C{"Does some option keep every rule that applies?"}
    C -->|"No, each option breaks one"| K["RULE CONFLICT"]
    C -->|"Yes"| E{"Is that option also ethically sound?"}
    E -->|"Yes, after checking"| D["Act and give reasons"]
    E -->|"Serious doubt"| V["Name the value judgment"]
    G --> V
    K --> V
    V --> D
```

#### Abstract: the invariant rule

> A rulebook settles a case only if a rule **speaks** to it, the applicable rules **can all be kept**, and the result **survives ethical scrutiny**. Failing any one of these, someone must make a value judgment.

To name that judgment, fill in this sentence:

**"In this case, is [value A, for whom] weighty enough to override [value B, for whom], and what is still owed to the side that loses?"**

#### Worked Example: the guidance room

A school code says: **(1)** report any cheating you learn of to the principal; **(2)** keep private what students tell you in guidance sessions. In a session, Jessa tells the counselor she bought the answers to last week's exam. She refuses to report herself.

| Step | What to do | Why this step |
| --- | --- | --- |
| 1. Lay out the case | The counselor decides. Options: report, stay silent, urge Jessa again. Stakeholders: Jessa, classmates, others who use the guidance room. | Missing options or people can create a false conflict or hide a real one. |
| 2. Find the rules | Both rules apply. | A conflict needs at least two applicable rules. |
| 3. Test every option | Reporting breaks rule 2. Silence breaks rule 1. Urging again, after her refusal, leaves the cheating unreported. | One option that keeps both would end the conflict. |
| 4. Name the judgment | Is fairness to classmates weighty enough to override Jessa's trust, and other students' confidence in the room? | This states what the rules left undecided. |
| 5. Check law and ethics | Stipulate no law covers it. | The law cannot settle it here, so reasons must. |

**Controlled case variation:** change one feature. Suppose Jessa agrees to tell the principal herself today. Now the counselor can keep her confidence, and the cheating gets reported through Jessa (suppose the counselor confirms she did it). The conflict was only **apparent** in this version, because one path honors the purpose of both rules.

#### Faded Example: the delivery desk

A delivery company's code says: **(1)** follow your manager's instructions; **(2)** never tell customers something you know is false. A manager insists that a support agent send, word for word: "Your parcel is late because of bad weather." The agent knows the cause is too few drivers.

> [!question] Complete steps 2 to 4  
> Step 1 is done: the agent decides; options are send it, send nothing, or send a truthful message instead; stakeholders are customers, the manager, the agent and coworkers.
>
> Which rules apply? Does any option keep both? What is the value judgment?
>
> Then change one feature so the conflict disappears.

> [!check]- Answer & Why  
> **Rules:** both apply.  
> **Options:** sending it breaks rule 2. Sending nothing, or a different message, breaks rule 1, because the manager insisted on these words. So this is a real conflict.  
> **Judgment:** is the role obligation to follow a manager weighty enough to override customers' claim not to be misled? A strong case says no: following instructions helps a company coordinate, but that purpose gives little support to deceiving the people it serves. The agent may still owe the manager a clear explanation.  
> **Variation:** suppose the manager only says, "Don't give a reason." Then "Your parcel is late, and we're sorry" keeps both rules. Whether withholding the reason is fully fair to customers is still worth asking.

---

### First-Principles Mechanism & Misconceptions

#### Why conflicts happen

Each rule usually protects something people care about. In Liza's code, one protects privacy and trust, and the other protects physical safety.

The writer of each rule has certain typical cases in mind. In those cases only one value is seriously in play, so the rule works well. A new case can put both in play at once. The wording of each rule then points a different way, and neither sentence says which matters more.

#### Why gaps happen

Rules are written before the cases they govern. New tools, new jobs and odd combinations of events create questions the writers never asked. Vague words can hide a similar problem: "act in the patient's best interest" names a goal but may not say which option reaches it.

#### Misconception 1: "A thorough enough rulebook resolves value conflicts"

> [!question] Predict  
> The hospital adds a ranking: "Safety always beats privacy." Does this remove the need for judgment? Test it on a patient with a mild cold who works in an office.

> [!check]- Answer & Why  
> **Refute:** read strictly, the ranking tells Liza to reveal private medical information to prevent a few sniffles. That is a counterexample.  
> **Repair:** you might write "*serious* safety risks beat privacy." Now someone must judge what counts as serious. The value judgment has moved into one word. Ranking rules can be very helpful, but choosing and applying the ranking is itself ethical work.

Adding rules also adds places to check. With 5 rules there are $5 \times 4 \div 2 = 10$ possible pairs. With 20 rules there are $20 \times 19 \div 2 = 190$. With 50 there are $50 \times 49 \div 2 = 1{,}225$. Most pairs will never collide, and new rules can close real gaps. Still, length alone is no guarantee of consistency.

#### Misconception 2: "If it is permitted, there is no ethical question left"

> [!question] Predict  
> Nothing in law or the hospital code forbids the listening tool from storing visitors' talk (stipulated). Is the matter closed?

> [!check]- Answer & Why  
> **Refute:** "not forbidden" only says that no rule blocks it. Visitors have not given meaningful consent, and they may stop speaking freely once they find out (a chilling effect).  
> **Repair:** treat permission as the answer to "May a rule stop me?" Then ask separately, "Do I have good reason to do this to these people?"

#### A related trap: "We meant well"

The hospital wanted to give nurses more time with patients. That good aim did not stop the microphone from capturing visitors. Intentions describe why a rule or tool was adopted. You still have to check what it does to people, including those nobody had in mind.

#### Boundary conditions

- **Not every tension is a rule conflict.** If some option keeps every rule, take a closer look at that option.
- **Not every silence is a gap.** No rule about which pen to use matters little.
- **Judgment is not "anything goes."** You can test reasons with stipulations, case variations and counterexamples.
- **Clear rules remain valuable.** They guide ordinary cases, limit favoritism and make accountability possible.

---

### Contrasting Cases

| Case | Rules | Is there an option keeping all? | Diagnosis | What must be judged |
| --- | --- | --- | --- | --- |
| **Bioethics:** blood samples were donated for heart research only. They could now help a kidney study. Donors cannot be reached, and unused samples will be destroyed. | "Use samples only as donors agreed." "Never waste material that could help patients." | No | Rule conflict | Donors' control over their samples versus likely help to kidney patients |
| **Technology:** a library adds cameras that guess visitors' moods. | Rules cover book loans and borrower records only. | Nothing decides it | Rule gap | Usefulness to staff versus visitors' privacy |
| **Business:** a shop triples the price of drinking water during a flood (stipulate this is legal). | Law permits it; no company rule forbids it. | Yes, raising the price breaks nothing | Legal, with an open ethical question | The seller's freedom to set prices versus people's urgent need |
| **Non-example:** an email asks for a coworker's salary. | "Answer emails within a day." "Never disclose salaries." | **Yes:** reply today and decline to share it | No conflict, no gap | No serious judgment left |

The non-example looks like a clash because one rule says "answer" and the other says "don't disclose." But answering does not require disclosing.

---

### Exit Check (Unassisted Production)

Write your answers before opening any of them.

> [!question] 1. Mechanism recall  
> Without looking back, explain why adding a priority ranking does not remove the need for value judgment.

> [!check]- Answer & Why  
> Someone must choose the ranking, which means deciding which value matters more. A strict ranking can produce counterexamples in minor cases. Qualifying it with words such as "serious" means someone must judge whether each case meets that word.

> [!question] 2. Discrimination  
> Classify each as rule conflict, rule gap, or apparent conflict.
>
> **a.** "Greet every customer" and "Do not interrupt customers on phone calls." A customer is on a call.  
> **b.** A school has no rule about teachers using AI to write comments on report cards.  
> **c.** "Stay with your patient until relieved" and "Go immediately to any collapse you see." You are the only nurse, your patient cannot safely be left, and someone collapses down the hall. No help can be called.

> [!check]- Answer & Why  
> **a. Apparent conflict.** A silent nod or wave can greet without interrupting, assuming a gesture counts as greeting.  
> **b. Rule gap.** Parents and students have a stake in honest, fair comments, and no rule decides how AI may be used.  
> **c. Rule conflict.** Staying breaks the second rule, and going breaks the first. The stipulation that no help can be called removes the easy way out.

> [!question] 3. Novel transfer  
> A city rescue team flies drones after a flood. Its code says:  
> **(1)** Film only the zone you are assigned to search.  
> **(2)** Help any person who is in danger.
>
> Build one case of rule conflict and one case of rule gap. For each, name the value judgment.

> [!check]- Answer & Why  
> Your cases may differ. Check that they pass the tests.
>
> **Sample conflict:** an operator hears shouting from outside the assigned zone. The radio is down, the battery allows one trip, and searching requires the camera. Flying there breaks rule 1; staying breaks rule 2. **Judgment:** is a possibly endangered person's need weighty enough to override residents' privacy in an unassigned area?
>
> **Sample gap:** inside the assigned zone, footage shows someone apparently taking goods from a damaged shop. Neither rule says whether to keep, delete or hand over the footage. **Judgment:** how should privacy be weighed against holding a possible thief accountable and protecting the shop owner?
>
> **Why these work:** the conflict leaves no option that keeps both rules. The gap involves something important that no rule decides. If your conflict case had a working radio and time to get a new assignment, it was probably only apparent.

> [!question] 4. Spiral link: today's safeguard, tomorrow's tool  
> To close the drone gap, a manager proposes: "Footage may be used for any lawful public purpose." What problem might this create?

> [!check]- Answer & Why  
> It opens the door to **function creep**: footage gathered for rescue could later be used to watch residents for other reasons. "Lawful" does not show that a use fits the setting in which people were filmed. It also leaves open who decides, and whether shared copies can ever be taken back (reversibility). Closing a gap with a very broad permission can create a new ethical problem.

> [!question] 5. Spiral link: stress-test your answer  
> Take your conflict case from question 3. Change **one** feature that you think should change the decision, and one that should not.

> [!check]- Answer & Why  
> **Sample relevant change:** the "shouting" is confirmed to be a radio playing. The reason to leave the zone disappears, so the operator should stay.  
> **Sample arbitrary change:** the roof in the other zone is red instead of blue. This has no bearing on danger or privacy, so the judgment should stay the same. If it changed your answer, look for a hidden assumption.

---

### Retention Anchors

**Primitives**

- **Rule conflict:** every option breaks an applicable rule.
- **Rule gap:** something important is at stake and no rule decides it.
- **Legal versus ethical:** what the law allows and what you have good reason to do are separate questions.

**Causal edges**

- Rules protect values → a case that sets those values against each other can set the rules against each other.
- Rules are written in advance → unforeseen cases can leave gaps.
- A ranking or vague word → the judgment moves, and someone still has to make it.

**Refuted**

- ~~A long enough rulebook settles everything.~~
- ~~Permitted means ethically finished.~~
- ~~Good intentions show that no harm was done.~~

**The three-question test:** Does a rule speak? Can all the rules be kept? Is the result still defensible?
