## Dollar Exposure: DV01 and Portfolios

### Advance Organizer

On 8 March 2023, Silicon Valley Bank announced that it had sold about $21 billion of bonds to raise cash, taking a loss of about $1.8 billion after tax. Depositors rushed to withdraw, and the bank was closed on 10 March.

The bank had reported the duration of those bonds as about 3.6 years. "3.6 years" does not sound alarming. Treated as modified duration, however, 3.6 on $21 billion means roughly **$7.6 million of value lost for every 0.01 percentage point rise in yields**. The failure had several causes. This unit covers one of them: how to turn a list of bonds into dollars at risk.

**Goal.** Given a holdings list you have never seen, you will:

1. find each position's dollar sensitivity (a **position** is the amount of one bond you hold),
2. add them up,
3. state the estimated loss when every yield moves by the same amount,
4. name the largest contributor.

**What you need already**

- **Duration (previous unit).** Modified duration is Macaulay duration divided by (1 + yield per period), and it gives the approximate percentage price change for a 1 percentage point change in yield.
- **Basis point (bp).** 1 bp = 0.01 percentage point = 0.0001 as a decimal.
- **Weighted average.** Each item counts in proportion to its weight.

**When to use this.** Use it when you hold several interest-bearing positions and need to know how much money a small rate move puts at risk, and where that risk sits.

> [!question] Entry Prediction  
> A fund owns two bonds:
>
> - Bond X: $90 million market value, modified duration 2
> - Bond Y: $10 million market value, modified duration 15
>
> Every yield rises by 1 percentage point. Which bond loses more dollars? Is the portfolio's duration (2 + 15) / 2 = 8.5?

> [!check]- Answer & Why  
> **X loses more.** X falls about 2% of $90M = $1.8M. Y falls about 15% of $10M = $1.5M.
>
> **The portfolio duration is not 8.5.** The total loss is $3.3M on $100M, or 3.3% for a 1 point rise, so the portfolio duration is 3.3.
>
> Duration is a *percentage* sensitivity. To get dollars you must multiply by *how much money is there*. A simple average acts as if $50M sat in each bond.

### Conceptual Why + Worked Example

#### Why the steps work

Percentages of different amounts cannot be added directly. A 2% loss on $90M and a 15\% loss on $10M do not make a 17% loss. Dollar losses *can* be added. So the method converts every position into dollars first.

**Concrete.** You own $10 million of a bond with modified duration 6. Yields rise 1 bp, which is 0.01 percentage point. The price falls about 6 × 0.01\% = 0.06\%. On $10 million, that is **$6,000**.

**Named.**

- **DV01** ("dollar value of one basis point") is that $6,000: the approximate dollar change in value for a 1 bp change in yield.
- **Dollar duration** is modified duration × market value, here 6 × $10M = $60M. It is a scaling number, not a likely loss. Divide it by 10,000 to get DV01. (Some sources scale dollar duration differently, so check the convention.)

**General form.** With $V$ as the market value and $D$ as modified duration:

$$
\text{Dollar duration} = D \times V
$$

$$
\text{DV01} = D \times V \times 0.0001
$$

$$
\text{Estimated loss} \approx \text{DV01} \times \text{rise in yield in bp}
$$

A useful shortcut is that **$1 million at duration 1 has a DV01 of $100**.

#### The procedure

```mermaid
flowchart LR
  A["Holdings list"] --> B["Market value of each position"]
  A --> C["Modified duration of each position"]
  B --> D["DV01 of each position, with sign"]
  C --> D
  D --> E["Add the signed DV01s"]
  D --> F["Compare sizes: largest contributor"]
  E --> G["Multiply by shock in bp: estimated loss"]
```

**Sign rule used here:** a position that *loses* when yields rise has a positive DV01. An offsetting position (a hedge) that *gains* when yields rise has a negative DV01.

#### Worked example

Every yield rises 75 bp. The holdings are:

| Position | What the list says |
| --- | --- |
| A: government notes | Market value $80M, modified duration 1.8 |
| B: corporate bond | Market value $30M, Macaulay duration 6.3, yield 5% (annual) |
| C: AAA government long bond | Face value $15M, price 80 per 100 of face, modified duration 14 |

**Step 1: Get market values.** A and B are given. C is $15M × 0.80 = **$12M**.  
*Why:* a percentage price change applies to what the bond is worth now, not to the amount repaid at maturity.

**Step 2: Get modified durations.** B needs converting: 6.3 / 1.05 = **6.0**.  
*Why:* the price-change rule uses modified duration, not Macaulay duration.

**Step 3: Compute each DV01.**

| Position | $V$ ($M) | $D$ | DV01 = $V$ (in $M) × $D$ × 100 |
| --- | --- | --- | --- |
| A | 80 | 1.8 | $14,400 |
| B | 30 | 6.0 | **$18,000** |
| C | 12 | 14 | $16,800 |
| **Total** | **122** |  | **$49,200** |

*Why the × 100:* $1,000,000 × 0.0001 = $100.

**Step 4: Apply the shock.** $49,200 × 75 = **$3,690,000 estimated loss**, about 3.0% of $122M.  
*Why:* DV01 is the loss per bp, and there are 75 of them.

**Step 5: Name the largest contributor.** It is **B**, at $18,000 of $49,200 (about 37%).

A is the biggest holding and C has the longest duration, yet neither is the biggest risk. If you had wrongly used C's $15M face value, you would have got $21,000 and named the wrong bond.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" width="100%" role="img" aria-label="Three rectangles showing that position B has the largest area, and so the largest DV01, although A is widest and C is tallest" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>(svg_diagram) DV01 as rectangle area</title>  
<text x="20" y="20">(svg_diagram) Width = market value, height = duration, area = DV01</text>  
<line x1="20" y1="210" x2="620" y2="210" stroke="currentColor" stroke-width="1" />  
<rect x="30" y="188.4" width="320" height="21.6" fill="`#5b8def`" fill-opacity="0.55" stroke="`#5b8def`" />  
<rect x="380" y="138" width="120" height="72" fill="`#e8833a`" fill-opacity="0.65" stroke="`#e8833a`" stroke-width="2" />  
<rect x="530" y="42" width="48" height="168" fill="`#3aa876`" fill-opacity="0.55" stroke="`#3aa876`" />  
<text x="190" y="178" text-anchor="middle">A: $14,400 per bp</text>  
<text x="440" y="128" text-anchor="middle">B: $18,000 per bp</text>  
<text x="554" y="34" text-anchor="middle">C: $16,800 per bp</text>  
<text x="190" y="230" text-anchor="middle">$80M wide × 1.8 high</text>  
<text x="440" y="230" text-anchor="middle">$30M × 6</text>  
<text x="554" y="230" text-anchor="middle">$12M × 14</text>  
<text x="320" y="252" text-anchor="middle">Widest is A, tallest is C, largest area is B</text>  
</svg>

#### Cross-check: value-weighted portfolio duration

**Value-weighted portfolio duration** is the weighted average of the durations, using each position's share of total market value as its weight:

$$
D_{\text{portfolio}} = \frac{V_A D_A + V_B D_B + V_C D_C}{V_A + V_B + V_C}
$$

$$
D_{\text{portfolio}} = \frac{80(1.8) + 30(6) + 12(14)}{122} = \frac{492}{122} \approx 4.03
$$

It reproduces the total: 4.03 × $122M × 0.0001 ≈ $49,200.

The simple average is (1.8 + 6 + 14) / 3 ≈ 7.27. That would overstate the risk by about 80%, because it gives the $12M bond the same say as the $80M one.

### Faded Example

Every yield rises 50 bp. Fill in each "?" before opening the answer.

| Position | What the list says | $D$ | Signed DV01 |
| --- | --- | --- | --- |
| D: short-term notes | Market value $200M | 0.9 | +$18,000 |
| E: utility company bond | Market value $50M | 4.4 | ? |
| F: AAA 20-year zero-coupon bond | Market value $6M, yield 5% (annual) | ? | ? |
| G: hedge contract | Gains $15,000 per bp rise in yields | not needed | ? |

> [!question] Complete the calculation
>
> 1. Fill the four blanks (round durations to one decimal).
> 2. Find the total DV01.
> 3. Find the estimated loss.
> 4. Which position adds the most exposure?

> [!check]- Answer & Why
>
> - **E:** 50 × 4.4 × 100 = **+$22,000**.
> - **F:** a zero-coupon bond's Macaulay duration equals its maturity, so $D = 20/1.05 \approx$ **19.0**. DV01 = 6 × 19.0 × 100 = **+$11,400**.
> - **G:** **−$15,000**, negative because it gains when yields rise.
> - **Total:** 18,000 + 22,000 + 11,400 − 15,000 = **$36,400 per bp**.
> - **Loss:** 36,400 × 50 = **$1,820,000**.
> - **Largest contributor:** **E**.
>
> D holds the most money and F has by far the longest duration. E wins because dollar risk depends on the two *multiplied together*.

### Boundary Conditions & Failure Modes

**1. The estimate is for small moves.** DV01 rests on the small-change approximation and on today's values and durations. Treat results for big moves as rough, and recompute after yields have moved.

**2. One shock number assumes all yields move equally.** If they do not, multiply each position's DV01 by *its own* yield change, then add.

**3. A hedge does not remove all risk.** Suppose you add a hedge with DV01 −$49,200 to the worked example. The total DV01 is zero. But if the bond yields rise 50 bp while the yield driving the hedge rises only 30 bp:

$$
\text{Net loss} \approx 49{,}200 \times 50 - 49{,}200 \times 30 = \$984{,}000
$$

A zero total DV01 protects against the equal move it was built for, not against every move.

**4. A AAA rating does not mean a small loss is guaranteed.** A rating is an opinion about default, meaning how likely payments are to be missed. It does not measure price sensitivity. Bond C is AAA, yet a 100 bp rise takes about $1.68M, or 14% of its value, with every payment still expected on time. A top rating also does not rule out a rare, severe credit loss.

**5. Weights break down when net value is near zero.** Some hedge contracts have large DV01 but little or no market value, so a value-weighted duration misses them or becomes meaningless. **Add DV01s instead.**

**6. DV01 measures value, not cash.** It does not tell you whether you will be forced to sell. In a panic, losses and cash shortages feed each other: lower asset values shrink equity, worried depositors withdraw, the bank makes forced sales, and the losses become real. "It is only a cash problem" is not a safe conclusion until you have checked the size of the loss.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Every yield rises 40 bp.
>
| Position | What the list says |
| --- | --- |
| H | Market value $150M, modified duration 0.5 |
| I | Face value $60M, price 95 per 100, modified duration 3.0 |
| J | 10-year zero-coupon bond, market value $20M, yield 6% (annual) |
| K | AAA long bond, market value $5M, modified duration 17 |
>
> Find each DV01, the total, the estimated loss and the largest contributor. A colleague says, "Portfolio duration is about 7.5, and K is our biggest risk." Evaluate both claims.

> [!check]- Answer & Why
>
| Position | $V$ ($M) | $D$ | DV01 |
| --- | --- | --- | --- |
| H | 150 | 0.5 | $7,500 |
| I | 57 | 3.0 | $17,100 |
| J | 20 | 10/1.06 ≈ 9.4 | $18,800 |
| K | 5 | 17 | $8,500 |
| **Total** | **232** |  | **$51,900** |
>
> **Estimated loss:** 51,900 × 40 = **$2,076,000**.
>
> **Largest contributor:** **J**.
>
> **Claim 1 is wrong.** 7.5 is the simple average. The value-weighted figure is 519 / 232 ≈ **2.24**, because most of the money is in low-duration H.
>
> **Claim 2 is wrong.** K has the longest duration but holds only $5M. Its DV01 is less than half of J's.

> [!question] Transfer: a company's hedge  
> A company owns $40M of bonds with modified duration 5. It wants a total DV01 of zero using identical hedge contracts, each of which gains $80 per 1 bp rise in yields and loses $80 per 1 bp fall.
>
> Hedge losses must be paid in cash immediately (a margin call). The company has $500,000 of spare cash.
>
> How many contracts does it need? Then all yields, including the one driving the hedge, **fall** 60 bp. What happens to total value, and what happens to cash?

> [!check]- Answer & Why  
> **Bond DV01:** 40 × 5 × 100 = $20,000.
>
> **Contracts:** solve $80n = 20{,}000$, so $n =$ **250**.
>
> **Value:** the bonds gain about 20,000 × 60 = $1.2M and the hedge loses 80 × 250 × 60 = $1.2M. The net change is about zero.
>
> **Cash:** $1.2M is due now and $500,000 is available, leaving a **$700,000 shortfall**. The bond gain is not spendable cash unless the company sells or borrows.
>
> **Why it matters:** this is a gain–loss timing mismatch. The hedge offset the value change but created a liquidity need. Selling bonds to meet it would also lower the bond DV01, leaving the hedge too large unless it is reduced too.

### Retention Anchors

**Decision triggers**

- "How much do we lose if rates move?" → compute signed DV01s.
- "What is our portfolio duration?" → weight by market value.
- "Where is the risk?" → compare DV01s, not holdings or durations alone.
- "We are hedged." → ask *against which move*, and *who must pay cash when*.

**Invariants**

- DV01 = modified duration × market value × 0.0001.
- Signed position DV01s add to the portfolio DV01.
- $1M at duration 1 ≈ $100 per bp.

**Error traps**

| Trap | Fix |
| --- | --- |
| Averaging durations equally | Use market-value weights |
| Naming the longest bond as the biggest risk | Multiply duration by market value |
| Using face value | Use market value |
| Using Macaulay duration | Convert to modified duration |
| Treating 1 bp as 0.01 | 1 bp = 0.0001 |
| Adding a hedge as positive | A position that gains when yields rise is negative |
| Reading AAA as "price cannot fall much" | Check DV01 separately from the rating |
