## Estimating What Equity and Debt Require

### Advance Organizer

So far, the discount rate in your valuations has been handed to you. This unit shows where it comes from. A company gets money from two groups: **owners** (equity) and **lenders** (debt). Each requires a yearly return, and you will build both.

- **From ch05.it03:** only market-wide risk earns a higher required return, and *beta* measures how strongly something moves with market swings.
- **From ch01.it01:** a dollar later is worth less than a dollar now, and the discount rate says how much less.

All companies and figures here are invented for teaching. Money amounts are in millions.

> [!question] Entry Prediction  
> Harbor Cold Storage pays its shareholders a yearly **dividend** (a cash payout) equal to 2% of the share price. Four years ago it borrowed at 5%. Today its bank would charge 9% for a new loan. A government bond (a tradable loan to the government) currently returns 6% a year.
>
> Commit to two numbers: what yearly return does owners' money require, and what does borrowed money cost for a new project?

> [!check]- Answer & Why  
> Debt costs **9%**, because that is what new money costs now. Owners require **more than 9%**, because they are paid after the lender and so carry more risk. Neither 2% nor 5% works. Both are even below the 6% available on the government bond.
>
> If you answered 2% or 5%, you used a payment the company makes today instead of the return a money provider would demand today.

### Concrete-to-Abstract Model

#### A model precise to the cent, and wrong

Harbor's analyst values a new warehouse with a **discounted cash flow (DCF) model**, which turns future cash into today's value. To keep one moving part, suppose owners pay for all of it.

- The warehouse costs 1,000 today.
- It produces 100 of cash every year forever, so it is a level perpetuity: value = yearly cash ÷ rate.
- The analyst writes: "We only pay shareholders 2%, so discount at 2%."

The spreadsheet reports a value of 5,000.00 and a net present value of +4,000.00. The arithmetic is flawless. The rate is wrong. As in *The Model Precise to the Cent*, decimal places say nothing about whether the inputs are right.

Owners could put their money elsewhere at similar risk. What they give up by leaving it here is the real cost, whether or not any cash is paid out.

#### Building the owners' rate

Start with what anyone can earn without taking market risk, then add pay for the risk taken.

1. The **risk-free rate** $r_f$ is the return on money lent with practically no chance of non-payment. The usual stand-in is a government bond yield (the yearly return at today's price) in the same currency as your cash flows, lasting about as long as the project.
2. The **market risk premium** (MRP) is the *extra* yearly return investors require for holding the whole stock market instead of that safe bond.
3. **Beta** $\beta$ scales the premium up or down for this particular investment.

The **cost of equity** $r_E$ is the yearly return owners require. The capital asset pricing model (CAPM) builds it like this:

$$
r_E = r_f + \beta \times \text{MRP}
$$

#### Reading the lenders' rate

The **cost of debt** $r_D$ is the rate lenders would charge this borrower **today** for new money of similar length and risk. You can read it from a current loan quote or from the current yield on the company's traded bonds. It contains the safe rate plus the lender's extra charge for the chance of not being repaid.

```mermaid
flowchart TD
    RF["Safe rate<br/>read from today's market"]
    B["Beta<br/>estimate"]
    M["Market risk premium<br/>estimate"]
    X["Owners' extra<br/>beta × premium"]
    E["Cost of equity"]
    S["Lender's extra charge<br/>set by today's lenders"]
    D["Cost of debt"]
    RF --> E
    B --> X
    M --> X
    X --> E
    RF --> D
    S --> D
    DIV["Dividend paid"] -. "not the cost" .-> E
    OLD["Old loan rate"] -. "not today's cost" .-> D
```

The invariant: **a required return is what money of this risk could earn elsewhere today.** It looks forward. Past contracts and past payouts do not set it.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Harbor's two rates

Given: government bond yield 6%, market risk premium 5%, beta of owners' money in this warehouse 1.4, new-loan quote 9%. Cash flows include inflation (nominal), so the rates must too, and market yields and loan quotes normally do.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Set the floor | $r_f = 6\%$ | No one should accept less for a risky claim than for a safe one. |
| 2. Price the owners' risk | $1.4 \times 5\% = 7\%$ | This investment swings more than the market, so it earns more than one market premium. |
| 3. Cost of equity | $6\% + 7\% = 13\%$ | Pay for waiting plus pay for market risk. |
| 4. Cost of debt | $9\%$ | This is the price of new money. The lender's extra is $9 - 6 = 3$ percentage points. |
| 5. Sanity check | $6\% < 9\% < 13\%$ | Lenders are paid before owners, so owners should require more. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 260" width="100%" style="max-width:440px" role="img" aria-label="(svg_diagram) Cost of equity and cost of debt stacked on the same safe rate">  
<title>(svg_diagram) Both rates stand on the safe rate</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
<rect x="60" y="136" width="110" height="84" fill-opacity="0.12" stroke="currentColor" />  
<rect x="60" y="38" width="110" height="98" fill-opacity="0.28" stroke="currentColor" />  
<rect x="210" y="136" width="110" height="84" fill-opacity="0.12" stroke="currentColor" />  
<rect x="210" y="94" width="110" height="42" fill-opacity="0.28" stroke="currentColor" />  
<text x="115" y="178">safe 6%</text>  
<text x="265" y="178">safe 6%</text>  
<text x="115" y="91">market risk 7%</text>  
<text x="265" y="119">lender's extra 3%</text>  
<text x="115" y="30">13%</text>  
<text x="265" y="86">9%</text>  
<text x="115" y="242">Cost of equity</text>  
<text x="265" y="242">Cost of debt</text>  
<line x1="40" y1="150" x2="340" y2="150" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="40" y1="192" x2="340" y2="192" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="389" y="154">old loan 5%</text>  
<text x="389" y="196">dividend 2%</text>  
</g>  
</svg>

#### Which inputs deserve a range

| Input | What kind of number | Central | Range to test |
| --- | --- | --- | --- |
| Safe rate | Observed (which bond to use is a judgement) | 6% | Hold |
| Market risk premium | Estimate; cannot be observed | 5% | 4% to 6% |
| Beta | Estimate from past price movements | 1.4 | 1.1 to 1.7 |
| New-loan rate | Observed, if it is a firm quote | 9% | Hold |

The premium really is disputed. Figures of roughly 4% to 7% are commonly used for large markets.

Now rerun the warehouse, taking both estimates at their low ends and then both at their high ends.

| Case | Cost of equity | Value (100 ÷ rate) | Value − 1,000 |
| --- | --- | --- | --- |
| Low | 6 + 1.1 × 4 = 10.4% | about 960 | about −40 |
| Central | 13.0% | about 770 | about −230 |
| High | 6 + 1.7 × 6 = 16.2% | about 620 | about −380 |

The value is uncertain, but the decision is not: reject in all three cases. Reverse-solving shows the warehouse would need a required return of 10% or less to break even.

#### Faded practice: Bay Ferries

> [!question] Finish the build  
> Bay Ferries: government bond yield 5%, premium 6% (range 4% to 7%), beta 0.8 (range 0.6 to 1.0). It pays a 1% dividend, has an old loan at 4%, and has a new-loan quote of 8%.
>
> Done for you: the floor is 5%, and the owners' extra is $0.8 \times 6\% = 4.8\%$.
>
> You finish: (a) cost of equity, (b) cost of debt, (c) the low-to-high range for equity, (d) anything in that range you do not believe.

> [!check]- Answer & Why  
> (a) $5\% + 4.8\% = 9.8\%$. The safe rate is added back because owners must be paid for waiting as well as for risk.
>
> (b) $8\%$. The 4% is an old contract and the 1% is a payout. Neither is a price for new money.
>
> (c) Low: $5 + 0.6 \times 4 = 7.4\%$. High: $5 + 1.0 \times 7 = 12\%$.
>
> (d) The low end, 7.4%, is below the 8% lenders ask. Owners stand behind lenders in the same company, so they should not accept less. Treat that corner as a warning about the inputs, and say that you believe the cost of equity lies above 8%.

#### Misconception repair

**"Equity costs only the dividend we pay."** By this logic, a company that pays no dividend gets free money, and any project returning more than zero looks worthwhile. Owners still give up the return available elsewhere. A dividend is one way they receive cash, not the measure of what they require.

**"Our loan is at 5%, so debt costs 5%."** Suppose Harbor buys a small rival for 1,000, funded by a *new* loan, and the rival brings in 70 a year (ignore tax here).

| Rate used | Yearly interest | Left over |
| --- | --- | --- |
| Old loan, 5% | 50 | +20 (looks good) |
| Today's quote, 9% | 90 | −20 (loses money) |

The old loan stays at 5% whether or not Harbor buys the rival. The with-versus-without difference is the new loan at 9%. The old rate still belongs in the forecast of interest actually paid on the old loan.

**"Debt is always cheaper than equity."** In the same company at the same moment, lenders normally require less than owners because they are paid first. That does not make borrowing a free saving: fixed debt payments make the owners' share swing harder, so owners require more. Across companies, a shaky firm's new loan at 15% costs more than a sturdy firm's equity at 10%.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain to a colleague why a company paying no dividend still has a cost of equity, and why a signed loan rate may not be its cost of debt.

> [!check]- Answer & Why  
> A strong answer: "Both costs are what providers of money could require for this risk *today*. Owners give up other investments even when we pay them nothing, and new lending is priced at current conditions, not the conditions when we signed."
>
> The essential link is *opportunity given up now*. "Equity is riskier" alone explains why $r_E$ is higher, not why it exists without a dividend.

> [!question] 2. Transfer: a toll road bid  
> A private consortium bids for a **concession** (a time-limited contract to build a road and collect its tolls). Its business case says:
>
> - "No dividends for five years, so owners' money is free."
> - "Debt costs 6%, the rate on our sponsor's head-office loan from years ago."
> - Owners put in 500 today and expect a single payment of 900 in year 5.
>
> Today: government bond yield 7%, premium 5% (range 4% to 6%), beta 1.2 (range 1.0 to 1.6). A lender quotes 11% for a loan repaid only from this road's tolls.
>
> (a) Build both rates. (b) Judge the owners' investment, including the range. (c) The ministry says that because private parties charge such rates, all risk has left the public books. Do you agree?

> [!check]- Answer & Why  
> **(a)** $r_E = 7 + 1.2 \times 5 = 13\%$ and $r_D = 11\%$. The head-office loan is both old and backed by a different borrower, so it prices neither today's money nor this road's risk.
>
> **(b)** At 13%, value is $900 / 1.13^5 \approx 488$, about 12 short of the 500 paid in. The range for $r_E$ is 11% to 16.6%, giving values from about 534 down to about 418.
>
> Break-even solves $500(1+r)^5 = 900$, so $r \approx 12.5\%$. The verdict is **revise**: the bid works only if owners require less than about 12.5%, below the central estimate. The 11% low case is also doubtful, since it gives owners no more than lenders. "Free money" would have valued the payment at 900.
>
> **(c)** No. A high rate shows that private parties want pay for risk they expect to carry. It does not show they carry all of it. If traffic fails, the government may still rescue the road to keep it open. Check the contract for government guarantees and for payments promised if it ends early.

### Retention Anchors

**Core primitives**

- Cost of equity: $r_E = r_f + \beta \times \text{MRP}$.
- Cost of debt: today's rate for new borrowing by this borrower at this risk and length.
- Observed inputs (safe yield, firm quote) differ from estimated ones (premium, beta).

**Causal edges**

- Money could go elsewhere → it has a cost even when no cash is paid out.
- More market-wide risk → higher beta → higher cost of equity.
- Lenders paid first → they normally require less than owners of the same company.
- Uncertain inputs → report a range and check whether the decision changes inside it.

**Boundary conditions**

- CAPM is a simplification that explains past returns only imperfectly. Treat its output as an estimate.
- A government that might not pay has a yield that is not truly risk-free.
- For a borrower near failure, the quoted rate is a promise that may be broken, so it overstates what lenders can expect to earn.
- Match currency and inflation treatment between cash flows and rates, and refresh the rates at the valuation date.

These are the two rates as the providers of money ask them. The next unit puts them together into one rate for the whole business.
