## Diagnose a Run Unaided

### Advance Organizer

Start with three failures, told in plain words.

| Wreck | What happened | What made it deadly |
| --- | --- | --- |
| **Silicon Valley Bank, 2023** | Rates rose, so its long-term bonds lost value. At the end of 2022, the unrecorded loss on bonds it planned to keep was about $15 billion, against about $16 billion of equity. | On 9 March 2023, depositors tried to withdraw $42 billion. It was closed the next day. |
| **The 2007–08 credit turn** | Easy lending reversed. Some mortgage investments with top ratings fell sharply in price. | Short-term lenders stopped renewing loans. |
| **UK pension hedges, 2022** | Government bond yields jumped, and hedges built with borrowed money demanded cash within days. | Funds sold bonds to raise cash, which pushed prices down further until the Bank of England stepped in. |

All three follow the skeleton from *One Skeleton, Three Wrecks*: a risk taken, borrowing that magnifies it, and a sudden need for cash.

**Goal.** Given an institution in the middle of a run, you will produce:

1. How long it can keep paying.
2. Whether its equity survives.
3. The cheapest offered rescue that actually works.

**Use this procedure when** someone can demand cash faster than the institution's assets naturally turn into cash. The demand may come from depositors, short-term lenders or a margin call (a demand for cash to cover a loss on a contract).

**Refresher.** From *Circuit Breakers and Their Limits*: emergency loans, redemption gates and deposit insurance can buy time or calm a rush, but they do not restore value already lost.

**Two new terms**

- **Liquidity survival horizon:** how long the institution can pay every cash demand on time, under a given stress, using only cash it can actually get by then.
- **Solvency-under-stress verdict:** a judgment on whether equity stays above zero at stressed prices, including the losses from any sales the run would force.

**Words you will need**

| Word | Plain meaning |
| --- | --- |
| Equity | Assets minus liabilities: the owners' cushion |
| Runnable funding | Money that can leave quickly |
| Fire-sale discount | The price cut you accept to sell in a hurry |
| Haircut | The share of collateral value a lender will *not* lend against |
| Capital injection | New money from owners or investors that is never owed back |

> [!question] Entry Prediction  
> A bank reports equity of 8 and holds 60 of bonds with modified duration 5 (their value falls about 5% for each 1 percentage point rise in yield). Yields have just risen 2 points.
>
> An adviser says: "First label it illiquid or insolvent. Reported equity is positive, so it is only illiquid. Study the cash and ignore the rest."
>
> Where will this go wrong?

> [!check]- Answer & Why  
> The bonds have lost about $5 \times 0.02 \times 60 = 6$, so equity is about 2, not 8.
>
> Raising cash also changes equity. At a 10% fire-sale discount, selling 20 of bonds loses another 2 and wipes out what is left.
>
> The label was chosen before the two problems were measured. During a run, **the way you get cash affects whether you are solvent**, so you must calculate both.

---

### Conceptual Why + Worked Example

#### Why the order matters

```mermaid
flowchart TD
    A["Shock hits and funders want cash"] --> B["1. Reprice assets and hedges: stressed equity"]
    B --> C["2. Time the cash: survival horizon"]
    C --> D["3. Price the sales the run requires: verdict"]
    D -->|"sale losses thin equity"| E["Funders grow more worried"]
    E -->|"faster withdrawals"| C
    D --> F["4. Test each rescue for cash AND equity"]
    F --> G["5. Choose the cheapest rescue that passes both"]
```

- **Reprice first**, because reported values may be stale.
- **Time the cash**, because a valuable asset is no help if it cannot become cash before the bill arrives.
- **Price the sales**, because meeting the run can destroy equity.
- **Test rescues on both counts**, because a fix for one problem can leave the other in place.

One rule keeps steps 2 and 3 apart: **the horizon times the sales, and the verdict prices them.** For the verdict, charge the loss on all the sales needed, even those that could not be completed in time.

#### Harbor Bank (amounts in $ millions)

| Assets | Amount | Liabilities and equity | Amount |
| --- | --- | --- | --- |
| Cash | 10 | Uninsured deposits (runnable) | 46 |
| Government bonds, modified duration 5, recorded at original cost | 60 | Insured deposits (stay put) | 46 |
| Floating-rate loans (cannot be sold in time) | 30 | Equity | 8 |
| **Total** | **100** | **Total** | **100** |

**Stress:** yields rise 200 basis points (2 percentage points). Uninsured depositors ask for 12, 14 and then 20 on three days. The bank can sell at most 10 of bonds (at stressed market value) per day, at a 10% fire-sale discount. Assume the loans keep their value and deposits are owed in full.

#### Step 1: Reprice

$$
\text{Bond loss} \approx 5 \times 0.02 \times 60 = 6
$$

The bonds are worth 54, and stressed equity is $8 - 6 = 2$.

*Why:* recording bonds at original cost changes what is reported, not what a buyer will pay. Leverage (assets ÷ equity) jumps from $100/8 = 12.5$ to $94/2 = 47$.

#### Step 2: Time the cash

Each day's maximum sale raises $10 \times 0.9 = 9$. Assume the bank sells the maximum from day 1 and saves what it does not need.

| Day | Cash at start | Raised by sales | Demand | Cash at end |
| --- | --- | --- | --- | --- |
| 1 | 10 | 9 | 12 | 7 |
| 2 | 7 | 9 | 14 | 2 |
| 3 | 2 | 9 | 20 | **short 9** |

**Survival horizon: 2 days.** It fails on day 3.

*Why day by day:* total sellable bonds could raise 48.6, more than the whole run of 46. The total hides the fact that the cash arrives too slowly.

#### Step 3: Give the verdict

The full run is 46 and cash is 10, so sales must raise 36.

$$
\text{Bonds sold} = \frac{36}{0.9} = 40, \qquad \text{sale loss} = 40 - 36 = 4
$$

$$
\text{Equity after the run} = 2 - 4 = -2
$$

| Before forced sales | After forced sales | Verdict |
| --- | --- | --- |
| Zero or below | Any | **Already insolvent** |
| Above zero | Zero or below | **Broken by the run** |
| Above zero | Above zero | **Survives** |

Harbor is **broken by the run**. As in *The Fire-Sale Threshold*, you can find the critical withdrawal level. Equity of 2 can pay for sales of $2/0.10 = 20$, which raise 18. Adding cash of 10 gives **28**. The run of 46 is well past it.

#### Steps 4 and 5: Test the rescues, then choose

A rescue must pass two tests:

- **Cash test:** every demand is paid on time.
- **Equity test:** equity stays above zero after the rescue's costs and any forced sales.

"Price" means the cost to current owners. Loan interest is paid by the bank, so it reduces equity. New investors in a panic buy in cheaply, and here that costs old owners 30% of the amount raised. It does not reduce the bank's total equity. Rescue cash is available from day 1.

| Offer | Cash test | Equity test | Price |
| --- | --- | --- | --- |
| Do nothing | Fails on day 3 | $-2$: fails | None, but the bank fails |
| **A:** emergency loan of 36 against bonds (10% haircut); interest 0.9 | Pass: $10 + 36 = 46$ | $2 - 0.9 = 1.1$: pass | **0.9** |
| **B:** new capital of 9 | Pass: $19 + 27 = 46$ by day 3 | Sell 30, lose 3: $2 + 9 - 3 = 8$: pass | $0.30 \times 9 = 2.7$ |

**Choose A.** The loan replaces the fire sale. The bond collateral supports up to $54 \times 0.9 = 48.6$, enough for the loan.

#### Same bank, one number changed

Now yields rise **300** basis points. The loss is 9, the bonds are worth 51, and stressed equity is $-1$. Daily sale proceeds are unchanged, so the horizon is **still 2 days**. The verdict is now **already insolvent**.

| Offer | Equity test | Price |
| --- | --- | --- |
| A: loan alone | $-1 - 0.9 = -1.9$: fails | 0.9 |
| B: capital of 9 | $-1 + 9 - 3 = 5$: pass | 2.7 |
| **D:** loan of 36 plus capital of 3 | $-1 - 0.9 + 3 = 1.1$: pass | $0.9 + 0.9 = 1.8$ |

D also passes the cash test ($10 + 36 + 3 = 49$), so **choose D**. The loan handles timing and the capital fills the hole. The same horizon can call for a different rescue.

---

### Faded Example

**Keel Vehicle** is a company that borrows short-term to hold one investment: a senior slice (tranche) of a pool of loans, **rated AAA**. Senior means other investors take the pool's losses first, up to a set level.

| Assets | Amount | Liabilities and equity | Amount |
| --- | --- | --- | --- |
| Cash | 5 | Short-term notes | 59 |
| AAA tranche | 100 | Long-term debt | 39 |
|  |  | Equity | 7 |

**Stress:**

- The credit spread (extra yield demanded for risk) widens by 150 basis points. Spread duration (price sensitivity to that extra yield) is 4.
- Noteholders refuse to renew: 20 falls due in week 1, 25 in week 2 and 14 in week 3.
- At most 20 of the tranche can be sold per week, at a 10% discount.

**Offers**

| Offer | Terms |
| --- | --- |
| A | Loan of 54 at a 20% haircut; total interest 1.5 |
| B | New capital of 9 (price is 30% of the amount) |
| C | Loan of 54 (interest 1.5) plus new capital of 2 |

> [!question] Fill in the blanks
>
> 1. Spread loss $= 4 \times \_\_\_ \times 100 = \_\_\_$, so stressed equity is ___.
> 2. Week 1 ends with cash of ___. The horizon is ___.
> 3. Sales must raise ___, so ___ of the tranche is sold. Equity after the run is ___. Verdict: ___.
> 4. Which offers pass both tests?
> 5. Which do you choose? The adviser says, "It is AAA, so the price risk is tiny." Reply in one sentence.

> [!check]- Answer & Why
>
> 1. $4 \times 0.015 \times 100 = 6$. The tranche is worth 94 and equity is **1**. A spread widening lowers price even if no loan has yet defaulted.
> 2. $5 + 18 - 20 = 3$. In week 2, only $3 + 18 = 21$ is available against 25. The horizon is **1 week**.
> 3. Sales must raise $59 - 5 = 54$, so 60 is sold at a loss of 6. Equity is $1 - 6 = -5$. The verdict is **broken by the run**.
> 4. **A fails equity:** it pays everyone, but $1 - 1.5 = -0.5$. **B passes:** it has enough cash each week, and $1 + 9 - 5 = 5$. **C passes:** cash is $5 + 2 + 54 = 61$, and equity is $1 + 2 - 1.5 = 1.5$. The loan is within the collateral limit of $94 \times 0.8 = 75.2$.
> 5. **Choose C**, with a price of $1.5 + 0.6 = 2.1$, against 2.7 for B. A rating is an opinion about credit loss, **not a cap on how far price can fall**. A senior tranche can look safe in ordinary times yet concentrate its risk in a common shock, when many loans go bad together and losses can break through the protection below it.

---

### Boundary Conditions & Failure Modes

The procedure gives each firm a fairly kind case: a fixed discount and a known run. **A fail is therefore a serious warning. A pass is provisional.**

| When this happens | What breaks | What to do |
| --- | --- | --- |
| Equity is close to zero after a large yield move | The duration shortcut may be too rough to settle the sign | Add the convexity correction. For Harbor at 300 points, with convexity 30, it adds 0.81, moving equity from $-1$ to $-0.19$. |
| Bonds can be repaid early by the borrower | Negative convexity can make losses worse than the shortcut suggests | Reprice with the changed cash flows, including extension risk |
| Your sales push prices down (price impact) | A fixed discount understates the loss spiral | Recalculate each round with a deeper discount |
| News of losses spreads | The run speeds up and the horizon shrinks | Rerun steps 2 and 3 with faster withdrawals |
| Assets are already pledged elsewhere | They cannot back a new loan | Count only unpledged collateral |
| A lender will lend only to solvent firms | A loan may be unavailable to an insolvent one | Arrange the capital first |
| A redemption gate is offered | It works only if the contract allows it; it changes timing, not value | Run both tests, and weigh the harm to investors who are locked in |

"Cheapest" also is not "safest." In Harbor's second case, D leaves equity of 1.1, while B leaves 5. A public rescuer may also weigh moral hazard (rescue encouraging future risk-taking) and contagion (trouble spreading to other firms).

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: Cedar Bank
>
| Assets | Amount | Liabilities and equity | Amount |
| --- | --- | --- | --- |
| Cash | 20 | Uninsured deposits | 29 |
| Corporate bonds (modified duration 6, spread duration 5) | 50 | Insured deposits | 64 |
| Floating-rate loans (unchanged in value, unsellable) | 30 | Equity | 7 |
>
> Yields on safe bonds rise 250 basis points and credit spreads widen 50. Uninsured withdrawals over four days are 8, 8, 8 and 5. At most 10 of bonds can be sold per day, at a 10% discount. Ignore convexity.
>
> Offers (capital price is 30% of the amount):
>
> - **A:** loan of 9 against bonds (10% haircut), interest 0.45.
> - **B:** new capital of 5.
> - **C:** loan of 9 (interest 0.45) plus new capital of 3.
>
> Give the survival horizon, the stressed equity, the verdict and your choice.

> [!check]- Answer & Why  
> **Reprice.** The rate loss is $6 \times 0.025 \times 50 = 7.5$. The spread loss is $5 \times 0.005 \times 50 = 1.25$. Bonds are worth 41.25 and equity is $7 - 8.75 = -1.75$.
>
> **Horizon.** Cash of 20 plus daily sales covers every demand, so the bank **outlasts the four-day run**.
>
> **Verdict.** It is **already insolvent**. Sales must raise 9, which means selling 10 and losing 1, leaving $-2.75$.
>
> **Offers.**
>
> - A fails equity: $-1.75 - 0.45 = -2.20$.
> - B passes: it sells about 4.44 and loses 0.44, leaving about 2.81. Price is 1.5.
> - C passes: cash is $20 + 9 + 3 = 32$, and equity is $-1.75 - 0.45 + 3 = 0.80$. Price is 1.35.
>
> **Choose C**, while noting that it leaves a much thinner cushion than B.
>
> **Why it matters:** a bank can pay everyone today and still be insolvent. A long horizon says nothing by itself about equity.

> [!question] Transfer: Mill Co., a metal producer  
> Mill Co. will sell 100,000 tonnes in six months. To lock in the price, it has sold futures on 100,000 tonnes. Futures settle gains and losses in cash as prices move.
>
> It has cash of 2.5, a plant worth 20, debt of 14.5 and equity of 8 ($ millions). The metal price rises $10 per tonne in each of months 1 to 5. The plant cannot be sold before month 6, and a forced sale would fetch half its value.
>
> The treasurer says, "We are fully hedged, so we have no risk."
>
> Offers:
>
> - **A:** credit line of 2.5 backed by the coming metal sale, total interest 0.1.
> - **B:** close the futures after paying month 2's call.
> - **C:** new capital of 3 (price 0.9).
>
> Diagnose it.

> [!check]- Answer & Why  
> **Reprice.** Each monthly call is $100{,}000 \times 10 = 1.0$ million. Over five months the futures lose 5, while the coming metal sale gains 5 in value. Stressed equity stays at **8**.
>
> **Horizon.** Cash of 2.5 covers months 1 and 2. Month 3 needs 1.0 with only 0.5 left. The horizon is **2 months**.
>
> **Verdict.** Raising the missing 2.5 would mean selling 5 of plant and losing 2.5. Equity would be $8 - 2.5 = 5.5$, so it **survives**. The plant cannot be sold in time, which is why the horizon remains short.
>
> **Offers.**
>
> - A passes both tests, with equity of 7.9 and a price of **0.1**.
> - B stops the calls but removes the protection. Equity is 8 at today's price, but falls to 6 if the price returns to where it started.
> - C passes both tests, at a price of 0.9.
>
> **Choose A.**
>
> **Why the treasurer is wrong:** the gain and loss offset in *value* but not in *timing*. The hedge reduced price risk and created a need for cash. Hedges can also carry basis risk (the two prices do not move together) and counterparty risk (the other side fails to pay).

---

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| Positive reported equity | What is it at stressed prices? |
| "Plenty of sellable assets" | How much cash arrives *by each due date*? |
| "It is only liquidity" | What does raising the cash do to equity? |
| "It is AAA" | What happens to price and losses in a common shock? |
| "It is hedged" | Who must pay cash, and when does the offsetting gain arrive? |
| A proposed rescue | Does it pass **both** tests, and at what price? |

**Invariants**

- Always report both the horizon and the verdict.
- The horizon **times** the sales. The verdict **prices** them.
- A loan supplies cash but does not add equity. New capital supplies both.
- Among the offers, choose the cheapest one that passes both tests.

**The main error trap:** labelling the firm "illiquid" or "insolvent" first, then studying only that problem. In a panic, forced sales can turn a cash shortage into insolvency, and worries about solvency can speed the cash shortage.

**Next:** *Direct Dominoes* follows the damage to those who are owed money by a failed firm.
