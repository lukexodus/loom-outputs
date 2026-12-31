## Chapter 2 Synthesis: Cash That Actually Changes: Building a Capex Case

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Two futures: with and without the project"] --> B{"Is this cash different<br/>because we said yes?"}
    B -->|"No"| C["Exclude: sunk or unchanged cash"]
    B -->|"Yes"| D["Include: direct, opportunity,<br/>spillover and avoided cash"]
    D --> E["Incremental operating profit<br/>after tax depreciation"]
    E --> F["Less tax: NOPAT"]
    F --> G["Add back depreciation"]
    G --> H["Subtract capex"]
    H --> I["Subtract the change in working capital"]
    I --> J["Add end-of-life cash after tax"]
    J --> K["Free cash flow by year"]
    K --> L{"Same price basis and currency<br/>as the discount rate?"}
    L -->|"No"| M["Convert cash or rate"]
    M --> N["NPV"]
    L -->|"Yes"| N
    N --> O["Decision, tested against weak assumptions"]
    P["Loan drawdowns, interest, repayments"] -.->|"Financing: keep out of FCF"| K
```

The full yearly line, with $t$ as the tax rate and $\Delta W$ as the change in working capital, is:

$$
\text{FCF} = \text{NOPAT} + \text{Depreciation} - \text{Capex} - \Delta W + \text{After-tax salvage}
$$

Every term must be **incremental**: the value with the project minus the value without it.

### Side-by-Side Discrimination Table

| Confusable pair | Treat it as A when | Treat it as B when | Failure if confused |
| --- | --- | --- | --- |
| **A:** Sunk cost. **B:** Opportunity cost | The money is spent or owed either way | Saying yes gives up cash an owned resource could earn | Charging old spending, or treating owned assets as free |
| **A:** Cannibalization. **B:** Loss that happens anyway | The project causes the lost sales | A competitor or trend would take them without you | Penalising the project for damage it did not cause |
| **A:** With versus without. **B:** Before versus after | Always use this to value a project | Only describes history; do not use it for valuation | Crediting or blaming the project for unrelated changes |
| **A:** Depreciation. **B:** Its tax effect | Computing taxable profit | Counting the cash saved on tax | Calling depreciation a source of cash, or ignoring it |
| **A:** Working-capital balance. **B:** Change in balance | Describing how much cash is tied up | Writing the yearly cash flow line | Charging the same pesos again every year |
| **A:** Sale price. **B:** Tax book value | Cash received from the buyer | Measuring the taxable gain or loss | Taxing the whole price, or none of it |
| **A:** Nominal. **B:** Real | Cash and rate both include inflation | Cash and rate both exclude inflation | Value pushed up or down by the mismatch alone |
| **A:** Operating cash. **B:** Financing cash | It comes from running the project | It moves between the firm and its lenders | A cheap loan makes a weak project look strong |

### Interleaved Practice Set

Treat each problem as new. Decide which ideas apply before you calculate. All figures are invented for practice.

> [!question] Problem 1: The sauce line  
> A food company is considering a new sauce line. For one typical operating year:
>
> - New sales less their cash operating costs: ₱3,000,000.
> - Margin on an existing sauce will be ₱500,000 below today's level. Of this, ₱200,000 would be lost anyway to a competitor's launch.
> - The line uses a company warehouse now leased out for ₱600,000 a year.
> - Tax depreciation on new equipment: ₱1,000,000.
> - Interest on the equipment loan: ₱400,000.
> - A market study, already paid: ₱300,000.
>
> The tax rate is 25% and the firm can use all deductions. There is no capex or working-capital change this year. What is the incremental free cash flow?

> [!check]- Answer & Why
>
| Line | ₱ |
| --- | --- |
| New cash operating profit | 3,000,000 |
| Cannibalization caused by the project | (300,000) |
| Lost warehouse rent | (600,000) |
| Depreciation | (1,000,000) |
| **Incremental operating profit** | **1,100,000** |
| Tax at 25% | (275,000) |
| **NOPAT** | **825,000** |
| Add back depreciation | 1,000,000 |
| **Free cash flow** | **1,825,000** |
>
> - Only ₱300,000 of lost margin is caused by the project. The other ₱200,000 is lost in both futures.
> - The rent is an opportunity cost, even though no bill is paid.
> - Interest is financing cash, and the study is sunk.

> [!question] Problem 2: The three-year packing contract  
> A firm buys a machine for ₱900,000 for a three-year contract. Tax depreciation is straight-line over five years to zero. The machine should sell for ₱500,000 at the end of year 3. The tax rate is 25%.
>
> Working-capital **balances** are ₱200,000 at year 0, ₱500,000 at the end of year 1 and ₱650,000 at the end of year 2. All of it is recovered at the end of year 3.
>
> An analyst enters working-capital outflows of 200,000, 500,000 and 650,000 in years 0 to 2, then adds the ₱500,000 sale price untaxed in year 3. Correct the working-capital line and the sale proceeds.

> [!check]- Answer & Why  
> **Working capital** is the change in the balance:
>
| Year | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Cash flow (₱) | (200,000) | (300,000) | (150,000) | 650,000 |
>
> **Salvage:** depreciation is ₱180,000 a year, so book value after three years is $900{,}000 - 540{,}000 = 360{,}000$.
>
> $$
> 500{,}000 - 0.25 \times (500{,}000 - 360{,}000) = 465{,}000
> $$
>
> The analyst charged balances instead of changes, omitted the release and ignored tax on the gain. The working-capital release itself is not taxed. Year 3 receives ₱1,115,000 from these two items, before operating cash.

> [!question] Problem 3: The solar roof  
> A shop will save ₱100,000 a year on power, stated in **today's prices**. Power prices are expected to rise 5% a year. A maintenance contract costs a fixed ₱20,000 a year with no indexing. The analyst discounts ₱80,000 a year at a **nominal** rate of 12%. Ignore tax.
>
> What is the correct nominal cash flow in year 3, and which way is the analyst's value biased?

> [!check]- Answer & Why  
> The savings need inflating:
>
> $$
> 100{,}000 \times 1.05^3 = 115{,}762.50
> $$
>
> The maintenance fee is already nominal, so it stays at ₱20,000. Year 3 net cash is **₱95,762.50**, not ₱80,000.
>
> The analyst **understates** value by putting savings in today's prices against a rate that includes inflation. Inflating the net ₱80,000 would also be wrong, because the fixed fee does not grow.

> [!question] Problem 4: The old generator  
> A plant can replace its generator today for ₱2,000,000. The new one is depreciated over five years, straight-line to zero.
>
> - The old one can be sold today for ₱300,000. Its tax book value is ₱100,000, which would otherwise be depreciated in year 1.
> - If kept, it needs a ₱800,000 overhaul in year 2, deductible in full when paid.
> - The new one saves ₱400,000 of fuel in each of years 1 and 2.
>
> The tax rate is 25% and all deductions are usable. There are no other differences in these years. Find the incremental cash flows for years 0, 1 and 2.

> [!check]- Answer & Why  
> **Year 0**
>
> $$
> -2{,}000{,}000 + 300{,}000 - 0.25 \times (300{,}000 - 100{,}000) = -1{,}750{,}000
> $$
>
> **Years 1 and 2**
>
| Line (₱) | Year 1 | Year 2 |
| --- | --- | --- |
| Fuel saving after tax | 300,000 | 300,000 |
| New depreciation tax saving | 100,000 | 100,000 |
| Old depreciation tax saving given up | (25,000) | 0 |
| Overhaul avoided, after tax | 0 | 600,000 |
| **Incremental cash flow** | **375,000** | **1,000,000** |
>
> The overhaul counts in favour of replacement because the do-nothing future includes paying it. Selling the old unit also gives up its remaining tax deduction, which is easy to miss.

### Novel Transfer Challenge

> [!question] The port ice plant  
> A fish trader is offered a three-year concession to run an ice plant at a port.
>
> - Equipment costs ₱1,200,000 today, with tax depreciation of ₱300,000 a year over four years.
> - At the end of year 3 the equipment goes to the port authority **for no payment**. Assume the remaining book value is then deductible.
> - Ice sales are **fixed by the concession** at ₱1,500,000 a year.
> - Cash operating costs are ₱800,000 a year in today's prices and will rise 5% a year.
> - The plant uses the trader's shed, which another firm has offered to rent for a fixed ₱100,000 a year.
> - Working capital of ₱150,000 is needed today and recovered at the end of year 3.
> - A ₱50,000 study has been paid.
> - The tax rate is 25%, all deductions are usable and the nominal discount rate is 12%.
>
> The proposal reads: "We earn ₱700,000 a year and sell the equipment for ₱600,000. Inflation is 5%, so we discount at the real rate of 6.67%. After the equipment and study, NPV is about **+₱1.09 million**."
>
> Rebuild the case. Should the trader accept on these numbers?

> [!check]- Answer & Why  
> **Year 0:** $-1{,}200{,}000 - 150{,}000 = -1{,}350{,}000$
>
| Line (₱) | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- |
| Ice sales | 1,500,000 | 1,500,000 | 1,500,000 |
| Cash operating costs | (840,000) | (882,000) | (926,100) |
| Lost rent | (100,000) | (100,000) | (100,000) |
| Depreciation | (300,000) | (300,000) | (300,000) |
| Operating profit | 260,000 | 218,000 | 173,900 |
| Tax at 25% | (65,000) | (54,500) | (43,475) |
| NOPAT | 195,000 | 163,500 | 130,425 |
| Add back depreciation | 300,000 | 300,000 | 300,000 |
| Working-capital release | 0 | 0 | 150,000 |
| Tax saving on hand-back | 0 | 0 | 75,000 |
| **Free cash flow** | **495,000** | **463,500** | **655,425** |
>
> The hand-back has a sale price of zero and a book value of ₱300,000:
>
> $$
> 0 - 0.25 \times (0 - 300{,}000) = 75{,}000
> $$
>
> All cash is now nominal, so discount at 12%:
>
> $$
> \text{NPV} = -1{,}350{,}000 + \frac{495{,}000}{1.12} + \frac{463{,}500}{1.12^2} + \frac{655{,}425}{1.12^3} \approx -72{,}000
> $$
>
> **Do not accept on these terms.** NPV is about **−₱72,000**, not +₱1.09 million.
>
> The proposal went wrong in these ways:
>
> - It invented a sale of equipment that must be handed back.
> - It used a real rate on a fixed nominal tariff, and left costs uninflated.
> - It left out tax, lost rent and working capital.
> - It charged the sunk study. This is the one error that made the case look worse.
>
> **The insight to carry forward:** revenue is fixed while costs rise, so the trader bears the inflation risk. Operating profit falls every year. A sensible next step is to negotiate tariff indexation or a payment at hand-back, then rerun the cash flows.
