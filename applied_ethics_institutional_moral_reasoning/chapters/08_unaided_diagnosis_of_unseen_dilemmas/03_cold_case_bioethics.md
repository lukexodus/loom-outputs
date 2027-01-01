## Cold Case: Bioethics

### Advance Organizer

**Where you are.** Chapter 8 asks you to diagnose cases you have never seen, without prompts.

**Refresher (Building Your Diagnostic Routine).** Run the same ordered questions on every new case: who decides, what the options are, who is affected, which claims are facts and which are values, what clashes, what incentives push, and what would change your verdict.

**Problem this unit solves.** In medicine and research, a signed, informed, enthusiastic "yes" can look like the end of the ethical question. You will learn two further tests that a "yes" does not answer.

> [!question] Entry Prediction  
> A company tests a new drug in a poor district. Every volunteer understands the risks, nobody is threatened, all are glad to join, and all end up better off than if the company had never come. **Can the arrangement still be unfair?** Commit to yes or no, and name the one feature of the case you would check.

> [!check]- Answer & Why  
> **Yes, it can.** Check the **terms**: who carries the burdens, who receives the benefits, and whether one side could push a hard bargain only because the other had few alternatives. "Better off than before" compares the deal with *no deal*. Fairness also compares it with *a fair deal*.

---

### Concrete-to-Abstract Model

#### The case: the Harbor District trial

Treat these details as stipulated (accepted as true for the sake of the test).

| Feature | Detail |
| --- | --- |
| Participants | 400 adults; typical income $2,000 a year |
| Payment | $500 each, about three months' income |
| Risk | Serious side effect in 2 of 1,000, so an expected total of 400 × 2 ÷ 1,000 = 0.8 people |
| Company's gain | $80,000,000 expected, after costs and the chance of failure |
| Afterwards | The trial clinic closes; the drug costs $300 a month, more than a typical monthly income |
| Consent | Explained in the local language, understanding checked, free to leave |

Total payments are 400 × $500 = $200,000. That is $1 for every $400 the company expects to earn.

This arithmetic does **not** prove unfairness. The company supplies money, science and the risk of failure. The numbers show what is being divided; deciding what share is fair is a value judgment.

#### First new idea: exploitation

**Exploitation** means taking unfair advantage of someone's weak position to get a benefit from them on unfair terms.

It can happen even when both sides gain and both agree. The volunteer gains $500 and check-ups. The worry is that the company can offer so little, and leave so little behind, *because* people here have few other options.

Exploitation does not automatically mean the deal should be banned. If a ban makes the company leave, volunteers may lose something they reasonably wanted. "This is unfair" and "this should be forbidden" are two separate conclusions.

#### Change one feature: pay $50,000

Now use controlled case variation. Keep everything else fixed and raise payment to $50,000, which is 25 years' income.

The share problem shrinks. A different problem may appear: a volunteer with a weak heart hides it to get in, or another stops listening when the risks are read out.

#### Second new idea: undue inducement

An **inducement** is something offered to encourage a yes. **Undue inducement** is an offer so powerful, given the person's circumstances, that it distorts how they weigh the risks, leading them to accept serious risk against their own considered interests.

A large or welcome offer is not automatically undue. Look for signs that judgment has failed: risks skipped over, health facts concealed, or refusal no longer considered at all. A threat is different again, because it promises to make you worse off if you refuse.

| Change to the offer | Exploitation worry | Undue inducement worry |
| --- | --- | --- |
| Very low pay | Usually rises | Usually falls |
| Very high pay | Usually falls | Can rise |
| Fair pay plus a strict, independently reviewed risk limit | Falls | Contained, because a swayed judgment cannot lead into grave danger |
| Continued access to the drug and clinic | Falls | Can rise if it is someone's only route to care |

So "pay them less to protect them" can trade one wrong for another.

#### Structural model

```mermaid
flowchart TD
    A["Proposed research or treatment deal"] --> C{"Consent: informed, understood, no threat?"}
    A --> J{"Judgment: does the offer swamp the weighing of risk?"}
    A --> T{"Terms: are burdens and benefits shared fairly?"}
    C -->|"No"| X1["Consent failure"]
    J -->|"Yes"| X2["Undue inducement"]
    T -->|"No"| X3["Exploitation"]
    I["Institutional incentives"] -.->|"can weaken"| C
    I -.->|"can reward"| J
    I -.->|"can tilt"| T
```

The three tests run side by side. Passing one does not pass the others.

**Invariant:** consent helps show that you *may* involve this person; it does not by itself show that the *terms* are fair.

#### Now name the clashing frameworks

| Framework | Question it presses here | Possible blind spot |
| --- | --- | --- |
| Consequentialism | Do volunteers and future patients end up better off? | A large total gain can hide a lopsided split |
| Deontology (respect for persons) | Did they agree, and are they being used merely as a means? | Agreement can be treated as settling the terms |
| Contractualism and the veil of ignorance | Would you accept these terms not knowing whether you would be the sponsor or the volunteer? | May reject a deal that real volunteers badly want |
| Care ethics | What is owed to people who came to depend on the clinic? | May favor those already in the relationship over patients elsewhere |
| Virtue ethics | What would a fair and practically wise research director offer? | Gives no exact amount |

From *Duties, Rights and Respect for Persons*: respect requires taking a person's yes seriously **and** not treating their need as a mere tool. From *Choosing Without Knowing Who You Will Be*: imagine holding either role before you judge the split.

#### Trace the incentives

- A sponsor that saves money wherever people accept less has a reason to seek out the poorest sites. Sites competing to host it may then offer weaker protections, a race to the bottom.
- A recruiter paid per volunteer has a conflict of interest: clear warnings cost them money.
- If success is measured by signed forms, staff can raise the signature count without raising understanding (Goodhart's law).
- A review board that depends on the sponsor's fees may not be an independent check.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: treatment for your genes

*A biotech company offers a costly treatment, free, to patients with a serious chronic illness who cannot afford it. In return they grant permanent, unlimited rights to their genetic data and tissue samples. Patients read the terms and accept gratefully.*

| Step | Diagnosis | Why this step matters |
| --- | --- | --- |
| 1. Decision-maker and options | The company and a hospital review board can accept the deal, reject it, or redesign it. Doing nothing leaves patients untreated. | A redesign prevents a false "this deal or nothing" choice. |
| 2. Stakeholders | Patients, doctors, company, future patients, and **relatives** who share genes but signed nothing. | The absent can bear privacy risks. |
| 3. Facts and values | Fact questions: does the treatment work, who can access the data? Value question: is permanent access an acceptable price? "Free treatment" is loaded, since patients give something. | Better evidence cannot settle the value question alone. |
| 4. Consent | Informed about the transfer, but not about future uses nobody can yet name. Consent to those is weak. | A signature covers only what a person could meaningfully understand. |
| 5. Undue inducement | Possible: the offer concerns health and may be the only route. Check whether patients actually weigh the data terms. | Need alone does not prove judgment has failed. |
| 6. Exploitation | Strong concern: rights far exceed what this treatment requires, cannot be reversed, and are obtained from people with no bargaining room. | Compare the deal with a fair one, as well as with no treatment. |
| 7. Incentives | The company's data grows more valuable with every signature and every added use. | This pushes toward function creep (data drifting into new purposes). |
| 8. Crux | May urgent need be used to buy unlimited, permanent access? Autonomy says let patients choose; fairness says limit what may be asked of them. | This locates the exact divergence. |

**Conditional verdict.** Reject the unlimited version; offer treatment with data use limited to named research, a way to withdraw future use, independent review and shared benefits. I would judge the original more favorably if the data could not identify patients or relatives, its uses were fixed and understood, and no narrower deal could fund the treatment.

**Moral remainder.** A redesign may make the company withdraw. Patients who wanted the original bargain would then lose something real, and that loss stays on the ledger.

#### Faded practice: the night-shift headset

*A hospital tests a headset meant to keep night nurses alert. The unit head, who also assigns shifts and promotions, runs the study. Volunteers get a bonus of two months' pay. Long-term effects on sleep are unknown. Nurses say they are keen.*

Steps 1–3 are done for you:

1. **Decision-maker and options:** the hospital can run it, stop it, or move control to an independent team.
2. **Stakeholders:** nurses, patients who rely on alert care, the unit head, future night workers.
3. **Facts and values:** sleep effects are a deeply uncertain fact; how much risk a bonus may buy is a value question.

> [!question] Complete steps 4–8  
> Assess consent, undue inducement, exploitation and incentives. Then state the crux, one redesign, and what would change your verdict.

> [!check]- Answer & Why  
> **Consent:** doubtful even though nurses are informed and keen. The person asking controls their shifts and careers, so refusing may feel costly (power asymmetry).
>
> **Undue inducement:** possible. Two months' pay may lead a nurse to hide sleep problems. The amount alone does not establish it.
>
> **Exploitation:** depends on whether nurses carry unknown risk while the hospital keeps gains such as longer shifts, with no care if harm appears. A generous bonus reduces the concern but does not remove it.
>
> **Incentives:** the unit head benefits from a positive result and may underreport fatigue (conflict of interest).
>
> **Crux:** can staff choose freely and fairly when the employer is also the researcher?
>
> **Redesign:** independent recruiters who do not tell the unit head who declined, health screening, stopping rules, paid care for harm, and no use of the headset to justify longer shifts without a separate review.
>
> **Would change my mind:** evidence that refusal is truly invisible to managers, risks are tightly limited, and nurses helped set the terms would make approval much more defensible.

#### Misconception repair

| Tempting claim | Counterexample | Repair |
| --- | --- | --- |
| "Informed consent makes it fair." | Harbor volunteers understand everything and still receive very little on terms shaped by their lack of options. | Test consent, judgment and terms separately. |
| "Disagreement means someone has a fact wrong." | As in *Same Camera, Two Residents*, shared facts can leave a value dispute: two reviewers agree on every Harbor number and still differ on a fair share. | Settle facts first, then name the competing values. |
| "A clear rule will resolve it." | "Do not over-induce" pushes pay down; "share benefits fairly" may push it up. | A rule can guide, but someone must judge how the values apply. |
| "We mean well, so we are not causing harm." | Kind staff recruit under per-person payments and a closing clinic; many reasonable acts add up to an unfair system. | Examine incentives and assign someone forward-looking responsibility. |

The opposite shortcut also fails: "Poor or sick people cannot consent." That treats need as if it erased autonomy and can become paternalism. Ask what support and what terms would make their choice fairer.

---

### Exit Check (Production & Transfer)

> [!question] Explain the mechanism  
> Why can raising a volunteer's payment reduce one ethical problem while creating another? Why does this not mean every high payment is wrong?

> [!check]- Answer & Why  
> A higher payment can give the volunteer a fairer share, reducing **exploitation**. The same money can dominate their attention or lead them to conceal risks, creating **undue inducement**. The two tests examine different things: the split, and the quality of judgment. A high payment is not wrong by size alone; if understanding holds, screening is sound and risk is tightly limited, it may simply be fair pay.

> [!question] Diagnose an unseen case  
> A company offers people with severe paralysis a free brain implant that lets them type by thought. It works well. Users understand the contract and are thrilled. The contract lets the company end software support at any time, after which the device stops working, and lets it keep and sell brain-signal data. The company is rewarded by investors for signing up users quickly.
>
> Unaided, diagnose it: consent, inducement, terms, stakeholders, incentives, clashing values, verdict and what would change your mind.

> [!check]- Answer & Why  
> **Consent:** users may understand the clauses, yet have limited grasp of what brain data could later reveal or what losing restored speech would be like.
>
> **Inducement:** regaining communication is enormously attractive. That is not enough to show undue inducement; look for evidence that users stopped weighing surgical risk or the shutdown clause.
>
> **Terms:** serious exploitation concern. Users bear surgery, dependency and privacy risk, while the company keeps the power to withdraw the benefit and profit from the data. Users can be far better off today and still be treated unfairly.
>
> **Stakeholders:** users, families and caregivers, future patients, and people in later data conversations whose words may be captured.
>
> **Incentives:** rewards for fast sign-ups favor optimistic explanations; data sales invite function creep; ending support may save money while the cost falls on users.
>
> **Clash:** autonomy and large present benefit against fairness, privacy and care for people made dependent.
>
> **Verdict:** allow only with guaranteed support or a funded handover to another provider, removal and health care if it ends, data sale off by default, and independent review. Blocking the implant has a cost: people may remain unable to communicate.
>
> **Would change my mind:** if these guarantees made the product impossible and users, supported by independent advisers, still judged temporary restored speech worth the known risks, a time-limited version with full disclosure could be defensible. Data sale would still need its own separate, refusable consent.

---

### Retention Anchors

**Core primitives**

- **Exploitation:** unfair advantage taken of a weak position, possible even with consent and mutual gain.
- **Undue inducement:** an offer that distorts the weighing of serious risk.

**Causal edges**

- Few alternatives → weak bargaining position → terms can become unfair.
- Very powerful offer → risk may be ignored or hidden → judgment can fail.
- Rewards for enrollment or data → pressure on warnings, limits and terms.

**Boundary conditions**

- Consent matters greatly and does not settle fairness.
- Need does not by itself cancel consent.
- A large payment is not automatically undue.
- Unfair does not automatically mean "ban it"; compare redesigns and the cost of doing nothing.

**Cold-case recall:** *Can they understand and refuse? Is their judgment still working? Are the terms fair? Who gains from not asking?*

**Next:** *Cold Case: Governance* runs the routine on decisions that can bind people who never agreed to them.
