## Twists and Buckets: Beyond Parallel Shifts

### Advance Organizer

**A concrete failure first.** In March 2023, Silicon Valley Bank sold bonds at a large loss to raise cash, depositors rushed to withdraw, and the bank failed within days. Many of those bonds were high-quality, government-backed securities. Their prices had fallen because interest rates had risen, not because a borrower had missed a payment.

A natural response is "hedge it." This unit shows how a hedge that looks perfect on one number can still lose a great deal.

**Goal.** Split a portfolio's rate risk by maturity, estimate its gain or loss when different rates move by different amounts, and build a position that survives an equal move but loses when the curve changes shape.

**Prerequisite refreshers**

- **The yield curve:** each payment date has its own interest rate.
- **DV01 and portfolios:** DV01 is the dollar change in value for a 1 basis point (bp) rate move, and position DV01s add.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **Parallel shift** | Every maturity's rate moves by the same number of bp. |
| **Steepening / flattening** | The gap (long rate − short rate), called the **slope**, rises / falls. |
| **Maturity-bucket DV01** | DV01 listed separately for each maturity group ("bucket"), not only as one total. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 240" role="img" aria-label="Three yield curve moves: parallel, steepening, flattening" style="width:100%;height:auto">  
<title>Curve moves (svg_diagram)</title>  
<g stroke="currentColor" fill="none" stroke-width="1.5">  
<path d="M25 30V170H205 M245 30V170H425 M465 30V170H645" />  
<g stroke-width="2.5">  
<polyline points="40,125 110,105 190,95" />  
<polyline points="260,125 330,105 410,95" />  
<polyline points="480,125 550,105 630,95" />  
<polyline points="40,90 110,70 190,60" stroke-dasharray="7 5" />  
<polyline points="260,120 330,85 410,50" stroke-dasharray="7 5" />  
<polyline points="480,75 550,75 630,80" stroke-dasharray="7 5" />  
</g>  
<path d="M40 125V90 M36 97L40 90L44 97 M190 95V60 M186 67L190 60L194 67" />  
<path d="M260 125V120 M410 95V50 M406 57L410 50L414 57" />  
<path d="M480 125V75 M476 82L480 75L484 82 M630 95V80 M626 87L630 80L634 87" />  
</g>  
<g fill="currentColor" font-size="13" text-anchor="middle">  
<text x="115" y="18" font-weight="bold">Parallel</text>  
<text x="335" y="18" font-weight="bold">Steepening</text>  
<text x="555" y="18" font-weight="bold">Flattening</text>  
<text x="40" y="188">2y</text><text x="190" y="188">10y</text>  
<text x="260" y="188">2y</text><text x="410" y="188">10y</text>  
<text x="480" y="188">2y</text><text x="630" y="188">10y</text>  
<text x="115" y="208">equal moves</text>  
<text x="335" y="208">long rate rises more</text>  
<text x="555" y="208">short rate rises more</text>  
<text x="330" y="232">solid = before, dashed = after (rate on vertical axis, maturity across)</text>  
</g>  
</svg>

The pictures show rising rates, but the definitions depend only on the **gap**. A curve can steepen while all rates fall, if short rates fall further.

**When this procedure applies:** fixed, known cash flows, modest rate moves, and a question about how value responds to interest rates.

**Two position words.** A **long** position means you own the bond, so you lose when its yield rises. A **short** position means you have borrowed a bond and sold it, so you must buy it back later. You gain when its yield rises and its price falls.

> [!question] Entry Prediction  
> A desk is long $10 million of 2-year zero-coupon bonds (DV01 = $1,900) and short $2 million of 10-year zeros (DV01 = −$1,900). Total DV01 is zero.
>
> Over 2022, the US 2-year yield rose about 368 bp and the 10-year about 236 bp. If moves of that size hit this desk, does it roughly break even, gain, or lose?

> [!check]- Answer & Why  
> **It loses, roughly $250,000.**
>
> - Long 2-year: −1,900 × 368 = −$699,200
> - Short 10-year: +1,900 × 236 = +$448,400
> - Net: **−$250,800**
>
> The tempting answer, "zero DV01, so zero loss," assumes both rates moved equally. They did not. This is only a rough estimate, because moves this large strain the straight-line rule, but the direction and cause of the loss are clear.

### Conceptual Why + Worked Example

#### Rates do not move as one block

| US Treasury yield (approx.) | End 2021 | End 2022 | Change |
| --- | --- | --- | --- |
| 2-year | 0.73% | 4.41% | +368 bp |
| 5-year | 1.26% | 3.99% | +273 bp |
| 10-year | 1.52% | 3.88% | +236 bp |
| Slope (10y − 2y) | +79 bp | −53 bp | −132 bp |

The curve flattened so far that it **inverted**: the 2-year rate ended above the 10-year rate. This connects to *The Boom That Turned*, where a turning credit cycle came with inversion.

#### Why buckets work

A bond's price is the sum of its discounted payments, and each payment is discounted at the rate for **its own date**. So a 2-year payment responds to the 2-year rate, and a 10-year payment to the 10-year rate.

For each bucket:

$$
\text{value change} \approx -(\text{bucket DV01}) \times (\text{that bucket's move in bp})
$$

Then add the buckets. Positive DV01 means you lose when that rate rises. Negative DV01 means you gain.

```mermaid
flowchart TD
    A["Positions and their cash flows"] --> B["Sort into maturity buckets"]
    B --> C["Signed DV01 per bucket: long is +, short is -"]
    C --> D{"Same move in every bucket?"}
    D -->|Yes| E["Change = -(total DV01) x move"]
    D -->|No| F["Change = sum of -(bucket DV01 x bucket move)"]
    E --> G["Zero total DV01 gives a zero estimate"]
    F --> H["Zero total DV01 can still gain or lose"]
```

#### Worked example: the "rate-neutral" desk

Assume both yields start at 5% with annual compounding. Modified durations are then about 1.9 (2-year zero) and 9.5 (10-year zero).

**Step 1. Compute each bucket's DV01** as market value × modified duration × 0.0001. *Why:* this turns each position into dollars per bp, so positions can be compared.

| Bucket | Position | Calculation | DV01 |
| --- | --- | --- | --- |
| 2-year | Long $10m | 10,000,000 × 1.9 × 0.0001 | +$1,900 |
| 10-year | Short $2m | −2,000,000 × 9.5 × 0.0001 | −$1,900 |
| **Total** |  |  | **$0** |

The 2-year position is five times larger because each of its dollars is one fifth as sensitive. Total portfolio duration is also zero.

**Step 2. Test a parallel shift of +50 bp.** *Why:* this is the one question the total answers.

- 2-year: −(1,900)(50) = −$95,000
- 10-year: −(−1,900)(50) = +$95,000
- Net: **$0**

**Step 3. Test other shapes.** *Why:* the total cannot see these.

| Scenario | 2y move | 10y move | 2y result | 10y result | Net |
| --- | --- | --- | --- | --- | --- |
| Flattening | +50 | +10 | −$95,000 | +$19,000 | **−$76,000** |
| Steepening | +10 | +50 | −$19,000 | +$95,000 | **+$76,000** |
| Opposite directions | +30 | −30 | −$57,000 | −$57,000 | **−$114,000** |

The last row is often called a **twist**: the two ends move in opposite directions.

**Step 4. Find what you are really exposed to.** Write the 10-year move as the 2-year move plus the slope change $g$, so $\Delta_{10} = \Delta_2 + g$. With bucket DV01s $B_2$ and $B_{10}$:

$$
\text{change} \approx -B_2\Delta_2 - B_{10}(\Delta_2 + g) = -(B_2 + B_{10})\Delta_2 - B_{10}\,g
$$

Because $B_2 + B_{10} = 0$, only $-B_{10}\,g$ remains. Here that is $1{,}900 \times g$.

The hedge did not remove rate risk. It **exchanged** risk from the overall level of rates for risk from the slope. This desk gains if the curve steepens and loses if it flattens.

#### Where coupon bonds go

A coupon bond belongs in **several** buckets, one for each payment. Take $1 million of a 2-year bond with a 5% annual coupon, priced at par:

| Payment | Present value | DV01 |
| --- | --- | --- |
| Year 1 coupon | $47,619 | about $4.5 |
| Year 2 coupon + principal | $952,381 | about $181.4 |
| Total | $1,000,000 | about $185.9 |

Each payment is treated as its own small zero-coupon bond.

### Faded Example

> [!question] Complete the three-bucket book  
> A fund is **long $4m** of 10-year zeros, **short $10m** of 2-year zeros, and **short $4m** of 5-year zeros. Use modified durations of 1.9, 4.75 and 9.5.
>
> The curve moves: 2-year −10 bp, 5-year +10 bp, 10-year +40 bp.
>
| Bucket | Signed DV01 | Move | Value change |
| --- | --- | --- | --- |
| 2-year | −$1,900 (given) | −10 | −(−1,900)(−10) = −$19,000 |
| 5-year | **(a)** ____ | +10 | **(b)** ____ |
| 10-year | **(c)** ____ | +40 | **(d)** ____ |
| Total | **(e)** ____ |  | **(f)** ____ |
>
> **(g)** What would a parallel +25 bp shift have done?

> [!check]- Answer & Why
>
> - **(a)** −4,000,000 × 4.75 × 0.0001 = **−$1,900**. It is short, so the sign is negative.
> - **(b)** −(−1,900)(10) = **+$19,000**
> - **(c)** 4,000,000 × 9.5 × 0.0001 = **+$3,800**
> - **(d)** −(3,800)(40) = **−$152,000**
> - **(e)** −1,900 − 1,900 + 3,800 = **$0**
> - **(f)** −19,000 + 19,000 − 152,000 = **−$152,000**
> - **(g)** +47,500 + 47,500 − 95,000 = **$0**
>
> **Why:** the parallel test passes, yet the book is long the far end and short the nearer dates. When the 10-year rate rises much more than the others, the loss on the long position is not offset.

### Boundary Conditions & Failure Modes

A zero estimate from bucket DV01 is **not** a promise of zero loss.

**1. Large moves.** DV01 is a straight-line estimate, and price–yield relationships are curved. Reprice the worked desk exactly, starting from 5%:

| Parallel move | First-order estimate | Full repricing |
| --- | --- | --- |
| +200 bp | $0 | about −$26,000 |
| −200 bp | $0 | about −$32,000 |

The desk is short the more convex 10-year bond, so it loses in both large moves.

**2. Moves inside a bucket.** If 7-year and 10-year bonds share one "long" bucket, you have assumed their rates move together. Finer buckets reveal more.

**3. Cash flows that change.** Prepayment and call rights can move a payment from one bucket to another when rates change. Buckets must then be recalculated.

**4. Credit spreads.** A **credit spread** is the extra yield a riskier borrower pays above a government bond. If you hedge a company's bonds by shorting government bonds, the DV01s may match, but a jump in the spread hits only your company bonds.

**5. Top ratings.** A rating such as AAA (the highest grade) is an opinion about the chance of non-payment. It does not say how far the price can fall when rates move, or how badly a large position in that bond can hurt in a rare, extreme week.

**6. Cash timing.** A hedge can require cash through a margin call before the asset it protects produces any cash. The second exit problem shows this.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Build it, then break it  
> You own $5 million of 10-year zeros (modified duration 9.5).
>
> 1. What position in 2-year zeros (modified duration 1.9) makes total DV01 zero?
> 2. Choose a curve move in which both rates rise but you still lose. Calculate the loss.
> 3. A colleague says, "Durations are matched, so rate risk is gone." Reply in two sentences.

> [!check]- Answer & Why  
> **1.** The 10-year DV01 is 5,000,000 × 9.5 × 0.0001 = $4,750. Each $1m of 2-year zeros has a DV01 of $190, so **short 4,750 / 190 = $25 million**.
>
> **2.** Any steepening works. For example, 2-year +10 and 10-year +30:
>
> - 10-year: −(4,750)(30) = −$142,500
> - 2-year: −(−4,750)(10) = +$47,500
> - Net: **−$95,000**
>
> **3.** "Matching removes the first-order effect of an equal move only. We still lose if the curve steepens, and large moves, spreads and cash calls are separate risks."
>
> **Why:** this position is the reverse of the worked desk. It is exposed to steepening, not flattening.

> [!question] Problem 2: A panic week  
> A bank owns $4m of AAA-rated 10-year government zeros (DV01 +$3,800) and is short $20m of 2-year zeros (DV01 −$3,800).
>
> In a panic, moves close to those of 8–13 March 2023 occur: 2-year **−100 bp**, 10-year **−40 bp**. The hedge loss must be paid in cash at once as a margin call. Depositors also withdraw $500,000. The bank has $300,000 of cash, cannot borrow, and no bond defaults.
>
> 1. What is the net value change?
> 2. How much must the bank raise by selling bonds?
> 3. What does the sale do to the hedge?
> 4. Can you treat the cash problem and the value problem separately? How could trouble spread?

> [!check]- Answer & Why  
> **1. Value**
>
> - Bonds: −(3,800)(−40) = +$152,000
> - Short position: −(−3,800)(−100) = −$380,000
> - Net: **−$228,000**
>
> **2. Cash.** It needs 380,000 + 500,000 = $880,000 and has $300,000, so it must sell **$580,000** of bonds. The gain on the bonds is a higher price, not cash in hand.
>
> **3. Hedge.** Selling $580,000 of 10-year bonds removes roughly 580,000 × 9.5 × 0.0001 ≈ $550 of long DV01. The short position is unchanged, so net DV01 is now about **−$550**. The bank loses further if rates keep falling in parallel.
>
> **4. No.** The net loss reduces equity (assets − liabilities). The cash shortage forces a sale, the sale unbalances the hedge, and news of losses may bring more withdrawals. Banks with similar positions could face margin calls at the same moment, and their depositors may start to worry too. That is a **contagion** path.
>
> **Lesson:** a top rating and a zero total DV01 did not prevent either the loss or the cash shortage.

### Retention Anchors

**Decision triggers**

- "Duration is matched" → ask, **"Matched in which buckets?"**
- Long and short positions at different maturities → test steepening and flattening.
- A very large move → reprice fully, or at least check convexity.
- A hedge with margin calls → map **cash timing** as well as value.

**Invariants**

- Bucket DV01s add up to total DV01.
- Value change ≈ −Σ (bucket DV01 × bucket move).
- With two buckets and zero total DV01, the estimate depends only on the change in slope.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "All rates move together." | Each maturity can move by a different amount. |
| "Zero total DV01 means no rate risk." | It covers only a small parallel shift, to first order. |
| Putting a coupon bond entirely at maturity | Place each payment in its own bucket. |
| Dropping the minus sign on a short position | Short DV01 is negative. |
| "AAA and hedged means safe." | Curve shape, extreme moves and cash calls remain. |
