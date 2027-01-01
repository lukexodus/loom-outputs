## The Allowed Return

### Advance Organizer

**Goal.** Given a utility's funding mix, compute the yearly percentage that regulators let it aim to earn on its investment, then compare that figure with what investors require.

**What you bring:**

- **Weighted average** (ch00.it03): each value counts in proportion to its share.
- **Opportunity cost and incentive** (ch00.it07): money put into one thing gives up what it could have earned elsewhere, and people respond to what pays them.
- **Rate base** (ch07.it02): the utility's remaining investment in equipment serving customers, after depreciation and after the used-and-useful and prudence tests.

**When this applies.** Use it when a regulated utility's rate case lists how its investment is funded and what each kind of money costs.

**Four terms first:**

| Term | Plain meaning |
| --- | --- |
| **Debt** | Borrowed money. Interest is owed by contract, in good years and bad. |
| **Equity** | The owners' money. Owners get what is left after bills and interest, with no contract promising an amount. |
| **Allowed return on equity** | The yearly percentage on the owners' money that the commission builds into rates as a target. |
| **Cost of equity** | The yearly return owners require, judged by what they could expect elsewhere at similar risk. It is an opportunity cost. |

### A real filing to start from

Oncor is a Texas utility that delivers electricity. In April 2026, the Texas commission's order set a funding mix of 56.5% debt and 43.5% equity, an allowed return on equity of 9.75%, and a cost of debt of 4.94%. [sec](https://www.sec.gov/Archives/edgar/data/1193311/000119312526161536/d285147d8k.htm)

> [!question] Entry Prediction  
> Imagine a utility with these percentages and a $1,000 million rate base (a round number chosen for practice, not Oncor's). Which is closest to the yearly return built into rates: $97.5 million, $49.4 million, or something else? Is the utility sure to receive it?

> [!check]- Answer & Why  
> **About $70.3 million, and it is not guaranteed.**
>
> - $97.5 million applies 9.75% to *all* the money, but owners supplied only 43.5% of it.
> - $49.4 million applies the loan rate to all the money, which gives the owners' share nothing extra for the risk of being paid last.
> - The $70.3 million is what rates are *designed* to produce. What actually arrives depends on how the year goes.

### Conceptual Why + Worked Example

**Why a weighted average?** The rate base was paid for with two kinds of money at two prices. Lenders are paid first, so they accept a lower rate. Owners are paid last and absorb bad years, so they require a higher one. One overall percentage has to reflect both prices *and* how much of each was used.

**Step 1: Check the shares.** $56.5\% + 43.5\% = 100\%$.  
*Why:* a missing or double-counted source makes the average wrong.

**Step 2: Weight each rate by its share.**

| Source | Share | Rate | Share × rate |
| --- | --- | --- | --- |
| Debt | 0.565 | 4.94% | 2.79% |
| Equity | 0.435 | 9.75% | 4.24% |
| **Total** | **1.000** |  | **7.03%** |

*Why:* each rate applies only to the dollars that source supplied.

**Step 3: Sanity-check.** The answer must lie between 4.94% and 9.75%. Because debt is more than half the mix, it should sit nearer 4.94%. It does.

**Step 4: Turn the percentage into dollars.**

$$
\$1{,}000 \text{ million} \times 0.0703 = \$70.3 \text{ million per year}
$$

That splits into about $27.9 million of interest and $42.4 million for owners.  
*Why this matters:* owners supplied 43.5% of the money but are targeted to get about 60% of the return.

**The general form:**

$$
\text{Overall return} = (\text{debt share} \times \text{debt rate}) + (\text{equity share} \times \text{equity rate})
$$

This is the **weighted average cost of capital (WACC)**. A utility's own rate-case testimony puts it the same way: the overall rate of return of a regulated utility is its weighted average cost of capital. [psc.mo.gov](https://efis.psc.mo.gov/Document/Display/895051)

```mermaid
flowchart TD
    L["Lenders: 565 million"] --> RB["Rate base: 1,000 million"]
    O["Owners: 435 million"] --> RB
    RB --> I["Interest at 4.94 percent<br/>27.9 million, owed by contract"]
    RB --> E["Owner target at 9.75 percent<br/>42.4 million, paid from what is left"]
    I --> T["Allowed overall return<br/>70.3 million, or 7.03 percent"]
    E --> T
    R["Cost of equity<br/>estimated, not contracted"] -. "compare with 9.75 percent" .-> E
```

#### Step 5: Compare with what investors require

The loan rate is written in contracts. In a filing it is usually the average rate on loans the utility *already has*, so a new loan today could cost more or less.

The cost of equity is written nowhere. Someone has to estimate it, and estimates differ. Suppose, purely for practice, that the best estimate is 9.0%.

|  | Equity rate used | Overall result |
| --- | --- | --- |
| What is **allowed** | 9.75% | 7.03% |
| What investors **require** | 9.0% (assumed) | 6.71% |
| **Gap** | 0.75 points | **0.33 points** |

The shortcut is that the gap in the overall figure equals the equity share times the gap in equity rates: $0.435 \times 0.75 = 0.33$ points. On $1,000 million, that is about $3.3 million a year.

- **Allowed above required:** owners are offered more than they need to put money in, and customers pay for the difference.
- **Allowed below required:** owners can do better elsewhere, so raising money for poles, wires and transformers gets harder.

Which way the real gap runs is argued in rate cases. A 2026 peer-reviewed study of US utilities found allowed returns on equity significantly above several cost-of-capital benchmarks. Utilities often argue they need more than commissions have been granting. One Missouri utility's February 2026 testimony supported a 10.5% return on equity. [econpapers.repec.org](https://econpapers.repec.org/RePEc:ehl:lserod:138375)[psc.mo.gov](https://efis.psc.mo.gov/Document/Display/895051)

Notice also what the formula never asks: how efficiently the money was spent. The prudence test can keep an unreasonable dollar out of rate base, but nothing in this percentage pays extra for doing the same job with fewer dollars.

### Faded Example

In June 2026, the New Jersey commission's order for Rockland Electric used 51.49% long-term debt at 4.82% and 48.51% common equity at 9.60%. The rate base was about $330.3 million. [nj](https://www.nj.gov/bpu/pdf/boardorders/2026/20260630/2D%20ORDER%20RECO%20Base%20Rate%20Case.pdf)

> [!question] Fill in the missing steps  
> **Step 1 (done):** $51.49\% + 48.51\% = 100\%$.
>
> **Step 2:** Debt piece = ______. Equity piece = ______.
>
> **Step 3:** Overall return = ______. Which rate should it sit closer to?
>
> **Step 4:** Yearly dollars = ______, split into interest ______ and owners ______.
>
> **Step 5:** If the cost of equity were 9.10% (assumed), the yearly dollar gap would be ______.
>
> **Step 6:** Complete the code for Steps 2 and 3.
>
> 
>
```python
sources = [[0.5149, 4.82],   # debt: share, rate in percent
           [0.4851, 9.60]]   # equity: share, rate in percent

total = ______
for share, rate in sources:
    total = total + ______

print(round(total, 2), "percent per year")   # 2 decimal places
```

> [!check]- Answer & Why  
> **Step 2:** $0.5149 \times 4.82 = 2.48\%$ and $0.4851 \times 9.60 = 4.66\%$.
>
> **Step 3:** **7.14%**. The shares are nearly equal, so it sits near the midpoint of the two rates (7.21%), slightly toward the debt rate.
>
> **Step 4:** $330.3 \times 0.0714 \approx$ **$23.6 million**: about $8.2 million interest and $15.4 million for owners.
>
> **Step 5:** $0.4851 \times (9.60 - 9.10) = 0.243$ points, and $330.3 \times 0.00243 \approx$ **$0.80 million**. Only the equity share is multiplied by the gap, because the debt rate did not change.
>
> **Step 6:** `total = 0`, then `total = total + share * rate`. The running total starts empty and collects one weighted piece per source. It prints `7.14 percent per year`.

### Boundary Conditions & Failure Modes

#### "Allowed" is a target

Rates are set ahead of time, and the year then happens. Return to the $1,000 million example, where owners supplied $435 million and were targeted to get $42.4 million. Suppose mild weather cuts income by $10 million, and an unplanned $8 million repair must be absorbed by the utility.

|  | Target year | Bad year |
| --- | --- | --- |
| Lenders receive | $27.9M | $27.9M |
| Owners receive | $42.4M | $24.4M |
| Return actually earned on equity | 9.75% | **5.6%** |

A good year can push the earned figure above 9.75%. The commission allowed an opportunity to earn it, not a promise.

#### Borrowing more is not free

Debt looks cheap, so why not fund nearly everything with it? Interest is a fixed claim. Suppose $15 million less is available in a year:

| Debt share (same 4.94% loan rate) | Owners' money before → after | Fall |
| --- | --- | --- |
| 56.5% | $42.4M → $27.4M | 35% |
| 80% | $30.8M → $15.8M | 49% |

With more debt, owners face bigger swings and lenders have a thinner cushion. Both would be expected to require higher rates, so holding 4.94% and 9.75% fixed while changing the mix is unrealistic.

#### Where the simple calculation misleads

- **More than two sources:** add one row for each, and make all shares total 100%.
- **Wrong mix:** use the one the commission adopted for setting rates, which can differ from the company's books on a given day.
- **Request versus decision:** a utility's proposed figure is not an allowed figure until the commission adopts it.
- **Income taxes:** US rate cases generally add an allowance for them separately. The percentages here are before that addition.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Evergy Missouri Metro's February 2026 testimony proposed 47.9251% long-term debt at 4.5628% and 52.0749% common equity at 10.5%.
>
> 1. Compute the overall return. Is it "allowed"?
> 2. Suppose the commission adopted the same mix and debt rate but 9.7% on equity (a made-up figure). Find the new overall return.
> 3. On an assumed $2,000 million rate base, how many dollars a year separate the two? [psc.mo.gov](https://efis.psc.mo.gov/Document/Display/895051)

> [!check]- Answer & Why
>
> 1. $0.479251 \times 4.5628 + 0.520749 \times 10.5 = 2.19 + 5.47 =$ **7.65%**. It is a *request*, so it is not allowed merely by being filed.
> 2. $2.19 + 0.520749 \times 9.7 =$ **7.24%**.
> 3. $0.520749 \times (10.5 - 9.7) = 0.417$ points, and $\$2{,}000\text{M} \times 0.00417 \approx$ **$8.3 million a year**. A sub-point dispute over one percentage is worth real money, which is why it is fought over.

> [!question] Transfer: a storage pitch  
> A presentation says: *"Our utility wants to add a $200 million battery. The commission allows 10\% on equity, so we are guaranteed $20 million a year. We borrow at 5%, so the other 5% is free profit."* The funding is half debt and half equity.
>
> 1. Find at least three errors.
> 2. Compute the first-year allowed return in dollars, assuming the full $200 million enters rate base.
> 3. A later slide claims an overall return of 7.9% with the same mix and loan rate. What return on equity would that require?

> [!check]- Answer & Why  
> **1. Errors:**
>
> - 10% applies to the $100 million of equity, not the whole $200 million.
> - Nothing is guaranteed. Rates target a return, and the year's results can miss it.
> - The 5% spread is not free. It applies to owners' money, which has an opportunity cost and carries the risk of being paid last.
> - The battery earns this only if it enters rate base, which depends on the used-and-useful and prudence tests.
>
> **2.** $0.5 \times 5\% + 0.5 \times 10\% = 7.5\%$, so **$15 million**: $5 million interest and $10 million targeted for owners. Later years would be lower as depreciation shrinks the rate base, other things equal.
>
> **3.** $7.9 = 0.5 \times 5 + 0.5 \times r$, so $r =$ **10.8%**. The slide has quietly assumed more than the 10% it cited.
>
> None of this says whether the battery is a good idea. Its power, energy, round-trip losses and value in tight hours are separate questions.

### Retention Anchors

**Decision triggers**

- You see one return percentage: ask whether it applies to **equity only** or to the **whole rate base**.
- You see "return on equity": ask whether it is **requested**, **allowed**, **earned** or **required**.

**Invariants**

- Funding shares total 100%.
- The overall return lies between the lowest and highest source rates.
- A change in the equity rate moves the overall figure by *equity share × change*.
- Allowed and required returns use the same formula with different equity rates.

**Error traps**

- "Allowed means guaranteed." Allowed is what rates aim for, while earned is what happens.
- "The allowed return is the loan interest rate." The loan rate is only the debt piece.
- "Debt is cheaper, so more is always better." Rates do not stay fixed as borrowing grows.
