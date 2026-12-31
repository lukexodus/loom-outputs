## Parties Without Glue

### Advance Organizer

**Where this fits.** You have seen who tends to hold offices (dynasties) and how families keep them despite term limits. This unit asks how those officeholders **group together** once they are in Congress. The next unit looks more closely at how public money moves between them.

**The problem it solves.** On election night you can count winners by party. That count is often a poor guide to who will support the President a few months later.

**Two quick refreshers**

- **Term limits and the family relay:** when an officeholder hits a limit, a relative can take the seat and keep it in the family.
- **Checks between branches:** Congress can restrain the President through budgets, oversight, veto overrides and impeachment, while courts review abuses.

**Three new ideas:** program-based versus personality-based parties, party switching toward the sitting President, and the capture of the party-list system.

> [!question] Entry Prediction  
> A new President wins with a small party holding 5 of 316 House seats. The former ruling party holds 110. **One year later**, what has happened to those numbers, and to the House's willingness to check the President? Write down a guess and a reason.

> [!check]- Answer & Why  
> Expect the President's party, or an allied party led by the President's partners, to grow sharply. Expect the former ruling party to shrink and the House to become friendlier to the President.
>
> The reason is that the presidency changed hands while the rules that make joining attractive and leaving cheap stayed the same. This is a likely pattern, not a law of nature. If you predicted "5 and 110, because voters chose those parties," keep that guess in mind for the next section.

---

### Intuition to Formalism

#### Concrete: 2016

In the 2016 election, the outgoing President's Liberal Party won the most House seats. Rodrigo Duterte's party, PDP-Laban, won just three, and Liberal members began leaving for it immediately. [Wikipedia](https://www.wikipedia.org/wiki/2016_Philippine_House_of_Representatives_elections)

By May 2017, PDP-Laban had 121 members in a 292-member House. Its share went from about 1% to $121 \div 292 \times 100 \approx 41\%$, with no new general election in between. [interaksyon.philstar.com](https://interaksyon.philstar.com/breaking-news/2017/05/10/71214/7-lp-members-including-roman-defecting-to-pdp-laban/amp/)

#### Representational: three episodes

| Episode | What changed at the top | Movement in the House |
| --- | --- | --- |
| 2016–2017 | New President | Toward PDP-Laban |
| 2022–2025 | New President; his cousin becomes Speaker | Toward the Speaker's party, Lakas |
| 2025–2026 | New Speaker from the President's own party, PFP | Away from Lakas, toward PFP and others |

The second episode is large. Lakas won 26 seats in 2022. By July 2025 it reported 111 members in a 317-member House. [Wikipedia](https://en.wikipedia.org/wiki/2022_Philippine_House_of_Representatives_elections)[mb](https://mb.com.ph/2025/07/02/lakas-cmd-members-in-house-climb-to-111)

Then the Speakership passed from Lakas's Martin Romualdez to Faustino Dy III of the Partido Federal ng Pilipinas (PFP), the President's party. By May 2026, news reports said Lakas had fallen to about 70, while a Lakas leader had put it at 81 days earlier. [newsinfo.inquirer.net](https://newsinfo.inquirer.net/2224307/house-leadership-change-local-politics-factor-in-party-movements)[newsinfo.inquirer.net](https://newsinfo.inquirer.net/2223717/party-changes-start-in-house-some-lakas-members-leave-for-nup-pfp)

#### The flow

```mermaid
flowchart TD
    A["Election: seats counted by party label"] --> B["President takes office and leads budget and spending"]
    B --> C{"Member already in the President's camp?"}
    C -->|Yes| H["Stays in the majority"]
    C -->|No| D["Weighs staying against joining"]
    D -->|"Leaving costs little"| F["Joins or allies with the President's camp"]
    D -->|"Has reasons to hold out"| G["Stays in a small opposition"]
    F --> I["Large majority aligned with the President"]
    H --> I
    I --> J["House checks on the President weaken"]
    I -.->|"Leadership change or next presidential race"| K["Members move again"]
```

#### Abstract: the rule

> **Where parties are weak, the House majority is largely assembled around whoever holds power, often after the votes are counted.**

To predict realignment:

1. Identify the President's **camp**: the President's party plus the allied parties and House leaders.
2. Expect unattached and rival district members to drift toward it.
3. Recount the House as *with the camp* or *outside it*.
4. Check what the outside group is still large enough to do.
5. Watch for events that move the center of power.

---

### Two Kinds of Party

A **platform** is a party's stated set of policy positions.

- A **program-based party** is held together by positions. You can broadly predict how members will vote, and the party outlasts any one leader.
- A **personality-based party** is held together by a leader or family. Its positions shift with the leader, and members come and go with power.

These are two ends of a range. Use four tests to place a party on it:

| Test | Leans program-based | Leans personality-based |
| --- | --- | --- |
| Can you name two firm positions before the election? | Yes, specific ones | Only broad slogans |
| Do members keep them when the President disagrees? | Usually | Rarely |
| What happens after losing the presidency? | Most members stay | Many leave |
| Who picks candidates? | Members, under rules | A leader or family |

In the Philippines, some smaller parties and party-list groups, such as Akbayan or the Makabayan groups, have identifiable agendas and sit nearer the program end. "Nearer the program end" says nothing about whether their program is right.

---

### First-Principles Mechanism

#### Why the pull exists

- **The executive matters to every district.** The President submits the national budget, the executive carries it out, and the President can veto individual budget items. A representative has reason to want good relations with that office.
- **Leaving is cheap.** No general law takes a district representative's seat away for switching parties.
- **The base travels with the person.** Where support rests on a family name and local network, changing labels may lose few voters. [Inference]
- **The majority shares out positions.** Committees are the small groups that screen bills and hold hearings, and the majority largely decides who chairs them.
- **Moves reinforce each other.** As colleagues leave, staying outside becomes lonelier and less useful.

#### Worked example: what a 90% bloc does to checks

In June 2025, a Speaker's ally claimed at least 285 House members backed Romualdez's continued leadership. Treat that claim as the premise of this exercise. Backing a Speaker is also not identical to backing the President on every issue. [manilastandard](https://manilastandard.net/news/314604069/congressmen-governor-join-lakas-party.html)

1. **Share:** $285 \div 317 \times 100 \approx 90\%$. *Why:* shares let you compare Houses of different sizes.
2. **Outside the bloc:** $317 - 285 = 32$. *Why:* checks often depend on what the outsiders can do alone.
3. **Impeachment threshold:** one third of all members can send charges to the Senate, so $317 \div 3 \approx 105.7$, rounded up to 106. *Why:* 32 cannot reach 106 without defectors from the bloc.
4. **Veto override:** this needs two thirds of each chamber. *Why it matters little here:* a majority aligned with the President is unlikely to pass what the President rejects.
5. **Oversight:** hearings remain legally possible, but the majority controls most of the agenda.
6. **What party arithmetic does not settle:** the Senate is elected separately, and courts can still strike down grave abuse of discretion.

**Conclusion:** the constitutional checks stay on paper unchanged, while the likelihood of the House *using* them against the President falls.

---

### Refuting Two Misconceptions

#### 1. "A party label tells you the candidate's program"

**Predict:** A representative joins PDP-Laban in 2016. Do you now know their position on changing the country to a federal system (one where regions hold constitutionally protected powers)?

**Refute:** No. Federalism was the party's main agenda, yet many members arrived only after it won the presidency. The charter was never changed to adopt federalism. [pursuit.unimelb.edu.au](https://pursuit.unimelb.edu.au/articles/the-philippines-is-a-test-case-for-asia-s-new-federalism)

**Repair:** Treat a label as a clue about **current alignment**. To learn a program, check past votes, specific commitments and whether they survived a change of President.

#### 2. "Switching is only a matter of character"

**Predict:** If every switcher were replaced by an honest successor, would the waves stop?

**Refute:** Apply the **replacement test**. The successor faces the same executive, the same weak penalty for leaving and the same district needs. Many members moving the same way right after power changes is a pattern that individual character alone explains poorly.

**Repair:** Rules and incentives create the pull. Character and conviction affect who resists it. A structural explanation does not excuse anyone's choice.

#### Where the rule bends

- **Party-list members face a penalty.** Under RA 7941, one who changes party or sector during the term forfeits the seat. [scribd](https://www.scribd.com/document/426025999/RA-7941-Party-List-Law-pdf)
- **Movement is not one-way.** In October 2026, Rep. Sandro Marcos, the President's son, reportedly left PFP to join Lakas. Family ties and positioning for later races can cut across the pull. [Inference] [gmanetwork](https://www.gmanetwork.com/news/topstories/nation/1005947/sandro-marcos-left-ruling-party-pfp-to-join-lakas-sources-say/story/)
- **Manila is not the whole map.** Members may move as provincial blocs. A National Unity Party leader described his party as holding most House members in places such as Bohol, Cebu and Cavite. A national label can sit on top of very different local rivalries in Ilocos, Iloilo, Bicol or Lanao. [newsinfo.inquirer.net](https://newsinfo.inquirer.net/2224307/house-leadership-change-local-politics-factor-in-party-movements)
- **Senators are less tied to any one district**, since they are elected nationwide for six years. Predict the Senate separately.

---

### The Party-List System and Its Capture

Each voter gets two House votes: one for a district representative and one for a **party-list group**. Groups win seats roughly in proportion to their votes, and each fills them from its list of nominees.

The Constitution gives party-list members 20% of the House, with 80% from districts. With 256 district seats (an illustrative number), let $P$ be the party-list seats: [scribd](https://www.scribd.com/document/266107817/banat-vs-comelec)

$$
P = 0.2(256 + P) \Rightarrow 0.8P = 51.2 \Rightarrow P = 64
$$

Three rules shape who gets in:

- No group may hold more than three seats. [scribd](https://www.scribd.com/document/266107817/banat-vs-comelec)
- The Supreme Court's 2009 *BANAT* ruling removed the 2% bar where it kept the 20% from being filled. [opinion.inquirer.net](https://opinion.inquirer.net/?p=121716)
- Its 2013 *Atong Paglaum* ruling held that national and regional parties need not represent a marginalized sector. [Wikipedia](https://en.wikipedia.org/wiki/Party-list_representation_in_the_House_of_Representatives_of_the_Philippines)

**Capture** means a tool built to widen representation comes to be used by people who already have power.

The Philippine Center for Investigative Journalism (PCIJ) counted 32 of 64 party-list members in the current Congress as coming from active political clans. It found at least 17 seats held by families already represented in the House or Senate. Groups with dynastic representatives also spent an average of ₱30.1 million on the 2025 campaign, against ₱13.9 million for the others. [pcij.org +2](https://pcij.org/?p=24837)

A family tie is not proof of wrongdoing, and not every group is captured. The structural point is that a second ballot line can give a family another route into the same chamber.

A reform bill, House Bill 9906, would bar nominees closely connected to sitting lawmakers, government contractors and certain former officials. As of late December 2026 it was not law. [bworldonline](https://bworldonline.com/the-nation/2026/12/28/803589/house-may-approve-measure-reforming-party-list-system-in-first-quarter/)

---

### Contrasting Cases

|  | A. District switch | B. Bangsamoro 2026 | Non-example: coalition |
| --- | --- | --- | --- |
| What happens | A member joins the President's camp | Regional parties compete for seats and then bargain | Two parties agree to cooperate |
| Do labels change? | Yes | Not needed to form a government | No |
| What holds the group together? | Often access to power | Party seats plus post-election deals | An agreement |
| What to predict | Larger President-aligned bloc | Negotiation decides who governs | Count both parties in the camp, with no switch |

**Case B in detail.** The Bangsamoro region has a **parliamentary** system, where the elected assembly chooses the head of government. In its first regular election in September 2026, the leading parties finished with 31 and 30 of 80 seats. Neither had the 41 needed for a majority. Parliament chose Abdulraof Macacua as Chief Minister with 51 votes. [iri](https://www.iri.org/wp-content/uploads/2026/11/IRI-BARMM-2026-Draft-07.pdf)

Only half the seats came from the party vote. The rest came from districts and sectors.

This design gives parties a bigger formal role. It is **too early** to say whether they will become program-based. Regional autonomy also does not by itself guarantee better government; you need evidence about what that government delivers.

The coalition non-example matters when counting: Lakas and PFP signed an agreement for the 2025 midterms while remaining separate parties. [newsinfo.inquirer.net](https://newsinfo.inquirer.net/1967151/lakas-cmd-members-in-house-now-at-102-after-2-solons-join)

---

### Faded Example

> [!question] Complete the prediction  
> **Hypothetical:** A President takes office from a small party based in the Visayas. The House has 318 members. The President's party has 20, its allies 40, the former ruling party 130, party-list groups 64 and others 64. These groups do not overlap.
>
> 1. **Done for you:** the starting camp is $20 + 40 = 60$, about 19%.
> 2. Which way will members likely move, and why?
> 3. If the camp reaches 230, what is its share, and can the outsiders impeach alone?
> 4. Name one observation that would weaken your prediction.

> [!check]- Answer & Why  
> **2.** District members from the former ruling party and others are likely to drift toward the camp, because the executive now matters to their districts and leaving costs little. Party-list members can vote with the camp without changing affiliation, which keeps their seats.
>
> **3.** $230 \div 318 \times 100 \approx 72\%$. Outsiders number $318 - 230 = 88$. Impeachment by one third needs $318 \div 3 = 106$, so they cannot do it alone.
>
> **4.** Examples: the former ruling party keeps most of its members a year later; members join but repeatedly vote against the President's priority bills; or a rival center of power, such as a strong contender for the next presidency, draws members away. Each would show that formal labels or presidential power explain less than you assumed.

---

### Exit Check

> [!question] 1. Mechanism recall  
> Without looking back, explain why many legislators may move in the same direction soon after a presidential election.

> [!check]- Answer & Why  
> Control of the executive changes, and the executive matters to each district through the budget and its implementation. District members face little legal penalty for leaving, and often carry their own local base. As the majority forms, staying outside becomes less attractive. The shared timing comes from a shared change in incentives.

> [!question] 2. Discrimination  
> Sort these and give the consequence of each: (a) a district representative leaves the opposition for the President's party; (b) a party-list representative wants to do the same mid-term; (c) two parties sign a pact and keep their members.

> [!check]- Answer & Why  
> **(a)** Party switching toward the President. It enlarges the camp and generally carries no loss of seat.
>
> **(b)** A switch the law penalizes: the member forfeits the seat. The member may still vote with the majority without changing affiliation.
>
> **(c)** A coalition. It can enlarge the working majority with no switching, so a count by party label alone would understate the camp.

> [!question] 3. Novel transfer: bill and foreign policy  
> A newly elected President from a small party wants (i) a law giving tax incentives to electronics factories in Cebu and (ii) a new defense treaty amid West Philippine Sea tensions. The House is realigning toward the President. Only 11 of 24 senators are firm supporters. Predict both paths and name the likely binding constraint for each. Consider constitutional, dynastic, regional and economic factors.

> [!check]- Answer & Why  
> **Incentive law:** House passage becomes likely as the camp grows. It still needs the Senate, so Senate support is the first political constraint to test. Even after passage, economic limits such as power costs, transport and worker skills may bind, because a law cannot by itself create production. Regionally, gains for Cebu do not show gains for Mindanao or rural Luzon. Ask whether lawmakers' family or business interests are affected (dynastic).
>
> **Treaty:** the Constitution requires two thirds of all senators, or 16 of 24. With 11 firm, the President needs at least 5 more. This is the likely binding constraint. House realignment adds no treaty votes. Separate constitutional rules also apply to foreign troops and bases.
>
> **What would change the diagnosis:** credible commitments from five more senators, or, for the factories, evidence that investors already have adequate power and infrastructure.
>
> **Durability:** support resting on presidential alignment may weaken after the next election, so a passed law could later be revised or poorly followed through. [Inference]

> [!question] 4. Novel transfer: regional claim  
> A governor says, "I joined the President's party, so our province will now develop." What do you accept, and what do you test?

> [!check]- Answer & Why  
> Accept that the switch may improve access to national decision-makers. Do not accept that development follows.
>
> Test whether national transfers or projects actually rose, whether they were delivered, and whether gross regional or provincial product and household incomes changed compared with similar places. Ask which industries, peoples and towns benefited. A label change is a political fact, not an economic result.

> [!question] 5. Spiral link: the flooded barangay  
> Voters say, "Flood protection stalls because our representative is a turncoat. Elect a loyal one and it will work." Use the actor map and replacement test.

> [!check]- Answer & Why  
> Map who plans, appropriates, implements and audits the project: the national agency, Congress, local officials and oversight bodies. Then replace the representative with a loyal and honest one.
>
> If river planning remains split across places, maintenance is unfunded or the implementing agency lacks capacity, the flooding problem remains. Loyalty to a personality-based party could even reduce pressure to investigate an allied administration. Character matters, but you must still find where the chain breaks.

---

### Retention Anchors

**Primitives**

- **Program-based party:** held together by positions.
- **Personality-based party:** held together by a leader or family.
- **President's camp:** the President's party plus allies, not the party label alone.
- **Party-list capture:** an avenue for wider representation used by the already powerful.

**Causal edges**

- Executive power + cheap exit + portable local base → movement toward the camp.
- Larger aligned majority → House less likely to use its checks against the President.
- Leadership change or a coming presidential race → possible new movement.
- Second House ballot + weak safeguards → another route for dynasties.

**Refuted misconceptions**

- A party label does not reliably reveal a program.
- Switching is not only a character problem.
- A House majority does not guarantee Senate votes, court approval or economic results.

*Rosters and pending bills are current only to about 30 December 2026 and can change quickly.*
