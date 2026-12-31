## Hidden Losses: Book Value vs Market Value

### Advance Organizer

**Where this sits:** Chapter 4 is about how borrowed money makes institutions fragile. This unit asks whether the equity shown on a balance sheet is really there.

**Refreshers:**

- **The Bank That Bought Safe Bonds (ch01.it01):** A bond can be very likely to repay in full and still lose market value when interest rates rise.
- **Duration Gap (ch04.it02):** When assets are more rate-sensitive than liabilities, a rate rise lowers equity measured at market values.
- **Dollar Exposure (ch03.it03):** DV01 is the approximate money a position gains or loses when its yield moves by one basis point.

**Problem solved:** Published accounts may carry some assets at an older value. You will learn to restate them at today's prices and see what is left for the owners.

> [!question] Entry Prediction  
> Lantern Bank (made-up numbers, in millions of dollars) has cash of 9.4 and bonds bought for 90.6. It owes depositors 92.0, so its equity is 8.0.
>
> Interest rates jump, and identical bonds now sell for 78.4. Lantern sells nothing, and no bond payment has been missed.
>
> What equity does its balance sheet show? Could its assets repay every depositor today?

> [!check]- Answer & Why  
> **It can still show equity of 8.0, but it could not repay everyone.**
>
> Cash plus bonds at today's price is $9.4 + 78.4 = 87.8$. Depositors are owed 92.0, so the shortfall is 4.2.
>
> The accounts can show 8.0 because the rules may let Lantern keep reporting the bonds at what it paid, adjusted over time. The number on the page stayed still while the value of the thing it describes fell.

---

### Concrete-to-Abstract Model

#### The concrete case

Lantern's bonds are 5-year zero-coupon bonds that repay 100. When bought, their yield was 2%:

$$
\frac{100}{1.02^5} = 90.6
$$

The yield then jumps to 5%, a rise of 3 percentage points, or 300 basis points:

$$
\frac{100}{1.05^5} = 78.4
$$

Three terms describe what happens next.

| Term | Plain meaning | Lantern |
| --- | --- | --- |
| **Amortized-cost accounting** | Carry a bond at its purchase price, moved gradually toward its repayment value using the *original* yield. Today's rates are ignored. A bond the bank intends and is able to keep until maturity may be labelled **held-to-maturity** and treated this way. | 90.6 |
| **Mark-to-market** | Restate an item at what it would fetch at today's market price. | 78.4 |
| **Unrealized loss** | A fall in market value below the carrying value on an item not yet sold. | $90.6 - 78.4 = 12.2$ |

The **carrying value** (or **book value**) is the number written in the accounts.

#### The same bank, two ways

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img" aria-label="Lantern Bank at book value has equity of 8.0; at market value its assets fall 4.2 short of deposits">  
<title>Book versus market balance sheet (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="12" fill="`#111111`" text-anchor="middle">  
<text x="140" y="22" font-size="14" font-weight="bold">Book value (svg_diagram)</text>  
<text x="480" y="22" font-size="14" font-weight="bold">Market value</text>  
<text x="90" y="50">Assets</text><text x="190" y="50">Claims</text>  
<text x="430" y="50">Assets</text><text x="530" y="50">Claims</text>  
<rect x="40" y="60" width="100" height="18.8" fill="`#cfe8ff`" stroke="`#333333`" />  
<text x="90" y="74" font-size="11">Cash 9.4</text>  
<rect x="40" y="78.8" width="100" height="181.2" fill="`#9ec9f5`" stroke="`#333333`" />  
<text x="90" y="170">Bonds 90.6</text>  
<rect x="140" y="60" width="100" height="184" fill="`#ffe0a8`" stroke="`#333333`" />  
<text x="190" y="155">Deposits 92.0</text>  
<rect x="140" y="244" width="100" height="16" fill="`#b9e6b0`" stroke="`#333333`" />  
<text x="190" y="256" font-size="11">Equity 8.0</text>  
<rect x="380" y="60" width="100" height="18.8" fill="`#cfe8ff`" stroke="`#333333`" />  
<text x="430" y="74" font-size="11">Cash 9.4</text>  
<rect x="380" y="78.8" width="100" height="156.8" fill="`#9ec9f5`" stroke="`#333333`" />  
<text x="430" y="160">Bonds 78.4</text>  
<rect x="380" y="235.6" width="100" height="8.4" fill="`#f8b4b4`" stroke="`#b00020`" stroke-dasharray="4 2" />  
<text x="430" y="262" fill="`#b00020`" font-weight="bold">Shortfall 4.2</text>  
<rect x="480" y="60" width="100" height="184" fill="`#ffe0a8`" stroke="`#333333`" />  
<text x="530" y="155">Deposits 92.0</text>  
<text x="320" y="286">Deposits are the same size on both sides; only the bond value changed.</text>  
</g>  
</svg>

**Economic equity** is assets at market value minus liabilities at market value. Here it is $87.8 - 92.0 = -4.2$. Deposits stay at 92.0 because we assume they can be withdrawn at full value today.

#### A real case: Silicon Valley Bank (SVB)

- [Verified] At the end of 2022, SVB's parent company carried held-to-maturity securities at $91.3 billion, against a market value of $76.2 billion. The $15.1 billion gap was close to its $16.3 billion of total equity. [econbrowser](https://econbrowser.com/?p=48092)
- [Inference] Restating only that one line leaves about $1.2 billion, ignoring tax. That is a partial restatement, so it shows how thin the cushion was and is not a full solvency verdict.
- [Verified] Most of those securities were government or agency-issued mortgage-backed securities with long maturities, and the portfolio's weighted-average duration was 6.2 years. [federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-evolution-of-silicon-valley-bank.htm)
- [Inference] Using your DV01 tool, and treating 6.2 as modified duration: $6.2 \times 76.2 \text{ billion} \times 0.0001$ is about $47 million lost per basis point.

#### The invariant

$$
\text{Economic equity} = \text{Book equity} + \text{asset value changes} - \text{liability value changes}
$$

Here each "change" means **market value minus book value**. An accounting label changes what is *reported*. It does not change what a buyer will pay.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: Harbor Bank (made-up, in millions)

| Line | Book | Market | Why |
| --- | --- | --- | --- |
| Cash | 20 | 20 | Cash does not reprice. |
| Securities already shown at market price | 30 | 30 | Restated already; do not deduct twice. |
| Held-to-maturity bonds | 100 | 80 | Fixed payments, now discounted at higher rates. |
| Variable-rate loans | 50 | 50 | Their interest resets with rates (assume borrowers can still pay). |
| **Total assets** | **200** | **180** |  |
| Deposits | 170 | 170 | Assumed withdrawable at full value today. |
| Long-term fixed-rate debt | 15 | 13 | Its fixed payments are also worth less now. |
| **Equity (assets − liabilities)** | **15** | **−3** |  |

1. **Check the reported sheet:** $200 = 170 + 15 + 15$. Start from accounts that balance.
2. **Find the stale lines:** ask which items have fixed payments and are not yet at market price.
3. **Restate assets:** they fall by 20.
4. **Restate liabilities:** they fall by 2, which *helps* equity because the bank's obligation is worth less.
5. **Reconcile:** $15 - 20 + 2 = -3$.

**Conclusion:** reported equity is positive (15), while economic equity is not (−3).

#### Faded practice: Cedar Bank

Cedar has cash of 10, held-to-maturity bonds carried at 120, and variable-rate loans of 70. It owes deposits of 188 and reports equity of 12. The bonds' DV01 is 0.05 million per basis point.

> [!question] Complete the missing steps
>
> 1. *(Done)* The reported sheet balances: $10 + 120 + 70 = 188 + 12 = 200$.
> 2. Rates rise 200 basis points. Estimated bond loss = ____. Economic equity = ____.
> 3. The rise that takes economic equity to zero = ____ basis points.
> 4. At a 300-basis-point rise, reported equity = ____ and economic equity = ____.

> [!check]- Answer & Why  
> 2. Loss $= 0.05 \times 200 = 10$. Economic equity $= 12 - 10 = 2$. It is still positive, but most of the cushion is gone.  
> 3. Set $12 - 0.05x = 0$, so $x = 240$. At this point the loss equals book equity.  
> 4. Reported equity stays **12**; economic equity is $12 - 15 =$ **−3**. Amortized cost does not respond to the rate move.
>
> **Limit:** DV01 is a straight-line estimate. For ordinary bonds with positive convexity, it overstates the loss from a large rise, so the true zero point is somewhat above 240. For bonds with negative convexity, such as many mortgage-backed securities, the loss can be *larger* than the estimate.

#### Misconception 1: "If it is not in the accounts, it has not happened"

The tempting argument is that Lantern will receive 100 at maturity, so nothing is lost. If rates stay at 5%, the reporting gap does close:

| Years after the shock | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Amortized cost | 90.6 | 92.4 | 94.2 | 96.1 | 98.0 | 100 |
| Market value | 78.4 | 82.3 | 86.4 | 90.7 | 95.2 | 100 |
| Gap | 12.2 | 10.1 | 7.8 | 5.4 | 2.8 | 0 |

But compare what 90.6 could now grow into at 5%:

$$
90.6 \times 1.05^5 = 115.6
$$

Lantern will get only 100, which is **15.6 less**. Discount that shortfall back to today:

$$
\frac{15.6}{1.05^5} = 12.2
$$

That is exactly the unrealized loss. The loss can be taken now as a lower price, or lived through as five years of below-market earnings. If depositors require higher interest to stay, Lantern pays it while its bonds still earn 2%.

#### Misconception 2: "Top-rated bonds cannot produce a disastrous loss"

A **AAA rating** is a rating agency's top grade for the likelihood of being paid as promised. It does not rate how far the price can fall.

**Tail risk** means the chance of a rare, very large loss. Take a top-rated 20-year zero-coupon bond and the same 2% to 5% jump:

$$
\frac{100}{1.02^{20}} = 67.3 \quad\longrightarrow\quad \frac{100}{1.05^{20}} = 37.7
$$

That is a **44% loss with no missed payment**. For Lantern's shorter bonds the loss was 13.5%, which was still enough to erase equity equal to 8% of assets. High leverage turns a moderate price fall into insolvency.

#### Misconception 3: "We hedged, so the risk is gone"

Suppose Lantern had an offsetting position that gained 12.2 in this rate rise. Economic equity would be $-4.2 + 12.2 = 8.0$. The hedge would have worked for this move.

Now suppose rates **fall**, and the hedge loses 9.0:

- A margin call can demand that 9.0 **in cash today**.
- Lantern's cash drops from 9.4 to 0.4.
- The matching gain on the bonds is unrealized and pays no bills unless Lantern sells or borrows against them.

A hedge trades one exposure for others, including cash timing. A partial hedge also leaves the uncovered part exposed.

[Verified] The Federal Reserve's review found that SVB removed interest rate hedges while focusing on short-term profits and on protection against falling rates. [federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-key-takeaways.htm)

#### Misconception 4: "It is only a cash problem, not a solvency problem"

**Illiquidity** means being unable to pay cash when due. **Insolvency** means owing more than your assets are worth.

At the 5% rate, depositors withdraw 30. Lantern has 9.4 in cash, so it sells bonds for the other 20.6 at the market price:

- The bonds sold were carried at about 23.8, so Lantern books a **loss of 3.2**.
- Reported equity falls from 8.0 to **4.8**.
- Economic equity stays at **−4.2**, because Lantern swapped bonds for cash of equal market value.

The sale **reveals** part of the loss; it did not create it. [Verified] Selling held-to-maturity securities can also "taint" the portfolio, forcing the remainder to market value. Lantern's reported equity would then drop to −4.2. [blogs.cfainstitute.org](https://blogs.cfainstitute.org/?p=25144)

```mermaid
flowchart TD
    A["Rates rise"] --> B["Bond market value falls"]
    B --> C["Book equity unchanged, economic equity falls"]
    C --> D["Depositors doubt full repayment"]
    D --> E["Withdrawals: urgent cash need"]
    E --> F["Forced sale of bonds"]
    F --> G["Unrealized loss becomes booked loss"]
    G --> D
    D --> H["Depositors check other banks with similar holdings"]
    H --> I["Possible contagion"]
```

[Inference] In a panic, the two problems cannot be handled separately. Doubt about solvency triggers the cash demand, and the cash demand exposes the solvency gap. Lantern's assets are worth 87.8 against 92.0 of deposits, so whoever waits longest may not be paid in full.

**SVB's sequence:** [Verified] On March 8, 2023, it announced it had sold $21 billion in available-for-sale (AFS) securities, was booking a $1.8 billion after-tax loss, and sought new capital. Deposit outflows were over $40 billion on March 9, and the bank was closed on March 10. [federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-executive-summary.htm)[federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-key-takeaways.htm)

Those *available-for-sale* securities were a separate pile, already shown at market value in the accounts. [Inference] The announcement drew attention to losses and cash pressure that did not begin that day.

---

### Exit Check (Production & Transfer)

> [!question] Northgate Savings (made-up, in millions)
>
| Assets | Book | Market | Liabilities and equity | Book | Market |
| --- | --- | --- | --- | --- | --- |
| Cash | 8 | 8 | Deposits | 180 | 180 |
| AAA held-to-maturity bonds | 150 | 126 | Fixed-rate debt | 10 | 9 |
| Variable-rate loans | 36 | 36 | Equity | 10 | ? |
| Hedge gain (not yet cash) | 6 | 6 |  |  |  |
>
> The manager says: "Our bonds are AAA, we are hedged, and we report positive equity. Any trouble would be only about cash."
>
> 1. Calculate economic equity.
> 2. Depositors withdraw 40. Northgate uses its 8 of cash and sells bonds at market value for the rest. Find reported equity and economic equity afterwards.
> 3. Explain causally why those two figures respond differently, and judge the manager's claim.

> [!check]- Answer & Why  
> **1.** Market assets are $8 + 126 + 36 + 6 = 176$. Market liabilities are $180 + 9 = 189$. **Economic equity is −13.** Check: $10 - 24 + 1 = -13$.
>
> **2.** Northgate must raise 32. Each 126 of market value is carried at 150, so the bonds sold were carried at $32 \times \frac{150}{126} = 38.1$. The booked loss is 6.1, giving **reported equity of 3.9**. **Economic equity stays at −13** (we assume no tax and no forced restatement of the unsold bonds).
>
> **3.** Before the sale, the accounts held the old value. Selling replaces that value with the actual cash price, so book equity falls. Market-value equity already used that price, so it does not change.
>
> **The claim fails:**
>
> - AAA speaks to payment, not to price.
> - The hedge gain of 6 is already counted and is far too small. It is also not spendable cash.
> - Positive reported equity rests on the old bond value.
> - The cash problem and the solvency problem feed each other: assets at market value cannot cover all the liabilities.
>
> If the accounting rules forced the remaining bonds to market value, reported equity would fall further. Including the debt at its market value of 9, it would match the −13; if the debt stayed at book, it would show −14.

---

### Retention Anchors

**Core primitives**

- **Amortized cost:** original price, adjusted toward repayment value at the original yield.
- **Mark-to-market:** value at today's price.
- **Unrealized loss:** value lost on something not yet sold.
- **Economic equity:** market value of assets minus market value of liabilities.

**Causal edges**

- Rates up → fixed payments are worth less today → economic equity can fall while book equity stays put.
- Cash demand → forced sale → hidden loss appears in the accounts.
- Doubt about solvency → withdrawals → more sales → more visible losses → more doubt.

**Boundary conditions**

- At maturity, amortized cost and market value meet if the issuer pays in full. The income given up along the way is still a cost.
- A liability's value can also fall when rates rise, so restate both sides.
- Keeping deposits at full value assumes they can be withdrawn today.
- The examples assume sales at the quoted market price; receiving less would make things worse.
- Positive reported equity alone does not establish that economic equity is positive.
