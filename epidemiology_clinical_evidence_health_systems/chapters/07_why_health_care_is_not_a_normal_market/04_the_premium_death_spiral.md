## The Premium Death Spiral

### Advance Organizer

In **One Huge Bill Among a Thousand People**, pooling turned one person's ruinous bill into an affordable share for everyone. The yearly price of cover (the **premium**) that just breaks even is:

$$
\text{premium}=\frac{\text{total expected bills of members}}{\text{number of members}}
$$

That calculation assumed you knew who the members were. This unit asks what happens when **people choose whether to be members**, and the choice depends on how sick they expect to be.

From **Incentives and Feedback Loops**: a reinforcing loop amplifies its own change, and a balancing loop pushes back against it.

> [!question] Entry Prediction  
> A health plan has 1,000 members and breaks even at a premium of $7,000. Over the next four years, medical prices do not change and nobody's health changes. Members may leave at the end of any year.
>
> Can the premium still double? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **Yes.** The premium is an average over whoever remains. If people with low bills leave, the average rises even though no bill changed. In the model below it goes from $7,000 to $14,000.

### Intuition to Formalism (Concreteness Fading)

#### A town with four kinds of people

A town plan offers one price to everyone. There are four groups of 250. Each person has a good idea which group they are in.

The **expected cost** is the average yearly medical bill for people like you. Actual bills still vary by luck, so each person will pay up to **$2,500 more** than their expected cost to be protected from a bad year.

| Group | People | Expected yearly cost each | Most they will pay |
| --- | --- | --- | --- |
| A (very healthy) | 250 | $1,000 | $3,500 |
| B (fairly healthy) | 250 | $5,000 | $7,500 |
| C (ongoing illness) | 250 | $8,000 | $10,500 |
| D (serious illness) | 250 | $14,000 | $16,500 |

The rule for each person is to **stay if the price is at or below your limit, and otherwise leave.** We ignore the insurer's running costs and profit.

#### Worked rounds

**Round 1.** Everyone is in.

$$
\frac{250\times(1{,}000+5{,}000+8{,}000+14{,}000)}{1{,}000}=7{,}000
$$

A's limit is $3,500, so A leaves. Paying $7,000 to protect against an average bill of $1,000 is a bad deal *for them*. B, C and D stay.

**Round 2.** The insurer must now cover 750 people who cost more on average.

$$
\frac{250\times(5{,}000+8{,}000+14{,}000)}{750}=9{,}000
$$

B was content at $7,000, but $9,000 is above B's limit of $7,500. B leaves **because A left**.

> [!question] Faded Rounds  
> Calculate the premium for Round 3 and decide who leaves. Then do Round 4. Does the process ever stop?

> [!check]- Answer & Why  
> **Round 3:** $250\times(8{,}000+14{,}000)\div 500=11{,}000$. C's limit is $10,500, so C leaves.
>
> **Round 4:** only D remains, so the premium is $14,000. D's limit is $16,500, so D stays.
>
> It **stops** when everyone still inside is willing to pay the price that their own group produces. A spiral does not have to reach zero members.

#### The same story as a picture

| Round | Members | Premium | Who leaves next |
| --- | --- | --- | --- |
| 1 | 1,000 | $7,000 | A |
| 2 | 750 | $9,000 | B |
| 3 | 500 | $11,000 | C |
| 4 | 250 | $14,000 | nobody |

The premium rose 100%, and coverage fell from 1,000 people to 250.

```mermaid
flowchart TD
    P["Premium = average expected cost of current members"]
    L["Lowest-cost members find it a bad deal and leave"]
    A["Average cost of those remaining rises"]
    P --> L
    L --> A
    A --> P
```

#### The abstract rule

Now the names.

- **Hidden risk information:** what you know or suspect about your own future bills that the price does not reflect. The insurer may be unable to see it, or a rule may forbid using it.
- **Adverse selection:** the people who sign up are tilted toward higher cost, because they used that knowledge when choosing.
- **Premium death spiral:** adverse selection repeating as a reinforcing loop. The price rises, the cheapest remaining members leave, and the price rises again. "Death" refers to the plan, not to people.

The rule to carry:

$$
\text{next premium}=\text{average expected cost of those who choose to stay at this premium}
$$

### First-Principles Mechanism & Misconceptions

#### Why it happens

A spiral needs all of these:

1. **People differ** in expected cost.
2. **The price does not follow those differences**, although people know roughly where they stand.
3. **People are free** to leave, stay out or switch.
4. **Enough of them find the price above their limit** as it rises.

Remove any one and the loop weakens or stops. If the insurer could charge each group its own expected cost, A would pay $1,000 and D $14,000. There would be no spiral, but the healthy would no longer help pay the sick's bills.

#### Misconception 1: "Health care is a normal market"

**Predict:** if some customers stop buying bread, does it cost the baker more to make the next loaf for you?

**Refute:** usually not because of *who* left. A loaf costs about the same to make for any buyer. The cost of insuring you pool depends heavily on **who buys**.

**Repair:** in ordinary shopping, a buyer walking away is a signal that pushes the seller to lower the price. Here, a low-cost buyer walking away pushes the price **up**.

#### Misconception 2: "Adverse selection and moral hazard are the same problem"

**Predict:** 1,000 people are offered cover and 400 buy it. Afterwards, buyers cost $10,000 a year and non-buyers $3,000. Did insurance cause the whole $7,000 gap?

**Refute:** check the year before anyone had cover. Buyers averaged $9,000 and non-buyers $3,000.

| Piece of the gap | Amount | What it is |
| --- | --- | --- |
| Already there before cover | $6,000 | **Adverse selection**: who signed up |
| Appeared after cover | $1,000 | Possibly **moral hazard**: how care use changed |

**Repair:** adverse selection is about **who gets in**. Moral hazard (from **The Free-Visit Case**) is about **what people do once in**. The $1,000 is only "possibly" moral hazard, because buyers' spending can change for other reasons and non-buyers are a different sort of people. Random allocation of cover would separate the two far more cleanly.

#### Misconception 3: "Joining whenever you like keeps premiums fair"

**Predict:** each year 100 of 1,000 people need a $20,000 operation that they can schedule. Anyone may join the month before and quit the month after, at one price. What is the break-even price?

**Refute:** if only those needing the operation join, the pool is 100 people with $2,000,000 in bills, so each pays **$20,000**. If all 1,000 had joined in advance, each would pay $2,000.

**Repair:** insurance has to be bought **before you know** you need it. Fixed yearly sign-up periods and waiting periods limit this timing move. They do not stop people who have long-term, predictable differences, like groups A to D.

### Rules That Can Break the Loop, and Who Pays

Three tools appear here:

- A **mandate** requires people to have cover, often by charging a penalty to those who do not.
- A **subsidy** uses public money to lower what a member pays.
- **Risk adjustment** moves money from plans with healthier-than-average members to plans with sicker ones.

#### Mandate (worked)

To keep A, the price of joining *compared with staying out* must be at most $3,500:

$$
7{,}000-\text{penalty}\le 3{,}500\quad\Rightarrow\quad \text{penalty}\ge 3{,}500
$$

With that penalty, all 1,000 stay and the premium remains $7,000. "Net" below means premium minus your own expected cost.

| Group | Pays | Expected bills | Net |
| --- | --- | --- | --- |
| A | $7,000 | $1,000 | pays $6,000 extra |
| B | $7,000 | $5,000 | pays $2,000 extra |
| C | $7,000 | $8,000 | gains $1,000 |
| D | $7,000 | $14,000 | gains $7,000 |

The extras and gains both total $2,000,000. A mandate does not remove the cost of D's illness. It makes A and B help carry it.

> [!question] Faded: a weak mandate  
> The penalty is only $2,000. Who leaves, where does the loop stop, and at what premium?

> [!check]- Answer & Why  
> **A leaves**, since $7{,}000-2{,}000=5{,}000$ is above $3,500. The premium becomes $9,000. **B stays**, since $9{,}000-2{,}000=7{,}000$ is within $7,500. C and D also stay.
>
> It stops at **750 members and $9,000**. A penalty can halt the spiral partway without keeping everyone in. Its size matters, not just its existence.

#### Subsidy (worked)

Give every member a fixed $3,500. Each pays $3,500, so A stays. The public cost is $1{,}000\times 3{,}500$, or **$3,500,000**. Part of the burden has moved from healthy members to whoever funds the government budget.

> [!question] Faded: fixed help versus a price cap  
> All expected bills rise by half: A $1,500, B $7,500, C $12,000, D $21,000. The full-pool premium is $10,500. Each limit is still expected cost plus $2,500.
>
> Compare (i) a fixed $3,500 subsidy with (ii) a cap where no member pays more than $3,500 and public money covers the rest.

> [!check]- Answer & Why  
> **(i) Fixed help:** A would pay $7,000, above its new limit of $4,000, so A leaves. The premium becomes $13,500. B pays $10,000, exactly its limit, and stays. The pool stops at 750.
>
> **(ii) Cap:** A still pays $3,500, within $4,000, so all 1,000 stay. Public cost is $1{,}000\times(10{,}500-3{,}500)=7{,}000{,}000$, **double** the earlier bill.
>
> A cap protects members from price rises, so their exits do not start. The rising cost lands on the public budget. Anyone who does *not* qualify for the cap still faces the full price.

#### Risk adjustment (worked)

Now everyone must pick one of two plans. A and B choose **Lean** (average cost $3,000). C and D choose **Broad**, which has more specialists (average cost $11,000). Assume the gap comes entirely from who joined.

Left alone, many in C would switch to the cheaper Lean plan, and Broad could spiral **even with a mandate**.

The market average is $7,000. So Lean pays $4,000 per member into a shared fund, and Broad receives $4,000 per member. Both can then charge $7,000.

> [!question] Faded: imperfect measurement  
> Health records capture only half of the difference, so the transfer is $2,000 per member. What does each plan charge, and what problem remains?

> [!check]- Answer & Why  
> Lean charges $3{,}000+2{,}000=5{,}000$. Broad charges $11{,}000-2{,}000=9{,}000$. A $4,000 gap remains that reflects **who joined**, so some switching pressure survives. Adjustment is only as good as the health measurement behind it.
>
> It also moves money **among people already insured**. By itself, it does not bring outsiders in.

### Contrasting Cases

#### Spiral or not?

| Case | Same members? | Premium | Verdict |
| --- | --- | --- | --- |
| Town plan, free exit | No, the cheapest leave | $7,000 to $14,000 | Spiral |
| Everyone automatically enrolled, bills rise 10% | Yes | $7,000 to $7,700 | **Not** a spiral |

A rising premium alone proves nothing. Ask **who left, and whether their leaving raised the price**.

#### Real episodes

These are all United States examples.

**One plan among several.** At Harvard, after the university began contributing the same amount to every plan, the most generous one disappeared within three years. [nber](https://www.nber.org/books-and-chapters/frontiers-health-policy-research-volume-1/adverse-selection-health-insurance)

**A whole market.** In 1990s Washington State, insurers had to accept applicants under restricted pricing rules. After years of adverse selection and rising premiums, all 19 individual-market insurers stopped selling such policies until the reforms were rolled back. [commonwealthfund](https://commonwealthfund.org/blog/2017/state-experiences-show-why-repealing-acas-premium-subsidies-and-individual-mandate-would)

**A predicted spiral that did not show up.** The national insurance mandate penalty was removed from 2019. An early analysis found the market for people buying their own cover stayed relatively stable and profitable. A widely held explanation is that subsidies which rise with premiums shielded many buyers. [Inference: this fits the cap example above, but one episode cannot prove it.] [advisory](https://www.advisory.com/Daily-Briefing/2020/01/08/individual-mandate)

**A partial case.** Extra federal premium help expired after 2025. Many healthier enrollees left in 2026, leaving a somewhat sicker and costlier group. One early analysis reported enrollment down 12.0% and relative health risk up 6.3% against the same period of 2025. Other law and regulation changes took effect too, so not all of the change can be credited to the lost help. This shows selection, not a proven collapse. [How much and why ACA Marketplace premiums are going up in 2027 - Peterson-KFF Health System Tracker +2](https://www.healthsystemtracker.org/spending/how-much-and-why-aca-marketplace-premiums-are-going-up-in-2027/)

#### Which tool is right?

Evidence can estimate who stays and what it costs. It cannot by itself say who *should* pay.

- Critics of the mandate, including Republican staff of a congressional committee, argued that its charge hit low-income Americans the hardest and did little to hold down costs. [jec.senate.gov](https://www.jec.senate.gov/posts_rep/good-riddance-individual-mandate-tax-7fd0f65d/)
- A health policy analysis frames the choice as one of burden: subsidies place more of it on government, while a mandate places more directly on individuals. [healthaffairs](https://www.healthaffairs.org/doi/pdf/10.1377/hlthaff.2019.01433)

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> In three sentences or fewer, explain how a premium can rise when no price and no person's health has changed.

> [!check]- Answer & Why  
> The premium is the average expected cost of members. People with low expected cost find that average a bad deal and leave. The average of those remaining is higher, which can push out the next group.
>
> A complete answer names **the average**, **who leaves** and **the repeat**.

> [!question] 2. Discrimination  
> Label each as adverse selection, moral hazard or neither.
>
> 1. People buy dental cover the month before crown work they already know they need.
> 2. After physiotherapy becomes free, the same members book twice as many sessions.
> 3. A drug price rises, raising the premium for an unchanged membership.
> 4. An employer enrolls all staff with no opt-out, and claims turn out high.

> [!check]- Answer & Why
>
> 1. **Adverse selection:** prior knowledge decided who joined.
> 2. **Moral hazard:** same people, different behavior after cover.
> 3. **Neither:** costs rose, but nothing about who joined or how members behave changed. It *could* trigger selection later if people may leave.
> 4. **Not adverse selection** as described, because nobody chose whether to join. High claims alone do not show moral hazard either.

> [!question] 3. Novel transfer: produce the whole simulation  
> A plan has 500 people with expected cost $2,000, 300 with $6,000 and 200 with $17,000. Each will pay up to expected cost plus $3,000.
>
> - (a) Run the rounds until they stop.
> - (b) Find the smallest penalty that keeps everyone in.
> - (c) Say who then pays for whom.

> [!check]- Answer & Why  
> **(a)** Limits are $5,000, $9,000 and $20,000.
>
> - Round 1: $(1{,}000{,}000+1{,}800{,}000+3{,}400{,}000)\div1{,}000=6{,}200$. The first group leaves.
> - Round 2: $5{,}200{,}000\div500=10{,}400$. The second group leaves.
> - Round 3: $17,000. The third group stays, so it stops at 200 members.
>
> **(b)** $6{,}200-5{,}000=1{,}200$.
>
> **(c)** The first group pays $4,200 above its expected cost and the second $200 above. The third receives $10,800 more than it pays. Check: $500\times4{,}200+300\times200=2{,}160{,}000=200\times10{,}800$.

> [!question] 4. Judge a proposal  
> "One price for all, join or quit any month, no penalty and no subsidy. This is the fairest system." What would you predict?

> [!check]- Answer & Why  
> Equal price is one idea of fairness, but the plan leaves the loop open. People can join when they expect bills and quit afterwards, so the price drifts toward the cost of those expecting care. The sick may then face a price they cannot afford.
>
> Repairs include sign-up windows, a large enough penalty or enough subsidy. Each limits freedom or charges someone else.

> [!question] 5. Spiral link: the free visit  
> Someone proposes a higher **deductible** (the amount you pay yourself before cover starts) to end a death spiral. Does it?

> [!check]- Answer & Why  
> **Not reliably.** A deductible mainly targets moral hazard by making care cost something at the point of use. A lower premium might keep some healthy people in, but it does not remove their freedom to leave. It also shifts more of each bill onto people who use care, and may discourage useful care as well as wasteful care.
>
> If offered as a second plan, it may draw the healthy into it and leave the sick in the other.

> [!question] 6. Spiral link: read the effect size  
> A study of lower-income adults linked the mandate's repeal to a rise of 0.5 percentage points, or 24%, in the yearly chance of becoming newly uninsured. Translate this to people per 1,000. Why report both numbers? [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC8886708/)

> [!check]- Answer & Why  
> The absolute change is about **5 more per 1,000**. Since 5 is 24% of roughly 21, this implies a rise from about 21 to 26 per 1,000. That baseline is derived from the two rounded figures.
>
> "24% more" sounds large, while "5 in 1,000" shows the scale for one person. Across millions of people, a small absolute change can still matter. This is an observed association, not a randomized result.

### Retention Anchors

**Primitives**

- Break-even premium is total expected bills divided by members.
- A person stays if their price, after help or penalty, is within their limit.
- The next premium is the average cost of those who stayed.

**Causal edges**

- Hidden or unpriced risk plus free choice leads to adverse selection.
- Low-cost exits raise the premium, which can cause more exits.
- Penalty or subsidy changes the decision to stay.
- Risk adjustment narrows price gaps between plans caused by who joined.
- Every tool moves cost to someone: healthy members, the public budget or the sick.

**Refuted**

- Adverse selection is who joins. Moral hazard is what changes after joining.
- Join-any-time at one price does not stay fair or cheap on its own.
- A rising premium is not automatically a spiral.
- A spiral can stop partway, and a predicted one may not occur.
