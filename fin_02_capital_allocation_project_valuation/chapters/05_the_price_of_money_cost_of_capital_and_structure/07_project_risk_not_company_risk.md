## Project Risk, Not Company Risk

### Advance Organizer

**Where you are:** Chapter 5, The Price of Money. You can already build one discount rate for a whole company. This unit asks what to do when a project is *unlike* that company.

**What you need from earlier:**

- **Building WACC:** the weighted average cost of capital (WACC) blends the cost of equity and the after-tax cost of debt, using market-value weights.
- **Sensitivity and scenarios:** a sensitivity moves one input at a time, while a scenario moves a consistent set of inputs and carries a weight, with all weights summing to 100%.
- **Which risks earn a return:** investors demand extra return for market-wide risk, not for firm-specific risk they can spread away by holding many companies.

**Problem solved:** a board approves a project because it beats the company's own WACC, although the project belongs to a much riskier or much safer line of business.

All companies and figures below are invented for teaching.

> [!question] Entry Prediction  
> A grocery chain has a WACC of 8%. It can build a beach resort for $1,000m that is forecast to produce $100m of free cash flow every year, forever. The forecast assumes no typhoon ever disrupts it.
>
> 1. Is the value of the resort above or below its $1,000m cost?
> 2. The board is worried about typhoons. Would you change the discount rate, the cash flows, or both?

> [!check]- Answer & Why
>
> 1. **Below.** At 8% the resort appears to be worth $100/0.08 = $1{,}250$m, but 8% is the price of *grocery* risk. People buy food in a recession and cancel holidays. A resort's cash swings more with the economy, so investors require more than 8%.
> 2. **Both, for different reasons.** The rate changes because a resort is a different *business*. The cash flows change because a typhoon is a specific event that lowers what you should expect to collect.
>
> If you answered "add a few points for typhoons", keep that answer in mind. This unit tests it.

### Concrete-to-Abstract Model

#### The broken model

The proposal team's sheet reads:

| Line | Value |
| --- | --- |
| Annual free cash flow | $100m |
| Discount rate (grocery WACC) | 8% |
| Value: $100/0.08$ | $1,250m |
| Cost | $1,000m |
| Net present value | **+$250m** |

The arithmetic is correct and the answer is wrong. The project returns 10% a year ($100m on $1,000m). That beats 8%, but 8% is not what investors require for resort risk.

#### The same fault in two other settings

| Deal | The shortcut | What breaks |
| --- | --- | --- |
| **Acquisition:** a food distributor (8%) pays $350m for a fitness app earning $30m a year | Value at 8% is $375m, so "buy" | At an app-like 14\%, standalone value is about $214m. The buyer overpays by about $136m |
| **PPP concession:** a water utility (7%) bids for a toll road | Uses the utility's 7% and the sponsor's traffic forecast | A road carrying uncertain traffic is not a water bill. Both the rate and the forecast are wrong |

A **public-private partnership (PPP) concession** is a contract in which a private firm builds or runs a public asset and earns money from it for a set period.

#### Two separate questions

```mermaid
flowchart TD
    P["Proposed project"] --> Q1["Question 1: what business is this?"]
    P --> Q2["Question 2: what specific events can hit this project?"]
    Q1 --> C["Find comparable single-business companies"]
    C --> U["Unlever their betas: remove their borrowing"]
    U --> R["Relever: add this project's borrowing"]
    R --> W["Project discount rate"]
    Q2 --> S["Build scenarios with probabilities"]
    S --> E["Expected cash flows"]
    W --> V["Value of project"]
    E --> V
```

**The invariant (the rule that holds in every case):**

> The **discount rate** follows the risk of the *activity*, not the identity of the owner. **Project-specific hazards** go into the *cash flows*.

#### Three new ideas

1. **Comparable single-business companies.** These are firms with traded shares that do essentially only what your project does. For a resort, look at hotel and resort companies. A conglomerate that owns hotels, banks and mines is useless, because its share price mixes all three.
2. **Unlevering and relevering beta.** Recall that **beta** measures how strongly a share's return moves when the whole market moves. A peer's observed beta (its **equity beta**) mixes two things: the swing of its business and the extra swing caused by its borrowing. **Unlevering** strips out the borrowing and leaves the **business beta**. **Relevering** adds back the borrowing that *your* project will carry.
3. **Project-specific risks belong in cash flows.** A typhoon, a refused permit or an inflated traffic forecast changes *how much money you expect*. Show it as scenarios, not as extra points on the rate.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the resort, rebuilt

**Given:** tax rate 25% for all firms; risk-free rate 4%; market risk premium 6%. The resort will be financed with $1 of debt for every $3 of equity (debt-to-equity, $D/E = 1/3$). Lenders would charge it 6%.

**Step 1. Choose peers by activity.** Three companies that only run resorts and hotels are selected.

*Why:* their share prices reveal how the market experiences resort risk. The grocer's share price cannot.

**Step 2. Unlever each peer.**

$$
\beta_{\text{business}} = \frac{\beta_{\text{equity}}}{1 + (1 - t)\,D/E}
$$

Here $t$ is the tax rate. The $(1-t)$ term appears because the tax saving on interest softens the effect of borrowing.

| Peer | Equity beta | $D/E$ | Divide by | Business beta |
| --- | --- | --- | --- | --- |
| A | 1.56 | 0.40 | 1.30 | 1.20 |
| B | 1.84 | 0.80 | 1.60 | 1.15 |
| C | 2.38 | 1.20 | 1.90 | 1.25 |

*Why:* the equity betas differ widely (1.56 to 2.38), but the business betas sit close together (1.15 to 1.25). Most of the difference came from borrowing. Average business beta: **1.20**.

**Step 3. Relever for the resort.**

$$
\beta_{\text{equity}} = \beta_{\text{business}} \times \left(1 + (1-t)\,D/E\right) = 1.20 \times (1 + 0.75 \times \tfrac{1}{3}) = 1.50
$$

*Why:* the resort's owners bear the business swing plus the swing from *its* debt, not the peers' debt.

**Step 4. Build the rate.**

- Cost of equity: $4\% + 1.50 \times 6\% = 13\%$
- After-tax cost of debt: $6\% \times 0.75 = 4.5\%$
- $D/E = 1/3$ means 25% debt and 75% equity.

$$
\text{WACC} = 0.75 \times 13\% + 0.25 \times 4.5\% = 10.875\%
$$

#### Worked example, continued: the typhoon

**Step 5. Put the hazard in the cash flows.** Suppose each year carries a 10% chance of a damaging typhoon, turning that year's cash flow into a $20m loss.

| Scenario for a year | Probability | Cash flow | Weighted |
| --- | --- | --- | --- |
| No damaging typhoon | 90% | +$100m | +$90m |
| Damaging typhoon | 10% | −$20m | −$2m |
| **Expected** | 100% |  | **$88m** |

*Why:* the original $100m was the *good-weather* number, not the expected number.

**Why not also raise beta?** A typhoon on one coast is unrelated to whether the whole stock market rises or falls. A shareholder who owns many companies can spread that risk away, so it earns no extra required return. It still destroys cash, so it must lower the forecast.

**Step 6. Value and decide.**

$$
\text{Value} = \frac{88}{0.10875} \approx \$809\text{m} \qquad \text{NPV} \approx 809 - 1{,}000 = -\$191\text{m}
$$

**Verdict: reject as proposed.** The team reported +$250m.

**Step 7. Test the soft input.** Using the lowest and highest peer business betas (1.15 and 1.25) gives a WACC of about 10.6% to 11.2%, and an NPV of about −$169m to −$211m. The decision holds across the range.

#### Misconception repair

**"The company's WACC applies to every project it undertakes."**

The company WACC is an average price for the company's *existing* mix of risks. Apply it everywhere and riskier projects look too good while safer ones look too poor. Over time the firm drifts into risk it is not being paid for. The company rate is right only when the project has roughly the same business risk and financing as the company.

**"Adding a few points to the rate covers any worry."**

A higher rate compounds year after year, so it punishes distant cash far more than near cash. The typhoon chance here is the same 10% every year. Compare the present value of a forecast $100m:

| Year received | No adjustment (10.875%) | Scenario: $88m at 10.875\% | Padded: $100m at 13.875% |
| --- | --- | --- | --- |
| 1 | $90.2m | $79.4m (12% lower) | $87.8m (3% lower) |
| 10 | $35.6m | $31.3m (12% lower) | $27.3m (23% lower) |
| 20 | $12.7m | $11.2m (12% lower) | $7.4m (41% lower) |

Three extra points barely touch year 1 and cut year 20 by about two fifths. Nothing about the typhoon behaves that way. Some padded rate (about 12.4% here) would reproduce the correct total, but you can only find it *after* doing the scenario work.

**"Debt is cheaper than equity, so borrow more and the rate falls."**

More debt makes the owners' claim swing harder, and lenders may charge more too. Suppose the resort used equal debt and equity, and lenders then asked 9%:

- Equity beta: $1.20 \times 1.75 = 2.10$, so cost of equity is $16.6\%$
- After-tax debt: $9\% \times 0.75 = 6.75\%$
- WACC: $0.5 \times 16.6\% + 0.5 \times 6.75\% \approx 11.7\%$

The rate **rose** from 10.9%. Likewise, the grocer's cheap borrowing rate reflects grocery cash backing the loan, not the resort's own risk.

**"A rate to three decimals is an accurate rate."**

10.875% is precise because the calculator is, not because the world is. The peer range in Step 7 is a more honest picture.

#### Faded practice: the toll road

A water utility (WACC 7%) can pay $600m for a toll-road concession. The sponsor forecasts $60m a year. Treat the long concession as lasting forever (a simplification).

**Done for you:**

| Toll-road peer | Equity beta | $D/E$ | Business beta |
| --- | --- | --- | --- |
| P | 1.40 | 1.00 | 0.80 |
| Q | 1.60 | 1.33 | 0.80 |

**Project facts:** $D/E = 2$, cost of debt 7%, tax 25%, risk-free 4%, premium 6%.

| Traffic scenario | Probability | Annual cash flow |
| --- | --- | --- |
| As forecast | 50% | $60m |
| 25% below forecast | 30% | $40m |
| 50% below forecast | 20% | $20m |

The cash flows in the lower rows already reflect the effect of lost traffic on cash.

> [!question] Your steps  
> Relever the beta, build the WACC, find the expected cash flow, then give the NPV and a verdict.

> [!check]- Answer & Why
>
> - **Relever:** $0.80 \times (1 + 0.75 \times 2) = 2.00$. Heavy borrowing turns a fairly calm business into a jumpy equity claim.
> - **Cost of equity:** $4\% + 2.00 \times 6\% = 16\%$
> - **After-tax debt:** $7\% \times 0.75 = 5.25\%$
> - **WACC:** $\tfrac13 \times 16\% + \tfrac23 \times 5.25\% \approx 8.83\%$
> - **Expected cash flow:** $0.5(60) + 0.3(40) + 0.2(20) = $46$m
> - **NPV:** $46/0.0883 - 600 \approx 521 - 600 = -$79$m. **Reject at this price.**
>
> The shortcut gave $60/0.07 - 600 \approx +$257$m. It used the wrong business's rate and treated a hopeful forecast as the expected one.
>
> **No double counting:** the scenarios correct *how much* cash to expect. Beta prices *how that cash tends to move with the whole economy*.

> [!question] Who holds the risk now?  
> The government adds a **minimum revenue guarantee**: it tops up the concession firm so annual cash never falls below $40m. The project is described as "private, so the risk is off the public books". Recalculate the NPV at the same rate and test that claim.

> [!check]- Answer & Why  
> The worst case rises from $20m to $40m, so expected cash is $30 + 12 + 8 = $50$m and NPV is $50/0.0883 - 600 \approx -$34$m.
>
> The claim is false. The government now expects to pay $20\% \times $20\text{m} = $4$m a year, and pays $20m in each bad year. The hazard **moved** to the public; it did not disappear. It may not appear as government borrowing today, but it is still a promise to pay.
>
> **[Inference]** A guarantee also narrows the swing in the firm's cash, which argues for a somewhat lower beta. Holding the rate fixed here is a simplification.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can't you copy a resort peer's equity beta straight into your resort's cost of equity?

> [!check]- Answer & Why  
> That beta contains the peer's **borrowing** as well as its business. Debt is a fixed promised claim, so more of it makes what is left for owners swing harder. Unlevering removes the peer's financing, leaving the risk of the activity. Relevering adds your project's financing. Copying directly would assume your project borrows exactly as that peer does.

> [!question] 2. A new case  
> A software company (WACC 13%) can buy a warehouse-leasing business for $500m.
>
> - A warehouse-only company has an equity beta of 0.975 and $D/E = 0.40$.
> - The purchase would use $D/E = 1$, with debt costing 6%.
> - Tax is 25%, the risk-free rate 4%, the premium 6%.
> - Cash flow is $50m in a normal year. Each year there is a 5\% chance of a fire that turns it into a $30m loss. Treat the cash flows as lasting forever.
>
> The finance director says: "Use our 13%, and add 2 points for fire." Give your value, your verdict, and the annual fire probability at which NPV becomes zero.

> [!check]- Answer & Why
>
> - **Unlever:** $0.975 / (1 + 0.75 \times 0.40) = 0.75$
> - **Relever:** $0.75 \times 1.75 = 1.3125$
> - **Cost of equity:** $4\% + 1.3125 \times 6\% = 11.875\%$
> - **WACC:** $0.5 \times 11.875\% + 0.5 \times 4.5\% \approx 8.19\%$
> - **Expected cash flow:** $0.95(50) + 0.05(-30) = $46$m
> - **Value:** $46/0.081875 \approx $562$m, so NPV is about **+$62m**. Accept, subject to checking the inputs.
> - **Break-even:** NPV is zero when expected cash is $500 \times 0.081875 \approx $40.9$m. Solve $50 - 80p = 40.9$, giving $p \approx 11\%$, a little over twice the assumed chance.
>
> **Why the director is wrong twice.** The software rate prices software risk, which is far higher than warehouse risk here. The extra 2 points use the rate to stand in for a fire, which belongs in the cash flows. At 15%, even $50m a year is worth only about $333m, so a good project would be rejected. The wrong rate can destroy value by refusing deals as well as by accepting them.

### Retention Anchors

**Core primitives**

- **Comparable single-business company:** a traded firm doing essentially only the project's activity.
- **Business beta:** market sensitivity with the effect of borrowing removed.
- **Unlever:** $\beta_B = \beta_E / (1 + (1-t)D/E)$
- **Relever:** $\beta_E = \beta_B \times (1 + (1-t)D/E)$, using the *project's* $D/E$.
- **Project-specific hazard:** an event tied to this project, modelled in scenarios.

**Causal edges**

- Different activity → different market sensitivity → different discount rate.
- More borrowing → more volatile owners' claim → higher equity beta.
- Specific hazard → lower expected cash, not a higher beta.
- Padding the rate → distant cash penalised far more than near cash.
- Public guarantee → risk shifts from the firm to taxpayers.

**Boundary conditions**

- The company WACC is acceptable when the project's business risk and financing match the company's.
- The unlevering formula is a simplification. It treats debt as carrying no market risk and the debt level as steady, so be cautious with very heavy borrowing.
- A hazard can have both parts. Recession-driven loss of traffic is market-wide (beta), and it also belongs in the scenarios that set expected cash.
- Peers are never exact matches, so report a range of rates and check whether the verdict survives it.
