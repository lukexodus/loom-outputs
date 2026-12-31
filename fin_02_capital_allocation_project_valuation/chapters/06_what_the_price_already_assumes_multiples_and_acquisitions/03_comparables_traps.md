## Comparables Traps

### Advance Organizer

In the last unit you saw that a **multiple** (price divided by a profit measure) is a discounted cash flow (DCF) valuation squeezed into one number. This unit covers what goes wrong when you **borrow** that number from other companies.

A **comparables valuation** takes similar companies, called **peers**, reads their multiples, and applies one to the company you care about (the **target**). It looks objective, but it rests on three choices:

1. **Which peers?**
2. **Which year's profit?**
3. **Which profit measure?**

Your job is to see how each choice moves the answer.

**Two terms used throughout:**

- **Enterprise value (EV)** is the value of the operating business, belonging to lenders and owners together.
- **EBITDA** is operating profit *before* subtracting depreciation and amortisation. Amortisation is depreciation's twin for non-physical assets, such as purchased software or licences. EBITDA also comes before interest and tax.

> [!question] Entry Prediction  
> Two logistics companies each expect EBITDA of 100 million next year. Both grow 3% a year, and investors require 10% from both.
>
> - **The broker** arranges freight loads and owns almost no trucks.
> - **The fleet owner** buys and runs its own trucks.
>
> The broker is worth about 8.7 times EBITDA. What is the fleet owner worth?
>
> (a) About 8.7×, since it has the same industry, profit and growth  
> (b) A little less, about 8×  
> (c) Less than half as much

> [!check]- Answer & Why  
> **(c), about 4.0×.** The fleet owner must keep spending heavily to replace worn trucks. EBITDA is measured *before* that wear is counted, so equal EBITDA does not mean equal cash. It also earns less on each new unit of money it invests, as shown below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete, follow 100 of EBITDA

Assume a 25% tax on operating profit. We also assume that yearly depreciation roughly equals the cash needed to replace worn assets.

One more refresher: **return on new invested capital (RONIC)** is the extra yearly after-tax operating profit earned per unit of *new* money invested. To grow at rate $g$, a firm must reinvest the fraction $g / \text{RONIC}$ of its after-tax operating profit (NOPAT).

| Line (millions, next year) | Broker | Fleet owner |
| --- | --- | --- |
| EBITDA | 100 | 100 |
| Depreciation | 10 | 50 |
| Operating profit | 90 | 50 |
| Tax at 25% | 22.5 | 12.5 |
| **NOPAT** | **67.5** | **37.5** |
| RONIC | 30% | 12% |
| Reinvestment for 3% growth | 10% of NOPAT = 6.75 | 25% of NOPAT = 9.375 |
| **Free cash flow** | **60.75** | **28.125** |
| EV = free cash flow ÷ (10% − 3%) | **867.9** | **401.8** |
| **EV / EBITDA** | **8.7×** | **4.0×** |

#### Step 2: Representational, where the 100 goes

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 210" role="img" font-family="sans-serif" font-size="12">  
<title>Where 100 of EBITDA goes: broker versus fleet owner (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="210" fill="`#ffffff`" />  
<text x="10" y="20" font-size="14" font-weight="bold" fill="`#111111`">Where 100 of EBITDA goes (svg_diagram)</text>  
<text x="10" y="62" fill="`#111111`">Broker</text>  
<rect x="120" y="40" width="50" height="36" fill="`#f4a582`" />  
<rect x="170" y="40" width="112.5" height="36" fill="`#cccccc`" />  
<rect x="282.5" y="40" width="33.75" height="36" fill="`#fddc7a`" />  
<rect x="316.25" y="40" width="303.75" height="36" fill="`#92c5de`" />  
<g fill="`#111111`" text-anchor="middle">  
<text x="145" y="62">10</text>  
<text x="226" y="62">22.5</text>  
<text x="299" y="62">6.75</text>  
<text x="468" y="62">60.75</text>  
</g>  
<text x="10" y="122" fill="`#111111`">Fleet owner</text>  
<rect x="120" y="100" width="250" height="36" fill="`#f4a582`" />  
<rect x="370" y="100" width="62.5" height="36" fill="`#cccccc`" />  
<rect x="432.5" y="100" width="46.9" height="36" fill="`#fddc7a`" />  
<rect x="479.4" y="100" width="140.6" height="36" fill="`#92c5de`" />  
<g fill="`#111111`" text-anchor="middle">  
<text x="245" y="122">50</text>  
<text x="401" y="122">12.5</text>  
<text x="456" y="122">9.4</text>  
<text x="550" y="122">28.1</text>  
</g>  
<rect x="30" y="170" width="14" height="14" fill="`#f4a582`" /><text x="50" y="182" fill="`#111111`">Replace worn assets</text>  
<rect x="210" y="170" width="14" height="14" fill="`#cccccc`" /><text x="230" y="182" fill="`#111111`">Tax</text>  
<rect x="290" y="170" width="14" height="14" fill="`#fddc7a`" /><text x="310" y="182" fill="`#111111`">Invest to grow</text>  
<rect x="440" y="170" width="14" height="14" fill="`#92c5de`" /><text x="460" y="182" fill="`#111111`">Free cash left</text>  
</svg>

The starting bars are the same length. The blue part, which investors can actually take out, is not.

**Capital intensity** means how much money a business must tie up in assets, and keep spending on them, to produce its profit. **EBITDA is blind to it** because it adds depreciation back and never subtracts the spending that replaces the assets.

#### Step 3: Abstract, the invariant rule

Let $\delta$ (delta) be depreciation and amortisation divided by EBITDA, $t$ the tax rate, $r$ the required return and $g$ the growth rate. Then:

$$
\frac{EV}{EBITDA}=\underbrace{(1-t)(1-\delta)}_{\text{NOPAT per 1 of EBITDA}}\times\underbrace{\frac{1-g/\text{RONIC}}{r-g}}_{EV/NOPAT}
$$

For the fleet: $0.75 \times 0.50 = 0.375$, and $0.75 / 0.07 = 10.71$. The product is about $4.0$.

The gap between the two firms splits into two causes:

| Cause | Broker | Fleet | Broker ÷ fleet |
| --- | --- | --- | --- |
| NOPAT per 1 of EBITDA (capital intensity) | 0.675 | 0.375 | 1.8 |
| EV / NOPAT (return on new capital) | 12.86 | 10.71 | 1.2 |
| **EV / EBITDA** | **8.68** | **4.02** | **2.16** |

Switching to EV/NOPAT removes much of the distortion, but **not all of it**. Returns, growth and risk can still differ.

#### Worked example: auditing a peer table

A buyer is considering a fleet owner, **Target Trucking**. The seller's adviser says: "Logistics companies trade at 6.15×. Last year's EBITDA was 150. So the business is worth 922.5."

**The peer table** (EV and EBITDA in millions). A **normal year** means one with ordinary freight rates and no unusual items. Last year was a boom for everyone.

| Peer | EV | EBITDA, last year | EBITDA, normal year | Multiple, last year | Multiple, normal | $\delta$, normal |
| --- | --- | --- | --- | --- | --- | --- |
| Broker A | 900 | 120 | 100 | 7.50× | 9.00× | 10% |
| Broker B | 1,290 | 180 | 150 | 7.17× | 8.60× | 10% |
| Broker C | 410 | 60 | 50 | 6.83× | 8.20× | 10% |
| Fleet D | 410 | 125 | 100 | 3.28× | 4.10× | 50% |
| Fleet E | 800 | 240 | 200 | 3.33× | 4.00× | 50% |
| Fleet F | 585 | 180 | 150 | 3.25× | 3.90× | 50% |

The adviser's 6.15× is the **median** of all six normal-year multiples. The median is the middle value after sorting; with an even count, average the two middle ones: $(4.10+8.20)/2=6.15$.

**Audit step 1: remove one-offs.** A **one-off** is a gain or cost you do not expect to happen again. Target's 150 includes a 30 gain from selling a depot.

- *Why remove it:* a multiple treats the profit as repeating for years. The depot can be sold only once.
- *Result:* $150-30=120$.
- The sale cash is already reflected in Target's bank balance or lower debt, so do not add it again.

**Audit step 2: correct for the cycle.** A **cycle peak** is a temporary high in an industry whose profits rise and fall. Target's revenue is 800. Its EBITDA margins over the last seven years, excluding one-offs, were 14, 11, 9, 11, 13, 14.5 and 15%.

- *Why adjust:* last year's 15% margin is the best of the seven.
- *Method:* apply the seven-year average, 12.5%, to current revenue.
- *Result:* $12.5\% \times 800 = 100$.

**Audit step 3: pick peers by economics.**

- *Why:* Target's $\delta$ is 50%, and it grows and reinvests like Fleets D to F. The brokers do not.
- *Result:* the fleet median is **4.0×**.

**Audit step 4: rebuild one change at a time.**

| Version | Calculation | Estimated EV | Change |
| --- | --- | --- | --- |
| Adviser's claim | 6.15 × 150 | 922.5 |  |
| Remove one-off | 6.15 × 120 | 738 | −184.5 |
| Use normal year | 6.15 × 100 | 615 | −123 |
| Use economic peers | 4.0 × 100 | **400** | −215 |

A buyer paying 922.5 would pay 522.5 more than this standalone estimate. The size of each individual step depends on the order you make the changes. The total gap does not.

**Audit step 5: treat both sides the same way.** The adviser put a *normal-year multiple* on *boom-year profit*. The reverse mistake also exists:

| Fleet peer multiple | Target profit | EV | Verdict |
| --- | --- | --- | --- |
| Boom year, 3.28× | Boom year, one-off removed, 120 | 394 | Roughly matched |
| Normal year, 4.0× | Normal year, 100 | 400 | Matched |
| Boom year, 3.28× | Normal year, 100 | 328 | Too low |
| Normal year, 4.0× | Boom year, 120 | 480 | Too high |

In this table the peers' multiples *fall* in a boom year, because their value rose less than their temporary profit. A low multiple at a peak is therefore not proof of a bargain.

#### The audit map

```mermaid
flowchart LR
    A["Choice 1: which peers"] --> M["Peer multiple"]
    B["Choice 2: which year"] --> M
    B --> P["Target profit"]
    C["Choice 3: which profit measure"] --> M
    C --> P
    M --> V["Estimated EV = multiple x profit"]
    P --> V
```

Peer choice changes the multiple. Year and profit measure change **both** inputs, so they must match.

#### Faded example: your turn

> [!question] Complete the audit  
> **Target:** a company that owns its hotels.
>
> - Last year's EBITDA was 260, including a one-off insurance payout of 20.
> - Revenue was 1,000.
> - The average EBITDA margin over a full cycle, excluding one-offs, is 20%.
>
> **Peers (normal-year EV/EBITDA):**
>
> - Hotel *managers*, who run hotels that others own: 12.0× and 11.0×
> - Hotel *owners*: 6.5×, 7.0× and 7.5×
>
> **Step 1 (done):** remove the one-off, $260-20=240$.
>
> 2. What is normal-year EBITDA?
> 3. Which peers do you use, and what is their median?
> 4. What is the estimated EV?
> 5. What would "median of all five × reported EBITDA" have given?

> [!check]- Answer & Why  
> 2. $20\% \times 1{,}000 = 200$. The 240 is a 24% margin, above what the business usually earns.  
> 3. The owners, with a median of **7.0×**. They carry the cost of replacing buildings and fittings, as the target does. Managers do not.  
> 4. $7.0 \times 200 = 1{,}400$.  
> 5. The sorted multiples are 6.5, 7.0, 7.5, 11.0 and 12.0, so the median is 7.5. Then $7.5 \times 260 = 1{,}950$, which is **550 higher**. It mixes in unlike peers, a one-off and an above-normal year.

### First-Principles Mechanism & Misconceptions

#### Why the multiple cannot travel alone

A peer's price reflects investors' view of **that peer's** future cash. Its multiple carries its capital intensity, growth, return on new capital and risk along with it. Borrowing the multiple means borrowing all of those assumptions.

So select peers by asking:

- **Reinvestment need:** is $\delta$ similar, and is the need for receivables and inventory similar?
- **Growth:** can both expand at a similar rate?
- **Return on new capital:** does each new unit invested earn about the same?
- **Risk:** do profits swing with the wider market to a similar degree (similar beta)?
- **Life:** will the cash flows last about as long?

The industry label is a good way to draw up a **list of candidates**. It is not the test for choosing among them. Set your tests *before* looking at the multiples, or you may keep only the peers that give the answer you wanted.

#### Predict → Refute → Repair

> [!question] Predict  
> "Fleet owners and brokers are both logistics firms, so the fleet deserves 8.7×." For that to be true with 3% growth and a 10% required return, how high would the fleet's return on new capital need to be?

> [!check]- Answer & Why  
> **Refute:** no return is high enough. At 8.68× EBITDA, the fleet's EV/NOPAT would be $8.68/0.375 \approx 23.1$. Even if growth needed *no* investment at all, the most it could be is $1/(0.10-0.03) \approx 14.3$.
>
> Keeping RONIC at 12% and $r$ at 10%, the fleet would instead need about **8.9% growth forever**. Solving $(1-g/0.12)/(0.10-g)=23.1$ gives that figure.
>
> **Repair:** firms deserve similar multiples when their *economics* are similar. A shared industry name does not ensure that.

**A second trap: decimals look like accuracy.** "6.15×" sounds measured. The same Target can be given any of these values using normal-year peer multiples:

| Target EBITDA used | Brokers, 8.6× | All six, 6.15× | Fleets, 4.0× |
| --- | --- | --- | --- |
| Reported, 150 | 1,290 | 922.5 | 600 |
| One-off removed, 120 | 1,032 | 738 | 480 |
| Normal year, 100 | 860 | 615 | **400** |

The arithmetic in every cell is exact. The largest answer is more than three times the smallest. Precision comes from the calculator; accuracy depends on the choices.

#### Boundary conditions

- **EBITDA multiples are a reasonable shortcut** when peers have similar $\delta$, tax, growth, returns and risk.
- **Depreciation is only a stand-in for replacement spending.** It is based on past purchase prices. If new assets now cost more, or a firm has delayed replacing them, the real cash need can be larger.
- **A seven-year average is a judgment.** If the business has permanently changed, old margins may mislead. State why you think last year is a peak and not a new normal.
- **A recurring "one-off" is not one.** A cost that appears every year belongs in normal profit.
- **The formula assumes steady growth forever**, with $g<r$. It does not fit assets or contracts that end.

### Contrasting Cases

|  | Case A: broker vs fleet | Case B: fleet vs equipment renter | Case C: two similar fleets |
| --- | --- | --- | --- |
| Same industry label? | Yes | No | Yes |
| Capital intensity | Very different | Similar | Similar |
| Growth, RONIC, risk | RONIC differs | Similar (checked, not assumed) | Similar |
| Year | Normal for both | Normal for both | Normal for both |
| Verdict | Do not pool | Candidate peer | **Non-example of the trap:** compare directly |

Case C matters. Not every peer comparison needs repair. When the economics and the year already match, extra "adjustments" only add opinions.

**Contrast on normalizing:**

| Item in reported profit | Treatment | Why |
| --- | --- | --- |
| Single depot sale gain | Remove | It will not repeat |
| "Restructuring cost" in each of the last six years | Keep | It has behaved like a running cost |
| Margin raised by a short-lived shortage | Adjust toward normal | The conditions are temporary |

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Two firms have equal EBITDA, growth and required return. Explain two separate reasons their EV/EBITDA can differ.

> [!check]- Answer & Why  
> **Capital intensity:** the firm with more depreciation relative to EBITDA has less NOPAT per unit of EBITDA, because it must use more of it to replace assets.
>
> **Return on new capital:** the firm with lower RONIC must reinvest more NOPAT to achieve the same growth, leaving less free cash.

> [!question] 2. Discrimination  
> Which of these should be removed or adjusted before applying a multiple?
>
> (a) A gain from selling spare land  
> (b) Staff severance costs of about 8 every year for six years  
> (c) Extra profit from a three-month port strike that pushed up prices  
> (d) A single legal settlement cost, with no similar cases pending or in the past

> [!check]- Answer & Why  
> **Remove or adjust (a), (c) and (d); keep (b).** The test is whether the item is likely to recur, not what it is called. Note that (d) is a cost, so removing it *raises* normal profit. Normalizing is not only a way to lower values.

> [!question] 3. Novel transfer: toll roads  
> A buyer values a toll road **concession** (a right to collect tolls for a fixed period) with **8 years** left. The buyer uses the multiple of concessions with **28 years** left. Each has EBITDA of 100 and level yearly free cash flow of 70, and the required return is 10%.
>
> The discount factors add to 5.33 over 8 years and 9.31 over 28 years. Assume nothing is received when a concession ends. How large is the error?

> [!check]- Answer & Why
>
> - Eight years: $70 \times 5.33 \approx 373$, or about 3.7× EBITDA.
> - Twenty-eight years: $70 \times 9.31 \approx 652$, or about 6.5×.
>
> Borrowing the long-life multiple overstates value by about 279, or roughly **75%**. Both are toll roads with identical yearly figures, but one collects for 20 fewer years. Life is part of the economics.

> [!question] 4. Spiral link: average versus incremental returns  
> Two firms both have an **average** ROIC of 20%, grow at 3% and face a 10% required return. New investment earns 30% at Firm X and 10% at Firm Y. Should they share an EV/NOPAT multiple?

> [!check]- Answer & Why  
> **No.**
>
> - X: $(1-0.03/0.30)/0.07 \approx 12.9×$
> - Y: $(1-0.03/0.10)/0.07 = 10.0×$
>
> Equal average returns describe the capital already invested. The cost of future growth depends on the **incremental** return. Y's new investment earns only its required return, so its growth adds no value.

> [!question] 5. Spiral link: disposal of assets  
> A fleet sells some old trucks **every year** as it buys new ones, and each year reports a gain above the trucks' tax book value inside EBITDA. Is this the same as the one-off depot sale?

> [!check]- Answer & Why  
> **No.** The sales recur, so their cash should not be ignored. But they are part of the replacement cycle, not freight earnings. A clean treatment removes the gain from EBITDA and counts the **after-tax sale proceeds** as reducing the net cost of replacing trucks. Apply the same treatment to the peers, and do not count the cash twice.

### Retention Anchors

**Primitives**

- **A borrowed multiple is a borrowed set of assumptions.**
- **Peers are chosen by economics:** reinvestment need, growth, return on new capital, risk and life.
- **Normalize** by removing non-recurring items and correcting for unusually high or low years.
- **EBITDA stops before asset wear**, so it cannot show what replacement costs.

**Causal edges**

- More capital intensity → less NOPAT per unit of EBITDA → lower justified EV/EBITDA.
- Lower RONIC (still above $g$) → more reinvestment for the same growth → lower multiple.
- Temporary profit treated as permanent → overstated value.
- Peer year and target year treated differently → biased answer.

**Refuted**

- ✗ "Same industry, same multiple." → Same **economics**, similar multiple.
- ✗ "A two-decimal median is accurate." → Check the peers, year and profit measure behind it.

**Next:** you now have a way to question a standalone estimate. The next unit asks what happens when a buyer deliberately pays **more** than that estimate, and who gets the value.
