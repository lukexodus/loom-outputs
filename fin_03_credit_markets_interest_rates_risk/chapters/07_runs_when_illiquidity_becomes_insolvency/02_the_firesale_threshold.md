## The Fire-Sale Threshold

### Advance Organizer

**A real case first.** Interest rates rose sharply in 2022, and Silicon Valley Bank's long-term bonds lost market value. Most of its deposits were above the insurance limit. On 8 March 2023 it announced that it had sold about $21 billion of securities at an after-tax loss of about $1.8 billion. On 9 March depositors withdrew about $42 billion, with over $100 billion more expected the next day. Regulators closed it on 10 March.

That announced loss came mainly from **higher rates**, which had already lowered what the bonds were worth. A bank in a run can face a second loss on top: the price cut for having to sell **now**.

**Goal.** Given a balance sheet and a schedule of sale prices, you will find the size of withdrawal that turns a solvent bank into an insolvent one.

**What you already have**

- **Leverage:** when equity is thin relative to assets, a small percentage loss on assets wipes out a large share of equity.
- **Deleveraging spiral:** forced sales push prices down, which can force further losses and sales.
- **Bank runs:** a healthy bank can be run because its assets are slow to turn into cash, while depositors can leave on demand and are paid first-come, first-served.

**New terms**

| Term | Plain meaning |
| --- | --- |
| **Fire-sale discount** $d$ | The fraction below the normal price that you accept in order to sell immediately |
| **Critical withdrawal level** $W^*$ | The withdrawal at which forced-sale losses have used up all the equity |
| **Liquidity–solvency feedback** | Raising cash causes losses, and the threat of losses causes more demand for cash |

The "normal price" is today's market price with time to find buyers. Suppose a bond repays 100, rates have risen so that it normally sells for 80, and a rushed seller gets 72. The fire-sale discount is $8/80 = 10\%$. The fall from 100 to 80 is a separate rate loss.

**When to use this procedure:** an institution owes money that can be demanded quickly, holds less cash than that amount, and would have to sell assets to pay.

---

> [!question] Entry Prediction  
> Harbor Bank has cash 10, bonds 90, deposits 92 and equity 8 (all in $ millions, bonds at normal market prices). The bonds can be sold in slices of 20: the first at 5% below normal, the second at 15% below, the third at 25% below.
>
> Depositors ask for 60. A director says: "We need 50 from sales. At a 5% discount that costs under 3. Our equity is 8, so we are fine." Is the director right?

> [!check]- Answer & Why  
> **No. Harbor ends about 0.67 short.**
>
> The first two slices raise $19 + 17 = 36$ and lose $1 + 3 = 4$. The remaining 14 must come from the third slice, which means selling $14/0.75 = 18.67$ of bonds and losing 4.67. Total loss is 8.67, more than the equity of 8.
>
> The director applied the price of the **first** sale to **all** the sales.

---

### Conceptual Why + Worked Example

#### Step 1: Start at normal prices

| Assets |  | Liabilities and equity |  |
| --- | --- | --- | --- |
| Cash | 10 | Deposits | 92 |
| Bonds (market value) | 90 | Equity | 8 |
| **Total** | **100** | **Total** | **100** |

*Why:* use market values. If the books carry bonds at an older, higher value, subtract the unrealized loss from both bonds and equity before doing anything else.

At these prices Harbor is solvent, since assets exceed deposits by 8. It is also illiquid for any withdrawal above 10.

#### Step 2: Spend cash first, then price the sale

Paying 10 out of cash lowers assets and deposits equally, so equity does not move. *Why this matters:* only withdrawals **beyond cash** can cause fire-sale losses.

Each 1 of bonds sold at discount $d$ brings in $1-d$ of cash and destroys $d$ of equity. To raise $W - C$ (withdrawal minus cash), the bank must therefore sell

$$
S=\frac{W-C}{1-d}
$$

*Why divide:* each bond sold delivers less than its normal value, so you have to sell **more** than the cash you need.

#### Step 3: Find the breaking point

The loss is $S \times d$. The bank reaches zero equity when the loss equals equity $E$:

$$
(W-C)\times\frac{d}{1-d}=E
$$

Rearranging to isolate $W$ gives the critical withdrawal level:

$$
\boxed{W^* = C + E\times\frac{1-d}{d}}
$$

Read it as **cash, plus the extra withdrawals that equity can pay for**. Each 1 of equity covers $(1-d)/d$ of forced-sale cash.

#### Step 4: Change the discount and watch

With $C=10$ and $E=8$:

| Discount on every bond sold | Cash raised per 1 of equity lost | $W^*$ | Can withdrawals break Harbor? |
| --- | --- | --- | --- |
| 5% | 19 | 162 | No, deposits are only 92 |
| 10% | 9 | 82 | Yes |
| 20% | 4 | 42 | Yes |
| 40% | 1.5 | 22 | Yes |

Check the 20% row. A withdrawal of 42 needs 32 from sales, so Harbor sells $32/0.8 = 40$ and loses $40 \times 0.2 = 8$. Equity is exactly zero.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 380" width="100%" role="img" aria-label="Breaking withdrawal falls as the fire-sale discount rises (svg_diagram)">  
<title>Harbor Bank: breaking withdrawal versus fire-sale discount (svg_diagram)</title>  
<line x1="70" y1="320" x2="610" y2="320" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="320" x2="70" y2="30" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="62.4" x2="610" y2="62.4" stroke="currentColor" stroke-width="1.2" stroke-dasharray="7 5" />  
<line x1="70" y1="292" x2="610" y2="292" stroke="currentColor" stroke-width="1.2" stroke-dasharray="2 4" />  
<polyline points="166.1,62.4 178,90.4 199.6,127.7 232,165.1 286,202.4 340,224.8 394,239.7 502,258.4 610,269.6" fill="none" stroke="`#e8590c`" stroke-width="3" />  
<circle cx="224.4" cy="157.6" r="5" fill="`#e8590c`" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="610" y="54" text-anchor="end">All deposits: 92</text>  
<text x="610" y="307" text-anchor="end">Cash: 10</text>  
<text x="236" y="153">Sliced-sale threshold: 58</text>  
<text x="420" y="160" font-size="15">INSOLVENT above curve</text>  
<text x="100" y="260" font-size="15">SURVIVES below curve</text>  
<text x="62" y="324" text-anchor="end">0</text>  
<text x="62" y="184" text-anchor="end">50</text>  
<text x="62" y="44" text-anchor="end">100</text>  
<text x="70" y="338" text-anchor="middle">0%</text>  
<text x="178" y="338" text-anchor="middle">10%</text>  
<text x="286" y="338" text-anchor="middle">20%</text>  
<text x="394" y="338" text-anchor="middle">30%</text>  
<text x="502" y="338" text-anchor="middle">40%</text>  
<text x="610" y="338" text-anchor="middle">50%</text>  
<text x="340" y="362" text-anchor="middle">Average fire-sale discount</text>  
<text x="20" y="180" text-anchor="middle" transform="rotate(-90 20 180)">Withdrawal</text>  
</g>  
</svg>

#### Step 5: Let the discount grow with the amount sold

Selling more usually means reaching buyers who will only pay less. This is price impact. Use a row rule, as in your earlier row-by-row tables. For each slice $n$ with size $B_n$ and discount $d_n$:

- Withdrawals paid so far: $R_n = R_{n-1} + B_n(1-d_n)$, starting at $R_0 = C$
- Equity left: $E_n = E_{n-1} - B_n d_n$, starting at $E_0 = E$

| Slice | Discount | Cash raised | Loss | Withdrawals paid | Equity left |
| --- | --- | --- | --- | --- | --- |
| Start (cash only) | none | none | none | 10 | 8 |
| First 20 | 5% | 19 | 1 | 29 | 7 |
| Second 20 | 15% | 17 | 3 | 46 | 4 |
| Third 20 | 25% | 15 | 5 | 61 | **−1** |

Equity runs out **inside** the third slice. Apply the formula from that point, using the withdrawals already paid and the equity still left:

$$
W^* = 46 + 4\times\frac{0.75}{0.25} = 58
$$

The first sale's price suggested $W^*=162$, so no possible run could hurt. The full schedule gives **58**, well within deposits of 92.

#### Why this is a feedback loop

```mermaid
flowchart TD
    A["Depositors withdraw more"] --> B["Cash runs out, bank sells assets"]
    B --> C["Bigger sales get a deeper discount"]
    C --> D["Losses shrink equity"]
    D --> E["Critical level is lower than first thought"]
    E --> F["Remaining depositors fear being last"]
    F --> A
```

This is the **liquidity–solvency feedback**. It uses the same price impact as the deleveraging spiral, but here withdrawals force the sales.

Two tempting beliefs now fail:

- **"Check liquidity and solvency separately."** In a panic, the amount you must sell sets the price you get, and that price decides whether you are solvent. "Is Harbor solvent?" needs the reply "up to what withdrawal?"
- **"Solvent at normal prices means solvent."** Harbor starts with positive equity of 8. A withdrawal of 60 removes all of it, with no borrower defaulting.

Because early leavers are paid in full, a depositor who expects others to push withdrawals past 58 has a reason to leave first. That expectation can produce the very withdrawals it fears.

---

### Faded Example

Cove Bank has cash 5, bonds 95 (market value), deposits 88 and equity 12. Bonds sell in slices of 25: the first at 8% below normal, the second at 20%, the third at 25%.

> [!question] Fill the gaps
>
| Slice | Discount | Cash raised | Loss | Withdrawals paid | Equity left |
| --- | --- | --- | --- | --- | --- |
| Start | none | none | none | 5 | 12 |
| First 25 | 8% | 23 | 2 | 28 | 10 |
| Second 25 | 20% | ___ | ___ | ___ | ___ |
| Third 25 | 25% | ___ | ___ | ___ | ___ |
>
> 1. Complete the two rows.
> 2. Find $W^*$.
> 3. Does a withdrawal of 66 break Cove?
> 4. What would you wrongly conclude if you applied 8% to every sale?

> [!check]- Answer & Why
>
| Slice | Discount | Cash raised | Loss | Withdrawals paid | Equity left |
| --- | --- | --- | --- | --- | --- |
| Second 25 | 20% | 20 | 5 | 48 | 5 |
| Third 25 | 25% | 18.75 | 6.25 | 66.75 | −1.25 |
>
> **2.** Equity runs out inside the third slice, so restart from the second row: $W^* = 48 + 5\times 0.75/0.25 = \mathbf{63}$. Using the starting equity of 12 here would count the 7 already lost a second time.
>
> **3.** Yes. Paying 66 needs 18 from the third slice, so Cove sells $18/0.75=24$ and loses 6. Equity is $12-2-5-6=-1$.
>
> **4.** $W^* = 5 + 12\times 0.92/0.08 = 143$, above all deposits of 88. You would call Cove run-proof when a withdrawal above 63 breaks it.

---

### Boundary Conditions & Failure Modes

**The run-proof case.** With one constant discount, the bank survives even total withdrawal if

$$
d \le \frac{E}{\text{non-cash assets}}
$$

Selling everything then loses no more than the equity. For Harbor this limit is $8/90 = 8.9\%$. More equity raises the limit.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Withdrawal no larger than cash | No sale happens, so the discount is irrelevant | No fire-sale loss to compute |
| $d = 0$ | The formula divides by zero | There is no fire-sale threshold |
| Books show old values | $W^*$ is too high | Mark assets to market first |
| Equity at market value is already zero or negative | The bank is insolvent before any run | Do not compute $W^*$ |
| Unsold bonds are also marked at the fire-sale price | Losses hit the whole portfolio, not only what is sold | Charge the discount on all holdings |
| A hedge issues a margin call | Cash leaves that depositors cannot have | Count the call as an extra outflow |
| Discount schedule is a guess | One $W^*$ looks more precise than it is | Run several stress scenarios |

The mark-to-market row is severe. If Harbor's **entire** bond book of 90 is repriced 10% lower, the loss is 9 and equity of 8 is gone, however little was actually sold.

**Two false comforts**

- **"The bonds are AAA."** A high rating is an opinion that default loss is unlikely. It does not promise a good price in a rushed sale, or rule out a large rate loss or a rare severe outcome.
- **"We are hedged."** A hedge can offset a change in value and still demand cash before the matching gain arrives. If Harbor owes a margin call of 10, depositors can withdraw only $58-10=48$ before equity is gone.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: Ridge Bank  
> Cash 8, bonds 112 (market value), deposits 105, equity 15. Bonds sell in slices of 30 at discounts of 10%, 20%, 30% and then 50%.
>
> 1. If every sale were at 25%, what is $W^*$?
> 2. What is the largest constant discount at which Ridge survives total withdrawal?
> 3. Using the slice schedule, what is $W^*$?
> 4. What is Ridge's equity after a withdrawal of 80?

> [!check]- Answer & Why  
> **1.** $8 + 15\times 0.75/0.25 = \mathbf{53}$. Each 1 of equity covers 3 of forced-sale cash.
>
> **2.** $15/112 \approx \mathbf{13.4\%}$. Divide by the assets that must be sold (112), not by total assets.
>
> **3.** Slice 1 raises 27 and loses 3, giving 35 paid and equity 12. Slice 2 raises 24 and loses 6, giving 59 paid and equity 6. Slice 3 would lose 9, more than 6. So $W^* = 59 + 6\times 0.7/0.3 = \mathbf{73}$.
>
> **4.** Paying 80 takes all of slice 3, which raises 21 and loses 9. Equity is $15-3-6-9=\mathbf{-3}$. Ridge was solvent before the run and is insolvent after it.

> [!question] Transfer: a life insurer  
> A life insurer lets savers cash in their policies on demand. It has cash 6 and bonds 144 (market value). It owes 130 on these policies and 8 on an interest-rate swap, due in cash today. Equity is 12.
>
> The average discount is 12% if it sells up to 50 of bonds, and 20% on the whole sale if it sells more than 50. Savers request 70.
>
> A manager says: "Our bonds are all AAA and we are not a bank. At 12% we survive, so this is only a cash-timing problem." Assess the claim and find the largest amount of policy cash-ins the insurer can pay before equity reaches zero.

> [!check]- Answer & Why  
> **The claim is wrong.** Total cash demanded is $70+8=78$, so 72 must come from sales. That requires selling more than 50 of bonds, so **20%** is the discount that applies.
>
> The sale is $72/0.8=90$, the loss is 18, and equity is $12-18=\mathbf{-6}$.
>
> The total outflow threshold is $6+12\times 0.8/0.2 = 54$. After the swap payment, savers can receive at most $54-8=\mathbf{46}$. This sale would be 60 of bonds, which is consistent with using 20%.
>
> **Why the manager erred**
>
> - The 12% price does not exist for a sale this large.
> - The method depends on demandable money and forced sales, not on being called a bank.
> - The AAA rating does not set the rushed-sale price.
> - The swap payment uses cash that savers would otherwise receive, whatever value the hedge offsets elsewhere.

---

### Retention Anchors

**Decision cues**

- "Can leave on demand" plus "must sell to pay" means compute $W^*$.
- A price quoted for a small sale means asking what a large sale would fetch.
- A margin call during a run means adding it to the outflows.

**Invariants**

$$
W^* = C + E\times\frac{1-d}{d}
$$

- Paying from cash does not change equity.
- A deeper discount lowers $W^*$.
- With slices: **withdrawals already paid + equity left** $\times (1-d)/d$, using the discount of the slice where equity runs out.

**Error traps**

- Selling only $W-C$ of bonds. You must sell $(W-C)/(1-d)$.
- Confusing a rate loss already in the market price with the extra fire-sale discount.
- Applying the first slice's discount to every sale.
- Declaring "illiquid but solvent" without saying up to what withdrawal and at what sale prices.
