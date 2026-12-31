## Repo and Haircuts: Borrowing Against Assets

### Advance Organizer

**Where you are:** Chapter 4, Leverage and Funding Fragility. This unit explains how borrowed money can be withdrawn or shrunk, even when the borrower owns good assets.

**Two refreshers:**

- **Debt contracts (ch00.it05):** a debt states who owes whom, how much, and *when*. The "when" drives this whole unit.
- **Leverage (ch04.it01):** leverage is assets divided by equity (your own stake). At 50 times leverage, a 2% fall in asset value wipes out 100% of equity.

**The problem, concretely:** in March 2008 the US investment bank Bear Stearns depended heavily on loans that had to be renewed every day. Within a few days, lenders stopped renewing, and its pool of ready cash fell from roughly $18 billion to about $2 billion. It was sold in an emergency rescue. How can loans backed by assets disappear that fast?

> [!question] Entry Prediction  
> A fund holds $100m of government bonds. It paid with $2m of its own money and $98m borrowed for one day. Tomorrow the lender will lend only 95% of the bonds' value instead of 98%. The bond price has not moved, and no new money is available.
>
> What share of the bonds must the fund sell: **3%, 5%, 30% or 60%**? Commit to one, with a reason.

> [!check]- Answer & Why  
> **60%.** With only $2m of its own, and now needing to supply 5\% of whatever it holds, the fund can hold at most $2 / 0.05 = 40$ million. It must go from $100m to $40m.
>
> "3%" treats the change as 3 percentage points of the holdings. The fund can indeed find no spare $3m, and each $1 of bonds sold frees only $0.05 of its own money, because the other $0.95 goes to repay the lender.

### Concrete-to-Abstract Model

#### 1. One trade: the repo

A **repo** (short for *repurchase agreement*) is a sale of an asset together with a promise to buy it back later at a slightly higher price. In economic terms it is a loan with the asset as collateral. The price difference is the interest.

Suppose the fund borrows $98m overnight at 3.6% a year, counting a year as 360 days:

$$
\text{interest} = 98{,}000{,}000 \times \frac{0.036}{360} = 9{,}800
$$

```mermaid
sequenceDiagram
    participant F as Fund (borrower)
    participant L as Cash lender
    Note over F,L: Today
    F->>L: Bonds worth 100,000,000
    L->>F: Cash 98,000,000
    Note over F,L: Tomorrow
    F->>L: Cash 98,009,800
    L->>F: Same bonds returned
    Note over F,L: A new loan must now be agreed, possibly on new terms
```

The $2m gap between the bonds' value and the cash lent is the lender's cushion. The **haircut** is that gap as a percentage of the collateral's value:

$$
h = \frac{\text{collateral value} - \text{cash lent}}{\text{collateral value}} = \frac{100 - 98}{100} = 2\%
$$

If the fund fails to pay, the lender keeps the bonds and sells them. Their price can fall about 2% before the lender loses money (ignoring interest).

#### 2. The same trade as a balance sheet

| Assets |  | Funded by |  |
| --- | --- | --- | --- |
| Bonds | $100m | Repo debt | $98m |
|  |  | Equity | $2m |

The haircut is the part of the purchase that **the borrower must pay for with equity**.

#### 3. The general rule: haircut sets maximum leverage

Let $A$ be assets, $E$ equity and $h$ the haircut. The lender provides at most $(1-h)A$, so you must provide at least $hA$:

$$
E \ge hA \quad\Longrightarrow\quad \frac{A}{E} \le \frac{1}{h}
$$

This is the **haircut-implied maximum leverage**: $1/h$. It assumes all the assets are financed in repo at that haircut.

| Haircut | Maximum leverage | Assets supported by $2m |
| --- | --- | --- |
| 1% | 100× | $200m |
| 2% | 50× | $100m |
| 5% | 20× | $40m |
| 10% | 10× | $20m |

The move from 2% to 5% is only 3 percentage points, but the equity required per dollar of bonds becomes **2.5 times** as large.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 290" role="img" aria-label="Holdings shrink from 100 to 40 when the haircut rises from 2 to 5 percent with equity fixed at 2">  
<title>(svg_diagram) Same equity, smaller balance sheet</title>  
<rect x="0" y="0" width="520" height="290" fill="`#ffffff`" />  
<text x="260" y="24" text-anchor="middle" font-size="15" fill="`#111111`">(svg_diagram) Same 2m equity, smaller balance sheet</text>  
<rect x="90" y="50" width="110" height="196" fill="`#9ec5fe`" stroke="`#1d4ed8`" />  
<rect x="90" y="246" width="110" height="4" fill="`#b91c1c`" />  
<text x="145" y="150" text-anchor="middle" font-size="13" fill="`#111111`">Borrowed 98</text>  
<text x="208" y="253" font-size="12" fill="`#b91c1c`">Equity 2</text>  
<text x="145" y="272" text-anchor="middle" font-size="13" fill="`#111111`">2% haircut: holds 100</text>  
<rect x="320" y="50" width="110" height="120" fill="none" stroke="`#6b7280`" stroke-dasharray="6 4" />  
<rect x="320" y="170" width="110" height="76" fill="`#9ec5fe`" stroke="`#1d4ed8`" />  
<rect x="320" y="246" width="110" height="4" fill="`#b91c1c`" />  
<text x="375" y="115" text-anchor="middle" font-size="13" fill="`#374151`">Must sell 60</text>  
<text x="375" y="212" text-anchor="middle" font-size="13" fill="`#111111`">Borrowed 38</text>  
<text x="438" y="253" font-size="12" fill="`#b91c1c`">Equity 2</text>  
<text x="375" y="272" text-anchor="middle" font-size="13" fill="`#111111`">5% haircut: holds 40</text>  
<path d="M225 140 L295 140 M285 133 L295 140 L285 147" fill="none" stroke="`#111111`" stroke-width="2" />  
</svg>

If you start at the maximum, equity is unchanged, no new equity arrives and bonds sell at their current market value:

$$
\text{share sold} = 1 - \frac{h_{old}}{h_{new}} = 1 - \frac{2\%}{5\%} = 60\%
$$

#### 4. Why the terms can change: rollover risk

**Rollover risk** is the risk that short-term borrowing comes due and cannot be renewed, or can be renewed only on worse terms. A one-day repo faces this test every day.

```mermaid
flowchart TD
    A[Repo comes due] --> B{Will the lender renew?}
    B -->|Same terms| C[Holdings unchanged]
    B -->|Bigger haircut| D[More equity needed per bond]
    B -->|Higher interest rate| E[Holding the bonds earns less or loses money]
    B -->|No| F[Repay the whole loan now]
    D --> G[Add equity or sell]
    F --> G
    E --> H[Pay the extra cost or sell]
```

The higher-rate branch links to rate inversion: if the daily borrowing rate rises above what the bonds yield, the borrower pays more than it earns.

Lending standards also swing. Haircuts tend to be low in calm periods, which permits high leverage, and higher when lenders become nervous. In 2007–08, one widely cited measure of haircuts on securities built from pooled loans (Gorton and Metrick) rose from near zero to around 45%. In another large part of the repo market, haircuts moved much less, and some lenders simply stopped lending to troubled firms.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

A firm has $8m of equity and borrows as much as a 4% haircut allows. The haircut then rises to 10%.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Starting holdings | $8 / 0.04 = 200$ | Equity must cover 4% of holdings |
| 2. Starting debt | $200 - 8 = 192$ | Balance-sheet identity |
| 3. New maximum holdings | $8 / 0.10 = 80$ | Same equity must now cover 10% |
| 4. Required sale | $200 - 80 = 120$, which is 60% | Excess holdings can no longer be financed |
| 5. Check the debt | $192 - 120 = 72 = 90\% \times 80$ | Remaining loan fits the new haircut |

The alternative to selling is new equity. Keeping all $200m needs $0.10 \times 200 = 20$ million, so the firm would have to find $12m more.

#### Your turn

> [!question] Faded step  
> A fund has $6m of equity at a 3\% haircut, borrowing the maximum. It therefore holds $6/0.03 = 200$ million. The haircut rises to 12%.
>
> Find (a) the new maximum holdings, (b) the share that must be sold, and (c) the new equity needed to sell nothing.

> [!check]- Answer & Why  
> (a) $6 / 0.12 = 50$ million, because the unchanged $6m must now be 12% of holdings.
>
> (b) $(200 - 50)/200 = 75\%$. Shortcut: $1 - 3/12 = 75\%$.
>
> (c) Keeping $200m needs $0.12 \times 200 = 24$ million of equity, so $18m more.
>
> Check: debt falls from 194 to $194 - 150 = 44$, which is 88% of 50.

#### Repair 1: "Good collateral means the loan cannot suddenly dry up"

**This is false.** Collateral reduces what a lender loses if you fail. It does not oblige the lender to lend again tomorrow.

A cautious cash lender may not want to end up owning bonds and having to sell them. Declining to renew is easier. Bear Stearns found that even high-quality collateral was not enough to keep some lenders.

For you, a refusal to lend is like a haircut of 100% from that lender. Unless another lender steps in, the $100m fund must repay $98m, which means selling 98% of its bonds.

#### Repair 2: "AAA-rated assets carry little risk of rare, large losses"

**AAA** is the top grade a credit rating agency gives. It is an opinion about repayment. It does not promise a stable price before maturity or a stable haircut.

- A long-maturity bond can be very likely to repay and still fall sharply when yields rise, because price and yield move in opposite directions.
- In 2007–08, many AAA-rated securities backed by mortgages lost substantial market value and became much harder to borrow against.

Rare but severe events (often called *tail risk*) therefore remain, and leverage magnifies them.

#### Repair 3: "A hedge removes the risk"

A hedge offsets **particular price changes**. It does not fix your haircut, renew your loan or guarantee that cash arrives when you need it.

In September 2022, many UK pension-related funds used repo and other contracts to hedge the effect of interest rates on future pension promises. UK government bond yields jumped by more than 100 basis points within days. The value of the pension promises fell too, which helped the schemes on paper. But the funds faced immediate calls for cash and collateral, while that benefit produced no cash. Many sold bonds, and the Bank of England stepped in to buy them temporarily. This is a gain–loss timing mismatch with leverage attached.

#### Repair 4: "Short of cash is one problem, insolvent is another"

The definitions differ: you are **illiquid** when you cannot raise cash in time, and **insolvent** when your debts exceed your assets. During a panic, however, raising cash may require a forced sale below market value.

Take the $100m fund with $2m equity facing a 5% haircut. Suppose each sale fetches a fixed discount below the earlier market value:

| Discount | Holdings that must be sold | Equity left |
| --- | --- | --- |
| 0% | $60m | $2m |
| 1% | $75m | $1.25m |
| 2% | $100m | $0 |

A discount makes the required sale larger, because each sale raises less cash and also uses up equity. At 2%, a problem that began as a cash shortage has consumed all the equity. A firm with a thick equity cushion could survive the same sale, so the two problems are distinct but **not safely separable** when equity is thin.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> The collateral is a high-quality government bond and its price has not changed. In three or four sentences, explain how the borrower can still be in serious trouble tomorrow.

> [!check]- Answer & Why  
> A strong answer links these steps:
>
> 1. The loan expires tomorrow, so the lender can choose new terms or decline.
> 2. A higher haircut raises the equity needed for each bond held.
> 3. Without new equity, holdings above $E/h$ must be sold to repay debt.
>
> The key point is that the trouble comes from the **short term of the funding**. It needs no change in the bond's price or repayment prospects.

> [!question] 2. Apply it to a new case  
> A fund has $10m of equity and $250m of bonds, financed in repo at a 4% haircut. The bonds have a modified duration of 4. In one day, their yield rises by 0.25 percentage points **and** the haircut rises to 6%.
>
> (a) How much must be sold, using the first-order price-change rule and assuming sales at the new market price?
>
> (b) Now suppose a hedge had offset the whole price loss and paid that cash immediately, with the cash used to repay debt. How much must be sold?

> [!check]- Answer & Why  
> **(a)** The price change is about $-4 \times 0.25\% = -1\%$, a loss of $2.5m.
>
> - Bonds are now worth $247.5m and equity is $7.5m.
> - Maximum holdings are $7.5 / 0.06 = 125$ million.
> - The sale is $247.5 - 125 = 122.5$ million, about **49.5%** of the holdings.
>
> Two effects add up. At the old 4% haircut, the price loss alone would have required selling $60m (maximum holdings of $187.5m). The higher haircut requires another $62.5m.
>
> **(b)** Equity stays at $10m, so maximum holdings are $10 / 0.06 \approx 166.7$ million. The sale is $247.5 - 166.7 \approx$ **$80.8m**.
>
> The hedge protected equity and reduced the sale. It did nothing about the higher haircut.

### Retention Anchors

**Core primitives**

- **Repo:** sell an asset now and promise to buy it back; in effect, a secured loan.
- **Haircut:** $h = (\text{collateral value} - \text{cash lent}) / \text{collateral value}$.
- **Maximum leverage:** $1/h$.
- **Rollover risk:** maturing debt is not renewed, or is renewed on worse terms.

**Causal edges**

- Haircut rises → more equity needed per asset → add equity or sell.
- Price falls → equity shrinks → maximum holdings shrink.
- Forced sale at a discount → equity shrinks further → a cash shortage can become insolvency.

**Boundary conditions**

- The shortcut $1 - h_{old}/h_{new}$ applies only if you start at maximum leverage, equity is unchanged, no new equity arrives and sales occur at market value.
- If you are below the maximum, compare your holdings with $E/h_{new}$. No sale is required if holdings are already at or below it.
- Longer-term funding delays the renewal test but does not by itself remove price risk, and contracts may still allow calls for more collateral.

**Carry forward:** this unit followed one borrower with a given sale price. Next, consider what happens when many borrowers have to sell the same assets at once.
