## What Does the Extra Health Cost?

### Advance Organizer

**Goal.** Given two health options, work out the price of the *extra* health the new one buys, then name what must be given up to pay for it.

**What you bring** (one-line refreshers):

- **Number needed to treat:** divide 1 by the absolute risk reduction to get how many people must be treated, over a stated time, for one to benefit.
- **Weighing a body of evidence:** before using an effect size, judge how far all the relevant studies together justify trusting it.

**When to use this procedure.** Use it when someone says a medicine, test, or program is "worth it", "pays for itself", or "should be covered". All example figures below are invented for practice.

> [!question] Entry Prediction  
> A town offers a heart-protection medicine to 1,000 adults for 5 years.
>
> - The medicine costs $200 per person per year.
> - The number needed to treat over 5 years is 50 to prevent one heart attack.
> - Treating one heart attack costs $10,000.
>
> The mayor says, "Prevention pays for itself." Does it? Commit to a number before opening the answer.

> [!check]- Answer & Why  
> **No.** It costs $800,000 more than it saves.
>
> - Medicine: $1{,}000 \times \$200 \times 5 = \$1{,}000{,}000$
> - Heart attacks prevented: $1{,}000 \div 50 = 20$
> - Treatment money saved: $20 \times \$10{,}000 = \$200{,}000$
> - Extra spending: $\$1{,}000{,}000 - \$200{,}000 = \$800{,}000$
>
> **Why the slogan misleads:** all 1,000 people pay for the medicine, but only 20 avoid a heart attack because of it. The program may still be worth buying. "Worth buying" and "saves money" are different claims.

This pattern is common outside our invented town. A 2009 US Congressional Budget Office letter, summarising a 2008 review, reported that slightly fewer than 20 percent of the preventive services examined save money, while the rest add to costs. About the same share of treatments for existing illness saved money. Some prevention does save money, so you have to check each case. [library.unt.edu](https://webarchive.library.unt.edu/web/20090812225428/http://cbo.gov/ftpdocs/104xx/doc10492/08-07-Prevention.pdf)

---

### Conceptual Why + Worked Example

#### First, a common unit of health

"20 heart attacks prevented" cannot be compared directly with "50 people walking without pain". We need one unit for both.

Picture 4 years lived in poor health, rated as half as good as full health. That counts the same as 2 years in full health.

A **quality-adjusted life year (QALY)** is one year of life in full health.

$$
\text{QALYs} = \text{years lived} \times \text{quality weight}
$$

The quality weight usually runs from 0 (dead) to 1 (full health). So a QALY counts both **longer** life and **better** life. The weights come from people's judgments about health states, so treat them as estimates, not measurements like blood pressure.

#### Then, compare two options

The price of extra health is the **incremental cost-effectiveness ratio**. "Incremental" means *the difference between the two options*.

$$
\text{Ratio} = \frac{\text{Cost}_{\text{new}} - \text{Cost}_{\text{old}}}{\text{QALYs}_{\text{new}} - \text{QALYs}_{\text{old}}}
$$

**Why subtract?** You already get the old option's health for the old option's money. The decision only buys the difference.

**Why divide?** It gives a price per unit: dollars for each extra healthy year. It works like comparing price per kilogram at a shop.

#### Worked example: the heart medicine

Per 1,000 people, 80 have a heart attack with usual care and 60 with the medicine.

| Per 1,000 people | Usual care | Medicine program | Difference |
| --- | --- | --- | --- |
| Medicine cost | $0 | $1,000,000 | +$1,000,000 |
| Heart attack treatment | $800,000 | $600,000 | −$200,000 |
| **Total cost** | **$800,000** | **$1,600,000** | **+$800,000** |
| **Total QALYs** | **8,000** | **8,025** | **+25** |

**Step 1: Extra cost** is $800,000. *Why:* count the savings as well as the price of the medicine.

**Step 2: Extra health** is 25 QALYs. *Why:* count benefits and harms together.

- Gain: 20 heart attacks prevented × 2 QALYs each = 40
- Harm: 100 people get muscle aches, losing 0.03 quality for 5 years: $100 \times 0.03 \times 5 = 15$
- Net: $40 - 15 = 25$

**Step 3: Divide.**

$$
\frac{\$800{,}000}{25} = \$32{,}000 \text{ per QALY}
$$

Averaged over everyone treated, each person costs $800 extra and gains 0.025 QALY, about 9 days in full health. This is an average: most gain nothing, and a few gain a lot.

#### Now name what is given up

Is $32,000 per QALY a good price? The ratio alone cannot say.

**Opportunity cost** is the benefit you lose from the best alternative you can no longer afford. With a fixed health budget, that loss is usually **health for other patients**.

Suppose the same $800,000 could instead fund home visits for people with lung disease, at $8,000 per QALY.

| Use of $800,000 | QALYs gained |
| --- | --- |
| Heart medicine | 25 |
| Lung home visits | $800{,}000 \div 8{,}000 = 100$ |

Funding the heart medicine **gains 25 and gives up 100**, leaving total health 75 QALYs lower. A program can improve its patients' health and still be the wrong purchase.

If the money instead came from a service costing $100,000 per QALY, only 8 QALYs would be lost. Funding the medicine would then gain 17 overall. The ratio stayed the same, but the decision changed.

```mermaid
flowchart TD
    A["Compare new option with next best option"] --> B{"Does new cost more?"}
    B -- "Yes" --> C{"Does it add health?"}
    B -- "No" --> D{"Does it add health?"}
    C -- "No" --> E["Reject: pay more, get no more"]
    C -- "Yes" --> F["Divide extra cost by extra health"]
    F --> G["Name what the money would otherwise buy"]
    G --> H["Check total budget impact"]
    D -- "Yes" --> I["Favourable: saves money and adds health"]
    D -- "No" --> J["Trade-off: is the saving worth any lost health?"]
```

#### Finally, can the payer afford it?

**Budget impact** is the total change in what a particular payer spends, for everyone who would get the option, over a stated period.

The region has 200,000 eligible adults:

$$
200{,}000 \times \$800 = \$160 \text{ million over 5 years}
$$

That averages $32 million a year. The medicine alone costs $40 million a year, and savings may arrive later, so early years can be harder than the average suggests.

The ratio asks, "Is each healthy year a good buy?" Budget impact asks, "How large is the whole bill?" A good price per unit can still produce a bill the payer cannot cover.

---

### Faded Example

A screening program is compared with no screening, per 10,000 people invited. This extends the screening ledger: now the benefits and harms get totals and a price.

| Item | Amount |
| --- | --- |
| Screening tests | 10,000 × $60 |
| Follow-up after false alarms | 400 people × $300 |
| Extra treatment for overdiagnosis (finding disease that would never have caused harm) | 10 people × $8,000 |
| Treatment money saved by earlier detection | $200,000 |
| Deaths prevented | 5, each gaining 8 QALYs |
| Quality lost from false alarms | 400 people × 0.01 QALY |
| Quality lost from overtreatment | 10 people × 0.6 QALY |

The money that would fund this could otherwise buy health at $12,000 per QALY.

> [!question] Fill the missing steps
>
> 1. Extra cost = ______
> 2. Extra QALYs = ______
> 3. Cost per QALY = ______
> 4. QALYs given up elsewhere = ______
> 5. Change in total health = ______

> [!check]- Answer & Why
>
> 1. $\$600{,}000 + \$120{,}000 + \$80{,}000 - \$200{,}000 = \$600{,}000$. Follow-ups and overtreatment are costs that screening *causes*.
> 2. $(5 \times 8) - (400 \times 0.01) - (10 \times 0.6) = 40 - 4 - 6 = 30$. Ignoring harms would overstate the gain by a third.
> 3. $\$600{,}000 \div 30 = \$20{,}000$ per QALY.
> 4. $\$600{,}000 \div \$12{,}000 = 50$ QALYs.
> 5. $30 - 50 = -20$ QALYs. The program prevents deaths, yet funding it this way loses health overall.
>
> Also check the input "5 deaths prevented". It should rest on trustworthy evidence of fewer deaths, not merely more diagnoses or longer survival after diagnosis.

---

### Boundary Conditions & Failure Modes

#### 1. The wrong comparison

With three options, compare each step with the next best one, not always with doing nothing.

| Option | Extra cost vs. usual care | Extra QALYs vs. usual care |
| --- | --- | --- |
| B | $100,000 | 10 |
| C | $600,000 | 15 |

C looks like $40,000 per QALY against usual care. But if B is available, moving from B to C costs $500,000 for 5 QALYs, which is **$100,000 per QALY**.

#### 2. A different starting risk

Apply the same 25% relative risk reduction to three groups, assuming side effects stay the same.

| Heart attacks per 1,000 without medicine | Number needed to treat | Extra cost | Net QALYs | Result |
| --- | --- | --- | --- | --- |
| 160 | 25 | $600,000 | 65 | about $9,200 per QALY |
| 80 | 50 | $800,000 | 25 | $32,000 per QALY |
| 20 | 200 | $950,000 | −5 | costs more, harms more than it helps |

A ratio belongs to a particular group, comparison, and time period. It is not a fixed property of a medicine.

#### 3. When the ratio misleads or breaks

- **Extra health near zero:** tiny changes in the estimate cause huge swings in the ratio. If the confidence interval includes no benefit, a single ratio hides that doubt.
- **Negative results:** do not rank negative ratios. State in words which option costs more and which gives more health.
- **Weak evidence:** precise division cannot repair a biased effect estimate or an unproven surrogate endpoint.
- **Short time horizon:** costs often come early and benefits late, so a short window can make prevention look worse than it is.
- **Indivisible alternatives:** the displaced program may not be able to absorb or release exactly that amount.

#### 4. There is no universal "good price"

One widely used rule compared the ratio with 1 to 3 times a country's income per person (GDP per capita). It has been criticised, and one analysis notes it was never intended to be used to determine such cut-offs. A 2016 study based the bar on what health budgets actually give up, and its estimates for several lower-income settings fell well below those multiples. These estimates depend on assumptions. Ask what *this* budget would otherwise buy. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC7851575)[nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC5193154)

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Per 100 patients over the same period:
>
|  | Old medicine | New medicine |
| --- | --- | --- |
| Medicine cost per patient | $2,000 | $7,000 |
| Hospital stays ($5,000 each) | 30 | 20 |
| Total QALYs | 400 | 409 |
>
> A payer has 2,000 such patients a year. Assume each year's new patients incur these costs in that year. The money would otherwise buy health at $15,000 per QALY.
>
> Find the cost per QALY, the health given up, and the yearly budget impact. Then give your decision.

> [!check]- Answer & Why
>
> - Old total: $\$200{,}000 + \$150{,}000 = \$350{,}000$
> - New total: $\$700{,}000 + \$100{,}000 = \$800{,}000$
> - Ratio: $\$450{,}000 \div 9 = \$50{,}000$ per QALY
> - Given up: $\$450{,}000 \div \$15{,}000 = 30$ QALYs
> - Net health: $9 - 30 = -21$ QALYs per 100 patients
> - Budget impact: $\$4{,}500 \times 2{,}000 = \$9$ million a year
>
> **Decision at this price: do not fund.** The new medicine is better for these patients, but the same money would produce more health elsewhere. A lower price could change the result.

> [!question] Transfer: the campaign promise  
> "Our diabetes screening will pay for itself. It cuts complications by 30%!"
>
> For every 10,000 adults each year, the program costs $500,000, avoids $150,000 in treatment, and gains a net 14 QALYs. The city would screen 100,000 adults. The money would come from clinic hours that buy health at $10,000 per QALY.
>
> What is wrong with the promise, and what should the city be told?

> [!check]- Answer & Why
>
> - **It does not pay for itself:** the extra cost is $\$500{,}000 - \$150{,}000 = \$350{,}000$ per 10,000 adults.
> - **30% is relative:** without the starting risk, you cannot tell how many complications are avoided.
> - **Price:** $\$350{,}000 \div 14 = \$25{,}000$ per QALY.
> - **Given up:** $\$350{,}000 \div \$10{,}000 = 35$ QALYs, so total health falls by 21 per 10,000 adults.
> - **Budget impact:** $10 \times \$350{,}000 = \$3.5$ million a year.
>
> The city should not fund it by cutting those clinic hours. If the money instead displaced something costing $60,000 per QALY, only about 6 QALYs would be lost, and screening would add about 8 overall. In both cases it still would not save money.

---

### Retention Anchors

| When you hear | Ask |
| --- | --- |
| "It saves money" | After *all* costs and savings, is total spending lower? |
| "It improves health" | How much extra health, after harms, compared with what? |
| "It's cost-effective" | Compared with which bar, and what gets displaced? |
| "It's only $800 per person" | How many people, over how long? |

**Invariants**

- Extra cost ÷ extra health, using the same two options, group, and time period.
- Cost-effective does not mean cost-saving.
- A good price per QALY does not mean an affordable total.
- Spending from a fixed budget always displaces something.

**Error traps**

- Assuming prevention always saves money.
- Dividing total cost by total health instead of dividing the *differences*.
- Counting benefits but leaving out harms and follow-up costs.
- Comparing with doing nothing when a better alternative exists.
