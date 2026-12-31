## Chapter 2 Synthesis: Bond Prices, Yields and the Curve

All names and numbers below are invented for practice. Assume annual payments and no default.

**Check these three ideas first**, because everything below builds on them:

1. **Present value:** what a future payment is worth today, found by dividing it by (1 + rate)^years.
2. **Equity:** what your assets are worth minus what you owe.
3. **Liquidity vs. solvency:** liquidity asks "can I pay cash when it is due?" Solvency asks "are my assets worth at least what I owe?"

If any of these feels shaky, try explaining it with a payment of 105 due in one year at a 5% rate. It is worth 100 today.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Bond contract"] --> B["List of dated payments"]
    C["Yield curve: one rate per date"] --> D["Discount each payment"]
    B --> D
    D --> E["Add present values: price"]
    E --> F["Yield: the single rate that gives this price"]
    G["Rates change"] --> C
    G --> H["Reprice every payment"]
    H --> I["Price change"]
    J["Maturity and coupon: when value arrives"] --> I
    I --> K["Equity changes"]
    G --> L["Funding cost changes"]
    L --> M["Margin and cash needs"]
    M --> N["Forced sale if cash is short"]
    N --> O["Loss becomes realised"]
    I --> O
```

Read it as one story: **payments → price → yield → price change → effect on you.**

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | What goes wrong if you swap them |
| --- | --- | --- | --- |
| **Coupon rate** vs. **yield** | finding the cash paid | linking those payments to a price | You discount at the wrong rate |
| **Yield** vs. **curve rates** | summarising one bond's price in one number | pricing each payment by its date | You treat one bond's blended rate as the rate for every date |
| **Yield** vs. **return earned** | describing the rate built into today's price | measuring what you actually got | You assume an early sale still earns the yield |
| **Money change** vs. **percentage change** | finding the loss on the amount you hold | comparing sensitivity per unit invested | An expensive bond can look riskier only because it costs more |
| **Curve shape** vs. **curve movement** | comparing short and long rates today | working out whether a price rose or fell | "Inverted" gets misread as "long rates fell" |
| **Unrealised** vs. **realised loss** | the price fell and you still hold the bond | you sold at the lower price | You think not selling means no loss in value |
| **Liquidity** vs. **solvency** | checking cash against deadlines | checking asset value against debts | You pass one test and assume you passed both |

### Interleaved Practice Set

Before calculating, say which question you are answering: **price, yield, sensitivity or survival**.

> [!question] Problem 1: Two dates, two rates  
> The 1-year rate is 3% and the 2-year rate is 5%. A 2-year bond has face value 1,000 and a 4% coupon.
>
> a) What is its price?  
> b) Is it at par, premium or discount?  
> c) Without solving exactly, is its yield below 3%, between 3% and 4%, between 4% and 5%, or above 5%?

> [!check]- Answer & Why  
> **a)** 40 / 1.03 + 1,040 / 1.05² = 38.84 + 943.31 = **982.15**
>
> **b)** **Discount**, because the price is below 1,000.
>
> **c)** **Between 4% and 5%.** At a 4% yield the price would be 1,000, which is too high. At 5% it would be 981.41, slightly too low. So the yield is just under 5%.
>
> **Why:** most of the cash arrives in year 2, so the single yield sits close to the 2-year rate. It is not the simple average of 3% and 5%.

> [!question] Problem 2: Who loses most?  
> You can put 1,000,000 into **one** of these bonds. All yield 5%, and all yields then jump to 6%.
>
> - A: 2-year zero-coupon bond (one payment, at the end)
> - B: 5-year zero-coupon bond
> - C: 5-year bond with an 8% coupon, face value 1,000
>
> Predict the ranking first. Then calculate each loss.

> [!check]- Answer & Why  
> **Ranking, largest loss first: B, C, A.**
>
| Bond | Price change | Loss on 1,000,000 |
| --- | --- | --- |
| A | down 1.88% | about 18,800 |
| B | down 4.63% | about 46,300 |
| C | 1,129.88 → 1,084.25, down 4.04% | about 40,400 |
>
> **Why:** B waits longer than A. C pays more of its value early than B does.
>
> **Trap:** per bond with face value 1,000, C falls by 45.64 and B by only 36.27. But C costs more. With equal money invested, B loses more.

> [!question] Problem 3: "I locked in 5%"  
> Mira buys a 3-year zero-coupon bond, face value 1,000, at a 5% yield. One year later she must sell. The rate for the remaining 2 years is now 7%. What did she earn that year?

> [!check]- Answer & Why
>
> - Purchase price: 1,000 / 1.05³ = 863.84
> - Sale price: 1,000 / 1.07² = 873.44
> - Return: 873.44 / 863.84 − 1 = **1.11%**, not 5%
>
> **Why:** one year of waiting pushed the price up, but the higher rate pushed it down and took away most of the gain. Had she held to maturity, with no default, she would have earned 5% a year on this zero-coupon bond.

> [!question] Problem 4: The curve turns over  
> A bank holds 3-year zero-coupon bonds bought for 100 million at a 5% yield. Their total face value is 115.76 million. It owes depositors 92 million, so equity is 8 million.
>
> The 1-year rate moves from 3% to 6%. The 3-year rate moves from 5% to 5.5%. Deposits now cost the 1-year rate. Ignore the passage of time when repricing.
>
> a) The curve is now inverted. Did the bonds gain or lose value?  
> b) Compare yearly interest earned at the purchase yield with yearly deposit cost.  
> c) Depositors withdraw 30 million, and the bank sells bonds at the new market price. Is it still solvent?

> [!check]- Answer & Why  
> **a)** They **lost** value: 115.76 / 1.055³ = **98.59 million**, a loss of 1.41 million. Equity falls to 6.59 million. "Inverted" describes the shape. The 3-year rate still **rose**.
>
> **b)** Before: 5.00 − 2.76 = **+2.24 million**. After: 5.00 − 5.52 = **−0.52 million**. The zero-coupon bonds also pay no cash until year 3, so cash for deposit interest must come from elsewhere.
>
> **c)** **Yes, on these numbers.** Assets are 68.59 million and deposits are 62 million, leaving 6.59 million. About 0.43 million of the loss is now realised. Selling at market value does not lower market-value equity again. This assumes the sale itself does not push the price down.

**Checkpoint:** explain aloud why Problem 4(a) and Problem 4(b) are two *different* harms. One comes from the 3-year rate, the other from the 1-year rate.

### Novel Transfer Challenge

> [!question] The scholarship promise  
> A foundation has promised to pay 1,000,000 in exactly 10 years. It holds 700,000 of 2-year zero-coupon bonds.
>
> Today the 2-year rate is 4% and the 10-year rate is 5%. Suddenly they fall to 3.5% and 4%.
>
> A trustee says: "Great news. Rates fell, so our bonds went up."
>
> a) Is the trustee right about the foundation's position? Measure **surplus**: assets minus the present value of the promise.  
> b) What if the 700,000 had been in 10-year zero-coupon bonds instead?  
> c) What risk remains with the 2-year bonds, even if rates stop moving today?
>
> Hint: a promise you owe can be priced like a bond.

> [!check]- Answer & Why  
> **a) No.** The bonds rose, but the promise grew much more.
>
|  | Before | After |
| --- | --- | --- |
| Promise: 1,000,000 discounted 10 years | 613,913 | 675,564 |
| 2-year bonds | 700,000 | 706,780 |
| **Surplus** | **86,087** | **31,216** |
>
> **b)** The 10-year bonds would rise to about **770,296**, making surplus **94,732**. Their value arrives when the promise is due, so both respond to the same 10-year rate. Surplus can still change, because the bonds are worth more today than the promise.
>
> **c)** **Reinvestment risk.** The 2-year bonds pay out 8 years before the promise is due. The foundation does not yet know what rate it will get for those 8 years.
>
> **The big idea:** "rates fell" is not automatically good news. Price **both sides**, what you own and what you owe, and compare when each one's cash is dated.

**You have this chapter when** you can take a new situation, list the dated cash on both sides, pick a rate for each date, reprice after a change, and then check both equity and cash.
