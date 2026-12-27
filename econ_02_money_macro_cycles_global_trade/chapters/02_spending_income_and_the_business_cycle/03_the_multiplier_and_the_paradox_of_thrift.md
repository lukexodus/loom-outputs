## The Multiplier and the Paradox of Thrift

### Advance Organizer

**Where this sits:** Unit 15, inside *Spending, Income, and the Business Cycle*.

**Refresher:** Every peso one person spends is a peso of income for someone else, so total income and total spending on newly produced goods and services are two views of the same flow.

**Problem solved:** In 2008–09, lending stalled and spending fell. US household net worth, meaning what households own minus what they owe, dropped by nearly $14 trillion from its 2007 peak. Families responded by holding back, and the share of after-tax income they saved roughly doubled. This unit explains why one cut in spending can lower total income by *more* than the original cut, and why a careful choice by each family can hurt families as a group. [brookings](https://www.brookings.edu/articles/economic-fears-lead-to-a-surge-in-household-saving/)[econ2.jhu.edu](https://www.econ2.jhu.edu/people/ccarroll/papers/cssUSSaving)

> [!question] Entry Prediction  
> A town has no government and no outside trade. Households spend 80 centavos of each extra peso of income. All households then decide to spend ₱200 less per month at every income level, so as to save more. Businesses keep buying the same amount of new equipment.
>
> After the town adjusts, has total monthly saving (A) risen by ₱200, (B) risen by less than ₱200, (C) stayed the same, or (D) fallen? Commit to one, and say why.

> [!check]- Answer & Why  
> **(C), it stays the same.** Each household's spending cut is another household's income cut. Income keeps falling until households, now poorer, are saving only as much in total as before. Here monthly income falls by ₱1,000. The worked example below shows each step.

### Concrete-to-Abstract Model

#### A grounded case: one oven

A bakery borrows ₱1,000 and orders a new oven from a local builder. The loan creates a new deposit, and the builder is paid with it.

The builder now has ₱1,000 of new income. She spends 80% of it at the grocer and saves the rest. The grocer spends 80% of what he receives at the tailor, and so on.

| Round | Who earns | New income | Spent onward | Saved |
| --- | --- | --- | --- | --- |
| 1 | Oven builder | ₱1,000 | ₱800 | ₱200 |
| 2 | Grocer | ₱800 | ₱640 | ₱160 |
| 3 | Tailor | ₱640 | ₱512 | ₱128 |
| 4 | Barber | ₱512 | ₱409.60 | ₱102.40 |
| … | … | shrinking | shrinking | shrinking |
| **All rounds** |  | **₱5,000** | **₱4,000** | **₱1,000** |

The **marginal propensity to consume (MPC)** is the share of one *extra* peso of income that gets spent on consumption. "Marginal" means "extra", and "propensity" means "tendency". Here the MPC is 0.8.

```mermaid
flowchart LR
    A["New spending: ₱1,000 oven"] --> B["Income ₱1,000"]
    B -->|"spend 0.8"| C["Income ₱800"]
    B -->|"save 0.2"| S["Drops out of the chain"]
    C -->|"spend 0.8"| D["Income ₱640"]
    C -->|"save 0.2"| S
    D -->|"spend 0.8"| E["Smaller rounds continue"]
    D -->|"save 0.2"| S
    E -->|"save 0.2 each time"| S
```

The same money can pass from hand to hand. The rounds add up **income**, which is a flow, and do not mean that ₱5,000 of new money was created.

#### From rounds to one equation

Let $\Delta$ mean "change in", $\Delta Y$ the total change in income, $\Delta A$ the first change in spending, and $c$ the MPC.

Total new income is the first spending plus everything re-spent out of new income:

$$
\Delta Y = \Delta A + c\,\Delta Y
$$

Gather the $\Delta Y$ terms:

$$
(1-c)\,\Delta Y = \Delta A
$$

$$
\Delta Y = \frac{1}{1-c}\,\Delta A
$$

The **spending multiplier** is the total change in income divided by the first change in spending. In this simple town it equals $1/(1-c)$, so $1/(1-0.8) = 5$.

**The invariant:** the rounds stop growing when the amounts that have dropped out add up to the first injection. Here, $0.2 \times 5{,}000 = 1{,}000$.

This simple version assumes that idle workers and equipment can produce more, prices stay put, interest rates do not respond, and $c$ is at least 0 but less than 1. The chain also works in reverse: cancel a ₱1,000 order and income can fall by up to ₱5,000.

#### When everyone saves at once

Picture a stadium. One spectator stands and sees better. If everyone stands, nobody gains a view, and everyone is less comfortable.

<!-- tapestry-visual:start id=ch02.it03.v1 -->
![Left, one standing spectator sees over a seated crowd. Right, the whole crowd stands and strains, and no one sees better than before.](Attachments/ch02_it03_v1.jpg)
*What works for one person can fail when everyone does it at once.*
<!-- tapestry-visual:end id=ch02.it03.v1 -->

**How it maps:** standing is like cutting spending to save. One household doing it gets ahead. When every household does it, each one's effort undercuts the others.

**Where the analogy breaks:** the game on the field stays the same however people stand. An economy's total income can actually *shrink* when spending is cut. Also, extra saving is not always self-defeating, as the boundary conditions below show.

The **paradox of thrift** is this: if everyone tries to save more at once, total income falls, and total saving may fail to rise.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the Entry Prediction town

Monthly consumption is $C = 2{,}000 + 0.8Y$. The ₱2,000 is baseline spending that happens whatever income is. Businesses buy ₱1,000 of new equipment, called investment, $I$.

**Step 1. Find income before the change.** Why: with no government or trade, all spending is consumption plus investment, and spending equals income.

$$
Y = 2{,}000 + 0.8Y + 1{,}000 \;\Rightarrow\; 0.2Y = 3{,}000 \;\Rightarrow\; Y = 15{,}000
$$

**Step 2. Find saving.** Why: saving is income not consumed. Consumption is $2{,}000 + 0.8(15{,}000) = 14{,}000$, so saving is $1{,}000$.

**Step 3. Apply the thrift decision.** Why: baseline spending falls to ₱1,800, while the MPC stays 0.8.

$$
Y = 1{,}800 + 0.8Y + 1{,}000 \;\Rightarrow\; Y = 14{,}000
$$

**Step 4. Recheck saving.** Consumption is $1{,}800 + 0.8(14{,}000) = 13{,}000$, so saving is still $1{,}000$.

|  | Before | After |
| --- | --- | --- |
| Income | ₱15,000 | ₱14,000 |
| Consumption | ₱14,000 | ₱13,000 |
| Saving | ₱1,000 | ₱1,000 |
| Saving as share of income | 6.7% | 7.1% |

The ₱200 cut was multiplied by 5 into a ₱1,000 fall in income. The saving *share* rose, but the saving *amount* did not.

#### Your turn (faded)

> [!question] Complete steps 3 and 4  
> $C = 500 + 0.75Y$ and $I = 400$. Before the change, $Y = 3{,}600$ and saving is $400$. Baseline spending then falls from ₱500 to ₱400.
>
> 1. Find the new income.
> 2. Find the new saving.
> 3. What happens to saving if businesses, seeing weaker sales, also cut investment to ₱350?

> [!check]- Answer & Why
>
> 1. $Y = 400 + 0.75Y + 400$, so $0.25Y = 800$ and $Y = 3{,}200$. The ₱100 cut is multiplied by 4.
> 2. $C = 400 + 0.75(3{,}200) = 2{,}800$, so saving is still $400$. Investment did not change, and in this town saving must equal it.
> 3. $Y = (400 + 350)/0.25 = 3{,}000$ and saving is $350$. **Trying to save more has lowered total saving**, because weaker sales reduced investment.

#### Misconception 1: "Prudent for one household means prudent for the whole economy"

If one family among thousands saves ₱100 more, its own income barely changes, so its saving rises. The lost sales are spread across other people. When all families do it, the lost sales *are* their incomes.

You might object: "Saved money goes to the bank, and the bank lends it out." Not spending leaves a deposit in your account instead of moving it to a seller's account. It creates no new funds. Banks create deposits when they lend, and lending depends on creditworthy borrowers and on bank capital. Using savings to repay a loan also destroys money. After 2007, the rise in US saving largely showed up as households reducing debt. [nber](https://www.nber.org/chapters/c12525)

The 2008–09 episode illustrates the pressure but is **not a clean test** of the paradox. Wealth, lending, and investment were all falling together, and other parts of the economy shifted too. In dollar terms, US personal saving actually rose.

The household comparison also misleads for governments. A government's purchases are other people's income, so cutting them can shrink the incomes its tax collections come from. This does **not** mean governments can borrow without limit. Rollover trouble and default remain possible.

#### Misconception 2: "The multiplier is a fixed constant"

What matters is the share of each extra peso of income that is **re-spent on goods and services produced at home**. Call it $d$. The multiplier is then $1/(1-d)$. Taxes, saving, and purchases of imports all make $d$ smaller.

| Re-spent at home, $d$ | Multiplier |
| --- | --- |
| 0.8 | 5 |
| 0.5 | 2 |
| 0.2 | 1.25 |

A smaller multiplier from imports does not make imports a loss. The buyer receives goods. Likewise, a trade deficit (buying more from abroad than selling there) is not by itself a measure of economic loss.

**A real episode:** around 2010, several euro-area countries planned spending cuts and tax increases. Sharing one currency, a member could not set its own interest rate or let its own currency become cheaper to support sales. In 2012–13, IMF economists found that growth had disappointed forecasts more where the planned tightening was larger. Their reading was that forecasters had assumed multipliers that were far too small. The IMF's October 2012 estimate put them at about 0.9 to 1.7, against roughly 0.5 implied in forecasts. The same authors noted a weaker pattern in later years, possibly partly because multipliers had shrunk. [imf](https://www.imf.org/en/Publications/WP/Issues/2016/12/31/Growth-Forecast-Errors-and-Fiscal-Multipliers-40200)[nber](https://www.nber.org/papers/w18779.pdf)

These real-world values are far below 5. The town example is built to show the mechanism, not to estimate any country.

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> After a currency scare, a columnist writes: "Saving more is wise for a family, so the nation will be richer if every family saves 10% more, starting now." Explain the causal chain the columnist misses. Then name one condition under which total income need **not** fall.

> [!check]- Answer & Why  
> **Missed chain:** families spend less → sellers earn less → those sellers spend less → income falls by a multiple of the first cut. Total saving may not rise, and can fall if businesses also cut investment.
>
> **When income need not fall:** other spending rises by as much as consumption falls. For example, a central bank lowers its policy rate and businesses with good prospects borrow to invest more, or foreign buyers buy more of the country's goods. Then saving more can go along with more new equipment and higher future production. This offset is not automatic. It is weaker when lending is impaired or the policy rate is already near zero.

> [!question] B. Apply it to a new case  
> Two countries each get ₱10 billion of new investment spending. In country Hilaga, 0.6 of each extra peso of income is re-spent at home. In country Timog, which buys much more from abroad, the share is 0.2. Estimate each change in income and explain the gap.

> [!check]- Answer & Why  
> **Hilaga:** $10/(1-0.6) = 25$, so ₱25 billion.
>
> **Timog:** $10/(1-0.2) = 12.5$, so ₱12.5 billion.
>
> In Timog, more of each round leaves the home spending chain, so later rounds shrink faster. Some of that spending becomes income for foreign sellers. This does not show that Timog is worse off from trading. It shows only that new spending raises Timog's *home* income by less. Both figures assume spare capacity, steady prices, and no interest-rate response.

### Retention Anchors

**Core primitives**

- **MPC:** the share of an extra peso of income spent on consumption.
- **Multiplier:** total change in income ÷ first change in spending. It is $1/(1-d)$ in the simple model.
- **Paradox of thrift:** a general attempt to save more can lower income without raising total saving.

**Causal edges**

- Spending cut → someone's income falls → that person spends less → further rounds.
- Larger $d$ → slower fading of rounds → larger multiplier.
- Weaker sales → possible investment cut → total saving can fall.

**Boundary conditions**

- The full multiplier needs idle resources, steady prices, and no offsetting interest-rate response.
- The paradox bites hardest when other spending does not rise to replace lost consumption.
- Rounds take time, and real multipliers differ by country and period.
- What is true for one household need not be true for all households together.
