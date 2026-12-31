## Swaps and DV01 Matching

### Advance Organizer

During 2022, Silicon Valley Bank held a large stock of long-dated, fixed-rate bonds while interest rates climbed sharply. The bonds lost market value. The Federal Reserve's 2023 review found that the bank had also removed interest-rate hedges that would have offset some of that damage. In March 2023, uninsured depositors ran and the bank failed.

This unit covers the main tool for that kind of hedge and how to size it.

**Goal.** You will be able to:

1. Turn floating-rate debt into fixed-rate debt, or the reverse.
2. Size a swap so that its DV01 offsets a portfolio's DV01.
3. Test the hedge when different maturities move by different amounts.

**Refreshers**

- **Yield curve:** there is a separate interest rate for each maturity, and those rates can move by different amounts.
- **DV01:** the dollar change in value when a rate moves by one basis point (0.01 percentage points).
- **Forward:** an agreement today that locks a price for a later exchange.

**When this applies.** Use it when someone's payments or asset values depend on interest rates and they want to change that exposure without selling the asset or replacing the loan.

#### Two new terms: fixed and floating

- A **fixed rate** stays the same for the life of the contract. A 6% loan costs 6% every year.
- A **floating rate** resets at regular dates to follow a published short-term rate, called the **reference rate**. A loan at "reference rate + 2%" costs 5% when the reference rate is 3%, and 8% when it is 6%.

> [!question] Entry Prediction  
> A bank owns $50 million of bonds with a modified duration of 7. To protect itself, it signs a $50 million, 5-year contract that gains value when rates rise. The contract gains $450 per basis point for each $1 million of its size.
>
> All rates rise by 100 basis points. Sizes match, $50 million against $50 million. Is the bank protected?

> [!check]- Answer & Why  
> No. The bond DV01 is $50,000,000 × 7 × 0.0001 = $35,000. The contract's DV01 is 50 × $450 = $22,500.
>
> Over 100 basis points, the bonds lose about $3.5 million and the contract gains about $2.25 million. The bank still loses about $1.25 million.
>
> Equal size does not mean equal sensitivity. A dollar of these bonds reacts more to rates than a dollar of this contract.

---

### Conceptual Why + Worked Example

#### The swap: trading one kind of payment for another

An **interest-rate swap** is an agreement between two parties to exchange interest payments for a set number of years. One side pays a fixed rate. The other pays the floating reference rate. Both are calculated on an agreed dollar amount called the **notional**.

The notional is only a multiplier for working out interest. It is not lent or handed over. On each date, only the difference between the two payments changes hands.

For the side paying fixed, each payment date works like this:

$$
\text{net amount received} = \text{notional} \times (\text{floating rate} - \text{fixed rate}) \times \text{fraction of a year}
$$

A negative result means you pay. This is a linear payoff, like a forward. A swap behaves like a string of forwards on an interest rate, one for each date.

The two directions have names:

| Position | You pay | You receive | Value when rates rise |
| --- | --- | --- | --- |
| **Pay-fixed** | Fixed | Floating | Gains |
| **Receive-fixed** | Floating | Fixed | Loses, like owning a fixed-rate bond |

#### Worked Example 1: turning floating debt into fixed

Northpier Logistics owes $20 million for 5 years at reference rate + 2%. A rise in rates would squeeze its cash. It enters a swap with a dealer (a firm whose business is taking the other side of such contracts). Northpier pays 4% fixed and receives the reference rate.

Assume one payment a year and that the loan and swap use the same reference rate.

```mermaid
flowchart LR
    C["Northpier (borrower)"]
    L["Lender"]
    D["Swap dealer"]
    C -->|"Loan: reference rate + 2%"| L
    C -->|"Swap: 4% fixed"| D
    D -->|"Swap: reference rate"| C
```

**Step 1: Match the notional to the loan: $20 million.**  
*Why:* the aim is to cancel the floating payment dollar for dollar, so both must be calculated on the same amount.

**Step 2: Choose pay-fixed.**  
*Why:* Northpier needs to *receive* the floating rate to cover the floating rate it owes.

**Step 3: Add the rates.**

$$
(\text{reference} + 2\%) + 4\% - \text{reference} = 6\%
$$

*Why:* the reference rate appears once as a cost and once as income, so it cancels.

**Step 4: Check with numbers.**

| Reference rate | Loan interest | Swap net | Total cost |
| --- | --- | --- | --- |
| 1% | $0.6m | pay $0.6m | **$1.2m** |
| 3% | $1.0m | pay $0.2m | **$1.2m** |
| 6% | $1.6m | receive $0.4m | **$1.2m** |

The total stays at $1.2 million, which is 6\% of $20 million.

**Going back the other way.** A firm with 6% fixed debt can receive 4% fixed and pay the reference rate. Its net cost is 6% − 4% + reference = reference + 2%, so it now floats.

#### "Fixed" does not mean "risk-free"

It is tempting to say that Northpier has no interest-rate risk left. Look at what remains.

- **Regret cost.** At a 1% reference rate, it pays $1.2 million when the loan alone would have cost $0.6 million.
- **Value risk.** The swap loses value when rates fall. Suppose its DV01 is 20 × $450 = $9,000. A 200 basis point fall, soon after signing, leaves it about $1.8 million under water. Leaving the swap early would mean paying roughly that amount.
- **Refinancing risk.** The swap fixes the rate for this loan only. The credit spread on the next loan, after year 5, is still unknown.

The swap made the *payments* predictable and made the *market value* of the position sensitive to rates. The risk moved.

#### Why a swap has a DV01

Think of the swap as two pieces.

- The **fixed side** behaves like a fixed-rate bond. When rates rise, the present value of those locked payments falls.
- The **floating side** barely moves in value. Its payments rise along with rates, which offsets the heavier discounting. Only the already-set payment up to the next reset is exposed.

So the swap's DV01 is the fixed side's DV01 minus the small floating side's DV01. For example, $470 − $20 = $450 per $1 million.

The fixed rate is normally chosen so that the swap is worth about zero on the day it starts, given that day's yield curve. It therefore reflects rates across all the dates up to maturity, not only today's short rate. If the curve is inverted, a fixed payer may receive money on the first date. That is not free profit, because the pricing allows for short rates to fall later.

This unit uses these illustrative net figures:

| Swap maturity | DV01 per $1 million notional |
| --- | --- |
| 2-year | $190 |
| 5-year | $450 |
| 10-year | $800 |

A longer swap has more fixed payments further away, so it reacts more.

#### Worked Example 2: sizing by DV01

A bank holds $10 million of 2-year bonds (modified duration 2) and $40 million of 10-year bonds (modified duration 8.25). It wants to remove its exposure to an equal rise in all rates.

**Step 1: Measure the portfolio's DV01.**

| Holding | Value × duration × 0.0001 | DV01 lost if rates rise |
| --- | --- | --- |
| 2-year bonds | $10m × 2 × 0.0001 | $2,000 |
| 10-year bonds | $40m × 8.25 × 0.0001 | $33,000 |
| **Total** |  | **$35,000** |

*Why:* you cannot offset what you have not measured. The portfolio's average duration is 7.

**Step 2: Choose the direction: pay-fixed.**  
*Why:* the bonds lose when rates rise, so the hedge must gain when rates rise.

**Step 3: Apply the DV01 hedge ratio.** This is the DV01 you want to remove divided by the DV01 of one unit of the hedge. With a $1 million unit:

$$
\text{notional in \$ millions} = \frac{\text{DV01 to remove}}{\text{swap DV01 per \$1 million}}
$$

Using the 5-year swap:

$$
\frac{35{,}000}{450} \approx 77.8 \quad\Rightarrow\quad \$77.8 \text{ million}
$$

**Step 4: Check a parallel shift of +100 basis points.** The bonds lose about $3.5 million. The swap gains about $3.5 million. The net is close to zero.

**The notional is larger than the portfolio, and that is correct.** The 5-year swap is less sensitive per dollar than the bonds, so more of it is needed. A 10-year swap would need only 35,000 ÷ 800 = $43.75 million, which is smaller than the portfolio.

So there are two jobs with two sizing rules:

| Job | What you match |
| --- | --- |
| Cancel a loan's floating payments | Notional to loan principal |
| Offset a portfolio's value changes | DV01 to DV01 |

#### Worked Example 3: testing the hedge against a curve twist

The $77.8 million hedge has the right *total* DV01. Now place each DV01 in its maturity bucket. A minus sign means a loss when that rate rises.

The curve **steepens**: the 2-year rate is unchanged, the 5-year rises 20 basis points and the 10-year rises 60. Assume bond and swap rates of the same maturity move together.

| Bucket | Net DV01 per +1 bp | Rate move | Result |
| --- | --- | --- | --- |
| 2-year (bonds) | −$2,000 | 0 bp | $0 |
| 5-year (swap) | +$35,000 | +20 bp | +$700,000 |
| 10-year (bonds) | −$33,000 | +60 bp | −$1,980,000 |
| **Total** | **$0** |  | **−$1,280,000** |

A total DV01 of zero still lost $1.28 million. The hedge sits at 5 years while most of the risk sits at 10.

If the curve instead flattens (2-year +60, 5-year +40, 10-year +10), the same position *gains* $950,000. A leftover that can win or lose like this is a bet on the curve's shape.

**The repair is to match bucket by bucket:**

- 2-year pay-fixed swap: 2,000 ÷ 190 ≈ $10.5 million
- 10-year pay-fixed swap: 33,000 ÷ 800 = $41.25 million

Each bucket is now close to zero, so the twists above largely cancel.

---

### Faded Example

A credit union holds $30 million of bonds with a modified duration of 4. Their sensitivity sits at the 5-year point. Management wants to keep $3,000 of DV01 and remove the rest, using a **10-year** swap.

**Step 1 (done for you).** Portfolio DV01 = $30m × 4 × 0.0001 = $12,000.

> [!question] Complete Steps 2 to 5  
> 2. Pay-fixed or receive-fixed?  
> 3. What notional is needed?  
> 4. What is the net result if all rates rise 50 basis points?  
> 5. What is the net result if the 5-year rate rises 40 basis points and the 10-year rises only 10?

> [!check]- Answer & Why  
> **2. Pay-fixed.** The bonds lose when rates rise, so the swap must gain.
>
> **3. $11.25 million.** The DV01 to remove is 12,000 − 3,000 = $9,000, and 9,000 ÷ 800 = 11.25. You subtract the amount you intend to keep before dividing.
>
> **4. A loss of $150,000.** Bonds lose 12,000 × 50 = $600,000. The swap gains 9,000 × 50 = $450,000. The leftover is the $3,000 DV01 you chose to keep.
>
> **5. A loss of $390,000.** Bonds lose 12,000 × 40 = $480,000. The swap gains only 9,000 × 10 = $90,000. The rate your bonds depend on moved much more than the rate your hedge depends on. A 5-year swap would have put the offset in the right bucket.

---

### Boundary Conditions & Failure Modes

DV01 matching offsets *small* moves in *particular rates* at *one moment*. Each of those limits can break it.

| What happens | Why the hedge fails | What to check |
| --- | --- | --- |
| Large rate move | DV01 is a first-order estimate, and bonds and swaps can curve differently | Reprice, or add the convexity correction |
| Curve twist | Total DV01 hides opposite bucket exposures | DV01 in each bucket |
| Time passes or rates move | Both DV01s drift | Recalculate and resize |
| Mortgage-type assets | Extension risk lengthens them as rates rise, so the hedge becomes too small | DV01 after the shock |
| Credit spreads widen | A swap on the reference rate does not offset a bond's credit spread | Spread duration, separately |
| Hedged asset or loan disappears early | The swap remains and becomes an exposure of its own | Prepayment and repayment plans |

A high rating does not close the spread or default gap. A rate-hedged AAA slice of a securitized loan pool can still suffer a spread blowout or a cliff loss in its tail.

#### A hedge can be right on value and still demand cash

Many swaps require losses in value to be settled in cash as they occur, much like futures daily margining. The gain on the thing being hedged may arrive years later.

In September 2022, this hit UK pension funds using **liability-driven investment** (arranging investments to move with the value of future pension promises). Many used swaps and borrowed money to gain when long-term rates fell. Rates jumped instead, and they faced urgent margin calls. Forced sales of government bonds pushed rates up further, until the Bank of England intervened.

The value of the pension promises had fallen too, so many schemes were not worse off overall. They still needed cash immediately.

In a panic, a cash shortage and insolvency cannot be treated as separate problems. Raising cash through forced sales can push prices down, create losses and eat into equity.

#### Accounting can hide one side

A swap is normally marked to market. A held-to-maturity bond is carried at amortized cost. Reported figures can therefore show only one half of an economic offset. The reverse also holds: an unreported bond loss is still a real loss of economic value.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: the bank's equity  
> A bank has $200 million of assets (modified duration 5) and $180 million of liabilities (modified duration 1). Equity is $20 million. It wants to cut the DV01 of its economic value of equity to $10,000 using 5-year swaps.
>
> 1. What swap direction and notional are needed?
> 2. Compare the equity loss with and without the hedge if all rates rise 200 basis points.
> 3. Depositors turn out to leave faster than assumed, so liability duration is really 0.25. What is the true remaining DV01?
> 4. Rates instead *fall* 100 basis points. What problem can the hedge create?

> [!check]- Answer & Why  
> **1. Pay-fixed, $160 million.** Asset DV01 is $100,000 and liability DV01 is $18,000, so equity loses $82,000 per basis point. Remove 82,000 − 10,000 = $72,000, and 72,000 ÷ 450 = 160. You hedge the *net* exposure, because the liabilities already offset part of the assets.
>
> **2. About $16.4 million without the hedge and $2 million with it.** Unhedged, that is 82% of equity. These are first-order estimates, and a move this large needs a full repricing check.
>
> **3. $23,500.** Liability DV01 falls to $4,500, so unhedged net DV01 is $95,500. Subtract the swap's $72,000. At +200 basis points the loss is about $4.7 million, not $2 million. A hedge is only as good as its behavioral maturity assumption.
>
> **4. A cash call of about $7.2 million** (72,000 × 100), if the swap is settled as values change. The economic gain on assets net of liabilities is largely not cash in hand. The bank needs a liquid buffer for the hedge as well as for withdrawals.

> [!question] Transfer: the building is sold  
> A developer borrowed $40 million at a floating rate and swapped it to fixed for 5 years. Two years later it sells the building and repays the loan. Rates for the remaining 3 years have fallen 150 basis points since signing. A 3-year swap has a DV01 of $280 per $1 million.
>
> The developer says, "The loan is gone and we were hedged, so we have no rate exposure." Evaluate this.

> [!check]- Answer & Why  
> The claim is wrong. Repaying the loan does not cancel the swap.
>
> The developer still pays fixed and receives floating on $40 million. Its DV01 is 40 × 280 = $11,200. After a 150 basis point fall, it is about $1.68 million under water (first-order estimate).
>
> While the loan existed, the swap offset the loan's changing payments. With the loan gone, the same contract is an open position that gains if rates rise and loses if they fall. Ending it means paying about its negative value. Keeping it means carrying a rate bet.

---

### Retention Anchors

**Decision trigger.** First ask what you are protecting.

```mermaid
flowchart TD
    Q{"What must be protected?"}
    Q -->|"Interest payments"| A["Match notional and dates to the loan"]
    Q -->|"Market value"| B["Measure net DV01 by bucket"]
    B --> C["Notional = DV01 to remove / DV01 per unit"]
    C --> D["Shock the curve: parallel and twist"]
    A --> E["Check: value swings, cash calls, early repayment"]
    D --> E
```

**Invariants**

- Pay-fixed gains when rates rise. Receive-fixed gains when rates fall.
- The notional is a multiplier. It is not a measure of rate risk.
- Longer swaps have more DV01 per dollar, so they need less notional.
- A hedge changes which risks you carry. It does not remove all of them.

**Common traps**

| Trap | Correction |
| --- | --- |
| "We pay fixed, so rates can't hurt us." | Value, cash calls, refinancing and early repayment can still hurt. |
| "Hedge $50 million of bonds with $50 million of swaps." | Match DV01. |
| "Net DV01 is zero, so we're safe." | Check each bucket. |
| "The hedge works on value, so cash is fine." | Test margin calls separately. |
| "Our rate hedge covers our bonds." | It does not cover their credit spread. |
