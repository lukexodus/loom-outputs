## Did the Subsidy Buy Anything New?

A government offers money off electric vehicles (EVs). Every credit gets claimed and the minister calls it a triumph. But some of those buyers had already decided to buy an EV, and the government paid them anyway.

This unit gives you a three-move audit for that problem: **Strip, Price, Sort**.

### Advance Organizer

**Goal.** Given any subsidy, you will work out how much new activity it bought, what each new unit cost the government, and who received the money.

**Two refreshers:**

- **Compared to what?** The *counterfactual baseline* is your best estimate of what would have happened this year without the policy, which may differ from what happened last year.
- **Who captures a subsidy?** Buyers and sellers split the benefit according to how strongly each responds to price, whoever formally receives the money.

**Use this procedure when** a government pays part of a price, gives a rebate (money back) or a tax credit (a cut in your tax bill), or holds a price below cost.

> [!question] Entry Prediction  
> Without a credit, 8,000 EVs would be sold this year. With a $5,000 credit, 10,000 are sold, and every buyer claims it. How much does the government pay **for each EV that exists because of the credit**? Write down a number before opening.

> [!check]- Answer & Why  
> **$25,000**, five times the credit.
>
> The government pays 10,000 × $5,000 = $50 million. Only 10,000 − 8,000 = 2,000 EVs are new. So $50 million ÷ 2,000 = $25,000.
>
> The tempting answer, $5,000, assumes every claimed credit changed someone's decision. Here 8 in 10 changed nothing.

### Conceptual Why + Worked Example

#### Three new ideas

| Move | New idea | Plain meaning | Why you need it |
| --- | --- | --- | --- |
| **Strip** | **Additionality** | The activity that happens *only because of* the policy | Paying for what would happen anyway buys no change |
| **Price** | **Fiscal cost per additional unit** | All government money spent ÷ number of new units | The advertised subsidy per unit hides payments that changed nothing |
| **Sort** | **Targeting and leakage** | *Targeting* is aiming money at a stated goal or group. *Leakage* is money that lands outside that aim | A program can raise sales and still send most money to people it did not mean to help |

```mermaid
flowchart TD
    A["Money paid on subsidised units"] --> B{"STRIP: would this unit<br/>exist anyway?"}
    B -->|Yes| C["Paid, but behaviour unchanged"]
    B -->|No| D["Additional unit"]
    C -->|"still counts as cost"| E["PRICE: total cost ÷ additional units"]
    D --> E
    E --> F{"SORT: who ends up<br/>with the money?"}
    F --> G["Inside the stated target"]
    F --> H["Outside it: leakage"]
```

#### Worked Example A: an EV credit

*Illustrative numbers.* The credit is $6,000. An estimate says 70,000 EVs would sell without it. With it, 100,000 sell and all claim. The goal is **more EVs on the road**.

**Step 1. Strip.** Additional units = 100,000 − 70,000 = **30,000**. The additional share is 30,000 ÷ 100,000 = **30%**.  
*Why:* the baseline, not zero, is the starting line.

**Step 2. Price.** Total cost = 100,000 × $6,000 = **$600 million**. Cost per additional EV = $600 million ÷ 30,000 = **$20,000**.  
*Why:* the government cannot tell the two kinds of buyer apart, so it pays both.

*Check:* when every unit gets the same payment, you can use a shortcut:

$$
\text{cost per additional unit}=\frac{\text{subsidy per unit}}{\text{additional share}}=\frac{\$6{,}000}{0.30}=\$20{,}000
$$

**Step 3. Sort.** Line up all households by income and cut them into five equal-sized groups, called *fifths*.

| Income fifth | Credits claimed | Money received |
| --- | --- | --- |
| Poorest | 1,000 | $6 million |
| Second | 3,000 | $18 million |
| Middle | 6,000 | $36 million |
| Fourth | 15,000 | $90 million |
| Richest | 75,000 | $450 million |

*Why:* a total hides its direction. Here the richest fifth receives 75% of the money.

The table shows who **claims**, which may differ from who **benefits**. If dealers raise the price by $1,500 because of the credit, buyers keep only $4,500 of the $6,000. The government's cost is unchanged.

**Step 4. State the verdict.** "The credit added 30,000 EVs at $20,000 each. Against the goal of new EVs, 70% of the money changed no purchase. Most claims went to the richest fifth."

This is not yet a verdict of "bad". You still have to ask what one extra EV is worth (its external benefit) and whether another design could get it for less.

#### What real evidence looks like

A study of the US federal credit, using 2014 sales and a statistical model of car buyers, estimated that without the subsidies EV purchases would have dropped by around 29 percent, and that 70 percent of credits went to households that would have bought an EV regardless. `[Inference]` If credit sizes were similar across buyers, that is roughly 1 ÷ 0.29, or about 3.4 credits paid per new EV. [nber](https://www.nber.org/digest/jun19/assessing-federal-subsidies-purchases-electric-vehicles)[nber](https://www.nber.org/papers/w25771.ris)

The study also asked "compared to what car?" and found that EVs tended to displace gasoline vehicles that were already relatively fuel-efficient. So each new EV cut less pollution than a comparison with an average car would suggest. [nber](https://www.nber.org/system/files/working_papers/w25771/revisions/w25771.rev0.pdf)

On income, US tax returns from 2006 to 2021 show that the richest fifth received over 80% of EV tax credits. That credit is no longer available for vehicles acquired after September 30, 2025, but the audit method carries over to any rebate. [escholarship](https://escholarship.org/content/qt3j68t131/qt3j68t131.pdf)[irs](https://www.irs.gov/energycreditfaqs)

> **Misconception: "High uptake proves the subsidy worked."** Uptake (how many people claim) counts changed and unchanged decisions together. A subsidy for something people already buy in large numbers will have huge uptake even if it changes nothing.

#### Worked Example B: a universal fuel subsidy

A government holds fuel $0.20 per litre below cost for **everyone**. The stated goal is to **help the poorest two fifths**. Assume the whole discount reaches drivers and riders through the pump price.

<!-- tapestry-visual:start id=ch03.it05.v1 -->
![A motorcycle and a large SUV refuel under the same discount; the SUV's pile of savings is much taller than the motorcycle's.](Attachments/ch03_it05_v1.jpg)
*The discount is equal per litre, not per household.*
<!-- tapestry-visual:end id=ch03.it05.v1 -->

The picture shows the mechanism: a **same discount per litre** times a **big tank** gives a **large saving**. Now put numbers on one typical household from each fifth, per month.

| Fifth | Income | Litres | Subsidy received | As share of income |
| --- | --- | --- | --- | --- |
| Poorest | $200 | 10 | $2 | 1% |
| Second | $400 | 20 | $4 | 1% |
| Middle | $700 | 35 | $7 | 1% |
| Fourth | $1,100 | 55 | $11 | 1% |
| Richest | $1,600 | 80 | $16 | 1% |
| **Total** | $4,000 | 200 | **$40** | 1% |

**Sort against the goal.** The poorest two fifths get $2 + $4 = $6 of $40, or 15%. Leakage is **85%**. The government spends $40 ÷ $6 = **$6.67 for each $1 that reaches the target**.

*Why the myth persists:* $2 really does matter to a household living on $200. But the richest household gets **eight times** as much money. "The poor would miss it" and "most of it goes elsewhere" are both true.

**Now subtract the taxes (net fiscal incidence).** Suppose the $40 is raised by a tax taking 1% of every income. Each household pays exactly what it receives, so the **net gain is zero for all five**.

Compare handing out the same $40 as equal cash, $8 per household, funded by the same tax:

| Fifth | Poorest | Second | Middle | Fourth | Richest |
| --- | --- | --- | --- | --- | --- |
| Net gain, fuel subsidy | $0 | $0 | $0 | $0 | $0 |
| Net gain, equal cash | +$6 | +$4 | +$1 | −$3 | −$8 |

Cheap fuel also encourages extra driving, which adds deadweight loss and pollution.

Real data point the same way. In developing countries, the richest fifth gets on average six times as much fuel subsidy as the poorest fifth. The fuel type matters: in India, gasoline was the most regressive fuel to subsidize, while low-income households mostly used kerosene, whose subsidy was less tilted toward the rich. [now more ever reforming energy subsidies throughout world +2](https://voxeu.org/voxeu/columns/now-more-ever-reforming-energy-subsidies-throughout-world)

> **Misconception: "Universal fuel subsidies mainly help the poor."** They deliver money in proportion to fuel bought. Households that buy the most fuel collect the most.

### Faded Example: a heat-pump rebate

A heat pump is an electric unit that heats or cools a home. A government offers a $2,000 rebate. Without it, 16,000 units would be installed. With it, 20,000 are installed and all claim. The poorest two fifths make 3,000 of those claims.

> [!question] Fill in the missing steps  
> **Step 1 (done for you).** Goal A is more installations. Goal B is helping the poorest two fifths. Baseline = 16,000.
>
> **Step 2.** Additional units = ______ ; additional share = ______
>
> **Step 3.** Total cost = ______ ; cost per additional unit = ______
>
> **Step 4.** Money leaked under Goal A = ______ ; under Goal B = ______
>
> **Step 5.** A redesign pays only the poorest two fifths. They still make 3,000 claims, of which 1,500 would have happened anyway. Find the new cost per additional unit. What is given up?

> [!check]- Answer & Why  
> **Step 2.** 20,000 − 16,000 = **4,000**; 4,000 ÷ 20,000 = **20%**.
>
> **Step 3.** 20,000 × $2,000 = **$40 million**; $40 million ÷ 4,000 = **$10,000**. The shortcut agrees: $2,000 ÷ 0.20.
>
> **Step 4.** Goal A: 16,000 × $2,000 = **$32 million** (80%) changed nothing. Goal B: 17,000 × $2,000 = **$34 million** (85%) went outside the group. The two leakage figures differ because the targets differ, so always name the goal first.
>
> **Step 5.** Cost = 3,000 × $2,000 = $6 million. Additional = 3,000 − 1,500 = 1,500. Cost per additional unit = **$4,000**. But total new installations fall from 4,000 to 1,500. Targeting bought each unit more cheaply and bought fewer of them. Which matters more depends on the goal.

### Boundary Conditions & Failure Modes

| Where the procedure can break | What goes wrong | What to do |
| --- | --- | --- |
| **"Before vs. after" used as the baseline** | Sales that were already rising get credited to the subsidy | Compare with similar places or people without the policy, or with a forecast |
| **Purchases only moved in time** | A rush before a deadline looks additional, then sales slump | Count over a window that covers both the rush and the slump |
| **No additional units** | You cannot divide by zero | Report "money spent, nothing new bought" |
| **The goal is to transfer money** | A pension need not change behaviour to do its job | Judge it mainly on targeting |
| **Targeting misses eligible people** | Forms and proof rules shut out some of those intended | Count the missed people as well as the leakage |
| **Sharp income cut-offs** | Earning slightly more loses the whole benefit, raising the effective marginal rate | Phase the benefit out gradually |
| **Indirect price effects** | Fuel costs feed into bus fares and food prices | Count these before judging who loses from reform |
| **Expanding the program** | The next buyers may respond differently from earlier ones | Estimate additionality for the *extra* money |

Two of these deserve a closer look.

**Deadlines.** When the US EV credit was given an early end date, commentators reported a jump in sales. Some of that may be purchases pulled forward, so counting only the rush months would mislead. [tax.thomsonreuters.com](https://tax.thomsonreuters.com/news/ev-sales-expected-to-dip-after-credits-expire-sept-30-industry-expert)

**Reform.** Leakage does not mean that removing a fuel subsidy is painless for the poor. An IMF review found that relative to income, the burden of reform was on average spread evenly across income groups, with over half coming through other goods' prices. A sound proposal therefore says what replaces the subsidy for poorer households. [imf](https://www.imf.org/external/pubs/cat/longres.aspx?sk=24184.0)

Design also moves additionality. The EV study's simulations found that giving lower-income households a larger incentive would have been both more cost effective and less regressive. [nber](https://www.nber.org/papers/w25771.pdf)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: fertiliser  
> A government pays $10 per bag of fertiliser. Last year, with no subsidy, farmers bought 700,000 bags. Crop prices have since risen, and analysts estimate farmers would buy 800,000 this year without help. With the subsidy they buy 1,000,000, all subsidised. Small farms buy 250,000 of these. The goal is **more fertiliser use on small farms**.
>
> Run Strip, Price, Sort. State your verdict in two sentences.

> [!check]- Answer & Why  
> **Strip.** The baseline is **800,000**, this year without the policy. Using last year's 700,000 would credit the subsidy with the effect of higher crop prices. Additional = 200,000 bags, or 20%.
>
> **Price.** Cost = 1,000,000 × $10 = $10 million. Cost per additional bag = **$50**.
>
> **Sort.** Large farms receive 750,000 × $10 = $7.5 million, so 75% leaks past the small-farm target.
>
> **Verdict.** "The government pays $50 for each extra bag, and three quarters of the money goes to large farms. It should test a design aimed at small farms."
>
> **Still unknown:** how many of the 200,000 *extra* bags are used on small farms. A 25% share of purchases does not tell you a 25% share of the *additional* purchases.

> [!question] Transfer: a home-buyer grant  
> Headline: "Runaway success! All 10,000 first-home grants of $20,000 claimed in three weeks." The goal is to turn renters into owners. Analysts estimate that 9,000 of these households would have bought anyway, and that the grant pushed up prices of starter homes by $15,000.
>
> What did the government pay per new owner, and who gained?

> [!check]- Answer & Why  
> **Ignore the three weeks.** Fast uptake shows that people like receiving money.
>
> **Strip.** Additional owners = 10,000 − 9,000 = **1,000**.
>
> **Price.** $200 million ÷ 1,000 = **$200,000 per new owner**.
>
> **Sort.** Against the goal, 90% of the money changed no decision. The higher price means home sellers capture about $15,000 of each $20,000, or **$150 million**, and grant buyers keep $50 million. Buyers of starter homes *without* a grant also pay more.
>
> **What could change the call:** evidence of a lower baseline, or of a much smaller price rise (for example, where builders can quickly add homes). Some of the 1,000 may also have only bought earlier, which would make the true cost per new owner even higher.

### Retention Anchors

**Decision triggers**

- "Sold out" or "record uptake" → ask **how many would have acted anyway**.
- "Helps ordinary families" → ask for **money by income fifth**, then subtract the taxes that pay for it.
- Any per-unit discount → ask **who buys the most units**.

**Invariants**

- Additional units = units with the policy − units in the baseline.
- Cost per additional unit = all money spent ÷ additional units.
- Leakage has meaning only after you name the target.

**Error traps**

- Dividing the cost by *all* subsidised units.
- Using last year as the baseline without checking what else changed.
- Treating the person who claims as the person who benefits.
- Confusing "a noticeable share of a poor household's income" with "most of the money goes to the poor".

**The one-line audit:** *Strip out what would have happened anyway, price each extra unit, then follow the money to see who got it.*
