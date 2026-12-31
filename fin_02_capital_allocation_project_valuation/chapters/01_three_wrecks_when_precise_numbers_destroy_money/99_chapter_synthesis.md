## Chapter 1 Synthesis: Three Wrecks: When Precise Numbers Destroy Money

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Assumptions: cash, timing, growth, horizon"] --> D["Discount each cash amount to today"]
    R["Required return from a similar-risk alternative"] --> D
    D --> V["Sum of present values"]
    V --> N["NPV = value minus price"]
    P["Price paid today"] --> N

    A -->|"weak inputs"| F["False precision: exact output, shaky value"]
    F --> V

    P --> W2["Wreck 2: price above standalone value"]
    W2 --> S["Premium must be covered by later synergies"]

    A -->|"optimistic traffic"| W3["Wreck 3: high value and heavy loan"]
    W3 --> T["Thin traffic: owners wiped out, lenders unpaid"]
    T --> G["Contract or politics: possible public bill"]

    N --> Q["Ask: what must be true for this price?"]
    F --> Q
    S --> Q
    W3 --> Q
    Q --> X["Reverse-solve one unknown"]
    X --> E["Compare with evidence, record in ledger"]
    E --> K["Decide: proceed, renegotiate or walk away"]
```

**The chapter in one line:** correct arithmetic turns assumptions into a value, but it cannot tell you whether those assumptions are believable.

### Side-by-Side Discrimination Table

| Confusable pair (A vs B) | Use A when... | Use B when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **Present value** vs **NPV** | You want what future cash is worth today | You are judging that value against a price | Calling a deal good because PV is large, while the price is larger |
| **Required return** vs **inflation** | Choosing the rate for discounting | Describing how prices in general are changing | Setting the rate to zero because inflation is zero |
| **Assumption** vs **computed output** | A number was supplied to the model | The model worked the number out | Treating a guess as proven because it passed through formulas |
| **Precision** vs **accuracy** | Describing how finely a number is stated | Asking how close it is likely to be to the truth | Trusting the cents |
| **Standalone value** vs **price paid** | Asking what the target is worth on its own | Asking what you must hand over | "Great company, so great investment" |
| **Acquisition premium** vs **synergies** | Measuring what you paid above standalone value | Estimating extra cash from combining the firms | Treating a hoped-for gain as already received |
| **Sensitivity swing** vs **reverse-solving** | Asking how far value moves if an input changes | Asking what an input must be to justify the price | Testing small changes around a forecast that was unrealistic to begin with |
| **Non-recourse loan** vs **no public risk** | Asking whose assets lenders can claim | Asking who pays under guarantees and failure clauses | Assuming the taxpayer is safe because the lenders' claim is limited |

### Interleaved Practice Set

In all problems, yearly cash arrives at the end of each year. Before calculating, guess the direction of each answer.

> [!question] Problem 1: "We only need $24 million a year"  
> A target has a standalone value of $500 million. A buyer offers $620 million. A manager says: "Synergies run for five years, so $24 million a year pays back the premium." The synergies actually arrive in **years 3 through 7**, and the required return is 10%.
>
> 1. What is wrong with the manager's figure?
> 2. What equal yearly synergy must be true?
> 3. What would it be if the five payments ran in years 1 through 5?

> [!check]- Answer & Why  
> **1.** The premium is $620m − $500m = $120m, paid today. The manager added later cash as if it were today's cash (5 × 24 = 120).
>
> **2.** Add the discount factors for years 3 to 7:  
> 0.7513 + 0.6830 + 0.6209 + 0.5645 + 0.5132 = 3.1329
>
> Required synergy = 120 / 3.1329 = **about $38.3 million a year**.
>
> **3.** The factors for years 1 to 5 add to 3.7908, so 120 / 3.7908 = **about $31.7 million a year**.
>
> **Why:** delay raises the yearly amount needed. Even this higher figure only breaks even, so the seller would capture the whole expected gain.

> [!question] Problem 2: The tidied spreadsheet  
> A project costs $1,000 today. It pays $400 in year 1, nothing in year 2 and $900 in year 3. The required return is 8%. A colleague deletes the empty year 2 row and renumbers, then reports the NPV to the cent.
>
> 1. Find the correct NPV and the colleague's NPV.
> 2. What must the year-3 cash be for NPV to equal zero?
> 3. If year 3 could plausibly be $750, what do you conclude?

> [!check]- Answer & Why  
> **1.** Correct: 400/1.08 + 900/1.08³ = 370.37 + 714.45 = 1,084.82, so **NPV = $84.82**.  
> Colleague: 370.37 + 900/1.08² = 370.37 + 771.60 = 1,141.98, so **NPV = $141.98**.  
> Renumbering pulled the money one year closer and overstated NPV by about $57.
>
> **2.** (1,000 − 370.37) × 1.08³ = **about $793.15**.
>
> **3.** At $750, NPV is about **−$34.26**. A believable change in one input reverses the decision, so year-3 cash is **load-bearing**. Get better evidence on it before deciding.

> [!question] Problem 3: Half-empty highway  
> A toll project forecasts 40,000 cars a day at $2 each, for 365 days. Running costs are $5 million a year and loan payments are $18 million a year. The loan is non-recourse. Actual traffic is 22,000 cars a day.
>
> 1. What traffic is needed just to cover costs and the loan?
> 2. What happens to owners and lenders this year?
> 3. Now suppose the government guarantees at least $20 million of yearly revenue. Who pays what?

> [!check]- Answer & Why  
> **1.** ($18m + $5m) / ($2 × 365) = **about 31,507 cars a day**.
>
> **2.** Revenue is $16.06m, leaving $11.06m after costs. Lenders are **$6.94m short** and owners get nothing. Because the loan is non-recourse, lenders can claim the project company only.
>
> **3.** The government pays $20m − $16.06m = **$3.94m**. Cash after costs becomes $15m, so lenders are still **$3m short** and owners still get nothing.
>
> **Why:** being paid first does not create cash. A private operator also does not remove public risk when a guarantee exists.

> [!question] Problem 4: Which promise is more fragile?  
> Deal A pays $1,000 in year 2. Deal B pays $1,000 in year 10. The required return rises from 8% to 10%. Predict which present value falls by the larger percentage, then check. What does this suggest about an acquisition that relies on late synergies?

> [!check]- Answer & Why
>
| Deal | PV at 8% | PV at 10% | Fall |
| --- | --- | --- | --- |
| A (year 2) | $857.34 | $826.45 | about 3.6% |
| B (year 10) | $463.19 | $385.54 | about 16.8% |
>
> **B is far more sensitive**, because the higher rate compounds over more years. A price justified mainly by distant synergies depends heavily on the chosen rate, as well as on whether the synergies arrive at all.

### Novel Transfer Challenge

> [!question] The desalination brochure  
> A fund can pay $30 million today for a company holding the right to run a city's water desalination plant for **4 more years**, with nothing after that.
>
> - Water sells for $1.50 per cubic metre.
> - Running costs are fixed at $3 million a year.
> - The required return is 12%.
> - The brochure forecasts sales of 10 million cubic metres a year and states a value of **$36,448,192**.
> - Records from recent years suggest sales of about 8 million.
>
> Ignore taxes and other costs.
>
> 1. What annual sales volume must be true to justify the price?
> 2. What is the NPV at 10 million and at 8 million cubic metres?
> 3. The city offers to pay for at least 9 million cubic metres a year, whether or not it uses them. Does your verdict change, and who now carries the risk?
> 4. Write one assumption ledger entry.

> [!check]- Answer & Why  
> The four discount factors at 12% are 0.8929 + 0.7972 + 0.7118 + 0.6355 = **3.0374**.
>
> **1.** Required yearly cash = 30 / 3.0374 = $9.877m.  
> Required volume = (9.877 + 3) / 1.5 = **about 8.58 million cubic metres**.
>
> **2.**
>
| Volume (million m³) | Yearly cash | Value | NPV |
| --- | --- | --- | --- |
| 10 (brochure) | $12.0m | $36.45m | **+$6.45m** |
| 8 (records) | $9.0m | $27.34m | **−$2.66m** |
>
> The brochure's value is exact arithmetic on an uncertain forecast. On the records, $30m is too much to pay.
>
> **3.** At the guaranteed minimum of 9 million, yearly cash is $10.5m, value is about $31.89m and NPV is **+$1.89m**. The verdict turns positive **if** the city can and will pay, and costs stay at $3m.
>
> If actual use is 8 million, the city pays $1.5m a year for water it does not use. Much of the demand risk has moved to the public.
>
> **4.** A sample entry:
>
| Field | Entry |
| --- | --- |
| Requirement | At least 8.58 million m³ paid for each year |
| Claim | Brochure forecasts 10 million |
| Evidence | Recent records suggest about 8 million |
| Importance | Load-bearing: it reverses the decision |
| Challenge | Why would demand rise 25%? Is the city's guarantee legally binding and affordable? |
>
> **Why this transfers:** no road and no takeover appear here, yet the method is the same. Lay out the dated cash, discount it, compare it with the price, then test what must be true.
