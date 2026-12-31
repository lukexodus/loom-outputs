## The Credit Cycle: Why Calm Can Be Dangerous

### Advance Organizer

You have three tools to build on:

- **Credit cycle (ch01.it02):** a boom in easy lending can push borrowing up until lenders pull back and the boom inverts.
- **Leverage (ch04.it01):** when much of an asset is funded with debt, a small fall in its value takes a large share of the owner's equity.
- **Credit spread (ch05.it02):** the extra yield over a safe bond pays for expected loss, plus premiums for bearing risk and for being hard to sell.

This unit turns those into a diagnostic. **The problem:** a lending market can look its healthiest (few defaults, cheap loans, eager lenders) while it is becoming easier to break. You will learn to read where a market sits in the cycle and to say what a turn would break first.

> [!question] Entry Prediction  
> You must lend to one of two markets for the next four years.
>
> - **Market A:** almost no defaults lately. Risky borrowers pay a spread of 250 basis points.
> - **Market B:** many defaults last year. Risky borrowers pay a spread of 800 basis points.
>
> Which is riskier *for a new lender*? Write down your answer and the one extra fact you would most want.

> [!check]- Answer & Why  
> You cannot tell yet, and A may well be the worse deal. Past defaults describe loans already made. Your risk depends on how much the borrower owes, what protections you get, and when the debt must be repaid. B's lenders have just been hurt, so new loans there are often smaller and stricter, and you are paid more for them. That is a tendency to check, not a guarantee.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one company, three moments

All figures are invented. **Northwind Clinics** earns $100 million a year before paying interest. Its **debt multiple** is debt divided by those yearly earnings. It is one way to measure how leveraged a borrower is.

A **covenant** is a promise written into a loan, such as "debt will stay below 5 times earnings." Breaking it lets the lender step in before any payment is missed, for example to demand changes or repayment.

|  | Year 1: cautious market | Year 4: hot market |
| --- | --- | --- |
| Debt | $400m | $700m |
| Debt multiple | 4× | 7× |
| Base rate + spread | 4% + 5% = 9% | 3% + 2.5% = 5.5% |
| Yearly interest | $36m | $38.5m |
| Earnings ÷ interest | 2.8 | 2.6 |
| Covenant | Debt at most 5× earnings | None |

Look at the two interest bills. Debt rose by 75%, but interest rose by only about 7%. **Cheap borrowing hid the extra debt.**

The Year-4 loan must be repaid in full in Year 7. Northwind does not expect to have $700 million in cash. It plans to refinance, which means borrowing anew to repay the old loan.

Now Year 7 arrives in a bad market:

1. Earnings slip 10%, to $90m.
2. The base rate is 5% and the spread is 8%, so a new $700m loan would cost $91m a year. That is more than Northwind earns.
3. Lenders will now lend only 4.5× earnings, which is $4.5 \times 90 = 405$, or $405m.
4. Northwind is **$295m short** on the day its loan is due.

In Year 4, buyers would have paid 10 times earnings for the whole business ($1,000m), well above its $700m debt. In Year 7, a rushed sale fetches 6 times $90m, or $540m. That is less than the debt.

"It only had a cash problem" no longer separates cleanly from "it was insolvent." The inability to refinance forces a sale, and the sale price leaves assets below liabilities.

#### Representational: the maturity wall

Northwind is rarely alone. Loans made in the same hot years tend to fall due in the same later years. A **refinancing wall** is a large block of debt maturing within a short period.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" width="100%" role="img" aria-label="Bar chart of debt maturing in Years 5 to 9 compared with calm and crunch lending capacity">  
<title>Refinancing wall (svg_diagram)</title>  
<text x="320" y="22" text-anchor="middle" font-size="14" fill="currentColor">Debt falling due vs. new lending, bn (svg_diagram)</text>  
<line x1="60" y1="280" x2="630" y2="280" stroke="currentColor" />  
<rect x="90" y="258" width="60" height="22" fill="`#5b8def`" />  
<rect x="195" y="236" width="60" height="44" fill="`#5b8def`" />  
<rect x="300" y="214" width="60" height="66" fill="`#5b8def`" />  
<rect x="300" y="82" width="60" height="132" fill="`#d9654a`" />  
<rect x="405" y="214" width="60" height="66" fill="`#5b8def`" />  
<rect x="405" y="137" width="60" height="77" fill="`#d9654a`" />  
<rect x="510" y="225" width="60" height="55" fill="`#5b8def`" />  
<line x1="60" y1="60" x2="630" y2="60" stroke="currentColor" stroke-dasharray="7 5" />  
<line x1="60" y1="214" x2="630" y2="214" stroke="currentColor" stroke-width="2" />  
<text x="630" y="52" text-anchor="end" font-size="13" fill="currentColor">Calm: 200</text>  
<text x="630" y="207" text-anchor="end" font-size="13" fill="currentColor">Crunch: 60</text>  
<text x="330" y="152" text-anchor="middle" font-size="12" fill="`#ffffff`">gap 120</text>  
<text x="435" y="180" text-anchor="middle" font-size="12" fill="`#ffffff`">gap 70</text>  
<text x="120" y="300" text-anchor="middle" font-size="12" fill="currentColor">Y5: 20</text>  
<text x="225" y="300" text-anchor="middle" font-size="12" fill="currentColor">Y6: 40</text>  
<text x="330" y="300" text-anchor="middle" font-size="12" fill="currentColor">Y7: 180</text>  
<text x="435" y="300" text-anchor="middle" font-size="12" fill="currentColor">Y8: 130</text>  
<text x="540" y="300" text-anchor="middle" font-size="12" fill="currentColor">Y9: 50</text>  
</svg>

The horizontal lines show how much lenders will newly lend for refinancing each year. In a calm market, every bar fits underneath. In a bad one, Years 7 and 8 leave $190bn with no new loan to replace it.

That bad market has a name. A **credit crunch** is a sharp fall in the supply of new lending, so that even sound borrowers struggle to get loans on workable terms. A higher spread changes the *price* of a loan. A crunch also cuts the *quantity* available.

#### Abstract: the four gauges

Two more terms describe how the hot market got there:

- **Spread compression:** spreads shrink, and the gap between strong and weak borrowers narrows. For example, strong borrowers go from 120 to 80 basis points while weak ones go from 650 to 250. The gap falls from 530 to 170.
- **Covenant erosion:** loan protections weaken. Limits are loosened or removed, or "earnings" is redefined to include hoped-for gains. If Northwind's lender counts $125m of "adjusted" earnings instead of $100m, the 7× debt multiple appears to be 5.6×.

| Gauge | Ask | Cautious phase | Hot phase | Turn |
| --- | --- | --- | --- | --- |
| **Spreads** | What is risk paid? | Wide | Compressed | Jumping wider |
| **Leverage** | How much is owed? | Lower | Rising | Exposed as earnings or prices fall |
| **Terms** | What protects lenders? | Strict | Eroded | Tightening sharply on new loans |
| **Maturities** | When must it be repaid? | Manageable | Wall building, often unnoticed | Wall meets scarce lending |

> **Invariant rule:** judge fragility from all four gauges together. A low default count is not one of them.

---

### First-Principles Mechanism & Misconceptions

#### Why calm can produce danger

```mermaid
flowchart TD
    A["Calm: few defaults"] --> B["Lenders feel safe and compete"]
    B --> C["Spreads compress"]
    B --> D["Covenants erode"]
    C --> E["Borrowers take on more debt"]
    D --> E
    E --> F["Weak borrowers refinance easily"]
    F -->|"holds defaults down"| A
    E --> G["Refinancing wall builds"]
    G --> H["Trigger: rates rise or earnings fall"]
    H --> I["Spreads widen, lenders lose money"]
    I --> J["Credit crunch"]
    J --> K["Maturing debt cannot be replaced"]
    K --> L["Forced sales and defaults"]
    L -->|"more losses"| J
    L --> M["Repair: less debt, strict terms, wide spreads"]
    M -->|"eventually"| A
```

Four forces drive the upper loop:

1. **Recent history looks clean.** Lenders who estimate default probability from recent years get a low number and accept a low spread.
2. **Competition punishes caution.** A lender who insists on strict covenants may lose the deal to one who does not.
3. **Rising asset prices flatter leverage.** When collateral is worth more, the same loan looks safer, so a bigger one gets approved.
4. **Easy refinancing hides weakness.** A borrower who cannot repay simply borrows again. Low defaults are then partly a *result* of easy credit, not proof that borrowers are strong.

#### Misconception 1: "Tight spreads prove risk is low"

> [!question] Predict  
> A loan pays a 250 basis point spread. You expect to lose 60% of the money if the borrower defaults. Ignoring other premiums, what yearly default probability would use up the whole spread?

> [!check]- Answer & Why  
> The breakeven condition is spread = probability of default × loss given default.
>
> $$
> p = \frac{0.025}{0.60} \approx 4.2\%
> $$
>
> Above about 4.2% a year, expected loss alone exceeds the extra yield. The spread tells you how much cushion you are being paid. It does not tell you what the default probability will turn out to be.

**Refute.** Suppose lenders assume a 1% default probability and a 60% loss. Expected loss is 60 basis points, so 250 looks generous. In a turn, default probability is 8% and the loss is 70%. Expected loss is then 560 basis points, far above the 250 being paid.

A historical case: the spread on a widely followed US high-yield bond index was below 300 basis points in mid-2007 and above 2,000 in December 2008.

**Repair.** A spread is the market's current *price* of risk. It can be wrong, and a low price leaves little room for error. It also leaves prices lopsided. Take a bond with a spread duration of 4, starting at 250:

| Spread moves to | Approximate price change |
| --- | --- |
| 150 (tighter by 100) | +4% |
| 900 (wider by 650) | −26% |

These are first-order estimates, so the large move is rough. The point stands: from an already tight level, there is usually much more room to widen than to tighten.

The boundary also matters. Tight spreads do not prove risk is *high* either. They may be reasonable if debt is modest, terms are strong and maturities are spread out.

The same care applies to ratings. A top rating such as AAA is a judgment about credit quality made with current information. It is not a promise that the price cannot fall hard or that the rating will survive a turn.

#### Misconception 2: "Good times make lenders steadily more careful"

> [!question] Predict  
> A lender has had five years with almost no losses. Is its sixth-year lending more likely to be stricter or looser than its first?

> [!check]- Answer & Why  
> Often looser. Experience could teach caution, but clean results raise confidence, boost capital available to lend, and put pressure on staff to match competitors. Each loosened deal that performs well appears to justify the next.

**Refute.** Northwind's Year-4 lender had more years of good data than its Year-1 lender, yet lent nearly twice the multiple, with no covenant, at half the spread.

**Repair.** Caution often rises most sharply *after* losses, exactly when borrowers most need loans. This is a strong tendency, not a law. Individual lenders and regulators can and do resist it.

#### What a turn breaks first

A common order is below. [Inference] It follows from how quickly each item gets tested, and a particular crisis can differ.

1. **Prices** of risky debt fall as soon as spreads widen. No default is needed.
2. **Leveraged holders with short funding** come next. A fund with $10 of equity, $90 of repo borrowing and $100 of bonds is at 10× leverage. A 26\% price fall loses $26, more than all its equity.
3. **Borrowers with near maturities and thin earnings** fail to refinance.
4. **Borrowers with distant maturities** are tested only if the trouble lasts.

Repo speeds up step 2. A 5% haircut permits up to 20× leverage, but a 20% haircut permits only 5×. A fund at 20× must then add equity or sell, and selling pushes prices down for other holders.

---

### Contrasting Cases

|  | Case 1 | Case 2 | Case 3 | Non-example |
| --- | --- | --- | --- | --- |
| Spreads | Tight | Tight | Wide | One firm's spread jumps |
| Borrower leverage | Low | High | Falling | Others unchanged |
| Terms | Strict | Eroded | Strict | Others unchanged |
| Maturities | Spread out | Wall in 2 years | Already pushed out | Others unchanged |
| Diagnosis | Thinly paid, structurally sturdy | Late cycle, fragile | Repair after a turn | Not a market turn |

- **Cases 1 and 2** have the same spreads and very different fragility. Spreads alone cannot separate them.
- **Case 3** *feels* most frightening, but its fragility may be falling.
- **The non-example:** if one company's accounting fraud is revealed, its spread can soar with no credit crunch. A crunch is a pull-back in lending across many borrowers.

#### Worked example: placing a market

**Facts:** A property lending market has spreads down from 500 to 200. Debt multiples are up from 5× to 8×. Most new loans dropped their debt limit. Half of all debt falls due in two years. Lenders are funded largely by short-term borrowing.

| Step | Reading | Why this step |
| --- | --- | --- |
| 1. Spreads | Compressed | Little cushion against losses, and room to widen |
| 2. Leverage | Up sharply | A smaller fall in value leaves debt above assets |
| 3. Terms | Eroded | Lenders cannot act early |
| 4. Maturities | Wall in two years | There is a date by which lending must still be open |
| 5. Funding | Short-term | Lenders themselves may face a run |
| **Place it** | Late cycle | All gauges point the same way |
| **First break** | Loan prices, then the short-funded lenders, then borrowers at the wall | Order follows how soon each is tested |

#### Faded example: your turn

**Facts:** Spreads have just jumped from 250 to 700. Borrower leverage is high. Old loans have no covenants. Very little debt matures for four years. One large holder funds its loans with overnight repo.

> [!question] Complete the diagnosis
>
> 1. Where in the cycle is this market?
> 2. What breaks first, and why?
> 3. Does the distant maturity date make everyone safe?

> [!check]- Answer & Why
>
> 1. **At the turn.** Spreads are widening sharply, while the leverage and weak terms built earlier are still in place.
> 2. **The overnight-funded holder.** Its losses show up in market prices immediately, and its lender can raise the haircut or refuse to renew the next day.
> 3. **No.** It gives borrowers time, but holders still face price losses and funding pressure. Forced sales can also make new lending scarcer. If conditions recover within four years, many borrowers may refinance. If not, the wall arrives.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain how a very low default rate can coexist with, and even result from, rising fragility.

> [!check]- Answer & Why  
> Easy credit lets weak borrowers refinance instead of defaulting, so measured defaults stay low. Those low figures encourage tighter spreads and looser terms, which allow still more debt. The weakness is postponed and enlarged, and it shows when new lending stops.

> [!question] 2. Discrimination  
> Which is a credit crunch?
>
> - **(a)** Spreads rise by 150 basis points, but sound firms can still borrow what they need.
> - **(b)** Banks cut new loans sharply, and profitable firms with little debt cannot renew their credit.

> [!check]- Answer & Why  
> **(b).** The defining feature is a sharp fall in the supply of credit that reaches sound borrowers. Case (a) is a repricing: loans cost more but remain available. It could develop into a crunch, but it is not yet one.

> [!question] 3. Novel transfer  
> A bank holds long-dated bonds of highly leveraged companies. It has offset its interest-rate risk with a hedge. Its deposits are mostly uninsured and concentrated among a few large customers. Credit spreads are very tight, covenants are weak, and the companies must refinance in 18 months.
>
> Name what the hedge does not protect against, and trace one path by which this bank could fail.

> [!check]- Answer & Why  
> A hedge against interest rates does not cover **spread widening**, **defaults** or **deposit flight**. It can also create its own cash demands if gains and losses arrive at different times.
>
> One path: spreads widen, so bond values fall. Large uninsured depositors notice and withdraw. The bank sells bonds into a weak market or borrows against them at higher haircuts. Sales lock in losses and push prices lower, equity shrinks, and more depositors leave. What began as a need for cash becomes insolvency. The companies' maturity wall adds a second wave of losses if they cannot refinance.

> [!question] 4. Spiral link: yield curve and repo  
> The yield curve is inverted, spreads are tight, and a fund buys 5-year corporate bonds using overnight repo. A colleague says, "Inversion gives us the exact date of the turn, and until then the spread is free income." Correct both claims.

> [!check]- Answer & Why  
> **Timing:** an inverted curve has preceded several recessions, but the delay has varied widely and it is not certain. It is a warning signal, not a timer. With short rates above long rates, overnight funding can also cost a large share of what the bonds earn, or more.
>
> **"Free income":** the spread is payment for risk. The fund must renew its borrowing every day while holding a five-year asset. A wider spread cuts the bond's value, and a higher haircut demands more equity at the same moment. Either can force a sale.

---

### Retention Anchors

**Primitives**

- **Spread compression:** risk earns less, and weak borrowers are priced closer to strong ones.
- **Covenant erosion:** lenders lose their early-warning and early-action rights.
- **Refinancing wall:** much debt falls due close together.
- **Credit crunch:** the supply of new credit drops sharply, even for sound borrowers.

**Causal edges**

- Calm → competition → cheaper and looser credit → more debt.
- Easy refinancing → fewer defaults today → more confidence → more fragility.
- Trigger + leverage + short funding → forced sales → lower prices → tighter credit.
- Failure to refinance + forced-sale prices → a cash problem can become insolvency.

**Refuted**

- ~~Tight spreads prove low risk.~~ They show that risk is cheaply priced today.
- ~~Good times make lenders steadily more careful.~~ Calm often loosens standards.

**Field question:** *What is paid, what is owed, what protects the lender, and when is it due?*
