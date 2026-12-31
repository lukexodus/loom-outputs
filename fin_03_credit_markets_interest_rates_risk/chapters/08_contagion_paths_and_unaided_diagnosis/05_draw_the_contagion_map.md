## Draw the Contagion Map

### Advance Organizer

Start with four wrecks, told without technical vocabulary.

- **A bank and rising rates.** In March 2023, Silicon Valley Bank announced a loss on selling bonds that had fallen in price as interest rates rose, plus a plan to raise new capital. The next day depositors tried to withdraw about $42 billion. Regulators closed the bank the following day.
- **A hedge that demanded cash.** In September 2022, many UK pension funds held borrowed-money positions meant to protect them against falling rates. Rates jumped instead. The funds had to find cash quickly, sold government bonds, and pushed rates up further until the Bank of England stepped in.
- **Insurance on "safe" things.** In 2008, the insurer AIG had promised to cover losses on very highly rated securities. As their prices fell and AIG's own rating was cut, the contracts required it to hand over cash it could not raise, and the government rescued it.
- **The slow squeeze.** Short-term rates rise above long-term rates, lenders turn cautious, and firms with debt falling due cannot replace it.

In *One Skeleton, Three Wrecks* you saw that unlike disasters can share one shape: **exposure → thin cushion → urgent need for cash → forced action**. This unit follows that shape from one institution to the next.

**Goal.** From a raw description of a system you have never seen, draw who hits whom, through which channel, in what order, and where to cut the path.

**What you already have.** Harm can travel through assets two parties both own (no contract needed), through lenders pulling back from anyone who looks similar, and through contracts that demand cash when prices or ratings move, as at AIG.

**When to use this procedure.** Use it whenever a loss might force someone to act: a bond portfolio, a jump in credit spreads (the extra yield paid for default and related risks), a corporate hedge, or a bank run.

> [!question] Entry Prediction  
> Harbor Bank has equity (assets minus debts, the cushion that absorbs losses) of $60m. Rising rates cut the value of its bonds by $36m. Lakeside Bank has never lent to Harbor or borrowed from it.
>
> 1. Can Harbor's trouble reach Lakeside? By how many routes?
> 2. Harbor still has $24m of equity. Is it therefore safe?

> [!check]- Answer & Why
>
> 1. **Yes, by at least two routes at once.** If Harbor sells bonds that Lakeside also owns, the lower price hurts Lakeside. If Lakeside's depositors think it looks like Harbor, they may withdraw. Neither route needs a contract between the banks.
> 2. **No.** Positive equity means Harbor is solvent on paper today. If it must sell assets in a hurry at low prices to pay depositors, the sales themselves shrink the equity. A cash problem can turn into a solvency problem.

---

### Conceptual Why + Worked Example

#### Idea 1: The channel-labeled path map

A **channel-labeled path map** is a diagram of boxes (institutions or markets) joined by arrows. Each arrow says who hits whom and carries a label naming *how*.

| Label | How the hit travels | Question to ask |
| --- | --- | --- |
| **CONTRACT** | A fails to pay what it owes B, or B must deliver on a promise to A | Who is owed money, or owes it? |
| **PRICE** | A's forced trading moves the price of something B also holds or needs | Who owns, or must trade, the same thing? |
| **FUNDING** | Lenders, depositors or investors *choose* to pull back or demand tougher terms | Whose money can leave, and who looks like the victim? |
| **COLLATERAL** | An existing contract term *automatically* demands cash or assets when a price or rating moves | Who must hand over cash if this moves? |

The label matters because a remedy that works on one channel may do nothing on another.

**A crisis does not take turns.** It is tempting to picture a price problem, followed later by a funding problem. In fact one institution can be hit through several channels at the same moment. So at every box, ask all four questions.

#### Idea 2: Transmission order

**Transmission order** is the sequence in which the arrows can fire. Give the original shock the number 0. Each later arrow gets a number one higher than the event that triggers it. Arrows with the same number can fire together.

A shock that hits many holders directly is a **common shock**, not contagion. Contagion begins when one party's trouble or reaction harms another.

#### Idea 3: Amplifiers vs circuit breakers

An **amplifier** makes the next hit bigger or faster. A **circuit breaker** stops or shrinks a particular arrow. You met breakers, and their limits, in *Circuit Breakers and Their Limits*.

| Amplifiers | Circuit breakers | What the breaker cannot do |
| --- | --- | --- |
| High leverage (assets large relative to equity) | Equity that absorbs the loss | Absorb more than its size |
| Deposits above the insurance limit | Deposit insurance | Protect amounts above the limit |
| Overnight funding, rising haircuts | Long-term funding | Restore lost asset value |
| Daily cash calls, rating triggers | Spare cash, standby credit | Last forever |
| Many holders of the same asset | Emergency lending against collateral | Fill a hole in equity |
| Investors racing to exit a fund | Redemption gates (temporary limits on withdrawals) | Stop people running early from similar funds |

(A *haircut* is the part of a pledged asset's value that a lender will not lend against.)

#### The procedure

1. **Shock:** name it and estimate each first loss.
2. **Two tests per box:** *Solvent?* (equity left) and *Liquid?* (cash that can be raised against cash demanded now).
3. **Four channels:** draw every arrow from anyone forced to act.
4. **Number and loop:** order the arrows, then retest every box that was hit.
5. **Mark** amplifiers and breakers.
6. **Cut:** choose an early arrow with much downstream, match a breaker to its channel, and say what remains unfixed.

#### Worked example: the raw description

> All government bonds below are the same bond, with modified duration 6 (price falls about 6% for each 1 percentage point rise in yield). Yields jump 2 points. All loans are floating-rate, so this shock leaves their value unchanged.
>
> - **Harbor Bank:** cash 50, bonds 300, loans 650. Deposits 900 (500 uninsured), term debt 40, equity 60.
> - **Lakeside Bank:** cash 40, bonds 200, loans 260. Deposits 465 (200 uninsured), equity 35.
> - **Meadow Pension:** hedges its long-term pension promises with an interest-rate swap (an exchange of fixed for floating interest payments) that loses $0.05m for each basis point (0.01 point) rise. Cash 4, plus government bonds. It must pay swap losses in cash daily.
> - **Coastal Insurer:** holds 30 of Harbor's term debt. Equity 25. If Harbor fails, this debt recovers 40%.
>
> After the loss becomes known, Harbor's uninsured depositors ask for 145. Harbor sells bonds at 5% below the quoted price. Forced sales by Harbor and Meadow then push the quoted price down a further 2.5%. Seeing Harbor, Lakeside's uninsured depositors ask for 78. All amounts are in $ millions.

#### Steps 1 and 2: first losses and the two tests

| Box | First hit, with reason | Solvent? | Liquid? |
| --- | --- | --- | --- |
| Harbor | $300 \times 6 \times 0.02 = 36$ | Yes: $60-36=24$ | No: cash 50, demand 145 |
| Lakeside | $200 \times 6 \times 0.02 = 24$ | Yes: $35-24=11$ | Yes, until depositors react |
| Meadow | $200 \text{ bp} \times 0.05 = 10$ cash call | The hedge's loss is offset by cheaper promises | No: cash 4, demand 10 |

Harbor's leverage jumps from $1000/60 \approx 16.7$ to $964/24 \approx 40.2$. The same further loss now does far more damage relative to its cushion.

Meadow shows that **a hedge does not remove all risk**. Higher rates reduce the present value of its promises, which offsets the swap loss. That relief is not cash, while the swap loss must be paid today.

#### Steps 3 and 4: draw and number

```mermaid
flowchart TD
    S["Shock: yields up 2 points"]
    W["Swap clearing house"]
    D["Harbor uninsured depositors"]
    H["Harbor Bank"]
    M["Meadow Pension"]
    B["Government bond market"]
    L["Lakeside Bank"]
    C["Coastal Insurer"]
    S ==>|"0 shock: minus 36"| H
    S ==>|"0 shock: minus 24"| L
    S ==>|"0 shock: swap loses 10"| M
    W -->|"1 COLLATERAL: call 10"| M
    D -->|"1 FUNDING: 145 leaves"| H
    H -->|"2 PRICE: forced sale"| B
    M -->|"2 PRICE: forced sale of 6"| B
    B -->|"3 PRICE: minus 2.5 percent"| L
    B -->|"3 PRICE: loops back"| H
    H -->|"2 FUNDING: look-alike run of 78"| L
    L -->|"3 PRICE: more selling"| B
    H -.->|"3 CONTRACT: only if Harbor fails"| C
```

Now retest each box that was hit.

**Harbor.** It pays 145 using 50 of cash and 95 from selling bonds. Because of the 5% discount, it gives up bonds worth 100 to get 95, losing 5. Its equity falls to 19. The market drop then cuts its remaining 164 of bonds by $164 \times 0.025 = 4.1$, leaving **equity 14.9**. No new rate shock occurred: the need for cash destroyed solvency. It still has 355 of uninsured deposits against only 159.9 of bonds it could sell.

**Lakeside** is hit through two channels:

- PRICE: $176 \times 0.025 = 4.4$, so equity goes from 11 to 6.6.
- FUNDING: it pays 78 using 40 of cash and 38 from selling bonds worth 40, so equity falls to **4.6**.

Lakeside now has 122 of uninsured deposits and 131.6 of bonds. To pay all 122 at a 5% discount, it would sell $122/0.95 \approx 128.4$ of bonds and lose about 6.4. That exceeds its equity of 4.6. It could raise the cash and be insolvent for having done so. **In a panic, you cannot judge illiquidity and insolvency separately.**

**Coastal.** If Harbor fails, the loss is $30 \times (1-0.40) = 18$. Equity goes from 25 to 7. Coastal survives, so its buffer ends this branch.

#### Steps 5 and 6: mark and cut

- **Amplifiers:** Harbor's and Lakeside's leverage, uninsured deposits, shared bond holdings, and Meadow's daily cash calls.
- **Cut:** lend Harbor cash against its bonds. At a 5% haircut, bonds worth 264 support $264 \times 0.95 = 250.8$, more than the 95 needed. This cuts Harbor's forced sale. It can also calm the look-alike run, though that is not guaranteed.
- **Still unfixed:** the original losses of 36 and 24 remain, and Meadow needs its own source of cash or its sales continue.

---

### Faded Example

Now the loss starts with credit rather than rates. Amounts are in $ millions.

> - **Summit Insurer** sold Tideway Bank *protection* (a promise to pay if borrowers fail) on 400 of the AAA-rated top slice of a pool of business loans. Summit must post cash equal to any fall in the slice's market value. It has equity 50, cash 10 and a portfolio of corporate bonds.
> - A recession scare cuts the slice's price by 6%. No loan loss has reached the slice.
> - Summit sells corporate bonds to cover any cash shortfall. This widens spreads on those bonds by 0.40 points.
> - **Orchard Fund** holds 200 of those bonds, with spread duration 5 (price falls about 5% per 1 point of extra spread), and cash 6. Its investors then ask for 20 back.

Steps 1 and 2 are done for you: Summit's loss is $400 \times 0.06 = 24$, so equity falls to 26. Its protection is 8 times its starting equity.

> [!question] Complete the path map
>
| Order | From → To | Channel | Size |
| --- | --- | --- | --- |
| 0 | Scare → loan slice | shock | price down 6% |
| 1 | Tideway → Summit | (a) ___ | cash shortfall (b) ___ |
| 2 | Summit → Orchard | (c) ___ | loss (d) ___ |
| 3 | Investors → Orchard | (e) ___ | forced sales (f) ___ |
| If Summit fails | Summit → Tideway | (g) ___ | what disappears? |
>
> (h) Name one breaker, the arrow it cuts, and what it leaves unfixed.

> [!check]- Answer & Why
>
> - (a) **COLLATERAL.** The contract demands cash automatically when the price falls.
> - (b) **14.** The call is 24 and Summit has 10.
> - (c) **PRICE.** Summit and Orchard have no contract with each other. They share a kind of asset.
> - (d) **4**, from $200 \times 5 \times 0.004$.
> - (e) **FUNDING.** Investors choose to withdraw.
> - (f) **14**, because 20 is requested and 6 is in cash.
> - (g) **CONTRACT.** Tideway loses its protection, probably when it wants it most. A protection seller that weakens as the insured risk worsens is *wrong-way risk*. Tideway's hedge had not removed its risk.
> - (h) One good choice: emergency lending to Summit against its bonds. It cuts the forced sale, so arrow 2 and probably arrow 3 shrink. It does not reverse the loss of 24 or stop further calls if the slice keeps falling.
>
> **AAA did not mean low tail risk.** (*Tail risk* is the chance of rare, severe outcomes.) A rating is an opinion about credit loss. It does not promise a stable price. A top slice can be protected in ordinary times yet lose value in exactly the crisis that hits many borrowers together.

---

### Boundary Conditions & Failure Modes

| Where the map can mislead | What to do |
| --- | --- |
| An arrow is read as a certainty | An arrow is a possible route. Compare the hit with the buffer to see whether it travels further. |
| Only contracts are drawn | Read every holdings and funding line. PRICE and look-alike runs need no contract between the victims. |
| Book equity looks healthy | Bonds carried at original cost can hide a market loss that becomes real when they are sold. |
| Duration is used for a large shock | It is a first estimate. Add the convexity correction, and watch for prepayment or call features that change behavior. |
| "It is hedged," so the arrow is deleted | Check margin calls, the other side's strength, mismatched assets or dates, and hedge size. |
| A breaker is assumed to fix everything | Check which arrow it cuts, how much it covers, and how quickly it arrives. |

**When there is little to map.** A loss is not automatically contagion. An investor with no debt, no one able to withdraw and no reason to sell can lose money without passing harm along by these forced routes.

---

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back. Sketch your map before opening an answer.

> [!question] Part A: Unseen bond portfolio ($ millions)
>
> - **Ridgeway Fund** holds 200 of corporate bonds with spread duration 7. It is funded by 190 of overnight repo (a loan secured on the bonds) and 10 of equity. The haircut is 5%.
> - **Beacon Bank** is the repo lender. Its equity is 15.
> - **Cedar Life** holds 300 of the same bonds. Its equity is 25. Its policyholders cannot withdraw quickly.
> - Spreads widen 0.50 points. Beacon then raises the haircut to 8%.
>
> 1. Find Ridgeway's equity and leverage before and after the spread move.
> 2. If Ridgeway could sell at current prices, how much must it sell to meet the new haircut?
> 3. Instead, Ridgeway fails to pay. Beacon seizes all the bonds and sells them. The market price drops 4%, and Beacon receives that lower price. Find Beacon's and Cedar's equity.
> 4. Draw the map with numbered channels, then choose a cut.

> [!check]- Answer & Why  
> **1.** Loss $=200 \times 7 \times 0.005 = 7$. Equity falls from 10 to 3. Leverage rises from 20 to $193/3 \approx 64$.
>
> **2.** Selling $x$ repays $x$ of the loan. The loan must be no more than 92% of the remaining bonds:
>
> $$
> 190 - x \le 0.92(193 - x) \;\Rightarrow\; x \ge 155.5
> $$
>
> The immediate gap is only 12.44, but selling bonds also removes collateral. Closing the gap by sales alone takes 155.5.
>
> **3.** Sale proceeds are $193 \times 0.96 = 185.28$. Beacon is owed 190, so it loses 4.72 and has **10.28**. Ridgeway's equity is gone.
>
> Cedar first loses $300 \times 7 \times 0.005 = 10.5$, then $289.5 \times 0.04 = 11.58$. It has **2.92** left.
>
> **4.** The map:
>
| Order | Arrow | Channel |
| --- | --- | --- |
| 0 | Spread shock → Ridgeway and Cedar | common shock |
| 1 | Beacon → Ridgeway (higher haircut) | FUNDING |
| 2 | Ridgeway → Beacon (unpaid loan) | CONTRACT |
| 2 | Beacon's sale → Cedar | PRICE |
>
> - **Amplifiers:** high leverage, overnight funding, no spare cash.
> - **Breakers:** Beacon's equity absorbs its loss. Cedar's locked-in funding avoids a run and a further forced sale.
> - **Cut:** arrow 1. Fresh equity of 12.44, or funding arranged earlier whose amount and terms cannot change during the stress, would prevent the seizure.
> - **A limit to notice:** an emergency lender using a 5% haircut would lend only $193 \times 0.95 = 183.35$, still short of 190.
> - Cedar is solvent but fragile. Surviving without a run is not the same as being unharmed.

> [!question] Part B: Transfer to a new setting  
> **Northwind Power** will produce 2 million units of electricity next year. It locks in $50 a unit by selling futures (exchange contracts whose gains and losses are settled in cash daily). The price jumps to $90.
>
> It has equity $150m, cash $20m and an unused $30m credit line from Granite Bank. Other power firms have similar hedges and borrow from Granite.
>
> 1. Is Northwind solvent? Is it liquid?
> 2. Draw the path. What could make the next round?
> 3. Its positions are closed at $90 because it cannot pay. Power then returns to $50. What happens to equity?
> 4. Was hedging the mistake? Where would you cut?

> [!check]- Answer & Why  
> **1.** The futures loss is $2 \times (90-50) = 80$ million dollars. If the price stays at $90, the future power is worth $80m more, so economic equity is about unchanged at $150m. It is **solvent but illiquid**: it can raise only $50m and is $30m short.
>
> **2.** The path:
>
> - (1) COLLATERAL: the exchange's cash call hits Northwind.
> - (2) CONTRACT: Northwind draws its credit line, taking cash from Granite and increasing Granite's exposure.
> - (3) PRICE: closing Northwind's sold futures means *buying* them back, which can push the price higher.
> - (4) COLLATERAL: other power firms face larger calls, draw on Granite, and the loop repeats.
>
> Granite may also tighten lending (FUNDING), and a Northwind failure would hit it through CONTRACT. Forced *buying* can spread harm just as forced selling can.
>
> **3.** The $80m futures loss is now locked in, and the matching gain on power disappears. Equity falls to about $70m. A cash shortage became a lasting loss of equity.
>
> **4.** The hedge did its price job. The missing piece was cash for the journey. Cut before close-out with standby or emergency credit large enough for the calls, backed by the future power sales. This does not remove the risk of even larger calls, lower output than planned, or a hedge bigger than output.

---

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| Bonds and a rate or spread move | Estimate the loss with duration, then compare it with equity |
| Money that can leave soon | Compare it with cash and sellable assets |
| "Hedged" or "insured" | Ask who must post cash, and whether the other side can pay |
| Two holders of one asset | Draw a PRICE arrow if either may be forced to trade |
| Similar-looking institutions | Check for a look-alike FUNDING arrow |
| A proposed rescue | Name the arrow it cuts and what remains |

**Invariants**

- A map states **who, to whom, how and when**.
- Every box gets two tests (solvent and liquid) and every new hit triggers a retest.
- Channels can strike together and feed one another.

**Error traps**

- Treating one channel as the whole crisis.
- Calling a firm safe because it is solvent before the forced trades.
- Reading AAA as "cannot cause or suffer a severe crisis loss".
- Reading "hedged" as "needs no cash".
- Counting a shared shock as contagion.
