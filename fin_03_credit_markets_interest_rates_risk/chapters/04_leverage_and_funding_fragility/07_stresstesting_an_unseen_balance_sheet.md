## Stress-Testing an Unseen Balance Sheet

### Advance Organizer

In March 2023, Silicon Valley Bank held a large stock of bonds from very dependable borrowers. Rates had risen, those bonds were worth much less than the bank had paid, and on a single day depositors tried to withdraw about $42 billion. The bank was closed the next morning.

**Goal.** Given a balance sheet you have never seen and a shock, work out three numbers: **equity after the shock**, **leverage after the shock** and the **cash shortfall**. Then say what you assumed.

**What you already have**

- **Hidden losses:** an account can show a bond at book value while its market value is much lower.
- **Sticky vs flighty money:** some funding stays through bad news, and some leaves at once.
- **Deleveraging spiral:** forced sales push prices down, which can force more sales.

This unit joins the duration gap (how rate shocks reach equity) to repo and haircuts (how borrowing against assets can demand cash). It is the same skeleton you saw behind the three wrecks, now run as a calculation.

**Two new terms**

A **stress scenario** is a written-down "what if" with four settings: the shock, the time window, who takes money out, and what a rushed sale costs. It is not a forecast and says nothing about how likely the event is.

**Liquid buffer vs runnable funding** is a comparison made inside that time window.

- The *liquid buffer* is the cash you can actually get: cash on hand, plus assets not already pledged to a lender that can be sold in time, counted at their price *after* the shock and the sale discount.
- *Runnable funding* is money that can leave within the window, such as large uninsured deposits or repo loans that must be renewed daily.

**Use this procedure** whenever a firm owns things whose value can move and owes money that can be called back.

> [!question] Entry Prediction  
> Harbor Bank (invented, $ millions) faces a 2 percentage point rise in all interest rates.
>
| Assets | Value | Modified duration | Funding and equity | Value |
| --- | --- | --- | --- | --- |
| Cash | 8 | 0 | Insured deposits | 41 |
| Government bonds | 32 | 5 | Uninsured deposits | 50 |
| Loans | 60 | 2 | Equity | 9 |
| **Total** | **100** |  | **Total** | **100** |
>
> A manager says: "After the rate rise our equity is still positive, so we are safe." What could be wrong with that?

> [!check]- Answer & Why  
> Positive equity answers only one question: **are the assets worth more than the debts?** It does not answer the other: **can the bank pay the people asking for money this week?**
>
> The 50 of uninsured deposits can leave in days, while 60 of the assets are loans that cannot quickly be turned into cash. Surviving the rate test does not show that the bank survives withdrawals. You must run both tests, then check how one damages the other.

### Conceptual Why + Worked Example

#### Why the order matters

The shock changes **values** first. Values set equity, and they also set how much cash your bonds can raise. Lenders and depositors then ask for **cash**. If the buffer is too small, you sell in a hurry, and the discount takes another bite out of **equity**. Illiquidity (not enough cash now) and insolvency (assets worth less than debts) feed each other.

```mermaid
flowchart TD
    S["Stress scenario"] --> V["Asset values fall"]
    V --> E["Equity falls, leverage rises"]
    S --> D["Cash demand: withdrawals and margin calls"]
    E -->|"lenders and depositors lose confidence"| D
    D --> C{"Liquid buffer covers demand?"}
    C -->|"yes"| Y["Pay, then book any sale discount"]
    C -->|"no"| F["Forced sale of hard-to-sell assets"]
    Y --> E
    F -->|"sale discount"| E
    F -->|"price impact"| V
    F -->|"same assets repriced"| O["Other holders lose equity: contagion"]
```

#### Step 0: Write the scenario before calculating

*Why:* a verdict means nothing without its conditions, and writing them first stops you from choosing friendly assumptions after seeing the answer.

- Rates rise 2 percentage points at every maturity (a parallel shift).
- The window is one week.
- 80% of uninsured deposits leave, and insured deposits stay.
- Bonds sell at 5% below their new market price.
- Loans raise no cash in the normal course of the week. A rushed loan sale would cost 40%.
- Deposit values do not change with rates (a cautious simplification).

#### Step 1: Shock the values

Use the first-order price-change rule on each asset:

$$
\Delta P \approx -D_{mod}\times\Delta y\times P
$$

- Bonds: $5 \times 0.02 \times 32 = 3.2$ lost, leaving **28.8**.
- Loans: $2 \times 0.02 \times 60 = 2.4$ lost, leaving **57.6**.
- Cash: unchanged at **8**.

*Why loans too:* a fixed-rate loan that cannot be traded still loses economic value when new loans pay more.

#### Step 2: Solvency reading

Equity is what is left over, and leverage is assets divided by equity.

|  | Before | After |
| --- | --- | --- |
| Assets | 100 | 94.4 |
| Liabilities | 91 | 91 |
| Equity | 9 | **3.4** |
| Leverage | 11.1× | **27.8×** |

*Why both numbers:* equity says the bank is still solvent, and leverage says how little room is left. If these assets sit at amortized cost, the accounts may still show equity of 9.

#### Step 3: Cash demand and liquid buffer

- Demand: $80\% \times 50 = 40$.
- Buffer: $8 + 28.8 \times (1-0.05) = 8 + 27.36 = 35.36$.
- Shortfall: $40 - 35.36 = \mathbf{4.64}$.

*Why loans are left out:* owning something valuable is not the same as being able to spend it this week.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 130" width="100%" role="img" aria-label="Harbor Bank liquid buffer of 35.36 compared with cash demand of 40, leaving a gap of 4.64" font-family="sans-serif" font-size="13">  
<text x="0" y="16" fill="currentColor" font-weight="bold">One week, USD millions (svg_diagram)</text>  
<text x="0" y="60" fill="currentColor">Liquid buffer</text>  
<rect x="130" y="42" width="64" height="28" fill="`#1f776d`" />  
<rect x="194" y="42" width="218.9" height="28" fill="`#376482`" />  
<rect x="412.9" y="42" width="37.1" height="28" fill="none" stroke="`#e63946`" stroke-width="2" stroke-dasharray="4 3" />  
<text x="162" y="61" text-anchor="middle" fill="`#ffffff`">cash 8</text>  
<text x="303" y="61" text-anchor="middle" fill="`#ffffff`">bonds 27.36</text>  
<text x="431" y="36" text-anchor="middle" fill="`#e63946`">gap 4.64</text>  
<text x="0" y="110" fill="currentColor">Cash demand</text>  
<rect x="130" y="92" width="320" height="28" fill="`#8a430f`" />  
<text x="290" y="111" text-anchor="middle" fill="`#ffffff`">deposits leaving 40</text>  
</svg>

#### Step 4: Feed the forced sales back into equity

To raise cash $C$ by selling at a discount $d$, you must give up $C/(1-d)$ of value, so the extra loss is $C \times d/(1-d)$.

1. Selling all the bonds costs $28.8 \times 0.05 = 1.44$. Equity falls to **1.96**.
2. Raising the last 4.64 from loans means giving up $4.64/0.6 = 7.73$ of value, a loss of **3.09**.
3. Final equity is $1.96 - 3.09 = \mathbf{-1.13}$.

*Why this step decides the case:* the bank was solvent after the rate shock. The run forced sales, and the sales made it **insolvent**. During a panic you cannot judge cash and solvency separately.

#### Step 5: Trace contagion and state the verdict

Suppose Harbor's selling pushes those bond prices down a further 2%. Another bank holding 200 of them loses 4 without doing anything. Its depositors may then start asking the same questions.

**Verdict:** under this scenario Harbor passes the first solvency reading, has a cash shortfall of 4.64, and ends with equity of −1.13 if it sells loans to close the gap.

**How sensitive is it?** If only 50% of uninsured deposits leave, demand is 25. The bank needs 17 from bonds, loses about 0.89 on the sale and keeps equity of about **2.51**. The buffer runs out once withdrawals pass $35.36/50 \approx 71\%$. The withdrawal assumption changes the verdict, so it must be stated.

### Faded Example: A Leveraged Public Pool

In 1994 the Orange County Investment Pool held roughly $7.5 billion from local public bodies, borrowed about $13 billion through repo and owned about $20.5 billion of assets. Many holdings were notes from U.S. government-linked agencies. These were very dependable payers, yet the notes could still fall sharply in price. **Confidence that you will be repaid at maturity does not protect today's market value or your funding.**

The figures below are rounded and simplified for teaching. The cash, pledged split, haircuts, withdrawal request and sale discount are assumed.

| Assets ($ billions) | Before | Funding and equity | Before |
| --- | --- | --- | --- |
| Cash | 0.5 | Repo borrowing | 13.0 |
| Bonds pledged to repo lenders | 13.7 | Participants' money (equity) | 7.5 |
| Bonds not pledged | 6.3 |  |  |
| **Total** | **20.5** | **Total** | **20.5** |

**Scenario:** rates rise 3 percentage points. Bond modified duration is 2.7. Lenders renew only at a 10% haircut (previously about 5%). Participants ask for $5 billion back. Unpledged bonds sell at 3% below the new price.

**Done for you:** each bond falls about $2.7 \times 3\% = 8.1\%$. Pledged bonds become **12.59** and unpledged bonds become **5.79**.

> [!question] Fill the missing steps
>
> 1. Find post-shock equity and leverage.
> 2. How much will lenders now lend, and how large is the margin call?
> 3. Find total cash demand, the liquid buffer and the shortfall.
> 4. Participants' money is "equity". Why does it still belong in runnable funding?

> [!check]- Answer & Why  
> **1.** Assets are $0.5+12.59+5.79=18.88$. Equity is $18.88-13=\mathbf{5.88}$, a loss of 1.62. Leverage is $18.88/5.88\approx\mathbf{3.2\times}$, up from 2.7×.
>
> **2.** Lenders will lend $90\% \times 12.59 = 11.33$. The margin call is $13-11.33=\mathbf{1.67}$. Lower prices and the higher haircut both shrink what the collateral can borrow.
>
> **3.** Demand is $1.67+5=\mathbf{6.67}$. The buffer is $0.5+5.79\times0.97=\mathbf{6.12}$. The shortfall is **0.55**. Pledged bonds are excluded because lenders already hold them as security.
>
> **4.** It absorbs losses, but its owners can ask to leave. The label "equity" does not make money sticky.
>
> **Going one step further:** selling 1 of pledged bonds brings in 0.97, of which 0.90 repays the lender. Only 0.07 is free. Raising 0.55 therefore takes about $0.55/0.07\approx7.9$ of sales. After all sale discounts and the withdrawal, about **4.7 of assets sit on 0.47 of equity, roughly 10× leverage**, for the participants who stayed.

The real pool lost about $1.7 billion, and the county filed for bankruptcy in December 1994. A pool can still have more assets than debts and be unable to meet its lenders' demands.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Large rate shock, ordinary bond | The first-order rule overstates the loss | Add the convexity correction |
| Prepayable loans or callable bonds | Extension risk or negative convexity can make the simple estimate misleading | Re-estimate cash flows and duration under the shock |
| Short and long rates move differently, including inversion | One duration number hides where the damage is | Use maturity-bucket DV01s, and check funding costs separately |
| Scenario gives a price fall directly | A duration calculation is unnecessary | Apply the percentage fall to the holding |
| Long-lived "sticky" deposits | Treating their value as fixed may overstate the equity loss | Use behavioral maturity, and test what happens if they leave |
| Large seller or thin market | A fixed discount understates the damage | Raise the discount and simulate round by round |

#### A hedge is not a force field

A hedge offsets a particular exposure. It can be too small or too large, and it may demand cash on its losing side long before the protected asset pays you anything. Always run the shock in **both directions** and record when each gain and loss turns into cash.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] Problem 1: Cedar Bank ($ millions)  
> Assets are cash 5, bonds 45 (modified duration 4) and loans 50 (modified duration 1). Funding is insured deposits 55, uninsured deposits 38 and equity 7.
>
> Rates rise 2 percentage points. In one week, 60% of uninsured deposits leave. Bonds sell at 2% below the new price, and loans raise no cash. Deposit values are unchanged.
>
> Find post-shock equity, leverage, shortfall and equity after any forced sales. Then estimate the rate rise that would wipe out equity before any withdrawals. State your assumptions.

> [!check]- Answer & Why  
> **Values:** bonds lose $4\times0.02\times45=3.6$ and loans lose $1\times0.02\times50=1.0$. Equity is $7-4.6=\mathbf{2.4}$. Leverage is $95.4/2.4\approx\mathbf{39.8\times}$.
>
> **Cash:** demand is $0.6\times38=22.8$. The buffer is $5+41.4\times0.98\approx45.57$. The shortfall is **zero**.
>
> **Feedback:** cash covers 5, so bonds must raise 17.8. The sale loss is $17.8\times0.02/0.98\approx0.36$, leaving equity of about **2.04**.
>
> **Wipe-out shock:** each percentage point costs $4\times0.01\times45+1\times0.01\times50=2.3$. So $7/2.3\approx\mathbf{3.0}$ percentage points.
>
> **Why it matters:** Cedar is liquid in this scenario but very thinly capitalized. Passing the cash test does not make it safe against a further rate rise.
>
> **Assumptions:** parallel shift, first-order pricing, unchanged deposit values, unpledged bonds and a sale discount that does not grow with size.

> [!question] Problem 2: A company with a hedge ($ millions)  
> Meridian Leasing owns leases worth 200 (modified duration 5) and cash of 8. It owes a floating-rate loan of 158, not due this year, and has equity of 50. The leases are already pledged and cannot raise more cash.
>
> A hedge gains 9 for each 1 point rise in rates and loses 9 for each 1 point fall. Losses must be paid in cash at once.
>
> Rates **fall** 1.5 points. Find equity, leverage and shortfall. Is Meridian safe because it is hedged? Count unpaid hedge losses as a liability.

> [!check]- Answer & Why  
> **Values:** the leases gain $5\times0.015\times200=15$. The hedge loses $9\times1.5=13.5$.
>
> **Solvency:** assets are $215+8=223$. Liabilities are $158+13.5=171.5$. Equity is **51.5**, and leverage is about **4.3×**.
>
> **Cash:** demand is 13.5 and the buffer is 8, so the shortfall is **5.5**.
>
> **Verdict:** Meridian is solvent, even slightly richer, and still cannot pay. The lease gain arrives over years through payments, while the hedge loss is due now.
>
> **Assumptions:** the floating-rate loan keeps its value and demands no extra cash, and no new credit is available in time. A dependable unused credit line of at least 5.5 would change the liquidity verdict.

### Retention Anchors

**Decision triggers**

- "Rates or prices move" means reprice assets, liabilities and hedges.
- "Money can leave" means compare the liquid buffer with runnable funding over a stated window.
- "Borrowed against collateral" means recompute the loan using the new price and the new haircut.
- "Must sell" means feed the discount back into equity and ask who else holds the asset.

**The chain to reproduce**

Scenario → new values → equity and leverage → cash demand → buffer and shortfall → sale losses → equity again → contagion → verdict with assumptions.

**Invariants**

- Equity = assets − liabilities.
- Shortfall = cash demand − liquid buffer, or zero if the buffer is larger.
- Repaying a loan with cash shrinks assets and liabilities equally. A sale **discount** reduces equity.

**Error traps**

- "Equity is positive, so withdrawals are no problem."
- "The borrower is dependable, so the bond cannot hurt us."
- "We are hedged, so no risk remains."
- "It is only a cash problem." A rushed sale can turn it into insolvency.
- Counting pledged or unsellable assets in the buffer.

Next, the course turns to the question held aside here: what happens to a lender's money when a borrower does not repay.
