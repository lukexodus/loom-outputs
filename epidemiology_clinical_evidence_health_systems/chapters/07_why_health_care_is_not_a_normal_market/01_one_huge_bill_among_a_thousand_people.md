## One Huge Bill Among a Thousand People

### Advance Organizer

**Where you are:** Chapter 7 asks why health care is not a normal market. This first step looks at the shape of the bills.

**What you bring:**

- From *Luck Alone*: small groups wobble more than large ones, even when the underlying chance is the same.
- From *Two Ways to Compare*: you can compare amounts by subtracting or by dividing.

**Problem solved:** You will be able to work out what each person in a group must pay so the group can cover its medical bills, and judge how likely that money is to fall short.

> [!question] Entry Prediction  
> Each person has a 1-in-1,000 chance per year of a $500,000 hospital bill. A group of 1,000 people and a group of 10 million people each agree to share their bills equally. What does the larger group change?
>
> **A.** It lowers the average cost per person.  
> **B.** It keeps the average the same, but each year's actual cost lands closer to it.  
> **C.** It lowers each person's chance of getting seriously ill.
>
> Commit to one, with a reason.

> [!check]- Answer & Why  
> **B.** Adding people adds money to the pot, but it also adds people who can send bills to it, in the same proportion. The average stays at $500. What shrinks is the year-to-year swing around that average. Sharing bills does nothing to anyone's chance of illness.

---

### Concrete-to-Abstract Model

#### The case

A town has 1,000 people. This year, one of them will need surgery and a long hospital stay costing $500,000. Nobody knows who.

| Arrangement | 999 people pay | The unlucky person pays | Total paid |
| --- | --- | --- | --- |
| Everyone on their own | $0 | $500,000 | $500,000 |
| Everyone shares | $500 | $500 | $500,000 |

The total is identical. Only **who carries it** has changed.

Three terms name what happened:

- **Risk pooling:** many people put money into one pot, which pays the bills of whoever turns out to need it.
- **Premium:** the fixed amount each member pays into the pot.
- **Break-even premium:** the premium at which money in equals bills out, with nothing left over.

```mermaid
flowchart LR
    M["1,000 members<br/>each pays 500 dollars"] --> P["Shared pot<br/>500,000 dollars"]
    P --> S["Whoever gets the bill<br/>(unknown in advance)"]
```

#### Real bills are lopsided

Health costs are rarely "one huge bill and 999 zeros," but they are usually **skewed**: most people have small or moderate bills, and a few have very large ones that make up much of the total.

Here is a simple crowd of 1,000 people over one year.

| Group | People | Bill each | Group total |
| --- | --- | --- | --- |
| Small bills | 500 | $100 | $50,000 |
| Moderate bills | 450 | $1,000 | $450,000 |
| Huge bills | 50 | $10,000 | $500,000 |
| **All** | **1,000** |  | **$1,000,000** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" aria-label="(svg_diagram) Five percent of people account for fifty percent of the money">  
<title>(svg_diagram) Share of people versus share of money</title>  
<text x="10" y="20" font-size="14" fill="#888">(svg_diagram) Same three groups, two very different shares</text>  
<text x="10" y="70" font-size="13" fill="#888">People</text>  
<rect x="120" y="45" width="250" height="40" fill="`#3b6ea8`" />  
<rect x="370" y="45" width="225" height="40" fill="`#6b7280`" />  
<rect x="595" y="45" width="25" height="40" fill="`#b4531a`" />  
<text x="245" y="70" font-size="13" fill="#fff" text-anchor="middle">Small: 50%</text>  
<text x="482" y="70" font-size="13" fill="#fff" text-anchor="middle">Moderate: 45%</text>  
<text x="607" y="70" font-size="11" fill="#fff" text-anchor="middle">5%</text>  
<line x1="595" y1="85" x2="370" y2="140" stroke="`#b4531a`" stroke-width="1.5" stroke-dasharray="4 3" />  
<line x1="620" y1="85" x2="620" y2="140" stroke="`#b4531a`" stroke-width="1.5" stroke-dasharray="4 3" />  
<text x="10" y="165" font-size="13" fill="#888">Money</text>  
<rect x="120" y="140" width="25" height="40" fill="`#3b6ea8`" />  
<rect x="145" y="140" width="225" height="40" fill="`#6b7280`" />  
<rect x="370" y="140" width="250" height="40" fill="`#b4531a`" />  
<text x="132" y="165" font-size="11" fill="#fff" text-anchor="middle">5%</text>  
<text x="257" y="165" font-size="13" fill="#fff" text-anchor="middle">Moderate: 45%</text>  
<text x="495" y="165" font-size="13" fill="#fff" text-anchor="middle">Huge: 50%</text>  
<text x="370" y="212" font-size="13" fill="#888" text-anchor="middle">5% of the people account for 50% of the money</text>  
</svg>

The average bill is $1,000,000 ÷ 1,000 = **$1,000**. Yet half the crowd has a bill of only $100. The average is pulled up by the few.

This pattern shows up in real data. In the United States in 2022, among people living outside institutions such as nursing homes, the top 5 percent of spenders made up about half (49.7 percent) of health care expenses. [meps.ahrq.gov](https://meps.ahrq.gov/data_files/publications/st560/stat560.shtml)

#### The invariant

$$
\text{break-even premium} = \frac{\text{total bills}}{\text{number of members}}
$$

The same thing, built from chances:

$$
\text{premium} = (\text{share}_1 \times \text{bill}_1) + (\text{share}_2 \times \text{bill}_2) + \dots
$$

For the crowd above: $(0.50 \times 100) + (0.45 \times 1000) + (0.05 \times 10000) = 1000$.

#### Why a bigger pool is steadier

The premium comes from the long-run average. Any single year can differ from it. Go back to the 1-in-1,000 chance of a $500,000 bill, with a break-even premium of $500. Assume one person's illness does not affect another's.

| Members | Huge bills per year, on average | What usually happens | Actual cost per member |
| --- | --- | --- | --- |
| 10 | 0.01 | No bill in 99 years of 100; about 1 year in 100 has one | $0, or $50,000 |
| 1,000 | 1 | 0 to 3 bills (at least 19 years in 20) | $0 to $1,500 |
| 100,000 | 100 | About 80 to 120 bills (19 years in 20) | about $400 to $600 |
| 10,000,000 | 10,000 | About 9,800 to 10,200 bills (19 years in 20) | about $490 to $510 |

Notice that 1,000 members is still a shaky pool when the bill is this rare. What matters is not only how many members there are, but how many **big bills** you expect among them.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

A cooperative has 2,000 members. In a typical year:

| Members | Bill each |
| --- | --- |
| 1,500 | $200 |
| 400 | $2,000 |
| 96 | $10,000 |
| 4 | $200,000 |

**Find the break-even premium, and how much of the money goes to the top 100 members.**

1. **Total each group.** *Why: the pot has to pay dollars, so each bill size must be weighted by how many people have it.*  
   $1500 \times 200 = 300{,}000$; $400 \times 2000 = 800{,}000$; $96 \times 10{,}000 = 960{,}000$; $4 \times 200{,}000 = 800{,}000$.
2. **Add.** *Why: one pot pays everything.*  
   Total = $2,860,000.
3. **Divide by all 2,000 members.** *Why: everyone pays in, including those who end up with small bills.*  
   $2{,}860{,}000 \div 2000 = 1{,}430$. The premium is **$1,430**.
4. **Check the skew.** *Why: it shows how much of the premium exists because of a few people.*  
   The top 100 members (5%) account for $960{,}000 + 800{,}000 = 1{,}760{,}000$, which is about **62%** of all money. Just 4 people (0.2%) account for about **28%**.

A common mistake is to average the four bill sizes: (200 + 2,000 + 10,000 + 200,000) ÷ 4 = $53,050. That treats 4 people as if they were as numerous as 1,500.

#### Your turn

> [!question] Faded step  
> A pool has 5,000 members: 4,000 with $300 bills, 900 with $3,000, 90 with $20,000, and 10 with $150,000. The group totals are $1,200,000, $2,700,000, $1,800,000 and $1,500,000.
>
> 1. Find the break-even premium.
> 2. What share of the money goes to the top 100 members?
> 3. If 20 people had $150,000 bills instead of 10 (and only 3,990 had $300 bills), about what would the premium become?

> [!check]- Answer & Why
>
> 1. Total = $7,200,000. Divided by 5,000, the premium is **$1,440**.
> 2. $(1{,}800{,}000 + 1{,}500{,}000) \div 7{,}200{,}000$ is about **46%**, from only 2% of members.
> 3. Ten people move from $300 to $150,000. The total rises by $10 \times 149{,}700 = 1{,}497{,}000$, to $8,697,000. The premium becomes about **$1,739**.
>
> **Why it matters:** changing just 10 people out of 5,000 raised everyone's premium by about $300. In skewed spending, the rare large bills move the total.

#### Misconception repair: "Insurance is wasted money if you stay healthy"

It feels true in December: you paid $500, had no huge bill, and seem to have received nothing.

But you decided in January, when **nobody knew who would be hit**. For your $500, you swapped a 1-in-1,000 chance of owing $500,000 for a certain, small payment. You had that protection all year, whether or not you needed it.

Suppose the pool refunded everyone who stayed healthy:

| Rule | 999 healthy people pay | 1 sick person pays |
| --- | --- | --- |
| Keep premiums | $500 each | $500 |
| Refund the healthy | $0 | $500,000 |

The refunds destroy the pool. The "unused" premiums of healthy members **are** the money that pays the sick member's bill.

Two honest limits:

- At break-even, joining does not make you money on average. You are buying protection from a bill you could not carry.
- Real premiums also cover running costs, so on average members get back less than they pay. Whether that extra is worth it depends on its size and on how badly the large bill would hurt you.

This is also one way health differs from ordinary shopping. You can plan and save for a new phone. You cannot know in advance whether you will be the one with the $500,000 year.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In two or three sentences: why does a larger pool leave the break-even premium unchanged, yet make it safer to charge that premium?

> [!check]- Answer & Why  
> Extra members bring extra premiums and extra possible bills in the same proportion, so the average per person does not move. With more members, lucky and unlucky cases offset each other more completely, so each year's actual cost per member tends to stay closer to that average. This relies on bills arising mostly independently.

> [!question] Judge a new proposal  
> A fishers' association has 200 members. Each has $150 of routine care a year, and each has a 1-in-200 chance of needing a $60,000 operation. The treasurer says:
>
> 1. "Charge $450 and the pot is safe."
> 2. "Merging with similar groups to reach 10,000 members will cut our average cost."
>
> Assess both claims. Then name one event that could break the pool even after merging.

> [!check]- Answer & Why  
> **Premium:** $150 + (60{,}000 \div 200) = 450$. So $450 is the correct break-even figure.
>
> **Claim 1 is wrong.** Break-even means enough on average, not enough every year. The group expects 1 operation and collects $90,000. Two operations would cost $30{,}000 + 120{,}000 = 150{,}000$, leaving it $60,000 short. The chance of two or more is about 1 in 4. It needs spare money saved up, a larger pool, or both.
>
> **Claim 2 is wrong about the average, but merging still helps.** With the same risks, the average stays $450. At 10,000 members you expect 50 operations, usually about 36 to 64. The actual cost per member is then about $366 to $534 in 19 years out of 20.
>
> **What could still break it:** a shared event, such as a storm injuring many members at once or an outbreak spreading among them. Those bills arrive together instead of offsetting each other, so counting more members who face the same event gives much less protection.

---

### Retention Anchors

**Core primitives**

- **Skewed spending:** a few people account for a large share of the money.
- **Risk pooling:** many pay in so that the few who are hit can be paid for.
- **Break-even premium:** total expected bills ÷ members.

**Causal edges**

- More or bigger rare bills → higher premium.
- More members, with independent risks → same average, smaller swings.
- Smaller pool or rarer bill → a greater chance that one year looks nothing like the average.

**Boundary conditions**

- Break-even covers bills only, with no running costs and no spare money for bad years.
- The calculation is only as good as the assumed chances for the people actually in the pool.
- Shared shocks weaken the steadying effect of size.
- Pooling spreads a cost. By itself it does not shrink the cost or prevent the illness.

**Ten-second test for any financing proposal:** What is the average bill per member? How lopsided are the bills? How many large ones are expected per year? Could many arrive at once?

Source for the US spending figure: [AHRQ Medical Expenditure Panel Survey, Statistical Brief 560](https://meps.ahrq.gov/data_files/publications/st560/stat560.shtml). All other numbers are made-up teaching examples.
