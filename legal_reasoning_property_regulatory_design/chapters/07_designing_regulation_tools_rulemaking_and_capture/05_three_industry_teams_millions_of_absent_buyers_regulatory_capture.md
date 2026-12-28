## Three Industry Teams, Millions of Absent Buyers: Regulatory Capture

### Advance Organizer

This chapter asks how rules get designed. This unit asks **who shapes a rule while it is still being written**.

Two ideas carry over:

- **Comparing at the margin:** a person takes one more step only if its expected gain beats its cost.
- **Agency rulemaking:** a legislature hands an agency power to make rules, the agency publishes a draft and takes public comments, and a court can review the result.

An **agency** (or **regulator**) is a government body that writes and applies detailed rules. **Lobbying** means trying to persuade officials to decide your way. It can be entirely legal.

The problem is that a rule can be announced to protect the public and still end up protecting it very little. You will learn to predict that before the final text appears.

> [!question] Entry Prediction  
> An agency publishes this draft: *"Refrigerator makers must sell spare parts to any repair shop for 7 years."*
>
> Three companies make nearly all the refrigerators. Ten million households own them. The rule would save households more in total than it would cost the makers.
>
> Commit to an answer. Will the final rule most likely get stronger, stay the same, or get weaker? Where in the text would a change hide?

> [!check]- Answer & Why  
> The likeliest direction is **weaker**, though it is not certain. Each maker has far more at stake than each household, so makers can afford to take part in detail.
>
> The change would probably not delete the "7 years" headline, which is easy to notice. It is more likely to sit in a definition ("spare part"), a starting date, a vague word about price, or an exception.

### Intuition to Formalism

#### Step 1: The hearing room

Picture a public hearing on the draft. Three industry teams fill the front table with binders of failure records, cost figures and suggested wording. The seat for buyers is empty. Outside, millions of people go about their day. Each would lose only a little if the rule were weakened.

<!-- tapestry-visual:start id=ch07.it05.v1 -->
![Three teams with thick binders sit at a hearing table before an official holding a draft rule. The public's chair is empty. Outside the windows a vast crowd goes about daily life, each with only a small coin at stake.](Attachments/ch07_it05_v1.jpg)
*Few people with much at stake fill the room; many with little at stake stay away.*
<!-- tapestry-visual:end id=ch07.it05.v1 -->

The picture compresses one thing. Much real influence happens in written filings and private meetings, not in one hearing room.

Notice also what buyers lack. They **own** their refrigerators and may use or sell them, but ownership alone does not give them a right to make the maker sell a part. Here, the rule would have to create that right.

#### Step 2: Worked example, why the seat stays empty

All figures are invented for teaching.

|  | One household | One maker |
| --- | --- | --- |
| How many | 10,000,000 | 3 |
| Stake per year | $6 saved by the rule | $15,000,000 in cost from the rule |
| All together | $60,000,000 | $45,000,000 |
| Cost of taking part seriously | 5 hours × $10 = $50 | A hired team: $500,000 |

**1. Compare the totals.** The rule saves $60 million and costs $45 million, a net gain of $15 million a year. On these numbers, it is worth having.

**2. Ask whether one household should comment.** Suppose its comment has a 1 in 1,000 chance of changing the result:

$$
0.001 \times \$6 = \$0.006
$$

That is under one cent of expected gain for $50 of effort. Even a *certain* win of $6 would not repay $50. The household also gets the rule's benefit whether or not it comments, so waiting for others is tempting.

**3. Ask whether one maker should hire a team.** Suppose the team raises the chance of removing that $15 million cost by 10 cases in 100:

$$
0.10 \times \$15{,}000{,}000 = \$1{,}500{,}000
$$

That beats the $500,000 price, so the maker hires.

**4. Draw the conclusion.** Everyone is choosing sensibly. The room still tilts, and the side with the larger **total** stake is the one missing.

#### Step 3: Watch the draft drift

**Drift** here means the text moving away from its purpose between draft and final.

| Draft says | Final says | Effect |
| --- | --- | --- |
| "Any part needed for repair" | "Parts the maker lists as replaceable" | The maker now controls the definition |
| "7 years after the model's **last** sale" | "7 years after the model's **first** sale" | If a model sells for 4 years, the last buyer gets only 3 |
| "No higher than the price charged to the maker's own repair centres" | "A reasonable price" | A bright line becomes an open-ended standard that someone must dispute |
| No exception | "Unless the maker finds outside repair unsafe" | The regulated party decides its own carve-out |

The headline "7 years of spare parts" survives all four changes. A rule can sound just as strict and deliver much less. The words on the page matter together with who controls their meaning and who will challenge it.

```mermaid
flowchart TD
    A["Few makers: large stake each"] --> C["Pay for teams, data and meetings"]
    B["Many buyers: small stake each"] --> D["Taking part costs more than it returns"]
    C --> E["Agency hears mostly makers' facts and wording"]
    D --> E
    E --> F["Definitions, dates, standards and exceptions shift"]
    F --> G["Headline stays, protection shrinks"]
    H["Design features that resist drift"] -.-> E
    H -.-> F
```

#### The portable rule

When **a few gain much** from a change and **many lose a little**, expect the text to drift toward the few, especially in technical details, unless something supplies the missing facts and voice. [Inference] This is a tendency that guides prediction, not a law that fixes every outcome.

### First-Principles Mechanism & Misconceptions

#### Idea 1: Concentrated gains, diffuse costs

**Concentrated gains** means a benefit split among a few, so each share is large. **Diffuse costs** means a loss spread across many, so each share is small. The cause of drift is the size of each person's share compared with the cost of acting. Economists such as Mancur Olson and George Stigler developed this line of thought in the 1960s and 1970s.

It has limits:

- A buyers' group or a repair-shop association can pool small stakes into one large voice.
- If both sides are concentrated, such as big shippers against big ports, each has reason to show up.
- A widely reported scandal can make many people pay attention despite small stakes.

#### Idea 2: Dependence on the regulated for information

The agency needs facts: how often compressors fail, what stocking parts costs, which repairs are risky. **The makers often hold those facts.** This is dependence on the regulated for information.

No one has to lie. A firm can submit true figures and simply choose which true figures to submit. If nobody else can check them or supply others, they become the agency's picture of the world.

A study of US Environmental Protection Agency rules on toxic air pollution found a large imbalance. Before draft rules were published, industry averaged 84 informal contacts with the agency per rule, against 0.7 for public interest groups. During comment, industry filed about 81% of comments and public interest groups 4%. [wcl.american.edu](https://digitalcommons.wcl.american.edu/alr/vol63/iss1/4)

Read that carefully. A critic of how the study was interpreted argued that the law behind these rules required the agency to base standards on what the best-performing sources achieved, so it had to seek data from industry. Heavy contact shows **opportunity** to influence. It does not by itself prove the result was wrong. [cei](https://cei.org/?p=54564)

#### Idea 3: Regulatory capture

**Regulatory capture** is when an agency's decisions come to serve the group it regulates at the expense of the public purpose it was given. It comes in degrees: one clause, one rule, or a whole agency's habits.

To test for it, ask three things:

1. What was the rule's purpose?
2. Did the change serve the regulated group at that purpose's expense?
3. Did it happen because of that group's advantage in access, information or influence, rather than the strength of its reasons?

#### Misconception 1: "Capture only means bribery"

> [!question] Predict  
> No official receives money or gifts. Officials honestly believe the makers' engineers, whom they meet weekly, and they adopt the makers' definitions unchecked. Buyers lose most of the protection. Can this be capture?

> [!check]- Answer & Why  
> **Yes, it can.** The refutation is in the mechanism: every step in the diagram works without a single payment.
>
> **Repair:** bribery is one illegal route. Legal and quieter routes include control of information, frequent access, officials coming to see problems as the firms do, and officials hoping to work for those firms later. To detect capture, follow the reasons and the text as well as the money.

#### Misconception 2: "Public comment works like a majority vote"

> [!question] Predict  
> Buyers send 40,000 identical notes saying "Keep the rule strong." Three makers file 200-page reports with failure data and replacement wording. Does 40,000 to 3 settle it?

> [!check]- Answer & Why  
> **No.** In US federal rulemaking, commenting is not voting, and a single well-argued comment can carry more weight than many form letters. The agency has to reach a reasoned decision within its legal power and respond to significant points raised. A count of names is not a reason.  
> [mitcommlab.mit.edu](https://mitcommlab.mit.edu/eecs/commkit/public-comment-on-pending-regulation/)  
> **Repair:** the 40,000 notes can signal public concern and draw political attention. To move the text, buyers also need **evidence and specific wording**, for example repair records showing which parts fail after year 4. Other legal systems run consultation differently.

#### Design features that resist drift

| Feature | What it counters | What it does not solve |
| --- | --- | --- |
| Publish a log of all meetings and data, including those **before** the draft | Quiet early shaping | Listing meetings does not create a voice for buyers |
| Agency runs its own tests, and submitted data can be checked by others | Information dependence | Costs money and time that could go elsewhere |
| A funded **public advocate**, someone paid to argue the buyers' side | Small stakes that never get organised | The advocate needs independence and skill |
| Clear definitions that leave nothing for the maker to decide | Drift hidden in wording | Bright lines can include too much or too little |
| Written reasons for every draft-to-final change, open to court review | Unexplained reversals | Someone with enough at stake must bring the case |

A court is not a second chance to vote. It mainly checks legal power, proper procedure and reasoned decisions, so a rule can tilt and still survive review.

### Contrasting Cases

| Case | Who has what at stake | What happens | Verdict |
| --- | --- | --- | --- |
| **A. Quarry dust limits** | One quarry owner: much. 5,000 neighbours: a little each | The only dust readings come from the owner, and the limit is loosened to match them | **High capture risk:** concentration plus unchecked information |
| **B. Port handling rule** | Four shipping lines against five large exporters | Both file competing data, and the final rule splits the difference | **Lower risk of one-sided drift:** both sides can check each other. Small shoppers may still be unheard |
| **C. Non-example: faulty test** | Three makers against millions of buyers | Makers say the draft safety test breaks good machines. The agency's own lab confirms it and fixes the test | **Not capture:** industry won on checked evidence that serves the purpose |

Case C matters. "Industry got what it asked for" is not enough to show capture.

> [!question] Faded example: towing fees  
> A draft caps towing charges. It would save 200,000 drivers $4,000,000 a year in total. That same $4,000,000 would come from 5 towing firms, shared equally.
>
> 1. Find the average stake per driver and per firm.
> 2. Predict one likely change to the clause *"No tow may be charged above $100."*
> 3. Name one design feature that would resist that change.

> [!check]- Answer & Why
>
> 1. Each driver: $4,000,000 ÷ 200,000 = **$20**. Each firm: $4,000,000 ÷ 5 = **$800,000**. A firm's stake is 40,000 times a driver's, so firms have much more reason to hire help.
> 2. One likely change: *"No **base** tow may be charged above $100"*, leaving storage, night and equipment fees uncapped. The headline number survives while the total bill can rise.
> 3. Define "tow charge" to include **every** fee needed to get the car back. A public advocate supplying real itemised bills would also help. The definition blocks the gap, and the bills supply facts the firms might not.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Why can a rule that saves the public more than it costs firms still be weakened? Give the causal chain without using the word "bribe."

> [!check]- Answer & Why  
> The public's larger total is split into small shares, each worth less than the cost of taking part. The firms' smaller total is split into large shares that repay detailed effort. The agency therefore hears mostly from firms, often relying on facts only they hold, and the text moves their way.
>
> The key comparison is **stake per actor against cost of acting**, not total against total.

> [!question] 2. Discrimination  
> **X:** An agency takes no gifts, copies industry's cost figures without checking because no one else supplied any, and loosens a standard.  
> **Y:** An agency loosens a standard after its own study shows that the draft would raise prices and give buyers no added protection.  
> Which raises a capture concern?

> [!check]- Answer & Why  
> **X raises the concern.** It shows information dependence leading to a change that favours the regulated. It is not yet proof: you would still need to ask whether the figures were wrong or one-sided and whether the purpose suffered.
>
> **Y** favours industry but rests on the agency's own evidence and fits the public purpose. The outcome's beneficiary alone does not decide capture.

> [!question] 3. Novel transfer  
> A draft says: *"Two network companies may lay cable across private land after 60 days' written notice. They must pay each owner the full loss in land value."*
>
> There are 300,000 affected owners, each with about $40 at stake, $12,000,000 in total. Predict two points of drift and give two design features that resist them.

> [!check]- Answer & Why  
> Each company faces $6,000,000 if costs are shared equally, against $40 per owner, so expect detailed company input.
>
> **Likely drift:**
>
> - "Written notice" becomes a notice posted on a website, which many owners never see.
> - "Full loss" becomes a "standard payment" based on company figures.
> - An "urgent work" exception appears, with the company deciding what is urgent.
>
> **Resisting features:** require notice delivered to each owner; have an independent valuer set or check payment figures; fund a landowners' advocate; define "urgent" and require approval from someone other than the company. Any two that match your predicted drift work.
>
> The cable physically occupies land, so payment terms and notice directly affect owners' property rights. An owner with a much larger loss, such as a farm cut in two, has more reason to fight and may not fit the average.

> [!question] 4. Spiral link: loopholes and review  
> The final refrigerator rule requires makers to sell "replacement parts." A maker sells a broken hinge only as part of an entire $300 door.  
> (a) Why is this a loophole? (b) How does it connect to drafting and court review?

> [!check]- Answer & Why  
> **(a)** It arguably meets the words, since a replacement part is sold, but defeats the purpose of affordable repair. This is the same move as in *No Vehicles in the Park*: test the wording against what the rule was for. A court could read "replacement part" differently, so the loophole is arguable rather than guaranteed.
>
> **(b)** If makers pushed to delete a definition such as "the smallest part that can safely be replaced," the gap was built during drafting. Review of the rule can ask whether the agency stayed within its power, followed comment procedure and explained the deletion. Review does not guarantee that the court will prefer your wording.

### Retention Anchors

**Primitives**

- **Concentrated gains, diffuse costs:** few large shares against many small ones.
- **Information dependence:** the regulator needs facts held by those it regulates.
- **Regulatory capture:** decisions serve the regulated at the public purpose's expense.

**Causal edges**

- Large individual stake → detailed participation.
- Stake smaller than cost of acting → absence.
- Unchecked one-sided facts → higher risk of drift.
- Drift often hides in **definitions, dates, vague standards and exceptions**.
- Independent facts, open records, a funded public voice and written reasons → more resistance, not a guarantee.

**Refuted**

- ✗ "Capture means bribery." Legal access and information can produce it.
- ✗ "Most comments win." Reasons and evidence matter; comment is not a vote.
- ✗ "A strict-sounding headline means strong protection." Check who controls the details.
- ✗ "Industry winning proves capture." The industry may be right, so check the evidence against the purpose.
