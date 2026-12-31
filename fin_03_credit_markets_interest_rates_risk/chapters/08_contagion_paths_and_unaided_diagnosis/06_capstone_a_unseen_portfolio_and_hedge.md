## Capstone A: Unseen Portfolio and Hedge

### Advance Organizer

Three episodes show what this procedure is meant to catch.

- **Rate shock, then run.** Silicon Valley Bank held large amounts of long-term bonds bought when rates were low. Rates rose and the bonds lost market value. In March 2023 the bank announced a loss of about $1.8 billion on a bond sale, depositors rushed to withdraw, and it was closed within days.
- **A hedge that needed cash.** In September 2022, UK pension funds using borrowed money to hedge their long-term promises faced sudden collateral calls when government bond yields jumped. Forced bond sales pushed yields higher still, and the Bank of England stepped in.
- **A safe label with a cliff.** In 2007–08, many mortgage securities rated AAA (the top rating) were sharply downgraded when losses arrived across many mortgages at once.

**Goal.** Given a new portfolio, find its exposures, what the hedge leaves behind, and the shock that breaks it.

**Use this when** a portfolio combines borrowed money, interest-rate or credit risk, and possibly a hedge.

**Two new tools**

- An **integrated rate-and-spread stress report** is one account showing how rate shocks and spread shocks together affect equity *and* cash. A **spread** is the extra yield a risky borrower pays above the government rate.
- A **reverse stress test** starts from the failure ("equity is zero" or "cash is zero") and solves for the shock that causes it.

**Refreshers**

- **Prepayment and extension:** callable or prepayable cash flows can arrive sooner when rates fall and later when rates rise.
- **Twists and buckets:** different maturities can move by different amounts, so sensitivity is tracked by maturity group.
- **Balance-sheet stress test:** reprice assets and liabilities, then recompute equity as the residual.
- **Spread blowouts:** prices can fall heavily when spreads widen, even with no default.
- **Hedge or hidden bet:** compare the hedge's size, driver and timing with the exposure it claims to offset.

> [!question] Entry Prediction  
> A fund has 100 of equity supporting 1,000 of assets. A hedge cancels most of its interest-rate risk. Its "most likely" scenario loses only 3.8. **Is that enough to call it safe? What might break first?**

> [!check]- Answer & Why  
> No. One scenario shows one point, not where the edges are. In the worked example below, this fund runs short of **cash** while it still has 76 of equity. A naive check looks only at the likely case and only at solvency (whether assets exceed debts).

### Conceptual Why + Worked Example

#### Why the method works

| Idea | Why it matters |
| --- | --- |
| Measure in money per basis point | Money exposures can be added and subtracted; durations of different-sized positions cannot |
| Keep rates and spreads separate | A government-rate hedge does nothing for a wider company spread |
| Track cash beside equity | Lenders and hedge partners demand cash, not accounting equity |
| Run several scenarios | A hedge can help in one and hurt in another |
| Solve backward | It finds the breaking point without first guessing which shock will happen |

**DV01** is the money gained or lost when rates move by 1 basis point (0.01 percentage points):

$$
\text{DV01} = \text{value} \times \text{modified duration} \times 0.0001
$$

**Spread DV01** is the same calculation using spread duration.

#### Harbor Fund (all amounts in $ millions)

| Item | Value | Modified duration | Spread duration |
| --- | --- | --- | --- |
| Government bonds | 500 | 6 | 0 |
| Company bonds | 450 | 4 | 4 |
| Cash | 50 | 0 | 0 |
| Repo debt | 900 | about 0 | none |
| Equity | 100 |  |  |

A **repo** is short-term borrowing with bonds pledged as collateral. A **haircut** is the share of the bond's value the lender will *not* lend against: now 2% on government bonds and 8% on company bonds.

Harbor also has a **pay-fixed swap**: it pays a fixed rate and receives a floating one, so it gains when rates rise. Its DV01 is 0.40. Gains and losses are settled daily in cash (**variation margin**).

#### Step 1: Find leverage

$$
\text{Leverage} = 1000 / 100 = 10
$$

*Why:* at 10 times leverage, a 1% asset loss removes 10% of equity.

#### Step 2: Find exposures and net the hedge

- Government rate DV01: $500 \times 6 \times 0.0001 = 0.30$
- Company rate DV01: $450 \times 4 \times 0.0001 = 0.18$
- Net rate DV01: $0.30 + 0.18 - 0.40 = 0.08$
- Spread DV01: $450 \times 4 \times 0.0001 = 0.18$

*Why:* the swap offsets 0.40 of 0.48 rate exposure and **none** of the spread exposure.

#### Step 3: Write the loss rule

With $\Delta r$ and $\Delta s$ as rate and spread changes in basis points:

$$
\Delta E \approx -0.08\,\Delta r - 0.18\,\Delta s
$$

*Why:* each net exposure is multiplied by its own shock. This assumes all maturities move equally and uses the small-change approximation.

#### Step 4: Run several scenarios, including cash

Cash left is starting cash, plus or minus swap margin, minus any repo amount lenders will no longer finance. In stressed cases B to D, the company-bond haircut rises to 15%.

| Scenario | $\Delta r$ | $\Delta s$ | Equity left | Cash left after repo demand |
| --- | --- | --- | --- | --- |
| A: most likely | +25 | +10 | 96.2 | +50.9 |
| B: rates jump | +200 | 0 | 84 | +13.1 |
| C: flight to safety | −100 | +200 | 72 | **−3.4** |
| D: rates and spreads rise | +200 | +300 | 30 | **−32.8** |

**Scenario C in detail**

1. Government bonds rise to $500 + 30 = 530$.
2. Company bonds become $450 + 18 - 36 = 432$.
3. The swap loses $0.40 \times 100 = 40$, leaving 10 cash.
4. Lenders now provide $530 \times 0.98 + 432 \times 0.85 = 886.6$.
5. Harbor owes 900, so it must find 13.4 with only 10 available.

*Why it matters:* Harbor still has 72 of equity but cannot meet the demand.

#### Step 5: Follow the transmission path

```mermaid
flowchart TD
    A[Flight to safety] -->|rate channel| B[Swap loses value]
    A -->|spread channel| C[Company bonds lose value]
    A -->|funding channel| D[Haircut rises]
    B -->|margin call| E[Cash falls]
    C -->|less collateral| F[Borrowing capacity falls]
    D -->|less lent per bond| F
    E --> G[Cash shortfall]
    F --> G
    G --> H[Forced bond sales]
    H -->|price impact| C
    H -->|fire-sale losses| I[Equity falls]
```

Selling is less helpful than it looks. Suppose Harbor sells company bonds at a 5% fire-sale discount. Each 1 of market value raises 0.95 cash but removes 0.85 of borrowing capacity, a net gain of only 0.10. Covering 3.4 therefore takes **34 of bonds**, at a loss of 1.7.

#### Step 6: Reverse stress test

For equity, set the loss equal to 100:

$$
0.08\,\Delta r + 0.18\,\Delta s = 100
$$

For cash, set "cash left" equal to zero, using the 15% stressed haircut. In scenario C's rate path:

$$
\text{Cash left} = 10 - \left[900 - 519.4 - 0.85(468 - 0.18\,\Delta s)\right] = 27.2 - 0.153\,\Delta s
$$

So cash reaches zero at $\Delta s \approx 178$.

| Rate change held at | Spread widening that exhausts cash | Spread widening that exhausts equity |
| --- | --- | --- |
| +200 | about 86 | about 467 |
| 0 | about 147 | about 556 |
| −100 | about 178 | 600 |

**Two breaking points per rate path (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" width="100%" role="img">  
 <title>Two breaking points per rate path (svg_diagram)</title>  
 <g font-size="13" fill="currentColor">  
 <text x="10" y="55">Rates +200</text>  
 <text x="10" y="115">Rates flat</text>  
 <text x="10" y="175">Rates −100</text>  
 <text x="110" y="215">0 bp spread widening</text>  
 <text x="520" y="215">600 bp</text>  
 </g>  
 <g stroke-width="10" fill="none">  
 <path d="M110 50 H179 M110 110 H228 M110 170 H252" stroke="`#2a9d8f`" />  
 <path d="M179 50 H484 M228 110 H555 M252 170 H590" stroke="`#e9a23b`" />  
 </g>  
 <g stroke="currentColor" stroke-width="2">  
 <path d="M179 38 V62 M228 98 V122 M252 158 V182 M484 38 V62 M555 98 V122 M590 158 V182" />  
 </g>  
 <g font-size="12" fill="currentColor" text-anchor="middle">  
 <text x="179" y="32">cash out 86</text>  
 <text x="228" y="92">cash out 147</text>  
 <text x="252" y="152">cash out 178</text>  
 <text x="484" y="32">equity zero 467</text>  
 <text x="555" y="92">equity zero 556</text>  
 <text x="580" y="152">equity zero 600</text>  
 </g>  
</svg>

The amber stretch is the danger zone: equity is positive on paper, but forced selling has begun. Illiquidity (no cash now) and insolvency (assets below debts) interact, because forced sales turn the first into losses that move you toward the second.

#### Step 7: Give the verdict

**Harbor is fragile.** The hedge greatly reduces losses from rising rates: without it, a rise of about 208 basis points would erase equity, compared with about 1,250 with it. It does not cover spreads or haircuts, and it creates margin calls when rates fall. The nearest tested breaking point is cash, under rising rates plus spread widening of about 86.

### Faded Example

**Pier Bank** ($ millions). Assume market value equals book value before the shock.

| Item | Value | Modified duration |
| --- | --- | --- |
| Cash | 60 | 0 |
| Securities, held at amortized cost | 540 | 5 |
| Loans | 400 | 2 |
| Deposits | 920 | 1 (behavioral) |
| Equity | 80 |  |

It has a daily-margined pay-fixed swap with DV01 of 0.05. Rates rise **300** basis points; spreads are unchanged. Then **550** of uninsured deposits leave. A lender advances 95% of the securities' new market value. Loans can be sold at **30% below** their new market value.

**Already done:** securities DV01 is 0.27, loans 0.08 and deposits 0.092.

> [!question] Faded Step 1  
> Find the net rate DV01, the economic value of equity (EVE) after the shock but before the run, and the rate rise that would take EVE to zero.

> [!check]- Answer & Why  
> Net DV01 = $0.27 + 0.08 - 0.092 - 0.05 = 0.208$.
>
> EVE = $80 - 0.208 \times 300 = 17.6$.
>
> Reverse stress: $80 / 0.208 \approx 385$ basis points.
>
> **Why:** deposits and the swap both offset asset losses. Reported equity can still show 80 because amortized-cost accounting does not mark the securities down.

> [!question] Faded Step 2  
> How much cash can Pier raise before selling loans? What gap remains?

> [!check]- Answer & Why  
> Securities are worth $540 - 81 = 459$, so borrowing raises $459 \times 0.95 = 436.05$.
>
> Add 60 of cash and 15 of swap margin: **511.05**.
>
> Gap = $550 - 511.05 = 38.95$.
>
> **Why:** the securities support only what the lender will advance, not their old book value.

> [!question] Faded Step 3  
> Find final economic equity. Remember that departing depositors are paid in full.

> [!check]- Answer & Why  
> **Lost deposit offset:** $550 \times 1 \times 0.0001 \times 300 = 16.5$. Departed deposits no longer behave like longer-term funding.
>
> **Loans to sell:** $38.95 / 0.70 \approx 55.64$ of market value.
>
> **Fire-sale loss:** $55.64 - 38.95 \approx 16.69$.
>
> **Final equity:** $17.6 - 16.5 - 16.69 \approx -15.6$.
>
> **Why:** Pier was solvent before the run on a going-concern basis (deposits staying). The run removed that support and forced a sale, leaving it insolvent. The first rate-only reverse stress of 385 basis points was therefore too generous.

### Boundary Conditions & Failure Modes

| Where the shortcut breaks | What happens | What to do |
| --- | --- | --- |
| Large shocks | Straight-line DV01 ignores price curvature | Add a convexity correction or reprice in full |
| Prepayment or call rights | Negative convexity and extension can shrink gains or enlarge losses | Recompute cash flows under each rate path |
| Curve twists | A small net DV01 can hide large opposite maturity buckets | Stress each bucket |
| AAA securitized slices | Little happens until losses cross a threshold, then value falls quickly | Stress default losses through the waterfall |
| Imperfect hedge | The hedge moves differently from the asset (basis risk) | Shock the two separately |
| Hedge partner weakens | Protection may fail when needed; wrong-way risk makes this worse | Remove or reduce the hedge benefit |
| Forced selling | Your sales move prices and can spread losses to other holders | Add price impact round by round |

**A twist example.** Suppose Harbor's asset DV01 of 0.48 sits in the 10-year bucket and its swap's 0.40 sits in the 2-year bucket. If only the 10-year rate rises 50, the loss is $0.48 \times 50 = 24$. The single net DV01 would have suggested $0.08 \times 50 = 4$.

**What a reverse stress does not tell you.** It gives the size of a breaking shock, not its probability. With two or more drivers, many different combinations can break the same portfolio.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: Lantern Credit Fund  
> All amounts are in $ millions.
>
| Item | Value | Rate duration | Spread duration | Haircut now / stressed |
| --- | --- | --- | --- | --- |
| Government bonds | 400 | 7.5 | 0 | 2% / 2% |
| AAA floating-rate securitized slice | 550 | 0 | 4 | 5% / 15% |
| Cash | 50 | 0 | 0 | none |
>
> Repo debt is 900 and equity is 100. A daily-margined pay-fixed swap has DV01 0.30. The AAA slice absorbs pool losses from **12% to 100%**.
>
> The manager says: "We are rate-hedged and AAA, so we are safe."
>
> 1. Find leverage, net rate DV01 and spread DV01.
> 2. Stress rates −150 and spreads +100, using stressed haircuts. Find equity and cash left.
> 3. On that rate path, find the spread widening that exhausts cash. Also find the widening that exhausts equity.
> 4. Separately, find the realized pool loss that wipes out equity.
> 5. State the residual risks and your verdict.

> [!check]- Answer & Why  
> **1. Exposures.** Leverage is $1000/100 = 10$. Government DV01 is 0.30, so net rate DV01 is $0.30 - 0.30 = 0$. Spread DV01 is $550 \times 4 \times 0.0001 = 0.22$.
>
> **2. Stress.**
>
> - Equity: $100 - 0.22 \times 100 = 78$.
> - Cash after margin: $50 - 0.30 \times 150 = 5$.
> - Government bonds: $400 + 45 = 445$. AAA slice: $550 - 22 = 528$.
> - Borrowing capacity: $445 \times 0.98 + 528 \times 0.85 = 884.9$.
> - Cash left: $5 - (900 - 884.9) = -10.1$.
>
> **3. Reverse stress.** Cash left is $8.6 - 0.187\,\Delta s$, so cash runs out at about **46** basis points. Equity reaches zero at $100/0.22 \approx$ **455**.
>
> **4. Cliff.** The slice is 88 percentage points wide:
>
> $$
> 550 \times \frac{L - 12}{88} = 100 \Rightarrow L = 28
> $$
>
> A **28%** pool loss wipes out equity. For example, 40% of loans defaulting with 70% lost on each gives 28%.
>
> **5. Verdict.** Highly fragile. The risks left are spread widening, margin calls, higher haircuts, failure to renew the repo, correlated defaults, the hedge partner failing, and curve or convexity effects.
>
> **Why the manager is wrong:** zero net rate DV01 removes only the first-order effect of a parallel rate move on equity. The swap still needs cash when rates fall. AAA describes a rating, not the size of loss if the unlikely common shock arrives.

> [!question] Transfer: The Developer's "Safe" Loan  
> A developer has a 200 floating-rate loan due in one year. It enters a **5-year** pay-fixed swap on **300**, with modified duration 4.5 for this exposure. It has 12 of cash, and the swap is margined daily.
>
> Rates fall 100 basis points across all maturities. Find the approximate margin call, the yearly interest saving on the loan, and the rate fall that exhausts cash. What is wrong with the hedge?

> [!check]- Answer & Why  
> Swap DV01 = $300 \times 4.5 \times 0.0001 = 0.135$.
>
> A 100 fall causes a margin call of about **13.5**, more than the 12 available.
>
> The loan's yearly interest falls by about $200 \times 1\% = 2$, but that saving arrives over time. The margin is due now.
>
> Reverse stress: $12/0.135 \approx$ **89 basis points**.
>
> **Why it fails:** the swap is over-hedged by 100 and lasts four years longer than the loan. It also creates a gain–loss timing mismatch. The extra size and time are effectively new bets. Lower rates sound helpful to a borrower, yet they cause the cash failure.

### Retention Anchors

**Decision sequence:** Balance sheet → money exposures → net hedge → several scenarios → cash path → cliffs and feedback → reverse stress → verdict.

| Trigger | Do this |
| --- | --- |
| "We're hedged" | Ask: against which shock, in what size, for how long and with what cash demand? |
| "It's AAA" | Find the loss threshold and test many defaults arriving together |
| "It's only a liquidity problem" | Price the forced sale and recompute equity |
| "The likely case is fine" | Test other paths and solve for the breaking points |
| "Net DV01 is tiny" | Check spreads, maturity buckets and cash |

**Invariants**

- Equity equals assets minus liabilities, using one consistent valuation basis.
- A hedge offsets only the exposure that moves with it.
- At high leverage, a small percentage loss on assets is a large percentage loss of equity.
- A portfolio has more than one breaking point. Report the nearest one, and say which rate path it depends on.

**Next:** Capstone B applies contagion and diagnosis skills to an unseen panic.
