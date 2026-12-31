## Runs Without Tellers: Repo and Money Funds

### Advance Organizer

**Where you are.** You have seen why a healthy bank can be run: its lenders can leave faster than it can turn assets into cash at full value. This unit applies the same logic to two places with no counter and no queue.

**What you already have:**

- **Repo** is a short loan secured by an asset. The **haircut** is the share of the asset's value the lender will *not* lend against, so a 5% haircut on a $100 bond gets you $95.
- **The fire-sale threshold** is the point where withdrawals exceed what can be raised without selling assets at a discount, and the losses from selling start eating equity.

**Problem this solves.** Given a firm with no depositors, you should be able to say whether it can be run, how much cash the run demands, and whether it survives.

> [!question] Entry Prediction  
> A firm owns $100 of bonds, funded by a $95 overnight repo loan (5% haircut) and $5 of its own money. It has no spare cash. Tomorrow the lender is willing to keep lending, but at a 10% haircut.
>
> Has anything been "withdrawn"? Does the firm have to do anything? Commit to an answer before opening.

> [!check]- Answer & Why  
> Yes, $5 has been withdrawn. The firm must repay yesterday's $95 but can re-borrow only $90 against the same bonds. The missing $5 has the same effect as a depositor taking out $5, even though the lender never "left". The firm must find cash today, and here that means selling bonds.

### Concrete-to-Abstract Model

#### Two cases from 2008

**Bear Stearns, March 2008.** Bear was an investment bank (a firm that trades and underwrites securities) and did not live on ordinary household deposits. It relied heavily on short-term borrowing from institutions. Over about four days, lenders pulled back and clients withdrew balances, and its cash pool fell from roughly $18 billion to about $2 billion. It agreed to be sold within days.

**Reserve Primary Fund, September 2008.** A **money market fund** pools investors' cash and buys very short-term debt. Each share is meant to stay worth $1.00, so investors treat it much like a bank account, but it carried no deposit insurance.

This fund held about $785 million of short-term IOUs from Lehman Brothers, a little over 1\% of its assets. Lehman filed for bankruptcy on 15 September. Investors rushed to hand back shares, and on 16 September the fund said a share was worth $0.97. This is called **breaking the buck**. Investors then pulled roughly $300 billion from similar funds within about a week.

#### Three new names for one mechanism

- A **wholesale funding run** happens when large institutional lenders, holding short-term claims, stop renewing them or demand much tougher terms.
- A **haircut run** is a wholesale run through repo: lenders raise haircuts, so the same collateral raises less cash. Refusing to renew at all works like a 100% haircut.
- **Money market fund redemptions** are investors handing shares back for cash. In a run they arrive together, and the fund must use up cash, sell assets, or stop buying new debt.

|  | Bank deposit run | Repo haircut run | Money fund redemption run |
| --- | --- | --- | --- |
| Who provides the money | Depositors | Institutions lending against collateral | Fund shareholders |
| How they pull out | Withdraw | Raise the haircut or refuse to renew | Redeem shares |
| Why go early | Cash is paid first come, first served | Avoid being left to sell falling collateral | Get $1.00 before the price is cut |

A repo lender has collateral, so why run? If the borrower fails, the lender is left holding bonds it may have to sell into a falling market. Refusing tonight's renewal is cheaper than finding that out.

#### The loop

```mermaid
flowchart TD
    A["Doubt about what the collateral is worth"] --> B["Repo lenders raise haircuts or refuse to renew"]
    B --> C["Borrower has a cash gap"]
    C --> D["Forced sale of bonds"]
    D --> E["Price falls"]
    E --> F["Borrower equity shrinks"]
    E --> A
    F --> A
    M["Money fund investors redeem"] --> N["Fund stops renewing short-term IOUs it holds"]
    N --> G["Companies and banks that issued them have a cash gap"]
    G --> D
```

#### The invariant

> A run is possible when **funding can leave faster than assets can be turned into cash at full value**, and **leaving early pays**. Deposits are one example of such funding, not the definition.

With prices unchanged, the cash a haircut rise demands is

$$
\text{Cash demanded} = (h_{\text{new}} - h_{\text{old}}) \times V
$$

where $h$ is the haircut and $V$ is the collateral value. In the prediction: $(0.10 - 0.05) \times 100 = 5$.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a haircut run on Harbor Securities

Harbor is a made-up firm. All amounts are in millions.

| Assets |  | Liabilities and equity |  |
| --- | --- | --- | --- |
| 100 bonds at $1.00 | $100 | Overnight repo (5% haircut) | $95 |
| Cash | $3 | Equity | $8 |
| **Total** | **$103** | **Total** | **$103** |

Assume every bond would repay in full if held to maturity.

**Step 1: find the cash gap.** The haircut rises to 10%.  
Harbor can now borrow $0.90 \times 100 = 90$, but owes 95. The gap is $5. Cash covers $3, leaving **$2**.

*Why:* the old loan is due in full, while the new loan depends on the new haircut.

**Step 2: find the sale needed if the price held at $1.00.**  
Selling $1 of bonds brings in $1 but removes $0.90 of borrowing power. The net gain is only $0.10, the haircut.

$$
\text{Bonds to sell} = \frac{2}{0.10} = 20
$$

*Why it matters:* a $2 hole forces a $20 sale. High leverage turns small gaps into large sales.

**Step 3: add the fire-sale price.** Selling pushes the price to $0.96, for sold and unsold bonds alike. Let $k$ be the number sold. Sale proceeds plus new borrowing, plus the $3 cash, must repay $95:

$$
0.96k + 0.90 \times 0.96 \times (100 - k) + 3 = 95
$$

Solving gives $k = 58\tfrac{1}{3}$.

*Why so much larger:* the lower price also shrinks what the *unsold* bonds can borrow.

**Step 4: check solvency.**

| After round 1 | Amount |
| --- | --- |
| Bonds: $41\tfrac{2}{3} \times 0.96$ | $40 |
| Repo: $0.90 \times 40$ | $36 |
| Cash | $0 |
| Equity | $4 |

Harbor is still solvent, but it has lost half its equity and all its cash.

#### Your turn: round 2

> [!question] Faded step  
> Lenders see falling prices and raise the haircut to **20%**. The bond price drops to **$0.84**. Harbor holds $41\tfrac{2}{3}$ bonds, owes $36 and has no cash.
>
> 1. How much can it borrow now, and what is the gap?
> 2. Can selling bonds close the gap?
> 3. Is Harbor illiquid, insolvent, or both?

> [!check]- Answer & Why
>
> 1. The bonds are worth $41\tfrac{2}{3} \times 0.84 = 35$. New borrowing is $0.80 \times 35 = 28$, so the gap is $36 - 28 = 8$.
> 2. No. Selling **every** bond raises only $35 against $36 owed.
> 3. Both. It cannot pay today (illiquid), and its assets are now worth less than its debt (equity is $-1$, insolvent).
>
> **Why:** at the start, patient holding would have produced $100 of bond repayments plus $3 of cash against $95 of debt. No bond defaulted. Forced selling at low prices turned a funding problem into a permanent loss. During a panic, you cannot judge solvency without asking what prices the run will force.

#### Why a money fund's early leavers hurt the rest

A toy fund has 100 shares. It holds $98.80 of good assets and $1.20 of IOUs that have just become worthless. A share is truly worth $0.988, but the fund has not yet cut the price from $1.00. Assume good assets can be turned into cash at full value.

If $X$ shares are redeemed at $1.00, each remaining share is worth:

$$
\frac{98.8 - X}{100 - X}
$$

| Shares redeemed | Value of each remaining share |
| --- | --- |
| 0 | $0.988 |
| 20 | $0.985 |
| 60 | $0.970 |

Each leaver takes $1.00 for something worth less, so the **whole $1.20 loss stays with fewer people**. That is why leaving early pays.

> [!question] Faded step  
> What is each remaining share worth after 80 redemptions? What changes if the fund must sell good assets below full value to pay them?

> [!check]- Answer & Why  
> $\frac{98.8 - 80}{100 - 80} = \frac{18.8}{20} = 0.94$, so $0.94.
>
> With discounted sales it is lower still, because stayers bear the sale losses on top of the $1.20. The reward for leaving first grows, which gives still more investors a reason to redeem.

#### Misconception repair

**"Only deposit-taking banks can suffer runs."** False. Bear faced a wholesale run, Harbor a haircut run, and the Reserve fund a redemption run. None needs a teller. Each has short-term money that can leave before the assets can safely become cash.

**"AAA collateral is safe to borrow against."** A AAA rating is an opinion that default loss is very unlikely. It does not promise a stable price or a stable haircut. Some AAA slices of securitized loan pools take their losses mainly in crises, exactly when lenders are most nervous. Economists Gorton and Metrick found that average haircuts on a set of securitized bonds in one part of the repo market rose from about zero in early 2007 to about 45% in late 2008.

Not every repo market behaved this way. Where a middle agent held the collateral, haircuts moved much less, and troubled firms such as Lehman tended to lose lenders outright. Look for **both** higher haircuts and refusal to renew.

**"A hedged firm is protected."** A swap can offset losses caused by interest-rate changes. It does not force a repo lender to renew, hold a haircut steady, or stop a credit spread from widening.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "Our lender has good collateral from us, so it has no reason to run, and we have no depositors anyway." Explain in three or four sentences why this is wrong.

> [!check]- Answer & Why  
> A strong answer links these steps:
>
> - Collateral protects the lender only to the extent it can be sold for enough.
> - When its value is uncertain, the lender is safer raising the haircut or not renewing.
> - Either action creates a cash gap for the borrower, just as a withdrawal would.
> - Filling the gap by selling can push prices down, giving lenders more reason to pull back.
>
> Deposits are not required. Short-term funding and a reward for leaving early are what matter.

> [!question] 2. Apply it to a new firm  
> Quarry Capital holds 200 AAA-rated bonds priced at $1.00, plus $6 cash. It owes $190 in overnight repo (5% haircut). Its interest-rate risk is fully hedged with a swap. The haircut rises to 10%.
>
> a. How many bonds must it sell if the price holds at $1.00?  
> b. How many if the price of all its bonds falls to $0.96 because of fire selling?  
> c. What is its equity after (b)? Does the rating or the hedge stop the run? Assume the price fall comes from selling pressure, not from a change in benchmark interest rates.

> [!check]- Answer & Why  
> **a.** New borrowing is $0.90 \times 200 = 180$, so the gap is 10. Cash covers 6, leaving 4. Sell $\frac{4}{0.10} = 40$ bonds. You divide by the haircut because each $1 sold adds only $0.10 net.
>
> **b.** Solve $0.96k + 0.90 \times 0.96 \times (200 - k) + 6 = 190$. This gives $k \approx 117$ bonds, more than half the portfolio.
>
> **c.** Starting equity is $206 - 190 = 16$. The 4% price fall costs $200 \times 0.04 = 8$, leaving **$8**. Neither the rating nor the hedge stops it. The rating does not control the haircut, and the swap covers benchmark-rate moves, not fire-sale discounts or lost funding. Quarry survives this round with half its equity gone.

> [!question] 3. Trace a new path  
> A lender to car buyers has no deposits and no repo. It funds five-year car loans by issuing 30-day IOUs, mostly bought by money funds. Those funds suddenly face heavy redemptions. Can the car lender be run even if every borrower is paying on time?

> [!check]- Answer & Why  
> Yes. The funds need cash, so they stop buying new IOUs when the old ones mature. The car lender must repay within 30 days, while its loans return cash over five years. It must use spare cash, find another lender, or sell loans, possibly at a discount.
>
> **Why:** on-time borrowers do not make cash arrive early. If forced sales lose more than its equity, illiquidity becomes insolvency.

### Retention Anchors

**Core primitives**

- **Wholesale funding run:** institutions stop renewing short-term money or toughen its terms.
- **Haircut run:** a higher haircut acts as a withdrawal.
- **Money market fund redemptions:** shareholders leave together, and the fund stops supplying money to others.

**Causal edges**

- Doubt → higher haircut → cash gap → forced sale → lower price → more doubt.
- Redeeming at $1.00 when a share is worth less → loss concentrates on stayers → more redemptions.
- Fund redemptions → less buying of short-term IOUs → issuers face their own cash gap.

**Boundary conditions**

- Funding locked in until the assets repay cannot run in this way.
- Assets that can quickly be sold at full value can meet withdrawals without fire-sale losses. This does not repair losses that already exist.
- A money fund share price that moves with asset values weakens the reward for leaving early. It does not remove it if paying leavers imposes sale costs on stayers.
- A haircut rise need not cause failure. Survival depends on spare cash, sale prices and equity.

**Next:** what can interrupt this loop, and where those interruptions fail.
