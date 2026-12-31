## Multiples Are Compressed DCFs

### Advance Organizer

**Where you are.** You can already build a discounted cash flow (DCF) value, which is the present value of forecast cash. Three earlier tools matter here:

- **Enterprise value** is the value of the whole operating business, for lenders and shareholders together. **Equity value** is the shareholders' part after net debt and other prior claims.
- The **value driver formula** builds value from profit, growth and the return on new capital.
- **WACC** (weighted average cost of capital) is the blended return that lenders and shareholders require.

**The problem.** A seller's adviser says, "This company is going for only 8 times profit. It's a bargain." No forecast is shown. A **valuation multiple** is a value or price divided by one yearly measure of the business, such as profit. "8×" means "eight times that yearly figure."

A multiple looks like a simple price tag, but it contains a whole DCF. This unit shows you how to unpack it.

> [!question] Entry Prediction  
> Two companies each expect operating profit after tax (NOPAT) of 100 million next year. Both will grow 5% a year, and both have a required return of 10%.
>
> - **Anchor Haulage** earns 7.5% on new capital. Its enterprise value is offered at 800 million (8×).
> - **Beacon Devices** earns 25% on new capital. Its enterprise value is offered at 1,400 million (14×).
>
> Which is the better buy? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **Beacon**, even though its multiple is much higher. Growth has to be paid for. Anchor must put back two thirds of its profit to grow 5%, while Beacon needs only one fifth. Beacon's owners therefore receive far more cash from the same profit. The table below shows the arithmetic.

### Concrete-to-Abstract Model

#### 1. Concrete: unpack both prices

The **reinvestment rate** is the share of profit put back into the business: growth divided by the return on new capital. What remains is free cash flow. All money figures are in millions.

| Line | Anchor | Beacon |
| --- | --- | --- |
| Next year's NOPAT | 100 | 100 |
| Reinvestment rate | 5% ÷ 7.5% = 2/3 | 5% ÷ 25% = 1/5 |
| Free cash flow | 33.3 | 80 |
| Value = cash ÷ (10% − 5%) | 667 | 1,600 |
| **Justified multiple** (value ÷ NOPAT) | **6.7×** | **16×** |
| Offered multiple | 8× | 14× |
| Value minus price | **−133** | **+200** |

The "cheap" 8× company is overpriced. The "expensive" 14× company is underpriced.

#### 2. Picture: what sits inside a multiple

```mermaid
flowchart TD
    GR["Growth g"] --> RR["Reinvestment rate = g ÷ R_new"]
    RN["Return on new capital R_new"] --> RR
    RR --> CS["Share of profit left as cash = 1 − g ÷ R_new"]
    GR --> GAP["Gap = r − g"]
    RQ["Required return r, which reflects risk"] --> GAP
    CS --> MU["Multiple M = cash share ÷ gap"]
    GAP --> MU
    MU -. "read backward" .-> Q["What must be true about g, R_new or r?"]
```

#### 3. Abstract: divide the value driver formula by profit

Here $g$ is yearly growth, $r$ is the required return and $R_{\text{new}}$ is the return on new capital.

$$
V = \frac{NOPAT_1 \times (1 - g/R_{\text{new}})}{r - g}
$$

$NOPAT_1$ means next year's NOPAT. Divide both sides by it:

$$
M = \frac{V}{NOPAT_1} = \frac{1 - g/R_{\text{new}}}{r - g}
$$

The size of the profit cancels out. Only **assumptions about growth, return and risk** remain. These are the growth, return and risk **implied by the multiple**.

#### 4. The pattern to remember

This grid holds the required return at 10%.

| Return on new capital | g = 0% | g = 3% | g = 5% | g = 7% |
| --- | --- | --- | --- | --- |
| 7.5% (below required) | 10.0× | 8.6× | 6.7× | 2.2× |
| **10% (equal)** | **10.0×** | **10.0×** | **10.0×** | **10.0×** |
| 15% | 10.0× | 11.4× | 13.3× | 17.8× |
| 25% | 10.0× | 12.6× | 16.0× | 24.0× |
| Extremely high (limit) | 10.0× | 14.3× | 20.0× | 33.3× |

Three landmarks follow, for growth of zero or more:

- **The anchor, $1/r$.** With no growth, or with new returns equal to the required return, the multiple is $1/r$. Here that is 10×.
- **Above the anchor** requires both growth *and* $R_{\text{new}} > r$. Growth alone is not enough.
- **The ceiling, $1/(r-g)$.** This is the limit when growth needs almost no reinvestment. A higher multiple cannot be justified with that $r$ and $g$, however good the business.

#### 5. Match the top with the bottom

**Matching numerator with denominator** means that the top and bottom of the fraction must belong to the same people.

| Top (numerator) | Belongs to | Bottom (denominator) | Required return |
| --- | --- | --- | --- |
| Enterprise value | Lenders and shareholders | NOPAT (before interest) | WACC |
| Equity value | Shareholders only | Net profit (after interest and tax) | Cost of equity |

Cedar and Dune run identical businesses with NOPAT of 100 and no growth. Each has an enterprise value of 1,000. Cedar has no debt. Dune owes 600 at 6% interest, and the tax rate is 25%, so its after-tax interest is 27. For this illustration, assume debt's tax benefit and distress cost exactly offset.

| Measure | Cedar | Dune |
| --- | --- | --- |
| Equity value | 1,000 | 400 |
| Net profit | 100 | 73 |
| Equity value ÷ NOPAT (**mismatched**) | 10× | 4× |
| Enterprise value ÷ NOPAT (matched) | 10× | 10× |
| Equity value ÷ net profit (matched) | 10× | 5.5× |

The 4× is meaningless because it counts only the shareholders' value against profit that also pays lenders.

The 5.5× is valid, but it is not a discount. With no growth, it implies a cost of equity of $73/400 \approx 18.3\%$, against Cedar's 10%. Dune's 6% debt did not make its money cheap overall: the owners now bear larger swings and demand much more.

**Match the year too.** A **forward** multiple divides by next year's expected profit. A **trailing** multiple divides by last year's actual profit. With steady growth, trailing = forward × $(1+g)$, so Beacon's 16× forward is 16.8× trailing. The formula above gives the forward version.

#### 6. Read the multiple backward

A quoted multiple is **one equation with three unknowns**. Fix two using evidence, then solve for the third. To find the required return on new capital:

$$
M(r-g) = 1 - \frac{g}{R_{\text{new}}}
$$

$$
\frac{g}{R_{\text{new}}} = 1 - M(r-g)
$$

$$
R_{\text{new}} = \frac{g}{1 - M(r-g)}
$$

This is your earlier diagnostic question, **"What must be true?"**, applied to a price. It works when $g > 0$. If the bottom of the last fraction is zero or negative, the multiple is at or above the ceiling, and no finite return can justify it.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Meridian Cold Storage

A buyer is offered all of Meridian's shares for **1,200**. Meridian has net debt of **300** and expects NOPAT of **100** next year. Use $r = 10\%$ and $g = 4\%$. The adviser says, "Only 12 times profit."

**Step 1: Match.** The 12× is $1{,}200/100$, which puts equity value over NOPAT. Add the net debt:

$$
EV = 1{,}200 + 300 = 1{,}500 \qquad M = 1{,}500/100 = 15\times
$$

*Why:* the buyer takes on the debt's claim as well as buying the shares.

**Step 2: Locate the landmarks.** The anchor is $1/0.10 = 10\times$. The ceiling is $1/(0.10-0.04) = 16.7\times$.  
*Why:* 15× is possible, but it sits close to the limit, so expect a demanding requirement.

**Step 3: Solve backward.**

$$
R_{\text{new}} = \frac{0.04}{1 - 15 \times 0.06} = \frac{0.04}{0.10} = 40\%
$$

*Why:* this turns "15×" into a claim that can be checked.

**Step 4: Test it against evidence.** Suppose Meridian's record shows about 12% on new capital.

$$
M = \frac{1 - 0.04/0.12}{0.06} = 11.1\times
$$

That gives an enterprise value of 1,111 and an equity value of $1{,}111 - 300 = 811$.  
*Why:* the price of 1,200 exceeds standalone value by about **389**.

**Step 5: Try the other escape route.** Keeping returns at 12%, a 15× multiple needs growth of **7.5% forever**. You can check it: $(1 - 7.5/12) \div (0.10 - 0.075) = 15$.  
*Why:* a buyer might say "growth will be faster." Now that claim has a number.

**Step 6: Verdict.** **Reject at 1,200.** The record supports about 811 for the shares on a standalone basis. Anything more needs separate, named evidence. Even 12% held forever may be generous, because competition tends to fade excess returns.

#### Faded practice: Solstice Packaging

The shares are offered for **630**. Net debt is **270** and next year's NOPAT is **100**. Use $r = 10\%$ and $g = 4\%$. Solstice has been earning about **8%** on new capital. The adviser says, "Just 6.3 times profit."

- **Step 1 (done):** enterprise value is $630 + 270 = 900$, so the matched multiple is 9×.
- **Step 2 (done):** 9× is below the 10× anchor.

> [!question] Your turn: Steps 3 and 4  
> What return on new capital does 9× require? What are the shares worth at the 8% record, and what is your verdict?

> [!check]- Answer & Why  
> **Required return:** $0.04 / (1 - 9 \times 0.06) = 0.04/0.46 \approx 8.7\%$.
>
> **At 8%:** the multiple is $(1 - 0.04/0.08)/0.06 = 8.3\times$. Enterprise value is 833, so equity is about **563**.
>
> **Verdict:** reject or renegotiate. The price of 630 is about 67 too high. The multiple is below the anchor, yet still too high, because the price assumes a better return (8.7%) than the record shows (8%). Both are below the 10% required return, so growth is destroying value.

#### Misconception repair: "A low multiple means the company is cheap"

**Why it feels right.** At the market, a lower price per kilogram of the same rice is a better deal.

**Where it breaks.** A unit of profit is not the same good from one company to another. It can come with different reinvestment needs, growth and risk. Cheapness means **price below value**, so you must compare the offered multiple with the justified one.

| A low multiple may reflect | Example above | Is it a bargain? |
| --- | --- | --- |
| Growth earning less than the required return | Anchor at 8× | No: it was worth 6.7× |
| Higher risk to owners | Dune at 5.5× | Not from the multiple alone |
| A mismatched fraction | Dune at 4× | The number is meaningless |
| A price truly below what the drivers support | Beacon at 14× against 16× | Yes, if the assumptions hold |

The last row shows that a bargain can carry a high multiple.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Two companies each expect NOPAT of 100, have a 10% required return and earn 8% on new capital. One grows 4% a year and the other does not grow. Which deserves the higher multiple, and why?

> [!check]- Answer & Why  
> **The one that does not grow:** 10×, against $(1 - 4/8)/0.06 = 8.3\times$ for the grower.
>
> To grow 4%, the second company must reinvest half its profit. That money earns 8% when investors require 10%, so each amount reinvested is worth less than it costs. Faster growth of this kind produces more future profit but less value.

> [!question] Transfer: a toll-road concession  
> A concession has **12 years** left, after which the road returns to the government for no payment. Free cash flow is expected to be a flat 100 a year, and $r = 9\%$. The seller asks an enterprise value of 1,100 (11× cash flow) and says, "Permanent utilities sell for 12×, so this is a discount."
>
> Is it? What must be true to justify the price? Use $1/1.09^{12} \approx 0.356$.

> [!check]- Answer & Why  
> **No.** The multiple formula in this unit assumes cash flows that continue forever. This one stops.
>
> Take the value of a forever stream and remove the part after year 12:
>
> $$
> V = \frac{100}{0.09} \times (1 - 0.356) \approx 716
> $$
>
> The justified multiple is about **7.2×**, so the buyer would overpay by about **384**.
>
> **What must be true:** yearly cash flow of about $1{,}100/7.16 \approx 154$, roughly 54% above the forecast, for all 12 years.
>
> **Why the trap works:** 11× sits just under the forever value of 11.1×, so it looks reasonable if you overlook the end date. A permanent business's 12× includes years that this buyer will never own.

### Retention Anchors

**Core primitives**

- A multiple is value or price divided by a yearly measure.
- Enterprise value goes with NOPAT and WACC. Equity value goes with net profit and cost of equity.
- State whether the profit is forward or trailing.
- $M = \dfrac{1 - g/R_{\text{new}}}{r - g}$ for enterprise value over next year's NOPAT.

**Causal links**

- Higher risk raises $r$, which lowers the multiple.
- A higher $R_{\text{new}}$ means less reinvestment for the same growth, which raises the multiple when $g > 0$.
- Growth raises the multiple if $R_{\text{new}} > r$, does nothing if they are equal, and lowers it if $R_{\text{new}} < r$.
- Backward reading: match, find the landmarks, solve for one driver, test it against evidence, then give a verdict.

**Boundary conditions**

- The formula assumes constant $g$, $r$ and $R_{\text{new}}$ forever, starting from next year's profit.
- It needs $g < r$. If $g$ exceeds $R_{\text{new}}$, the business needs new money every year, and this steady-state shortcut fails.
- Fading returns or a finite asset life call for a year-by-year DCF.
- A precise multiple is not an accurate one. For Beacon, moving $r$ from 9% to 11% takes the justified multiple from 20× to 13.3×.
