## Risk the Ticket or Pay the Garage: Incentives at the Margin

### Advance Organizer

You can already take a rule apart: its trigger, its duty or permission, and its consequence. You can also count a risk. **Refresher:** *100 Parcels Shipped, 3 Broken* turned a risk into an average cost by imagining 100 similar cases, adding up the total loss and dividing by 100. That average is the expected loss.

This unit joins the two. Reading a rule tells you what it *says*. It does not tell you what people will *do*. A shop owner, a builder or a driver faces the rule with their own costs in front of them, and you need a way to predict their choice.

```mermaid
flowchart LR
    A["Read the rule"] --> B["Count the risk"]
    B --> C["Predict the choice<br/>(this unit)"]
    C --> D["Next: two people<br/>trading a used bike"]
```

---

> [!question] Entry Prediction  
> Two streets have identical signs: **"No Parking, $50 Fine."**
>
> Mara can park illegally right at her door, or pay $8 for a garage that adds 10 minutes of walking. She would otherwise spend those minutes on paid tutoring at $18 an hour.
>
> - On **Street A**, an illegally parked car gets ticketed on 4 mornings out of 100.
> - On **Street B**, it gets ticketed on 30 mornings out of 100.
>
> If Mara cares only about money, where does she park on each street? Does raising Street A's fine to $100 change her choice there? Commit to an answer first.

> [!check]- Answer & Why  
> She parks illegally on Street A and uses the garage on Street B. Raising Street A's fine to $100 changes nothing.
>
> The signs match, but the average cost of ignoring them does not: $2 a morning on A and $15 on B, against $11 for using the garage. Doubling A's fine lifts $2 to only $4. The next section builds these numbers.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete morning

Mara is choosing between two things, so list what each one really costs her.

**The garage** costs $8 in cash. It also costs 10 minutes. At $18 an hour, 10 minutes of tutoring is worth $3. Her full cost is $11.

That $3 is real even though no one hands her a bill. **Opportunity cost** is the value of the best thing you give up when you take an option. By walking, Mara gives up tutoring income. By paying $8, she gives up whatever else that money would have bought.

**The street** costs nothing on most mornings and $50 on a ticket morning. To compare it with a steady $11, use your 100-case tally.

#### Step 2: The tally

| Over 100 mornings | Street A | Street B |
| --- | --- | --- |
| Tickets | 4 | 30 |
| Total fines | $200 | $1,500 |
| Average ticket cost per morning | $2 | $15 |
| Full cost of the garage per morning | $11 | $11 |
| Cheaper choice | **Street** | **Garage** |

The fine, the chance of being caught and the price of the garage each push on Mara's choice. Each is an **incentive**: a cost or reward that depends on which option you pick, and so can tilt the pick.

```mermaid
flowchart TD
    G["Garage cash: 8 dollars"] --> C["Full cost of obeying"]
    T["Tutoring given up: 3 dollars"] --> C
    F["Size of fine"] --> E["Expected cost of breaking"]
    P["Chance of being caught"] --> E
    C --> Q{"Which is smaller?"}
    E --> Q
    Q -->|"Obeying"| O["Use the garage"]
    Q -->|"Breaking"| B["Park on the street"]
```

#### Step 3: The abstract rule

Let $C$ be the full extra cost of obeying, $p$ the chance of being caught and made to pay, and $F$ the fine.

$$
\text{A money-minded person breaks the rule when } p \times F < C
$$

They obey when $p \times F > C$. When the two are equal, money gives no reason either way.

You can solve for the tipping point. For Mara, $p \times 50 = 11$, so $p = 0.22$. Above 22 tickets in 100 mornings, she uses the garage.

The invariant is this: **a change alters a choice only if it changes the comparison enough to flip which option is better.**

---

### First-Principles Mechanism & Misconceptions

#### Why it works

A choice is a comparison. A cost that lands on only one option can change which option wins. A cost you pay either way drops out. So to predict behavior, ask three questions:

1. What options does this person actually have?
2. What does each option cost and pay, including what is given up?
3. Which of those numbers did the change move, and did the winner flip?

#### Misconception 1: "Rules are obeyed automatically"

> [!question] Predict  
> A city prints "No Parking, $50 Fine" on a sign and then never sends anyone to check. No one else reports cars. What does a money-minded Mara do?

> [!check]- Answer & Why  
> **Refute:** She parks there. Here $p = 0$, so $p \times F = 0$, which is less than $11. The words on the sign are complete and clear, yet they put no money cost on breaking the rule.
>
> **Repair:** A written rule tells you the duty and the consequence. To predict behavior, you also need the chance that someone acts and the consequence actually lands, set against what obeying costs.

#### Misconception 2: "A stricter rule always gets more obedience"

A food stall owner must get rid of used cooking oil. Taking it to an approved depot has a full cost of $30. Dumping it carries a $200 fine, and dumpers are caught 5 times in 100. A city agency is writing a new regulation, and groups are fighting over what it should say.

> [!question] Predict  
> Which of these gets a money-minded owner to use the depot?
>
> - **A:** Double the fine to $400.
> - **B:** Send more inspectors, so 20 dumpers in 100 are caught.
> - **C:** Open a nearby depot, cutting the full cost of obeying to $5.
> - **D:** Do B, but also require costly sealed containers, raising the full cost of obeying to $60.

> [!check]- Answer & Why
>
| Proposal | Cost of obeying | Expected cost of dumping | Choice |
| --- | --- | --- | --- |
| Today | $30 | $10 | Dump |
| A | $30 | $20 | Dump |
| B | $30 | $40 | **Depot** |
| C | $5 | $10 | **Depot** |
| D | $60 | $40 | Dump |
>
> **Refute:** A is stricter on paper and changes nothing for this owner. D demands more than B and *loses* the obedience that B won.
>
> **Repair:** "Stricter" can mean a bigger penalty, more checking or a more demanding duty. The first two raise the cost of breaking. The third raises the cost of obeying. C makes the rule no stricter at all and still works.

This table leaves out what inspectors and depots cost the city. A real agency would have to count that too.

#### Boundaries of the model

The model is a starting prediction, and it can miss:

- **Caution and boldness.** Some people would rather pay $11 for certain than face a $50 surprise averaging $10.
- **Beliefs.** People act on the chance they *think* they face, which may be wrong.
- **Other costs and rewards.** Conscience, habit and reputation can matter. "Self-interested" is a simplifying assumption, not a description of everyone.
- **Meaning.** In a well-known study (Gneezy and Rustichini, 2000), day-care centers in Israel added a small fine for late pickup, and lateness *rose*. One common explanation is that the fine made lateness feel like a service parents could buy.

---

### One More Step: Comparing at the Margin

So far Mara chose between two options. Many choices are about *how much*: how many checks, days or trips.

A **marginal comparison** asks whether one more step is worth it. *Marginal* just means "extra." Compare the extra benefit of that step with its extra cost.

#### Worked example: the wet floor

A shop owner chooses how often to inspect the floor for spills. Assume a court makes the shop pay $500 for every customer who falls, however careful the shop was. That makes the shop the risk bearer. Each daily inspection costs $12 in staff time.

| Inspections per day | Falls in 100 days | Expected payment per day | Inspection cost per day | Total cost per day |
| --- | --- | --- | --- | --- |
| 0 | 12 | $60 | $0 | $60 |
| 1 | 7 | $35 | $12 | $47 |
| 2 | 4 | $20 | $24 | **$44** |
| 3 | 2 | $10 | $36 | $46 |
| 4 | 1 | $5 | $48 | $53 |

Now walk up one step at a time:

1. **First inspection:** saves $25, costs $12. Do it.
2. **Second:** saves $15, costs $12. Do it.
3. **Third:** saves $10, costs $12. Stop, because this step loses $2.
4. **Fourth:** saves $5, costs $12. It loses even more.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 250" width="100%" role="img" aria-label="Extra saving from each added inspection compared with its extra cost of 12 dollars">  
 <title>Extra saving versus extra cost per inspection (svg_diagram)</title>  
 <text x="260" y="22" text-anchor="middle" font-size="14" fill="currentColor">Extra saving vs. extra cost, in dollars per day (svg_diagram)</text>  
 <rect x="70" y="75" width="60" height="125" fill="`#2e8b57`" />  
 <rect x="170" y="125" width="60" height="75" fill="`#2e8b57`" />  
 <rect x="270" y="150" width="60" height="50" fill="`#c0504d`" />  
 <rect x="370" y="175" width="60" height="25" fill="`#c0504d`" />  
 <line x1="50" y1="200" x2="450" y2="200" stroke="currentColor" stroke-width="1" />  
 <line x1="50" y1="140" x2="450" y2="140" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
 <text x="456" y="144" font-size="12" fill="currentColor">cost: 12</text>  
 <text x="100" y="218" text-anchor="middle" font-size="12" fill="currentColor">1st: saves 25</text>  
 <text x="200" y="218" text-anchor="middle" font-size="12" fill="currentColor">2nd: saves 15</text>  
 <text x="300" y="218" text-anchor="middle" font-size="12" fill="currentColor">3rd: saves 10</text>  
 <text x="400" y="218" text-anchor="middle" font-size="12" fill="currentColor">4th: saves 5</text>  
 <text x="150" y="240" text-anchor="middle" font-size="12" fill="currentColor">Above the line: worth it</text>  
 <text x="350" y="240" text-anchor="middle" font-size="12" fill="currentColor">Below the line: not worth it</text>  
</svg>

The owner chooses **two** inspections, which gives the lowest total cost.

#### Misconception 3: "Total benefit beats total cost, so take every step"

> [!question] Predict, then refute  
> Four inspections save $55 a day in payments and cost only $48. Why not do four?

> [!check]- Answer & Why  
> **Refute:** Four beats *doing nothing*, but that is the wrong rival. Two inspections save $40 for only $24. Going from two to four saves $15 more and costs $24 more, so it loses $9 a day.
>
> **Repair:** Big gains from early steps can hide losses from later ones. Test each added step on its own.

Stopping at the first losing step works here because each extra saving is smaller than the one before. If a later step could be worth much more than an earlier one, compare the totals for every option.

#### Faded example: the late builder

A contract says: "Builder pays $100 for each day late." The builder is on track to finish 4 days late. Hiring extra help can win back days, one after another, at these extra costs:

| Day won back | 1st | 2nd | 3rd | 4th |
| --- | --- | --- | --- | --- |
| Extra cost | $40 | $60 | $130 | $150 |

**Step 1 (done for you):** The first day avoids a $100 fee and costs $40. Win it back.

> [!question] Your turn  
> How many days should a money-minded builder win back, and what is the total of hiring costs plus late fees?

> [!check]- Answer & Why  
> Win back **2 days**. The second saves $100 for $60. The third would cost $130 to save $100.
>
> Total: $100 in hiring plus $200 in fees, or **$300**. Winning back all four costs $380, and winning back none costs $400. All four beats none, yet two is still best. The builder knowingly finishes late because the last two days cost more to save than to pay for.

---

### Contrasting Cases

One method covers four kinds of rule. Each case below is simplified for illustration.

#### The path across the yard

Ana owns a house and yard. Her neighbor Ben holds a permanent right to walk across one strip of it to reach the road (lawyers call this an *easement*). Ana wants to build a shed that would block the strip. The shed is worth $40 a month to her.

> [!question] Ana owns the land. Can we predict that she simply builds?

> [!check]- Answer & Why  
> Not from ownership alone. Ownership is not one indivisible right. Ana may hold the rights to live there, plant and sell, while Ben holds a right to cross the same strip. Her choice then depends on what happens if she blocks him:
>
| What Ben and the court do | Prediction, on money alone |
| --- | --- |
| Ben never brings a case | Ana builds |
| Ben sues, and the court only orders $25 a month | Ana builds, since $40 beats $25 |
| Ben sues, and the court orders the shed removed | Ana does not build, if she expects this |
>
> This ignores legal fees and relations between neighbors. Actual remedies vary by place and facts.

#### Side by side

| Case | What can tip the choice | A change that flips it |
| --- | --- | --- |
| Agency rule (cooking oil) | Depot cost against expected fine | Enough extra inspectors |
| Contract (builder) | Cost of each day against the fee | A higher daily fee |
| Court-ordered payments (wet floor) | Cost of each check against falls avoided | A larger payment per fall |
| Property (path) | Value of shed against the remedy | Removal instead of small payments |

**A contract wrinkle:** if "day" is not a defined term, 7 calendar days late might include only 5 working days. The fee is then $700 on one reading and $500 on the other. A builder's choice depends on which reading the builder expects a court to adopt.

#### Non-example

The city raises Mara's **yearly car registration** by $100. She is poorer, but she pays it whether she uses the garage or the street. It changes neither side of today's comparison, so it gives no incentive to choose differently this morning.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> From memory: what do you compare to predict whether a money-minded person follows a rule? Why might doubling a fine change nothing?

> [!check]- Answer & Why  
> Compare the full cost of obeying, including what is given up, with the chance of being caught times the fine. Doubling changes nothing if the doubled amount is still below the cost of obeying. It also changes nothing for someone who was already obeying.

> [!question] 2. Discrimination  
> Which changes flip Mara's choice?
>
> - **A:** Street A tickets rise to 25 mornings in 100.
> - **B:** Street A's fine rises to $200.
> - **C:** On Street B, her tutoring rate rises to $60 an hour.

> [!check]- Answer & Why  
> **A and C.**
>
> - A: $0.25 \times 50 = 12.50$, which exceeds $11, so she switches to the garage.
> - B: $0.04 \times 200 = 8$, still below $11, so no switch.
> - C: the walk now gives up $10, making the garage cost $18. That exceeds the $15 expected ticket cost, so she switches to the street. No rule changed, but her opportunity cost did.

> [!question] 3. Spot the error  
> A friend says: "In the wet-floor case, three inspections save $50 and cost $36, so the third one is clearly worth it." What is wrong?

> [!check]- Answer & Why  
> The friend judged the third step using the totals for all three. The third inspection alone saves only $10 (from $20 down to $10) and costs $12.

> [!question] 4. Novel transfer  
> A lease requires a landlord to fix a broken water heater within 3 days. A rushed repair costs $220, and a later one costs $120. Tenants bring a claim in 20 of 100 late cases, and each claim costs the landlord $300.
>
> Predict the landlord's choice. Then decide which reform flips it: raising the payment to $450, or a simple claim form that doubles claims to 40 in 100.

> [!check]- Answer & Why  
> Today the landlord delays. Rushing costs an extra $100, and the expected payment is $0.2 \times 300 = 60$.
>
> The higher payment gives $0.2 \times 450 = 90$, still below $100. The claim form gives $0.4 \times 300 = 120$, so the landlord now repairs on time. A rule that needs a claimant to act depends on how often claimants do.

> [!question] 5. Spiral link  
> A sign reads: "No Parking 7 to 9 a.m. weekdays, $50 fine, except cars with a disability permit." Mara's full garage cost is $11. Illegally parked cars are ticketed on 30 weekdays in 100. What does she do on a weekday morning (a) without a permit and (b) with one?

> [!check]- Answer & Why  
> (a) She uses the garage. Over 100 weekdays, fines total $1,500, an average of $15, which exceeds $11.
>
> (b) She parks on the street. The exception switches the duty off for her car, so there is no fine to weigh. Read the trigger and exceptions before calculating anything.

---

### Retention Anchors

**Primitives**

- **Incentive:** a cost or reward that differs between options and can tilt the choice.
- **Opportunity cost:** the value of the best thing you give up.
- **Marginal comparison:** extra benefit of one more step against its extra cost.

**Causal edges**

- Higher fine or higher chance of being caught → higher expected cost of breaking.
- Higher cost of obeying → breaking looks better.
- Behavior shifts only when a change flips the comparison.
- Keep adding steps while each pays for itself, assuming each pays less than the last.

**Refuted misconceptions**

- "Written rules are obeyed automatically." People weigh what obeying costs against what breaking is likely to cost.
- "Stricter always means more obedience." It may change nothing, or raise the cost of obeying and reduce it.
- "Total benefit beats total cost, so take every step." Judge each extra step.
- "Ownership is one indivisible right." Different people can hold different rights in the same land.
