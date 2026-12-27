## At the Lower Bound: Quantitative Easing and Tightening

### Advance Organizer

**Where you are.** In Chapter 4 you have seen how a central bank moves its policy rate, and how that move travels to borrowing costs, asset prices, bank credit and expectations.

**Two refreshers:**

- **What limits bank lending (ch01.it04):** bank capital, capital rules, creditworthy borrowers who want loans, and whether a loan earns more than it costs.
- **How a policy rate gets set (ch04.it02):** the rate paid on reserves acts as a floor, and the central bank's lending rate acts as a ceiling, for overnight borrowing between banks.

**The problem.** In a deep recession the central bank cuts its rate, then cuts again, and runs out of room while spending is still too weak. What can it do next?

**Three new terms:**

- **Effective lower bound:** the lowest level to which a policy rate can usefully be cut.
- **Quantitative easing (QE):** large-scale central-bank purchases of assets, paid for with newly created reserves, to loosen financial conditions.
- **Quantitative tightening (QT):** shrinking that stock of assets, which removes reserves.

One everyday word also matters. A **bond** is a tradeable IOU that promises fixed future payments. A **government bond** is one issued by a government (in the UK it is called a **gilt**).

> [!question] Entry Prediction  
> A central bank buys £100 million of government bonds from a pension fund at the market price. What happens immediately?
>
> A. Households receive £100 million in new banknotes.  
> B. The pension fund becomes £100 million richer.  
> C. Bank reserves and bank deposits each rise by £100 million, and no one's net worth changes.  
> D. Reserves rise by £100 million, so bank loans rise by several times that amount.

> [!check]- Answer & Why  
> **C.** The pension fund gives up a bond worth £100 million and receives a deposit worth £100 million. It holds a different asset, not more wealth. Its bank gains £100 million of reserves and owes £100 million more in deposits. No loan has been made and no banknote printed.

---

### Concrete-to-Abstract Model

#### The episode: Britain, March 2009

In the middle of a financial crisis and recession, the Bank of England cut its policy rate to 0.5%. It judged that further cuts would do little, but the economy still needed support. It announced an initial £75 billion of asset purchases.This was QE, adopted with the policy rate at its effective lower bound, and the Bank's holdings eventually peaked at £895 billion around the start of 2022. [bankofengland](https://www.bankofengland.co.uk/-/media/boe/files/letter/2026/letter-from-governor-to-the-chancellor---apf.pdf)

#### Why is there a lower bound?

Banknotes pay 0%. If banks charged savers a deeply negative rate, many would move into cash. If banks could not pass negative rates on to savers, their earnings would be squeezed, which could discourage lending.

The bound is therefore **near** zero but not exactly zero. The euro area and Switzerland, among others, have run slightly negative policy rates. "Effective" means the practical limit, which differs across economies.

#### Trace the purchase

The pension fund has no account at the central bank, so its commercial bank (Bank A) stands in the middle.

```mermaid
flowchart LR
    PF["Pension fund<br/>Bonds −100<br/>Deposit +100"]
    CB["Central bank<br/>Asset: bonds +100<br/>Liability: reserves +100"]
    BK["Bank A<br/>Asset: reserves +100<br/>Liability: deposit +100"]
    PF -->|"1. hands over bonds"| CB
    CB -->|"2. creates reserves"| BK
    BK -->|"3. credits a deposit"| PF
```

| Who (£ million) | Assets | Liabilities | Change in net worth |
| --- | --- | --- | --- |
| Central bank | Bonds +100 | Reserves +100 | 0 |
| Bank A | Reserves +100 | Deposit owed to fund +100 | 0 |
| Pension fund | Bonds −100, deposit +100 | No change | 0 |

**The invariant:** at the moment of purchase, QE is an **asset swap**. The central bank's balance sheet grows, and the private sector holds more money and fewer bonds. A purchase from a non-bank raises **both** reserves and broad money.

#### So why would a swap do anything?

A large buyer pushes bond prices **up**. A bond's **yield** is the return you get if you buy at today's price and collect the promised payments.

Take a bond that pays £102 in one year:

- At a price of £100, the yield is $102/100 - 1 = 2\%$.
- At a price of £101, the yield is $102/101 - 1 \approx 0.99\%$.

The payment is fixed, so a higher price means a lower yield. (QE usually targets longer-term bonds; one year just keeps the arithmetic clear.) The overnight rate may be stuck at its floor while longer-term rates still have room to fall.

```mermaid
flowchart TD
    A["QE purchases"] --> B["Bond prices rise, yields fall"]
    A --> C["Sellers hold more deposits"]
    C --> D["Some buy other assets, such as company bonds or shares"]
    B --> E["Cheaper longer-term borrowing"]
    D --> E
    D --> F["Higher asset prices"]
    A --> G["Signals resolve to meet the inflation target"]
    E --> H["Spending may rise"]
    F --> H
    G --> H
    H --> I["Output and inflation may rise"]
    A --> J["More reserves"]
    J -.->|"no automatic link"| K["More bank loans"]
```

These are the channels you already know (borrowing cost, asset price, expectations), reached through purchases rather than a rate cut. Each arrow can be weak. A household worried about losing its job may not borrow even when borrowing is cheap.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: does it matter who sells?

**Case:** The central bank buys £100 million of bonds, this time from **Bank A itself**.

| Step | Entry | Why |
| --- | --- | --- |
| 1 | Central bank: bonds +100, reserves +100 | It pays by crediting Bank A's account |
| 2 | Bank A: bonds −100, reserves +100 | One asset is swapped for another |
| 3 | Deposits: no change | No customer sold anything |
| 4 | Broad money: no change | Reserves are not part of broad money |

**Conclusion:** reserves rise in both cases. Broad money rises directly only when the ultimate seller is a non-bank.

#### Faded example: run it backwards

> [!question] Complete the QT entries  
> The central bank **sells** £40 million of bonds to an insurance company that banks at Bank B.
>
> 1. Insurer: bonds +40, deposit ____
> 2. Bank B: reserves ____, deposit owed ____
> 3. Central bank: bonds ____, reserves owed ____
> 4. Broad money changes by ____, and the insurer's net worth changes by ____.

> [!check]- Answer & Why
>
> 1. Deposit **−40**: the insurer pays for the bonds.
> 2. Reserves **−40**, deposit owed **−40**: Bank B settles with the central bank for its customer.
> 3. Bonds **−40**, reserves owed **−40**: the central bank's balance sheet shrinks.
> 4. Broad money **−40**, net worth **0**: this is a swap again, in the opposite direction.
>
> Extra supply of bonds to private holders tends to lower bond prices and raise yields, which tightens financial conditions.

QT does not require a sale. The central bank can let bonds **mature** (reach their repayment date) and not replace them. If the government rolls over that debt by selling a new bond to a private investor, the end result resembles the sale above.

#### Misconception 1: "QE means printing cash and handing it to households"

|  | QE | A cash gift to households |
| --- | --- | --- |
| Who receives money? | Sellers of assets | Households |
| What is given up? | A bond or other asset | Nothing |
| Immediate change in recipient's net worth | None at market price | Increase |
| Form of new money | Reserves, plus deposits if a non-bank sells | Cash or deposits |

QE can still make some households better off **indirectly**, for example by raising the value of assets they own. That benefit goes mostly to people who already own assets.

#### Misconception 2: "More reserves mean proportionally more loans"

The tempting story is that banks take deposits or reserves, lend them out, and the total multiplies by a fixed ratio.

The actual sequence differs. A bank creates a deposit **when it makes a loan**, then manages the reserves needed for payments. Lending to a household does not hand it reserves. QE adds reserves, but it does not by itself create a creditworthy borrower, and it does not directly give banks more capital. Banks can also earn the floor rate just by holding reserves, so a risky loan has to beat that.

**Evidence:** US bank reserves rose from under $100 billion in mid-2008 to nearly $3 trillion in 2014. Bank lending came nowhere near multiplying in step, and it fell for part of that period.

#### Spiral link: why was this not Zimbabwe?

Recall the quantity equation, $MV = PY$: money × velocity (how often money is spent) = price level × real output. Suppose $M = 1000$ and $V = 2$, so $PY = 2000$. If $M$ rises 15% to 1150 while $V$ falls to 1.76, then $PY = 2024$, a rise of only 1.2%. These numbers are illustrative. **More money need not mean proportionally higher prices when it is spent less often.**

| Zimbabwe and Venezuela | Typical QE |
| --- | --- |
| Money created to pay the government's bills | Existing assets bought from investors |
| Spent straight into an economy with collapsing production | Swapped into portfolios, often amid weak demand |
| Creation continued as prices spiralled | Guided by an inflation mandate and reversible |
| Expectations lost their anchor | Success depends on keeping them anchored |

This does **not** mean QE can never add to inflation. The high inflation of 2021–23 followed large QE, but also large government support to households and firms and severe supply shocks. Separating their contributions is difficult and still debated.

A government and a household also differ here. A household cannot create the money used to buy its own IOUs, while a central bank can create reserves to buy government bonds. That is extra room, not unlimited room: inflation and lost confidence remain real limits.

---

### QT in Practice

**Britain.** In September 2026 the Bank of England replaced its year-by-year QT decisions with a multi-year plan: £20 billion of sales a year, alongside maturing bonds, to finish unwinding its monetary-policy gilts by September 2034. Of the £488 billion then remaining, £120 billion is being kept to back banknotes, so the average pace is: [bankofengland](https://www.bankofengland.co.uk/-/media/boe/files/letter/2026/letter-from-governor-to-the-chancellor---apf.pdf)

$$
\frac{488 - 120}{8 \text{ years}} = £46 \text{ billion per year}
$$

Auctions are paused while the Bank settles how to carry out the sales, with details due by April 2027. [bankofengland](https://www.bankofengland.co.uk/-/media/boe/files/letter/2026/letter-from-governor-to-the-chancellor---apf.pdf)

**United States: QT has a floor too.** Banks need reserves to settle payments. The Federal Reserve ended its balance-sheet runoff on 1 December 2025, judging that reserves were nearing the "ample" level. Later that month it began buying short-term government debt to keep them ample. [federalreserve](https://www.federalreserve.gov/monetarypolicy/policy-normalization-qa.htm)[federalreserve](https://federalreserve.gov/newsevents/pressreleases/monetary20251210a.htm)

That second step looks like QE on a balance sheet, but its stated purpose was to keep the policy rate under control, not to push down longer-term borrowing costs. **Read the purpose and the assets bought, not only the size of the balance sheet.**

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the mechanism  
> A commentator says: "Reserves have quadrupled, so loans and prices will soon quadrude too." In three or four sentences, explain what is wrong.

> [!check]- Answer & Why  
> Reserves are banks' balances at the central bank, and adding to them does not automatically create loans. Lending depends on capital, creditworthy demand and whether the loan is profitable compared with holding reserves. Prices depend on spending relative to what the economy can produce, and deposits created by QE may be spent slowly or used to buy other assets. Inflation can still rise, but no fixed ratio forces it to.
>
> A strong answer separates **two broken links**: reserves → loans, and money → prices.

> [!question] 2. Apply it to a new decision  
> A central bank's policy rate is at its effective lower bound. Inflation is 0.5% against a 2% target. It announces 300 billion of government bond purchases: 240 billion ultimately from insurers and 60 billion from banks' own holdings.
>
> a. What are the immediate changes in reserves and broad money?  
> b. Give one causal chain to higher inflation.  
> c. Give one reason that chain might fail.

> [!check]- Answer & Why  
> **a.** Reserves rise by **300 billion**, because every purchase is paid for with reserves. Broad money rises by **240 billion**, because only the non-bank sales create new deposits.
>
> **b.** One valid chain: purchases raise bond prices → yields fall → longer-term borrowing gets cheaper → firms and households spend more → the output gap narrows → inflation rises toward target.
>
> **c.** Firms may see too few customers to justify investing even at lower rates, or households may repay debt instead of spending. Repaying bank loans also destroys money, offsetting part of the increase.
>
> The 240 and 300 figures describe the **immediate** entries only. Later behaviour can change broad money further.

---

### Retention Anchors

**Core primitives**

- **Effective lower bound:** the practical floor for the policy rate, near but not necessarily at zero.
- **QE:** buy assets with new reserves.
- **QT:** sell assets, or let them mature without replacement, and reserves shrink.

**Causal edges**

- Purchase from a non-bank → reserves ↑ and deposits ↑.
- Purchase from a bank → reserves ↑, with no direct change in deposits.
- QE → bond prices ↑ → yields ↓ → spending **may** rise.
- QT → pressure in the opposite direction, with effects that need not be equal in size.

**Boundary conditions**

- Reserves do not mechanically multiply into loans.
- An asset swap is not a cash gift.
- Weak inflation after one round of QE does not prove it is harmless in every setting.
- Balance-sheet growth is not always QE: check the purpose.

**Next:** Reading a Central-Bank Decision Unaided, where you combine the rate decision, any balance-sheet change and the transmission channels.

Sources:

- [Bank of England: Governor's letter on the Asset Purchase Facility, 17 September 2026](https://www.bankofengland.co.uk/-/media/boe/files/letter/2026/letter-from-governor-to-the-chancellor---apf.pdf)
- [Federal Reserve: Questions and Answers on balance-sheet normalization](https://www.federalreserve.gov/monetarypolicy/policy-normalization-qa.htm)
- [Federal Reserve: FOMC statement, 10 December 2025](https://federalreserve.gov/newsevents/pressreleases/monetary20251210a.htm)
