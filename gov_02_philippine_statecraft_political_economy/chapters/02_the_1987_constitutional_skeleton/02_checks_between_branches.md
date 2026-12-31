## Checks Between Branches

**Refresher (ch02.it01):** Congress holds the power of the purse, but it cannot raise the President's recommended appropriations, and the President can veto single items in a budget.

### Advance Organizer

You are building an actor map of the 1987 Constitution. Earlier units asked who decides, who pays and who can check. This unit opens up the third question.

The problem it solves: a news item says a measure was "approved", but approval is rarely the last step. Another branch may still be able to stop it, examine how it is carried out, remove an official or cancel the act. Your job is to find each of those points.

Three tools are new:

1. **Veto and two-thirds override**
2. **Oversight and impeachment**
3. **Judicial review for grave abuse of discretion**

> [!question] Entry Prediction  
> Congress passes a bill creating a special economic zone (an area with its own business and tax rules). The President thinks it is risky for public money.
>
> 1. Can the President kill it by simply never signing it?
> 2. Suppose the bill dies. Can the Supreme Court write a corrected version and make it law?

> [!check]- Answer & Why
>
> 1. **No.** If the President does not send a veto to Congress within 30 days of receiving the bill, it becomes law without a signature.
> 2. **No.** The Court decides disputes about whether acts are lawful. It does not pass bills.
>
> Both answers follow one pattern: each branch has a specific move with specific limits.

### Intuition to Formalism (Concreteness Fading)

#### Concrete case 1: the Bulacan ecozone veto

Congress passed a bill creating a special economic zone beside the new Bulacan airport. In July 2022 President Marcos vetoed it, citing large fiscal risks. Officials also pointed to defects such as an exemption from Commission on Audit review. Without the veto, it would have become law on July 4. [mb](https://mb.com.ph/2022/07/02/marcos-vetoes-bill-creating-bulacan-airport-city-special-economic-zone-fiscal-risks-cited)[abs-cbn](https://abs-cbn.com/business/07/04/22/peza-backs-marcos-veto-of-bulacan-ecozone)

A **veto** is the President's formal rejection of a bill, sent back with reasons. It goes to the chamber (House or Senate) where the bill started.

Congress can answer with an **override**:

- The first chamber must pass the bill again with two-thirds of **all** its Members.
- The other chamber must then do the same.
- If both succeed, the bill becomes law despite the President.

$$
\text{yes votes needed} = \tfrac{2}{3} \times \text{all Members (round up)}
$$

| Chamber | All Members | Yes votes needed |
| --- | --- | --- |
| Senate | 24 | 16 |
| House (illustrative size) | 312 | 208 |

This is a high bar. As of 2022 reporting, an override had never happened. [Unverified] I did not confirm that none has occurred since. [mb](https://mb.com.ph/2022/4/19/drilon-says-he-doubts-reversing-presidents-veto-of-sim-card-registration-bill-is-possible)

**Boundary:** selective rejection (the item veto) is available only for appropriation, revenue and tariff bills (a tariff is a tax on imports). Other bills are accepted or rejected whole.

#### Concrete case 2: watching and removing

**Oversight** is Congress examining how the government uses its powers and money. Its tools include:

- inquiries held to inform lawmaking (Art. VI, Sec. 21)
- question hours with department heads (Sec. 22)
- budget hearings

Example: a Senate committee may question defense officials about naval readiness in the West Philippine Sea, then act through a new law or the next budget. The hearing itself does not let senators order a ship to sail.

Oversight also stops short of running the law. In *Abakada v. Purisima* (2008), the Supreme Court struck down a rule that let a congressional committee approve an agency's implementing rules. (Implementing rules are an agency's detailed instructions for carrying out a law.) [elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/1/39485)

**Impeachment** targets a person, not a policy (Art. XI).

| Step | Rule |
| --- | --- |
| Who can be impeached | President, Vice President, Supreme Court justices, members of Constitutional Commissions (such as the audit and election commissions), Ombudsman (the chief graft investigator) |
| Grounds | Culpable violation of the Constitution, treason, bribery, graft and corruption, other high crimes, betrayal of public trust |
| House | Impeaches (formally charges) with at least one-third of all Members |
| Senate | Tries the case; conviction needs two-thirds of all Members |
| Penalty | Removal and disqualification from office; criminal cases remain possible |
| Timing limit | No more than one impeachment proceeding against the same official within a year |

#### Concrete case 3: the Court and the local share

The Constitution gives local governments a just share of **national taxes**. The Local Government Code (a Republic Act) set that share at 40% of national **internal revenue** taxes, a narrower pool that left out collections such as customs duties.

In the *Mandanas-Garcia* case, the Supreme Court declared the words "internal revenue" unconstitutional and affirmed that ruling in 2019. The larger share applied going forward, starting in 2022. [Wikipedia](https://en.wikipedia.org/wiki/Mandanas-Garcia_ruling)[pidswebs.pids.gov.ph](https://pidswebs.pids.gov.ph/CDN/NEWS/04_26_bm.pdf)

Look at what the Court did. It removed words that conflicted with the Constitution. Congress's 40% rate stayed.

**Judicial review** is the courts' power to test whether a government act is lawful. The 1987 Constitution (Art. VIII, Sec. 1) includes the duty to decide whether any branch committed **grave abuse of discretion**. In plain words, this means using power so arbitrarily that the official effectively had no authority to act that way. A choice that is merely unwise, or a minor error, is not enough.

The Court also needs an entry ticket:

- a real dispute
- a challenger who is directly affected
- a constitutional issue raised early and necessary to the result

It cannot go looking for problems.

#### Representation: walk the measure (flow diagram)

```mermaid
flowchart TD
    B["Bill passes House and Senate"] --> P{"President's move within 30 days"}
    P -->|Signs| L["Law"]
    P -->|No veto sent| L
    P -->|Vetoes| H1{"Originating house: two-thirds of all Members?"}
    H1 -->|No| D["Bill stays dead"]
    H1 -->|Yes| H2{"Other house: two-thirds of all Members?"}
    H2 -->|No| D
    H2 -->|Yes| L
    L --> E["Executive carries out the law"]
    E --> O["Oversight: inquiry, question hour, budget hearing"]
    O -->|Findings| N["New bill or next budget"]
    E --> C{"Proper case filed in court?"}
    C -->|Yes| G{"Unconstitutional or grave abuse?"}
    G -->|Yes| V["Court voids the act or the bad part"]
    G -->|No| S["Act stands"]
    E -->|Official's conduct| I["Impeachment: House charges, Senate tries"]
```

#### Abstract invariant

> For every check, name five things: **who** acts, **on what**, **what triggers it**, **what bar must be cleared**, and **what it cannot do**.

If you cannot fill all five, you have not yet diagnosed the check.

### First-Principles Mechanism & Misconceptions

#### Why the branches can interfere with each other

Each branch holds a different kind of power. Congress makes law and funds it, the President carries it out, and courts decide disputes about it. If each could act with no possible answer from the others, a mistake or abuse would have no institutional stop. The design separates the **main jobs** and then gives the others **limited moves** against them.

This also applies your replacement test. Replace every official with an honest successor: the 30-day clock, the vote thresholds and the need for a proper court case all remain. Character affects choices, but it does not explain the whole outcome.

#### Misconception 1

**Predict:** "Separation of powers means each branch leaves the others alone."

**Refute:** A veto stops Congress. An override defeats the President. Impeachment can remove a Supreme Court justice. The Court can void a law.

**Repair:** Separation means no branch takes over another's main job. It still allows defined checks. *Abakada* shows both halves: Congress may examine implementation, but may not reserve itself an approval step outside lawmaking.

#### Misconception 2

**Predict:** "If Congress failed to pass a needed law, the Supreme Court can write it."

**Refute:** A court ruling needs a proper dispute. A law needs passage by both chambers and then presentment (delivery to the President), or an override. A ruling goes through none of those steps.

**Repair:** The Court can interpret, void, and in proper cases order officials to perform a legal duty. It cannot choose a new tax rate, design a program or pass a bill. *Mandanas* changed how much money flowed by removing words, not by drafting a new fiscal law.

**A related trap:** a larger local share does not by itself produce better local services. It changes who has money. Capacity and incentives still shape what happens in Batangas, Cebu or Maguindanao.

#### Boundary case: two checks collide

This is recent, and the status is as of 30 December 2026.

- In July 2025 the Supreme Court nullified an earlier impeachment of Vice President Sara Duterte. [Wikipedia](https://en.wikipedia.org/wiki/Second_impeachment_of_Sara_Duterte)
- The House impeached her again on May 11, 2026, with 257 votes. [Wikipedia](https://en.wikipedia.org/wiki/Second_impeachment_of_Sara_Duterte)
- With four senators reported unable to participate, the Senate counted its two-thirds from those able to take part, making the bar 14 instead of 16.
- On December 9 the Court, voting 9-5, dismissed the challenges as a **political question**: a matter the Constitution leaves to another branch to settle. It also said the two-thirds requirement itself still binds the Senate. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/press-briefer-december-11-2026/)
- On December 17 the Senate convicted her 15-4-1, removing and disqualifying her. [manilatimes](https://www.manilatimes.net/2026/12/17/news/sara-duterte-convicted/2493290)
- A motion for reconsideration (a request to rethink the ruling) was filed before the verdict. I found no decision on it. [mb](https://mb.com.ph/2026/12/15/vp-sara-2-senators-ask-sc-to-reconsider-ruling-on-impeachment-conviction-threshold)

**Diagnosis:** 15 votes clears a bar of 14 but not a bar of 16. The counting rule was therefore decisive on that tally. The case also shows that broad judicial review still has contested edges; justices disagreed about where this one lay.

[Inference] The ruling concerned an impeachment vote, so it does not by itself settle how votes for a veto override should be counted.

### Contrasting Cases

| Case | Who checks | Acts on | Bar to clear | What it cannot do |
| --- | --- | --- | --- | --- |
| Bulacan ecozone veto | President | A passed bill | Veto sent within 30 days | Rewrite the bill and sign the rewrite |
| Implementing-rules inquiry | Congress | How a law is carried out | Proper legislative purpose | Require its committee's approval of the rules |
| VP impeachment | House, then Senate | An official | One-third to charge, two-thirds to convict | Impose a prison sentence |
| *Mandanas* | Supreme Court | Words in a law | Proper case and constitutional conflict | Set a new percentage share |
| **Non-example:** a senator's speech attacking a veto | Nobody, legally | Public opinion | None | Change the bill's status |

The non-example may matter politically, but it has no legal effect on the measure.

**Regional contrast:** in 2024 the Court upheld the Bangsamoro Organic Law (the Republic Act creating the Bangsamoro regional government) but ruled that Sulu was not part of the region, since Sulu's voters had rejected it. A law affecting Mindanao and Sulu must be read against how particular places voted. "Manila approved it" does not describe the whole constraint.

#### Worked example (hypothetical)

Congress passes a bill creating a food-processing zone in Northern Mindanao. One clause says a congressional committee must approve the zone's implementing rules. The President vetoes the whole bill.

| Step | Finding | Why |
| --- | --- | --- |
| 1. Classify the bill | No item veto; the veto covers the whole bill | It is not an appropriation, revenue or tariff bill |
| 2. Find the next move | Override, starting in the originating chamber | A veto returns the bill there |
| 3. Compute the bar | House 208 of 312; Senate 16 of 24 | Two-thirds of all Members |
| 4. Count the votes | House 230, Senate 17: override succeeds | Both chambers clear the bar |
| 5. Test implementation | Committee-approval clause is open to challenge | It resembles the device struck down in *Abakada* |
| 6. Limit the remedy | Court may void that clause; the rest can stand if it works without it | Review removes the defect and does not design a new zone |

**Lesson:** surviving one check does not protect a measure from the next.

#### Faded example (hypothetical)

Cebu officials claim that a national agency circular (a written instruction) leaves ₱50 billion of national tax collections out of the pool used for local shares. The rate is 40%.

> [!question] Fill the blanks
>
> 1. Combined local share at stake: ____
> 2. Which check do the officials use? ____
> 3. What must they show? ____
> 4. What can the winner obtain? ____
> 5. What can Congress do separately? ____

> [!check]- Answer & Why
>
> 1. $0.40 \times 50 = 20$, so **₱20 billion** for all local governments together, not for Cebu alone.
> 2. **Judicial review**, through a proper case.
> 3. That the exclusion conflicts with the Constitution or statute, or is a grave abuse. Disagreeing with the agency's policy is not enough.
> 4. A ruling voiding the unlawful exclusion and directing lawful computation. The Court does not pick a new rate, and timing of the remedy is a separate issue.
> 5. **Oversight:** question the agency, use budget hearings and, if the statute is unclear, pass a clearer law.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A President receives a bill and objects to it. Trace every route from there to "law" or "no law".

> [!check]- Answer & Why  
> Signature makes it law. So does 30 days without a veto being sent. A timely veto stops it unless the originating chamber and then the other chamber each pass it with two-thirds of all Members. Even after it becomes law, a court may void it in a proper case. The last step matters because enactment does not guarantee validity.

> [!question] 2. Discrimination  
> Name the tool in each:  
> (a) A committee asks why irrigation funds in Iloilo went unused.  
> (b) The House charges the Ombudsman with betrayal of public trust.  
> (c) A directly affected fishing group asks the Court to void an agency act as arbitrary.  
> (d) The President rejects a tariff line in a tariff bill.

> [!check]- Answer & Why  
> (a) **Oversight**, because it examines implementation.  
> (b) **Impeachment**, because it targets an official for removal.  
> (c) **Judicial review for grave abuse**. "Arbitrary" must still be proved.  
> (d) **Item veto**, available because it is a tariff bill.

> [!question] 3. Transfer: industrial policy  
> A bill (not appropriation, revenue or tariff) to support sugar-linked manufacturing in Western Visayas is vetoed. It started in the House. The override gets 210 of 312 House votes and 15 of 24 Senate votes. What happens? Can affected planters ask the Court to enact it because the region needs jobs?

> [!check]- Answer & Why  
> The House clears 208, but the Senate misses 16, so the **override fails**. The planters cannot get the bill enacted by the Court. Economic need may be real, but it gives the Court no lawmaking power. Their route is a new bill, using hearings to answer the veto objections.

> [!question] 4. Transfer: foreign-service dilemma  
> After a West Philippine Sea incident, one Senate committee wants to (a) investigate the foreign affairs department's response and (b) issue a resolution ordering it to recall an ambassador. What can each do?

> [!check]- Answer & Why  
> (a) The inquiry is valid oversight if it serves lawmaking and respects the rights of those appearing.  
> (b) A resolution can express a view, but it is not a law and does not take over the executive's diplomatic decision. It was never presented to the President for approval or veto. Congress can still use legislation and the budget within constitutional limits.

> [!question] 5. Spiral link  
> For the *Mandanas* dispute, answer: who decides, who pays, who can check? Then say which offices do which.

> [!check]- Answer & Why  
> **Decides:** Congress sets the statutory rate and the executive computes and releases the share. **Pays:** the national tax pool, so money sent locally is unavailable for national spending. **Checks:** the Supreme Court tests legality, and Congress oversees implementation. Governors and mayors receive and spend shares with their local councils; receiving money does not give them power to rewrite the national formula.

### Retention Anchors

**Primitives**

- Veto: the President rejects a bill with reasons.
- Override: two-thirds of all Members in each chamber.
- Oversight: examine and question, without running implementation.
- Impeachment: House charges, Senate tries, the target is an official.
- Grave abuse: far more than a bad or mistaken policy choice.

**Causal edges**

- Timely veto → bill stops unless overridden.
- No veto within 30 days → law.
- Oversight findings → new law or budget action.
- Proper case + constitutional violation → act or part voided.
- Change the vote-counting base → the outcome can change.

**Refuted**

- "Separate" does not mean "unable to check".
- The Supreme Court cannot pass the bill Congress did not.
- A check's existence does not guarantee that anyone can trigger it or clear its bar.

**Diagnosis sentence:** *This actor can use this check on this act if this trigger and bar are met, but cannot do this.*
