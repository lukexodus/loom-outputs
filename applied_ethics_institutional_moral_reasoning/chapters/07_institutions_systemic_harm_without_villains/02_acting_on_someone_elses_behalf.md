## Acting on Someone Else's Behalf

### Advance Organizer

In *The Hospital That Hit Every Target*, you saw that rewarding people on a proxy measure can improve the number while the thing it stands for gets worse. This unit zooms in on one relationship inside every institution: **one person relying on another to decide or act for them**.

Patients rely on doctors, savers on fund managers, students on schools, and the public on safety inspectors. The problem to solve is how to spot where such a relationship is likely to go wrong **before anyone has done anything wrong**.

> [!question] Entry Prediction  
> Dr. Santos tells a patient with failing kidneys to start dialysis (a machine treatment that cleans the blood) at a particular centre. She co-owns that centre. She is honest, she believes it is excellent, and she **tells the patient** she co-owns it.
>
> Pick one, and say why:
>
> 1. There is no conflict of interest, because she is honest.
> 2. There was a conflict, but telling the patient removed it.
> 3. There is still a conflict.

> [!check]- Answer & Why  
> **Option 3.** She still earns money if the patient chooses her centre. Her honesty describes her character, and her telling describes what the patient now knows. Neither changes what she stands to gain.
>
> This does not show that her advice is wrong. Her centre may well be the best one. The trouble is that the patient has no easy way to tell.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete case (worked in full)

It is night. A hospital has **one bed left** in its intensive care unit (ICU, the ward for the most critically ill). A doctor acting as bed coordinator must choose between two patients. This is *triage*: deciding who gets scarce care first.

The coordinator estimates survival out of 100 similar patients:

|  | With the bed | Without the bed | Extra survivors per 100 |
| --- | --- | --- | --- |
| Patient A | 60 | 40 | $60 - 40 = 20$ |
| Patient B | 80 | 55 | $80 - 55 = 25$ |

One more fact: Patient B has private insurance that pays the hospital far more, and the coordinator's department gets a bonus when revenue rises.

**Reason through it step by step.**

1. **The ethics is hard even with the money removed.** The maximizing rule picks B (25 is more than 20). Priority to the worst off picks A (40 is worse than 55). Equal chance says draw lots. Two people can agree on every number and still disagree, so this is a value disagreement and more facts alone will not settle it.
2. **The coordinator knows things the families cannot check.** Only she reads the charts and produces the estimates.
3. **Her interests lean one way.** Choosing B helps her department.
4. **She does not need to lie.** She can choose B and say, sincerely, "it saves the most lives."
5. **The estimate itself has wiggle room.** If B's "with the bed" figure were 74 instead of 80, B's gain would be $74 - 55 = 19$, and A would win under the maximizing rule. A six-point judgment call decides who gets the bed.

The money can influence **which rule feels right** and **which estimate feels reasonable**. This is motivated reasoning, and it can happen without the person noticing.

#### Step 2: Picture the structure

```mermaid
flowchart TD
    P["Patients A and B<br/>rely on someone to decide"] -->|hand over the decision| G["Bed coordinator<br/>decides for them"]
    K["Only she sees:<br/>charts and estimates"] --> G
    I["Her other interest:<br/>revenue bonus"] -->|pulls toward B| G
    G --> D{"Close call:<br/>who gets the bed?"}
    D --> R["Families see only the result.<br/>Tilted and untilted judgment<br/>can look the same."]
```

#### Step 3: Now name what the ethical traditions see

| Lens | What it notices here | What it can miss on its own |
| --- | --- | --- |
| Consequentialism | The pull matters when it changes who survives | The claim of the individual who loses |
| Deontology | Each patient has a claim on the bed; hospital revenue is no part of it | What to do when two valid claims collide |
| Care ethics | Both patients are dependent and cannot argue for themselves | Fairness to patients not in front of you |
| Virtue ethics | A practically wise doctor suspects her own convenient conclusions | A clear rule for tonight |
| Contractualism | A family could reasonably reject "revenue breaks ties" | Which of the remaining rules to choose |

The lenses disagree about who gets the bed. **None of them counts the bonus as a reason.**

#### Step 4: The abstract rule

Three new terms:

- **Principal–agent problem.** The **principal** (not "principle") is the person who relies. The **agent** is the person who acts for them. The problem arises when the agent's interests can differ from the principal's *and* the principal cannot fully check what the agent knows or does.
- **Information asymmetry.** One side knows something that matters and the other side cannot check it.
- **Conflict of interest.** The agent has some interest that could pull their judgment away from what they owe the principal. It describes the **situation**, whether or not the pull succeeds.

To diagnose any case, ask:

1. **Who is acting for whom?**
2. **What does the agent know, or do, that the principal cannot check?**
3. **Where will their interests predictably pull apart?**

#### Your turn (partly worked)

A fund manager invests the retirement savings of workers who are now 25. Her firm pays her a bonus of 10% of any yearly gain. She pays nothing back after a loss. A strategy gains $2 million in a normal year, but has a 1 in 20 chance each year of losing $60 million instead.

- **Who acts for whom?** *Given:* the manager acts for the savers.
- **What can they not check?** *Given:* how much risk sits behind a good-looking year.
- **Where do interests diverge?** *You finish this.*

> [!question] Faded Example  
> Work out the yearly expected result for (a) the savers' fund and (b) the manager's bonus. Then say what makes this especially hard to detect.

> [!check]- Answer & Why  
> **Savers:** $0.95 \times 2{,}000{,}000 - 0.05 \times 60{,}000{,}000 = 1{,}900{,}000 - 3{,}000{,}000 = -1{,}100{,}000$. On average the fund **loses** $1.1 million a year.
>
> **Manager:** $0.95 \times (0.10 \times 2{,}000{,}000) = 190{,}000$. On average she **gains** $190,000 a year.
>
> **Why it is hard to detect:** in 19 years out of 20 on average, the strategy looks like skill. The benefit arrives now and the risk arrives later, possibly after the manager has left. The bonus rewards the yearly gain, a proxy for what savers actually care about, which is having money at retirement.

### First-Principles Mechanism & Misconceptions

#### Why this happens without villains

The causal chain runs like this:

1. You rely on an agent **because** they know more or can do what you cannot.
2. That same gap stops you from fully checking them.
3. Their task needs judgment, so several answers can be defended.
4. Their other interests can tilt which defensible answer they reach.
5. No single decision looks wrong, so the tilt can repeat across many cases.

The reason for trusting someone is also what makes the trust risky.

**Boundaries of the model:**

- If the principal can easily check everything, a difference in interests is much easier to catch.
- If interests fully match, the knowledge gap matters less, although honest mistakes remain.
- "Interest" is wider than money. It includes loyalty to colleagues, reputation, career, and saving effort.
- An agent can have **several principals**. The coordinator owes something to both patients and also works for the hospital.

#### Misconception 1: "It is only a conflict once someone acts corruptly"

> [!question] Predict  
> A judge owns shares in a company whose case she is hearing. She rules exactly as a fair judge would. Did she have a conflict of interest?

> [!check]- Answer & Why  
> **Refute:** Yes. She had it from the moment she held both the shares and the case. A correct ruling shows that this decision came out well, not that the pull was absent.
>
> **Why the mistake fails:** if a conflict existed only after corruption, nobody could act to prevent it. Because of information asymmetry, outsiders might also never learn whether corruption happened.
>
> **Repair:** a **conflict** is a situation. **Corruption** is conduct. You can have the first without the second. Saying "you have a conflict" is therefore not the same as saying "you are dishonest."

#### Misconception 2: "Disclosing a conflict removes its influence"

> [!question] Predict  
> An adviser must now announce that she earns more if you guess high. Will her advice become more balanced, stay the same, or become more tilted?

> [!check]- Answer & Why  
> **Refute:** it can become **more** tilted. In experiments where people estimated the value of jars of coins with help from advisers, estimators earned less and advisers earned more when the conflict was disclosed. The researchers found that listeners did not discount the advice enough to make up for the added bias. Possible reasons include advisers feeling they have given fair warning, or exaggerating to counter the expected discounting.  
> [www.cmu.edu +2](https://www.cmu.edu/dietrich/sds/docs/loewenstein/UnintendedConsq.pdf)  
> **Limits of the evidence:** the effect depends on the setting. In some experiments, disclosure made advice less biased. Other work reports that disclosure can lead advisers to avoid conflicts in the first place, where avoiding them is possible.  
> [sunitasah](https://www.sunitasah.com/papers/understanding-the-perverse-effects-of-disclosing-conflicts-of-interest-a-direct-replication-study)[journals.sagepub.com](https://journals.sagepub.com/doi/10.1177/0146167218805991)  
> **Repair:** disclosure changes what the principal **knows**. It does not change what the agent **wants**. It helps only as far as the principal can use the information, for example by going elsewhere. A frightened patient at night often cannot.

#### What actually changes the pressure

| Move | In the ICU case | What it leaves unsolved |
| --- | --- | --- |
| Remove the interest | No bonus tied to who gets beds | Loyalty and other pulls remain |
| Move the decision | Someone with no revenue stake decides | They may know the patients less well |
| Narrow what the agent knows | Estimate survival without seeing insurance status | The value disagreement between A and B |
| Narrow the knowledge gap | Record estimates and reasons for later review | Judgment calls stay hard to prove wrong |
| Disclose | Tell families about the bonus | The bonus itself |

#### Three related traps

| Tempting belief | Why it fails here |
| --- | --- |
| "People only disagree because they have different facts." | A and B remain disputed when every number is agreed. |
| "A clear rule will settle it." | "Greatest benefit" still needs someone to choose what counts as benefit and to make the estimate. |
| "Good people in a good institution are safe." | Sincere people can reason toward what suits them, especially on close calls. |

### Contrasting Cases

| Case | Principal → Agent | What cannot be checked | Where interests diverge |
| --- | --- | --- | --- |
| **Surveillance:** a company offers a school free cameras in return for using the footage to train its AI | Students and parents → head teacher | How footage will be used later | A free system helps the budget; students bear the privacy loss |
| **Safety:** an inspector is paid by the factory she inspects and is friends with its staff | The public → inspector | What she saw and left out | Pay and loyalty favour a clean report |
| **AI advice:** a health app suggests clinics, and its maker is paid per booking | User → app and its maker | Why one clinic is listed first | Payment may favour clinics other than the best fit |
| **Non-example:** a market seller asks a high price for tomatoes | No one is deciding for you | You can inspect and compare | Interests differ, but this is ordinary bargaining |

**What the contrast shows.** Disagreeing interests are not enough. In the market, you never handed your judgment to the seller. He still owes you honesty, but he is not your agent.

The camera case also reconnects with *Today's Safeguard, Tomorrow's Tool*. Footage gathered for safety can later serve another purpose (function creep). A head teacher acting in good faith may accept terms whose later uses neither she nor the parents can see.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Name the three diagnostic questions. Then explain why the reason for hiring an agent is also the source of the risk.

> [!check]- Answer & Why  
> **Questions:** Who acts for whom? What does the agent know or do that the principal cannot check? Where will their interests predictably pull apart?
>
> **Why:** you rely on agents because of a gap in knowledge, skill, or time. That gap also limits your ability to judge whether they served you well.

> [!question] 2. Discrimination  
> Which of these involves a conflict of interest?  
> (a) A teacher grades her own child's exam and marks it accurately.  
> (b) A nurse with no personal stake misreads a dose.  
> (c) A buyer and a seller haggle over a used bicycle.

> [!check]- Answer & Why  
> **Only (a).** Her tie to the child could pull against her duty to grade all students equally, even though the grade was accurate.
>
> (b) is an error. It may cause harm and need fixing, but no competing interest pulled her judgment. (c) has opposed interests, but neither person is deciding for the other.

> [!question] 3. Novel transfer  
> A town asks an engineering firm whether its old flood wall must be replaced. The firm also builds flood walls, and says so openly. The chance of a severe flood over the next 50 years is very uncertain.
>
> Identify the principals, the knowledge gap, and the divergence. Name one hard question that would remain with no conflict at all. Propose one change and its drawback.

> [!check]- Answer & Why  
> **Principals:** current residents and future ones who cannot speak yet. The town council asks on their behalf, so it is also an agent.
>
> **Knowledge gap:** the council cannot easily judge the wall's condition or the firm's risk estimates.
>
> **Divergence:** the firm gains from recommending replacement. Council members might lean the other way if spending now is unpopular. Disclosure leaves both pulls in place.
>
> **What remains:** how much should people pay now to protect later residents against a rare disaster with unknown odds? That is a value trade-off under deep uncertainty.
>
> **One change:** bar the advising firm from bidding to build. **Drawback:** the town may lose a builder who knows the site well, and the adviser could still have other interests, such as wanting to avoid blame by recommending the most cautious option.

> [!question] 4. Spiral link  
> Think back to *The Buried Test Result*. An employee knows of a worrying result, and speaking up would hurt colleagues she cares about. Is her loyalty a conflict of interest? Does answering yes settle what she should do?

> [!check]- Answer & Why  
> **It can be.** If people rely on her to report honestly, loyalty to colleagues can pull against that role obligation. They cannot check what only she has seen.
>
> **It does not settle the action.** Loyalty has moral weight and is not just a bias. You still need to weigh the strength of the evidence, the seriousness of the harm, the risk of retaliation, and which step on the escalation ladder is proportionate. Diagnosing a conflict tells you where to be careful with your own reasoning. It does not replace that reasoning.

### Retention Anchors

**Primitives**

- **Principal–agent problem:** someone acts for you, their interests may differ, and you cannot fully check them.
- **Information asymmetry:** they know what you cannot verify.
- **Conflict of interest:** a competing pull on judgment, present before any wrongdoing.

**Causal edges**

- Need for expertise → delegation → limited ability to check.
- Room for judgment + competing interest → possible tilt that looks sincere.
- Tilt repeated across close calls → harm without an obvious villain.

**Refuted**

- "No corruption, no conflict." The conflict is the situation, not the act.
- "Disclosed means fixed." Knowing about a pull does not remove it.
- "Good intentions or one clear rule are enough." Judgment can still tilt, and values can still collide.
