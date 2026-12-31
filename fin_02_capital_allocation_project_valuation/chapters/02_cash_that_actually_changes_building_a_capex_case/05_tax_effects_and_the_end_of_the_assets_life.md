## Tax Effects and the End of the Asset's Life

### Advance Organizer

**Goal.** By the end you can put two tax effects into a capital expenditure ("capex", spending on long-lived assets) case:

1. The tax you **save** each year because of depreciation.
2. The cash you keep when you **sell or scrap** the asset, after any tax.

**What you already have (ch02.it03).** Free cash flow is after-tax operating profit (NOPAT), plus depreciation, minus capital expenditure, minus any increase in working capital.

**When this applies.** Use it whenever a business pays tax, buys an asset it can deduct over time, and will eventually stop using it.

**A broken model to repair.** A company is considering a bottling machine. All money in this unit is in **$ thousands** unless stated.

| Fact | Amount |
| --- | --- |
| Price of the machine, paid today (year 0) | 500 |
| Working capital tied up today, released in year 4 | 40 |
| Revenue minus cash operating costs, each year for years 1–4 | 160 |
| Tax depreciation (the yearly deduction the tax rules allow) | 100 a year, over 5 years |
| Expected sale price of the machine at the end of year 4 | 140 |
| Tax rate on profit | 25% |
| Required return | 10% |

We will call "revenue minus cash operating costs" the **cash operating profit**. It is profit *before* depreciation and tax.

The analyst wrote:

- "Depreciation is non-cash, so I left it out. After-tax cash is $160 \times 0.75 = 120$ a year."
- "Year 4 also gets the sale (140) and the working capital (40)."
- "Net present value (NPV) is **−37**. Reject."

The arithmetic is correct. The recommendation is wrong.

> [!question] Entry Prediction  
> Before reading on, commit to two answers.
>
> 1. If depreciation is put back into the *tax calculation*, does yearly cash go up, go down, or stay the same?
> 2. Should all 140 from the sale count as cash the company keeps?

> [!check]- Answer & Why
>
> 1. **It goes up**, from 120 to 145. Depreciation pays nobody, but the tax rules let you subtract it before tax is calculated. A lower taxable profit means a smaller tax payment, and tax is paid in cash.
> 2. **No.** The company keeps 130. Part of the sale price is taxed, for a reason shown in Step 3 below.
>
> The first error makes the project look worse and the second makes it look better. They do not cancel out.

### Conceptual Why + Worked Example

#### Step 1: Why a non-cash charge changes cash

**Taxable profit** is the profit figure that tax is charged on. To **deduct** an amount means to subtract it when working out that figure.

Here is one year of the machine, with and without the depreciation deduction:

| One year | No deduction | With deduction |
| --- | --- | --- |
| Cash operating profit | 160 | 160 |
| Less depreciation | 0 | 100 |
| Taxable profit | 160 | 60 |
| Tax at 25% | 40 | 15 |
| **Cash kept** (160 − tax) | **120** | **145** |

Depreciation never appears in the "cash kept" subtraction. It changes the **tax**, and the tax changes the cash.

The extra 25 is the **depreciation tax saving** (often called the *tax shield*):

$$
\text{Tax saving} = \text{tax rate} \times \text{depreciation} = 0.25 \times 100 = 25
$$

```mermaid
flowchart LR
    A["Depreciation 100<br/>(no cash moves)"] --> B["Taxable profit<br/>falls by 100"]
    B --> C["Tax bill<br/>falls by 25"]
    C --> D["Cash kept<br/>rises by 25"]
```

This links back to **Why Profit Is Not Cash** (ch00.it06). NOPAT here is $60 - 15 = 45$, yet the cash is 145. Adding back the 100 of depreciation closes the gap:

$$
45 + 100 = 145
$$

There are two routes to the same number. Pick **one**.

- **Route A:** NOPAT + depreciation = $45 + 100 = 145$
- **Route B:** cash operating profit after tax + tax saving = $120 + 25 = 145$

#### Step 2: Find what is left to deduct

**Tax book value** is the part of the purchase price that has *not yet* been deducted as depreciation.

$$
\text{Book value} = \text{cost} - \text{depreciation claimed so far}
$$

The tax rules spread the deduction over 5 years, but the company sells after 4:

$$
500 - (4 \times 100) = 100
$$

*Why this matters:* book value is the line the tax authority measures your sale price against.

#### Step 3: Tax the gain or loss on disposal

**Salvage value** (disposal value) is what you get for the asset when you get rid of it. Here it is an estimated 140.

$$
\text{Gain or loss} = \text{sale price} - \text{book value} = 140 - 100 = +40
$$

*Why a gain is taxed:* you deducted 400, as if the machine had lost 400 of value. The market says it lost only $500 - 140 = 360$. You deducted 40 too much, so tax takes back its share of that 40.

*Why a loss saves tax:* if the machine sells below book value, you deducted too little. The shortfall is now deductible.

$$
\text{After-tax salvage} = \text{sale price} - \text{tax rate} \times (\text{sale price} - \text{book value})
$$

$$
140 - 0.25 \times (140 - 100) = 130
$$

This one formula handles both cases. With a loss, the bracket is negative, so subtracting it **adds** cash.

```mermaid
flowchart TD
    S["Compare sale price<br/>with tax book value"] --> G["Price above book value:<br/>taxable gain"]
    S --> E["Price equals book value:<br/>no tax effect"]
    S --> L["Price below book value:<br/>deductible loss"]
    G --> G2["Cash = price minus tax"]
    E --> E2["Cash = price"]
    L --> L2["Cash = price plus tax saved"]
```

#### Step 4: Build the timeline and discount it

We assume tax is paid, or saved, in the same year as the event that causes it.

| Year | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Machine | −500 |  |  |  |  |
| Working capital | −40 |  |  |  | +40 |
| Operating cash after tax |  | 145 | 145 | 145 | 145 |
| After-tax salvage |  |  |  |  | +130 |
| **Free cash flow** | **−540** | **145** | **145** | **145** | **315** |
| Discount factor at 10% | 1 | 0.9091 | 0.8264 | 0.7513 | 0.6830 |
| Present value | −540 | 131.8 | 119.8 | 108.9 | 215.1 |

$$
\text{NPV} \approx +36
$$

The working capital release is **not taxed**. It is your own money coming back, not a profit.

The corrected case says **accept** where the broken one said reject. The gap of about 73 comes from two repairs:

| Repair | Effect on NPV |
| --- | --- |
| Add the tax saving of 25 in each of 4 years | about +79 |
| Deduct the tax of 10 on the sale gain | about −7 |
| **Net change** | **about +72** |

The 72 and 73 differ only because −37 and +36 are each rounded.

### Faded Example

A food company is considering an oven. Fill in (a) to (f).

- Cost 400 today. Tax depreciation is 100 a year over 4 years.
- Working capital of 20 is tied up today and released in year 3.
- Cash operating profit is 180 a year for years 1–3.
- The oven is sold at the end of year 3 for 60.
- Tax rate is 30%. Required return is 10%.

| Step | Working | Result |
| --- | --- | --- |
| Yearly tax saving | $0.30 \times 100$ | **30** |
| Yearly operating cash | $180 \times 0.70 + 30$ | **(a)** |
| Book value at end of year 3 | (b) | **(b)** |
| Gain or loss | $60 -$ book value | **(c)** |
| After-tax salvage | (d) | **(d)** |
| Total year-3 cash flow | (e) | **(e)** |
| NPV (factors for years 1–3: 0.9091, 0.8264, 0.7513) | (f) | **(f)** |

> [!question] Your turn  
> Complete (a) to (f). For (c), say whether it is a gain or a loss, and predict the direction of the tax effect before you calculate it.

> [!check]- Answer & Why
>
> - **(a) 156.** Check by the other route: tax is $0.30 \times (180 - 100) = 24$, and $180 - 24 = 156$.
> - **(b) 100.** Only three of the four deductions have been claimed: $400 - 300$.
> - **(c) A loss of 40.** The sale price is below book value, so the loss is deductible and saves tax.
> - **(d) 72.** $60 - 0.30 \times (60 - 100) = 60 + 12$. The buyer pays 60, and the loss cuts your tax bill by 12.
> - **(e) 248.** $156 + 72 + 20$. All three arrive in year 3.
> - **(f) About +37.** Today's outlay is 420. Years 1 and 2 are worth $156 \times 1.7355 \approx 270.7$. Year 3 is worth $248 \times 0.7513 \approx 186.3$. So $270.7 + 186.3 - 420 \approx 37$.

### Boundary Conditions & Failure Modes

#### When the simple procedure needs changing

- **No taxable profit to reduce.** The yearly saving assumes the company has enough profit, from this project or elsewhere, to use the deduction. If it does not, the saving may come later or be lost, depending on the tax rules.
- **Two kinds of depreciation.** The accounts and the tax return can use different schedules. Use the **tax** schedule for both the saving and the book value.
- **Assets not depreciated.** Land usually is not. Its book value then normally stays at what you paid.
- **Disposal that costs money.** If removing an asset costs 30, its book value is zero and the cost is deductible, the cash flow is $-30 + 0.25 \times 30 = -22.5$.
- **Local rules differ.** Some tax codes tax asset gains at a separate rate, or pool many assets together instead of taxing each sale. Check before using one flat rate.

#### Timing changes value, even when the total does not

Take the 500 machine kept until fully depreciated, at a 25% tax rate. Total tax saved is 125 under either schedule below.

| Schedule | Saving per year | Present value at 10% |
| --- | --- | --- |
| Over 5 years | 25 for 5 years | about 95 |
| Over 2 years | 62.5 for 2 years | about 108 |

Faster depreciation is worth more because the cash is saved sooner.

#### A precise NPV can rest on a rough guess

The bottling machine's sale price is a guess about a market four years away. Change only that input:

| Sale price | After-tax salvage | NPV |
| --- | --- | --- |
| 140 | 130 | about +36 |
| 100 | 100 | about +15 |
| 60 | 70 | about −5 |

Reverse-solving shows that the case needs a sale price of roughly **70 or more** to add value. Writing "NPV = 35.74" would not make the 140 any more reliable. Ask what evidence supports it, such as recent prices for used machines of the same age.

#### Common construction errors

- **Counting the saving twice:** using Route A and then adding the tax saving again.
- **Selling the asset and keeping its income:** after the sale year, the machine's cash flows must stop unless a replacement is bought and paid for.
- **Forgetting a forgone sale:** if a project uses a machine you already own and could sell, the after-tax sale value you give up is an opportunity cost of the project.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted  
> A company buys a packaging line for 600. Tax depreciation is 100 a year over 6 years. The company will run it for 4 years, then sell it for 260. Cash operating profit is 210 a year. Working capital of 50 is tied up today and released in year 4. The tax rate is 20% and the required return is 10%.
>
> Find the yearly operating cash, the after-tax salvage, the year-4 cash flow and the NPV.  
> Discount factors for years 1–4: 0.9091, 0.8264, 0.7513, 0.6830.

> [!check]- Answer & Why
>
> - **Operating cash: 188.** Tax is $0.20 \times (210 - 100) = 22$.
> - **Book value: 200.** $600 - 400$.
> - **After-tax salvage: 248.** The gain is 60 and the tax on it is 12.
> - **Year-4 cash flow: 486.** $188 + 248 + 50$.
> - **NPV: about +149.** Today's outlay is 650. The present value is $188 \times 2.4869 + 486 \times 0.6830 \approx 467.5 + 331.9 = 799.4$.
>
> If you got a book value of zero, you depreciated over the 4 years of use instead of following the 6-year tax schedule.

> [!question] Problem 2: Transfer to a public-private deal  
> A city offers a 5-year **concession** (a time-limited right to run a public asset) for a parking garage. The operator pays 500 today to build it. Tax depreciation is 100 a year over the 5 years. Cash operating profit is 150 a year. The tax rate is 25% and the required return is 10%.
>
> The contract says the garage goes back to the city for **no payment** at the end of year 5. The operator must also spend 40 on repairs that year before handing it over. Assume that spending is deductible then.
>
> The sponsor's model shows yearly cash of 137.5, plus an untaxed "terminal value" (assumed sale value at the end) of 250 in year 5. It reports an NPV of about +176.
>
> Find the faulty assumption and recalculate. Factors: the five years of factors add to 3.7908, and the year-5 factor is 0.6209.

> [!check]- Answer & Why  
> **The faulty assumption:** the operator has nothing to sell. The contract gives the asset back for free, so the 250 must be zero. The model also left out the repairs.
>
> - The yearly cash of 137.5 is correct: $150 - 0.25 \times (150 - 100)$.
> - Repairs cost $40 \times (1 - 0.25) = 30$ after tax.
> - There is no loss on handover to deduct, because book value is already zero.
> - $\text{NPV} \approx 137.5 \times 3.7908 - 30 \times 0.6209 - 500$
> - $\text{NPV} \approx 521.2 - 18.6 - 500 \approx +3$
>
> **Diagnosis:** almost all of the reported value came from selling something the operator would not own. The project now barely earns its required return, so a small shortfall in parking demand would make NPV negative.
>
> **Habit to keep:** read the contract before accepting any end value. Note also that returning the garage does not settle who pays if the operator fails early. A city may still face a public rescue.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| "Depreciation is non-cash, so ignore it" | Run the tax calculation with it |
| A sale price at the end | Find the tax book value, then tax the gain or loss |
| Project life shorter than tax life | Expect book value to be above zero |
| A concession, lease or hand-back clause | Check who owns the asset at the end |
| A large end value | Test a lower one and ask for evidence |

**Invariants**

- Depreciation moves no cash. The **tax effect** of depreciation does.
- $\text{Tax saving} = \text{tax rate} \times \text{tax depreciation}$, when there is profit to use it.
- $\text{After-tax salvage} = S - t(S - B)$, where $S$ is sale price, $B$ is tax book value and $t$ is tax rate.
- With full use of deductions at one tax rate, total net deductions equal cost minus sale price. For the bottling machine: $400 - 40 = 500 - 140$.

**Error traps**

- Adding depreciation itself to cash that was never reduced by it.
- Treating the whole sale price as tax-free.
- Taxing the release of working capital.
- Using accounting book value in place of tax book value.
- Trusting decimal places more than the sale price estimate behind them.
