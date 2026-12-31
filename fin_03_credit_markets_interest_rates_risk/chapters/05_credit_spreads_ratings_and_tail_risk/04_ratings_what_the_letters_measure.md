## Ratings: What the Letters Measure

### Advance Organizer

In March 2023, Silicon Valley Bank failed while holding a large stock of US government and government-agency bonds, which carried very high ratings. Interest rates had risen sharply, so the bonds' market value had fallen. When the bank sold some at a loss, large depositors without insurance cover ran.

How can highly rated bonds sit at the centre of a failure? A rating answers only one of the questions a bondholder faces.

Two refreshers:

- **Default Arithmetic:** expected loss = probability of default × loss given default × exposure.
- **Spread Blowouts Without a Single Default:** a bond's price can fall because buyers demand a wider spread, even when every payment still arrives.

| Question about a bond | Does the rating answer it? |
| --- | --- |
| Will the borrower fail to pay, and how bad might that be? | **Yes**, as a ranking |
| What would it sell for today? | No |
| Could I sell it quickly without cutting the price? | No |
| Would many of my borrowers get into trouble at once? | Not from the letters on each bond |

> [!question] Entry Prediction  
> A bond has the highest rating. It pays $100 once, in 20 years. Its yield rises from 2% to 4%, and the rating does not change. About how far does its price fall?  
> (a) Almost nothing (b) About 2% (c) About 30%

> [!check]- Answer & Why  
> **(c).** The price is the present value of $100. A higher discount rate over 20 years shrinks that value a lot. The rating concerns whether the $100 gets paid, not what it is worth today.

### Chunk 1: The Rating Scale

A **rating agency** (such as S&P, Moody's or Fitch) is a company that grades borrowers and their bonds. A **rating** is its opinion of how risky a borrower or bond is **compared with others**, in terms of default or loss from default. The ordered list of grades is the **rating scale**.

| Group | S&P / Fitch | Moody's | Plain reading |
| --- | --- | --- | --- |
| **Investment grade**, top | AAA, AA | Aaa, Aa | Very strong |
| **Investment grade**, middle | A, BBB | A, Baa | Strong to adequate |
| **High yield**, upper | BB, B | Ba, B | Weaker, more easily hurt by bad conditions |
| **High yield**, bottom | CCC, CC, C, D | Caa, Ca, C | Close to default or already in it |

- **The dividing line:** BBB− (Moody's Baa3) is the lowest **investment grade**. BB+ (Ba1) is the highest **high yield** grade, also called speculative grade or "junk".
- **Notches:** small steps within a letter, written +/− or 1, 2, 3 (where 1 is strongest).
- **The name "high yield":** buyers usually demand a wider spread for these weaker borrowers, so the yield is higher.
- **A ranking, not a ruler:** A ranks safer than BBB, but the letter is not a probability, and the steps are not equal in size.

Broadly, S&P and Fitch borrower ratings focus on the likelihood of default, while Moody's bond ratings also weigh how much would be lost.

### Chunk 2: What the Letters Leave Out

#### Price: a worked example

Take the top-rated 20-year bond from your prediction. It has a single payment, so it is a zero-coupon bond.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Price at 2% | $100 / 1.02^{20} \approx 67.30$ | Price is the present value |
| 2. Price at 4% | $100 / 1.04^{20} \approx 45.64$ | Only the discount rate changed |
| 3. Change | $(45.64 - 67.30)/67.30 \approx -32\%$ | Loss relative to the starting price |
| 4. Repayment | Still $100 at maturity | Default risk was not the cause |

In general, a small price change splits into a rate part and a spread part:

$$
\frac{\Delta P}{P} \approx -D_{\text{mod}} \times \Delta r \;-\; D_{\text{spread}} \times \Delta s
$$

Here $D_{\text{mod}}$ is modified duration, $D_{\text{spread}}$ is spread duration, $\Delta r$ is the rate change and $\Delta s$ is the spread change. **The rating appears nowhere as a limit on either part.** A top rating means default is judged very unlikely. It does not mean the worst possible price loss is small.

#### Liquidity and clustering

**Liquidity:** two bonds with the same letter can differ greatly in how easily they sell. One may have buyers every day, the other almost none.

**Clustering** means many borrowers getting into trouble at the same time. Suppose two portfolios each hold 10 bonds, and each bond has a 1-in-100 chance of default this year.

|  | Portfolio A | Portfolio B |
| --- | --- | --- |
| Borrowers | 10 different industries | 10 hotels in one town |
| Expected defaults | $10 \times 0.01 = 0.1$ | $10 \times 0.01 = 0.1$ |
| Chance of many failing together | Lower | Higher: one local disaster hits all |

The individual grades can match while the danger to the holder differs.

A rating can also change. An agency may cut it, sometimes by several notches at once, and the market price often moves before the letter does.

### Chunk 3: Who Must Sell After a Downgrade

A **downgrade** is a cut in a rating. **Downgrade-forced selling** happens when a rule or contract pushes a holder to sell because of that cut. The push comes from the holder's rules, not from the letter itself.

| Holder of a bond cut from BBB− to BB+ | What pushes them | Result |
| --- | --- | --- |
| Fund limited to investment grade | Its written rules on what it may hold | Must sell, often by a set deadline |
| Insurer or bank | Regulations may require more capital (equity) for lower grades | Pressure to sell, not always a ban |
| Borrower who pledged the bond in a repo | Lender may raise the haircut | Must add cash or sell |
| Investor with no rating rule or borrowing | Nothing forces a sale | May hold, or buy |

(svg_diagram) is not needed here; the loop is shown as a flowchart.

```mermaid
flowchart TD
    A["Downgrade: BBB- to BB+"] --> B["Investment-grade-only funds must sell"]
    A --> C["Lenders raise haircuts"]
    C --> D["Borrowers must add cash or sell"]
    B --> E["Many sellers, few ready buyers"]
    D --> E
    E --> F["Price falls further"]
    F --> G["Holders' equity shrinks"]
    G --> D
```

#### Worked example, part 1: the downgrade itself

These numbers are invented. A $100 bond has spread duration 6 and recovery of 40%, so loss given default is 60%.

|  | Before (BBB−) | After (BB+) |
| --- | --- | --- |
| Yearly probability of default | 0.3% | 0.6% |
| Breakeven spread ≈ PD × LGD | 0.18% | 0.36% |

The market spread widens by 150 basis points, so the price change is about $-6 \times 1.50\% = -9\%$. The price is now about **$91**.

Why so much? The breakeven spread rose by only 18 basis points. The other 132 reflect higher risk and liquidity premiums, including buyers demanding a discount to absorb forced sales.

#### Worked example, part 2: a borrower caught in the loop

A holder owns $100 of these bonds, funded with $80 of repo debt and $20 of equity. The haircut is 10%, so equity must be at least 10% of the bond value.

| Stage | Bonds | Debt | Equity | Why |
| --- | --- | --- | --- | --- |
| Start | 100 | 80 | 20 | Requirement of 10 is met |
| Price falls 9% | 91 | 80 | 11 | Equity absorbs the whole loss |
| Haircut rises to 20%, sell 36 | 55 | 44 | 11 | Largest position is $11 / 0.20 = 55$ |
| Price falls another 10% | 49.5 | 44 | 5.5 | Others are selling too |
| Sell 22 | 27.5 | 22 | 5.5 | Largest position is $5.5 / 0.20 = 27.5$ |

One more fall of 20% would wipe out the equity. The table also assumes each sale gets the quoted price. If the first 36 of bonds fetched only 30, equity would drop from 11 to 5.

In a panic, **"cannot fund the position" and "owes more than it owns" feed each other**: lost funding forces sales, sales cut prices, and lower prices destroy equity.

#### Your turn: faded example

> [!question] Complete the steps  
> A holder has $200 of bonds, $170 of repo debt and $30 of equity. After a downgrade the price falls 8% and the haircut rises to 20%.
>
> 1. New bond value = ?
> 2. New equity = ?
> 3. Largest position allowed = ?
> 4. Amount to sell = ?
> 5. What further price fall would wipe out equity after the sale?

> [!check]- Answer & Why
>
> 1. $200 \times 0.92 = 184$.
> 2. $184 - 170 = 14$. The debt does not shrink when the price falls.
> 3. $14 / 0.20 = 70$. Equity must cover 20% of the position.
> 4. $184 - 70 = 114$. The cash repays debt, leaving 56.
> 5. $14 / 70 = 20\%$. An 8% price fall forced the sale of most of the position and left little room for another.

### Discriminative Contrast

| Confusable pair | First | Second |
| --- | --- | --- |
| **Rating vs price** | Opinion on default or loss, revised from time to time | What buyers will pay now |
| **Downgrade vs default** | The opinion got worse; payments may continue | A promised payment is missed or the terms are broken |
| **Default risk vs price risk** | Will the money arrive? | What is the claim worth before it arrives? |
| **Illiquidity vs insolvency** | Cannot raise cash in time | Liabilities exceed assets (in a panic, one can cause the other) |

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Which falls more?  
> Bond X is AAA with modified duration 15. Bond Y is BB with modified duration 1.8. Rates rise 2 points and spreads stay the same. Which price falls more, and which bond is judged more likely to default?

> [!check]- Answer & Why  
> X falls about $15 \times 2\% = 30\%$, and Y about $1.8 \times 2\% = 3.6\%$. Y is judged more likely to default. Duration drives the rate loss; the rating does not. The 30% is a first-order estimate, and convexity would make the actual fall somewhat smaller.

> [!question] 2. The hedged holder  
> You own a $100 bond with modified duration 6 and spread duration 6. An offsetting position cancels its rate moves exactly. The bond is downgraded, its spread widens 150 basis points, and rates **fall** 1 point. Using first-order estimates, what do you gain or lose overall, and what new cash problem might appear?

> [!check]- Answer & Why  
> The bond gains about $6 from rates and loses about $9 from spread, a net loss of $3. The hedge loses about $6. **The total loss is about $9.** The hedge removed the rate effect but not the spread effect. Its $6 loss may also bring a margin call, so cash can be due today.

> [!question] 3. Same letters, same risk?  
> Two portfolios have identical ratings bond by bond. One lends to many industries, the other only to oil drillers. Is their risk the same?

> [!check]- Answer & Why  
> No. The oil portfolio is more exposed to many borrowers weakening together, for example after a large drop in the oil price. The list of letters does not show how the borrowers are linked.

> [!question] 4. Say the model  
> From memory, state what a rating estimates, three things it leaves out, and who must sell after a downgrade.

> [!check]- Answer & Why  
> It estimates **relative** likelihood of default or loss. It leaves out **price, liquidity and clustering**. Those who **must** sell are holders whose rules or funding terms require it, such as investment-grade-only funds or borrowers who cannot meet a higher haircut.

### Retention Anchors

- **A rating ranks; it does not price.**
- **AAA means default is judged very unlikely, not that price losses are small.**
- **The line:** BBB− / Baa3 is investment grade; BB+ / Ba1 is high yield.
- **Three blind spots:** price, liquidity, clustering.
- **Forced sellers come from rules and funding terms.**
- **Downgrade ≠ default**, but a downgrade can still cause large losses.
- **The loop:** downgrade → forced sales → lower price → less equity → more sales.
