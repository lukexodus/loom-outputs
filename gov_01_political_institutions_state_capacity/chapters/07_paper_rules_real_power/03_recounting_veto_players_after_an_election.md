## Recounting Veto Players After an Election

### Advance Organizer

**Goal.** Given an election result and a proposed reform, work out how many actors can really block it.

**What you already know**

- **Why some systems freeze:** more veto players, standing farther apart, make the current policy (the *status quo*) harder to change.
- **Separated or fused powers:** a presidential system elects the executive and legislature separately, while a parliamentary government survives only if the legislature keeps supporting it.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Party discipline** | A party's lawmakers reliably vote as their leaders direct. |
| **Divided government / cohabitation** | *Divided government:* a president's party lacks control of at least one legislative chamber. *Cohabitation:* in a semi-presidential system, the president must govern alongside a prime minister from an opposing camp who has the assembly's support. |
| **Absorbed veto player** | An actor whose "yes" is formally required but adds no extra limit on what can change. |

**When to use this procedure:** after an election, a party split, a coalition change or a change of legislative leader, and before predicting whether a reform can pass.

> [!question] Entry Prediction  
> In late 2018 the Philippine President, Rodrigo Duterte, had allies leading both chambers of Congress: Speaker Gloria Macapagal-Arroyo in the House and Senate President Vicente Sotto III in the Senate. The 2019 national budget needed to become law.
>
> A naive count says: "One political camp, so one veto player." Would you expect the budget to be in place on 1 January 2019? How many veto players would you count?

> [!check]- Answer & Why  
> It was not in place. The budget stalled while House and Senate members fought over allegedly irregular items added to it. The government ran on a **reenacted budget** (the previous year's budget carried over, which is the *default outcome*) until the President signed on 15 April 2019. He also struck out ₱95.3 billion in items using his line-item veto, the power to reject specific entries while approving the rest.  
> [www.gmanetwork.com +2](https://www.gmanetwork.com/news/topstories/nation/691473/duterte-dev-t-pursuits-to-be-achieved-despite-delay-in-passing-budget/story)  
> Both leaders were allies of the President, but a contemporary columnist noted that each also led an independent power bloc in their own chamber.  
> [opinion.inquirer.net](https://opinion.inquirer.net/?p=115673)  
> **[Inference]** On the disputed items there were at least two distinct positions that each had to be dealt with: the House leadership's and the Senate's. The President's veto shows he held a power of his own as well. "Allied with the same person" is not the same as "wants the same budget."

---

### Conceptual Why + Worked Example

#### Count positions, not buildings

A constitution tells you which **seats** must say yes: a president, a lower house, an upper house. An election tells you **who sits in them**. Neither alone tells you the number of veto players.

The status quo moves only if every required actor prefers the new policy to the old one. So:

- If two seats are held by one disciplined party with one position, they say yes or no together. **Merge them.**
- If one seat is held by a split party, and the majority needs both factions, each faction can block. **Split it.**
- If a president and legislature back opposing camps, their positions may differ. **Keep them apart** wherever both approvals are required.

This refutes a common mistake: *each branch or chamber is always a separate veto player*. It also guards against the opposite mistake: *one party label always means one veto player*.

#### Why a middle player can be absorbed

Merging identical positions is the simplest case of absorption. The rule is broader: a veto player located inside the range spanned by the other veto players does not affect policy stability. [kops.uni-konstanz.de](https://kops.uni-konstanz.de/server/api/core/bitstreams/8d53095e-a6f1-48b1-96ba-d65d4aa36ede/content)

Put three actors on a line: A wants 5, B wants 6, C wants 8. Each accepts only proposals **closer to its preferred position than the status quo is**. The win set is what all of them accept.

| Status quo | A accepts | B accepts | C accepts | Win set with A, B, C | Win set with A, C only |
| --- | --- | --- | --- | --- | --- |
| 2 | 2 to 8 | 2 to 10 | 2 to 14 | **2 to 8** | **2 to 8** |
| 9 | 1 to 9 | 3 to 9 | 7 to 9 | **7 to 9** | **7 to 9** |
| 6.5 | 3.5 to 6.5 | 5.5 to 6.5 | 6.5 to 9.5 | **empty** | **empty** |

Removing B never changes the result. Whatever B would reject, A or C already rejects.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 250" role="img" aria-label="(svg_diagram) Absorbed veto player on a policy line">  
 <title>(svg_diagram) B is absorbed: its acceptance range adds no limit to the win set</title>  
 <rect x="0" y="0" width="640" height="250" fill="`#ffffff`" />  
 <text x="20" y="24" font-family="sans-serif" font-size="14" fill="`#111111`">(svg_diagram) Status quo = 2: what each actor accepts</text>  
 <rect x="120" y="40" width="240" height="150" fill="`#d9f2d9`" />  
 <line x1="120" y1="65" x2="360" y2="65" stroke="`#1f5fa8`" stroke-width="8" />  
 <text x="370" y="70" font-family="sans-serif" font-size="13" fill="`#111111`">A accepts 2 to 8</text>  
 <line x1="120" y1="105" x2="440" y2="105" stroke="`#777777`" stroke-width="8" stroke-dasharray="10 5" />  
 <text x="450" y="110" font-family="sans-serif" font-size="13" fill="`#111111`">B accepts 2 to 10</text>  
 <line x1="120" y1="145" x2="600" y2="145" stroke="`#a84a1f`" stroke-width="8" />  
 <text x="480" y="133" font-family="sans-serif" font-size="13" fill="`#111111`">C accepts 2 to 14</text>  
 <text x="180" y="181" font-family="sans-serif" font-size="13" fill="`#145214`">Win set: 2 to 8</text>  
 <line x1="40" y1="200" x2="600" y2="200" stroke="`#111111`" stroke-width="2" />  
 <circle cx="120" cy="200" r="6" fill="`#c00000`" />  
 <circle cx="240" cy="200" r="6" fill="`#1f5fa8`" />  
 <circle cx="280" cy="200" r="6" fill="`#777777`" />  
 <circle cx="360" cy="200" r="6" fill="`#a84a1f`" />  
 <text x="120" y="222" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111111`">Status quo 2</text>  
 <text x="240" y="222" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111111`">A 5</text>  
 <text x="280" y="238" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111111`">B 6</text>  
 <text x="360" y="222" text-anchor="middle" font-family="sans-serif" font-size="12" fill="`#111111`">C 8</text>  
</svg>

**One caution:** "absorbed" refers to *blocking*. If B is the **agenda setter** (the actor who writes the proposal), B still matters, because it chooses which point inside the win set gets proposed.

#### The procedure

```mermaid
flowchart TD
    A["1. Name the reform and its legal route"] --> B["2. List every yes that route requires"]
    B --> C["3. Record who holds each seat now"]
    C --> D{"4. Does the holder vote as one on this issue?"}
    D -- "No" --> E["Split into the factions whose votes are needed"]
    D -- "Yes" --> F["Treat as one position"]
    E --> G["5. Merge any that share the same position"]
    F --> G
    G --> H{"6. Is a position between two others?"}
    H -- "Yes" --> I["Absorbed as a blocker, but note if it sets the agenda"]
    H -- "No" --> J["Counts as a veto player"]
    I --> K["7. Recount, check distance, find the win set"]
    J --> K
```

#### Worked example: France, 1986

In March 1986 the main right-wing parties won a bare absolute majority in the National Assembly. President Mitterrand, a Socialist, stayed in office and appointed Jacques Chirac, from the right, as prime minister. This was cohabitation. The new government wanted to sell 65 state-controlled companies to private owners. [news.yahoo.com](https://uk.news.yahoo.com/cohabitation-government-begins-france-archive-104022775.html)[paperspast.natlib.govt.nz](https://paperspast.natlib.govt.nz/newspapers/CHP19860716.2.69.1)

**Step 1: reform and route.** Privatisation had two routes:

- **Decree route:** Parliament authorises the government to act by *ordonnance* (a government decree with the force of law), which also needs the President's signature.
- **Statute route:** Parliament debates and passes an ordinary law.

*Why this comes first:* veto players are counted per route, not once per country.

**Step 2: required yeses.** The decree route needs the Assembly majority to authorise it, the government to draft it and the President to sign it. The statute route needs Parliament to pass it. The President must then promulgate it (formally put it into effect) within fifteen days. He may ask for it to be debated again, but Parliament cannot refuse that request, and he has no power to kill it that way. (The Senate is left out here: it sided with the government, and French procedure can give the Assembly the final word on ordinary laws.) [elysee](https://www.elysee.fr/en/french-presidency/constitution-of-4-october-1958.md)[elysee](https://www.elysee.fr/en/french-presidency/constitution-of-4-october-1958)

*Why:* a power to delay is not the same as a power to block.

**Steps 3 and 4: holders and discipline.** The government and Assembly majority were on the right, and the presidency was on the left. **[Inference]** The right was a coalition of more than one party, but it can be treated as voting together on privatisation, since it went on to pass the measure.

*Why:* merging rests on behaviour on this issue, not on a shared name.

**Steps 5 and 6: merge and absorb.** Government plus Assembly majority become **one** position. The President opposes, so he is not merged, and with only two positions neither lies between others.

**Step 7: recount and predict.**

| Situation | Decree route | Statute route |
| --- | --- | --- |
| Before March 1986 (Socialist president and Assembly majority) | 1 | 1 |
| Cohabitation | **2** | **1** |

The prediction: the President can block the shortcut but not the law. That is what happened. After Mitterrand refused to sign the privatisation decrees, the government turned them into a bill, which Parliament adopted. [thelocal](https://www.thelocal.fr/20220614/best-frenemies-when-french-leaders-are-forced-to-cohabit)

**What to take from it:** the constitutional text did not change between 1985 and 1986, yet the veto map did. This is *Same Text, Different Power* again. Cohabitation also did not make the President a veto player on everything. France has had three such periods, totalling nine years, and each reform still needs its own count. [vie-publique](https://www.vie-publique.fr/parole-dexpert/270319-les-cohabitations)

---

### Faded Example

*This country and its numbers are invented.*

After an election, a presidential republic considers a new pollution tax, measured from 0 (no tax) to 10 (very high). The status quo is **0**. The bill needs the lower house, the upper house and the president, and the veto cannot be overridden.

| Actor | Situation | Preferred position |
| --- | --- | --- |
| President (Blue Party) | Signs or vetoes | 6 |
| Lower house | Disciplined Green majority, **writes the bill** | 3 |
| Upper house | Blue majority with two factions, both needed: *loyalists* | 6 |
|  | *rural members* | 4 |

> [!question] Fill the gaps
>
> 1. Naive count of veto players by institution: ___
> 2. Which institution must be split? ___
> 3. Which actors can be merged? ___
> 4. Which remaining position is absorbed? ___
> 5. Effective veto players: ___
> 6. Win set: ___ to ___
> 7. What tax level would you expect to be proposed and passed? ___

> [!check]- Answer & Why
>
> 1. **Three:** lower house, upper house, president.
> 2. **The upper house.** Both factions are needed for a majority, so either one can block.
> 3. **President and Blue loyalists**, both at 6. They share a position, even though they sit in different institutions.
> 4. **The rural faction** at 4, which lies between 3 and 6.
> 5. **Two:** the Green lower house (3) and the President with loyalists (6).
> 6. **Above 0 and below 6.** The Greens accept 0 to 6, and the President's side accepts 0 to 12. The overlap is 0 to 6.
> 7. **3.** The Greens write the bill, and their preferred level is inside the win set.
>
> The count went from 3 institutions to 4 actors (after splitting) to 2 effective veto players. Divided government did **not** mean deadlock, because both sides preferred some tax to none.

---

### Boundary Conditions & Failure Modes

#### 1. A voting threshold can bring the minority back

In the US Senate, ending extended debate so a bill can move to a vote normally takes three-fifths of all senators, or 60 of 100. A perfectly disciplined party with 55 seats still needs five outsiders. **For bills subject to that rule, the other side can be a veto player even though one party "controls" everything.** Some measures follow other rules, so check the route. [senate](https://www.senate.gov/about/powers-procedures/filibusters-cloture.htm?eid=4447)

#### 2. Discipline can fail on one issue

A British government normally relies on disciplined support in the House of Commons. Yet in January 2019 its Brexit deal was rejected 432 to 202, with 118 Conservative lawmakers voting against their own government. Fused powers did not produce a single veto player on this question. [instituteforgovernment](https://instituteforgovernment.org.uk/article/explainer/parliament-meaningful-vote-brexit)[cesifo](https://www.cesifo.org/DocDL/cesifo1_wp7819.pdf)

#### 3. Some party labels carry little discipline

Research on the Philippine House describes heavy party switching that can weaken accountability and ideological consistency. Where members move easily, count the blocs that actually act together, which may follow a leader, region or shared interest more than a party name. [archium.ateneo.edu](https://archium.ateneo.edu/asog-pubs/140)

To test discipline, ask:

- Have members voted together on similar issues?
- Can leaders reward loyalty or punish defection?
- Has the party released members to vote as they wish (a *free vote*)?
- Have there been recent defections or rival leadership claims?

#### 4. Other limits

| If... | Then... |
| --- | --- |
| Coalition partners hold different positions and each is needed | Count them as separate **partisan** veto players, even inside one cabinet. |
| The reform involves several issues at once | The simple "between two points on a line" shortcut may fail. |
| The route adds a court, referendum or constitutional threshold | Recount from step 1. |
| The absorbed actor sets the agenda | Keep it in your forecast of *which* change passes. |
| The law passes | You have assessed adoption only. Delivery can still fail. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem (invented case)  
> A parliamentary country has a coalition of three parties, and all three are needed for a lower-house majority: **Red** wants 2, **Amber** wants 4, **Teal** wants 6. The upper house must also approve and is held by a disciplined Red majority. The status quo is **8**.
>
> (a) How many effective veto players are there, and what is the win set?  
> (b) Teal leaves. **Violet**, which wants 3, replaces it and is needed for the majority. What changes?  
> (c) Under the original coalition, what would happen if the status quo were 5?

> [!check]- Answer & Why  
> **(a) Two: Red and Teal. Win set: above 4 and below 8.** Red in the two houses merges into one position. Amber (4) lies between Red (2) and Teal (6), so it is absorbed. Teal, closest to the status quo, accepts only 4 to 8, and the others accept that whole range.
>
> **(b) Still two, now Red and Amber, but the win set widens to above 0 and below 8.** Violet (3) is absorbed. The distance between the outer positions falls from 4 to 2. Policy stability drops even though the number of effective veto players stays the same, so always check **distance** as well as count.
>
> **(c) Deadlock.** Red accepts only values below 5, while Teal accepts only values from 5 to 7, excluding 5 itself. There is no overlap.

> [!question] Transfer: a city ordinance  
> Under the Philippine Local Government Code, a mayor may veto an ordinance as beyond legal authority or harmful to public welfare, giving written reasons. The council can override with two-thirds of all its members.  
> [scribd](https://www.scribd.com/document/474150339/dilg-legalopinions-veto)[elibrary.judiciary.gov.ph](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/2/3882)  
> *Invented case:* A council has 12 voting members, and passing an ordinance takes 7. After an election, 9 carry the label of a party opposed to the mayor, and 3 belong to the mayor's party. The opposing party wants to cut market stall fees, and the mayor objects on public-welfare grounds. Ignore review by other bodies.
>
> Count the veto players if: (a) all 9 vote together; (b) only 6 do, while the other 3 side with the mayor.

> [!check]- Answer & Why  
> **(a) One: the 9-member bloc.** An override needs 8, and the bloc has 9. It can pass the ordinance and override the veto, so the mayor's agreement is not required.
>
> **(b) Two: the 6-member bloc and the mayor's camp.** The bloc cannot reach 7 to pass alone, or 8 to override. The mayor's camp has 6 votes (3 + 3) and the veto. The mayor and those members share a position, so they merge.
>
> The labels read 9 to 3 in both cases. Only behaviour on this issue tells you whether the veto matters. A formal veto that can certainly be overridden does not make its holder a veto player on that measure.

---

### Retention Anchors

**Decision triggers**

- "The president's side controls Congress" → test whether each chamber wants the same thing.
- "The opposition won the assembly" → ask **which powers** the president still holds for this route.
- "One party has a majority" → check discipline and voting thresholds.
- "A coalition changed" → recount positions **and** remeasure distance.

**Invariants**

- A veto player is someone whose agreement is required.
- Count per reform and per legal route.
- Same position means merge. A needed faction means split. A position between others means absorbed as a blocker.

**Common traps**

| Trap | Correction |
| --- | --- |
| Three institutions, so three veto players | Merge and absorb first. |
| Same party label, so one veto player | Test how members vote. |
| Divided government, so nothing passes | Check whether the win set is empty. |
| Cohabitation, so the president can block everything | Check each power and route. |
| Absorbed, so irrelevant | The agenda setter still shapes the result. |

**Sources consulted**

- [Absorption rule, University of Konstanz repository](https://kops.uni-konstanz.de/server/api/core/bitstreams/8d53095e-a6f1-48b1-96ba-d65d4aa36ede/content) (a secondary account of Tsebelis, *Veto Players*, 2002)
- [French Constitution, Élysée](https://www.elysee.fr/en/french-presidency/constitution-of-4-october-1958) and [Vie publique on cohabitation](https://www.vie-publique.fr/parole-dexpert/270319-les-cohabitations)
- [The Local: French cohabitations](https://www.thelocal.fr/20220614/best-frenemies-when-french-leaders-are-forced-to-cohabit)
- [Inquirer: signing of the 2019 budget](https://newsinfo.inquirer.net/1107967/duterte-congress-squabble-delayed-signing-of-2019-budget)
- [Institute for Government: the Brexit votes](https://instituteforgovernment.org.uk/article/explainer/parliament-meaningful-vote-brexit)
- [US Senate: filibusters and cloture](https://www.senate.gov/about/powers-procedures/filibusters-cloture.htm?eid=4447)
- [Mendoza, Cruz and Yap on party switching](https://archium.ateneo.edu/asog-pubs/140)
- [Supreme Court E-Library: mayoral veto override](https://elibrary.judiciary.gov.ph/thebookshelf/showdocs/2/3882)
