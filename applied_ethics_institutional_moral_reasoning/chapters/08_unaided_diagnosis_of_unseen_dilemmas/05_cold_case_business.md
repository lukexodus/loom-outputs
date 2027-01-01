## Cold Case: Business

### Advance Organizer

**Where you are.** This is Chapter 8, where you diagnose dilemmas you have not seen before. All people and numbers below are invented.

**What you bring.** Your diagnostic routine is a fixed set of questions you run before judging: who decides, what the options are, who is affected, what is fact and what is value, where incentives push, where the exact disagreement lies, and what would change your verdict.

**The problem this solves.** Business dilemmas often arrive with a sentence that tries to end the discussion: *"If we don't do it, a competitor will."* You need to test that sentence, not simply accept or dismiss it.

**Two new tools:**

- **Duties to owners versus other stakeholders:** what a manager owes the people whose money is in the firm, compared with what the manager owes everyone else the decision affects.
- **The replaceability argument:** the claim that doing something is acceptable, or less bad, because someone else would do it in your place.

---

> [!question] Entry Prediction  
> Mara runs a software firm. A warehouse company wants a tool that times every pause its 200 workers take and automatically flags the 10 slowest each week for possible dismissal.
>
> Her sales lead says: "If we refuse, our rival Bytewell will build it. The workers get tracked either way."
>
> Suppose there is a 60 in 100 chance Bytewell really would build the same tool. What has the sales lead's argument shown?
>
> - **A.** Mara has no responsibility if she builds it.
> - **B.** Her choice makes a smaller difference to what happens, but still some difference.
> - **C.** Nothing. What a rival does is irrelevant.
>
> Commit to a letter and a reason before opening.

> [!check]- Answer & Why  
> **B.** If Mara builds it, 200 workers are tracked. If she refuses, the expected number is 60 in 100 of 200, which is 120. Her choice changes the expected total by 80 workers.
>
> **A fails** because the rival is not certain to build it. Even if it were certain, you would still need to argue that only the final result matters.
>
> **C fails** because what happens after a refusal is a real fact about the consequences. A good diagnosis uses it without letting it decide everything.

---

### Concrete-to-Abstract Model

#### The grounded case

Mara's contract is worth $900,000. Without it, she must lay off 6 of her 30 staff. Two early investors put their retirement savings into the firm. The warehouse workers are not Mara's customers or employees, and nobody has asked them.

Obligations point in different directions:

| Who | What Mara may owe them | Source of the duty |
| --- | --- | --- |
| Owners (the two investors) | Careful, honest use of their money in pursuit of their goals | She acts on their behalf |
| Her staff | Fair treatment, and real weight on their jobs | Promises, trust, dependency |
| Warehouse workers | Not to help impose serious harm or disrespect on them | They are affected, even though they pay her nothing |

#### New tool 1: owners versus other stakeholders

Mara is an **agent** (someone acting for another). The investors are her **principals** (the people she acts for). Two serious positions disagree about what follows.

- **Owner-first view:** A manager's main job is to serve the owners' goals, within the law and without deception. Managers who spend owners' money on their own moral preferences break trust.
- **Stakeholder view:** Workers, customers and neighbors have claims that count in their own right, even when honoring them earns less.

Neither view has to be greedy or naive. Both can also accept one limit: **an owner cannot give a manager a permission the owner never had.** If it would be wrong for the investors to do something themselves, hiring Mara to do it does not make it right. The real dispute is about which acts are wrong, and how much extra weight owners' goals get among the permitted ones.

#### New tool 2: the replaceability argument

Rebuild the sales lead's argument charitably, with its unstated premises showing:

1. If we refuse, someone else will do it. *(stated)*
2. The result will be the same. *(unstated)*
3. Only the result matters to what I am responsible for. *(unstated)*
4. So my doing it adds no wrong. *(conclusion)*

Premises 1 and 2 are mostly factual claims. Premise 3 is a value claim. Each needs its own test.

```mermaid
flowchart TD
    A["Claim: if we don't, a competitor will"] --> B["1. LIKELY? Chance out of 100 that someone else does it"]
    B --> C["2. SAME? Same harm, same people, same size"]
    C --> D["Count the difference YOUR choice makes"]
    D --> E["3. MINE? Is anything wrong in doing it myself?"]
    E --> F["4. MOVABLE? Can my choice change what others do?"]
    F --> G["Weigh duties to owners and to others"]
    G --> H["Conditional verdict"]
```

#### Counting the difference

When a rival would take your exact place:

$$
\text{difference} = H_{\text{you}} - \frac{c}{100} \times H_{\text{rival}}
$$

Here $H$ is the number harmed by each firm's version, and $c$ is the chance out of 100 that the rival does it if you refuse.

| Situation | $H_{\text{you}}$ | $c$ | $H_{\text{rival}}$ | Difference |
| --- | --- | --- | --- | --- |
| Rival is certain, same tool | 200 | 100 | 200 | 0 |
| Rival is likely, same tool | 200 | 60 | 200 | 80 more harmed |
| Rival is unlikely | 200 | 20 | 200 | 160 more harmed |
| Rival is certain, harsher tool | 200 | 100 | 300 | 100 **fewer** harmed |

The last row matters. Replaceability is sometimes a strong reason, especially if your version protects people better. The first row is the only one where the two outcomes are identical, and even there premise 3 is still undefended.

Watch for **motivated reasoning**: someone who wants the $900,000 has a reason to guess that $c$ is high. Ask what evidence supports the number.

> **Invariant:** "Someone else would do it" is a premise to test. It can shrink the difference your choice makes. It cannot, by itself, show that you do nothing wrong.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the quiet renewal

Devon manages a company selling repair plans for home appliances. Rivals renew plans automatically at a higher price, announced only in small print. Devon currently sends a clear reminder. The board (the people the owners choose to oversee managers) wants him to copy the rivals. "Customers get this everywhere," one says.

Stipulated facts: quiet renewal would charge 800 customers an extra $100 each for plans they would otherwise drop. If Devon keeps his reminder, rivals' lower advertised prices would draw 200 of those 800 away, and they would be charged the same way there. The main owner is a pension fund for retired bus drivers. Devon's bonus depends on the renewal rate.

| Step | Diagnosis | Why this step comes here |
| --- | --- | --- |
| **1. Decider and options** | Devon and the board. Copy rivals; keep the reminder; offer automatic renewal with a clear price notice and easy cancelling; seek a shared industry rule. | Listing options early stops "copy or lose" from looking like the only choice. |
| **2. Stakeholders** | Pensioner-owners, the 800 customers, other customers, staff, future customers. | The 800 are absent from the boardroom. Name them before weighing. |
| **3. Fact and value** | Fact: some people miss small print. Value: whether their payment counts as agreed to. "Standard practice" bundles "common" with "acceptable". | More sales data cannot settle what counts as consent. |
| **4. Incentives** | Devon's bonus rises when people fail to notice. The renewal rate is a proxy for satisfied customers, and quiet renewal inflates it. | This is a conflict of interest and Goodhart's law: a measure used as a target stops measuring well. |
| **5. Likely? Same?** | Rivals charging *their own* customers does not charge Devon's. Only the 200 who would leave are replaceable. Difference: $800 - 200 = 600$ people, or $60,000 a year. | "Rivals do it" and "rivals would do it *to these people*" are different claims. |
| **6. Mine?** | Devon's firm would take money while relying on customers not noticing. That uses them merely as a means, however many others do it. | This reason survives whatever the count says. |
| **7. Movable?** | He can ask rivals or a regulator for a clear-notice rule applying to everyone. Keep this open and lawful; never agree on prices privately. | In a race nobody wants, changing the shared rule can beat quitting alone or joining in. |
| **8. Owners and others** | The pensioners' income is a real claim. It does not stretch to money obtained without meaningful consent. | Apply the limit: the owners had no permission to do this themselves. |

**Now name the frameworks.** Judging by results (consequentialism) weighs the harm to 600 people against gains to owners. Duty-based ethics (deontology) asks whether customers are used without consent. Virtue ethics asks what honest dealing requires. Contractualism asks whether a customer could reasonably reject a rule allowing hidden price rises.

**Crux:** Does not cancelling count as agreeing, when the firm knows many people have not seen the price?

**Conditional verdict:** Keep a clear notice, offer easy automatic renewal, and push for a shared rule. I would change my mind about the current small print if good evidence showed that nearly all affected customers understood the new price and wanted to renew.

**Moral remainder:** The pensioners may earn less, and Devon should tell the board that plainly rather than pretend honesty is free.

---

#### Faded practice: the midnight offer

Priya owns a small design studio. A game company asks her to design pop-up offers aimed at players who spend heavily late at night. As specified, 500 players would be pushed into purchases they later regret. A rival studio would deliver the same design with a 90 in 100 chance.

Priya could also propose a version with a spending limit, which would leave 300 players harmed. Assume the client would accept it. If Priya simply refuses, the rival builds the original with the same 90 in 100 chance.

> [!question] Complete the diagnosis
>
> 1. Find the difference for (a) building the original and (b) building the limited version, each compared with refusing.
> 2. Run the **Mine?** check.
> 3. State the crux in one sentence.

> [!check]- Answer & Why  
> **1.** Refusing gives an expected $0.9 \times 500 = 450$ harmed players.
>
> - Original: $500 - 450 = 50$ **more** harmed.
> - Limited: $300 - 450 = -150$, so 150 **fewer** harmed than by refusing.
>
> **2.** The limited version still deliberately targets moments when people may resist poorly. That can be exploitation (taking unfair advantage of a weakness), even though fewer people are harmed. "Better than the rival" is not the same as "acceptable".
>
> **3.** One good crux: *May Priya take part in exploiting 300 players in order to spare an expected 150?*
>
> A results-based view leans toward the limited version. A duty-based view may treat targeting weakness as off limits, unless the harm prevented is large enough to cross a threshold where the limit yields. A fourth option deserves a look: offers that do not target late-night heavy spenders at all.

---

#### Misconception repair: "Someone else would do it anyway, so it isn't on me"

The mistake is the word **so**. Three gaps sit between the two halves.

1. **The outcome may not be the same.** A rival may be unlikely, slower, smaller in reach, or acting on different people.
2. **Who does it can matter.** Imagine you find a wallet and say, "The next person would take the cash." Even if that is certainly true, most people judge that *you* still took it. That intuition is evidence against premise 3, though not final proof.
3. **The argument can make itself true.** If five vendors each say "another will build it", all five stand ready to build. Had all five declined, there might be no tool.

The repair is **not** "competitors never matter." Their behavior can change which option does the most good, as Priya's case shows. It has to be shown, not assumed.

| Tempting shortcut | Why it fails here |
| --- | --- |
| "We only disagree because someone has the facts wrong." | Devon and the board can agree on every number and still dispute what counts as consent. |
| "A rule will settle it." | "Obey the law and serve owners" does not say whether legal small print is honest, or how much owners' gains may cost others. |
| "We mean well, so our system won't do harm." | A kind manager with a bonus tied to renewals can still run a process that profits from confusion. Check incentives and add independent review. |

---

### Exit Check (Production & Transfer)

Attempt both without looking back.

> [!question] 1. Causal explanation  
> Why can a rival's readiness to do something reduce the difference your choice makes without removing your responsibility?

> [!check]- Answer & Why  
> The difference depends on comparing what happens if you act with what happens if you refuse. A likely rival raises the expected harm after refusal, so the gap shrinks.
>
> Responsibility also depends on things the gap does not measure: whether you personally violate someone's claim, join in a wrong, or break a role obligation. To get from "small difference" to "no responsibility", you must add and defend the premise that only the difference matters.

> [!question] 2. Cold case: the solvent contract  
> Lena manages a family-owned waste-hauling firm. A factory offers a contract to store 100 drums of used solvent at a legal but poorly lined site above a village's wells.
>
> - Over 20 years there is a 5 in 100 chance of leaking into the water of 300 households.
> - If Lena refuses, there is a 70 in 100 chance another hauler takes the same job to the same site.
> - The contract earns $200,000 profit.
> - Lena could instead have the drums properly treated, removing this risk. She would have to pay the $150,000 cost herself.
>
> Diagnose the case and give a conditional verdict.

> [!check]- Answer & Why  
> A strong answer covers the following. Your verdict may differ if your reasons are clear.
>
> **Decider and options:** Lena, answering to the family owners. Accept the cheap site, refuse, treat the drums, or also seek a stricter rule for all haulers.
>
> **Stakeholders:** Owners, staff, factory, village households, and future residents who cannot speak now.
>
> **Count:**
>
| Lena's option | Expected households affected | Profit |
| --- | --- | --- |
| Cheap site | $0.05 \times 300 = 15$ | $200,000 |
| Refuse | $0.70 \times 15 = 10.5$ | $0 |
| Treat | 0 | $50,000 |
>
> Accepting the cheap site adds 4.5 expected households compared with refusing. Treating avoids 10.5 compared with refusing, and still earns money.
>
> **Likely? Same?** Ask where the 70 comes from. The expected figure also hides the worst case: all 300 households could lose safe water.
>
> **Mine?** Legal does not settle ethical. Lena would be the one placing a serious, unconsented risk on people who gain nothing. The cost falls outside the deal (an externality).
>
> **Movable?** A lining or treatment rule for all haulers would stop careful firms from being undercut.
>
> **Owners versus others:** Treatment gives up $150,000 of possible profit. An owner-first view still has to ask whether the owners could rightly impose this risk themselves. A stakeholder view gives the households' claim direct weight.
>
> **Sample verdict:** Treat the drums, and tell the owners the cost openly. I would reconsider if strong independent evidence showed the site's leak risk was negligible, or if paying for treatment would sink the firm, in which case refusing remains an option.
>
> **Crux:** May Lena trade a risk to people outside the deal for $150,000 more to those inside it, partly because someone else probably would?

---

### Retention Anchors

**Core primitives**

- **Owners versus others:** A manager acts for owners, but owners cannot authorize what they had no right to do.
- **Replaceability argument:** "Another would do it, so my doing it matters less or not at all."
- **Four checks:** Likely? Same? Mine? Movable?

**Causal links**

- Higher chance of a true substitute → smaller difference made by your choice.
- Everyone relying on substitutes → a race to the bottom that confirms their own prediction.
- Reward tied to a proxy → pressure to call harm "standard practice".

**Boundary conditions**

- A rival acting on *other* people is not replacing you.
- If your version is substantially safer, taking part may reduce harm, but still run **Mine?**
- A small expected difference can hide a severe worst case.
- A results count does not by itself settle duties, consent or complicity (sharing in another's wrong).
