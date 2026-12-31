## Convexity: Where the Straight Line Bends

### Advance Organizer

A bank treasurer holds $100 million (market value) of 10-year zero-coupon government bonds yielding 4\%. Yields jump 3 percentage points (300 basis points). Her modified-duration shortcut says she has lost about $28.8 million. Repricing the bonds exactly gives a different answer, millions of dollars away.

Large moves do happen. US short-term policy rates rose more than four percentage points during 2022, and longer-term yields rose by more than two. In March 2023, Silicon Valley Bank disclosed a large loss on bonds sold after their prices had fallen, and depositors then ran. The bend studied here did not cause that failure. It matters for measuring how big such a loss is.

- **Where you are:** you can estimate a price change with modified duration. Now you test how far that estimate can be trusted.
- **Powers and shortcuts refresher:** when $x$ is small, $(1+x)^n \approx 1+nx$, because the pieces containing $x^2$ and higher powers are tiny.
- **Dollar exposure refresher:** DV01 is the dollar price change for a 1 basis point yield move, and the DV01s of positions add up across a portfolio.
- **Problem solved:** what those discarded tiny pieces do when the rate move is not tiny.

This unit uses annual compounding, writes yields as decimals inside formulas, and assumes every promised payment is made on time.

> [!question] Entry Prediction  
> A 3-year zero pays $100 at maturity and yields 4\%, so its price is $88.90. Its modified duration is $3/1.04 = 2.885$.
>
> The shortcut says a 3-point rise costs 8.65% and a 3-point fall gains 8.65%. Is the **exact** loss bigger, smaller or the same? What about the exact gain? Commit to both, with a reason.

> [!check]- Answer & Why  
> **The loss is smaller (8.18%) and the gain is bigger (9.18%).**
>
> At 7% the price is $100/1.07^3 = 81.63$. At 1% it is $100/1.01^3 = 97.06$.
>
> The shortcut assumes price changes at the same speed at every yield. It does not. As yields rise, each further point removes fewer dollars. As yields fall, each further point adds more.

### Concrete-to-Abstract Model

#### The picture: a curve and a straight line

Plot price against yield and you get a curve that bends. This bend is **price–yield curvature**.

The modified-duration shortcut is a straight line that touches the curve at today's yield and has the same steepness there (a *tangent line*). The picture uses a 10-year zero because its bend is easier to see.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 390" role="img" aria-label="(svg_diagram) Price-yield curve of a 10-year zero lying above its straight-line duration estimate on both sides of 4 percent" style="width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>(svg_diagram) Exact price curve versus straight-line duration estimate</title>  
<line x1="70" y1="340" x2="600" y2="340" stroke="currentColor" stroke-width="1" />  
<line x1="70" y1="40" x2="70" y2="340" stroke="currentColor" stroke-width="1" />  
<g fill="currentColor">  
<text x="42" y="272">40</text><text x="42" y="200">60</text><text x="42" y="128">80</text><text x="35" y="56">100</text>  
<text x="62" y="358">0%</text><text x="270" y="358">4%</text><text x="578" y="358">10%</text>  
<text x="315" y="380">Yield</text><text x="20" y="28">Price</text>  
<text x="130" y="68">Rates down: line understates gain</text>  
<text x="222" y="130">Exact price (curve)</text>  
<text x="240" y="265">Duration estimate (straight line)</text>  
<text x="380" y="190">Rates up: line overstates loss</text>  
</g>  
<line x1="278" y1="169" x2="278" y2="340" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" />  
<polyline fill="none" stroke="`#2563eb`" stroke-width="3" points="70,52 122,86 174,117 226,144 278,169 330,191 382,211 434,229 486,245 538,260 590,273" />  
<line x1="70" y1="75" x2="590" y2="309" stroke="`#d97706`" stroke-width="2.5" />  
<line x1="122" y1="86" x2="122" y2="99" stroke="`#dc2626`" stroke-width="4" />  
<line x1="538" y1="260" x2="538" y2="286" stroke="`#dc2626`" stroke-width="4" />  
<line x1="132" y1="74" x2="123" y2="87" stroke="currentColor" stroke-width="1" />  
<line x1="520" y1="195" x2="537" y2="260" stroke="currentColor" stroke-width="1" />  
<circle cx="278" cy="169" r="5" fill="currentColor" />  
</svg>

The curve sits **above** the line on both sides of the starting point. The vertical gap between them is the **large-shock error**: exact result minus straight-line estimate.

#### Finding the missing piece: two periods

Start with the exact price ratio for a zero with $n$ years left, yield $y$ and yield change $\Delta y$:

$$
\frac{P_{new}}{P_{old}}=\left(\frac{1+y}{1+y+\Delta y}\right)^n=\frac{1}{(1+x)^n},\qquad x=\frac{\Delta y}{1+y}
$$

Here $x$ is just the yield change measured relative to $1+y$.

**Step 1: expand the bracket.** For $n=2$, $(1+x)^2 = 1+2x+x^2$. Call the extra part $u=2x+x^2$, so the ratio is $1/(1+u)$.

**Step 2: get rid of the division.** Multiply out this pair:

$$
(1+u)(1-u+u^2)=1+u^3
$$

When $u$ is small, $u^3$ is very small, so $1/(1+u)\approx 1-u+u^2$.

**Step 3: substitute and keep terms up to $x^2$.** We keep $x^2$ because it is the first piece the straight line ignores.

$$
1-(2x+x^2)+(2x+x^2)^2 \approx 1-2x-x^2+4x^2 = 1-2x+3x^2
$$

So the fractional price change is $-2x+3x^2$. The first term is the duration shortcut. The second is new.

> [!question] Faded step: now do three periods  
> $(1+x)^3 = 1+3x+3x^2+x^3$. Set $u=3x+3x^2+x^3$, apply $1-u+u^2$, and keep terms up to $x^2$. What is the fractional price change?

> [!check]- Answer & Why
>
> $$
> 1-(3x+3x^2)+9x^2 = 1-3x+6x^2
> $$
>
> The change is $-3x+6x^2$. The $x^3$ terms are dropped because they are much smaller than the ones kept. The squared term is positive again, and it is larger for the longer bond.

#### The invariant

| Years $n$ | Straight-line term | Squared term |
| --- | --- | --- |
| 1 | $-x$ | $+1x^2$ |
| 2 | $-2x$ | $+3x^2$ |
| 3 | $-3x$ | $+6x^2$ |
| $n$ | $-nx$ | $+\frac{n(n+1)}{2}x^2$ |

The last row holds for any whole number of years. Written in terms of $\Delta y$:

$$
\frac{\Delta P}{P}\approx -D_{mod}\,\Delta y+\tfrac12 C\,(\Delta y)^2,\qquad C=\frac{n(n+1)}{(1+y)^2}\ \text{(zero-coupon bond)}
$$

$C$ is called **convexity**, a number measuring how strongly price bends. The added piece $\tfrac12 C(\Delta y)^2$ is the **convexity correction**.

A coupon bond is a bundle of zeros. With one yield for all its payments, its convexity is the present-value-weighted average of theirs.

### Worked → Faded Practice + Misconception Repair

#### Worked example: 3-year zero, yield 4% to 7%

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Duration | $3/1.04=2.885$ | Gives the straight line's steepness |
| 2. Straight-line change | $-2.885\times0.03=-8.65\%$ | First estimate |
| 3. Convexity | $3\times4/1.04^2=11.09$ | Measures the bend |
| 4. Correction | $\tfrac12\times11.09\times0.03^2=+0.50\%$ | A square is positive |
| 5. Combine | $-8.65\%+0.50\%=-8.15\%$ | The bend softens the loss |
| 6. Check exactly | $81.63/88.90-1=-8.18\%$ | Only 0.03 points away (rounded figures) |

> [!question] Faded example: the same bond, yield 4% to 1%  
> Steps 1 and 3 are unchanged. Complete steps 2, 4 and 5, then compare with the exact price of $97.06.

> [!check]- Answer & Why  
> Straight line: $-2.885\times(-0.03)=+8.65\%$.
>
> Correction: $\tfrac12\times11.09\times(-0.03)^2=+0.50\%$. Squaring removes the minus sign, so the correction stays positive.
>
> Total: $+9.15\%$. Exact: $97.06/88.90-1=+9.18\%$.

#### Repair 1: "Duration alone works for any size of move"

| Bond and rise in yield (from 4%) | Straight line | Exact | Gap in points |
| --- | --- | --- | --- |
| 3-year, +0.1 point | −0.288% | −0.288% | under 0.001 |
| 3-year, +1 point | −2.88% | −2.83% | 0.05 |
| 3-year, +3 points | −8.65% | −8.18% | 0.48 |
| 10-year, +3 points | −28.85% | −24.75% | 4.10 |

Tripling the move from 1 to 3 points makes the gap about nine times larger, because the correction depends on $(\Delta y)^2$. Longer maturity widens it too. The shortcut is very good for small moves and poor for large moves on long bonds.

#### Repair 2: "Convexity is an extra source of loss"

For a plain bond (fixed payments on fixed dates), the correction is **added** whether yields rise or fall. The bond still loses when yields rise, but it loses *less* than the straight line says. When yields fall, it gains *more*.

#### Repair 3: "A top rating means little can go badly wrong"

AAA is the highest grade rating agencies give, meaning they judge default very unlikely. It does not promise a stable price.

Take a hypothetical AAA 30-year zero, with yields rising from 4% to 7%. Its exact price falls **57%** with no missed payment. This is a severe tail risk (a rare but very damaging outcome).

It also shows the limits of both estimates. The straight line says −87%. Adding the correction says −48%, which now *understates* the loss by about 9 points. For long bonds and large shocks, reprice exactly.

#### Repair 4: "A hedge with matching DV01 removes all risk"

A desk holds $1 million of a 10-year zero. It adds an offsetting position that gains when a 2-year zero's price falls, on $5 million of that bond. Both sides have a DV01 of about $962. Assume both yields start at 4% and move by the same amount.

| Yields move | 10-year holding | 2-year offset | Net |
| --- | --- | --- | --- |
| Up 3 points | −$247,500 | +$276,400 | **+$28,900** |
| Down 3 points | +$340,000 | −$301,400 | **+$38,600** |

Matching DV01 matches the **steepness** at the starting point, not the **bend**. The 10-year bends much more than the 2-year position, so a large move leaves money over.

Here the leftover is a gain. A desk holding the exact opposite positions would lose those amounts in **both** directions despite being "hedged." If the two yields moved by different amounts, there could be a further leftover.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> A bank holds $60 million of 2-year zeros and $40 million of 10-year zeros (market values). Both yield 5%, and both yields rise by 2 points.
>
> 1. Estimate the dollar loss using duration alone, then with the convexity correction. Use value-weighted averages for both.
> 2. Explain in two sentences *why* the two estimates differ in that direction.
> 3. A trader holds the reverse of the 10-year holding and nothing else, so she gains exactly what that holding loses. Does the straight line overstate or understate her gain?

> [!check]- Answer & Why  
> **1. Weighted measures**
>
> $D_{mod}=0.6\times\frac{2}{1.05}+0.4\times\frac{10}{1.05}=4.95$
>
> $C=0.6\times\frac{6}{1.05^2}+0.4\times\frac{110}{1.05^2}=43.17$
>
> Duration alone: $-4.95\times0.02=-9.90\%$, a loss of about **$9.90 million**.
>
> Correction: $\tfrac12\times43.17\times0.02^2=+0.86\%$, so the loss is about **$9.04 million**. Exact repricing gives $9.10 million.
>
> **2. Why:** the straight line keeps removing value at the speed that applied at 5%. The true curve flattens as yields rise, so later parts of the move remove less.
>
> **3. Overstates.** The holding loses less than the line predicts, so her mirror-image gain is also smaller. The bend helps the holder of the plain bond and works against whoever holds the reverse.

### Retention Anchors

**Core primitives**

- **Price–yield curvature:** the slope of price against yield changes as yield changes.
- **Convexity correction:** $+\tfrac12 C(\Delta y)^2$, added to the duration estimate.
- **Large-shock error:** exact result minus straight-line estimate.

**Causal edges**

```mermaid
flowchart TD
    A[Larger yield move] --> B[Squared term grows faster than the move]
    C[Longer maturity] --> D[Stronger bend]
    B --> E[Larger straight-line error]
    D --> E
    E --> F[Plain bond: loss overstated, gain understated]
    E --> G[DV01-matched hedge can have a leftover gain or loss]
```

**Boundary conditions**

- The signs above apply to plain bonds with fixed payments, held rather than reversed.
- Duration plus convexity is still an approximation. Reprice exactly when bonds are long or shocks are large.
- A yield-based price estimate says nothing about whether the borrower will pay.
- A portfolio shortcut using one $\Delta y$ assumes all its yields move by that same amount.
