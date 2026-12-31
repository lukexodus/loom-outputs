## A Budget Case: The Power of the Purse Has Edges

### Advance Organizer

**Where you are.** This unit opens Chapter 2, the 1987 Constitutional Skeleton. In Chapter 1 you mapped who holds authority. Here you test one authority, control of public money, against its written limits.

**Three refreshers:**

- **Who Decides, Who Pays, Who Can Check:** map the actor who acts, the people who bear the cost, and whoever can stop or test the act.
- **Rules With Ranks:** the Constitution outranks a Republic Act, and the yearly budget is a Republic Act.
- **Following Public Money:** an appropriation is legal permission to spend. It is not cash in hand, and it does not prove anything was built.

**Problem solved.** When a headline says "Congress added billions," you will be able to test whether it could, and say who could challenge it.

**Terms you need first:**

| Term | Plain meaning |
| --- | --- |
| National Expenditure Program (NEP) | The President's proposed budget |
| General Appropriations Act (GAA) | The yearly budget law |
| Programmed appropriations | Spending permission backed by the government's expected funding |
| Unprogrammed appropriations | Standby permission, usable only if stated extra funding appears |
| Bicameral conference committee ("bicam") | Senators and representatives who reconcile the two chambers' versions of a bill |
| Lump sum | One amount with no breakdown of what it will pay for |

> [!question] Entry Prediction  
> Figures are invented. The President proposes ₱900 billion programmed and ₱100 billion unprogrammed. Congress passes ₱900 billion programmed and ₱160 billion unprogrammed. A sponsor says, "The extra ₱60 billion is only standby money, so no limit is broken."
>
> Is the increase allowed? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No**, under the Supreme Court's October 2026 ruling. The limit covers programmed and unprogrammed amounts added together. The President recommended ₱1,000 billion and Congress passed ₱1,060 billion. Calling the extra amount "standby" does not remove it from the total.

### Concrete-to-Abstract Model

#### The case: the 2024 budget

In *Lagman v. Congress*, decided October 7, 2026, the Supreme Court examined the 2024, 2025 and 2026 budget laws.

For 2024, unprogrammed appropriations rose from ₱281.9 billion in the President's proposal to ₱731.4 billion in the enacted law. That is an added ₱449.5 billion, about 159% more than proposed. [ditosapilipinas](https://www.ditosapilipinas.com/national/news/article/10/22/2026/supreme-court-voids-2024-2025-budgets-2026-unprogrammed-appropriations/3541)

The mechanism matters more than the number. The bicam moved programs from the programmed side to the unprogrammed side and raised certain standby items. The Court found this created artificial room on the programmed side, which was then filled with larger allocations. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/10/20261020-PR-Cases-Lagman-v-Congress-FINAL.pdf)

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![Before and after trays. Blocks move from a programmed tray to a standby tray, new blocks fill the gap, and the combined total rises above the President's proposed level.](Attachments/ch02_it01_v1.jpg)
*Moving items out makes room for new ones, so the combined total climbs past the President's.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

**Reading the picture:** the large tray is programmed spending, the small one is standby spending, and the dashed line is the President's total. The analogy breaks in one place. A moved block is still physically there, but a moved program becomes less certain, because it now waits for extra funding.

#### Three tools in the Constitution

**1. Congressional power of the purse.** Article VI, Section 29(1) says no money leaves the Treasury except under an appropriation made by law. Congress makes that law. Under Section 24, appropriation bills start in the House, and the Senate may propose amendments. This gives Congress real control: without its law, the permission to spend does not exist.

**2. The bar on raising the President's recommendation.** Article VI, Section 25(1) states:

> "The Congress may not increase the appropriations recommended by the President for the operation of the Government as specified in the budget."

The Court held that this ceiling applies to programmed and unprogrammed appropriations taken together. The working test is: [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/10/20261020-PR-Cases-Lagman-v-Congress-FINAL.pdf)

$$
\text{final programmed} + \text{final unprogrammed} \le \text{President's recommended total}
$$

Why have such a rule? The President's side prepares the budget with an estimate of what can be funded. If legislators could keep adding, permissions could outrun that plan.

**3. Presidential item veto.** Article VI, Section 27(2) lets the President reject particular items in an appropriation, revenue, or tariff bill while the items not objected to remain unaffected. Think of it as crossing out a line. It does not let the President add money or write a new line.

#### Where each tool acts

```mermaid
flowchart TD
    P["President submits proposed budget"] --> H["House passes budget bill"]
    H --> S["Senate amends"]
    S --> B["Bicam reconciles differences"]
    B --> R["Both chambers ratify"]
    R --> V{"President reviews each item"}
    V -->|"Item vetoed"| X["Item left out of signed law"]
    V -->|"Item accepted"| G["Budget law (GAA)"]
    C["Ceiling: combined total not above President's"] -.->|"limits"| H
    C -.->|"limits"| S
    C -.->|"limits"| B
    G --> Q["Challenger files a case"]
    Q --> SC["Supreme Court tests law against Constitution"]
    G --> M["Release and spending"]
```

**Invariant:** Congress decides *whether* spending is authorized, but it decides inside limits set by a higher rule. A majority vote and a presidential signature do not cancel those limits. The 2024 budget was passed and signed, and it still failed.

#### Who could challenge?

The challengers in this case included groups of petitioners led by Edcel Lagman and Aquilino Pimentel III, a civic movement (Filipinos for Peace, Justice and Progress), and a group including Edgar Erice and Leila de Lima. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/10/20261020-PR-Cases-Lagman-v-Congress-FINAL.pdf)

So a challenge need not come from the government. A challenger still needs **standing**, meaning the court accepts that this person or group may bring this case. Legislators, taxpayers and civic groups have often been allowed to bring public-money cases, but it is not automatic.

### Worked → Faded Practice + Misconception Repair

#### Worked example (invented figures)

The President proposes ₱500 billion programmed, including classrooms, and ₱50 billion unprogrammed. The bicam moves ₱40 billion of classrooms to unprogrammed and fills the programmed gap with new road projects.

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Fix the baseline | 500 + 50 = 550 | The ceiling is measured from the President's recommendation, not from last year's budget or the House version. |
| 2. Total the final version | 500 + (50 + 40) = 590 | Both kinds of appropriation count. |
| 3. Compare | 590 − 550 = 40 over | The programmed side looks unchanged at 500, which hides the increase. |
| 4. Trace the risk | Classrooms now need extra funding before release | A school can keep its line on paper and lose its certainty. |
| 5. Locate checks | Before signing: item veto. After enactment: court case. | Timing decides which actor can act. |

**Diagnosis:** the combined total is the binding constraint. It stops the plan before any question about road quality arises.

An item veto here has a limit. Striking a road item can lower the total, but it cannot move the classrooms back to the programmed side.

#### Your turn: faded example

> [!question] Complete the diagnosis  
> Figures are invented. The President proposes ₱800 billion programmed and ₱80 billion unprogrammed. The final bill has ₱770 billion programmed and ₱120 billion unprogrammed. The unprogrammed side includes ₱30 billion for "various priority needs," with no breakdown.
>
> 1. Baseline total: ______
> 2. Final total: ______
> 3. Ceiling result: ______
> 4. A second problem, separate from the total: ______
> 5. Would cutting unprogrammed to ₱110 billion fix everything? ______

> [!check]- Answer & Why
>
> 1. **₱880 billion.**
> 2. **₱890 billion.**
> 3. **Over by ₱10 billion.** The ₱30 billion cut on the programmed side offsets only part of the ₱40 billion rise on the other side.
> 4. **The ₱30 billion lump sum.** The ruling bars lump sums in unprogrammed appropriations.
> 5. **No.** The total would be ₱880 billion and pass the ceiling, but the lump sum would remain unless itemized or removed. Moving items between the two sides could also be questioned even when totals match. **[Inference]** The outcome would depend on what was moved and why.

#### Misconception 1: "Congress passes the budget, so it may add any amount"

Passing a law and having unlimited power over its contents are different things. Congress may reduce proposed amounts and may rearrange within limits. It may not push the total above the President's recommendation.

The bicam has a narrower job still. The Court said its power arises only where the House and Senate versions disagree. It also noted that no records of its discussions existed and its report did not explain the changes. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/10/20261020-PR-Cases-Lagman-v-Congress-FINAL.pdf)

#### Misconception 2: "Unprogrammed appropriations are unconstitutional by nature"

The majority said they are not unconstitutional in themselves. The defect lies in *how* they are designed and used. The Court set these conditions: [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/10/20261020-PR-Cases-Lagman-v-Congress-FINAL.pdf)

| Condition | Question to ask |
| --- | --- |
| No lump sums | Can you see what each amount pays for? |
| Clear revenue rules | Are the release conditions distinct from those for programmed spending, with new money presumptively going to programmed items? |
| Priority standards | If there are several purposes, which gets paid first, and on what basis? |
| Narrow, contingent use | Does it fit the national fiscal plan as a limited backup? |

The Court also voided two 2026 release rules. They let standby money be released on extra collections from a particular source even if the government's whole revenue target had not been exceeded. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/10/20261020-PR-Cases-Lagman-v-Congress-FINAL.pdf)

The Justices did not all agree. Justices Hernando and Kho rejected the view that unprogrammed appropriations are constitutional. Justices Zalameda and Jhosep Lopez argued that the ceiling does not cover standby funds. The rule you apply is the majority's. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/10/20261020-PR-Cases-Lagman-v-Congress-FINAL.pdf)

#### Return to the flooded barangay

"Corrupt officials" asks who did wrong. The structural question asks what made the wrong easier. The Court found that one unprogrammed item, SAGIP, was a prohibited lump sum that became a hidden store for public works lump sums, including flood control projects. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/10/20261020-PR-Cases-Lagman-v-Congress-FINAL.pdf)

Apply the replacement test. An honest successor could choose better projects, yet an unitemized line and an unrecorded bicam would remain open to the next person. Structure does not erase personal responsibility. The ruling says its protection for completed projects does not by itself shield proponents or implementers from liability. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/10/20261020-PR-Cases-Lagman-v-Congress-FINAL.pdf)

### What Is Still Moving (as of December 30, 2026)

- **The ruling may be adjusted.** The government's lawyers asked the Court to clarify and partly reconsider it, including whether unprogrammed appropriations might have their own separate ceiling. I found no decision on that request. A change here would be **disconfirming evidence** for the combined-total test. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/11/Respondents-Motion-for-Partial-Reconsideration-Lagman-v.-Congress-et-al.pdf)
- **Finished projects are treated differently.** For 2024 and 2025, the Court applied the "operative fact" doctrine, which recognizes that some acts done before a law was voided cannot be undone. It covers only irreversible programs with good-faith beneficiaries. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/10/20261020-PR-Cases-Lagman-v-Congress-FINAL.pdf)
- **The 2027 budget is a live test.** The bicam report lists 53 foreign-assisted projects and their amounts under unprogrammed appropriations to meet the lump-sum rule. Watchdog groups have urged the President to veto up to ₱257.3 billion in items they question. Signing was expected in the first week of January 2027. An item list answers the lump-sum question only; the other tests still apply. [Bicam approves 2027 budget report +2](https://www.sunstar.com.ph/manila/bicam-approves-2027-budget-report)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words, explain how a bicam could keep the programmed total exactly equal to the President's and still break the ceiling.

> [!check]- Answer & Why  
> It can move programs into unprogrammed appropriations and fill the freed programmed space with new items. The programmed total stays the same while the unprogrammed total grows, so the combined total exceeds the recommendation. A strong answer names the **move**, the **refill**, and the **combined total**.

> [!question] 2. Transfer to a new case  
> Invented case. The President proposes ₱600 billion programmed and ₱40 billion unprogrammed. The ratified bill, not yet signed, has ₱585 billion programmed and ₱55 billion unprogrammed. A ₱15 billion Visayas irrigation program was moved to the unprogrammed side. New programmed items worth nothing extra in total were not added. The unprogrammed side also gained no new money beyond that move, but ₱10 billion of its original amount was rewritten as "Community Assistance," with no breakdown.
>
> (a) Does it pass the ceiling? (b) What else is wrong or doubtful? (c) Who bears the risk? (d) Who can act now, and who could act after signing? (e) What evidence would change your diagnosis?

> [!check]- Answer & Why  
> **(a) Yes.** 585 + 55 = 640, equal to 600 + 40. Passing the ceiling is only the first test.
>
> **(b)** The ₱10 billion "Community Assistance" line is a lump sum, which the ruling bars in unprogrammed appropriations. Moving irrigation is also doubtful, since the Court said new funds should presumptively go to programmed spending and rejected distorting transfers. **[Inference]** Whether this particular move is invalid cannot be settled from these facts alone.
>
> **(c)** Visayas farmers who expected irrigation. Their program now waits for extra funding.
>
> **(d)** Now, the President can veto the lump-sum item. A veto cannot return irrigation to the programmed side, and vetoing the irrigation item would remove its permission altogether. After signing, a petitioner with standing, such as a legislator, taxpayer or civic group, could ask the Supreme Court to review the law.
>
> **(e)** A detailed breakdown in the bill would weaken the lump-sum finding. Records showing a sound reason for the move, such as a qualifying foreign-assisted project, could change the view of the transfer. A later Court resolution revising the rules could change the whole test.

### Retention Anchors

**Core primitives**

- **Power of the purse:** no Treasury payment without an appropriation made by law.
- **Ceiling:** Congress may not raise the President's recommended appropriations.
- **Item veto:** the President can strike particular budget items, but cannot add or rewrite them.

**Causal edges**

- Programs moved to standby → programmed room freed → room refilled → combined total rises.
- Program becomes unprogrammed → release depends on extra funding → intended beneficiaries bear more risk.
- Unitemized line plus unrecorded bargaining → choices become harder to trace.

**Boundary conditions**

- Unprogrammed appropriations are allowed, but only with safeguards.
- Passing the ceiling does not mean passing every test.
- A presidential signature does not cure a constitutional defect.
- The combined-total rule comes from the October 2026 majority, with a request for reconsideration on record. Check its status before applying it to a later budget.

**Five-question drill:** What did the President recommend? What is the combined final total? Can each amount be traced? Who can act before signing? Who can challenge after?
