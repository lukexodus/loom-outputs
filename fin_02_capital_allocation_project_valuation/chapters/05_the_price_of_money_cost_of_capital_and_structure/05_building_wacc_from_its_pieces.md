## Building WACC From Its Pieces

### Advance Organizer

A committee approves a warehouse because the spreadsheet says it is worth **92.31 million more than it costs**. The arithmetic is flawless. The discount rate was built from the wrong numbers, and with the right ones the answer is **44 million less than it costs**. Two decimal places did not make the model accurate.

**Goal.** Build the discount rate for a project funded by both lenders and owners, apply it to the matching cash flow, and catch models that do either wrongly.

**What you bring**

- A **weighted average** counts each item in proportion to its share, and the shares sum to 100%.
- **Estimating what funders require:** the cost of debt is today's borrowing rate, and the cost of equity (the owners' required return) comes from the capital asset pricing model (CAPM).
- **Free cash flow** is after-tax operating profit, plus depreciation, minus spending on long-lived assets, minus any increase in working capital.
- **Taxes change cash:** a deductible expense lowers the tax bill, just as depreciation or a loss on disposal did earlier.

**When this applies.** A discounted cash flow (DCF) model values something by discounting its future cash to today. Use this procedure when the thing being valued has about the same risk as the business whose rates you use, and its mix of debt and equity stays roughly steady.

All money below is in millions. All companies are invented for practice.

> [!question] Entry Prediction  
> A project costs 1,000. It produces free cash flow of 126 a year forever. Half the money is borrowed at 8%, half comes from owners who require 15%, and the tax rate is 25%.
>
> - Ana discounts at 15%: value = 126 / 0.15 = 840. "Reject."
> - Ben discounts at the loan rate, 8%: value = 126 / 0.08 = 1,575. "Approve."
>
> Who is right? What yearly free cash flow would *exactly* satisfy both funders on 1,000?

> [!check]- Answer & Why  
> Neither is right. Exactly **105** a year satisfies both.
>
| Each year | Amount |
| --- | --- |
| Interest to lenders: 500 × 8% | 40 |
| Less tax saved because interest is deductible: 40 × 25% | −10 |
| Return to owners: 500 × 15% | 75 |
| **Free cash flow needed** | **105** |
>
> So the required rate is 105 / 1,000 = **10.5%**. The project produces 126, so it is worth 126 / 0.105 = 1,200, a net present value (NPV) of +200.
>
> Ana charged the lenders' half of the money at the owners' rate. Ben charged the owners' half at the lenders' rate.

### Conceptual Why + Worked Example

#### Why one blended rate

Free cash flow is calculated **as if the business had no debt**. No interest and no loan repayments are taken out. It is the cash available to *everyone* who funded the business.

The discount rate must therefore be what everyone together requires. This is the **weighted average cost of capital (WACC)**: the weighted average you learned for scenarios, with funders in place of scenarios and value shares in place of probabilities.

$$
\text{WACC}=\frac{E}{E+D}\,r_E+\frac{D}{E+D}\,r_D\,(1-t)
$$

| Symbol | Meaning |
| --- | --- |
| $E$ | Market value of the owners' claim (equity) |
| $D$ | Market value of the debt |
| $r_E$ | Owners' required return |
| $r_D$ | Borrowing rate today |
| $t$ | Tax rate |

#### Why market values

**Book value** is the amount recorded in the accounts, built largely from past transactions. **Market value** is what the claim would sell for today. For shares, that is share price × number of shares.

Funders require a return on what they could get *today* by selling and investing elsewhere. An owner who paid 2 for a share now worth 6 has 6 at stake, not 2. These are **market-value weights**. If management has a realistic long-run target mix, measured in market values, use that.

#### Why debt gets multiplied by (1 − t)

Take two identical businesses, one of which borrows 500 at 8%.

|  | No debt | With debt |
| --- | --- | --- |
| Operating profit | 200 | 200 |
| Interest | 0 | 40 |
| Taxable profit | 200 | 160 |
| Tax at 25% | 50 | 40 |

The borrower pays 40 of interest but 10 less tax. The net cost is 30, or 6% of the loan. That is the **after-tax cost of debt**: $8\% \times (1-0.25) = 6\%$. The 10 is the **interest tax saving**.

#### Count financing exactly once

```mermaid
flowchart LR
  OPS["Operations"] --> FCF["Free cash flow<br/>no interest, no loan payments"]
  OWN["Owners<br/>value E, require r_E"] --> RATE["WACC"]
  LEND["Lenders<br/>value D, require r_D"] --> TAX["Multiply r_D by 1 − t<br/>interest tax saving enters here"]
  TAX --> RATE
  FCF --> PV["Present value"]
  RATE --> PV
```

Everything about financing lives in the **rate**. Nothing about financing lives in the **cash flow**.

#### Worked example: Harbor Cold Storage

Harbor is considering a warehouse that costs 600. It is the same kind of business as the rest of Harbor and will be funded in the same mix.

| Input | Value |
| --- | --- |
| Shares outstanding; price | 95 million; 6 |
| Debt: book value; market value | 400; 380 |
| Book equity | 200 |
| Rate on the old loans; rate to borrow today | 6%; 8% |
| Risk-free rate; market risk premium; beta | 5%; 6%; 1.5 |
| Tax rate | 25% |
| Warehouse revenue; cash operating costs; depreciation | 200; 100; 20 |
| Yearly replacement spending; change in working capital | 20; 0 |

**Step 1: Build the cash flow, leaving financing out.**

| Line | Amount | Why |
| --- | --- | --- |
| Operating profit: 200 − 100 − 20 | 80 | Before any interest |
| Tax at 25% | −20 | Tax as if there were no debt |
| After-tax operating profit | 60 |  |
| Add back depreciation | +20 | No cash left the business |
| Replacement spending | −20 | Cash did leave |
| **Free cash flow, level forever** | **60** |  |

**Step 2: Weights from market values.** $E = 95 \times 6 = 570$ and $D = 380$, for a total of 950. So equity is 60% and debt is 40%. (The old debt is worth less than 400 because its 6% rate is below today's 8%.)

**Step 3: Owners' rate.** Beta measures how strongly the shares swing with the whole market.

$$
r_E = 5\% + 1.5 \times 6\% = 14\%
$$

**Step 4: After-tax debt rate.** Use today's 8%, because it is what lenders require now: $8\% \times 0.75 = 6\%$.

**Step 5: Blend.**

$$
\text{WACC} = 0.60 \times 14\% + 0.40 \times 6\% = 10.8\%
$$

In a spreadsheet, with inputs in `B1:B5` ($E$, $D$, $r_E$, $r_D$, $t$):

```
=B1/(B1+B2)*B3 + B2/(B1+B2)*B4*(1-B5)
```

**Step 6: Value and decide.** Value = 60 / 0.108 = 555.6. NPV = 555.6 − 600 = **−44.4. Reject.**

#### What the shortcuts would have told the committee

| Model | Rate | Value of 60 forever | NPV |
| --- | --- | --- | --- |
| Correct | 10.8% | 555.6 | −44.4 |
| Book weights (one third equity, two thirds debt) | 8.67% | 692.3 | **+92.3** |
| Old loan rate of 6% | 10.2% | 588.2 | −11.8 |
| Owners' rate alone | 14.0% | 428.6 | −171.4 |

"The accounts give the right weights" is the error that reverses the decision here. Discounting everyone's cash at the owners' rate errs the other way and can kill good projects.

**How sure is 10.8%?** If beta is anywhere from 1.3 to 1.7, WACC runs from about 10.1% to 11.5%, and value from about 595 to 521. Report "about 11%", not "555.56". The project breaks even at a WACC of 60 / 600 = 10%, so that is the assumption to argue about.

### Faded Example

Bayline Transit bids for a three-year concession under a public-private partnership (PPP): a contract letting a private firm run a public service and collect its cash for a set period. It costs 300 today and returns free cash flow of 125 in each of years 1 to 3. A concession ends, so there is no "forever" here.

> [!question] Fill the missing steps  
> Market values: equity 300, debt 100. Book values: equity 40, debt 110. Risk-free rate 5%, market risk premium 6%, beta 2.0. Borrowing rate today 10%. Tax rate 30%.
>
> 1. Weights: equity = ____, debt = ____
> 2. $r_E$ = ____
> 3. After-tax cost of debt = ____
> 4. WACC = ____
> 5. Discount each year's 125, then find NPV = ____
> 6. Write the spreadsheet formula for the year 2 present value, with 125 in `C2`, the year number in `A2` and WACC in `$B$1`.
> 7. The sponsor's model shows NPV of about **+12.7**. What did it do?

> [!check]- Answer & Why
>
> 1. **75% and 25%**, from market values: 300/400 and 100/400.
> 2. $5\% + 2.0 \times 6\% =$ **17%**.
> 3. $10\% \times (1 - 0.30) =$ **7%**.
> 4. $0.75 \times 17\% + 0.25 \times 7\% =$ **14.5%**.
> 5. Year-by-year discounting:
>
| Year | Discount factor | Present value of 125 |
| --- | --- | --- |
| 1 | 0.8734 | 109.2 |
| 2 | 0.7628 | 95.3 |
| 3 | 0.6662 | 83.3 |
| **Total** |  | **287.8** |
>
> NPV = 287.8 − 300 = **−12.2. Reject** at this price.
>
> 6. `=C2/(1+$B$1)^A2`. The `$` signs keep the rate fixed when the formula is copied down.
> 7. It used **book weights**: 40/150 equity and 110/150 debt give a WACC of about 9.67%, a value of 312.7 and NPV of +12.7. A small book equity figure shifted most of the weight onto the cheaper rate.

### Boundary Conditions & Failure Modes

| Situation | What breaks | What to do |
| --- | --- | --- |
| Project is riskier or safer than the firm | The firm's WACC answers a different question | Use rates that fit the project's risk |
| Loan is paid down quickly, as in many concessions | Weights and rates change each year, so one fixed WACC misleads | Do not force a single rate; flag it |
| No taxable profit | Interest saves no tax now | Do not apply (1 − t) to those years unless the saving can be used elsewhere or later |
| Borrower in financial distress | The promised borrowing rate exceeds what lenders expect to receive | Treat $r_D$ with caution |
| Cash flows exclude inflation | A rate that includes inflation does not match | Make both nominal or both real |
| Interest subtracted from cash flow **and** WACC used | Financing counted twice | Remove interest from the cash flow |

**The double count in numbers.** At Harbor, debt at 40% of the 555.6 value costs about 13.3 a year after tax. Subtracting it leaves 46.7, and 46.7 / 0.108 = 432. The lenders have been charged twice.

**"Debt is cheaper, so borrow more."** Debt's rate is usually below equity's. But you cannot move Harbor to 70% debt, keep $r_E = 14\%$ and $r_D = 8\%$, and claim an 8.4% WACC. More debt makes the owners' leftover cash swing more, so they require more, and lenders may too. The next unit works through this.

**PPP guarantees.** A concession may borrow cheaply because the government has promised to cover weak revenue or repay lenders. The risk has not vanished: the public may still pay, whatever the contract is called. A PPP does not automatically move all project risk off the public balance sheet. Ask who pays if traffic or demand falls short.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: Northgate Packaging  
> Northgate can buy a new production line for 700. It matches the firm's risk and financing mix.
>
> - 70 million shares at 10 each; book equity 250
> - Debt: market value 300, book value 320; old loan rate 5%; borrowing rate today 8%
> - Risk-free rate 4%, market risk premium 6%, beta 1.0, tax 25%
> - Each year forever: revenue 308, cash operating costs 190, depreciation 30, replacement spending 30, no working capital change
>
> Find the free cash flow, WACC, value and NPV. What would a model using only the owners' rate decide? How firm is your verdict?

> [!check]- Answer & Why  
> **Cash flow:** operating profit 308 − 190 − 30 = 88. Tax is 22, leaving 66. Add 30 of depreciation and subtract 30 of spending: **66**.
>
> **Rate:** $E = 700$ and $D = 300$, so weights are 70% and 30%. $r_E = 4\% + 1.0 \times 6\% = 10\%$. After-tax debt is $8\% \times 0.75 = 6\%$. WACC $= 0.7 \times 10\% + 0.3 \times 6\% =$ **8.8%**.
>
> **Value:** 66 / 0.088 = **750**, so NPV = **+50**.
>
> **Owners' rate only:** 66 / 0.10 = 660, NPV −40. It would wrongly reject, because it ignores that 30% of the funding requires less.
>
> **Firmness:** weak. Break-even WACC is 66 / 700 = 9.43%. A beta of 1.2 gives a WACC of 9.64% and NPV of about −15. A sound verdict is "approve only if the beta and cash flow hold up under challenge", not "worth exactly 750".

> [!question] Transfer: the acquisition memo  
> A buyer proposes paying 500 for a software firm with free cash flow of 40 a year forever. The memo says: "We will borrow the full 500 at 7%. After 25% tax our cost is 5.25%. The target is worth 40 / 0.0525 = 762, so we gain 262."
>
> For a business with the target's risk, owners require 16% and lenders 9%, with a sustainable market-value mix of 80% equity and 20% debt. What is wrong, and what is your verdict on the target on its own?

> [!check]- Answer & Why  
> The memo uses the rate on **this particular loan** as the required return on the **target's cash flows**. The buyer can borrow cheaply partly because its existing business and its owners stand behind the loan. They absorb the target's risk without being charged for it in the memo.
>
> After-tax debt for the target is $9\% \times 0.75 = 6.75\%$.
>
> WACC $= 0.8 \times 16\% + 0.2 \times 6.75\% =$ **14.15%**.
>
> Value = 40 / 0.1415 = about **283**. NPV = about **−217. Reject** at this price.
>
> The price only works if the required return is 40 / 500 = 8% or lower. Any claimed benefits from combining the firms would have to be listed and valued separately. They cannot be hidden inside a low discount rate.

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| Weights taken from the accounts | What are these claims worth today? |
| Discount rate equals a loan rate | Who bears the rest of the risk? |
| Interest inside free cash flow | Is financing already in the rate? |
| The firm's WACC used on a new kind of business | Does the risk match? |
| A value quoted to two decimals | What rate would flip the decision? |

**Invariants**

- Cash to all funders is discounted at the blended rate for all funders.
- Weights sum to 100% and reflect market values.
- Only debt gets (1 − t), and only when the tax saving can be used.
- Financing appears once: in the rate.

**Common error traps:** book weights, the old loan rate in place of today's rate, the owners' rate applied to everyone's cash, interest counted twice, and reading a precise number as a reliable one.
