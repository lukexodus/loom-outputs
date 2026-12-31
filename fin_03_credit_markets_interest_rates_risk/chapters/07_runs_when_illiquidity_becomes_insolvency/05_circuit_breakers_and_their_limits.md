## Circuit Breakers and Their Limits

### Advance Organizer

**Where you are.** This is Chapter 7, *When Illiquidity Becomes Insolvency*. You can already explain how a run starts and grows. Now you choose what could stop it.

- **Why this run, why now (ch07.it03):** a run starts when news gives people a reason to doubt, and a reason to move before others do.
- **Runs without tellers (ch07.it04):** repo lenders can run by raising haircuts or refusing to renew loans, and money fund investors can run by cashing in their shares.

**The problem.** In March 2023, depositors tried to pull about $42 billion from Silicon Valley Bank in a single day. Rising interest rates had already cut the market value of its long-term bonds, and much of its money was uninsured. Which tool could have helped, and what could that tool *not* do?

A **circuit breaker** here means any step that interrupts a run. There are four:

| Tool | Plain meaning |
| --- | --- |
| **Deposit insurance** | An insurer promises to repay deposits up to a limit |
| **Emergency lending against collateral** | A central bank (the bank that lends to banks) lends cash and holds the borrower's assets as security |
| **Redemption gate** | A rule that temporarily limits or stops withdrawals. A *redemption* is cashing in your share of a fund |
| **New equity** | Investors pay in cash for an ownership share, with no promise of repayment |

> [!question] Entry Prediction  
> All amounts are in $ millions. Two banks each owe 92. If nobody forces a sale, Bank A's assets are worth 100 and Bank B's are worth 90. A central bank lends each one enough to pay every depositor who wants to leave. Which bank is now repaired?

> [!check]- Answer & Why  
> **Neither bank's equity changed.** A loan adds cash and adds an equal debt. Bank A keeps its equity of $100 - 92 = 8$, so the loan lets it survive without destroying that value. Bank B still has equity of $90 - 92 = -2$. The loan changed *who* it owes, not *how much more* it owes than it owns.

### Concrete-to-Abstract Model

#### One bank, one run

Bank A holds cash of 10 and loans worth 90 if kept to maturity. It owes depositors 92, so equity is 8.

Half the deposits are insured **sticky money**, which tends to stay. The other 46 is uninsured **flighty money**, which tends to leave at bad news (ch04.it04). If loans must be sold in a hurry, they fetch only 80% of their held value.

Suppose all 46 of flighty money leaves:

1. Cash pays 10, leaving 36 to raise.
2. Raising 36 means selling loans worth $36 / 0.8 = 45$, a loss of 9.
3. Assets left are $90 - 45 = 45$. Deposits left are $92 - 46 = 46$.
4. Equity is $45 - 46 = -1$.

A bank that was solvent before the run is insolvent after it.

#### Where the line sits (ch07.it02)

Each 1 raised by fire sale destroys $1/0.8 - 1 = 0.25$ of equity. Equity of 8 can therefore survive raising $8 / 0.25 = 32$ by sales. Adding the 10 of cash, the **fire-sale threshold** is 42 of withdrawals. The run of 46 crosses it.

So you cannot judge solvency apart from liquidity during a panic. Whether Bank A is solvent depends on how many people leave, and how many leave depends partly on whether they think it is solvent.

#### The diagnosis map

```mermaid
flowchart TD
    A["Run, or threat of a run"] --> B{"Would assets held without forced sales cover all debts?"}
    B -->|"Yes"| C["Cash timing problem"]
    B -->|"No"| D["True value shortfall"]
    B -->|"Cannot tell yet"| E["Uncertain: buy time and inspect"]
    C --> F["Insurance: removes the reason to rush"]
    C --> G["Emergency loan: supplies cash without fire sales"]
    C --> H["Gate: slows exits, but may trigger them"]
    D --> I["New equity fills the hole"]
    D --> J["Otherwise someone must take the loss"]
    E --> G
    E --> I
```

#### The invariant

$$
\text{equity} = \text{true value of assets} - \text{debts}
$$

To repair a shortfall, something must raise assets without raising debts by as much, or must cut debts.

- **New equity** raises assets and adds no debt.
- **An emergency loan** raises both equally.
- **A gate** changes only the timing of payments.
- **Insurance** changes who bears a loss if the bank fails. The insurer may pay the depositor, but the bank is still short.

A loan or gate can *prevent* a shortfall that fire sales would have created. Neither can *fill* one that already exists.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the same loan, two banks

The central bank applies a 10% haircut, so it lends 90 for every 100 of collateral. Ignore interest for now.

| Step | Bank A (loans worth 90) | Bank B (loans worth 80) | Why this step |
| --- | --- | --- | --- |
| Before the run: equity | $10+90-92=8$ | $10+80-92=-2$ | Diagnose before prescribing |
| Cash still needed | $46-10=36$ | $46-10=36$ | Cash is used first |
| Collateral to pledge | $36/0.9=40$ | $36/0.9=40$ | The haircut protects the lender |
| Debts after | $46+36=82$ | $46+36=82$ | The loan replaces departed deposits |
| Assets after | $90$ | $80$ | Nothing had to be sold |
| Equity after | $+8$ | $-2$ | The loan cannot move equity |

For Bank A, the loan is a real rescue, because it avoids the loss of 9.

For Bank B, look at who pays. If it closes after the loan, the central bank is repaid its 36 first, out of the collateral. That leaves $80 - 36 = 44$ for the 46 of depositors who stayed. The 46 who left were paid in full, and the whole shortfall of 2 now falls on those who remained.

**Refuted: "Emergency loans cure insolvency."** They cure a lack of cash. For an insolvent bank they can buy time, while letting early leavers escape the loss.

A classic guide, linked to the writer Walter Bagehot, is to lend freely to *solvent* firms, against good collateral, at a penalty (higher than normal) interest rate. The hard part is that in a panic, "solvent" is an estimate. If Bank A's loans were thought to be worth somewhere from 78 to 88, the range would straddle the 82 needed to cover its debts.

#### Faded practice

> [!question] Your turn  
> Bank C has cash of 15 and bonds worth 105 if held. It owes 111. Withdrawals of 45 arrive. A fire sale fetches 75%. The central bank's haircut is 20%.
>
> Step 1 (done for you): equity before the run is $15 + 105 - 111 = 9$.
>
> Step 2: With no help, what is equity after the run?
>
> Step 3: With an emergency loan, how much collateral is pledged, and what is equity?
>
> Step 4: Suppose the bonds are truly worth only 90. How much new equity is needed just to reach zero?

> [!check]- Answer & Why  
> **Step 2:** The bank raises $45 - 15 = 30$ by selling bonds worth $30/0.75 = 40$, a loss of 10. Equity is $9 - 10 = -1$. The run itself creates the insolvency.
>
> **Step 3:** It borrows 30 and pledges $30/0.8 = 37.5$. Equity stays at 9, because nothing is sold at a discount.
>
> **Step 4:** Equity is $15 + 90 - 111 = -6$, so it needs at least 6. Reaching zero leaves no cushion against the next loss, so a real rescue would need more.

#### Gates: a lock that can start a rush

Suppose a money fund says it *may* freeze withdrawals if its ready cash falls below 30% of the fund. Ready cash is now 32%.

You can leave today, or stay and earn 1 extra. If the gate shuts while you are still in, being locked out of your money costs you 4. With gate probability $p$, the expected value of staying is:

$$
(1-p)(1) - p(4) = 1 - 5p
$$

Staying is worse than leaving once $p > 0.2$. Each departure drains ready cash, which raises $p$, which gives the next investor more reason to go.

**Refuted: "A gate can only calm investors."** A gate that people can see coming rewards leaving before it shuts. In March 2020, studies found that outflows from some US money funds sped up as their ready assets neared the 30% level tied to gates. In 2023 the US regulator (the SEC) removed that gate provision.

A gate that has already shut does stop the cash leaving, and can prevent fire sales. It also traps people who need their money, and may make investors in similar funds leave early.

#### Protection changes behaviour: moral hazard

**Moral hazard** means that someone shielded from the downside of a risk has more reason to take it.

A bank's owners have equity of 2. A gamble wins 10 or loses 10, with equal chances. Owners cannot lose more than their 2, so an insurer covers the other 8 of any loss.

| Who | Expected value |
| --- | --- |
| Owners | $0.5(10) + 0.5(-2) = +4$ |
| Insurer | $0.5(0) + 0.5(-8) = -4$ |
| Both together | $0$ |

The gamble creates no value, yet the owners want it. Insured depositors have little reason to object, leave or demand higher interest.

Limits on coverage, penalty rates, haircuts, supervision and making owners lose first all reduce moral hazard. Some of those limits also leave more money able to run. That is the trade-off.

#### Two shortcuts that fail in a panic

- **"The collateral is rated AAA, so the tail risk is low."** A top rating does not fix the price or the haircut in a crisis. A AAA slice of a loan pool can suffer a cliff loss if many borrowers default together.
- **"The bank hedged, so it is safe."** A rate hedge can shrink losses from rising rates. It does not stop depositors leaving, and margin calls on the hedge can demand cash. Basis risk and counterparty risk also remain.

#### What real cases show

| Case | What happened | Limit it shows |
| --- | --- | --- |
| Northern Rock, UK, 2007 | Queues formed after emergency central bank support became public; a government guarantee followed | A loan can be read as a distress signal |
| Credit Suisse, 2023 | A central bank credit line of up to 50 billion Swiss francs was followed within days by a takeover by UBS | Cash alone may not restore confidence |

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words, why can an emergency loan save one bank from insolvency and yet do nothing for another?

> [!check]- Answer & Why  
> A loan adds equal amounts of cash and debt, so it never changes equity by itself. If assets held without forced sales exceed debts, the loan avoids fire sales that would have destroyed that surplus. If assets are already worth less than debts, there is no surplus to protect. The gap remains, and someone must still pay for it.

> [!question] 2. New case  
> Bank D has cash of 5, government bonds worth 30 and business loans worth 65. It owes 94. Withdrawals of 40 arrive. The central bank accepts **only government bonds**, with a 5% haircut. Loans sold in a hurry fetch 70%.
>
> (a) Does it survive the run solvent?  
> (b) What if the loans fetch only 40%?  
> (c) In case (b), name a tool that repairs the damage, and one that only delays it.

> [!check]- Answer & Why  
> Equity starts at $5 + 30 + 65 - 94 = 6$. Borrowing is capped at $30 \times 0.95 = 28.5$. With cash, that gives 33.5, so 6.5 must still be raised by selling loans.
>
> **(a)** Selling $6.5/0.7 \approx 9.29$ of loans loses about 2.79. Equity is about $+3.21$, so it survives solvent. The loan helped, but the limit on acceptable collateral still forced a sale.
>
> **(b)** Selling $6.5/0.4 = 16.25$ loses 9.75. Equity is $6 - 9.75 = -3.75$.
>
> **(c)** New equity of more than 3.75 would restore positive equity, and raising enough before the sale could avoid the fire sale altogether. A gate only delays payment. Once the loss from the sale has happened, a gate cannot reverse it. Imposed *before* the sale, it could have prevented the loss, at the cost of trapping depositors.

### Retention Anchors

**Core primitives**

- **Emergency lending against collateral:** cash now, an equal debt, limited by the collateral and its haircut.
- **Redemption gate:** changes the timing of exits, not the value of assets.
- **Moral hazard:** protection from losses invites more risk.

**Causal edges**

- Run → fire sale → loss of equity → insolvency → more reason to run.
- Credible insurance → less reason to rush → fewer forced sales.
- Expected gate → leave before it shuts → gate becomes more likely.
- Loan to an insolvent bank → early leavers paid in full → those who remain carry the gap.

**Boundary conditions**

- Ask first: *would the assets cover the debts without forced sales?* Then ask how sure you are.
- A loan at an unusually cheap rate, or lending more than collateral is worth, can hand value to the borrower. That is a subsidy, with the lender bearing cost or risk.
- New equity fills a gap only if enough investors are willing to supply it, which is hardest when the gap is largest or unknown.
- Insurance calms only those it covers, and only if they believe the promise.
