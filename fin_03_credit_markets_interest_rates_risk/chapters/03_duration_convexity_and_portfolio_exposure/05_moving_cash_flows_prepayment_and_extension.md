## Moving Cash Flows: Prepayment and Extension

### Advance Organizer

In March 2023, Silicon Valley Bank failed after depositors rushed to withdraw. At the end of 2022, most of its largest bond portfolio was government-agency mortgage bonds maturing in ten years or more. Such bonds are unlikely to default, yet they had lost much of their market value as interest rates climbed. [federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-evolution-of-silicon-valley-bank.htm)[federalreserve](https://www.federalreserve.gov/publications/2023-April-SVB-Evolution-of-Silicon-Valley-Bank.htm)

Something else had also changed. The bank's duration figure for that portfolio went from 4.1 years at the end of 2021 to 6.2 years a year later. Buying different bonds can move this figure too, so not all of the rise came from the effect studied here. But one cause is built into mortgages: borrowers may repay early, so the real timing can differ greatly from the contract's final date. [sec](https://www.sec.gov/Archives/edgar/data/719739/000071973923000021/sivb-20221231.htm)

**Where you are in the map**

| Unit idea | Question it answers |
| --- | --- |
| Duration (ch03.it02) | Where is the balance point of the payments? |
| Convexity (ch03.it04) | How does the price line bend? |
| **This unit** | What if the payments **move** when rates move? |

**Refresher (ch03.it04):** convexity is the bend in the price–yield curve. A plain fixed-payment bond gains more from a rate fall than it loses from an equal rise.

**Three words to know first**

- A **mortgage** is a loan to buy a home, with the home as collateral.
- A **mortgage bond** here means a bond whose payments come from a pool of many mortgages.
- A **credit rating** such as **AAA** (the top grade) is an opinion about how likely default is.

> [!question] Entry Prediction  
> Two bonds each cost 100, repay a principal of 100 and pay a coupon of 6 per year. No one defaults.
>
> - **Plain bond:** repays principal in year 5, no matter what.
> - **Toy mortgage bond:** repays in year 5 if rates stay at 6%, in year 2 if rates fall to 4%, and in year 8 if rates rise to 8%.
>
> Which bond gains more when rates fall? Which loses more when rates rise? Commit before reading on.

> [!check]- Answer & Why  
> The **plain bond gains more** and the **mortgage bond loses more**. When rates fall, the mortgage bond's above-market coupons are cut short. When rates rise, its below-market coupons last longer. Its timing changes in the unhelpful direction both times.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one homeowner

Ana owes money on a mortgage at 6%.

- **Rates fall to 4%.** She takes a new, cheaper loan and uses it to pay off the old one (refinancing). Her lender gets the money back early and can now lend it again at only about 4%.
- **Rates rise to 8%.** Her 6% loan is now a bargain. She keeps it as long as she can. Her lender is stuck earning 6% while new loans pay 8%.

This introduces the first new idea.

**Prepayment** means repaying principal earlier than scheduled. A **call right** is a bond issuer's right to repay its bond early at a set price, often 100. In both cases, **the borrower chooses and the lender must accept**.

|  | Prepayment | Call right |
| --- | --- | --- |
| Who chooses | Each homeowner | The bond's issuer |
| How it happens | Gradually, across many loans | Usually one decision for the bond or a block of it |
| Rate-driven reason to use it | Refinance more cheaply | Replace expensive debt |
| Who bears the cost | Mortgage bond holder | Callable bond holder |

#### Representational: three rate worlds

Our toy returns all principal on one date. A real pool returns it in many pieces, but the direction of the effect is the same.

| Year | 1 | 2 | 3–4 | 5 | 6–7 | 8 |
| --- | --- | --- | --- | --- | --- | --- |
| Plain bond, any rate | 6 | 6 | 6 each | **106** | 0 | 0 |
| Mortgage, rates 4% | 6 | **106** | 0 | 0 | 0 | 0 |
| Mortgage, rates 6% | 6 | 6 | 6 each | **106** | 0 | 0 |
| Mortgage, rates 8% | 6 | 6 | 6 each | 6 | 6 each | **106** |

#### Worked Example: the mortgage bond when rates rise to 8%

**Step 1: choose the schedule first.** Rates rose, so Ana and her neighbours stay put. Principal moves to year 8. *Why first:* the discounting is wrong if the dates are wrong.

**Step 2: discount the coupons.** The eight one-year-to-eight-year discount factors at 8% add to 5.7466. So the coupons are worth $6 \times 5.7466 = 34.48$.

**Step 3: discount the principal.** It is worth $100 / 1.08^8 = 54.03$.

**Step 4: add.** The price is $34.48 + 54.03 = 88.51$, a loss of **11.49**.

**Compare:** the plain bond, still ending in year 5, is worth 92.01, a loss of only 7.99.

> [!question] Faded Example: rates fall to 4%
>
> 1. Which schedule applies to the mortgage bond?
> 2. Complete: price $= 6 \times 0.9615 + \underline{\hspace{1cm}} \times 0.9246$
> 3. The plain bond is worth 108.90. Compare the two gains.

> [!check]- Answer & Why
>
> 1. Principal returns in year 2, because refinancing is now attractive.
> 2. $6 \times 0.9615 + 106 \times 0.9246 = 103.77$.
> 3. The mortgage bond gains **3.77** and the plain bond gains **8.90**. The mortgage holder loses six of those 6% payment years after year 2: years 3, 4 and 5 compared with the plain bond.

#### The balance point moves

Recall from ch03.it02 that Macaulay duration is the balance point of the payments' present values.

| Balance point, in years | Rates 4% | Rates 6% | Rates 8% |
| --- | --- | --- | --- |
| Plain bond | 4.5 | 4.5 | 4.4 |
| Mortgage bond | **1.9** | 4.5 | **6.5** |

<!-- tapestry-visual:start id=ch03.it05.v1 -->
![Two time-line beams. On the plain bond the large final payment remains at year 5. On the mortgage bond it moves from year 5 to year 8 and the pivot shifts to the right.](Attachments/ch03_it05_v1.jpg)
*Rates rise: the plain bond keeps its dates, while the mortgage bond's principal slides out and pulls its balance point with it.*
<!-- tapestry-visual:end id=ch03.it05.v1 -->

In the picture, coins stand for payments and the pivot for the balance point. The analogy is rough in two ways: the true balance point weighs **present values**, not coin counts, and a real pool shifts gradually.

This is the second new idea. **Extension risk** is the risk that rising rates push principal later, making the bond more rate-sensitive just when rate rises are hurting it.

#### Abstract: measure it by bump and reprice

The duration formula for fixed payments assumes the dates stay put. So use bump and reprice (ch02.it03): move the rate, **update the schedule**, then reprice. With $P_0$ today's price, $P_-$ the price after rates fall and $P_+$ after they rise:

$$
D=\frac{P_- - P_+}{2P_0\,\Delta y}\qquad C=\frac{P_- + P_+ - 2P_0}{P_0(\Delta y)^2}
$$

Here $\Delta y = 0.02$, or 200 basis points.

|  | Duration $D$ | Convexity $C$ |
| --- | --- | --- |
| Plain bond | 4.22 | about $+23$ |
| Mortgage bond | 3.82 | about $-193$ |

The third new idea is **negative convexity**: the price–yield line bends so that an equal-sized rate move costs more than it pays. Duration tends to **rise as rates rise** and **fall as rates fall**.

**Price against rate, three computed points per bond (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" role="img">  
<title>Plain bond bends upward and mortgage bond bends downward (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="400" fill="`#ffffff`" />  
<line x1="70" y1="340" x2="580" y2="340" stroke="`#444444`" />  
<line x1="70" y1="40" x2="70" y2="340" stroke="`#444444`" />  
<g stroke="`#dddddd`">  
<line x1="70" y1="63" x2="580" y2="63" />  
<line x1="70" y1="178.5" x2="580" y2="178.5" />  
<line x1="70" y1="294" x2="580" y2="294" />  
</g>  
<g font-family="sans-serif" font-size="13" fill="`#222222`">  
<text x="36" y="68">110</text>  
<text x="36" y="183">100</text>  
<text x="44" y="298">90</text>  
<text x="90" y="360">4%</text>  
<text x="310" y="360">6%</text>  
<text x="530" y="360">8%</text>  
<text x="290" y="386">Market rate</text>  
<text x="76" y="30">Price</text>  
</g>  
<polyline points="100,76 320,178.5 540,271" fill="none" stroke="`#2b6cb0`" stroke-width="3" />  
<polyline points="100,135 320,178.5 540,311" fill="none" stroke="`#c05621`" stroke-width="3" />  
<line x1="100" y1="76" x2="540" y2="271" stroke="`#2b6cb0`" stroke-dasharray="6 5" />  
<line x1="100" y1="135" x2="540" y2="311" stroke="`#c05621`" stroke-dasharray="6 5" />  
<g fill="`#2b6cb0`"><circle cx="100" cy="76" r="5" /><circle cx="540" cy="271" r="5" /><circle cx="320" cy="173" r="3" /></g>  
<g fill="`#c05621`"><circle cx="100" cy="135" r="5" /><circle cx="540" cy="311" r="5" /><circle cx="320" cy="223" r="4" /></g>  
<circle cx="320" cy="178.5" r="6" fill="`#222222`" />  
<g font-family="sans-serif" font-size="13">  
<text x="112" y="72" fill="`#2b6cb0`">Plain: 108.90</text>  
<text x="112" y="152" fill="`#c05621`">Mortgage: 103.77</text>  
<text x="490" y="258" fill="`#2b6cb0`">92.01</text>  
<text x="490" y="330" fill="`#c05621`">88.51</text>  
<text x="328" y="165" fill="`#222222`">Today: 100</text>  
<text x="300" y="244" fill="`#c05621`">Average: 96.14</text>  
</g>  
</svg>

The solid lines only join computed points; they are not the full curve. The dashed lines show the test. If the average of the two bumped prices is **above** today's price, convexity is positive (plain bond: 100.46). If it is **below**, convexity is negative (mortgage: 96.14).

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

The lender has handed the borrower a choice. The borrower uses it when doing so saves money, which is when it costs the lender.

```mermaid
flowchart TD
  U["Rates rise"] --> U1["Refinancing is unattractive"]
  U1 --> U2["Principal arrives later"]
  U2 --> U3["Balance point moves out"]
  U3 --> U4["Price falls harder"]
  U4 --> S["Pressured holders sell"]
  S -->|"can push yields higher"| U
  D["Rates fall"] --> D1["Refinancing is attractive"]
  D1 --> D2["Principal arrives early"]
  D2 --> D3["Balance point moves in"]
  D3 --> D4["Price gain is limited"]
```

The loop on the left is a **contagion** path. A holder who wants steady rate sensitivity must also sell or add offsetting positions after rates rise. If many do so together, they can amplify the move. How much this matters depends on the market at the time.

#### Boundary conditions

- **Prepayment never fully stops.** People move, sell homes or die even when rates are high.
- **Prepayment is never instant for everyone.** Refinancing has fees and effort, so the limit on gains is soft.
- **Extension has an end.** The loans' contracts set a final date.
- **Penalties matter.** A large enough charge for early repayment weakens the effect.
- **Investors are usually paid for this.** Mortgage bonds tend to offer extra yield in return. Our toy sets both yields at 6% to isolate the timing effect.

#### Misconception 1: "A bond's payment dates are always fixed in advance."

**Predict:** a mortgage bond's final date is 30 years away. Will you wait 30 years for your principal?

**Refute:** usually not. Homeowners repay along the way, at a speed that changes with rates and life events.

**Repair:** some contracts fix **dates**; others fix **rules** that decide the dates. Ask who can change the timing.

#### Misconception 2: "Falling rates help a mortgage bond as much as a plain bond."

**Predict:** you hold $50 million of each toy bond and rates drop 2 points.

**Refute:** the plain holding gains $4.45 million. The mortgage holding gains about $1.89 million.

**Repair:** a price rise depends on keeping the high coupons. Prepayment takes them away when they are most valuable.

#### Misconception 3: "AAA or government backing means low risk of big losses."

**Predict:** nobody in the toy can default. Can it still lose more than 10%?

**Refute:** yes, it lost 11.49%. A rating addresses default, not price swings from rates or timing.

**Repair:** ask two separate questions: "Will I be paid?" and "What is this worth if I must sell before then?" Even the first answer can be badly wrong in rare, severe cases: many AAA-rated mortgage securities were sharply downgraded in 2007–2009.

#### Misconception 4: "Hedging eliminates all risk."

**Worked setup:** you hold $100 million of the mortgage bond. You add an offsetting position that moves exactly opposite to some amount of the plain bond.

**Step 1: match total swings.** The mortgage bond's prices span 15.26 per 100 and the plain bond's span 16.89.

**Step 2: size it.** $100 \times 15.26/16.89 = 90.35$, so offset $90.35 million of plain bond.

**Step 3: rates rise.** Mortgage: $-11.49$. Offset: $+0.9035 \times 7.99 = +7.22$. Net: **$-4.27$ million**.

> [!question] Faded Example: now rates fall 2 points  
> Find the offset's loss and your net result. Which part may demand cash first?

> [!check]- Answer & Why  
> The offset loses $0.9035 \times 8.90 = 8.04$ million. The mortgage bond gains 3.77 million. The net is **−4.27 million** again. The hedge matched the average sensitivity but not the bend. Its losses can also trigger a **margin call** while your mortgage gain is still only a higher price, not cash.

A real case had the same theme, with far more complex securities. Askin Capital told an investor its mortgage strategy was "market neutral", meaning protected against market swings. Its funds had borrowed heavily. In March 1994, margin calls flooded in and lenders sold off nearly all the positions. The SEC also found that the firm had misled investors about performance, so hedging failure is not the whole story. [case-law.vlex.com +2](https://case-law.vlex.com/vid/884522619)

At Silicon Valley Bank, the problem included missing protection. The Federal Reserve's review found it removed hedges while rates were rising. [federalreserve](https://www.federalreserve.gov/publications/2023-April-SVB-Evolution-of-Silicon-Valley-Bank.htm)

#### Misconception 5: "A cash shortage and a worth shortage are separate problems."

A toy bank owns the mortgage bond (100) and 5 in cash. It owes depositors 97, so equity is 8. Rates rise 2 points.

|  | Before | After, at market price | After, at repayment value |
| --- | --- | --- | --- |
| Assets | 105 | 93.51 | 105 |
| Deposits owed | 97 | 97 | 97 |
| Equity | 8 | **−3.49** | 8 |

**Predict:** "We only need time. The bond will repay 100." Is that enough?

**Refute:** time now costs money and has grown longer. Suppose depositors must be paid close to 8%, and the cash earns nothing. The bank pays $97 \times 8\% = 7.76$ a year and receives 6. Repayment has also moved from year 5 to year 8.

If depositors withdraw 20, the bank uses its 5 in cash and must raise 15. It sells $15/0.8851 = 16.95$ of bond principal, locking in a loss of 1.95. If its selling pushes the price lower, the hole deepens.

**Repair:** in a panic, the need for cash forces the question of what assets are worth **now**, and doubts about that worth cause more withdrawals. The two problems feed each other.

---

### Contrasting Cases

Price changes per 100 for a 2-point rate move:

| Case | Rates fall | Rates rise | Verdict |
| --- | --- | --- | --- |
| Plain 5-year bond | +8.90 | −7.99 | Positive convexity |
| Toy mortgage bond | +3.77 | −11.49 | **Negative convexity and extension** |
| **Non-example:** plain 8-year bond | +13.47 | −11.49 | Long, but no extension |

The last two rows lose **exactly the same** when rates rise. The difference shows when rates fall. A plain 8-year bond was always long. The mortgage bond **became** long at the bad time.

**A callable bond** with final date in year 8, callable in year 2, behaves similarly. At 4% the issuer calls it. At 8% the issuer leaves it outstanding.

**When early repayment helps:** suppose you buy the mortgage bond after the rise, for 88.51, expecting year 8. Homeowners unexpectedly move and repay in year 2 while rates remain 8%. Its value rises to 96.43, because you receive 100 sooner. Early payment hurts a holder who paid above the value of getting 100 back, and helps one who bought below 100.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without using the word "convexity", explain why a mortgage bond can lose more from a rate rise than it gains from an equal fall.

> [!check]- Answer & Why  
> Borrowers control the timing. When rates rise they keep their cheap loans, so the holder's below-market payments last longer. When rates fall they refinance, so the holder's above-market payments end sooner. Both responses serve the borrower at the holder's expense.

> [!question] 2. Discrimination  
> Each bond costs 100. Rates move 1 point each way.
>
| Bond | Fall | Rise |
| --- | --- | --- |
| X | +6.2 | −5.7 |
| Y | +2.4 | −5.3 |
| Z | +7.0 | −7.0 |
>
> Which has negative convexity? Does the biggest loss identify it?

> [!check]- Answer & Why  
> **Y.** Its bumped prices average $(102.4+94.7)/2 = 98.55$, below 100. X averages 100.25 (positive). Z averages exactly 100 (no measured bend). Z has the biggest loss but not the negative bend. The **unevenness** between gain and loss matters, not the size of the loss alone.

> [!question] 3. Novel transfer  
> A school fund buys the toy mortgage bond with 100 it needs back in year 5 to pay for a building. What goes wrong if rates fall to 4%? What if they rise to 8%?

> [!check]- Answer & Why  
> **Fall:** the 100 returns in year 2 and must be reinvested at 4%. Over three years it grows to $100 \times 1.04^3 = 112.49$, compared with $100 \times 1.06^3 = 119.10$ at 6%.
>
> **Rise:** the principal is not due until year 8. To get cash at year 5, the fund sells the remaining three years. At 8% they are worth $6 \times 2.5771 + 100 \times 0.7938 = 94.85$, short of 100.
>
> **Why:** the fund's need has a fixed date but the bond's repayment does not.

> [!question] 4. Spiral link (ch03.it02 and ch03.it04)  
> (a) At 8%, why is the mortgage bond's balance point 6.5 years and not 8?  
> (b) An analyst uses only the original 5-year schedule, with modified duration 4.21. What does she predict for a 2-point move, and how wrong is she?

> [!check]- Answer & Why  
> (a) Coupons arrive before year 8. Their present values pull the balance point earlier than the final payment.
>
> (b) She predicts about ±8.42. The actual results are +3.77 and −11.49. She **overstates the price in both directions**: too much gain and too little loss. Her schedule never moved.

---

### Retention Anchors

**Lean primitives**

- **Prepayment or call right:** the borrower may repay early.
- **Extension risk:** higher rates push principal later.
- **Negative convexity:** losses from a rise exceed gains from an equal fall.

**Causal edges**

- Rates up → less refinancing → later principal → higher duration → deeper losses
- Rates down → more refinancing → earlier principal → lower duration → limited gains
- Price falls + withdrawals → forced sale → locked-in losses → possible further withdrawals and selling

**Refuted misconceptions**

- Not every bond has fixed payment dates.
- Falling rates do not help a mortgage bond as much as a comparable plain bond.
- A top rating does not rule out large price losses.
- A hedge can offset one sensitivity and leave the bend.
- In a panic, cash trouble and worth trouble cannot be judged separately.

**Next:** what happens when rates for different maturities move by different amounts.
