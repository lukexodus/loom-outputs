## Chapter 1 Synthesis: Where Money Comes From

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    RATE["Policy interest rate rises"] -->|"dearer loans"| DEM["Creditworthy loan demand falls"]
    DEM -->|"slows"| LEND["Bank lending"]
    CAP["Bank capital"] -->|"limits"| LEND
    LEND --> DEP["New deposit: broad money rises"]
    REPAY["Principal repaid"] --> SHRINK["Loan and deposit shrink: broad money falls"]
    DEP --> PAY["Payment to another bank"]
    PAY -->|"deposit leaves"| RES["Reserves leave too"]
    RES -->|"if outflows exceed available cash"| SHORT["Liquidity shortage"]
    RATE -->|"old fixed-payment bonds lose value"| LOSS["Asset losses"]
    DEF["Borrowers default"] --> LOSS
    LOSS --> LOWCAP["Net worth falls"]
    LOWCAP --> CAP
    LOWCAP --> DOUBT["Depositors doubt the bank"]
    DOUBT --> RUN["Bank run"]
    RUN --> SHORT
    SHORT --> SALE["Rushed asset sales"]
    SALE --> LOSS
    LOLR["Lender of last resort"] -.->|"lends cash against collateral"| SHORT
    INS["Deposit insurance"] -.->|"reduces the reason to run"| RUN
```

**The chapter in one line:** lending creates money, payments test a bank's cash, and losses test its capital.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking... | Use the second when asking... | Failure mode |
| --- | --- | --- | --- |
| **Liquidity vs. solvency** | Can the bank pay *now*? | Are its assets worth at least its debts? | Thinking an emergency loan repairs losses |
| **Reserves vs. capital** | What can the bank use to settle payments? (an asset) | How large a loss can the owners absorb? (assets minus liabilities) | Calling capital a pile of cash |
| **Deposits vs. reserves** | What can households and firms spend? | What do banks use to pay each other? | Saying banks lend reserves to households |
| **Lending vs. paying** | Was a new deposit created? | Did an existing deposit change owner? | Counting each transfer as new money |
| **Repayment vs. default** | Was principal paid, cancelling loan and deposit? | Was the loan lost, reducing the bank's net worth? | Saying default destroys the deposit the borrower already spent |
| **Demand limit vs. capital limit** | Do people who can repay want to borrow? | Does the bank have enough cushion to lend more? | Assuming spare capital guarantees new loans |
| **Lender of last resort vs. deposit insurance** | Who supplies cash to the *bank*? | Who protects covered *depositors* if it fails? | Treating either one as erasing asset losses |

### Interleaved Practice Set

> [!question] 1. Room to lend, but enough to pay?  
> A bank has reserves of 20, loans of 180, deposits of 180 and capital of 20. Its capital must be at least 10% of loans.
>
> It lends Carmen 15, and she pays all of it to a supplier at another bank. Another customer then repays 5 of principal from a deposit at this bank.
>
> 1. What does the bank's balance sheet look like now?
> 2. What happened to broad money across the whole economy?
> 3. Could it now lend another 10 that will also be paid to another bank?

> [!check]- Answer & Why
>
> 1. Reserves are **5**, loans **190**, deposits **175** and capital **20**. Assets of 195 equal deposits plus capital of 195.
> 2. Broad money rose by **10**: the loan added 15 and the repayment removed 5. The payment only moved money between banks.
> 3. **Capital allows it, but it needs more reserves.** Loans would be 200, and 20 ÷ 200 is exactly 10%. The payment needs 10 in reserves and the bank has 5, so it must obtain at least 5 more, for example by borrowing or attracting deposits.

> [!question] 2. Two queues, two diagnoses  
> Depositors want to withdraw 20 from each bank. Asset values shown are current values.
>
|  | Reserves | Other assets | Deposits | Capital |
| --- | --- | --- | --- | --- |
| Bank X | 10 | Bonds: 70 | 85 | −5 |
| Bank Y | 5 | Loans: 95 | 90 | 10 |
>
> The central bank lends each exactly what it lacks. Which bank's problem is solved?

> [!check]- Answer & Why  
> X borrows 10 and Y borrows 15. Both can now pay the 20.
>
> Afterwards, X has bonds of 70 against debts of 75 (65 deposits and 10 to the central bank), so its capital is **still −5**. Y has loans of 95 against debts of 85 (70 deposits and 15 to the central bank), so its capital is **still 10**.
>
> Y had a liquidity problem, which the loan can bridge. X is also insolvent: someone must put in new capital or bear the loss. A central-bank loan adds cash and debt in equal amounts.

> [!question] 3. "Plenty of reserves, so lending will boom"  
> Before a policy rate rise, monthly new loans are 60 and principal repayments are 50. Afterwards, new loans are 40 and repayments are still 50. Banks hold ample reserves throughout.
>
> What happened to broad money from lending? Does this show that banks ran short of reserves or capital?

> [!check]- Answer & Why  
> It changed from **+10 a month to −10 a month**. Broad money from lending is now shrinking.
>
> The figures do not show a shortage of either. A likely explanation is that dearer loans reduced creditworthy demand. To test it, look at loan applications, rejection rates and banks' capital ratios. Ample reserves do not make anyone want to borrow.
>
> Other events can also change total broad money, so this calculation covers only the lending channel.

> [!question] 4. Follow one loan to a bad end  
> All accounts are at one bank. For each event, give the change in broad money and in the bank's capital.
>
> 1. Jun borrows 1,000 and pays it to Ana.
> 2. Ana withdraws 200 in cash.
> 3. Jun pays 50 interest from his wage deposit.
> 4. Jun repays 300 of principal from his wage deposit.
> 5. Jun defaults on the remaining 700, and nothing is recovered.

> [!check]- Answer & Why
>
| Event | Broad money | Bank capital | Why |
| --- | --- | --- | --- |
| 1. Loan and payment | +1,000 | 0 | Lending creates the deposit; paying Ana moves it |
| 2. Cash withdrawal | 0 | 0 | A deposit is swapped for cash |
| 3. Interest | −50 | +50 | The bank owes less in deposits |
| 4. Principal | −300 | 0 | Loan and deposit shrink together |
| 5. Default | 0 | −700 | The loan asset is lost; other people keep their money |
>
> The totals are **+650** for broad money and **−650** for capital. This assumes the bank has not yet paid the interest back out as wages or other spending. Event 2 also drains 200 of the bank's cash, even though broad money is unchanged.

### Novel Transfer Challenge

> [!question] The wallet that is "as safe as government bonds"  
> A company that is not a bank runs a phone wallet. Customers transfer 100 from their bank deposits and receive 100 tokens, each redeemable for 1 on demand. The owners add 5. The company keeps 15 in a bank deposit and buys 90 of long-term government bonds from households. It has no deposit insurance and cannot borrow from the central bank.
>
> Interest rates rise and the bonds' market value falls by 10%. Holders ask to redeem 30 tokens. Assume bonds can be sold at market value.
>
> 1. Using this chapter's definition of broad money, did issuing the tokens increase it?
> 2. Is the company solvent?
> 3. Can it pay the 30?
> 4. Why might the other holders now rush to redeem?
> 5. Would a loan of 15 fix the problem?

> [!check]- Answer & Why
>
> 1. **No.** Tokens are neither cash nor bank deposits. The customers' deposits passed to the company, and most then passed to the bond sellers.
> 2. **No.** Bonds worth 81 plus a deposit of 15 make 96, against 100 owed. Net worth is **−4**, even if the government never defaults.
> 3. **Yes.** It uses the 15 deposit and sells 15 of bonds.
> 4. That leaves **66 of assets backing 70 tokens**, about 0.94 each. Early holders received 1 each, but not everyone left can. Leaving first pays, and rushed sales at a discount would make the gap larger.
> 5. **No.** A loan could delay bond sales, but it adds equal cash and debt, leaving net worth at −4. The owners would need to add at least 4 to cover the gap, and more to rebuild a cushion.
>
> **Why it transfers:** the company is not a bank and its tokens are not deposit money in our definition, yet it can still suffer a run. The warning sign is an immediate promise backed by assets whose value can fall.
