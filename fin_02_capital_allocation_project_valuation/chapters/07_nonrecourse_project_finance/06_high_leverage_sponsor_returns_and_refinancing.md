## High Leverage, Sponsor Returns and Refinancing

### Advance Organizer

You can already size a loan for a **special purpose vehicle** (the separate company that owns one project). This unit asks what that loan does to the returns of the **sponsor**, the firm that organises the project and invests equity in it.

The problem it solves: a pitch shows a high owners' return, and you must work out whether it comes from a **good project**, from **borrowing**, from **timing**, or from **fees the sponsor collects on the side**.

Four refreshers:

- **Debt sizing:** lenders divide the cash available for debt service by a target debt service coverage ratio (DSCR) to get the largest yearly loan payment they will accept.
- **Leverage and risk:** fixed loan payments push the swings in project cash onto the owners.
- **IRR:** the discount rate at which net present value (NPV) equals zero.
- **Cheap debt:** adding it raises the return owners require, so the blended cost of funding does not keep falling.

> [!question] Entry Prediction  
> A plant costs 1,000 (all amounts in this unit are in millions). It produces 150 of cash a year for 10 years, then nothing. Its risk calls for a 9% return. The sponsor borrows 800 at 6% and earns **16% a year** on its own 200. Ignore tax.
>
> Is this a good project? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** The plant itself returns about 8.1%, below the 9% its risk requires. The 16% describes the owners' thin slice after borrowing, and that slice carries much more risk than the plant does.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one plant, two returns

The **project IRR** uses all the cash the project produces against its full cost, ignoring who supplied the money:

- Cash flows: −1,000 today, then +150 for 10 years.
- IRR: **8.1%**.
- NPV at 9%: the ten yearly discount factors add to 6.418, so $150 \times 6.418 - 1{,}000 = -37$.

The **equity IRR** uses only what the owners put in and get back:

- Loan payment: the ten discount factors at 6% add to 7.360, so the level payment is $800 / 7.360 = 108.7$.
- Owners' cash: $150 - 108.7 = 41.3$ a year, on an investment of 200.
- IRR: **16.0%**.

#### Representational: turn only the debt dial

The plant is identical in every row. The "required" column assumes no tax and a 6% loan rate, so the blend of the two required returns must still equal 9%. At 80% debt, $0.2\,r_E + 0.8 \times 6\% = 9\%$, so $r_E = 21\%$. These use day-one weights, so treat them as approximations.

| Debt | Yearly loan payment | Owners' yearly cash | DSCR | Equity IRR | Owners' required return |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 150 | none | 8.1% | 9% |
| 500 | 68 | 82 | 2.21 | 10.2% | 12% |
| 800 | 109 | 41 | 1.38 | 16.0% | 21% |
| 900 | 122 | 28 | 1.23 | 24.7% | 36% |

The equity IRR climbs, but the bar climbs faster. **Every row falls short.**

Now let project cash drop 20%, to 120:

- With no debt, owners' cash falls 20%.
- With 800 of debt, it falls from 41.3 to 11.3, a drop of 73%.
- With 900 of debt, the company is 2.3 short of its loan payment. A debt service reserve account could cover that for a while, but not repair it.

#### Abstract: the invariant

> **Project IRR judges the asset. Equity IRR judges one financed slice of it.** Compare project IRR with the project's required return (WACC). Compare equity IRR with the cost of equity *at that level of debt*. Borrowing raises equity IRR only when the debt rate is below the project IRR.

The last sentence is a boundary you can test. If the 800 loan cost 9%, above the plant's 8.1%, the payment would be 124.7, owners would receive 25.3 a year, and the equity IRR would **fall** to about 4.6%.

### First-Principles Mechanism & Misconceptions

#### Why contracted cash can carry so much debt

A lender gains nothing extra if the project does brilliantly. It is owed a fixed amount, so it cares mainly about how low the cash could go. A **revenue contract**, such as an offtake agreement where a buyer commits to purchase the output at a set price, narrows that range.

Compare the same expected 150 a year, with illustrative coverage targets:

|  | Contracted price, strong buyer | Sells at whatever the market pays |
| --- | --- | --- |
| Target DSCR | 1.25 | 2.00 |
| Largest yearly payment | $150/1.25 = 120$ | $150/2.00 = 75$ |
| Largest loan (× 7.360) | about 883 | about 552 |

The contract raises borrowing capacity by making cash **predictable**. The price risk has moved to the buyer, so a financially weak buyer makes a weak contract.

**Misconception: "Heavy project debt proves debt is the cheap way to fund anything."**

- *Predict:* if a contracted plant can borrow 85%, should a fashion retailer do the same to get cheap money?
- *Refute:* the retailer's sales can fall sharply in one season, while its loan payment would not fall at all.
- *Repair:* high debt is a **consequence** of steady, contracted cash in a company built to do one thing. It does not show that debt is cheap elsewhere, or even that this project creates value. Our 8.1% plant can borrow heavily and still miss its 9% bar.

#### Refinancing: the gain

**Refinancing** means replacing an existing loan with a new one. Once a plant is built and running, lenders may offer better terms because construction risk has gone.

Take the 800 loan after year 3. The balance is 607. Lenders now offer 5% and accept a DSCR of 1.25, so the yearly payment can be 120. Over the 7 remaining years that supports a loan of 694.

The sponsor repays 607 and takes out **87 in cash**. Later yearly cash falls from 41.3 to 30. The equity IRR rises from **16% to about 20%**, with no extra output from the plant.

Split the gain into its two parts, valuing both at the new 5% rate:

| Part | Effect on yearly payment | Value at year 3 |
| --- | --- | --- |
| Cheaper rate on the existing 607 | 108.7 falls to 104.9 | **+22**, a real saving |
| Borrowing an extra 87 | 104.9 rises to 120 | 87 received − 87 owed = **0** |

Only the first part adds value, before any fees for ending the old loan. The second brings the owners' own future cash forward. It lifts IRR because IRR rewards early cash, and it thins the cushion (DSCR drops from 1.38 to 1.25).

#### Refinancing: the risk

Some loans end early. Suppose the 800 loan has payments set as if it ran 10 years, but it **matures after 5**. The unpaid 458 then falls due in one lump, called a **balloon**. The sponsor plans to borrow again, using the last 5 years of cash.

| Conditions in year 5 | Largest new loan | Gap against 458 |
| --- | --- | --- |
| 6% rate, DSCR 1.25, cash 150 | 505 | none |
| 9% rate, DSCR 1.40, cash 150 | 417 | 41 short |
| 9% rate, DSCR 1.40, cash 135 | 375 | 83 short |

**Refinancing risk** is that gap. In the middle row the plant performs exactly as forecast and still cannot repay. Unless someone puts in new money or the lenders agree to new terms, the loan is in default. With non-recourse debt the sponsor is not obliged to fill the gap.

#### Profit earned outside the equity stake

A sponsor can be paid by the project company in more than one role: as owner, as builder under the construction contract, and as operator.

```mermaid
flowchart LR
    L["Lenders"] -->|"loan 800"| V["Project company"]
    S["Sponsor"] -->|"equity 200"| V
    V -->|"build price 1,000"| B["Sponsor's construction arm"]
    V -->|"operating fee"| O["Sponsor's operating arm"]
    V -->|"loan payments first"| L
    V -->|"leftover cash last"| S
    B -->|"margin 100"| S
    O -->|"margin 10 a year"| S
```

Only the "leftover cash" arrow depends on the project doing well enough to clear its debt. The construction margin arrives at the start, largely out of lenders' money.

**Worked example.** The construction arm builds for 900 and charges 1,000. The operating arm earns a margin of 10 a year. The sponsor owns all the equity. Treat construction as instant.

1. **Net money at risk.** $200 - 100 = 100$. *Why:* the margin returns half the stake on day one.
2. **Base case (cash 150).** The sponsor receives $41.3 + 10 = 51.3$ a year on 100, an IRR of about 50%. *Why:* all sponsor cash counts, not only the dividends.
3. **Bad case (cash 120), owners still paid.** The sponsor receives $11.3 + 10 = 21.3$ a year, about 17%. The equity alone returns 113 on 200, a loss.
4. **Bad case with cash trapped.** DSCR is $120/108.7 = 1.10$. If the lock-up trigger is 1.15, owners get nothing. Assume this lasts all 10 years. The sponsor still collects $100 + 10 \times 10 = 200$, its original stake. *Why it matters:* it recovers its money but earns no return, far better than losing 200.

**Boundary:** a margin is not automatically a hidden gain. A fixed-price builder carries real cost-overrun risk, and if the arm could earn the same margin on another job, that margin is not extra (opportunity cost). Ask what an independent builder would charge.

**Faded example: now bring in co-investors.** Same bad case with owners still paid 11.3 a year. The sponsor holds only 25% of the equity, putting in 50. Outside investors put in 150. The sponsor keeps both contracts.

- Step 1, sponsor on day one (given): $-50 + 100 = +50$.
- Step 2, sponsor each year (given): $0.25 \times 11.3 + 10 = 12.8$.

> [!question] Your step  
> Work out the outside investors' cash flows. Then say what the sponsor's flows imply about its IRR.

> [!check]- Answer & Why  
> Outsiders pay 150 and receive $0.75 \times 11.3 = 8.5$ a year, only 85 in total. They lose money. The sponsor's flows are **all positive**: it is ahead on day one and stays ahead. With no sign change there is no IRR to compute. The same weak plant produces a loss for one group of owners and a certain-looking profit for another, because only one group is also paid as builder and operator.

**Misconception: "A sponsor investing equity must believe the forecast."**

- *Predict:* does a 200 cheque show the sponsor expects 150 a year?
- *Refute:* in step 4, the sponsor recovers 200 even when owners receive nothing. With co-investors, it is repaid twice over on day one.
- *Repair:* the cheque is evidence of confidence only to the extent that the sponsor **loses if the forecast fails**. Count every payment it receives, when it receives it, and subtract from its stake.

### Contrasting Cases

|  | A: Strong contracted plant | B: Weak plant, sponsor also builds | C: Non-example, payout from new debt |
| --- | --- | --- | --- |
| Project IRR vs required | 12% vs 9% | 7% vs 9% | unchanged by the loan |
| Debt | High, contracted cash | High, contracted cash | Raised further at the same rate |
| Equity IRR | High | May still look high | Rises |
| Source of sponsor's gain | The asset earns more than it needs to | Fees and margin from others' money | Cash moved earlier |
| Value created? | Yes | No for the project as priced | No (ignoring tax and fees) |

All three can show an impressive equity IRR, and A and B can show the same debt share. The number alone cannot tell them apart. The project IRR, the split of the sponsor's cash by role, and the timing can.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can borrowing raise equity IRR without making the project any better?

> [!check]- Answer & Why  
> When debt costs less than the project IRR, the spread earned on borrowed money goes to a smaller equity stake, raising its percentage return. The same fixed payment makes that stake swing more, so owners require more too. The project's cash and cost are unchanged.

> [!question] 2. Discrimination  
> Refinancing X cuts the rate on an unchanged balance. Refinancing Y keeps the rate but lends more, funding a payout. Both raise equity IRR. Which creates value for the owners?

> [!check]- Answer & Why  
> **X** does, if the saving exceeds the fees: owners pay less for the same money. **Y** hands owners cash today that they repay with interest at the same market rate, so its net value is zero before tax and fees. Its higher IRR comes from timing, and it leaves the company more fragile.

> [!question] 3. Novel transfer  
> A water treatment concession costs 500 and produces 55 a year for 15 years. Required return is 9%, and the 15 discount factors at 9% add to 8.06. The sponsor puts in all 100 of equity and borrows 400. Its construction arm earns an extra margin of 60 on day one, and its operating arm earns 5 a year. Is the project good at this price? What does the sponsor get, in present value, if the equity never pays anything?

> [!check]- Answer & Why  
> **Project:** $55 \times 8.06 - 500 = -57$. It destroys value at this price.  
> **Sponsor with zero dividends:** $-100 + 60 + 5 \times 8.06 = +0.3$, about break-even. It can lose every dividend and still earn its 9% overall. Its investment therefore says little about its faith in the forecast. A co-investor or lender should test the cash forecast independently and compare the build price with rival bids.

> [!question] 4. Spiral link: IRR choosing wrongly  
> For the 1,000 plant, a banker recommends 900 of debt over 800 because the equity IRR is 24.7% instead of 16%. Give two reasons this ranking fails.

> [!check]- Answer & Why  
> First, IRR ignores scale and risk: 24.7% is earned on 100, 16% on 200, and the required return jumps from 21% to 36%. Second, more debt adds fragility: a 20% fall in cash leaves the 900 structure unable to meet its payment. With no tax and fairly priced debt, reslicing the funding leaves the plant's NPV at −37. In practice lenders would also likely charge more than 6% at 90% debt.

### Retention Anchors

**Primitives**

- Project IRR: all project cash against total cost.
- Equity IRR: owners' cash in and out, after debt.
- Refinancing gain: better terms on a replacement loan. Refinancing risk: the replacement is too dear or too small.
- Sponsor's true exposure: stake minus what it collects in other roles, adjusted for timing and opportunity cost.

**Causal edges**

- Predictable cash → higher debt capacity.
- Debt cheaper than project IRR → higher equity IRR **and** higher required return.
- Cash paid earlier → higher IRR, not necessarily higher value.
- Fees and margins → sponsor can gain while other funders lose.

**Refuted**

- "Heavy project debt proves debt is cheap for anything." It reflects the steadiness of that project's cash.
- "Sponsor equity proves belief in the forecast." Check what the sponsor loses if the forecast is wrong.
