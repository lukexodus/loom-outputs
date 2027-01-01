## Taking It Away vs. Never Giving It

### Advance Organizer

You have three triage rules: **the maximizing rule** (save the most lives or life-years), **priority to the worst off**, and **equal chance** (queue or lottery). In the last unit you pushed each one into cases until it gave a verdict that was hard to accept.

This unit tests something those rules can easily skip. Does it matter whether a patient **never got** the ventilator or **had it and lost it**?

| You already have | This unit adds | What it lets you do |
| --- | --- | --- |
| Case mapping, changing one detail, triage rules | **Doing versus allowing harm** | Ask *how* the decision-maker is involved in the harm |
| Stakeholders, value trade-offs, moral remainder | **A person's claim on a resource** | Ask *what this person is owed* |

The same question appears wherever something already given might be taken back: a hospital bed, a job offer, a scholarship or a free software service.

> [!question] Entry Prediction  
> One ventilator, two patients. With it, Ana survives in 30 of 100 cases like hers and Ben in 80 of 100. Without it, each survives in 10 of 100.
>
> - **Night 1:** Ben arrives one minute **before** the doctor connects Ana.
> - **Night 2:** Ben arrives one minute **after** the doctor connects Ana.
>
> May the doctor give the machine to Ben on Night 1? On Night 2? Write two answers and one sentence explaining any difference.

> [!check]- Answer & Why  
> There is no answer key for the verdict, because informed people disagree. What you can check is your reasoning.
>
> - If your answers **differ**, you must name something that changed in that minute *and* say why it matters morally.
> - If your answers **match**, you must explain why many people find Night 2 much harder, and why that feeling misleads.
>
> "Night 2 just feels worse" is an intuition. It counts as evidence, but it still has to be tested.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what changes between the two nights?

Count survivors over 100 identical nights:

| Choice | Ana survivors | Ben survivors | Expected total |
| --- | --- | --- | --- |
| Machine goes to Ana | 30 | 10 | $30 + 10 = 40$ |
| Machine goes to Ben | 10 | 80 | $10 + 80 = 90$ |

Giving Ben the machine yields $90 - 40 = 50$ more survivors per 100 nights. **This is true on both nights**, because we stipulate that one minute of ventilation changes nobody's chances.

So the facts about outcomes are identical. Only one detail differs: whether Ana is already connected. If your verdict moves, that detail is carrying it.

#### Representational: two routes to the same ending

```mermaid
flowchart TD
    S["Ana cannot breathe well on her own"] --> Q{"Is she connected when Ben arrives?"}
    Q -->|"No: Night 1"| W["Doctor does not connect her"]
    Q -->|"Yes: Night 2"| R["Doctor disconnects her"]
    W --> A["Her illness goes on unchecked"]
    R --> L["She loses support she had"]
    L --> A
    A --> E["Ana: 10 in 100. Ben gets the machine: 80 in 100"]
```

Night 2 has an extra step: Ana **loses** something. That step raises two separate questions.

1. **What did the doctor do?** Did the doctor *cause* harm, or *fail to prevent* it?
2. **What did Ana hold?** Did being connected give her a stronger reason to keep the machine?

#### Abstract: two ideas, defined

**Doing harm** means your action starts or drives what makes someone worse off. **Allowing harm** means something else is already bringing the harm, and you do not stop it. Pushing someone into deep water is doing. Not pulling out someone who fell in is allowing.

**A person's claim on a resource** is a reason, tied to *that particular person*, why they should get it or keep it, so that passing them over wrongs them unless there is a good enough reason. Claims can come from need, a promise, a fair turn, ownership or already using the thing. Claims can be stronger or weaker, and a claim can be outweighed.

The two ideas often travel together, but you can pull them apart:

|  | No extra claim beyond need | Extra claim |
| --- | --- | --- |
| **Not giving** (allowing) | Night 1: Ana is waiting | Ana was promised this machine but is not yet connected |
| **Taking away** (likely doing) | A machine connected to the wrong patient by mistake seconds ago | Ana was fairly chosen, connected and told it is hers |

**The invariant rule:** when comparing "take away" with "never give", hold outcomes fixed, then ask separately whether the **kind of involvement** changed and whether anyone's **claim** changed. Then argue whether that change is morally relevant or arbitrary.

### First-Principles Mechanism & Misconceptions

#### The case that the difference matters

- **Premise 1:** It takes a stronger reason to make someone worse off than to decline to make them better off.
- **Premise 2:** Disconnecting Ana makes her worse off than she was. Not connecting her only fails to improve her situation.
- **Premise 3:** Being fairly given the machine adds to Ana's claim.
- **Conclusion:** A gain large enough to justify passing Ana over may be too small to justify disconnecting her.

**Why accept Premise 1?** You can avoid harming everyone at once, but you cannot rescue everyone at once. A strong limit on *doing* harm lets each person trust that others will not use them up whenever the numbers favor it.

**Why accept Premise 3?** People and families rely on what they have been given. They may stop looking for another hospital. If anything given can be taken whenever someone "better" arrives, that trust weakens, and some sick people might avoid coming in.

#### The case that the difference does not matter

- **Premise 1:** What matters is who survives and whether each person was treated fairly.
- **Premise 2:** Outcomes are the same on both nights.
- **Premise 3:** Arriving one minute before or after a connection is luck, an arbitrary feature.
- **Premise 4:** A scarce machine is only ever given *on condition* that it is still the fairest use.
- **Conclusion:** If Ben should get it on Night 1, he should get it on Night 2.

**Why accept Premise 4?** A claim cannot be larger than what was fairly given. There is also an incentive problem. If stopping is treated as far worse than never starting, doctors may hesitate to *try* the machine on doubtful patients, for fear of being unable to move it later.

#### Where the two sides actually split

Both arguments accept the same numbers. They disagree about **Premise 1** of the first and **Premise 4** of the second. These are value claims, so more data cannot settle them alone.

A rule does not settle them either. "Save the most lives" points to Ben on both nights only if nothing else counts. Whether Ana's claim counts is the very thing in dispute.

This is a live disagreement among experts:

- Some ethicists argue there is no ethically relevant difference between withdrawing and withholding treatment. [nlm.nih.gov](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7295851/)
- Others argue against taking treatment away on doctors' own decision in order to reallocate it, on grounds of both principle and practice. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC8081567)
- Some guidance takes a middle path, with different conditions for withholding and withdrawing, while still recommending withdrawal in some cases. [philarchive](https://philarchive.org/archive/DUFWOI)

Note one complication. Some people say a treating team that stops its own ventilator is only *ceasing to help*, so the illness does the harm. Others call it *killing*. "Killing" is a loaded word here: it bundles a description with a condemnation. Argue for the label before using it.

#### Misconception: "We are responsible only for what we actively do"

> [!question] Predict  
> A nurse sees that a patient's breathing tube has slipped loose. She could fix it in seconds. She watches and does nothing. The patient dies. Is she responsible?

> [!check]- Answer & Why  
> **Refute:** Yes. This is a counterexample to the claim. She did nothing active, yet she knew, could easily help and had a role that made helping her job. We would rightly ask her to account for the death.
>
> **Repair:** We can be responsible for what we allow. The serious question is whether allowing is *as bad as* doing when other things are equal. Rejecting "no responsibility for allowing" does not prove "no difference at all".

The same applies to institutions. A hospital may adopt "we never take a machine back" out of real kindness. That policy still affects every later patient who finds all machines occupied. Good intentions do not remove the harm or the need to answer for it.

#### Boundary conditions

- **Size of the gain:** Someone who thinks the difference matters need not forbid withdrawal. The extra weight might block a switch from 30 to 31 in 100, yet give way when many more lives are at stake.
- **Terms at the start:** If Ana's family was told "we will try this for two days, then review", her claim to keep it after that is weaker than if nothing was said.
- **Moral remainder:** Even if switching is right, Ana may still be owed something: an honest explanation, continued care for comfort and a review of why there was only one machine.

#### Worked Example: the promised machine

**Case:** A doctor tells Ana, "This ventilator is yours." Before she is connected, Ben arrives. The chances are unchanged.

| Step | Reasoning | Why this step |
| --- | --- | --- |
| 1. Map | The doctor decides. Options: Ana, Ben or delay (doing nothing). Affected: Ana, Ben, families, staff, future patients. | Delay also has a cost, and future patients are easy to miss. |
| 2. Fix outcomes | 40 versus 90 survivors per 100 nights. | This stops factual differences from hiding in the comparison. |
| 3. Classify | Giving the machine to Ben is most naturally **allowing** harm to Ana. | Her illness is already bringing the harm, and no support has begun. |
| 4. Find claims | Ana has need plus a promise. Ben has need, with greater expected benefit. | A claim can exist without possession. |
| 5. Verdict and cost | One defensible view: give it to Ben, because a quick promise does not outweigh 50 more survivors per 100. Ana is owed an explanation and an apology. | State what is lost as well as what wins. |
| 6. Strongest reply | A doctor's word must be reliable, or patients cannot plan or trust. | A verdict is incomplete until it meets the best objection. |

This case shows that **a claim can make the choice hard even when nothing is taken out of anyone's body**.

#### Faded Example: the wrong bed

> [!question] Complete steps 3 to 6  
> A porter delivers the only ventilator to Carlo's bed by mistake. Ana was fairly chosen for it. Carlo has been connected for ten seconds. Ana's chance rises from 10 to 80 with it, and Carlo's from 10 to 30.
>
> 1. **Map:** The doctor decides between moving it, leaving it or delaying. Ana, Carlo, families and future patients are affected.
> 2. **Outcomes:** Moving gives $80 + 10 = 90$. Leaving gives $10 + 30 = 40$.
> 3. **Classify:** ___
> 4. **Claims:** ___
> 5. **Verdict and cost:** ___
> 6. **Strongest reply:** ___

> [!check]- Answer & Why  
> 3. Moving it looks like **doing**, since Carlo loses support he is receiving. You could argue the team is only correcting its own error.  
> 4. Ana has need plus a fair selection. Carlo has need plus possession, but possession by mistake plausibly adds little.  
> 5. A strong answer: move it. Outcomes and Ana's claim point the same way. Carlo is still owed honesty and care, since the error was not his.  
> 6. Carlo did nothing wrong and is now physically relying on the machine. If doing harm carries great weight, the source of the mistake may not remove it.
>
> **Why it matters:** "taking away" is present, but the claim from holding is weak. If you still hesitate, your concern is mainly about **doing**, not about **claim**.

### Contrasting Cases

| Case | Kind of involvement | Claim to keep or get it | What it teaches |
| --- | --- | --- | --- |
| **A. Own machine.** A man arrives using his own home ventilator, and a sicker-hit hospital wants it for a patient who would benefit more. | Taking it is doing harm. | Strong: need, use and ownership. | Claims differ in strength even among connected patients. |
| **B. Stated trial.** A patient is connected for an announced 48-hour trial, shows no improvement and is disconnected. | Disputed: doing, or ending help. | Weakened by the stated terms. | What was said at the start changes what is owed later. |
| **C. Intruder.** A stranger pulls Ana's plug out of spite. | Clearly doing. | Ana's claim is violated with no competing reason from him. | The same hand movement can be judged differently depending on who acts and why. |
| **Non-example.** The ventilator suddenly fails, and no one could have prevented or fixed it. | No one does or allows the harm by choice. | Ana had a claim, but no one passed her over. | A loss alone is not a case of doing or allowing by someone. |

Ventilator policy debates have raised Case A directly. Some authors argue that personal ventilators should not be part of reallocation pools. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC7642499)

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, give two *different* reasons why taking a ventilator away might be harder to justify than never giving it. Then give one reason why it might not be.

> [!check]- Answer & Why  
> **For a difference:** (1) removal may be *doing* harm, which needs a stronger reason than allowing it; (2) the patient may have gained a *claim* by being fairly given it and relying on it.
>
> **Against:** outcomes match and timing is luck; or the machine was only given on condition that it remained the fairest use; or treating removal as far worse may discourage trying treatment.
>
> If your two reasons for a difference both amount to "it was hers", you have merged the two ideas.

> [!question] 2. Discrimination  
> Label each as doing or allowing, and name any claim beyond need or interest.
>
> - (a) A manager cancels a worker's approved day off.
> - (b) A manager refuses a new request for a day off.
> - (c) A neighbor promises to water your plants, forgets on purpose and they die.
> - (d) A neighbor pours salt on your plants.

> [!check]- Answer & Why
>
> - (a) Doing is the natural reading. The approval gives a claim, especially if plans were made.
> - (b) Declining to benefit. The new request alone gives little claim, unless a rule or fair turn supports it.
> - (c) Allowing, with a claim from the promise. This shows that allowing can still be seriously wrong.
> - (d) Doing. Your claim comes from owning the plants.
>
> Compare (a) and (b): the worker may lose the same day in both, but the history differs.

> [!question] 3. Novel transfer  
> A software company lets a rural school use spare computing power, free, to run its reading app. Tonight a disaster team asks for that same computing power to map flooded streets. Compare **shutting the school off** with **never having offered it**. Argue both sides, then give your verdict and one fact that would change it.

> [!check]- Answer & Why  
> **The difference matters:** shutting off withdraws something pupils and teachers rely on. The offer, and any promised period, gives the school a claim. Companies that withdraw at will may teach schools not to depend on them.
>
> **It does not matter:** "spare" capacity may have been offered only while nothing more urgent needed it. A short pause in lessons may weigh little against finding stranded people. Treating every offer as permanent could make the company offer less.
>
> **A defensible verdict:** pause the school's use, tell it why and restore it afterwards. A fact that could change this: the team already has other capacity that works just as well.
>
> Strong answers do not copy the ventilator verdict. The claim, the stakes and the lasting harm all differ.

> [!question] 4. Spiral link: map and change one detail  
> Return to Night 2. Map the decision-maker, the options including doing nothing, and the affected people including absent ones. Then design **one** change that tests whether your hesitation comes from *doing* or from Ana's *claim*.

> [!check]- Answer & Why  
> **Map:** the doctor or triage team decides. Options: keep, move or delay. Affected: Ana, Ben, families, staff and patients not yet arrived.
>
> **One good change:** Ana was connected by mistake. She is still being disconnected, but her claim from fair selection is gone. If your verdict changes a lot, claim was doing much of the work. If it barely changes, look to doing versus allowing.
>
> **Another:** keep her unconnected but add a promise. This adds a claim without removal.
>
> Changing both at once would not tell you which one mattered.

### Retention Anchors

**Primitives**

- **Doing harm:** your action drives what makes someone worse off.
- **Allowing harm:** you do not stop harm that something else is bringing.
- **Claim on a resource:** what a particular person can rightly say in favor of getting or keeping it.

**Causal edges**

- Taking away → may count as doing → may require a stronger reason.
- Fair allocation and reliance → may strengthen a claim → may resist a better outcome elsewhere.
- Stated conditions → limit what the holder was given → may weaken the later claim.
- Heavy resistance to withdrawal → may make teams slower to offer a trial → may affect patients who never get tried.

**Refuted misconceptions**

- "Only active choices create responsibility." The nurse who watches is a counterexample.
- "Agreeing on the facts will end the dispute." The two nights share their outcome facts.
- "The rule decides it." Someone must still decide what the rule leaves out.
- "Kind intentions prevent harm." A kind policy can still shut later patients out.

**Next Steps:** In **Same Camera, Two Residents**, you move to surveillance, where one device can be judged very differently by two people living under it. Carry over the habit of asking what each person can claim and what, exactly, is being done to them.
