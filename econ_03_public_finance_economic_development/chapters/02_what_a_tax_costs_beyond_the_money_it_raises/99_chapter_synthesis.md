## Chapter 2 Synthesis: What a Tax Costs Beyond the Money It Raises

**The chapter in one line:** a tax moves money and also changes what people do, so judge it by what it raises, what it destroys, and who ends up paying.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    R["Tax rule: rate, base, thresholds"] --> M["Extra cost on the next unit"]
    T["Transfer rule: payment and phase-out"] --> M
    M --> W["Wedge between what one side pays and the other keeps"]
    E["How easily each side can walk away, and time to adjust"] --> B
    W --> B["Behaviour changes"]
    E --> I["Incidence: who really bears the tax"]
    R --> I
    B --> L["Some trades or work stop"]
    L --> D["Deadweight loss: nobody gets it"]
    B --> S["Base shrinks or moves"]
    S --> V["Revenue = rate x base"]
    R --> V
    V -. "can fund" .-> T
    I --> N["Net tax = tax borne - cash received"]
    T --> N
    N --> F["Net tax as a share of income: progressive or regressive?"]
    D --> J["Verdict: revenue, efficiency, fairness"]
    V --> J
    F --> J
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking | Use the second when asking | Failure mode if mixed up |
| --- | --- | --- | --- |
| **Transfer** vs **deadweight loss** | What money moved from one party to another? | What gains vanished because activity stopped? | Calling all revenue "waste", or missing the harm from a tax that collects little |
| **Marginal** vs **average** rate | What happens if I earn or buy one more? | How large is the total bill compared with the total? | Believing a higher bracket raises the tax on all income |
| **Bracket** vs **cliff** | Does the new rate apply only above a line? | Does crossing a line remove a whole sum at once? | Missing that earning more can leave someone with less |
| **Legal payer** vs **bearer** | Who sends the money to the government? | Whose price, pay or asset value changes? | "Shops pay it, so customers are safe" |
| **Mechanical** vs **behavioural** effect | What would the rate change raise on the old base? | How much does the change in the base add or remove? | Forecasting as if nobody adjusts |
| **Revenue-maximising** vs **best** rate | Which rate collects the most? | Which trade-off among revenue, harm and fairness do we accept? | Treating the top of the revenue curve as the goal |
| **Tax alone** vs **net tax** | Who bears this levy? | Who is better or worse off after cash comes back? | Calling a whole budget regressive because one tax is |
| **Regressive** vs **less regressive** | Does the share of income fall as income rises? | Has that fall merely become smaller than before? | Calling an improvement "progressive" |
| **Avoidance** vs **evasion** | Is the person lawfully changing what they do? | Is the person unlawfully hiding what they owe? | Treating every shrinking base as cheating |

### Interleaved Practice Set

Before calculating, decide which tool each question needs.

> [!question] 1. The river crossing  
> A city taxes boat crossings. Demand and supply are straight lines, there is one market, and there is no earlier tax.
>
| Tax per crossing | Crossings per day |
| --- | --- |
| $0 | 1,000 |
| $2 | 800 |
| $4 | 600 |
| $6 | 400 |
>
> The tax is now $4. A councillor says: "Raise it to $6. That is $2 more on 600 crossings, so $1,200 more a day."
>
> (a) Is the forecast right?  
> (b) What happens to deadweight loss?  
> (c) Compare this with the earlier rise from $2 to $4.

> [!check]- Answer & Why  
> **(a) No.** Revenue is $4 × 600 = $2,400 now and $6 × 400 = $2,400 after. The rise adds **nothing**.
>
> - Mechanical effect: $2 × 600 = +$1,200
> - Behavioural effect: $6 × (−200) = −$1,200
>
> **(b)** Loss goes from ½ × $4 × 400 = $800 to ½ × $6 × 600 = **$1,800**. That is $1,000 more destroyed for no extra money.
>
> **(c)** From $2 to $4, revenue rose from $1,600 to $2,400 (+$800) and loss rose from $200 to $800 (+$600). That rise bought some revenue at a cost. The next one buys none.
>
> **Watch out:** in this example revenue peaks at $5 ($2,500). That does not make $5 the best tax.

> [!question] 2. The extra shifts  
> Mara earns $20,000 and is offered shifts worth $2,000 more. Assume she bears the income tax herself.
>
> - Tax: nothing on the first $10,000, 10\% from $10,000 to $21,000, and 20\% above $21,000.
> - Benefit: $3,000, reduced by 30 cents for each dollar earned above $19,000.
>
> A friend says: "Don't take them. You'll hit the 20% bracket and end up poorer." Is the friend right? What rate does Mara actually face on the extra $2,000?

> [!check]- Answer & Why
>
|  | Earns $20,000 | Earns $22,000 |
| --- | --- | --- |
| Tax | $1,000 | $1,100 + $200 = $1,300 |
| Benefit | $2,700 | $2,100 |
| Take-home | $21,700 | $22,800 |
>
> **The friend is wrong that she ends up poorer:** she gains $1,100.
>
> **But the friend is right to look closely.** Her effective marginal rate is 1 − (1,100 ÷ 2,000) = **45%**, well above the 20% printed in the bracket table, because the benefit is being withdrawn at the same time.
>
> Her average tax rate is only about 5.9% ($1,300 ÷ $22,000), and after the benefit she is a net receiver of $800. If 45% is enough to make her refuse, the government collects nothing on those shifts and the gain from the work is lost.

> [!question] 3. The data levy  
> A levy on mobile data is paired with an equal $500 payment to every household. The figures below are the yearly tax each household **bears**. Assume there are equal numbers of the three types.
>
| Household | Income | Levy borne |
| --- | --- | --- |
| Low | $10,000 | $300 |
| Middle | $40,000 | $600 |
| High | $200,000 | $1,200 |
>
> (a) Is the levy progressive or regressive?  
> (b) Is the levy plus payment progressive or regressive?  
> (c) Does the payment cancel the deadweight loss?  
> (d) Does every low-income household gain?

> [!check]- Answer & Why
>
| Household | Levy ÷ income | Net tax | Net tax ÷ income |
| --- | --- | --- | --- |
| Low | 3% | −$200 | −2% |
| Middle | 1.5% | +$100 | +0.25% |
| High | 0.6% | +$700 | +0.35% |
>
> **(a) Regressive.** The share of income falls as income rises, even though the dollars rise.
>
> **(b) Progressive.** The net share now rises with income.
>
> **(c) No.** The payment is the same however much data a household uses, so the next gigabyte still carries the levy. Extra cash may shift demand a little, but the wedge remains.
>
> **(d) Not necessarily.** A low-income household that relies heavily on data and bears $700 would lose $200. A group figure can hide losers.
>
> The three households pay $2,100 and receive $1,500, leaving $600 per set of three for other uses.

> [!question] 4. The coffee-cart charge  
> A town puts a $3 charge per cup on street coffee carts, but not on cafés. It forecasts $30,000 a month from 10,000 cups. "The cart owners pay, so customers are unaffected."
>
> Afterwards, recorded sales are 2,000 cups. Some customers switched to cafés, and some carts sell cups without recording them.
>
> Assume first that all 8,000 missing cups are no longer sold by carts. Use straight lines, one market and no earlier tax. Then explain what changes once you allow for unrecorded sales.

> [!check]- Answer & Why  
> **On the first assumption:**
>
> - Revenue is $3 × 2,000 = **$6,000**, not $30,000.
> - Deadweight loss is ½ × $3 × 8,000 = **$12,000**, twice the revenue.
> - The triangle uses the 8,000 cups **lost**, not the 2,000 still sold.
>
> **With unrecorded sales:** those cups still happen, so they are not lost trades. The $12,000 figure then overstates the triangle from vanished sales, although hiding sales has its own costs and risks. Switching to cafés is lawful **avoidance**. Failing to record taxable cups is **evasion**.
>
> **On "customers are unaffected":** the owner sending the money does not settle who bears it. Check cart prices, owners' earnings and what switching customers gave up.
>
> **Design lesson:** an easy escape route shrinks a narrow base. A broader base might raise the same money at a lower rate, but you would have to check who bears that tax instead.

### Novel Transfer Challenge

> [!question] The tutoring app's "fairer fee"  
> A private tutoring app takes a flat 15% of each tutor's monthly bookings. It proposes:
>
> - 10% on the first $500 of bookings, and 25\% on bookings above $500
> - a $60 bonus to any tutor whose monthly bookings are **below $800**
>
> The company says: "Small tutors gain, and we will collect more."
>
> Suppose there are 100 tutors like Ana ($400 a month) and 100 like Ben ($1,500 a month).
>
> 1. Before anyone reacts, does the company collect more after paying bonuses?
> 2. Cara has $790 in bookings. Should she accept one more $20 lesson, looking only at this month's money?
> 3. Ben-type tutors each move $500 of lessons off the app. What happens to the company's net revenue? Are those lessons deadweight loss?
> 4. Give a verdict, and name what you would still need to know.

> [!check]- Answer & Why  
> **The key move:** this is not a government tax, but the fee still drives a wedge between what students pay and what tutors keep. The same tools apply.
>
> **1. No, even with bookings frozen.**
>
|  | Old fee | New fee minus bonus |
| --- | --- | --- |
| Ana | $60 | $40 − $60 = −$20 |
| Ben | $225 | $300 |
| 100 of each | $28,500 | $28,000 |
>
> Ana is $80 better off. Ben pays $75 more, and his average fee rises from 15% to 20%.
>
> **2. No.** At $790 she keeps $790 − $122.50 + $60 = $727.50. At $810 she keeps $810 − $127.50 = $682.50. Earning $20 more costs her $45, an effective marginal rate of **325%**. This is a cliff.
>
> **3. Net revenue falls to $15,500.** Each Ben now books $1,000 and pays $175. Compared with the old $28,500:
>
> - Mechanical effect: −$500
> - Behavioural effect: 100 × 25% × (−$500) = −$12,500
> - Total: **−$13,000**
>
> The moved lessons still happen, so their gains are **not** all lost. Any extra hassle or risk of arranging them off the app is a real cost. Lessons that are cancelled altogether are the deadweight loss.
>
> **4. A defensible verdict:** compared with the flat fee, this gains money for tutors with small bookings and sacrifices income from larger tutors, lessons near the $800 line and, on these numbers, company revenue. I would not support the cliff. Withdrawing the bonus gradually, at 30 cents per dollar from $600 to $800, would give a 55% effective rate in that range instead of a sudden loss. That change would also alter the cost of bonuses, so revenue must be recalculated.
>
> **Still needed:**
>
> - **Incidence:** do tutors raise lesson prices, so that students bear part of the fee?
> - **Behaviour:** how many lessons move or disappear, and how many tutors stay just below $800?
> - **Fairness:** do small bookings mean low income? A part-time tutor may have a large salary elsewhere.
>
> **I would change my call if** tutors could not easily leave or bunch below the line, and the cliff were removed.
