## Stress-Test an Anti-Dynasty Bill

### Advance Organizer

**Goal.** Given a draft anti-dynasty rule, predict how a political family would rearrange its candidacies, then judge whether the draft could become law.

**Refreshers**

- *Patronage and the Discretionary Peso:* a family's hold rests partly on exchanging aid for loyalty, which can survive a change of name on the ballot.
- *Mandates That Wait for a Law:* Article II, Section 26 bans dynasties "as may be defined by law", so someone must still write the definition.

**Use this procedure** when a rule restricts *who may hold office* and the people affected can respond by moving.

**Status as of December 30, 2026**

- The House passed House Bill (HB) 8389 on third reading, its final vote in that chamber, 267-20 with 7 abstentions. [gmanetwork](https://www.gmanetwork.com/news/topstories/nation/990094/house-dynasty-bill-historic-final-reading/story/)
- The Senate's version, Senate Bill (SB) 1901, had reached interpellations, the stage where senators question the sponsor on the floor. I found no report that the Senate has passed it, so **there is no law**. [pna](https://www.pna.gov.ph/articles/1284231)
- In a decision made public in September, the Supreme Court ordered Congress to pass one, but said it cannot dictate a particular form or deadline. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/press-briefer-september-16-2026/)

That ruling updates the earlier lesson. Congress now has a judicially declared duty, but the Court has still not written the definition.

> [!question] Entry Prediction  
> A family holds the governorship, two mayoralties in different towns, and the province's House seat. The holders are a husband, his wife, his brother and his son. A law bans spouses and relatives up to the second degree from sitting together **in the same government**. How many seats must the family give up?

> [!check]- Answer & Why  
> **Possibly none.** The province, each town and the House are different bodies. The relatives are close, but no two of them sit in the same one. The naive step is to stop at "relatives are banned" and never ask *where* they are banned from sitting together.

### Conceptual Why + Worked Example

#### Why simulate instead of reading the title

A law changes the rules, and families then choose their best legal move. So the test is not "Does this ban relatives?" It is "**After the family adapts, how many seats can it still hold?**" That is an **adaptation simulation**.

This is also a structural explanation. Replacing one officeholder with an honest relative changes nothing about which moves the rules allow.

#### The four design levers

A **design lever** is a setting in a rule that a drafter can tighten or loosen.

| Lever | Question it answers | Loose setting | Tight setting | Family's escape when loose |
| --- | --- | --- | --- | --- |
| Degree | How distant a relative is covered? | 2nd | 4th | Field a cousin |
| Simultaneity | Who may not sit at the same time? | Only within one body | Across bodies | Spread across bodies |
| Succession | May a relative take over next? | Yes | Waiting period | Relay the seat |
| Territorial scope | Which places and seats count together? | Each government separately | Whole province, party-list included | Move town or level |

**Degree refresher:** for blood relatives, count the steps up to a shared ancestor, then down. A parent or child is 1st degree, a sibling 2nd, an aunt or nephew 3rd, a first cousin 4th. In-laws take the same number through the marriage. Spouses are named separately in these drafts.

#### The procedure

1. **State the legal status.** Is it a draft, passed by one chamber, or law?
2. **Set the four levers** from the text, not the title.
3. **Map the seats and relationships.** Check relatives in pairs.
4. **Play the family's best response:** swap, move, relay, use a cousin, use the party-list, or back a loyal non-relative.
5. **Count** the share of seats retained.
6. **Judge the route** to enactment and name the binding constraint.

#### The two drafts

**HB 8389** covers relatives up to the second degree. It bars them from simultaneously holding national offices, House seats in one district, or offices within the same provincial, city or municipal government. It has no general succession ban; it penalizes only resigning so that a relative can take or seek the same post. Critics note that it leaves out party-list representatives. [opinion.inquirer.net](https://opinion.inquirer.net/194945/political-dynasty-ban-beating-around-the-bush)[philstar](https://www.philstar.com/headlines/2026/06/04/2532766/house-oks-anti-political-dynasty-bill-opposition-slams-it-fake-watered-down)

**The stricter draft** comes from the *Dapat Isa Lang* ("only one should") coalition. It reaches the fourth degree and allows one national and one local elective post per province at a time. It also imposes a one-term wait before a relative can immediately succeed an incumbent. [tribune](https://tribune.net.ph/2026/12/30/carpio-eyes-75-million-signatures-to-bypass-congress-on-anti-dynasty-law)[mindanews](https://mindanews.com/top-stories/2026/07/dapat-isa-lang-launched-in-davao-city-to-push-for-genuine-anti-political-dynasty-law/)

#### Worked example: the Alon family

The family is invented; the rules applied to it are summaries of the real drafts.

```mermaid
flowchart TD
    GP["Shared grandparents"] --> P1["Parent of Ramon and Ben"]
    GP --> P2["Parent of Carlo"]
    P1 --> R["Ramon: governor, third term"]
    P1 --> B["Ben: mayor, Town B"]
    P2 --> C["Carlo: vice governor"]
    R ---|married| L["Lita: mayor, Town A"]
    R --> J["Jun: district representative"]
    R --> M["Mia: provincial board member"]
    L --> J
    L --> M
```

**Step 1, status.** Both are proposals.

**Step 3, baseline.** The family holds 6 seats. Ramon has hit the three-term limit. Today's plan is the familiar relay: Lita runs for governor and Ramon for mayor of Town A.

**Step 4a, apply HB 8389 to that plan.**

| Pair to check | Relationship | Same government? | Result, and why |
| --- | --- | --- | --- |
| Lita and Ramon | Spouses | No: province vs. town | Allowed |
| Lita after Ramon | Spouses | Succession | Allowed: Ramon finished his term and did not resign |
| Lita and Jun | Parent and child | No: province vs. House | Allowed |
| Lita and Carlo | Cousin-in-law, 4th | Yes | Allowed: beyond the 2nd degree |
| Lita and Mia | Parent and child | Yes | **Blocked** |

Only Mia is in the way. **Best response:** she runs for councilor in Town B. Her uncle Ben is mayor there, but uncle and niece are 3rd degree, so this is legal.

**Step 5a.** The family keeps **6 of 6 seats (100%)**. The law bites once, and the cost is that Mia moves to a smaller office.

**Step 4b, apply the stricter draft.**

- Lita cannot run for governor, because she would immediately succeed her husband. Ramon cannot take her mayoralty for the same reason.
- Only one local seat is allowed among relatives within four degrees. This example treats the district representative as local, as SB 1901 does (its local offices include House seats). Check the final text of any draft on this point. [bulatlat](https://www.bulatlat.com/2026/06/24/why-oppose-hors-anti-political-dynasty-bill/)
- Jun and Carlo are **5th degree** (first cousins once removed). The rule does not reach that pair, so both can run for their own seats again.
- Every other pairing is within four degrees, except Mia and Carlo.

**Step 5b.** The family keeps at most **2 of 6 local seats (about 33%)**. It may still try for one national seat, or back a loyal non-relative for governor. No relationship rule can detect loyalty.

**Lesson:** the two "anti-dynasty" drafts give very different results for the same family.

#### Lawmakers' stake in the rule they write

The **lawmakers' stake** is what a legislator personally loses under each lever setting. Here the people writing the rule are also people it would restrict. A senator who supports the bill reported that the dynastic share of House members rose from 48 percent in 2004 to 67 percent in 2025. [senate](https://senate.gov.ph/media/photo-release/ejercito-bats-for-passage-of-anti-political-dynasty-bill)

The stake model predicts that Congress will tighten the cheap levers and loosen the costly ones. HB 8389 fits that prediction, but fit is not proof.

Supporters give other reasons. One argued that even a weaker law would set meaningful limits, while rejecting it would reduce nothing. There is also a legal concern that succession bans raise harder equal protection questions, meaning whether a person may be barred because of what a relative held. [gmanetwork](https://www.gmanetwork.com/news/topstories/nation/990094/house-dynasty-bill-historic-final-reading/story/)[map](https://map.org.ph/an-anti-dynasty-law-that-permits-dynasties/)

**Disconfirming evidence:** the stake model would weaken if Congress passed tight levers that cost many of its own members their families' seats.

#### Step 6: two routes to a law

Congress is not the only lawmaker. Article VI, Section 32 provides for a **people's initiative**: voters propose a law and enact it themselves through a **referendum**, a yes-or-no public vote. Republic Act 6735 sets the procedure. The Court's 1997 *Santiago* ruling found that Act inadequate for initiatives to amend the Constitution; an ordinary statute like this one is a different matter. [gmanetwork](https://gmanetwork.com/news/topstories/nation/893819/imee-marcos-seeks-senate-review-on-efficacy-of-people-s-initiative-law/story)

```mermaid
flowchart TD
    S["Draft anti-dynasty rule"]
    S --> H["House passes"]
    H --> SE["Senate passes"]
    SE --> BC["Joint committee settles differences, both chambers approve"]
    BC --> PR["President signs, lets it lapse into law, or vetoes"]
    PR --> LAW["Law, open to court challenge"]
    S --> SIG["Signatures: 10% nationwide and 3% in every district"]
    SIG --> CO["Commission on Elections (Comelec) verifies"]
    CO --> REF["Referendum: majority of votes cast"]
    REF --> LAW
```

| Constraint | Congress route | Initiative route |
| --- | --- | --- |
| Constitutional | Both chambers must agree; courts can review the result | Signature floors; courts can review the process and the law |
| Dynastic | Members have a direct stake | Families can campaign against signing or voting yes |
| Regional | District representatives guard local family networks | **Every** district must reach 3%, so a Metro Manila surge is not enough |
| Economic | Patronage ties can reward going along | Organizing costs money; online signing needs phone and data access |

The initiative is live. Organizers plan a signature drive beginning January 2027, aiming for a vote alongside the May 2028 elections. One open dispute is that Comelec's chair said its existing initiative rules do not yet cover electronic signatures. [tribune](https://tribune.net.ph/2026/12/30/carpio-eyes-75-million-signatures-to-bypass-congress-on-anti-dynasty-law)[philstar](https://www.philstar.com/headlines/2026/10/01/2560155/digital-platform-launched-anti-dynasty-law-initiative)

### Faded Example

The **Habagat family** (invented) lives in a city that belongs to a province and forms one House district.

- Tess is mayor, in her third term.
- Noel, her brother, is vice mayor.
- Ana, her daughter, is district representative.
- Paolo, son of another sister, is a city councilor.

Their plan: Noel runs for mayor and Tess for vice mayor.

> [!question] Fill in the missing steps
>
> 1. Under HB 8389, is the swap legal? Name the pair and the lever.
> 2. Find a lineup that keeps all four seats under HB 8389.
> 3. Under the stricter draft, may Noel run for mayor? Why?
> 4. What is the largest share of the four local seats the family can keep under the stricter draft?

> [!check]- Answer & Why
>
> 1. **No.** Noel and Tess are siblings (2nd degree) and would sit in the same city government. The degree and simultaneity levers both catch them.
> 2. **Noel for mayor, Tess for representative, Ana for vice mayor, Paolo stays councilor.** Ana and Noel are niece and uncle (3rd degree), so they may sit together. Tess and Noel are now in different bodies. Retention is 100%.
> 3. **No.** He would immediately succeed a sister, so the one-term wait applies.
> 4. **1 of 4 (25%).** Noel, Ana and Paolo are all within four degrees of one another, so only one may hold a local post. Ana running again for her own seat is one legal choice. Tess could separately try for a national office.

### Boundary Conditions & Failure Modes

- **Your result is about one family tree.** HB 8389 does block relatives crowded into one government who have nowhere else to win. "It changed nothing for the Alons" does not show it changes nothing anywhere.
- **A legal move is not a winning move.** Mia may lose in Town B. The simulation gives the most a family can *try* to keep.
- **The middle draft differs.** SB 1901's committee version bars both simultaneous and successive holding, and includes the party-list. The Alon relay would need a fresh run, and floor amendments could change the text. [pna](https://www.pna.gov.ph/articles/1269697)
- **Degree is unsettled.** The Court said there is basis to extend the ban to the fourth degree. It left the definition to Congress, so do not read that as a binding requirement. [pressreader](https://www.pressreader.com/philippines/philippine-daily-inquirer-1109/20260921/281638197112501)
- **Timing can defeat a strong rule.** `[Inference]` A referendum held in May 2028 would come after candidates for that election had filed, so it would probably first restrict a later election.
- **Loyal proxies escape.** A relationship ban cannot reach an ally who is not a relative. Seats held by relatives may fall while control does not.
- **An approved initiative is not untouchable.** `[Inference]` It is a statute, so a court may review it and a later Congress may try to amend it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted: does a wider degree solve it?  
> **Draft X** covers relatives to the 4th degree, bans them only from sitting in the **same government**, and has no succession rule.
>
> Dan is governor in his third term. His wife Elsa is mayor of Town P. His first cousin Fe is on the provincial board. His son Gil is mayor of Town Q. The family plans for Elsa to run for governor and Dan for mayor of Town P.
>
> (a) Find the family's best response and the share of seats retained.  
> (b) Change **only** territorial scope, so that all offices in the province count as one group with one seat allowed among covered relatives. What is the new maximum?
>
> Write out your pair checks before opening the answer.

> [!check]- Answer & Why  
> **(a) 4 of 4 (100%).** The one problem is Elsa and Fe: cousins-in-law, 4th degree, both in the provincial government. Fe moves to a municipal office in a town where no covered relative sits. Elsa and Dan are in different governments, and succession is free.
>
> **(b) 2 of 4 (50%).** Gil and Fe are first cousins once removed (5th degree), so both may hold seats. Every other pair is covered. Widening the degree did little until territorial scope stopped the family from moving around it.

> [!question] 2. Transfer: judge the petition  
> A petition for a national law passes 10% of all registered voters. In one island district with 200,000 registered voters, it has valid signatures from 2.1%. An organizer says: "The national total is met, and the Supreme Court already ordered a law, so this qualifies."
>
> Diagnose the claim, compute the district shortfall, and name the binding constraint. Then answer a second person who says, "Only Congress can make a national law anyway."

> [!check]- Answer & Why  
> **The petition does not qualify.** The district needs 3% of 200,000, which is 6,000. It has 4,200, so it is **1,800 short**. The national total cannot make up for a district floor.
>
> The binding constraint now is **constitutional** (the every-district rule), with a **regional** source: support is uneven across places.
>
> The Court's order was directed at Congress. It does not lower the signature requirement. The second claim is also wrong, because the Constitution reserves a lawmaking route to the people through initiative.
>
> **What would change the diagnosis:** at least 1,800 more verified signatures from that district, with every other district and the national floor still met.

### Retention Anchors

**Decision triggers**

- A title says "anti-dynasty": set the four levers first.
- A rule restricts officeholders: ask where the next candidate moves.
- Someone says "Congress will never do it": check the initiative route and its district floor.

**Invariants**

- **Degree, simultaneity, succession, scope.** A loose lever can cancel a tight one.
- Check relationships **pair by pair**.
- A bill passed by one chamber is not law.
- A petition needs **both** 10% nationally and 3% in every district.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Relatives are banned, so the family loses seats." | Check which body and which office the ban covers. |
| "4th degree means strict." | The family may still spread across towns and levels. |
| "The Supreme Court created the ban." | It ordered Congress to act and left the definition to Congress. |
| "Fewer relatives in office means less family control." | Loyal proxies and patronage may remain. |
| "Only Congress can enact national laws." | Voters can, through initiative and referendum. |
