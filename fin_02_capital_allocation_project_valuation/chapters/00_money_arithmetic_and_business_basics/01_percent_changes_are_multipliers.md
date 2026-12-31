## Percent Changes Are Multipliers

*All amounts are in pesos (₱). All cases are invented for practice.*

### Advance Organizer

**Goal.** By the end, you can turn any rise or fall into one number to multiply by, chain several of them, and work backwards from an ending value to the starting value.

**You already know** how to multiply decimals. You can also rearrange an equation: if $a \times m = b$ and $m$ is not zero, then $a = b \div m$.

**Use this procedure** whenever something changes "by some percent" of its own size: a price, a budget estimate, a vehicle count, or a **valuation** (an estimate of what something is worth).

**Why it matters.** Suppose a business was valued at ₱500 million, then the estimate fell 40%. The seller says, "A 40% recovery is expected, so pay ₱500 million." That sentence hides an ₱80 million hole. You will be able to show exactly where it is.

### First idea: a percent is a fraction of a base

**Percent** means "out of every hundred", so $20\% = 20/100 = 0.20$.

A percent has no peso size until you know its **base**, which is the amount it is measured against.

| Statement | Base | Amount |
| --- | --- | --- |
| 10% of ₱50 | ₱50 | ₱5 |
| 10% of ₱5,000 | ₱5,000 | ₱500 |
| 10% of ₱5,000,000 | ₱5,000,000 | ₱500,000 |

The percent is the same in every row, but the money is very different. Whenever you see a percent, ask: **"Percent of what?"**

> [!question] Entry Prediction  
> A property valued at ₱200,000 falls by 50%. It then rises by 50%.  
> Does it end **below**, **at**, or **above** ₱200,000? Commit to an answer and a number before opening the key.

> [!check]- Answer & Why  
> It ends **below**, at **₱150,000**.
>
> - The fall is 50% of ₱200,000, which is ₱100,000. The value is now ₱100,000.
> - The rise is 50% of **₱100,000**, which is ₱50,000. The value is now ₱150,000.
>
> The two percents match, but their bases do not. "Down 50%, then up 50%" does **not** return you to the start.

### Conceptual Why + Worked Example

#### Why one multiplication is enough

A 25% rise means you keep the whole original and add 0.25 of it:

$$
\text{new} = \text{old} + 0.25 \times \text{old} = \text{old} \times (1 + 0.25) = \text{old} \times 1.25
$$

That 1.25 is the **growth multiplier**: the number that takes you from the old value to the new one. In general:

$$
\text{multiplier} = 1 + \text{rate}
$$

The **rate** is the percent change written as a decimal. It is positive for a rise and negative for a fall. The word "growth" is used even when the value shrinks.

| Change | Rate | Multiplier |
| --- | --- | --- |
| Up 25% | $+0.25$ | 1.25 |
| Up 8% | $+0.08$ | 1.08 (not 1.8) |
| Up 3.5% | $+0.035$ | 1.035 |
| Down 4% | $-0.04$ | 0.96 |
| Down 30% | $-0.30$ | 0.70 |
| Up 150% | $+1.50$ | 2.50 |
| Down 100% | $-1.00$ | 0 |

To read a change from two values, divide: $\text{multiplier} = \text{new} \div \text{old}$. Then subtract 1 to get the rate. Going from 80 to 92 gives $92 \div 80 = 1.15$, a 15% rise.

#### Why chaining and reversing work

**Chaining.** Each change acts on the result of the one before it, so you multiply by each multiplier in turn.

**Reversing.** If $\text{start} \times m = \text{end}$, then $\text{start} = \text{end} \div m$. You undo a multiplication by dividing. Subtracting the same percent from the end uses the wrong base.

#### Worked example: a bridge price quote

A builder's original estimate for a bridge goes through three changes: **up 20%** (materials), then **down 10%** (negotiation), then **up 5%** (design change). The final quote is **₱567 million**. What was the original estimate?

**Step 1: Name each change and its base.** The 20% applies to the original. The 10% applies to the already raised figure. The 5% applies to the negotiated figure. *Reason: the bases differ, so the percents cannot simply be added.*

**Step 2: Convert each change to a multiplier.** These are 1.20, 0.90 and 1.05. *Reason: each one now carries its own "of what came before".*

**Step 3: Chain them.**

$$
1.20 \times 0.90 \times 1.05 = 1.134
$$

*Reason: one number now describes the whole journey. The net change is a 13.4% rise.*

**Step 4: Reverse by dividing.**

$$
\text{original} = 567 \div 1.134 = 500
$$

The original estimate was **₱500 million**.

**Step 5: Check forwards.** $500 \to 600 \to 540 \to 567$. ✓

```mermaid
flowchart LR
    A["Original estimate<br/>₱500M"] -->|"× 1.20"| B["After materials<br/>₱600M"]
    B -->|"× 0.90"| C["After negotiation<br/>₱540M"]
    C -->|"× 1.05"| D["Final quote<br/>₱567M"]
    D -.->|"÷ 1.134 undoes all three"| A
```

**The tempting wrong method** adds the percents: $20 - 10 + 5 = 15\%$. It then computes $567 \div 1.15 \approx 493$, which misses the true figure by about ₱7 million.

### Faded Example

> [!question] Fill in the missing steps  
> A company buys another business. After the purchase, the buyer's estimate of its value **rises 20%**, then **falls 35%**, and now stands at **₱390 million**. What was the estimate at the time of purchase?
>
> 1. Multipliers: the rise is $1.20$. The fall is **____**.
> 2. Combined multiplier: **____**.
> 3. Starting estimate: **____** ÷ **____** = **____**.
> 4. Forward check: start → **____** → 390.

> [!check]- Answer & Why
>
> 1. The fall is $1 - 0.35 = 0.65$. You keep 65% of what was there.
> 2. $1.20 \times 0.65 = 0.78$. Overall the estimate is down 22%, although $20 - 35$ suggests 15%.
> 3. $390 \div 0.78 = 500$, so the starting estimate was **₱500 million**.
> 4. $500 \to 600 \to 390$. ✓
>
> Adding 15% back to 390 would give only about ₱449 million. That treats the ending value as the base, but the changes were measured from earlier, different amounts.

### Boundary Conditions & Failure Modes

#### A fall needs a bigger rise to undo it

(svg_diagram) Down 50% then up 50%: each step has a different base

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 250" width="100%" role="img" aria-label="Three bars showing 200,000 falling to 100,000 and then rising only to 150,000">  
<title>(svg_diagram) Equal percent fall and rise do not cancel</title>  
<line x1="20" y1="200" x2="460" y2="200" stroke="currentColor" stroke-width="1.5" />  
<line x1="20" y1="40" x2="460" y2="40" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" />  
<rect x="50" y="40" width="80" height="160" fill="currentColor" fill-opacity="0.25" stroke="currentColor" />  
<rect x="200" y="120" width="80" height="80" fill="currentColor" fill-opacity="0.25" stroke="currentColor" />  
<rect x="350" y="80" width="80" height="120" fill="currentColor" fill-opacity="0.25" stroke="currentColor" />  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="90" y="30">₱200,000</text>  
<text x="240" y="110">₱100,000</text>  
<text x="390" y="70">₱150,000</text>  
<text x="90" y="220">Start</text>  
<text x="240" y="220">After 50% fall</text>  
<text x="390" y="220">After 50% rise</text>  
<text x="165" y="240">removes ₱100,000</text>  
<text x="315" y="240">adds only ₱50,000</text>  
</g>  
</svg>

To recover from a fall, you need the multiplier $1 \div m$.

| Fall | Multiplier left | Rise needed to recover |
| --- | --- | --- |
| 10% | 0.90 | about 11.1% |
| 20% | 0.80 | 25% |
| 40% | 0.60 | about 66.7% |
| 50% | 0.50 | 100% |
| 80% | 0.20 | 400% |

In the opening sales pitch, $500 \times 0.60 \times 1.40 = 420$. The promised "recovery" leaves you ₱80 million short of ₱500 million.

#### Where the procedure breaks or misleads

- **A 100% fall cannot be reversed.** The multiplier is 0, so every starting value ends at 0. The ending value cannot tell you where you began.
- **Zero or negative bases.** A move from −₱10 million to ₱5 million has no meaningful percent change. Report the peso change, which is +₱15 million.
- **Fixed peso amounts are not percentages.** Order matters once you mix them: $(100 \times 1.10) + 20 = 130$, but $(100 + 20) \times 1.10 = 132$. With multipliers only, order does not change the final value, though it does change the in-between values.
- **Some percents can be added.** A 10% fee and a 5% fee both charged on the *same original price* total 15%. Chain only when each change acts on the previous result.
- **Points are not percent.** A rate moving from 10% to 12% rises by **2 percentage points** (the plain gap between two percents). As a relative change, it rises 20%, because $12 \div 10 = 1.2$.
- **Round at the end.** Rounding a multiplier early can shift a large peso amount noticeably.
- **Exact is not the same as accurate.** If the 20% materials increase is only a guess, then ₱567 million is a guess too, however neatly it was calculated. Always ask where each percent came from.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: the toll road  
> A **public-private partnership (PPP)** is a deal in which a private company builds or runs something for the public, such as a toll road.
>
> A government study estimated the road's daily vehicle count. The company's bid raised that figure by **25%**. Actual traffic then came in **40% below the bid figure**, at **28,500 vehicles a day**.
>
> (a) What was the bid figure?  
> (b) What was the government study figure?  
> (c) By what percent is actual traffic above or below the study figure?  
> (d) What percent rise from 28,500 would reach the bid figure?

> [!check]- Answer & Why  
> (a) $28{,}500 \div 0.60 = 47{,}500$. A 40% shortfall leaves a multiplier of 0.60.
>
> (b) $47{,}500 \div 1.25 = 38{,}000$. Dividing undoes the 25% raise.
>
> (c) $1.25 \times 0.60 = 0.75$, so actual traffic is **25% below** the study. Adding $25 - 40 = -15$ is wrong because the 40% applies to the raised figure.
>
> (d) $47{,}500 \div 28{,}500 \approx 1.667$, a rise of about **66.7%**, not 40%.

> [!question] Problem 2 (transfer): check the deal announcement  
> A buyer paid **40% more** than a target business was worth on the market before the offer. Later, the buyer's own estimate of the business is **30% below the price paid**, at **₱2.94 billion**. A manager says, "We paid 40% extra and lost 30%, so we are still 10% ahead of the old market value."
>
> Is the manager right? Find the old market value and the price paid.

> [!check]- Answer & Why  
> **No.** The combined multiplier is $1.40 \times 0.70 = 0.98$, which is **2% below** the old market value, not 10% above.
>
> - Price paid: $2.94 \div 0.70 = 4.2$, so **₱4.2 billion**.
> - Old market value: $4.2 \div 1.40 = 3.0$, so **₱3.0 billion**.
>
> The 30% loss is measured on the larger price paid, so it removes ₱1.26 billion. The extra paid above market value was only ₱1.2 billion. Measured against what the buyer actually spent, it is still down the full 30%, and it would need about a 42.9% rise ($1 \div 0.70$) to get back.

### Retention Anchors

**Decision triggers**

- When you see "up" or "down" by a percent, write $1 + \text{rate}$.
- When you see several changes in a row, multiply the multipliers.
- When you know the end and need the start, divide.
- When you see any percent, ask "of what?"

**Invariants**

- $\text{start} \times \text{combined multiplier} = \text{end}$
- $\text{rate} = (\text{end} \div \text{start}) - 1$, for a positive starting value

**Error traps**

| Trap | Correction |
| --- | --- |
| "Down 50%, up 50% is break-even" | $0.50 \times 1.50 = 0.75$, so you are down 25% |
| Adding percents in a chain | Multiply the multipliers |
| Undoing +25% with −25% | Divide by 1.25 |
| Writing +8% as 1.8 | It is 1.08 |
