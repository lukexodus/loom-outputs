## Duration Gap: How Rate Shocks Reach Equity

### Advance Organizer

In March 2023, Silicon Valley Bank (SVB) failed. A large share of its assets was in US government and government-backed mortgage bonds, where the risk of not being repaid was very low. But interest rates had risen sharply during 2022, so those bonds were worth much less than before. SVB sold about $21 billion of securities, announced a loss of about $1.8 billion after tax, and depositors then tried to withdraw about $42 billion in one day.

The pattern is older than SVB. Around 1980, many US savings-and-loan firms held long fixed-rate home loans funded by short-term savings. When rates jumped, the loans lost far more value than the savings owed.

**Goal.** Given a balance sheet and a rate change, you will estimate the effect on equity, say which direction hurts, and find the rough shock size that wipes equity out.

**What you need from earlier units:**

- **DV01 and portfolios:** a portfolio's modified duration is the value-weighted average of its pieces' modified durations, and $\text{DV01} = D \times V \times 0.0001$ is the money change for a one-basis-point move.
- **Leverage:** equity is $E = A - L$ (assets minus liabilities), losses on assets fall on equity first, and equity at or below zero means insolvency.

**When the procedure applies:** both what the firm owns and what it owes change in value when rates change. Banks, insurers and pension funds are the usual cases.

> [!question] Entry Prediction  
> Harbor Savings is an invented bank. All figures are in millions of dollars.
>
| Item | Value | Modified duration |
| --- | --- | --- |
| Cash | 10 | 0 |
| Short-term loans | 30 | 1 |
| Long fixed-rate AAA bonds | 60 | 7 |
| **Total assets** | **100** |  |
| Savings deposits | 60 | 0.5 |
| Fixed-term deposits | 30 | 2 |
| **Total liabilities** | **90** |  |
| **Equity** | **10** |  |
>
> *AAA* is the top grade a rating agency gives for a borrower's ability to repay.
>
> The bank earns 4% on its assets and pays 2% on its deposits. Its **net interest margin**, meaning interest received minus interest paid, is $4.0 - 1.8 = 2.2$ per year. All rates now jump by 2 percentage points. What happens to the value of equity?
>
> (a) It rises, because new loans earn more. (b) Little changes, because the margin is positive. (c) It falls about 9%. (d) It falls about 72%.

> [!check]- Answer & Why  
> **(d).** The long bonds keep paying their old rate for years, so their value today drops sharply. The deposits owed drop in value much less. The gap between those two changes lands on an equity of only 10.
>
> (a) and (b) look only at income. (c) is the size of the *asset* loss measured against total assets, which ignores both the deposits and the leverage.

### Conceptual Why + Worked Example

#### Why it works

The balance-sheet identity also holds in present values. The **economic value of equity (EVE)** is the present value of all cash the assets will pay in, minus the present value of all cash the liabilities require paying out, both at today's rates.

$$
\text{EVE} = A - L \quad\Rightarrow\quad \Delta E = \Delta A - \Delta L
$$

Each side has its own cash-flow timeline, so each has its own balance point and its own modified duration:

- **Asset duration** $D_A$ is the value-weighted modified duration of everything owned.
- **Liability duration** $D_L$ is the same calculation for everything owed.

Apply the first-order price-change rule to each side, then subtract:

$$
\Delta A \approx -D_A \times A \times \Delta y \qquad \Delta L \approx -D_L \times L \times \Delta y
$$

$$
\boxed{\Delta E \approx -(D_A \times A - D_L \times L) \times \Delta y}
$$

Here $\Delta y$ is the rate change written as a decimal, so 2 percentage points is 0.02.

The minus sign on $L$ matters. When rates rise, the present value of what you owe **falls**, and that helps equity. The question is whether it helps enough to offset the asset loss.

#### The gap as a picture

Value times duration is an area. Each area is that side's sensitivity to rates, and equity carries the difference.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 320" width="100%" role="img" aria-label="Asset area of 450 minus liability area of 90 leaves a gap area of 360">  
<title>Duration gap as an area (svg_diagram)</title>  
<rect x="70" y="45" width="400" height="225" fill="`#e07a3f`" fill-opacity="0.35" stroke="`#e07a3f`" stroke-width="2" />  
<rect x="70" y="220" width="360" height="50" fill="`#4a86c5`" fill-opacity="0.6" stroke="`#4a86c5`" stroke-width="2" />  
<line x1="70" y1="270" x2="490" y2="270" stroke="currentColor" />  
<line x1="70" y1="270" x2="70" y2="30" stroke="currentColor" />  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="250" y="25" text-anchor="middle">Assets: 100 × 4.5 = 450 (whole rectangle)</text>  
<text x="270" y="130" text-anchor="middle" font-size="15">Orange area left over: 450 − 90 = 360</text>  
<text x="270" y="152" text-anchor="middle">this is what equity is exposed to</text>  
<text x="250" y="250" text-anchor="middle">Liabilities: 90 × 1.0 = 90</text>  
<text x="62" y="50" text-anchor="end">4.5</text>  
<text x="62" y="225" text-anchor="end">1.0</text>  
<text x="430" y="288" text-anchor="middle">90</text>  
<text x="475" y="288" text-anchor="middle">100</text>  
<text x="270" y="308" text-anchor="middle">value (millions)</text>  
<text x="20" y="160" text-anchor="middle" transform="rotate(-90 20 160)">modified duration (years)</text>  
</g>  
</svg>

The **duration gap** expresses the same leftover in years, per dollar of assets:

$$
\text{DGAP} = D_A - \frac{L}{A}D_L \qquad\Rightarrow\qquad \Delta E \approx -\text{DGAP}\times A \times \Delta y
$$

#### Harbor Savings, step by step

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Check the balance sheet | $100 - 90 = 10$ | Assets are 10 times equity, so errors on $A$ are magnified. |
| 2. Asset duration | $\frac{10(0)+30(1)+60(7)}{100} = 4.5$ | Money sensitivities add, so weight by value. |
| 3. Liability duration | $\frac{60(0.5)+30(2)}{90} = 1.0$ | Divide by total liabilities (90), not assets. |
| 4a. Asset change | $-4.5 \times 100 \times 0.02 = -9.0$ | What the bank owns is worth less. |
| 4b. Liability change | $-1.0 \times 90 \times 0.02 = -1.8$ | What the bank owes is also worth less. |
| 5. Subtract | $-9.0 - (-1.8) = -7.2$ | Equity is the residual. |
| 6. Cross-check | $\text{DGAP} = 4.5 - 0.9(1.0) = 3.6$, so $-3.6 \times 100 \times 0.02 = -7.2$ | Both routes must agree. |

**Result:** EVE falls from 10 to about 2.8, a 72% loss.

**Direction:** the gap is positive, so rising rates hurt and falling rates help.

**DV01 link:** $360 \times 0.0001 = 0.036$ million, so equity loses about $36,000 per basis point of rise.

**Wipe-out size:** set the loss equal to equity and rearrange: $\Delta y = 10/360 \approx 0.0278$, or about 278 basis points. This is only a first-order estimate.

#### Why a positive margin did not protect the bank

Suppose cash, short loans and savings deposits move to the new rates right away.

| Moment | Interest in | Interest out | Margin |
| --- | --- | --- | --- |
| Before the shock | 4.0 | 1.8 | 2.2 |
| Just after | 4.8 | 3.0 | 1.8 |
| After fixed-term deposits renew | 4.8 | 3.6 | 1.2 |

The margin is still positive, yet EVE has lost 7.2. A margin describes one period. The long bonds stay at old rates for years while funding costs more, and EVE counts all those squeezed future years today.

### Faded Example

Pier Bank (invented, millions) faces a rise of 150 basis points.

- Assets: 80 with duration 1, and 120 with duration 6.
- Liabilities: 120 with duration 1, and 60 with duration 2.5.

> [!question] Fill the missing steps
>
> 1. Equity: $200 - 180 = 20$ *(done)*
> 2. $D_A = \frac{80(1) + 120(6)}{200} = 4.0$ *(done)*
> 3. $D_L =$ ______
> 4. $\Delta A \approx$ ______ and $\Delta L \approx$ ______
> 5. $\Delta E \approx$ ______, which is ______% of equity
> 6. DGAP $=$ ______ years. Which rate direction hurts?

> [!check]- Answer & Why  
> 3. $D_L = \frac{120(1)+60(2.5)}{180} = 1.5$. The weights use liability values only.  
> 4. $\Delta A \approx -4.0 \times 200 \times 0.015 = -12$. $\Delta L \approx -1.5 \times 180 \times 0.015 = -4.05$.  
> 5. $\Delta E \approx -12 - (-4.05) = -7.95$, about 40% of equity. The fall in liability value offsets only part of the asset loss.  
> 6. $\text{DGAP} = 4.0 - 0.9(1.5) = 2.65$. It is positive, so **rises** hurt. Check: $-2.65 \times 200 \times 0.015 = -7.95$.

### Boundary Conditions & Failure Modes

| Where it breaks | What goes wrong | What to do |
| --- | --- | --- |
| Large shocks | Duration is a straight-line estimate of a curved relationship. | Add the convexity correction to each side. |
| Prepayable mortgages | Borrowers repay more slowly when rates rise, so duration lengthens (extension risk). | Re-estimate $D_A$ at the higher rate. |
| Curve changes shape | One $\Delta y$ assumes a parallel shift. | Use maturity-bucket DV01s. |
| Depositors leave early | $D_L$ was an assumption about how long money stays. | Recalculate with a shorter $D_L$. |

For Harbor, if the long bonds' duration stretched from 7 to 8, $D_A$ would become 5.1. Using that longer figure for the whole move gives a loss of 8.4, so the loss including this effect would be roughly between 7.2 and 8.4.

#### A top rating does not remove large-loss risk

A rating speaks to repayment. It does not speak to the price before repayment. A AAA bond with duration 7 loses about 14% on a 2-point rise. At 10-to-1 leverage, a balance sheet made entirely of such bonds, with deposits that did not change in value, would lose about 140% of its equity. **Tail risk**, the chance of a rare but very large loss, can sit inside very safe credit.

#### In a panic, cash trouble and solvency trouble feed each other

A firm is **illiquid** when it cannot raise cash in time, and insolvent when what it owns is worth less than what it owes.

```mermaid
flowchart TD
    R["Rates rise"] --> V["Assets lose more value than liabilities"]
    V --> E["Economic value of equity shrinks"]
    E --> F["Depositors doubt they will be repaid"]
    F --> W["Withdrawals"]
    W --> S["Cash runs short, so bonds are sold at market value"]
    S --> C["Loss becomes visible and cheap funding is gone"]
    C --> F
```

Selling a bond at market value does not create the rate loss, which was already in EVE. But depositors leaving at full face value removes the offset from step 4b. With $D_L = 0$, Harbor loses 9 and keeps only 1. "It is only a cash problem" is therefore not a safe conclusion during a run.

#### A hedge changes which risks you carry

Harbor could add an offsetting position with dollar duration of $-360$, one that gains when rates rise. That closes the first-order gap. It leaves curve-shape and curvature mismatches. It also creates cash risk: if rates fall, the hedge loses and may trigger margin calls now, while the matching gain elsewhere brings in no immediate cash.

UK pension funds showed this in September 2022. Many had used borrowed money and rate-linked contracts to hedge their long-dated promises. When government bond yields jumped, they faced urgent cash demands and forced sales, and the Bank of England stepped in.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A lender has the following balance sheet (millions).
>
> - Assets: 100 cash (duration 0), 150 in medium loans (duration 2), 250 in long bonds (duration 6).
> - Liabilities: 300 with duration 0.5, and 150 with duration 3.
>
> Rates rise 250 basis points. Find $\Delta E$, the percentage loss of equity, the duration gap, and the rough wipe-out shock. Then answer the manager who says, "Our margin is positive, so a rise cannot hurt us."

> [!check]- Answer & Why
>
> - $E = 500 - 450 = 50$.
> - $D_A = (0 + 300 + 1500)/500 = 3.6$.
> - $D_L = (150 + 450)/450 = 1.333$.
> - $D_A A - D_L L = 1800 - 600 = 1200$.
> - $\Delta E \approx -1200 \times 0.025 = -30$, a 60% loss.
> - $\text{DGAP} = 3.6 - 0.9(1.333) = 2.4$ years.
> - Wipe-out: $50/1200 \approx 0.0417$, about 417 basis points (first-order).
>
> **Reply to the manager:** the margin measures current income. EVE measures all future cash flows at the new rates. Long assets locked at old rates can leave the margin positive today while equity's present value has already fallen heavily.

> [!question] Transfer case: a pension fund  
> A pension fund owes retirement payments far in the future. It holds assets of 100 (duration 5) against promised payments with a present value of 90 (duration 12).
>
> 1. Which rate direction hurts, and what happens on a 150 basis point move that way?
> 2. What dollar duration must a hedge add to close the gap?
> 3. After hedging, name one way the fund can still get into trouble.

> [!check]- Answer & Why
>
> 1. $D_A A - D_L L = 500 - 1080 = -580$. The gap is negative, so **falling** rates hurt. $\Delta E \approx -(-580)(-0.015) = -8.7$. Equity drops from 10 to 1.3. Assets gain 7.5, but the promises grow by 16.2.
> 2. $+580$, a position that gains when rates fall, worth about $58,000 per basis point.
> 3. If rates **rise**, the hedge loses and can demand cash immediately, while the matching gain (cheaper promises) delivers no cash. The fund could also be hurt by a change in curve shape or by curvature mismatch.

### Retention Anchors

**Decision trigger:** when you see rate-sensitive items on both sides of a balance sheet, compute $D_A A$ and $D_L L$ and compare them.

| Sign of $D_A A - D_L L$ | Typical shape | What hurts |
| --- | --- | --- |
| Positive | Long assets, short funding | Rates rising |
| Negative | Short assets, long promises | Rates falling |
| Zero | Matched to first order | Small parallel shifts roughly cancel; other risks remain |

**Invariant:** $\Delta E = \Delta A - \Delta L$. If a shortcut disagrees with this subtraction, the shortcut is wrong.

**Error traps:**

- **Using $D_A - D_L$ alone.** With $D_A = 2$, $D_L = 2.1$ and $L/A = 0.9$, the raw difference is $-0.1$, but the true gap is $+0.11$. Even the predicted direction flips.
- **Dividing $\Delta E$ by assets** when asked how much *equity* was lost.
- **Reading a positive margin or a top rating as protection** against a rate shock.
- **Treating $D_L$ as fixed** when depositors are free to leave.
