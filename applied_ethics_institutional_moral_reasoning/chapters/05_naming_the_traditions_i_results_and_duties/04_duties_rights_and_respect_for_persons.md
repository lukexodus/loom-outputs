## Duties, Rights and Respect for Persons

### Advance Organizer

You have already studied one family of answers. **Consequentialism** judges options by their results, and utilitarianism adds up everyone's well-being. *Where Adding Up Goes Wrong* showed the strain: a sum can approve sacrificing one person, because it can lose sight of the fact that gains and losses land on separate people.

This unit asks: **is there anything you may not do to a person, however good the total?**

| Approach | First question |
| --- | --- |
| Judging by results | Which option gives the best total? |
| This unit | Which options may I choose at all? |

One earlier idea returns here. In *Same Camera, Two Residents*, one piece of surveillance could affect two people differently, so you had to ask what it did to each of them.

> [!question] Entry Prediction  
> A runaway trolley (a tram with failed brakes) will kill five workers.
>
> - **Lever:** you can switch it to a side track, where one worker stands.
> - **Footbridge:** there is no side track. You can push a large stranger off a bridge into the trolley's path, and his body will stop it.
>
> Assume these facts are certain. For each case, write "permitted" or "not permitted", then one sentence on what differs.

> [!check]- Answer & Why  
> Many people permit the lever and reject the footbridge. Yet both trade one life for five, so **the totals cannot explain different answers**.
>
> One suspect is physical touch. Vary the case: a button opens a trapdoor and drops the stranger. The touch is gone, but the stranger's body is still what stops the trolley. If you still object, touch was not the whole difference.
>
> If you answered both cases the same way, keep your reason. It is a position to test, not a factual slip.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what job does the one person do?

<!-- tapestry-visual:start id=ch05.it04.v1 -->
![Two trolley diagrams. In the first, a lever sends the trolley to a side track holding one person. In the second, a person on a footbridge would be dropped onto the track to block the trolley before it reaches five people.](Attachments/ch05_it04_v1.jpg)
*Same count, different role: on the side track the one is in the way; from the bridge the one is the stopper.*
<!-- tapestry-visual:end id=ch05.it04.v1 -->

Look at where the one person stands in each panel. Now run a quick check: **imagine that person vanishes just before you act.**

- **Lever:** the trolley rolls onto an empty side track. Your plan still saves the five.
- **Footbridge:** nothing is left to stop the trolley. Your plan fails.

On the footbridge, your plan *needs* him. On the side track, his death is a **side effect**: a harm you can foresee but do not need in order to succeed.

#### Representational: the same split in a table

| Feature | Lever | Footbridge |
| --- | --- | --- |
| Lives lost if you act | 1 | 1 |
| Lives saved | 5 | 5 |
| Plan still works if the one vanishes? | Yes | No |
| Role of the one | Harmed as a side effect | Used as the tool |
| Did the one agree? | No | No |

The same shape appears in triage (deciding who is treated first when there is not enough for everyone). Giving your last ventilator to one patient may leave another to die, but your plan does not use the second patient. Taking a healthy person's organs to save five patients does.

#### Abstract: naming the tradition

**Deontology** (from the Greek *deon*, meaning what is binding, or duty) holds that some acts are required or forbidden for reasons that do not come down to their results. Results can still matter, especially when choosing among permitted options. Some duties tell you what *not* to do. Others tell you what to *do*, such as keeping a promise or giving help.

Three tools do most of the work here.

**1. A right as a constraint.** A *right* is a claim a person holds against others. A *constraint* is a limit on what you may do. Picture a fence around each person, not a heavy weight on a scale: a larger total on the other side does not move the fence. This unit uses that firm version.

**2. Never merely as a means.** Immanuel Kant (1785) argued that persons must always be treated as *ends*, beings with their own aims and power to decide, and never only as tools. The key word is **merely**. A working test has two questions:

- Does my plan use this person, their body, their work or their information to get what I want?
- If so, did they have a real chance to agree or refuse (**meaningful consent**)?

Using someone while shutting out their say is using them merely as a means.

**3. Universalizability.** This asks whether the principle behind your act could hold for everyone. Write it as one sentence: *"When [situation], I will [act], in order to [aim]."* Then suppose everyone in that situation acted on it.

- Would the plan defeat itself? If so, it fails.
- If the plan would still work, could you consistently want to live in that world? If not, it fails.

This is not a count of good and bad results. It tests whether you are making an exception for yourself that depends on others not doing the same.

```mermaid
flowchart TD
    A["List every option, including doing nothing"] --> B{"Does it cross someone's right?"}
    B -- Yes --> X["Ruled out"]
    B -- No --> C{"Does it use someone merely as a means?"}
    C -- Yes --> X
    C -- No --> D{"Could its principle hold for everyone?"}
    D -- No --> X
    D -- Yes --> E["Permitted: now compare results and other values"]
```

The invariant rule: **screen first, count second.** This three-question screen is a study tool built from duty-based ideas. Philosophers disagree about exactly how the ideas fit together.

---

### Worked Example: the scan-reading AI

A hospital group holds chest scans from 200,000 patients, who had them taken for their own diagnosis. A vendor wants to train software on them. Treat these figures as given:

- **A.** Train quietly on all scans: about 30 more serious illnesses caught per year.
- **B.** Ask patients and use only the scans of those who agree: about 20 more per year.
- **C.** Do not train: no extra catches.

**Step 1: Name who is acted on.** Rights belong to particular people, so you cannot test a right without saying whose. Here it is the patients whose scans would be used.

**Step 2: Check for a crossed right.** The scans were shared for treatment. Option A sends them into product development without permission, which breaks an appropriate flow of information. A crosses the line. B lets each patient decide. C moves nothing.

**Step 3: Check for mere use.** Without the scans there is no model, so A and B both *use* patients' information. Only A removes their chance to refuse. A uses them merely as a means.

**Step 4: Universalize A.** "When asking might lose us data, we will reuse data without asking, to build better tools." If every institution did this openly, "these scans are for your diagnosis" would tell patients nothing. A depends on patients still trusting that sentence. This test is more arguable than the other two, since sick people might hand over scans anyway. One clear failure in Step 2 or 3 is already enough.

**Step 5: Count among the survivors.** B and C remain. B catches 20 more illnesses and C catches none, so choose B. Option A's figure of 30 never enters the final comparison.

**What is left over:** about 10 illnesses a year that A might have caught and B will miss. That moral remainder is real, and the duty-based answer does not erase it.

### Faded Example: the skipped test

Ravi's team lead, who hired and mentored him, asks him to certify that a hospital's backup generator passed its load test. The test was never run. "I'll run it next week. If we're late, two people lose their jobs. Keep this between us."

The options are: **A**, sign and stay quiet; **B**, refuse to sign and take it to the next person up the escalation ladder; **C**, refuse to sign and say nothing.

**Step 1 (done):** those acted on include hospital staff who will rely on the certificate, and patients who never see it.

**Step 2 (done):** they have a claim not to be deceived about a safety system they depend on. Signing crosses it.

> [!question] Your turn: Steps 3 to 5  
> Apply the mere-use test to A. Universalize A's principle. Then choose between B and C and name what remains.

> [!check]- Answer & Why  
> **Mere use:** A works only if readers believe Ravi's signature. It steers their decisions through a belief they would not agree to have planted in them, so it uses their trust merely as a means.
>
> **Universalizability:** "When a colleague I owe asks, I will certify untested equipment to protect jobs." If every certifier did this, certificates would tell readers nothing, and a signature could no longer get anyone past a deadline. The plan defeats itself.
>
> **B or C:** neither involves signing a falsehood. C still leaves patients exposed, and Ravi's role carries an obligation to protect the people relying on the system. That supports B. This reason is a duty to *act*, which the screen's three "don't" questions do not capture by themselves.
>
> **Remainder:** a strained relationship, retaliation risk, and possibly lost jobs. Loyalty to the lead was a real claim, but it could not license deceiving others.

---

### First-Principles Mechanism & Misconceptions

#### Why a constraint is not just a very big number

Suppose an officer can stop two colleagues from each making a wrongful arrest, but only by making one wrongful arrest herself.

- A **goal** ("have as few wrongful arrests as possible") says to make the arrest, since one is fewer than two.
- A **constraint** ("you may not wrongfully arrest a person") says no.

The constraint governs what *she* does to *this* person. His claim is his own, and it cannot be spent to protect other people's claims. That is how duty-based reasoning takes the separateness of persons seriously.

It is also a serious objection to the view: refusing can allow *more* rights to be violated. That is one blind spot of the framework.

#### Boundary conditions

| Situation | What changes |
| --- | --- |
| Consent is informed and free | A surgeon who cuts you with consent is not using you merely as a means |
| Consent is pressured or deceived | It does not do its job |
| Harm is a side effect | The mere-use test may pass, but other rights and duties can still forbid the act. Passing one test is not permission |
| The principle is worded very narrowly | "When my name is Ravi and it is Tuesday" dodges the test. State the reason you are really acting on |
| Those affected do not exist yet | They cannot consent, and the non-identity problem can make it hard to say a particular person was made worse off |

The side-effect line can also blur. If a side track loops back so that only the one person's body stops the trolley from reaching the five, pulling a lever now *uses* him.

#### Misconceptions: predict, refute, repair

> [!question] 1. "Duty means doing what the authority says"  
> A director orders staff to record patient consultations secretly. Must a duty-based reasoner comply?

> [!check]- Answer & Why  
> **Refute:** no. The order is one more thing to screen, and secret recording crosses patients' claims and removes their consent. **Repair:** duties come from what is owed to persons, not from who is giving orders. A rule or law may inform the judgement, but legal or official does not settle ethical.

> [!question] 2. "Never use people as means, so never benefit from anyone's work"  
> You ride a bus to class. Are you using the driver as a means? *Merely* as a means?

> [!check]- Answer & Why  
> **Refute:** you use the driver's work to get somewhere, but the driver agreed to the job, is paid and can leave it. **Repair:** the ban is on *mere* use. If the driver were threatened into driving, or lied to about a serious danger on the route, the verdict would change.

> [!question] 3. "A clear enough rule settles any conflict"  
> A nurse must keep patient information private and must also report dangers. A patient with uncontrolled seizures says he will keep driving a school bus. Do the two rules settle it alone?

> [!check]- Answer & Why  
> **Refute:** no. Followed without limit, the rules point opposite ways. **Repair:** someone must judge what each rule protects and whose claims are at stake, and something of value may still be lost. The next unit takes up this collision.

> [!question] 4. "Ethical disagreement is just someone having the facts wrong"  
> Two directors accept identical facts about the scan project. One favours A and one rejects it. Who made a factual error?

> [!check]- Answer & Why  
> **Refute:** neither need have. One gives priority to illnesses caught; the other holds that patients' say may not be overridden for that gain. **Repair:** this is a value disagreement. More data can clear up factual disputes, but these two already agree on the data.

> [!question] 5. "Good intentions keep an institution in the clear"  
> A city sincerely installs face-recognition cameras to find missing children. Residents are not told. The same system is later used to log who attends public meetings. Does the sincerity clear it?

> [!check]- Answer & Why  
> **Refute:** no. Residents were scanned without a say from the start, and function creep then added a new use. **Repair:** judge what is done to people and what principle the institution acts on. Incentives and defaults can produce harm even when staff mean well. Kant did prize a *good will*, but he meant a will committed to doing what duty requires, not merely a warm motive.

---

### Contrasting Cases

| Question | Secret blood draw | False promise | **Non-example:** paid trial volunteer |
| --- | --- | --- | --- |
| What happens | A sedated knee patient is seriously harmed to take an antibody that saves five | You borrow money, promising repayment you know is impossible | An informed adult freely joins a drug study for a fee and may withdraw |
| Right crossed? | Yes, over his own body | Yes, the lender is deceived | No |
| Used merely as a means? | Yes | Yes | No: used, but with a real say |
| Principle holds for all? | A world where hospitals do this is not one you could consistently want | No: promises would stop being believed | Yes: open, voluntary research can be general practice |
| Verdict | Ruled out | Ruled out | Permitted by this screen |

Now change **one feature** in the first case. The patient is awake, fully informed, free to refuse and volunteers, accepting the injury. The five are still saved, but the mere-use objection goes away. Some duty-based thinkers might still question whether anyone should accept such a serious injury from a doctor. Consent changes a great deal without answering every question.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why can "protect rights as much as possible" and "treat rights as constraints" give opposite answers?

> [!check]- Answer & Why  
> The first is a goal, so it may approve one violation to prevent two. The second limits what you yourself may do to each person, so preventing other violations does not license yours. The difference lies in the structure, not in how much each cares about rights.

> [!question] 2. Discrimination  
> Which case uses people merely as a means?
>
> - (a) A firm openly pays workers to label photos for training its software.
> - (b) A website says a puzzle is only a security check, but sells the answers as training data.
> - (c) A clinic gives its last bed to one patient, and another patient waits and worsens.

> [!check]- Answer & Why  
> **(b).** The plan runs on users' effort while hiding what the effort is for, so they cannot meaningfully agree. In (a) the workers have a say. In (c) the waiting patient is harmed, but the clinic's plan does not use that patient to treat the other. Harm alone is not use.

> [!question] 3. Novel transfer  
> To fund a school now, a town buries chemical waste near a water source in a container expected to last 60 years. Which tests bite, and where do they strain?

> [!check]- Answer & Why  
> **Mere use:** the savings would occur even if no one lived there later, so future residents are not the means. This test does not fire.
>
> **Universalizability:** ask whether you could consistently want every generation to fund its own goods by leaving hazards to the next, including when you are the later one. There is a strong case that you could not.
>
> **Rights:** there is a reason to say later people have a claim not to be exposed to poisoned water. The strain is that they cannot consent, and if the choice changes who is born, the non-identity problem arises. A sound diagnosis states both the objection and this difficulty, and does not claim that one test settles the case.

> [!question] 4. Spiral link  
> Tenants have long had a switch to turn off the hallway camera facing their door. Management removes the switches so it can sell movement data. Ms. Reyes agrees; Ms. Cruz refuses. What is done to each, and why is removing the switch different from never having offered it?

> [!check]- Answer & Why  
> For **Ms. Reyes**, informed and free agreement can answer the mere-use objection for data about her. For **Ms. Cruz**, selling her movements uses her information despite refusal. One camera policy, two verdicts.
>
> **Removal:** Ms. Cruz already held a control and had arranged her expectations around it, which gives her a claim to it. Taking it away strips that claim. Never offering a switch might still be wrong on privacy grounds, but it would not be taking away something she held. Ms. Reyes's consent cannot waive Ms. Cruz's claim.

---

### Retention Anchors

**Primitives**

- **Deontology:** some acts are required or forbidden for reasons that do not come down to results.
- **Right as a constraint:** a fence around a person, not a weight in a total.
- **Never merely as a means:** you may involve people in your plans, but not while shutting out their say.
- **Universalizability:** could the principle behind the act hold for everyone?

**Causal edges**

- Separate persons → separate claims → totals alone cannot spend one person's claim.
- Plan needs the person → check for real consent.
- Act depends on others not doing likewise → it is likely to fail universalizability.
- Option fails the screen → it never reaches the counting stage.
- Option passes one test → it still needs the others.

**Refuted**

- Duty is obedience to authority.
- Any benefit from another's work is wrongful use.
- Rules alone resolve every conflict.
- Every moral disagreement is a factual mistake.
- Meaning well clears an institution of harm.
