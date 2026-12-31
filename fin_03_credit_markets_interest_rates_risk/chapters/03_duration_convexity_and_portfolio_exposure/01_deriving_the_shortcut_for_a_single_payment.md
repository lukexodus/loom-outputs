## Deriving the Shortcut for a Single Payment

### Advance Organizer

In March 2023, Silicon Valley Bank disclosed an after-tax loss of about $1.8 billion on roughly $21 billion of bonds it had sold. Market interest rates had risen sharply, so older, lower-rate bonds were worth less. Depositors rushed to withdraw, and regulators closed the bank within days.

A risk analyst needs to answer quickly: **if rates move by this much, roughly what percentage of value does a bond lose?** The bank's bonds made many payments. This unit builds the simpler starting block, a bond with **one** payment.

**Goal.** Derive a one-line estimate of the price change, use it, and test it against the exact price.

**You will need:**

- **Small-change shortcut:** when $x$ is close to zero, $(1+x)^n \approx 1 + nx$.
- **A bond as dated promises:** a zero-coupon bond is a single promise, paying face value $F$ after $T$ years with nothing in between.
- **Bump and reprice:** change the yield, recalculate the price, and compare it with the old price.

**Use this procedure when** there is one payment, the price is $P = F/(1+y)^T$ (yield $y$ compounding once a year), and the yield change $\Delta y$ is small.

> [!question] Entry Prediction  
> A zero-coupon bond pays $1,000 in 10 years. Its yield rises from 4% to 5%, which is 1 percentage point, or 100 basis points. Does its price fall by about **1%**, about **9%**, or about **25%**? Commit to a guess and a reason.

> [!check]- Answer & Why  
> About **9%**. The tempting answer is 1%, matching the rate move. But the higher rate is applied in **each of the 10 years** of discounting, so its effect builds up to roughly ten times as much.

### Conceptual Why + Worked Example

#### Start concrete: reprice it

$$
P_{\text{old}} = \frac{1000}{1.04^{10}} = 675.56 \qquad P_{\text{new}} = \frac{1000}{1.05^{10}} = 613.91
$$

The price falls from $675.56 to $613.91, a change of **−9.13%**. This is bump and reprice, and it is exact for this formula. The shortcut aims to explain *why* the answer is near 10%, the bond's number of years.

#### The route

```mermaid
flowchart TD
    A["Price of one payment: F / (1+y)^T"] --> B["Divide new price by old price: F cancels"]
    B --> C["Factor out (1+y): only x = Δy / (1+y) is left"]
    C --> D["Exact ratio: 1 / (1+x)^T"]
    D --> E["Shortcut 1: (1+x)^T is about 1 + Tx"]
    E --> F["Shortcut 2: 1 / (1+Tx) is about 1 - Tx"]
    F --> G["Estimate: % price change is about -T/(1+y) × Δy"]
    D --> H["Exact repricing"]
    G --> I["Compare the two"]
    H --> I
```

Everything down to the "exact ratio" box is exact. Approximation enters only at the two shortcuts.

#### The derivation, with reasons

**Step 1. Compare new with old.** A percentage change depends on the ratio of new to old.

$$
\frac{P_{\text{new}}}{P_{\text{old}}} = \frac{F/(1+y+\Delta y)^T}{F/(1+y)^T} = \frac{(1+y)^T}{(1+y+\Delta y)^T}
$$

*Why:* $F$ cancels, so a $1,000 bond and a $1 billion bond with the same $T$ and $y$ lose the same **percentage**.

**Step 2. Factor the new bracket.**

$$
1+y+\Delta y = (1+y)\left(1+\frac{\Delta y}{1+y}\right)
$$

*Why:* this pulls out a copy of $(1+y)^T$ that cancels with the top. Writing $x = \Delta y/(1+y)$ leaves

$$
\frac{P_{\text{new}}}{P_{\text{old}}} = \frac{1}{(1+x)^T}
$$

In our example, $x = 0.01/1.04 = 0.009615$.

**Step 3. Apply the small-change shortcut.**

$$
\frac{1}{(1+x)^T} \approx \frac{1}{1+Tx}
$$

*Why:* $x$ is small, so we drop the pieces containing $x^2$, $x^3$ and so on.

**Step 4. Move the change out of the denominator.** Let $u = Tx$. Expanding gives $(1+u)(1-u) = 1 - u^2$. If $u$ is small, $u^2$ is tiny, so this product is nearly 1 and therefore

$$
\frac{1}{1+u} \approx 1-u
$$

**Step 5. Subtract 1 to get the percentage change.**

$$
\boxed{\frac{P_{\text{new}}-P_{\text{old}}}{P_{\text{old}}} \approx -\frac{T}{1+y}\,\Delta y}
$$

This is the **first-order price-change rule**. "First-order" means we keep the part proportional to $\Delta y$ and discard the parts with $\Delta y^2$ or higher powers.

The multiplier $D = T/(1+y)$ is called the **modified duration of a zero-coupon bond**. It is approximately the percentage price change for each 1 percentage point change in yield. The minus sign records that price and yield move in opposite directions.

#### Use it, then test it

1. **Multiplier:** $D = 10/1.04 = 9.615$.
2. **Change in decimals:** 100 basis points is $\Delta y = +0.01$.
3. **Estimate:** $-9.615 \times 0.01 = -0.09615$, or **−9.62%**.
4. **Estimated price:** $675.56 \times (1-0.09615) = 610.61$.
5. **Exact check:** $613.91, or −9.13%.

**The shortcut does not return the exact new price.** Here it is $3.31 too low per bond. Repeating the test with other yield changes shows how far to trust it:

| Yield change | Estimate | Exact | Gap (percentage points) |
| --- | --- | --- | --- |
| +10 basis points | −0.96% | −0.96% | about 0.005 |
| +100 basis points | −9.62% | −9.13% | 0.49 |
| +300 basis points | −28.85% | −24.75% | 4.09 |
| −100 basis points | +9.62% | +10.14% | 0.53 |

The gap is tiny for a small move and much larger for a big one. In all four tests, the exact price is above the estimated price.

This also explains what you saw when bumping and repricing: **longer bonds swing harder** because $T$ sits on top of the multiplier.

### Faded Example

A bank's only assets are zero-coupon government bonds with a market value of $50 million, $T = 8$ and $y = 2\%$. It owes depositors $44 million, so its equity is $6 million. The yield jumps to 4%.

> [!question] Fill the missing steps
>
> 1. $\Delta y = $ ______ (as a decimal)
> 2. $D = $ ______ / ______ $=$ ______
> 3. Estimated percentage change $=$ ______
> 4. Estimated loss on $50 million $=$ ______
> 5. Exact ratio $= (1.02/1.04)^8 = 0.8561$, so the exact loss is ______
> 6. Using the exact loss, equity is now ______
>
> The government is still expected to pay every bond in full. Why is the bank in danger anyway?

> [!check]- Answer & Why
>
> 1. $\Delta y = 0.02$.
> 2. $D = 8/1.02 = 7.843$. Use the **starting** yield, because the change is measured from there.
> 3. $-7.843 \times 0.02 = -15.69\%$.
> 4. About $7.84 million.
> 5. $1 - 0.8561 = 14.39\%$, or about $7.19 million. The estimate overstates the loss by about $0.65 million.
> 6. $6 - 7.19 = -1.19$ million. The assets are now worth less than the deposits.
>
> **Why the danger:** full repayment arrives in 8 years, but depositors can ask for money today. A forced sale happens at today's market value, turning the paper loss into a real one. Depositors who see the shortfall have a reason to run first, so the cash problem and the balance-sheet problem feed each other.
>
> A government backing or a top credit rating speaks to the chance of **default**. It does not stop the market price falling when rates rise.

### Boundary Conditions & Failure Modes

**Large moves and long maturities.** Both shortcuts need $T \times x$ to be small, so a modest-looking rate move can be too large for a long bond. At $y = 4\%$ and $T = 30$:

| Yield change | Estimate | Exact |
| --- | --- | --- |
| +2 percentage points | −57.7% | −43.5% |
| +4 percentage points | −115.4% | −67.8% |

The second estimate implies a negative price, which is impossible for this bond. Reprice exactly when the move is large or precision matters.

**Other limits:**

- **Several payments.** A coupon bond has payments at different dates, so there is no single $T$ to insert. Do not simply use its final maturity.
- **Different pricing formula.** The $(1+y)$ in the denominator comes from once-a-year compounding. With another formula, derive the rule again.
- **Which yield moved.** Use the change in the yield for this bond's maturity. A news report about a short-term rate may not tell you that.
- **Doubtful repayment.** The rule translates a yield change into a price change under a fixed promised payment. It does not tell you whether that payment will be made.
- **Time passing.** The comparison is immediately before and after a shock. It leaves out the price change from moving closer to maturity.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> A fund holds $20 million (market value) of zero-coupon bonds with $T = 12$ and $y = 5\%$. The yield rises by 75 basis points. Estimate the percentage and money change. Then reprice exactly and state the size and direction of the estimate's error.

> [!check]- Answer & Why  
> $D = 12/1.05 = 11.43$ and $\Delta y = 0.0075$.
>
> **Estimate:** $-11.43 \times 0.0075 = -8.57\%$, a loss of about $1.71 million.
>
> **Exact:** $(1.05/1.0575)^{12} - 1 = -8.19\%$, a loss of about $1.64 million.
>
> The estimate overstates the loss by about $0.07 million, because the derivation discarded the higher-power pieces. If you got −857%, you entered 75 basis points as 0.75 instead of 0.0075.

> [!question] 2. Transfer  
> A company treasurer puts $10 million, needed for bills next month, into a top-rated 25-year zero-coupon bond yielding 4%. She says, "The rating is excellent, so the money is safe."
>
> (a) Test her claim against an immediate 1.5 percentage point rise in the yield.
>
> (b) What is the longest maturity for which the **estimated** loss from that shock is no more than 6%?

> [!check]- Answer & Why  
> **(a)** $D = 25/1.04 = 24.04$, so the estimate is $-24.04 \times 0.015 = -36.06\%$, about $3.61 million. The move is large for so long a bond, so reprice: $(1.04/1.055)^{25} - 1 = -30.09\%$, about **$3.01 million**.
>
> Her claim fails. The rating concerns whether the issuer will pay in 25 years, while her bills require a sale next month at whatever price the market offers.
>
> **(b)** Solve $\dfrac{T}{1.04} \times 0.015 = 0.06$, giving $T = 4.16$ years. The exact loss at that maturity is slightly under 6%. A loss is still possible, so a shorter maturity reduces this risk without removing it at 4.16 years.

### Retention Anchors

**Decision triggers**

- One payment and a small yield move: use $-\dfrac{T}{1+y}\Delta y$.
- A large move, a long maturity or a decision that depends on precision: reprice exactly.
- Several payments: this rule is not enough yet.

**Invariants**

- Yield up means price down.
- With the same starting yield, a longer zero has a larger multiplier.
- Face value changes the money amounts, but not the percentage change.

**Error traps**

- Treating a 1 point rate rise as a 1% price fall.
- Entering 100 basis points as 1 instead of 0.01.
- Using $T$ without dividing by $(1+y)$.
- Calling the estimate the exact new price.
- Reading a high credit rating as protection against rate moves.

**Next:** *Duration as a Balance Point* takes up what "how many years" can mean when a bond pays on several dates.
