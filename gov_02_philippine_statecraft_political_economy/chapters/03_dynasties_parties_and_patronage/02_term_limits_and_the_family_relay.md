## Term Limits and the Family Relay

### Advance Organizer

In **One Surname, Many Offices**, you saw that a political dynasty is relatives holding or rotating offices, either at the same time ("fat") or one after another ("thin"). This unit explains how the second kind survives a rule designed to force people out.

It introduces three ideas:

- A **term limit** caps how many terms in a row one person may serve in an office. A term is one fixed period of service after an election.
- **Kin substitution** means a relative runs in place of the person who is blocked.
- **Incumbency advantage** is the electoral edge that comes from already holding office. The person holding it now is the **incumbent**.

The 1987 Constitution sets these limits:

| Office | Term length | Limit |
| --- | --- | --- |
| District representative | 3 years | 3 consecutive terms |
| Governor, mayor, other local elective officials (barangay officials excluded from this rule) | 3 years | 3 consecutive terms |
| Senator | 6 years | 2 consecutive terms |
| President | 6 years | No reelection |

**Consecutive** means back to back. It does not mean "in a lifetime."

> [!question] Entry Prediction  
> In a fictional town, Mayor Ramon won in 2016, 2019 and 2022. He cannot run for mayor in 2025. What is the longest his household could plausibly hold the mayor's office, counting from 2016: 9 years, 12 years, or more than 20? Commit to an answer and name the moves that would get there.

> [!check]- Answer & Why  
> More than 20 is possible. His wife Liza can run in 2025. After she serves one full term, Ramon can run again in 2028 with a fresh count of three. The limit stopped Ramon **once, for one term**. It placed no restriction on Liza. Possible does not mean certain, because voters can still reject either of them.

### Intuition to Formalism (Concreteness Fading)

#### The concrete story (worked example)

| Election | Who wins mayor | Why this is allowed | Household years so far |
| --- | --- | --- | --- |
| 2016, 2019, 2022 | Ramon | Three consecutive terms is the maximum | 9 |
| 2025 | Liza, his wife | The limit counts Ramon's terms, not hers | 12 |
| 2028, 2031, 2034 | Ramon | Liza's full term broke his run, so his count restarts | 21 |
| 2037 | Their daughter | She has her own count of zero | 24 once served |

Step by step:

1. **2025: the limit binds.** Ramon is blocked from the office, but his name, allies and local reputation do not vanish.
2. **Liza runs while the family still holds office.** Voters can read her candidacy as "more of the same administration." Challengers face a household that is still in city hall during the campaign.
3. **2028: Ramon returns.** He was out for a full term, so the Constitution treats a new run as a new sequence.
4. **2037: the next handoff.** The family now has three members with public records it can draw on.

#### The picture

The relay below maps like this: each runner is a relative, the baton is the office, and each handoff is an election. Visible change in the runner hides continuity in who has the baton.

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![A relay race in which members of one family team pass a baton representing the mayor's office. One family runner rests before returning, and a rival runner waits for a chance to take the baton.](Attachments/ch03_it02_v1.jpg)
*Runners rotate, but the baton can stay with one team.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

**Where the analogy breaks:** a relay handoff belongs to the team automatically, but an election handoff does not. Voters can give the baton to someone else. A family relay is a repeated attempt that often has an advantage, not a guaranteed right.

#### The structure

```mermaid
flowchart TD
    A["Person holds office"] --> B["Name, record, allies, access to public resources"]
    B --> C{"Term limit reached?"}
    C -- "No" --> D["Same person runs again"]
    C -- "Yes" --> E["Eligible relative runs"]
    E --> F{"Voters elect relative?"}
    F -- "No" --> G["Family loses this office"]
    F -- "Yes" --> H["Office stays in family"]
    H --> I["Original holder may return after sitting out a full term"]
    D --> A
    I --> A
```

#### The invariant rule

> **A term limit restricts a person's consecutive service. By itself, it does not restrict a family.**

The office can stay in a family when (1) a relative is legally allowed to run, (2) the family's advantage carries over to that relative, and (3) voters elect them.

### First-Principles Mechanism & Misconceptions

#### Why the relative is a strong substitute

The purpose of a limit is to interrupt incumbency advantage from time to time, so that others get a fair opening. The problem is that part of the advantage can **travel** to a relative. An officeholder builds name recognition, a visible record, working relationships and access to public resources. A spouse or child can campaign on much of that.

Political economist Pablo Querubin studied Philippine elections and reported that holding office causally raises the chance of relatives later holding office. His explanation is that office and public resources help relatives most when they first run while the incumbent is still serving. [econpapers.repec.org](https://econpapers.repec.org/RePEc:now:jlqjps:100.00014182)

His work on term limits specifically found that they did not effectively reduce the chance of the same family staying in power. It also found a side effect: limits made incumbents safer in early terms, because strong challengers preferred to wait for the open seat. An **open seat** is a race with no incumbent running. These are findings about patterns across many races, not a forecast for any one family. [dspace.mit.edu](https://dspace.mit.edu/entities/publication/68db3d8c-b137-4459-bd7a-8b09d667e93e)

#### Boundary conditions: what breaks a "consecutive" run?

| Situation | Effect on the count |
| --- | --- |
| Sits out a full term | Run is broken, and the count can restart |
| Resigns partway to avoid finishing the third term | No break. The Constitution says voluntary renunciation does not interrupt service |
| Takes over an office partway through a term by legal succession (vice mayor becomes mayor) | That partial term generally does not count as an elected term (*Borja v. Comelec*, 1998) |
| Runs for a **different** office after three terms | Allowed by the term limit, because the count attaches to the office |

The last row opens a second move. A termed-out mayor can run for vice mayor while a relative runs for mayor, so the two simply swap lanes.

#### Misconception: "Term limits guarantee real turnover of power"

**Predict.** "Ramon must leave, so someone new takes over."

**Refute.** Liza is a new officeholder, but the household controlling the office may be the same. A new **name on the door** and a new **center of power** are different things.

**Repair.** Ask two separate questions: *Did the person change?* and *Did the family or network in control change?*

This is also why "just elect better people" is an incomplete diagnosis. Apply the replacement test: put an honest mayor in Ramon's chair. The rule would still let a relative run next, and the advantage of holding office would still exist. Honesty matters for how the office is used, but the relay opening comes from **rules and incentives**. The same logic applies in any province or city, not only in Manila. Local autonomy gives a local government room to act, but it does not by itself rotate who does the acting.

#### Which rule change stops the relay?

Test each hypothetical rule against Liza's 2025 run and Ramon's 2028 return. "Second degree" reaches spouses (by marriage) and relatives such as parents, children, siblings and grandchildren.

| Rule change | Liza in 2025? | Ramon in 2028? | What happens to the relay |
| --- | --- | --- | --- |
| Cut the limit from three terms to two | Yes, and sooner | Yes | Handoffs just come earlier |
| Lifetime cap on Ramon | Yes | No | Ramon is stopped, but Liza or the daughter can continue |
| Bar close relatives from holding office **at the same time** | Yes, since Ramon holds nothing | Yes | The one-after-another relay survives, though the mayor/vice mayor swap is blocked |
| Bar close relatives from **immediately succeeding** | No | Ramon can still run after someone else's term | The direct handoff is blocked |

Even the last rule has limits. If it stops at the second degree, a nephew (third degree) or first cousin (fourth degree) is outside it.

Note the **constitutional constraint**: changing the three-term limit itself, or adding a lifetime cap for these offices, would need a constitutional amendment. An ordinary Republic Act cannot rewrite it. Defining the dynasty ban is different, because Article II, Section 26 leaves that to law.

#### Where the real law stands (as of 30 December 2026)

- The Supreme Court ruled in a decision released September 16 that Congress has a mandatory duty to enact a law prohibiting political dynasties. The Court did not itself impose a ban. [philstar](https://www.philstar.com/headlines/2026/12/28/2579590/supreme-court-2026-landmark-rulings-shaped-philippine-law)
- The House passed House Bill 8389 in June. It restricts close relatives, up to the second degree, from simultaneously holding or seeking elective posts in the same jurisdiction. [pna](https://www.pna.gov.ph/articles/1276504)
- News accounts report that the House bill has no provision against immediate succession, while the Senate version does bar close relatives from taking over right after an incumbent's term. At least one other account describes the House bill as also covering successive holding, so check the bill text before relying on this point. [bulatlat](https://www.bulatlat.com/2026/06/24/why-oppose-hors-anti-political-dynasty-bill/)[newsinfo.inquirer.net](https://newsinfo.inquirer.net/2249773/bill-vs-dynasties-can-senate-sharpen-dull-house-version)
- The Senate bill was reported still pending on second reading in September. I found no report that the Senate has passed it since. Neither bill is law on the evidence found. [bworldonline](https://bworldonline.com/the-nation/2026/09/17/778180/dynasty-bill-timeline-up-to-congress/)

### Contrasting Cases

All names and places here are fictional.

| Case | What happens | Person changed? | Family control changed? | Diagnosis |
| --- | --- | --- | --- | --- |
| **A. Seat-warmer** (Ilocos town) | Termed-out mayor's wife serves one term, then he returns | Yes, twice | No | Kin substitution with return |
| **B. Lane swap** (Cebu town) | Termed-out mayor becomes vice mayor while his daughter becomes mayor | Yes | No | Substitution while keeping a second office |
| **C. Failed handoff** (Lanao town) | Termed-out mayor's brother runs and loses to an unrelated candidate | Yes | Yes | Relay **attempted** and stopped by voters |
| **D. Non-example** (Bicol town) | Mayor leaves after three terms, and no relative or proxy runs | Yes | Yes | Ordinary turnover |

A and B look different on a ballot but leave control in the same household. C shows that the mechanism is not destiny. D shows that term limits **can** produce turnover. They just do not guarantee it.

One Philippine study of mayors adds a pattern worth knowing. Term limits account for about two-thirds of the rise in the share of female mayors, and female relatives were three times more likely than male relatives to serve one term and then step aside for the returning incumbent. This does not show that any particular woman is a stand-in. Judge each case on its own evidence. [cato](https://www.cato.org/sites/cato.org/files/2020-05/RB214_final.pdf)

#### Faded example: you finish it

Representative Lorna, from a fictional Visayan district, won in 2019, 2022 and 2025. A bill would bar relatives within the second degree from immediately succeeding an incumbent.

- Step 1 (done): Her third consecutive term ends in 2028, so she cannot run for that seat in 2028.
- Step 2 (yours): Without the bill, what can her brother do, and when could Lorna return?
- Step 3 (yours): With the bill in force for 2028, what changes?

> [!question] Complete Steps 2 and 3  
> Name each move and the rule that permits or blocks it.

> [!check]- Answer & Why  
> **Step 2:** Her brother can run in 2028, because the term limit counts only Lorna's service. If he serves the full term, Lorna can run again in 2031 with her count restarted.
>
> **Step 3:** The brother is a second-degree relative, so he cannot succeed her in 2028. A first cousin could, since cousins are fourth degree. Lorna could still return in 2031 after an unrelated representative serves, because she would not be succeeding a relative.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain in two or three sentences why a term limit can leave a family in control.

> [!check]- Answer & Why  
> The limit attaches to one person's consecutive terms in one office. A relative has a separate count and may benefit from the incumbent's name, record and resources. After a full term out, the original holder can also return. A complete answer includes **voters still having to elect the relative**.

> [!question] 2. Discrimination  
> Which is a successive family relay: (a) two siblings are mayor and representative during the same years, or (b) a husband is mayor for nine years and then his wife wins the same office?

> [!check]- Answer & Why  
> (b). Control passes across time in one office. Case (a) is simultaneous, or "fat," holding. A rule aimed only at (a) may leave (b) untouched. A real family can do both.

> [!question] 3. Novel transfer  
> A governor in a fictional Mindanao province is ending his third consecutive term. His niece plans to run. One proposal bars second-degree relatives from immediately succeeding. Another, filed as an ordinary Republic Act, would ban the governor from ever holding the office again. Diagnose both.

> [!check]- Answer & Why  
> **First proposal:** it does not block the niece, who is a third-degree relative. **Second proposal:** it runs into a constitutional constraint, because the Constitution limits *consecutive* terms, and a statute adding a lifetime ban for the office would be open to challenge in court. Even if such a ban were valid through constitutional amendment, it would stop the governor and not the niece.
>
> **What would change your diagnosis:** a final law that reached the third degree, or evidence that the niece runs independently against the governor's network. The second would not change her legal relationship, but it would change your judgment about who controls the office.

> [!question] 4. Spiral link: Offices, Who Does What  
> A family keeps the mayor's office through a relay. A second family keeps a district representative seat. What kind of power does each retain, and what check still exists?

> [!check]- Answer & Why  
> The mayor is the local **chief executive**, who carries out ordinances and runs the local government. The sangguniang bayan or panlungsod, the local council, still passes ordinances and appropriates funds. The representative is a **national legislator**, who votes on Republic Acts and the national budget but does not run the district's municipalities. Keeping an office keeps **that office's** authority, not every authority. If the same family also dominates the council, the formal check remains but may be used less vigorously.

### Retention Anchors

**Primitives**

- **Term limit:** a cap on one person's consecutive terms in an office.
- **Kin substitution:** an eligible relative runs where the blocked person cannot.
- **Incumbency advantage:** the edge from holding office, part of which can carry to relatives.

**Causal edges**

- Office held → name, record and resources → stronger relative candidacy.
- Limit reached → relative runs or offices are swapped → family may keep control.
- Full term sat out → original holder can start a new run.

**Refuted misconceptions**

- "A new officeholder means new power holders." Check the family and network, not only the name.
- "Better people alone solve it." The rules still permit the relay.
- "Any anti-dynasty law stops it." Ask whether it blocks **succession**, and **which relatives** it reaches.

**One line to keep:** term limits move the runner, but not necessarily the baton.
