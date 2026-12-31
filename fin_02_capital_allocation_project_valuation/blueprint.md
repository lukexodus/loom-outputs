# Course Blueprint: Fin 02 - Capital Allocation & Project Valuation

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen corporate valuation, capex business case, or infrastructure PPP deal, diagnose hidden DCF/multiple assumptions, ROIC economics, and non-recourse risk-allocation traps unaided.
- **Assumed Prerequisites:** Arithmetic with decimals, fractions and negative numbers, Rearranging a single equation to isolate one unknown, Reading values from a simple table, Everyday familiarity with buying, selling, borrowing and repaying money
- **Detected Pre-Training Gaps:** Percent changes as multipliers, including reversing them, Compounding, powers and annualized growth rates, Writing spreadsheet formulas from a blank grid, A lender's fixed claim versus an owner's residual claim, Reading revenue, cost, operating profit and tax lines (no statement construction), Why accounting profit and cash differ, Weighted averages and scenario-weighted outcomes without probability notation

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Percent Changes Are Multipliers"]
    ch00_it02["ch00.it02: Compounding and Annualized Growth"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Spreadsheet Formulas From a Blank Grid"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Lenders and Owners: Two Kinds of Claim"]
    ch00_it05["ch00.it05: Reading the Operating Lines of a Business"]
    ch00_it01 --> ch00_it05
    ch00_it06["ch00.it06: Why Profit Is Not Cash"]
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Weighted Averages and Scenarios"]
    ch00_it01 --> ch00_it07
    ch00_it03 --> ch00_it07
    ch01_it01["ch01.it01: A Dollar Later Is Worth Less"]
    ch00_it02 --> ch01_it01
    ch01_it02["ch01.it02: Valuing a Stream of Cash"]
    ch01_it01 --> ch01_it02
    ch00_it03 --> ch01_it02
    ch01_it03["ch01.it03: Wreck 1: The Model Precise to the Cent"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Wreck 2: The Good Company Bought Badly"]
    ch01_it02 --> ch01_it04
    ch01_it05["ch01.it05: Wreck 3: The Toll Road That Came Back"]
    ch01_it02 --> ch01_it05
    ch00_it04 --> ch01_it05
    ch01_it06["ch01.it06: The Diagnostic Question: What Must Be True?"]
    ch01_it03 --> ch01_it06
    ch01_it04 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch02_it01["ch02.it01: With or Without: The Automation Case That Counted Wrong"]
    ch01_it02 --> ch02_it01
    ch00_it06 --> ch02_it01
    ch02_it02["ch02.it02: Sunk, Opportunity and Spillover Cash"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: From Operating Profit to Free Cash Flow"]
    ch02_it01 --> ch02_it03
    ch00_it06 --> ch02_it03
    ch00_it03 --> ch02_it03
    ch02_it04["ch02.it04: Working Capital: Cash Parked in Operations"]
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Tax Effects and the End of the Asset's Life"]
    ch02_it03 --> ch02_it05
    ch02_it06["ch02.it06: Nominal Versus Real: Match the Cash to the Rate"]
    ch02_it03 --> ch02_it06
    ch00_it02 --> ch02_it06
    ch01_it01 --> ch02_it06
    ch03_it01["ch03.it01: Payback and What It Cannot See"]
    ch02_it03 --> ch03_it01
    ch01_it02 --> ch03_it01
    ch03_it02["ch03.it02: IRR: Hunting for the Break-Even Rate"]
    ch01_it02 --> ch03_it02
    ch00_it03 --> ch03_it02
    ch03_it03["ch03.it03: When IRR Picks the Wrong Project"]
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Rationing a Fixed Capital Budget"]
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: Sensitivity, Break-Even and Scenarios"]
    ch03_it02 --> ch03_it05
    ch00_it07 --> ch03_it05
    ch03_it06["ch03.it06: Optimism Bias and the Outside View"]
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: Real Flexibility Versus Strategic Hand-Waving"]
    ch03_it05 --> ch03_it07
    ch03_it08["ch03.it08: Unaided Diagnosis: An Unseen Capex Case"]
    ch02_it02 --> ch03_it08
    ch02_it04 --> ch03_it08
    ch02_it05 --> ch03_it08
    ch02_it06 --> ch03_it08
    ch03_it01 --> ch03_it08
    ch03_it04 --> ch03_it08
    ch03_it06 --> ch03_it08
    ch03_it07 --> ch03_it08
    ch04_it01["ch04.it01: The Chain That Grew Itself Poorer"]
    ch02_it03 --> ch04_it01
    ch01_it01 --> ch04_it01
    ch04_it02["ch04.it02: Measuring Returns: Average Versus Incremental"]
    ch04_it01 --> ch04_it02
    ch02_it04 --> ch04_it02
    ch04_it03["ch04.it03: Growth Must Be Bought"]
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Deriving the Growing Perpetuity"]
    ch01_it02 --> ch04_it04
    ch00_it02 --> ch04_it04
    ch04_it05["ch04.it05: Terminal Value: The Big Number at the End"]
    ch04_it04 --> ch04_it05
    ch02_it06 --> ch04_it05
    ch04_it06["ch04.it06: The Value Driver Formula and Competitive Fade"]
    ch04_it03 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch05_it01["ch05.it01: Borrowing Into Fragility"]
    ch00_it04 --> ch05_it01
    ch02_it03 --> ch05_it01
    ch05_it02["ch05.it02: Leverage Moves Risk Onto Owners"]
    ch05_it01 --> ch05_it02
    ch00_it07 --> ch05_it02
    ch05_it03["ch05.it03: Which Risks Earn a Higher Return"]
    ch00_it07 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Estimating What Equity and Debt Require"]
    ch05_it03 --> ch05_it04
    ch01_it01 --> ch05_it04
    ch05_it05["ch05.it05: Building WACC From Its Pieces"]
    ch05_it04 --> ch05_it05
    ch00_it07 --> ch05_it05
    ch02_it05 --> ch05_it05
    ch05_it06["ch05.it06: Why Cheap Debt Does Not Keep Lowering WACC"]
    ch05_it05 --> ch05_it06
    ch05_it02 --> ch05_it06
    ch05_it07["ch05.it07: Project Risk, Not Company Risk"]
    ch05_it05 --> ch05_it07
    ch03_it05 --> ch05_it07
    ch06_it01["ch06.it01: Enterprise Value Versus Equity Value"]
    ch00_it04 --> ch06_it01
    ch01_it02 --> ch06_it01
    ch06_it02["ch06.it02: Multiples Are Compressed DCFs"]
    ch06_it01 --> ch06_it02
    ch04_it06 --> ch06_it02
    ch05_it05 --> ch06_it02
    ch06_it03["ch06.it03: Comparables Traps"]
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Premiums and Synergies: Who Gets the Value"]
    ch01_it04 --> ch06_it04
    ch06_it02 --> ch06_it04
    ch05_it07 --> ch06_it04
    ch00_it07 --> ch06_it04
    ch06_it05["ch06.it05: The Earnings-Accretion Illusion"]
    ch06_it04 --> ch06_it05
    ch00_it04 --> ch06_it05
    ch06_it06["ch06.it06: Winner's Curse and Goodwill Write-Downs"]
    ch06_it04 --> ch06_it06
    ch04_it02 --> ch06_it06
    ch06_it07["ch06.it07: Allocating the Next Dollar"]
    ch04_it06 --> ch06_it07
    ch05_it06 --> ch06_it07
    ch06_it04 --> ch06_it07
    ch06_it08["ch06.it08: Unaided Diagnosis: An Unseen Corporate Valuation"]
    ch02_it06 --> ch06_it08
    ch04_it06 --> ch06_it08
    ch05_it07 --> ch06_it08
    ch06_it03 --> ch06_it08
    ch06_it05 --> ch06_it08
    ch06_it06 --> ch06_it08
    ch06_it07 --> ch06_it08
    ch07_it01["ch07.it01: A Wall Around One Project"]
    ch00_it04 --> ch07_it01
    ch05_it01 --> ch07_it01
    ch07_it02["ch07.it02: The Contract Web That Carries the Risk"]
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: The Cash Waterfall"]
    ch07_it01 --> ch07_it03
    ch00_it03 --> ch07_it03
    ch02_it03 --> ch07_it03
    ch07_it04["ch07.it04: Coverage Ratios and Covenants"]
    ch07_it03 --> ch07_it04
    ch01_it02 --> ch07_it04
    ch07_it05["ch07.it05: Sizing and Sculpting the Debt"]
    ch07_it04 --> ch07_it05
    ch00_it02 --> ch07_it05
    ch07_it06["ch07.it06: High Leverage, Sponsor Returns and Refinancing"]
    ch07_it05 --> ch07_it06
    ch05_it02 --> ch07_it06
    ch03_it02 --> ch07_it06
    ch05_it06 --> ch07_it06
    ch07_it07["ch07.it07: Autopsy: A Concession in Covenant Breach"]
    ch07_it02 --> ch07_it07
    ch07_it06 --> ch07_it07
    ch03_it06 --> ch07_it07
    ch08_it01["ch08.it01: Two Roads, Two Revenue Models"]
    ch07_it02 --> ch08_it01
    ch01_it05 --> ch08_it01
    ch08_it02["ch08.it02: Allocating Risk to Whoever Can Manage It"]
    ch08_it01 --> ch08_it02
    ch05_it07 --> ch08_it02
    ch07_it02 --> ch08_it02
    ch08_it03["ch08.it03: How Risk Comes Home"]
    ch08_it02 --> ch08_it03
    ch07_it07 --> ch08_it03
    ch08_it04["ch08.it04: Pricing the Public Commitment"]
    ch08_it03 --> ch08_it04
    ch00_it07 --> ch08_it04
    ch01_it02 --> ch08_it04
    ch08_it05["ch08.it05: Value for Money Versus Balance-Sheet Optics"]
    ch08_it04 --> ch08_it05
    ch03_it06 --> ch08_it05
    ch05_it07 --> ch08_it05
    ch08_it06["ch08.it06: Unaided Diagnosis: An Unseen PPP Deal"]
    ch07_it05 --> ch08_it06
    ch07_it07 --> ch08_it06
    ch08_it05 --> ch08_it06
    ch08_it07["ch08.it07: Capstone: Unlabeled Deals, Mixed Traps"]
    ch03_it08 --> ch08_it07
    ch06_it08 --> ch08_it07
    ch08_it06 --> ch08_it07
```

## Chapter 0: Money Arithmetic and Business Basics *(Pre-Training)*

The few number, spreadsheet and business-claim ideas that every later diagnosis stands on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Percent Changes Are Multipliers | `procedural` | Percentage as a fraction of a base, Growth multiplier (1 + rate), Reversing a change by dividing by its multiplier | Arithmetic with decimals, fractions and negative numbers, Rearranging a single equation to isolate one unknown | A 50% fall followed by a 50% rise returns you to the start | - |
| `ch00.it02` | Compounding and Annualized Growth | `procedural` | Repeated multiplication as a power, Compound growth over several periods, Annualized growth rate | ch00.it01 | Ten years at 10% equals a 100% total rise; The simple average of yearly percentages is the compound rate | - |
| `ch00.it03` | Spreadsheet Formulas From a Blank Grid | `procedural` | Cell references and formulas, Relative versus absolute references, SUM, MIN, MAX and IF functions, Inputs kept apart from calculations | ch00.it02, Reading values from a simple table | A number typed into a formula behaves the same as a linked input | - |
| `ch00.it04` | Lenders and Owners: Two Kinds of Claim | `conceptual` | Debt as a fixed promised claim, Equity as the residual claim, Order of payment (seniority) | Everyday familiarity with buying, selling, borrowing and repaying money | Owners are owed a set payment the way lenders are | - |
| `ch00.it05` | Reading the Operating Lines of a Business | `factual` | Revenue and operating costs, Operating profit and margin, Tax on operating profit | ch00.it01, Reading values from a simple table | Higher revenue always means higher profit | - |
| `ch00.it06` | Why Profit Is Not Cash | `conceptual` | Timing gap between a sale and its cash, Spending on long-lived assets, Depreciation as a non-cash charge | ch00.it05 | Depreciation is money paid out each year; A profitable firm cannot run short of cash | - |
| `ch00.it07` | Weighted Averages and Scenarios | `procedural` | Weighted average, Scenario weights summing to 100%, Scenario-weighted outcome | ch00.it01, ch00.it03 | The most likely outcome is the same as the average outcome | - |

## Chapter 1: Three Wrecks: When Precise Numbers Destroy Money

Autopsies of a broken valuation, a bad acquisition and a failed concession show that a value is only as sound as the assumptions carrying it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | A Dollar Later Is Worth Less | `mixed` | Opportunity cost as the required return, Discounting as compounding run backwards, Present value | ch00.it02 | Discounting exists only because of inflation | - |
| `ch01.it02` | Valuing a Stream of Cash | `procedural` | Cash-flow timeline, Year-by-year discount factor, Value minus price (net present value) | ch01.it01, ch00.it03 | Adding up undiscounted future cash shows what it is worth today | - |
| `ch01.it03` | Wreck 1: The Model Precise to the Cent | `conceptual` | Assumption versus computed output, False precision, One-input sensitivity swing | ch01.it02 | A detailed DCF quoted to two decimals is therefore accurate; More forecast rows reduce the error in the assumptions | `metaphor_illustration`: Two archery targets, one with arrows packed tightly far from the centre and one with arrows loosely scattered around it, tied to a model that repeats the same decimals while resting on a wrong assumption |
| `ch01.it04` | Wreck 2: The Good Company Bought Badly | `conceptual` | Standalone value versus price paid, Acquisition premium, Promised synergies | ch01.it02 | Buying a great business is automatically a great investment | - |
| `ch01.it05` | Wreck 3: The Toll Road That Came Back | `conceptual` | Concession contract, Traffic demand forecast risk, Public rescue of a private project | ch01.it02, ch00.it04 | Once a private operator signs, taxpayers carry none of the project's risk | `scene`: A new toll road carrying a thin trickle of cars past a large toll plaza built for the forecast crowds, an asset that cannot be moved when demand fails |
| `ch01.it06` | The Diagnostic Question: What Must Be True? | `mixed` | Load-bearing assumption, Reverse-solving for the implied assumption, Assumption ledger | ch01.it03, ch01.it04, ch01.it05, Rearranging a single equation to isolate one unknown | A valuation is checked by re-adding its arithmetic | - |

## Chapter 2: Cash That Actually Changes: Building a Capex Case

A project is worth only the after-tax cash that differs between the world with it and the world without it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | With or Without: The Automation Case That Counted Wrong | `conceptual` | With-versus-without comparison, Incremental cash flow, Do-nothing baseline | ch01.it02, ch00.it06 | The right comparison is after the project versus before it | `comparison`: The same warehouse in two futures side by side, automated versus left alone with its own gradual decline, with only the differences tagged as project cash |
| `ch02.it02` | Sunk, Opportunity and Spillover Cash | `conceptual` | Sunk cost, Opportunity cost of owned resources, Cannibalization and spillovers | ch02.it01 | Money already spent on a study must be recovered by the project; A building the firm already owns is free to use | - |
| `ch02.it03` | From Operating Profit to Free Cash Flow | `procedural` | After-tax operating profit (NOPAT), Adding back depreciation, Subtracting capital expenditure | ch02.it01, ch00.it06, ch00.it03 | Interest must be deducted here even though the discount rate already charges for financing; Depreciation is a source of cash because it gets added back | - |
| `ch02.it04` | Working Capital: Cash Parked in Operations | `procedural` | Receivables, inventory and payables, Change in working capital as a cash flow, Release of working capital at project end | ch02.it03 | Working capital is a one-off cost that never returns; Growth in sales shows up immediately as cash | `annotated_object`: A wholesaler's counter and stockroom with cash visibly held as boxes on shelves and customer IOUs, partly offset by unpaid supplier bills |
| `ch02.it05` | Tax Effects and the End of the Asset's Life | `procedural` | Depreciation tax saving, Salvage (disposal) value, Tax on gain or loss at disposal | ch02.it03 | Because depreciation is non-cash, it has no effect on cash at all | - |
| `ch02.it06` | Nominal Versus Real: Match the Cash to the Rate | `mixed` | Nominal versus real cash flow, Linking real rate, inflation and nominal rate, Consistency of cash flows and discount rate | ch02.it03, ch00.it02, ch01.it01 | Discounting real cash flows at a nominal rate is just being conservative | - |

## Chapter 3: Decision Rules, Uncertainty and Optimism

Every shortcut rule hides an assumption, and every base case can hide a hope.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Payback and What It Cannot See | `procedural` | Payback period, Discounted payback, Cash ignored after the cutoff | ch02.it03, ch01.it02 | The project that repays fastest is the safest and best | - |
| `ch03.it02` | IRR: Hunting for the Break-Even Rate | `procedural` | Internal rate of return, Table of value against discount rate, Trial-and-error search | ch01.it02, ch00.it03 | A 30% IRR means the whole budget will compound at 30% for the life of the project | - |
| `ch03.it03` | When IRR Picks the Wrong Project | `conceptual` | Scale, timing and asset-life reversals, Sign changes and multiple IRRs, Mutually exclusive choice by value added | ch03.it02 | The highest IRR is always the best choice; A 3-year and a 7-year machine can be compared on one purchase of each | - |
| `ch03.it04` | Rationing a Fixed Capital Budget | `procedural` | Capital constraint, Profitability index, Combinations of indivisible projects | ch03.it03 | Fund projects in IRR order until the money runs out | - |
| `ch03.it05` | Sensitivity, Break-Even and Scenarios | `procedural` | Sensitivity table, Break-even input value, Coherent scenarios with weighted value | ch03.it02, ch00.it07 | The base case is the expected case; Varying inputs one at a time captures how they move together | - |
| `ch03.it06` | Optimism Bias and the Outside View | `conceptual` | Inside view versus outside view, Reference class of past projects, Optimism adjustment | ch03.it05 | A detailed estimate from the project team is therefore unbiased | `comparison`: One planner studying a single blueprint through a magnifying glass beside another surveying many similar past building sites, most running late or over budget |
| `ch03.it07` | Real Flexibility Versus Strategic Hand-Waving | `mixed` | Staged investment, Option to expand or abandon, Valuing a decision tree by scenarios | ch03.it05 | A negative-value project is justified if it is called strategic | - |
| `ch03.it08` | Unaided Diagnosis: An Unseen Capex Case | `mixed` | Error triage by value impact, Corrected rebuild of the case, Written approve, reject or revise verdict | ch02.it02, ch02.it04, ch02.it05, ch02.it06, ch03.it01, ch03.it04, ch03.it06, ch03.it07 | Listing every flaw is a diagnosis even without saying which ones change the decision | - |

## Chapter 4: Returns, Growth and the Terminal Value

Growth creates value only when new capital earns more than it costs, and every terminal value quietly assumes an answer.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | The Chain That Grew Itself Poorer | `conceptual` | Invested capital, Return on invested capital (ROIC), Spread between ROIC and required return | ch02.it03, ch01.it01 | Growth in revenue and profit always creates value | - |
| `ch04.it02` | Measuring Returns: Average Versus Incremental | `procedural` | Operating assets minus operating liabilities, Average ROIC, Incremental return on new capital | ch04.it01, ch02.it04 | A high company-wide ROIC shows the next investment will earn the same; High returns on old, heavily depreciated assets prove superior economics | - |
| `ch04.it03` | Growth Must Be Bought | `mixed` | Reinvestment rate, Growth = reinvestment rate × return on new capital, Free cash flow = NOPAT × (1 − reinvestment rate) | ch04.it02 | A forecast can raise long-run growth while holding or cutting investment | `metaphor_illustration`: A harvest split between food carried home and seed set aside, sown into rich versus poor soil, mapping to free cash flow, reinvestment and return on new capital |
| `ch04.it04` | Deriving the Growing Perpetuity | `procedural` | Level and growing perpetuity, Multiply-and-subtract derivation, Growth must stay below the discount rate | ch01.it02, ch00.it02, Rearranging a single equation to isolate one unknown | A long-run growth rate near the discount rate just signals an excellent company; A firm can outgrow the whole economy forever | - |
| `ch04.it05` | Terminal Value: The Big Number at the End | `mixed` | Explicit forecast period, Terminal value discounted back to today, Terminal share of total value | ch04.it04, ch02.it06 | The explicit forecast years carry most of the value; Whatever the final forecast year shows can safely be repeated forever | - |
| `ch04.it06` | The Value Driver Formula and Competitive Fade | `mixed` | Value driver formula, Growth adds nothing when new returns equal the required return, Fade of excess returns under competition | ch04.it03, ch04.it05 | Raising terminal growth always raises value | - |

## Chapter 5: The Price of Money: Cost of Capital and Structure

The discount rate is what funders require for the risk they bear, and swapping equity for debt does not make that risk disappear.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Borrowing Into Fragility | `conceptual` | Financial leverage, Fixed debt service against variable cash, Financial distress | ch00.it04, ch02.it03 | Debt is always cheaper than equity, so more of it always helps | `comparison`: Two identical bakeries hit by the same slow month, one with a small loan and one weighed down by repayments, showing an equal till and very different fates |
| `ch05.it02` | Leverage Moves Risk Onto Owners | `procedural` | Return on equity across scenarios, Amplified swing of the residual claim, Owners' required return rising with debt | ch05.it01, ch00.it07 | Leverage raises the return on equity for free | - |
| `ch05.it03` | Which Risks Earn a Higher Return | `conceptual` | Diversifiable (firm-specific) risk, Market-wide risk, Beta as sensitivity to market swings | ch00.it07, ch05.it02 | Every risk in a project should raise its discount rate | - |
| `ch05.it04` | Estimating What Equity and Debt Require | `mixed` | Risk-free rate and market risk premium, Cost of equity (CAPM) built term by term, Cost of debt as today's borrowing rate | ch05.it03, ch01.it01 | Equity costs only the dividend actually paid; The rate on an old loan is today's cost of debt | - |
| `ch05.it05` | Building WACC From Its Pieces | `procedural` | Market-value weights, After-tax cost of debt (interest tax saving), Weighted average cost of capital | ch05.it04, ch00.it07, ch02.it05 | Book values from the accounts are the right weights; Cash flow belonging to all funders can be discounted at the owners' rate alone | - |
| `ch05.it06` | Why Cheap Debt Does Not Keep Lowering WACC | `conceptual` | Same pie, different slices (no-tax case), Tax shield, Distress costs and the trade-off | ch05.it05, ch05.it02 | Swapping 12% equity for 6% debt mechanically cuts WACC; There is one precisely computable optimal debt ratio | `concept_diagram`: One pie of operating value sliced among lenders, owners and the tax collector, where more borrowing shrinks the tax slice while distress bites into the whole pie |
| `ch05.it07` | Project Risk, Not Company Risk | `mixed` | Comparable single-business companies, Unlevering and relevering beta, Project-specific risks belong in cash flows | ch05.it05, ch03.it05 | The company's WACC applies to every project it undertakes; Adding a few points to the rate properly covers any worry | - |

## Chapter 6: What the Price Already Assumes: Multiples and Acquisitions

A multiple is a DCF with its assumptions folded out of sight, and an acquisition creates value only if what you get exceeds what you pay.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Enterprise Value Versus Equity Value | `procedural` | Enterprise value, Equity value, Bridge through net debt and other prior claims | ch00.it04, ch01.it02 | Share price times share count is the price of the whole business | `metaphor_illustration`: A cutaway house with a mortgage and a cash box, showing whole-house value, the bank's claim, the spare cash and the owner's stake |
| `ch06.it02` | Multiples Are Compressed DCFs | `mixed` | Valuation multiple, Matching numerator with denominator, Growth, return and risk implied by a multiple | ch06.it01, ch04.it06, ch05.it05 | A low multiple means a company is cheap | - |
| `ch06.it03` | Comparables Traps | `conceptual` | Peer selection by economics, Normalizing one-offs and cycle peaks, EBITDA's blindness to capital intensity | ch06.it02 | Firms in the same industry deserve the same multiple | - |
| `ch06.it04` | Premiums and Synergies: Who Gets the Value | `procedural` | Buyer's gain = standalone value + synergies − integration costs − price, Present value of delayed and uncertain synergies, Premium as value handed to the seller | ch01.it04, ch06.it02, ch05.it07, ch00.it07 | Any premium is fine if the synergies look large on paper; The buyer's cost of capital is the right rate for any target | - |
| `ch06.it05` | The Earnings-Accretion Illusion | `procedural` | Earnings per share, Accretion and dilution, Financing mix mechanically moving earnings per share | ch06.it04, ch00.it04 | An earnings-accretive acquisition creates shareholder value | - |
| `ch06.it06` | Winner's Curse and Goodwill Write-Downs | `conceptual` | Winner's curse in contested bids, Goodwill and impairment (reading only), Returns measured including the premium paid | ch06.it04, ch04.it02 | A write-down is non-cash, so nothing was lost | `metaphor_illustration`: Bidders around a sealed coin jar, each with a different guess, where the most inflated guess wins the jar and pays more than it holds |
| `ch06.it07` | Allocating the Next Dollar | `conceptual` | Competing uses: reinvest, acquire, repay or return, Buyback value depends on price versus worth, Retain only what can earn its cost | ch04.it06, ch05.it06, ch06.it04 | Share buybacks always create value; Returning cash is an admission of failure | - |
| `ch06.it08` | Unaided Diagnosis: An Unseen Corporate Valuation | `mixed` | Cross-check of DCF against multiple, Implied-assumption audit, Defended value range | ch02.it06, ch04.it06, ch05.it07, ch06.it03, ch06.it05, ch06.it06, ch06.it07 | A DCF and a multiple that agree must both be right | - |

## Chapter 7: Non-Recourse Project Finance

When lenders can look mainly to one project's cash, contracts and coverage tests take the place of a sponsor's balance sheet.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | A Wall Around One Project | `conceptual` | Special purpose vehicle, Non-recourse and limited-recourse debt, Sponsor's equity at risk | ch00.it04, ch05.it01 | The parent company must repay the project's loans if the project fails | `annotated_object`: A walled compound holding one power plant and its own cash box, with sponsors and lenders outside and the lenders' claim stopping at the wall |
| `ch07.it02` | The Contract Web That Carries the Risk | `mixed` | Revenue contract (concession or offtake), Fixed-price, date-certain construction contract, Operating contract, Risk left inside the project company | ch07.it01 | A signed contract removes a risk even if the other party cannot pay | - |
| `ch07.it03` | The Cash Waterfall | `procedural` | Priority of payments, Debt service reserve account, Distribution lock-up | ch07.it01, ch00.it03, ch02.it03 | Equity is paid whenever the project reports a profit | `metaphor_illustration`: Stacked basins filled from the top (operating costs, senior debt, reserve, owners), where a lower basin stays dry until those above are full |
| `ch07.it04` | Coverage Ratios and Covenants | `procedural` | Cash flow available for debt service, Debt service coverage ratio, Loan life coverage ratio, Covenant trigger levels | ch07.it03, ch01.it02 | A healthy average coverage ratio means every year can pay its debt | - |
| `ch07.it05` | Sizing and Sculpting the Debt | `procedural` | Debt sized from a target coverage ratio, Sculpted repayment, Loan tenor and concession tail | ch07.it04, ch00.it02 | Debt size is simply a fixed share of construction cost | - |
| `ch07.it06` | High Leverage, Sponsor Returns and Refinancing | `conceptual` | Project IRR versus equity IRR, Why contracted cash can support high debt, Refinancing risk and gain, Sponsor profit earned outside its equity stake | ch07.it05, ch05.it02, ch03.it02, ch05.it06 | Heavy project debt proves debt is the cheap way to fund anything; A sponsor investing equity must believe the forecast | - |
| `ch07.it07` | Autopsy: A Concession in Covenant Breach | `mixed` | Ramp-up shortfall, Lender step-in and restructuring, Loss allocation between owners and lenders | ch07.it02, ch07.it06, ch03.it06 | Senior lenders cannot lose money | - |

## Chapter 8: PPPs: Where the Risk Really Lands

A public-private partnership moves some risks for a price, while the public can keep those that matter most when things go wrong.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Two Roads, Two Revenue Models | `conceptual` | Public-private partnership, Availability payment, User-pays demand risk | ch07.it02, ch01.it05 | A PPP means private money pays for infrastructure at no public cost | - |
| `ch08.it02` | Allocating Risk to Whoever Can Manage It | `conceptual` | Risk register, Best-manager allocation principle, Price charged for transferred risk | ch08.it01, ch05.it07, ch07.it02 | The more risk pushed to the private partner, the better the deal | - |
| `ch08.it03` | How Risk Comes Home | `conceptual` | Revenue and debt guarantees, Termination compensation, Renegotiation and essential-service rescue | ch08.it02, ch07.it07 | PPPs move all project risk off the public balance sheet; If the concession company defaults, the government owes nothing | `metaphor_illustration`: A tidy government ledger on a desk with taut cords running out of the window to a toll road and a hospital, ready to pull obligations back in |
| `ch08.it04` | Pricing the Public Commitment | `procedural` | Present value of committed payments, Scenario-weighted cost of a guarantee, Contingent liability | ch08.it03, ch00.it07, ch01.it02 | A guarantee costs nothing until it is called | - |
| `ch08.it05` | Value for Money Versus Balance-Sheet Optics | `mixed` | Public sector comparator, Value for money, Discount-rate tilt in the comparison, Accounting classification versus economic exposure | ch08.it04, ch03.it06, ch05.it07 | Off-balance-sheet treatment shows a project is affordable and good value | - |
| `ch08.it06` | Unaided Diagnosis: An Unseen PPP Deal | `mixed` | Risk-bearer trace, Forecast and coverage stress test, Public exposure statement | ch07.it05, ch07.it07, ch08.it05 | A strong base-case coverage ratio shows the risk allocation is sound | - |
| `ch08.it07` | Capstone: Unlabeled Deals, Mixed Traps | `mixed` | Deal-type triage, Choosing the diagnostics a case calls for, Investment committee memo | ch03.it08, ch06.it08, ch08.it06 | One fixed checklist fits every deal | - |
