## Leverage: Why Small Losses Become Ruin

### Advance Organizer

**Goal.** Given a balance sheet you have never seen, work out how hard an asset loss hits the owners, and state the exact loss that wipes them out.

**What you already have**

- From *Balance Sheets and the Equity Cushion*: equity is what is left after subtracting liabilities (debts) from assets (what the firm owns).
- From *The Bank That Bought Safe Bonds* and *One Skeleton, Three Wrecks*: safe-looking holdings can still sink a firm, and different failures can share one structure. This unit puts a number on one part of that structure.

**When to use this procedure.** Use it whenever something is bought partly with borrowed money and its value can fall: a bank, an investment fund, a company or a house.

> [!question] Entry Prediction  
> A bank has $100 of assets and owes $96, so its equity is $4. Its assets lose 3% of their value. By what percentage does its equity fall: about 3%, about 4%, or about 75%? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **About 75%.** A 3% fall on $100 is $3. The bank still owes $96, so the whole $3 comes out of the $4 of equity, and $3/4 = 75\%$.
>
> The tempting answer, 3%, measures the loss against the **assets**. The owners feel it against their **equity**, which is far smaller.

### Conceptual Why + Worked Example

#### Start concrete: same loss, two cushions

Two firms each own $100 of assets. Thick borrowed $80 and Thin borrowed $96. Each then loses $5.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![Two equal blocks each lose the same slice. The block on a thick cushion leaves it dented; the block on a thin cushion crushes it completely.](Attachments/ch04_it01_v1.jpg)
*Same assets, same loss: the thickness of the equity cushion decides who survives.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

In the picture, the block stands for assets, the cushion for equity and the slice for the loss. The analogy has limits. Debt is not drawn (it is the part of the assets that equity does not cover), and real equity is not a physical layer. It is a subtraction: assets minus debts.

|  | Thick | Thin |
| --- | --- | --- |
| Assets before | $100 | $100 |
| Debts owed | $80 | $96 |
| Equity before | $20 | $4 |
| Assets after losing $5 | $95 | $95 |
| Equity after | $15 | −$1 |
| Change in equity | −25% | −125% |

Thin's assets are now worth $1 less than it owes.

#### Three names for what you just saw

The **leverage ratio** $L$ is assets divided by equity: how many dollars of assets stand on each dollar of the owners' money.

$$
L = \frac{A}{E}
$$

Thick has $L = 100/20 = 5$. Thin has $L = 100/4 = 25$. Some sources use "leverage" for debts divided by equity, so check which is meant. Here it is always $A/E$.

**Loss magnification** means a small percentage loss on assets becomes a larger percentage loss on equity.

**Insolvency** means assets are worth less than liabilities, so equity is below zero. A firm that is *solvent* has assets worth more than its debts.

#### Why the rule works

Let assets lose a fraction $f$ (for 3%, $f = 0.03$). Call the debts $D$.

1. The dollar loss is $fA$. *Why: $f$ is measured against total assets.*
2. New equity is $E' = A(1-f) - D = E - fA$. *Why: lenders are still owed the full $D$, so equity absorbs every dollar.*
3. The fraction of equity lost is $\dfrac{fA}{E}$. *Why: owners compare the loss with what they had.*
4. Since $A/E = L$:

$$
\boxed{\text{fraction of equity lost} = L \times f}
$$

Equity is wiped out when $L \times f = 1$. Solving for $f$:

$$
\boxed{f^* = \frac{1}{L} = \frac{E}{A}}
$$

Here $f^*$ is the **wipe-out loss**. Any larger loss means insolvency.

```mermaid
flowchart TD
    A["Assets lose fraction f"] --> B["Debts owed stay the same"]
    B --> C["Equity absorbs the whole dollar loss"]
    C --> D["Equity falls by fraction L times f"]
    D -->|"f below 1/L"| E["Solvent, but leverage is now higher"]
    D -->|"f equals 1/L"| F["Equity is exactly zero"]
    D -->|"f above 1/L"| G["Insolvent: assets worth less than debts"]
```

| Leverage ratio $L$ | 2 | 5 | 10 | 25 | 33⅓ |
| --- | --- | --- | --- | --- | --- |
| Wipe-out loss $f^*$ | 50% | 20% | 10% | 4% | 3% |

So "a 3% fall" has no size until you know $L$. At $L = 2$ it costs 6% of equity. At $L = 33⅓$ it costs all of it. Lehman Brothers, the US investment bank that failed in 2008, reported about $691 billion of assets on about $22.5 billion of equity at the end of its 2007 financial year. That is $L \approx 31$, and $f^* \approx 3.3\%$.

#### Worked example: a rate shock

A bank has $500 million of assets: $200 million of bonds with modified duration 6, and $300 million of loans whose value we hold unchanged. It owes $460 million. Interest rates rise 1.5 percentage points (150 basis points).

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Equity | $500 - 460 = 40$ million | Balance-sheet identity |
| 2. Leverage | $500/40 = 12.5$ | Sets the multiplier |
| 3. Bond price fall | $6 \times 1.5\% = 9\%$ | First-order price-change rule |
| 4. Dollar loss | $9\% \times 200 = 18$ million | Only the bonds moved |
| 5. Asset loss fraction | $f = 18/500 = 3.6\%$ | Divide by **total** assets |
| 6. Equity loss | $12.5 \times 3.6\% = 45\%$ | Magnification |
| 7. Check | $18/40 = 45\%$ | Same answer in dollars |
| 8. Wipe-out loss | $1/12.5 = 8\%$, or $40 million | The exact limit |
| 9. In rate terms | Bonds must fall $40/200 = 20\%$, so rates rise about $20/6 \approx 3.3$ points | Run steps 3 to 5 backwards |

Step 9 is rough, because a move that large needs the convexity correction.

**What is left afterwards.** Assets are $482 million and equity is $22 million, so $L$ has jumped to about 21.9. The wipe-out loss has shrunk from 8% to about 4.6%. One loss leaves the firm more fragile for the next.

#### "But the assets are high quality"

A *credit rating* is an agency's grade of how likely a borrower is to pay as promised, and AAA is the top grade. It does not promise that the market price will hold.

- **Rate risk remains.** A bond certain to repay still falls in price when rates rise, as in step 3.
- **The grade can be wrong.** In 2007–2009, many AAA-rated securities built from US home loans lost large parts of their value. A top grade did not mean low *tail risk*, the chance of a rare, very large loss.

Silicon Valley Bank is a real case of the safe-bonds pattern. At the end of 2022 it had about $212 billion of assets and $16 billion of equity, so $L \approx 13$. One large group of its bonds, mostly backed by the US government or its agencies, had a market value about $15 billion below the amount shown on its published balance sheet. That is about 7% of assets, or more than 90% of equity. (This rough reading ignores taxes and any change in the value of what the bank owed.) The bank failed in March 2023 after a run.

### Faded Example

> [!question] Fill in steps 2 to 6  
> A lender has $250 million of assets: $100 million of bonds with modified duration 5, and $150 million of other assets held unchanged. It owes $240 million. Rates rise 1.2 percentage points.
>
> 1. Equity $= 250 - 240 = 10$ million.
> 2. Leverage ratio $=$ ____
> 3. Dollar loss on the bonds $=$ ____
> 4. $f =$ ____, so equity falls by ____
> 5. Wipe-out loss $=$ ____, which needs a rate rise of about ____
> 6. Leverage ratio after the 1.2-point rise $=$ ____

> [!check]- Answer & Why  
> 2. $250/10 = 25$. Each dollar of equity carries $25 of assets.  
> 3. $5 \times 1.2\% = 6\%$, and 6% of $100 million is $6 million.  
> 4. $f = 6/250 = 2.4\%$. Equity falls $25 \times 2.4\% = 60\%$. Using 6% for $f$ would wrongly give 150%, because 6% is the loss on the bonds alone.  
> 5. $f^* = 1/25 = 4\%$, or $10 million. The bonds would have to fall 10\%, so rates would rise about $10/5 = 2$ points (first-order estimate).  
> 6. Assets are $244 million and equity is $4 million, so $L = 61$. A further loss of only about 1.6% of assets would wipe it out.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The value of what is owed also changes | The rule assumed $D$ is fixed | Recompute assets minus liabilities directly; the next unit takes this up |
| Large rate move | The duration estimate of $f$ drifts | Apply convexity; with negative convexity the simple rule can understate the loss |
| $L \times f$ exceeds 100% | Owners of a company normally cannot lose more than their equity | Read the excess as the shortfall facing lenders |
| Assets rise | Nothing breaks: gains are magnified too | This is why firms borrow |

#### A hedge shrinks $f$, not $L$

Suppose an offsetting position cuts a loss from 8% of assets to 1%. At $L = 25$, equity still falls 25%. The hedge can also gain less than expected, or pay later than the loss must be met, as with a margin call.

Long-Term Capital Management, an investment fund, began 1998 with about $4.7 billion of equity and about $129 billion of assets, so $L \approx 27$. Many of its positions were designed to offset each other. It still lost most of its equity that year and needed a rescue organized among its lenders.

#### Running out of cash and running out of equity

A firm with assets of $100 and debts of $92 is solvent, with $8 of equity. A bank run demands $40 now. A rushed sale fetches 20% below the calm-market price.

- To raise $40, it must give up assets worth $40/0.8 = 50$.
- Remaining assets are $50 and remaining debts are $92 - 40 = 52$.
- Equity is now **−$2**.

The cash shortage created the insolvency. In a panic you cannot judge "only illiquid" (short of cash) apart from "insolvent" using calm-market prices. Also ask what must be sold, and at what price.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A bank holds $60 million of cash, $240 million of bonds with modified duration 7 and $300 million of loans (value held unchanged). It owes $570 million. Rates rise 80 basis points. A director says, "Under one percentage point is minor."
>
> Find the leverage ratio, $f$, the percentage fall in equity, the wipe-out loss in dollars and percent, and the approximate rate rise that causes it.

> [!check]- Answer & Why
>
> - **Equity:** assets are $600 million, so equity is $600 - 570 = 30$ million.
> - **Leverage:** $L = 600/30 = 20$.
> - **Loss:** $7 \times 0.8\% = 5.6\%$ of $240 million, which is $13.44 million.
> - **Asset loss fraction:** $f = 13.44/600 = 2.24\%$.
> - **Equity fall:** $20 \times 2.24\% = 44.8\%$.
> - **Wipe-out:** $f^* = 1/20 = 5\%$, or $30 million.
> - **Rate rise:** bonds must fall $30/240 = 12.5\%$, so rates rise about $12.5/7 \approx 1.8$ points. For ordinary bonds with no early-repayment rights, convexity means the true figure is somewhat higher.
>
> The director is wrong: a move under one point removes almost half the equity.

> [!question] Transfer: "AAA and hedged"  
> A fund has $50 billion of assets, all AAA-rated, and owes $48 billion. Its manager says it is safe because it is hedged. In one month the assets lose $3 billion and the hedge gains $2.2 billion.
>
> (a) How much equity is lost? (b) What if the hedge gains only $0.8 billion? (c) In case (a), what could still sink the fund if the hedge pays in three months but lenders want cash today?

> [!check]- Answer & Why  
> Equity is $2 billion and $L = 25$, so the wipe-out loss is 4\%, or $2 billion.
>
> **(a)** The net loss is $0.8 billion, so $f = 1.6\%$ and equity falls $25 \times 1.6\% = 40\%$. The hedge saved the fund from a 150% hit, but did not remove the risk.
>
> **(b)** The net loss is $2.2 billion, so $f = 4.4\%$ and equity falls 110\%. The fund is insolvent by $0.2 billion, despite the hedge and the ratings.
>
> **(c)** A gain–loss timing mismatch. The fund may be forced to sell assets at low prices before the hedge pays. That adds to the loss and can push $f$ past 4%.

### Retention Anchors

**Decision triggers**

- You hear "assets fell only $x$%": ask for $L$ before judging the size.
- You see a balance sheet: compute $E$, then $L = A/E$, then $f^* = E/A$.
- You hear "rates rose": convert to a dollar loss with duration, then divide by total assets.

**Invariants** (with debts fixed)

- Fraction of equity lost $= L \times f$.
- Wipe-out loss $= 1/L$.
- After a loss that leaves the firm solvent, its leverage ratio is higher (if it had any debt and nothing else changed).

**Error traps**

- Using the loss on one holding as $f$.
- Treating AAA as "cannot fall far in price".
- Treating "hedged" as $f = 0$.
- Treating a cash shortage in a panic as separate from solvency.
