## Chapter 1 Synthesis: Three Wrecks Before Any Jargon

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    R["Rates jump"] --> V["Old bonds lose market value"]
    P["Price moves against hedge contracts"] --> M["Margin call"]
    I["Short rate above long rate"] -. "warns, gives no date" .-> T
    T["Lending standards tighten or collateral falls"] --> REF["Refinancing refused"]
    W["Depositors withdraw"] --> N
    M --> N{"Is cash due more than cash you can get?"}
    REF --> N
    N -- "No" --> H["Can wait, though income may suffer"]
    N -- "Yes" --> F["Forced sale or forced close"]
    V --> E["Own cushion shrinks, magnified by leverage"]
    F --> L["Loss locked in, protection may be lost"]
    L --> E
    E --> X["If loss beats cushion: owe more than you have"]
    E --> Q["News and fear"]
    Q --> W
    Q --> T
    F --> D["Lower sale prices"]
    D --> T
    D --> O["Others are hit: contagion"]
```

**How to read it:** the three wrecks start in different places but can all arrive at the same question: *is cash due more than cash you can get?* The arrows that circle back show how one forced sale can set up the next.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure if you mix them up |
| --- | --- | --- | --- |
| **Repayment value** vs **market value** | Asking what is promised at maturity | Asking what a buyer pays today | "No default, so no loss" |
| **Paper loss** vs **locked-in loss** | The value has fallen but you still hold the position | You have sold or closed it | Thinking a paper loss is harmless, or that a later recovery helps a position you no longer hold |
| **Cash shortage** vs **owing more than you have** | You can't pay *by the deadline* | Everything you own is worth less than your debts | Missing how a forced sale can turn the first into the second |
| **Rate shock** vs **rate inversion** | Rates *change* sharply and unexpectedly | The short rate *sits above* the long rate | Treating a warning sign as a sudden loss or a dated forecast |
| **Margin call** vs **refused refinancing** | A contract's losses so far must be paid in cash | A lender won't replace a loan that is due | Watching your loan dates but not your contracts, or the reverse |
| **Exposure** vs **leverage** | Asking what can move your value, and how much is at stake | Asking how big the position is next to your own money | Judging an asset "safe" without seeing how small the cushion is |
| **Hedged** vs **safe** | Gains are designed to offset losses | Cash also covers every date until those gains arrive | Running out of money while "protected" |

### Interleaved Practice Set

> [!question] Problem 1: The books say one thing  
> A bank has 10 in cash and 90 in bonds. It owes depositors 92, so its own cushion is 8. The bonds were bought for 90 and repay 90. Rates jump, and their market value drops 10%, to 81. Then depositors withdraw 28.
>
> (a) Before the withdrawals, has anything been lost if no bond defaults?  
> (b) After the withdrawals and the sale, what cushion do the books show, if unsold bonds stay recorded at purchase price?  
> (c) What is the cushion using market value?

> [!check]- Answer & Why  
> **(a)** Yes. Market value fell by 9, which is more than the cushion of 8. The promise to repay still holds, but the bonds can't be turned into 90 today.
>
> **(b)** The bank pays 10 from cash and must raise 18. Each bond unit sells for 0.9, so it sells 20 of repayment value and receives 18. The locked-in loss is 2. The books show 70 in bonds, 64 owed and a **cushion of 6**.
>
> **(c)** The 70 of bonds is worth 63 today. 63 − 64 = **−1**.
>
> **Why it matters:** the books look positive while the bank can't cover its debts from today's asset values. With 100 of assets on a cushion of 8, leverage made a 10% bond fall enough to wipe it out.

> [!question] Problem 2: Profitable on paper  
> A builder has 30,000 in cash and a 500,000 loan due in 6 months. The building is expected to sell for 650,000 in 12 months. The builder has always paid on time. Lenders have just tightened, and the best offer for the building today is 460,000. Ignore interest and fees.
>
> What goes wrong if no lender will renew the loan and no better offer arrives? Which earlier wreck has the same shape?

> [!check]- Answer & Why  
> The loan is due **6 months before** the expected sale money. A forced sale gives 460,000 + 30,000 cash = 490,000, so the builder is **10,000 short**. If the expected sale had happened in time to repay, there would have been 180,000 left over.
>
> It has the same shape as the hedge wreck: money that may come later can't pay what is due now. A clean payment record doesn't help, because the loan depended on a future lender.

> [!question] Problem 3: The protected farmer  
> A farmer expects 1,000 tonnes of grain in 6 months. To hedge, she uses contracts that lock in 200 per tonne. The price rises to 260, and she gets a margin call for the loss so far. She has 25,000 in cash and can borrow 15,000. Her contracts are closed. At harvest, the price is 180.
>
> (a) How big is the cash shortfall?  
> (b) What does she end up with from grain and contracts, compared with holding the hedge to harvest?

> [!check]- Answer & Why  
> **(a)** The call is (260 − 200) × 1,000 = 60,000. She can find 40,000, so she is **20,000 short**.
>
> **(b)** Closed early: grain brings 180,000, minus the 60,000 contract loss = **120,000**.  
> Held to harvest: grain brings 180,000, plus a contract gain of (200 − 180) × 1,000 = 20,000, for a total of **200,000**.
>
> **Why:** closing locked in the loss *and* removed the protection just before she needed it. The hedge could offset price risk only if she could survive the cash calls along the way.

> [!question] Problem 4: The upside-down rates  
> A year ago the short rate was 1% and the long rate 3%. Today they are 5% and 4%. A lender holds old long-term loans paying a fixed 3%, and its depositors now receive the full short rate.
>
> (a) What has happened to the rate pattern?  
> (b) What has happened to the lender's yearly income and to the value of its old loans?  
> (c) A colleague says, "So the recession starts this spring." Respond.

> [!check]- Answer & Why  
> **(a)** The rates have **inverted**: short (5%) is above long (4%).
>
> **(b)** Per 100 lent and funded by deposits, the lender used to make 3 − 1 = **+2** a year. It now makes 3 − 5 = **−2**. The old loans would also sell for less, because new long loans pay more than 3%. Waiting is therefore costly even if every borrower pays.
>
> **(c)** Inversion is a warning. It gives no date, and a recession may not follow at all. The lender's income squeeze, however, is already happening.

### Novel Transfer Challenge

> [!question] The retirement fund that "couldn't lose"  
> A retirement fund owns 200 of long-term government bonds and 10 in cash. It borrowed 110 to help buy them, so its own stake, counting only these items, is 100.
>
> It pays pensions over many decades. Its adviser says that when rates rise, those future promises cost 30 less in today's money.
>
> Rates jump and the bonds fall 15%. The lender demands 25 in cash by Friday. Many similar funds face the same demand.
>
> 1. Name the exposure, the leverage and the liquidity need.
> 2. A board member says, "We lost 30 and gained 30, so nothing needs doing." What is wrong?
> 3. Before the fund can sell, other funds' selling pushes its bonds down another 10%. What is its stake now, using the same items?
> 4. What could have weakened this chain, and at what cost?

> [!check]- Answer & Why  
> **1. Exposure:** 200 of bonds whose value moves with rates. **Leverage:** 210 of assets on a stake of 100, or 2.1 times. **Liquidity need:** 25 due Friday against 10 in cash, a shortfall of 15.
>
> **2.** The two sides arrive on different dates. The lower cost of pensions is felt over decades, while the lender wants cash this week. It can't be used to pay the lender. "Government bond" also speaks to the promise of repayment and not to today's price.
>
> **3.** The first fall takes the bonds from 200 to 170. The second takes them to 153. The stake is 153 + 10 − 110 = **53**, down 47%. Each fund's selling hurts the others, which can bring further cash demands. That is contagion.
>
> **4.** A larger cash reserve or less borrowing would have reduced the need to sell. A backup source of cash could also help, if it stays available in a panic. The cost is likely to be lower returns in calm times, or a fee for the backup.
>
> **Transfer lesson:** ask *what can move, how much of it is mine, when is cash due, and who else must sell at the same time?*
