## One Surname, Many Offices

### Advance Organizer

**Where you are:** this is Unit 17 of 51, the first unit of Chapter 3.

**What you bring:**

- **Who Decides, Who Pays, Who Can Check:** for any public action, you name who approves it, whose money funds it, and who can stop or review it.
- **Offices:** a mayor (local chief executive) carries out policy, while the *sanggunian* (local council) passes ordinances, including the budget.

**The problem this unit solves:** you see the same surname on several offices. How closely are these people related, what kind of family control is it, and which checks does it touch?

**Four terms first:**

- **Elective office:** a post filled by election.
- **Consanguinity:** relationship by blood.
- **Affinity:** relationship through marriage, between a person and their spouse's blood relatives.
- **Degree:** a number for how far apart two relatives are. A smaller number means a closer tie.

> [!question] Entry Prediction  
> In a fictional Visayan municipality, Ana Malinaw is mayor. Her brother Ben is vice mayor. Neither inherited the other's post.
>
> 1. Is this a political dynasty?
> 2. Whose job as a check might Ben's post affect?
>
> Write down your answer and one reason before opening the next box.

> [!check]- Answer & Why
>
> 1. **Yes, in the descriptive sense used by researchers.** Two close relatives hold elective offices at the same time. No seat needs to be inherited.
> 2. **The council's check on the mayor.** The vice mayor presides over the municipal council, which passes the budget the mayor proposes.
>
> This does not show that Ana or Ben did anything wrong. It shows that two offices meant to watch each other are held within one family.

### Concrete-to-Abstract Model

#### The case: the Malinaw family

```mermaid
flowchart TD
    I["Isko, grandfather"] --> R["Rosa"]
    I --> D["Dante"]
    R --> A["Ana: mayor"]
    R --> B["Ben: vice mayor"]
    D --> C["Carlo: councilor"]
    P["Mark's parent"] --> M["Mark"]
    P --> L["Liza: provincial board member"]
    A ---|married| M
    L ---|married| N["Noel"]
```

Arrows run from parent to child. Plain lines are marriages.

#### How to count degrees

Philippine law counts through the Civil Code (Articles 963 to 966):

1. **Direct line** (parent, child, grandchild): count each parent-child step.
2. **Side line** (siblings, cousins): go **up** to the shared ancestor, then **down** to the other person, counting every step.
3. **In-laws:** you take your spouse's degree. Mark's sister is 2nd degree to Mark, so she is 2nd degree *by affinity* to Ana.
4. **Spouses:** husband and wife have no degree number. Laws name them separately.
5. **Stop after one marriage link:** your spouse's sibling's spouse (*bilas*) is not your relative by affinity. Neither are the two sets of parents of a married couple (*balae*) related to each other.

| Pair | Path | Result |
| --- | --- | --- |
| Ana and Rosa | Ana → Rosa | 1st, blood |
| Ana and Isko | Ana → Rosa → Isko | 2nd, blood |
| Ana and Ben | up to Rosa, down to Ben | 2nd, blood |
| Ana and Dante | up to Rosa, up to Isko, down to Dante | 3rd, blood |
| Ana and Carlo | two steps up to Isko, two down to Carlo | 4th, blood |
| Ana and Liza | Mark's sister | 2nd, affinity |
| Ana and Noel | two marriage links | not related |

The word changes across languages (*pinsan* in Tagalog, *ig-agaw* in Cebuano, *kasinsin* in Ilocano), but a first cousin is 4th degree under national law everywhere.

#### Adding time: fat or thin

A **political dynasty**, descriptively, means relatives holding elective office, either together or one after another.

- **Simultaneous ("fat"):** two or more relatives hold office **at the same time**.
- **Successive ("thin"):** relatives hold office **one after another**, never together within the period you are examining.

```mermaid
gantt
    title Fictional Malinaw offices over time
    dateFormat YYYY
    axisFormat %Y
    section Thin period
    Isko, mayor                  :2013, 2019
    Rosa, provincial board       :2019, 2025
    section Fat period
    Ana, mayor                   :2025, 2028
    Ben, vice mayor              :2025, 2028
```

The same family was thin from 2013 to 2025 and fat from 2025. **Always state the time period.**

**The invariant (what stays true in every case):** check three things, in order: **relationship** (degree), **office** (who holds what), and **time** (together or in turn).

#### Describing is not the same as banning

The 1987 Constitution (Art. II, Sec. 26) tells the State to "prohibit political dynasties as may be defined by law." Here is where that stood on 30 December 2026:

- The Supreme Court's August 2026 ruling in *Kapatiran Party v. Congress* makes passing such a law a duty, and treats 39 years of delay as grave abuse of discretion. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/press-briefer-september-16-2026/)
- The definition and coverage remain Congress's to write. Without that law, the election commission may not disqualify anyone for being a dynast. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/press-briefer-september-16-2026/)
- The House passed its bill, which draws the line at the second degree, in June 2026. The Senate had yet to finish work on its side in late December. [pna](https://www.pna.gov.ph/articles/1276504)[philstar](https://philstar.com/opinion/2026/12/28/2579464/editorial-phl-needs-genuine-anti-dynasty-law)
- Narrower rules already exist, for example in the youth council (Sangguniang Kabataan) law and in the Bangsamoro codes. The Court found that these fall short of the full constitutional requirement. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/press-briefer-september-16-2026/)

So a family can be a dynasty in the descriptive sense and still break no national ban.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the Malinaws from 2025

**Practice Rule (invented for this unit, not actual law):** *spouses and relatives up to the 2nd degree, by blood or affinity, may not hold elective office at the same time.* Real bills can add other conditions, so always read the text.

**Step 1: Fix the period and list the office holders.** From 2025: Ana, Ben, Carlo, Liza.  
*Why:* only office holders can form a dynasty pair. Mark and Noel hold nothing.

**Step 2: Test every pair.** Four people make $4 \times 3 \div 2 = 6$ pairs.  
*Why:* counting only from the mayor can miss ties between the others.

| Pair | Relationship | Caught by Practice Rule? |
| --- | --- | --- |
| Ana and Ben | 2nd, blood | Yes |
| Ana and Carlo | 4th, blood | No |
| Ana and Liza | 2nd, affinity | Yes |
| Ben and Carlo | 4th, blood | No |
| Ben and Liza | not related | No |
| Carlo and Liza | not related | No |

**Step 3: Classify.** Relatives serve at the same time, so this is a **fat** dynasty.  
*Why:* overlap in time decides fat or thin. The Practice Rule decides only what is banned.

**Step 4: Map the checks.**

```mermaid
flowchart LR
    A["Ana proposes the budget"] --> S["Municipal council passes it:<br/>Ben presides, Carlo is a member"]
    S --> P["Provincial board reviews it:<br/>Liza is a member"]
```

*Why:* relatives sit at both later checkpoints. [Inference] This raises the risk of weak scrutiny, though it does not prove that scrutiny failed. Carlo's tie escapes the Practice Rule but still belongs on your map.

#### Faded practice: your turn

> [!question] The Amihan family (fictional province in Mindanao), 2025 to 2028
>
> - **Dolores** is governor.
> - **Paolo**, her son, is mayor of a component city (a city whose budget the provincial board reviews).
> - **Rey**, the son of Dolores's brother, is a provincial board member.
> - **Tess**, Paolo's wife, is a city councilor.
>
> One pair is done: Dolores and Paolo are 1st degree by blood, so the Practice Rule catches them.
>
> 1. Work out the other five pairs.
> 2. Fat or thin?
> 3. Name two checks that have a relative on the checking side.

> [!check]- Answer & Why
>
| Pair | Relationship | Caught? | Why |
| --- | --- | --- | --- |
| Dolores and Rey | 3rd, blood | No | Up to Dolores's parent (1), down to her brother (2), down to Rey (3) |
| Dolores and Tess | 1st, affinity | Yes | Tess takes Paolo's degree to his mother |
| Paolo and Rey | 4th, blood | No | First cousins: two up, two down |
| Paolo and Tess | spouses | Yes | The rule names spouses directly |
| Rey and Tess | 4th, affinity | No | Tess takes Paolo's degree to Rey |
>
> **Fat:** all four serve at the same time.
>
> **Checks:** Tess sits on the council that passes the budget her husband proposes. Rey sits on the board that reviews his cousin's city budget.
>
> **Notice:** Rey is not caught in any pair, yet he still holds a checking position. A legal line and an actor map answer different questions.

#### Misconception repair

**"It is only a dynasty if a relative inherits the same seat."**  
This is false. Ana and Ben hold different seats and neither inherited from the other, yet they form a fat dynasty. A thin dynasty can also cross offices, as when Isko was mayor and Rosa later sat on the provincial board.

**"Voters chose them, so family control cannot limit competition."**  
Elections give winners lawful authority. They do not settle two other questions:

- **Access:** who had a realistic chance to get on the ballot and compete? A win shows who led among those who ran. The Constitution's dynasty clause sits in the same sentence as a guarantee of equal access to public service.
- **Checks:** do the winners sit where they must review one another?

Apply the **replacement test**: swap Ben for another, completely honest relative of Ana. The family tie between the mayor and the council's presiding officer remains. The issue is partly **structural**, so blaming one person's character does not capture it. For the same reason, giving localities more autonomy does not by itself improve governance if local checks are held by relatives.

**What remains disputed.** Research links heavier dynastic concentration with other development problems, but a link alone does not show which causes which. Opponents of a broad ban argue that it narrows voters' choices and can exclude capable candidates. Economist Ronald Mendoza has argued for regulating dynasties, aimed at the fat kind, as more workable than prohibiting them outright. [philippines.fes.de](https://philippines.fes.de/e/election-maps-political-dynasties)[newsinfo.inquirer.net](https://newsinfo.inquirer.net/1163205/dynasties-thin-can-fit-in-fat-is-that-bad)

**Scale.** Fat dynasties are not a rare case. Ateneo School of Government research found their share of governors climbing from roughly 57% in 2004 to above 80% in 2019. [newsinfo.inquirer.net](https://newsinfo.inquirer.net/1163205/dynasties-thin-can-fit-in-fat-is-that-bad/amp)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences: why can two relatives in *different* offices matter more for checks than one relative following another into the *same* office?

> [!check]- Answer & Why  
> Relatives serving together can sit on both sides of a check, such as proposing a budget and presiding over the body that passes it. Relatives serving in turn are not reviewing each other's current decisions.
>
> Succession still matters for who gets access to office. "More for checks" is not the same as "more in every way."

> [!question] 2. Transfer (fictional Bikol province)
>
> - Nida Habagat was governor from 2016 to 2022.
> - Her grandson Jun has been mayor since 2025.
> - Since 2025, Arman, the brother of Jun's wife Bea, has been vice mayor of the same municipality.
>
> A spokesperson says: *"Nobody inherited Nida's seat, and voters chose all of them. There is no dynasty and no check is affected."*
>
> Give the degrees, classify the ties, apply the Practice Rule, and answer the spokesperson.

> [!check]- Answer & Why  
> **Degrees**
>
> - Nida and Jun: 2nd by blood (two parent-child steps).
> - Jun and Arman: 2nd by affinity (Arman is Bea's brother).
> - Nida and Arman: not related, because Arman is only a blood relative of Nida's grandson's wife.
>
> **Classification:** Nida and Jun form a thin (successive) tie across different offices. Jun and Arman form a fat (simultaneous) tie. From 2025, the arrangement is fat.
>
> **Practice Rule:** it catches Jun and Arman. Nida and Jun did not serve at the same time.
>
> **Reply to the spokesperson**
>
> - No inherited seat is needed for either kind of dynasty.
> - Election gives authority but does not remove the overlap: Arman presides over the council that passes the budget Jun proposes.
> - As of 30 December 2026, no national law enacted under the dynasty clause bars this. "It is a dynasty" and "it is illegal" are separate claims.
>
> **What would change your assessment of the check:** records showing that the council independently questions, amends, or rejects the mayor's proposals would count against weak scrutiny. They would not change the family classification.

### Retention Anchors

**Core primitives**

- **Political dynasty (descriptive):** relatives holding elective office, together or in turn.
- **Fat:** at the same time. **Thin:** one after another.
- **Consanguinity:** blood. **Affinity:** marriage.
- **Degrees:** parent or child 1; sibling, grandparent or grandchild 2; uncle, aunt, niece or nephew 3; first cousin 4.
- **Procedure:** fix the period → list office holders → test every pair → classify → map checks → read the legal text.

**Causal edges**

- Relatives serving together → possible presence on both sides of a check → risk of weaker scrutiny.
- Family control → may narrow who can realistically compete, even though elections are held.

**Boundary conditions**

- A dynasty is not proof of corruption or poor performance.
- A descriptive dynasty is not automatically a banned one. The legal line depends on the text in force, so check for newer law.
- In-law ties do not chain across two marriages.
- A tie beyond a legal cut-off can still matter on your actor map.
